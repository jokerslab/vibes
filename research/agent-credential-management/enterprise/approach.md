# Enterprise Internal Agent Platform: Credential Architecture

**Audience:** Platform engineering teams building internal agent infrastructure  
**Context:** Multiple teams, 10s–100s of agents, different credential domains, compliance requirements

---

## The Multi-Team Problem in Detail

When a single enterprise has multiple teams running AI agents, the credential problem multiplies:

```
┌─────────────────────────────────────────────────────┐
│  Payments Team                                      │
│    billing-agent     → Stripe (prod), internal DB   │
│    reconcile-agent   → Stripe (read-only), Snowflake│
│                                                     │
│  Marketing Team                                     │
│    campaign-agent    → Salesforce, HubSpot, SendGrid│
│    analytics-agent   → BigQuery, Amplitude          │
│                                                     │
│  Engineering Team                                   │
│    claude-code-agent → GitHub, Jira, Slack         │
│    deploy-agent      → AWS (scoped IAM), k8s ns     │
└─────────────────────────────────────────────────────┘
```

**Cross-cutting requirements:**
- Team A cannot access Team B's credentials (namespace isolation)
- Rotation of a shared credential (e.g., Slack) propagates to all agents that need it
- Audit trail connects: `engineer → token mint → agent invocation → API call`
- Compliance: PCI agents (Payments) have stricter controls than Marketing agents
- Dev/staging/prod environment separation per team

---

## Identity Foundation: SPIFFE/SPIRE

Before credentials, every agent needs an identity. The standard approach is **SPIFFE** (Secure Production Identity Framework for Everyone):

- Every workload (agent container/pod) gets a cryptographically verified identity: a **SPIFFE ID** (e.g., `spiffe://company.com/team/payments/billing-agent`)
- SPIRE (the SPIFFE runtime) issues short-lived X.509 SVIDs automatically
- No static secrets needed for workload authentication — identity is derived from how and where the workload runs (k8s service account, AWS IAM role, etc.)

This is the identity anchor everything else plugs into.

```
k8s ServiceAccount
     │
     ▼
SPIRE Agent (sidecar)
     │
     ▼
SPIFFE SVID (X.509, 1h TTL, auto-renewed)
     │
     ▼ (used to authenticate to...)
HashiCorp Vault
```

---

## Secret Issuance: HashiCorp Vault

Vault is the right choice for centralized secret management at scale. Key capabilities for this use case:

### Namespaces (Enterprise) / Paths (OSS)

```
vault kv put secret/teams/payments/stripe-prod api_key=sk-live-...
vault kv put secret/teams/marketing/sendgrid   api_key=SG-...
vault kv put secret/teams/engineering/github   token=ghp_...
```

Vault policies control which identities can read which paths:

```hcl
# payments-billing-agent policy
path "secret/teams/payments/*" {
  capabilities = ["read"]
}
path "secret/shared/slack" {
  capabilities = ["read"]
}
# explicitly denied:
path "secret/teams/marketing/*" {
  capabilities = ["deny"]
}
```

### Dynamic Secrets

For supported backends, Vault generates ephemeral credentials on demand:

```bash
# Instead of storing a static AWS key:
vault read aws/creds/deploy-agent-role
# Returns: access_key, secret_key, valid for 1h, auto-revoked
```

Supported backends: AWS IAM, GCP SA, Azure SP, PostgreSQL, MySQL, MongoDB, Kubernetes SA, GitHub tokens, SSH certificates.

### SPIFFE Auth (Vault Enterprise 1.21+)

```bash
vault auth enable spiffe
vault write auth/spiffe/config ca_bundle=@spire-ca.pem

vault write auth/spiffe/role/billing-agent \
  spiffe_id="spiffe://company.com/team/payments/billing-agent" \
  policies="payments-billing-agent"
```

The agent authenticates to Vault using its SVID. No static credentials anywhere in the chain.

---

## Egress Proxy Layer

The proxy layer sits between agents and external APIs. Its job:

1. Receive requests from agents (agents have proxy tokens, not real credentials)
2. Validate the proxy token (verify it came from a legitimate agent invocation)
3. Pull the real credential from Vault (or use a cached short-lived copy)
4. Inject the real credential into the outbound request
5. Enforce the allowlist (only send to approved hosts)
6. Log everything structured

**Per-team proxy instances** (simpler, stronger isolation):

```
payments-proxy  port 9001  ← only payments agents connect here
marketing-proxy port 9002  ← only marketing agents connect here
engineering-proxy port 9003
```

Each proxy has its own Vault policy and only knows about credentials for its team. A compromised payments agent can't reach the marketing proxy.

**Unified proxy with agent identity routing** (more complex, more efficient):

Single proxy, agents present their SPIFFE SVID or JWT, proxy routes to the correct Vault path based on identity. More infrastructure complexity but fewer moving parts.

---

## Token Lifecycle

The full lifecycle for a single agent API call:

```
1. Agent container starts
   └── SPIRE sidecar issues SVID: spiffe://company.com/team/payments/billing-agent

2. Agent authenticates to Vault with SVID
   └── Vault issues: vault-token (1h TTL, payments-billing-agent policy)

3. Agent requests proxy session token from proxy bootstrap API
   └── Proxy validates vault-token with Vault
   └── Proxy issues: proxy-token-abc123 (15min TTL, stripe+db only)
   └── Proxy registers: proxy-token-abc123 → {stripe-prod, internal-db}

4. Agent makes API call: POST api.stripe.com/v1/charges
   └── Proxy-Authorization: Bearer proxy-token-abc123
   └── Authorization: Bearer PLACEHOLDER
   └── Proxy validates proxy-token-abc123 (not expired, host allowed)
   └── Proxy fetches real stripe key from Vault (or cache)
   └── Proxy replaces PLACEHOLDER with real key
   └── Proxy logs: {ts, agent-id, host, path, secret-name, proxy-token}
   └── Request sent to Stripe with real credential

5. Session ends / token expires
   └── proxy-token-abc123 invalid (refused by proxy)
   └── vault-token auto-revoked by Vault after 1h
   └── SVID auto-renewed by SPIRE (or expires after 1h)
```

---

## Policy as Code

Use **Open Policy Agent (OPA)** to define credential access rules as Rego policies, version-controlled in git:

```rego
# policy/agent-access.rego
package agent.access

# Allow payments agents to access Stripe
allow {
    input.agent.spiffe_id == "spiffe://company.com/team/payments/*"
    input.request.host == "api.stripe.com"
}

# Allow read-only for reconcile-agent
allow {
    input.agent.spiffe_id == "spiffe://company.com/team/payments/reconcile-agent"
    input.request.host == "api.stripe.com"
    input.request.method == "GET"
}

# Deny all cross-team access
deny {
    input.agent.team != input.credential.team
}
```

The proxy evaluates OPA on each request. Policy changes go through normal git review and CI.

---

## Compliance Considerations

| Control | Implementation |
|---|---|
| Secret at rest encryption | Vault (AES-256-GCM + seal key) |
| Secret in transit | TLS 1.3 agent → proxy, proxy → Vault, proxy → upstream |
| Least privilege | Vault policies + OPA deny-by-default |
| Short-lived credentials | Vault dynamic secrets + proxy token TTLs |
| Full audit trail | Vault audit log + proxy structured logs → SIEM |
| Separation of duties | Platform team manages Vault, team leads manage proxy config |
| Rotation | Vault dynamic secrets rotate automatically; static secrets have rotation alerts |
| PCI scope isolation | Payments namespace completely isolated, dedicated proxy instance |

---

## Build vs. Buy vs. Adopt Decision

| Need | Recommendation | Rationale |
|---|---|---|
| Workload identity | **Adopt SPIRE** | CNCF project, production-ready, standard |
| Secret storage & dynamic issuance | **Adopt Vault OSS or Enterprise** | Most mature, broadest backend support |
| Egress proxy + injection | **Extend iron-proxy** | Best operational foundation; add Vault token provider |
| Policy engine | **Adopt OPA** | CNCF standard, Rego is powerful |
| Agent registry + dashboard | **Build** | None of the OSS tools have multi-tenant UI |
| Audit + SIEM | **Integrate** | Vault audit + proxy logs → existing SIEM |

---

## Migration Path for Existing Teams

Teams likely already have API keys hardcoded in `.env` files or CI secrets. Migration in stages:

**Phase 1 (week 1–2): Inventory**  
- Enumerate all agent credentials across teams
- Map each to: team, environment, used-by agents, rotation period

**Phase 2 (week 3–4): Centralize in Vault**  
- Load all existing static keys into Vault under team namespaces
- Create Vault policies per team
- No agent changes yet — just get the store right

**Phase 3 (week 5–6): Deploy proxy in warn mode**  
- Deploy iron-proxy (or equivalent) per team in `warn: true` (observe mode)
- Point agents at proxy
- Observe what external hosts agents are calling
- Build allowlists from real traffic

**Phase 4 (week 7–8): Switch to token model**  
- Switch proxy from warn mode to enforce mode
- Agents receive proxy tokens instead of real keys
- Real credentials move to Vault only

**Phase 5 (ongoing): Dynamic secrets**  
- Replace static Vault secrets with dynamic backends where available
- Add SPIFFE identity for agent workloads
- Add OPA policy layer
- Hook audit logs to SIEM

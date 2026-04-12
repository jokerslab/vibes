# AgentCore: Token Lifecycle & Credential Flow

## Token Types in the System

```
┌─────────────────────────────────────────────────────────────┐
│  TOKEN TYPE              │ TTL    │ Issued By         │ Held By         │
│─────────────────────────────────────────────────────────────│
│  User Identity Token     │ varies │ Cognito / IdP     │ User / App      │
│  Workload Access Token   │ 1h     │ AgentCore Identity│ Agent Runtime   │
│  Gateway Session Token   │ 15min  │ Gateway (implicit)│ Agent (in-call) │
│  OAuth Token (3rd party) │ varies │ Stripe/GitHub/etc │ Token Vault     │
│  API Key                 │ static │ 3rd party         │ Secrets Manager │
└─────────────────────────────────────────────────────────────┘
```

---

## 2-Legged Flow (Machine-to-Machine)

For agents with no human user context — automated pipelines, background jobs.

```
Agent Runtime (IAM role: billing-agent-role)
    │
    ├─ 1. GetWorkloadAccessToken (SigV4 signed with IAM role)
    │         AgentCore Identity validates IAM credentials
    │         Returns: workloadAccessToken (JWT, 1h)
    │
    ├─ 2. tools/call → Gateway
    │         Authorization: Bearer {workloadAccessToken}
    │
    ├─ 3. REQUEST Interceptor validates token
    │         Extracts: team, env, agent-id from JWT claims
    │         Fetches credential from Secrets Manager
    │         Injects real API key
    │
    └─ 4. Request forwarded to target with real credential
```

## 3-Legged Flow (On-Behalf-Of User)

For agents acting on behalf of a human — user-initiated workflows, delegated access.

```
User authenticates → Cognito → User Identity Token (JWT)
    │
    ├─ App sends user token to Agent Runtime
    │
    ├─ 1. GetWorkloadAccessTokenForJWT (user token + IAM creds)
    │         AgentCore Identity:
    │           - validates user token signature (JWKS)
    │           - validates expiration, issuer, audience
    │           - issues workload token with user sub embedded
    │         Returns: workloadAccessToken containing:
    │           { sub: agent-arn, user_id: "user@company.com", team: "payments" }
    │
    ├─ 2. tools/call → Gateway
    │         Authorization: Bearer {workloadAccessToken}
    │
    ├─ 3. REQUEST Interceptor
    │         Validates token, extracts user_id + agent identity
    │         For OAuth targets (Stripe, GitHub with user scope):
    │           - Checks Token Vault for existing user+agent token
    │           - If none: triggers consent flow (redirect to OAuth provider)
    │           - If exists and valid: injects user-scoped OAuth token
    │         For API key targets: same as 2-legged flow
    │
    └─ 4. Audit log carries full chain:
           user_id → agent_arn → tool_name → target_resource → timestamp
```

## Token Vault: How Credentials Are Stored

The AgentCore Token Vault stores credentials scoped to a specific **agent + user** pair:

```
Token Vault key: {agentIdentityArn}/{userId}/{credentialProviderId}
Value: encrypted OAuth token (KMS-backed, AES-256)

Example entries:
  arn:aws:...agent/payments/billing-agent / user@company.com / stripe-prod
      → { access_token: "tok_live_...", expires_at: 1744007200 }

  arn:aws:...agent/payments/billing-agent / user2@company.com / stripe-prod
      → separate entry, completely isolated
```

**Zero cross-contamination**: billing-agent cannot access the Token Vault entry for reconcile-agent, even if both are in the payments team. The vault enforces agent+user pair scoping.

## Credential Rotation Strategy

### Static API Keys (Secrets Manager)
```
1. Rotate in Secrets Manager (rotation Lambda or manual)
2. No proxy restart required — interceptor reads fresh value each call
3. Old version kept briefly for in-flight requests
4. CloudWatch alarm if rotation age > threshold
```

### OAuth Tokens (Token Vault)
```
1. AgentCore checks expiry before returning token
2. If expired: automatically triggers refresh (client credentials)
   or re-consent (auth code flow)
3. New token stored back in vault
4. Agent-transparent: no retry logic needed in agent code
```

### Emergency Revocation
```
# Revoke all tokens for a specific agent (incident response)
aws bedrock-agentcore delete-workload-identity \
  --identity-id billing-agent

# Revoke a specific OAuth token in vault
aws bedrock-agentcore delete-token \
  --agent-identity-arn arn:...billing-agent \
  --user-id user@company.com \
  --credential-provider-id stripe-prod

# Rotate Secrets Manager secret immediately
aws secretsmanager rotate-secret \
  --secret-id teams/payments/prod/stripe-api-key
```

## Audit Trail

Every credential injection produces a structured log:

```json
{
  "timestamp": "2026-04-12T14:32:01.234Z",
  "event_type": "credential_injected",
  "agent_arn": "arn:aws:bedrock-agentcore:us-east-1:123:agent/payments/billing-agent",
  "user_id": "user@company.com",
  "team": "payments",
  "env": "prod",
  "tool_name": "stripe___createCharge",
  "target": "api.stripe.com",
  "secret_ref": "teams/payments/prod/stripe-api-key",
  "request_id": "req-abc123",
  "gateway_id": "payments-gateway",
  "duration_ms": 12
}
```

Route to: CloudWatch Logs → S3 (long-term) → Athena (query) → Security Hub / SIEM

## Key Design Rules

1. **Agents never hold real credentials** — only workload tokens (short-lived JWTs)
2. **Real credentials live in two places only**: Secrets Manager (API keys) or Token Vault (OAuth tokens)
3. **Injection happens once per tool call** in the interceptor — never cached client-side
4. **IAM is the hard enforcement layer** — interceptor Lambda's IAM role scopes what secrets it can read
5. **User attribution is preserved end-to-end** — workload token carries user_id through to audit log

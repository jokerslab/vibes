# Agent Credential Management: Research & Comparison

**Date:** April 2026  
**Status:** Active research  
**Scope:** How AI agents securely access credentials — open-source tools, enterprise patterns, and gaps

---

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [The Threat Model](#the-threat-model)
3. [Tool Landscape Overview](#tool-landscape-overview)
4. [Detailed Tool Comparison](#detailed-tool-comparison)
5. [Enterprise Internal Agent Platform: The Hard Problem](#enterprise-internal-agent-platform-the-hard-problem)
6. [Recommended Architecture](#recommended-architecture)
7. [Gaps & Open Questions](#gaps--open-questions)
8. [Experiments to Run](#experiments-to-run)
9. [References](#references)

---

## Problem Statement

Every AI agent eventually needs to call an external API. That means credentials. The naive approach — baking API keys into agent environment variables or system prompts — fails in multiple ways:

- **Leakage to LLM providers**: Credentials in context windows get sent to upstream LLM APIs in plaintext.
- **Blast radius on compromise**: A prompt-injected or misbehaving agent with full API keys can cause irreversible damage.
- **Audit & attribution gaps**: You can't tell which agent used which credential, when, or for what.
- **Rotation hell at scale**: Each team managing their own keys across dozens of agents becomes operationally unmaintainable.

The tools surveyed here — `onecli`, `agent-creds`, `iron-proxy`, and `botlockbox` — are all tackling the same core insight:

> **Agents should never hold real credentials. The credential boundary should live at the network egress layer.**

---

## The Threat Model

All four tools share a roughly common threat model. In priority order:

| Threat | Description |
|---|---|
| **Credential in LLM context** | API keys visible to LLM provider or in conversation logs |
| **Prompt injection → credential theft** | Malicious content tricks agent into exfiltrating secrets |
| **Overprivileged agent** | Agent with broad API access causes large blast radius |
| **Compromised agent process** | Attacker with shell access reads env vars / memory |
| **Credential sprawl** | Keys scattered across agents, hard to rotate |
| **No audit trail** | Can't determine which agent called what, when |

---

## Tool Landscape Overview

| Tool | Approach | Language | MITM/Proxy | Multi-tenant | Maturity | License |
|---|---|---|---|---|---|---|
| [onecli](https://github.com/onecli/onecli) | HTTP proxy + web dashboard | Rust + TypeScript | Yes (HTTP proxy) | Basic (scoped tokens) | Early/active | Apache-2.0 |
| [agent-creds](https://github.com/dtkav/agent-creds) | Sandbox + macaroon tokens + Envoy | Go | Yes (Envoy + iptables) | No (per-project) | Experimental | MIT |
| [iron-proxy](https://github.com/ironsh/iron-proxy) | Egress firewall + secret swap | Go | Yes (DNS + MITM) | No (single YAML) | Early | (see repo) |
| [botlockbox](https://github.com/trodemaster/botlockbox) | MITM proxy + age-encrypted secrets | Go | Yes (HTTP CONNECT) | No (single sealed config) | Early | (see repo) |

---

## Detailed Tool Comparison

See individual deep-dives:

- [onecli.md](./tools/onecli.md)
- [agent-creds.md](./tools/agent-creds.md)
- [iron-proxy.md](./tools/iron-proxy.md)
- [botlockbox.md](./tools/botlockbox.md)

### Side-by-Side: How Credential Injection Works

```
┌─────────────────────────────────────────────────────────────────┐
│  onecli                                                         │
│                                                                 │
│  Agent ──FAKE_KEY──► Rust Gateway ──REAL_KEY──► Upstream API   │
│                          │                                      │
│                      PostgreSQL + AES-256-GCM store             │
│                      matched by host + path pattern             │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  agent-creds                                                    │
│                                                                 │
│  Mint token (Go CLI)                                            │
│    └──► Agent gets opaque macaroon (host/method/path/ttl)       │
│           │                                                     │
│  Agent ──macaroon──► Envoy (TLS MITM) ──REAL_KEY──► API        │
│                          │                                      │
│                      gRPC Vault validates caveats               │
│                      iptables forces all traffic through        │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  iron-proxy                                                     │
│                                                                 │
│  Agent ──proxy-token──► iron-proxy ──REAL_KEY──► Upstream API  │
│                              │                                  │
│                         YAML config maps tokens → env vars      │
│                         DNS server steers all traffic through   │
│                         nftables blocks bypass attempts         │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│  botlockbox                                                     │
│                                                                 │
│  Agent (http_proxy=localhost:8080, zero credentials)            │
│     └──► BotLockbox MITM ──REAL_KEY──► Upstream API            │
│                    │                                            │
│              age-encrypted secrets in locked memory            │
│              (memguard, PR_SET_DUMPABLE=0, mlockall)           │
└─────────────────────────────────────────────────────────────────┘
```

### Feature Matrix

| Feature | onecli | agent-creds | iron-proxy | botlockbox |
|---|:---:|:---:|:---:|:---:|
| Credential injection at proxy boundary | ✓ | ✓ | ✓ | ✓ |
| Default-deny egress | – | ✓ (iptables) | ✓ (DNS+nftables) | ✓ (allowlist) |
| Structured audit logs | – | – | ✓ (JSON) | ✓ (JSONL) |
| Token/caveat scoping | – | ✓ (macaroons) | – | – |
| TTL / expiring tokens | – | ✓ | – | – |
| Web UI / dashboard | ✓ | – | – | – |
| Multi-agent management | ✓ | – | – | – |
| Memory security (enclaves) | – | – | – | ✓ |
| External vault integration | ✓ (Bitwarden) | – | – | – |
| Docker/container support | ✓ | ✓ | ✓ | ✓ |
| Multi-tenant / team isolation | Partial | – | – | – |
| RBAC / policy engine | – | Partial (caveats) | – | – |
| OAuth / OIDC identity | ✓ (Google OAuth) | – | – | – |
| Kubernetes-native | – | – | – | – |
| Dynamic secrets (auto-rotation) | – | – | – | – |
| Open source | ✓ | ✓ | ✓ | ✓ |

### Where Each Tool Excels

**onecli** — Best UX for getting started. Dashboard makes it easy to see all agents and credentials in one place. The Rust gateway is fast. Google OAuth means teams can log in. However, it's still fairly early-stage for multi-tenant enterprise use; the "team" model is thin.

**agent-creds** — Most sophisticated token security model. Macaroons with caveats are a compelling primitive: you can mint tokens that only work against `api.stripe.com`, only for `GET`, only on `/v1/customers/*`, and only for the next hour. The gVisor + iptables sandbox is serious isolation. Complex to operate.

**iron-proxy** — Cleanest single-binary deployment story. Excellent default-deny enforcement with multiple routing strategies (DNS, DNS+nftables, TPROXY). Structured per-transform JSON audit logging is the most production-ready of the group. No UI, no token model — it's a strict egress firewall.

**botlockbox** — Most security-conscious implementation. The only tool in the group doing hardware-bound key storage (Secure Enclave on Mac), `memguard` locked memory, and response scrubbing. Great for developer workstations and CI/CD. Not designed for multi-agent platforms.

---

## Enterprise Internal Agent Platform: The Hard Problem

None of the four tools fully address the multi-team, multi-agent enterprise scenario. Here's what that problem actually looks like:

### The Reality at Enterprise Scale

```
Platform Team
  ├── Agent Registry (100+ agents across org)
  ├── Credential Store (1000+ API keys, service accounts, OAuth tokens)
  └── Policy Engine (who can use what, with what limits)

Team A (Payments)
  ├── billing-agent      → needs: Stripe API, internal DB
  └── reconcile-agent   → needs: Stripe API (read-only), Snowflake

Team B (Marketing)
  ├── campaign-agent     → needs: Salesforce, HubSpot, SendGrid
  └── analytics-agent   → needs: BigQuery, Amplitude (read-only)

Team C (Engineering)
  ├── claude-code-agent  → needs: GitHub, Jira, Slack
  └── deploy-agent       → needs: AWS, Kubernetes (scoped namespace)
```

### The Core Requirements Not Met by Current Tools

**1. Identity-first, not config-first**  
Current tools require manual configuration mapping "agent X gets credential Y." At enterprise scale, credentials should be issued based on *agent identity* — what team does it belong to, what purpose, what environment (dev/staging/prod)?

**2. Dynamic, short-lived credentials**  
Static API key → proxy token swap is better than nothing, but the proxy token is itself long-lived. The gold standard is dynamic secrets: vault issues a fresh credential per agent invocation, scoped to that session, automatically expires. HashiCorp Vault's dynamic secrets engine does this today.

**3. Team-level namespace isolation**  
Teams should not be able to see or enumerate credentials owned by other teams. Current tools store everything in one flat namespace.

**4. Audit with attribution**  
"Agent X from Team A called Stripe's `/v1/charges` endpoint at 14:32 UTC with token abc123 minted by engineer@company.com" — none of the four tools provide this level of attribution chain.

**5. Policy as code**  
Credential access rules should be version-controlled, reviewable, and testable. OPA (Open Policy Agent) / Cedar are emerging standards here.

**6. Rotation without agent restarts**  
Credentials must be rotatable without downtime. The proxy layer can handle this transparently, but it requires integration with the secret store.

---

## Recommended Architecture

For an enterprise internal agent platform, the right architecture layers these tools with mature infrastructure components:

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 4: POLICY                                            │
│  Open Policy Agent / Cedar                                  │
│  "Can agent X from team A access credential Y in env prod?" │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 3: IDENTITY & SECRET ISSUANCE                        │
│  HashiCorp Vault / AWS Secrets Manager / GCP Secret Mgr     │
│  - SPIFFE/SPIRE for agent workload identity                 │
│  - Dynamic secrets (per-session, auto-expiring)             │
│  - OIDC token exchange for human attribution                │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 2: EGRESS PROXY (credential injection + enforcement)  │
│  iron-proxy or onecli (extended) or custom                  │
│  - Receives per-session proxy tokens from Layer 3           │
│  - Enforces allowlist + injects real credentials            │
│  - Per-team proxy instances OR routing by agent identity    │
│  - Structured audit logs → SIEM                             │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 1: AGENT RUNTIME                                     │
│  Container / k8s pod per agent                              │
│  - Zero real credentials in environment                     │
│  - Holds only: proxy URL + short-lived proxy token          │
│  - Network policy: only egress to proxy allowed             │
└─────────────────────────────────────────────────────────────┘
```

### Concretely: What to Build vs. Buy vs. Adopt

| Component | Approach | Tool |
|---|---|---|
| Agent workload identity | Adopt | SPIFFE/SPIRE or Kubernetes service accounts |
| Dynamic secret issuance | Adopt/Buy | HashiCorp Vault (OSS or Enterprise) |
| Per-team namespace isolation | Configure | Vault namespaces / AWS Secrets Manager paths |
| Egress proxy + injection | Adopt + extend | iron-proxy (add Vault token provider) or onecli (add OIDC/team scoping) |
| Policy engine | Adopt | Open Policy Agent (Rego) or Cedar |
| Audit logging + SIEM | Integrate | Vault audit + proxy logs → Splunk/Elastic/Datadog |
| Agent registry / dashboard | Build or extend | onecli dashboard (extend) or internal portal |

### Why Not Just Vault?

HashiCorp Vault alone solves the secret storage and dynamic issuance problem extremely well. What it doesn't do is sit in the egress path and transparently inject credentials so that agents don't need to know about Vault at all. The proxy layer is additive — it means you can run unmodified agent code (even third-party tools) and still enforce the credential boundary.

The ideal flow:

1. Agent starts → SPIFFE identity issued by SPIRE sidecar
2. Agent contacts Vault → exchanges SPIFFE SVID for short-lived Vault token
3. Agent contacts proxy → exchanges Vault token for proxy session token (scoped to its allowed APIs)
4. Agent makes API calls → proxy validates token, injects real credential, logs call
5. Session ends → proxy token and Vault token both expire automatically

---

## Gaps & Open Questions

- **No tool provides per-request rate limiting** at the credential boundary (prevent an agent from hammering an API).
- **No tool supports MCP (Model Context Protocol) native credential scoping** — there's an emerging need for MCP servers to have their own credential boundaries separate from the agent.
- **Rotation without disruption**: all four tools require credential reconfiguration to rotate; none provide transparent hot-rotation tied to a secret manager TTL.
- **Cross-cloud portability**: most patterns are cloud-specific (AWS IAM, GCP WIF, Azure MI). A portable layer that normalizes across clouds would be valuable.
- **LLM provider attestation**: none of the tools prevent the LLM from *describing* the credential in a response even if the credential was injected transparently at the proxy layer (i.e., the agent got a successful response containing data it shouldn't relay).

---

## Experiments to Run

See [`experiments/`](./experiments/) for detailed plans. High-priority:

1. **[EXP-001]** Deploy iron-proxy + HashiCorp Vault in Docker Compose and validate the token exchange flow
2. **[EXP-002]** Extend iron-proxy config to pull secrets from Vault at startup (vs. static env vars)
3. **[EXP-003]** Run onecli with multiple scoped agent tokens; test what happens when one agent tries to access another agent's credential route
4. **[EXP-004]** Evaluate macaroon caveats (agent-creds) as the token model for a multi-team platform — can you nest caveats (team-level + agent-level)?
5. **[EXP-005]** Benchmark: how much latency does each proxy add to a typical API call?

---

## References

### Tools
- [onecli/onecli](https://github.com/onecli/onecli) — Apache-2.0
- [dtkav/agent-creds](https://github.com/dtkav/agent-creds) — MIT
- [ironsh/iron-proxy](https://github.com/ironsh/iron-proxy)
- [trodemaster/botlockbox](https://github.com/trodemaster/botlockbox)

### Enterprise / Industry
- [1Password Unified Access for AI Agents](https://1password.com/solutions/agentic-ai) (commercial)
- [HashiCorp Vault AI Agent Identity Pattern](https://developer.hashicorp.com/validated-patterns/vault/ai-agent-identity-with-hashicorp-vault)
- [Vault Enterprise 1.21: SPIFFE Auth](https://www.hashicorp.com/en/blog/vault-enterprise-1-21-spiffe-auth-fips-140-3-level-1-compliance-granular-secret-recovery)
- [Secure AI Identity with HashiCorp Vault](https://www.hashicorp.com/en/blog/secure-ai-identity-with-hashicorp-vault)

### Background Reading
- [The 2025 AI Agent Security Landscape](https://www.obsidiansecurity.com/blog/ai-agent-market-landscape)
- [Security for AI Agents](https://www.obsidiansecurity.com/blog/security-for-ai-agents)
- [AI Agent Security in 2026: Enterprise Risks](https://beam.ai/agentic-insights/ai-agent-security-in-2026-the-risks-most-enterprises-still-ignore)
- [Best Practices for AI Agent Security](https://www.glean.com/perspectives/best-practices-for-ai-agent-security-in-2025)

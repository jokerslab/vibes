# Enterprise Agent Credential Management: AWS Bedrock AgentCore Design

**Date:** April 2026  
**Status:** Active design  
**Scope:** How to build a multi-team, enterprise-grade agent credential platform on AgentCore

---

## The Core Insight

AgentCore Gateway is already the MITM proxy the research tools are trying to build — but managed, MCP-native, and wired directly into AWS identity infrastructure. The open-source tools (onecli, iron-proxy, agent-creds, botlockbox) each solved pieces of this problem. AgentCore integrates all of them:

| Research Tool Pattern | AgentCore Equivalent |
|---|---|
| MITM proxy with credential injection | Gateway + outbound auth |
| Token scoping / caveats (agent-creds macaroons) | JWT scopes + FGAC interceptor |
| Default-deny egress (iron-proxy) | Gateway allowlist + VPC egress |
| Encrypted token store (onecli/botlockbox) | AgentCore Token Vault (KMS-backed) |
| Audit logging | CloudWatch + gateway audit trail |
| Team namespace isolation | Per-team gateway or interceptor-enforced |
| Workload identity (SPIFFE) | AgentCore Workload Identity + SLR |

---

## AgentCore Components (Reference)

### Gateway
- MCP-protocol frontend for all agent tool calls
- Inbound auth: Cognito, CUSTOM_JWT, IAM SigV4
- Outbound auth: API Key, OAuth client credentials, OAuth auth code
- One REQUEST interceptor + one RESPONSE interceptor (Lambda)
- `metadataConfiguration`: declarative header/param propagation
- Workload identity auto-created per gateway via Service-Linked Role

### AgentCore Identity
- **Identity Directory**: centralized registry, each agent gets a unique ARN
- **Workload Access Token**: short-lived JWT proving agent identity + user delegation
- **Token Vault**: KMS-encrypted store for OAuth tokens, API keys, client credentials — scoped per agent+user pair
- **Credential Providers**: per-downstream-resource config (OAuth or API key)
- **Agent Authorizer**: controls who/what can invoke an agent

### Interceptors
- Lambda functions invoked on every gateway request/response
- REQUEST: validate, transform, exchange tokens before hitting target
- RESPONSE: filter, transform before returning to agent
- `passRequestHeaders: true` exposes inbound auth headers to interceptor

---

## Files in This Section

- `agentcore-design.md` — this file (overview + component reference)
- `agentcore-architecture.md` — full system diagram + request flow
- `agentcore-interceptor.md` — interceptor design + credential exchange code
- `agentcore-multi-team.md` — team isolation patterns + FGAC
- `agentcore-token-lifecycle.md` — token flow end-to-end

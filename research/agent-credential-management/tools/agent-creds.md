# agent-creds — Deep Dive

**Repo:** https://github.com/dtkav/agent-creds  
**License:** MIT  
**Language:** Go  
**Status:** Experimental / research-grade

---

## What It Is

agent-creds is the most security-theoretically rigorous tool in the group. Its central innovation is using **macaroons** — a Google-developed cryptographic token format — to express fine-grained, delegatable, unforgeable access caveats. It also provides the strongest sandbox isolation via iptables-enforced network interception and optional gVisor container runtime.

The project is explicitly designed around two independent threat vectors most tools ignore:

1. **Credential leakage to LLM providers** — tokens in context windows get sent to OpenAI/Anthropic in plaintext. Solution: agents never see real credentials, only opaque macaroon tokens.
2. **Blast radius from misbehaving agents** — tokens have hard caveat limits that restrict which hosts, methods, paths, and time windows are allowed.

## Architecture

```
┌──────────────────────────────────────────────┐
│  MINT CLI (Go)                               │
│  bin/mint --hosts api.stripe.com             │
│            --methods GET                     │
│            --paths /v1/customers/*           │
│            --valid-for 1h                    │
│  → Produces: opaque macaroon token           │
└──────────────────┬───────────────────────────┘
                   │ (token passed to agent as env var)
┌──────────────────▼───────────────────────────┐
│  SANDBOX CONTAINER (gVisor or runc)          │
│  - iptables NAT: ALL outbound TCP → Envoy   │
│  - Agent code uses macaroon as "API key"     │
│  - Never sees real credentials               │
└──────────────────┬───────────────────────────┘
                   │ (all traffic intercepted)
┌──────────────────▼───────────────────────────┐
│  ENVOY PROXY                                 │
│  - TLS termination (runtime-generated certs) │
│  - SNI-based certificate selection           │
│  - Forwards macaroon to vault for validation │
└──────────────────┬───────────────────────────┘
                   │ (gRPC validate + inject)
┌──────────────────▼───────────────────────────┐
│  VAULT SERVICE (gRPC)                        │
│  - Verifies macaroon signature               │
│  - Checks all caveats (host/method/path/TTL) │
│  - Returns real credential for injection     │
│  - Rejects: 401 (invalid), 403 (caveat fail) │
└──────────────────┬───────────────────────────┘
                   │
              Upstream API
```

## Macaroon Caveats: Why They Matter

Macaroons support *attenuation* — you can take an existing token and add restrictions, but you can never remove restrictions. This enables a delegation pattern:

```
Platform issues root macaroon (any host, any method)
  └── Team A attenuates: restrict to stripe.com
        └── Agent attenuates: restrict to GET only, 1h TTL
```

Each level can only restrict further, never expand. This is cryptographically enforced — you can't forge a less-restricted version.

For an enterprise platform, this is a compelling primitive: a central platform team issues root credentials, team leads mint team-scoped tokens, and agents receive session-scoped tokens derived from those.

## Network Isolation

agent-creds uses iptables NAT rules to force ALL outbound TCP traffic through the Envoy proxy:

```
-A OUTPUT -p tcp --dport 443 -j REDIRECT --to-ports 8443
```

This is stronger than a simple proxy configuration: even if the agent ignores the `http_proxy` env var, its traffic still gets intercepted. Hardcoded IPs are also blocked because the iptables rules catch raw socket connections too.

## Additional Features

**Browser / OAuth support**: When sandboxed code needs to do an OAuth flow, it can open URLs on the host browser via `xdg-open`, with callback routing back into the sandbox.

**Chrome DevTools Protocol**: Sandboxed code can control host Chrome instances for automation, with an allowlist restricting which tabs are accessible (by URL or title pattern).

**Hot reload**: Edit `agent-creds.toml` to add/remove upstream domains and apply without restarting.

## Strengths
- Most sophisticated token security model (macaroons + caveats)
- iptables-enforced network interception (strongest isolation)
- gVisor support for additional container-level isolation
- TTL-based token expiration built in
- Delegation model (attenuation) works for team hierarchy

## Weaknesses
- No web UI, no dashboard
- No multi-tenant credential storage — one vault per deployment
- Complex setup (gVisor, iptables, Envoy, Go toolchain)
- Research/experimental maturity — not production-hardened
- Each team would need their own deployment instance

## Enterprise Fit

**Score: 6/10**  
The macaroon model is the most promising credential scoping primitive of any tool here. The attenuation/delegation chain maps well to platform → team → agent hierarchy. But it needs: centralized credential storage, team namespacing, a dashboard/API, and significantly more operational tooling before it's enterprise-ready.

## Quick Start

```bash
export MACAROON_SIGNING_KEY=$(openssl rand -base64 32)
make up           # starts vault service
adev console      # launches sandbox
# inside sandbox:
bin/mint --hosts api.stripe.com --methods GET --valid-for 1h
```

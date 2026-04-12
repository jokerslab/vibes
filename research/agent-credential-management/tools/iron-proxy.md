# iron-proxy — Deep Dive

**Repo:** https://github.com/ironsh/iron-proxy  
**Language:** Go  
**Status:** Early / active

---

## What It Is

iron-proxy is the most production-operationally focused tool of the group. It's a single-binary egress firewall with built-in secret injection, multiple traffic interception strategies, and the best structured logging. It prioritizes simplicity of deployment and operational clarity over token sophistication.

The framing is explicitly around "default-deny at the network boundary" — which means the secure state is off (nothing gets out) and you explicitly opt in per domain. This is the right enterprise security posture.

## Architecture

```
Container/Agent
    │
    ├── DNS query → iron-proxy DNS server
    │                      │ (resolves to proxy IP)
    │                      ▼
    └──► iron-proxy HTTP/HTTPS listener
              │
         Transform pipeline (ordered):
              │
         [1] allowlist: is this host/CIDR permitted?
              │  NO → 403 + audit log
              │  YES ↓
         [2] secrets: scan headers/params for proxy tokens
              │  token found → swap for real credential from env
              │  no token → pass through (or reject if require:true)
         [3] annotate: capture headers to audit log
              │
         Upstream API (with real credential injected)
```

## Traffic Routing Strategies

iron-proxy offers three progressively stronger enforcement modes:

### 1. DNS-Based (Simple)
Point container DNS at iron-proxy. All DNS lookups resolve to the proxy IP.  
**Weakness**: Agent can bypass by using a hardcoded IP instead of a hostname.

### 2. DNS + nftables Firewall (Standard)
DNS steers traffic AND nftables rules block any connection that doesn't go through the proxy IP.  
**Prevents**: Hardcoded-IP bypass attempts.  
**Requires**: nftables in the host/container runtime.

### 3. TPROXY (Strongest)
Kernel-level transparent interception via nftables TPROXY rules. Catches all TCP traffic regardless of how the agent initiates it.  
**Requires**: `IP_TRANSPARENT` socket option and kernel policy routing.  
**Best for**: Fully untrusted workloads where you can't assume proxy env var compliance.

## Secret Injection

Configuration-driven via YAML:

```yaml
transforms:
  - type: secrets
    rules:
      - hosts: ["api.openai.com"]
        header: "Authorization"
        token: "proxy-openai-abc123"
        secret: "OPENAI_API_KEY"   # env var on proxy container
        require: true              # reject requests to this host without the token
```

The proxy container holds real credentials in environment variables. Sandbox/agent receives only the proxy token. At egress, the swap happens transparently.

The `require: true` flag is important: it means even if an attacker somehow obtained a different credential, requests to `api.openai.com` without the proxy token are rejected — the proxy enforces that only token-based access to that host is allowed.

## Audit Logging

Per-transform structured JSON logs are the best in class among these tools:

```json
{
  "ts": "2026-04-12T14:32:01Z",
  "host": "api.openai.com",
  "method": "POST",
  "path": "/v1/chat/completions",
  "transform": "secrets",
  "action": "injected",
  "secret_name": "OPENAI_API_KEY",
  "token": "proxy-openai-abc123"
}
```

Note: secret *names* are logged, not values. This is correct behavior.

## Configuration Example

```yaml
dns:
  listen: "0.0.0.0:53"
  proxy_ip: "10.0.0.1"

proxy:
  http_listen: "0.0.0.0:8080"
  https_listen: "0.0.0.0:8443"

tls:
  ca_cert: "/etc/iron-proxy/ca.crt"
  ca_key: "/etc/iron-proxy/ca.key"

transforms:
  - type: allowlist
    warn: false          # true = observe mode, false = enforce
    rules:
      - host: "api.openai.com"
      - host: "api.stripe.com"
      - cidr: "10.0.0.0/8"

  - type: secrets
    rules:
      - hosts: ["api.openai.com"]
        header: "Authorization"
        token: "proxy-openai-abc123"
        secret: "OPENAI_API_KEY"
        require: true

  - type: annotate
    rules:
      - host: "*.stripe.com"
        headers: ["stripe-idempotency-key", "stripe-version"]
```

## Warn Mode

Setting `warn: true` on the allowlist transform logs violations without blocking. This is excellent for gradual rollout: deploy in warn mode, observe what your agents are calling, then flip to enforce mode once you've built the allowlist.

## Strengths
- Single binary, minimal dependencies
- Best default-deny egress enforcement (three strategies)
- Best structured audit logging
- Warn mode for safe rollout
- WebSocket + SSE support
- Clean YAML config model
- Response body inspection possible

## Weaknesses
- No web UI
- No token model / expiration (long-lived proxy tokens in YAML)
- Secrets stored as env vars on proxy (no Vault integration)
- No multi-tenancy or team isolation
- No RBAC / policy engine

## Enterprise Fit

**Score: 6/10**  
The best operational foundation of the four tools. Default-deny with three enforcement modes, per-transform audit logging, and single-binary simplicity make it the most production-deployable today. What it lacks is dynamic secret issuance (Vault integration), a token expiration model, and multi-tenant namespacing. It's the right egress proxy layer to build on.

## Quick Start

```bash
cd examples/docker-compose
docker compose up
docker compose logs proxy   # watch JSON audit logs
```

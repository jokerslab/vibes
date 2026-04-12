# onecli — Deep Dive

**Repo:** https://github.com/onecli/onecli  
**License:** Apache-2.0  
**Language:** TypeScript (61%), Rust (36.5%)  
**Status:** Active, early-stage

---

## What It Is

onecli is the most "product-like" of the four tools surveyed. It ships a full web dashboard alongside the proxy, making it the only option with a UI for managing agents, credentials, and access. It's the closest thing in this space to a self-hosted credential vault purpose-built for AI agents.

## Architecture

```
Agent (FAKE_KEY) ──HTTP──► Rust Gateway (port 10255)
                                  │
                          Request matching
                          (host + path pattern)
                                  │
                          PostgreSQL / API (port 10254)
                                  │
                          AES-256-GCM decrypt
                                  │
                          Inject REAL_KEY as header
                                  │
                         ──HTTP──► Upstream API
```

The Rust gateway is stateless between the secret store; it queries the Node.js API on each request to resolve credentials. This means the dashboard and gateway are decoupled — you can update credentials without restarting the gateway.

## How Credential Injection Works

1. Operator creates a "credential" in the dashboard: maps a host pattern (e.g., `api.openai.com/*`) to an encrypted API key.
2. Operator creates an "agent" in the dashboard, assigns it access to specific credentials. The dashboard generates a scoped access token for the agent.
3. Agent is configured with: `HTTP_PROXY=http://<agent-token>@localhost:10255` and uses a placeholder value like `FAKE_KEY` as the API key.
4. When the agent calls `api.openai.com`, the gateway:
   - Authenticates the agent via the `Proxy-Authorization` header (bearer token)
   - Looks up which credentials this agent is allowed to use for this host+path
   - Decrypts the real credential from AES-256-GCM storage
   - Replaces the placeholder value in the request with the real credential
   - Forwards the request upstream

## Secret Storage

- Credentials stored encrypted in PostgreSQL using AES-256-GCM
- Decryption happens only at request time, in memory
- Optional Bitwarden integration: real secrets never stored in onecli's DB at all — they're fetched from Bitwarden vault on demand

## Authentication

Two modes:
- **Single-user (no login)**: local deployment, no auth on dashboard
- **Google OAuth**: team-friendly, dashboard login required

## Multi-Tenancy Assessment

onecli has basic multi-agent support (each agent gets a scoped proxy token), but it's single-namespace — all credentials and agents are visible to any dashboard admin. There's no concept of "team A can't see team B's credentials."

For an enterprise deployment, this is the gap that would need to be extended.

## Strengths
- Only tool with a dashboard
- Bitwarden integration for externalizing secret storage
- Fast Rust gateway
- Docker Compose quick start
- Apache-2.0 license (enterprise-friendly)
- Scoped per-agent proxy tokens

## Weaknesses
- Single namespace (no team isolation)
- No token expiration / TTL
- No default-deny egress enforcement
- No structured audit logging
- No native Vault/AWS SM integration
- Early stage, limited production hardening docs

## Enterprise Fit

**Score: 5/10**  
Good starting point, best UX for small teams. Needs: team namespacing, Vault integration for dynamic secrets, audit logging, and token TTLs before it's ready for multi-team enterprise use.

## Quick Start

```bash
curl -fsSL https://onecli.sh/install | sh
# or
git clone https://github.com/onecli/onecli.git
cd onecli
docker compose -f docker/docker-compose.yml up -d --wait
# Dashboard: http://localhost:10254
# Gateway:   http://localhost:10255
```

# EXP-001: iron-proxy + HashiCorp Vault Integration

**Status:** Planned  
**Goal:** Validate iron-proxy as egress layer with Vault providing dynamic secret injection (instead of static env vars)

---

## Hypothesis

iron-proxy today reads real secrets from environment variables on the proxy container. If we can hook the secret resolution step to call Vault's API instead, we get:
- Dynamic, auto-rotating credentials
- Centralized audit trail in Vault
- No real credentials in any container environment

## Setup

```yaml
# docker-compose.yml
services:
  vault:
    image: hashicorp/vault:latest
    ports: ["8200:8200"]
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: "dev-root-token"
    command: server -dev

  iron-proxy:
    image: ironsh/iron-proxy
    environment:
      VAULT_ADDR: http://vault:8200
      VAULT_TOKEN: dev-root-token
    volumes:
      - ./config.yaml:/etc/iron-proxy/config.yaml

  agent:
    image: curlimages/curl
    environment:
      http_proxy: http://iron-proxy:8080
      https_proxy: http://iron-proxy:8443
    dns: iron-proxy  # route DNS through proxy
```

## Test Cases

1. Agent calls `api.openai.com` with proxy token → proxy fetches key from Vault → injects → succeeds
2. Agent calls `api.openai.com` with wrong proxy token → 403
3. Agent calls an un-allowlisted host → 403
4. Rotate the secret in Vault → next request uses new key without proxy restart
5. Vault is down → proxy behavior: fail open or fail closed?

## Expected Outcome

- Confirm Vault integration is possible with current iron-proxy architecture (may require fork)
- Measure latency overhead of Vault lookup per request vs. cached env var
- Identify whether iron-proxy needs a Vault-aware secret provider plugin point

## Notes

iron-proxy currently reads secrets from env vars at config parse time. Adding Vault integration likely requires:
- A `vault://secret/path/key` syntax in the secret config
- A Vault client initialized at proxy startup
- Per-request or cached (with TTL) Vault reads

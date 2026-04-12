# botlockbox — Deep Dive

**Repo:** https://github.com/trodemaster/botlockbox  
**Language:** Go  
**Status:** Early / active

---

## What It Is

botlockbox is the most security-hardened tool of the group at the *process level*. Where the others focus on network-layer credential protection, botlockbox adds OS-level memory protections that prevent even a root-privileged process in the same container from reading the real credentials. It's designed specifically for scenarios where the agent might have significant system access (root shell) and where the threat model includes memory dumps, swap files, and core dumps.

The primary use cases are developer workstations (Mac with Secure Enclave), GitHub Actions CI/CD, and Docker-based MCP servers.

## Architecture

```
secrets.age (age-encrypted on disk)
    │
    ▼ (at startup, decrypt with hardware/ephemeral key)
    │
BotLockbox Process (privileged)
    ├── memguard encrypted enclave (secrets locked in memory)
    ├── PR_SET_DUMPABLE=0 (disables core dumps)
    ├── mlockall() (prevents secret pages from swapping to disk)
    ├── Ephemeral in-memory ECDSA CA (never written to disk)
    └── HTTP CONNECT proxy (port 8080)
              │
         per-request:
         ├── validate host against sealed allowlist
         ├── decrypt relevant secret from enclave
         ├── inject into outbound request headers
         ├── forward to upstream
         └── scrub response (redact credential patterns)

Agent Process (unprivileged)
    └── http_proxy=http://localhost:8080
    └── zero real credentials in environment
```

## Deployment Modes

### 1. Mac with Secure Enclave

The private key for decrypting `secrets.age` is stored in the Mac Secure Enclave via `age-plugin-se`. This hardware-binding means:
- The key can't be exported
- Decryption requires the physical machine
- No Touch ID prompt (background agent use)
- Runs as a launchd user-session agent (starts at login)

This is the strongest key protection available on consumer hardware.

### 2. GitHub Actions (Ephemeral)

For CI/CD:
- A fresh keypair is generated per workflow run
- The private key is piped via stdin — it never touches disk
- After the run, the key is gone (no persistent secrets)
- Runs as an unprivileged sidecar alongside agent steps

### 3. MCP Containers (Docker Compose)

For MCP server deployments:
- CA cert is bind-mounted into containers
- Containers proxy through `host.docker.internal:8080`
- Each container gets zero real credentials

## Memory Security Details

This is where botlockbox is unique among the tools surveyed:

```
memguard encrypted enclaves
  - Secrets stored in encrypted memory regions
  - Guard pages trap any out-of-bounds access
  - GC can't copy encrypted data to new allocations
  - mlockall() prevents swapping to disk

PR_SET_DUMPABLE=0
  - Core dumps disabled (no /proc/<pid>/mem access)
  - Even root processes can't ptrace the proxy

Ephemeral ECDSA CA
  - Never written to disk
  - Generated fresh at each startup
  - Leaf certs generated per SNI hostname, cached in LRU
```

## Credential Configuration

```yaml
# secrets.yaml (encrypted with age before deployment)
secrets:
  openai_key: "sk-real-key-here"
  stripe_key: "sk-live-real-key"

allowlist:
  - host: "api.openai.com"
    inject:
      - header: "Authorization"
        value: "Bearer {{secrets.openai_key}}"
  - host: "api.stripe.com"
    inject:
      - header: "Authorization"
        value: "Bearer {{secrets.stripe_key}}"
```

The config is sealed with `age` before deployment. botlockbox validates the config at startup and exits hard if tampering is detected.

## Response Scrubbing

botlockbox actively scans API responses for known credential patterns and redacts them before returning to the agent. This addresses a subtle threat: an API might echo back your Authorization header in an error response, which the agent could then relay to the LLM.

## Hot Reload

```bash
botlockbox reload --pidfile /var/run/botlockbox.pid
```

Zero dropped connections — the proxy drains existing requests before applying the new config.

## Strengths
- Best-in-class process memory security (memguard, mlockall, PR_SET_DUMPABLE)
- Hardware key storage (Mac Secure Enclave)
- Response scrubbing (prevents credential echo)
- Ephemeral CA never touches disk
- Good CI/CD story (GitHub Actions ephemeral mode)
- JSONL structured audit logs (secret names only)

## Weaknesses
- No web UI
- No multi-tenancy (single sealed config per instance)
- Designed for single-machine deployments
- No token model / delegation
- No native Vault/AWS SM integration
- Mac Secure Enclave feature is platform-specific

## Enterprise Fit

**Score: 4/10** for platform-level use, but **9/10** for individual developer workstation or CI/CD job security.  
The memory protection story is excellent and largely absent from the other tools. For an enterprise platform, the relevant techniques to adopt are: separate-process privilege separation, memguard-style locked memory for the proxy's copy of secrets, and response scrubbing. But botlockbox itself is single-tenant by design.

## Quick Start

```bash
# Encrypt your secrets
age-keygen -o key.txt
age -r $(cat key.txt | grep "public key" | awk '{print $4}') secrets.yaml > secrets.age

# Run proxy (private key via stdin for ephemeral mode)
cat key.txt | botlockbox serve --secrets secrets.age

# Agent
HTTP_PROXY=http://localhost:8080 your-agent
```

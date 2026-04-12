# EXP-003: onecli Multi-Agent Isolation Boundary Test

**Status:** Planned  
**Goal:** Map the actual isolation boundaries of onecli's multi-agent model and identify gaps

---

## Hypothesis

onecli issues scoped proxy tokens per agent. The question is: what exactly does "scoped" mean? Can Agent A use Agent B's proxy token? Can Agent A enumerate Agent B's credentials via the API?

## Test Setup

```bash
docker compose -f docker/docker-compose.yml up -d --wait
# Create two agents: payments-agent, marketing-agent
# Assign: payments-agent → stripe creds
#         marketing-agent → sendgrid creds
```

## Test Cases

1. **Token isolation**: Use payments-agent's proxy token to call SendGrid (should fail — not in that agent's allowed routes)
2. **Token reuse**: Use marketing-agent's token on the proxy connection for a Stripe call — does the gateway catch this?
3. **API enumeration**: With payments-agent's token, can you call the onecli management API to list all agents and their credentials?
4. **Dashboard access**: Is there any per-agent dashboard view, or is the dashboard all-or-nothing?

## Expected Findings

Likely finding: token scoping is enforced at the gateway (correct), but the dashboard is flat — any dashboard admin sees everything. This is the key gap for enterprise team isolation.

## Remediation Path

If the dashboard is flat, the fix requires:
- User accounts with team membership
- Credential visibility filtered by team membership
- Separate API namespaces per team (or row-level security in PostgreSQL)

# EXP-005: AgentCore REQUEST Interceptor — Credential Exchange

**Status:** Planned  
**Goal:** Validate the interceptor-based credential exchange pattern end-to-end

## Setup

```bash
# 1. Deploy interceptor Lambda (code in enterprise/agentcore-interceptor.md)
# 2. Store a test secret in Secrets Manager
aws secretsmanager create-secret \
  --name "teams/payments/dev/stripe-api-key" \
  --secret-string '{"api_key":"sk-test-abc123"}'

# 3. Create gateway with interceptor
python create_gateway_with_interceptor.py

# 4. Create a test agent identity
aws bedrock-agentcore create-workload-identity \
  --name "billing-agent" \
  --team "payments"

# 5. Get a workload access token
aws bedrock-agentcore get-workload-access-token \
  --workload-identity-id billing-agent
```

## Test Cases

1. **Happy path**: billing-agent calls stripe tool → interceptor injects real key → success
2. **Wrong team**: marketing-agent calls stripe tool → interceptor denies (team not in TOOL_ALLOWED_TEAMS)
3. **Wrong env**: billing-agent calls prod-only tool in dev env → interceptor denies
4. **Expired token**: replay an expired workload token → interceptor rejects (JWTError)
5. **Missing secret**: tool with no Secrets Manager entry → interceptor passes through (gateway outbound auth handles it)

## What to Measure

- End-to-end latency with interceptor vs. without
- Secrets Manager call latency (cold vs. warm)
- Whether to add a short-lived cache (e.g., 30s SSM parameter cache) for high-frequency tools
- CloudWatch log structure confirms audit trail completeness

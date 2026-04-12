# EXP-006: AgentCore Multi-Team Isolation Validation

**Status:** Planned  
**Goal:** Confirm that per-team gateway IAM policies prevent cross-team access at the AWS API level

## Setup

```bash
# Two team gateways, two agent identities
payments_gateway_id=$(create_gateway "payments-gateway" "payments-interceptor-lambda")
marketing_gateway_id=$(create_gateway "marketing-gateway" "marketing-interceptor-lambda")

payments_agent_role="arn:aws:iam::123:role/payments-billing-agent-role"
marketing_agent_role="arn:aws:iam::123:role/marketing-campaign-agent-role"
```

## IAM Policy: Payments Agent

```json
{
  "Effect": "Allow",
  "Action": "bedrock-agentcore:InvokeGateway",
  "Resource": "arn:aws:bedrock-agentcore:us-east-1:123:gateway/payments-gateway"
}
```

## IAM Policy: Marketing Agent

```json
{
  "Effect": "Allow",
  "Action": "bedrock-agentcore:InvokeGateway",
  "Resource": "arn:aws:bedrock-agentcore:us-east-1:123:gateway/marketing-gateway"
}
```

## Test Cases

1. **Payments agent → payments gateway → stripe tool**: should succeed
2. **Payments agent → marketing gateway**: should fail with IAM AccessDenied (before interceptor runs)
3. **Marketing agent → marketing gateway → sendgrid tool**: should succeed
4. **Forge workload token**: manually craft JWT claiming team=payments, call marketing gateway → interceptor rejects (signature invalid)
5. **Secrets Manager cross-team read**: payments interceptor Lambda tries `GetSecretValue` on `teams/marketing/*` → IAM denies

## Key Assertions

- Cross-team gateway access is blocked at IAM, not just application logic
- Forged tokens are rejected by JWKS signature validation
- Secrets Manager IAM policy is the hard boundary for credential access
- CloudWatch logs show clean attribution chain for every call

# AgentCore: Multi-Team Isolation Patterns

Two valid approaches. The right choice depends on team count and compliance requirements.

---

## Option A: Per-Team Gateway (Stronger Isolation)

One AgentCore Gateway per team. Each gateway has its own interceptor, its own target set, and its own outbound auth configuration.

```
Platform Team
  └── platform-gateway (admin tools, cross-team observability)

Payments Team
  └── payments-gateway
        ├── REQUEST interceptor: payments-credential-interceptor
        ├── Targets: stripe-lambda, internal-db-mcp
        └── Outbound auth: stripe API key (stored in payments Token Vault)

Marketing Team
  └── marketing-gateway
        ├── REQUEST interceptor: marketing-credential-interceptor
        ├── Targets: sendgrid-lambda, salesforce-mcp
        └── Outbound auth: sendgrid/salesforce keys

Engineering Team
  └── engineering-gateway
        ├── REQUEST interceptor: engineering-credential-interceptor
        ├── Targets: github-lambda, jira-mcp
        └── Outbound auth: GitHub token, Jira API key
```

**Enforcement**: Agents are deployed into AgentCore Runtime with a specific gateway URL. The Runtime's IAM policy allows invocation of only their team's gateway — not others.

```json
{
  "Effect": "Allow",
  "Action": "bedrock-agentcore:InvokeGateway",
  "Resource": "arn:aws:bedrock-agentcore:us-east-1:123:gateway/payments-gateway"
}
```

A payments agent cannot call the marketing gateway — IAM denies it at the API level before any interceptor runs.

**Pros:** Hard isolation boundary, simpler interceptor logic per team, blast radius fully contained  
**Cons:** More infra to manage, shared tools need to be registered in multiple gateways

---

## Option B: Unified Gateway with Interceptor-Enforced Isolation

One gateway, all teams. The REQUEST interceptor enforces team boundaries based on the agent's workload identity token.

```
enterprise-platform-gateway
  ├── REQUEST interceptor: platform-credential-interceptor (enforces all team policies)
  ├── RESPONSE interceptor: tool-catalog-filter (filters tool discovery per team)
  └── Targets: all tools registered, visibility gated by interceptor
```

**Interceptor isolation logic:**

```python
# Tool registry: which team owns each tool
TOOL_OWNERSHIP = {
    "stripe___createCharge":    "payments",
    "sendgrid___sendEmail":     "marketing",
    "github___createPR":        "engineering",
    # Shared tools explicitly listed per allowed team
    "slack___postMessage":      ["payments", "marketing", "engineering", "platform"],
}

def check_team_access(tool_name, agent_team):
    owner = TOOL_OWNERSHIP.get(tool_name)
    if owner is None:
        return False  # unknown tool: deny
    if isinstance(owner, list):
        return agent_team in owner
    return agent_team == owner or agent_team == "platform"
```

**RESPONSE interceptor for tool discovery:**

```python
def filter_tools_for_team(tools_list, agent_team):
    """Remove tools the agent's team is not allowed to see."""
    return [
        t for t in tools_list
        if is_tool_visible(t['name'], agent_team)
    ]
```

**Pros:** Single pane of glass, shared tools easier to manage, one interceptor to update  
**Cons:** More complex interceptor, single point of failure, requires careful policy management

---

## Recommended Hybrid: Team Gateways + Shared Platform Gateway

```
shared-platform-gateway     ← slack, jira, observability tools (all teams)
payments-gateway            ← stripe, internal DB
marketing-gateway           ← sendgrid, salesforce, hubspot
engineering-gateway         ← github, AWS deployment tools
```

Agents are configured with both their team gateway and the shared platform gateway URL.

---

## Cognito Scope Mapping for FGAC

Each team's agents get a Cognito client with pre-approved scopes:

```
Resource Server: enterprise-tools

Scopes:
  enterprise-tools/payments-gateway          # full payments gateway access
  enterprise-tools/payments-gateway:read     # read-only payments
  enterprise-tools/shared-slack              # slack access
  enterprise-tools/shared-jira              # jira access
  enterprise-tools/engineering-github        # github access
```

The RESPONSE interceptor on `tools/list` filters the tool catalog:

```python
def lambda_handler(event, context):
    body = event['gatewayRequest']['body']
    if body.get('method') != 'tools/list':
        return {"interceptorOutputVersion": "1.0"}

    # Decode token, get scopes
    token = event['gatewayRequest']['headers']['Authorization'].removeprefix('Bearer ')
    claims = validate_token(token)
    scopes = set(claims.get('scope', '').split())

    # Filter response tools
    response_body = event['gatewayResponse']['body']
    all_tools = response_body['result']['tools']
    visible_tools = [
        t for t in all_tools
        if any(s in scopes for s in get_required_scopes(t['name']))
    ]
    response_body['result']['tools'] = visible_tools

    return {
        "interceptorOutputVersion": "1.0",
        "transformedGatewayResponse": {
            "statusCode": 200,
            "body": response_body
        }
    }
```

---

## Secret Namespace Design in AWS Secrets Manager

```
secret/
  teams/
    payments/
      dev/
        stripe-api-key       {"api_key": "sk-test-..."}
        internal-db-password {"password": "..."}
      staging/
        stripe-api-key       {"api_key": "sk-test-..."}
      prod/
        stripe-api-key       {"api_key": "sk-live-..."}  ← restricted IAM policy
    marketing/
      dev/
        sendgrid-api-key
      prod/
        sendgrid-api-key
  shared/
    slack-bot-token          ← all teams can read
    datadog-api-key          ← platform team only
```

IAM policy for payments interceptor Lambda:

```json
{
  "Effect": "Allow",
  "Action": "secretsmanager:GetSecretValue",
  "Resource": "arn:aws:secretsmanager:us-east-1:123:secret:teams/payments/*"
}
```

The payments interceptor Lambda physically cannot read marketing secrets — IAM enforces it, not just application logic.

# AgentCore: Full System Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  ENTERPRISE AGENT PLATFORM                                          │
│                                                                     │
│  ┌─────────────┐    workload     ┌──────────────────────────────┐  │
│  │  AgentCore  │    token        │   AgentCore Gateway          │  │
│  │  Runtime    │────────────────►│   (MCP frontend)             │  │
│  │  (agent     │                 │                              │  │
│  │   process)  │                 │   Inbound Auth:              │  │
│  └─────────────┘                 │   Cognito / CUSTOM_JWT       │  │
│         ▲                        │                              │  │
│         │                        │   ┌──────────────────────┐   │  │
│  ┌──────┴──────┐                 │   │ REQUEST Interceptor  │   │  │
│  │  AgentCore  │                 │   │ Lambda               │   │  │
│  │  Identity   │◄────────────────│   │ - validate token     │   │  │
│  │             │  token exchange  │   │ - exchange creds     │   │  │
│  │  Token Vault│                 │   │ - enforce FGAC       │   │  │
│  │  Workload   │                 │   └──────────┬───────────┘   │  │
│  │  Identity   │                 │              │               │  │
│  └─────────────┘                 │   Outbound Auth:             │  │
│                                  │   (injected credential)      │  │
│  ┌─────────────┐                 │              │               │  │
│  │  AWS        │◄────────────────│   ┌──────────▼───────────┐   │  │
│  │  Secrets    │  secret lookup   │   │ Target               │   │  │
│  │  Manager    │                 │   │ Lambda / REST API /  │   │  │
│  └─────────────┘                 │   │ MCP Server           │   │  │
│                                  │   └──────────────────────┘   │  │
│                                  └──────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## Full Request Flow (Step by Step)

### Phase 1 — Agent Startup & Identity

```
1. AgentCore Runtime starts agent container
   └── Service-Linked Role automatically assigned

2. Agent calls AgentCore Identity: GetWorkloadAccessToken
   Request:  { agentIdentityArn, userToken (optional) }
   Response: { workloadAccessToken (JWT, 1h TTL) }

   Workload token claims:
   {
     "sub": "arn:aws:bedrock-agentcore:us-east-1:123:agent/payments/billing-agent",
     "team": "payments",
     "env":  "prod",
     "iat": 1744000000,
     "exp": 1744003600
   }
```

### Phase 2 — Tool Call Through Gateway

```
3. Agent calls Gateway (MCP tools/call)
   POST https://{gateway-id}.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp
   Authorization: Bearer {workloadAccessToken}
   x-tenant-id: payments
   x-agent-id:  billing-agent
   x-env:       prod

   Body: {
     "jsonrpc": "2.0",
     "method": "tools/call",
     "params": {
       "name": "stripe___createCharge",
       "arguments": { "amount": 1000, "currency": "usd" }
     }
   }
```

### Phase 3 — REQUEST Interceptor (Credential Exchange)

```
4. Gateway invokes REQUEST interceptor Lambda
   Input: {
     "interceptorInputVersion": "1.0",
     "gatewayRequest": {
       "headers": { "Authorization": "Bearer {workloadAccessToken}" },
       "body": { "method": "tools/call", "params": { "name": "stripe___createCharge" } }
     }
   }

5. Interceptor Lambda:
   a. Validates workload token (JWKS from AgentCore Identity endpoint)
   b. Extracts: team=payments, agent=billing-agent, env=prod
   c. Checks FGAC: does billing-agent have scope for stripe___createCharge?
   d. Fetches real Stripe key:
      - Option A: AgentCore Token Vault (GetCredential for this agent+target)
      - Option B: AWS Secrets Manager (secret/payments/prod/stripe-api-key)
   e. Returns transformedGatewayRequest with real credential injected
```

### Phase 4 — Outbound to Target

```
6. Gateway forwards to target with injected credential
   - Real Stripe API key in Authorization header
   - Agent never saw the real key
   - Gateway's outbound auth layer handles TLS

7. Target (Lambda or Stripe API) processes request
   - Sees real credential
   - Can also see propagated headers (x-tenant-id, x-agent-id) for its own audit
```

### Phase 5 — RESPONSE Interceptor

```
8. Gateway invokes RESPONSE interceptor (optional)
   - Filter sensitive data from response
   - Add audit metadata to response headers
   - Enforce response-level access controls

9. Response returned to agent
   - Agent receives result, never real credential
```

## Gateway Header Propagation

Headers configured in `metadataConfiguration.allowedRequestHeaders` are forwarded to targets:

```python
metadataConfiguration={
    "allowedRequestHeaders": [
        "x-tenant-id",     # team isolation
        "x-agent-id",      # attribution
        "x-env",           # environment routing
        "x-correlation-id" # distributed tracing
    ],
    "allowedResponseHeaders": ["x-request-id"],
    "allowedQueryParameters": []
}
```

Target Lambda receives them via:
```python
headers = context.client_context.custom['bedrockAgentCorePropagatedHeaders']
tenant_id = headers.get('x-tenant-id')
agent_id  = headers.get('x-agent-id')
```

## Network Isolation (VPC Egress)

For targets inside a VPC or requiring strict egress control:

```
AgentCore Gateway
    └── VPC Egress configuration
        └── PrivateLink / VPC endpoint → target Lambda or internal service
            (no traffic traverses public internet for internal tools)
```

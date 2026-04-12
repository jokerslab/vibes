# AgentCore: REQUEST Interceptor — Credential Exchange Design

The REQUEST interceptor Lambda is the heart of the credential management system.
It receives every tool call before it hits a target, and is responsible for:
1. Validating the agent's workload identity token
2. Enforcing fine-grained access control
3. Fetching the real credential from Token Vault or Secrets Manager
4. Injecting it into the outbound request

## Interceptor Event Structure

### Input (from Gateway)
```json
{
  "interceptorInputVersion": "1.0",
  "rawGatewayRequest": "<base64>",
  "gatewayRequest": {
    "path": "/mcp",
    "httpMethod": "POST",
    "headers": {
      "Authorization": "Bearer eyJ...(workload access token)",
      "x-tenant-id": "payments",
      "x-agent-id": "billing-agent",
      "x-env": "prod"
    },
    "body": {
      "jsonrpc": "2.0",
      "id": "req-123",
      "method": "tools/call",
      "params": {
        "name": "stripe___createCharge",
        "arguments": { "amount": 1000, "currency": "usd" }
      }
    }
  }
}
```

### Output — Pass Through (with injected credential)
```json
{
  "interceptorOutputVersion": "1.0",
  "transformedGatewayRequest": {
    "headers": {
      "Authorization": "Bearer sk-live-real-stripe-key",
      "x-tenant-id": "payments",
      "x-agent-id": "billing-agent"
    },
    "body": { "...same body..." }
  }
}
```

### Output — Deny (early return, target never called)
```json
{
  "interceptorOutputVersion": "1.0",
  "transformedGatewayResponse": {
    "statusCode": 200,
    "body": {
      "jsonrpc": "2.0",
      "id": "req-123",
      "error": {
        "code": -32001,
        "message": "Access denied: billing-agent does not have scope for stripe___createCharge in prod"
      }
    }
  }
}
```

## Interceptor Lambda Implementation

```python
import json
import boto3
import logging
from jose import jwt, JWTError
import urllib.request

logger = logging.getLogger()
logger.setLevel(logging.INFO)

secretsmanager = boto3.client('secretsmanager')
bedrock_identity = boto3.client('bedrock-agentcore')

# Tool → secret mapping: which secret does each tool need?
TOOL_CREDENTIAL_MAP = {
    "stripe___createCharge":    "secret/{team}/{env}/stripe-api-key",
    "stripe___listCharges":     "secret/{team}/{env}/stripe-api-key",
    "sendgrid___sendEmail":     "secret/{team}/{env}/sendgrid-api-key",
    "github___createPR":        "secret/{team}/{env}/github-token",
}

# Tool → allowed teams: FGAC policy
TOOL_ALLOWED_TEAMS = {
    "stripe___createCharge":    ["payments"],
    "stripe___listCharges":     ["payments", "finance"],
    "sendgrid___sendEmail":     ["marketing", "platform"],
    "github___createPR":        ["engineering", "platform"],
}

# Tool → allowed environments
TOOL_ENV_RESTRICTIONS = {
    "stripe___createCharge":    ["prod"],         # write ops: prod only
    "stripe___listCharges":     ["dev", "staging", "prod"],
}


def get_jwks(jwks_url):
    with urllib.request.urlopen(jwks_url) as r:
        return json.loads(r.read())


def validate_workload_token(token):
    """Validate AgentCore workload access token, return claims."""
    # AgentCore Identity JWKS endpoint
    jwks_url = "https://identity.bedrock-agentcore.us-east-1.amazonaws.com/.well-known/jwks.json"
    jwks = get_jwks(jwks_url)
    claims = jwt.decode(
        token,
        jwks,
        algorithms=["RS256"],
        options={"verify_aud": False}
    )
    return claims


def check_fgac(tool_name, team, env, agent_id):
    """Enforce fine-grained access control policy."""
    allowed_teams = TOOL_ALLOWED_TEAMS.get(tool_name)
    if allowed_teams and team not in allowed_teams:
        return False, f"team '{team}' not allowed for tool '{tool_name}'"

    allowed_envs = TOOL_ENV_RESTRICTIONS.get(tool_name)
    if allowed_envs and env not in allowed_envs:
        return False, f"env '{env}' not allowed for tool '{tool_name}'"

    return True, None


def get_credential(tool_name, team, env):
    """Fetch real credential from AWS Secrets Manager."""
    secret_path_template = TOOL_CREDENTIAL_MAP.get(tool_name)
    if not secret_path_template:
        return None
    secret_path = secret_path_template.format(team=team, env=env)
    response = secretsmanager.get_secret_value(SecretId=secret_path)
    secret = json.loads(response['SecretString'])
    return secret.get('api_key') or secret.get('token')


def deny_response(request_id, message):
    return {
        "interceptorOutputVersion": "1.0",
        "transformedGatewayResponse": {
            "statusCode": 200,
            "body": {
                "jsonrpc": "2.0",
                "id": request_id,
                "error": {"code": -32001, "message": message}
            }
        }
    }


def handler(event, context):
    gateway_request = event.get('gatewayRequest', {})
    headers = gateway_request.get('headers', {})
    body = gateway_request.get('body', {})
    request_id = body.get('id', 'unknown')
    method = body.get('method', '')

    # Only intercept tools/call — let tools/list pass through to RESPONSE interceptor
    if method != 'tools/call':
        return {"interceptorOutputVersion": "1.0"}

    # 1. Extract and validate workload token
    auth_header = headers.get('Authorization', '')
    if not auth_header.startswith('Bearer '):
        return deny_response(request_id, "Missing or invalid Authorization header")

    token = auth_header.removeprefix('Bearer ')
    try:
        claims = validate_workload_token(token)
    except JWTError as e:
        logger.warning(f"Token validation failed: {e}")
        return deny_response(request_id, "Invalid workload access token")

    # 2. Extract identity context from token claims
    agent_arn = claims.get('sub', '')
    team      = claims.get('team', headers.get('x-tenant-id', ''))
    env       = claims.get('env',  headers.get('x-env', 'dev'))
    agent_id  = claims.get('agent_id', headers.get('x-agent-id', ''))

    # 3. Get tool being called
    params    = body.get('params', {})
    tool_name = params.get('name', '')

    # 4. FGAC check
    allowed, reason = check_fgac(tool_name, team, env, agent_id)
    if not allowed:
        logger.info(f"FGAC deny: agent={agent_arn} tool={tool_name} reason={reason}")
        return deny_response(request_id, f"Access denied: {reason}")

    # 5. Fetch real credential
    real_credential = get_credential(tool_name, team, env)
    if not real_credential:
        # No credential needed (or tool uses gateway-level outbound auth)
        return {"interceptorOutputVersion": "1.0"}

    # 6. Inject real credential, strip workload token from outbound headers
    outbound_headers = {k: v for k, v in headers.items()
                        if k.lower() not in ('authorization',)}
    outbound_headers['Authorization'] = f"Bearer {real_credential}"

    logger.info(json.dumps({
        "event": "credential_injected",
        "agent_arn": agent_arn,
        "team": team,
        "env": env,
        "tool": tool_name,
        "secret_path": TOOL_CREDENTIAL_MAP.get(tool_name, '').format(team=team, env=env)
        # Never log the actual credential value
    }))

    return {
        "interceptorOutputVersion": "1.0",
        "transformedGatewayRequest": {
            "headers": outbound_headers,
            "body": body
        }
    }
```

## Interceptor Configuration

```python
import boto3
bedrock_control = boto3.client('bedrock-agentcore-control')

# Create the gateway with REQUEST interceptor
response = bedrock_control.create_gateway(
    name='enterprise-platform-gateway',
    roleArn='arn:aws:iam::123:role/agentcore-gateway-role',
    authorizerConfig={
        'customJWTAuthorizer': {
            'discoveryUrl': 'https://cognito-idp.us-east-1.amazonaws.com/{pool-id}/.well-known/openid-configuration',
            'allowedClients': ['platform-client-id']
        }
    },
    interceptorConfig={
        'lambda': {
            'lambdaArn': 'arn:aws:lambda:us-east-1:123:function:credential-exchange-interceptor',
            'passRequestHeaders': True   # <-- critical: passes Authorization header to interceptor
        },
        'interceptorType': 'REQUEST'
    }
)
```

## OBO (On-Behalf-Of) Token Exchange Pattern

When agents act on behalf of a human user (3-legged OAuth), the interceptor also exchanges tokens:

```python
def exchange_obo_token(workload_token, target_resource):
    """Exchange workload token for a user-scoped token via OBO flow."""
    # POST to AgentCore Identity token exchange endpoint
    response = requests.post(
        'https://identity.bedrock-agentcore.us-east-1.amazonaws.com/token',
        data={
            'grant_type': 'urn:ietf:params:oauth:grant-type:token-exchange',
            'subject_token': workload_token,
            'subject_token_type': 'urn:ietf:params:oauth:token-type:access_token',
            'requested_token_type': 'urn:ietf:params:oauth:token-type:access_token',
            'resource': target_resource,  # e.g., 'https://api.stripe.com'
        }
    )
    return response.json()['access_token']
```

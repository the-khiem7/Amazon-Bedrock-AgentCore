---
title: "Lab 4: Securing and Observing in Production"
date: 2026-04-29
weight: 5
chapter: false
pre: " <b> 4. </b> "
---

**⏱️ Estimated time: ~15 minutes**

## Overview

In the previous labs, you deployed your agent to AgentCore Runtime (Lab 1), added personalized memory (Lab 2), and scaled tool access through Gateway (Lab 3). Your agent is functional — but is it production-ready?

This lab explores the operational capabilities that make your agent ready for real workloads:

- **Session continuity** — how microVM-based sessions isolate users and maintain state
- **Observability** — traces, logs, and metrics auto-instrumented with OpenTelemetry
- **Runtime management** — CLI commands to inspect and control your deployment
- **Security** — JWT-based authentication using Amazon Cognito

| Component | Status |
|-----------|--------|
| Runtime | ✅ READY |
| Memory | ✅ Deployed |
| Gateway | ✅ Deployed |
| CloudWatch | ✅ Active |

## Step 1: Verify Your Deployment

Before proceeding, confirm all resources from previous labs are running:

```bash
agentcore status
```

Expected output:

```
Project: CustomerSupport
Status: READY

Resources:
  Runtime: CustomerSupport [READY]
  Memory: SharedMemory [ACTIVE]
  Gateway: my-gateway [ACTIVE]
    Target: WarrantyCheck (lambda-function-arn)
  Observability: CloudWatch [ACTIVE]
```

{{% notice info %}}
If any resource shows a different status, re-deploy with `agentcore deploy -y -v` before continuing.
{{% /notice %}}

## Step 2: Test Session Continuity

AgentCore Runtime uses **microVM-based session isolation**. Each session runs in its own lightweight virtual machine, providing:

- **Hard isolation** — sessions cannot access each other's memory or state
- **8-hour maximum duration** — sessions automatically terminate after 8 hours of inactivity
- **One-to-one user mapping** — each session ID maps to exactly one user context
- **Continuity within a session** — the agent remembers the full conversation history

### Session 1: Start a Conversation

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "Hi, my name is Alex. I bought the Smart Watch last month." \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_1 = [guid]::NewGuid().ToString()

agentcore invoke "Hi, my name is Alex. I bought the Smart Watch last month." `
  --session-id $SESSION_1 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< /tabs >}}

### Continue the Same Session

The agent remembers the context from the previous message:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore invoke "What's the return policy for it?" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore invoke "What's the return policy for it?" `
  --session-id $SESSION_1 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< /tabs >}}

The agent should respond with the return policy for **electronics** (the Smart Watch category) without you needing to repeat the product name — it remembered from the previous turn.

### Session 2: Different User, Different Context

Now create a separate session with a different user. This demonstrates session isolation:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What product were we discussing?" \
  --session-id $SESSION_2 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Jordan" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_2 = [guid]::NewGuid().ToString()

agentcore invoke "What product were we discussing?" `
  --session-id $SESSION_2 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Jordan" --stream
```
{{< /tab >}}
{{< /tabs >}}

The agent will respond that it doesn't have any prior context — it's a fresh session with no history. Jordan's session has no access to Alex's conversation.

{{% notice note %}}
**Session ID requirements:** Session IDs must be at least 33 characters long. UUIDs (36 characters) satisfy this requirement. The one-to-one mapping between session IDs and microVMs means each session has its own compute environment with dedicated memory and state.
{{% /notice %}}

## Step 3: Explore Observability

AgentCore automatically instruments your agent with **OpenTelemetry** — no code changes required. Every invocation generates traces, logs, and metrics that flow to Amazon CloudWatch.

### View Traces via CLI

List recent traces to see agent invocations:

```bash
agentcore traces list --limit 10
```

Example output:

```
TRACE ID                           START TIME              DURATION    STATUS
a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4   2025-01-15 10:23:45    1.2s        OK
b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5   2025-01-15 10:22:30    2.8s        OK
c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6   2025-01-15 10:21:15    0.9s        OK
```

Get details for a specific trace:

```bash
agentcore traces get <trace-id> --output trace.json
```

This exports the full trace with spans showing:
- LLM inference time
- Tool execution duration
- Gateway routing latency
- Memory read/write operations

### View Logs via CLI

Stream logs from your agent runtime:

```bash
agentcore logs
```

Filter logs by time range and severity:

```bash
agentcore logs --since 1h --level error
```

Search logs for specific content:

```bash
agentcore logs --since 1h --query "warranty"
```

### View in CloudWatch Console

For a richer visual experience, open the AWS Console:

1. Navigate to **Amazon CloudWatch** → **GenAI Observability**
2. Select **Bedrock AgentCore** in the left panel
3. Explore:
   - **Agents** — see all deployed agent runtimes and their health
   - **Sessions** — view individual user sessions and message flows
   - **Traces** — drill into specific invocations with full span details

{{% notice warning %}}
Traces may take up to **10 minutes** to appear in CloudWatch after an invocation. If you don't see recent traces, wait a few minutes and refresh.
{{% /notice %}}

## Step 4: Secure Runtime with Cognito Authentication

Your agent runtime is currently accessible to anyone with the endpoint URL. In production, you need authentication to ensure only authorized users can invoke the agent.

We'll use **Amazon Cognito** as the JWT issuer and configure AgentCore to validate tokens on every request.

### Retrieve Cognito Configuration

The workshop environment includes a pre-configured Cognito User Pool. Retrieve its parameters:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
COGNITO_DISCOVERY_URL=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_discovery_url \
  --query 'Parameter.Value' --output text)

COGNITO_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_client_id \
  --query 'Parameter.Value' --output text)

COGNITO_POOL_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_pool_id \
  --query 'Parameter.Value' --output text)

COGNITO_WEB_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_web_client_id \
  --query 'Parameter.Value' --output text)

echo "Discovery URL: $COGNITO_DISCOVERY_URL"
echo "Client ID: $COGNITO_CLIENT_ID"
echo "Pool ID: $COGNITO_POOL_ID"
echo "Web Client ID: $COGNITO_WEB_CLIENT_ID"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$COGNITO_DISCOVERY_URL = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_discovery_url `
  --query 'Parameter.Value' --output text

$COGNITO_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_client_id `
  --query 'Parameter.Value' --output text

$COGNITO_POOL_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_pool_id `
  --query 'Parameter.Value' --output text

$COGNITO_WEB_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_web_client_id `
  --query 'Parameter.Value' --output text

Write-Host "Discovery URL: $COGNITO_DISCOVERY_URL"
Write-Host "Client ID: $COGNITO_CLIENT_ID"
Write-Host "Pool ID: $COGNITO_POOL_ID"
Write-Host "Web Client ID: $COGNITO_WEB_CLIENT_ID"
```
{{< /tab >}}
{{< /tabs >}}

### Update agentcore.json

Open `app/CustomerSupport/agentcore.json` and add the JWT authorizer configuration:

```json
{
  "schemaVersion": "2025-01-01",
  "runtime": {
    "name": "CustomerSupport",
    "agentModel": "anthropic.claude-sonnet-4-20250514",
    "entrypoint": "main.py",
    "requestHeaderAllowlist": [
      "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id",
      "Authorization"
    ],
    "authorizerType": "CUSTOM_JWT",
    "authorizerConfiguration": {
      "customJWT": {
        "discoveryUrl": "${COGNITO_DISCOVERY_URL}",
        "allowedClients": ["${COGNITO_CLIENT_ID}"]
      }
    }
  }
}
```

{{% notice warning %}}
Replace `${COGNITO_DISCOVERY_URL}` and `${COGNITO_CLIENT_ID}` with the actual values you retrieved above. These must be literal strings in the JSON file, not environment variable references.
{{% /notice %}}

The key additions:
- **`"Authorization"` in `requestHeaderAllowlist`** — allows the JWT token header to pass through to your agent code
- **`authorizerType: "CUSTOM_JWT"`** — tells AgentCore to validate JWT tokens before invoking your agent
- **`authorizerConfiguration`** — specifies the Cognito discovery URL (for public key retrieval) and allowed client IDs

### Update main.py

Update `app/CustomerSupport/main.py` to extract the authenticated user identity from the JWT token instead of relying on a custom header:

```python
import json
import base64
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client, get_gateway_mcp_client
from memory.session import get_memory_session_manager

app = BedrockAgentCoreApp()
log = app.logger

# Exa AI MCP client for web search
mcp_clients = [get_streamable_http_mcp_client(), get_gateway_mcp_client()]

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company.

Your role is to:
- Provide accurate information using the tools available to you
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions
- If you can't help with something, direct customers to the appropriate contact

You have access to tools for looking up return policies, searching product information, checking warranty status, and more. Additional tools may be available at runtime — always check your full tool list and use the most appropriate tool for each customer request.

Always use tools to get accurate, up-to-date information rather than guessing."""

# --- Customer Support Tools ---
RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required, must be unused or defective", "refund": "Full refund to original payment method"},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging, unused", "refund": "Store credit or exchange"},
    "audio": {"window": "30 days", "condition": "Defective items only after 15 days", "refund": "Full refund within 15 days, replacement after"},
}

PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio", "description": "Noise-cancelling Bluetooth headphones with 30h battery life"},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics", "description": "Fitness tracker with heart rate monitor, GPS, and 5-day battery"},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories", "description": "Adjustable aluminum laptop stand for ergonomic desk setup"},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories", "description": "7-in-1 USB-C hub with HDMI, USB-A, SD card reader, and ethernet"},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics", "description": "RGB mechanical keyboard with Cherry MX switches"},
}


@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category.

    Args:
        product_category: Product category (e.g., 'electronics', 'accessories', 'audio')

    Returns:
        Formatted return policy details including timeframes and conditions
    """
    category = product_category.lower()
    if category in RETURN_POLICIES:
        policy = RETURN_POLICIES[category]
        return f"Return policy for {category}: Window: {policy['window']}, Condition: {policy['condition']}, Refund: {policy['refund']}"
    return f"No specific return policy found for '{product_category}'. Please contact support for details."


@tool
def get_product_info(query: str) -> str:
    """Search for product information by name, ID, or keyword.

    Args:
        query: Product name, ID (e.g., 'PROD-001'), or search keyword

    Returns:
        Product details including name, price, category, and description
    """
    query_lower = query.lower()
    # Search by ID
    if query.upper() in PRODUCTS:
        p = PRODUCTS[query.upper()]
        return f"{p['name']} ({query.upper()}): ${p['price']}, Category: {p['category']}, {p['description']}"
    # Search by keyword
    results = [f"{pid}: {p['name']} - ${p['price']} - {p['description']}"
               for pid, p in PRODUCTS.items()
               if query_lower in p['name'].lower() or query_lower in p['description'].lower() or query_lower in p['category'].lower()]
    if results:
        return "Found products:\n" + "\n".join(results)
    return f"No products found matching '{query}'."


def extract_user_id(context) -> str:
    """Extract user ID from JWT token in Authorization header.

    Decodes the JWT payload (without verification — AgentCore already validated it)
    and extracts the Cognito username as the user identity.
    """
    auth_header = context.request_headers.get('authorization', '')
    if auth_header.startswith('Bearer '):
        token = auth_header[7:]
        try:
            # Decode JWT payload (base64url-encoded, second segment)
            payload_segment = token.split('.')[1]
            # Add padding if needed
            padding = 4 - len(payload_segment) % 4
            if padding != 4:
                payload_segment += '=' * padding
            payload = json.loads(base64.urlsafe_b64decode(payload_segment))
            user_id = payload.get('cognito:username') or payload.get('sub', 'anonymous')
            log.info(f"Authenticated user: {user_id}")
            return user_id
        except (IndexError, ValueError, KeyError) as e:
            log.warning(f"Failed to decode JWT: {e}")
            return 'anonymous'
    # Fallback to custom header if no JWT
    return context.request_headers.get('x-amzn-bedrock-agentcore-runtime-custom-user-id', 'anonymous')


tools = [get_return_policy, get_product_info]

# Add MCP clients (Exa AI web search + Gateway tools) to tools
for mcp_client in mcp_clients:
    if mcp_client:
        tools.append(mcp_client)

# --- Agent Setup ---
_agent = None


def get_or_create_agent(session_id, user_id):
    global _agent
    if _agent is None:
        _agent = Agent(
            model=load_model(),
            session_manager=get_memory_session_manager(session_id, user_id),
            system_prompt=SYSTEM_PROMPT,
            tools=tools
        )
    return _agent


@app.entrypoint
async def invoke(payload, context):
    log.info("Invoking Agent.....")
    session_id = context.session_id
    user_id = extract_user_id(context)
    if not session_id:
        raise ValueError("session_id is required. Pass --session-id when invoking.")
    agent = get_or_create_agent(session_id, user_id)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

**Key change:** The `extract_user_id()` function decodes the JWT token that AgentCore has already validated. It extracts the `cognito:username` claim as the user identity, eliminating the need for a separate custom header. AgentCore validates the token signature and expiration before your code ever runs.

### Validate and Deploy

Validate the configuration before deploying:

```bash
agentcore validate
```

Expected output:

```
✓ Schema valid
✓ Authorizer configuration valid
✓ Entry point found
✓ Dependencies resolved
```

Deploy the secured runtime:

```bash
agentcore deploy -y -v
```

### Create a Cognito Test User

Create a test user to authenticate with:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
aws cognito-idp admin-create-user \
  --user-pool-id $COGNITO_POOL_ID \
  --username testuser \
  --temporary-password "TempPass123!" \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password \
  --user-pool-id $COGNITO_POOL_ID \
  --username testuser \
  --password "WorkshopPass123!" \
  --permanent
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
aws cognito-idp admin-create-user `
  --user-pool-id $COGNITO_POOL_ID `
  --username testuser `
  --temporary-password "TempPass123!" `
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password `
  --user-pool-id $COGNITO_POOL_ID `
  --username testuser `
  --password "WorkshopPass123!" `
  --permanent
```
{{< /tab >}}
{{< /tabs >}}

### Get an Authentication Token

Authenticate the test user to get a JWT token:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
AUTH_RESULT=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" \
  --query 'AuthenticationResult.IdToken' --output text)

echo "Token (first 50 chars): ${AUTH_RESULT:0:50}..."
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$AUTH_RESULT = aws cognito-idp initiate-auth `
  --auth-flow USER_PASSWORD_AUTH `
  --client-id $COGNITO_WEB_CLIENT_ID `
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" `
  --query 'AuthenticationResult.IdToken' --output text

Write-Host "Token (first 50 chars): $($AUTH_RESULT.Substring(0,50))..."
```
{{< /tab >}}
{{< /tabs >}}

### Test with Authentication Token

Invoke the agent with the JWT bearer token:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_AUTH=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What's the warranty status for PROD-001?" \
  --session-id $SESSION_AUTH \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_AUTH = [guid]::NewGuid().ToString()

agentcore invoke "What's the warranty status for PROD-001?" `
  --session-id $SESSION_AUTH `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

The agent should respond with the warranty information for PROD-001. Notice you no longer need the `-H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: ..."` header — the user identity is extracted from the JWT token automatically.

### Test Without Token (Should Fail)

Verify that unauthenticated requests are rejected:

```bash
agentcore invoke "Hello" \
  --session-id test-no-auth-session-id-placeholder \
  --stream
```

Expected output:

```
Error: 401 Unauthorized - Missing or invalid authentication token
```

✅ The runtime now rejects any request without a valid JWT token.

## Step 5: Secure Gateway with Cognito Authentication

The Runtime is now secured, but the Gateway has its own endpoint that also needs protection. Without securing the Gateway, someone could bypass your agent and call tools directly.

### Remove the Existing Gateway

First, remove the unsecured gateway:

```bash
agentcore remove gateway --name my-gateway -y
```

### Recreate with JWT Authentication

Create a new gateway with JWT authentication enabled:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add gateway \
  --name my-gateway-secure \
  --runtimes CustomerSupport \
  --authorizer-type CUSTOM_JWT \
  --discovery-url $COGNITO_DISCOVERY_URL \
  --allowed-clients $COGNITO_CLIENT_ID
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add gateway `
  --name my-gateway-secure `
  --runtimes CustomerSupport `
  --authorizer-type CUSTOM_JWT `
  --discovery-url $COGNITO_DISCOVERY_URL `
  --allowed-clients $COGNITO_CLIENT_ID
```
{{< /tab >}}
{{< /tabs >}}

### Re-add the Warranty Target

Add the warranty check Lambda target to the new secured gateway:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add gateway-target `
  --type lambda-function-arn `
  --name WarrantyCheck `
  --lambda-arn $WARRANTY_LAMBDA_ARN `
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json `
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< /tabs >}}

{{% notice note %}}
The new gateway uses a different environment variable name: `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL`. The variable name is derived from the gateway name with hyphens converted to underscores and uppercased.
{{% /notice %}}

### Update client.py

Update `app/CustomerSupport/mcp_client/client.py` to use the new gateway URL and pass the authentication header:

```python
import os
from strands.tools.mcp import MCPClient
from mcp.client.streamable_http import StreamableHttpTransport


def get_streamable_http_mcp_client():
    exa_url = os.environ.get("AGENTCORE_MCP_EXA_URL")
    if not exa_url:
        return None
    transport = StreamableHttpTransport(exa_url)
    return MCPClient(transport)


def get_gateway_mcp_client(auth_header=None):
    gateway_url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL")
    if not gateway_url:
        return None
    headers = {}
    if auth_header:
        headers["Authorization"] = auth_header
    transport = StreamableHttpTransport(gateway_url, headers=headers)
    return MCPClient(transport)
```

**Key change:** The `get_gateway_mcp_client()` function now accepts an `auth_header` parameter and passes it to the Gateway transport. The environment variable changed from `AGENTCORE_GATEWAY_MY_GATEWAY_URL` to `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL`.

### Update main.py

Update `app/CustomerSupport/main.py` to pass the authentication header through to the Gateway client on each request:

```python
import json
import base64
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client, get_gateway_mcp_client
from memory.session import get_memory_session_manager

app = BedrockAgentCoreApp()
log = app.logger

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company.

Your role is to:
- Provide accurate information using the tools available to you
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions
- If you can't help with something, direct customers to the appropriate contact

You have access to tools for looking up return policies, searching product information, checking warranty status, and more. Additional tools may be available at runtime — always check your full tool list and use the most appropriate tool for each customer request.

Always use tools to get accurate, up-to-date information rather than guessing."""

# --- Customer Support Tools ---
RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required, must be unused or defective", "refund": "Full refund to original payment method"},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging, unused", "refund": "Store credit or exchange"},
    "audio": {"window": "30 days", "condition": "Defective items only after 15 days", "refund": "Full refund within 15 days, replacement after"},
}

PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio", "description": "Noise-cancelling Bluetooth headphones with 30h battery life"},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics", "description": "Fitness tracker with heart rate monitor, GPS, and 5-day battery"},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories", "description": "Adjustable aluminum laptop stand for ergonomic desk setup"},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories", "description": "7-in-1 USB-C hub with HDMI, USB-A, SD card reader, and ethernet"},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics", "description": "RGB mechanical keyboard with Cherry MX switches"},
}


@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category.

    Args:
        product_category: Product category (e.g., 'electronics', 'accessories', 'audio')

    Returns:
        Formatted return policy details including timeframes and conditions
    """
    category = product_category.lower()
    if category in RETURN_POLICIES:
        policy = RETURN_POLICIES[category]
        return f"Return policy for {category}: Window: {policy['window']}, Condition: {policy['condition']}, Refund: {policy['refund']}"
    return f"No specific return policy found for '{product_category}'. Please contact support for details."


@tool
def get_product_info(query: str) -> str:
    """Search for product information by name, ID, or keyword.

    Args:
        query: Product name, ID (e.g., 'PROD-001'), or search keyword

    Returns:
        Product details including name, price, category, and description
    """
    query_lower = query.lower()
    # Search by ID
    if query.upper() in PRODUCTS:
        p = PRODUCTS[query.upper()]
        return f"{p['name']} ({query.upper()}): ${p['price']}, Category: {p['category']}, {p['description']}"
    # Search by keyword
    results = [f"{pid}: {p['name']} - ${p['price']} - {p['description']}"
               for pid, p in PRODUCTS.items()
               if query_lower in p['name'].lower() or query_lower in p['description'].lower() or query_lower in p['category'].lower()]
    if results:
        return "Found products:\n" + "\n".join(results)
    return f"No products found matching '{query}'."


def extract_user_id(context) -> str:
    """Extract user ID from JWT token in Authorization header.

    Decodes the JWT payload (without verification — AgentCore already validated it)
    and extracts the Cognito username as the user identity.
    """
    auth_header = context.request_headers.get('authorization', '')
    if auth_header.startswith('Bearer '):
        token = auth_header[7:]
        try:
            # Decode JWT payload (base64url-encoded, second segment)
            payload_segment = token.split('.')[1]
            # Add padding if needed
            padding = 4 - len(payload_segment) % 4
            if padding != 4:
                payload_segment += '=' * padding
            payload = json.loads(base64.urlsafe_b64decode(payload_segment))
            user_id = payload.get('cognito:username') or payload.get('sub', 'anonymous')
            log.info(f"Authenticated user: {user_id}")
            return user_id
        except (IndexError, ValueError, KeyError) as e:
            log.warning(f"Failed to decode JWT: {e}")
            return 'anonymous'
    # Fallback to custom header if no JWT
    return context.request_headers.get('x-amzn-bedrock-agentcore-runtime-custom-user-id', 'anonymous')


# --- Agent Setup ---
@app.entrypoint
async def invoke(payload, context):
    log.info("Invoking Agent.....")
    session_id = context.session_id
    user_id = extract_user_id(context)
    auth_header = context.request_headers.get('authorization', '')

    if not session_id:
        raise ValueError("session_id is required. Pass --session-id when invoking.")

    # Build tools list per-request (Gateway client needs the auth header)
    request_tools = [get_return_policy, get_product_info]

    exa_client = get_streamable_http_mcp_client()
    if exa_client:
        request_tools.append(exa_client)

    gateway_client = get_gateway_mcp_client(auth_header=auth_header if auth_header else None)
    if gateway_client:
        request_tools.append(gateway_client)

    agent = Agent(
        model=load_model(),
        session_manager=get_memory_session_manager(session_id, user_id),
        system_prompt=SYSTEM_PROMPT,
        tools=request_tools
    )

    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

**Key changes from the previous version:**

1. **Per-request Gateway client** — The Gateway MCP client is now created on each request with the current user's authentication header, so the Gateway can verify the caller's identity.
2. **Per-request agent** — The agent is no longer cached globally because the tools list changes per-request (different auth headers).
3. **`extract_user_id` from JWT** — User identity comes from the validated JWT token rather than a custom header.

### Validate and Deploy

```bash
agentcore validate
agentcore deploy -y -v
```

### Test the Secured Gateway

Invoke the agent with authentication and test the warranty tool through the secured Gateway:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_SECURE=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "Check warranty for PROD-002 and PROD-003" \
  --session-id $SESSION_SECURE \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_SECURE = [guid]::NewGuid().ToString()

agentcore invoke "Check warranty for PROD-002 and PROD-003" `
  --session-id $SESSION_SECURE `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

The agent should respond with warranty details for both products, fetched through the secured Gateway. The JWT token is passed from the client → Runtime → Gateway, maintaining the authentication chain end-to-end.

## Step 6: Generate Test Traffic

Generate several invocations to populate the observability dashboard with meaningful data:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_TRAFFIC=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What products do you have in the electronics category?" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Tell me about the return policy for audio products" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Is the warranty still valid for PROD-005?" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Compare the USB-C Hub and the Laptop Stand" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_TRAFFIC = [guid]::NewGuid().ToString()

agentcore invoke "What products do you have in the electronics category?" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Tell me about the return policy for audio products" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Is the warranty still valid for PROD-005?" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Compare the USB-C Hub and the Laptop Stand" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

{{% notice info %}}
**Token expired?** Cognito ID tokens expire after 1 hour. If you get a 401 error, re-run the `initiate-auth` command to get a fresh token:
{{% /notice %}}

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
AUTH_RESULT=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" \
  --query 'AuthenticationResult.IdToken' --output text)
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$AUTH_RESULT = aws cognito-idp initiate-auth `
  --auth-flow USER_PASSWORD_AUTH `
  --client-id $COGNITO_WEB_CLIENT_ID `
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" `
  --query 'AuthenticationResult.IdToken' --output text
```
{{< /tab >}}
{{< /tabs >}}

## Architecture

![Lab 4 architecture diagram showing the full production setup with Cognito authentication, Runtime, Gateway, and CloudWatch observability](/images/workshop/lab4_architecture_diagram.png)

```
┌─────────┐     ┌─────────────┐     ┌─────────────────────┐
│  Client │────▶│   Cognito   │     │  Amazon CloudWatch  │
│  (CLI)  │◀────│  (JWT Auth) │     │  ┌───────────────┐  │
└────┬────┘     └─────────────┘     │  │ Traces (OTel) │  │
     │                               │  │ Logs          │  │
     │ Bearer Token                  │  │ Metrics       │  │
     ▼                               │  └───────────────┘  │
┌─────────────────────┐              └──────────▲──────────┘
│  AgentCore Runtime  │                         │
│  ┌───────────────┐  │─────── telemetry ───────┘
│  │ CustomerSupport│  │
│  │   (microVM)   │  │
│  └───┬───────┬───┘  │
└──────┼───────┼───────┘
       │       │
       ▼       ▼
┌──────────┐ ┌─────────────────────┐
│  Memory  │ │  AgentCore Gateway  │
│ (session │ │  (JWT-secured)      │
│  + long  │ │       │             │
│  term)   │ │       ▼             │
└──────────┘ │  ┌──────────────┐   │
             │  │WarrantyCheck │   │
             │  │  (Lambda)    │   │
             │  └──────────────┘   │
             └─────────────────────┘
```

{{% notice note %}}
Adding JWT authentication does not change the observability pipeline. Traces, logs, and metrics continue to flow automatically to CloudWatch regardless of whether authentication is enabled.
{{% /notice %}}

## What Just Happened?

In this lab you:

1. **Verified deployment** — confirmed all resources from Labs 1-3 are running
2. **Tested session continuity** — proved that microVM sessions maintain state within a session and isolate between sessions
3. **Explored observability** — viewed traces, logs, and metrics via CLI and CloudWatch Console
4. **Secured the Runtime** — added JWT authentication so only users with valid Cognito tokens can invoke the agent
5. **Secured the Gateway** — recreated the Gateway with JWT auth to protect tool endpoints end-to-end
6. **Generated test traffic** — populated the observability dashboard with real invocation data

### What the CLI Does Behind the Scenes

When you run `agentcore deploy`, the CLI:

1. **Packages your code** — bundles `main.py`, dependencies, and configuration
2. **Uploads to S3** — stores the deployment artifact
3. **Creates/updates Runtime** — provisions or updates the microVM-based runtime environment
4. **Creates/updates Gateway** — provisions or updates the MCP-compatible proxy
5. **Injects environment variables** — automatically sets `AGENTCORE_GATEWAY_*` URLs, memory endpoints, and MCP URLs
6. **Enables observability** — configures OpenTelemetry auto-instrumentation with CloudWatch as the backend
7. **Configures authorization** — sets up JWT validation at the Runtime and Gateway levels

### Session Management

| Aspect | Behavior |
|--------|----------|
| **Isolation** | Each session runs in its own microVM — no shared state between sessions |
| **Continuity** | Within a session, the agent maintains full conversation history |
| **Cross-session memory** | AgentCore Memory (Lab 2) persists knowledge across sessions for the same user |
| **Session-scoped memory** | Conversation context exists only within the session's microVM lifetime |
| **Maximum duration** | Sessions automatically terminate after 8 hours of inactivity |
| **Session ID format** | Minimum 33 characters (UUIDs recommended) |

## Congratulations!

Your agent now runs with production-grade operational capabilities:

- ✅ **Serverless runtime** — microVM-based, auto-scaling compute
- ✅ **Session management** — isolated, stateful user sessions
- ✅ **Full observability** — traces, logs, and metrics without code changes
- ✅ **JWT authentication** — Cognito-backed security on both Runtime and Gateway
- ✅ **CLI management** — deploy, monitor, and troubleshoot from the terminal

### What's Next

In Lab 5, you'll evaluate your agent's quality using automated testing — ensuring your agent responds correctly, uses tools appropriately, and handles edge cases before shipping to users.

→ Next: [Lab 5: Evaluating Agent Quality]({{< ref "lab5-evaluations" >}})

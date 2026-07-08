---
title: "Lab 3: Scaling Tools with Gateway"
date: 2026-04-29
weight: 4
chapter: false
pre: " <b> 3. </b> "
---

**⏱️ Estimated time: ~30 minutes**

## Introduction

In Lab 2, we deployed our agent to AgentCore Runtime and personalized it using AgentCore Memory. Now we turn our attention to scaling tool access by exposing our tools through AgentCore Gateway, a managed MCP-compatible proxy that enables multiple agents to discover, authenticate, and invoke tools through a unified endpoint.

We'll migrate from tools defined directly in our agent code to centralized, enterprise-ready tools managed through the Gateway.

## Why Use AgentCore Gateway?

Great agents need tools that take full advantage of proprietary and third-party APIs and data. However, building, securing, and scaling agent tools is difficult.

AgentCore Gateway lets you "MCPify" existing resources (Lambda functions, REST APIs, internal services) and expose them as discoverable, authenticated tools for any agent.

**Supported target types:**
- AWS Lambda functions
- Amazon API Gateway REST API stages
- OpenAPI schema targets
- Smithy model targets
- MCP server targets
- Built-in templates from integration providers

In this lab, we focus on the **Lambda target type**.

**What Gateway provides:**
- **Simplify tool development** — wrap existing functions without modification
- **Accelerate agent development** — unified access to all tools through one endpoint
- **Scale with confidence** — intelligent tool discovery across teams
- **Comprehensive authentication** — JWT-based inbound, outbound credentials management
- **Framework compatibility** — works with Strands, LangChain, CrewAI, and more
- **Serverless infrastructure** — no servers to manage

## What You'll Build

### Tool Centralization & Reusability

You'll take an existing Lambda function (warranty check) and MCPify it through AgentCore Gateway, exposing it as an MCP-compatible tool. Then you'll update your existing agent to access tools via Gateway alongside local tools.

### Architecture Change

```
Lab 1-2 (Local tools):
  Agent → [get_return_policy(), get_product_info()] (in code)
  Agent → [Exa AI MCP] (direct connection)

Lab 3 (Gateway + Local):
  Agent → Gateway → [Lambda: check_warranty]
  Agent → [get_return_policy(), get_product_info()] (kept local)
  Agent → [Exa AI MCP] (kept as direct MCP client)
```

![Architecture diagram showing agent connecting to Gateway for warranty check Lambda, while keeping local tools and Exa AI MCP client](/images/workshop/lab3_architecture_diagram.png)

## Step 1: Verify the AWS Lambda Function

If you still have the dev server running from Lab 2, stop it first by pressing `Esc` in the interactive TUI, or `Ctrl+C` if running in `--logs` mode.

This lab uses a Lambda function called `workshop-warranty-check` that checks warranty status for products.

{{% notice info "Workshop Studio" %}}
If you are running this workshop at an AWS event, the Lambda function has already been created for you as part of the workshop environment.
{{% /notice %}}

{{% notice info "Self-paced" %}}
If you are running this workshop on your own, the Lambda function was created by the CloudFormation stack you deployed during the prerequisites step.
{{% /notice %}}

Here's what the Lambda function looks like:

```python
import json
from datetime import datetime, timedelta

WARRANTIES = {
    "PROD-001": {"months": 12, "purchase_date": "2024-06-15"},
    "PROD-002": {"months": 24, "purchase_date": "2024-01-20"},
    "PROD-003": {"months": 6, "purchase_date": "2024-01-10"},
    "PROD-004": {"months": 12, "purchase_date": "2024-03-01"},
    "PROD-005": {"months": 24, "purchase_date": "2024-02-14"},
}

def handler(event, context):
    product_id = event.get("product_id", "").upper()
    if product_id not in WARRANTIES:
        return {"status": "error", "message": f"No warranty found for {product_id}"}
    warranty = WARRANTIES[product_id]
    purchase = datetime.strptime(warranty["purchase_date"], "%Y-%m-%d")
    expiry = purchase + timedelta(days=warranty["months"] * 30)
    is_active = datetime.now() < expiry
    return {
        "product_id": product_id,
        "warranty_months": warranty["months"],
        "purchase_date": warranty["purchase_date"],
        "expiry_date": expiry.strftime("%Y-%m-%d"),
        "is_active": is_active,
        "status": "active" if is_active else "expired"
    }
```

{{% notice note %}}
Notice how the Lambda receives parameters directly in the `event` object (e.g., `event.get("product_id")`). This is how AgentCore Gateway invokes Lambda targets — it passes the tool's input parameters directly as the Lambda event payload.
{{% /notice %}}

Now retrieve the Lambda ARN from Parameter Store:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
WARRANTY_LAMBDA_ARN=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/warranty_check_lambda_arn \
  --query 'Parameter.Value' --output text)

echo "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$WARRANTY_LAMBDA_ARN = aws ssm get-parameter `
  --name /app/customersupport/agentcore/warranty_check_lambda_arn `
  --query 'Parameter.Value' --output text

Write-Host "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```
{{< /tab >}}
{{< /tabs >}}

## Step 2: Create Tool Schema

The MCP protocol requires a schema that describes your tool — its name, description, and input parameters. This schema tells the Gateway (and any agent connecting to it) what the tool does and how to call it.

Create the schema file:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
mkdir -p app/CustomerSupport/tool
touch app/CustomerSupport/tool/__init__.py
touch app/CustomerSupport/tool/warranty_schema.json
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
mkdir app\CustomerSupport\tool
New-Item app\CustomerSupport\tool\__init__.py -Force
New-Item app\CustomerSupport\tool\warranty_schema.json -Force
```
{{< /tab >}}
{{< /tabs >}}

Open `app/CustomerSupport/tool/warranty_schema.json` and add the following tool definition:

```json
{
  "tools": [
    {
      "name": "check_warranty",
      "description": "Check the warranty status for a product by its product ID. Returns warranty duration, purchase date, expiry date, and whether the warranty is currently active.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "product_id": {
            "type": "string",
            "description": "The product ID to check warranty for (e.g., PROD-001)"
          }
        },
        "required": ["product_id"]
      }
    }
  ]
}
```

{{% notice warning %}}
The `inputSchema` format must follow the MCP tool schema specification exactly. The field is `inputSchema` (camelCase), not `input_schema`. The properties must match the parameter names your Lambda function expects in the event payload.
{{% /notice %}}

## Step 3: Add Gateway and Target via CLI

Use the AgentCore CLI to create a Gateway and register your Lambda function as a target:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Create the gateway linked to the existing CustomerSupport agent
agentcore add gateway --name my-gateway --runtimes CustomerSupport

# Add warranty check Lambda as a target
agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Create the gateway linked to the existing CustomerSupport agent
agentcore add gateway --name my-gateway --runtimes CustomerSupport

# Add warranty check Lambda as a target
agentcore add gateway-target `
  --type lambda-function-arn `
  --name WarrantyCheck `
  --lambda-arn $WARRANTY_LAMBDA_ARN `
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json `
  --gateway my-gateway
```
{{< /tab >}}
{{< /tabs >}}

You should see this output:

```
Added gateway 'my-gateway'
Added gateway target 'WarrantyCheck'
```

{{% notice note %}}
The `--runtimes CustomerSupport` flag links the Gateway to your agent runtime. This means the Gateway URL will be automatically injected as an environment variable (`AGENTCORE_GATEWAY_MY_GATEWAY_URL`) into your agent at runtime — no manual configuration needed.
{{% /notice %}}

## Step 4: Update Your Agent to Use Gateway Tools

Now you need to update your agent code to connect to the Gateway and use the warranty check tool.

First, create the Gateway client. Open `app/CustomerSupport/mcp_client/client.py` and add the Gateway MCP client function:

{{% notice info "What this code does" %}}
This function creates an MCP client that connects to the AgentCore Gateway endpoint. The Gateway URL is automatically injected as an environment variable by AgentCore Runtime. The client uses the standard MCP protocol to discover and invoke tools exposed through the Gateway.
{{% /notice %}}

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


def get_gateway_mcp_client():
    gateway_url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_URL")
    if not gateway_url:
        return None
    transport = StreamableHttpTransport(gateway_url)
    return MCPClient(transport)
```

Next, update `app/CustomerSupport/main.py` to import and use the Gateway client. The key changes are:

- Import `get_gateway_mcp_client`
- Remove `warranty_months` from PRODUCTS (warranty is now handled by the Gateway tool)
- Add the Gateway MCP client to the tools list

```python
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
    user_id = context.request_headers['x-amzn-bedrock-agentcore-runtime-custom-user-id']
    if not session_id or not user_id:
        raise ValueError("session_id and user_id are required. Pass --session-id and --user-id when invoking.")
    agent = get_or_create_agent(session_id, user_id)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

**How it works:**

1. **`get_gateway_mcp_client()`** — Reads the `AGENTCORE_GATEWAY_MY_GATEWAY_URL` environment variable (injected automatically by the runtime) and creates an MCP client connected to the Gateway.
2. **Warranty removed from PRODUCTS** — The `warranty_months` field is no longer hardcoded in the product dictionary. Warranty information is now served by the Lambda function through the Gateway.
3. **MCP clients list** — Both the Exa AI MCP client and the Gateway MCP client are added to the agent's tool list. The agent can now invoke `check_warranty` through the Gateway just like any other tool.

## Step 5: Deploy

Deploy the updated agent with the Gateway configuration:

```bash
agentcore deploy -y -v
```

This deployment creates:

```
✓ Load deployment target
✓ Validate project
✓ Build CDK project
✓ Synthesize CloudFormation
✓ Deploy to AWS
  - AWS::IAM::Role (ExecutionRole)
  - AWS::BedrockAgentCore::Gateway (my-gateway)
  - AWS::BedrockAgentCore::GatewayTarget (WarrantyCheck)
  - AWS::BedrockAgentCore::Memory (SharedMemory)
  - AWS::BedrockAgentCore::Runtime (CustomerSupport) [updated]
✓ Persist deployment state
✓ Deployed to 'default'
```

The deployment includes:
- **Gateway** — The MCP-compatible proxy endpoint
- **Lambda target** — The warranty check Lambda registered with the Gateway
- **Updated agent runtime** — Rebuilt with the new Gateway client code
- **IAM roles** — Permissions for the Gateway to invoke the Lambda function

{{% notice note %}}
The first Gateway deployment takes approximately 2 minutes as it provisions the Gateway infrastructure. Subsequent deployments are faster.
{{% /notice %}}

## Step 6: Test Gateway Tools

Let's test the warranty check tool through the Gateway. Ask the agent about a product warranty:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_C=$(python3 -c "import uuid; print(uuid.uuid4())")
agentcore invoke "Check the warranty for product PROD-003" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_C = [guid]::NewGuid().ToString()
agentcore invoke "Check the warranty for product PROD-003" `
  --session-id $SESSION_C `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

Expected response:

```
I checked the warranty for PROD-003 (Laptop Stand). Here's the warranty information:

- **Warranty duration:** 6 months
- **Purchase date:** 2024-01-10
- **Expiry date:** 2024-07-09
- **Status:** Expired

Unfortunately, the warranty for your Laptop Stand has expired. The 6-month warranty
period ended on July 9, 2024. Would you like me to help with anything else, such as
checking return policy options or looking into other products?
```

Now test with a product that has an active warranty:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore invoke "Is the warranty still valid for PROD-002?" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore invoke "Is the warranty still valid for PROD-002?" `
  --session-id $SESSION_C `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

The agent should respond that PROD-002 (Smart Watch) has a 24-month warranty that is still active.

🎉 **The agent is now using the warranty check tool through the Gateway!** The Lambda function was never modified — the Gateway wraps it with MCP compatibility.

## What Just Happened?

### Before (Lab 1-2)

- Tools defined directly in `main.py`
- Only the single agent could use them
- No authentication or access control on tools

### After (Lab 3)

- Warranty check Lambda **MCPified** through the Gateway
- **Any authorized agent** can discover and call it
- Gateway handles **routing, discovery, and authentication**
- Lambda code was **never modified**
- The same Gateway could expose **multiple target types** (Lambda, API Gateway, OpenAPI, etc.)

### How the Gateway Works

```
1. Agent receives user request
2. Agent calls check_warranty via MCP protocol
3. Gateway receives MCP request
4. Gateway routes to Lambda target (WarrantyCheck)
5. Gateway invokes Lambda with tool parameters as event payload
6. Lambda returns warranty data
7. Gateway wraps response in MCP format
8. Agent receives tool result and formulates response
```

{{< mermaid >}}
sequenceDiagram
    participant User
    participant Agent as AgentCore Runtime
    participant GW as AgentCore Gateway
    participant Lambda as Lambda: check_warranty

    User->>Agent: "Check warranty for PROD-003"
    Agent->>GW: MCP tool call: check_warranty(product_id="PROD-003")
    GW->>Lambda: Invoke with {"product_id": "PROD-003"}
    Lambda-->>GW: {"status": "expired", "expiry_date": "2024-07-09", ...}
    GW-->>Agent: MCP tool result
    Agent-->>User: "The warranty for PROD-003 has expired..."
{{< /mermaid >}}

## Congratulations!

You've successfully scaled your agent's capabilities using AgentCore Gateway:

- ✅ **Existing Lambda turned into MCP-compatible tool** — no code changes to the Lambda
- ✅ **Tool schema bridges the gap** — describes what the tool does and how to call it
- ✅ **Gateway handles routing, discovery, authentication** — enterprise-ready infrastructure
- ✅ **Multiple agents can share tools** — any agent linked to the Gateway can discover and use the tool
- ✅ **Multiple target types behind one endpoint** — Lambda today, API Gateway or OpenAPI tomorrow

### What's Next

In Lab 4, you'll take your agent to production with full observability — adding authentication, authorization, tracing, and monitoring to ensure your agent operates securely and reliably at scale.

→ Next: [Lab 4: Securing and Observing in Production]({{< ref "lab4-observability" >}})

---
title: "Lab 3: Scaling Tools with Gateway"
date: 2026-04-29
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

## Lab 3: Scaling Tools with Gateway

⏱️ Estimated time: ~30 minutes

### Introduction

In this lab, you'll move from tools defined directly in your agent code to centralized, enterprise-ready tools managed through AgentCore Gateway.

AgentCore Gateway is a managed MCP-compatible proxy that enables multiple agents to discover, authenticate, and invoke tools through a unified endpoint.

![Architecture diagram showing the agent calling the check_warranty tool through AgentCore Gateway to an AWS Lambda function](/images/workshop/lab3_architecture_diagram.png)

### Why Use AgentCore Gateway?

AgentCore Gateway lets you "MCPify" existing resources, turning them into tools that any agent can discover and use through the standard MCP protocol.

Supported target types:
- **AWS Lambda functions** — Wrap existing serverless functions as MCP tools
- **Amazon API Gateway REST API stages** — Expose managed REST APIs directly
- **OpenAPI schema targets** — Point at any OpenAPI-described HTTP service
- **Smithy model targets** — Use Smithy service models as tool definitions
- **MCP server targets** — Proxy and secure existing MCP-compatible endpoints
- **Built-in templates** — Pre-built connectors for popular third-party services

### Step 1: Verify the AWS Lambda Function

This lab uses a Lambda function (`workshop-warranty-check`) that simulates an enterprise warranty check API. Retrieve the ARN:

```bash
WARRANTY_LAMBDA_ARN=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/warranty_check_lambda_arn \
  --query 'Parameter.Value' --output text)
echo "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```

### Step 2: Create Tool Schema

Create `app/CustomerSupport/tool/warranty_schema.json`:

```json
[
  {
    "name": "check_warranty",
    "description": "Check the warranty status of a product by its product ID (e.g. PROD-001). Returns warranty duration, status (active/expired), and expiration date.",
    "inputSchema": {
      "type": "object",
      "properties": {
        "product_id": {
          "type": "string",
          "description": "The product ID to check warranty for (e.g. PROD-001)"
        }
      },
      "required": ["product_id"]
    }
  }
]
```

### Step 3: Add Gateway and Target via CLI

```bash
agentcore add gateway --name my-gateway --runtimes CustomerSupport

agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway
```

### Step 4: Update Agent to Use Gateway Tools

Update `app/CustomerSupport/mcp_client/client.py` to add the gateway MCP client:

```python
import os
from mcp.client.streamable_http import streamablehttp_client
from strands.tools.mcp.mcp_client import MCPClient

EXAMPLE_MCP_ENDPOINT = "https://mcp.exa.ai/mcp"

def get_streamable_http_mcp_client() -> MCPClient:
    return MCPClient(lambda: streamablehttp_client(EXAMPLE_MCP_ENDPOINT))

def get_gateway_mcp_client() -> MCPClient | None:
    url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_URL")
    if not url:
        return None
    return MCPClient(lambda: streamablehttp_client(url))
```

Update `app/CustomerSupport/main.py` to import and use `get_gateway_mcp_client`.

### Step 5: Deploy

```bash
agentcore deploy -y -v
```

### Step 6: Test Gateway Tools

```bash
SESSION_C=$(python3 -c "import uuid; print(uuid.uuid4())")
agentcore invoke "Check the warranty for product PROD-003" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```

### Congratulations!

You've MCPified an existing Lambda function and moved from local tools to centralized tool management.

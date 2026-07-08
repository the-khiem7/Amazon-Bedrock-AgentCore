---
title: "Lab 1: Building the Agent Prototype"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Lab 1: Building the Agent Prototype

⏱️ Estimated time: ~30 minutes

### Overview

In this first lab, you'll build a customer support agent from scratch using the AgentCore CLI and the Strands Agents framework. You'll define local tools (return policy lookup, product search), integrate an MCP client for web search (Exa AI), and test everything locally before deploying to AWS.

![Architecture diagram showing the customer support agent invoking two local tools and the Exa MCP server, backed by Amazon Bedrock LLMs](/images/workshop/lab1_architecture_diagram.png)

### What You'll Learn

- Scaffold a new AgentCore project using the CLI
- Define Python-based tools using the `@tool` decorator
- Integrate a remote MCP client (Exa AI web search)
- Test your agent locally with `agentcore dev`
- Deploy your agent to AgentCore Runtime

### Step 1: Scaffold the Project

Create a new AgentCore project using the CLI interactive wizard:

```bash
agentcore init
```

Follow the prompts:
- **Project name:** `CustomerSupport`
- **Directory:** Accept default (current directory)
- **Framework:** Choose **Strands Agents**
- **Runtime:** Python 3.14

![Kiro IDE "Get started" screen with the Open a project button highlighted](/images/workshop/lab1_open_project.png)

This creates the following structure:

```
agentcore/
  agentcore.json       # Project configuration
  app/
    CustomerSupport/
      main.py          # Agent entry point
      model/
        load.py        # Model loading
      pyproject.toml   # Python dependencies
```

![Kiro IDE with the scaffolded CustomerSupport project open in the file explorer](/images/workshop/lab1_project_opened.png)

### Step 2: Install Dependencies

```bash
cd app/CustomerSupport
uv add strands-agents mcp
cd ../..
```

### Step 3: Define Local Tools

Open `app/CustomerSupport/main.py` in Kiro's editor.

![main.py opened in Kiro's editor showing the scaffolded agent entrypoint](/images/workshop/lab1_main_py_location.png)

Replace the content with:

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client

app = BedrockAgentCoreApp()
log = app.logger

mcp_clients = [get_streamable_http_mcp_client()]

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company..."""

RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required...", "refund": "Full refund..."},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging...", "refund": "Store credit..."},
    "audio": {"window": "30 days", "condition": "Defective items only...", "refund": "Full refund..."},
}
PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio"},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics"},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories"},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories"},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics"},
}

@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category."""
    ...

@tool
def get_product_info(query: str) -> str:
    """Search for product information by name, ID, or keyword."""
    ...

tools = [get_return_policy, get_product_info]
for mcp_client in mcp_clients:
    if mcp_client:
        tools.append(mcp_client)

@app.entrypoint
async def invoke(payload, context):
    agent = Agent(model=load_model(), system_prompt=SYSTEM_PROMPT, tools=tools)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]

if __name__ == "__main__":
    app.run()
```

### Step 4: Create the MCP Client Module

Create `app/CustomerSupport/mcp_client/client.py`:

```python
import os
from mcp.client.streamable_http import streamablehttp_client
from strands.tools.mcp.mcp_client import MCPClient

EXAMPLE_MCP_ENDPOINT = "https://mcp.exa.ai/mcp"

def get_streamable_http_mcp_client() -> MCPClient:
    return MCPClient(lambda: streamablehttp_client(EXAMPLE_MCP_ENDPOINT))
```

### Step 5: Test Locally with agentcore dev

```bash
agentcore dev
```

![Terminal output showing the local dev server started and ready to accept requests](/images/workshop/lab1_dev_logs.png)

This starts an interactive TUI where you can chat with your agent. Try asking:
- "What's the return policy for electronics?"
- "Tell me about the Smart Watch"
- "Search the web for the latest AI news"

![AgentCore agent inspector connected to the local CustomerSupport agent](/images/workshop/lab1_inspector.png)

![AgentCore agent inspector showing a chat response and trace spans for a return policy question](/images/workshop/lab1_inspector_response.png)

Press **Esc** to exit the TUI.

### Step 6: Deploy to AgentCore Runtime

```bash
agentcore deploy -y -v
```

This packages your code, uploads it, provisions infrastructure, and deploys. The first deployment takes ~2 minutes.

![Updated architecture diagram showing the agent now running inside AgentCore Runtime in AWS Cloud](/images/workshop/lab1_updated_architecture_diagram.png)

### Step 7: Test Your Deployed Agent

```bash
SESSION_ID=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What's the return policy for audio products?" --session-id $SESSION_ID --stream
```

![Terminal output of the CLI invoking the deployed agent and streaming back a response](/images/workshop/lab1_cli_invoke.png)

### Congratulations!

You've built and deployed your first AgentCore agent! Your agent has local tools (return policy lookup, product search) and an MCP integration (Exa AI web search).

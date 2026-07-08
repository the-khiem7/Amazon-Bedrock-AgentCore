---
title: "Lab 8: Zero-Code Agents with AgentCore Harness"
date: 2026-04-29
weight: 9
chapter: false
pre: " <b> 9. </b> "
---

## Lab 8: Zero-Code Agents with AgentCore Harness

⏱️ Estimated time: ~25 minutes

### Overview

Over the past seven labs you built a customer support agent from scratch. But what if you don't need custom orchestration? AgentCore Harness is a zero-code, declarative way to create and deploy agents using only CLI configuration.

### Step 1: Create the Harness

```bash
agentcore add harness \
  --name OrderResearchAgent \
  --model-provider bedrock \
  --model-id us.anthropic.claude-sonnet-4-5-20250929-v1:0 \
  --system-prompt "You are an order research specialist..." \
  --tools agentcore_code_interpreter
```

### Step 2: Connect the Secured Gateway

```bash
REGION=${AWS_REGION:-$(aws configure get region)}
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

PROVIDER_ARN="arn:aws:bedrock-agentcore:${REGION}:${ACCOUNT_ID}:token-vault/default/oauth2credentialprovider/gateway-egress-oauth"

agentcore add credential --type oauth --name gateway-egress-oauth \
  --discovery-url "$COGNITO_DISCOVERY_URL" \
  --client-id "$COGNITO_MACHINE_CLIENT_ID" \
  --client-secret "$COGNITO_MACHINE_SECRET" \
  --scopes "$COGNITO_SCOPE"

agentcore add tool --harness OrderResearchAgent --type agentcore_gateway \
  --name my-gateway-secure \
  --gateway-arn "$GATEWAY_ARN" \
  --outbound-auth oauth \
  --provider-arn "$PROVIDER_ARN" \
  --scopes "$COGNITO_SCOPE" \
  --grant-type CLIENT_CREDENTIALS
```

### Step 3: Deploy

```bash
agentcore deploy -y -v
```

### Step 4: Test

```bash
SESSION=$(uuidgen)
agentcore invoke --harness OrderResearchAgent \
  --session-id "$SESSION" \
  --actor-id "analyst-1" \
  "Check the warranty for PROD-001 and PROD-003..."
```

### Step 5: Shell Access

```bash
agentcore invoke --exec --harness OrderResearchAgent \
  --session-id "$SESSION" \
  "python3 --version && ls -la /tmp/"
```

### Step 6: Filesystem Persistence

Files created in one invocation persist within the same session.

### Step 7: Override Model Per Invocation

```bash
agentcore invoke --harness OrderResearchAgent \
  --model-id us.amazon.nova-2-lite-v1:0 \
  --session-id "$SESSION" \
  --actor-id "analyst-1" \
  "Summarize the warranty report..."
```

### Step 8: Verify Policy Enforcement

The Cedar policies from Lab 7 automatically protect the Gateway. Test with a large refund request.

### Step 9: Human-in-the-Loop

Add an inline function tool and create a Python test script for pause/resume HITL flow.

### Congratulations!

You've built a zero-code agent using only CLI commands — no Python files required.

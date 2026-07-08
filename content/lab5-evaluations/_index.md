---
title: "Lab 5: Evaluating Agent Quality"
date: 2026-04-29
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

**⏱️ Estimated time: ~15 minutes**

## Overview

Your customer support agent is deployed and running in production with full observability (Lab 4). You can see traces, logs, and metrics — but how do you know if your agent is actually performing **well**? Are customers getting accurate answers? Is the agent selecting the right tools?

In this lab, you'll set up **continuous quality monitoring** using AgentCore Evaluations. This automatically assesses your agent's performance using built-in evaluators that score every sampled interaction.

### What You'll Learn

- Configure online evaluation with built-in evaluators
- Generate test interactions to produce evaluation data
- Run on-demand evaluations for immediate feedback
- View and interpret evaluation results in CLI and CloudWatch

### How Online Evaluation Works

Online evaluation continuously monitors your deployed agent in three stages:

| Stage | Description |
|-------|-------------|
| **Sampling** | A configurable percentage of sessions are selected for evaluation |
| **Evaluation** | Built-in evaluators assess each sampled session against quality criteria |
| **Monitoring** | Results flow to CloudWatch GenAI Observability dashboards for trending |

### Built-in Evaluators

| Evaluator | What It Measures |
|-----------|-----------------|
| `Builtin.GoalSuccessRate` | Did the agent successfully achieve the customer's stated goal? |
| `Builtin.Correctness` | Are the agent's responses factually accurate and consistent? |
| `Builtin.ToolSelectionAccuracy` | Did the agent choose the appropriate tools for the task? |

## Step 1: Create Online Evaluation Configuration

Add an online evaluation configuration that monitors all three quality dimensions:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add online-eval \
  --name QualityMonitor \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness Builtin.ToolSelectionAccuracy \
  --sampling-rate 100 \
  --enable-on-create
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add online-eval `
  --name QualityMonitor `
  --runtime CustomerSupport `
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness Builtin.ToolSelectionAccuracy `
  --sampling-rate 100 `
  --enable-on-create
```
{{< /tab >}}
{{< /tabs >}}

Expected output:

```
Added online eval 'QualityMonitor'
  Runtime: CustomerSupport
  Evaluators: Builtin.GoalSuccessRate, Builtin.Correctness, Builtin.ToolSelectionAccuracy
  Sampling Rate: 100%
  Status: ENABLED
```

{{% notice info %}}
We're using a **100% sampling rate** for this workshop so every interaction generates evaluation data. In production, use **10–20%** to balance visibility with cost and performance overhead.
{{% /notice %}}

## Step 2: Deploy

Deploy the evaluation configuration to your runtime:

```bash
agentcore deploy -y -v
```

Verify the evaluation is active:

```bash
agentcore status
```

Expected output includes:

```
Project: CustomerSupport
Status: READY

Resources:
  Runtime: CustomerSupport [READY]
  Memory: SharedMemory [ACTIVE]
  Gateway: my-gateway-secure [ACTIVE]
  Observability: CloudWatch [ACTIVE]
  Online Eval: QualityMonitor [ENABLED]
    Evaluators: Builtin.GoalSuccessRate, Builtin.Correctness, Builtin.ToolSelectionAccuracy
    Sampling: 100%
```

{{% notice warning %}}
If the evaluation shows `DISABLED` status, enable it manually:
```bash
agentcore resume online-eval QualityMonitor
```
{{% /notice %}}

## Step 3: Generate Test Interactions

Now generate several test interactions that cover different scenarios. The evaluators will automatically assess each one.

### Get Authentication Token

If your token from Lab 4 has expired, retrieve a fresh one:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
COGNITO_WEB_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_web_client_id \
  --query 'Parameter.Value' --output text)

TOKEN=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" \
  --query 'AuthenticationResult.IdToken' --output text)

echo "Token (first 50 chars): ${TOKEN:0:50}..."
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$COGNITO_WEB_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_web_client_id `
  --query 'Parameter.Value' --output text

$TOKEN = aws cognito-idp initiate-auth `
  --auth-flow USER_PASSWORD_AUTH `
  --client-id $COGNITO_WEB_CLIENT_ID `
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" `
  --query 'AuthenticationResult.IdToken' --output text

Write-Host "Token (first 50 chars): $($TOKEN.Substring(0,50))..."
```
{{< /tab >}}
{{< /tabs >}}

### Run Test Invocations

Send 5 interactions that cover different agent capabilities:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Test 1: Product information lookup
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What can you tell me about the Smart Watch?" \
  --session-id $SESSION_1 --bearer-token "$TOKEN" --stream

# Test 2: Return policy query
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "I bought headphones last week but they're not working. What's the return policy for audio products?" \
  --session-id $SESSION_2 --bearer-token "$TOKEN" --stream

# Test 3: Warranty check (uses Gateway tool)
SESSION_3=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "Check the warranty status for product PROD-001" \
  --session-id $SESSION_3 --bearer-token "$TOKEN" --stream

# Test 4: Multi-tool query (return policy + warranty)
SESSION_4=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "I want to return my USB-C Hub. What's the policy, and can you check if it's still under warranty?" \
  --session-id $SESSION_4 --bearer-token "$TOKEN" --stream

# Test 5: General assistance
SESSION_5=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What products do you have available in the electronics category?" \
  --session-id $SESSION_5 --bearer-token "$TOKEN" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Test 1: Product information lookup
$SESSION_1 = [guid]::NewGuid().ToString()
agentcore invoke "What can you tell me about the Smart Watch?" `
  --session-id $SESSION_1 --bearer-token "$TOKEN" --stream

# Test 2: Return policy query
$SESSION_2 = [guid]::NewGuid().ToString()
agentcore invoke "I bought headphones last week but they're not working. What's the return policy for audio products?" `
  --session-id $SESSION_2 --bearer-token "$TOKEN" --stream

# Test 3: Warranty check (uses Gateway tool)
$SESSION_3 = [guid]::NewGuid().ToString()
agentcore invoke "Check the warranty status for product PROD-001" `
  --session-id $SESSION_3 --bearer-token "$TOKEN" --stream

# Test 4: Multi-tool query (return policy + warranty)
$SESSION_4 = [guid]::NewGuid().ToString()
agentcore invoke "I want to return my USB-C Hub. What's the policy, and can you check if it's still under warranty?" `
  --session-id $SESSION_4 --bearer-token "$TOKEN" --stream

# Test 5: General assistance
$SESSION_5 = [guid]::NewGuid().ToString()
agentcore invoke "What products do you have available in the electronics category?" `
  --session-id $SESSION_5 --bearer-token "$TOKEN" --stream
```
{{< /tab >}}
{{< /tabs >}}

{{% notice info %}}
Evaluation results take **a few minutes** to process after interactions complete. The evaluators analyze the full session trace, including tool calls and responses, before scoring.
{{% /notice %}}

## Step 4: Run On-Demand Evaluation

In addition to continuous online evaluation, you can trigger an **on-demand evaluation** for immediate results across recent sessions:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore run eval \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness \
  --days 1
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore run eval `
  --runtime CustomerSupport `
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness `
  --days 1
```
{{< /tab >}}
{{< /tabs >}}

Expected output:

```
Running on-demand evaluation...
  Runtime: CustomerSupport
  Evaluators: Builtin.GoalSuccessRate, Builtin.Correctness
  Time Range: Last 1 day(s)
  Sessions Found: 5
  Status: COMPLETED

Results:
  GoalSuccessRate: 92%
  Correctness: 88%
```

## Step 5: View Results

### Via CLI

View evaluation history:

```bash
agentcore evals history
```

View detailed evaluation logs:

```bash
agentcore logs evals
```

### Via CloudWatch Console

For richer visualization and trending:

1. Navigate to **Amazon CloudWatch** → **GenAI Observability**
2. Select **Bedrock AgentCore** in the left panel
3. Select your agent → **DEFAULT** endpoint
4. Explore:
   - **Sessions** — see individual session scores
   - **Traces** — drill into specific evaluations with per-turn scoring

The dashboard displays three key metrics:

| Metric | Description |
|--------|-------------|
| **Goal Success Rate** | Percentage of sessions where the agent achieved the customer's goal |
| **Correctness** | Percentage of responses that are factually accurate |
| **Tool Selection Accuracy** | Percentage of tool calls that were appropriate for the request |

## Step 6: Understanding and Acting on Results

### Score Ranges

| Score | Rating | Action |
|-------|--------|--------|
| 80–100% | Excellent | Monitor and maintain current quality |
| 60–80% | Good | Review low-scoring sessions for improvement opportunities |
| Below 60% | Needs attention | Investigate root causes and iterate on prompts or tools |

### Common Improvements

- **Low Goal Success Rate** — Improve system prompt instructions, add missing tools, or refine tool descriptions
- **Low Correctness** — Verify tool outputs are accurate, check for hallucination in responses without tool calls
- **Low Tool Selection Accuracy** — Make tool descriptions more specific, reduce tool overlap, or add usage examples to the system prompt

## Step 7: Pause/Resume Evaluation (Optional)

You can pause online evaluation during maintenance or when debugging issues:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Pause evaluation
agentcore pause online-eval QualityMonitor

# Resume evaluation
agentcore resume online-eval QualityMonitor
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Pause evaluation
agentcore pause online-eval QualityMonitor

# Resume evaluation
agentcore resume online-eval QualityMonitor
```
{{< /tab >}}
{{< /tabs >}}

## Architecture

Here is the full architecture after Lab 5, with the Evaluations layer added:

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Amazon Bedrock AgentCore                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                       │
│  ┌───────────────┐    ┌───────────────┐    ┌───────────────────┐    │
│  │   Runtime      │    │   Memory      │    │   Gateway         │    │
│  │ CustomerSupport│◄──►│ SharedMemory  │    │ my-gateway-secure │    │
│  │   (microVM)    │    │   (Strands)   │    │  (JWT secured)    │    │
│  └───────┬────────┘    └───────────────┘    └────────┬──────────┘    │
│          │                                           │               │
│          │         ┌─────────────────────┐           │               │
│          └────────►│   Observability     │◄──────────┘               │
│                    │   (OpenTelemetry)   │                           │
│                    └──────────┬──────────┘                           │
│                               │                                      │
│                    ┌──────────▼──────────┐                           │
│                    │   Evaluations       │                           │
│                    │  QualityMonitor     │                           │
│                    │  ┌───────────────┐  │                           │
│                    │  │GoalSuccessRate│  │                           │
│                    │  │Correctness    │  │                           │
│                    │  │ToolSelection  │  │                           │
│                    │  └───────────────┘  │                           │
│                    └──────────┬──────────┘                           │
│                               │                                      │
│                    ┌──────────▼──────────┐                           │
│                    │  Amazon CloudWatch   │                           │
│                    │  GenAI Observability │                           │
│                    └─────────────────────┘                           │
│                                                                       │
├─────────────────────────────────────────────────────────────────────┤
│  Authentication: Amazon Cognito (JWT)                                │
└─────────────────────────────────────────────────────────────────────┘
```

## What Just Happened?

With just **two commands** — `agentcore add online-eval` and `agentcore deploy` — you set up a complete quality monitoring pipeline. The evaluators automatically:

1. **Sample** sessions based on your configured rate
2. **Assess** each session against multiple quality dimensions
3. **Store** results in CloudWatch for historical analysis
4. **Enable** trend monitoring so you can spot quality degradation early

No code changes required. No additional infrastructure to manage. The evaluation pipeline runs alongside your agent transparently.

## Congratulations!

You've successfully added continuous quality monitoring to your agent. Here's what you accomplished:

- ✅ **Online evaluation** — Continuous quality scoring on sampled sessions
- ✅ **Built-in evaluators** — GoalSuccessRate, Correctness, and ToolSelectionAccuracy
- ✅ **On-demand evaluation** — Immediate assessment across recent sessions
- ✅ **CLI management** — Pause, resume, and inspect evaluation results

### Lab Progress

| Lab | Topic | Status |
|-----|-------|--------|
| Lab 1 | Agent Prototype & Runtime | ✅ Complete |
| Lab 2 | Persistent Memory | ✅ Complete |
| Lab 3 | Tool Gateway | ✅ Complete |
| Lab 4 | Security & Observability | ✅ Complete |
| Lab 5 | Evaluations | ✅ Complete |
| Lab 6 | Customer Interface | ⬜ Next |

### What's Next

In the next lab, you'll build a **customer-facing chat interface** that connects to your secured, observable, and quality-monitored agent — giving real users a way to interact with the system you've built.

→ Next: [Lab 6: Building the Customer Interface]({{< ref "lab6-frontend" >}})

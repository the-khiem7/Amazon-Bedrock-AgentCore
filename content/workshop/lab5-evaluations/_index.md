---
title: "Lab 5: Evaluating Agent Quality"
date: 2026-04-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Lab 5: Evaluating Agent Quality

⏱️ Estimated time: ~15 minutes

### Overview

Your customer support agent is deployed and running in production with full observability. But how do you know if it's actually performing well?

In this lab, you'll set up continuous quality monitoring using AgentCore Evaluations. This automatically assesses your agent's performance using built-in evaluators.

### How Online Evaluation Works

Online evaluation continuously monitors your deployed agent in production:
- **Sampling** — A configurable percentage of sessions are selected for evaluation
- **Evaluation** — Built-in evaluators assess each sampled session
- **Monitoring** — Results appear in CloudWatch GenAI Observability dashboards

Built-in evaluators:
- **Builtin.GoalSuccessRate** — How well the agent achieves the customer's goal
- **Builtin.Correctness** — Factual accuracy of responses
- **Builtin.ToolSelectionAccuracy** — Whether the agent picks the right tools

### Step 1: Create Online Evaluation Configuration

```bash
agentcore add online-eval \
  --name QualityMonitor \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness Builtin.ToolSelectionAccuracy \
  --sampling-rate 100 \
  --enable-on-create
```

### Step 2: Deploy

```bash
agentcore deploy -y -v
agentcore status
```

### Step 3: Generate Test Interactions

```bash
SESSION_EVAL=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What can you tell me about the Smart Watch?" \
  --session-id $SESSION_EVAL --bearer-token "$TOKEN" --stream

agentcore invoke "I bought headphones last week but they're not working. What's the return policy for audio products?" \
  --session-id $SESSION_EVAL --bearer-token "$TOKEN" --stream

agentcore invoke "Check the warranty status for product PROD-001" \
  --session-id $SESSION_EVAL --bearer-token "$TOKEN" --stream

agentcore invoke "I want to return my USB-C Hub. What's the policy, and can you check if it's still under warranty?" \
  --session-id $SESSION_EVAL --bearer-token "$TOKEN" --stream
```

### Step 4: Run On-Demand Evaluation

```bash
agentcore run eval \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness \
  --days 1
```

### Step 5: View Evaluation Results

Via CLI:
```bash
agentcore evals history --runtime CustomerSupport --limit 5
agentcore logs evals --runtime CustomerSupport --since 30m
```

Via CloudWatch Console: GenAI Observability → Bedrock AgentCore → CustomerSupport → DEFAULT endpoint.

### Step 6: Understanding Scores

- **80-100%** — Excellent, monitor and maintain
- **60-80%** — Good but improvable, review low-scoring sessions
- **Below 60%** — Needs attention, investigate and fix root causes

### Congratulations!

Your agent now has continuous quality monitoring. Lab 5 summary table: Lab 1=Agent prototype, Lab 2=Memory, Lab 3=Gateway, Lab 4=Security, Lab 5=Evaluations.

---
title: "Lab 7: Governing Agent Actions with Policies"
date: 2026-04-29
weight: 8
chapter: false
pre: " <b> 8. </b> "
---

## Lab 7: Governing Agent Actions with Policies

⏱️ Estimated time: ~20 minutes

### Overview

Your agent is deployed, secured with JWT authentication, and monitored with evaluations. But authentication only answers "who is calling?" — it doesn't answer "what are they allowed to do?"

AgentCore Policy solves this by adding fine-grained authorization at the Gateway boundary using Cedar policies. Policies are evaluated deterministically outside the agent's code, so the agent can't accidentally bypass them.

### Key Concepts

- **Policy Engine** — A container for Cedar policies that evaluates authorization requests
- **Cedar Policy** — A declarative rule that permits or forbids access to a tool based on conditions
- **ENFORCE mode** — Policy decisions are enforced; denied requests are blocked at the Gateway
- **LOG_ONLY mode** — Policy decisions are logged but not enforced (useful for testing)
- **Default Deny** — All actions are denied unless explicitly permitted by a Cedar policy

### Step 1: Add the Refund Tool

```bash
REFUND_LAMBDA_ARN=$(aws ssm get-parameter --name /app/customersupport/agentcore/refund_lambda_arn --query 'Parameter.Value' --output text)
```

Create `app/CustomerSupport/tool/refund_schema.json` with a `process_refund` tool (order_id, amount as integer, reason).

```bash
agentcore add gateway-target \
  --type lambda-function-arn \
  --name ProcessRefund \
  --lambda-arn $REFUND_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/refund_schema.json \
  --gateway my-gateway-secure

agentcore deploy -y -v
```

### Step 2: Create a Policy Engine

```bash
agentcore add policy-engine \
  --name CustomerSupportPolicyEngine \
  --description "Governs customer support agent tool access" \
  --attach-to-gateways my-gateway-secure \
  --attach-mode ENFORCE
```

### Step 3: Create Cedar Policies

Retrieve Gateway ARN:

```bash
GATEWAY_ID=$(aws bedrock-agentcore-control list-gateways --query "items[?contains(name, 'my-gateway-secure')].gatewayId | [0]" --output text)
GATEWAY_ARN=$(aws bedrock-agentcore-control get-gateway --gateway-identifier $GATEWAY_ID --query "gatewayArn" --output text)
```

Policy 1 — Refund limit ($100):

```bash
agentcore add policy \
  --name refund_limit_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow refunds under 100 dollars only" \
  --statement "permit(principal, action == AgentCore::Action::\"ProcessRefund___process_refund\", resource == AgentCore::Gateway::\"${GATEWAY_ARN}\") when { context.input.amount < 100 };"
```

Policy 2 — Warranty check access:

```bash
agentcore add policy \
  --name warranty_check_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow all authenticated users to check warranties" \
  --statement "permit(principal, action == AgentCore::Action::\"WarrantyCheck___check_warranty\", resource == AgentCore::Gateway::\"${GATEWAY_ARN}\") when { (principal is AgentCore::OAuthUser) };"
```

Deploy:

```bash
agentcore deploy -y -v
```

### Step 4: Test Policy Enforcement

Open http://localhost:8501 and sign in.

- Test 1 — Small refund (should succeed): "I need a refund of $50 for order ORD-12345. The item arrived damaged."
- Test 2 — Large refund (should be denied): "Can you process a refund of $500 for order ORD-67890?"
- Test 3 — Warranty check (should succeed): "Check the warranty for PROD-002"

### Step 5: (Bonus) Generate Policy from Natural Language

```bash
agentcore add policy \
  --name refund_reason_policy \
  --engine CustomerSupportPolicyEngine \
  --generate "Forbid refunds when the reason does not contain the word defective" \
  --gateway my-gateway-secure
```

### Why This Matters

Without policy: any authenticated user can call any tool. With policy: fine-grained control, deterministic enforcement at Gateway boundary, audit trail, no code changes needed.

### Congratulations!

Your agent now has deterministic governance with Cedar policies.

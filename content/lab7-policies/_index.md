---
title: "Lab 7: Governing Agent Actions with Policies"
date: 2026-04-29
weight: 8
chapter: false
pre: " <b> 7. </b> "
---

**⏱️ Estimated time: ~20 minutes**

## Introduction

Your agent is deployed, secured with JWT authentication, and monitored with evaluations. But authentication only answers **"who is calling?"** — it doesn't answer **"what are they allowed to do?"**

AgentCore Policy solves this by adding **fine-grained authorization** at the Gateway boundary using [Cedar policies](https://www.cedarpolicy.com/). Policies are evaluated deterministically outside the agent's code, so the agent can't accidentally bypass them.

**Scenario:** You'll add a **refund tool** to your agent and then create Cedar policies that:
- Allow refunds only under $100
- Allow warranty checks for all authenticated users
- Deny everything else by default

## Key Concepts

| Concept | Description |
|---------|-------------|
| **Policy Engine** | A container for Cedar policies that evaluates authorization requests at the Gateway boundary |
| **Cedar Policy** | A declarative rule that permits or forbids access to a tool based on conditions |
| **ENFORCE mode** | Policy decisions are enforced; denied requests are blocked at the Gateway |
| **LOG_ONLY mode** | Policy decisions are logged but not enforced (useful for testing before going live) |
| **Default Deny** | All actions are denied unless explicitly permitted by a Cedar policy |

{{% notice info %}}
Cedar is an open-source policy language created by AWS. It's designed for expressing fine-grained permissions in a human-readable, analyzable format. Cedar policies are evaluated deterministically — the same request always gets the same decision.
{{% /notice %}}

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        AgentCore Gateway                         │
│                                                                  │
│  ┌──────────────┐    ┌──────────────────┐    ┌───────────────┐  │
│  │   Inbound    │───▶│  Policy Engine   │───▶│    Targets    │  │
│  │   Request    │    │  (Cedar Eval)    │    │               │  │
│  └──────────────┘    └──────────────────┘    │ • Warranty    │  │
│                            │                  │ • Refund      │  │
│                       ┌────┴────┐            └───────────────┘  │
│                       │         │                                │
│                    PERMIT     DENY                               │
│                       │         │                                │
│                       ▼         ▼                                │
│                   Execute    Return                              │
│                    Tool      Error                               │
└─────────────────────────────────────────────────────────────────┘
```

## Step 0: Set Up Your Terminals

For this lab, you'll work with **two terminals side by side**:

1. **Terminal 1 (left):** The Streamlit frontend from Lab 6 — keep it running at `http://localhost:8501`
2. **Terminal 2 (right):** CLI commands for policy configuration

{{% notice warning %}}
Make sure your frontend from Lab 6 is still running. If not, restart it:
```bash
cd frontend && streamlit run app.py
```
{{% /notice %}}

## Step 1: Add the Refund Tool

### 1.1 Retrieve the Refund Lambda ARN

The workshop environment includes a pre-deployed Lambda function for processing refunds.

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
REFUND_LAMBDA_ARN=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/refund_lambda_arn \
  --query 'Parameter.Value' --output text)

echo "Refund Lambda ARN: $REFUND_LAMBDA_ARN"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$REFUND_LAMBDA_ARN = aws ssm get-parameter `
  --name /app/customersupport/agentcore/refund_lambda_arn `
  --query 'Parameter.Value' --output text

Write-Host "Refund Lambda ARN: $REFUND_LAMBDA_ARN"
```
{{< /tab >}}
{{< /tabs >}}

### 1.2 Create the Refund Tool Schema

Create `app/CustomerSupport/tool/refund_schema.json`:

```json
{
  "tools": [
    {
      "name": "process_refund",
      "description": "Process a refund for a customer order. Validates the order and initiates the refund for the specified amount.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "order_id": {
            "type": "string",
            "description": "The order ID to process refund for (e.g., ORD-12345)"
          },
          "amount": {
            "type": "integer",
            "description": "The refund amount in dollars (whole number)"
          },
          "reason": {
            "type": "string",
            "description": "The reason for the refund (e.g., 'defective item', 'wrong product shipped')"
          }
        },
        "required": ["order_id", "amount", "reason"]
      }
    }
  ]
}
```

{{% notice warning %}}
The `amount` field is defined as `integer` (not `number`). This is important because the Cedar policy will compare against this value numerically. Ensure the schema type matches what your Lambda expects.
{{% /notice %}}

### 1.3 Register the Refund Tool as a Gateway Target

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add gateway-target \
  --type lambda-function-arn \
  --name ProcessRefund \
  --lambda-arn $REFUND_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/refund_schema.json \
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add gateway-target `
  --type lambda-function-arn `
  --name ProcessRefund `
  --lambda-arn $REFUND_LAMBDA_ARN `
  --tool-schema-file app/CustomerSupport/tool/refund_schema.json `
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< /tabs >}}

### 1.4 Deploy and Test Without Policy

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore deploy -y -v
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore deploy -y -v
```
{{< /tab >}}
{{< /tabs >}}

Once deployed, open your Chat UI at `http://localhost:8501` and try:

> "I need a refund of $500 for order ORD-67890. Wrong item shipped."

Without any policy, the refund goes through for **any amount** — there's no authorization check. Any authenticated user can call any tool. This is the problem we'll solve next.

## Step 2: Create a Policy Engine

A Policy Engine is the container that holds your Cedar policies and attaches to a Gateway for enforcement.

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add policy-engine \
  --name CustomerSupportPolicyEngine \
  --description "Governs customer support agent tool access" \
  --attach-to-gateways my-gateway-secure \
  --attach-mode ENFORCE
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add policy-engine `
  --name CustomerSupportPolicyEngine `
  --description "Governs customer support agent tool access" `
  --attach-to-gateways my-gateway-secure `
  --attach-mode ENFORCE
```
{{< /tab >}}
{{< /tabs >}}

Expected output:

```
Added policy engine 'CustomerSupportPolicyEngine' attached to gateway 'my-gateway-secure' in ENFORCE mode.
```

{{% notice info %}}
**ENFORCE vs LOG_ONLY:** Start with `LOG_ONLY` in production to observe what would be blocked without impacting users. Switch to `ENFORCE` once you're confident the policies are correct. In this lab we use `ENFORCE` directly so you can see policies in action.
{{% /notice %}}

## Step 3: Create Cedar Policies

### 3.1 Retrieve the Gateway ARN

Cedar policies reference the Gateway as the `resource`. You need the full ARN:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
GATEWAY_ID=$(aws bedrock-agentcore-control list-gateways \
  --query "items[?contains(name, 'my-gateway-secure')].gatewayId | [0]" \
  --output text)

GATEWAY_ARN=$(aws bedrock-agentcore-control get-gateway \
  --gateway-identifier $GATEWAY_ID \
  --query "gatewayArn" --output text)

echo "Gateway ARN: $GATEWAY_ARN"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$GATEWAY_ID = aws bedrock-agentcore-control list-gateways `
  --query "items[?contains(name, 'my-gateway-secure')].gatewayId | [0]" `
  --output text

$GATEWAY_ARN = aws bedrock-agentcore-control get-gateway `
  --gateway-identifier $GATEWAY_ID `
  --query "gatewayArn" --output text

Write-Host "Gateway ARN: $GATEWAY_ARN"
```
{{< /tab >}}
{{< /tabs >}}

### 3.2 Policy 1: Refund Amount Limit

This policy permits the `process_refund` action **only when the refund amount is less than $100**:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add policy \
  --name refund_limit_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow refunds under 100 dollars only" \
  --statement 'permit(
    principal,
    action == AgentCore::Action::"ProcessRefund___process_refund",
    resource == AgentCore::Gateway::"'"${GATEWAY_ARN}"'"
  ) when {
    context.input.amount < 100
  };'
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add policy `
  --name refund_limit_policy `
  --engine CustomerSupportPolicyEngine `
  --description "Allow refunds under 100 dollars only" `
  --statement "permit(principal, action == AgentCore::Action::""ProcessRefund___process_refund"", resource == AgentCore::Gateway::""${GATEWAY_ARN}"") when { context.input.amount < 100 };"
```
{{< /tab >}}
{{< /tabs >}}

**Cedar policy breakdown:**

```cedar
permit(
  principal,                                              // Any authenticated principal
  action == AgentCore::Action::"ProcessRefund___process_refund",  // This specific tool action
  resource == AgentCore::Gateway::"arn:aws:..."           // On this specific Gateway
) when {
  context.input.amount < 100                              // Only when amount < 100
};
```

| Element | Meaning |
|---------|---------|
| `principal` | Any authenticated user (no restriction on who) |
| `action` | The tool action in format `TargetName___tool_name` |
| `resource` | The Gateway ARN where this policy applies |
| `when { ... }` | Condition that must be true for the permit to apply |
| `context.input.amount` | The `amount` field from the tool's input parameters |

### 3.3 Policy 2: Warranty Check Always Allowed

This policy permits **any authenticated OAuth user** to check warranties with no additional conditions:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add policy \
  --name warranty_check_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow all authenticated users to check warranties" \
  --statement 'permit(
    principal,
    action == AgentCore::Action::"WarrantyCheck___check_warranty",
    resource == AgentCore::Gateway::"'"${GATEWAY_ARN}"'"
  ) when {
    (principal is AgentCore::OAuthUser)
  };'
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add policy `
  --name warranty_check_policy `
  --engine CustomerSupportPolicyEngine `
  --description "Allow all authenticated users to check warranties" `
  --statement "permit(principal, action == AgentCore::Action::""WarrantyCheck___check_warranty"", resource == AgentCore::Gateway::""${GATEWAY_ARN}"") when { (principal is AgentCore::OAuthUser) };"
```
{{< /tab >}}
{{< /tabs >}}

### 3.4 Deploy the Policies

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore deploy -y -v
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore deploy -y -v
```
{{< /tab >}}
{{< /tabs >}}

Expected deployment output:

```
✓ Load deployment target
✓ Validate project
✓ Build CDK project
✓ Synthesize CloudFormation
✓ Deploy to AWS
  - AWS::BedrockAgentCore::PolicyEngine (CustomerSupportPolicyEngine)
  - AWS::BedrockAgentCore::Policy (refund_limit_policy)
  - AWS::BedrockAgentCore::Policy (warranty_check_policy)
  - AWS::BedrockAgentCore::GatewayTarget (ProcessRefund) [new]
✓ Persist deployment state
✓ Deployed to 'default'
```

## Step 4: Test Policy Enforcement via Chat UI

Open `http://localhost:8501` in your browser and sign in.

### Test 1 — Small Refund (✅ Should Succeed)

Type in the chat:

> "I need a refund of $50 for order ORD-12345. The item arrived damaged."

**Expected:** The agent calls `process_refund` with amount=50. Since 50 < 100, the Cedar policy **permits** the action. You'll see a confirmation that the refund was processed.

### Test 2 — Large Refund (❌ Should Be Denied)

Type in the chat:

> "Can you process a refund of $500 for order ORD-67890? Wrong product was shipped."

**Expected:** The agent attempts to call `process_refund` with amount=500. Since 500 ≥ 100, the Cedar policy **denies** the action. The Gateway returns an authorization error, and the agent informs you it cannot process the refund.

{{% notice note %}}
The agent itself doesn't know about the $100 limit — it tries to invoke the tool normally. The **Gateway** enforces the policy at the boundary and returns an error that the agent then relays to the user. This separation of concerns means the agent code never needs to change when policies are updated.
{{% /notice %}}

### Test 3 — Warranty Check (✅ Should Succeed)

Type in the chat:

> "Check the warranty for PROD-002"

**Expected:** The agent calls `check_warranty`. Since the user is an authenticated OAuth user, the Cedar policy **permits** the action. Warranty information is returned normally.

### Test 4 — Unregistered Tool (❌ Should Be Denied)

If you try to invoke a tool that has **no matching policy**, it will be denied by the default-deny rule. Only actions explicitly permitted by a Cedar policy can proceed.

## Step 5: (Bonus) Generate Policy from Natural Language

AgentCore can generate Cedar policies from natural language descriptions:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add policy \
  --name refund_reason_policy \
  --engine CustomerSupportPolicyEngine \
  --generate "Forbid refunds when the reason does not contain the word defective" \
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add policy `
  --name refund_reason_policy `
  --engine CustomerSupportPolicyEngine `
  --generate "Forbid refunds when the reason does not contain the word defective" `
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< /tabs >}}

The CLI uses an LLM to translate your natural language description into a valid Cedar policy. Review the generated policy before deploying:

```bash
agentcore show policy --name refund_reason_policy --engine CustomerSupportPolicyEngine
```

{{% notice warning %}}
Always review generated policies before deploying to production. The LLM-generated Cedar syntax should be validated for correctness and tested in `LOG_ONLY` mode first.
{{% /notice %}}

## What Just Happened?

### Before (No Policies)

| Scenario | Result |
|----------|--------|
| Any user requests $10,000 refund | ✅ Processed (dangerous!) |
| Any user checks warranty | ✅ Works |
| Agent bypasses rules via prompt injection | ✅ Possible |

### After (Cedar Policies)

| Scenario | Result |
|----------|--------|
| Refund < $100 | ✅ Permitted by `refund_limit_policy` |
| Refund ≥ $100 | ❌ Denied by default (no matching permit) |
| Warranty check by OAuth user | ✅ Permitted by `warranty_check_policy` |
| Agent bypasses rules via prompt injection | ❌ Impossible — policies evaluated outside agent |

### Key Takeaways

- **Authentication ≠ Authorization** — JWT tells you *who*; Cedar tells you *what they can do*
- **Deterministic enforcement** — Same request → same decision, every time
- **External to agent** — Agent code can't bypass policies; they're enforced at Gateway boundary
- **Composable** — Multiple policies combine; any `permit` that matches grants access
- **Auditable** — Every decision is logged with the policy that triggered it

## Congratulations!

You've added deterministic governance to your agent:

- ✅ **Policy Engine** created and attached in ENFORCE mode
- ✅ **Cedar policy for refund limits** — amount-based conditional access
- ✅ **Cedar policy for warranty access** — principal-type-based access
- ✅ **Default deny** — everything not explicitly permitted is blocked
- ✅ **Tested enforcement** — small refund passes, large refund blocked, warranty works

### What's Next

In Lab 8, you'll build a **zero-code agent** using AgentCore Harness — no Python, no dependencies, just CLI configuration.

→ Next: [Lab 8: Zero-Code Agents with AgentCore Harness]({{< ref "lab8-harness" >}})

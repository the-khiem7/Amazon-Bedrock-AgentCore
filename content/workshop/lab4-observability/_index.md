---
title: "Lab 4: Securing and Observing in Production"
date: 2026-04-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Lab 4: Securing and Observing in Production

⏱️ Estimated time: ~15 minutes

### Overview

In this lab, you'll explore the production capabilities already active in your deployed agent: session continuity, observability (traces, metrics, logs), runtime management, and JWT-based security.

![Full architecture diagram showing AgentCore Identity, Observability, and Cognito securing and monitoring the agent](/images/workshop/lab4_architecture_diagram.png)

### Step 1: Verify Your Deployment

```bash
agentcore status
```

You should see all resources: CustomerSupport Runtime (READY), SharedMemory (Deployed), my-gateway (Deployed).

### Step 2: Test Session Continuity

Session 1:
```bash
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "My name is Carlos and I just bought a Mechanical Keyboard" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Carlos" --stream

agentcore invoke "What did I just buy?" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Carlos" --stream
```

Session 2 (different context):
```bash
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What did I just buy?" \
  --session-id $SESSION_2 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: JohnDoe" --stream
```

### Step 3: Explore Observability

View traces:
```bash
agentcore traces list --limit 10
agentcore traces get <trace-id> --output trace.json
```

Stream logs:
```bash
agentcore logs
agentcore logs --since 1h --level error
agentcore logs --since 1h --query "warranty"
```

In CloudWatch Console: GenAI Observability → Bedrock AgentCore → Agents → Sessions → Traces.

### Step 4: Secure with Cognito Authentication

Retrieve Cognito config:
```bash
COGNITO_DISCOVERY_URL=$(aws ssm get-parameter --name /app/customersupport/agentcore/cognito_discovery_url --query 'Parameter.Value' --output text)
COGNITO_CLIENT_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/client_id --query 'Parameter.Value' --output text)
COGNITO_POOL_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/pool_id --query 'Parameter.Value' --output text)
```

Update `agentcore/agentcore.json` to add `authorizerType` and `authorizerConfiguration`.

Deploy:
```bash
agentcore validate
agentcore deploy -y -v
```

Create a test user and obtain a token:
```bash
aws cognito-idp admin-create-user \
  --user-pool-id $COGNITO_POOL_ID \
  --username workshopuser@example.com \
  --temporary-password 'TempPass1!' \
  --user-attributes Name=email,Value=workshopuser@example.com Name=email_verified,Value=true \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password \
  --user-pool-id $COGNITO_POOL_ID \
  --username workshopuser@example.com \
  --password 'WorkshopPass1!' --permanent

TOKEN=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=workshopuser@example.com,PASSWORD='WorkshopPass1!' \
  --query 'AuthenticationResult.AccessToken' --output text)

agentcore invoke "What's the return policy for electronics?" \
  --session-id $SESSION_3 --bearer-token "$TOKEN" --stream

# Without token (should be rejected):
agentcore invoke "What's the return policy for electronics?" \
  --session-id $SESSION_3 --stream --json
```

### Step 5: Secure Your Gateway

```bash
agentcore remove gateway --name my-gateway -y

agentcore add gateway --name my-gateway-secure --runtimes CustomerSupport \
  --authorizer-type CUSTOM_JWT \
  --discovery-url $COGNITO_DISCOVERY_URL \
  --allowed-clients $COGNITO_CLIENT_ID,$COGNITO_WEB_CLIENT_ID

agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway-secure
```

Update `mcp_client/client.py` to use the new `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL` and pass auth header.

Deploy:
```bash
agentcore deploy -y -v
```

### Congratulations!

Your agent is now secured with Cognito JWT authentication and fully observable with CloudWatch traces and logs.

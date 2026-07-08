---
title: "Lab 4: Bảo mật và Quan sát trong Môi trường Sản xuất"
date: 2026-04-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Lab 4: Bảo mật và Quan sát trong Môi trường Sản xuất

⏱️ Thời gian dự kiến: ~15 phút

### Tổng quan

Trong bài lab này, bạn sẽ khám phá các khả năng sản xuất đã được kích hoạt trong agent của bạn: tính liên tục của phiên làm việc, khả năng quan sát (traces, metrics, logs), quản lý runtime, và bảo mật dựa trên JWT.

![Sơ đồ kiến trúc đầy đủ cho thấy AgentCore Identity, Observability và Cognito bảo mật và giám sát agent](/images/workshop/lab4_architecture_diagram.png)

### Bước 1: Xác minh Triển khai của Bạn

```bash
agentcore status
```

Bạn sẽ thấy tất cả các tài nguyên: CustomerSupport Runtime (READY), SharedMemory (Deployed), my-gateway (Deployed).

### Bước 2: Kiểm tra Tính Liên tục của Phiên

Phiên 1:
```bash
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "My name is Carlos and I just bought a Mechanical Keyboard" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Carlos" --stream

agentcore invoke "What did I just buy?" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Carlos" --stream
```

Phiên 2 (ngữ cảnh khác):
```bash
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What did I just buy?" \
  --session-id $SESSION_2 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: JohnDoe" --stream
```

### Bước 3: Khám phá Khả năng Quan sát

Xem traces:
```bash
agentcore traces list --limit 10
agentcore traces get <trace-id> --output trace.json
```

Truyền log theo thời gian thực:
```bash
agentcore logs
agentcore logs --since 1h --level error
agentcore logs --since 1h --query "warranty"
```

Trong CloudWatch Console: GenAI Observability → Bedrock AgentCore → Agents → Sessions → Traces.

### Bước 4: Bảo mật với Xác thực Cognito

Lấy cấu hình Cognito:
```bash
COGNITO_DISCOVERY_URL=$(aws ssm get-parameter --name /app/customersupport/agentcore/cognito_discovery_url --query 'Parameter.Value' --output text)
COGNITO_CLIENT_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/client_id --query 'Parameter.Value' --output text)
COGNITO_POOL_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/pool_id --query 'Parameter.Value' --output text)
```

Cập nhật `agentcore/agentcore.json` để thêm `authorizerType` và `authorizerConfiguration`.

Triển khai:
```bash
agentcore validate
agentcore deploy -y -v
```

Tạo người dùng thử nghiệm và lấy token:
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

### Bước 5: Bảo mật Gateway của Bạn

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

Cập nhật `mcp_client/client.py` để sử dụng `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL` mới và truyền auth header.

Triển khai:
```bash
agentcore deploy -y -v
```

### Chúc mừng!

Agent của bạn hiện đã được bảo mật với xác thực JWT Cognito và có khả năng quan sát đầy đủ với traces và logs CloudWatch.

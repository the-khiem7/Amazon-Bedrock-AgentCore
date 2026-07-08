---
title: "Lab 8: Tác nhân Không Mã với AgentCore Harness"
date: 2026-04-29
weight: 9
chapter: false
pre: " <b> 9. </b> "
---

## Lab 8: Tác nhân Không Mã với AgentCore Harness

⏱️ Thời gian ước tính: ~25 phút

### Tổng quan

Trong bảy lab trước, bạn đã xây dựng một tác nhân hỗ trợ khách hàng từ đầu. Nhưng nếu bạn không cần điều phối tùy chỉnh thì sao? AgentCore Harness là một cách khai báo, không cần viết mã để tạo và triển khai tác nhân chỉ bằng cấu hình CLI.

### Bước 1: Tạo Harness

```bash
agentcore add harness \
  --name OrderResearchAgent \
  --model-provider bedrock \
  --model-id us.anthropic.claude-sonnet-4-5-20250929-v1:0 \
  --system-prompt "You are an order research specialist..." \
  --tools agentcore_code_interpreter
```

### Bước 2: Kết nối Gateway Đã Bảo mật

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

### Bước 3: Triển khai

```bash
agentcore deploy -y -v
```

### Bước 4: Kiểm thử

```bash
SESSION=$(uuidgen)
agentcore invoke --harness OrderResearchAgent \
  --session-id "$SESSION" \
  --actor-id "analyst-1" \
  "Check the warranty for PROD-001 and PROD-003..."
```

### Bước 5: Truy cập Shell

```bash
agentcore invoke --exec --harness OrderResearchAgent \
  --session-id "$SESSION" \
  "python3 --version && ls -la /tmp/"
```

### Bước 6: Lưu trữ Tệp Tin

Các tệp được tạo trong một lần gọi sẽ tồn tại trong cùng phiên làm việc.

### Bước 7: Ghi đè Mô hình Theo Lần Gọi

```bash
agentcore invoke --harness OrderResearchAgent \
  --model-id us.amazon.nova-2-lite-v1:0 \
  --session-id "$SESSION" \
  --actor-id "analyst-1" \
  "Summarize the warranty report..."
```

### Bước 8: Xác minh Thực thi Chính sách

Các chính sách Cedar từ Lab 7 tự động bảo vệ Gateway. Kiểm thử bằng một yêu cầu hoàn tiền lớn.

### Bước 9: Human-in-the-Loop

Thêm một công cụ hàm nội tuyến và tạo script kiểm thử Python cho luồng tạm dừng/tiếp tục HITL.

### Chúc mừng!

Bạn đã xây dựng một tác nhân không cần viết mã chỉ bằng lệnh CLI — không yêu cầu tệp Python nào.

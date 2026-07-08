---
title: "Lab 7: Quản lý Hành động Tác nhân bằng Chính sách"
date: 2026-04-29
weight: 8
chapter: false
pre: " <b> 8. </b> "
---

## Lab 7: Quản lý Hành động Tác nhân bằng Chính sách

⏱️ Thời gian ước tính: ~20 phút

### Tổng quan

Tác nhân của bạn đã được triển khai, bảo mật bằng xác thực JWT và giám sát bằng các bài đánh giá. Nhưng xác thực chỉ trả lời "ai đang gọi?" — nó không trả lời "họ được phép làm gì?"

AgentCore Policy giải quyết vấn đề này bằng cách thêm phân quyền chi tiết tại ranh giới Gateway sử dụng chính sách Cedar. Các chính sách được đánh giá một cách xác định bên ngoài mã của tác nhân, do đó tác nhân không thể vô tình vượt qua chúng.

### Các Khái niệm Chính

- **Policy Engine** — Một container cho các chính sách Cedar để đánh giá các yêu cầu ủy quyền
- **Cedar Policy** — Một quy tắc khai báo cho phép hoặc từ chối truy cập vào một công cụ dựa trên điều kiện
- **Chế độ ENFORCE** — Các quyết định chính sách được thực thi; các yêu cầu bị từ chối sẽ bị chặn tại Gateway
- **Chế độ LOG_ONLY** — Các quyết định chính sách được ghi lại nhưng không được thực thi (hữu ích cho kiểm thử)
- **Default Deny** — Tất cả hành động đều bị từ chối trừ khi được cho phép rõ ràng bởi chính sách Cedar

### Bước 1: Thêm Công cụ Hoàn tiền

```bash
REFUND_LAMBDA_ARN=$(aws ssm get-parameter --name /app/customersupport/agentcore/refund_lambda_arn --query 'Parameter.Value' --output text)
```

Tạo `app/CustomerSupport/tool/refund_schema.json` với công cụ `process_refund` (order_id, amount dạng số nguyên, reason).

```bash
agentcore add gateway-target \
  --type lambda-function-arn \
  --name ProcessRefund \
  --lambda-arn $REFUND_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/refund_schema.json \
  --gateway my-gateway-secure

agentcore deploy -y -v
```

### Bước 2: Tạo Policy Engine

```bash
agentcore add policy-engine \
  --name CustomerSupportPolicyEngine \
  --description "Governs customer support agent tool access" \
  --attach-to-gateways my-gateway-secure \
  --attach-mode ENFORCE
```

### Bước 3: Tạo Chính sách Cedar

Lấy Gateway ARN:

```bash
GATEWAY_ID=$(aws bedrock-agentcore-control list-gateways --query "items[?contains(name, 'my-gateway-secure')].gatewayId | [0]" --output text)
GATEWAY_ARN=$(aws bedrock-agentcore-control get-gateway --gateway-identifier $GATEWAY_ID --query "gatewayArn" --output text)
```

Chính sách 1 — Giới hạn hoàn tiền ($100):

```bash
agentcore add policy \
  --name refund_limit_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow refunds under 100 dollars only" \
  --statement "permit(principal, action == AgentCore::Action::\"ProcessRefund___process_refund\", resource == AgentCore::Gateway::\"${GATEWAY_ARN}\") when { context.input.amount < 100 };"
```

Chính sách 2 — Truy cập kiểm tra bảo hành:

```bash
agentcore add policy \
  --name warranty_check_policy \
  --engine CustomerSupportPolicyEngine \
  --description "Allow all authenticated users to check warranties" \
  --statement "permit(principal, action == AgentCore::Action::\"WarrantyCheck___check_warranty\", resource == AgentCore::Gateway::\"${GATEWAY_ARN}\") when { (principal is AgentCore::OAuthUser) };"
```

Triển khai:

```bash
agentcore deploy -y -v
```

### Bước 4: Kiểm thử Thực thi Chính sách

Mở http://localhost:8501 và đăng nhập.

- Kiểm thử 1 — Hoàn tiền nhỏ (sẽ thành công): "I need a refund of $50 for order ORD-12345. The item arrived damaged."
- Kiểm thử 2 — Hoàn tiền lớn (sẽ bị từ chối): "Can you process a refund of $500 for order ORD-67890?"
- Kiểm thử 3 — Kiểm tra bảo hành (sẽ thành công): "Check the warranty for PROD-002"

### Bước 5: (Bonus) Tạo Chính sách từ Ngôn ngữ Tự nhiên

```bash
agentcore add policy \
  --name refund_reason_policy \
  --engine CustomerSupportPolicyEngine \
  --generate "Forbid refunds when the reason does not contain the word defective" \
  --gateway my-gateway-secure
```

### Tại sao Điều này Quan trọng

Không có chính sách: bất kỳ người dùng đã xác thực nào cũng có thể gọi bất kỳ công cụ nào. Có chính sách: kiểm soát chi tiết, thực thi xác định tại ranh giới Gateway, nhật ký kiểm toán, không cần thay đổi mã.

### Chúc mừng!

Tác nhân của bạn hiện đã có khả năng quản trị xác định với các chính sách Cedar.

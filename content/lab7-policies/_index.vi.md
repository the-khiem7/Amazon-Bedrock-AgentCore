---
title: "Lab 7: Quản trị hành vi Agent với Policies"
date: 2026-04-29
weight: 8
chapter: false
pre: " <b> 7. </b> "
---

**⏱️ Thời gian ước tính: ~20 phút**

## Giới thiệu

Agent của bạn đã được triển khai, bảo mật bằng xác thực JWT, và giám sát bằng evaluations. Nhưng xác thực chỉ trả lời **"ai đang gọi?"** — nó không trả lời **"họ được phép làm gì?"**

AgentCore Policy giải quyết vấn đề này bằng cách thêm **phân quyền chi tiết** tại ranh giới Gateway sử dụng [chính sách Cedar](https://www.cedarpolicy.com/). Các chính sách được đánh giá một cách xác định (deterministic) bên ngoài mã của agent, do đó agent không thể vô tình vượt qua chúng.

**Kịch bản:** Bạn sẽ thêm một **công cụ hoàn tiền** cho agent và sau đó tạo các chính sách Cedar để:
- Cho phép hoàn tiền chỉ dưới $100
- Cho phép kiểm tra bảo hành cho tất cả người dùng đã xác thực
- Từ chối mọi thứ khác theo mặc định

## Các Khái niệm Chính

| Khái niệm | Mô tả |
|-----------|--------|
| **Policy Engine** | Một container cho các chính sách Cedar đánh giá các yêu cầu phân quyền tại ranh giới Gateway |
| **Cedar Policy** | Một quy tắc khai báo cho phép hoặc từ chối truy cập vào một công cụ dựa trên điều kiện |
| **Chế độ ENFORCE** | Các quyết định chính sách được thực thi; các yêu cầu bị từ chối sẽ bị chặn tại Gateway |
| **Chế độ LOG_ONLY** | Các quyết định chính sách được ghi lại nhưng không thực thi (hữu ích cho kiểm thử trước khi chính thức) |
| **Default Deny** | Tất cả hành động đều bị từ chối trừ khi được cho phép rõ ràng bởi chính sách Cedar |

{{% notice info %}}
Cedar là một ngôn ngữ chính sách mã nguồn mở được tạo bởi AWS. Nó được thiết kế để diễn đạt phân quyền chi tiết ở định dạng dễ đọc, dễ phân tích. Các chính sách Cedar được đánh giá theo kiểu xác định — cùng một yêu cầu luôn nhận được cùng một quyết định.
{{% /notice %}}

## Kiến trúc

```
┌─────────────────────────────────────────────────────────────────┐
│                        AgentCore Gateway                         │
│                                                                  │
│  ┌──────────────┐    ┌──────────────────┐    ┌───────────────┐  │
│  │   Yêu cầu   │───▶│  Policy Engine   │───▶│   Targets     │  │
│  │   Đến        │    │  (Cedar Eval)    │    │               │  │
│  └──────────────┘    └──────────────────┘    │ • Warranty    │  │
│                            │                  │ • Refund      │  │
│                       ┌────┴────┐            └───────────────┘  │
│                       │         │                                │
│                    PERMIT     DENY                               │
│                       │         │                                │
│                       ▼         ▼                                │
│                   Thực thi   Trả về                              │
│                    Tool      Lỗi                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Bước 0: Thiết lập Terminal

Cho lab này, bạn sẽ làm việc với **hai terminal cạnh nhau**:

1. **Terminal 1 (trái):** Giao diện Streamlit từ Lab 6 — giữ chạy tại `http://localhost:8501`
2. **Terminal 2 (phải):** Các lệnh CLI cho cấu hình chính sách

{{% notice warning %}}
Đảm bảo frontend từ Lab 6 vẫn đang chạy. Nếu không, khởi động lại:
```bash
cd frontend && streamlit run app.py
```
{{% /notice %}}

## Bước 1: Thêm Công cụ Hoàn tiền

### 1.1 Lấy ARN của Lambda Hoàn tiền

Môi trường workshop bao gồm một Lambda function đã được triển khai sẵn để xử lý hoàn tiền.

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

### 1.2 Tạo Schema cho Công cụ Hoàn tiền

Tạo file `app/CustomerSupport/tool/refund_schema.json`:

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
Trường `amount` được định nghĩa là `integer` (không phải `number`). Điều này quan trọng vì chính sách Cedar sẽ so sánh giá trị này theo kiểu số. Đảm bảo kiểu schema khớp với những gì Lambda mong đợi.
{{% /notice %}}

### 1.3 Đăng ký Công cụ Hoàn tiền là Gateway Target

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

### 1.4 Triển khai và Kiểm thử Không có Chính sách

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

Sau khi triển khai, mở Chat UI tại `http://localhost:8501` và thử:

> "I need a refund of $500 for order ORD-67890. Wrong item shipped."

Khi chưa có chính sách, hoàn tiền sẽ được xử lý cho **bất kỳ số tiền nào** — không có kiểm tra phân quyền. Bất kỳ người dùng đã xác thực nào cũng có thể gọi bất kỳ công cụ nào. Đây là vấn đề chúng ta sẽ giải quyết tiếp theo.

## Bước 2: Tạo Policy Engine

Policy Engine là container chứa các chính sách Cedar và gắn vào Gateway để thực thi.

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

Kết quả mong đợi:

```
Added policy engine 'CustomerSupportPolicyEngine' attached to gateway 'my-gateway-secure' in ENFORCE mode.
```

{{% notice info %}}
**ENFORCE vs LOG_ONLY:** Trong môi trường production, hãy bắt đầu với `LOG_ONLY` để quan sát những gì sẽ bị chặn mà không ảnh hưởng đến người dùng. Chuyển sang `ENFORCE` khi bạn đã tin tưởng các chính sách đúng. Trong lab này chúng ta sử dụng `ENFORCE` trực tiếp để bạn có thể thấy chính sách hoạt động.
{{% /notice %}}

## Bước 3: Tạo Chính sách Cedar

### 3.1 Lấy Gateway ARN

Chính sách Cedar tham chiếu Gateway là `resource`. Bạn cần ARN đầy đủ:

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

### 3.2 Chính sách 1: Giới hạn Số tiền Hoàn

Chính sách này cho phép hành động `process_refund` **chỉ khi số tiền hoàn dưới $100**:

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

**Phân tích chính sách Cedar:**

```cedar
permit(
  principal,                                              // Bất kỳ principal đã xác thực nào
  action == AgentCore::Action::"ProcessRefund___process_refund",  // Hành động tool cụ thể này
  resource == AgentCore::Gateway::"arn:aws:..."           // Trên Gateway cụ thể này
) when {
  context.input.amount < 100                              // Chỉ khi amount < 100
};
```

| Phần tử | Ý nghĩa |
|---------|---------|
| `principal` | Bất kỳ người dùng đã xác thực nào (không giới hạn ai) |
| `action` | Hành động tool theo định dạng `TargetName___tool_name` |
| `resource` | ARN của Gateway nơi chính sách này áp dụng |
| `when { ... }` | Điều kiện phải đúng để permit áp dụng |
| `context.input.amount` | Trường `amount` từ tham số đầu vào của tool |

### 3.3 Chính sách 2: Kiểm tra Bảo hành Luôn Được Phép

Chính sách này cho phép **bất kỳ người dùng OAuth đã xác thực nào** kiểm tra bảo hành mà không có điều kiện bổ sung:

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

### 3.4 Triển khai Chính sách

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

Kết quả triển khai mong đợi:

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

## Bước 4: Kiểm thử Thực thi Chính sách qua Chat UI

Mở `http://localhost:8501` trong trình duyệt và đăng nhập.

### Kiểm thử 1 — Hoàn tiền Nhỏ (✅ Sẽ Thành công)

Nhập vào chat:

> "I need a refund of $50 for order ORD-12345. The item arrived damaged."

**Mong đợi:** Agent gọi `process_refund` với amount=50. Vì 50 < 100, chính sách Cedar **cho phép** hành động. Bạn sẽ thấy xác nhận hoàn tiền đã được xử lý.

### Kiểm thử 2 — Hoàn tiền Lớn (❌ Sẽ Bị Từ chối)

Nhập vào chat:

> "Can you process a refund of $500 for order ORD-67890? Wrong product was shipped."

**Mong đợi:** Agent cố gọi `process_refund` với amount=500. Vì 500 ≥ 100, chính sách Cedar **từ chối** hành động. Gateway trả về lỗi phân quyền, và agent thông báo cho bạn rằng nó không thể xử lý hoàn tiền.

{{% notice note %}}
Agent không biết về giới hạn $100 — nó cố gắng gọi tool bình thường. **Gateway** thực thi chính sách tại ranh giới và trả về lỗi mà agent sau đó chuyển tiếp cho người dùng. Sự tách biệt trách nhiệm này có nghĩa là mã agent không bao giờ cần thay đổi khi chính sách được cập nhật.
{{% /notice %}}

### Kiểm thử 3 — Kiểm tra Bảo hành (✅ Sẽ Thành công)

Nhập vào chat:

> "Check the warranty for PROD-002"

**Mong đợi:** Agent gọi `check_warranty`. Vì người dùng là người dùng OAuth đã xác thực, chính sách Cedar **cho phép** hành động. Thông tin bảo hành được trả về bình thường.

### Kiểm thử 4 — Tool Không Đăng ký (❌ Sẽ Bị Từ chối)

Nếu bạn cố gọi một tool mà **không có chính sách phù hợp**, nó sẽ bị từ chối bởi quy tắc default-deny. Chỉ có hành động được phép rõ ràng bởi chính sách Cedar mới có thể tiến hành.

## Bước 5: (Bonus) Tạo Chính sách từ Ngôn ngữ Tự nhiên

AgentCore có thể tạo chính sách Cedar từ mô tả bằng ngôn ngữ tự nhiên:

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

CLI sử dụng LLM để dịch mô tả ngôn ngữ tự nhiên thành chính sách Cedar hợp lệ. Xem lại chính sách được tạo trước khi triển khai:

```bash
agentcore show policy --name refund_reason_policy --engine CustomerSupportPolicyEngine
```

{{% notice warning %}}
Luôn xem lại các chính sách được tạo trước khi triển khai lên production. Cú pháp Cedar do LLM tạo nên được xác nhận tính đúng đắn và thử nghiệm ở chế độ `LOG_ONLY` trước.
{{% /notice %}}

## Điều gì Vừa Xảy ra?

### Trước (Không có Chính sách)

| Kịch bản | Kết quả |
|----------|---------|
| Bất kỳ người dùng nào yêu cầu hoàn $10,000 | ✅ Được xử lý (nguy hiểm!) |
| Bất kỳ người dùng nào kiểm tra bảo hành | ✅ Hoạt động |
| Agent vượt qua quy tắc qua prompt injection | ✅ Có thể |

### Sau (Chính sách Cedar)

| Kịch bản | Kết quả |
|----------|---------|
| Hoàn tiền < $100 | ✅ Được phép bởi `refund_limit_policy` |
| Hoàn tiền ≥ $100 | ❌ Bị từ chối theo mặc định (không có permit phù hợp) |
| Kiểm tra bảo hành bởi người dùng OAuth | ✅ Được phép bởi `warranty_check_policy` |
| Agent vượt qua quy tắc qua prompt injection | ❌ Không thể — chính sách được đánh giá bên ngoài agent |

### Điểm Chính

- **Xác thực ≠ Phân quyền** — JWT cho biết *ai*; Cedar cho biết *họ được làm gì*
- **Thực thi xác định** — Cùng yêu cầu → cùng quyết định, mọi lúc
- **Bên ngoài agent** — Mã agent không thể vượt qua chính sách; chúng được thực thi tại ranh giới Gateway
- **Có thể kết hợp** — Nhiều chính sách kết hợp; bất kỳ `permit` nào phù hợp sẽ cấp quyền
- **Có thể kiểm toán** — Mọi quyết định đều được ghi lại cùng chính sách đã kích hoạt

## Chúc mừng!

Bạn đã thêm quản trị xác định vào agent của mình:

- ✅ **Policy Engine** được tạo và gắn ở chế độ ENFORCE
- ✅ **Chính sách Cedar cho giới hạn hoàn tiền** — quyền truy cập có điều kiện dựa trên số tiền
- ✅ **Chính sách Cedar cho truy cập bảo hành** — quyền truy cập dựa trên loại principal
- ✅ **Default deny** — mọi thứ không được phép rõ ràng đều bị chặn
- ✅ **Đã kiểm thử thực thi** — hoàn tiền nhỏ thành công, hoàn tiền lớn bị chặn, bảo hành hoạt động

### Tiếp theo

Trong Lab 8, bạn sẽ xây dựng một **agent không cần code** sử dụng AgentCore Harness — không Python, không dependencies, chỉ cấu hình CLI.

→ Tiếp: [Lab 8: Agent Không cần Code với AgentCore Harness]({{< ref "lab8-harness" >}})

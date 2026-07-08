---
title: "Lab 5: Đánh giá Chất lượng Agent"
date: 2026-04-29
weight: 6
chapter: false
pre: " <b> 5. </b> "
---

**⏱️ Thời gian ước tính: ~15 phút**

## Tổng quan

Agent hỗ trợ khách hàng của bạn đã được triển khai và chạy trong production với khả năng quan sát đầy đủ (Lab 4). Bạn có thể thấy traces, logs và metrics — nhưng làm sao biết agent của bạn thực sự hoạt động **tốt** hay không? Khách hàng có nhận được câu trả lời chính xác không? Agent có chọn đúng công cụ không?

Trong lab này, bạn sẽ thiết lập **giám sát chất lượng liên tục** sử dụng AgentCore Evaluations. Hệ thống này tự động đánh giá hiệu suất agent bằng các bộ đánh giá tích hợp, chấm điểm mọi tương tác được lấy mẫu.

### Bạn sẽ học được gì

- Cấu hình đánh giá trực tuyến với các bộ đánh giá tích hợp
- Tạo các tương tác kiểm thử để sinh dữ liệu đánh giá
- Chạy đánh giá theo yêu cầu để nhận phản hồi ngay lập tức
- Xem và diễn giải kết quả đánh giá qua CLI và CloudWatch

### Cách Online Evaluation hoạt động

Đánh giá trực tuyến liên tục giám sát agent đã triển khai qua ba giai đoạn:

| Giai đoạn | Mô tả |
|-----------|-------|
| **Sampling** | Một tỷ lệ phần trăm phiên có thể cấu hình được chọn để đánh giá |
| **Evaluation** | Các bộ đánh giá tích hợp đánh giá từng phiên được chọn theo tiêu chí chất lượng |
| **Monitoring** | Kết quả đổ vào bảng điều khiển CloudWatch GenAI Observability để theo dõi xu hướng |

### Các bộ đánh giá tích hợp

| Bộ đánh giá | Đo lường điều gì |
|-------------|-----------------|
| `Builtin.GoalSuccessRate` | Agent có đạt được mục tiêu mà khách hàng đề ra không? |
| `Builtin.Correctness` | Các phản hồi của agent có chính xác về mặt thực tế và nhất quán không? |
| `Builtin.ToolSelectionAccuracy` | Agent có chọn đúng công cụ phù hợp cho yêu cầu không? |

## Bước 1: Tạo cấu hình Online Evaluation

Thêm cấu hình đánh giá trực tuyến giám sát cả ba chiều chất lượng:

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

Kết quả mong đợi:

```
Added online eval 'QualityMonitor'
  Runtime: CustomerSupport
  Evaluators: Builtin.GoalSuccessRate, Builtin.Correctness, Builtin.ToolSelectionAccuracy
  Sampling Rate: 100%
  Status: ENABLED
```

{{% notice info %}}
Chúng ta sử dụng **tỷ lệ lấy mẫu 100%** cho workshop này để mọi tương tác đều tạo dữ liệu đánh giá. Trong production, hãy dùng **10–20%** để cân bằng giữa khả năng quan sát với chi phí và overhead hiệu suất.
{{% /notice %}}

## Bước 2: Triển khai

Triển khai cấu hình đánh giá lên runtime:

```bash
agentcore deploy -y -v
```

Xác minh đánh giá đang hoạt động:

```bash
agentcore status
```

Kết quả mong đợi bao gồm:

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
Nếu đánh giá hiển thị trạng thái `DISABLED`, hãy kích hoạt thủ công:
```bash
agentcore resume online-eval QualityMonitor
```
{{% /notice %}}

## Bước 3: Tạo các tương tác kiểm thử

Bây giờ tạo một số tương tác kiểm thử bao phủ các kịch bản khác nhau. Các bộ đánh giá sẽ tự động chấm điểm từng tương tác.

### Lấy Token xác thực

Nếu token từ Lab 4 đã hết hạn, hãy lấy token mới:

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

### Chạy các lệnh gọi kiểm thử

Gửi 5 tương tác bao phủ các khả năng khác nhau của agent:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Test 1: Tra cứu thông tin sản phẩm
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What can you tell me about the Smart Watch?" \
  --session-id $SESSION_1 --bearer-token "$TOKEN" --stream

# Test 2: Truy vấn chính sách đổi trả
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "I bought headphones last week but they're not working. What's the return policy for audio products?" \
  --session-id $SESSION_2 --bearer-token "$TOKEN" --stream

# Test 3: Kiểm tra bảo hành (sử dụng công cụ Gateway)
SESSION_3=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "Check the warranty status for product PROD-001" \
  --session-id $SESSION_3 --bearer-token "$TOKEN" --stream

# Test 4: Truy vấn đa công cụ (chính sách đổi trả + bảo hành)
SESSION_4=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "I want to return my USB-C Hub. What's the policy, and can you check if it's still under warranty?" \
  --session-id $SESSION_4 --bearer-token "$TOKEN" --stream

# Test 5: Hỗ trợ chung
SESSION_5=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What products do you have available in the electronics category?" \
  --session-id $SESSION_5 --bearer-token "$TOKEN" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Test 1: Tra cứu thông tin sản phẩm
$SESSION_1 = [guid]::NewGuid().ToString()
agentcore invoke "What can you tell me about the Smart Watch?" `
  --session-id $SESSION_1 --bearer-token "$TOKEN" --stream

# Test 2: Truy vấn chính sách đổi trả
$SESSION_2 = [guid]::NewGuid().ToString()
agentcore invoke "I bought headphones last week but they're not working. What's the return policy for audio products?" `
  --session-id $SESSION_2 --bearer-token "$TOKEN" --stream

# Test 3: Kiểm tra bảo hành (sử dụng công cụ Gateway)
$SESSION_3 = [guid]::NewGuid().ToString()
agentcore invoke "Check the warranty status for product PROD-001" `
  --session-id $SESSION_3 --bearer-token "$TOKEN" --stream

# Test 4: Truy vấn đa công cụ (chính sách đổi trả + bảo hành)
$SESSION_4 = [guid]::NewGuid().ToString()
agentcore invoke "I want to return my USB-C Hub. What's the policy, and can you check if it's still under warranty?" `
  --session-id $SESSION_4 --bearer-token "$TOKEN" --stream

# Test 5: Hỗ trợ chung
$SESSION_5 = [guid]::NewGuid().ToString()
agentcore invoke "What products do you have available in the electronics category?" `
  --session-id $SESSION_5 --bearer-token "$TOKEN" --stream
```
{{< /tab >}}
{{< /tabs >}}

{{% notice info %}}
Kết quả đánh giá cần **vài phút** để xử lý sau khi các tương tác hoàn tất. Các bộ đánh giá phân tích toàn bộ trace của phiên, bao gồm các lệnh gọi công cụ và phản hồi, trước khi chấm điểm.
{{% /notice %}}

## Bước 4: Chạy đánh giá theo yêu cầu

Ngoài đánh giá trực tuyến liên tục, bạn có thể kích hoạt **đánh giá theo yêu cầu** để nhận kết quả ngay lập tức trên các phiên gần đây:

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

Kết quả mong đợi:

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

## Bước 5: Xem kết quả

### Qua CLI

Xem lịch sử đánh giá:

```bash
agentcore evals history
```

Xem log đánh giá chi tiết:

```bash
agentcore logs evals
```

### Qua CloudWatch Console

Để có trực quan hóa phong phú hơn và theo dõi xu hướng:

1. Truy cập **Amazon CloudWatch** → **GenAI Observability**
2. Chọn **Bedrock AgentCore** ở bảng bên trái
3. Chọn agent của bạn → endpoint **DEFAULT**
4. Khám phá:
   - **Sessions** — xem điểm số từng phiên riêng lẻ
   - **Traces** — đi sâu vào các đánh giá cụ thể với điểm từng lượt

Bảng điều khiển hiển thị ba chỉ số chính:

| Chỉ số | Mô tả |
|--------|-------|
| **Goal Success Rate** | Phần trăm phiên mà agent đạt được mục tiêu của khách hàng |
| **Correctness** | Phần trăm phản hồi chính xác về mặt thực tế |
| **Tool Selection Accuracy** | Phần trăm lệnh gọi công cụ phù hợp với yêu cầu |

## Bước 6: Hiểu và hành động dựa trên kết quả

### Thang điểm

| Điểm | Đánh giá | Hành động |
|------|----------|-----------|
| 80–100% | Xuất sắc | Theo dõi và duy trì chất lượng hiện tại |
| 60–80% | Tốt | Xem lại các phiên có điểm thấp để tìm cơ hội cải thiện |
| Dưới 60% | Cần chú ý | Điều tra nguyên nhân gốc rễ và lặp lại trên prompt hoặc công cụ |

### Các cải thiện phổ biến

- **Goal Success Rate thấp** — Cải thiện hướng dẫn trong system prompt, thêm các công cụ còn thiếu, hoặc tinh chỉnh mô tả công cụ
- **Correctness thấp** — Xác minh đầu ra công cụ chính xác, kiểm tra hiện tượng hallucination trong các phản hồi không dùng công cụ
- **Tool Selection Accuracy thấp** — Làm mô tả công cụ cụ thể hơn, giảm sự chồng chéo giữa các công cụ, hoặc thêm ví dụ sử dụng vào system prompt

## Bước 7: Tạm dừng/Tiếp tục đánh giá (Tùy chọn)

Bạn có thể tạm dừng đánh giá trực tuyến trong quá trình bảo trì hoặc khi gỡ lỗi:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Tạm dừng đánh giá
agentcore pause online-eval QualityMonitor

# Tiếp tục đánh giá
agentcore resume online-eval QualityMonitor
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Tạm dừng đánh giá
agentcore pause online-eval QualityMonitor

# Tiếp tục đánh giá
agentcore resume online-eval QualityMonitor
```
{{< /tab >}}
{{< /tabs >}}

## Kiến trúc

Đây là kiến trúc đầy đủ sau Lab 5, với tầng Evaluations được thêm vào:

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

## Chuyện gì vừa xảy ra?

Chỉ với **hai lệnh** — `agentcore add online-eval` và `agentcore deploy` — bạn đã thiết lập một pipeline giám sát chất lượng hoàn chỉnh. Các bộ đánh giá tự động:

1. **Lấy mẫu** các phiên dựa trên tỷ lệ bạn cấu hình
2. **Đánh giá** mỗi phiên theo nhiều chiều chất lượng
3. **Lưu trữ** kết quả trong CloudWatch để phân tích lịch sử
4. **Cho phép** theo dõi xu hướng để bạn phát hiện suy giảm chất lượng sớm

Không cần thay đổi code. Không cần quản lý thêm hạ tầng. Pipeline đánh giá chạy song song với agent một cách trong suốt.

## Chúc mừng!

Bạn đã thêm thành công giám sát chất lượng liên tục cho agent. Đây là những gì bạn đã hoàn thành:

- ✅ **Đánh giá trực tuyến** — Chấm điểm chất lượng liên tục trên các phiên được lấy mẫu
- ✅ **Bộ đánh giá tích hợp** — GoalSuccessRate, Correctness và ToolSelectionAccuracy
- ✅ **Đánh giá theo yêu cầu** — Đánh giá ngay lập tức trên các phiên gần đây
- ✅ **Quản lý qua CLI** — Tạm dừng, tiếp tục và kiểm tra kết quả đánh giá

### Tiến trình Lab

| Lab | Chủ đề | Trạng thái |
|-----|--------|-----------|
| Lab 1 | Nguyên mẫu Agent & Runtime | ✅ Hoàn thành |
| Lab 2 | Bộ nhớ bền vững | ✅ Hoàn thành |
| Lab 3 | Tool Gateway | ✅ Hoàn thành |
| Lab 4 | Bảo mật & Quan sát | ✅ Hoàn thành |
| Lab 5 | Đánh giá | ✅ Hoàn thành |
| Lab 6 | Giao diện khách hàng | ⬜ Tiếp theo |

### Tiếp theo

Trong lab tiếp theo, bạn sẽ xây dựng **giao diện chat dành cho khách hàng** kết nối đến agent đã được bảo mật, có khả năng quan sát, và được giám sát chất lượng — mang đến cho người dùng thực một cách tương tác với hệ thống bạn đã xây dựng.

→ Tiếp theo: [Lab 6: Xây dựng Giao diện Khách hàng]({{< ref "lab6-frontend" >}})

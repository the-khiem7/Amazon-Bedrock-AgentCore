---
title: "Bài 5: Đánh Giá Chất Lượng Agent"
date: 2026-04-29
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

## Bài 5: Đánh Giá Chất Lượng Agent

⏱️ Thời gian ước tính: ~15 phút

### Tổng Quan

Agent hỗ trợ khách hàng của bạn đã được triển khai và vận hành trong môi trường sản xuất với khả năng quan sát đầy đủ. Nhưng làm thế nào để biết nó có đang hoạt động tốt hay không?

Trong bài này, bạn sẽ thiết lập giám sát chất lượng liên tục bằng AgentCore Evaluations. Công cụ này tự động đánh giá hiệu suất của agent thông qua các bộ đánh giá tích hợp sẵn.

### Cách Hoạt Động Của Online Evaluation

Online evaluation liên tục giám sát agent đã triển khai trong môi trường sản xuất:
- **Sampling** — Một tỷ lệ phần trăm phiên làm việc có thể cấu hình được chọn để đánh giá
- **Evaluation** — Các bộ đánh giá tích hợp đánh giá từng phiên được chọn
- **Monitoring** — Kết quả hiển thị trên bảng điều khiển CloudWatch GenAI Observability

Các bộ đánh giá tích hợp sẵn:
- **Builtin.GoalSuccessRate** — Mức độ agent đạt được mục tiêu của khách hàng
- **Builtin.Correctness** — Độ chính xác thực tế của các phản hồi
- **Builtin.ToolSelectionAccuracy** — Khả năng agent chọn đúng công cụ

### Bước 1: Tạo Cấu Hình Online Evaluation

```bash
agentcore add online-eval \
  --name QualityMonitor \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness Builtin.ToolSelectionAccuracy \
  --sampling-rate 100 \
  --enable-on-create
```

### Bước 2: Triển Khai

```bash
agentcore deploy -y -v
agentcore status
```

### Bước 3: Tạo Tương Tác Kiểm Thử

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

### Bước 4: Chạy Đánh Giá Theo Yêu Cầu

```bash
agentcore run eval \
  --runtime CustomerSupport \
  --evaluator Builtin.GoalSuccessRate Builtin.Correctness \
  --days 1
```

### Bước 5: Xem Kết Quả Đánh Giá

Qua CLI:
```bash
agentcore evals history --runtime CustomerSupport --limit 5
agentcore logs evals --runtime CustomerSupport --since 30m
```

Qua CloudWatch Console: GenAI Observability → Bedrock AgentCore → CustomerSupport → DEFAULT endpoint.

### Bước 6: Hiểu Các Điểm Số

- **80-100%** — Xuất sắc, theo dõi và duy trì
- **60-80%** — Tốt nhưng có thể cải thiện, xem lại các phiên có điểm thấp
- **Dưới 60%** — Cần chú ý, điều tra và khắc phục nguyên nhân gốc rễ

### Chúc Mừng!

Agent của bạn hiện đã có giám sát chất lượng liên tục. Bảng tóm tắt Bài 5: Bài 1=Nguyên mẫu Agent, Bài 2=Bộ nhớ, Bài 3=Cổng, Bài 4=Bảo mật, Bài 5=Đánh giá.

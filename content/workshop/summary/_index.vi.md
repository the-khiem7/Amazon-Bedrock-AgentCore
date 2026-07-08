---
title: "Tổng kết"
date: 2026-04-29
weight: 10
chapter: false
pre: " <b> 10. </b> "
---

## Tổng kết

### Những gì Bạn Đã Xây dựng

Trong suốt workshop này, bạn đã đi từ con số không đến một tác nhân hỗ trợ khách hàng sẵn sàng cho sản xuất bằng CLI AgentCore và Kiro IDE:

| Lab | Những gì bạn đã làm | Dịch vụ AgentCore |
|-----|--------------------|-------------------|
| 1 | Tạo khung dự án, thêm công cụ cục bộ và tích hợp MCP (Exa AI), kiểm thử cục bộ với `agentcore dev` | CLI, Runtime (cục bộ) |
| 2 | Thêm bộ nhớ liên tục (SEMANTIC + SUMMARIZATION), triển khai lên cloud lần đầu | Memory, Runtime |
| 3 | MCP hóa hàm Lambda thông qua Gateway | Gateway |
| 4 | Bảo mật bằng Cognito JWT, khám phá phiên làm việc và khả năng quan sát | Identity, Observability |
| 5 | Cấu hình giám sát chất lượng liên tục với các bộ đánh giá tích hợp | Evaluations |
| 6 | Xây dựng giao diện chat web với đăng nhập Cognito | Kết hợp tất cả |
| 7 | Thêm quản trị chi tiết với chính sách Cedar | Policy |
| 8 | Xây dựng tác nhân nghiên cứu đơn hàng không cần mã chỉ với cấu hình CLI | Harness |

### Những Điểm Chính

- **CLI AgentCore giúp trừu tượng hóa độ phức tạp hạ tầng.** Bạn chưa bao giờ viết Dockerfile hoặc tạo IAM role thủ công.
- **AgentCore không phụ thuộc vào framework hay mô hình.** Hoạt động với Strands, LangGraph, CrewAI, OpenAI Agents SDK, v.v.
- **Bộ nhớ phân tách bản demo khỏi sản phẩm thực.** AgentCore Memory cung cấp ngữ cảnh liên tục cho tác nhân của bạn.
- **Gateway biến API hiện có thành công cụ tác nhân.** MCP hóa hàm Lambda, REST API, và nhiều hơn nữa.
- **Bảo mật là một thay đổi cấu hình.** Thêm Cognito JWT chỉ yêu cầu thay đổi mã tối thiểu.
- **Quản trị thuộc về bên ngoài tác nhân.** Chính sách Cedar thực thi tại ranh giới Gateway.
- **Khả năng quan sát và đánh giá đi kèm miễn phí.** Instrumentation OpenTelemetry hoàn toàn tự động.

### Dọn dẹp

Xóa tài nguyên AgentCore:

```bash
agentcore remove all
agentcore deploy
```

Xóa stack CloudFormation tiên quyết:

```bash
aws cloudformation delete-stack --stack-name agentcore-workshop-prereqs
aws cloudformation wait stack-delete-complete --stack-name agentcore-workshop-prereqs
```

### Các Bước Tiếp Theo

- Xem qua [kho AgentCore Samples](https://github.com/awslabs/agentcore-samples)
- Khám phá [tài liệu CLI AgentCore](https://github.com/aws/agentcore-cli)
- Đọc [tài liệu AgentCore](https://docs.aws.amazon.com/bedrock-agentcore/)

### Cảm ơn Bạn!

Chúng tôi hy vọng workshop này đã mang đến cho bạn một lộ trình rõ ràng từ nguyên mẫu đến sản xuất với Amazon Bedrock AgentCore.

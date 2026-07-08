---
title: "Bắt đầu với Amazon Bedrock AgentCore"
date: 2026-04-29
weight: 1
chapter: false
---

## Chào mừng

Tìm hiểu cách xây dựng, bảo mật và triển khai các tác nhân AI sẵn sàng cho sản xuất bằng Amazon Bedrock AgentCore — từ một nguyên mẫu đơn giản đến hệ thống hỗ trợ khách hàng đầy đủ tính năng với bộ nhớ, công cụ tập trung, xác thực, giám sát, quản trị và giao diện chat web.

## Những gì bạn sẽ xây dựng

Trong workshop này, bạn sẽ xây dựng một tác nhân hỗ trợ khách hàng phát triển qua 8 lab:

- **Lab 1: Xây dựng Nguyên mẫu Tác nhân** — Tạo khung cho tác nhân đầu tiên với công cụ cục bộ và tích hợp MCP (tìm kiếm web Exa AI). Kiểm thử cục bộ với `agentcore dev`.
- **Lab 2: Thêm Bộ nhớ cho Tác nhân** — Cung cấp bộ nhớ liên tục qua các phiên làm việc bằng chiến lược SEMANTIC và SUMMARIZATION. Triển khai lên AgentCore Runtime.
- **Lab 3: Mở rộng Công cụ với Gateway** — Chuyển đổi các hàm Lambda hiện có thành MCP thông qua AgentCore Gateway để bất kỳ tác nhân nào cũng có thể khám phá và gọi chúng.
- **Lab 4: Bảo mật và Giám sát trong Sản xuất** — Bảo mật với xác thực JWT Cognito, khám phá quản lý phiên, dấu vết và nhật ký.
- **Lab 5: Đánh giá Chất lượng Tác nhân** — Thiết lập giám sát chất lượng liên tục với các công cụ đánh giá tích hợp.
- **Lab 6: Xây dựng Giao diện Khách hàng** — Xây dựng giao diện chat web với đăng nhập Cognito sử dụng Flask.
- **Lab 7: Quản trị Hành động Tác nhân với Chính sách** — Thêm quản trị chi tiết với chính sách Cedar.
- **Lab 8: Tác nhân Không Mã với AgentCore Harness** — Tạo tác nhân chỉ sử dụng cấu hình CLI.

## Điều kiện tiên quyết

Trước khi bắt đầu, hãy hoàn thành phần [Điều kiện tiên quyết]({{< ref "prerequisites" >}}) để thiết lập môi trường của bạn.

## Tổng quan Kiến trúc

AgentCore cung cấp vòng đời phát triển tác nhân hoàn chỉnh:

- **AgentCore CLI** — Tạo khung, phát triển và triển khai từ terminal
- **AgentCore Runtime** — Môi trường thực thi không máy chủ với quản lý phiên
- **AgentCore Memory** — Bộ nhớ liên tục xuyên phiên
- **AgentCore Gateway** — Quản lý công cụ tập trung tương thích MCP
- **AgentCore Identity** — Xác thực dựa trên JWT
- **AgentCore Policy** — Quản trị dựa trên Cedar
- **AgentCore Evaluations** — Giám sát chất lượng liên tục
- **AgentCore Harness** — Tạo tác nhân không cần mã

## Cách sử dụng Workshop này

Workshop này được thiết kế để thực hiện tuần tự. Mỗi lab được xây dựng dựa trên lab trước đó. Thời gian ước tính: ~3 giờ.

Sử dụng **Kiro** IDE được cung cấp cùng workshop này để làm theo. Tất cả lệnh CLI nên được chạy trong bảng terminal của Kiro.

{{% children description="true" /%}}

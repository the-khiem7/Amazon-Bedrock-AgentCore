---
title: "Bài 6: Xây Dựng Giao Diện Khách Hàng"
date: 2026-04-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Bài 6: Xây Dựng Giao Diện Khách Hàng

⏱️ Thời gian ước tính: ~20 phút

### Tổng Quan

Agent của bạn đã được triển khai, giám sát và đánh giá — nhưng khách hàng cần một cách để tương tác với nó. Trong bài này, bạn sẽ xây dựng một giao diện chat web sử dụng Flask kết nối với AgentCore Runtime đã triển khai.

### Những Gì Bạn Sẽ Xây Dựng

- Trang đăng nhập chuyển hướng đến giao diện Cognito hosted UI
- Giao diện chat với backend Flask
- Tự động phát hiện agent từ trạng thái triển khai
- Xác thực người dùng qua luồng mã ủy quyền Cognito

### Bước 1: Cài Đặt Các Gói Phụ Thuộc

```bash
cd app/CustomerSupport
uv add flask boto3 requests
cd ../..
```

### Bước 2: Cho Phép Web Client

Lấy và thêm web client ID vào allowedClients trong agentcore.json (cả runtime và gateway):

```bash
WEB_CLIENT_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/web_client_id --query 'Parameter.Value' --output text)
agentcore validate
agentcore deploy -y -v
```

### Bước 3: Tạo Backend

Tạo `app/CustomerSupport/frontend/frontend.py` — một máy chủ Flask xử lý đăng nhập Cognito, phục vụ giao diện chat và chuyển tiếp yêu cầu đến AgentCore Runtime.

### Bước 4: Tạo Trang Đăng Nhập

Tạo `app/CustomerSupport/frontend/templates/login.html` với nút "Sign in with Cognito".

### Bước 5: Tạo Giao Diện Chat

Tạo `app/CustomerSupport/frontend/templates/index.html` với:
- Giao diện bong bóng tin nhắn (người dùng và trợ lý)
- Các nút hành động nhanh (Products, Returns, Warranty, Memory)
- Các nút New Session và Logout

### Bước 6: Chạy Frontend

```bash
cd app/CustomerSupport/frontend
uv run python frontend.py
```

Mở http://localhost:8501 trong trình duyệt. Đăng nhập với `workshopuser@example.com` / `WorkshopPass1!`.

### Bước 7: Kiểm Thử Giao Diện

Thử:
- "Tell me about the Wireless Headphones"
- "What's the return policy for electronics?"
- "Check warranty for PROD-002"
- "Do you remember me?"

Các nút hành động nhanh giúp thao tác chỉ với một cú nhấp chuột.

### Chúc Mừng!

Bạn đã xây dựng một giao diện chat hoàn chỉnh dành cho khách hàng. Bảng tóm tắt Bài 6: tiến trình từ Bài 1 đến Bài 6 từ nguyên mẫu đến frontend.

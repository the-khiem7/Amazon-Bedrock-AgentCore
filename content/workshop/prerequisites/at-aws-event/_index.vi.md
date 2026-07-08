---
title: "Tại sự kiện AWS"
date: 2026-04-29
weight: 1
chapter: false
pre: " <b> 1.1.1. </b> "
---

## Tại sự kiện AWS

Nếu bạn tham dự workshop này tại một sự kiện do AWS tổ chức (như re:Invent, AWS Summit, hoặc Roadshow), môi trường đã được cấu hình sẵn cho bạn.

### Truy cập tài khoản AWS

1. Trong bảng điều khiển bên trái của workshop, bạn sẽ thấy mục **AWS account access**.
2. Nhấp vào **Open AWS console** để truy cập AWS Console cho workshop này.
3. Nhấp vào **Get AWS CLI credentials** để lấy thông tin xác thực tạm thời cho AWS CLI.

### Xác minh môi trường

Mở terminal và chạy:

```bash
aws sts get-caller-identity
```

Bạn sẽ thấy ID tài khoản và một vai trò được gán cho workshop này.

### Khu vực

Workshop này sử dụng **us-west-2 (Oregon)** theo mặc định. Tất cả tài nguyên đã được triển khai sẵn trong khu vực này.

### Các bước tiếp theo

Sau khi môi trường đã được xác minh, hãy chuyển đến [Lab 1: Xây dựng nguyên mẫu Agent](/workshop/lab1-agent-prototype/).

---
title: "Tự triển khai"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 1.1.2. </b> "
---

## Tự triển khai

Nếu bạn chạy workshop này trên tài khoản AWS của riêng mình, hãy làm theo các bước sau để thiết lập các điều kiện tiên quyết.

### Điều kiện tiên quyết

Trước khi bắt đầu, hãy đảm bảo bạn có:

- Tài khoản AWS với quyền truy cập quản trị
- AWS CLI đã được cài đặt và cấu hình (`aws configure`)
- Python 3.12+ đã được cài đặt
- Node.js 18+ đã được cài đặt (cho AgentCore CLI)
- Đủ quyền IAM để tạo tài nguyên

### Triển khai ngăn xếp điều kiện tiên quyết

Ngăn xếp CloudFormation điều kiện tiên quyết tạo ra:
- Một Cognito User Pool với các ứng dụng machine-to-machine (M2M) và web app
- Các hàm Lambda cho workshop (kiểm tra bảo hành, xử lý hoàn tiền)
- Các vai trò IAM và tham số SSM

Clone kho lưu trữ workshop và triển khai:

```bash
git clone https://github.com/aws/agentcore-workshop
cd agentcore-workshop

aws cloudformation deploy \
  --template-file prerequisites.yaml \
  --stack-name agentcore-workshop-prereqs \
  --capabilities CAPABILITY_IAM
```

Quá trình này mất khoảng 5 phút để hoàn tất.

### Cài đặt AgentCore CLI

```bash
npm install -g @aws/agentcore-cli
agentcore version
agentcore configure --region us-west-2
```

### Xác minh thiết lập

```bash
agentcore status
```

Bạn sẽ thấy không có triển khai nào (điều này là bình thường đối với môi trường mới).

### Các bước tiếp theo

Sau khi hoàn tất các điều kiện tiên quyết, hãy chuyển đến [Lab 1: Xây dựng nguyên mẫu Agent](/workshop/lab1-agent-prototype/).

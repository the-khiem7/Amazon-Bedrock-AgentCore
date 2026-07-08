---
title: "Tham dự sự kiện AWS"
date: 2026-04-29
weight: 1
chapter: false
pre: " <b> 0.1. </b> "
---

Nếu bạn đang tham dự AWS Immersion Day, AWS Workshop, hoặc sự kiện tương tự do AWS tổ chức, bạn sẽ được cung cấp quyền truy cập vào tài khoản AWS tạm thời đã được cấu hình sẵn với tất cả tài nguyên cần thiết.

## Trước khi bắt đầu

- Đăng xuất khỏi tất cả tài khoản AWS trên mọi cửa sổ trình duyệt
- Xem lại điều khoản và điều kiện của sự kiện. Không tải lên thông tin cá nhân hoặc bảo mật vào tài khoản
- Tài khoản AWS chỉ khả dụng trong thời gian workshop — hãy sao lưu mọi tài liệu bạn muốn giữ
- Toàn bộ nội dung workshop có sẵn trong kho lưu trữ công khai [AgentCore CLI](https://github.com/aws/agentcore-cli) trên GitHub

## Truy cập tài khoản AWS qua Workshop Studio

1. Theo liên kết được giảng viên cung cấp hoặc sử dụng mã truy cập 12 chữ số
2. Đăng nhập qua Workshop Studio, chọn "Email one-time password (OTP)"
3. Nhập email, nhận mã xác thực qua email và đăng nhập
4. Xem lại điều khoản và điều kiện, nhấp "Join event"
5. Trên trang sự kiện, chọn "Open AWS console"
6. Xác minh bạn đang ở đúng region (kiểm tra với giảng viên)

## Thiết lập môi trường local

Sau khi có quyền truy cập tài khoản AWS, thiết lập môi trường local của bạn:

### 1. Cài đặt AWS CLI phiên bản mới nhất

Nếu bạn chưa cài đặt AWS CLI, hãy làm theo [hướng dẫn](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions) để cài đặt AWS CLI trên máy local.

### 2. Cài đặt Node.js 20.x trở lên

```bash
node --version # Phải là v20.x trở lên
```

Nếu bạn có phiên bản cũ hơn hoặc chưa cài Node.js, tải từ [https://nodejs.org/](https://nodejs.org/) hoặc sử dụng trình quản lý phiên bản:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Sử dụng nvm
nvm install 20
nvm use 20

# Xác minh
node --version
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Sử dụng nvm-windows (https://github.com/coreybutler/nvm-windows)
nvm install 20
nvm use 20

# Xác minh
node --version
```
{{< /tab >}}
{{< /tabs >}}

### 3. Cài đặt uv (trình quản lý package Python)

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

# Xác minh
uv --version
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Xác minh
uv --version
```
{{< /tab >}}
{{< /tabs >}}

### 4. Cài đặt AgentCore CLI

```bash
npm install -g @aws/agentcore

# Xác minh
agentcore --version
```

{{% notice note %}}
Nếu bạn đã cài đặt `bedrock-agentcore-starter-toolkit` trước đó, hãy gỡ bỏ nó trước để tránh xung đột:
```bash
uv tool uninstall bedrock-agentcore-starter-toolkit
# hoặc
pip uninstall bedrock-agentcore-starter-toolkit -y
```
{{% /notice %}}

### 5. Cài đặt Kiro IDE (Khuyến nghị, Tùy chọn)

{{% notice info %}}
Kiro IDE là **tùy chọn**. Bạn có thể sử dụng bất kỳ trình soạn thảo mã và terminal nào cho workshop này. Tất cả lệnh hoạt động trên mọi shell (bash, zsh, PowerShell). Nếu bạn chọn IDE khác, hãy thay thế "terminal của Kiro" bằng terminal của bạn trong suốt workshop.
{{% /notice %}}

Tải và cài đặt Kiro từ [https://kiro.dev/downloads/](https://kiro.dev/downloads/)

Sau khi cài đặt, mở Kiro và khởi chạy terminal tích hợp nơi bạn sẽ chạy tất cả lệnh workshop:

- **macOS:** Nhấn `Cmd+`` (backtick)
- **Windows/Linux:** Nhấn `Ctrl+`` (backtick)
- **Hoặc:** Vào menu **View → Terminal**

{{% notice tip %}}
Bạn cũng có thể mô tả bằng ngôn ngữ tự nhiên trong chat của Kiro những gì bạn muốn làm, và Kiro sẽ gợi ý lệnh terminal cho bạn. Xem [Terminal integration](https://kiro.dev/docs/chat/terminal) để biết chi tiết.
{{% /notice %}}

Tất cả lệnh từ thời điểm này trở đi nên được chạy trong terminal tích hợp của Kiro.

### 6. Cấu hình AWS credentials

Nhấp vào tùy chọn `Get AWS CLI credentials` trong menu bên trái của workshop.

Sao chép credentials tạm thời từ Workshop Studio và dán vào terminal:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
export AWS_ACCESS_KEY_ID=<your-access-key>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
export AWS_SESSION_TOKEN=<your-session-token>
export AWS_DEFAULT_REGION=<your-region>
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$env:AWS_ACCESS_KEY_ID = "<your-access-key>"
$env:AWS_SECRET_ACCESS_KEY = "<your-secret-key>"
$env:AWS_SESSION_TOKEN = "<your-session-token>"
$env:AWS_DEFAULT_REGION = "<your-region>"
```
{{< /tab >}}
{{< /tabs >}}

### 7. Xác minh thiết lập

```bash
# Kiểm tra AWS credentials
aws sts get-caller-identity

# Kiểm tra AgentCore CLI
agentcore --help

# Kiểm tra Node.js
node --version

# Kiểm tra uv
uv --version
```

Bạn đã sẵn sàng bắt đầu Lab 1!

## Bật Transaction Search (cho Observability)

{{% notice tip "Đã được cấu hình" %}}
Transaction Search đã được tự động bật cho môi trường workshop này thông qua CloudFormation. Bạn có thể xác minh cấu hình bên dưới và tiếp tục các lab tiếp theo. Các phần sau giải thích cách bật thủ công cho tài khoản AWS của riêng bạn.
{{% /notice %}}

Đây là điều kiện tiên quyết một lần để xem metrics observability trong CloudWatch. Bạn sẽ cần điều này cho Lab 4.

1. Điều hướng đến [CloudWatch console](https://console.aws.amazon.com/cloudwatch/)
2. Trong panel bên trái, tìm **GenAI Observability** → **Bedrock AgentCore**
3. Nhấp **Configure** để chuyển đến trang X-Ray Transaction Search
4. Bật Transaction Search

Bật toggle **Enable Transaction Search** và nhấp **Save**.

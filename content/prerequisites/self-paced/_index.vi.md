---
title: "Tự triển khai"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 0.2. </b> "
---

# Điều kiện tiên quyết — Tự triển khai

Hướng dẫn chạy AgentCore CLI Workshop trong tài khoản AWS của riêng bạn.

## Chi phí workshop

{{% notice warning %}}
⚠️ **Quan trọng:** Chạy workshop này trong môi trường của bạn sẽ phát sinh chi phí. Ví dụ bao gồm chi phí suy luận Amazon Bedrock, tài nguyên AgentCore Runtime, Memory và Gateway, cùng các triển khai CloudFormation/CDK. Chúng tôi khuyến nghị kiểm tra các trang giá chính thức, theo dõi chi phí, và xóa tất cả tài nguyên khi hoàn thành.
{{% /notice %}}

## Yêu cầu

### Máy local

| Yêu cầu | Phiên bản tối thiểu | Lệnh kiểm tra |
|----------|---------------------|---------------|
| **Node.js** | 20.x | `node --version` |
| **uv** | 0.4+ | `uv --version` |
| **AWS CLI** | 2.x | `aws --version` |
| **Git** | 2.x | `git --version` |

### Tài khoản AWS

- Tài khoản AWS có quyền tạo IAM roles, Lambda functions, CloudFormation stacks, và tài nguyên AgentCore
- Đã bật quyền truy cập model Amazon Bedrock cho model bạn chọn (mặc định: Claude Sonnet 4.5 qua Bedrock)

## Thiết lập

### 1. Cài đặt Node.js 20.x trở lên

Tải từ [https://nodejs.org/](https://nodejs.org/) hoặc sử dụng trình quản lý phiên bản:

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

### 2. Cài đặt uv (trình quản lý package Python)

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

### 3. Cài đặt AgentCore CLI

```bash
npm install -g @aws/agentcore

# Xác minh
agentcore --version
```

{{% notice note %}}
Nếu bạn đã cài đặt `bedrock-agentcore-starter-toolkit` trước đó, hãy gỡ bỏ trước để tránh xung đột:
```bash
uv tool uninstall bedrock-agentcore-starter-toolkit
# hoặc
pip uninstall bedrock-agentcore-starter-toolkit -y
```
{{% /notice %}}

Sau đó làm mới cache lệnh của shell:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
hash -r
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# PowerShell không cache lệnh — không cần thao tác
```
{{< /tab >}}
{{< /tabs >}}

### 4. Cài đặt Kiro IDE (Khuyến nghị, Tùy chọn)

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

### 5. Cấu hình AWS credentials

Cấu hình AWS CLI với credentials có đủ quyền yêu cầu:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
aws configure
# Hoặc sử dụng biến môi trường:
export AWS_ACCESS_KEY_ID=<your-access-key>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
export AWS_DEFAULT_REGION=us-east-1
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
aws configure
# Hoặc sử dụng biến môi trường:
$env:AWS_ACCESS_KEY_ID = "<your-access-key>"
$env:AWS_SECRET_ACCESS_KEY = "<your-secret-key>"
$env:AWS_DEFAULT_REGION = "us-east-1"
```
{{< /tab >}}
{{< /tabs >}}

### 6. Xác minh thiết lập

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

## IAM Policy

IAM user hoặc role của bạn cần các quyền sau. Bạn có thể tạo custom policy với các statements này:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "CoreAWSServices",
      "Effect": "Allow",
      "Action": [
        "cloudformation:*",
        "cloudwatch:*",
        "lambda:*",
        "logs:*",
        "s3:*",
        "ecr:*",
        "sts:*",
        "tag:*",
        "codebuild:*",
        "ssm:*",
        "secretsmanager:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "BedrockAgentCorePermission",
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:Get*",
        "bedrock-agentcore:List*",
        "bedrock-agentcore:Delete*",
        "bedrock-agentcore:Create*",
        "bedrock-agentcore:Retrieve*",
        "bedrock-agentcore:Invoke*",
        "bedrock-agentcore:UpdateAgentRuntime"
      ],
      "Resource": "*"
    },
    {
      "Sid": "BedrockAgentCoreWorkloadAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:GetWorkloadAccessToken",
        "bedrock-agentcore:GetWorkloadAccessTokenForJWT",
        "bedrock-agentcore:GetWorkloadAccessTokenForUserId"
      ],
      "Resource": "*"
    },
    {
      "Sid": "BedrockAgentCoreObservability",
      "Effect": "Allow",
      "Action": [
        "application-signals:StartDiscovery"
      ],
      "Resource": "*"
    },
    {
      "Sid": "BedrockModelAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:Get*",
        "bedrock:List*",
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:CountTokens",
        "bedrock:TagResource",
        "bedrock:UntagResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ECRAccess",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer",
        "ecr:GetAuthorizationToken"
      ],
      "Resource": "*"
    },
    {
      "Sid": "IAMRoleManagement",
      "Effect": "Allow",
      "Action": [
        "iam:*"
      ],
      "Resource": [
        "arn:aws:iam::*:role/*",
        "arn:aws:iam::*:policy/*"
      ]
    },
    {
      "Sid": "PassRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::*:role/*"
    }
  ]
}
```

### Trust Policy (cho execution role)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudformation.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Triển khai Prerequisites CloudFormation Stack

Stack này tạo các tài nguyên cần thiết cho các lab sau (Cognito cho identity, Lambda function cho lab Gateway, và SSM parameters được sử dụng xuyên suốt workshop).

Nhấp nút bên dưới để mở AWS CloudFormation console với stack sẵn sàng tạo:

[Launch Stack](https://console.aws.amazon.com/cloudformation/home#/stacks/create/review?stackName=agentcore-workshop-prereqs&templateURL=https://ws-assets-prod-iad-r-iad-ed304a55c2ca1aee.s3.us-east-1.amazonaws.com/c770f35f-90a9-4e02-8985-4ef912bddb77/prereqs.yaml)

1. Xem lại các tham số đã điền sẵn (các giá trị mặc định phù hợp cho workshop này)
2. Cuộn xuống dưới cùng, đánh dấu checkbox **I acknowledge that AWS CloudFormation might create IAM resources with custom names**
3. Nhấp **Create stack**
4. Đợi trạng thái stack đạt **CREATE_COMPLETE** (mất khoảng 2 phút)

Bạn có thể xác minh stack đã tạo thành công:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
aws cloudformation describe-stacks \
  --stack-name agentcore-workshop-prereqs \
  --query 'Stacks[0].StackStatus' --output text
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
aws cloudformation describe-stacks `
  --stack-name agentcore-workshop-prereqs `
  --query 'Stacks[0].StackStatus' --output text
```
{{< /tab >}}
{{< /tabs >}}

## Bật Transaction Search (cho Observability)

{{% notice tip "Đã được cấu hình" %}}
Transaction Search đã được tự động bật cho môi trường workshop này thông qua CloudFormation. Bạn có thể xác minh cấu hình bên dưới và tiếp tục các lab tiếp theo. Các phần sau giải thích cách bật thủ công cho tài khoản AWS của riêng bạn.
{{% /notice %}}

Đây là điều kiện tiên quyết một lần để xem metrics observability trong CloudWatch:

**Cách A: Qua Console**

1. Điều hướng đến [CloudWatch console](https://console.aws.amazon.com/cloudwatch/)
2. Trong panel bên trái, tìm **GenAI Observability** → **Bedrock AgentCore**
3. Nhấp **Configure** để chuyển đến trang X-Ray Transaction Search
4. Bật Transaction Search

Bật toggle **Enable Transaction Search** và nhấp **Save**.

**Cách B: Qua AWS CLI**

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
aws xray update-indexing-rule \
  --region us-east-1 \
  --name Default \
  --rule '{"Probabilistic": {"DesiredSamplingPercentage": 100}}'
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
aws xray update-indexing-rule `
  --region us-east-1 `
  --name Default `
  --rule '{"Probabilistic": {"DesiredSamplingPercentage": 100}}'
```
{{< /tab >}}
{{< /tabs >}}

Để xác minh đã bật:

```bash
aws xray get-indexing-rules --region us-east-1
```

`DesiredSamplingPercentage` phải là `100.0`.

**Chúc mừng! Bạn đã sẵn sàng bắt đầu Lab 1!**

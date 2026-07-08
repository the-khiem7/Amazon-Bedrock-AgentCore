---
title: "At an AWS Event"
date: 2026-04-29
weight: 1
chapter: false
pre: " <b> 0.1. </b> "
---

If you are attending an AWS Immersion Day, AWS Workshop, or similar AWS led event, you will be provided with access to a temporary AWS account pre-configured with all the necessary resources.

## Before you start

- Sign out of all AWS accounts in all browser windows
- Review the event terms and conditions. Do not upload personal or confidential information to the account
- The AWS account will only be available during the workshop — back up any materials you want to keep
- All workshop content is available in the public [AgentCore CLI](https://github.com/aws/agentcore-cli) repository on GitHub

## Workshop Studio AWS Account access

1. Follow the link provided by the instructor or use the 12-digit access code
2. Sign in via Workshop Studio, choose "Email one-time password (OTP)"
3. Enter your email, receive the passcode by email, and sign in
4. Review the terms and conditions and click "Join event"
5. On the event page, choose "Open AWS console"
6. Verify you are in the correct region (check with your instructor)

## Local environment setup

Once you have access to the AWS account, set up your local environment:

### 1. Install latest AWS CLI

If you haven't installed AWS CLI yet, follow the [instructions](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions) to install AWS CLI on your local machine.

### 2. Install Node.js 20.x or later

```bash
node --version # Should be v20.x or later
```

If you have an older version or Node.js is not installed, download from [https://nodejs.org/](https://nodejs.org/) or use a version manager:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Using nvm
nvm install 20
nvm use 20

# Verify
node --version
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Using nvm-windows (https://github.com/coreybutler/nvm-windows)
nvm install 20
nvm use 20

# Verify
node --version
```
{{< /tab >}}
{{< /tabs >}}

### 3. Install uv (Python package manager)

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

# Verify
uv --version
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Verify
uv --version
```
{{< /tab >}}
{{< /tabs >}}

### 4. Install AgentCore CLI

```bash
npm install -g @aws/agentcore

# Verify
agentcore --version
```

{{% notice note %}}
If you previously installed the `bedrock-agentcore-starter-toolkit`, uninstall it first to avoid conflicts:
```bash
uv tool uninstall bedrock-agentcore-starter-toolkit
# or
pip uninstall bedrock-agentcore-starter-toolkit -y
```
{{% /notice %}}

### 5. Install Kiro IDE (Recommended, Optional)

{{% notice info %}}
Kiro IDE is **optional**. You can use any code editor and terminal for this workshop. All commands work in any shell (bash, zsh, PowerShell). If you choose a different IDE, substitute "Kiro's terminal" with your own terminal throughout the workshop.
{{% /notice %}}

Download and install Kiro from [https://kiro.dev/downloads/](https://kiro.dev/downloads/)

After installing, open Kiro and launch the integrated terminal where you'll run all workshop commands:

- **macOS:** Press `Cmd+`` (backtick)
- **Windows/Linux:** Press `Ctrl+`` (backtick)
- **Or:** Go to the menu **View → Terminal**

{{% notice tip %}}
You can also describe what you want to do in natural language in Kiro's chat, and it will suggest the terminal command for you. See [Terminal integration](https://kiro.dev/docs/chat/terminal) for details.
{{% /notice %}}

All commands from this point forward should be run in Kiro's integrated terminal.

### 6. Configure AWS credentials

Click on the `Get AWS CLI credentials` option in your workshop left-hand side menu.

Copy the temporary credentials from Workshop Studio and paste them in your terminal:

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

### 7. Verify setup

```bash
# Check AWS credentials
aws sts get-caller-identity

# Check AgentCore CLI
agentcore --help

# Check Node.js
node --version

# Check uv
uv --version
```

You are now ready to start Lab 1!

## Enable Transaction Search (for Observability)

{{% notice tip "Already Configured" %}}
Transaction Search has been automatically enabled for this workshop environment via CloudFormation. You can verify the configuration below and proceed to the next labs. The following sections explain how to enable it manually for your own AWS accounts.
{{% /notice %}}

This is a one-time prerequisite to view observability metrics in CloudWatch. You will need this for Lab 4.

1. Navigate to the [CloudWatch console](https://console.aws.amazon.com/cloudwatch/)
2. In the left panel, find **GenAI Observability** → **Bedrock AgentCore**
3. Click **Configure** which navigates to the X-Ray Transaction Search page
4. Enable Transaction Search

Toggle **Enable Transaction Search** and click **Save**.

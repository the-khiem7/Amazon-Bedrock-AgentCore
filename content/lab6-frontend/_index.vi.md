---
title: "Lab 6: Xây dựng Giao diện Khách hàng"
date: 2026-04-29
weight: 7
chapter: false
pre: " <b> 6. </b> "
---

**⏱️ Thời gian ước tính: ~20 phút**

## Tổng quan

Agent của bạn đã được triển khai, giám sát và đánh giá — nhưng khách hàng vẫn cần một cách để thực sự trò chuyện với nó. Trong bài này, bạn sẽ xây dựng một **giao diện chat web bằng Flask** xác thực người dùng qua trang đăng nhập hosted của Cognito và kết nối họ với AgentCore Runtime đã triển khai.

### Những gì bạn sẽ xây dựng

- Trang đăng nhập chuyển hướng đến giao diện hosted UI của Cognito
- Giao diện chat thời gian thực với bong bóng tin nhắn
- Tự động phát hiện agent từ trạng thái triển khai
- Xác thực người dùng qua luồng authorization code của Cognito
- Quản lý phiên với nút tạo phiên mới và đăng xuất
- Các nút hành động nhanh cho những truy vấn phổ biến

## Bước 1: Cài đặt các gói phụ thuộc

Thêm Flask và các thư viện hỗ trợ vào dự án của bạn:

```bash
cd app/CustomerSupport
uv add flask boto3 requests
cd ../..
```

Lệnh này cài đặt:
- **Flask** — framework web nhẹ để phục vụ giao diện và xử lý callback OAuth
- **boto3** — AWS SDK để khám phá Runtime ARN từ SSM
- **requests** — HTTP client để trao đổi authorization code và gọi Runtime

## Bước 2: Cho phép Web Client trong Runtime và Gateway

Frontend sử dụng một Cognito app client riêng biệt (dựa trên trình duyệt với luồng authorization code). Bạn cần thêm client ID của nó vào mảng `allowedClients` để Runtime và Gateway chấp nhận token từ nó.

### Lấy Web Client ID

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
WEB_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/web_client_id \
  --query 'Parameter.Value' --output text)

echo "Web Client ID: $WEB_CLIENT_ID"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$WEB_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/web_client_id `
  --query 'Parameter.Value' --output text

Write-Host "Web Client ID: $WEB_CLIENT_ID"
```
{{< /tab >}}
{{< /tabs >}}

### Cập nhật agentcore.json

Thêm web client ID vào **cả hai** mảng `allowedClients` của runtime và gateway trong `app/CustomerSupport/agentcore.json`:

```json
{
  "runtime": {
    "allowedClients": ["<existing-client-id>", "<WEB_CLIENT_ID>"]
  },
  "gateway": {
    "allowedClients": ["<existing-client-id>", "<WEB_CLIENT_ID>"]
  }
}
```

### Xác thực và triển khai

```bash
agentcore validate
agentcore deploy -y -v
```

{{% notice info %}}
Web client sử dụng **authorization code flow** (với redirect), không phải luồng `USER_PASSWORD_AUTH` trực tiếp được dùng trong các bài trước. Đây là mẫu chuẩn cho các ứng dụng dựa trên trình duyệt.
{{% /notice %}}

## Bước 3: Tạo backend

Tạo thư mục frontend và các file cần thiết:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
mkdir -p app/CustomerSupport/frontend/templates
touch app/CustomerSupport/frontend/frontend.py
touch app/CustomerSupport/frontend/templates/login.html
touch app/CustomerSupport/frontend/templates/index.html
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
New-Item -ItemType Directory -Force -Path app\CustomerSupport\frontend\templates
New-Item -ItemType File -Force -Path app\CustomerSupport\frontend\frontend.py
New-Item -ItemType File -Force -Path app\CustomerSupport\frontend\templates\login.html
New-Item -ItemType File -Force -Path app\CustomerSupport\frontend\templates\index.html
```
{{< /tab >}}
{{< /tabs >}}

### frontend.py

Máy chủ Flask này xử lý toàn bộ luồng OAuth2 authorization code của Cognito, khám phá Runtime ARN của bạn từ SSM, và chuyển tiếp các yêu cầu chat đến agent đã triển khai.

{{% expand "Nhấn để xem frontend.py" %}}
```python
import json
import os
import uuid

import boto3
import requests
from flask import Flask, redirect, render_template, request, session, url_for

app = Flask(__name__)
app.secret_key = os.urandom(24)

# --- Configuration from SSM ---
ssm = boto3.client("ssm")

def get_ssm_param(name):
    return ssm.get_parameter(Name=name, WithDecryption=True)["Parameter"]["Value"]

COGNITO_DOMAIN = get_ssm_param("/app/customersupport/agentcore/cognito_domain")
WEB_CLIENT_ID = get_ssm_param("/app/customersupport/agentcore/web_client_id")
WEB_CLIENT_SECRET = get_ssm_param("/app/customersupport/agentcore/web_client_secret")
RUNTIME_ARN = get_ssm_param("/app/customersupport/agentcore/runtime_arn")
REDIRECT_URI = "http://127.0.0.1:8501/callback"

print(f"Runtime ARN: {RUNTIME_ARN}")

# --- Routes ---

@app.route("/")
def index():
    if "access_token" not in session:
        return redirect(url_for("login"))
    return render_template("index.html")


@app.route("/login")
def login():
    return render_template("login.html", cognito_url=get_cognito_login_url())


@app.route("/callback")
def callback():
    code = request.args.get("code")
    if not code:
        return redirect(url_for("login"))

    # Exchange authorization code for tokens
    token_url = f"{COGNITO_DOMAIN}/oauth2/token"
    data = {
        "grant_type": "authorization_code",
        "client_id": WEB_CLIENT_ID,
        "client_secret": WEB_CLIENT_SECRET,
        "code": code,
        "redirect_uri": REDIRECT_URI,
    }
    resp = requests.post(token_url, data=data)
    if resp.status_code != 200:
        return f"Token exchange failed: {resp.text}", 400

    tokens = resp.json()
    session["access_token"] = tokens["access_token"]
    session["id_token"] = tokens["id_token"]
    session["session_id"] = str(uuid.uuid4())
    return redirect(url_for("index"))


@app.route("/chat", methods=["POST"])
def chat():
    if "access_token" not in session:
        return {"error": "Not authenticated"}, 401

    user_message = request.json.get("message", "")
    session_id = session.get("session_id", str(uuid.uuid4()))

    # Invoke the Runtime directly via HTTPS
    runtime_url = RUNTIME_ARN.replace("arn:aws:bedrock-agentcore:", "https://bedrock-agentcore.")
    runtime_url = runtime_url.split(":agent-runtime/")[0] + ".amazonaws.com"
    runtime_id = RUNTIME_ARN.split("/")[-1]

    invoke_url = f"{runtime_url}/runtimes/{runtime_id}/sessions/{session_id}/invoke"

    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {session['access_token']}",
    }
    payload = {"input": user_message}

    resp = requests.post(invoke_url, headers=headers, json=payload)
    if resp.status_code != 200:
        return {"error": f"Runtime error: {resp.status_code}"}, 500

    result = resp.json()
    return {"response": result.get("output", "No response from agent.")}


@app.route("/new-session", methods=["POST"])
def new_session():
    session["session_id"] = str(uuid.uuid4())
    return {"session_id": session["session_id"]}


@app.route("/logout")
def logout():
    session.clear()
    logout_url = f"{COGNITO_DOMAIN}/logout?client_id={WEB_CLIENT_ID}&logout_uri=http://127.0.0.1:8501/login"
    return redirect(logout_url)


def get_cognito_login_url():
    return (
        f"{COGNITO_DOMAIN}/oauth2/authorize"
        f"?response_type=code"
        f"&client_id={WEB_CLIENT_ID}"
        f"&redirect_uri={REDIRECT_URI}"
        f"&scope=openid+email+profile"
    )


if __name__ == "__main__":
    app.run(host="127.0.0.1", port=8501, debug=True)
```
{{% /expand %}}

{{% notice info %}}
**Tại sao không dùng boto3 để gọi Runtime?** AgentCore Runtime yêu cầu **JWT bearer token** trong header `Authorization` để xác thực theo phạm vi người dùng. SDK boto3 sử dụng ký SigV4 (thông tin xác thực IAM), không mang theo danh tính Cognito của người dùng cuối. Sử dụng HTTPS trực tiếp với access token đảm bảo Runtime có thể xác định và ủy quyền cho người dùng cụ thể đang gửi yêu cầu.
{{% /notice %}}

## Bước 4: Tạo trang đăng nhập

Tạo `app/CustomerSupport/frontend/templates/login.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Customer Support - Login</title>
    <style>
        body { font-family: -apple-system, sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; background: #f0f2f5; }
        .login-box { background: white; padding: 3rem; border-radius: 12px; box-shadow: 0 2px 12px rgba(0,0,0,0.1); text-align: center; max-width: 400px; }
        .login-box h1 { margin-bottom: 0.5rem; color: #1a1a2e; }
        .login-box p { color: #666; margin-bottom: 2rem; }
        .login-btn { display: inline-block; padding: 12px 32px; background: #ff9900; color: white; text-decoration: none; border-radius: 6px; font-weight: 600; font-size: 1rem; transition: background 0.2s; }
        .login-btn:hover { background: #ec8800; }
    </style>
</head>
<body>
    <div class="login-box">
        <h1>🛒 Customer Support</h1>
        <p>Sign in to chat with our AI assistant</p>
        <a href="{{ cognito_url }}" class="login-btn">Sign in with Cognito</a>
    </div>
</body>
</html>
```

## Bước 5: Tạo giao diện chat

Tạo `app/CustomerSupport/frontend/templates/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Customer Support Chat</title>
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #f0f2f5; height: 100vh; display: flex; flex-direction: column; }
        .header { background: #1a1a2e; color: white; padding: 1rem 1.5rem; display: flex; justify-content: space-between; align-items: center; }
        .header h1 { font-size: 1.2rem; }
        .header-actions { display: flex; gap: 0.5rem; }
        .header-actions button { padding: 6px 14px; border: 1px solid rgba(255,255,255,0.3); background: transparent; color: white; border-radius: 4px; cursor: pointer; font-size: 0.85rem; }
        .header-actions button:hover { background: rgba(255,255,255,0.1); }
        .chat-container { flex: 1; overflow-y: auto; padding: 1.5rem; display: flex; flex-direction: column; gap: 1rem; }
        .message { max-width: 75%; padding: 0.75rem 1rem; border-radius: 12px; line-height: 1.5; word-wrap: break-word; white-space: pre-wrap; }
        .message.user { align-self: flex-end; background: #0066cc; color: white; border-bottom-right-radius: 4px; }
        .message.assistant { align-self: flex-start; background: white; color: #1a1a2e; border-bottom-left-radius: 4px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        .message.error { align-self: center; background: #fee; color: #c00; border: 1px solid #fcc; font-size: 0.85rem; }
        .typing-indicator { align-self: flex-start; background: white; padding: 0.75rem 1rem; border-radius: 12px; box-shadow: 0 1px 3px rgba(0,0,0,0.1); }
        .typing-indicator span { display: inline-block; width: 8px; height: 8px; background: #ccc; border-radius: 50%; animation: bounce 1.4s infinite; margin-right: 4px; }
        .typing-indicator span:nth-child(2) { animation-delay: 0.2s; }
        .typing-indicator span:nth-child(3) { animation-delay: 0.4s; }
        @keyframes bounce { 0%, 60%, 100% { transform: translateY(0); } 30% { transform: translateY(-6px); } }
        .input-area { background: white; padding: 1rem 1.5rem; border-top: 1px solid #e0e0e0; }
        .quick-actions { display: flex; gap: 0.5rem; margin-bottom: 0.75rem; flex-wrap: wrap; }
        .quick-actions button { padding: 6px 12px; border: 1px solid #ddd; background: #f8f9fa; border-radius: 16px; cursor: pointer; font-size: 0.8rem; color: #555; transition: all 0.2s; }
        .quick-actions button:hover { background: #e8f4fd; border-color: #0066cc; color: #0066cc; }
        .input-row { display: flex; gap: 0.75rem; }
        .input-row input { flex: 1; padding: 0.75rem 1rem; border: 1px solid #ddd; border-radius: 8px; font-size: 1rem; outline: none; }
        .input-row input:focus { border-color: #0066cc; box-shadow: 0 0 0 2px rgba(0,102,204,0.1); }
        .input-row button { padding: 0.75rem 1.5rem; background: #0066cc; color: white; border: none; border-radius: 8px; cursor: pointer; font-weight: 600; }
        .input-row button:hover { background: #0052a3; }
        .input-row button:disabled { background: #ccc; cursor: not-allowed; }
    </style>
</head>
<body>
    <div class="header">
        <h1>🛒 Customer Support Assistant</h1>
        <div class="header-actions">
            <button onclick="newSession()">New Session</button>
            <button onclick="logout()">Logout</button>
        </div>
    </div>

    <div class="chat-container" id="chatContainer">
        <div class="message assistant">Hello! I'm your customer support assistant. How can I help you today?</div>
    </div>

    <div class="input-area">
        <div class="quick-actions">
            <button onclick="sendQuick('Tell me about the Wireless Headphones')">🎧 Products</button>
            <button onclick="sendQuick('What is the return policy for electronics?')">📦 Returns</button>
            <button onclick="sendQuick('Check warranty status for PROD-002')">🛡️ Warranty</button>
            <button onclick="sendQuick('Do you remember my previous interactions?')">🧠 Memory</button>
        </div>
        <div class="input-row">
            <input type="text" id="messageInput" placeholder="Type your message..." onkeypress="if(event.key==='Enter')sendMessage()">
            <button id="sendBtn" onclick="sendMessage()">Send</button>
        </div>
    </div>

    <script>
        const chatContainer = document.getElementById('chatContainer');
        const messageInput = document.getElementById('messageInput');
        const sendBtn = document.getElementById('sendBtn');

        function addMessage(text, type) {
            const div = document.createElement('div');
            div.className = `message ${type}`;
            div.textContent = text;
            chatContainer.appendChild(div);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function showTyping() {
            const div = document.createElement('div');
            div.className = 'typing-indicator';
            div.id = 'typing';
            div.innerHTML = '<span></span><span></span><span></span>';
            chatContainer.appendChild(div);
            chatContainer.scrollTop = chatContainer.scrollHeight;
        }

        function hideTyping() {
            const el = document.getElementById('typing');
            if (el) el.remove();
        }

        async function sendMessage() {
            const text = messageInput.value.trim();
            if (!text) return;

            messageInput.value = '';
            sendBtn.disabled = true;
            addMessage(text, 'user');
            showTyping();

            try {
                const resp = await fetch('/chat', {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ message: text })
                });

                hideTyping();

                if (resp.status === 401) {
                    window.location.href = '/login';
                    return;
                }

                const data = await resp.json();
                if (data.error) {
                    addMessage(`Error: ${data.error}`, 'error');
                } else {
                    addMessage(data.response, 'assistant');
                }
            } catch (err) {
                hideTyping();
                addMessage(`Network error: ${err.message}`, 'error');
            } finally {
                sendBtn.disabled = false;
                messageInput.focus();
            }
        }

        function sendQuick(text) {
            messageInput.value = text;
            sendMessage();
        }

        async function newSession() {
            try {
                await fetch('/new-session', { method: 'POST' });
                chatContainer.innerHTML = '<div class="message assistant">New session started. How can I help you?</div>';
            } catch (err) {
                addMessage('Failed to create new session', 'error');
            }
        }

        function logout() {
            window.location.href = '/logout';
        }

        messageInput.focus();
    </script>
</body>
</html>
```

## Bước 6: Chạy Frontend

Khởi động máy chủ Flask:

```bash
cd app/CustomerSupport/frontend
uv run python frontend.py
```

Kết quả mong đợi:

```
Runtime ARN: arn:aws:bedrock-agentcore:us-east-1:123456789012:agent-runtime/abc123
 * Running on http://127.0.0.1:8501
 * Debug mode: on
```

Mở http://127.0.0.1:8501 trong trình duyệt. Bạn sẽ được chuyển hướng đến trang đăng nhập Cognito.

Đăng nhập với:
- **Email:** `workshopuser@example.com`
- **Mật khẩu:** `WorkshopPass1!`

Sau khi xác thực thành công, bạn sẽ được chuyển hướng trở lại giao diện chat.

## Bước 7: Kiểm thử giao diện

Thử các tương tác sau để xác minh mọi thứ hoạt động từ đầu đến cuối:

| Bài kiểm thử | Tin nhắn | Xác nhận |
|--------------|---------|----------|
| **Tìm kiếm sản phẩm** | "Tell me about the Wireless Headphones" | Tra cứu công cụ + thông tin sản phẩm |
| **Chính sách đổi trả** | "What's the return policy for electronics?" | Công cụ lấy chính sách |
| **Kiểm tra bảo hành** | "Check warranty for PROD-002" | Gọi công cụ Gateway |
| **Nhớ lại thông tin** | "Do you remember my previous interactions?" | Tích hợp bộ nhớ |
| **Liên tục phiên** | Đặt câu hỏi tiếp theo trong cùng một phiên | Ngữ cảnh được duy trì qua nhiều lượt |

Các **nút hành động nhanh** ở phía dưới cung cấp quyền truy cập một lần nhấp vào những truy vấn phổ biến này.

{{% notice tip %}}
Thử bắt đầu một **Phiên mới** và hỏi "Do you remember me?" — agent vẫn nên nhớ thông tin từ Bộ nhớ (được lưu trữ qua các phiên), nhưng sẽ mất ngữ cảnh cuộc trò chuyện từ phiên trước.
{{% /notice %}}

## Kiến trúc

Đây là kiến trúc đầy đủ sau Bài 6, với frontend web đã được kết nối:

```
┌──────────────┐     ┌─────────────────────┐     ┌────────────────────────────┐
│              │     │                     │     │    Amazon Bedrock AgentCore │
│   Trình      │────►│  Flask Frontend     │────►│                            │
│   duyệt      │◄────│  (127.0.0.1:8501)   │◄────│   ┌──────────────────┐    │
│  (Người dùng)│     │                     │     │   │  Runtime          │    │
└──────────────┘     └────────┬────────────┘     │   │  CustomerSupport  │    │
                              │                  │   └────────┬─────────┘    │
                              │                  │            │              │
                     ┌────────▼────────────┐     │   ┌────────▼─────────┐    │
                     │  Amazon Cognito     │     │   │  Công cụ cục bộ  │    │
                     │  (Hosted UI +       │     │   │  get_product     │    │
                     │   Trao đổi Token)   │     │   │  check_return    │    │
                     └─────────────────────┘     │   └──────────────────┘    │
                                                 │            │              │
                                                 │   ┌────────▼─────────┐    │
                                                 │   │  Gateway         │    │
                                                 │   │  (check_warranty)│    │
                                                 │   └──────────────────┘    │
                                                 │            │              │
                                                 │   ┌────────▼─────────┐    │
                                                 │   │  Memory          │    │
                                                 │   │  SharedMemory    │    │
                                                 │   └──────────────────┘    │
                                                 │            │              │
                                                 │   ┌────────▼─────────┐    │
                                                 │   │  CloudWatch      │    │
                                                 │   │  Giám sát        │    │
                                                 │   └──────────────────┘    │
                                                 │                           │
                                                 └────────────────────────────┘
```

## Điều gì vừa xảy ra?

Đây là toàn bộ luồng khi người dùng gửi một tin nhắn:

```
Người dùng nhấn "Send"
    │
    ▼
Endpoint Flask /chat nhận tin nhắn
    │
    ▼
Flask gửi HTTPS POST đến Runtime (kèm Bearer token)
    │
    ▼
Runtime xác thực JWT với Cognito
    │
    ▼
Agent xử lý tin nhắn (công cụ + bộ nhớ + gateway)
    │
    ▼
Phản hồi chảy ngược qua Flask đến trình duyệt
```

### Các tính năng chính đã triển khai

- **Luồng Authorization Code của Cognito** — OAuth2 an toàn trên trình duyệt với redirect tương thích PKCE
- **Tự động khám phá Runtime** — Frontend đọc Runtime ARN từ SSM, không có endpoint được mã hóa cứng
- **Quản lý phiên** — Mỗi lần đăng nhập tạo một session ID duy nhất; "New Session" đặt lại ngữ cảnh
- **Xác thực Bearer JWT** — Mỗi yêu cầu chat mang access token của người dùng đến Runtime
- **Xử lý lỗi thân thiện** — Lỗi mạng, token hết hạn và lỗi Runtime đều hiển thị thông báo thân thiện với người dùng

## Chúc mừng!

Bạn đã xây dựng một giao diện chat hoàn chỉnh dành cho khách hàng, kết nối người dùng đã xác thực với agent production của bạn. Toàn bộ hệ thống hiện đã hoạt động:

### Tiến độ các bài học

| Bài | Chủ đề | Trạng thái |
|-----|--------|------------|
| Bài 1 | Nguyên mẫu Agent & Runtime | ✅ Hoàn thành |
| Bài 2 | Bộ nhớ liên tục | ✅ Hoàn thành |
| Bài 3 | Tool Gateway | ✅ Hoàn thành |
| Bài 4 | Bảo mật & Quan sát | ✅ Hoàn thành |
| Bài 5 | Đánh giá chất lượng | ✅ Hoàn thành |
| Bài 6 | Giao diện khách hàng | ✅ Hoàn thành |

### Tiếp theo là gì

Agent của bạn hiện có giao diện dành cho khách hàng đầy đủ. Trong bài tiếp theo, bạn sẽ thêm **chính sách quản trị** để kiểm soát những gì agent có thể và không thể làm — đảm bảo hành vi an toàn, tuân thủ trong môi trường production.

→ Tiếp theo: [Bài 7: Quản trị & Chính sách Agent]({{< ref "lab7-policies" >}})

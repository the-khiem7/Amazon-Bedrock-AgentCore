---
title: "Lab 6: Building the Customer Interface"
date: 2026-04-29
weight: 7
chapter: false
pre: " <b> 6. </b> "
---

**⏱️ Estimated time: ~20 minutes**

## Overview

Your agent is deployed, monitored, and evaluated — but customers still need a way to actually talk to it. In this lab, you'll build a **Flask web chat interface** that authenticates users through Cognito's hosted login and connects them to your deployed AgentCore Runtime.

### What You'll Build

- A login page that redirects to Cognito's hosted UI
- A real-time chat interface with message bubbles
- Automatic agent discovery from deployment state
- User authentication via Cognito authorization code flow
- Session management with new session and logout controls
- Quick action buttons for common queries

## Step 1: Install Dependencies

Add Flask and supporting libraries to your project:

```bash
cd app/CustomerSupport
uv add flask boto3 requests
cd ../..
```

This installs:
- **Flask** — lightweight web framework for serving the UI and handling OAuth callbacks
- **boto3** — AWS SDK for discovering the Runtime ARN from SSM
- **requests** — HTTP client for exchanging authorization codes and invoking the Runtime

## Step 2: Allow Web Client in Runtime and Gateway

The frontend uses a separate Cognito app client (web-based with authorization code flow). You need to add its client ID to the `allowedClients` arrays so the Runtime and Gateway accept tokens from it.

### Retrieve the Web Client ID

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

### Update agentcore.json

Add the web client ID to **both** the runtime and gateway `allowedClients` arrays in `app/CustomerSupport/agentcore.json`:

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

### Validate and Deploy

```bash
agentcore validate
agentcore deploy -y -v
```

{{% notice info %}}
The web client uses the **authorization code flow** (with redirect), not the direct `USER_PASSWORD_AUTH` flow used in earlier labs. This is the standard pattern for browser-based applications.
{{% /notice %}}

## Step 3: Create the Backend

Create the frontend directory and files:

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

This Flask server handles the complete Cognito OAuth2 authorization code flow, discovers your Runtime ARN from SSM, and proxies chat requests to the deployed agent.

{{% expand "Click to view frontend.py" %}}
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
**Why not use boto3 for invocation?** The AgentCore Runtime expects a **JWT bearer token** in the `Authorization` header for user-scoped authentication. The boto3 SDK uses SigV4 signing (IAM credentials), which doesn't carry the end-user's Cognito identity. Using raw HTTPS with the access token ensures the Runtime can identify and authorize the specific user making the request.
{{% /notice %}}

## Step 4: Create Login Page

Create `app/CustomerSupport/frontend/templates/login.html`:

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

## Step 5: Create Chat UI

Create `app/CustomerSupport/frontend/templates/index.html`:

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

## Step 6: Run the Frontend

Start the Flask server:

```bash
cd app/CustomerSupport/frontend
uv run python frontend.py
```

Expected output:

```
Runtime ARN: arn:aws:bedrock-agentcore:us-east-1:123456789012:agent-runtime/abc123
 * Running on http://127.0.0.1:8501
 * Debug mode: on
```

Open http://127.0.0.1:8501 in your browser. You'll be redirected to the Cognito login page.

Sign in with:
- **Email:** `workshopuser@example.com`
- **Password:** `WorkshopPass1!`

After successful authentication, you'll be redirected back to the chat interface.

## Step 7: Test the Interface

Try these interactions to verify everything works end-to-end:

| Test | Message | Validates |
|------|---------|-----------|
| **Product inquiry** | "Tell me about the Wireless Headphones" | Tool lookup + product info |
| **Return policy** | "What's the return policy for electronics?" | Policy retrieval tool |
| **Warranty check** | "Check warranty for PROD-002" | Gateway tool invocation |
| **Memory recall** | "Do you remember my previous interactions?" | Memory integration |
| **Session continuity** | Ask a follow-up question in the same session | Context maintained across turns |

The **quick action buttons** at the bottom provide one-click access to these common queries.

{{% notice tip %}}
Try starting a **New Session** and asking "Do you remember me?" — the agent should still recall information from Memory (which persists across sessions), but lose the conversation context from the previous session.
{{% /notice %}}

## Architecture

Here is the complete architecture after Lab 6, with the web frontend connected:

```
┌──────────────┐     ┌─────────────────────┐     ┌────────────────────────────┐
│              │     │                     │     │    Amazon Bedrock AgentCore │
│   Browser    │────►│  Flask Frontend     │────►│                            │
│  (User)      │◄────│  (127.0.0.1:8501)   │◄────│   ┌──────────────────┐    │
│              │     │                     │     │   │  Runtime          │    │
└──────────────┘     └────────┬────────────┘     │   │  CustomerSupport  │    │
                              │                  │   └────────┬─────────┘    │
                              │                  │            │              │
                     ┌────────▼────────────┐     │   ┌────────▼─────────┐    │
                     │  Amazon Cognito     │     │   │  Local Tools     │    │
                     │  (Hosted UI +       │     │   │  get_product     │    │
                     │   Token Exchange)   │     │   │  check_return    │    │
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
                                                 │   │  Observability   │    │
                                                 │   └──────────────────┘    │
                                                 │                           │
                                                 └────────────────────────────┘
```

## What Just Happened?

Here's the complete flow when a user sends a message:

```
User clicks "Send"
    │
    ▼
Flask /chat endpoint receives message
    │
    ▼
Flask sends HTTPS POST to Runtime (with Bearer token)
    │
    ▼
Runtime validates JWT against Cognito
    │
    ▼
Agent processes message (tools + memory + gateway)
    │
    ▼
Response flows back through Flask to browser
```

### Key Features Implemented

- **Cognito Authorization Code Flow** — Secure browser-based OAuth2 with PKCE-compatible redirect
- **Automatic Runtime Discovery** — The frontend reads the Runtime ARN from SSM, no hardcoded endpoints
- **Session Management** — Each login creates a unique session ID; "New Session" resets context
- **JWT Bearer Authentication** — Every chat request carries the user's access token to the Runtime
- **Graceful Error Handling** — Network errors, expired tokens, and Runtime failures display user-friendly messages

## Congratulations!

You've built a complete customer-facing chat interface that connects authenticated users to your production agent. The entire stack is now operational:

### Lab Progress

| Lab | Topic | Status |
|-----|-------|--------|
| Lab 1 | Agent Prototype & Runtime | ✅ Complete |
| Lab 2 | Persistent Memory | ✅ Complete |
| Lab 3 | Tool Gateway | ✅ Complete |
| Lab 4 | Security & Observability | ✅ Complete |
| Lab 5 | Evaluations | ✅ Complete |
| Lab 6 | Customer Interface | ✅ Complete |

### What's Next

Your agent now has a complete customer-facing interface. In the next lab, you'll add **governance policies** to control what the agent can and cannot do — ensuring safe, compliant behavior in production.

→ Next: [Lab 7: Agent Governance & Policies]({{< ref "lab7-policies" >}})

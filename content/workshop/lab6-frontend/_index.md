---
title: "Lab 6: Building the Customer Interface"
date: 2026-04-29
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

## Lab 6: Building the Customer Interface

⏱️ Estimated time: ~20 minutes

### Overview

Your agent is deployed, monitored, and evaluated — but customers need a way to interact with it. In this lab, you'll build a web chat interface using Flask that connects to your deployed AgentCore Runtime.

### What You'll Build

- A login page that redirects to Cognito's hosted UI
- A chat interface with a Flask backend
- Automatic agent discovery from deployment state
- User authentication via Cognito authorization code flow

### Step 1: Install Dependencies

```bash
cd app/CustomerSupport
uv add flask boto3 requests
cd ../..
```

### Step 2: Allow the Web Client

Retrieve and add the web client ID to allowedClients in agentcore.json (both runtime and gateway):

```bash
WEB_CLIENT_ID=$(aws ssm get-parameter --name /app/customersupport/agentcore/web_client_id --query 'Parameter.Value' --output text)
agentcore validate
agentcore deploy -y -v
```

### Step 3: Create the Backend

Create `app/CustomerSupport/frontend/frontend.py` — a Flask server that handles Cognito login, serves the chat UI, and proxies requests to AgentCore Runtime.

### Step 4: Create the Login Page

Create `app/CustomerSupport/frontend/templates/login.html` with a "Sign in with Cognito" button.

### Step 5: Create the Chat UI

Create `app/CustomerSupport/frontend/templates/index.html` with:
- Message bubble UI (user and assistant)
- Quick action buttons (Products, Returns, Warranty, Memory)
- New Session and Logout buttons

### Step 6: Run the Frontend

```bash
cd app/CustomerSupport/frontend
uv run python frontend.py
```

Open http://localhost:8501 in your browser. Sign in with `workshopuser@example.com` / `WorkshopPass1!`.

### Step 7: Test the Interface

Try:
- "Tell me about the Wireless Headphones"
- "What's the return policy for electronics?"
- "Check warranty for PROD-002"
- "Do you remember me?"

Quick action buttons make these one-click operations.

### Congratulations!

You've built a complete customer-facing chat interface. Lab 6 summary table: Lab 1-6 progression from prototype to frontend.

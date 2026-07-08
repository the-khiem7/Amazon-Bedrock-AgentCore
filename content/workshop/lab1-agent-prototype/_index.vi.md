---
title: "Lab 1: Xây dựng Nguyên mẫu Tác nhân"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Lab 1: Xây dựng Nguyên mẫu Tác nhân

⏱️ Thời gian ước tính: ~30 phút

### Tổng quan

Trong lab đầu tiên này, bạn sẽ xây dựng một tác nhân hỗ trợ khách hàng từ đầu bằng CLI AgentCore và framework Strands Agents. Bạn sẽ định nghĩa các công cụ cục bộ (tra cứu chính sách đổi trả, tìm kiếm sản phẩm), tích hợp một MCP client để tìm kiếm web (Exa AI), và kiểm thử mọi thứ cục bộ trước khi triển khai lên AWS.

### Những gì bạn sẽ học

- Tạo khung dự án AgentCore mới bằng CLI
- Định nghĩa công cụ Python bằng decorator `@tool`
- Tích hợp MCP client từ xa (tìm kiếm web Exa AI)
- Kiểm thử tác nhân cục bộ với `agentcore dev`
- Triển khai tác nhân lên AgentCore Runtime

### Bước 1: Tạo Khung Dự án

Tạo một dự án AgentCore mới bằng trình hướng dẫn tương tác CLI:

```bash
agentcore init
```

Làm theo hướng dẫn:
- **Tên dự án:** `CustomerSupport`
- **Thư mục:** Chấp nhận mặc định (thư mục hiện tại)
- **Framework:** Chọn **Strands Agents**
- **Runtime:** Python 3.14

Lệnh này tạo ra cấu trúc sau:

```
agentcore/
  agentcore.json       # Cấu hình dự án
  app/
    CustomerSupport/
      main.py          # Điểm vào tác nhân
      model/
        load.py        # Tải mô hình
      pyproject.toml   # Phụ thuộc Python
```

### Bước 2: Cài đặt Phụ thuộc

```bash
cd app/CustomerSupport
uv add strands-agents mcp
cd ../..
```

### Bước 3: Định nghĩa Công cụ Cục bộ

Mở `app/CustomerSupport/main.py` trong trình soạn thảo Kiro. Thay thế nội dung bằng:

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client

app = BedrockAgentCoreApp()
log = app.logger

mcp_clients = [get_streamable_http_mcp_client()]

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company..."""

RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required...", "refund": "Full refund..."},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging...", "refund": "Store credit..."},
    "audio": {"window": "30 days", "condition": "Defective items only...", "refund": "Full refund..."},
}
PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio"},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics"},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories"},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories"},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics"},
}

@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category."""
    ...

@tool
def get_product_info(query: str) -> str:
    """Search for product information by name, ID, or keyword."""
    ...

tools = [get_return_policy, get_product_info]
for mcp_client in mcp_clients:
    if mcp_client:
        tools.append(mcp_client)

@app.entrypoint
async def invoke(payload, context):
    agent = Agent(model=load_model(), system_prompt=SYSTEM_PROMPT, tools=tools)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]

if __name__ == "__main__":
    app.run()
```

### Bước 4: Tạo Mô-đun MCP Client

Tạo `app/CustomerSupport/mcp_client/client.py`:

```python
import os
from mcp.client.streamable_http import streamablehttp_client
from strands.tools.mcp.mcp_client import MCPClient

EXAMPLE_MCP_ENDPOINT = "https://mcp.exa.ai/mcp"

def get_streamable_http_mcp_client() -> MCPClient:
    return MCPClient(lambda: streamablehttp_client(EXAMPLE_MCP_ENDPOINT))
```

### Bước 5: Kiểm thử Cục bộ với agentcore dev

```bash
agentcore dev
```

Lệnh này khởi động giao diện TUI tương tác nơi bạn có thể trò chuyện với tác nhân của mình. Hãy thử hỏi:
- "What's the return policy for electronics?"
- "Tell me about the Smart Watch"
- "Search the web for the latest AI news"

Nhấn **Esc** để thoát khỏi TUI.

### Bước 6: Triển khai lên AgentCore Runtime

```bash
agentcore deploy -y -v
```

Lệnh này đóng gói mã nguồn, tải lên, cấp phát hạ tầng và triển khai. Lần triển khai đầu tiên mất ~2 phút.

### Bước 7: Kiểm thử Tác nhân Đã Triển khai

```bash
SESSION_ID=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "What's the return policy for audio products?" --session-id $SESSION_ID --stream
```

### Chúc mừng!

Bạn đã xây dựng và triển khai tác nhân AgentCore đầu tiên! Tác nhân của bạn có các công cụ cục bộ (tra cứu chính sách đổi trả, tìm kiếm sản phẩm) và tích hợp MCP (tìm kiếm web Exa AI).

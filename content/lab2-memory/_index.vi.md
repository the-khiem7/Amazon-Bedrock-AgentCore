---
title: "Lab 2: Thêm Memory cho Agent"
date: 2026-04-29
weight: 3
chapter: false
pre: " <b> 2. </b> "
---

**⏱️ Thời gian ước tính: ~20 phút**

## Tổng quan

Hãy hình dung: Một khách hàng thân thiết liên hệ đội hỗ trợ của bạn về vấn đề với đơn hàng gần đây. Họ giải thích sở thích, chia sẻ sự bực bội, và làm việc với agent của bạn để giải quyết vấn đề. Ba tuần sau, họ liên hệ lại với một câu hỏi liên quan. Nhưng giờ họ phải lặp lại mọi thứ — sở thích, lịch sử, bối cảnh — vì agent của bạn không có bộ nhớ về các tương tác trước đó.

Đây là thực tế của hầu hết các AI agent ngày nay. Mỗi cuộc hội thoại bắt đầu từ con số không, gây ra:

- Khách hàng bực bội vì phải lặp lại thông tin nhiều lần
- Hỗ trợ kém hiệu quả vì không thể xây dựng trên các tương tác trước
- Mất cơ hội cung cấp dịch vụ cá nhân hóa, chủ động
- Mức độ hài lòng thấp do phản hồi thiếu cá nhân, chung chung

[Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html) giải quyết hạn chế này bằng cách cung cấp dịch vụ được quản lý cho phép AI agent duy trì ngữ cảnh theo thời gian, ghi nhớ các thông tin quan trọng, và mang lại trải nghiệm nhất quán, cá nhân hóa.

## Những gì chúng ta sẽ xây dựng

### Biến đổi Prototype thành Agent hướng khách hàng

Trong lab này, bạn sẽ nâng cấp prototype từ Lab 1 để mang lại trải nghiệm khách hàng xuất sắc thông qua bộ nhớ thông minh. Agent của bạn sẽ tiến hóa từ một prototype hay quên thành trợ lý nhận biết khách hàng:

- **"Chào mừng trở lại, Sarah!"** — Nhận diện ngay khách hàng quay lại
- **"Tôi nhớ bạn thích nhận cập nhật qua email"** — Tự động gợi lại sở thích cá nhân
- **"Tiếp tục theo dõi vấn đề laptop của bạn từ tháng trước"** — Kết nối liền mạch các cuộc hội thoại liên quan
- **"Dựa trên lịch sử mua hàng, đây là gợi ý cho bạn"** — Cung cấp đề xuất cá nhân hóa

### Cách AgentCore Memory hoạt động

AgentCore Memory hoạt động trên hai cấp độ:

| Chiến lược | Mục đích | Chức năng |
|------------|----------|-----------|
| **SEMANTIC** | Dữ kiện và ngữ cảnh | Thu thập thông tin thực tế từ cuộc hội thoại (tên, sở thích, chi tiết đơn hàng) và cho phép truy xuất xuyên phiên |
| **SUMMARIZATION** | Lịch sử hội thoại | Tóm tắt hội thoại được nén lại, cung cấp tính liên tục xuyên phiên |

## Bước 1: Thêm Memory vào dự án

Nếu bạn vẫn đang chạy dev server từ Lab 1, hãy dừng nó trước bằng cách nhấn `Esc` trong TUI tương tác, hoặc `Ctrl+C` nếu đang chạy ở chế độ `--logs`.

Sử dụng AgentCore CLI để thêm tài nguyên memory:

{{< tabs >}}
{{< tab name="AgentCore CLI" >}}

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add memory \
  --name SharedMemory \
  --strategies SEMANTIC,SUMMARIZATION \
  --expiry 30
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add memory `
  --name SharedMemory `
  --strategies SEMANTIC,SUMMARIZATION `
  --expiry 30
```
{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< tab name="Tương tác" >}}

Chạy `agentcore` để mở TUI, sau đó chọn **add** và chọn **Memory**:

1. Nhập tên memory.
2. Chọn thời hạn hết hạn sự kiện.
3. Chọn các chiến lược memory để trích xuất bộ nhớ dài hạn.
4. Xem lại cấu hình và nhấn Enter để xác nhận.

{{< /tab >}}
{{< /tabs >}}

Bạn sẽ thấy thông báo đầu ra sau:

```
Added memory 'SharedMemory'
```

Lệnh này cập nhật file `agentcore/agentcore.json` với cấu hình memory. Bạn có thể xác minh:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
cat agentcore/agentcore.json
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
Get-Content agentcore\agentcore.json
```
{{< /tab >}}
{{< /tabs >}}

Mảng `memories` giờ chứa tài nguyên memory của bạn với các chiến lược SEMANTIC và SUMMARIZATION, mỗi chiến lược có mẫu namespace riêng.

![agentcore.json hiển thị cấu hình memory với các chiến lược SEMANTIC và SUMMARIZATION](/images/workshop/lab2_agentcore_memory_config.png)

## Bước 2: Tích hợp Memory vào mã nguồn Agent

CLI tạo tài nguyên memory trong hạ tầng, nhưng bạn cần kết nối nó vào mã agent. Trong terminal của Kiro, tạo session manager cho memory:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
mkdir -p app/CustomerSupport/memory
touch app/CustomerSupport/memory/__init__.py
touch app/CustomerSupport/memory/session.py
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
mkdir app\CustomerSupport\memory
New-Item app\CustomerSupport\memory\__init__.py -Force
New-Item app\CustomerSupport\memory\session.py -Force
```
{{< /tab >}}
{{< /tabs >}}

Mở file `app/CustomerSupport/memory/session.py` (mở file trong trình soạn thảo của Kiro và sao chép đoạn mã sau):

{{% notice info "Đoạn mã này làm gì" %}}
Module này tạo một memory session manager kết nối agent của bạn với AgentCore Memory. Nó cấu hình hai retrieval namespace: một cho dữ kiện cụ thể của người dùng (`/users/{actorId}/facts`) được trích xuất bởi chiến lược SEMANTIC, và một cho tóm tắt hội thoại (`/summaries/{actorId}/{sessionId}`) từ chiến lược SUMMARIZATION. Biến môi trường `MEMORY_SHAREDMEMORY_ID` được AgentCore Runtime tự động inject sau khi triển khai.
{{% /notice %}}

```python
import os
from typing import Optional
from bedrock_agentcore.memory.integrations.strands.config import AgentCoreMemoryConfig, RetrievalConfig
from bedrock_agentcore.memory.integrations.strands.session_manager import AgentCoreMemorySessionManager

MEMORY_ID = os.getenv("MEMORY_SHAREDMEMORY_ID")
REGION = os.getenv("AWS_REGION")


def get_memory_session_manager(session_id: str, actor_id: str) -> Optional[AgentCoreMemorySessionManager]:
    if not MEMORY_ID:
        return None

    retrieval_config = {
        f"/users/{actor_id}/facts": RetrievalConfig(top_k=3, relevance_score=0.3),
        f"/summaries/{actor_id}/{session_id}": RetrievalConfig(top_k=3, relevance_score=0.3)
    }

    return AgentCoreMemorySessionManager(
        AgentCoreMemoryConfig(
            memory_id=MEMORY_ID,
            session_id=session_id,
            actor_id=actor_id,
            retrieval_config=retrieval_config,
        ),
        REGION
    )
```

**Cách hoạt động:** Memory ID được inject dưới dạng biến môi trường (`MEMORY_SHAREDMEMORY_ID`) bởi AgentCore Runtime sau khi triển khai. Session manager xử lý việc lưu trữ và truy xuất các bản ghi memory một cách tự động.

## Bước 3: Cập nhật main.py để sử dụng Memory

Mở file `app/CustomerSupport/main.py` trong trình soạn thảo của Kiro. Các thay đổi chính là:

- Import memory session manager
- Sử dụng factory pattern để tạo agent cho mỗi phiên/người dùng
- Trích xuất `session_id` và `user_id` từ runtime context

{{% notice info "Thay đổi gì so với Lab 1" %}}
Sự khác biệt chính là agent factory pattern. Thay vì một agent toàn cục duy nhất, giờ chúng ta tạo một agent cho mỗi tổ hợp phiên/người dùng, mỗi agent có `session_manager` riêng. Điều này cho phép agent lưu trữ và truy xuất bộ nhớ theo phạm vi từng người dùng. Hàm `invoke` giờ trích xuất `session_id` và `user_id` từ runtime context và truyền chúng vào factory.
{{% /notice %}}

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client
from memory.session import get_memory_session_manager

app = BedrockAgentCoreApp()
log = app.logger

# Exa AI MCP client for web search
mcp_clients = [get_streamable_http_mcp_client()]

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company.

Your role is to:
- Provide accurate information using the tools available to you
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions
- If you can't help with something, direct customers to the appropriate contact

You have access to tools for looking up return policies, searching product information, and more. Additional tools may be available at runtime — always check your full tool list and use the most appropriate tool for each customer request.

Always use tools to get accurate, up-to-date information rather than guessing."""

# --- Customer Support Tools ---
RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required, must be unused or defective", "refund": "Full refund to original payment method"},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging, unused", "refund": "Store credit or exchange"},
    "audio": {"window": "30 days", "condition": "Defective items only after 15 days", "refund": "Full refund within 15 days, replacement after"},
}

PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio", "description": "Noise-cancelling Bluetooth headphones with 30h battery life", "warranty_months": 12},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics", "description": "Fitness tracker with heart rate monitor, GPS, and 5-day battery", "warranty_months": 24},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories", "description": "Adjustable aluminum laptop stand for ergonomic desk setup", "warranty_months": 6},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories", "description": "7-in-1 USB-C hub with HDMI, USB-A, SD card reader, and ethernet", "warranty_months": 12},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics", "description": "RGB mechanical keyboard with Cherry MX switches", "warranty_months": 24},
}


@tool
def get_return_policy(product_category: str) -> str:
    """Get return policy information for a specific product category.

    Args:
        product_category: Product category (e.g., 'electronics', 'accessories', 'audio')

    Returns:
        Formatted return policy details including timeframes and conditions
    """
    category = product_category.lower()
    if category in RETURN_POLICIES:
        policy = RETURN_POLICIES[category]
        return f"Return policy for {category}: Window: {policy['window']}, Condition: {policy['condition']}, Refund: {policy['refund']}"
    return f"No specific return policy found for '{product_category}'. Please contact support for details."


@tool
def get_product_info(query: str) -> str:
    """Search for product information by name, ID, or keyword.

    Args:
        query: Product name, ID (e.g., 'PROD-001'), or search keyword

    Returns:
        Product details including name, price, category, and description
    """
    query_lower = query.lower()
    # Search by ID
    if query.upper() in PRODUCTS:
        p = PRODUCTS[query.upper()]
        return f"{p['name']} ({query.upper()}): ${p['price']}, Category: {p['category']}, {p['description']}, Warranty: {p['warranty_months']} months"
    # Search by keyword
    results = [f"{pid}: {p['name']} - ${p['price']} - {p['description']}"
               for pid, p in PRODUCTS.items()
               if query_lower in p['name'].lower() or query_lower in p['description'].lower() or query_lower in p['category'].lower()]
    if results:
        return "Found products:\n" + "\n".join(results)
    return f"No products found matching '{query}'."


tools = [get_return_policy, get_product_info]

# Add MCP client (Exa AI web search) to tools
for mcp_client in mcp_clients:
    if mcp_client:
        tools.append(mcp_client)

# --- Agent Setup ---
_agent = None


def get_or_create_agent(session_id, user_id):
    global _agent
    if _agent is None:
        _agent = Agent(
            model=load_model(),
            session_manager=get_memory_session_manager(session_id, user_id),
            system_prompt=SYSTEM_PROMPT,
            tools=tools
        )
    return _agent


@app.entrypoint
async def invoke(payload, context):
    log.info("Invoking Agent.....")
    session_id = context.session_id
    user_id = context.request_headers['x-amzn-bedrock-agentcore-runtime-custom-user-id']
    if not session_id or not user_id:
        raise ValueError("session_id and user_id are required. Pass --session-id and --user-id when invoking.")
    agent = get_or_create_agent(session_id, user_id)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

User-id được lấy từ custom header như trong đoạn mã trên. Chúng ta cần thêm custom header vào danh sách cho phép trong `agentcore.json`. Thêm mục sau vào cấu hình runtime:

```json
"requestHeaderAllowlist": [
  "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id"
]
```

Cấu hình runtime trong `agentcore.json` sẽ trông như sau:

```json
"runtimes": [
  {
    "name": "CustomerSupport",
    "build": "CodeZip",
    "entrypoint": "main.py",
    "codeLocation": "app/CustomerSupport/",
    "runtimeVersion": "PYTHON_3_14",
    "networkMode": "PUBLIC",
    "protocol": "HTTP",
    "requestHeaderAllowlist": [
      "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id"
    ]
  }
]
```

Đây là bước quan trọng trước khi chuyển sang bước tiếp theo để đảm bảo AgentCore Runtime hiểu custom header khi agent được gọi. Lý tưởng nhất, khi bảo mật được triển khai, `user-id` hoặc `actor-id` nên được lấy từ authorization claims. Chúng ta sẽ thấy hành vi đó trong Lab 4.

## Bước 4: Triển khai để kích hoạt Memory

Memory là dịch vụ đám mây — nó yêu cầu triển khai để hoạt động.

Vì bạn đã triển khai agent trong Lab 1, lần triển khai lại này sẽ cập nhật stack hiện tại với tài nguyên memory mới:

```bash
agentcore deploy -y -v
```

Bạn sẽ thấy tài nguyên memory được thêm vào deployment hiện tại:

```
✓ Load deployment target
✓ Validate project
✓ Build CDK project
✓ Synthesize CloudFormation
✓ Deploy to AWS
  - AWS::IAM::Role (ExecutionRole)
  - AWS::BedrockAgentCore::Memory (SharedMemory)
  - AWS::BedrockAgentCore::Runtime (CustomerSupport) [updated]
✓ Persist deployment state
✓ Deployed to 'default'
```

{{% notice note %}}
Vì agent đã được triển khai, bản cập nhật này sẽ nhanh (~40 giây). CLI phát hiện stack hiện có và chỉ áp dụng các thay đổi.
{{% /notice %}}

Vậy là xong! Bạn vừa triển khai AgentCore Memory và cập nhật mã agent với tích hợp memory.

Đây là kiến trúc đã cập nhật:

![Sơ đồ kiến trúc](/images/workshop/lab2_architecture_diagram.png)

## Bước 5: Kiểm tra Memory — Dạy Agent về bạn

Bây giờ hãy kiểm tra memory hoạt động xuyên phiên. Đầu tiên, hãy nói cho agent biết thông tin về bạn:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_A=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "My name is Sarah and I prefer email updates. I recently bought a Smart Watch." \
  --session-id $SESSION_A \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_A = [guid]::NewGuid().ToString()
agentcore invoke "My name is Sarah and I prefer email updates. I recently bought a Smart Watch." `
  --session-id $SESSION_A `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

Lưu ý rằng `--session_id` ngẫu nhiên ở định dạng UUID và custom header `X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id` mà chúng ta đã thêm vào danh sách cho phép ở bước trước, được đặt thành Sarah trong lệnh. Đợi khoảng 1-2 phút để quá trình trích xuất memory xử lý, sau đó bắt đầu một **phiên hoàn toàn mới** và hỏi. Chạy cùng lệnh với prompt khác sẽ hoạt động vì UUID ngẫu nhiên mới sẽ được tạo làm session_id. Tuy nhiên, user-id trong custom header vẫn là Sarah:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
sleep 2m
SESSION_B=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "Do you know anything about me?" \
  --session-id $SESSION_B \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
Start-Sleep -Seconds 120
$SESSION_B = [guid]::NewGuid().ToString()
agentcore invoke "Do you know anything about me?" `
  --session-id $SESSION_B `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

Phản hồi mong đợi:

```
Yes! I know a few things about you, Sarah:
1. Your name is Sarah
2. You prefer email updates
3. You recently purchased a Smart Watch
```

🎉 **Agent đã nhớ bạn xuyên phiên!** Chiến lược SEMANTIC tự động trích xuất dữ kiện từ cuộc hội thoại đầu tiên và cung cấp chúng trong phiên thứ hai.

## Chuyện gì vừa xảy ra?

Khi bạn chạy `agentcore add memory`, CLI đã:
- **Cập nhật `agentcore.json`** — Thêm tài nguyên memory với các chiến lược SEMANTIC và SUMMARIZATION
- **Cấu hình namespace** — Thiết lập `/users/{actorId}/facts` cho dữ kiện semantic và `/summaries/{actorId}/{sessionId}` cho tóm tắt hội thoại

Khi bạn tích hợp memory vào mã:
- **Session manager** — `AgentCoreMemorySessionManager` kết nối vào vòng đời của Strands Agent
- **Trích xuất tự động** — Sau mỗi cuộc hội thoại, dịch vụ memory trích xuất dữ kiện bất đồng bộ và lưu trữ chúng
- **Truy xuất tự động** — Trước mỗi phản hồi, dịch vụ memory truy xuất dữ kiện liên quan và đưa vào ngữ cảnh của agent

Khi bạn chạy `agentcore deploy`, AgentCore CLI đã cập nhật CloudFormation stack hiện tại để thêm tài nguyên AgentCore Memory. Nó cũng triển khai lại mã agent với tích hợp memory lên AgentCore Runtime.

### Các chiến lược Memory trong thực tế

| Điều gì xảy ra | Chiến lược | Kết quả |
|-----------------|------------|---------|
| "My name is Sarah" | SEMANTIC | Trích xuất dữ kiện: "Tên người dùng là Sarah" |
| "I prefer email updates" | SEMANTIC | Trích xuất dữ kiện: "Sarah thích nhận cập nhật qua email" |
| Toàn bộ cuộc hội thoại | SUMMARIZATION | Tóm tắt nén được lưu trữ để duy trì tính liên tục phiên |

{{% notice warning %}}
**Quan trọng:** Quá trình trích xuất memory là bất đồng bộ. Nếu bạn kiểm tra quá nhanh sau cuộc hội thoại đầu tiên, các dữ kiện có thể chưa sẵn sàng. Hãy đợi ~1-2 phút giữa các phiên để tất cả dữ kiện được trích xuất.
{{% /notice %}}

## Chúc mừng — Bạn đã xây dựng AI Agent hướng khách hàng!

Agent của bạn giờ đây:

- ✅ **Ghi nhớ mọi tương tác với khách hàng** sử dụng AgentCore Memory
- ✅ **Trích xuất sở thích khách hàng** tự động qua chiến lược SEMANTIC
- ✅ **Duy trì ngữ cảnh xuyên phiên** — không còn "agent cá vàng"
- ✅ **Cá nhân hóa phản hồi** dựa trên các mẫu lịch sử

### Tiếp theo

Trong Lab 3, bạn sẽ chuyển từ công cụ local sang dịch vụ cấp doanh nghiệp sử dụng AgentCore Gateway — tập trung quản lý công cụ và thêm xác thực.

→ Tiếp theo: [Lab 3: Mở rộng công cụ với Gateway]({{< ref "lab3-gateway" >}})

---
title: "Lab 3: Mở rộng công cụ với Gateway"
date: 2026-04-29
weight: 4
chapter: false
pre: " <b> 3. </b> "
---

**⏱️ Thời gian ước tính: ~30 phút**

## Giới thiệu

Trong Lab 2, chúng ta đã triển khai agent lên AgentCore Runtime và cá nhân hóa nó bằng AgentCore Memory. Bây giờ chúng ta chuyển sang mở rộng quyền truy cập công cụ bằng cách expose các tool thông qua AgentCore Gateway, một proxy tương thích MCP được quản lý cho phép nhiều agent khám phá, xác thực và gọi công cụ thông qua một endpoint thống nhất.

Chúng ta sẽ chuyển từ các tool được định nghĩa trực tiếp trong mã agent sang các tool tập trung, sẵn sàng cho doanh nghiệp được quản lý thông qua Gateway.

## Tại sao sử dụng AgentCore Gateway?

Các agent tốt cần công cụ tận dụng tối đa API và dữ liệu độc quyền cũng như bên thứ ba. Tuy nhiên, việc xây dựng, bảo mật và mở rộng các tool cho agent rất khó khăn.

AgentCore Gateway cho phép bạn "MCPify" các tài nguyên hiện có (Lambda function, REST API, dịch vụ nội bộ) và expose chúng như các tool có thể khám phá, được xác thực cho bất kỳ agent nào.

**Các loại target được hỗ trợ:**
- AWS Lambda function
- Amazon API Gateway REST API stage
- OpenAPI schema target
- Smithy model target
- MCP server target
- Template tích hợp sẵn từ nhà cung cấp

Trong lab này, chúng ta tập trung vào **loại Lambda target**.

**Gateway cung cấp:**
- **Đơn giản hóa phát triển tool** — bọc các function hiện có mà không cần sửa đổi
- **Tăng tốc phát triển agent** — truy cập thống nhất tới tất cả tool qua một endpoint
- **Mở rộng tự tin** — khám phá tool thông minh xuyên đội nhóm
- **Xác thực toàn diện** — JWT-based inbound, quản lý credential outbound
- **Tương thích framework** — hoạt động với Strands, LangChain, CrewAI, và nhiều hơn
- **Hạ tầng serverless** — không cần quản lý server

## Những gì bạn sẽ xây dựng

### Tập trung & Tái sử dụng Tool

Bạn sẽ lấy một Lambda function hiện có (kiểm tra bảo hành) và MCPify nó thông qua AgentCore Gateway, expose nó như một tool tương thích MCP. Sau đó bạn sẽ cập nhật agent hiện tại để truy cập tool qua Gateway bên cạnh các tool local.

### Thay đổi kiến trúc

```
Lab 1-2 (Local tools):
  Agent → [get_return_policy(), get_product_info()] (in code)
  Agent → [Exa AI MCP] (direct connection)

Lab 3 (Gateway + Local):
  Agent → Gateway → [Lambda: check_warranty]
  Agent → [get_return_policy(), get_product_info()] (kept local)
  Agent → [Exa AI MCP] (kept as direct MCP client)
```

![Sơ đồ kiến trúc hiển thị agent kết nối tới Gateway cho warranty check Lambda, đồng thời giữ các tool local và Exa AI MCP client](/images/workshop/lab3_architecture_diagram.png)

## Bước 1: Xác minh AWS Lambda Function

Nếu bạn vẫn đang chạy dev server từ Lab 2, hãy dừng nó trước bằng cách nhấn `Esc` trong TUI tương tác, hoặc `Ctrl+C` nếu đang chạy ở chế độ `--logs`.

Lab này sử dụng Lambda function có tên `workshop-warranty-check` để kiểm tra trạng thái bảo hành sản phẩm.

{{% notice info "Workshop Studio" %}}
Nếu bạn đang chạy workshop này tại sự kiện AWS, Lambda function đã được tạo sẵn cho bạn như một phần của môi trường workshop.
{{% /notice %}}

{{% notice info "Tự thực hành" %}}
Nếu bạn đang chạy workshop này một mình, Lambda function đã được tạo bởi CloudFormation stack bạn triển khai trong bước điều kiện tiên quyết.
{{% /notice %}}

Đây là Lambda function trông như thế nào:

```python
import json
from datetime import datetime, timedelta

WARRANTIES = {
    "PROD-001": {"months": 12, "purchase_date": "2024-06-15"},
    "PROD-002": {"months": 24, "purchase_date": "2024-01-20"},
    "PROD-003": {"months": 6, "purchase_date": "2024-01-10"},
    "PROD-004": {"months": 12, "purchase_date": "2024-03-01"},
    "PROD-005": {"months": 24, "purchase_date": "2024-02-14"},
}

def handler(event, context):
    product_id = event.get("product_id", "").upper()
    if product_id not in WARRANTIES:
        return {"status": "error", "message": f"No warranty found for {product_id}"}
    warranty = WARRANTIES[product_id]
    purchase = datetime.strptime(warranty["purchase_date"], "%Y-%m-%d")
    expiry = purchase + timedelta(days=warranty["months"] * 30)
    is_active = datetime.now() < expiry
    return {
        "product_id": product_id,
        "warranty_months": warranty["months"],
        "purchase_date": warranty["purchase_date"],
        "expiry_date": expiry.strftime("%Y-%m-%d"),
        "is_active": is_active,
        "status": "active" if is_active else "expired"
    }
```

{{% notice note %}}
Lưu ý cách Lambda nhận tham số trực tiếp trong đối tượng `event` (ví dụ: `event.get("product_id")`). Đây là cách AgentCore Gateway gọi Lambda target — nó truyền các tham số đầu vào của tool trực tiếp dưới dạng Lambda event payload.
{{% /notice %}}

Bây giờ lấy Lambda ARN từ Parameter Store:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
WARRANTY_LAMBDA_ARN=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/warranty_check_lambda_arn \
  --query 'Parameter.Value' --output text)

echo "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$WARRANTY_LAMBDA_ARN = aws ssm get-parameter `
  --name /app/customersupport/agentcore/warranty_check_lambda_arn `
  --query 'Parameter.Value' --output text

Write-Host "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```
{{< /tab >}}
{{< /tabs >}}

## Bước 2: Tạo Tool Schema

Giao thức MCP yêu cầu một schema mô tả tool của bạn — tên, mô tả, và các tham số đầu vào. Schema này cho Gateway (và bất kỳ agent nào kết nối tới nó) biết tool làm gì và cách gọi nó.

Tạo file schema:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
mkdir -p app/CustomerSupport/tool
touch app/CustomerSupport/tool/__init__.py
touch app/CustomerSupport/tool/warranty_schema.json
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
mkdir app\CustomerSupport\tool
New-Item app\CustomerSupport\tool\__init__.py -Force
New-Item app\CustomerSupport\tool\warranty_schema.json -Force
```
{{< /tab >}}
{{< /tabs >}}

Mở file `app/CustomerSupport/tool/warranty_schema.json` và thêm định nghĩa tool sau:

```json
{
  "tools": [
    {
      "name": "check_warranty",
      "description": "Check the warranty status for a product by its product ID. Returns warranty duration, purchase date, expiry date, and whether the warranty is currently active.",
      "inputSchema": {
        "type": "object",
        "properties": {
          "product_id": {
            "type": "string",
            "description": "The product ID to check warranty for (e.g., PROD-001)"
          }
        },
        "required": ["product_id"]
      }
    }
  ]
}
```

{{% notice warning %}}
Định dạng `inputSchema` phải tuân theo đặc tả MCP tool schema chính xác. Trường là `inputSchema` (camelCase), không phải `input_schema`. Các property phải khớp với tên tham số mà Lambda function mong đợi trong event payload.
{{% /notice %}}

## Bước 3: Thêm Gateway và Target qua CLI

Sử dụng AgentCore CLI để tạo Gateway và đăng ký Lambda function của bạn làm target:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
# Create the gateway linked to the existing CustomerSupport agent
agentcore add gateway --name my-gateway --runtimes CustomerSupport

# Add warranty check Lambda as a target
agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
# Create the gateway linked to the existing CustomerSupport agent
agentcore add gateway --name my-gateway --runtimes CustomerSupport

# Add warranty check Lambda as a target
agentcore add gateway-target `
  --type lambda-function-arn `
  --name WarrantyCheck `
  --lambda-arn $WARRANTY_LAMBDA_ARN `
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json `
  --gateway my-gateway
```
{{< /tab >}}
{{< /tabs >}}

Bạn sẽ thấy đầu ra sau:

```
Added gateway 'my-gateway'
Added gateway target 'WarrantyCheck'
```

{{% notice note %}}
Cờ `--runtimes CustomerSupport` liên kết Gateway với agent runtime của bạn. Điều này có nghĩa là URL Gateway sẽ tự động được inject dưới dạng biến môi trường (`AGENTCORE_GATEWAY_MY_GATEWAY_URL`) vào agent khi chạy — không cần cấu hình thủ công.
{{% /notice %}}

## Bước 4: Cập nhật Agent để sử dụng Gateway Tools

Bây giờ bạn cần cập nhật mã agent để kết nối tới Gateway và sử dụng tool kiểm tra bảo hành.

Đầu tiên, tạo Gateway client. Mở file `app/CustomerSupport/mcp_client/client.py` và thêm hàm Gateway MCP client:

{{% notice info "Đoạn mã này làm gì" %}}
Hàm này tạo một MCP client kết nối tới endpoint AgentCore Gateway. URL Gateway được tự động inject dưới dạng biến môi trường bởi AgentCore Runtime. Client sử dụng giao thức MCP chuẩn để khám phá và gọi các tool được expose qua Gateway.
{{% /notice %}}

```python
import os
from strands.tools.mcp import MCPClient
from mcp.client.streamable_http import StreamableHttpTransport


def get_streamable_http_mcp_client():
    exa_url = os.environ.get("AGENTCORE_MCP_EXA_URL")
    if not exa_url:
        return None
    transport = StreamableHttpTransport(exa_url)
    return MCPClient(transport)


def get_gateway_mcp_client():
    gateway_url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_URL")
    if not gateway_url:
        return None
    transport = StreamableHttpTransport(gateway_url)
    return MCPClient(transport)
```

Tiếp theo, cập nhật `app/CustomerSupport/main.py` để import và sử dụng Gateway client. Các thay đổi chính là:

- Import `get_gateway_mcp_client`
- Xóa `warranty_months` khỏi PRODUCTS (bảo hành giờ được xử lý bởi Gateway tool)
- Thêm Gateway MCP client vào danh sách tool

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client, get_gateway_mcp_client
from memory.session import get_memory_session_manager

app = BedrockAgentCoreApp()
log = app.logger

# Exa AI MCP client for web search
mcp_clients = [get_streamable_http_mcp_client(), get_gateway_mcp_client()]

SYSTEM_PROMPT="""You are a helpful and professional customer support assistant for an e-commerce company.

Your role is to:
- Provide accurate information using the tools available to you
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions
- If you can't help with something, direct customers to the appropriate contact

You have access to tools for looking up return policies, searching product information, checking warranty status, and more. Additional tools may be available at runtime — always check your full tool list and use the most appropriate tool for each customer request.

Always use tools to get accurate, up-to-date information rather than guessing."""

# --- Customer Support Tools ---
RETURN_POLICIES = {
    "electronics": {"window": "30 days", "condition": "Original packaging required, must be unused or defective", "refund": "Full refund to original payment method"},
    "accessories": {"window": "14 days", "condition": "Must be in original packaging, unused", "refund": "Store credit or exchange"},
    "audio": {"window": "30 days", "condition": "Defective items only after 15 days", "refund": "Full refund within 15 days, replacement after"},
}

PRODUCTS = {
    "PROD-001": {"name": "Wireless Headphones", "price": 79.99, "category": "audio", "description": "Noise-cancelling Bluetooth headphones with 30h battery life"},
    "PROD-002": {"name": "Smart Watch", "price": 249.99, "category": "electronics", "description": "Fitness tracker with heart rate monitor, GPS, and 5-day battery"},
    "PROD-003": {"name": "Laptop Stand", "price": 39.99, "category": "accessories", "description": "Adjustable aluminum laptop stand for ergonomic desk setup"},
    "PROD-004": {"name": "USB-C Hub", "price": 54.99, "category": "accessories", "description": "7-in-1 USB-C hub with HDMI, USB-A, SD card reader, and ethernet"},
    "PROD-005": {"name": "Mechanical Keyboard", "price": 129.99, "category": "electronics", "description": "RGB mechanical keyboard with Cherry MX switches"},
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
        return f"{p['name']} ({query.upper()}): ${p['price']}, Category: {p['category']}, {p['description']}"
    # Search by keyword
    results = [f"{pid}: {p['name']} - ${p['price']} - {p['description']}"
               for pid, p in PRODUCTS.items()
               if query_lower in p['name'].lower() or query_lower in p['description'].lower() or query_lower in p['category'].lower()]
    if results:
        return "Found products:\n" + "\n".join(results)
    return f"No products found matching '{query}'."


tools = [get_return_policy, get_product_info]

# Add MCP clients (Exa AI web search + Gateway tools) to tools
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

**Cách hoạt động:**

1. **`get_gateway_mcp_client()`** — Đọc biến môi trường `AGENTCORE_GATEWAY_MY_GATEWAY_URL` (được inject tự động bởi runtime) và tạo MCP client kết nối tới Gateway.
2. **Bảo hành đã xóa khỏi PRODUCTS** — Trường `warranty_months` không còn được hardcode trong dictionary sản phẩm. Thông tin bảo hành giờ được phục vụ bởi Lambda function thông qua Gateway.
3. **Danh sách MCP client** — Cả Exa AI MCP client và Gateway MCP client đều được thêm vào danh sách tool của agent. Agent giờ có thể gọi `check_warranty` qua Gateway giống như bất kỳ tool nào khác.

## Bước 5: Triển khai

Triển khai agent đã cập nhật với cấu hình Gateway:

```bash
agentcore deploy -y -v
```

Lần triển khai này tạo:

```
✓ Load deployment target
✓ Validate project
✓ Build CDK project
✓ Synthesize CloudFormation
✓ Deploy to AWS
  - AWS::IAM::Role (ExecutionRole)
  - AWS::BedrockAgentCore::Gateway (my-gateway)
  - AWS::BedrockAgentCore::GatewayTarget (WarrantyCheck)
  - AWS::BedrockAgentCore::Memory (SharedMemory)
  - AWS::BedrockAgentCore::Runtime (CustomerSupport) [updated]
✓ Persist deployment state
✓ Deployed to 'default'
```

Triển khai bao gồm:
- **Gateway** — Endpoint proxy tương thích MCP
- **Lambda target** — Lambda kiểm tra bảo hành được đăng ký với Gateway
- **Agent runtime đã cập nhật** — Được build lại với mã Gateway client mới
- **IAM role** — Quyền cho Gateway gọi Lambda function

{{% notice note %}}
Lần triển khai Gateway đầu tiên mất khoảng 2 phút để cung cấp hạ tầng Gateway. Các lần triển khai tiếp theo sẽ nhanh hơn.
{{% /notice %}}

## Bước 6: Kiểm tra Gateway Tools

Hãy kiểm tra tool kiểm tra bảo hành qua Gateway. Hỏi agent về bảo hành sản phẩm:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_C=$(python3 -c "import uuid; print(uuid.uuid4())")
agentcore invoke "Check the warranty for product PROD-003" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_C = [guid]::NewGuid().ToString()
agentcore invoke "Check the warranty for product PROD-003" `
  --session-id $SESSION_C `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

Phản hồi mong đợi:

```
I checked the warranty for PROD-003 (Laptop Stand). Here's the warranty information:

- **Warranty duration:** 6 months
- **Purchase date:** 2024-01-10
- **Expiry date:** 2024-07-09
- **Status:** Expired

Unfortunately, the warranty for your Laptop Stand has expired. The 6-month warranty
period ended on July 9, 2024. Would you like me to help with anything else, such as
checking return policy options or looking into other products?
```

Bây giờ kiểm tra với sản phẩm có bảo hành còn hiệu lực:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore invoke "Is the warranty still valid for PROD-002?" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore invoke "Is the warranty still valid for PROD-002?" `
  --session-id $SESSION_C `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```
{{< /tab >}}
{{< /tabs >}}

Agent sẽ phản hồi rằng PROD-002 (Smart Watch) có bảo hành 24 tháng và vẫn còn hiệu lực.

🎉 **Agent giờ đang sử dụng tool kiểm tra bảo hành qua Gateway!** Lambda function không bao giờ bị sửa đổi — Gateway bọc nó với khả năng tương thích MCP.

## Chuyện gì vừa xảy ra?

### Trước đó (Lab 1-2)

- Tool được định nghĩa trực tiếp trong `main.py`
- Chỉ một agent duy nhất có thể sử dụng chúng
- Không có xác thực hay kiểm soát truy cập trên tool

### Sau đó (Lab 3)

- Lambda kiểm tra bảo hành được **MCPify** qua Gateway
- **Bất kỳ agent được ủy quyền nào** đều có thể khám phá và gọi nó
- Gateway xử lý **routing, khám phá, và xác thực**
- Mã Lambda **không bao giờ bị sửa đổi**
- Cùng một Gateway có thể expose **nhiều loại target** (Lambda, API Gateway, OpenAPI, v.v.)

### Cách Gateway hoạt động

```
1. Agent nhận yêu cầu từ người dùng
2. Agent gọi check_warranty qua giao thức MCP
3. Gateway nhận MCP request
4. Gateway route tới Lambda target (WarrantyCheck)
5. Gateway gọi Lambda với tham số tool dưới dạng event payload
6. Lambda trả về dữ liệu bảo hành
7. Gateway bọc response dưới định dạng MCP
8. Agent nhận kết quả tool và xây dựng phản hồi
```

{{< mermaid >}}
sequenceDiagram
    participant User as Người dùng
    participant Agent as AgentCore Runtime
    participant GW as AgentCore Gateway
    participant Lambda as Lambda: check_warranty

    User->>Agent: "Check warranty for PROD-003"
    Agent->>GW: MCP tool call: check_warranty(product_id="PROD-003")
    GW->>Lambda: Invoke with {"product_id": "PROD-003"}
    Lambda-->>GW: {"status": "expired", "expiry_date": "2024-07-09", ...}
    GW-->>Agent: MCP tool result
    Agent-->>User: "The warranty for PROD-003 has expired..."
{{< /mermaid >}}

## Chúc mừng!

Bạn đã mở rộng thành công khả năng của agent bằng AgentCore Gateway:

- ✅ **Lambda hiện có biến thành tool tương thích MCP** — không cần thay đổi mã Lambda
- ✅ **Tool schema là cầu nối** — mô tả tool làm gì và cách gọi nó
- ✅ **Gateway xử lý routing, khám phá, xác thực** — hạ tầng sẵn sàng cho doanh nghiệp
- ✅ **Nhiều agent có thể chia sẻ tool** — bất kỳ agent nào liên kết với Gateway đều có thể khám phá và sử dụng tool
- ✅ **Nhiều loại target phía sau một endpoint** — Lambda hôm nay, API Gateway hoặc OpenAPI ngày mai

### Tiếp theo

Trong Lab 4, bạn sẽ đưa agent vào production với khả năng quan sát đầy đủ — thêm xác thực, phân quyền, tracing, và giám sát để đảm bảo agent hoạt động an toàn và đáng tin cậy ở quy mô lớn.

→ Tiếp theo: [Lab 4: Bảo mật và Quan sát trong Production]({{< ref "lab4-observability" >}})

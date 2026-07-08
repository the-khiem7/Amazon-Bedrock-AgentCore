---
title: "Lab 4: Bảo mật và Quan sát trong Production"
date: 2026-04-29
weight: 5
chapter: false
pre: " <b> 4. </b> "
---

**⏱️ Thời gian ước tính: ~15 phút**

## Tổng quan

Trong các lab trước, bạn đã triển khai agent lên AgentCore Runtime (Lab 1), thêm bộ nhớ cá nhân hóa (Lab 2), và mở rộng truy cập công cụ thông qua Gateway (Lab 3). Agent của bạn đã hoạt động — nhưng liệu đã sẵn sàng cho production chưa?

Lab này khám phá các khả năng vận hành giúp agent của bạn sẵn sàng cho workload thực tế:

- **Tính liên tục của phiên (Session continuity)** — cách các phiên microVM cô lập người dùng và duy trì trạng thái
- **Khả năng quan sát (Observability)** — traces, logs và metrics được tự động đo lường với OpenTelemetry
- **Quản lý Runtime** — các lệnh CLI để kiểm tra và điều khiển deployment
- **Bảo mật** — xác thực dựa trên JWT sử dụng Amazon Cognito

| Thành phần | Trạng thái |
|------------|-----------|
| Runtime | ✅ READY |
| Memory | ✅ Deployed |
| Gateway | ✅ Deployed |
| CloudWatch | ✅ Active |

## Bước 1: Xác minh Deployment

Trước khi tiếp tục, xác nhận tất cả tài nguyên từ các lab trước đang chạy:

```bash
agentcore status
```

Kết quả mong đợi:

```
Project: CustomerSupport
Status: READY

Resources:
  Runtime: CustomerSupport [READY]
  Memory: SharedMemory [ACTIVE]
  Gateway: my-gateway [ACTIVE]
    Target: WarrantyCheck (lambda-function-arn)
  Observability: CloudWatch [ACTIVE]
```

{{% notice info %}}
Nếu bất kỳ tài nguyên nào hiển thị trạng thái khác, hãy triển khai lại với `agentcore deploy -y -v` trước khi tiếp tục.
{{% /notice %}}

## Bước 2: Kiểm tra Tính liên tục của Phiên

AgentCore Runtime sử dụng **cô lập phiên dựa trên microVM**. Mỗi phiên chạy trong máy ảo nhẹ riêng biệt, cung cấp:

- **Cô lập cứng** — các phiên không thể truy cập bộ nhớ hoặc trạng thái của nhau
- **Thời lượng tối đa 8 giờ** — phiên tự động kết thúc sau 8 giờ không hoạt động
- **Ánh xạ một-một với người dùng** — mỗi session ID ánh xạ đến đúng một ngữ cảnh người dùng
- **Liên tục trong phiên** — agent nhớ toàn bộ lịch sử hội thoại

### Phiên 1: Bắt đầu một Cuộc hội thoại

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_1=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "Hi, my name is Alex. I bought the Smart Watch last month." \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_1 = [guid]::NewGuid().ToString()

agentcore invoke "Hi, my name is Alex. I bought the Smart Watch last month." `
  --session-id $SESSION_1 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< /tabs >}}

### Tiếp tục cùng Phiên

Agent nhớ ngữ cảnh từ tin nhắn trước:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore invoke "What's the return policy for it?" \
  --session-id $SESSION_1 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore invoke "What's the return policy for it?" `
  --session-id $SESSION_1 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Alex" --stream
```
{{< /tab >}}
{{< /tabs >}}

Agent sẽ trả lời với chính sách hoàn trả cho **electronics** (danh mục của Smart Watch) mà bạn không cần nhắc lại tên sản phẩm — nó đã nhớ từ lượt trước.

### Phiên 2: Người dùng Khác, Ngữ cảnh Khác

Bây giờ tạo một phiên riêng biệt với người dùng khác. Điều này minh họa tính cô lập phiên:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_2=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What product were we discussing?" \
  --session-id $SESSION_2 \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Jordan" --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_2 = [guid]::NewGuid().ToString()

agentcore invoke "What product were we discussing?" `
  --session-id $SESSION_2 `
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Jordan" --stream
```
{{< /tab >}}
{{< /tabs >}}

Agent sẽ trả lời rằng nó không có ngữ cảnh trước đó — đây là phiên mới không có lịch sử. Phiên của Jordan không thể truy cập cuộc hội thoại của Alex.

{{% notice note %}}
**Yêu cầu về Session ID:** Session ID phải có ít nhất 33 ký tự. UUID (36 ký tự) đáp ứng yêu cầu này. Ánh xạ một-một giữa session ID và microVM có nghĩa là mỗi phiên có môi trường compute riêng với bộ nhớ và trạng thái chuyên dụng.
{{% /notice %}}

## Bước 3: Khám phá Khả năng Quan sát

AgentCore tự động đo lường agent của bạn với **OpenTelemetry** — không cần thay đổi code. Mỗi lần gọi tạo ra traces, logs và metrics chảy về Amazon CloudWatch.

### Xem Traces qua CLI

Liệt kê các traces gần đây để xem các lần gọi agent:

```bash
agentcore traces list --limit 10
```

Kết quả ví dụ:

```
TRACE ID                           START TIME              DURATION    STATUS
a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4   2025-01-15 10:23:45    1.2s        OK
b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5   2025-01-15 10:22:30    2.8s        OK
c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6   2025-01-15 10:21:15    0.9s        OK
```

Lấy chi tiết cho một trace cụ thể:

```bash
agentcore traces get <trace-id> --output trace.json
```

Lệnh này xuất trace đầy đủ với các span hiển thị:
- Thời gian suy luận LLM
- Thời gian thực thi công cụ
- Độ trễ định tuyến Gateway
- Các thao tác đọc/ghi Memory

### Xem Logs qua CLI

Theo dõi logs từ agent runtime:

```bash
agentcore logs
```

Lọc logs theo khoảng thời gian và mức độ:

```bash
agentcore logs --since 1h --level error
```

Tìm kiếm logs cho nội dung cụ thể:

```bash
agentcore logs --since 1h --query "warranty"
```

### Xem trên CloudWatch Console

Để có trải nghiệm trực quan phong phú hơn, mở AWS Console:

1. Điều hướng đến **Amazon CloudWatch** → **GenAI Observability**
2. Chọn **Bedrock AgentCore** ở panel bên trái
3. Khám phá:
   - **Agents** — xem tất cả agent runtime đã triển khai và tình trạng sức khỏe
   - **Sessions** — xem các phiên người dùng riêng lẻ và luồng tin nhắn
   - **Traces** — đi sâu vào các lần gọi cụ thể với chi tiết span đầy đủ

{{% notice warning %}}
Traces có thể mất tới **10 phút** để xuất hiện trong CloudWatch sau một lần gọi. Nếu bạn không thấy traces gần đây, hãy đợi vài phút và làm mới.
{{% /notice %}}

## Bước 4: Bảo mật Runtime với Xác thực Cognito

Agent runtime hiện tại có thể truy cập được bởi bất kỳ ai có URL endpoint. Trong production, bạn cần xác thực để đảm bảo chỉ người dùng được ủy quyền mới có thể gọi agent.

Chúng ta sẽ sử dụng **Amazon Cognito** làm nhà phát hành JWT và cấu hình AgentCore để xác thực token trên mỗi request.

### Lấy Cấu hình Cognito

Môi trường workshop bao gồm một Cognito User Pool đã được cấu hình sẵn. Lấy các tham số của nó:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
COGNITO_DISCOVERY_URL=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_discovery_url \
  --query 'Parameter.Value' --output text)

COGNITO_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_client_id \
  --query 'Parameter.Value' --output text)

COGNITO_POOL_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_pool_id \
  --query 'Parameter.Value' --output text)

COGNITO_WEB_CLIENT_ID=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/cognito_web_client_id \
  --query 'Parameter.Value' --output text)

echo "Discovery URL: $COGNITO_DISCOVERY_URL"
echo "Client ID: $COGNITO_CLIENT_ID"
echo "Pool ID: $COGNITO_POOL_ID"
echo "Web Client ID: $COGNITO_WEB_CLIENT_ID"
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$COGNITO_DISCOVERY_URL = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_discovery_url `
  --query 'Parameter.Value' --output text

$COGNITO_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_client_id `
  --query 'Parameter.Value' --output text

$COGNITO_POOL_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_pool_id `
  --query 'Parameter.Value' --output text

$COGNITO_WEB_CLIENT_ID = aws ssm get-parameter `
  --name /app/customersupport/agentcore/cognito_web_client_id `
  --query 'Parameter.Value' --output text

Write-Host "Discovery URL: $COGNITO_DISCOVERY_URL"
Write-Host "Client ID: $COGNITO_CLIENT_ID"
Write-Host "Pool ID: $COGNITO_POOL_ID"
Write-Host "Web Client ID: $COGNITO_WEB_CLIENT_ID"
```
{{< /tab >}}
{{< /tabs >}}

### Cập nhật agentcore.json

Mở `app/CustomerSupport/agentcore.json` và thêm cấu hình JWT authorizer:

```json
{
  "schemaVersion": "2025-01-01",
  "runtime": {
    "name": "CustomerSupport",
    "agentModel": "anthropic.claude-sonnet-4-20250514",
    "entrypoint": "main.py",
    "requestHeaderAllowlist": [
      "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id",
      "Authorization"
    ],
    "authorizerType": "CUSTOM_JWT",
    "authorizerConfiguration": {
      "customJWT": {
        "discoveryUrl": "${COGNITO_DISCOVERY_URL}",
        "allowedClients": ["${COGNITO_CLIENT_ID}"]
      }
    }
  }
}
```

{{% notice warning %}}
Thay thế `${COGNITO_DISCOVERY_URL}` và `${COGNITO_CLIENT_ID}` bằng các giá trị thực tế bạn đã lấy ở trên. Đây phải là các chuỗi ký tự trong file JSON, không phải tham chiếu biến môi trường.
{{% /notice %}}

Các thay đổi chính:
- **`"Authorization"` trong `requestHeaderAllowlist`** — cho phép header JWT token đi qua đến code agent của bạn
- **`authorizerType: "CUSTOM_JWT"`** — yêu cầu AgentCore xác thực JWT token trước khi gọi agent
- **`authorizerConfiguration`** — chỉ định Cognito discovery URL (để lấy public key) và các client ID được phép

### Cập nhật main.py

Cập nhật `app/CustomerSupport/main.py` để trích xuất danh tính người dùng đã xác thực từ JWT token thay vì dựa vào custom header:

```python
import json
import base64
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


def extract_user_id(context) -> str:
    """Extract user ID from JWT token in Authorization header.

    Decodes the JWT payload (without verification — AgentCore already validated it)
    and extracts the Cognito username as the user identity.
    """
    auth_header = context.request_headers.get('authorization', '')
    if auth_header.startswith('Bearer '):
        token = auth_header[7:]
        try:
            # Decode JWT payload (base64url-encoded, second segment)
            payload_segment = token.split('.')[1]
            # Add padding if needed
            padding = 4 - len(payload_segment) % 4
            if padding != 4:
                payload_segment += '=' * padding
            payload = json.loads(base64.urlsafe_b64decode(payload_segment))
            user_id = payload.get('cognito:username') or payload.get('sub', 'anonymous')
            log.info(f"Authenticated user: {user_id}")
            return user_id
        except (IndexError, ValueError, KeyError) as e:
            log.warning(f"Failed to decode JWT: {e}")
            return 'anonymous'
    # Fallback to custom header if no JWT
    return context.request_headers.get('x-amzn-bedrock-agentcore-runtime-custom-user-id', 'anonymous')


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
    user_id = extract_user_id(context)
    if not session_id:
        raise ValueError("session_id is required. Pass --session-id when invoking.")
    agent = get_or_create_agent(session_id, user_id)
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

**Thay đổi chính:** Hàm `extract_user_id()` giải mã JWT token mà AgentCore đã xác thực. Nó trích xuất claim `cognito:username` làm danh tính người dùng, loại bỏ nhu cầu sử dụng custom header riêng. AgentCore xác thực chữ ký token và thời hạn trước khi code của bạn chạy.

### Xác thực và Triển khai

Xác thực cấu hình trước khi triển khai:

```bash
agentcore validate
```

Kết quả mong đợi:

```
✓ Schema valid
✓ Authorizer configuration valid
✓ Entry point found
✓ Dependencies resolved
```

Triển khai runtime đã được bảo mật:

```bash
agentcore deploy -y -v
```

### Tạo Người dùng Cognito Thử nghiệm

Tạo một người dùng thử nghiệm để xác thực:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
aws cognito-idp admin-create-user \
  --user-pool-id $COGNITO_POOL_ID \
  --username testuser \
  --temporary-password "TempPass123!" \
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password \
  --user-pool-id $COGNITO_POOL_ID \
  --username testuser \
  --password "WorkshopPass123!" \
  --permanent
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
aws cognito-idp admin-create-user `
  --user-pool-id $COGNITO_POOL_ID `
  --username testuser `
  --temporary-password "TempPass123!" `
  --message-action SUPPRESS

aws cognito-idp admin-set-user-password `
  --user-pool-id $COGNITO_POOL_ID `
  --username testuser `
  --password "WorkshopPass123!" `
  --permanent
```
{{< /tab >}}
{{< /tabs >}}

### Lấy Token Xác thực

Xác thực người dùng thử nghiệm để lấy JWT token:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
AUTH_RESULT=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" \
  --query 'AuthenticationResult.IdToken' --output text)

echo "Token (first 50 chars): ${AUTH_RESULT:0:50}..."
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$AUTH_RESULT = aws cognito-idp initiate-auth `
  --auth-flow USER_PASSWORD_AUTH `
  --client-id $COGNITO_WEB_CLIENT_ID `
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" `
  --query 'AuthenticationResult.IdToken' --output text

Write-Host "Token (first 50 chars): $($AUTH_RESULT.Substring(0,50))..."
```
{{< /tab >}}
{{< /tabs >}}

### Kiểm tra với Token Xác thực

Gọi agent với JWT bearer token:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_AUTH=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What's the warranty status for PROD-001?" \
  --session-id $SESSION_AUTH \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_AUTH = [guid]::NewGuid().ToString()

agentcore invoke "What's the warranty status for PROD-001?" `
  --session-id $SESSION_AUTH `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

Agent sẽ trả lời với thông tin bảo hành cho PROD-001. Lưu ý bạn không còn cần header `-H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: ..."` nữa — danh tính người dùng được trích xuất từ JWT token tự động.

### Kiểm tra Không có Token (Sẽ Thất bại)

Xác minh rằng các request không xác thực bị từ chối:

```bash
agentcore invoke "Hello" \
  --session-id test-no-auth-session-id-placeholder \
  --stream
```

Kết quả mong đợi:

```
Error: 401 Unauthorized - Missing or invalid authentication token
```

✅ Runtime giờ đây từ chối mọi request không có JWT token hợp lệ.

## Bước 5: Bảo mật Gateway với Xác thực Cognito

Runtime đã được bảo mật, nhưng Gateway có endpoint riêng cũng cần bảo vệ. Nếu không bảo mật Gateway, ai đó có thể bỏ qua agent và gọi tools trực tiếp.

### Xóa Gateway Hiện tại

Đầu tiên, xóa gateway chưa bảo mật:

```bash
agentcore remove gateway --name my-gateway -y
```

### Tạo lại với Xác thực JWT

Tạo gateway mới với xác thực JWT được bật:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add gateway \
  --name my-gateway-secure \
  --runtimes CustomerSupport \
  --authorizer-type CUSTOM_JWT \
  --discovery-url $COGNITO_DISCOVERY_URL \
  --allowed-clients $COGNITO_CLIENT_ID
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add gateway `
  --name my-gateway-secure `
  --runtimes CustomerSupport `
  --authorizer-type CUSTOM_JWT `
  --discovery-url $COGNITO_DISCOVERY_URL `
  --allowed-clients $COGNITO_CLIENT_ID
```
{{< /tab >}}
{{< /tabs >}}

### Thêm lại Warranty Target

Thêm Lambda target kiểm tra bảo hành vào gateway mới đã bảo mật:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore add gateway-target `
  --type lambda-function-arn `
  --name WarrantyCheck `
  --lambda-arn $WARRANTY_LAMBDA_ARN `
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json `
  --gateway my-gateway-secure
```
{{< /tab >}}
{{< /tabs >}}

{{% notice note %}}
Gateway mới sử dụng tên biến môi trường khác: `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL`. Tên biến được tạo từ tên gateway với dấu gạch ngang chuyển thành gạch dưới và viết hoa.
{{% /notice %}}

### Cập nhật client.py

Cập nhật `app/CustomerSupport/mcp_client/client.py` để sử dụng URL gateway mới và truyền header xác thực:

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


def get_gateway_mcp_client(auth_header=None):
    gateway_url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL")
    if not gateway_url:
        return None
    headers = {}
    if auth_header:
        headers["Authorization"] = auth_header
    transport = StreamableHttpTransport(gateway_url, headers=headers)
    return MCPClient(transport)
```

**Thay đổi chính:** Hàm `get_gateway_mcp_client()` bây giờ nhận tham số `auth_header` và truyền nó đến Gateway transport. Biến môi trường đã thay đổi từ `AGENTCORE_GATEWAY_MY_GATEWAY_URL` thành `AGENTCORE_GATEWAY_MY_GATEWAY_SECURE_URL`.

### Cập nhật main.py

Cập nhật `app/CustomerSupport/main.py` để truyền header xác thực qua Gateway client trên mỗi request:

```python
import json
import base64
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client, get_gateway_mcp_client
from memory.session import get_memory_session_manager

app = BedrockAgentCoreApp()
log = app.logger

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


def extract_user_id(context) -> str:
    """Extract user ID from JWT token in Authorization header.

    Decodes the JWT payload (without verification — AgentCore already validated it)
    and extracts the Cognito username as the user identity.
    """
    auth_header = context.request_headers.get('authorization', '')
    if auth_header.startswith('Bearer '):
        token = auth_header[7:]
        try:
            # Decode JWT payload (base64url-encoded, second segment)
            payload_segment = token.split('.')[1]
            # Add padding if needed
            padding = 4 - len(payload_segment) % 4
            if padding != 4:
                payload_segment += '=' * padding
            payload = json.loads(base64.urlsafe_b64decode(payload_segment))
            user_id = payload.get('cognito:username') or payload.get('sub', 'anonymous')
            log.info(f"Authenticated user: {user_id}")
            return user_id
        except (IndexError, ValueError, KeyError) as e:
            log.warning(f"Failed to decode JWT: {e}")
            return 'anonymous'
    # Fallback to custom header if no JWT
    return context.request_headers.get('x-amzn-bedrock-agentcore-runtime-custom-user-id', 'anonymous')


# --- Agent Setup ---
@app.entrypoint
async def invoke(payload, context):
    log.info("Invoking Agent.....")
    session_id = context.session_id
    user_id = extract_user_id(context)
    auth_header = context.request_headers.get('authorization', '')

    if not session_id:
        raise ValueError("session_id is required. Pass --session-id when invoking.")

    # Build tools list per-request (Gateway client needs the auth header)
    request_tools = [get_return_policy, get_product_info]

    exa_client = get_streamable_http_mcp_client()
    if exa_client:
        request_tools.append(exa_client)

    gateway_client = get_gateway_mcp_client(auth_header=auth_header if auth_header else None)
    if gateway_client:
        request_tools.append(gateway_client)

    agent = Agent(
        model=load_model(),
        session_manager=get_memory_session_manager(session_id, user_id),
        system_prompt=SYSTEM_PROMPT,
        tools=request_tools
    )

    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

**Các thay đổi chính so với phiên bản trước:**

1. **Gateway client theo request** — Gateway MCP client giờ được tạo trên mỗi request với header xác thực của người dùng hiện tại, để Gateway có thể xác minh danh tính người gọi.
2. **Agent theo request** — Agent không còn được cache toàn cục vì danh sách tools thay đổi theo request (header auth khác nhau).
3. **`extract_user_id` từ JWT** — Danh tính người dùng đến từ JWT token đã xác thực thay vì custom header.

### Xác thực và Triển khai

```bash
agentcore validate
agentcore deploy -y -v
```

### Kiểm tra Gateway đã Bảo mật

Gọi agent với xác thực và kiểm tra warranty tool qua Gateway đã bảo mật:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_SECURE=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "Check warranty for PROD-002 and PROD-003" \
  --session-id $SESSION_SECURE \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_SECURE = [guid]::NewGuid().ToString()

agentcore invoke "Check warranty for PROD-002 and PROD-003" `
  --session-id $SESSION_SECURE `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

Agent sẽ trả lời với chi tiết bảo hành cho cả hai sản phẩm, được lấy qua Gateway đã bảo mật. JWT token được truyền từ client → Runtime → Gateway, duy trì chuỗi xác thực end-to-end.

## Bước 6: Tạo Lưu lượng Thử nghiệm

Tạo nhiều lần gọi để điền dữ liệu có ý nghĩa vào dashboard quan sát:

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
SESSION_TRAFFIC=$(python3 -c 'import uuid; print(uuid.uuid4())')

agentcore invoke "What products do you have in the electronics category?" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Tell me about the return policy for audio products" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Is the warranty still valid for PROD-005?" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream

agentcore invoke "Compare the USB-C Hub and the Laptop Stand" \
  --session-id $SESSION_TRAFFIC \
  --bearer-token $AUTH_RESULT \
  --stream
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$SESSION_TRAFFIC = [guid]::NewGuid().ToString()

agentcore invoke "What products do you have in the electronics category?" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Tell me about the return policy for audio products" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Is the warranty still valid for PROD-005?" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream

agentcore invoke "Compare the USB-C Hub and the Laptop Stand" `
  --session-id $SESSION_TRAFFIC `
  --bearer-token $AUTH_RESULT `
  --stream
```
{{< /tab >}}
{{< /tabs >}}

{{% notice info %}}
**Token hết hạn?** Cognito ID token hết hạn sau 1 giờ. Nếu bạn gặp lỗi 401, chạy lại lệnh `initiate-auth` để lấy token mới:
{{% /notice %}}

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
AUTH_RESULT=$(aws cognito-idp initiate-auth \
  --auth-flow USER_PASSWORD_AUTH \
  --client-id $COGNITO_WEB_CLIENT_ID \
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" \
  --query 'AuthenticationResult.IdToken' --output text)
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
$AUTH_RESULT = aws cognito-idp initiate-auth `
  --auth-flow USER_PASSWORD_AUTH `
  --client-id $COGNITO_WEB_CLIENT_ID `
  --auth-parameters USERNAME=testuser,PASSWORD="WorkshopPass123!" `
  --query 'AuthenticationResult.IdToken' --output text
```
{{< /tab >}}
{{< /tabs >}}

## Kiến trúc

![Sơ đồ kiến trúc Lab 4 hiển thị cấu hình production đầy đủ với xác thực Cognito, Runtime, Gateway và khả năng quan sát CloudWatch](/images/workshop/lab4_architecture_diagram.png)

```
┌─────────┐     ┌─────────────┐     ┌─────────────────────┐
│  Client │────▶│   Cognito   │     │  Amazon CloudWatch  │
│  (CLI)  │◀────│  (JWT Auth) │     │  ┌───────────────┐  │
└────┬────┘     └─────────────┘     │  │ Traces (OTel) │  │
     │                               │  │ Logs          │  │
     │ Bearer Token                  │  │ Metrics       │  │
     ▼                               │  └───────────────┘  │
┌─────────────────────┐              └──────────▲──────────┘
│  AgentCore Runtime  │                         │
│  ┌───────────────┐  │─────── telemetry ───────┘
│  │ CustomerSupport│  │
│  │   (microVM)   │  │
│  └───┬───────┬───┘  │
└──────┼───────┼───────┘
       │       │
       ▼       ▼
┌──────────┐ ┌─────────────────────┐
│  Memory  │ │  AgentCore Gateway  │
│ (session │ │  (JWT-secured)      │
│  + long  │ │       │             │
│  term)   │ │       ▼             │
└──────────┘ │  ┌──────────────┐   │
             │  │WarrantyCheck │   │
             │  │  (Lambda)    │   │
             │  └──────────────┘   │
             └─────────────────────┘
```

{{% notice note %}}
Việc thêm xác thực JWT không thay đổi pipeline quan sát. Traces, logs và metrics tiếp tục tự động chảy về CloudWatch bất kể xác thực có được bật hay không.
{{% /notice %}}

## Điều gì vừa Xảy ra?

Trong lab này bạn đã:

1. **Xác minh deployment** — xác nhận tất cả tài nguyên từ Labs 1-3 đang chạy
2. **Kiểm tra tính liên tục phiên** — chứng minh rằng các phiên microVM duy trì trạng thái trong một phiên và cô lập giữa các phiên
3. **Khám phá khả năng quan sát** — xem traces, logs và metrics qua CLI và CloudWatch Console
4. **Bảo mật Runtime** — thêm xác thực JWT để chỉ người dùng có token Cognito hợp lệ mới có thể gọi agent
5. **Bảo mật Gateway** — tạo lại Gateway với JWT auth để bảo vệ tool endpoints end-to-end
6. **Tạo lưu lượng thử nghiệm** — điền dữ liệu lần gọi thực vào dashboard quan sát

### CLI Làm gì Phía sau

Khi bạn chạy `agentcore deploy`, CLI:

1. **Đóng gói code** — bundle `main.py`, dependencies và cấu hình
2. **Upload lên S3** — lưu trữ artifact triển khai
3. **Tạo/cập nhật Runtime** — provision hoặc cập nhật môi trường runtime dựa trên microVM
4. **Tạo/cập nhật Gateway** — provision hoặc cập nhật proxy tương thích MCP
5. **Inject biến môi trường** — tự động thiết lập `AGENTCORE_GATEWAY_*` URLs, memory endpoints và MCP URLs
6. **Bật khả năng quan sát** — cấu hình OpenTelemetry auto-instrumentation với CloudWatch làm backend
7. **Cấu hình authorization** — thiết lập JWT validation tại tầng Runtime và Gateway

### Quản lý Phiên

| Khía cạnh | Hành vi |
|-----------|---------|
| **Cô lập** | Mỗi phiên chạy trong microVM riêng — không có state chia sẻ giữa các phiên |
| **Tính liên tục** | Trong một phiên, agent duy trì toàn bộ lịch sử hội thoại |
| **Bộ nhớ xuyên phiên** | AgentCore Memory (Lab 2) lưu trữ kiến thức xuyên phiên cho cùng người dùng |
| **Bộ nhớ phạm vi phiên** | Ngữ cảnh hội thoại chỉ tồn tại trong vòng đời microVM của phiên |
| **Thời lượng tối đa** | Phiên tự động kết thúc sau 8 giờ không hoạt động |
| **Định dạng Session ID** | Tối thiểu 33 ký tự (khuyến nghị UUID) |

## Chúc mừng!

Agent của bạn giờ chạy với khả năng vận hành cấp production:

- ✅ **Serverless runtime** — compute dựa trên microVM, tự động scale
- ✅ **Quản lý phiên** — các phiên người dùng cô lập, có trạng thái
- ✅ **Khả năng quan sát đầy đủ** — traces, logs và metrics không cần thay đổi code
- ✅ **Xác thực JWT** — bảo mật được hỗ trợ bởi Cognito trên cả Runtime và Gateway
- ✅ **Quản lý CLI** — triển khai, giám sát và khắc phục sự cố từ terminal

### Tiếp theo

Trong Lab 5, bạn sẽ đánh giá chất lượng agent sử dụng kiểm thử tự động — đảm bảo agent phản hồi chính xác, sử dụng tools phù hợp và xử lý các edge case trước khi đưa ra cho người dùng.

→ Tiếp theo: [Lab 5: Đánh giá Chất lượng Agent]({{< ref "lab5-evaluations" >}})

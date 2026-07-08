---
title: "Lab 3: Mở rộng Công cụ với Gateway"
date: 2026-04-29
weight: 4
chapter: false
pre: " <b> 4. </b> "
---

## Lab 3: Mở rộng Công cụ với Gateway

⏱️ Thời gian dự kiến: ~30 phút

### Giới thiệu

Trong bài lab này, bạn sẽ chuyển từ các công cụ được định nghĩa trực tiếp trong mã agent sang các công cụ tập trung, sẵn sàng cho doanh nghiệp được quản lý thông qua AgentCore Gateway.

AgentCore Gateway là một proxy tương thích MCP được quản lý, cho phép nhiều agent khám phá, xác thực và gọi các công cụ thông qua một điểm cuối hợp nhất.

![Sơ đồ kiến trúc cho thấy agent gọi công cụ check_warranty qua AgentCore Gateway đến một hàm AWS Lambda](/images/workshop/lab3_architecture_diagram.png)

### Tại sao sử dụng AgentCore Gateway?

AgentCore Gateway cho phép bạn "MCPify" các tài nguyên hiện có, biến chúng thành các công cụ mà bất kỳ agent nào cũng có thể khám phá và sử dụng thông qua giao thức MCP tiêu chuẩn.

Các loại mục tiêu được hỗ trợ:
- **AWS Lambda functions** — Gói các hàm serverless hiện có thành các công cụ MCP
- **Amazon API Gateway REST API stages** — Hiển thị trực tiếp các REST API được quản lý
- **OpenAPI schema targets** — Trỏ đến bất kỳ dịch vụ HTTP nào được mô tả bằng OpenAPI
- **Smithy model targets** — Sử dụng các mô hình dịch vụ Smithy làm định nghĩa công cụ
- **MCP server targets** — Proxy và bảo mật các điểm cuối tương thích MCP hiện có
- **Built-in templates** — Trình kết nối dựng sẵn cho các dịch vụ bên thứ ba phổ biến

### Bước 1: Xác minh Hàm AWS Lambda

Bài lab này sử dụng một hàm Lambda (`workshop-warranty-check`) mô phỏng API kiểm tra bảo hành doanh nghiệp. Lấy ARN:

```bash
WARRANTY_LAMBDA_ARN=$(aws ssm get-parameter \
  --name /app/customersupport/agentcore/warranty_check_lambda_arn \
  --query 'Parameter.Value' --output text)
echo "Lambda ARN: $WARRANTY_LAMBDA_ARN"
```

### Bước 2: Tạo Lược đồ Công cụ

Tạo `app/CustomerSupport/tool/warranty_schema.json`:

```json
[
  {
    "name": "check_warranty",
    "description": "Check the warranty status of a product by its product ID (e.g. PROD-001). Returns warranty duration, status (active/expired), and expiration date.",
    "inputSchema": {
      "type": "object",
      "properties": {
        "product_id": {
          "type": "string",
          "description": "The product ID to check warranty for (e.g. PROD-001)"
        }
      },
      "required": ["product_id"]
    }
  }
]
```

### Bước 3: Thêm Gateway và Target qua CLI

```bash
agentcore add gateway --name my-gateway --runtimes CustomerSupport

agentcore add gateway-target \
  --type lambda-function-arn \
  --name WarrantyCheck \
  --lambda-arn $WARRANTY_LAMBDA_ARN \
  --tool-schema-file app/CustomerSupport/tool/warranty_schema.json \
  --gateway my-gateway
```

### Bước 4: Cập nhật Agent để Sử dụng Công cụ Gateway

Cập nhật `app/CustomerSupport/mcp_client/client.py` để thêm MCP client gateway:

```python
import os
from mcp.client.streamable_http import streamablehttp_client
from strands.tools.mcp.mcp_client import MCPClient

EXAMPLE_MCP_ENDPOINT = "https://mcp.exa.ai/mcp"

def get_streamable_http_mcp_client() -> MCPClient:
    return MCPClient(lambda: streamablehttp_client(EXAMPLE_MCP_ENDPOINT))

def get_gateway_mcp_client() -> MCPClient | None:
    url = os.environ.get("AGENTCORE_GATEWAY_MY_GATEWAY_URL")
    if not url:
        return None
    return MCPClient(lambda: streamablehttp_client(url))
```

Cập nhật `app/CustomerSupport/main.py` để import và sử dụng `get_gateway_mcp_client`.

### Bước 5: Triển khai

```bash
agentcore deploy -y -v
```

### Bước 6: Kiểm tra Công cụ Gateway

```bash
SESSION_C=$(python3 -c "import uuid; print(uuid.uuid4())")
agentcore invoke "Check the warranty for product PROD-003" \
  --session-id $SESSION_C \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```

### Chúc mừng!

Bạn đã MCPify một hàm Lambda hiện có và chuyển từ công cụ cục bộ sang quản lý công cụ tập trung.

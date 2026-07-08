---
title: "Lab 1: Xây dựng Agent Prototype"
date: 2026-04-29
weight: 2
chapter: false
pre: " <b> 1. </b> "
---

**⏱️ Thời gian ước tính: ~20 phút**

## Tổng quan

Trong lab này, bạn sẽ xây dựng một prototype agent hỗ trợ khách hàng cho một công ty thương mại điện tử. Agent sẽ có khả năng xử lý các yêu cầu phổ biến của khách hàng bằng ba công cụ chuyên biệt:

- **`get_return_policy()`** — Tra cứu chính sách đổi trả cho các danh mục sản phẩm khác nhau
- **`get_product_info()`** — Tìm kiếm thông tin và thông số kỹ thuật sản phẩm
- **`Exa MCP Tools`** — Tìm kiếm trên web để hỗ trợ khắc phục sự cố

Kiến trúc sẽ như sau:

![sơ đồ kiến trúc](/images/workshop/lab1_architecture_diagram.png)

Bạn sẽ sử dụng AgentCore CLI để khởi tạo dự án, sau đó tùy chỉnh agent với các công cụ này. Khi hoàn thành, bạn sẽ có một agent hoạt động có thể:

- Trả lời câu hỏi về chính sách đổi trả
- Tra cứu thông tin chi tiết sản phẩm
- Tìm kiếm trên web để lấy thông tin khắc phục sự cố
- Kết hợp kết quả từ các công cụ với kiến thức của nó để đưa ra phản hồi hữu ích

### Điều gì xảy ra khi bạn hỏi agent một câu hỏi?

Khi khách hàng hỏi điều gì đó như *"Chính sách đổi trả tai nghe của tôi là gì?"*, agent sẽ:

1. **Phân tích truy vấn** — Phân tích câu hỏi của khách hàng
2. **Lựa chọn công cụ** — Xác định công cụ nào cần sử dụng (`get_return_policy`)
3. **Thực thi công cụ** — Gọi công cụ với các tham số chính xác
4. **Tổng hợp phản hồi** — Kết hợp kết quả từ công cụ với kiến thức của nó
5. **Kiểm tra chất lượng** — Đảm bảo phản hồi tuân theo hướng dẫn trong system prompt

## Bước 1: Tạo Dự án

Mở Kiro IDE và đảm bảo bạn đã mở terminal tích hợp (`Cmd+`` trên macOS hoặc `Ctrl+`` trên Windows/Linux). Tất cả các lệnh trong lab này nên được chạy trong terminal của Kiro.

Chạy lệnh `agentcore create` để khởi tạo một dự án mới:

{{< tabs >}}
{{< tab name="AgentCore CLI" >}}

Lệnh dưới đây sử dụng rõ ràng `--framework`, `--model-provider`, và `--memory`. Ngoài ra, bạn có thể chỉ dùng cờ `--defaults` để tạo một agent Python sử dụng Strands Agents SDK với Amazon Bedrock làm model provider và không có memory.

{{< tabs >}}
{{< tab name="macOS/Linux" >}}
```bash
agentcore create \
  --name CustomerSupport \
  --framework Strands \
  --model-provider Bedrock \
  --memory none
```
{{< /tab >}}
{{< tab name="Windows" >}}
```powershell
agentcore create `
  --name CustomerSupport `
  --framework Strands `
  --model-provider Bedrock `
  --memory none
```
{{< /tab >}}
{{< /tabs >}}

{{< /tab >}}
{{< tab name="Tương tác" >}}

Chạy `agentcore create` không có cờ để khởi động trình hướng dẫn tương tác:

```bash
agentcore create
```

Chế độ tương tác cho phép bạn chọn từ các tùy chọn sau:

- **Framework** — Strands Agents, LangChain/LangGraph, CrewAI, Google Agent Development Kit (ADK), hoặc OpenAI Agents SDK
- **Model provider** — Amazon Bedrock, Anthropic, OpenAI, hoặc Gemini
- **Memory** — Không có, chỉ ngắn hạn, hoặc dài hạn và ngắn hạn
- **Build type** — CodeZip (mặc định) hoặc Container

1. Nhập `CustomerSupport` làm tên dự án của bạn.

{{% notice info "Đảm bảo sử dụng `CustomerSupport` làm tên dự án" %}}
Các phần tiếp theo của workshop này phụ thuộc vào việc có đúng tên dự án. Hãy đảm bảo sử dụng `CustomerSupport` để tránh sự khác biệt trong suốt workshop.
{{% /notice %}}

2. Chọn agent framework và model provider của bạn.
3. Xem lại cấu hình và xác nhận.

{{< /tab >}}
{{< /tabs >}}

Bạn sẽ thấy:

```
[done] Create CustomerSupport/ project directory
[done] Prepare agentcore/ directory
[done] Initialize git repository
[done] Add agent to project
[done] Set up Python environment
Created:
  CustomerSupport/
    app/CustomerSupport/    Python agent (Strands)
    agentcore/              Config and CDK project

Project created successfully!
```

### Mở dự án trong Kiro

Nếu dự án không tự động mở, bạn có thể mở thủ công:

- Nhấp **Open a project** trên trang Kiro Getting Started:

![Nhấp Open a project trên trang Getting Started](/images/workshop/lab1_open_project.png)

- Điều hướng đến thư mục `CustomerSupport` bạn vừa tạo và nhấp **Open**.
- Bạn sẽ thấy toàn bộ cấu trúc dự án trong thanh bên của Kiro:

![Dự án đã mở trong Kiro với file explorer hiển thị cấu trúc agent](/images/workshop/lab1_project_opened.png)

Điều hướng vào dự án trong terminal:

```bash
cd CustomerSupport
```

## Bước 2: Khám phá Cấu trúc Dự án

Dành một chút thời gian để hiểu những gì đã được tạo:

```
CustomerSupport/
├── AGENTS.md                    # AI assistant context file
├── README.md
├── agentcore/
│   ├── agentcore.json           # Main project config
│   ├── aws-targets.json         # Deployment targets
│   ├── .env.local               # API keys (gitignored)
│   ├── .cli/deployed-state.json # Deployment state (auto-managed)
│   ├── .llm-context/            # TypeScript type definitions
│   └── cdk/                     # CDK infrastructure
└── app/
    └── CustomerSupport/
        ├── main.py              # Agent entry point
        ├── model/load.py        # Model configuration
        ├── mcp_client/client.py # MCP client (Exa AI web search)
        └── pyproject.toml       # Python dependencies
```

Các file quan trọng cần xem:

**`app/CustomerSupport/main.py`** — Điểm khởi đầu của agent. Nó tạo một Strands Agent với:
- Một system prompt ("You are a helpful assistant")
- Một công cụ mẫu `add_numbers`
- Một MCP client kết nối với Exa AI để tìm kiếm web

**`app/CustomerSupport/model/load.py`** — Cấu hình model. Mặc định, nó sử dụng Claude Sonnet 4.5 thông qua Amazon Bedrock.

**`agentcore/agentcore.json`** — Cấu hình dự án định nghĩa các agent, memory, credentials, và các tài nguyên khác.

### Hiểu các thư mục con `agentcore/`

**`agentcore/.llm-context/`** — Chứa các định nghĩa kiểu TypeScript chỉ đọc (`agentcore.ts`, `aws-targets.ts`) phản ánh các file cấu hình JSON. Các file này tồn tại để các trợ lý lập trình AI (như Kiro) có thể hiểu schema, quy tắc xác thực, và các ràng buộc của cấu hình dự án. Bạn không nên chỉnh sửa các file này — chúng được tự động tạo bởi CLI.

**`agentcore/.cli/`** — Thư mục trạng thái nội bộ CLI:
- `deployed-state.json` — Theo dõi các tài nguyên đã được triển khai và ARN của chúng. CLI sử dụng file này để ánh xạ cấu hình cục bộ với các tài nguyên AWS đã triển khai (ví dụ: runtime ID, memory ID, gateway URL). Bắt đầu trống (`{"targets": {}}`) và được điền sau khi chạy `agentcore deploy`.
- `logs/` — Log server dev cục bộ từ các phiên `agentcore dev`.

**`agentcore/cdk/`** — Một dự án [AWS CDK](https://aws.amazon.com/cdk/) đầy đủ (TypeScript) mà CLI sử dụng để triển khai hạ tầng. Khi bạn chạy `agentcore deploy`, CLI tổng hợp các CloudFormation template từ mã CDK này và triển khai chúng. Nó sử dụng các L3 construct `@aws/agentcore-cdk` để tạo các tài nguyên AgentCore (runtime, memory, gateway). Bạn không cần chỉnh sửa phần này trừ khi muốn tùy chỉnh hạ tầng vượt ngoài những gì CLI cung cấp.

## Bước 3: Tùy chỉnh Agent với Công cụ Hỗ trợ Khách hàng

Dự án được tạo đi kèm với một công cụ mẫu `add_numbers` và một Exa AI MCP client. Hãy thay thế công cụ mẫu bằng các công cụ hỗ trợ khách hàng.

Mở `app/CustomerSupport/main.py` trong trình soạn thảo của Kiro. Trong thanh bên, mở rộng `app` → `CustomerSupport` và nhấp `main.py`:

![Điều hướng đến app/CustomerSupport/main.py trong thanh bên](/images/workshop/lab1_main_py_location.png)

Thay thế toàn bộ nội dung của `main.py` bằng đoạn mã sau:

{{% notice info "Đoạn mã này làm gì" %}}
Muốn hiểu đoạn mã này làm gì? Hãy hỏi AI chat của Kiro! Mở bảng AI chat bằng cách nhấp biểu tượng chat ở thanh bên trái hoặc nhấn `Option+Command+B` (macOS) / `Ctrl+Alt+B` (Windows/Linux). Bạn có thể hỏi Kiro về các file cụ thể hoặc chỉ cần dán mã vào terminal AI chat của Kiro!

Đây là một thói quen tốt nên xây dựng trong suốt workshop. Bất cứ khi nào bạn gặp mã mà bạn muốn hiểu rõ hơn, AI chat của Kiro có thể phân tích nó cho bạn, giải thích từng hàm, hoặc làm rõ cách các phần khớp với nhau. Hãy coi nó như một lập trình viên đồng hành am hiểu ngồi ngay bên cạnh bạn.
{{% /notice %}}

```python
from strands import Agent, tool
from bedrock_agentcore.runtime import BedrockAgentCoreApp
from model.load import load_model
from mcp_client.client import get_streamable_http_mcp_client

app = BedrockAgentCoreApp()
log = app.logger

# Exa AI MCP client for web search
mcp_clients = [get_streamable_http_mcp_client()]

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


def get_or_create_agent():
    global _agent
    if _agent is None:
        _agent = Agent(
            model=load_model(),
            system_prompt="""You are a helpful and professional customer support assistant for an e-commerce company.

Your role is to:
- Provide accurate information using the tools available to you
- Be friendly, patient, and understanding with customers
- Always offer additional help after answering questions
- If you can't help with something, direct customers to the appropriate contact

You have access to tools for looking up return policies, searching product information, and more. Additional tools may be available at runtime — always check your full tool list and use the most appropriate tool for each customer request.

Always use tools to get accurate, up-to-date information rather than guessing.""",
            tools=tools
        )
    return _agent


@app.entrypoint
async def invoke(payload, context):
    log.info("Invoking Agent.....")
    agent = get_or_create_agent()
    stream = agent.stream_async(payload.get("prompt"))
    async for event in stream:
        if "data" in event and isinstance(event["data"], str):
            yield event["data"]


if __name__ == "__main__":
    app.run()
```

## Bước 4: Khởi động Server Dev Cục bộ

Quay lại terminal của Kiro, khởi chạy agent cục bộ:

{{< tabs >}}
{{< tab name="AgentCore CLI" >}}

Khởi động server phát triển cục bộ trực tiếp:

```bash
agentcore dev
```

CLI khởi động một server phát triển cục bộ với giao diện Agent inspector chat tương tác cho phép bạn gửi prompt, kiểm tra trace, xem tất cả tài nguyên, memory, và nhiều hơn nữa tại một nơi. Điều này nâng cao trải nghiệm phát triển khi xây dựng trên AgentCore:

![Server dev AgentCore đang chạy với chat tương tác](/images/workshop/lab1_dev_logs.png)

{{< /tab >}}
{{< tab name="Tương tác" >}}

Chạy `agentcore` để mở màn hình chính TUI, sau đó chọn **dev** để khởi động server phát triển cục bộ và đưa bạn đến AgentCore agent inspector:

```bash
agentcore
```

{{< /tab >}}
{{< /tabs >}}

## Bước 5: Kiểm thử Agent của bạn

Trong AgentCore agent inspector, thử các truy vấn sau:

**Kiểm thử công cụ chính sách đổi trả:**

```
What's the return policy for electronics?
```

Kết quả mong đợi: Agent gọi `get_return_policy("electronics")` và trả về cửa sổ đổi trả 30 ngày kèm điều kiện. Các trace thực tế có sẵn ngay trong AgentCore agent Inspector:

![Giao diện AgentCore Inspector](/images/workshop/lab1_inspector_response.png)

Bạn có thể thấy phản hồi cho biết 1 công cụ đã được sử dụng, cung cấp kích thước input và output token, một chế độ xem timeline hiển thị chính xác thời gian được sử dụng ở đâu (bao gồm cả lệnh gọi công cụ cục bộ) trong quá trình gọi và phản hồi của agent.

**Kiểm thử công cụ thông tin sản phẩm:**

```
Tell me about the Wireless Headphones
```

Kết quả mong đợi: Agent gọi `get_product_info("headphones")` và trả về thông tin chi tiết sản phẩm, giá cả, và thông tin bảo hành.

**Kiểm thử tìm kiếm web:**

```
Search for common Bluetooth headphone troubleshooting tips
```

Kết quả mong đợi: Agent sử dụng Exa AI MCP server để tìm kiếm trên web và trả về thông tin khắc phục sự cố liên quan.

**Kiểm thử truy vấn đa công cụ:**

```
I bought a Smart Watch (PROD-002) and want to return it. What's the return policy?
```

Kết quả mong đợi: Agent gọi cả `get_product_info("PROD-002")` để xác định danh mục và `get_return_policy("electronics")` để cung cấp chính sách đổi trả.

## Bước 6: Kiểm thử bằng Lệnh CLI (Không tương tác)

Bạn cũng có thể gọi agent từ dòng lệnh mà không cần TUI tương tác. Trong Kiro, bạn có thể chia terminal để chạy cả hai lệnh song song — nhấp biểu tượng chia terminal (⊞) trong bảng terminal, hoặc sử dụng `Cmd+\` (macOS) / `Ctrl+\` (Windows/Linux).

Trong terminal đầu tiên, khởi động dev server ở chế độ không tương tác:

```bash
agentcore dev --no-browser --logs
```

Bạn sẽ thấy server khởi động và bắt đầu theo dõi thay đổi:

![Dev server đang chạy ở chế độ logs](/images/workshop/lab1_inspector.png)

Sau đó, trong terminal thứ hai, gọi agent:

```bash
agentcore dev "What can you do?" --stream
```

Agent phản hồi với tóm tắt các khả năng của nó, được stream trực tiếp đến terminal:

![Phản hồi agent được stream đến terminal qua lệnh CLI](/images/workshop/lab1_cli_invoke.png)

Điều này hữu ích cho scripting và các pipeline CI/CD.

## Bước 7: Triển khai agent lên AWS

Phát triển cục bộ với `agentcore dev` rất tuyệt vời để lặp nhanh — bạn có hot reload, phản hồi tức thì, và vòng phát triển chặt chẽ. Nhưng đến một lúc nào đó, bạn muốn agent chạy trên cloud: có khả năng mở rộng, luôn hoạt động, và sẵn sàng phục vụ người dùng thực.

Tin tốt là AgentCore CLI biến việc này thành một dòng lệnh duy nhất. Tất cả thiết lập hạ tầng — đóng gói mã, vai trò IAM, cấu hình runtime — đều được xử lý tự động phía sau.

```bash
agentcore deploy
```

Sau đó bạn có thể kiểm tra trạng thái triển khai

```bash
agentcore status
```

Và gọi agent đã triển khai

```bash
agentcore invoke "What can you do?"
```

Bây giờ kiến trúc của bạn trông như sau:

![Sơ đồ Kiến trúc Cập nhật](/images/workshop/lab1_updated_architecture_diagram.png)

## Điều gì vừa xảy ra?

Khi bạn chạy `agentcore create`, CLI đã:
- **Khởi tạo dự án** — Tạo cấu trúc thư mục với `agentcore/` (cấu hình + CDK) và `app/` (mã agent)
- **Tạo mã agent** — Tạo `main.py` với một Strands Agent, công cụ mẫu, và một MCP client
- **Thiết lập môi trường Python** — Tạo virtual environment và cài đặt dependencies qua `uv`
- **Khởi tạo git** — Thiết lập git repository với các file `.gitignore` phù hợp

Khi bạn tùy chỉnh `main.py`, bạn đã:
- **Thay thế công cụ mẫu** bằng các công cụ chuyên biệt (`get_return_policy`, `get_product_info`)
- **Giữ lại MCP client** (Exa AI) làm khả năng tìm kiếm web
- **Thêm system prompt hỗ trợ khách hàng** để hướng dẫn hành vi của agent

Khi bạn chạy `agentcore dev`, CLI đã:
- **Tạo `.venv`** nếu chưa tồn tại
- **Chạy `uv sync`** để cài đặt dependencies từ `pyproject.toml`
- **Khởi động uvicorn** với agent trên port 8080
- **Bật hot reload** — mọi thay đổi mã được tự động nhận diện

Khi bạn chạy `agentcore deploy`, CLI đã:
- **Đóng gói agent** — Gom mã và dependencies thành artifact có thể triển khai
- **Cung cấp hạ tầng** — Tạo các vai trò IAM cần thiết và môi trường runtime qua CDK
- **Triển khai lên AgentCore Runtime** — Đẩy agent lên một endpoint được quản lý hoàn toàn, có khả năng mở rộng trên cloud

## Chúc mừng!

Bạn đã tạo nền tảng cho một agent hỗ trợ khách hàng! Trong các lab tiếp theo, bạn sẽ thêm:

- **Lab 2:** Memory bền vững cho các cuộc hội thoại được cá nhân hóa
- **Lab 3:** Gateway để quản lý công cụ tập trung và an toàn
- **Lab 4:** Khả năng quan sát production và quản lý phiên
- **Lab 5:** Đánh giá chất lượng liên tục
- **Lab 6:** Giao diện chat cho khách hàng

→ Tiếp theo: [Lab 2: Thêm Memory cho Agent]({{< ref "lab2-memory" >}})

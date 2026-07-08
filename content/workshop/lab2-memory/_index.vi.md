---
title: "Lab 2: Thêm Bộ nhớ cho Tác nhân"
date: 2026-04-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

## Lab 2: Thêm Bộ nhớ cho Tác nhân

⏱️ Thời gian ước tính: ~20 phút

### Tổng quan

Hãy tưởng tượng: Một khách hàng thân thiết liên hệ với đội ngũ hỗ trợ về một vấn đề. Ba tuần sau, họ liên hệ lại nhưng phải lặp lại mọi thứ vì tác nhân không có bộ nhớ.

Amazon Bedrock AgentCore Memory giải quyết vấn đề này bằng cách cung cấp dịch vụ quản lý cho phép các tác nhân AI duy trì ngữ cảnh theo thời gian.

![Sơ đồ kiến trúc cho thấy tác nhân truy xuất lịch sử phiên và các tương tác trước đó từ AgentCore Memory](/images/workshop/lab2_architecture_diagram.png)

### Những gì bạn sẽ xây dựng

Tác nhân của bạn sẽ phát triển từ một nguyên mẫu hay quên thành trợ lý nhận biết khách hàng có khả năng:
- Nhận dạng ngay lập tức khách hàng quay lại
- Tự động ghi nhớ sở thích cá nhân
- Kết nối các cuộc hội thoại liên quan một cách liền mạch
- Đưa ra đề xuất được cá nhân hóa

### Cách AgentCore Memory Hoạt động

AgentCore Memory hoạt động ở hai cấp độ:
- **SEMANTIC** — Ghi lại thông tin thực tế từ hội thoại (tên, sở thích, chi tiết đơn hàng)
- **SUMMARIZATION** — Tóm tắt hội thoại đã nén để cung cấp tính liên tục qua các phiên

### Bước 1: Thêm Bộ nhớ vào Dự án

```bash
agentcore add memory \
  --name SharedMemory \
  --strategies SEMANTIC,SUMMARIZATION \
  --expiry 30
```

### Bước 2: Tích hợp Bộ nhớ vào Mã Tác nhân

Tạo `app/CustomerSupport/memory/session.py`:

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

### Bước 3: Cập nhật main.py

Cập nhật `app/CustomerSupport/main.py` để sử dụng mẫu agent factory với trình quản lý phiên bộ nhớ. Các thay đổi chính:
- Import `get_memory_session_manager` từ `memory.session`
- Tạo tác nhân theo phiên/người dùng bằng `get_or_create_agent()`
- Trích xuất `session_id` và `user_id` từ ngữ cảnh runtime

Thêm `requestHeaderAllowlist` vào `agentcore.json`:

```json
"requestHeaderAllowlist": ["X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id"]
```

![agentcore.json hiển thị cấu hình SharedMemory với các chiến lược SEMANTIC và SUMMARIZATION](/images/workshop/lab2_agentcore_memory_config.png)

### Bước 4: Triển khai

```bash
agentcore deploy -y -v
```

### Bước 5: Kiểm thử Bộ nhớ

```bash
SESSION_A=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "My name is Sarah and I prefer email updates. I recently bought a Smart Watch." \
  --session-id $SESSION_A \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream

sleep 2m

SESSION_B=$(python3 -c 'import uuid; print(uuid.uuid4())')
agentcore invoke "Do you know anything about me?" \
  --session-id $SESSION_B \
  -H "X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id: Sarah" --stream
```

### Chúc mừng!

Tác nhân của bạn giờ đây có thể ghi nhớ khách hàng qua các phiên làm việc bằng AgentCore Memory!

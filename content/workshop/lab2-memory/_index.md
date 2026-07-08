---
title: "Lab 2: Add Memory to Your Agent"
date: 2026-04-29
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

## Lab 2: Add Memory to Your Agent

⏱️ Estimated time: ~20 minutes

### Overview

Picture this: A valued customer contacts your support team about an issue. Three weeks later they contact support again, but now they have to repeat everything because your agent has no memory.

Amazon Bedrock AgentCore Memory addresses this by providing a managed service that enables AI agents to maintain context over time.

![Architecture diagram showing the agent retrieving session history and previous interactions from AgentCore Memory](/images/workshop/lab2_architecture_diagram.png)

### What You'll Build

Your agent will evolve from a forgetful prototype to a customer-aware assistant that:
- Instantly recognizes returning customers
- Recalls individual preferences automatically
- Connects related conversations seamlessly
- Provides personalized suggestions

### How AgentCore Memory Works

AgentCore Memory operates on two levels:
- **SEMANTIC** — Captures factual information from conversations (names, preferences, order details)
- **SUMMARIZATION** — Compressed conversation summaries that provide continuity across sessions

### Step 1: Add Memory to Your Project

```bash
agentcore add memory \
  --name SharedMemory \
  --strategies SEMANTIC,SUMMARIZATION \
  --expiry 30
```

### Step 2: Integrate Memory into Your Agent Code

Create `app/CustomerSupport/memory/session.py`:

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

### Step 3: Update main.py

Update `app/CustomerSupport/main.py` to use the agent factory pattern with memory session manager. The key changes:
- Import `get_memory_session_manager` from `memory.session`
- Create agents per session/user using `get_or_create_agent()`
- Extract `session_id` and `user_id` from the runtime context

Add the `requestHeaderAllowlist` to `agentcore.json`:

```json
"requestHeaderAllowlist": ["X-Amzn-Bedrock-AgentCore-Runtime-Custom-User-Id"]
```

![agentcore.json showing the SharedMemory configuration with SEMANTIC and SUMMARIZATION strategies](/images/workshop/lab2_agentcore_memory_config.png)

### Step 4: Deploy

```bash
agentcore deploy -y -v
```

### Step 5: Test Memory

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

### Congratulations!

Your agent now remembers customers across sessions using AgentCore Memory!

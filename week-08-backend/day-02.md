---
title: FastAPI + LangChain 集成
week: 8
day: 2
duration: 2-3小时
---

# FastAPI + LangChain 集成

> 第 8 周 / Day 2 | 预计 2-3小时

## 学习目标

- 将 Agent / RAG 应用封装为 FastAPI REST 接口
- 实现同步对话接口和 SSE 流式对话接口
- 掌握请求排队和并发控制策略

## 学习内容

### 1. 项目结构设计

```
agent-api/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI 入口
│   ├── config.py            # 配置管理
│   ├── models.py            # Pydantic 数据模型
│   ├── dependencies.py      # 依赖注入
│   ├── middleware.py        # 中间件
│   ├── routers/
│   │   └── chat.py          # 聊天路由
│   └── services/
│       ├── llm_service.py   # LLM 调用封装
│       └── rag_service.py   # RAG 检索封装
├── requirements.txt
├── .env
└── Dockerfile
```

### 2. 数据模型定义

```python
from pydantic import BaseModel, Field
from typing import Optional
from enum import Enum

class Role(str, Enum):
    ASSISTANT = "assistant"
    TRANSLATOR = "translator"
    CODER = "coder"

class ChatRequest(BaseModel):
    message: str = Field(..., description="用户消息", min_length=1)
    role: Role = Field(default=Role.ASSISTANT, description="助手角色")
    session_id: Optional[str] = Field(None, description="会话 ID")

class ChatResponse(BaseModel):
    reply: str = Field(..., description="AI 回复")
    role: str = Field(..., description="使用的角色")
    tokens_used: int = Field(..., description="消耗的 Token 数")

class StreamChunk(BaseModel):
    content: str = Field(..., description="流式内容片段")
    done: bool = Field(default=False, description="是否结束")
```

### 3. 同步对话接口

```python
from fastapi import APIRouter, HTTPException
from app.models import ChatRequest, ChatResponse
from app.services.llm_service import LLMService
import asyncio

router = APIRouter(prefix="/chat", tags=["chat"])
llm_service = LLMService()

# 并发控制信号量
semaphore = asyncio.Semaphore(10)  # 最多 10 个并发请求

@router.post("/", response_model=ChatResponse)
async def chat(request: ChatRequest):
    """同步对话接口"""
    async with semaphore:
        try:
            result = await llm_service.chat(
                message=request.message,
                role=request.role,
                session_id=request.session_id,
                stream=False
            )
            return ChatResponse(
                reply=result["content"],
                role=request.role.value,
                tokens_used=result.get("tokens", 0)
            )
        except Exception as e:
            raise HTTPException(status_code=500, detail=str(e))
```

### 4. SSE 流式对话接口

```python
from fastapi.responses import StreamingResponse
import json

@router.get("/stream")
async def chat_stream(message: str, role: str = "assistant"):
    """SSE 流式对话接口
    
    前端用 EventSource 或 fetch + ReadableStream 消费
    """
    async def event_generator():
        try:
            async for chunk in llm_service.chat_stream(
                message=message,
                role=role
            ):
                data = json.dumps({
                    "content": chunk,
                    "done": False
                }, ensure_ascii=False)
                yield f"data: {data}\n\n"
            
            # 发送结束信号
            yield f"data: {json.dumps({'content': '', 'done': True}, ensure_ascii=False)}\n\n"
        except Exception as e:
            error_data = json.dumps({"error": str(e)}, ensure_ascii=False)
            yield f"data: {error_data}\n\n"
    
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
        }
    )
```

### 5. LLM 服务层封装

```python
from langchain_community.chat_models import ChatZhipuAI
from langchain_core.messages import HumanMessage, SystemMessage, AIMessage
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import ChatPromptTemplate

class LLMService:
    def __init__(self):
        self.llm = ChatZhipuAI(
            model="glm-4",
            temperature=0.7,
            streaming=True,
        )
        # 会话存储（生产环境用 Redis）
        self.sessions: dict[str, list] = {}
    
    async def chat(self, message: str, role: str, session_id: str = None, stream: bool = False):
        system_prompt = self._get_system_prompt(role)
        
        # 获取历史消息
        history = self.sessions.get(session_id or "default", [])
        history.append(HumanMessage(content=message))
        
        # 调用 LLM
        messages = [SystemMessage(content=system_prompt)] + history
        response = await self.llm.ainvoke(messages)
        
        # 保存历史
        history.append(AIMessage(content=response.content))
        self.sessions[session_id or "default"] = history
        
        return {"content": response.content, "tokens": response.response_metadata.get("total_tokens", 0)}
    
    async def chat_stream(self, message: str, role: str, session_id: str = None):
        """流式生成"""
        system_prompt = self._get_system_prompt(role)
        history = self.sessions.get(session_id or "default", [])
        history.append(HumanMessage(content=message))
        
        messages = [SystemMessage(content=system_prompt)] + history
        
        full_response = ""
        async for chunk in self.llm.astream(messages):
            content = chunk.content
            full_response += content
            yield content
        
        history.append(AIMessage(content=full_response))
        self.sessions[session_id or "default"] = history
    
    def _get_system_prompt(self, role: str) -> str:
        prompts = {
            "assistant": "你是一个有帮助的 AI 助手。",
            "translator": "你是一个专业翻译，中英互译。",
            "coder": "你是一个资深程序员，擅长 Python 和 TypeScript。",
        }
        return prompts.get(role, prompts["assistant"])
```

### 6. 前端消费 SSE

```javascript
// 前端用 fetch 消费 SSE 流（比 EventSource 更灵活，支持 POST）
async function streamChat(message) {
  const response = await fetch('/chat/stream?message=' + encodeURIComponent(message));
  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  
  while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    
    const chunk = decoder.decode(value);
    const lines = chunk.split('\n');
    
    for (const line of lines) {
      if (line.startsWith('data: ')) {
        const data = JSON.parse(line.slice(6));
        if (data.done) break;
        // 将 data.content 追加到聊天界面
        appendMessage(data.content);
      }
    }
  }
}
```

## 动手任务

- [ ] 搭建完整的 Agent API 项目结构（routers / services / models）
- [ ] 实现 POST /chat 同步对话接口，支持角色切换
- [ ] 实现 GET /chat/stream SSE 流式接口，支持打字机效果
- [ ] 实现并发控制（asyncio.Semaphore），限制最多 10 个并发 LLM 请求
- [ ] 编写一个简单的 HTML 测试页面，能同时测试同步和流式接口

## 推荐资源

1. FastAPI 自定义响应文档：https://fastapi.tiangolo.com/zh-cn/advanced/custom-response/
2. LangChain 流式输出文档：https://python.langchain.com/docs/how_to/streaming/
3. MDN EventSource 文档：https://developer.mozilla.org/zh-CN/docs/Web/API/EventSource

## 前端类比

- SSE ≈ 前端的 EventSource API，简单但单向（服务端 -> 客户端）
- WebSocket ≈ Socket.io，双向但复杂，适合需要客户端推送的场景
- StreamingResponse ≈ 前端的 ReadableStream，逐块传输数据
- 并发控制（Semaphore）≈ 前端的请求并发控制（axios 拦截器中限制并发数）

## 今日产出

实现一个完整的 Agent API 服务，包含同步对话和 SSE 流式对话两个接口，用 HTML 页面完成端到端测试。

## 复习问题

1. SSE 和 WebSocket 在 AI 对话中各有什么优劣？
2. 如何控制 API 并发避免 LLM API 过载？
3. 流式输出在前端如何消费？

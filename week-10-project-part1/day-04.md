---
title: FastAPI 接口开发
week: 10
day: 4
duration: 2-3小时
---

# FastAPI 接口开发

> 第 10 周 / Day 4 | 预计 2-3小时

## 学习目标

为智能客服系统开发完整的 REST API 层。实现对话接口（同步 + SSE 流式）、历史记录查询、会话管理等接口，添加请求校验、全局错误处理、日志记录，利用 FastAPI 自带的 Swagger 生成 API 文档。

## 学习内容

### 1. FastAPI 项目入口

构建 FastAPI 应用的入口文件，整合中间件和路由：

```python
# app/main.py
from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from contextlib import asynccontextmanager
import structlog

from app.config import settings
from app.core.middleware import RequestLoggingMiddleware, RateLimitMiddleware
from app.core.exceptions import register_exception_handlers
from app.api import chat, knowledge, stats

logger = structlog.get_logger()

@asynccontextmanager
async def lifespan(app: FastAPI):
    """应用生命周期管理：启动时初始化，关闭时清理"""
    logger.info("application.starting", env=settings.APP_NAME)
    # 初始化 RAG 服务、Redis 连接等
    yield
    logger.info("application.stopping")
    # 清理资源

app = FastAPI(
    title=settings.APP_NAME,
    version="1.0.0",
    description="企业智能客服 RAG 系统 API",
    lifespan=lifespan,
)

# 中间件
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
app.add_middleware(RequestLoggingMiddleware)
app.add_middleware(RateLimitMiddleware)

# 注册异常处理器
register_exception_handlers(app)

# 注册路由
app.include_router(chat.router, prefix="/api/v1", tags=["对话"])
app.include_router(knowledge.router, prefix="/api/v1", tags=["知识库"])
app.include_router(stats.router, prefix="/api/v1", tags=["统计"])
```

### 2. 数据模型定义

使用 Pydantic 定义请求和响应模型，确保类型安全：

```python
# app/models/request.py
from pydantic import BaseModel, Field
from typing import Optional

class ChatRequest(BaseModel):
    """对话请求"""
    message: str = Field(..., min_length=1, max_length=2000, description="用户消息")
    session_id: Optional[str] = Field(None, description="会话ID，为空则创建新会话")
    user_id: Optional[str] = Field(None, description="用户ID")

class StreamChatRequest(BaseModel):
    """流式对话请求"""
    message: str = Field(..., min_length=1, max_length=2000)
    session_id: Optional[str] = None
    user_id: Optional[str] = None

# app/models/response.py
from pydantic import BaseModel
from typing import Optional
from datetime import datetime

class ChatResponse(BaseModel):
    """对话响应"""
    answer: str = Field(..., description="AI 回答")
    session_id: str = Field(..., description="会话ID")
    sources: list[dict] = Field(default_factory=list, description="引用来源")
    created_at: datetime = Field(default_factory=datetime.now)

class SessionInfo(BaseModel):
    """会话信息"""
    session_id: str
    created_at: datetime
    message_count: int
    last_message: Optional[str] = None

class HistoryResponse(BaseModel):
    """历史会话列表"""
    sessions: list[SessionInfo]
    total: int

class MessageRecord(BaseModel):
    """单条消息记录"""
    role: str  # user / assistant
    content: str
    timestamp: datetime
    sources: list[dict] = Field(default_factory=list)

class SessionDetail(BaseModel):
    """会话详情"""
    session_id: str
    messages: list[MessageRecord]
    created_at: datetime
```

### 3. 对话接口实现

实现同步对话和 SSE 流式对话两个核心接口：

```python
# app/api/chat.py
from fastapi import APIRouter, HTTPException, Depends
from fastapi.responses import StreamingResponse
from app.models.request import ChatRequest, StreamChatRequest
from app.models.response import ChatResponse, SessionDetail
from app.services.agent import CustomerServiceAgent
from app.core.deps import get_agent_service

router = APIRouter()


@router.post("/chat", response_model=ChatResponse)
async def chat(req: ChatRequest, agent=Depends(get_agent_service)):
    """
    同步对话接口

    发送用户消息，获取 AI 完整回答。适用于非实时场景。
    """
    try:
        result = await agent.chat(
            user_input=req.message,
            session_id=req.session_id or str(uuid.uuid4()),
            user_id=req.user_id,
        )
        return ChatResponse(**result)
    except Exception as e:
        logger.error("chat.error", error=str(e), session_id=req.session_id)
        raise HTTPException(status_code=500, detail="服务暂时不可用，请稍后重试")


@router.post("/chat/stream")
async def chat_stream(req: StreamChatRequest, agent=Depends(get_agent_service)):
    """
    SSE 流式对话接口

    发送用户消息，以 Server-Sent Events 方式逐字返回 AI 回答。
    适用于需要打字机效果的前端聊天界面。
    """
    async def event_generator():
        session_id = req.session_id or str(uuid.uuid4())

        try:
            async for chunk in agent.chat_stream(
                user_input=req.message,
                session_id=session_id,
                user_id=req.user_id,
            ):
                # SSE 格式：data: {json}\n\n
                yield f"data: {chunk.model_dump_json()}\n\n"

            # 发送结束信号
            yield f"data: {json.dumps({'type': 'done', 'session_id': session_id})}\n\n"

        except Exception as e:
            logger.error("chat_stream.error", error=str(e))
            yield f"data: {json.dumps({'type': 'error', 'message': '服务暂时不可用'})}\n\n"

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "Connection": "keep-alive",
            "X-Accel-Buffering": "no",
        },
    )
```

### 4. 会话管理接口

```python
@router.get("/sessions", response_model=HistoryResponse)
async def list_sessions(
    user_id: Optional[str] = None,
    limit: int = 20,
    offset: int = 0,
):
    """获取历史会话列表"""
    sessions = await session_service.list_sessions(user_id, limit, offset)
    return HistoryResponse(sessions=sessions, total=len(sessions))


@router.get("/sessions/{session_id}", response_model=SessionDetail)
async def get_session(session_id: str):
    """获取会话详情（含完整对话记录）"""
    detail = await session_service.get_session_detail(session_id)
    if not detail:
        raise HTTPException(status_code=404, detail="会话不存在")
    return detail


@router.delete("/sessions/{session_id}")
async def delete_session(session_id: str):
    """删除会话"""
    await session_service.delete_session(session_id)
    return {"message": "会话已删除"}
```

### 5. 全局错误处理

```python
# app/core/exceptions.py
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
import structlog

logger = structlog.get_logger()

class AppException(Exception):
    """自定义业务异常"""
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code

class RateLimitExceeded(AppException):
    def __init__(self):
        super().__init__("RATE_LIMIT", "请求过于频繁，请稍后再试", 429)

class SessionNotFound(AppException):
    def __init__(self):
        super().__init__("SESSION_NOT_FOUND", "会话不存在", 404)

def register_exception_handlers(app: FastAPI):
    @app.exception_handler(AppException)
    async def app_exception_handler(request: Request, exc: AppException):
        logger.warning(
            "app_exception",
            code=exc.code,
            message=exc.message,
            path=request.url.path,
        )
        return JSONResponse(
            status_code=exc.status_code,
            content={"error": {"code": exc.code, "message": exc.message}},
        )

    @app.exception_handler(Exception)
    async def global_exception_handler(request: Request, exc: Exception):
        logger.error(
            "unhandled_exception",
            error=str(exc),
            path=request.url.path,
        )
        return JSONResponse(
            status_code=500,
            content={"error": {"code": "INTERNAL_ERROR", "message": "服务器内部错误"}},
        )
```

### 6. 请求日志中间件

```python
# app/core/middleware.py
import time
import structlog
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

logger = structlog.get_logger()

class RequestLoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        start_time = time.time()
        request_id = str(uuid.uuid4())[:8]
        request.state.request_id = request_id

        logger.info(
            "request.start",
            method=request.method,
            path=request.url.path,
            request_id=request_id,
        )

        response = await call_next(request)

        duration = time.time() - start_time
        logger.info(
            "request.complete",
            method=request.method,
            path=request.url.path,
            status_code=response.status_code,
            duration_ms=round(duration * 1000, 2),
            request_id=request_id,
        )
        return response
```

### 7. API 文档验证

FastAPI 自带 Swagger UI，启动服务后访问：

```
# 启动服务
uvicorn app.main:app --reload

# Swagger UI
http://localhost:8000/docs

# ReDoc
http://localhost:8000/redoc
```

确保所有接口在 Swagger 中可正确展示和测试。

## 动手任务

- [ ] 搭建 FastAPI 项目入口（app/main.py），整合中间件
- [ ] 定义 Pydantic 请求/响应模型（ChatRequest、ChatResponse 等）
- [ ] 实现 POST /api/v1/chat 同步对话接口
- [ ] 实现 POST /api/v1/chat/stream SSE 流式对话接口
- [ ] 实现会话管理接口（列表、详情、删除）
- [ ] 添加全局异常处理器和请求日志中间件
- [ ] 用 curl 或 Swagger 测试所有接口

## 推荐资源

1. 第 9 周 FastAPI 代码（复用之前的成果）
2. FastAPI 官方文档: https://fastapi.tiangolo.com/
3. FastAPI 中间件: https://fastapi.tiangolo.com/advanced/middleware/
4. SSE 协议规范: https://html.spec.whatwg.org/multipage/server-sent-events.html

## 前端类比

- **API 设计和前端的后端 API 调用完全互通**，你设计 API 时要站在前端开发者的角度思考：接口是否好用、字段命名是否一致、错误格式是否统一
- **Pydantic 模型** 就像前端的 TypeScript 接口定义（interface），保证前后端数据结构一致。FastAPI 的自动类型校验类似前端的 Zod/Joi 校验
- **FastAPI 自带的 Swagger UI** 非常方便，不需要额外写文档，类似前端 Storybook 自动生成组件文档
- **建议给每个 API 加上 rate limiting**，就像前端防止用户疯狂点击按钮一样，后端也要防止接口被恶意调用
- **全局异常处理** 类似 React ErrorBoundary，捕获所有未处理异常，返回统一的错误格式

## 今日产出

## 复习问题

1. 你的 API 设计遵循了 RESTful 规范吗？
2. 流式接口的数据格式是什么？
3. 如何处理 API 错误？

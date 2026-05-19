---
title: 异步处理 & 错误处理
week: 8
day: 3
duration: 2小时
---

# 异步处理 & 错误处理

> 第 8 周 / Day 3 | 预计 2小时

## 学习目标

- 掌握 FastAPI 的异步处理最佳实践
- 实现全局异常处理器（类似前端 ErrorBoundary）
- 构建请求日志中间件和 API 限流机制

## 学习内容

### 1. FastAPI 异步处理最佳实践

理解 async 和 sync 端点的区别，以及何时使用哪种：

```python
from fastapi import FastAPI
import asyncio
import httpx
import time

app = FastAPI()

# I/O 密集型 -> 用 async（LLM API 调用、数据库查询）
@app.get("/async-query")
async def async_query():
    """异步端点：不会阻塞其他请求"""
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com/data")
    return {"data": response.json()}

# CPU 密集型 -> 用普通函数（FastAPI 自动放到线程池）
@app.get("/cpu-task")
def cpu_task():
    """同步端点：FastAPI 自动用线程池执行，不阻塞事件循环"""
    result = sum(i * i for i in range(1000000))
    return {"result": result}

# 同时发起多个异步请求
@app.get("/parallel-requests")
async def parallel_requests():
    """并行调用多个 LLM API，大幅降低总延迟"""
    async with httpx.AsyncClient() as client:
        tasks = [
            client.get("https://api.llm.com/chat", json={"msg": "hello"}),
            client.get("https://api.llm.com/chat", json={"msg": "world"}),
            client.get("https://api.llm.com/chat", json={"msg": "test"}),
        ]
        results = await asyncio.gather(*tasks)
    return {"results": [r.json() for r in results]}
```

关键原则：
- 调用外部 API / 数据库 / LLM：使用 `async` + `await`
- CPU 密集计算（如数据处理）：使用普通 `def`，FastAPI 自动用线程池
- 多个独立 I/O 操作：用 `asyncio.gather()` 并行执行

### 2. 全局异常处理器

类似前端的 React ErrorBoundary，捕获所有未处理异常并返回统一格式：

```python
from fastapi import FastAPI, Request, HTTPException
from fastapi.responses import JSONResponse
from fastapi.exceptions import RequestValidationError
from pydantic import BaseModel

app = FastAPI()

class ErrorResponse(BaseModel):
    error: str
    detail: str
    status_code: int

# 自定义业务异常
class BusinessException(Exception):
    def __init__(self, message: str, status_code: int = 400):
        self.message = message
        self.status_code = status_code

# 处理业务异常
@app.exception_handler(BusinessException)
async def business_exception_handler(request: Request, exc: BusinessException):
    return JSONResponse(
        status_code=exc.status_code,
        content=ErrorResponse(
            error="BusinessError",
            detail=exc.message,
            status_code=exc.status_code
        ).model_dump()
    )

# 处理 HTTP 异常
@app.exception_handler(HTTPException)
async def http_exception_handler(request: Request, exc: HTTPException):
    return JSONResponse(
        status_code=exc.status_code,
        content=ErrorResponse(
            error="HTTPError",
            detail=exc.detail,
            status_code=exc.status_code
        ).model_dump()
    )

# 处理请求参数验证错误
@app.exception_handler(RequestValidationError)
async def validation_exception_handler(request: Request, exc: RequestValidationError):
    errors = exc.errors()
    detail = "; ".join([f"{e['loc'][-1]}: {e['msg']}" for e in errors])
    return JSONResponse(
        status_code=422,
        content=ErrorResponse(
            error="ValidationError",
            detail=detail,
            status_code=422
        ).model_dump()
    )

# 兜底：处理所有未捕获异常
@app.exception_handler(Exception)
async def global_exception_handler(request: Request, exc: Exception):
    import traceback
    traceback.print_exc()  # 服务端打印完整堆栈
    return JSONResponse(
        status_code=500,
        content=ErrorResponse(
            error="InternalServerError",
            detail="服务器内部错误，请稍后重试",
            status_code=500
        ).model_dump()
    )
```

### 3. 请求日志中间件（增强版）

```python
import uuid
import time
import json
from fastapi import Request

@app.middleware("http")
async def request_logging_middleware(request: Request, call_next):
    # 生成请求 ID，方便链路追踪
    request_id = str(uuid.uuid4())[:8]
    start_time = time.time()
    
    # 记录请求信息
    print(json.dumps({
        "event": "request_start",
        "request_id": request_id,
        "method": request.method,
        "path": request.url.path,
        "query": str(request.query_params),
        "client": request.client.host if request.client else "unknown",
    }, ensure_ascii=False))
    
    try:
        response = await call_next(request)
        
        duration_ms = (time.time() - start_time) * 1000
        
        # 记录响应信息
        print(json.dumps({
            "event": "request_end",
            "request_id": request_id,
            "method": request.method,
            "path": request.url.path,
            "status_code": response.status_code,
            "duration_ms": round(duration_ms, 2),
        }, ensure_ascii=False))
        
        # 在响应头中附带请求 ID
        response.headers["X-Request-ID"] = request_id
        return response
        
    except Exception as e:
        duration_ms = (time.time() - start_time) * 1000
        print(json.dumps({
            "event": "request_error",
            "request_id": request_id,
            "method": request.method,
            "path": request.url.path,
            "error": str(e),
            "duration_ms": round(duration_ms, 2),
        }, ensure_ascii=False))
        raise
```

### 4. API 限流（slowapi）

防止 API 被滥用，保护 LLM API 配额：

```python
# pip install slowapi
from slowapi import Limiter
from slowapi.util import get_remote_address
from slowapi.errors import RateLimitExceeded
from slowapi.middleware import SlowAPIMiddleware

limiter = Limiter(key_func=get_remote_address)
app.state.limiter = limiter
app.add_middleware(SlowAPIMiddleware)

# 限流异常处理
@app.exception_handler(RateLimitExceeded)
async def rate_limit_handler(request: Request, exc: RateLimitExceeded):
    return JSONResponse(
        status_code=429,
        content=ErrorResponse(
            error="RateLimitExceeded",
            detail="请求过于频繁，请稍后重试",
            status_code=429
        ).model_dump()
    )

# 每分钟最多 20 次请求
@app.post("/chat")
@limiter.limit("20/minute")
async def chat(request: Request, body: ChatRequest):
    return {"reply": "..."}

# LLM 调用接口更严格的限流：每分钟 10 次
@app.post("/chat/stream")
@limiter.limit("10/minute")
async def chat_stream(request: Request, message: str):
    return StreamingResponse(...)
```

### 5. 超时处理

```python
import asyncio
from httpx import Timeout, AsyncClient

# 设置 HTTP 请求超时
TIMEOUT_CONFIG = Timeout(30.0, connect=10.0)

async def call_llm_with_timeout(prompt: str, timeout: float = 30.0):
    """带超时的 LLM 调用"""
    try:
        async with asyncio.timeout(timeout):
            result = await llm.ainvoke(prompt)
            return result
    except TimeoutError:
        raise BusinessException(
            message=f"LLM 请求超时（{timeout}s），请稍后重试",
            status_code=504
        )
```

## 动手任务

- [ ] 为 Agent API 添加完整的全局异常处理器（业务异常、HTTP 异常、验证异常、兜底异常）
- [ ] 实现增强版请求日志中间件（含请求 ID、耗时、状态码）
- [ ] 集成 slowapi，为 `/chat` 和 `/chat/stream` 接口添加限流
- [ ] 为 LLM 调用添加超时处理（30 秒超时自动降级）
- [ ] 测试各种异常场景（无效参数、API 过载、超时），确认返回统一格式

## 推荐资源

1. FastAPI 错误处理文档：https://fastapi.tiangolo.com/zh-cn/tutorial/handling-errors/
2. slowapi 限流库：https://github.com/laurentS/slowapi
3. asyncio 官方文档 - 超时处理：https://docs.python.org/3/library/asyncio-task.html#timeouts

## 前端类比

- 全局异常处理 ≈ React ErrorBoundary，捕获所有未处理异常并展示友好 UI
- API 限流 ≈ 前端的 debounce / throttle，保护后端不被打挂
- async/await ≈ 前端的 Promise async/await，处理异步操作
- 请求 ID ≈ 前端的 `X-Request-ID` 请求头，用于追踪整条请求链路
- 超时处理 ≈ 前端的 axios timeout 配置

## 今日产出

为 Agent API 添加完整的错误处理、日志、限流机制，确保服务在生产环境中的健壮性。

## 复习问题

1. 全局异常处理和前端的 ErrorBoundary 有什么类似？
2. 为什么要做 API 限流？
3. 异步和非异步在 FastAPI 中的性能差异有多大？

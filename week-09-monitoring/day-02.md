---
title: 日志系统
week: 9
day: 2
duration: 2小时
---

# 日志系统

> 第 9 周 / Day 2 | 预计 2小时

## 学习目标

- 学习 Python 结构化日志库 structlog 和 Loguru
- 配置不同级别的日志（DEBUG / INFO / WARNING / ERROR）
- 实现请求日志中间件，记录请求 ID、耗时、参数

## 学习内容

### 1. 为什么 AI 应用特别需要好的日志

```
传统 Web 应用日志：
  POST /api/users 200 45ms
  GET /api/posts 200 120ms

AI 应用日志（复杂得多）：
  [request-abc123] POST /chat
    → LLM 调用: glm-4, prompt_tokens=150, completion_tokens=200, latency=2.3s
    → Tool 调用: web_search("React 19"), latency=0.8s, results=5
    → RAG 检索: query="React 19 新特性", top_k=3, latency=0.05s
    → LLM 调用: glm-4, prompt_tokens=800, completion_tokens=500, latency=3.1s
  [request-abc123] 200 total=6.25s total_tokens=1650
```

AI 应用链路长、耗时长、成本高，日志是定位问题的唯一手段。

### 2. structlog - 结构化 JSON 日志

```bash
pip install structlog
```

```python
import structlog
import json

# 配置 structlog
structlog.configure(
    processors=[
        structlog.contextvars.merge_contextvars,   # 自动注入上下文变量
        structlog.processors.add_log_level,          # 添加日志级别
        structlog.processors.TimeStamper(fmt="iso"), # ISO 格式时间戳
        structlog.processors.StackInfoRenderer(),    # 异常时输出堆栈
        structlog.processors.JSONRenderer(),         # JSON 格式输出
    ],
    wrapper_class=structlog.make_filtering_bound_logger(  # 日志级别过滤
        logging.INFO  # 开发环境用 DEBUG，生产用 INFO
    ),
    context_class=dict,
    logger_factory=structlog.PrintLoggerFactory(),
    cache_logger_on_first_use=True,
)

# 获取 logger 实例
logger = structlog.get_logger()

# 基础日志
logger.info("server_started", host="0.0.0.0", port=8000)

# 带上下文的日志
logger.info(
    "llm_call",
    model="glm-4",
    prompt_tokens=150,
    completion_tokens=200,
    latency_ms=2300,
    request_id="abc123",
)

# 错误日志（自动附带异常堆栈）
try:
    result = await llm.ainvoke(prompt)
except Exception as e:
    logger.error(
        "llm_call_failed",
        error=str(e),
        model="glm-4",
        request_id="abc123",
        exc_info=True,
    )
```

JSON 输出示例：
```json
{"event": "llm_call", "model": "glm-4", "prompt_tokens": 150, "completion_tokens": 200, "latency_ms": 2300, "request_id": "abc123", "level": "info", "timestamp": "2026-05-19T14:30:00Z"}
```

### 3. Loguru - 更友好的日志库

```bash
pip install loguru
```

```python
from loguru import logger

# Loguru 开箱即用，无需配置
logger.info("Hello World!")

# 自定义格式
logger.add(
    "logs/app_{time:YYYY-MM-DD}.log",   # 按天分割日志文件
    rotation="500 MB",                   # 文件超过 500MB 自动轮转
    retention="30 days",                 # 保留 30 天
    compression="gz",                    # 压缩旧日志
    format="{time:YYYY-MM-DD HH:mm:ss} | {level} | {message}",
    level="INFO",
)

# 不同级别
logger.debug("调试信息，仅在开发环境输出")
logger.info("常规信息")
logger.warning("警告：Token 消耗接近预算")
logger.error("错误：LLM API 调用失败")
logger.critical("严重错误：数据库连接丢失")

# 异常日志（自动输出完整堆栈）
try:
    result = 1 / 0
except ZeroDivisionError:
    logger.exception("计算错误")  # 自动附带堆栈信息
```

### 4. 请求日志中间件（structlog 版）

```python
import uuid
import time
import structlog
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware

logger = structlog.get_logger()

class RequestLoggingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request_id = str(uuid.uuid4())[:8]
        
        # 绑定 request_id 到日志上下文
        structlog.contextvars.clear_contextvars()
        structlog.contextvars.bind_contextvars(request_id=request_id)
        
        start_time = time.time()
        
        logger.info(
            "request_start",
            method=request.method,
            path=request.url.path,
            query=str(request.query_params),
            client=request.client.host if request.client else "unknown",
        )
        
        try:
            response = await call_next(request)
            
            duration_ms = (time.time() - start_time) * 1000
            
            logger.info(
                "request_end",
                method=request.method,
                path=request.url.path,
                status_code=response.status_code,
                duration_ms=round(duration_ms, 2),
            )
            
            response.headers["X-Request-ID"] = request_id
            return response
            
        except Exception as e:
            duration_ms = (time.time() - start_time) * 1000
            
            logger.error(
                "request_error",
                method=request.method,
                path=request.url.path,
                error=str(e),
                duration_ms=round(duration_ms, 2),
                exc_info=True,
            )
            raise
        finally:
            structlog.contextvars.unbind_contextvars("request_id")
```

### 5. AI 专用日志记录器

```python
class AgentLogger:
    """AI Agent 专用日志记录器"""
    
    def __init__(self, request_id: str):
        self.request_id = request_id
        self.logger = structlog.get_logger()
        self.steps = []
    
    def log_llm_call(self, model: str, prompt_tokens: int, 
                     completion_tokens: int, latency_ms: float):
        self.logger.info(
            "agent.llm_call",
            request_id=self.request_id,
            model=model,
            prompt_tokens=prompt_tokens,
            completion_tokens=completion_tokens,
            total_tokens=prompt_tokens + completion_tokens,
            latency_ms=round(latency_ms, 2),
        )
    
    def log_tool_call(self, tool_name: str, args: dict, 
                      result: str, latency_ms: float):
        self.logger.info(
            "agent.tool_call",
            request_id=self.request_id,
            tool=tool_name,
            args=args,
            result_length=len(str(result)),
            latency_ms=round(latency_ms, 2),
        )
    
    def log_rag_retrieval(self, query: str, top_k: int, 
                          result_count: int, latency_ms: float):
        self.logger.info(
            "agent.rag_retrieval",
            request_id=self.request_id,
            query=query,
            top_k=top_k,
            result_count=result_count,
            latency_ms=round(latency_ms, 2),
        )
    
    def log_summary(self, total_duration_ms: float, 
                    total_tokens: int):
        self.logger.info(
            "agent.summary",
            request_id=self.request_id,
            total_duration_ms=round(total_duration_ms, 2),
            total_tokens=total_tokens,
            steps=len(self.steps),
        )
```

### 6. 日志级别配置建议

| 环境 | 日志级别 | 说明 |
|------|---------|------|
| 开发环境 | DEBUG | 输出所有日志，包括 LLM prompt 和 completion |
| 测试环境 | INFO | 输出关键操作日志 |
| 生产环境 | INFO | 输出关键操作 + WARNING / ERROR |
| 故障排查 | DEBUG (临时) | 临时调整排查具体问题 |

## 动手任务

- [ ] 安装 structlog，配置 JSON 格式输出
- [ ] 实现请求日志中间件（含 request_id、耗时、状态码）
- [ ] 创建 AgentLogger 专用日志类，记录 LLM / Tool / RAG 调用
- [ ] 配置按天分割的日志文件（保留 30 天）
- [ ] 用 curl 发送请求，确认 JSON 日志正确输出到文件和终端

## 推荐资源

1. structlog 官方文档：https://www.structlog.org/
2. Loguru GitHub：https://github.com/Delgan/loguru
3. Python logging 最佳实践：https://docs.python.org/3/howto/logging.html

## 前端类比

- structlog ≈ 前端的 winston / pino（Node.js 结构化日志库）
- JSON 日志格式 ≈ 前端发送到 Sentry 的错误事件格式
- loguru ≈ 前端的 console 对象增强版（`console.info` 自动带颜色和时间戳）
- 日志级别 ≈ 前端的 console.log / warn / error 分级
- 按天分割日志 ≈ 前端的日志轮转策略（如 Sentry 的 release tracking）
- 日志中间件 ≈ 前端的 axios 请求/响应拦截器

## 今日产出

为 API 添加结构化日志系统，日志格式为 JSON，包含请求 ID、LLM 调用详情、耗时等信息。

## 复习问题

1. 结构化日志和普通文本日志有什么区别？
2. 为什么 AI 应用的日志特别重要？
3. 日志级别应该如何配置？

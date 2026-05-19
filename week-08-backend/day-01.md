---
title: FastAPI 核心 - 深入
week: 8
day: 1
duration: 2-3小时
---

# FastAPI 核心 - 深入

> 第 8 周 / Day 1 | 预计 2-3小时

## 学习目标

- 复习 FastAPI 基础，掌握依赖注入（Depends）、中间件、CORS 等进阶特性
- 学习 WebSocket 支持（实时对话场景）
- 对比 FastAPI 和 NestJS 的架构差异，建立跨框架认知

## 学习内容

### 1. 依赖注入（Depends）

FastAPI 的依赖注入系统是其最强大的特性之一，允许你在路由处理函数中声明依赖项，框架自动解析和注入。

```python
from fastapi import Depends, FastAPI

app = FastAPI()

# 依赖项：获取数据库连接
async def get_db():
    db = DatabaseConnection()
    try:
        yield db
    finally:
        db.close()

# 依赖项：认证检查
async def get_current_user(token: str = Header(...)):
    user = verify_token(token)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid token")
    return user

@app.get("/users/me")
async def read_current_user(user=Depends(get_current_user)):
    return {"user": user}

# 依赖链：先认证，再获取数据库
@app.get("/users/{user_id}/posts")
async def read_user_posts(
    user_id: int,
    db=Depends(get_db),
    current_user=Depends(get_current_user)
):
    posts = db.get_posts(user_id)
    return {"posts": posts}
```

### 2. 中间件（Middleware）

中间件在请求到达路由之前和响应返回之后执行，适合做日志记录、CORS、认证等横切关注点。

```python
from fastapi import FastAPI, Request
import time

app = FastAPI()

# 请求日志中间件
@app.middleware("http")
async def log_requests(request: Request, call_next):
    start_time = time.time()
    
    # 请求前
    print(f"--> {request.method} {request.url.path}")
    
    response = await call_next(request)
    
    # 请求后
    duration = time.time() - start_time
    print(f"<-- {request.method} {request.url.path} [{response.status_code}] {duration:.3f}s")
    
    response.headers["X-Process-Time"] = str(duration)
    return response
```

### 3. CORS 配置

前后端分离项目中，CORS 是必备配置：

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # 前端地址
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### 4. WebSocket 支持

AI 对话场景中，WebSocket 实现真正的双向实时通信：

```python
from fastapi import FastAPI, WebSocket
from fastapi.responses import HTMLResponse

app = FastAPI()

html = """
<!DOCTYPE html>
<html>
    <body>
        <ul id="messages"></ul>
        <input id="text" type="text" />
        <button onclick="send()">Send</button>
        <script>
            const ws = new WebSocket("ws://localhost:8000/ws/chat");
            ws.onmessage = (event) => {
                const messages = document.getElementById("messages");
                const li = document.createElement("li");
                li.textContent = event.data;
                messages.appendChild(li);
            };
            function send() {
                const input = document.getElementById("text");
                ws.send(input.value);
                input.value = "";
            }
        </script>
    </body>
</html>
"""

@app.get("/")
async def get():
    return HTMLResponse(html)

@app.websocket("/ws/chat")
async def websocket_endpoint(websocket: WebSocket):
    await websocket.accept()
    while True:
        data = await websocket.receive_text()
        # 这里可以调用 LLM 获取回复
        response = await call_llm(data)
        await websocket.send_text(response)
```

### 5. FastAPI vs NestJS 架构对比

| 特性 | FastAPI | NestJS |
|------|---------|--------|
| 语言 | Python (Type Hints) | TypeScript |
| 依赖注入 | Depends() 函数式 | @Inject() 装饰器式 |
| 中间件 | @app.middleware("http") | NestMiddleware 类 |
| WebSocket | 原生支持 | @WebSocketGateway |
| 验证 | Pydantic | class-validator |
| 性能 | Starlette (ASGI) | Express (适配) |
| AI 生态 | LangChain / LlamaIndex | LangChain.js |

## 动手任务

- [ ] 创建 FastAPI 项目骨架，包含 `main.py`、`dependencies.py`、`middleware.py` 目录结构
- [ ] 实现一个依赖注入示例：模拟获取数据库连接 + 用户认证
- [ ] 编写请求日志中间件，记录请求方法、路径、状态码、耗时
- [ ] 配置 CORS，允许 `http://localhost:3000` 跨域访问
- [ ] 实现一个简单的 WebSocket 端点，能 echo 回客户端发送的消息

## 推荐资源

1. FastAPI 高级用户指南：https://fastapi.tiangolo.com/zh-cn/advanced/
2. FastAPI 依赖注入教程：https://fastapi.tiangolo.com/zh-cn/tutorial/dependencies/
3. FastAPI WebSocket 文档：https://fastapi.tiangolo.com/zh-cn/advanced/websockets/

## 前端类比

- FastAPI 的 `Depends()` ≈ NestJS 的 `@Inject()` 装饰器，都是依赖注入模式
- 中间件 ≈ 前端的 axios interceptor，在请求/响应之间插入逻辑
- CORS 配置 ≈ 前端 vite.config.ts 中的 proxy 配置，解决跨域问题
- WebSocket 端点 ≈ Socket.io 的服务端实现，实时双向通信

## 今日产出

构建一个 FastAPI 项目骨架（含依赖注入、中间件、CORS），代码结构清晰，可直接作为后续 Agent API 项目的脚手架。

## 复习问题

1. FastAPI 的依赖注入和 NestJS 的 DI 有什么区别？
2. 为什么 AI 应用的 API 需要 WebSocket？
3. CORS 在什么场景下需要配置？

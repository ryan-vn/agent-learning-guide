---
title: 链路追踪 - LangSmith / LangFuse
week: 9
day: 1
duration: 2小时
---

# 链路追踪 - LangSmith / LangFuse

> 第 9 周 / Day 1 | 预计 2小时

## 学习目标

- 理解链路追踪的概念和重要性（为什么 Agent 应用需要链路追踪）
- 注册 LangFuse（开源免费）并集成到 LangChain 项目
- 追踪 Agent 的每一步调用（LLM、Tool、Retriever），分析延迟和 Token 消耗

## 学习内容

### 1. 为什么 Agent 应用需要链路追踪

Agent 应用的一个请求可能触发多次 LLM 调用、工具调用、检索操作，传统日志难以追踪完整链路：

```
用户问题: "帮我查一下 React 19 有什么新特性"
│
├── [1] LLM 调用: 意图识别 (150ms, 200 tokens)
│   └── 判断: 需要检索知识库
│
├── [2] Retriever 调用: 向量检索 (80ms)
│   ├── 检索到 3 个文档片段
│   └── Rerank 重排序 (50ms)
│
├── [3] LLM 调用: 生成回答 (2.5s, 1500 tokens)
│   └── 基于 3 个文档片段 + 系统提示生成
│
└── 总耗时: 2.78s, 总 Token: 1700
```

没有链路追踪，你只知道总耗时 2.78s，不知道瓶颈在哪。

### 2. LangFuse 核心概念

```
┌─────────────────────────────────────────────────────┐
│                    LangFuse 数据模型                  │
│                                                     │
│  Trace（追踪）                                       │
│  └── 一个用户请求的完整生命周期                        │
│      类比：前端的一次页面加载                          │
│                                                     │
│  Span（跨度）                                        │
│  └── Trace 中的一个步骤/操作                          │
│      类比：页面加载中的某个资源请求                     │
│                                                     │
│  Generation（生成）                                   │
│  └── 一次 LLM 调用（包含 prompt、completion、token）   │
│      类比：一次 API 调用的请求和响应                    │
│                                                     │
│  Observation（观察）                                  │
│  └── 任何可记录的事件（工具调用、检索操作等）            │
│      类比：console.log 打印的调试信息                  │
└─────────────────────────────────────────────────────┘
```

### 3. LangFuse 集成到 LangChain

**安装**：
```bash
pip install langfuse
```

**配置环境变量**：
```bash
# .env
LANGFUSE_PUBLIC_KEY=pk-lf-xxxxxxxx
LANGFUSE_SECRET_KEY=sk-lf-xxxxxxxx
LANGFUSE_HOST=https://cloud.langfuse.com
```

**在 LangChain 中启用 LangFuse**：

```python
import os
from langfuse.callback import CallbackHandler
from langfuse import Langfuse

# 初始化 LangFuse handler
langfuse_handler = CallbackHandler(
    public_key=os.getenv("LANGFUSE_PUBLIC_KEY"),
    secret_key=os.getenv("LANGFUSE_SECRET_KEY"),
    host=os.getenv("LANGFUSE_HOST"),
)

# 在 LLM 调用时传入 handler
from langchain_community.chat_models import ChatZhipuAI

llm = ChatZhipuAI(model="glm-4", temperature=0.7)

# 每次调用自动记录到 LangFuse
response = llm.invoke(
    "什么是 React 19？",
    config={"callbacks": [langfuse_handler]}
)
```

### 4. 自定义 Trace 追踪

```python
from langfuse import Langfuse

langfuse = Langfuse()

# 手动创建 Trace
trace = langfuse.trace(
    name="chat-request",
    user_id="user-123",
    metadata={"role": "assistant", "platform": "web"},
)

# 添加 Generation（LLM 调用）
generation = trace.generation(
    name="llm-call",
    model="glm-4",
    input="你好",
    output="你好！有什么我可以帮助你的？",
    usage={"prompt_tokens": 10, "completion_tokens": 15, "total_tokens": 25},
    metadata={"temperature": 0.7},
)

# 添加 Span（工具调用）
span = trace.span(
    name="web-search",
    input={"query": "React 19 new features"},
    output={"results_count": 5},
    metadata={"source": "bing"},
)

# 添加自定义观察
trace.score(
    name="user-satisfaction",
    value=4.5,  # 1-5 分
    comment="回答准确，但响应稍慢",
)
```

### 5. FastAPI 集成 LangFuse

```python
from fastapi import FastAPI, Request
from langfuse.callback import CallbackHandler
import uuid

app = FastAPI()

langfuse_handler = CallbackHandler()

@app.post("/chat")
async def chat(request: Request, body: ChatRequest):
    # 每个请求创建独立的 trace ID
    trace_id = str(uuid.uuid4())
    
    # 将 trace ID 和 session ID 关联
    handler = CallbackHandler(
        trace_name=f"chat-{body.role}",
        user_id=body.session_id or "anonymous",
        session_id=body.session_id,
    )
    
    # LLM 调用时自动记录
    result = await llm.ainvoke(
        body.message,
        config={"callbacks": [handler]}
    )
    
    return {"reply": result.content}
```

### 6. LangFuse Dashboard 功能

登录 LangFuse Dashboard 后可以：

- **Traces 列表**：查看所有请求的追踪记录，按时间/用户/状态筛选
- **Trace 详情**：展开查看每一步的输入/输出/耗时/Token
- **性能分析**：平均延迟、P95/P99 延迟、错误率
- **Token 统计**：每日/每用户 Token 消耗
- **Prompt 管理**：版本化管理 System Prompt
- **评估**：对 LLM 输出进行人工评分和自动评估

### 7. LangFuse vs LangSmith 对比

| 特性 | LangFuse | LangSmith |
|------|----------|-----------|
| 开源 | 是（可自部署） | 否（SaaS） |
| 价格 | 免费额度充足 | 免费额度有限 |
| 自部署 | 支持 Docker 自部署 | 不支持 |
| LangChain 集成 | 原生支持 | 原生支持 |
| Prompt 管理 | 支持 | 支持 |
| 评估框架 | 内置 | 内置 |
| 数据所有权 | 完全自有 | 数据在 LangChain 服务器 |

**推荐**：学习阶段用 LangFuse Cloud（免费），生产环境可自部署。

## 动手任务

- [ ] 注册 LangFuse 账号（https://cloud.langfuse.com），创建项目获取 API Key
- [ ] 在 Agent API 项目中集成 LangFuse callback handler
- [ ] 完成一次完整的聊天请求，在 LangFuse Dashboard 查看调用链路
- [ ] 分析调用链路：找出耗时最长的环节，记录 Token 消耗
- [ ] 为不同角色（assistant / translator / coder）添加不同的 trace name

## 推荐资源

1. LangFuse 官方文档：https://langfuse.com/
2. LangFuse + LangChain 集成指南：https://langfuse.com/docs/integration/langchain
3. LangSmith 文档：https://docs.smith.langchain.com/

## 前端类比

- LangFuse ≈ 前端的 Sentry + Performance 监控面板
- Trace ≈ 前端 Performance API 的一次页面加载记录
- Span ≈ 前端的 Resource Timing（某个资源的加载时间）
- Generation ≈ 前端的某个 API 调用的请求/响应记录
- Dashboard ≈ Chrome DevTools 的 Performance 面板
- 没有链路追踪的 Agent 调试 ≈ 没有 DevTools 的前端开发

## 今日产出

将项目接入 LangFuse，能在 Dashboard 查看完整的调用链路、延迟和 Token 消耗。

## 复习问题

1. 链路追踪和前端性能监控（Sentry/DataDog）有什么类似？
2. LangFuse 的 Trace、Span、Generation 分别是什么？
3. 为什么说链路追踪对 Agent 调试至关重要？

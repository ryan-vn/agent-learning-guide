---
title: 项目需求分析 & 架构设计
week: 10
day: 1
duration: 2-3小时
---

# 项目需求分析 & 架构设计

> 第 10 周 / Day 1 | 预计 2-3小时

## 学习目标

为综合实战项目——企业智能客服 RAG 系统进行需求分析和架构设计。绘制系统架构图，确认技术选型（FastAPI + LangChain + ChromaDB + 智谱 GLM），创建标准化的项目结构并初始化 Git 仓库。

## 学习内容

### 1. 项目需求定义

本项目是一个企业级智能客服系统，核心功能：

**基础功能（MVP）：**
- FAQ 自动问答：基于企业知识库回答常见问题
- 知识库检索：上传文档后自动构建向量索引，支持语义搜索
- 多轮对话：维护对话上下文，支持追问和澄清
- 会话管理：新建对话、查看历史、切换对话

**进阶功能：**
- 意图识别：自动判断用户意图（FAQ/知识库查询/转人工）
- 工单创建：当 Agent 无法回答时自动创建工单
- 流式输出：SSE 实现打字机效果
- 引用溯源：回答时附带参考文档来源

### 2. 系统架构设计

```
┌─────────────┐     ┌──────────────────────────────────┐
│  前端 UI     │     │         后端 (FastAPI)             │
│  (React)     │────▶│  ┌─────────┐  ┌───────────────┐  │
│              │ SSE │  │ Agent   │  │  RAG Pipeline  │  │
│  聊天界面     │◀────│  │ Router  │  │  ┌──────────┐ │  │
│  知识库管理   │     │  └────┬────┘  │  │ ChromaDB │ │  │
│  会话管理     │     │       │       │  └──────────┘ │  │
└─────────────┘     │  ┌────▼────┐  └───────────────┘  │
                    │  │ LLM     │                      │
                    │  │ (GLM-4) │                      │
                    │  └─────────┘                      │
                    │  ┌─────────┐  ┌───────────────┐  │
                    │  │ Redis   │  │  LangFuse     │  │
                    │  │ 缓存    │  │  链路追踪      │  │
                    │  └─────────┘  └───────────────┘  │
                    └──────────────────────────────────┘
```

### 3. 技术选型确认

| 层次 | 技术选型 | 理由 |
|------|---------|------|
| Web 框架 | FastAPI | 异步支持好、自动文档、类型校验 |
| LLM | 智谱 GLM-4 | 中文能力强、成本合理 |
| RAG 框架 | LangChain | 生态丰富、组件化好 |
| 向量数据库 | ChromaDB | 轻量、易部署、开发友好 |
| 缓存 | Redis | 高性能、支持多种数据结构 |
| 监控 | LangFuse | 开源、链路追踪能力强 |
| 容器化 | Docker + Compose | 标准化部署、环境一致 |
| 前端 | React + Tailwind | 你最擅长的技术栈 |

### 4. 项目目录结构

```
agent-customer-service/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI 入口
│   ├── config.py            # 配置管理（环境变量）
│   ├── api/                 # API 路由层
│   │   ├── __init__.py
│   │   ├── chat.py          # 对话接口
│   │   ├── knowledge.py     # 知识库接口
│   │   └── stats.py         # 统计接口
│   ├── services/            # 业务逻辑层
│   │   ├── __init__.py
│   │   ├── agent.py         # Agent 核心逻辑
│   │   ├── rag.py           # RAG 检索管道
│   │   └── cache.py         # 缓存服务
│   ├── models/              # 数据模型
│   │   ├── __init__.py
│   │   ├── request.py       # 请求模型
│   │   └── response.py      # 响应模型
│   └── core/                # 核心基础设施
│       ├── __init__.py
│       ├── monitoring.py    # 监控（LangFuse + 日志）
│       ├── middleware.py     # 中间件
│       └── exceptions.py    # 自定义异常
├── data/                    # 测试数据
│   └── faq/                 # FAQ 文档
├── tests/                   # 测试
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── .env.example
└── README.md
```

### 5. 配置管理

使用 Pydantic Settings 管理所有配置项，通过环境变量注入。

```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    # 应用配置
    APP_NAME: str = "Agent Customer Service"
    DEBUG: bool = True
    LOG_LEVEL: str = "DEBUG"

    # LLM 配置
    ZHIPU_API_KEY: str
    ZHIPU_MODEL: str = "glm-4"
    ZHIPU_BASE_URL: str = "https://open.bigmodel.cn/api/paas/v4/"

    # 向量数据库
    CHROMA_HOST: str = "localhost"
    CHROMA_PORT: int = 8000

    # Redis
    REDIS_URL: str = "redis://localhost:6379"

    # LangFuse
    LANGFUSE_PUBLIC_KEY: str = ""
    LANGFUSE_SECRET_KEY: str = ""
    LANGFUSE_HOST: str = "https://cloud.langfuse.com"

    # 限流
    RATE_LIMIT: str = "10/minute"

    class Config:
        env_file = ".env"

settings = Settings()
```

### 6. 初始化 Git 仓库

```bash
# 创建项目并初始化
mkdir agent-customer-service && cd agent-customer-service
git init

# 创建 .gitignore
echo "__pycache__/\n.env\n*.pyc\nnode_modules/\n.DS_Store\n" > .gitignore

# 创建项目结构
mkdir -p app/{api,services,models,core} data/faq tests

# 初始提交
git add .
git commit -m "feat: 初始化项目结构"
```

## 动手任务

- [ ] 确定项目的功能范围（MVP + 进阶功能列表）
- [ ] 绘制系统架构图（可以用 Excalidraw、draw.io 或手绘）
- [ ] 创建标准化的项目目录结构
- [ ] 编写 `config.py` 配置管理模块
- [ ] 编写 `requirements.txt` 依赖列表
- [ ] 初始化 Git 仓库，完成首次提交
- [ ] 编写项目 README（含架构图、技术栈、快速开始）

## 推荐资源

1. AgentGuide 项目实战部分: https://github.com/adongwanai/AgentGuide
2. Excalidraw 架构绘图: https://excalidraw.com/
3. FastAPI 项目结构最佳实践: https://fastapi.tiangolo.com/tutorial/bigger-applications/
4. Python 项目模板: https://github.com/zhanymkanov/fastapi-best-practices

## 前端类比

- **架构设计** 就像前端的系统设计：先画图再写代码。和前端项目初始化一样，先确定技术栈、目录结构、状态管理方案
- **项目结构** 建议 `/app/api`、`/app/services`、`/app/models`、`/app/core`，类似前端 `src/pages`、`src/components`、`src/hooks`、`src/utils` 的分层
- **好的 README** 就是最好的项目文档，类似前端项目的 README：包含截图、技术栈、快速开始、API 文档链接

## 今日产出

## 复习问题

1. 你的系统架构的核心组件有哪些？
2. 为什么要用 RAG 而不是纯 LLM？
3. 项目的技术选型理由是什么？

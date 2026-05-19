---
title: Docker Compose 编排
week: 8
day: 5
duration: 2-3小时
---

# Docker Compose 编排

> 第 8 周 / Day 5 | 预计 2-3小时

## 学习目标

- 理解 Docker Compose 的多容器编排能力
- 编写 docker-compose.yml，一键启动完整的 Agent 应用栈
- 掌握环境变量管理和多环境配置策略

## 学习内容

### 1. 为什么需要 Docker Compose

一个完整的 Agent 应用通常包含多个服务：

```
┌──────────────────────────────────────────────────┐
│                 Docker Compose                     │
│                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ FastAPI  │  │ ChromaDB │  │  Redis   │        │
│  │ (Agent)  │──│(向量数据库)│  │ (缓存)   │        │
│  │ :8000    │  │ :8001    │  │ :6379    │        │
│  └──────────┘  └──────────┘  └──────────┘        │
│                                                   │
│  一条命令启动：docker compose up                   │
│  类比：npm run dev 一键启动开发服务器               │
└──────────────────────────────────────────────────┘
```

### 2. docker-compose.yml 完整配置

```yaml
# docker-compose.yml
version: "3.8"

services:
  # FastAPI Agent 应用
  api:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: agent-api
    ports:
      - "8000:8000"
    environment:
      - ZHIPU_API_KEY=${ZHIPU_API_KEY}
      - REDIS_URL=redis://redis:6379/0
      - CHROMA_HOST=chroma
      - CHROMA_PORT=8001
      - LOG_LEVEL=INFO
    depends_on:
      redis:
        condition: service_healthy
      chroma:
        condition: service_started
    volumes:
      - ./data:/app/data          # 持久化数据
      - ./logs:/app/logs          # 日志目录
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # ChromaDB 向量数据库
  chroma:
    image: chromadb/chroma:latest
    container_name: agent-chroma
    ports:
      - "8001:8000"
    volumes:
      - chroma-data:/chroma/chroma
    restart: unless-stopped

  # Redis 缓存
  redis:
    image: redis:7-alpine
    container_name: agent-redis
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes  # 开启持久化
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  chroma-data:
    driver: local
  redis-data:
    driver: local
```

### 3. 环境变量管理

```bash
# .env 文件（不要提交到 Git！）
ZHIPU_API_KEY=your-zhipu-api-key-here
LOG_LEVEL=DEBUG

# .env.production 文件（生产环境）
ZHIPU_API_KEY=prod-api-key
LOG_LEVEL=INFO
```

在 .gitignore 中添加：
```
.env
.env.production
.env.local
```

在应用代码中读取环境变量：

```python
# app/config.py
from pydantic_settings import BaseSettings
from functools import lru_cache

class Settings(BaseSettings):
    """应用配置，自动从环境变量读取"""
    zhipu_api_key: str
    redis_url: str = "redis://redis:6379/0"
    chroma_host: str = "chroma"
    chroma_port: int = 8001
    log_level: str = "INFO"
    
    class Config:
        env_file = ".env"

@lru_cache()
def get_settings() -> Settings:
    return Settings()
```

### 4. 健康检查接口

在 FastAPI 中添加健康检查端点：

```python
# app/main.py
from fastapi import FastAPI
from app.config import get_settings

app = FastAPI(title="Agent API")

@app.get("/health")
async def health_check():
    """健康检查接口，供 Docker 健康检查使用"""
    return {
        "status": "healthy",
        "service": "agent-api",
    }

@app.get("/ready")
async def readiness_check():
    """就绪检查：检查所有依赖服务是否可用"""
    import redis
    import httpx
    
    checks = {}
    
    # 检查 Redis
    try:
        settings = get_settings()
        r = redis.from_url(settings.redis_url)
        r.ping()
        checks["redis"] = "ok"
    except Exception as e:
        checks["redis"] = f"error: {e}"
    
    # 检查 ChromaDB
    try:
        async with httpx.AsyncClient() as client:
            resp = await client.get(f"http://{settings.chroma_host}:{settings.chroma_port}/api/v1/heartbeat")
            checks["chroma"] = "ok" if resp.status_code == 200 else f"error: {resp.status_code}"
    except Exception as e:
        checks["chroma"] = f"error: {e}"
    
    all_ok = all(v == "ok" for v in checks.values())
    return {
        "status": "ready" if all_ok else "not_ready",
        "checks": checks,
    }
```

### 5. 开发环境 vs 生产环境

**开发环境 docker-compose.yml**（覆盖默认配置）：

```yaml
# docker-compose.override.yml（自动加载，用于开发环境）
version: "3.8"

services:
  api:
    build:
      target: builder  # 使用构建阶段（包含调试工具）
    volumes:
      - .:/app          # 挂载源码，支持热重载
    environment:
      - LOG_LEVEL=DEBUG
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

**生产环境启动命令**：

```bash
# 开发环境（加载 docker-compose.yml + docker-compose.override.yml）
docker compose up --build

# 生产环境（只加载 docker-compose.yml）
docker compose -f docker-compose.yml up -d --build

# 查看服务状态
docker compose ps

# 查看日志
docker compose logs -f api

# 停止所有服务
docker compose down

# 停止并删除数据卷（慎用！）
docker compose down -v
```

### 6. 数据持久化策略

```yaml
# 命名卷（Docker 管理，推荐用于数据库）
volumes:
  chroma-data:
  redis-data:

# 绑定挂载（直接映射宿主机目录，方便开发时查看数据）
services:
  api:
    volumes:
      - ./data:/app/data     # RAG 文档和向量索引
      - ./logs:/app/logs     # 应用日志
```

### 7. 完整项目文件结构

```
agent-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── models.py
│   ├── dependencies.py
│   ├── middleware.py
│   ├── routers/
│   │   └── chat.py
│   └── services/
│       ├── llm_service.py
│       └── rag_service.py
├── data/                   # RAG 文档数据（持久化）
├── logs/                   # 应用日志（持久化）
├── tests/
├── Dockerfile
├── docker-compose.yml
├── docker-compose.override.yml  # 开发环境覆盖
├── .dockerignore
├── .env                    # 环境变量（不提交）
├── .env.example            # 环境变量示例（提交）
├── .gitignore
├── requirements.txt
└── README.md
```

## 动手任务

- [ ] 编写 docker-compose.yml，包含 FastAPI + ChromaDB + Redis 三个服务
- [ ] 编写 .env 和 .env.example，用 pydantic-settings 管理配置
- [ ] 添加 /health 和 /ready 健康检查接口
- [ ] 运行 `docker compose up`，确认三个服务都正常启动
- [ ] 用 curl 测试完整的 API 调用链路（API -> ChromaDB 检索 -> LLM 生成）
- [ ] 编写 docker-compose.override.yml，支持开发模式热重载

## 推荐资源

1. Docker Compose 入门：https://docs.docker.com/compose/gettingstarted/
2. Docker Compose 文件参考：https://docs.docker.com/compose/compose-file/
3. pydantic-settings 文档：https://docs.pydantic.dev/latest/concepts/pydantic_settings/

## 前端类比

- Docker Compose ≈ `npm run dev` 一键启动前端 + mock server + 数据库
- docker-compose.yml ≈ package.json 的 scripts，定义服务依赖关系
- .env 管理 ≈ 前端的 .env.local / .env.production 多环境配置
- 健康检查 ≈ 前端应用的 readiness check（确保依赖 API 都可用）
- volumes 数据持久化 ≈ localStorage，容器重启数据不丢失

## 今日产出

用 docker-compose 一键启动完整的 Agent 应用栈（FastAPI + ChromaDB + Redis），附 README 一键启动指南。

## 复习问题

1. Docker Compose 和单独用 Docker 有什么区别？
2. 为什么需要 Redis？在 Agent 应用中的作用是什么？
3. 如何在不同环境（开发/测试/生产）使用不同的配置？

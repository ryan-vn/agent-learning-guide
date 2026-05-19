---
title: Docker Compose 完整部署
week: 11
day: 2
duration: 2-3小时
---

# Docker Compose 完整部署

> 第 11 周 / Day 2 | 预计 2-3小时

## 学习目标

将整个智能客服系统 Docker Compose 化，实现一键启动完整的应用栈。

## 学习内容

### 1. 编写 Dockerfile（多阶段构建）

为 FastAPI 应用编写生产级 Dockerfile：

```dockerfile
# 第一阶段：安装依赖
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 第二阶段：运行应用
FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /usr/local/lib/python3.11/site-packages /usr/local/lib/python3.11/site-packages
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**多阶段构建的好处**：最终镜像只包含运行时需要的文件，大幅减小镜像体积（通常从 1GB+ 降到 200MB 左右）。

### 2. 编写 docker-compose.yml

编排所有服务：FastAPI 应用 + ChromaDB + Redis

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8000:8000"
    environment:
      - ZHIPU_API_KEY=${ZHIPU_API_KEY}
      - REDIS_URL=redis://redis:6379
      - CHROMA_HOST=chromadb
    depends_on:
      - redis
      - chromadb
    volumes:
      - ./data:/app/data

  chromadb:
    image: chromadb/chroma:latest
    ports:
      - "8001:8000"
    volumes:
      - chroma-data:/chroma/chroma

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  chroma-data:
```

### 3. 环境变量管理

创建 `.env` 文件管理敏感信息（API Key 等），`.env` 文件不提交到 Git：

```
ZHIPU_API_KEY=your_api_key_here
REDIS_URL=redis://redis:6379
CHROMA_HOST=chromadb
LOG_LEVEL=INFO
```

### 4. .dockerignore

类似 .gitignore，排除不需要的文件：

```
__pycache__
*.pyc
.env
.git
node_modules
.venv
*.md
tests/
```

### 5. 部署文档

在 README 中写清楚：
- 环境要求（Docker、Docker Compose）
- 一键启动命令：`docker-compose up -d`
- 访问地址：`http://localhost:8000/docs`（Swagger UI）
- 配置说明（.env 文件）

## 动手任务

- [ ] 编写多阶段构建的 Dockerfile
- [ ] 编写 docker-compose.yml（3 个服务）
- [ ] 创建 .env 和 .dockerignore
- [ ] 本地 `docker-compose up` 一键启动，验证所有服务正常
- [ ] 编写部署文档（一键启动指南）

## 推荐资源

1. 复用第 9 周 Docker 代码
2. [Docker Compose 官方文档](https://docs.docker.com/compose/)
3. [Docker 最佳实践](https://docs.docker.com/develop/dev-best-practices/)

## 前端类比

- **Docker Compose** ≈ `docker-compose up` 就像 `npm run dev`，一条命令启动整个开发环境
- **多阶段构建** ≈ Webpack 的 production mode：去掉开发依赖，减小体积
- **.dockerignore** ≈ .gitignore：排除不需要的文件
- **.env** ≈ 前端的 `.env.local`：管理环境变量，不提交到 Git

## 今日产出

`docker-compose up` 即可启动完整系统 + 部署文档。

## 复习问题

1. 你的 Docker Compose 包含哪些服务？
2. 多阶段构建减少了多少镜像大小？
3. 生产环境部署还需要考虑什么？

---
title: Docker 容器化
week: 8
day: 4
duration: 2-3小时
---

# Docker 容器化

> 第 8 周 / Day 4 | 预计 2-3小时

## 学习目标

- 理解 Docker 核心概念（镜像、容器、Dockerfile）
- 为 FastAPI Agent 应用编写生产级 Dockerfile
- 掌握多阶段构建和镜像优化技巧

## 学习内容

### 1. Docker 核心概念

```
┌──────────────────────────────────────────────────────┐
│                    Docker 镜像 (Image)                 │
│  只读模板，包含运行应用所需的一切：代码 + 运行时 + 依赖    │
│  类比：前端的生产构建产物（build/ 目录）                  │
├──────────────────────────────────────────────────────┤
│                    Docker 容器 (Container)              │
│  镜像的运行实例，是隔离的进程环境                        │
│  类比：浏览器中运行的 Web 应用                          │
├──────────────────────────────────────────────────────┤
│                    Dockerfile                         │
│  构建镜像的「配方」，定义每一步操作                       │
│  类比：Webpack/Vite 配置文件                           │
├──────────────────────────────────────────────────────┤
│                    Docker Registry                     │
│  存储和分发镜像的仓库                                   │
│  类比：npm registry（npmjs.com）                      │
└──────────────────────────────────────────────────────┘
```

### 2. 基础 Dockerfile

先从一个简单版本开始：

```dockerfile
# 基础镜像：Python 3.11 slim 版（体积小）
FROM python:3.11-slim

# 设置工作目录
WORKDIR /app

# 设置环境变量（防止 Python 生成 .pyc 文件，日志实时输出）
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# 安装系统依赖（如编译需要的库）
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# 先复制依赖文件（利用 Docker 缓存层）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 复制应用代码
COPY . .

# 暴露端口
EXPOSE 8000

# 启动命令
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 3. 生产级 Dockerfile（多阶段构建）

多阶段构建可以大幅减小最终镜像体积：

```dockerfile
# ====== 第一阶段：构建阶段 ======
FROM python:3.11-slim AS builder

WORKDIR /app

# 安装编译依赖
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# 安装 Python 依赖到指定目录
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

# ====== 第二阶段：运行阶段 ======
FROM python:3.11-slim AS runtime

WORKDIR /app

# 从构建阶段复制已安装的依赖（不包含编译工具）
COPY --from=builder /install /usr/local

# 设置环境变量
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# 创建非 root 用户（安全最佳实践）
RUN groupadd -r appuser && useradd -r -g appuser appuser

# 复制应用代码
COPY . .

# 赋予目录权限
RUN chown -R appuser:appuser /app

# 切换到非 root 用户
USER appuser

EXPOSE 8000

# 使用 gunicorn + uvicorn worker 生产级启动
CMD ["gunicorn", "app.main:app", \
     "--bind", "0.0.0.0:8000", \
     "--workers", "4", \
     "--worker-class", "uvicorn.workers.UvicornWorker", \
     "--timeout", "120"]
```

### 4. .dockerignore 文件

类似 .gitignore，排除不需要打入镜像的文件：

```
# .dockerignore
__pycache__
*.pyc
*.pyo
.env
.env.local
.git
.gitignore
.vscode
.idea
*.md
tests/
docs/
.pytest_cache/
.mypy_cache/
htmlcov/
dist/
build/
*.egg-info/
```

### 5. requirements.txt 精简

```
# requirements.txt - 只列出核心依赖
fastapi==0.115.0
uvicorn[standard]==0.30.0
gunicorn==22.0.0
langchain==0.3.0
langchain-community==0.3.0
langchain-core==0.3.0
langchain-chroma==0.1.4
chromadb==0.5.0
pydantic==2.9.0
python-dotenv==1.0.1
httpx==0.27.0
slowapi==0.1.9
```

### 6. 构建和运行命令

```bash
# 构建镜像
docker build -t agent-api:latest .

# 查看镜像信息
docker images agent-api

# 运行容器
docker run -d \
  --name agent-api \
  -p 8000:8000 \
  -e ZHIPU_API_KEY="your-api-key" \
  -v $(pwd)/data:/app/data \
  agent-api:latest

# 查看运行日志
docker logs -f agent-api

# 进入容器调试
docker exec -it agent-api /bin/bash

# 停止和删除容器
docker stop agent-api && docker rm agent-api
```

### 7. 镜像体积对比

| 构建方式 | 镜像体积 | 说明 |
|---------|---------|------|
| `python:3.11` 完整版 | ~1GB | 包含所有系统工具 |
| `python:3.11-slim` 单阶段 | ~500MB | 去掉了大部分系统工具 |
| `python:3.11-slim` 多阶段 | ~300MB | 进一步去掉编译工具 |
| `python:3.11-alpine` | ~150MB | 使用 Alpine Linux（兼容性需注意） |

### 8. Dockerfile 最佳实践清单

- [x] 使用 slim 或 alpine 基础镜像
- [x] 多阶段构建减小镜像体积
- [x] 复制 requirements.txt 在 COPY . 之前（利用缓存）
- [x] 使用非 root 用户运行
- [x] 设置 PYTHONDONTWRITEBYTECODE 和 PYTHONUNBUFFERED
- [x] 使用 .dockerignore 排除不必要文件
- [x] 不在镜像中硬编码敏感信息（用环境变量）
- [x] 使用生产级 ASGI 服务器（gunicorn + uvicorn）

## 动手任务

- [ ] 为 Agent API 项目编写生产级 Dockerfile（多阶段构建 + 非 root 用户）
- [ ] 编写 .dockerignore 文件
- [ ] 构建镜像，确认 `docker build` 成功
- [ ] 本地运行容器，用 curl 测试 API 接口
- [ ] 对比单阶段和多阶段构建的镜像体积差异

## 推荐资源

1. Docker 官方入门教程：https://docs.docker.com/get-started/
2. FastAPI Docker 部署文档：https://fastapi.tiangolo.com/deployment/docker/
3. Dockerfile 最佳实践：https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

## 前端类比

- Docker ≈ 给你的应用打包成一个「便携版」，在哪都能跑（类似 Electron 打包）
- 多阶段构建 ≈ Webpack 的 code splitting / tree-shaking，减少最终体积
- .dockerignore ≈ .gitignore，排除不需要的文件
- Docker 镜像层缓存 ≈ 前端构建缓存，依赖不变则跳过重装
- 非 root 用户 ≈ 前端 CSP 安全策略，最小权限原则

## 今日产出

完成 Agent 应用的 Docker 化，本地成功运行，并记录镜像体积优化数据。

## 复习问题

1. Docker 镜像和容器有什么区别？
2. 多阶段构建的好处是什么？
3. .dockerignore 和 .gitignore 有什么类似？

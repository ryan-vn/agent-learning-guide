# AI Agent 全栈开发学习指南

> 资深前端工程师转型 Agent 开发的 11 周系统学习计划

## 学习者画像

- 精通 TypeScript / JavaScript，Python 能看懂
- 无 AI/ML 基础
- 边工作边学习，每天 2-3 小时（周一至周五）
- 目标：转型 AI Agent 全栈开发
- API 方案：智谱 GLM 云端 API

## 技术栈

| 类别 | 工具 |
|------|------|
| 语言 | Python 3.11+ |
| LLM API | 智谱 GLM (ChatGLM-4) |
| Agent 框架 | LangChain / LangGraph / CrewAI |
| 向量数据库 | ChromaDB |
| 后端框架 | FastAPI + Uvicorn |
| 缓存 | Redis |
| 容器化 | Docker + Docker Compose |
| 监控 | LangFuse / LangSmith |
| 评估 | RAGAs |

## 11 周学习路线

| 周次 | 主题 | 核心产出 |
|------|------|----------|
| W1 | LLM 基础概念 & 智谱 API 调用 | AI 命令行聊天机器人 |
| W2 | LangChain 核心入门 | 个人助理 Bot |
| W3 | RAG 基础 - 检索增强生成 | Naive RAG 文档问答系统 |
| W4 | Advanced RAG 进阶优化 | Advanced RAG + 评估报告 |
| W5 | Agent 开发核心 | 研究助手 Agent |
| W6 | Multi-Agent 多智能体系统 | 软件开发协作 Agent |
| W7 | LangGraph 状态机与工作流 | 客服路由 Agent |
| W8 | 后端工程化 - API 开发与部署 | Docker 化的 Agent API 服务 |
| W9 | 监控与可观测性 | 完整监控体系 |
| W10 | 综合项目实战（上）| 企业智能客服 RAG 系统 |
| W11 | 综合项目实战（下）& 面试准备 | 生产级项目 + 简历 |

## 目录结构

```
agent-learning-guide/
├── README.md
├── week-01-llm-basics/
│   ├── day-01.md
│   ├── day-02.md
│   ├── day-03.md
│   ├── day-04.md
│   └── day-05.md
├── week-02-langchain/
├── week-03-rag-basics/
├── week-04-advanced-rag/
├── week-05-agent-core/
├── week-06-multi-agent/
├── week-07-langgraph/
├── week-08-backend/
├── week-09-monitoring/
├── week-10-project-part1/
└── week-11-project-part2/
```

## 学习方法

1. 每天按 Day 文件中的任务顺序学习
2. 每个任务都附带「前端类比」，帮助快速理解
3. 学完后回答「复习问题」，检验理解程度
4. 周末回顾本周内容，写学习笔记
5. 每周完成一个可运行的项目/代码产出

## 推荐学习顺序

先通读每天的「学习内容」了解全貌，再逐个完成「动手任务」，最后回答「复习问题」巩固。

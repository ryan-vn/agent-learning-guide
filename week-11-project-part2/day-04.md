---
title: Agent 面试核心知识点
week: 11
day: 4
duration: 2-3小时
---

# Agent 面试核心知识点

> 第 11 周 / Day 4 | 预计 2-3小时

## 学习目标

梳理 Agent 开发面试高频考点，准备系统设计题和编程实战题。

## 学习内容

### 1. Agent 面试高频考点梳理

**理论基础（必背）：**
- ReAct 框架的完整工作流程（Thought -> Action -> Observation 循环）
- RAG 的完整 Pipeline（文档加载 -> 分块 -> Embedding -> 向量存储 -> 检索 -> 生成）
- Prompt Engineering 核心技巧（System Prompt、Few-shot、CoT、ToT）
- LLM 的限制（幻觉、Token 限制、知识截止日期）

**Agent 核心：**
- Agent 和 Chain 的区别（Agent 有自主决策能力）
- Tool Calling 的原理（模型返回函数名+参数，代码执行后返回结果）
- Agent Memory 的类型（短期记忆 vs 长期记忆）
- Multi-Agent 的协作模式（Sequential、Hierarchical、GroupChat）

**RAG 进阶：**
- Naive RAG vs Advanced RAG 的区别
- 混合检索（BM25 + 向量）为什么更好
- Rerank 的作用和位置
- RAG 评估指标（Faithfulness、Answer Relevancy）

### 2. 系统设计题准备

**高频系统设计题：**

**题目 1：设计一个企业级文档问答系统**
- 答题框架：需求分析 -> 架构设计 -> 核心模块 -> 技术选型 -> 优化策略
- 关键点：文档解析、分块策略、向量数据库选型、混合检索、评估体系

**题目 2：设计一个智能客服系统**
- 关键点：意图识别、路由策略、FAQ vs 知识库 vs 人工转接、多轮对话管理
- 画架构图！把完整的请求链路画出来

**题目 3：如何优化一个 RAG 系统的性能**
- 关键点：缓存策略、批处理、异步处理、向量索引优化、Rerank

### 3. 编程实战题练习

**手写 ReAct 循环（核心必练）：**
```python
# 核心逻辑：Thought -> Action -> Observation -> 循环
while not done:
    thought = llm.generate(f"用户问题：{query}，可用工具：{tools}")
    action = parse_action(thought)  # 解析出要调用的工具和参数
    observation = execute_tool(action)  # 执行工具
    # 将 observation 喂回 LLM 继续推理
```

**手写 RAG Pipeline：**
```python
# 文档 -> 分块 -> Embedding -> 检索 -> 生成
documents = loader.load()
chunks = text_splitter.split(documents)
vectors = embedding.embed(chunks)
store.add(chunks, vectors)
results = store.search(query, k=5)
answer = llm.generate(f"基于以下上下文回答：{results}")
```

### 4. 面试答题技巧

- **先画图**：系统设计题先画架构图，再逐步讲解
- **先总后分**：先说整体思路，再展开细节
- **结合项目**：用你的实际项目经验作为案例
- **承认不知道**：不会就说不会，但可以说说你的思路

## 动手任务

- [ ] 整理至少 20 道面试题的答案
- [ ] 画 2 个系统设计题的架构图
- [ ] 白板手写 ReAct 循环和 RAG Pipeline
- [ ] 模拟一次面试（自问自答录音）

## 推荐资源

1. [AgentGuide 面试题库](https://github.com/adongwanai/AgentGuide)（理论基础篇、Agent 核心篇、RAG 系统篇）
2. [LLM 系统设计面试题](https://www.analyticsvidhya.com/blog/2024/04/rag-interview-questions/)
3. [RAG Interview Questions](https://github.com/langchain-ai/rag-from-scratch)

## 前端类比

- **面试准备** ≈ 前端面试准备：系统设计（前端架构设计）+ 基础知识（HTTP/浏览器/JS）+ 编程（算法/组件实现）
- **系统设计题** ≈ 前端的「设计一个电商首页」：先画架构图，再逐模块讲解
- **白板编程** ≈ 前端的「手写 Promise.all / 虚拟 DOM diff」：核心原理要能手写

## 今日产出

面试题答案清单（至少 20 题）+ 2 个系统设计架构图 + 编程练习代码。

## 复习问题

1. 你能解释 ReAct 框架的完整工作流程吗？
2. RAG 系统的核心组件有哪些？
3. Multi-Agent 的优缺点是什么？

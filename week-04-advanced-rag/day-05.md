---
title: 周总结 & RAG 知识梳理
week: 4
day: 5
duration: 2小时
---

# 周总结 & RAG 知识梳理

> 第 4 周 / Day 5 | 预计 2小时

## 学习目标

今天是第 4 周的总结日。你将系统梳理过去两周学到的所有 RAG 知识，绘制完整的技术栈思维导图，总结优化策略清单，并写一篇学习总结。这为你后续学习 Agent 开发打下坚实的知识底座。

## 学习内容

### 1. 画一张完整的 RAG 技术栈思维导图

RAG 技术栈可以分为以下几个层次：

**第一层：数据准备（Data Ingestion）**
- 文档加载：PDF、TXT、Markdown、HTML、网页
- 文本分块：RecursiveCharacterTextSplitter、MarkdownHeaderTextSplitter
- 分块策略：固定大小、递归分割、语义分割、Parent-Child
- 关键参数：chunk_size、chunk_overlap、separators

**第二层：向量存储（Vector Storage）**
- Embedding 模型：智谱 embedding-3、OpenAI text-embedding-3
- 向量数据库：ChromaDB（本地）、Pinecone（云端）、Milvus（生产级）
- 索引算法：HNSW、IVF（近似最近邻）
- 元数据管理：来源追踪、标签分类

**第三层：检索策略（Retrieval）**
- 基础检索：相似度搜索（Cosine）、MMR 搜索
- 混合检索：BM25 + 向量（EnsembleRetriever）
- 查询改写：HyDE、Multi-Query、Query Rewriting
- 高级策略：Rerank 重排序

**第四层：生成策略（Generation）**
- Prompt 设计：RAG 专用 Prompt（约束回答范围）
- 引用来源：返回检索文档的引用信息
- 上下文管理：控制注入的上下文长度和质量

**第五层：评估体系（Evaluation）**
- 核心指标：Faithfulness、Answer Relevancy、Context Precision/Recall
- 评估工具：RAGAs 框架
- 评估数据集：问答对 + 标准答案 + 上下文

### 2. 总结 RAG 优化策略清单（10+ 种）

| # | 优化策略 | 解决的问题 | 难度 | 效果 |
|---|---------|-----------|------|------|
| 1 | **Query Rewriting** | 多轮对话中的省略/代词问题 | 中 | 高 |
| 2 | **HyDE** | 查询表述不准确 | 低 | 中 |
| 3 | **Multi-Query** | 查询角度单一 | 中 | 高 |
| 4 | **BM25 + 向量混合检索** | 精确匹配 vs 语义匹配 | 中 | 高 |
| 5 | **Rerank 重排序** | 初检结果排序不准 | 中 | 高 |
| 6 | **MMR 检索** | 检索结果重复 | 低 | 中 |
| 7 | **Parent-Child 分块** | 小块缺上下文 | 中 | 中 |
| 8 | **调优 chunk_size** | 分块粒度不佳 | 低 | 中 |
| 9 | **调优 chunk_overlap** | 信息被切断 | 低 | 低 |
| 10 | **Metadata 过滤** | 检索范围太广 | 低 | 中 |
| 11 | **评估驱动优化** | 凭感觉优化 | 高 | 高 |
| 12 | **Prompt 工程** | 回答格式/质量 | 低 | 中 |

**优化建议：** 按照投入产出比排序，优先实施效果高且难度低的策略：
1. 混合检索（BM25 + 向量）
2. Multi-Query
3. Rerank
4. 调优分块参数
5. RAGAs 评估驱动迭代

### 3. 写一篇 RAG 学习总结博客

建议博客结构：

```
# 从零构建 Advanced RAG 系统：4 周学习总结

## 一、什么是 RAG？为什么需要它？
（用简单的话解释 RAG 的概念和解决的问题）

## 二、Naive RAG 的实现
（描述最基础的 RAG 流程：文档->分块->向量化->存储->检索->生成）
（附代码片段和架构图）

## 三、Advanced RAG 优化策略
### 3.1 查询改写（Query Transformation）
### 3.2 混合检索（Hybrid Retrieval）
### 3.3 Rerank 重排序
### 3.4 评估体系

## 四、评估结果
（用 RAGAs 的指标对比优化前后的效果）

## 五、踩坑记录
（记录开发过程中遇到的问题和解决方案）

## 六、下一步计划
（预告 Agent 开发的学习方向）
```

### 4. 对比 Naive RAG vs Advanced RAG 的效果差异

**定性对比：**

| 维度 | Naive RAG | Advanced RAG |
|------|-----------|-------------|
| 检索精度 | 中等 | 高 |
| 回答质量 | 一般 | 好 |
| 幻觉抑制 | 一般 | 强 |
| 处理模糊查询 | 差 | 好 |
| 系统复杂度 | 低 | 高 |
| 响应延迟 | 快 | 较慢（额外检索步骤） |
| API 成本 | 低 | 较高（额外 API 调用） |

**量化对比（示例）：**

```
                Naive RAG    Advanced RAG    提升
Faithfulness    0.72         0.91            +26%
Relevancy       0.78         0.89            +14%
Precision       0.65         0.82            +26%
Recall          0.58         0.76            +31%
```

**核心结论：**
- 检索质量是 RAG 系统的命脉——好的检索 = 好的回答
- 混合检索和 Rerank 是投入产出比最高的优化
- 评估是优化指南针——没有评估就无法量化改进
- 优化有代价——延迟和成本都会增加，需要权衡

## 动手任务

- [ ] 绘制 RAG 技术栈思维导图（推荐用 Excalidraw、XMind 或手绘）
- [ ] 整理 RAG 优化策略清单（10+ 种），标注优先级
- [ ] 写一篇 RAG 学习总结博客（建议 2000+ 字）
- [ ] 整理两周的代码，确保项目结构清晰
- [ ] 回顾 AgentGuide 中的 RAG 面试题，尝试回答

## 推荐资源

1. [AgentGuide RAG 面试题库](https://github.com/adongwanai/AgentGuide) - GitHub 仓库中的 RAG 相关面试题
2. [RAG 技术全面解析](https://github.com/langchain-ai/rag-from-scratch) - LangChain 官方的 RAG 进阶教程

## 前端类比

- **RAG 是 Agent 的知识底座**：这就像前端框架中的状态管理——Redux/Vuex/Zustand 是应用的「数据层」，RAG 是 Agent 的「知识层」。没有知识底座的 Agent 只能「凭记忆回答」（容易幻觉），有了 RAG 的 Agent 可以「查资料回答」（准确可靠）。
- **面试中 RAG 相关问题是高频考点**：就像前端面试必问 Virtual DOM、 diff 算法、状态管理一样，Agent 岗位的面试中 RAG 相关问题是必考内容。你需要能清晰地说出 RAG 的流程、优化策略和评估方法。

## 今日产出

RAG 技术思维导图 + 学习总结博客

## 复习问题

1. 你能说出至少 5 种 RAG 优化策略吗？
2. 如果面试官问你「如何优化 RAG 系统」，你会怎么回答？
3. RAG 的核心瓶颈在哪里？未来发展方向是什么？

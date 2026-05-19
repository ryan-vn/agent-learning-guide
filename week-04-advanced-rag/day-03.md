---
title: RAG 评估体系
week: 4
day: 3
duration: 2小时
---

# RAG 评估体系

> 第 4 周 / Day 3 | 预计 2小时

## 学习目标

今天你将学习如何科学地评估 RAG 系统的质量。没有评估就没有优化方向——你将学习 RAG 的核心评估指标（Faithfulness、Answer Relevancy 等），使用 RAGAs 框架进行自动化评估，并构建评估数据集。

## 学习内容

### 1. 学习 RAG 核心评估指标

RAG 系统的质量可以从多个维度评估，以下是四个核心指标：

**Faithfulness（忠实度/事实一致性）**
- 含义：模型的回答是否忠实于检索到的上下文
- 问题：回答中有没有「编造」检索文档中不存在的信息？
- 评分方式：将回答拆分为多个「声明」，逐条检查是否能在上下文中找到支撑

```
上下文: "React 18 引入了自动批处理功能。"
回答: "React 18 引入了自动批处理和懒加载功能。"  -> 不完全忠实（懒加载不在上下文中）
回答: "React 18 引入了自动批处理功能。"          -> 完全忠实
```

**Answer Relevancy（回答相关性）**
- 含义：回答是否和用户的问题相关
- 问题：回答是否切题？有没有答非所问？

```
问题: "React 和 Vue 的区别是什么？"
回答: "React 和 Vue 都很受欢迎..."                 -> 相关性低（没有回答区别）
回答: "React 使用 JSX，Vue 使用模板语法..."        -> 相关性高（直接回答区别）
```

**Context Precision（上下文精确度）**
- 含义：检索到的文档中有多少是真正有用的
- 问题：Top-K 的检索结果中，有多少是相关的？

```
检索到 5 个文档:
- 文档 1: 关于 React 的介绍       -> 相关 ✓
- 文档 2: 关于 Python 的教程       -> 不相关 ✗
- 文档 3: React Hooks 详解         -> 相关 ✓
- 文档 4: Vue 组件开发             -> 不相关 ✗
- 文档 5: React 性能优化           -> 相关 ✓

精确度 = 3/5 = 60%
```

**Context Recall（上下文召回率）**
- 含义：知识库中所有相关文档中，检索到了多少
- 问题：有没有遗漏重要的相关文档？

```
知识库中关于 "React Hooks" 的文档共 10 个
检索到了 7 个

召回率 = 7/10 = 70%
```

### 2. 学习 RAGAs 框架

**安装 RAGAs：**
```bash
pip install ragas
```

**RAGAs 是一个专门用于评估 RAG 系统的 Python 框架**，它提供了上述所有指标的自动化计算。

**基本使用：**

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall
)
from datasets import Dataset

# 准备评估数据
eval_data = {
    "question": [
        "React 18 有什么新特性？",
        "useEffect 的依赖数组怎么用？"
    ],
    "answer": [
        "React 18 引入了自动批处理、Suspense 改进和新的 Hook。",
        "useEffect 的依赖数组用于控制副作用函数的执行时机。"
    ],
    "contexts": [
        ["React 18 引入了自动批处理功能。Suspense 支持 SSR。新增了 useId、useSyncExternalStore 等 Hook。"],
        ["useEffect 接受两个参数：回调函数和依赖数组。当依赖数组中的值变化时，回调函数会重新执行。"]
    ],
    "ground_truth": [  # 可选，用于计算 context_recall
        "React 18 的新特性包括自动批处理、Suspense SSR、Transitions API、新 Hook 等。",
        "useEffect 的依赖数组包含需要在变化时触发副作用的变量列表。"
    ]
}

dataset = Dataset.from_dict(eval_data)

# 执行评估
result = evaluate(
    dataset,
    metrics=[faithfulness, answer_relevancy, context_precision, context_recall]
)

# 查看结果
print(result)
# faithfulness: 0.85  (85% 忠实)
# answer_relevancy: 0.92  (92% 相关)
# context_precision: 0.78  (78% 检索精确)
# context_recall: 0.70  (70% 检索召回)
```

### 3. 构建评估数据集

一个好的评估数据集需要包含：

```python
# 构建评估数据集
evaluation_dataset = {
    "question": [],       # 用户问题
    "answer": [],         # RAG 系统的回答
    "contexts": [],       # 检索到的上下文
    "ground_truth": []    # 标准答案（可选）
}
```

**构建评估数据集的建议：**
- 覆盖不同类型的问题：事实型、概念型、对比型、超出范围型
- 每种类型至少 3-5 个问题
- 标准答案（ground_truth）可以由人工编写，确保准确性
- 评估数据集应该和训练/调优数据分开

```python
# 示例评估数据集
qa_pairs = [
    {
        "question": "React 的虚拟 DOM 是什么？",
        "ground_truth": "虚拟 DOM 是 React 使用的一种编程概念，它是一个轻量级的 JavaScript 对象，"
                       "是真实 DOM 的副本。React 通过比较虚拟 DOM 的差异来最小化对真实 DOM 的操作。"
    },
    {
        "question": "Vue 3 的 Composition API 有什么优势？",
        "ground_truth": "Composition API 的优势包括：更好的逻辑复用（替代 Mixin）、"
                       "更好的 TypeScript 支持、更灵活的代码组织、更小的打包体积。"
    },
    {
        "question": "Angular 的 RxJS 怎么用？",  # 超出范围的问题
        "ground_truth": "知识库中没有关于 Angular RxJS 的信息。"
    }
]
```

### 4. 用 RAGAs 评估优化前后的系统性能

```python
def evaluate_rag_system(rag_chain, retriever, questions, ground_truths):
    """评估 RAG 系统"""
    eval_data = {
        "question": [],
        "answer": [],
        "contexts": [],
        "ground_truth": ground_truths
    }

    for question in questions:
        # 获取检索上下文
        docs = retriever.invoke(question)
        context = [doc.page_content for doc in docs]

        # 获取回答
        answer = rag_chain.invoke(question)

        eval_data["question"].append(question)
        eval_data["answer"].append(answer)
        eval_data["contexts"].append(context)

    dataset = Dataset.from_dict(eval_data)

    result = evaluate(
        dataset,
        metrics=[faithfulness, answer_relevancy, context_precision]
    )

    return result

# 评估优化前的 Naive RAG
print("=== Naive RAG 评估 ===")
naive_result = evaluate_rag_system(naive_chain, naive_retriever, questions, ground_truths)
print(naive_result)

# 评估优化后的 Advanced RAG
print("\n=== Advanced RAG 评估 ===")
advanced_result = evaluate_rag_system(advanced_chain, ensemble_retriever, questions, ground_truths)
print(advanced_result)
```

## 动手任务

- [ ] 安装 RAGAs 框架
- [ ] 为你的 RAG 系统构建 10+ 条评估数据
- [ ] 用 RAGAs 评估 Naive RAG 的各项指标
- [ ] 评估应用了 Multi-Query 的 RAG 系统
- [ ] 评估应用了混合检索的 RAG 系统
- [ ] 记录优化前后的指标对比

## 推荐资源

1. [RAGAs 官方文档](https://docs.ragas.io/en/latest/) - RAGAs 框架的完整使用指南
2. [RAGAs GitHub 仓库](https://github.com/explodinggradients/ragas) - 源码和示例

## 前端类比

- **Faithfulness ≈ 前端的「数据一致性校验」**：就像你用 React Query 时，会检查数据是否和后端返回的一致。Faithfulness 检查模型的回答是否和检索到的文档内容一致——有没有「擅自添加」文档中没有的信息。
- **RAG 评估类似 A/B 测试**：你做了多种优化（Multi-Query、混合检索、Rerank），需要对比哪种优化效果最好。就像前端优化页面性能——你做了代码拆分、图片压缩、缓存策略等优化，需要用 Lighthouse 评分来量化效果。RAGAs 就是 RAG 的「Lighthouse」。
- **没有评估就没有优化方向**：这和前端性能优化一个道理——如果没有 Lighthouse 评分和性能指标，你不知道优化了之后是变快了还是变慢了。RAG 评估指标让你能客观地衡量优化效果。

## 今日产出

一份 RAG 系统的评估报告（含优化前后的对比数据）

## 复习问题

1. Faithfulness 和 Answer Relevancy 分别衡量什么？
2. 为什么 RAG 评估比传统软件测试更难？
3. 如何构建一个好的 RAG 评估数据集？

---
title: Query Transformation 查询改写
week: 4
day: 1
duration: 2-3小时
---

# Query Transformation 查询改写

> 第 4 周 / Day 1 | 预计 2-3小时

## 学习目标

今天你将学习 Advanced RAG 的第一个优化策略：查询改写（Query Transformation）。用户的原始查询往往不够精确，通过 HyDE、Multi-Query 等技术改写查询，可以显著提升检索质量。

## 学习内容

### 1. 学习 HyDE（Hypothetical Document Embedding）

**核心思想：** 与其直接把用户问题转向量去检索，不如先让 LLM 生成一个「假答案」，然后用这个假答案去检索——因为假答案的文本风格和文档库中的真实文档更接近，所以语义相似度更高。

**直觉理解：**
```
用户问题: "Vue 3 的组合式 API 有什么特点？"
    ↓
直接检索: 用问题向量搜索 -> 可能匹配到不相关的教程
    ↓
HyDE: LLM 先生成假答案 -> "Vue 3 的组合式 API 引入了 setup() 函数、
     ref() 和 reactive() 响应式 API、computed() 计算属性..."
    ↓
用假答案向量检索 -> 匹配到与组合式 API 相关的真实文档（更精确！）
```

**实现 HyDE：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
import os
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/"
)

# HyDE Prompt：让模型生成一个假设性的答案
hyde_prompt = ChatPromptTemplate.from_template(
    "请针对以下问题，写一段可能包含答案的短文（100-200字）。\n"
    "不需要完全准确，只需要风格和内容方向正确。\n\n"
    "问题: {question}"
)

hyde_chain = hyde_prompt | llm | StrOutputParser()

# 使用
question = "React 18 的并发特性是什么？"
hypothetical_answer = hyde_chain.invoke({"question": question})
print(f"假设性答案: {hypothetical_answer}")

# 然后用 hypothetical_answer 去检索（而不是原始 question）
# results = retriever.invoke(hypothetical_answer)
```

**HyDE 的优缺点：**
- 优点：查询向量更接近文档风格，检索更精准
- 缺点：额外的 LLM 调用增加延迟和成本；假答案可能偏离方向

### 2. 学习 Multi-Query：将用户问题改写为多个变体

**核心思想：** 一个问题可能有多种表达方式。Multi-Query 让 LLM 从不同角度改写用户问题，然后分别检索，合并结果。

```
原始问题: "React Hooks 有哪些限制？"
    ↓ LLM 改写
变体 1: "React Hooks 的使用规则和约束是什么？"
变体 2: "React 中 Hooks 不能在哪些场景下使用？"
变体 3: "React Hooks 的常见错误和注意事项"
    ↓ 分别检索
结果集 1 + 结果集 2 + 结果集 3 -> 去重 -> Top-K
```

**实现 Multi-Query：**

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

multi_query_prompt = ChatPromptTemplate.from_template(
    "你是一个查询改写专家。请将以下用户问题改写为 3 个不同角度的查询，"
    "每个查询应该覆盖问题的不同方面。用换行符分隔。\n\n"
    "原始问题: {question}\n\n"
    "请输出 3 个改写后的查询（每行一个）:"
)

query_generation_chain = multi_query_prompt | llm | StrOutputParser()

def multi_query_retrieve(question, retriever, top_k=3):
    """多查询检索"""
    # 1. 生成多个查询变体
    query_variants = query_generation_chain.invoke({"question": question})
    queries = [question] + [q.strip() for q in query_variants.split("\n") if q.strip()]

    print(f"查询变体: {queries}")

    # 2. 对每个变体执行检索
    all_docs = []
    seen_contents = set()

    for query in queries:
        docs = retriever.invoke(query)
        for doc in docs:
            if doc.page_content not in seen_contents:
                all_docs.append(doc)
                seen_contents.add(doc.page_content)

    # 3. 返回去重后的 Top-K 结果
    return all_docs[:top_k]

# 使用
results = multi_query_retrieve("React Hooks 有哪些限制？", retriever)
for doc in results:
    print(doc.page_content[:150])
    print("---")
```

### 3. 学习 Query Rewriting：基于对话历史重写查询

在多轮对话中，用户经常使用代词和省略语（"那它的性能怎么样？""有什么替代方案？"）。Query Rewriting 利用对话历史来补全查询。

```python
rewrite_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个查询重写助手。根据对话历史，将用户的最新问题改写为一个"
     "独立、完整的查询。只输出改写后的查询，不要解释。"),
    ("human", "对话历史:\n{history}\n\n最新问题: {question}\n\n请改写为一个完整的独立查询:")
])

rewrite_chain = rewrite_prompt | llm | StrOutputParser()

# 示例
history = """
用户: React 18 有什么新特性？
助手: React 18 引入了并发特性、自动批处理、Suspense 改进等。
"""
question = "并发特性具体怎么用？"

rewritten = rewrite_chain.invoke({"history": history, "question": question})
# 输出: "React 18 的并发特性具体怎么使用？有哪些 API？"
```

### 4. 在项目中实现 Multi-Query 检索

将 Multi-Query 集成到你的 RAG 系统中，对比优化前后的检索效果：

```python
# 对比：普通检索 vs Multi-Query 检索
question = "前端性能优化的常见方法"

print("=== 普通检索 ===")
normal_results = retriever.invoke(question)
for doc in normal_results:
    print(f"  {doc.page_content[:100]}...")

print("\n=== Multi-Query 检索 ===")
mq_results = multi_query_retrieve(question, retriever)
for doc in mq_results:
    print(f"  {doc.page_content[:100]}...")

# 对比结果，记录 Multi-Query 是否检索到了更多相关内容
```

## 动手任务

- [ ] 实现 HyDE 查询改写并测试效果
- [ ] 实现 Multi-Query 检索并对比普通检索的效果
- [ ] 实现 Query Rewriting（基于历史的查询补全）
- [ ] 将 Multi-Query 集成到上周的 RAG 系统中
- [ ] 用 5 个测试问题对比优化前后的检索质量

## 推荐资源

1. [LlamaIndex Query Transform 文档](https://docs.llamaindex.ai/en/stable/module_guides/querying/query_transforms/) - LlamaIndex 的查询改写策略
2. [LangChain Multi-Query 指南](https://python.langchain.com/docs/how_to/multi_query/) - LangChain 的 Multi-Query 实现

## 前端类比

- **HyDE 类似搜索引擎的「我手滑了」纠正机制**：你搜 "reack"（拼错了），Google 会自动纠正为 "React" 并搜索。HyDE 做了类似的事——用户的查询可能表述不准确，先让 LLM 生成一个「正确的答案文本」，然后用这个更准确的文本去检索。
- **Multi-Query ≈ 从多个角度搜索，类似百度/Google 的相关搜索**：你在 Google 搜索时，页面底部会有「相关搜索」建议。Multi-Query 就是自动生成这些「相关搜索」——从不同角度描述同一个问题，增加检索到相关文档的概率。
- **注意：每种改写策略都是额外 API 调用，需要权衡成本和效果**：就像前端做性能优化——添加缓存会增加内存开销，使用 Web Worker 会增加线程管理复杂度。每种优化都有代价，需要根据实际效果决定是否采用。

## 今日产出

为上周的 RAG 系统添加 Multi-Query 能力，对比检索效果

## 复习问题

1. HyDE 的核心思想是什么？为什么用「假答案」能提升检索？
2. Multi-Query 和 HyDE 分别适用什么场景？
3. 这些改写策略会增加多少 Token 消耗？

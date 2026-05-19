---
title: 混合检索 & Rerank 重排序
week: 4
day: 2
duration: 2-3小时
---

# 混合检索 & Rerank 重排序

> 第 4 周 / Day 2 | 预计 2-3小时

## 学习目标

今天你将学习两个重要的 RAG 优化策略：混合检索（BM25 + 向量）和 Rerank 重排序。混合检索结合了传统关键词搜索和现代语义搜索的优势，而 Rerank 用专门的模型对检索结果进行精排，进一步优化相关性。

## 学习内容

### 1. 学习 BM25 关键词检索

**什么是 BM25？**

BM25 是一种经典的信息检索算法，基于词频（TF）和逆文档频率（IDF）来计算文档与查询的相关性。它是大多数传统搜索引擎（如 Elasticsearch）的核心算法。

**BM25 的特点：**
- 基于精确的词汇匹配（关键词匹配）
- 擅长处理专有名词、代码片段、产品型号等精确查询
- 不理解语义——"汽车"和"车"被视为两个不同的词
- 计算速度快，不需要 GPU

**安装 BM25 依赖：**
```bash
pip install rank_bm25 langchain-community
```

**在 LangChain 中使用 BM25：**

```python
from langchain_community.retrievers import BM25Retriever

# 准备文本内容列表
texts = [
    "React 是 Facebook 开发的 UI 库",
    "React Hooks 包括 useState、useEffect 等",
    "Vue 是一个渐进式 JavaScript 框架",
    "Vue 3 引入了 Composition API",
]

# 创建 BM25 Retriever
bm25_retriever = BM25Retriever.from_texts(texts, k=3)

# 检索
results = bm25_retriever.invoke("React Hooks")
for doc in results:
    print(doc.page_content)
```

### 2. 实现 BM25 + 向量的混合检索

**为什么需要混合检索？**

| 检索方式 | 擅长 | 不擅长 |
|----------|------|--------|
| BM25（关键词） | 精确匹配：产品名、代码、术语 | 同义词、语义理解 |
| 向量（语义） | 同义词匹配、模糊查询 | 精确术语匹配 |

**混合检索 = 两者优势互补！**

```python
from langchain_community.retrievers import BM25Retriever
from langchain_chroma import Chroma
from langchain.retrievers import EnsembleRetriever
from langchain_openai import OpenAIEmbeddings
import os
from dotenv import load_dotenv

load_dotenv()

# 假设已有 chunks（文档块列表）
# chunks = [...]

# 1. 创建 BM25 Retriever（关键词检索）
bm25_retriever = BM25Retriever.from_documents(chunks, k=5)

# 2. 创建向量 Retriever（语义检索）
embeddings = OpenAIEmbeddings(
    model="embedding-3",
    openai_api_key=os.getenv("ZHIPU_API_KEY"),
    openai_api_base="https://open.bigmodel.cn/api/paas/v4/"
)
vectorstore = Chroma.from_documents(chunks, embeddings, persist_directory="./chroma_db")
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# 3. 创建混合检索器
ensemble_retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_retriever],
    weights=[0.4, 0.6]  # BM25 权重 40%，向量权重 60%
)

# 4. 使用混合检索
results = ensemble_retriever.invoke("React 18 并发渲染")
for doc in results:
    print(doc.page_content[:150])
    print("---")
```

**weights 参数说明：**
- `weights=[0.4, 0.6]` 表示 BM25 占 40%，向量占 60%
- 可以根据实际效果调整权重
- 如果文档中有很多专有名词/代码，增加 BM25 权重
- 如果用户查询多为自然语言描述，增加向量权重

### 3. 学习 Rerank 模型

**什么是 Rerank？**

Rerank 是在初步检索之后，用专门的模型对结果进行重新排序。初检（Retrieever）快速但粗糙，Rerank 慢但精确。

**流程：**
```
用户问题 -> 初检（返回 20 个候选）-> Rerank（精排 20 个）-> 取 Top-K 个 -> LLM 生成
```

**类比：** 初检就像 Google 搜索的粗筛（从百亿网页中找到几万个相关页面），Rerank 就像 Google 的精排算法（对这几万个页面按相关性排序，取前 10 个展示）。

**使用 Rerank：**

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 使用 LLM 作为 Reranker（简化方案）
rerank_prompt = ChatPromptTemplate.from_template(
    "请对以下文档按照与查询的相关性排序（1-5分）。\n"
    "只输出文档编号和分数，格式：文档编号:分数，用逗号分隔。\n\n"
    "查询: {query}\n\n"
    "文档:\n{docs}"
)

llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/"
)

rerank_chain = rerank_prompt | llm | StrOutputParser()

def rerank_docs(query, docs):
    """用 LLM 对文档重新排序"""
    doc_texts = "\n".join(
        f"[文档{i+1}] {doc.page_content[:200]}"
        for i, doc in enumerate(docs)
    )

    result = rerank_chain.invoke({"query": query, "docs": doc_texts})
    print(f"Rerank 结果: {result}")

    # 解析结果并重新排序（简化处理）
    # 实际项目中可以用专门的 Rerank API
    return docs
```

**使用智谱 Rerank API（如果可用）或 Cohere Rerank：**

```python
# 使用 Jina Reranker（免费额度）
# pip install langchain-cohere
from langchain_cohere import CohereRerank

# 或使用 FlagEmbedding 的本地 Rerank 模型
# pip install FlagEmbedding
```

### 4. 对比三种检索方式

```python
# 准备测试查询
queries = [
    "React useEffect cleanup",          # 精确术语 -> BM25 应该更好
    "如何管理组件状态和副作用",          # 自然语言 -> 向量应该更好
    "useState vs useReducer 什么时候用" # 混合查询 -> 混合检索最好
]

for query in queries:
    print(f"\n{'='*60}")
    print(f"查询: {query}")
    print(f"{'='*60}")

    # 纯向量检索
    vector_results = vector_retriever.invoke(query)
    print(f"向量检索 Top-1: {vector_results[0].page_content[:100]}")

    # 纯 BM25 检索
    bm25_results = bm25_retriever.invoke(query)
    print(f"BM25 检索 Top-1: {bm25_results[0].page_content[:100]}")

    # 混合检索
    ensemble_results = ensemble_retriever.invoke(query)
    print(f"混合检索 Top-1: {ensemble_results[0].page_content[:100]}")
```

## 动手任务

- [ ] 安装 BM25 相关依赖，实现关键词检索
- [ ] 实现 BM25 + 向量的混合检索
- [ ] 实现 Rerank 重排序（至少用 LLM 方案）
- [ ] 用 5 个测试查询对比三种检索方式的效果
- [ ] 记录效果对比数据（哪种方式最适合什么类型的查询）

## 推荐资源

1. [LangChain BM25 集成文档](https://python.langchain.com/docs/integrations/retrievers/bm25/) - BM25 在 LangChain 中的使用方法
2. [LangChain Ensemble Retriever 文档](https://python.langchain.com/docs/integrations/retrievers/ensemble/) - 混合检索的实现

## 前端类比

- **BM25 ≈ 传统数据库的 LIKE 查询**：擅长精确匹配。就像 SQL 中的 `WHERE title LIKE '%React%'`——只有完全包含 "React" 的文档才会被匹配。但 "响应式框架" 不会匹配到 "React"。
- **向量检索 ≈ 语义搜索**：擅长模糊/同义匹配。就像 Algolia 或 Typesense 的语义搜索——搜索 "car" 也能匹配到 "automobile"。它理解语义，不要求精确的关键词匹配。
- **混合检索 ≈ 前端的「精确搜索 + 模糊搜索」**：很多搜索组件会同时支持精确搜索和模糊搜索，用户可以选择。混合检索自动做了这件事——同时执行两种搜索，合并结果。就像淘宝搜索：既匹配商品标题中的关键词（BM25），也理解你的搜索意图（向量），给出最全面的结果。

## 今日产出

实现混合检索 + Rerank 管道，记录效果对比数据

## 复习问题

1. BM25 检索和向量检索各自的优缺点是什么？
2. 为什么混合检索通常比单一检索更好？
3. Rerank 模型的作用是什么？放在检索的哪个环节？

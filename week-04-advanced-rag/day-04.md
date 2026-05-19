---
title: Advanced RAG 综合实践
week: 4
day: 4
duration: 2-3小时
---

# Advanced RAG 综合实践

> 第 4 周 / Day 4 | 预计 2-3小时

## 学习目标

今天你将把本周学习的所有优化策略串联成完整的 Advanced RAG Pipeline，包括 Query 改写、混合检索、Rerank 和 Parent-Child 分块。你还将调优各环节的参数，并用 RAGAs 评估最终效果。

## 学习内容

### 1. 将所有优化策略串联成完整 Pipeline

**完整的 Advanced RAG Pipeline 架构：**

```
用户问题
  -> Query Rewriting（查询改写，补全上下文）
    -> Multi-Query（生成多个查询变体）
      -> 混合检索（BM25 + 向量，获取 20 个候选）
        -> Rerank（精排，取 Top-5）
          -> Prompt（注入上下文 + 问题）
            -> LLM 生成回答（附带引用来源）
```

**完整实现：**

```python
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough, RunnableLambda
from langchain_community.retrievers import BM25Retriever
from langchain.retrievers import EnsembleRetriever
from langchain_chroma import Chroma

load_dotenv()

ZHIPU_API_KEY = os.getenv("ZHIPU_API_KEY")
BASE_URL = "https://open.bigmodel.cn/api/paas/v4/"

# ====== 配置 ======
llm = ChatOpenAI(model="glm-4-flash", api_key=ZHIPU_API_KEY, base_url=BASE_URL, temperature=0.3)
embeddings = OpenAIEmbeddings(model="embedding-3", openai_api_key=ZHIPU_API_KEY,
                               openai_api_base=BASE_URL)

# ====== 加载向量数据库和 BM25 ======
vectorstore = Chroma(persist_directory="./chroma_db", embedding_function=embeddings)
vector_retriever = vectorstore.as_retriever(search_kwargs={"k": 5})

# BM25 需要 chunks 的纯文本列表
# chunks = load_and_split(...)  # 从之前保存的文档加载
# bm25_retriever = BM25Retriever.from_documents(chunks, k=5)

# ====== 混合检索器 ======
ensemble_retriever = EnsembleRetriever(
    retrievers=[vector_retriever],  # 加上 bm25_retriever
    weights=[1.0]
)

# ====== Query 改写 ======
rewrite_prompt = ChatPromptTemplate.from_template(
    "请将以下问题改写为 3 个不同角度的查询，用换行分隔：\n\n问题: {question}"
)
rewrite_chain = rewrite_prompt | llm | StrOutputParser()

def multi_query_search(question):
    """多查询 + 混合检索"""
    # 生成查询变体
    variants = rewrite_chain.invoke({"question": question})
    queries = [question] + [q.strip() for q in variants.split("\n") if q.strip()]

    # 合并所有查询的检索结果
    all_docs = []
    seen = set()
    for query in queries:
        docs = ensemble_retriever.invoke(query)
        for doc in docs:
            if doc.page_content not in seen:
                all_docs.append(doc)
                seen.add(doc.page_content)

    return all_docs[:10]  # 取 Top-10 候选

# ====== Rerank（LLM 方案） ======
rerank_prompt = ChatPromptTemplate.from_template(
    "请对以下文档按与查询的相关性从高到低排序（1-5分）。\n"
    "只输出分数，每行一个：\n\n查询: {query}\n\n"
    "{docs}"
)

def simple_rerank(query, docs, top_k=3):
    """简化的 Rerank"""
    doc_texts = "\n".join(f"[{i+1}] {doc.page_content[:300]}" for i, doc in enumerate(docs))
    result = rerank_prompt.invoke({"query": query, "docs": doc_texts})

    # 简化处理：按原始顺序取 top_k
    # 实际项目中应解析 LLM 输出的分数并排序
    return docs[:top_k]

# ====== RAG Prompt ======
rag_prompt = ChatPromptTemplate.from_messages([
    ("system", """你是一个文档问答助手。根据以下文档回答问题。

规则：
1. 只基于文档内容回答
2. 如果信息不足，说明缺少哪些信息
3. 引用具体的文档来源

文档内容:
{context}"""),
    ("human", "{question}")
])

# ====== 完整 Pipeline ======
def advanced_rag(question):
    """完整的 Advanced RAG Pipeline"""
    # Step 1: Multi-Query 检索
    candidates = multi_query_search(question)

    # Step 2: Rerank
    top_docs = simple_rerank(question, candidates, top_k=3)

    # Step 3: 格式化上下文
    context = "\n\n---\n\n".join(
        f"[来源 {i+1}] {doc.page_content}" for i, doc in enumerate(top_docs)
    )

    # Step 4: LLM 生成回答
    response = llm.invoke(rag_prompt.format(context=context, question=question))

    return {
        "answer": response.content,
        "sources": [{"content": doc.page_content[:200], "metadata": doc.metadata} for doc in top_docs]
    }

# ====== 使用 ======
result = advanced_rag("React 18 的并发渲染是什么？")
print(f"回答: {result['answer']}")
print(f"\n引用来源:")
for i, source in enumerate(result["sources"]):
    print(f"  来源 {i+1}: {source['content'][:100]}...")
```

### 2. 调优各环节参数

需要调优的关键参数：

| 参数 | 建议范围 | 说明 |
|------|---------|------|
| chunk_size | 300-1000 | 文本块大小 |
| chunk_overlap | 50-200 | 重叠大小 |
| BM25 weight | 0.2-0.5 | BM25 在混合检索中的权重 |
| Vector weight | 0.5-0.8 | 向量在混合检索中的权重 |
| Multi-Query 数量 | 2-5 | 查询变体数量 |
| Rerank top_k | 3-5 | Rerank 后保留的文档数 |
| Temperature | 0.1-0.5 | 生成时的温度 |

**调参建议：**
- 每次只改一个参数，观察效果变化
- 用 RAGAs 评估指标量化效果
- 记录每次调参的结果，找到最佳组合

### 3. 实现 Parent-Child 分块策略

**Parent-Child 分块是什么？**

将文档分成大块（Parent，如 1000 字符）和小块（Child，如 200 字符）。检索时用小块匹配（更精确），返回时用大块（更完整的上下文）。

```
原始文档: "React 是一个用于构建用户界面的 JavaScript 库。它由 Facebook 开发..."
    ↓
Parent 块 (1000字符): 包含完整段落
    ├── Child 块 1 (200字符): "React 是一个用于构建用户界面..."
    ├── Child 块 2 (200字符): "...它由 Facebook 开发。React 的核心概念..."
    └── Child 块 3 (200字符): "...虚拟 DOM 是 React 的核心创新..."

检索时: 搜索 Child 块（精确匹配）-> 找到 Child 块 2
返回时: 返回 Parent 块（包含完整上下文）
```

**实现 Parent-Child 分块：**

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

def create_parent_child_chunks(docs, parent_size=1000, child_size=200):
    """创建 Parent-Child 分块"""
    parent_splitter = RecursiveCharacterTextSplitter(
        chunk_size=parent_size,
        chunk_overlap=100
    )
    child_splitter = RecursiveCharacterTextSplitter(
        chunk_size=child_size,
        chunk_overlap=50
    )

    parent_chunks = parent_splitter.split_documents(docs)
    parent_child_map = {}  # child_id -> parent_chunk

    all_child_chunks = []
    for parent in parent_chunks:
        children = child_splitter.split_documents([parent])
        for child in children:
            child.metadata["parent_id"] = parent.metadata.get("chunk_id", str(id(parent)))
            child.metadata["parent_content"] = parent.page_content
            all_child_chunks.append(child)

    return all_child_chunks, parent_chunks
```

### 4. 用 RAGAs 评估最终效果

使用第 3 天学到的 RAGAs 框架，对比 Naive RAG 和 Advanced RAG 的评估指标。

## 动手任务

- [ ] 将 Query 改写、混合检索、Rerank 串联成完整 Pipeline
- [ ] 调优 chunk_size、top_k、权重等参数
- [ ] 实现 Parent-Child 分块策略（可选，作为加分项）
- [ ] 用 RAGAs 评估最终效果，记录优化前后的指标对比
- [ ] 写一份调参记录，说明每个参数的影响

## 推荐资源

1. 本周所有笔记和代码 - 回顾 Day 1-3 的优化策略
2. [RAGAs 评估框架](https://docs.ragas.io/en/latest/) - 用于量化评估优化效果

## 前端类比

- **RAG 优化很像前端性能优化**：先 Profile（评估）再优化，不要凭感觉。就像前端优化流程：先用 Lighthouse 跑分 -> 找到瓶颈 -> 逐一优化 -> 再跑分对比。RAG 优化也是：先用 RAGAs 评估 -> 找到薄弱环节 -> 应用优化策略 -> 再评估对比。
- **Parent-Child ≈ 搜索结果的「标题 + 摘要 + 详情」分层展示**：Google 搜索结果有标题（粗体）、摘要（一行描述）、详情（点击后的完整页面）。Parent-Child 分块也是这个思路——小块（摘要）用于精确匹配，大块（详情）用于提供完整上下文。

## 今日产出

一个完整的 Advanced RAG 系统，附评估报告

## 复习问题

1. 你的 RAG Pipeline 的最终架构是怎样的？
2. 哪些优化策略效果最显著？
3. Parent-Child 分块策略解决了什么问题？

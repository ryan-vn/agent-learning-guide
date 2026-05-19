---
title: RAG 检索与生成链路
week: 3
day: 4
duration: 2小时
---

# RAG 检索与生成链路

> 第 3 周 / Day 4 | 预计 2小时

## 学习目标

今天你将把前面的知识串联起来——将向量检索（Retriever）和文本生成（LLM）组合成完整的 RAG Chain。你将学习 Retriever 抽象层、RAG Chain 的组装方式，以及如何返回引用来源。

## 学习内容

### 1. 学习 Retriever 抽象层

在 LangChain 中，`Retriever` 是检索功能的统一抽象。它隐藏了底层向量数据库的差异，提供统一的检索接口。

**从 VectorStore 创建 Retriever：**

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
import os
from dotenv import load_dotenv

load_dotenv()

embeddings = OpenAIEmbeddings(
    model="embedding-3",
    openai_api_key=os.getenv("ZHIPU_API_KEY"),
    openai_api_base="https://open.bigmodel.cn/api/paas/v4/"
)

# 假设已有 vectorstore
vectorstore = Chroma(
    persist_directory="./chroma_db",
    embedding_function=embeddings
)

# 创建 Retriever
retriever = vectorstore.as_retriever(
    search_type="similarity",     # 相似度搜索
    search_kwargs={"k": 3}        # 返回最相似的 3 个文档块
)

# 使用 Retriever 检索
results = retriever.invoke("如何使用 React Hooks？")

for doc in results:
    print(doc.page_content[:150])
    print(f"元数据: {doc.metadata}")
    print("---")
```

**search_type 的选项：**
- `similarity`（默认）：普通相似度搜索，返回 Top-K
- `mmr`：最大边际相关性，兼顾相关性和多样性
- `similarity_score_threshold`：只返回相似度超过阈值的文档

**MMR 搜索（推荐用于多样性）：**

```python
retriever = vectorstore.as_retriever(
    search_type="mmr",
    search_kwargs={"k": 3, "fetch_k": 10, "lambda_mult": 0.7}
)
# fetch_k=10: 先粗筛 10 个，再从中精选 3 个
# lambda_mult=0.7: 相关性权重（1=纯相关，0=纯多样）
```

### 2. 学习 create_retrieval_chain 组装 RAG Chain

LangChain 提供了高级 API 来快速组装 RAG Chain：

```python
from langchain.chains import create_retrieval_chain
from langchain.chains.combine_documents import create_stuff_documents_chain
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate

# 1. 创建 LLM
llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/"
)

# 2. 定义 RAG Prompt
system_prompt = """
你是一个知识库问答助手。请根据以下检索到的上下文来回答用户问题。
如果上下文中没有相关信息，请诚实地说"根据知识库中的信息，我无法回答这个问题"，
不要编造答案。

检索到的上下文：
{context}
"""

prompt = ChatPromptTemplate.from_messages([
    ("system", system_prompt),
    ("human", "{input}")
])

# 3. 创建「文档 -> 回答」Chain
question_answer_chain = create_stuff_documents_chain(llm, prompt)

# 4. 创建完整的 RAG Chain
rag_chain = create_retrieval_chain(retriever, question_answer_chain)

# 5. 使用
result = rag_chain.invoke({"input": "React useEffect 的作用是什么？"})
print(result["answer"])               # 模型的回答
print(result["context"])              # 检索到的文档块
```

### 3. 理解检索结果如何注入到 Prompt 中

**`create_stuff_documents_chain` 的工作原理：**

它会自动将检索到的 Document 列表格式化为文本，然后注入到 Prompt 的 `{context}` 变量中：

```
检索到的上下文：
Document 1 的内容...
---
Document 2 的内容...
---
Document 3 的内容...
```

你也可以手动控制格式：

```python
def format_docs(docs):
    return "\n\n---\n\n".join(doc.page_content for doc in docs)

# 使用 LCEL 手动组装
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

rag_chain = {
    "context": retriever | format_docs,       # 检索 + 格式化
    "input": RunnablePassthrough()             # 用户问题直接传递
} | prompt | llm | StrOutputParser()

result = rag_chain.invoke("Vue 3 Composition API 有什么优势？")
print(result)
```

### 4. 学习 source_documents 的引用追踪

返回引用来源对于 RAG 系统非常重要——让用户知道回答基于哪些文档，增加可信度。

```python
# 使用 create_retrieval_chain 的返回值包含 context
result = rag_chain.invoke({"input": "React 和 Vue 的区别？"})

print("回答:", result["answer"])
print("\n引用来源:")

for doc in result["context"]:
    source = doc.metadata.get("source", "未知来源")
    page = doc.metadata.get("page", "未知页码")
    print(f"  - 来源: {source}, 页码: {page}")
    print(f"    内容片段: {doc.page_content[:100]}...")
    print()
```

**使用 LCEL 手动组装时返回来源：**

```python
from langchain_core.runnables import RunnableParallel

# 同时返回回答和来源文档
rag_chain_with_sources = RunnableParallel(
    answer={
        "context": retriever | format_docs,
        "input": RunnablePassthrough()
    } | prompt | llm | StrOutputParser(),
    sources=retriever
)

result = rag_chain_with_sources.invoke("什么是虚拟 DOM？")
print("回答:", result["answer"])
print("来源数:", len(result["sources"]))
```

## 动手任务

- [ ] 用已有的 ChromaDB 创建 Retriever
- [ ] 用 create_retrieval_chain 组装 RAG Chain
- [ ] 测试 5 个不同的问题，观察检索和生成质量
- [ ] 对比 similarity 和 mmr 两种检索模式的效果
- [ ] 实现引用来源的追踪和展示

## 推荐资源

1. [LangChain RAG 教程](https://python.langchain.com/docs/tutorials/rag/) - 官方的 RAG 构建教程，从零到一
2. [LangChain RAG 指南](https://python.langchain.com/docs/how_to/rag/) - RAG 最佳实践

## 前端类比

- **RAG Chain ≈ 前端的数据管道**：`fetch data -> transform -> render`。用户提问（触发请求）-> Retriever 检索文档（fetch data）-> 格式化为 Prompt（transform）-> LLM 生成回答（render）。这和 React 中 `useEffect(() => { fetch().then(transform).then(setState) })` 的模式完全一致。
- **k 参数类似搜索结果每页条数**：`k=3` 表示返回最相似的 3 个文档块。太大会引入噪声（不相关的内容），太小可能遗漏关键信息。就像 Google 搜索每页 10 条结果，你可能只看前 3 条——RAG 也需要找到最佳 k 值。
- **返回引用来源很重要**：类似学术论文中的引用标注、维基百科的「来源」链接。没有引用的回答很难让人信任——你不知道模型是基于文档回答还是自己编造的。在前端展示时，可以在回答下方列出来源文档的链接。

## 今日产出

用 LCEL 组装一个完整的检索 -> 生成 Chain

## 复习问题

1. RAG Chain 的完整数据流是怎样的？
2. Retriever 的 k 参数是什么意思？
3. 如何在生成时同时返回参考来源？

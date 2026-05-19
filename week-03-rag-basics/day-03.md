---
title: Embedding & 向量数据库
week: 3
day: 3
duration: 2-3小时
---

# Embedding & 向量数据库

> 第 3 周 / Day 3 | 预计 2-3小时

## 学习目标

今天你将学习 RAG 的核心技术：Embedding（文本转向量）和向量数据库（ChromaDB）。你将亲手将文本转换为向量、存储到向量数据库、并执行相似度搜索——这是 RAG 系统的「搜索引擎」部分。

## 学习内容

### 1. 使用智谱 Embedding API 将文本转为向量

**Embedding 模型和 Chat 模型的区别：**
- Chat 模型：输入文本 -> 输出文本（能对话）
- Embedding 模型：输入文本 -> 输出向量（只编码，不能对话）

Embedding 模型是「专用工具」，就像前端的 CSS 预处理器——只做一件事，但做得很好。

**使用 LangChain 的 Embedding 接口：**

```python
from langchain_openai import OpenAIEmbeddings
import os
from dotenv import load_dotenv

load_dotenv()

# 使用智谱 Embedding API（兼容 OpenAI 格式）
embeddings = OpenAIEmbeddings(
    model="embedding-3",
    openai_api_key=os.getenv("ZHIPU_API_KEY"),
    openai_api_base="https://open.bigmodel.cn/api/paas/v4/"
)

# 将文本转为向量
texts = [
    "React 是一个用于构建用户界面的 JavaScript 库",
    "Vue 是一个渐进式 JavaScript 框架",
    "红烧肉是一道经典的中国菜"
]

vectors = embeddings.embed_documents(texts)

print(f"向量维度: {len(vectors[0])}")   # 输出维度（如 2048）
print(f"向量数量: {len(vectors)}")      # 3
print(f"第一个向量前5个值: {vectors[0][:5]}")

# 将单条查询转为向量
query_vector = embeddings.embed_query("什么是前端框架？")
print(f"查询向量维度: {len(query_vector)}")
```

**embed_documents vs embed_query：**
- `embed_documents(texts)`：批量将多条文本转为向量（用于文档入库）
- `embed_query(text)`：将单条查询文本转为向量（用于搜索）

### 2. 学习 ChromaDB 本地向量数据库

**安装 ChromaDB：**
```bash
pip install chromadb langchain-chroma
```

**ChromaDB 核心概念：**
- `Client`：数据库连接（类似数据库的连接实例）
- `Collection`：文档集合（类似数据库的表）
- 每条记录包含：文本内容（document）、向量（embedding）、元数据（metadata）、唯一 ID（id）

**基本使用：**

```python
import chromadb
from chromadb.config import Settings

# 创建本地持久化客户端
client = chromadb.PersistentClient(path="./chroma_db")

# 创建或获取 Collection
collection = client.get_or_create_collection(name="my_documents")

# 添加文档（同时需要提供 embedding 向量）
collection.add(
    documents=["React 是一个 JS 库", "Vue 是一个 JS 框架", "Python 是一种编程语言"],
    embeddings=[[0.1, 0.2, ...], [0.15, 0.18, ...], [0.9, 0.1, ...]],  # 需要预计算
    metadatas=[{"source": "web"}, {"source": "web"}, {"source": "book"}],
    ids=["doc1", "doc2", "doc3"]
)

# 查询相似文档
results = collection.query(
    query_embeddings=[[0.12, 0.19, ...]],  # 查询向量
    n_results=2  # 返回最相似的 2 条
)

print(results["documents"])    # 匹配的文档内容
print(results["distances"])    # 距离分数（越小越相似）
print(results["metadatas"])    # 元数据
```

### 3. 用 LangChain + ChromaDB 实现向量检索

LangChain 提供了 Chroma 的集成，自动处理 embedding 计算：

```python
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings
from langchain_community.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
import os
from dotenv import load_dotenv

load_dotenv()

# 1. 准备 Embedding 模型
embeddings = OpenAIEmbeddings(
    model="embedding-3",
    openai_api_key=os.getenv("ZHIPU_API_KEY"),
    openai_api_base="https://open.bigmodel.cn/api/paas/v4/"
)

# 2. 加载和分块文档
loader = TextLoader("./my-knowledge-base.md", encoding="utf-8")
docs = loader.load()

splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=100)
chunks = splitter.split_documents(docs)

# 3. 创建向量数据库
vectorstore = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings,
    persist_directory="./chroma_db"  # 持久化存储
)

print(f"已存储 {len(chunks)} 个文档块")

# 4. 执行相似度搜索
query = "如何使用 React Hooks？"
results = vectorstore.similarity_search(query, k=3)

print(f"\n查询: {query}")
print(f"找到 {len(results)} 个相关文档块:\n")

for i, doc in enumerate(results):
    print(f"--- 结果 {i+1} ---")
    print(doc.page_content[:200])
    print(f"来源: {doc.metadata}")
    print()
```

**带分数的相似度搜索：**

```python
results_with_scores = vectorstore.similarity_search_with_score(query, k=3)

for doc, score in results_with_scores:
    print(f"相似度分数: {score:.4f}")
    print(f"内容: {doc.page_content[:100]}...")
    print()
```

注意：ChromaDB 默认使用 L2 距离（欧氏距离），分数越小表示越相似。

### 4. 理解向量存储和检索的原理

**为什么需要专门的向量数据库？**

你可能会想：为什么不直接用 PostgreSQL 或 MongoDB 存向量？

- **维度高**：Embedding 向量通常有 1024-2048 维，传统数据库不支持高效的向量索引
- **查询方式不同**：传统数据库用精确匹配或全文搜索，向量数据库用近似最近邻（ANN）搜索
- **性能差距巨大**：暴力遍历 100 万个 1024 维向量需要数秒，向量数据库用 HNSW 等算法可以在毫秒级完成

**近似最近邻算法（ANN）简介：**

向量数据库使用 ANN 算法（如 HNSW、IVF）来加速检索。它不保证找到绝对最近的向量，但能在毫秒级找到「足够近」的向量。这就像 Google 搜索不保证返回最完美的结果，但能在瞬间返回「足够好」的结果。

## 动手任务

- [ ] 配置智谱 Embedding API 并测试文本向量化
- [ ] 安装 ChromaDB，创建本地向量数据库
- [ ] 加载一份文档，分块后存入 ChromaDB
- [ ] 执行 5 次不同的相似度搜索，观察检索质量
- [ ] 打印向量维度和搜索分数，加深理解

## 推荐资源

1. [智谱 Embedding API 文档](https://open.bigmodel.cn/dev/api#text-embedding) - 智谱官方 Embedding 接口说明
2. [ChromaDB 官方文档](https://www.trychroma.com/) - ChromaDB 的完整使用指南
3. [LangChain Chroma 集成文档](https://python.langchain.com/docs/integrations/vectorstores/chroma/) - LangChain 中的 Chroma 使用方法

## 前端类比

- **Embedding 模型只「编码」，不会「对话」**：它就像前端的 Base64 编码器或 hash 函数——输入一段数据，输出一个固定格式的编码。你不能和编码器「对话」，但它能帮你把文本转换成可以比较的数字形式。
- **ChromaDB ≈ 文档版的 Redis/MongoDB**：ChromaDB 就是一个专为向量检索优化的数据库。就像 MongoDB 擅长存储和查询 JSON 文档，ChromaDB 擅长存储和检索向量数据。Collection ≈ MongoDB 的 Collection，document ≈ MongoDB 的 document，embedding ≈ 额外的向量索引。
- **向量数据库用近似最近邻算法（如 HNSW），比暴力遍历快几千倍**：就像 Google 搜索不会遍历互联网上的每一个网页来回答你的查询——它用倒排索引来加速。向量数据库用 HNSW（分层可导航小世界图）来建立向量索引，实现毫秒级检索。

## 今日产出

用智谱 Embedding + ChromaDB 构建一个向量检索 Demo

## 复习问题

1. Embedding 模型和 Chat 模型有什么区别？
2. ChromaDB 的 Collection 类似数据库的什么概念？
3. 为什么需要专门的向量数据库？用普通数据库不行吗？

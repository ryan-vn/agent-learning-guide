---
title: 数据准备 & RAG 管道搭建
week: 10
day: 2
duration: 2-3小时
---

# 数据准备 & RAG 管道搭建

> 第 10 周 / Day 2 | 预计 2-3小时

## 学习目标

为智能客服系统准备 FAQ 数据，实现完整的 RAG Pipeline（文档加载 -> 分块 -> Embedding -> 向量存储 -> 检索），搭建 ChromaDB 向量存储，测试检索质量并调优参数。

## 学习内容

### 1. 准备客服 FAQ 数据

高质量的数据是 RAG 系统的基础。准备以下类型的文档：

```
data/faq/
├── product_manual.md      # 产品使用手册
├── pricing.md             # 价格与套餐说明
├── return_policy.md       # 退换货政策
├── shipping_faq.md        # 物流常见问题
└── account_guide.md       # 账号与安全指南
```

示例文档内容（`product_manual.md`）：

```markdown
# 产品使用手册

## 如何注册账号？
1. 访问官网点击「免费注册」
2. 输入手机号，获取验证码
3. 设置密码，完成注册

## 如何重置密码？
1. 在登录页面点击「忘记密码」
2. 输入注册手机号
3. 通过短信验证后设置新密码
密码要求：8位以上，包含字母和数字

## 会员等级有哪些？
- 普通会员：注册即享
- 银卡会员：消费满 1000 元自动升级
- 金卡会员：消费满 5000 元自动升级，享 95 折
- 钻石会员：消费满 20000 元，享 9 折 + 专属客服
```

### 2. 文档加载与分块 Pipeline

使用 LangChain 的 Document Loaders 和 Text Splitters 构建数据处理管道。

```python
# app/services/rag.py
from langchain_community.document_loaders import DirectoryLoader, TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_community.embeddings import ZhipuAIEmbeddings
from langchain_community.vectorstores import Chroma

class RAGService:
    def __init__(self, config):
        self.embeddings = ZhipuAIEmbeddings(
            api_key=config.ZHIPU_API_KEY,
            model="embedding-3",
        )
        self.vectorstore = None

    def load_documents(self, data_dir: str = "data/faq"):
        """加载 FAQ 文档"""
        loader = DirectoryLoader(
            data_dir,
            glob="**/*.md",
            loader_cls=TextLoader,
            loader_kwargs={"encoding": "utf-8"},
        )
        documents = loader.load()
        print(f"加载了 {len(documents)} 个文档")
        return documents

    def split_documents(self, documents, chunk_size=500, chunk_overlap=50):
        """文本分块"""
        splitter = RecursiveCharacterTextSplitter(
            chunk_size=chunk_size,
            chunk_overlap=chunk_overlap,
            separators=["\n\n", "\n", "。", "，", " ", ""],
            length_function=len,
        )
        chunks = splitter.split_documents(documents)
        print(f"分块后得到 {len(chunks)} 个文本块")
        return chunks

    def build_vectorstore(self, chunks, persist_dir="./chroma_db"):
        """构建向量存储"""
        self.vectorstore = Chroma.from_documents(
            documents=chunks,
            embedding=self.embeddings,
            persist_directory=persist_dir,
            collection_name="customer_service",
        )
        print(f"向量存储构建完成，共 {len(chunks)} 条记录")
        return self.vectorstore

    def build_pipeline(self, data_dir: str = "data/faq"):
        """一键构建完整 Pipeline"""
        docs = self.load_documents(data_dir)
        chunks = self.split_documents(docs)
        vs = self.build_vectorstore(chunks)
        return vs
```

### 3. 检索功能实现

```python
    def search(self, query: str, top_k: int = 3) -> list[dict]:
        """语义检索"""
        if self.vectorstore is None:
            self.vectorstore = Chroma(
                persist_directory="./chroma_db",
                embedding_function=self.embeddings,
                collection_name="customer_service",
            )

        results = self.vectorstore.similarity_search_with_score(
            query, k=top_k
        )

        return [
            {
                "content": doc.page_content,
                "source": doc.metadata.get("source", "unknown"),
                "score": score,
            }
            for doc, score in results
        ]

    def search_with_metadata_filter(self, query: str, source: str):
        """带元数据过滤的检索"""
        results = self.vectorstore.similarity_search(
            query,
            k=5,
            filter={"source": source},
        )
        return results
```

### 4. 检索质量测试

编写测试脚本，验证检索质量：

```python
# tests/test_retrieval.py
from services.rag import RAGService

rag = RAGService(config)

test_queries = [
    ("怎么注册账号", "product_manual.md"),
    ("忘记密码了怎么办", "product_manual.md"),
    ("会员有什么等级", "product_manual.md"),
    ("怎么退货", "return_policy.md"),
    ("运费怎么算", "shipping_faq.md"),
]

for query, expected_source in test_queries:
    results = rag.search(query, top_k=3)
    print(f"\n查询: {query}")
    for i, r in enumerate(results):
        print(f"  [{i+1}] 相似度: {r['score']:.4f} | 来源: {r['source']}")
        print(f"      内容: {r['content'][:80]}...")
```

### 5. 参数调优

chunk_size 和 top_k 的选择直接影响检索质量：

| 参数 | 太小 | 太大 |
|------|------|------|
| chunk_size | 语义不完整，丢失上下文 | 引入噪声，检索不精准 |
| chunk_overlap | 块之间不连贯，可能截断语义 | 重复内容多，浪费存储 |
| top_k | 可能遗漏相关内容 | 引入不相关内容，影响回答质量 |

```python
# 调优实验
configs = [
    {"chunk_size": 300, "chunk_overlap": 30, "top_k": 3},
    {"chunk_size": 500, "chunk_overlap": 50, "top_k": 3},
    {"chunk_size": 500, "chunk_overlap": 50, "top_k": 5},
    {"chunk_size": 800, "chunk_overlap": 100, "top_k": 5},
]

for cfg in configs:
    chunks = rag.split_documents(docs, cfg["chunk_size"], cfg["chunk_overlap"])
    rag.build_vectorstore(chunks)
    # 运行测试查询，对比效果...
```

## 动手任务

- [ ] 准备 5+ 份 FAQ 文档（产品手册、价格、退换货、物流、账号）
- [ ] 实现完整的文档加载 + 分块 + 向量化 Pipeline
- [ ] 搭建 ChromaDB 向量存储，构建索引
- [ ] 实现语义检索功能（支持 top_k 参数）
- [ ] 编写检索质量测试脚本，用 5-10 个测试查询验证
- [ ] 调优 chunk_size、chunk_overlap 参数，记录对比数据

## 推荐资源

1. 第 4-5 周的 RAG 代码（复用之前的成果）
2. ChromaDB 文档: https://docs.trychroma.com/
3. LangChain 文档加载器: https://python.langchain.com/docs/integrations/document_loaders/
4. LangChain 文本分割: https://python.langchain.com/docs/how_to/text_splitter/

## 前端类比

- **数据质量决定 RAG 效果的上限**，花时间整理好数据。类似前端：设计系统的 Token 定义好了，组件才能一致
- **建议用真实业务文档测试**，而不是 toy 数据。就像前端不要只看 Demo 数据，要测真实接口
- **这部分的代码可以复用第 4-5 周的成果**，类似前端组件库中的基础组件，项目间复用

## 今日产出

## 复习问题

1. 你的分块策略是什么？为什么？
2. 如何评估检索质量？
3. 如果检索效果不好，你会怎么优化？

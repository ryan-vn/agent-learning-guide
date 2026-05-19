---
title: 文档加载与文本分割
week: 3
day: 2
duration: 2小时
---

# 文档加载与文本分割

> 第 3 周 / Day 2 | 预计 2小时

## 学习目标

今天你将学习 RAG 系统的第一个关键步骤：如何加载各种格式的文档，以及如何将长文档合理地分割成小块（chunk）。分块策略直接影响 RAG 系统的检索质量。

## 学习内容

### 1. 学习 Document Loaders（文档加载器）

LangChain 提供了丰富的 Document Loader，支持各种文件格式：

**安装必要的依赖：**
```bash
pip install langchain-community pypdf unstructured
```

**加载 PDF 文件：**
```python
from langchain_community.document_loaders import PyPDFLoader

loader = PyPDFLoader("path/to/document.pdf")
pages = loader.load()

for page in pages:
    print(f"页码: {page.metadata['page']}")
    print(f"内容: {page.page_content[:100]}...")
    print("---")
```

每个加载的文档是一个 `Document` 对象，包含：
- `page_content`：文本内容
- `metadata`：元数据（如页码、文件名、来源等）

**加载 Markdown 文件：**
```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("path/to/document.md", encoding="utf-8")
docs = loader.load()
```

**加载 TXT 文件：**
```python
from langchain_community.document_loaders import TextLoader

loader = TextLoader("path/to/document.txt", encoding="utf-8")
docs = loader.load()
```

**加载网页内容（抓取 URL）：**
```python
from langchain_community.document_loaders import WebBaseLoader

loader = WebBaseLoader("https://example.com/article")
docs = loader.load()
```

**加载目录下所有文件：**
```python
from langchain_community.document_loaders import DirectoryLoader

loader = DirectoryLoader(
    "./documents",
    glob="**/*.md",  # 匹配所有 Markdown 文件
    loader_cls=TextLoader
)
docs = loader.load()
```

### 2. 学习 Text Splitters 的分块策略

文本分块是将长文档切分成适合检索的小块。选择合适的分块策略对 RAG 效果影响巨大。

**RecursiveCharacterTextSplitter（推荐）**

递归字符分割器：按层级分割，先尝试按段落（\n\n）分割，不够小再按句子（\n）分割，再不够小按空格分割。

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,      # 每个块的最大字符数
    chunk_overlap=100,   # 相邻块之间的重叠字符数
    separators=["\n\n", "\n", "。", "！", "？", " ", ""]
)

chunks = splitter.split_documents(docs)
print(f"原始文档数: {len(docs)}")
print(f"分割后块数: {len(chunks)}")
print(f"第一个块: {chunks[0].page_content[:200]}...")
```

**参数说明：**
- `chunk_size`：每个文本块的最大长度（字符数）
- `chunk_overlap`：相邻块之间的重叠长度
- `separators`：分割优先级列表（从高到低）

**CharacterTextSplitter（固定长度分割）**

按固定字符数分割，简单但不考虑文本结构：

```python
from langchain.text_splitter import CharacterTextSplitter

splitter = CharacterTextSplitter(
    separator="\n",       # 按换行符分割
    chunk_size=500,
    chunk_overlap=50
)

chunks = splitter.split_documents(docs)
```

**MarkdownHeaderTextSplitter（按 Markdown 标题分割）**

根据 Markdown 标题层级自动分割，保留标题信息：

```python
from langchain.text_splitter import MarkdownHeaderTextSplitter

headers_to_split_on = [
    ("#", "Header 1"),
    ("##", "Header 2"),
    ("###", "Header 3"),
]

splitter = MarkdownHeaderTextSplitter(headers_to_split_on=headers_to_split_on)
chunks = splitter.split_text(markdown_content)

# 每个 chunk 会自动带上对应的标题信息作为 metadata
for chunk in chunks:
    print(f"标题: {chunk.metadata}")
    print(f"内容: {chunk.page_content[:100]}...")
```

### 3. 理解 chunk_size 和 chunk_overlap 参数

**chunk_size 设太大和太小分别有什么问题？**

| chunk_size | 优点 | 缺点 |
|------------|------|------|
| 太小 (100-200) | 检索精度高 | 丢失上下文，语义不完整 |
| 太大 (2000+) | 保留完整上下文 | 检索精度低，噪声多 |
| 适中 (500-1000) | 平衡精度和上下文 | 需要根据场景调整 |

**chunk_overlap 的作用**

overlap 确保相邻块之间有部分重叠，防止重要信息被分割线切断。

```
原文: "React 是一个用于构建用户界面的 JavaScript 库。它由 Facebook 开发，采用虚拟 DOM 技术..."

chunk 1: "React 是一个用于构建用户界面的 JavaScript 库。它由 Facebook 开发，"
chunk 2 (overlap 20): "它由 Facebook 开发，采用虚拟 DOM 技术..."
```

如果没有 overlap，"Facebook" 可能被切到两个块之间，导致检索不到完整信息。

### 4. 实践：加载不同格式的文档并进行分块

构建一个文档处理 Pipeline：

```python
from langchain_community.document_loaders import PyPDFLoader, TextLoader, DirectoryLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter

def load_and_split(file_path: str, chunk_size: int = 500, chunk_overlap: int = 100):
    """加载文档并分块"""
    if file_path.endswith(".pdf"):
        loader = PyPDFLoader(file_path)
    elif file_path.endswith(".md") or file_path.endswith(".txt"):
        loader = TextLoader(file_path, encoding="utf-8")
    else:
        raise ValueError(f"不支持的文件格式: {file_path}")

    docs = loader.load()

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=chunk_size,
        chunk_overlap=chunk_overlap
    )

    chunks = splitter.split_documents(docs)
    return chunks

# 使用
chunks = load_and_split("./my-document.pdf")
print(f"共 {len(chunks)} 个文本块")

for i, chunk in enumerate(chunks):
    print(f"\n--- 块 {i+1} ---")
    print(f"长度: {len(chunk.page_content)} 字符")
    print(f"内容: {chunk.page_content[:150]}...")
```

## 动手任务

- [ ] 安装 PDF 和文档处理相关依赖
- [ ] 加载一个 PDF 文件并查看其内容结构
- [ ] 加载一个 Markdown 文件并按标题分割
- [ ] 分别用不同的 chunk_size（200、500、1000）分割同一文档，对比效果
- [ ] 实现一个通用的文档加载+分块 Pipeline

## 推荐资源

1. [LangChain Document Loaders 文档](https://python.langchain.com/docs/modules/data_connection/document_loaders/) - 所有支持的文档加载器
2. [LangChain Document Transformers 文档](https://python.langchain.com/docs/modules/data_connection/document_transformers/) - 文本分割策略详解

## 前端类比

- **分块策略类似前端的「虚拟列表分片」**：虚拟列表需要把长列表分成可视区域大小的「片」（chunk），每个片渲染一部分数据。分块太大导致内存浪费，分块太小导致渲染次数过多。RAG 的 chunk_size 也是类似的权衡——需要平衡检索精度和上下文完整性。
- **chunk_size ≈ 每页显示条数**：就像分页器每页显示 10 条还是 50 条记录，需要根据实际场景调优。搜索场景可能用小 chunk（精确匹配），文档阅读场景可能用大 chunk（保留上下文）。
- **chunk_overlap ≈ 上下文预加载区域**：就像虚拟列表的 overscan——在可视区域前后多渲染一些 DOM 节点，确保快速滚动时不出现空白。chunk_overlap 在相邻块之间保留一些重叠文本，确保信息不被分割线切断。

## 今日产出

实现一个文档加载+分块的 Pipeline，支持 PDF 和 Markdown

## 复习问题

1. chunk_size 设太大和太小分别有什么问题？
2. chunk_overlap 的作用是什么？为什么需要它？
3. 递归分割和固定长度分割有什么区别？

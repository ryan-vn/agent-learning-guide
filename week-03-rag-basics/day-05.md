---
title: 实战：Naive RAG 文档问答系统
week: 3
day: 5
duration: 2-3小时
---

# 实战：Naive RAG 文档问答系统

> 第 3 周 / Day 5 | 预计 2-3小时

## 学习目标

今天你将端到端实现一个完整的 Naive RAG 文档问答系统。这是本周知识的综合实战，涵盖文档加载、文本分割、向量化、存储、检索和生成的完整链路。

## 学习内容

### 1. 端到端实现完整 RAG 流程

Naive RAG 是最基础的 RAG 实现——虽然简单，但它是后续所有优化的基础。理解了 Naive RAG 的工作原理，才能理解 Advanced RAG 在优化什么。

**完整流程回顾：**
```
文档 -> 分块 -> Embedding -> 存储 -> 检索 -> 生成回答
```

### 2. 准备测试文档

选择一份你熟悉的技术文档作为测试数据，比如：

- React 官方文档的某一部分
- 你公司的技术文档
- 一篇较长的技术博客

建议文档长度在 5000-20000 字之间，太短体现不出 RAG 的价值，太长处理时间较长。

```python
# 示例：使用 Markdown 文档
# 文件路径: ./knowledge-base/react-guide.md
```

### 3. 实现完整的 RAG 系统

```python
import os
from dotenv import load_dotenv
from langchain_community.document_loaders import TextLoader, PyPDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings, ChatOpenAI
from langchain_chroma import Chroma
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnablePassthrough

load_dotenv()

# ====== 配置 ======
ZHIPU_API_KEY = os.getenv("ZHIPU_API_KEY")
BASE_URL = "https://open.bigmodel.cn/api/paas/v4/"
CHROMA_DIR = "./chroma_db"
CHUNK_SIZE = 500
CHUNK_OVERLAP = 100
TOP_K = 3

# ====== 步骤 1: 加载文档 ======
def load_documents(file_path: str):
    """加载文档"""
    if file_path.endswith(".pdf"):
        loader = PyPDFLoader(file_path)
    else:
        loader = TextLoader(file_path, encoding="utf-8")
    docs = loader.load()
    print(f"[✓] 加载文档: {len(docs)} 页/段")
    return docs

# ====== 步骤 2: 文本分块 ======
def split_documents(docs):
    """分割文档为文本块"""
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=CHUNK_SIZE,
        chunk_overlap=CHUNK_OVERLAP,
        separators=["\n\n", "\n", "。", "！", "？", " ", ""]
    )
    chunks = splitter.split_documents(docs)
    print(f"[✓] 文本分块: {len(docs)} -> {len(chunks)} 块")
    return chunks

# ====== 步骤 3: 向量化 & 存储 ======
def create_vectorstore(chunks):
    """创建向量数据库"""
    embeddings = OpenAIEmbeddings(
        model="embedding-3",
        openai_api_key=ZHIPU_API_KEY,
        openai_api_base=BASE_URL
    )
    vectorstore = Chroma.from_documents(
        documents=chunks,
        embedding=embeddings,
        persist_directory=CHROMA_DIR
    )
    print(f"[✓] 向量存储: {len(chunks)} 块已存入 {CHROMA_DIR}")
    return vectorstore

# ====== 步骤 4: 创建 RAG Chain ======
def create_rag_chain(vectorstore):
    """创建 RAG 检索+生成链"""
    llm = ChatOpenAI(
        model="glm-4-flash",
        api_key=ZHIPU_API_KEY,
        base_url=BASE_URL,
        temperature=0.3
    )

    retriever = vectorstore.as_retriever(
        search_type="similarity",
        search_kwargs={"k": TOP_K}
    )

    # RAG Prompt
    prompt = ChatPromptTemplate.from_messages([
        ("system", """你是一个文档问答助手。请根据以下检索到的文档内容来回答用户问题。

规则：
1. 只基于文档内容回答，不要编造信息
2. 如果文档中没有相关信息，说"文档中没有相关信息"
3. 回答要简洁明了
4. 如果引用了文档内容，标注来源

检索到的文档：
{context}"""),
        ("human", "{question}")
    ])

    def format_docs(docs):
        formatted = []
        for i, doc in enumerate(docs):
            source = doc.metadata.get("source", "未知")
            formatted.append(f"[文档{i+1}] {doc.page_content}")
        return "\n\n".join(formatted)

    rag_chain = {
        "context": retriever | format_docs,
        "question": RunnablePassthrough()
    } | prompt | llm | StrOutputParser()

    return rag_chain, retriever

# ====== 步骤 5: CLI 问答界面 ======
def run_chat(rag_chain, retriever):
    """运行问答界面"""
    print("\n" + "=" * 50)
    print("  📚 Naive RAG 文档问答系统")
    print("=" * 50)
    print("命令: /quit 退出 | /source <问题> 查看检索来源\n")

    while True:
        question = input("❓ 请提问: ").strip()

        if not question:
            continue
        elif question == "/quit":
            print("再见！")
            break
        elif question.startswith("/source "):
            query = question[8:].strip()
            docs = retriever.invoke(query)
            print(f"\n检索到 {len(docs)} 个相关文档块:")
            for i, doc in enumerate(docs):
                print(f"\n--- 来源 {i+1} ---")
                print(doc.page_content[:200])
            print()
            continue

        try:
            print()
            answer = rag_chain.invoke(question)
            print(f"💬 {answer}\n")
        except Exception as e:
            print(f"❌ 错误: {e}\n")

# ====== 主程序 ======
if __name__ == "__main__":
    # 初始化（只在第一次运行时需要）
    import sys

    if len(sys.argv) > 1 and sys.argv[1] == "--init":
        file_path = sys.argv[2] if len(sys.argv) > 2 else "./knowledge-base/react-guide.md"
        docs = load_documents(file_path)
        chunks = split_documents(docs)
        vectorstore = create_vectorstore(chunks)
        print("\n初始化完成！运行 `python rag_chat.py` 开始问答。")
    else:
        # 加载已有的向量数据库
        embeddings = OpenAIEmbeddings(
            model="embedding-3",
            openai_api_key=ZHIPU_API_KEY,
            openai_api_base=BASE_URL
        )
        vectorstore = Chroma(
            persist_directory=CHROMA_DIR,
            embedding_function=embeddings
        )
        rag_chain, retriever = create_rag_chain(vectorstore)
        run_chat(rag_chain, retriever)
```

### 4. 测试并记录检索效果

准备一组测试问题，覆盖以下类型：

1. **事实性问题**："React 是由哪家公司开发的？"
2. **概念解释**："什么是 Virtual DOM？"
3. **对比问题**："useState 和 useReducer 有什么区别？"
4. **具体细节**："useEffect 的 cleanup 函数在什么时候执行？"
5. **超出范围的问题**："Angular 的依赖注入怎么用？"（测试幻觉抑制）

记录每个问题的回答质量：
- 回答是否准确？
- 是否基于文档内容？
- 检索到的文档块是否相关？
- 有没有出现幻觉？

## 动手任务

- [ ] 准备测试文档（建议 5000+ 字的技术文档）
- [ ] 实现完整的文档加载 -> 分块 -> 向量化 -> 存储 Pipeline
- [ ] 实现 RAG Chain（检索 + 生成）
- [ ] 实现 CLI 问答界面
- [ ] 用 5+ 个测试问题验证系统质量
- [ ] 记录检索不准确的情况，分析可能原因
- [ ] 代码上传 GitHub

## 推荐资源

1. 本周所有笔记和代码 - 回顾 Day 1-4 的内容
2. [RAG from Scratch (GitHub)](https://github.com/langchain-ai/rag-from-scratch) - LangChain 官方的 RAG 从零构建教程

## 前端类比

- **Naive RAG 就像 V1 版本，能用但粗糙**：就像你写的第一个 React 应用——功能跑通了，但代码可能不够优雅、性能可能有瓶颈、用户体验可能不够好。Naive RAG 能回答问题，但检索精度、回答质量都有提升空间。下周你会学习 Advanced RAG 来优化它。
- **注意观察：模型回答是否真的基于检索到的文档内容**：这就像前端开发中的「数据驱动」原则——UI 应该由数据渲染出来，而不是硬编码。RAG 的回答应该由检索到的文档内容生成，而不是模型自己编造的。
- **这个项目是后续所有 RAG 学习的基础**：就像你学会了 React 的基础知识（JSX、组件、状态管理）之后，才能学习 Redux、React Router、SSR 等高级主题。Naive RAG 是 Advanced RAG 的基础，一定要理解透彻。

## 今日产出

一个完整的文档问答 CLI 系统，代码上传 GitHub

## 复习问题

1. 你的 RAG 系统的整体架构图是怎样的？
2. Naive RAG 有哪些已知的问题和局限？
3. 你观察到了哪些检索不准确的情况？可能的原因是什么？

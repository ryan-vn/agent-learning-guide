---
title: Agent Memory 系统
week: 5
day: 4
duration: 2小时
---

# Agent Memory 系统

> 第 5 周 / Day 4 | 预计 2小时

## 学习目标

今天你将学习 Agent 的记忆系统。Agent 需要记忆来维持上下文连贯性、记住用户偏好和跨会话信息。你将掌握短期记忆（ConversationBufferMemory）、中长期记忆（SummaryMemory、VectorStoreRetrieverMemory）的实现方式，并了解 Mem0 开源记忆框架。

## 学习内容

### 1. 短期记忆（ConversationBufferMemory）

短期记忆是最基本的记忆类型，它把整个对话历史保存在内存中。每次对话时，将所有历史消息传给 LLM，让它理解上下文。

```python
from langchain.memory import ConversationBufferMemory
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

memory = ConversationBufferMemory(return_messages=True)

# 第一轮对话
memory.save_context(
    {"input": "我叫 Vincent，我是前端工程师"},
    {"output": "你好 Vincent！很高兴认识你，作为一名前端工程师..."}
)

# 第二轮对话
memory.save_context(
    {"input": "帮我推荐一个适合前端的 Python 框架"},
    {"output": "推荐你学习 FastAPI，它的语法和前端 TypeScript 非常类似..."}
)

# 查看记忆内容
print(memory.load_memory_variables({}))
# 会输出完整对话历史
```

### 2. 中长期记忆 - SummaryMemory

当对话历史越来越长时，ConversationBufferMemory 会超出 Token 限制。SummaryMemory 通过让 LLM 定期总结对话历史来压缩记忆。

```python
from langchain.memory import ConversationSummaryMemory

summary_memory = ConversationSummaryMemory(llm=llm, max_token_limit=500)

# 保存多轮对话后，记忆会被自动总结
summary_memory.save_context(
    {"input": "我想做一个 AI 聊天应用"},
    {"output": "好的，推荐你用 FastAPI + LangChain 的方案..."}
)
summary_memory.save_context(
    {"input": "那数据库用什么？"},
    {"output": "推荐 ChromaDB 做向量存储，SQLite 做业务数据..."}
)

# 查看摘要记忆
print(summary_memory.load_memory_variables({}))
# 输出类似："[摘要] Vincent 想做 AI 聊天应用，讨论了技术选型..."
```

### 3. 中长期记忆 - VectorStoreRetrieverMemory

VectorStoreRetrieverMemory 将对话历史存入向量数据库，在需要时通过语义检索获取相关记忆。这种方式不受 Token 限制，适合长期记忆。

```python
from langchain.memory import VectorStoreRetrieverMemory
from langchain_chroma import Chroma
from langchain_openai import OpenAIEmbeddings

# 创建向量存储
vectorstore = Chroma(
    embedding_function=OpenAIEmbeddings(
        base_url="https://open.bigmodel.cn/api/paas/v4",
        api_key="your-key",
        model="embedding-3"
    )
)

# 创建检索记忆（只检索最近 5 条相关记忆）
retriever = vectorstore.as_retriever(search_kwargs={"k": 5})
vector_memory = VectorStoreRetrieverMemory(retriever=retriever)

# 保存记忆
vector_memory.save_context(
    {"input": "我最喜欢的编程语言是 TypeScript"},
    {"output": "了解！TypeScript 是一门非常优秀的语言..."}
)

# 检索相关记忆
relevant = vector_memory.load_memory_variables(
    {"prompt": "Vincent 喜欢什么编程语言？"}
)
```

### 4. 了解 Mem0 开源记忆框架

Mem0 是一个专门为 AI Agent 设计的记忆层框架，提供了更强大的记忆管理能力，包括：
- 自动记忆提取：从对话中自动提取值得记住的信息
- 记忆去重：避免重复存储相同信息
- 记忆衰减：根据时间衰减旧记忆的权重
- 用户关联：为不同用户维护独立记忆

```python
from mem0 import Memory

m = Memory()

# 添加记忆
m.add("我喜欢用 React 开发前端", user_id="vincent")
m.add("我正在学习 Agent 开发", user_id="vincent")

# 搜索记忆
related = m.search("前端开发", user_id="vincent")
print(related)

# 获取所有记忆
all_memories = m.get_all(user_id="vincent")
```

### 5. 为 Agent 添加跨会话记忆能力

将短期记忆和长期记忆组合使用，实现完整的 Agent 记忆系统：

```python
from langchain.memory import ConversationBufferWindowMemory
from mem0 import Memory

class AgentMemory:
    def __init__(self, user_id: str, llm):
        self.short_term = ConversationBufferWindowMemory(
            k=10,  # 保留最近 10 轮对话
            return_messages=True
        )
        self.long_term = Memory()
        self.user_id = user_id
        self.llm = llm
    
    def save(self, user_input: str, assistant_output: str):
        # 保存短期记忆
        self.short_term.save_context(
            {"input": user_input},
            {"output": assistant_output}
        )
        # 提取并保存长期记忆
        self.long_term.add(assistant_output, user_id=self.user_id)
    
    def get_context(self, query: str) -> str:
        # 获取短期记忆
        short = self.short_term.load_memory_variables({})
        # 检索长期记忆
        long = self.long_term.search(query, user_id=self.user_id)
        return {"short_term": short, "long_term": long}
```

## 动手任务

- [ ] 用 ConversationBufferMemory 实现一个能记住上下文的多轮对话 Agent
- [ ] 用 SummaryMemory 实现对话摘要记忆，测试长对话场景
- [ ] 用 VectorStoreRetrieverMemory + ChromaDB 实现语义检索记忆
- [ ] 了解 Mem0 框架，尝试安装和基本使用
- [ ] 实现一个组合记忆系统（短期 + 长期），支持跨会话记忆

## 推荐资源

1. [LangChain Memory 官方文档](https://python.langchain.com/docs/modules/memory/)
2. [Mem0 开源记忆框架](https://github.com/mem0ai/mem0)

## 前端类比

- **Agent Memory ≈ 前端的状态管理（Redux / zustand）**：就像 Redux 存储应用的 state 一样，Agent Memory 存储 Agent 的"对话 state"。不同之处在于，前端的状态管理是结构化的（固定 schema），而 Agent 的记忆是自然语言的（非结构化），需要通过语义检索来获取。

- **短期记忆 ≈ React 的 useState，长期记忆 ≈ localStorage / IndexedDB**：useState 在组件卸载后就丢失了（短期），就像 ConversationBufferMemory 在会话结束后就清空。而 localStorage 可以持久化到浏览器本地（长期），就像 VectorStoreRetrieverMemory 把对话存到数据库里，下次打开还能找回。

- **Mem0 是一个专门为 Agent 设计的记忆层，类似前端的专门状态管理库**：就像 zustand 是专门为 React 设计的轻量状态管理库一样，Mem0 是专门为 AI Agent 设计的记忆层。它不是简单地把数据存起来，而是理解数据的语义，自动提取重要信息、去重、做关联。

## 今日产出

实现一个有短期+长期记忆的 Agent

## 复习问题

1. 短期记忆和长期记忆的区别是什么？
2. VectorStoreRetrieverMemory 是如何实现长期记忆的？
3. 为什么 Agent 需要 Memory？没有会怎样？

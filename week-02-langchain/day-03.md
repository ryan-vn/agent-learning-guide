---
title: Chain & Memory 基础
week: 2
day: 3
duration: 2小时
---

# Chain & Memory 基础

> 第 2 周 / Day 3 | 预计 2小时

## 学习目标

今天学习 LangChain 中两个关键概念：Chain（通过模板和解析器增强）和 Memory（对话记忆管理）。你将学会用 PromptTemplate 构建 Prompt，用 OutputParser 格式化输出，并实现带记忆的多轮对话。

## 学习内容

### 1. 学习 PromptTemplate 和 ChatPromptTemplate

**PromptTemplate**：用于生成纯文本 Prompt，适用于纯文本补全场景。

```python
from langchain_core.prompts import PromptTemplate

# 简单的字符串模板
template = PromptTemplate.from_template(
    "请将以下内容翻译为{target_lang}：\n\n{content}"
)

prompt_value = template.invoke({
    "target_lang": "日语",
    "content": "你好世界"
})
print(prompt_value.to_string())
# 输出: 请将以下内容翻译为日语：\n\n你好世界
```

**ChatPromptTemplate**：用于生成聊天格式的 Prompt（包含 system/user/assistant 消息），适用于 Chat 模型。

```python
from langchain_core.prompts import ChatPromptTemplate

# 聊天消息模板
chat_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}，回答要{style}。"),
    ("human", "{question}")
])

messages = chat_prompt.invoke({
    "role": "React 技术专家",
    "style": "简洁专业",
    "question": "什么是 useEffect？"
})
# 输出: [
#   SystemMessage(content="你是一个React 技术专家，回答要简洁专业。"),
#   HumanMessage(content="什么是 useEffect？")
# ]
```

**MessagesPlaceholder**：用于在模板中插入动态的消息列表（如历史对话）。

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个友好的助手。"),
    MessagesPlaceholder(variable_name="chat_history"),  # 插入历史消息
    ("human", "{input}")
])
```

### 2. 学习 OutputParser（输出解析器）

OutputParser 负责将模型的原始输出转换为你需要的格式。

**StrOutputParser**：最简单的解析器，直接提取文本内容。

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()
# 将 AIMessage 对象转换为纯字符串
result = parser.invoke(ai_message)
```

**PydanticOutputParser**：将输出解析为 Pydantic 对象，保证结构化输出。

```python
from langchain_core.output_parsers import PydanticOutputParser
from pydantic import BaseModel, Field

# 定义输出结构
class ArticleSummary(BaseModel):
    title: str = Field(description="文章标题")
    summary: str = Field(description="文章摘要，100字以内")
    tags: list[str] = Field(description="文章标签列表")

# 创建解析器
parser = PydanticOutputParser(pydantic_object=ArticleSummary)

# 获取格式说明（会自动加到 Prompt 中）
format_instructions = parser.get_format_instructions()

# 在 Prompt 中使用
prompt = ChatPromptTemplate.from_template(
    "分析以下文章并提取结构化信息：\n\n{article}\n\n"
    "{format_instructions}"
)

chain = prompt | llm | parser
result = chain.invoke({
    "article": article_text,
    "format_instructions": format_instructions
})

# result 是一个 ArticleSummary 对象
print(result.title)    # str
print(result.summary)  # str
print(result.tags)     # list[str]
```

### 3. 学习 ConversationBufferMemory（对话记忆）

ConversationBufferMemory 将所有历史对话存储在内存中，每次对话时自动将历史消息注入到 Prompt 中。

```python
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# 创建 Prompt（含历史消息占位符）
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个友好的助手。请记住用户告诉你的信息。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

# 创建 Chain
chain = prompt | llm | StrOutputParser()

# 创建历史存储
store = {}  # 简单的字典存储，生产环境可用 Redis 等

# 包装带历史记录的 Chain
chain_with_history = RunnableWithMessageHistory(
    chain,
    lambda session_id: ChatMessageHistory(),
    input_messages_key="input",
    history_messages_key="history"
)

# 多轮对话
result1 = chain_with_history.invoke(
    {"input": "我叫 Vincent，我是一名前端工程师"},
    config={"configurable": {"session_id": "user1"}}
)
print(result1)

result2 = chain_with_history.invoke(
    {"input": "你还记得我的名字和职业吗？"},
    config={"configurable": {"session_id": "user1"}}
)
print(result2)  # 应该能回答 "你叫 Vincent，是一名前端工程师"
```

### 4. 构建一个带记忆的多轮对话 Chain

综合以上知识，构建完整的对话 Chain：

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_openai import ChatOpenAI
import os
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/"
)

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个有记忆的智能助手。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

chain = prompt | llm | StrOutputParser()

# 使用字典存储不同会话的历史
history_store = {}

def get_history(session_id):
    if session_id not in history_store:
        history_store[session_id] = ChatMessageHistory()
    return history_store[session_id]

chain_with_memory = RunnableWithMessageHistory(
    chain,
    get_history,
    input_messages_key="input",
    history_messages_key="history"
)

# 测试多轮对话
session_config = {"configurable": {"session_id": "test_session"}}

print(chain_with_memory.invoke({"input": "我最喜欢的框架是 React"}, session_config))
print(chain_with_memory.invoke({"input": "我刚才说我最喜欢什么框架？"}, session_config))
```

## 动手任务

- [ ] 用 ChatPromptTemplate 创建一个带 MessagesPlaceholder 的对话模板
- [ ] 用 PydanticOutputParser 实现结构化输出（如文章分析）
- [ ] 实现 ConversationBufferMemory 多轮对话
- [ ] 测试不同 session_id 下的对话是否互相隔离

## 推荐资源

1. [LangChain Memory 文档](https://python.langchain.com/docs/modules/memory/) - Memory 的各种类型和使用方法
2. [LangChain Output Parsers 文档](https://python.langchain.com/docs/modules/model_io/output_parsers/) - 各种输出解析器详解

## 前端类比

- **Memory 就像前端的 Redux/Vuex 状态管理**：存储对话历史，每次渲染（每次 API 调用）时自动将最新状态（历史消息）注入到组件（Prompt）中。ConversationBufferMemory 就像 Redux 中的 store，保存了所有的 action 历史。
- **PydanticOutputParser ≈ Zod schema validation**：保证大模型输出符合预期的数据结构。就像你用 Zod 定义 `const ArticleSchema = z.object({ title: z.string(), tags: z.array(z.string()) })` 来验证 API 响应一样，PydanticOutputParser 用 `class ArticleSummary(BaseModel)` 来约束模型的输出格式。
- **ConversationBufferMemory 会把所有历史塞进 prompt**：注意 Token 限制！就像 Redux 的 state 不能无限增长一样，如果对话太长，你需要使用带窗口的 Memory（如 ConversationBufferWindowMemory）或摘要 Memory。

## 今日产出

实现一个带记忆的 Chain，能记住上下文进行多轮对话

## 复习问题

1. ConversationBufferMemory 和你在第 1 周手写的 messages 数组有什么区别？
2. PydanticOutputParser 是如何保证输出格式的？
3. Memory 有哪些类型？各自适用什么场景？

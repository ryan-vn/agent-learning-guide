---
title: LCEL - LangChain Expression Language
week: 2
day: 2
duration: 2-3小时
---

# LCEL - LangChain Expression Language

> 第 2 周 / Day 2 | 预计 2-3小时

## 学习目标

今天深入学习 LCEL（LangChain Expression Language）——这是 LangChain 最核心的编程范式。你将学会用管道操作符 `|` 优雅地组装 AI 数据流，理解 Runnable 系列组件，并构建多个实用的 Chain。

## 学习内容

### 1. 学习 LCEL 的管道操作符

LCEL 是 LangChain 提供的声明式语法，使用 `|` 管道操作符将多个组件串联成数据处理管道。如果你用过 RxJS 的 `.pipe()` 或 Linux 的 `|` 管道，会觉得非常熟悉。

**基本用法：Prompt -> Model -> Parser**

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

# 创建 Prompt 模板
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}。"),
    ("user", "{input}")
])

# 创建输出解析器
parser = StrOutputParser()

# 用 LCEL 管道串联
chain = prompt | llm | parser

# 调用
result = chain.invoke({
    "role": "资深前端工程师",
    "input": "解释 React 的虚拟 DOM 是什么"
})
print(result)
```

**数据流动过程：**
```
{"role": "...", "input": "..."}
  -> prompt（填充模板，生成 messages）
    -> llm（调用模型，生成 response）
      -> parser（提取文本内容）
        -> 最终输出字符串
```

这和 JavaScript 的 Promise 链完全一致：`.then(prompt).then(llm).then(parser)`。

### 2. 理解 Runnable 系列组件

LCEL 的核心是 Runnable 接口，所有 LCEL 组件都实现了这个接口。以下是几个常用的 Runnable 组件：

**RunnablePassthrough**：透传数据，不做任何处理

```python
from langchain_core.runnables import RunnablePassthrough

# 让输入数据原样通过
passthrough = RunnablePassthrough()
result = passthrough.invoke({"key": "value"})
# 输出: {"key": "value"}
```

**RunnableLambda**：包装自定义函数

```python
from langchain_core.runnables import RunnableLambda

def word_count(text: str) -> dict:
    """统计字数"""
    return {"text": text, "char_count": len(text)}

counter = RunnableLambda(word_count)
result = counter.invoke("Hello World")
# 输出: {"text": "Hello World", "char_count": 11}
```

**RunnableParallel**：并行执行多个管道

```python
from langchain_core.runnables import RunnableParallel

# 并行执行两个操作
parallel = RunnableParallel(
    summary=summary_chain,    # 一个摘要 Chain
    keywords=keywords_chain   # 一个关键词提取 Chain
)

result = parallel.invoke({"article": article_text})
# 输出: {"summary": "...", "keywords": "..."}
```

### 3. 学习 RunnableWithFallbacks（错误降级）

当主模型不可用时，自动切换到备用模型——类似前端的错误边界（Error Boundary）或 API 降级策略。

```python
from langchain_core.runnables import RunnableWithFallbacks

# 主模型：glm-4
primary_llm = ChatOpenAI(model="glm-4", api_key=os.getenv("ZHIPU_API_KEY"),
                          base_url="https://open.bigmodel.cn/api/paas/v4/")

# 备用模型：glm-4-flash（更便宜，质量略低）
fallback_llm = ChatOpenAI(model="glm-4-flash", api_key=os.getenv("ZHIPU_API_KEY"),
                           base_url="https://open.bigmodel.cn/api/paas/v4/")

# 创建带降级的 Chain
chain_with_fallback = (prompt | primary_llm | parser).with_fallbacks(
    [prompt | fallback_llm | parser]
)

# 如果 glm-4 不可用，自动降级到 glm-4-flash
result = chain_with_fallback.invoke({"input": "你好"})
```

### 4. 练习：用 LCEL 组装 3 个不同的 Chain

**Chain 1：文本摘要**
```python
summary_prompt = ChatPromptTemplate.from_template(
    "请将以下文章总结为{length}字以内的摘要：\n\n{article}"
)
summary_chain = summary_prompt | llm | StrOutputParser()

result = summary_chain.invoke({
    "article": long_article,
    "length": "100"
})
```

**Chain 2：代码生成**
```python
code_prompt = ChatPromptTemplate.from_template(
    "你是一个{framework}专家。请根据以下需求生成代码：\n\n{requirement}\n\n"
    "要求：使用 TypeScript，附注释说明。"
)
code_chain = code_prompt | llm | StrOutputParser()

result = code_chain.invoke({
    "framework": "React",
    "requirement": "实现一个带搜索过滤的 TodoList 组件"
})
```

**Chain 3：翻译**
```python
translate_prompt = ChatPromptTemplate.from_template(
    "请将以下{source_lang}文本翻译为{target_lang}，保持原意和风格：\n\n{text}"
)
translate_chain = translate_prompt | llm | StrOutputParser()

result = translate_chain.invoke({
    "source_lang": "中文",
    "target_lang": "英文",
    "text": "人工智能正在改变世界"
})
```

## 动手任务

- [ ] 用 LCEL 构建一个完整的 Prompt -> Model -> Parser 管道
- [ ] 用 RunnableLambda 包装一个自定义的数据处理函数
- [ ] 用 RunnableParallel 并行执行两个不同的 Chain
- [ ] 实现 RunnableWithFallbacks，测试主模型失败时的降级
- [ ] 用 LCEL 写 3 个不同场景的 Chain（摘要、代码生成、翻译）

## 推荐资源

1. [LCEL 速查表](https://python.langchain.com/docs/how_to/lcel_cheatsheet/) - LCEL 的所有操作符和组件一览
2. [LCEL 概念文档](https://python.langchain.com/docs/concepts/lcel/) - LCEL 的设计理念和核心概念

## 前端类比

- **LCEL 的 `|` 管道和 JS 的 `.then()` 链式调用概念完全一致**：`prompt | llm | parser` 等价于 `Promise.resolve(input).then(prompt).then(llm).then(parser)`。数据从左到右流动，每个环节接收上一个环节的输出。
- **RunnableLambda ≈ 一个 async 函数包装器**：就像你把一个普通函数包装成 Promise 一样，RunnableLambda 把一个普通 Python 函数包装成可以在 LCEL 管道中使用的组件。
- **LCEL 让你像写 RxJS 管道一样组装 AI 应用**：如果你用过 RxJS 的 `pipe(map(), filter(), switchMap())`，LCEL 的 `|` 操作符就是同样的思路——声明式的数据流编排。

## 今日产出

用 LCEL 写 3 个不同的 Chain（文本摘要、代码生成、翻译）

## 复习问题

1. LCEL 的 `|` 操作符和 JS 的 `Promise.then().then()` 有什么类似？
2. RunnableParallel 和 Promise.all() 有什么异同？
3. RunnableWithFallbacks 在什么场景下使用？

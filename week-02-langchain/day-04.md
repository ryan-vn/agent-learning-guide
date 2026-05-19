---
title: LangChain + 智谱 API 深度集成
week: 2
day: 4
duration: 2小时
---

# LangChain + 智谱 API 深度集成

> 第 2 周 / Day 4 | 预计 2小时

## 学习目标

今天深入探索 LangChain 与智谱 GLM 的集成能力。重点学习结构化输出（`.with_structured_output()`），让你能够精确控制模型的输出格式——这是 Agent 开发中不可或缺的能力。

## 学习内容

### 1. 配置 ChatZhipuAI 或 ChatOpenAI + 自定义 base_url

**方式一：使用 ChatOpenAI 兼容模式（推荐）**

智谱 API 兼容 OpenAI 接口格式，所以可以直接用 `ChatOpenAI`：

```python
from langchain_openai import ChatOpenAI
import os
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(
    model="glm-4-flash",          # 或 glm-4、glm-4-plus
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/",
    temperature=0.3,
    max_tokens=1024
)

response = llm.invoke("你好")
print(response.content)
```

**base_url 是什么？**
- `base_url` 是 API 的根地址，LangChain 会在后面拼接具体的端点路径
- 智谱的 `base_url` 是 `https://open.bigmodel.cn/api/paas/v4/`
- 这就像前端项目中 `VITE_API_BASE_URL`，所有 API 请求都基于这个根地址

**方式二：使用官方 ChatZhipuAI（如果可用）**

```python
from langchain_community.chat_models import ChatZhipuAI

llm = ChatZhipuAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    temperature=0.3
)
```

注意：如果官方 ChatZhipuAI 包不可用或有版本问题，优先使用 ChatOpenAI + base_url 的方式。

### 2. 测试 LCEL 与智谱模型的兼容性

验证各种 LCEL 功能在智谱模型上的表现：

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser

# 测试基本的 LCEL 管道
prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个{role}。"),
    ("human", "{input}")
])

chain = prompt | llm | StrOutputParser()

# 测试 invoke
result = chain.invoke({"role": "技术专家", "input": "什么是微前端？"})
print(result)

# 测试 stream（流式输出）
for chunk in chain.stream({"role": "技术专家", "input": "解释 Docker"}):
    print(chunk, end="", flush=True)

# 测试 batch
results = chain.batch([
    {"role": "技术专家", "input": "什么是 K8s？"},
    {"role": "技术专家", "input": "什么是 CI/CD？"}
])
for r in results:
    print(r)
```

### 3. 学习 .with_structured_output() 结构化输出

`.with_structured_output()` 是 LangChain 提供的强大方法，能让模型返回符合指定 schema 的结构化数据。底层依赖 Function Calling 能力。

```python
from pydantic import BaseModel, Field

# 定义输出结构
class ArticleAnalysis(BaseModel):
    """文章分析结果"""
    title: str = Field(description="文章标题，10字以内")
    summary: str = Field(description="文章摘要，100字以内")
    category: str = Field(description="文章分类：技术/生活/教育/其他")
    tags: list[str] = Field(description="标签列表，2-5个")
    difficulty: int = Field(description="阅读难度，1-5分")

# 创建结构化输出链
structured_llm = llm.with_structured_output(ArticleAnalysis)

# 直接调用，返回 Pydantic 对象
result = structured_llm.invoke(
    "分析以下文章：\n\n"
    "这篇文章介绍了如何使用 React 18 的新特性 Suspense 和 useTransition "
    "来优化前端应用的加载体验。文章通过一个实际的电商案例，展示了如何实现 "
    "流式 SSR 和渐进式页面加载。"
)

print(result.title)       # "React 18 性能优化实战"
print(result.summary)     # "..."
print(result.category)    # "技术"
print(result.tags)        # ["React", "性能优化", "SSR"]
print(result.difficulty)  # 3
```

### 4. 用 Pydantic 定义输出结构，让模型返回 JSON 对象

构建一个实用的「文章分析器」：

```python
from pydantic import BaseModel, Field
from typing import Optional

class SentimentAnalysis(BaseModel):
    """情感分析结果"""
    sentiment: str = Field(description="情感倾向：正面/负面/中性")
    confidence: float = Field(description="置信度，0-1之间")
    keywords: list[str] = Field(description="关键词列表")
    emotion: Optional[str] = Field(description="主要情绪：如愤怒、喜悦、焦虑等")

class ArticleInfo(BaseModel):
    """完整文章分析"""
    sentiment: SentimentAnalysis = Field(description="情感分析")
    summary: str = Field(description="一句话摘要")
    language: str = Field(description="语言：中文/英文/其他")
    word_count_estimate: int = Field(description="估计字数")

# 组合使用
structured_llm = llm.with_structured_output(ArticleInfo)

result = structured_llm.invoke("分析以下用户评论的情感：\n\n'这个产品太棒了，速度很快，但是客服态度一般。'")

print(result.sentiment.sentiment)   # "正面" 或 "中性"
print(result.sentiment.confidence)  # 0.75
print(result.sentiment.keywords)    # ["产品棒", "速度快", "客服一般"]
print(result.summary)               # "用户对产品本身满意，但客服体验有待提升"
```

**进阶：将结构化输出集成到 LCEL 管道中：**

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_template(
    "你是一个专业的文章分析师。请分析以下文章：\n\n{article}"
)

analysis_chain = prompt | llm.with_structured_output(ArticleInfo)

result = analysis_chain.invoke({"article": article_text})
# result 是 ArticleInfo 对象，可以直接访问属性
```

## 动手任务

- [ ] 配置 ChatOpenAI + 智谱 API，验证基本调用
- [ ] 用 `.with_structured_output()` 实现 3 种不同的结构化输出
- [ ] 构建一个「输入文章，输出标题+摘要+标签」的完整功能
- [ ] 测试嵌套结构（如 SentimentAnalysis 嵌套在 ArticleInfo 中）
- [ ] 对比直接解析 JSON 和用 with_structured_output 的可靠性

## 推荐资源

1. [LangChain Chat 模型集成文档](https://python.langchain.com/docs/integrations/chat/) - 所有支持的 Chat 模型列表
2. [智谱 API 文档](https://open.bigmodel.cn/dev/api) - 智谱 API 的详细说明

## 前端类比

- **结构化输出 ≈ GraphQL 的强类型响应**：使用 GraphQL 时，你精确地定义查询返回的字段和类型。`.with_structured_output()` 做了类似的事——你定义一个 Pydantic 类，模型就按照这个结构返回数据。这比让模型自由输出再手动解析 JSON 可靠得多。
- **如果 LangChain 不支持智谱，可以用 ChatOpenAI + base_url 兼容模式**：这就像前端的 polyfill 或 adapter 模式——当原生不支持某个 API 时，用一个兼容层来桥接。很多国产模型都兼容 OpenAI 格式，所以 ChatOpenAI + base_url 是一个通用的集成策略。
- **结构化输出底层就是 Function Calling**：还记得第 1 周学的 Function Calling 吗？`with_structured_output()` 的底层实现就是将 Pydantic 类转换为 Function Calling 的 tools 定义，让模型「调用函数」来返回结构化数据。LangChain 帮你隐藏了这个复杂性。

## 今日产出

用结构化输出实现一个「输入文章，输出标题+摘要+标签」的功能

## 复习问题

1. with_structured_output 是如何工作的？底层用了什么能力？
2. 为什么说结构化输出对 Agent 开发很重要？
3. 智谱 API 的 base_url 是什么？为什么 LangChain 需要它？

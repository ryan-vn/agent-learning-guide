---
title: LangChain 安装 & 核心概念
week: 2
day: 1
duration: 2小时
---

# LangChain 安装 & 核心概念

> 第 2 周 / Day 1 | 预计 2小时

## 学习目标

今天你将进入 LangChain 的世界——这是目前最流行的 LLM 应用开发框架。你将理解 LangChain 的六大核心模块，安装必要的依赖，并用 LangChain + 智谱 GLM 跑通第一个示例。

## 学习内容

### 1. 安装 LangChain 相关包

LangChain 采用模块化的包管理方式，你需要安装多个包：

```bash
pip install langchain langchain-core langchain-community langchain-openai
```

**包的说明：**
- `langchain-core`：核心抽象层（Runnable 接口等），所有项目的基础
- `langchain-community`：社区维护的第三方集成（如各种向量数据库、文档加载器）
- `langchain`：主包，包含 Chain、Agent 等高层抽象
- `langchain-openai`：OpenAI 兼容的模型集成（智谱 API 兼容 OpenAI 格式，所以用这个包）

注意：LangChain 版本更新频繁，建议固定版本。如果遇到兼容问题，可以查看 PyPI 上的最新版本。

### 2. 理解 LangChain 六大模块

LangChain 将 LLM 应用开发拆分为六大模块，每个模块负责不同的职责：

| 模块 | 功能 | 类比 |
|------|------|------|
| **Model** | LLM 的统一抽象层 | 数据源（ORM 抽象数据库） |
| **Prompt** | Prompt 模板管理 | 模板引擎（Handlebars/EJS） |
| **Memory** | 对话记忆管理 | 状态管理（Redux/Vuex） |
| **Index** | 文档索引与检索 | 搜索引擎（Elasticsearch） |
| **Chain** | 组件编排管道 | 数据管道（RxJS observable） |
| **Agent** | 自主决策控制器 | 控制器（Express router） |

**为什么要用框架？** 直接调用 API 就像写原生 JavaScript（用 `fetch` 和 `document.querySelector`），而 LangChain 就像 React/Vue——提供了更高层的抽象、组件化和工具链，让开发更高效、代码更可维护。

### 3. 学习 ChatModel 抽象层

LangChain 的 Model 抽象层让你可以无缝切换不同的 LLM，而不需要修改业务代码。就像用 Prisma 可以切换 MySQL/PostgreSQL 一样。

由于智谱 API 兼容 OpenAI 格式，我们可以用 `ChatOpenAI` 配合自定义 `base_url`：

```python
import os
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI

load_dotenv()

# 使用智谱 GLM，通过 OpenAI 兼容接口
llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/",
    temperature=0.7
)

# 直接调用
response = llm.invoke("用一句话介绍 LangChain")
print(response.content)
```

**核心方法：**
- `invoke(input)`：同步调用，返回完整结果
- `stream(input)`：流式调用，返回迭代器
- `batch(inputs)`：批量调用，一次处理多个输入
- `ainvoke(input)`：异步调用，返回 awaitable

### 4. 跑通官方 Quickstart 示例

跑一个最简单的示例来验证环境配置：

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import HumanMessage
import os
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/"
)

# 使用 Message 对象
messages = [
    HumanMessage(content="你好，请介绍一下你自己")
]

response = llm.invoke(messages)
print(f"模型回复: {response.content}")
print(f"响应类型: {type(response)}")
```

**LangChain vs 直接调 API 的区别：**
- 直接调 API：你需要自己处理请求构造、响应解析、错误处理、流式处理等
- 用 LangChain：这些都被封装好了，你只需要关注业务逻辑

## 动手任务

- [ ] 创建新的 Python 虚拟环境并安装 LangChain 相关依赖
- [ ] 用 ChatOpenAI + 智谱 API 跑通第一个 LangChain 示例
- [ ] 测试 invoke、stream、batch 三种调用方式
- [ ] 写一份笔记，用自己的话解释六大模块的作用

## 推荐资源

1. [LangChain 官方入门文档](https://python.langchain.com/docs/get_started/introduction) - 官方快速入门，了解 LangChain 的基本概念
2. [Datawhale Hello-Agents 教程](https://github.com/datawhalechina/hello-agents) - 中文社区出品的 Agent 入门教程，包含 LangChain 实战

## 前端类比

- **LangChain 就像前端的「框架」（React/Vue）**：把底层 API 封装成好用的组件。就像你用 React 不需要直接操作 DOM，用 LangChain 不需要手动构造 HTTP 请求和解析 JSON 响应。框架提供了统一的接口、组件化的思想和丰富的生态。
- **Model 抽象层类似前端的 ORM（Prisma/TypeORM）**：ORM 让你切换数据库时不用改业务代码，LangChain 的 Model 抽象让你切换 LLM 时不用改业务代码。今天用智谱 GLM，明天想换成 DeepSeek，只需要改配置，不需要改业务逻辑。
- **六大模块类比**：Model=数据源（从哪里获取 AI 能力）、Prompt=模板引擎（如何格式化输入）、Memory=状态管理（对话历史怎么存）、Index=搜索引擎（文档怎么检索）、Chain=管道（数据怎么流动）、Agent=控制器（如何自主决策）。

## 今日产出

跑通 LangChain + 智谱 GLM 的第一个示例

## 复习问题

1. LangChain 为什么要抽象 Model 层？和直接调 API 有什么区别？
2. LangChain 的六大模块分别负责什么？
3. LangChain 和 LlamaIndex 有什么区别？

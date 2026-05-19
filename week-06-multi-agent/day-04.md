---
title: AutoGen 入门 & 框架对比
week: 6
day: 4
duration: 2小时
---

# AutoGen 入门 & 框架对比

> 第 6 周 / Day 4 | 预计 2小时

## 学习目标

今天你将了解微软的 AutoGen 框架，运行 GroupChat 示例，并与 CrewAI 进行深入对比。通过对比学习，你将理解不同 Multi-Agent 框架的设计哲学差异，并为后续学习 LangGraph（第 7 周）做好铺垫。

## 学习内容

### 1. AutoGen 核心概念

AutoGen 是微软开发的 Multi-Agent 框架，它的核心设计理念是**对话驱动** —— Agent 之间通过"聊天"来协作，而不是像 CrewAI 那样通过"分配任务"来协作。

核心概念：
- **ConversableAgent**：可以对话的 Agent，能发送和接收消息
- **GroupChat**：多个 Agent 的群聊房间
- **GroupChatManager**：管理群聊流程（决定下一个发言的 Agent）

```python
import autogen

# 配置 LLM
config_list = [
    {
        "model": "glm-4",
        "api_key": "your-key",
        "base_url": "https://open.bigmodel.cn/api/paas/v4",
        "api_type": "openai"
    }
]
llm_config = {"config_list": config_list}

# 创建 Agent
researcher = autogen.AssistantAgent(
    name="Researcher",
    system_message="你是一位研究员，负责收集和分析信息。",
    llm_config=llm_config
)

writer = autogen.AssistantAgent(
    name="Writer",
    system_message="你是一位作家，负责撰写文章。",
    llm_config=llm_config
)

reviewer = autogen.AssistantAgent(
    name="Reviewer",
    system_message="你是一位审稿人，负责审校并提出修改意见。",
    llm_config=llm_config
)

# 创建用户 Agent（代表人类用户）
user_proxy = autogen.UserProxyAgent(
    name="User",
    human_input_mode="NEVER",  # 不需要人工输入
    max_consecutive_auto_reply=3
)

# 创建群聊
groupchat = autogen.GroupChat(
    agents=[user_proxy, researcher, writer, reviewer],
    messages=[],
    max_round=10  # 最多 10 轮对话
)

# 创建群聊管理器
manager = autogen.GroupChatManager(
    groupchat=groupchat,
    llm_config=llm_config
)

# 开始群聊
user_proxy.initiate_chat(
    manager,
    message="请帮我写一篇关于 AI Agent 的技术文章"
)
```

### 2. 运行 AutoGen 的 GroupChat 示例

AutoGen 的 GroupChat 模式很有趣 —— Agent 之间像在 Slack/微信群一样对话：

```
User: 请帮我写一篇关于 AI Agent 的技术文章

Researcher: 我先来分析一下 AI Agent 的核心概念...
[研究内容...]

Writer: 基于研究员的分析，我来写初稿...
[初稿内容...]

Reviewer: 我看了初稿，有几点建议：
1. 第三章的逻辑需要调整
2. 缺少实际的代码示例

Writer: 好的，我来修改...
[修改后的内容...]

Researcher: 我补充一下最新的数据...

Reviewer: 这版好多了，可以发布了。
```

### 3. CrewAI vs AutoGen vs LangGraph 对比

| 维度 | CrewAI | AutoGen | LangGraph |
|------|--------|---------|-----------|
| **设计哲学** | 任务驱动（工单模式）| 对话驱动（聊天模式）| 图驱动（状态机模式）|
| **协作方式** | Agent 执行分配的 Task | Agent 互相对话讨论 | 通过 State 传递信息 |
| **灵活性** | 中（预定义流程）| 中（对话自动流转）| 高（完全自定义图）|
| **学习曲线** | 低 | 中 | 高 |
| **可视化** | 一般 | 一般 | 好（可画出执行图）|
| **生产就绪** | 中 | 中 | 高 |
| **适合场景** | 标准化工作流 | 头脑风暴/讨论 | 复杂条件逻辑 |
| **类比** | Jira 工单系统 | Slack 群聊 | 自定义状态机 |

### 4. LangGraph 在 Multi-Agent 中的角色

LangGraph 虽然是一个通用的工作流框架，但它特别适合 Multi-Agent 场景，因为：
- **精确控制流程**：你可以定义 Agent A 完成后根据条件走 Agent B 还是 Agent C
- **状态共享**：所有 Agent 共享一个 State，信息传递更可控
- **Human-in-the-loop**：支持在关键节点暂停等待人工确认
- **可视化调试**：可以画出完整的执行图，方便调试
- **持久化**：支持检查点，可以暂停和恢复执行

```python
# LangGraph Multi-Agent 的概念示意
from langgraph.graph import StateGraph

workflow = StateGraph(AgentState)

# 添加 Agent 节点
workflow.add_node("researcher", researcher_node)
workflow.add_node("writer", writer_node)
workflow.add_node("reviewer", reviewer_node)

# 定义流程
workflow.set_entry_point("researcher")
workflow.add_edge("researcher", "writer")

# 条件分支：审校通过就结束，否则回到 writer
workflow.add_conditional_edges(
    "reviewer",
    lambda state: "end" if state["approved"] else "writer"
)

# 编译并运行
app = workflow.compile()
```

## 动手任务

- [ ] 安装 AutoGen 并配置智谱 GLM
- [ ] 运行 AutoGen GroupChat 示例，观察 Agent 对话过程
- [ ] 用同样的"内容创作"场景分别实现 CrewAI 和 AutoGen 版本
- [ ] 写一份详细的框架对比笔记（优缺点、适用场景、学习曲线）
- [ ] 初步了解 LangGraph 的 Multi-Agent 模式，为下周做准备

## 推荐资源

1. [AutoGen 官方文档](https://microsoft.github.io/autogen/)
2. [LangGraph 官方文档](https://langchain-ai.github.io/langgraph/)

## 前端类比

- **AutoGen ≈ 聊天室模式（Agent 互相对话）、CrewAI ≈ 工作流模式（分配任务）**：这就像前端开发中的两种协作方式 —— Slack/飞书群聊（AutoGen，大家在一个频道里讨论）vs Jira 工单流（CrewAI，按流程分配任务）。群聊更灵活但可能跑题，工单更结构化但灵活性差。

- **LangGraph 是最灵活的，但也最复杂（类似自己写 Redux reducer）**：CrewAI 就像 Create React App（脚手架，开箱即用但定制空间有限），AutoGen 像 Next.js（有一定灵活性），而 LangGraph 就像从零搭建 React + Redux（完全自定义，但也需要自己处理所有细节）。

- **建议先精通一个框架（推荐 CrewAI），其他框架了解即可**：这就像前端的框架选择 —— 先精通 React，了解 Vue 和 Svelte 的思路即可。不需要同时精通所有框架，但理解不同的设计哲学能帮你做出更好的技术选型。

## 今日产出

写一份框架对比笔记（优缺点、适用场景、学习曲线）

## 复习问题

1. AutoGen 和 CrewAI 的设计哲学有什么不同？
2. LangGraph 和 CrewAI/AutoGen 的区别是什么？
3. 你会选择哪个框架？为什么？

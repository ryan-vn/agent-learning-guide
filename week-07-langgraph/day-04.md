---
title: LangGraph + Tool Calling
week: 7
day: 4
duration: 2小时
---

# LangGraph + Tool Calling

> 第 7 周 / Day 4 | 预计 2小时

## 学习目标

今天你将学习如何在 LangGraph 中集成工具调用（Tool Calling），实现一个完整的 ReAct Agent。LangGraph 提供了 `create_react_agent` 快捷方法，可以快速构建带工具使用能力的 Agent。你还将学习 Tool Node 的概念，并对比手写 ReAct 循环和 LangGraph 内置方案的差异。

## 学习内容

### 1. LangGraph 中的工具调用流程

在 LangGraph 中，Agent 的工具调用是一个标准的「两节点循环」：

```
START
  │
  ▼
┌──────────────┐     有工具调用      ┌──────────────┐
│   LLM 节点    │ ────────────────→  │  Tool 节点    │
│  (决策+回答)  │ ←──────────────── │ (执行工具)    │
└──────┬───────┘     工具执行结果     └──────────────┘
       │
       │ 无工具调用（直接回答）
       ▼
      END
```

LLM 节点调用模型，模型决定是直接回答还是调用工具。如果需要调用工具，请求被发送到 Tool 节点执行，执行结果再返回给 LLM 节点继续处理，直到模型决定直接回答为止。

### 2. 使用 create_react_agent 快速构建

`create_react_agent` 是 LangGraph 提供的脚手架方法，一行代码就能创建一个带工具能力的 ReAct Agent：

```python
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool
from langgraph.prebuilt import create_react_agent
from datetime import datetime

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0
)

# 定义工具
@tool
def get_current_time() -> str:
    """获取当前日期和时间"""
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@tool
def calculate(expression: str) -> str:
    """计算数学表达式。例如：2 + 3 * 4, 2 ** 10, sqrt(16)"""
    try:
        # 安全的数学计算
        import math
        allowed_names = {
            k: v for k, v in math.__dict__.items()
            if not k.startswith("_")
        }
        result = eval(expression, {"__builtins__": {}}, allowed_names)
        return str(result)
    except Exception as e:
        return f"计算错误: {e}"

@tool
def search_knowledge(query: str) -> str:
    """在知识库中搜索相关信息。

    Args:
        query: 搜索关键词或问题
    """
    # 实际项目中对接 RAG 系统
    return f"搜索「{query}」的结果：[知识库检索结果]"

@tool
def send_notification(message: str, recipient: str = "admin") -> str:
    """发送通知消息。

    Args:
        message: 通知内容
        recipient: 接收者（默认 admin）
    """
    return f"已向 {recipient} 发送通知：{message}"

# 创建 Agent（一行搞定！）
agent = create_react_agent(
    model=llm,
    tools=[get_current_time, calculate, search_knowledge, send_notification],
    prompt="你是一个有用的助手。回答问题时请先思考是否需要使用工具。"
)

# 运行
result = agent.invoke({
    "messages": [("user", "现在是几点？然后帮我算一下 123 * 456 等于多少")]
})

# 打印完整的对话过程
for msg in result["messages"]:
    role = msg.type
    content = msg.content if msg.content else ""

    if hasattr(msg, "tool_calls") and msg.tool_calls:
        for tc in msg.tool_calls:
            print(f"[{role}] 调用工具: {tc['name']}({tc['args']})")
    else:
        print(f"[{role}] {content}")
```

### 3. 手动实现 Tool Node（理解原理）

理解 `create_react_agent` 的底层实现，手写一个等价的工具调用循环：

```python
from langgraph.graph import StateGraph, START, END, MessagesState
from langgraph.prebuilt import ToolNode
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage

# 定义 State（使用内置的 MessagesState，自动处理消息列表）
class AgentState(MessagesState):
    pass

# 创建 Tool Node
tools = [get_current_time, calculate, search_knowledge, send_notification]
tool_node = ToolNode(tools)

# 定义 Agent 节点
def agent_node(state: AgentState):
    """调用 LLM，让它决定回答还是使用工具"""
    response = llm.bind_tools(tools).invoke(state["messages"])
    return {"messages": [response]}

# 定义路由函数
def should_use_tools(state: AgentState) -> str:
    """判断 LLM 是否决定使用工具"""
    last_message = state["messages"][-1]

    # 如果最后一条消息包含工具调用请求
    if hasattr(last_message, "tool_calls") and last_message.tool_calls:
        return "tools"
    else:
        return "end"

# 手动组装工作流
workflow = StateGraph(AgentState)

workflow.add_node("agent", agent_node)
workflow.add_node("tools", tool_node)

workflow.add_edge(START, "agent")
workflow.add_conditional_edges(
    "agent",
    should_use_tools,
    {"tools": "tools", "end": END}
)
workflow.add_edge("tools", "agent")  # 工具执行完回到 agent

manual_app = workflow.compile()

# 运行（效果和 create_react_agent 相同）
result = manual_app.invoke({
    "messages": [("user", "今天星期几？帮我算 2 的 10 次方")]
})
```

### 4. 工具调用的错误处理

当工具调用失败时，LangGraph 会将错误信息封装成 ToolMessage 返回给 LLM，让它决定如何处理：

```python
@tool
def unreliable_api(url: str) -> str:
    """调用一个可能失败的 API。

    Args:
        url: API 地址
    """
    import httpx
    from tenacity import retry, stop_after_attempt, wait_exponential

    @retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
    def _call():
        response = httpx.get(url, timeout=5)
        response.raise_for_status()
        return response.text

    try:
        return _call()
    except Exception as e:
        # 返回错误信息，让 LLM 决定下一步
        return f"API 调用失败（已重试 3 次）: {e}"
```

### 5. create_react_agent 与手写 ReAct 对比

| 维度 | create_react_agent | 手写 ReAct（Week 5） |
|------|-------------------|---------------------|
| 代码量 | 5-10 行 | 50-100 行 |
| 可定制性 | 中等（通过参数配置） | 高（完全控制） |
| 可视化 | 支持 Mermaid 图 | 需要自己实现 |
| 调试 | 内置消息追踪 | 需要自己加日志 |
| 扩展性 | 可嵌入更大的 LangGraph 图 | 独立运行 |

### 6. 在更大的工作流中嵌入 ReAct Agent

LangGraph 的强大之处在于：ReAct Agent 只是图中的一个节点，你可以将它嵌入到更复杂的工作流中：

```python
def supervisory_node(state: dict) -> dict:
    """主管节点：判断是否需要调用 Agent"""
    query = state["user_input"]
    if "查询" in query or "计算" in query or "搜索" in query:
        return {"needs_agent": True}
    return {"needs_agent": False}

def simple_answer(state: dict) -> dict:
    return {"final_answer": f"简单回答：关于「{state['user_input']}」的一般性回复"}

# 组合：简单问题直接回答，复杂问题交给 Agent
complex_workflow = StateGraph(dict)
complex_workflow.add_node("supervisor", supervisory_node)
complex_workflow.add_node("simple", simple_answer)
complex_workflow.add_node("agent", agent)  # 嵌入 ReAct Agent！

complex_workflow.add_edge(START, "supervisor")
complex_workflow.add_conditional_edges(
    "supervisor",
    lambda s: "agent" if s.get("needs_agent") else "simple",
    {"agent": "agent", "simple": "simple"}
)
complex_workflow.add_edge("simple", END)
complex_workflow.add_edge("agent", END)
```

## 动手任务

- [ ] 用 create_react_agent 构建一个带 4 个工具的 Agent
- [ ] 测试工具调用：确保 Agent 能正确选择和调用工具
- [ ] 手动实现等价的 Tool Node 循环，理解底层原理
- [ ] 对比 create_react_agent 和手写版本的输出差异
- [ ] 为一个工具添加错误处理和重试机制
- [ ] 将 ReAct Agent 嵌入到更大的工作流中
- [ ] 打印 Agent 的完整消息链路，分析工具选择是否合理

## 推荐资源

1. [LangGraph Prebuilt 组件文档](https://langchain-ai.github.io/langgraph/reference/prebuilt/)
2. [create_react_agent API](https://langchain-ai.github.io/langgraph/reference/prebuilt/#create_react_agent)
3. [LangGraph Tool Calling 教程](https://langchain-ai.github.io/langgraph/tutorials/multi_agent/agent_supervisor/)
4. [LangChain Tool 文档](https://python.langchain.com/docs/how_to/custom_tools/)

## 前端类比

- **create_react_agent 是 LangGraph 的「脚手架」，类似 create-react-app**：`npx create-react-app my-app` 一条命令就能创建一个 React 项目，但如果你需要自定义 webpack 配置、路由、状态管理等，就需要 eject 或使用 Vite 手动搭建。create_react_agent 也是一样 —— 快速上手，但复杂需求需要手写。

- **Tool Node 类似前端的 API 中间件层**：在 Express/FastAPI 中，你可能会写一个统一的 API 中间件来处理所有请求（鉴权、日志、限流）。Tool Node 就是 Agent 的「API 中间件」—— 统一接收所有工具调用请求，分发执行，然后返回结果。这样你只需要在一个地方处理错误、日志、限流。

- **LangGraph 的优势在于可视化和调试：你可以画出完整的执行图**：Redux DevTools 可以让你看到每个 action 的 dispatch 和 state 变化。LangGraph 同样可以导出 Mermaid 图，让你看到 Agent 在每个节点做了什么、走了哪条边、调用了哪个工具。这在调试复杂 Agent 工作流时非常有价值。

## 今日产出

用 create_react_agent 构建一个带多工具的 Agent

## 复习问题

1. create_react_agent 和你在 Week 5 手写的 ReAct 循环有什么区别？
2. Tool Node 的作用是什么？为什么需要单独一个节点？
3. LangGraph 的 Agent 如何处理工具调用失败？

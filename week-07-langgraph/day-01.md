---
title: LangGraph 核心概念
week: 7
day: 1
duration: 2-3小时
---

# LangGraph 核心概念

> 第 7 周 / Day 1 | 预计 2-3小时

## 学习目标

今天你将进入 LangGraph 的学习。LangGraph 是 LangChain 生态中用于构建 Agent 工作流的框架，它的核心思想是用「状态图（State Graph）」来编排 Agent 的行为。你将理解 State、Node、Edge 三大核心概念，并构建你的第一个线性工作流。

## 学习内容

### 1. 什么是 LangGraph？

LangGraph 是一个基于图（Graph）的工作流编排框架。它让你可以用节点（Node）和边（Edge）来定义 Agent 的执行流程，每个节点执行一个操作，每个边定义节点之间的跳转逻辑。

与 CrewAI 的区别：
- CrewAI：定义 Agent 角色和任务，框架自动编排流程（更高级、更简单）
- LangGraph：手动定义每个节点和跳转逻辑（更灵活、更底层）

```
CrewAI:  定义角色 → 定义任务 → 框架自动执行
LangGraph: 定义状态 → 定义节点 → 定义边 → 手动编排
```

### 2. State 定义（全局状态）

State 是整个工作流共享的数据对象，所有节点都能读取和更新它。LangGraph 使用 TypedDict 或 Pydantic 来定义 State 的结构。

```python
from typing import TypedDict, Annotated, List
from langgraph.graph import StateGraph, START, END

# 方式 1：TypedDict 定义 State
class AgentState(TypedDict):
    # 用户输入
    user_input: str
    # Agent 的思考过程
    reasoning: str
    # 工具调用结果
    tool_result: str
    # 最终回答
    final_answer: str
    # 消息历史
    messages: List[str]
```

State 的更新机制类似 Redux：每个节点返回 State 的部分更新，LangGraph 会自动合并到完整的 State 中。

### 3. Node（函数节点）

Node 是图中的执行单元，本质上就是一个 Python 函数。它接收当前的 State，执行一些操作，返回 State 的更新。

```python
def thinking_node(state: AgentState) -> dict:
    """思考节点：让 LLM 分析问题"""
    from langchain_openai import ChatOpenAI

    llm = ChatOpenAI(
        model="glm-4",
        api_key="your-key",
        base_url="https://open.bigmodel.cn/api/paas/v4"
    )

    response = llm.invoke(f"""
    分析以下用户问题，给出你的思考过程：
    {state["user_input"]}
    """)

    return {
        "reasoning": response.content,
        "messages": state.get("messages", []) + [
            f"[思考] {response.content}"
        ]
    }

def action_node(state: AgentState) -> dict:
    """行动节点：执行具体操作"""
    # 这里可以调用工具、查询数据库等
    result = f"已根据分析「{state['reasoning'][:50]}...」执行了操作"
    return {
        "tool_result": result,
        "messages": state.get("messages", []) + [f"[行动] {result}"]
    }

def answer_node(state: AgentState) -> dict:
    """回答节点：生成最终回答"""
    return {
        "final_answer": f"根据分析：{state['reasoning'][:100]}。操作结果：{state['tool_result']}"
    }
```

### 4. Edge（连接线）

Edge 定义节点之间的跳转关系。有三种主要的边：
- 普通边：A 执行完固定跳到 B
- 条件边：A 执行完根据条件跳到 B 或 C
- 入口/出口边：标记流程的起点和终点

```python
# 创建状态图
graph = StateGraph(AgentState)

# 添加节点
graph.add_node("thinking", thinking_node)
graph.add_node("action", action_node)
graph.add_node("answer", answer_node)

# 添加边（线性流程）
graph.add_edge(START, "thinking")       # 开始 → 思考
graph.add_edge("thinking", "action")    # 思考 → 行动
graph.add_edge("action", "answer")      # 行动 → 回答
graph.add_edge("answer", END)           # 回答 → 结束

# 编译图
app = graph.compile()
```

### 5. 运行工作流

```python
# 运行
result = app.invoke({
    "user_input": "什么是 LangGraph？它和 LangChain 什么关系？"
})

print("思考过程:", result["reasoning"])
print("操作结果:", result["tool_result"])
print("最终回答:", result["final_answer"])
print("消息历史:", result["messages"])
```

### 6. 可视化工作流

LangGraph 支持将工作流导出为 Mermaid 图或 PNG 图片，方便理解和调试：

```python
from IPython.display import Image, display

# 导出为图片（需要安装 pygraphviz 或 grandalf）
try:
    display(Image(app.get_graph().draw_mermaid_png()))
except Exception:
    # 打印 Mermaid 语法
    print(app.get_graph().draw_mermaid())
```

## 动手任务

- [ ] 安装 langgraph：`pip install langgraph`
- [ ] 用 TypedDict 定义一个包含 messages 和 current_step 的 State
- [ ] 实现 3 个简单节点（输入处理、LLM 调用、结果输出）
- [ ] 用 add_edge 组装一个线性工作流
- [ ] 运行工作流并打印完整的 State 变化过程
- [ ] 导出工作流的 Mermaid 图并截图保存
- [ ] 对比 LangGraph 和 CrewAI 的设计哲学差异

## 推荐资源

1. [LangGraph 官方入门教程](https://langchain-ai.github.io/langgraph/tutorials/get-started/intro/)
2. [LangGraph 高层概念](https://langchain-ai.github.io/langgraph/concepts/high_level/)
3. [LangGraph 低层 API](https://langchain-ai.github.io/langgraph/concepts/low_level/)
4. [LangGraph GitHub](https://github.com/langchain-ai/langgraph)

## 前端类比

- **LangGraph 约等于 React 的 useReducer + 状态机（XState）**：useReducer 也是定义一个 state 对象和一个 reducer 函数，每次 dispatch action 返回新的 state。LangGraph 的 Node 就像 reducer，接收当前 state 返回更新；Edge 就像 action 的 dispatch 路由。

- **State 就像全局 Store，所有 Node 共享**：类似 Redux 的 Store 或 React Context，所有节点都能访问和更新这个全局状态。这和 CrewAI 的 task context 类似，但更显式 —— 你可以清楚地看到每个节点更新了 State 的哪些字段。

- **Edge 约等于 React Router 的路由跳转**：`add_edge("A", "B")` 就像定义 `<Route path="/a" element={<A />} />`，决定了从 A 出来后去哪里。conditional_edges 更是像路由守卫，根据条件决定下一步去哪里。

## 今日产出

用 LangGraph 构建一个最简单的 3 节点线性工作流

## 复习问题

1. LangGraph 中的 State 和 React 的 State 有什么类似？
2. Node 和 Edge 分别对应图中的什么？
3. 为什么说 LangGraph 比 CrewAI 更灵活？

---
title: 条件分支 & 循环
week: 7
day: 3
duration: 2-3小时
---

# 条件分支 & 循环

> 第 7 周 / Day 3 | 预计 2-3小时

## 学习目标

前两天的线性工作流只能按固定顺序执行，但真实的 Agent 应用需要根据运行时的状态做决策。今天你将学习 LangGraph 的条件分支（conditional_edges）和循环模式，实现更智能的工作流 —— 比如根据用户意图路由到不同的 Agent，或者在 Agent 执行失败时自动重试。

## 学习内容

### 1. 条件分支 - add_conditional_edges

条件分支让工作流可以根据当前 State 的值决定下一步去哪个节点。这就像编程中的 if-else 语句。

```python
from langgraph.graph import StateGraph, START, END

def route_by_intent(state: AgentState) -> str:
    """路由函数：根据意图决定下一步"""
    user_input = state["user_input"]

    if "退款" in user_input or "退货" in user_input:
        return "refund_agent"
    elif "订单" in user_input or "物流" in user_input:
        return "order_agent"
    elif "人工" in user_input or "客服" in user_input:
        return "human_transfer"
    else:
        return "faq_agent"
```

### 2. 实现意图路由工作流

```python
from typing import TypedDict

class RouterState(TypedDict):
    user_input: str
    intent: str
    response: str

def detect_intent(state: RouterState) -> dict:
    """意图识别节点"""
    from langchain_openai import ChatOpenAI

    llm = ChatOpenAI(
        model="glm-4-flash",
        api_key="your-key",
        base_url="https://open.bigmodel.cn/api/paas/v4",
        temperature=0
    )

    response = llm.invoke(f"""
    判断以下用户消息的意图，只返回一个关键词：
    - refund：退款退货相关
    - order：订单物流相关
    - human：要求人工服务
    - faq：其他常见问题

    用户消息：{state["user_input"]}

    意图关键词：
    """)

    intent = response.content.strip().lower()
    return {"intent": intent}

def refund_handler(state: RouterState) -> dict:
    return {"response": f"[退款处理] 已收到您的退款请求，订单号核实中...（意图：{state['intent']}）"}

def order_handler(state: RouterState) -> dict:
    return {"response": f"[订单查询] 正在查询您的订单信息...（意图：{state['intent']}）"}

def faq_handler(state: RouterState) -> dict:
    return {"response": f"[FAQ 回答] 根据常见问题库为您解答...（意图：{state['intent']}）"}

def human_handler(state: RouterState) -> dict:
    return {"response": f"[人工转接] 正在为您转接人工客服，请稍候...（意图：{state['intent']}）"}

# 组装工作流
workflow = StateGraph(RouterState)

# 添加节点
workflow.add_node("detect_intent", detect_intent)
workflow.add_node("refund_agent", refund_handler)
workflow.add_node("order_agent", order_handler)
workflow.add_node("faq_agent", faq_handler)
workflow.add_node("human_transfer", human_handler)

# 添加边
workflow.add_edge(START, "detect_intent")

# 关键：条件分支！
workflow.add_conditional_edges(
    "detect_intent",          # 源节点
    route_by_intent,          # 路由函数（返回目标节点名称）
    {
        "refund_agent": "refund_agent",
        "order_agent": "order_agent",
        "faq_agent": "faq_agent",
        "human_transfer": "human_transfer"
    }
)

# 所有处理节点都走向结束
workflow.add_edge("refund_agent", END)
workflow.add_edge("order_agent", END)
workflow.add_edge("faq_agent", END)
workflow.add_edge("human_transfer", END)

app = workflow.compile()

# 测试不同意图
print(app.invoke({"user_input": "我要退款！"}))
print(app.invoke({"user_input": "我的订单到哪了？"}))
print(app.invoke({"user_input": "帮我转人工客服"}))
```

### 3. 循环模式 - Agent 重试机制

循环是 Agent 工作流中的关键模式。比如 Agent 调用工具失败了，需要重试；或者 Agent 的回答质量不够，需要重新生成。

```python
from typing import TypedDict, Literal
import operator

class RetryState(TypedDict):
    query: str
    attempts: int
    max_attempts: int
    result: str
    errors: list

def attempt_action(state: RetryState) -> dict:
    """尝试执行操作"""
    attempt = state.get("attempts", 0) + 1
    print(f"  第 {attempt} 次尝试...")

    # 模拟操作：前 2 次失败，第 3 次成功
    if attempt < 3:
        return {
            "attempts": attempt,
            "result": "",
            "errors": state.get("errors", []) + [
                f"第 {attempt} 次尝试失败：连接超时"
            ]
        }
    else:
        return {
            "attempts": attempt,
            "result": "操作成功完成！",
            "errors": state.get("errors", [])
        }

def should_retry(state: RetryState) -> Literal["retry", "done"]:
    """判断是否需要重试"""
    if state.get("result"):
        return "done"   # 成功，结束
    elif state.get("attempts", 0) >= state.get("max_attempts", 3):
        return "done"   # 达到最大重试次数，结束
    else:
        return "retry"  # 失败且未达上限，重试

# 组装带循环的工作流
retry_workflow = StateGraph(RetryState)
retry_workflow.add_node("attempt", attempt_action)

retry_workflow.add_edge(START, "attempt")
retry_workflow.add_conditional_edges(
    "attempt",
    should_retry,
    {
        "retry": "attempt",   # 回到自身，形成循环
        "done": END
    }
)

retry_app = retry_workflow.compile()

result = retry_app.invoke({
    "query": "获取用户数据",
    "attempts": 0,
    "max_attempts": 5,
    "result": "",
    "errors": []
})

print(f"最终结果: {result['result']}")
print(f"尝试次数: {result['attempts']}")
print(f"错误记录: {result['errors']}")
```

### 4. Human-in-the-Loop（人在回路）

Human-in-the-Loop 是 Agent 系统中的重要概念：在某些关键节点暂停执行，等待人类确认或补充信息后再继续。

```python
from typing import TypedDict

class ApprovalState(TypedDict):
    request: str
    plan: str
    approved: bool
    result: str

def generate_plan(state: ApprovalState) -> dict:
    """生成执行计划"""
    llm = ChatOpenAI(model="glm-4-flash", api_key="your-key",
                     base_url="https://open.bigmodel.cn/api/paas/v4")

    plan = llm.invoke(f"为以下请求制定执行计划：{state['request']}").content
    return {"plan": plan, "approved": False}

def check_approval(state: ApprovalState) -> str:
    """检查是否已批准"""
    return "execute" if state.get("approved") else "wait_approval"

def wait_for_approval(state: ApprovalState) -> dict:
    """等待人工批准（在实际应用中这里会暂停，等待用户输入）"""
    # 模拟人工审批：这里可以替换为 CLI 输入或 API 调用
    print(f"\n待审批计划：{state['plan'][:200]}...")
    user_input = input("是否批准执行？(y/n): ")
    return {"approved": user_input.strip().lower() == "y"}

def execute_plan(state: ApprovalState) -> dict:
    if state.get("approved"):
        return {"result": f"计划已执行：{state['plan'][:100]}..."}
    else:
        return {"result": "计划被拒绝，执行终止。"}

# 组装工作流
approval_workflow = StateGraph(ApprovalState)
approval_workflow.add_node("generate_plan", generate_plan)
approval_workflow.add_node("wait_approval", wait_for_approval)
approval_workflow.add_node("execute", execute_plan)

approval_workflow.add_edge(START, "generate_plan")
approval_workflow.add_edge("generate_plan", "wait_approval")

approval_workflow.add_conditional_edges(
    "wait_approval",
    check_approval,
    {
        "execute": "execute",
        "wait_approval": "wait_approval"  # 未批准则重新等待
    }
)
approval_workflow.add_edge("execute", END)

approval_app = approval_workflow.compile()
result = approval_app.invoke({
    "request": "创建一个新的 API 接口用于用户认证",
    "plan": "",
    "approved": False,
    "result": ""
})
```

### 5. 循环次数限制

防止 Agent 陷入无限循环非常重要：

```python
def should_retry(state: RetryState) -> str:
    attempts = state.get("attempts", 0)
    max_attempts = state.get("max_attempts", 3)

    # 关键安全措施：强制最大循环次数
    if attempts >= max_attempts:
        print(f"⚠️ 已达到最大重试次数 {max_attempts}，停止循环")
        return "done"
    if state.get("result"):
        return "done"
    return "retry"
```

## 动手任务

- [ ] 实现 add_conditional_edges 的意图路由（至少 4 种意图分类）
- [ ] 实现 Agent 重试机制（最多 3 次重试，失败后优雅降级）
- [ ] 实现 Human-in-the-Loop 审批流程（CLI 交互确认）
- [ ] 测试边界情况：无意图匹配、连续失败、用户拒绝审批
- [ ] 确保所有循环都有最大次数限制
- [ ] 画出包含条件分支的工作流图（Mermaid）

## 推荐资源

1. [LangGraph 分支文档](https://langchain-ai.github.io/langgraph/how-tos/branching/)
2. [LangGraph Human-in-the-Loop](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/)
3. [LangGraph 循环模式示例](https://langchain-ai.github.io/langgraph/concepts/persistence/)

## 前端类比

- **conditional_edges 约等于 React Router 的路由守卫**：`beforeEnter` 守卫可以根据当前状态（如是否登录）决定跳转到登录页还是目标页。LangGraph 的 conditional_edges 做的事情完全一样 —— 根据当前 State 决定下一步去哪个 Node。

- **循环 + 最大次数约等于前端的 retry(3).catch() 模式**：很多 HTTP 请求库支持自动重试（如 axios-retry、SWR 的 retry 配置），都会设置最大重试次数。LangGraph 的循环模式需要你自己设置这个上限，否则就是无限递归。

- **Human-in-the-Loop 类似确认对话框**：关键操作前的确认对话框（`window.confirm('确定删除吗？')`）就是最简单的 Human-in-the-Loop。在 Agent 系统中，这更加重要 —— 因为 Agent 可能做出不可逆的操作（如发送邮件、删除数据），必须在执行前让人确认。

## 今日产出

实现一个带条件分支和重试循环的客服路由 Agent

## 复习问题

1. conditional_edges 和前端的路由守卫有什么类似？
2. 如何在 LangGraph 中实现最大循环次数限制？
3. Human-in-the-loop 为什么重要？什么场景需要？

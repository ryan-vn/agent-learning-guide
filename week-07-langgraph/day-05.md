---
title: 实战：智能客服路由系统
week: 7
day: 5
duration: 2-3小时
---

# 实战：智能客服路由系统

> 第 7 周 / Day 5 | 预计 2-3小时

## 学习目标

今天是第 7 周的综合实战日，也是 LangGraph 学习的收官之战。你将综合运用 LangGraph 状态机、条件分支、Tool Calling 和 RAG 知识，构建一个完整的智能客服路由系统。这个系统涵盖意图识别、FAQ 检索、人工转接等真实客服场景，是生产级 Agent 应用的典型范例。

## 学习内容

### 1. 系统架构设计

智能客服路由系统的完整架构：

```
用户消息
    │
    ▼
┌──────────────────┐
│   意图识别节点     │ ← LLM 判断用户意图
│  (intent_router)  │
└────────┬─────────┘
         │ conditional_edges
    ┌────┼────┬──────────┐
    ▼    ▼    ▼          ▼
┌──────┐┌──────┐┌──────┐┌──────────┐
│ FAQ  ││商品  ││退款  ││ 人工转接  │
│Agent ││查询  ││处理  ││(HITL)   │
│(RAG) ││Agent ││Agent ││          │
└──┬───┘└──┬───┘└──┬───┘└────┬─────┘
   │       │       │         │
   └───────┴───────┴────┬────┘
                        ▼
               ┌──────────────┐
               │  回答生成节点  │ ← 汇总结果
               └──────┬───────┘
                      ▼
                     END
```

### 2. 定义系统 State

```python
from typing import TypedDict, Literal, List, Optional
from langgraph.graph import StateGraph, START, END
from langchain_openai import ChatOpenAI

class CustomerServiceState(TypedDict):
    user_input: str              # 用户输入
    intent: str                  # 识别出的意图
    faq_answer: Optional[str]    # FAQ 回答
    product_info: Optional[str]  # 商品信息
    refund_result: Optional[str] # 退款结果
    human_transfer: Optional[bool]  # 是否转人工
    final_response: str          # 最终回复
    history: List[str]           # 对话历史
    confidence: float            # 意图识别置信度

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0.1
)
llm_fast = ChatOpenAI(
    model="glm-4-flash",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0
)
```

### 3. 实现意图识别节点

```python
def intent_router(state: CustomerServiceState) -> dict:
    """意图识别：判断用户问题属于哪个类别"""
    response = llm_fast.invoke(f"""
    你是一个客服意图分类器。请判断以下用户消息的意图类别。

    类别：
    - faq：常见问题（如营业时间、退换货政策、配送方式等）
    - product：商品相关（如商品信息、库存查询、价格咨询等）
    - refund：退款退货相关
    - complaint：投诉建议
    - human：明确要求人工客服（如「我要找人工」「转人工」等）
    - other：无法归类的其他问题

    用户消息：{state["user_input"]}

    请只返回类别关键词和一个 0-1 的置信度分数。
    格式：类别|置信度
    示例：faq|0.85
    """)

    text = response.content.strip()
    try:
        intent, confidence = text.split("|")
        confidence = float(confidence)
    except ValueError:
        intent = "faq"
        confidence = 0.5

    return {
        "intent": intent.strip().lower(),
        "confidence": confidence,
        "history": state.get("history", []) + [
            f"[意图识别] {intent} (置信度: {confidence})"
        ]
    }
```

### 4. 实现 FAQ Agent（基于 RAG 检索）

```python
def faq_agent(state: CustomerServiceState) -> dict:
    """FAQ Agent：从知识库检索常见问题答案"""
    # 实际项目中对接 RAG 系统（Week 3-4 的成果）
    # 这里模拟 RAG 检索
    faq_db = {
        "营业时间": "我们的营业时间是每天 9:00-21:00，节假日正常营业。",
        "配送方式": "我们支持顺丰、圆通、中通快递，一般 2-5 天送达。",
        "退换货政策": "收到商品 7 天内可无理由退换，需保持商品完好。",
        "支付方式": "支持微信支付、支付宝、银联卡、信用卡。",
        "会员权益": "注册即送 100 积分，消费 1 元积 1 分，积分可抵现。"
    }

    # 简单的关键词匹配检索
    best_match = ""
    best_score = 0
    for keyword, answer in faq_db.items():
        # 计算关键词和用户输入的重叠度
        score = len(set(keyword) & set(state["user_input"])) / len(keyword)
        if score > best_score:
            best_score = score
            best_match = answer

    answer = best_match if best_match else "抱歉，我暂时无法回答这个问题，已为您转接人工客服。"

    return {
        "faq_answer": answer,
        "history": state.get("history", []) + [
            f"[FAQ Agent] 检索到答案（匹配度: {best_score:.0%}）"
        ]
    }
```

### 5. 实现人工转接 Agent（Human-in-the-Loop）

```python
def human_transfer_handler(state: CustomerServiceState) -> dict:
    """人工转接处理"""
    return {
        "human_transfer": True,
        "history": state.get("history", []) + [
            f"[人工转接] 用户请求人工客服，已加入排队队列"
        ]
    }

def generate_human_response(state: CustomerServiceState) -> dict:
    """生成人工转接的回复"""
    response = llm.invoke(f"""
    用户要求转接人工客服。请生成一个礼貌的转接回复。

    用户消息：{state["user_input"]}

    要求：
    1. 表达歉意
    2. 告知排队情况
    3. 提供自助解决方案（如果有）
    """)

    return {
        "final_response": response.content,
        "history": state.get("history", []) + ["[回复生成] 生成人工转接回复"]
    }
```

### 6. 实现通用处理节点

```python
def product_agent(state: CustomerServiceState) -> dict:
    """商品查询 Agent"""
    response = llm_fast.invoke(f"""
    回答用户关于商品的问题。
    用户消息：{state["user_input"]}

    注意：如果不确定具体商品信息，建议用户查看商品详情页或咨询人工客服。
    """)
    return {
        "product_info": response.content,
        "history": state.get("history", []) + ["[商品 Agent] 已处理商品查询"]
    }

def refund_agent(state: CustomerServiceState) -> dict:
    """退款处理 Agent"""
    response = llm_fast.invoke(f"""
    处理用户的退款请求。
    用户消息：{state["user_input"]}

    退款流程：核实订单 -> 确认退款原因 -> 提交退款申请 -> 3-5 个工作日到账
    请给出具体的处理建议。
    """)
    return {
        "refund_result": response.content,
        "history": state.get("history", []) + ["[退款 Agent] 已处理退款请求"]
    }
```

### 7. 定义路由逻辑并组装完整工作流

```python
def route_by_intent(state: CustomerServiceState) -> str:
    """根据意图和置信度路由"""
    intent = state.get("intent", "faq")
    confidence = state.get("confidence", 0)

    # 置信度太低，走人工
    if confidence < 0.4:
        return "human"

    intent_map = {
        "faq": "faq_agent",
        "product": "product_agent",
        "refund": "refund_agent",
        "complaint": "human",        # 投诉走人工
        "human": "human",
        "other": "faq_agent"         # 其他走 FAQ
    }
    return intent_map.get(intent, "faq_agent")

def generate_final_response(state: CustomerServiceState) -> dict:
    """汇总各 Agent 的结果，生成最终回复"""
    intent = state.get("intent", "faq")

    if state.get("human_transfer"):
        response_text = "正在为您转接人工客服，预计等待时间 3 分钟。"
    elif intent == "faq" and state.get("faq_answer"):
        response_text = state["faq_answer"]
    elif intent == "product" and state.get("product_info"):
        response_text = state["product_info"]
    elif intent == "refund" and state.get("refund_result"):
        response_text = state["refund_result"]
    else:
        response_text = "抱歉，我暂时无法处理您的问题，请稍后再试或转接人工客服。"

    return {
        "final_response": response_text,
        "history": state.get("history", []) + ["[完成] 已生成最终回复"]
    }

# === 组装完整工作流 ===
workflow = StateGraph(CustomerServiceState)

# 添加所有节点
workflow.add_node("intent_router", intent_router)
workflow.add_node("faq_agent", faq_agent)
workflow.add_node("product_agent", product_agent)
workflow.add_node("refund_agent", refund_agent)
workflow.add_node("human_transfer", human_transfer_handler)
workflow.add_node("generate_response", generate_final_response)
workflow.add_node("generate_human_response", generate_human_response)

# 入口：意图识别
workflow.add_edge(START, "intent_router")

# 意图路由（条件分支）
workflow.add_conditional_edges(
    "intent_router",
    route_by_intent,
    {
        "faq_agent": "faq_agent",
        "product_agent": "product_agent",
        "refund_agent": "refund_agent",
        "human": "human_transfer"
    }
)

# 各 Agent 处理完后汇总
workflow.add_edge("faq_agent", "generate_response")
workflow.add_edge("product_agent", "generate_response")
workflow.add_edge("refund_agent", "generate_response")
workflow.add_edge("human_transfer", "generate_human_response")

# 结束
workflow.add_edge("generate_response", END)
workflow.add_edge("generate_human_response", END)

# 编译
customer_service = workflow.compile()
```

### 8. 运行和测试

```python
# 测试不同场景
test_cases = [
    "你们的营业时间是什么？",           # FAQ
    "我想查询 iPhone 16 的价格",        # 商品
    "我要退款！订单号 12345",          # 退款
    "我要投诉！你们的服务太差了！",      # 投诉 -> 人工
    "帮我转人工客服",                   # 人工
]

for query in test_cases:
    print(f"\n{'='*50}")
    print(f"用户: {query}")
    result = customer_service.invoke({
        "user_input": query,
        "intent": "",
        "faq_answer": None,
        "product_info": None,
        "refund_result": None,
        "human_transfer": None,
        "final_response": "",
        "history": [],
        "confidence": 0.0
    })
    print(f"意图: {result['intent']} (置信度: {result['confidence']})")
    print(f"客服: {result['final_response']}")
    print("执行步骤:")
    for step in result["history"]:
        print(f"  - {step}")
```

### 9. 系统监控建议

生产环境中，Agent 系统的监控非常重要：

```python
import json
from datetime import datetime

def monitored_invoke(app, state: dict):
    """带监控的工作流调用"""
    start_time = datetime.now()

    result = app.invoke(state)

    # 记录执行日志
    log_entry = {
        "timestamp": start_time.isoformat(),
        "user_input": state["user_input"],
        "intent": result.get("intent"),
        "confidence": result.get("confidence"),
        "duration_ms": (datetime.now() - start_time).total_seconds() * 1000,
        "steps": len(result.get("history", [])),
        "transferred_to_human": result.get("human_transfer", False)
    }

    with open("cs_logs.jsonl", "a") as f:
        f.write(json.dumps(log_entry, ensure_ascii=False) + "\n")

    return result
```

## 动手任务

- [ ] 完成系统 State 设计和意图识别节点
- [ ] 实现 FAQ Agent（可对接 Week 3-4 的 RAG 系统）
- [ ] 实现人工转接的 Human-in-the-Loop 流程
- [ ] 用 conditional_edges 组装完整的路由系统
- [ ] 测试 5 种以上的不同意图场景
- [ ] 添加执行日志记录（JSONL 格式）
- [ ] 画出完整的工作流 Mermaid 图
- [ ] 代码整理并上传 GitHub

## 推荐资源

1. 本周所有笔记和代码
2. [LangGraph 多 Agent Supervisor 教程](https://langchain-ai.github.io/langgraph/tutorials/multi_agent/agent_supervisor/)
3. [LangGraph Human-in-the-Loop](https://langchain-ai.github.io/langgraph/how-tos/human_in_the_loop/)
4. [LangGraph 条件边文档](https://langchain-ai.github.io/langgraph/how-tos/branching/)

## 前端类比

- **这个项目综合了 LangGraph + RAG + Tool Calling，是重点掌握的项目**：就像前端学习中你从 HTML/CSS → JavaScript → React → Redux → React Router，最终做一个全功能 SPA 一样。这个客服路由系统综合了前 7 周的所有核心知识，是你 Agent 开发能力的集中体现。

- **意图路由就像前端的页面路由（React Router）**：用户访问 `/products` 渲染商品页，访问 `/orders` 渲染订单页。客服系统也一样：用户说「退款」走退款 Agent，说「转人工」走人工转接。区别在于前端路由是静态的 URL 匹配，Agent 路由是动态的语义理解 —— 更智能但也更复杂。

- **客服路由是生产环境最常见的 Agent 场景之一**：几乎所有互联网公司都需要客服系统。传统的 IVR（按 1 查订单，按 2 查退款）正在被 AI 客服替代。学会这个系统，你就掌握了企业级 Agent 应用的核心模式。后续只需要替换底层的 LLM 和知识库，就能适配不同行业。

## 今日产出

一个完整的客服路由 Agent 系统，代码上传 GitHub

## 复习问题

1. 你的客服系统是如何做意图路由的？
2. Human-in-the-loop 在客服场景中为什么重要？
3. 如何监控这个系统的运行状态？

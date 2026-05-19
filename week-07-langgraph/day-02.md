---
title: LangGraph 线性工作流
week: 7
day: 2
duration: 2小时
---

# LangGraph 线性工作流

> 第 7 周 / Day 2 | 预计 2小时

## 学习目标

昨天你学习了 LangGraph 的核心概念（State、Node、Edge）。今天你将深入学习如何构建多步骤的线性工作流，理解 State 在节点之间的传递机制，并实现一个「文章生成」工作流（大纲 -> 初稿 -> 审校 -> 最终稿）。

## 学习内容

### 1. 线性工作流概述

线性工作流是最基本的工作流类型，步骤按固定顺序依次执行。它的流程图就像一条直线：

```
START → Node1 → Node2 → Node3 → ... → END
```

这种模式适用于任务步骤明确、没有分支的场景，如文章生成、数据处理 Pipeline 等。

### 2. 定义文章生成工作流的 State

```python
from typing import TypedDict, List
from langgraph.graph import StateGraph, START, END

class ArticleState(TypedDict):
    topic: str              # 文章主题
    outline: str            # 大纲
    first_draft: str        # 初稿
    review_feedback: str    # 审校反馈
    final_draft: str        # 最终稿
    history: List[str]      # 每步的输出记录
```

### 3. 实现大纲生成节点

```python
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0.7
)

def generate_outline(state: ArticleState) -> dict:
    """节点 1：生成文章大纲"""
    response = llm.invoke(f"""
    你是一个专业的技术文章编辑。请为以下主题生成一份详细的文章大纲。

    主题：{state["topic"]}

    要求：
    1. 包含 3-5 个主要章节
    2. 每个章节有 2-3 个小节
    3. 标注每个小节的关键要点

    请用 Markdown 格式输出。
    """)

    return {
        "outline": response.content,
        "history": [f"[大纲生成] {response.content[:100]}..."]
    }
```

### 4. 实现初稿撰写节点

```python
def write_first_draft(state: ArticleState) -> dict:
    """节点 2：根据大纲撰写初稿"""
    response = llm.invoke(f"""
    你是一个技术文章作者。请根据以下大纲撰写一篇完整的文章初稿。

    主题：{state["topic"]}

    大纲：
    {state["outline"]}

    要求：
    1. 每个章节至少 200 字
    2. 语言通俗易懂，适合前端工程师阅读
    3. 包含代码示例
    4. 段落之间过渡自然
    """)

    return {
        "first_draft": response.content,
        "history": state.get("history", []) + [
            f"[初稿撰写] 已生成 {len(response.content)} 字的初稿"
        ]
    }
```

### 5. 实现审校节点

```python
def review_draft(state: ArticleState) -> dict:
    """节点 3：审校初稿并给出反馈"""
    response = llm.invoke(f"""
    你是一个资深技术编辑。请审校以下文章初稿并给出具体改进建议。

    主题：{state["topic"]}
    初稿：
    {state["first_draft"][:2000]}

    审校维度：
    1. 内容准确性：技术内容是否正确？
    2. 逻辑连贯性：段落之间是否衔接流畅？
    3. 可读性：语言是否简洁明了？
    4. 完整性：是否有遗漏的重要内容？

    请输出具体的修改建议列表。
    """)

    return {
        "review_feedback": response.content,
        "history": state.get("history", []) + [
            f"[审校] 完成初稿审校，给出修改建议"
        ]
    }
```

### 6. 实现终稿生成节点

```python
def write_final_draft(state: ArticleState) -> dict:
    """节点 4：根据审校反馈生成最终稿"""
    response = llm.invoke(f"""
    你是一个技术文章作者。请根据审校反馈修改初稿，生成最终版本。

    主题：{state["topic"]}

    初稿：
    {state["first_draft"][:2000]}

    审校反馈：
    {state["review_feedback"]}

    要求：
    1. 逐条回应审校反馈中的修改建议
    2. 保持文章的整体风格一致
    3. 确保技术内容准确
    4. 语言流畅自然
    """)

    return {
        "final_draft": response.content,
        "history": state.get("history", []) + [
            f"[终稿] 已根据审校反馈完成最终版本"
        ]
    }
```

### 7. 组装并运行完整工作流

```python
# 创建状态图
workflow = StateGraph(ArticleState)

# 添加节点
workflow.add_node("generate_outline", generate_outline)
workflow.add_node("write_first_draft", write_first_draft)
workflow.add_node("review_draft", review_draft)
workflow.add_node("write_final_draft", write_final_draft)

# 添加边（线性流程）
workflow.add_edge(START, "generate_outline")
workflow.add_edge("generate_outline", "write_first_draft")
workflow.add_edge("write_first_draft", "review_draft")
workflow.add_edge("review_draft", "write_final_draft")
workflow.add_edge("write_final_draft", END)

# 编译
app = workflow.compile()

# 运行
result = app.invoke({
    "topic": "LangGraph 入门指南：从零构建你的第一个 Agent 工作流",
    "outline": "",
    "first_draft": "",
    "review_feedback": "",
    "final_draft": "",
    "history": []
})

# 打印结果
print("=== 文章生成工作流完成 ===")
for step in result["history"]:
    print(f"  {step}")
print(f"\n=== 最终稿 ===\n{result['final_draft']}")
```

### 8. State 更新机制的深入理解

关键点：LangGraph 要求 Node 函数返回 State 的部分更新，而不是完整的 State。

```python
# 正确：只返回需要更新的字段
def my_node(state: MyState) -> dict:
    return {"field_a": "new_value"}  # 只更新 field_a

# 错误：返回完整 State（可能导致数据丢失）
def my_node_wrong(state: MyState) -> dict:
    return {
        "field_a": "new_value",
        # 如果漏了其他字段，它们可能被设为默认值
    }
```

这和 Redux 的 reducer 模式一致：`return { ...state, field_a: "new_value" }`，只更新需要改变的部分。

## 动手任务

- [ ] 定义 ArticleState，包含 topic、outline、first_draft、review_feedback、final_draft
- [ ] 实现 4 个节点函数（大纲、初稿、审校、终稿），每个节点调用 LLM
- [ ] 用 add_edge 组装线性工作流
- [ ] 运行工作流，生成一篇完整的技术文章
- [ ] 打印每步的 history，观察 State 的变化
- [ ] 尝试修改某个节点的 temperature 参数，观察输出差异
- [ ] 导出 Mermaid 图并理解节点之间的关系

## 推荐资源

1. [LangGraph 低层 API 文档](https://langchain-ai.github.io/langgraph/concepts/low_level/)
2. [LangGraph State 概念](https://langchain-ai.github.io/langgraph/concepts/low_level/#state)
3. [LangGraph Edges 文档](https://langchain-ai.github.io/langgraph/concepts/low_level/#edges)

## 前端类比

- **线性工作流约等于 GitLab CI/CD Pipeline**：`.gitlab-ci.yml` 中定义的 stages（build -> test -> deploy）就是线性工作流。每个 stage 的输出（如 build 的产物）作为下一个 stage 的输入。LangGraph 的 Node 之间的关系和 CI/CD Pipeline 的 stage 依赖一模一样。

- **State 更新类似 Redux 的 reducer：返回新的 state，不直接修改**：Redux 的黄金法则「Never mutate state」在 LangGraph 中同样适用。每个 Node 返回的是 State 的部分更新（类似 `return { ...state, field: newValue }`），LangGraph 自动做合并。这保证了状态变更的可追溯性。

- **history 字段类似前端的操作日志（Audit Log）**：很多前端应用会记录用户的操作历史（如 Redux DevTools），方便 debug 和回溯。在 LangGraph 中维护一个 history 列表，记录每个节点的关键输出，对调试和理解工作流的执行过程非常有帮助。

## 今日产出

实现一个 4 步线性工作流，每步有不同的 LLM 调用

## 复习问题

1. State 在 Node 之间是如何传递的？
2. 为什么 LangGraph 要求 Node 函数返回 State 的部分更新？
3. 线性工作流和 CrewAI 的 Sequential Process 有什么区别？

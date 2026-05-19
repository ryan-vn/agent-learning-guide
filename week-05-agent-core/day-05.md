---
title: 实战：研究助手 Agent
week: 5
day: 5
duration: 2-3小时
---

# 实战：研究助手 Agent

> 第 5 周 / Day 5 | 预计 2-3小时

## 学习目标

今天是第 5 周的综合实战日。你将整合前 5 周的所有知识（LLM API、LangChain、RAG、Agent、Tool Calling、Memory），构建一个功能完整的研究助手 Agent。这个 Agent 能根据用户的研究问题，自主决定使用 Web 搜索、文档检索、计算器、代码执行等工具来完成研究任务。

## 学习内容

### 1. 项目架构设计

研究助手 Agent 的整体架构：

```
用户输入
    │
    ▼
┌──────────────┐
│   Agent 核心  │ ← ReAct 循环（思考 -> 行动 -> 观察）
│  (LLM 决策)  │
└──────┬───────┘
       │ 根据问题类型自主选择工具
       ▼
┌──────────────────────────┐
│        工具集             │
│  - web_search: Web 搜索   │
│  - doc_search: 文档检索    │
│  - calculator: 计算器      │
│  - code_execute: 代码执行  │
│  - save_note: 保存笔记     │
└──────────────────────────┘
       │
       ▼
┌──────────────┐
│  Memory 系统  │ ← 短期对话记忆 + 研究笔记
└──────────────┘
```

### 2. 实现工具集

为研究助手准备一套完整的工具：

```python
from langchain_core.tools import tool
from datetime import datetime
import subprocess
import json

@tool
def web_search(query: str) -> str:
    """搜索互联网获取最新信息和研究资料。
    
    当需要查找最新的技术文档、论文、新闻、统计数据时使用。
    
    Args:
        query: 搜索关键词
    """
    # 实际项目中对接搜索 API（如 SerpAPI、Bing Search API）
    # 这里用模拟数据演示
    return f"搜索「{query}」的结果：[模拟搜索结果 1], [模拟搜索结果 2]"

@tool
def doc_search(query: str, collection: str = "default") -> str:
    """在本地知识库中检索相关文档内容。
    
    当需要查找已有的研究笔记、技术文档、学习资料时使用。
    
    Args:
        query: 检索关键词
        collection: 文档集合名称
    """
    # 对接 RAG 系统（第 3-4 周的成果）
    return f"从知识库「{collection}」中检索「{query}」的相关内容：[模拟检索结果]"

@tool
def calculator(expression: str) -> str:
    """计算数学表达式。
    
    当需要进行数值计算、统计分析时使用。
    
    Args:
        expression: 数学表达式，如 "2 ** 10" 或 "3.14 * 15 ** 2"
    """
    try:
        # 使用安全的 eval
        allowed = set("0123456789+-*/().,% ")
        if not all(c in allowed for c in expression):
            return "错误：包含不允许的字符"
        result = eval(expression)
        return str(result)
    except Exception as e:
        return f"计算错误: {str(e)}"

@tool
def execute_python(code: str) -> str:
    """执行 Python 代码并返回输出结果。
    
    当需要进行数据处理、生成图表、运行算法时使用。
    注意：代码执行有超时限制（10秒）。
    
    Args:
        code: 要执行的 Python 代码
    """
    try:
        result = subprocess.run(
            ["python3", "-c", code],
            capture_output=True, text=True, timeout=10
        )
        output = result.stdout.strip()
        error = result.stderr.strip()
        return output if output else f"错误: {error}"
    except subprocess.TimeoutExpired:
        return "错误：代码执行超时（10秒限制）"

@tool
def save_research_note(topic: str, content: str) -> str:
    """保存研究笔记到本地文件。
    
    当需要记录研究发现、整理研究结果时使用。
    
    Args:
        topic: 笔记主题/标题
        content: 笔记内容（Markdown 格式）
    """
    filename = f"notes/{topic.replace(' ', '_')}_{datetime.now().strftime('%Y%m%d')}.md"
    from pathlib import Path
    Path("notes").mkdir(exist_ok=True)
    Path(filename).write_text(f"# {topic}\n\n{content}\n", encoding="utf-8")
    return f"笔记已保存到 {filename}"

tools = [web_search, doc_search, calculator, execute_python, save_research_note]
```

### 3. 构建 ReAct Agent

使用 LangGraph 的 create_react_agent 构建完整的研究助手：

```python
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0.1
)

SYSTEM_PROMPT = """你是一个专业的研究助手。你的任务是通过搜索、检索和分析来帮助用户完成研究任务。

工作流程：
1. 理解用户的研究问题
2. 自主决定需要使用哪些工具来获取信息
3. 分析收集到的信息
4. 整理研究结果
5. 将重要发现保存为笔记

原则：
- 先搜索/检索，不要凭空编造
- 信息要有来源，标注出处
- 分析要客观，呈现不同观点
- 重要发现要保存笔记
"""

# 创建 Agent
agent = create_react_agent(
    llm,
    tools,
    prompt=SYSTEM_PROMPT
)

# 测试
result = agent.invoke({
    "messages": [("user", "帮我研究一下 Python Agent 开发的主流框架，对比它们的优缺点")]
})

for msg in result["messages"]:
    print(f"[{msg.type}] {msg.content}")
```

### 4. 测试并记录 Agent 的推理链路

观察 Agent 在不同场景下的推理过程：
- 简单问答：Agent 是否直接回答还是不必要地调用工具？
- 复杂研究：Agent 是否能正确规划研究步骤？
- 工具选择：Agent 是否选择了正确的工具？
- 错误处理：工具返回错误时 Agent 如何应对？

```python
# 添加推理日志
import json

def log_agent_trace(result):
    """记录 Agent 的完整推理链路"""
    trace = []
    for msg in result["messages"]:
        entry = {"role": msg.type, "content": msg.content}
        if hasattr(msg, "tool_calls") and msg.tool_calls:
            entry["tool_calls"] = [
                {"name": tc["name"], "args": tc["args"]}
                for tc in msg.tool_calls
            ]
        trace.append(entry)
    
    with open("agent_trace.jsonl", "a") as f:
        f.write(json.dumps(trace, ensure_ascii=False) + "\n")
```

## 动手任务

- [ ] 设计研究助手的项目架构和工具集
- [ ] 实现 5 个工具（Web 搜索、文档检索、计算器、代码执行、保存笔记）
- [ ] 使用 create_react_agent 构建完整的 ReAct Agent
- [ ] 测试至少 5 个不同场景的研究问题
- [ ] 记录 Agent 的推理链路，分析决策正确性
- [ ] 设置 max_iterations 防止死循环
- [ ] 代码上传 GitHub

## 推荐资源

1. 本周所有笔记和代码
2. [LangChain Agents 官方教程](https://python.langchain.com/docs/tutorials/agents/)

## 前端类比

- **这个项目综合了前 5 周的所有知识，是阶段性的里程碑**：就像前端学习中，你从 HTML/CSS -> JavaScript -> React -> 状态管理 -> 路由，最终做一个全功能 SPA 一样。这个研究助手 Agent 就是你的第一个"全功能 AI 应用"。

- **Agent 的推理过程就像看一个开发者的 debug 过程**：先看报错信息（观察），然后猜测可能的原因（思考），查文档/搜 Stack Overflow（行动），再看结果（观察），直到问题解决（回答）。ReAct 循环模拟的就是这个过程。

- **注意设置 max_iterations 防止 Agent 死循环**：这就像前端防抖/节流或者递归的终止条件。没有终止条件的循环会导致无限执行，Agent 也一样 —— 如果它一直在工具之间跳转不收敛，就会浪费 Token 甚至卡死。

## 今日产出

一个功能完整的研究助手 Agent（CLI 版），代码上传 GitHub

## 复习问题

1. 你的研究助手是如何决定使用哪个工具的？
2. 你观察到了哪些 Agent 决策错误的情况？
3. ReAct 循环中如何防止 Agent 无限循环？

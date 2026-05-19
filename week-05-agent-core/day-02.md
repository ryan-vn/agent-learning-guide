---
title: Tool Calling & Function Calling 深入
week: 5
day: 2
duration: 2-3小时
---

# Tool Calling & Function Calling 深入

> 第 5 周 / Day 2 | 预计 2-3小时

## 学习目标

今天深入掌握 Tool Calling 和 Function Calling 的机制。你将复习第一周学过的 Function Calling 基础，学习 LangChain 的 Tool 抽象层，使用 @tool 装饰器定义自定义工具，并理解 Agent 如何根据用户意图自动选择合适的工具。

## 学习内容

### 1. 复习 Function Calling

Function Calling 是大模型的一项核心能力，允许模型在生成回复时"调用"一个预定义的函数。流程如下：

1. 开发者在请求中定义可用的函数（名称、描述、参数 JSON Schema）
2. 模型根据用户的输入，决定是否需要调用某个函数
3. 如果需要，模型返回函数名和参数（而不是直接回答）
4. 开发者执行函数，将结果返回给模型
5. 模型根据函数结果生成最终回复

```python
# 智谱 API Function Calling 示例
import httpx
import json

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的天气信息",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "城市名称"
                    }
                },
                "required": ["city"]
            }
        }
    }
]

response = httpx.post(
    "https://open.bigmodel.cn/api/paas/v4/chat/completions",
    headers={"Authorization": f"Bearer {API_KEY}"},
    json={
        "model": "glm-4",
        "messages": [{"role": "user", "content": "北京今天天气怎么样？"}],
        "tools": tools
    }
)

# 模型会返回 tool_calls 而不是直接回答
result = response.json()
if result["choices"][0]["message"].get("tool_calls"):
    tool_call = result["choices"][0]["message"]["tool_calls"][0]
    print(f"调用函数: {tool_call['function']['name']}")
    print(f"参数: {tool_call['function']['arguments']}")
```

### 2. 学习 LangChain 的 Tool 抽象层

LangChain 提供了统一的 Tool 抽象，让你可以像定义函数一样定义工具，然后让 Agent 自动使用它们。LangChain 的 Tool 抽象封装了函数定义、参数校验和执行逻辑。

```python
from langchain_core.tools import tool

@tool
def get_weather(city: str) -> str:
    """获取指定城市的天气信息。
    
    Args:
        city: 城市名称，如"北京"、"上海"
    
    Returns:
        天气信息字符串
    """
    # 实际项目中这里调用真实天气 API
    weather_data = {
        "北京": "晴天，25°C，湿度40%",
        "上海": "多云，28°C，湿度65%",
    }
    return weather_data.get(city, f"未找到{city}的天气数据")

# 查看工具的 schema（自动从函数签名和 docstring 生成）
print(get_weather.name)    # "get_weather"
print(get_weather.description)  # "获取指定城市的天气信息。..."
print(get_weather.args_schema.model_json_schema())
```

### 3. 使用 @tool 装饰器定义自定义工具

@tool 装饰器会自动将 Python 函数转换为 LangChain Tool。它会从函数签名中提取参数类型，从 docstring 中提取工具描述。这和 TypeScript 的装饰器模式非常类似。

```python
from langchain_core.tools import tool

@tool
def calculator(expression: str) -> str:
    """计算数学表达式的结果。
    
    Args:
        expression: 数学表达式，如 "2 + 3 * 4"
    
    Returns:
        计算结果字符串
    """
    try:
        result = eval(expression)  # 生产环境请用安全的表达式解析器
        return str(result)
    except Exception as e:
        return f"计算错误: {str(e)}"

@tool  
def get_current_time() -> str:
    """获取当前时间。当用户询问时间相关问题时使用此工具。"""
    from datetime import datetime
    return datetime.now().strftime("%Y-%m-%d %H:%M:%S")

@tool
def search_knowledge(query: str) -> str:
    """搜索知识库中的相关内容。
    
    Args:
        query: 搜索关键词
    """
    # 这里可以对接 RAG 系统
    return f"搜索结果: 关于「{query}」的相关知识..."

tools = [get_weather, calculator, get_current_time, search_knowledge]
```

### 4. 理解 Agent 如何决定调用哪个工具

Agent 的工具选择决策过程完全由大模型完成。当你把工具列表传给 Agent 时，模型会根据：
- 用户的输入（问题内容）
- 每个工具的名称和描述（description）
- 工具的参数定义

来决定是否需要调用工具，以及调用哪个工具。这就是为什么**工具的 description 写得好不好直接影响 Agent 的决策质量**。

```python
from langchain_openai import ChatOpenAI
from langgraph.prebuilt import create_react_agent

# 使用智谱 GLM（兼容 OpenAI 接口）
llm = ChatOpenAI(
    model="glm-4",
    api_key="your-api-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

# 创建带工具的 Agent
agent = create_react_agent(llm, tools)

# 测试
result = agent.invoke({"messages": [("user", "北京和上海的天气哪个更好？")]})
print(result)
```

## 动手任务

- [ ] 复习第 1 周 Function Calling 的代码实现
- [ ] 学习 LangChain Tool 文档，理解 Tool 抽象层设计
- [ ] 使用 @tool 装饰器定义 3 个自定义工具（天气查询、计算器、时间查询）
- [ ] 将工具接入 Agent，测试不同问题下的工具调用效果
- [ ] 对比不同 description 写法对工具选择的影响

## 推荐资源

1. [LangChain Tools 官方文档](https://python.langchain.com/docs/modules/tools/)
2. [LangChain Custom Tools 指南](https://python.langchain.com/docs/how_to/custom_tools/)

## 前端类比

- **Tool 定义就像前端 API 接口文档**：名称（路径）、描述（接口说明）、参数（请求 body schema）。当你在写 API 文档时，越清晰的描述越能让调用者正确使用，同理，越清晰的工具描述越能让 Agent 正确选择工具。

- **Agent 选择工具的过程就像路由匹配**：想象你的前端应用有一个路由系统，用户的输入就是 URL，工具就是不同的页面/组件。Agent 根据用户意图（URL）匹配最合适的工具（路由）。不同的是，Agent 的匹配是"语义匹配"而非"精确匹配"。

- **好的工具描述（description）至关重要，Agent 根据描述做决策**：这就像 React 组件的 JSDoc 注释 —— 如果注释不清楚，其他开发者（或 AI）就不知道这个组件该在什么场景下使用。写好 description 是 Agent 开发中最容易被忽视但又最重要的技能之一。

## 今日产出

定义 3 个自定义工具（天气查询、计算器、时间查询）并接入 Agent

## 复习问题

1. @tool 装饰器和你在第 3 周学的 Python 装饰器有什么关系？
2. Agent 如何决定调用哪个工具？这个决策过程是谁做的？
3. 如果工具调用失败，Agent 会怎样？

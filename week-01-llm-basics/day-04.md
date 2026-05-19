---
title: 流式输出 & Function Calling
week: 1
day: 4
duration: 2-3小时
---

# 流式输出 & Function Calling

> 第 1 周 / Day 4 | 预计 2-3小时

## 学习目标

今天你将学习两个非常重要的进阶能力：流式输出（SSE）让模型回复逐字显示，以及 Function Calling 让模型能够「调用函数」——这是 Agent 开发的基础。这两个能力是将 LLM 集成到实际产品中的必备技能。

## 学习内容

### 1. 实现智谱 API 的流式输出（SSE）

普通的 API 调用需要等模型生成完毕才返回全部内容，如果回答很长，用户需要等很久。流式输出（Streaming）让模型每生成一小段文字就立即返回，实现「打字机效果」。

后端实现流式输出：

```python
import httpx
import os
import json
from dotenv import load_dotenv

load_dotenv()

url = "https://open.bigmodel.cn/api/paas/v4/chat/completions"
headers = {
    "Authorization": f"Bearer {os.getenv('ZHIPU_API_KEY')}",
    "Content-Type": "application/json"
}
data = {
    "model": "glm-4-flash",
    "messages": [
        {"role": "user", "content": "用200字介绍 Python 的优势"}
    ],
    "stream": True  # 开启流式输出
}

with httpx.stream("POST", url, headers=headers, json=data, timeout=30) as response:
    for line in response.iter_lines():
        if line.startswith("data: "):
            chunk = line[6:]  # 去掉 "data: " 前缀
            if chunk == "[DONE]":
                break
            try:
                result = json.loads(chunk)
                delta = result["choices"][0]["delta"]
                if "content" in delta:
                    print(delta["content"], end="", flush=True)
            except json.JSONDecodeError:
                pass
```

**SSE（Server-Sent Events）数据格式：**
```
data: {"choices":[{"delta":{"content":"你"},"index":0}]}

data: {"choices":[{"delta":{"content":"好"},"index":0}]}

data: [DONE]
```

每行以 `data: ` 开头，最后一行是 `data: [DONE]`。你需要逐行解析 JSON，提取 `delta.content` 中的增量文本。

**为什么要用流式？**
- 用户体验好：不用干等，内容逐步显示
- 感知速度更快：用户看到第一个字就开始阅读
- 类似 ChatGPT 的交互体验

### 2. 理解 Function Calling 的概念

Function Calling 是 LLM 最强大的能力之一：模型不仅能生成文本，还能「决定调用哪个函数」并返回函数参数。

**核心概念：** 你提前定义好一组函数（工具），告诉模型这些函数的名称、功能描述和参数格式。当用户的问题需要调用某个函数时，模型不会直接回答，而是返回一个「函数调用请求」，包含函数名和参数。你的代码执行这个函数，把结果返回给模型，模型再基于结果生成最终回答。

**执行流程：**
```
用户提问 -> 模型判断需要调用函数 -> 模型返回函数名+参数
-> 你的代码执行函数 -> 获得结果
-> 把结果发回模型 -> 模型生成最终回答
```

这就像一个智能客服：用户问「明天北京天气怎么样」，客服（模型）不会自己知道天气，但它知道要调用天气查询工具，获取结果后再回答用户。

### 3. 学习 tools 参数格式

tools 参数是一个数组，每个工具的定义包含：

```python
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
                        "description": "城市名称，如：北京、上海"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "温度单位"
                    }
                },
                "required": ["city"]
            }
        }
    }
]
```

**parameters 使用 JSON Schema 格式**——这和 TypeScript 的类型定义思路一致：定义字段名、类型、是否必填、枚举值等。前端同学看到 `properties`、`type`、`required`、`enum` 一定会觉得很眼熟。

### 4. 实现一个 Function Calling 示例

```python
import httpx
import os
import json
from dotenv import load_dotenv

load_dotenv()

# 定义工具
tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "获取指定城市的当前天气",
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

# 模拟天气查询函数
def get_weather(city: str) -> str:
    # 实际项目中这里调用真实天气 API
    weather_data = {
        "北京": "晴天，25°C，空气质量良好",
        "上海": "多云，28°C，有阵雨",
        "深圳": "阴天，30°C，湿度较高"
    }
    return weather_data.get(city, f"{city}的天气数据暂不可用")

# 发送请求
url = "https://open.bigmodel.cn/api/paas/v4/chat/completions"
headers = {
    "Authorization": f"Bearer {os.getenv('ZHIPU_API_KEY')}",
    "Content-Type": "application/json"
}
data = {
    "model": "glm-4-flash",
    "messages": [
        {"role": "user", "content": "北京今天天气怎么样？"}
    ],
    "tools": tools
}

response = httpx.post(url, headers=headers, json=data, timeout=30)
result = response.json()

# 检查模型是否决定调用函数
choice = result["choices"][0]
if choice.get("finish_reason") == "tool_calls":
    tool_call = choice["message"]["tool_calls"][0]
    func_name = tool_call["function"]["name"]
    func_args = json.loads(tool_call["function"]["arguments"])

    print(f"模型请求调用函数: {func_name}")
    print(f"函数参数: {func_args}")

    # 执行函数
    func_result = get_weather(func_args["city"])
    print(f"函数返回结果: {func_result}")

    # 把函数结果发回模型
    data["messages"].append(choice["message"])  # 添加模型的函数调用消息
    data["messages"].append({
        "role": "tool",
        "tool_call_id": tool_call["id"],
        "content": func_result
    })

    response2 = httpx.post(url, headers=headers, json=data, timeout=30)
    final_result = response2.json()
    print(f"\n最终回答: {final_result['choices'][0]['message']['content']}")
else:
    print(f"直接回答: {choice['message']['content']}")
```

## 动手任务

- [ ] 实现流式输出的命令行聊天（打字机效果）
- [ ] 实现 Function Calling 天气查询示例
- [ ] 增加第二个工具（如计算器），观察模型如何选择工具
- [ ] 测试不同问题：有时模型选择调用函数，有时直接回答——分析触发条件

## 推荐资源

1. [智谱流式文档](https://open.bigmodel.cn/dev/api#chatglm-4) - 官方流式输出接口说明
2. [智谱 Function Calling 文档](https://open.bigmodel.cn/dev/api#function-call) - 官方 Function Calling 说明

## 前端类比

- **SSE（Server-Sent Events）在前端经常用来做实时推送**：比如股票行情推送、在线协作的实时编辑、聊天消息推送。在前端，你用 `new EventSource(url)` 或 `fetch` + `ReadableStream` 来接收 SSE 流。在 LLM 场景下，SSE 让模型的输出「一段一段」地推送到前端，实现打字机效果——和 ChatGPT 的交互体验完全一致。
- **Function Calling 类似前端的 RPC（远程过程调用）**：模型不直接执行操作，而是返回「函数名 + 参数」，你的代码负责执行函数并返回结果。这就像前端调用后端 API：你发一个请求 `{ action: "getWeather", city: "北京" }`，后端执行查询，返回结果。区别在于：在 Function Calling 中，是 LLM 自动决定调用哪个函数。
- **parameters 的 JSON Schema 格式和 TS 类型定义思路一致**：`properties` 类似 `interface` 的字段定义，`type` 对应 TypeScript 类型，`required` 对应必填字段，`enum` 对应联合类型。如果你熟悉 TypeScript 的类型系统，JSON Schema 会非常容易理解。

## 今日产出

实现一个流式输出的命令行聊天 + 一个 Function Calling 天气查询示例

## 复习问题

1. 流式输出和普通输出有什么区别？为什么要用流式？
2. Function Calling 的执行流程是怎样的？
3. tools 中的 parameters 是什么格式？和 JSON Schema 有关系吗？

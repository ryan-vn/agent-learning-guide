---
title: Agent 核心概念 & ReAct 框架
week: 5
day: 1
duration: 2-3小时
---

# Agent 核心概念 & ReAct 框架

> 第 5 周 / Day 1 | 预计 2-3小时

## 学习目标

今天我们将正式进入 Agent 开发的核心领域。你将理解 Agent 和 Chain 的本质区别，掌握 ReAct（Reasoning + Acting）框架的核心思想，并用 Python 手写一个简单的 ReAct 循环，为后续的工具调用和多 Agent 协作打下坚实基础。

## 学习内容

### 1. 深入理解 Agent 是什么

Agent（智能体）是指能够自主感知环境、做出决策并执行行动的系统。和之前学的 Chain 不同，Chain 是一个固定的处理管道（输入 -> 处理 -> 输出），而 Agent 具备自主决策能力，可以根据不同情况选择不同的行动路径。

Agent 的核心循环是：**感知 -> 思考 -> 行动 -> 观察**。这个循环会一直持续，直到 Agent 认为任务完成。例如，当用户问"北京今天天气怎么样"时，Agent 会：
1. **感知**：理解用户想查询天气
2. **思考**：我需要调用天气查询工具
3. **行动**：调用天气 API 获取数据
4. **观察**：得到结果"北京今天晴，25度"
5. 再次**思考**：我有足够的信息回答用户了
6. **行动**：生成最终回复

```python
# Agent 循环的伪代码
class Agent:
    def run(self, user_input):
        messages = [{"role": "user", "content": user_input}]
        
        while not self.is_finished(messages):
            # 思考：让 LLM 决定下一步
            response = self.llm.predict(messages)
            
            if response.has_tool_call:
                # 行动：执行工具
                result = self.execute_tool(response.tool_call)
                messages.append({"role": "tool", "content": result})
            else:
                # 任务完成，返回最终回答
                return response.content
```

### 2. 学习 ReAct 框架（Reasoning + Acting）

ReAct 是 2022 年由 Google Research 提出的一种 Agent 框架，全称 Reasoning + Acting。它让大模型在进行推理（Thought）的同时执行行动（Action），然后根据行动的观察结果（Observation）继续推理。

ReAct 的关键格式：

```
Question: 用户的提问
Thought: 我需要做什么来回答这个问题
Action: 调用某个工具[参数]
Observation: 工具返回的结果
Thought: 根据观察结果，我还需要做什么
...
Thought: 我现在有足够的信息了
Answer: 最终回答
```

```python
# ReAct 循环的简单实现
import json

def react_loop(question, llm, tools):
    context = f"Question: {question}\n"
    
    max_iterations = 5
    for i in range(max_iterations):
        # 让 LLM 进行推理
        prompt = context + "Thought: "
        response = llm.predict(prompt)
        context += f"Thought: {response}\n"
        
        # 检查是否需要调用工具
        if "Action:" in response:
            action = extract_action(response)
            tool_name = action["tool"]
            tool_args = action["args"]
            
            # 执行工具
            result = tools[tool_name](**tool_args)
            context += f"Action: {tool_name}({json.dumps(tool_args)})\n"
            context += f"Observation: {result}\n"
        elif "Answer:" in response:
            # 提取最终答案
            answer = response.split("Answer:")[-1].strip()
            return answer
    
    return "抱歉，我无法在有限步骤内回答这个问题。"
```

### 3. 理解 Agent 和 Chain 的本质区别

| 特性 | Chain | Agent |
|------|-------|-------|
| 执行路径 | 固定，预先定义 | 动态，由 LLM 决策 |
| 工具使用 | 无或硬编码 | 根据需要自主选择 |
| 灵活性 | 低 | 高 |
| 可控性 | 高 | 相对低 |
| 适用场景 | 结构化任务 | 开放性、复杂任务 |

### 4. 用 Python 手写一个简单的 ReAct 循环

参考上面的代码模板，实现一个完整的 ReAct 循环。建议使用智谱 GLM 作为底层 LLM，通过 Prompt 设计来实现 ReAct 推理。关键是在 System Prompt 中明确告诉模型 ReAct 的格式规范，让它学会"思考 -> 行动 -> 观察"的循环。

## 动手任务

- [ ] 阅读 Lilian Weng 的经典 Agent 博客文章，做好笔记
- [ ] 阅读 ReAct 原论文，理解核心思想
- [ ] 用 Python 手写一个 ReAct 循环，至少支持一个工具调用
- [ ] 运行 Datawhale Hello-Agents 教程中的 Agent 示例
- [ ] 对比 Chain 和 Agent 的代码实现差异，写一段总结

## 推荐资源

1. [Lilian Weng - LLM Powered Autonomous Agents（经典必读）](https://lilianweng.github.io/posts/2023-06-23-agent/)
2. [ReAct 论文 - Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
3. [Datawhale Hello-Agents 教程](https://github.com/datawhalechina/hello-agents)

## 前端类比

- **Agent ≈ 一个有「手脚」的智能体，Chain 只是一个「大脑」**：你可以把 Chain 想象成一个前端组件，输入 props 就输出 UI，路径是固定的。而 Agent 就像一个真实的用户（或者 UI 自动化测试），它能根据页面状态自己决定点哪个按钮、填哪个输入框。

- **ReAct 循环类似前端的状态机**：就像你用 XState 或者 React 的 useReducer 管理状态一样 —— 根据当前状态（观察），触发一个 action，然后 state 更新，再根据新状态决定下一步。ReAct 也是这个模式：Thought（根据状态推理）-> Action（触发动作）-> Observation（状态更新）。

- **大模型本身不能上网、不能查数据库，工具就是给 Agent 装上「手脚」**：就像浏览器本身不能发 API 请求，你需要 fetch/axios；大模型本身不能获取实时数据，它需要工具（Tools）来和外部世界交互。

## 今日产出

手写一个 ReAct 循环的 Python 实现

## 复习问题

1. Agent 和 Chain 的本质区别是什么？
2. ReAct 的 Reasoning 和 Acting 分别对应什么？
3. Agent 的「行动」为什么需要工具？不能自己完成吗？

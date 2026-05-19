---
title: 实战：AI 命令行聊天机器人
week: 1
day: 5
duration: 2-3小时
---

# 实战：AI 命令行聊天机器人

> 第 1 周 / Day 5 | 预计 2-3小时

## 学习目标

今天你将整合本周学到的所有知识，从零构建一个功能完整的 CLI 聊天机器人。这是一个阶段性的实战项目，涵盖 API 调用、多轮对话、流式输出和 Prompt 设计。

## 学习内容

### 1. 整合本周所学，构建完整 CLI 聊天机器人

这个项目是本周所有知识的综合应用。你需要实现一个命令行聊天程序，支持以下功能：

- 多轮对话（维护对话历史）
- 流式输出（打字机效果）
- 角色切换（程序员助手、翻译官、文案专家等）
- Token 计数和显示
- 清除对话历史
- 退出程序

### 2. 支持多轮对话（维护 messages 历史）

多轮对话的核心是维护一个 `messages` 列表。每次用户发送新消息时，将新消息追加到列表中，然后把完整的 `messages` 发送给 API：

```python
class ChatBot:
    def __init__(self):
        self.messages = []       # 对话历史
        self.system_prompt = ""  # 当前角色的 system prompt

    def set_role(self, role_name: str):
        """切换角色"""
        roles = {
            "programmer": "你是一个资深的全栈工程师，精通 React、Vue、Node.js。回答要简洁，附代码示例。",
            "translator": "你是一个专业翻译官，中英文互译，翻译要准确自然。",
            "writer": "你是一个创意文案专家，擅长写吸引人的营销文案。",
        }
        self.system_prompt = roles.get(role_name, "你是一个友好的AI助手。")
        self.messages = []  # 切换角色时清空历史

    def chat(self, user_input: str):
        """发送消息并获取回复"""
        # 构建完整的 messages 数组
        messages = [{"role": "system", "content": self.system_prompt}]
        messages.extend(self.messages)  # 追加历史对话
        messages.append({"role": "user", "content": user_input})

        # 调用 API（省略具体实现，参考 Day 2）
        response = self._call_api(messages)

        # 将本轮对话存入历史
        self.messages.append({"role": "user", "content": user_input})
        self.messages.append({"role": "assistant", "content": response})

        return response
```

**关键点：** 每次请求都要包含 system prompt + 完整的历史对话 + 新的用户消息。模型本身是没有记忆的，所谓「多轮对话」就是在每次请求中把历史记录重新发一遍。

### 3. 支持流式输出（打字机效果）

将 Day 4 学到的流式输出集成到聊天机器人中：

```python
def chat_stream(self, user_input: str):
    """流式对话"""
    messages = [{"role": "system", "content": self.system_prompt}]
    messages.extend(self.messages)
    messages.append({"role": "user", "content": user_input})

    data = {
        "model": "glm-4-flash",
        "messages": messages,
        "stream": True
    }

    full_response = ""
    with httpx.stream("POST", self.api_url, headers=self.headers,
                       json=data, timeout=60) as response:
        for line in response.iter_lines():
            if line.startswith("data: "):
                chunk = line[6:]
                if chunk == "[DONE]":
                    break
                try:
                    result = json.loads(chunk)
                    delta = result["choices"][0]["delta"]
                    if "content" in delta:
                        content = delta["content"]
                        print(content, end="", flush=True)
                        full_response += content
                except json.JSONDecodeError:
                    pass

    print()  # 换行
    self.messages.append({"role": "user", "content": user_input})
    self.messages.append({"role": "assistant", "content": full_response})
```

### 4. 支持切换角色（程序员助手、翻译官、文案专家）

实现一个简单的命令系统，让用户在聊天过程中切换角色：

```python
def run(self):
    """运行聊天循环"""
    print("=== AI 聊天机器人 ===")
    print("命令: /role <名称> 切换角色 | /clear 清空历史 | /quit 退出")
    print("可用角色: programmer, translator, writer")
    print()

    while True:
        user_input = input("你: ").strip()

        if user_input == "/quit":
            print("再见！")
            break
        elif user_input == "/clear":
            self.messages = []
            print("对话历史已清空。")
            continue
        elif user_input.startswith("/role "):
            role_name = user_input[6:]
            self.set_role(role_name)
            print(f"已切换到角色: {role_name}")
            continue
        elif not user_input:
            continue

        print("AI: ", end="")
        self.chat_stream(user_input)
```

### 项目完整结构

建议的项目结构：

```
chatbot/
├── .env                # API Key
├── .gitignore          # 忽略 .env
├── requirements.txt    # 依赖: httpx, python-dotenv
├── README.md           # 项目说明
└── chatbot.py          # 主程序
```

`requirements.txt`:
```
httpx>=0.24.0
python-dotenv>=1.0.0
```

## 动手任务

- [ ] 创建项目目录和文件结构
- [ ] 实现多轮对话功能
- [ ] 集成流式输出
- [ ] 实现角色切换命令
- [ ] 添加 /clear 和 /quit 命令
- [ ] 测试完整流程，确保所有功能正常
- [ ] 将代码上传到 GitHub

## 推荐资源

1. 本周所有笔记和代码 - 回顾 Day 1-4 的内容
2. [Python CLI 最佳实践](https://realpython.com/python-command-line-interfaces/) - 了解如何用 Python 构建更好的 CLI 工具

## 前端类比

- **这个项目就像用 Node.js 写 CLI 工具**：整体结构和用 Node.js 写命令行程序非常相似——读取用户输入、调用外部 API、格式化输出。唯一的区别是对话对象从数据库变成了大模型。
- **可以后续加个 Web UI，变成真正的聊天应用**：这个 CLI 程序的后端逻辑（对话管理、流式输出、角色切换）完全可以直接迁移到 Web 应用中。你只需要加一个 FastAPI 后端 + 一个 React/Vue 前端。Day 2 学过的 SSE 在这里会派上大用场——前端用 EventSource 接收流式数据。

## 今日产出

一个功能完整的 CLI 聊天机器人，代码上传 GitHub

## 复习问题

1. 你的聊天机器人是如何维护多轮对话状态的？
2. 流式输出在前端如何实现？后端呢？
3. 如果 messages 太长超出 Token 限制，你怎么处理？

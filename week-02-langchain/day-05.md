---
title: 实战：个人助理 Bot
week: 2
day: 5
duration: 2-3小时
---

# 实战：个人助理 Bot

> 第 2 周 / Day 5 | 预计 2-3小时

## 学习目标

今天整合第 2 周所有知识，构建一个功能完整的个人助理 Bot。这个项目综合运用了 LangChain 的核心概念：ChatModel、PromptTemplate、LCEL 管道、Memory 和结构化输出。

## 学习内容

### 1. 整合本周所有知识，构建个人助理 Bot

这个个人助理 Bot 将支持以下功能：

- 智能问答（通用对话）
- 代码生成与解释
- 文案写作
- 翻译
- 文本摘要与结构化分析

### 2. 使用 PromptTemplate 定义角色

首先，为每种能力定义专门的 Prompt 模板：

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

# 通用助手模板
general_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个智能个人助理。你可以回答问题、提供建议、进行头脑风暴。"
     "回答要简洁有用。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

# 程序员助手模板
coder_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个资深全栈工程师。精通 React、Vue、Node.js、Python。"
     "回答代码问题时，请提供可运行的代码示例和注释说明。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

# 翻译官模板
translator_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个专业翻译官。请根据用户指定的语言对进行翻译，"
     "翻译要准确自然，保持原文的语气和风格。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])

# 文案专家模板
writer_prompt = ChatPromptTemplate.from_messages([
    ("system", "你是一个创意文案专家。擅长写营销文案、产品描述、社媒内容。"
     "文案要有吸引力，语言生动有力。"),
    MessagesPlaceholder(variable_name="history"),
    ("human", "{input}")
])
```

### 3. 使用 LCEL 组装 Chain

为每种角色创建对应的 Chain：

```python
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI
import os
from dotenv import load_dotenv

load_dotenv()

llm = ChatOpenAI(
    model="glm-4-flash",
    api_key=os.getenv("ZHIPU_API_KEY"),
    base_url="https://open.bigmodel.cn/api/paas/v4/",
    temperature=0.7
)

# 组装不同角色的 Chain
chains = {
    "assistant": general_prompt | llm | StrOutputParser(),
    "coder": coder_prompt | llm | StrOutputParser(),
    "translator": translator_prompt | llm | StrOutputParser(),
    "writer": writer_prompt | llm | StrOutputParser(),
}
```

### 4. 使用 Memory 维护对话状态

集成 Memory 让 Bot 能记住上下文：

```python
from langchain_community.chat_message_histories import ChatMessageHistory
from langchain_core.runnables.history import RunnableWithMessageHistory

# 为每个角色创建带记忆的 Chain
history_store = {}

def get_history(session_id):
    if session_id not in history_store:
        history_store[session_id] = ChatMessageHistory()
    return history_store[session_id]

memorized_chains = {}
for role, chain in chains.items():
    memorized_chains[role] = RunnableWithMessageHistory(
        chain,
        get_history,
        input_messages_key="input",
        history_messages_key="history"
    )
```

### 5. 实现 CLI 交互界面

```python
class PersonalAssistant:
    def __init__(self):
        self.current_role = "assistant"
        self.session_id = "main"

    def switch_role(self, role_name):
        if role_name in memorized_chains:
            self.current_role = role_name
            return f"已切换到: {self.get_role_display(role_name)}"
        return f"未知角色。可用角色: {', '.join(chains.keys())}"

    @staticmethod
    def get_role_display(role):
        displays = {
            "assistant": "🤖 通用助手",
            "coder": "💻 程序员助手",
            "translator": "🌍 翻译官",
            "writer": "✍️ 文案专家"
        }
        return displays.get(role, role)

    def chat(self, user_input):
        config = {"configurable": {"session_id": self.session_id}}
        chain = memorized_chains[self.current_role]
        return chain.invoke({"input": user_input}, config)

    def run(self):
        print("╔══════════════════════════════════════╗")
        print("║      🤖 个人助理 Bot v1.0           ║")
        print("╠══════════════════════════════════════╣")
        print("║ 命令:                                 ║")
        print("║  /role <名称>  切换角色              ║")
        print("║  /roles        查看所有角色           ║")
        print("║  /clear        清空对话历史           ║")
        print("║  /quit         退出                   ║")
        print("╚══════════════════════════════════════╝")
        print()

        while True:
            role_display = self.get_role_display(self.current_role)
            user_input = input(f"{role_display} > ").strip()

            if not user_input:
                continue
            elif user_input == "/quit":
                print("再见！👋")
                break
            elif user_input == "/roles":
                for role in chains.keys():
                    display = self.get_role_display(role)
                    marker = " ◀" if role == self.current_role else ""
                    print(f"  {display}{marker}")
                continue
            elif user_input == "/clear":
                if self.session_id in history_store:
                    history_store[self.session_id].clear()
                print("对话历史已清空。")
                continue
            elif user_input.startswith("/role "):
                role_name = user_input[6:].strip()
                print(self.switch_role(role_name))
                continue

            try:
                response = self.chat(user_input)
                print(f"\n{response}\n")
            except Exception as e:
                print(f"❌ 错误: {e}\n")

if __name__ == "__main__":
    bot = PersonalAssistant()
    bot.run()
```

### 项目结构

```
personal-assistant/
├── .env
├── .gitignore
├── requirements.txt
├── README.md
├── bot.py              # 主程序（Bot 类）
├── prompts.py          # Prompt 模板定义
└── chains.py           # Chain 组装和配置
```

## 动手任务

- [ ] 创建项目目录结构
- [ ] 定义 4 个角色的 PromptTemplate
- [ ] 用 LCEL 组装 4 个 Chain
- [ ] 集成 Memory 实现多轮对话
- [ ] 实现 CLI 交互界面（角色切换、清空、退出）
- [ ] 测试所有功能，确保稳定运行
- [ ] 代码上传 GitHub

## 推荐资源

1. 本周所有笔记和代码 - 回顾 Day 1-4 的内容
2. [LangChain 官方教程](https://python.langchain.com/docs/tutorials/) - 官方教程中有很多完整的 Chain 示例

## 前端类比

- **这个 Bot 的架构和前端 SPA 类似**：状态管理（Memory/Redux）+ 组件（Chain/React 组件）+ 路由（多能力选择/React Router）。角色切换就像路由切换，不同角色对应不同的「页面组件」（Chain），每个组件有自己的状态（Memory）。
- **后续可以很方便地用 FastAPI 包装成 API 服务**：当前的 CLI 版本可以直接迁移到 Web 版本。用 FastAPI 暴露 `/chat` 接口，前端用 React/Vue 构建 UI，通过 SSE 实现流式输出。Day 2 学到的流式输出在这里会派上大用场。

## 今日产出

一个功能完整的个人助理 Bot（CLI 版），代码上传 GitHub

## 复习问题

1. 你的 Bot 的整体架构是怎样的？
2. LCEL 在你的项目中扮演了什么角色？
3. 如果要让 Bot 支持 Web 界面，你需要改造哪些部分？

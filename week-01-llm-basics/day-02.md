---
title: 智谱 GLM API 注册 & 首次调用
week: 1
day: 2
duration: 2小时
---

# 智谱 GLM API 注册 & 首次调用

> 第 1 周 / Day 2 | 预计 2小时

## 学习目标

今天你将完成从「理论」到「实战」的第一步：注册智谱 AI 平台、获取 API Key，并用 Python 代码完成第一次 API 调用。重点理解 API 的请求/响应格式，特别是 messages 数组的结构。

## 学习内容

### 1. 注册智谱 AI 开放平台

访问 https://open.bigmodel.cn/ 注册账号。注册完成后，进入「API 密钥」页面，创建一个新的 API Key。新用户通常会有免费额度可以用来练习。

注册流程：
1. 手机号注册/登录
2. 完善个人信息
3. 进入控制台 -> API 密钥 -> 生成新密钥
4. 复制并妥善保管 API Key（只显示一次！）

同时确认你的 Python 环境已经就绪：
```bash
python --version    # 建议 3.10+
pip install httpx python-dotenv
```

### 2. 获取 API Key，配置环境变量

**绝对不要把 API Key 硬编码在代码里！** 这是最基本的安全实践。在前端开发中，你不会把数据库密码写在代码里，同样的道理适用于 API Key。

创建一个 `.env` 文件（类似前端的 `.env.local`）：

```env
ZHIPU_API_KEY=your_api_key_here
```

同时在项目根目录创建 `.gitignore`，确保 `.env` 不会被提交到 Git：

```
.env
__pycache__/
```

在 Python 中加载环境变量：

```python
import os
from dotenv import load_dotenv

load_dotenv()  # 加载 .env 文件

api_key = os.getenv("ZHIPU_API_KEY")
print(f"API Key 已加载: {api_key[:8]}...")  # 只打印前8位
```

### 3. 用 Python httpx 调用智谱 Chat API

智谱 API 兼容 OpenAI 的接口格式，使用 `httpx` 库发送 HTTP 请求：

```python
import httpx
import os
from dotenv import load_dotenv

load_dotenv()

url = "https://open.bigmodel.cn/api/paas/v4/chat/completions"
headers = {
    "Authorization": f"Bearer {os.getenv('ZHIPU_API_KEY')}",
    "Content-Type": "application/json"
}
data = {
    "model": "glm-4-flash",  # 使用免费模型练习
    "messages": [
        {"role": "system", "content": "你是一个友好的助手。"},
        {"role": "user", "content": "用一句话介绍什么是 React。"}
    ]
}

response = httpx.post(url, headers=headers, json=data, timeout=30)
result = response.json()

print(result["choices"][0]["message"]["content"])
```

这和前端用 `fetch` 或 `axios` 调后端 API 的逻辑完全一致：构造请求头 -> 构造请求体 -> 发送 POST -> 解析响应。

### 4. 理解 API 的请求/响应格式

**请求体核心字段：**
- `model`：模型名称（如 `glm-4-flash`、`glm-4`）
- `messages`：消息数组，每条消息包含 `role` 和 `content`
- `temperature`：可选，控制随机性（0-1）
- `stream`：可选，是否启用流式输出

**messages 数组中的 role 类型：**
- `system`：系统指令，设定模型角色（类似 App 的全局配置）
- `user`：用户输入（类似前端表单提交的数据）
- `assistant`：模型之前的回答（类似聊天记录中的机器人消息）

**响应体核心字段：**
- `choices[0].message.content`：模型生成的回答内容
- `usage.prompt_tokens`：输入消耗的 Token 数
- `usage.completion_tokens`：输出消耗的 Token 数

## 动手任务

- [ ] 注册智谱 AI 平台，获取 API Key
- [ ] 创建项目目录，配置 .env 和 .gitignore
- [ ] 用 httpx 写一个简单的单轮对话脚本并成功运行
- [ ] 修改 system prompt 和 user prompt，观察输出变化
- [ ] 打印并分析 API 响应中的 Token 使用量

## 推荐资源

1. [智谱 API 文档](https://open.bigmodel.cn/dev/api) - 官方 API 接口文档，后续随时查阅
2. [智谱快速开始指南](https://open.bigmodel.cn/dev/howto/introduction) - 从零开始的入门教程

## 前端类比

- **messages 数组结构**：类似聊天应用中的消息列表数组，每条消息有一个 `role`（标识谁说的：system/user/assistant）和 `content`（消息内容）。你在前端实现聊天功能时，也会维护类似的消息数组，然后在渲染时根据 role 决定气泡的样式和位置。
- **把 API Key 放在 .env 文件中**：这和前端用 Next.js 时的 `.env.local` 或 React 应用中 Vite 的 `.env` 是一样的思路——敏感信息放环境变量，不进代码仓库。在 Python 中用 `python-dotenv` 加载，等同于前端 Vite 的 `import.meta.env.VITE_*`。
- **流式输出类似前端的 SSE（Server-Sent Events）**：今天我们用的是普通请求，明天会学习流式输出。SSE 在前端常用于实时推送（如股票行情、通知推送），在 LLM 场景下用于实现「打字机效果」——模型一边生成一边显示。

## 今日产出

用 Python 写一个能和智谱 GLM 多轮对话的脚本

## 复习问题

1. 智谱 API 的 messages 数组中 role 有哪几种？
2. 如何实现多轮对话？需要传什么参数？
3. API Key 为什么不能硬编码在代码里？

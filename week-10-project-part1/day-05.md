---
title: 前端聊天 UI 集成（可选）
week: 10
day: 5
duration: 2-3小时
---

# 前端聊天 UI 集成（可选）

> 第 10 周 / Day 5 | 预计 2-3小时

## 学习目标

用 React/Next.js 搭建一个完整的聊天 Web UI，对接后端 Agent API，实现流式输出的打字机效果。这是展示你前端优势的绝佳机会！

## 学习内容

### 1. 用 Next.js 搭建聊天界面

这是你作为资深前端最擅长的部分。推荐使用 Next.js + shadcn/ui + Tailwind CSS 快速搭建，不需要花太多时间在 UI 上。

核心组件结构：
- `ChatContainer`：整体聊天容器
- `MessageList`：消息列表（支持自动滚动到底部）
- `MessageInput`：输入框 + 发送按钮
- `MessageBubble`：单条消息气泡（区分用户/AI）
- `Sidebar`：对话列表（新建/切换/删除对话）

### 2. 对接后端 SSE 流式接口

后端 FastAPI 已经实现了 `GET /chat/stream` 的 SSE 接口，前端需要消费这个流式数据。

**方案 A：EventSource（简单但不支持 POST）**
```typescript
const eventSource = new EventSource(
  `/api/chat/stream?message=${encodeURIComponent(message)}&session_id=${sessionId}`
)
eventSource.onmessage = (event) => {
  const data = JSON.parse(event.data)
  // 逐步追加到消息内容
}
```

**方案 B：fetch + ReadableStream（推荐，支持 POST）**
```typescript
const response = await fetch('/api/chat/stream', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ message, session_id })
})
const reader = response.body.getReader()
const decoder = new TextDecoder()
while (true) {
  const { done, value } = await reader.read()
  if (done) break
  const chunk = decoder.decode(value)
  // 解析 SSE 格式：data: {json}\n\n
  const lines = chunk.split('\n').filter(l => l.startsWith('data: '))
  for (const line of lines) {
    const data = JSON.parse(line.slice(6))
    // 追加内容到当前消息
  }
}
```

### 3. 对话历史管理

实现对话列表的 CRUD：
- 新建对话：生成新的 session_id，清空消息列表
- 切换对话：加载对应 session_id 的历史消息
- 删除对话：从列表移除，删除后端历史

状态管理建议用 React 的 useState/useReducer，或者 zustand（你熟悉的话直接用）。

### 4. UX 优化细节

- 发送后自动滚动到底部（`useRef` + `scrollIntoView`）
- 发送中禁用输入框 + 显示 loading 状态
- 支持中断生成（AbortController）
- 支持 Markdown 渲染（react-markdown）
- 代码块高亮（prismjs / highlight.js）
- 移动端适配

## 动手任务

- [ ] 用 Next.js + Tailwind 搭建聊天 UI（消息列表 + 输入框）
- [ ] 对接后端 SSE 流式接口，实现打字机效果
- [ ] 实现对话历史管理（新建/切换/删除）
- [ ] 添加 Markdown 渲染 + 代码高亮
- [ ] 整体联调测试，确保功能完整

## 推荐资源

1. [SSE API - MDN 文档](https://developer.mozilla.org/zh-CN/docs/Web/API/EventSource)
2. [Next.js 官方文档](https://nextjs.org/docs)
3. [shadcn/ui 组件库](https://ui.shadcn.com/)
4. [react-markdown](https://github.com/remarkjs/react-markdown)

## 前端类比

这是你作为前端开发者的主场！后端同学可能花一周都搭不好的 UI，你半天就能搞定。重点把精力放在：

- **SSE 流式消费**：这和前端的实时数据推送（WebSocket/SSE）是同一个模式，你一定做过类似的事情
- **状态管理**：对话状态、消息列表、loading 状态，用 zustand 或 useReducer 都可以
- **打字机效果**：类似 iMessage 的逐字显示，核心就是 `content += chunk` + `forceUpdate`

## 今日产出

一个可交互的聊天 Web UI，连接你的 Agent API，支持流式输出和对话管理。

## 复习问题

1. SSE 在前端如何消费？EventSource 和 fetch + ReadableStream 各有什么优劣？
2. 如何处理流式数据的断连和重试？
3. 聊天 UI 的状态管理你会怎么设计？有哪些 state 需要管理？

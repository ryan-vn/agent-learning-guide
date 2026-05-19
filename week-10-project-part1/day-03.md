---
title: Agent 核心逻辑开发
week: 10
day: 3
duration: 2-3小时
---

# Agent 核心逻辑开发

> 第 10 周 / Day 3 | 预计 2-3小时

## 学习目标

为智能客服系统实现 Agent 核心逻辑。设计 Agent 的三大能力（FAQ 问答、知识库检索、工单创建），实现意图识别路由，集成 Tool Calling，添加对话记忆管理。目标是让 Agent 能够根据用户问题自动选择最合适的处理方式。

## 学习内容

### 1. Agent 能力设计

本项目的 Agent 需要具备以下核心能力：

```
用户提问
   │
   ▼
┌─────────────┐
│  意图识别    │ ─── FAQ 问题 ──────▶ FAQ 直接回答
│  (Router)   │ ─── 知识库查询 ───▶ RAG 检索 + 生成回答
│             │ ─── 投诉/建议 ────▶ 工单创建
│             │ ─── 无法处理 ─────▶ 转人工提示
└─────────────┘
```

每种能力对应一组工具，Agent 通过 LLM 的 Function Calling 决定调用哪个工具。

### 2. 意图识别实现

意图识别是 Agent 的"大脑"，可以用 LLM 的 Function Calling 来实现。定义一组 intent 函数，让 LLM 根据用户问题选择合适的意图。

```python
# app/services/agent.py
from langchain_community.chat_models import ChatZhipuAI
from langchain_core.messages import HumanMessage, SystemMessage
from langchain.agents import AgentExecutor, create_openai_tools_agent
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

class CustomerServiceAgent:
    def __init__(self, config, rag_service):
        self.llm = ChatZhipuAI(
            api_key=config.ZHIPU_API_KEY,
            model="glm-4",
            temperature=0.1,
        )
        self.rag_service = rag_service
        self.tools = self._build_tools()
        self.prompt = self._build_prompt()
        self.agent = create_openai_tools_agent(self.llm, self.tools, self.prompt)
        self.executor = AgentExecutor(
            agent=self.agent,
            tools=self.tools,
            verbose=True,
            max_iterations=5,
            handle_parsing_errors=True,
        )

    def _build_prompt(self):
        """构建 Agent 的 System Prompt"""
        return ChatPromptTemplate.from_messages([
            ("system", """你是一个专业的企业客服助手。你的职责：
1. 准确回答用户关于产品、服务的问题
2. 基于知识库内容给出有据可依的回答
3. 当无法回答时，主动创建工单并安抚用户

注意事项：
- 回答必须基于知识库检索到的内容，不要编造信息
- 如果检索不到相关内容，诚实告知并建议转人工
- 始终保持礼貌、专业的语气
- 回答时标注信息来源（如：根据《产品使用手册》）"""),
            MessagesPlaceholder("chat_history", optional=True),
            ("human", "{input}"),
            MessagesPlaceholder("agent_scratchpad"),
        ])
```

### 3. Tool Calling 集成

定义 Agent 可使用的工具集：

```python
# app/services/tools.py
from langchain.tools import tool
from langchain_core.runnables import RunnableConfig

@tool
def search_knowledge_base(query: str) -> str:
    """搜索企业知识库，查找与用户问题相关的信息。
    当用户询问产品功能、使用方法、政策规定等问题时使用此工具。

    Args:
        query: 用户的搜索问题
    """
    # 这里会被注入 rag_service 实例
    results = _get_rag_service().search(query, top_k=3)
    if not results:
        return "未找到相关信息。"

    context = ""
    for i, r in enumerate(results):
        context += f"\n[{i+1}] 来源: {r['source']}\n内容: {r['content']}\n"
    return context


@tool
def create_ticket(
    user_id: str,
    category: str,
    description: str,
    priority: str = "normal",
) -> str:
    """创建客服工单。当 Agent 无法回答用户问题，或用户明确提出投诉/建议时使用。

    Args:
        user_id: 用户ID
        category: 工单类别（complaint/suggestion/inquiry）
        description: 问题描述
        priority: 优先级（low/normal/high/urgent）
    """
    ticket_id = f"TK{int(time.time())}"
    return f"工单已创建：{ticket_id}，类别：{category}，优先级：{priority}。客服人员将在24小时内处理。"


@tool
def get_user_info(user_id: str) -> str:
    """查询用户基本信息，包括会员等级、消费记录等。
    当需要了解用户背景信息以提供个性化服务时使用。

    Args:
        user_id: 用户ID
    """
    # 模拟查询
    return f"用户 {user_id}，银卡会员，累计消费 2300 元，注册时间 2024-03-15。"


@tool
def check_order_status(order_id: str) -> str:
    """查询订单状态。

    Args:
        order_id: 订单编号
    """
    # 模拟查询
    return f"订单 {order_id} 当前状态：已发货，预计 3 天内送达。物流单号：SF1234567890。"
```

### 4. Agent 执行器封装

将 Agent 的完整调用流程封装为服务层方法：

```python
    async def chat(self, user_input: str, session_id: str, user_id: str = None) -> dict:
        """处理用户对话"""
        # 1. 加载对话历史
        history = await self._load_history(session_id)

        # 2. 调用 Agent
        result = await self.executor.ainvoke({
            "input": user_input,
            "chat_history": history,
        })

        # 3. 提取回答和引用来源
        answer = result["output"]
        sources = self._extract_sources(result)

        # 4. 保存对话历史
        await self._save_history(session_id, user_input, answer)

        return {
            "answer": answer,
            "sources": sources,
            "session_id": session_id,
        }
```

### 5. 对话记忆管理

使用 ConversationBufferMemory 管理对话上下文，并实现持久化：

```python
# app/services/memory.py
from langchain.memory import ConversationBufferMemory
from langchain_community.chat_message_histories import RedisChatMessageHistory

class SessionMemory:
    def __init__(self, redis_url: str, ttl: int = 3600):
        self.redis_url = redis_url
        self.ttl = ttl  # 会话过期时间（秒）

    def get_history(self, session_id: str) -> list:
        """获取对话历史"""
        history = RedisChatMessageHistory(
            session_id=f"chat:{session_id}",
            url=self.redis_url,
        )
        return history.messages

    def add_message(self, session_id: str, role: str, content: str):
        """添加消息到历史"""
        history = RedisChatMessageHistory(
            session_id=f"chat:{session_id}",
            url=self.redis_url,
        )
        if role == "user":
            history.add_user_message(content)
        elif role == "assistant":
            history.add_ai_message(content)

    def clear(self, session_id: str):
        """清除会话历史"""
        history = RedisChatMessageHistory(
            session_id=f"chat:{session_id}",
            url=self.redis_url,
        )
        history.clear()
```

### 6. 端到端测试

用几个典型场景测试 Agent 的路由和工具调用：

```python
# tests/test_agent.py
test_cases = [
    {
        "input": "怎么注册账号？",
        "expected_tool": "search_knowledge_base",
        "desc": "FAQ 问答场景",
    },
    {
        "input": "我的订单 ORD20240101 发货了吗？",
        "expected_tool": "check_order_status",
        "desc": "订单查询场景",
    },
    {
        "input": "你们的产品太差了，我要投诉！",
        "expected_tool": "create_ticket",
        "desc": "投诉工单场景",
    },
    {
        "input": "我是银卡会员有什么优惠？",
        "expected_tool": "search_knowledge_base",
        "desc": "知识库检索场景",
    },
]
```

## 动手任务

- [ ] 设计 Agent 的三大能力（FAQ/知识库/工单），画出路由流程图
- [ ] 定义 4+ 个 Tool（search_knowledge_base、create_ticket、get_user_info、check_order_status）
- [ ] 实现意图识别路由（基于 Function Calling）
- [ ] 集成对话记忆（Redis 持久化的 ConversationBufferMemory）
- [ ] 封装 Agent 服务层，支持 sync/async 调用
- [ ] 编写端到端测试（至少 4 个典型场景）

## 推荐资源

1. 第 6 周 Agent 代码（复用之前的成果）
2. LangChain Agent 文档: https://python.langchain.com/docs/how_to/custom_tools/
3. LangChain Tool Calling: https://python.langchain.com/docs/how_to/tool_calling/
4. Agent 设计模式: https://lilianweng.github.io/posts/2023-06-23-agent/

## 前端类比

- **意图识别** 类似前端的路由守卫（beforeEach）：根据用户请求路径决定走哪个页面。Agent 的意图识别就是根据用户问题决定调哪个工具
- **Tool 定义** 就像前端 API 接口文档：名称、描述、参数。Agent 根据描述做决策，和前端开发者根据 API 文档调用接口一个道理
- **工单创建工具** 类似前端提交表单，需要参数校验。用户说"我要投诉"，Agent 需要提取出投诉内容和优先级作为参数
- **建议先做 MVP（最小可用产品），再逐步丰富功能**，和前端开发一样，先跑通主流程再加边界情况

## 今日产出

## 复习问题

1. 你的 Agent 如何判断用户需要 FAQ 回答还是需要转人工？
2. Agent 的工具调用链路是怎样的？
3. 对话记忆的管理策略是什么？

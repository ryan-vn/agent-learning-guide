---
title: CrewAI 工作流设计实战
week: 6
day: 3
duration: 2-3小时
---

# CrewAI 工作流设计实战

> 第 6 周 / Day 3 | 预计 2-3小时

## 学习目标

今天你将学习 CrewAI 的两种核心工作流模式 —— Sequential（串行）和 Hierarchical（层级），并实战实现一个"旅行规划师"Multi-Agent 系统。你还将学习如何把自定义工具集成到 CrewAI Agent 中。

## 学习内容

### 1. Sequential 流程（任务串行执行）

Sequential 是最简单的工作流模式，任务按照定义的顺序依次执行。前一个 Task 的输出会作为后一个 Task 的上下文。

```python
from crewai import Crew, Process

crew = Crew(
    agents=[planner, guide, booker],
    tasks=[plan_task, guide_task, book_task],
    process=Process.sequential,  # 串行：planner → guide → booker
    verbose=True
)

# 执行流程：
# 1. planner 执行 plan_task → 输出旅行计划
# 2. guide 拿到旅行计划，执行 guide_task → 输出详细攻略
# 3. booker 拿到详细攻略，执行 book_task → 输出预订清单
```

Sequential 模式适合流程固定、任务有明确前后依赖关系的场景。

### 2. Hierarchical 流程（Manager Agent 分配任务）

Hierarchical 模式下，CrewAI 会自动创建一个 Manager Agent，由它来分析任务并分配给最合适的 Agent。

```python
from crewai import Crew, Process

crew = Crew(
    agents=[planner, guide, booker, budget_advisor],
    tasks=[plan_task, guide_task, book_task, budget_task],
    process=Process.hierarchical,  # 层级：Manager 自动分配
    manager_llm=llm,  # Manager 使用更强的模型
    verbose=True
)

# 执行流程：
# 1. Manager 分析所有任务
# 2. Manager 决定：plan_task → planner
# 3. Manager 决定：budget_task → budget_advisor（可以并行）
# 4. Manager 决定：guide_task → guide
# 5. Manager 决定：book_task → booker
# 注意：任务顺序由 Manager 动态决定，不再是固定顺序
```

Hierarchical 模式适合任务之间没有严格顺序依赖、需要动态调度的场景。

### 3. 自定义工具集成到 CrewAI Agent

CrewAI 支持两种方式集成自定义工具：

**方式一：使用 CrewAI Tools 包**

```python
from crewai_tools import SerpDevTool, ScrapeWebsiteTool

# 直接使用内置工具
research_agent = Agent(
    role="研究员",
    tools=[SerpDevTool(), ScrapeWebsiteTool()],
    ...
)
```

**方式二：使用 LangChain Tool（推荐，和之前学的保持一致）**

```python
from langchain_core.tools import tool
from crewai import Agent

@tool
def search_flights(origin: str, destination: str, date: str) -> str:
    """搜索航班信息。
    
    Args:
        origin: 出发城市
        destination: 目的城市
        date: 出发日期，格式 YYYY-MM-DD
    """
    # 对接真实航班 API
    return f"找到 {origin}→{destination} 的航班信息：[模拟数据]"

@tool
def search_hotels(city: str, check_in: str, check_out: str) -> str:
    """搜索酒店信息。
    
    Args:
        city: 城市
        check_in: 入住日期
        check_out: 退房日期
    """
    return f"找到 {city} 的酒店信息：[模拟数据]"

@tool
def search_attractions(city: str) -> str:
    """搜索城市的旅游景点和美食推荐。
    
    Args:
        city: 城市名称
    """
    return f"{city} 热门景点：[模拟数据]"
```

### 4. 实现旅行规划 Multi-Agent 系统

```python
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI
from langchain_core.tools import tool

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

# Agent 1: 旅行规划师
planner = Agent(
    role="资深旅行规划师",
    goal="根据用户需求制定完整的旅行计划",
    backstory="""你是一位经验丰富的旅行规划师，去过 30+ 个国家。
    你擅长根据预算、时间、兴趣制定个性化旅行方案。
    你总是先了解用户的具体需求，再制定详细计划。""",
    tools=[search_flights, search_hotels],
    verbose=True,
    llm=llm
)

# Agent 2: 本地向导
guide = Agent(
    role="本地向导",
    goal="提供目的地的深度攻略和本地建议",
    backstory="""你是一位热爱分享的本地向导，对当地的文化、
    美食、景点了如指掌。你的建议总是实用且地道。""",
    tools=[search_attractions],
    verbose=True,
    llm=llm
)

# Agent 3: 预订专员
booker = Agent(
    role="预订专员",
    goal="整理详细的预订清单和预算明细",
    backstory="""你是一位细心的预订专员，擅长整理预订信息和
    控制预算。你会确保每一笔费用都清晰明了。""",
    tools=[search_flights, search_hotels],
    verbose=True,
    llm=llm
)

# Task 定义
plan_task = Task(
    description="根据用户需求制定 {destination} {duration} 天旅行计划，"
                "预算 {budget} 元，出发地 {origin}",
    expected_output="完整的旅行计划框架，包含每日行程概要和预算分配",
    agent=planner
)

guide_task = Task(
    description="为旅行计划中的每个目的地提供深度攻略："
                "景点推荐、美食推荐、交通建议、注意事项",
    expected_output="每个目的地的详细攻略文档",
    agent=guide
)

book_task = Task(
    description="整理完整的预订清单：航班、酒店、景点门票等，"
                "附上详细的预算明细表",
    expected_output="可执行的预订清单和预算表格",
    agent=booker
)

# 创建 Crew
travel_crew = Crew(
    agents=[planner, guide, booker],
    tasks=[plan_task, guide_task, book_task],
    process=Process.sequential,
    verbose=True
)

# 运行
result = travel_crew.kickoff(inputs={
    "destination": "东京",
    "duration": "5",
    "budget": "15000",
    "origin": "北京"
})

print(result)
```

## 动手任务

- [ ] 分别用 Sequential 和 Hierarchical 模式运行相同的 Agent 团队，对比差异
- [ ] 将自定义工具（航班搜索、酒店搜索、景点搜索）集成到 CrewAI Agent
- [ ] 实现完整的旅行规划 Multi-Agent 系统
- [ ] 测试不同输入参数（不同目的地、预算、时间）的输出效果
- [ ] 记录并分析 Hierarchical 模式下 Manager 的任务分配逻辑

## 推荐资源

1. [CrewAI Processes 文档](https://docs.crewai.com/concepts/processes)
2. [CrewAI Creating a Crew 指南](https://docs.crewai.com/how-to/creating-a-crew-and-kicking-it-off/)

## 前端类比

- **Sequential ≈ 前端的 middleware 链**：就像 Express.js 的中间件链 `app.use(logger).use(auth).use(router)` 一样，Sequential 流程中每个 Agent 按顺序处理任务，前一个的输出是后一个的输入。

- **Hierarchical ≈ 公司的组织架构（经理 -> 组长 -> 员工）**：就像你的前端团队有一个 Tech Lead，他根据每个人的专长分配任务。Manager Agent 就是 Tech Lead，分析需求后决定哪个 Agent 最适合做哪个任务。

- **Token 消耗会随 Agent 数量线性增长，生产环境要特别注意成本**：就像微服务架构中，服务越多，网络通信开销越大。Multi-Agent 也是一样 —— Agent 越多，LLM 调用次数越多，Token 消耗越大。每个 Agent 的决策都需要 LLM 推理，这是主要的成本来源。

## 今日产出

实现一个旅行规划 Multi-Agent（规划师 + 本地向导 + 预订专员）

## 复习问题

1. Sequential 和 Hierarchical 各自适用什么场景？
2. Manager Agent 的决策逻辑是什么？
3. Multi-Agent 系统的 Token 消耗如何估算？

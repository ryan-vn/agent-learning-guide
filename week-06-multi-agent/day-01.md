---
title: Multi-Agent 概念 & CrewAI 入门
week: 6
day: 1
duration: 2-3小时
---

# Multi-Agent 概念 & CrewAI 入门

> 第 6 周 / Day 1 | 预计 2-3小时

## 学习目标

今天你将进入 Multi-Agent（多智能体）系统的世界。你将理解为什么需要多个 Agent 协作，了解主流 Multi-Agent 框架（CrewAI、AutoGen、LangGraph），安装并运行 CrewAI 的入门示例，掌握 Agent、Task、Crew、Process 这四个核心概念。

## 学习内容

### 1. 理解 Multi-Agent 系统的概念

单个 Agent 虽然强大，但在面对复杂任务时会有局限：
- **专业性问题**：一个 Agent 很难在所有领域都很专业
- **任务复杂度**：复杂任务需要分解给不同角色
- **可靠性**：多个 Agent 可以互相校验，减少错误

Multi-Agent 系统让多个 Agent 各司其职、协同工作。就像一个软件开发团队有产品经理、设计师、前端、后端、测试一样，Multi-Agent 系统中每个 Agent 负责一个专业领域。

```
用户需求
    │
    ▼
┌─────────┐
│ 研究员   │ → 搜索资料、分析数据
│ Agent   │
└────┬────┘
     │ 传递研究成果
     ▼
┌─────────┐
│ 作家     │ → 撰写文章
│ Agent   │
└────┬────┘
     │ 传递初稿
     ▼
┌─────────┐
│ 编辑     │ → 审校、修改
│ Agent   │
└─────────┘
     │
     ▼
  最终输出
```

### 2. 了解主流框架对比

| 框架 | 设计理念 | 协作模式 | 学习曲线 | 灵活性 |
|------|---------|---------|---------|--------|
| CrewAI | 任务驱动 | 工作流（分配任务）| 低 | 中 |
| AutoGen | 对话驱动 | 聊天室（Agent 互相对话）| 中 | 高 |
| LangGraph | 图驱动 | 状态机（自定义流程）| 高 | 最高 |

**推荐学习路径**：先精通 CrewAI（最容易上手），再了解 AutoGen，最后深入学习 LangGraph。

### 3. 安装 CrewAI

```bash
pip install crewai crewai-tools langchain-openai
```

配置环境变量：

```bash
# .env 文件
OPENAI_API_KEY=your-zhipu-key
OPENAI_API_BASE=https://open.bigmodel.cn/api/paas/v4
OPENAI_MODEL_NAME=glm-4
```

### 4. CrewAI 核心概念

**Agent（智能体）**：相当于团队成员，有角色、目标、背景故事

```python
from crewai import Agent

researcher = Agent(
    role="高级研究分析师",
    goal="发现和分析前沿技术趋势",
    backstory="""你是一位经验丰富的技术研究员，擅长分析技术趋势
    和撰写深度研究报告。你的分析总是基于数据和事实，具有前瞻性。""",
    verbose=True,         # 打印推理过程
    allow_delegation=False # 不允许将任务委托给其他 Agent
)
```

**Task（任务）**：相当于工作工单，定义了要做什么

```python
from crewai import Task

research_task = Task(
    description="研究 2024 年 AI Agent 开发的最新趋势和工具",
    expected_output="一份详细的趋势分析报告（至少 500 字），包含 3-5 个主要趋势",
    agent=researcher  # 指定由哪个 Agent 执行
)
```

**Crew（团队）**：相当于项目组，包含多个 Agent 和 Task

```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, writing_task],
    process=Process.sequential,  # 串行执行
    verbose=True
)
```

**Process（流程）**：协作流程定义
- `Sequential`：任务按顺序执行，甲做完乙做
- `Hierarchical`：有一个 Manager Agent 统一分配任务

### 5. 运行 CrewAI 官方入门示例

```python
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI

# 初始化 LLM
llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

# 定义 Agent
researcher = Agent(
    role="研究员",
    goal="研究 AI Agent 的最新发展",
    backstory="你是一位资深的 AI 研究员",
    llm=llm,
    verbose=True
)

writer = Agent(
    role="技术作家",
    goal="将研究成果写成易懂的技术文章",
    backstory="你是一位擅长写作的技术作者",
    llm=llm,
    verbose=True
)

# 定义 Task
research_task = Task(
    description="研究 AI Agent 在 2024 年的主要发展方向",
    expected_output="一份结构化的研究报告",
    agent=researcher
)

writing_task = Task(
    description="基于研究员的报告，写一篇面向开发者的技术文章",
    expected_output="一篇 800 字左右的技术博客文章",
    agent=writer
)

# 创建并运行 Crew
crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, writing_task],
    process=Process.sequential,
    verbose=True
)

result = crew.kickoff()
print(result)
```

## 动手任务

- [ ] 理解 Multi-Agent 和单 Agent 的本质区别
- [ ] 安装 CrewAI 并配置好环境
- [ ] 跑通 CrewAI 官方入门示例
- [ ] 理解 Agent、Task、Crew、Process 四个核心概念的关系
- [ ] 修改示例，尝试添加第三个 Agent

## 推荐资源

1. [CrewAI 官方文档](https://docs.crewai.com/)
2. [CrewAI Quickstart 快速入门](https://docs.crewai.com/quickstart)

## 前端类比

- **Multi-Agent ≈ 前端的微服务架构，每个 Agent 负责一个领域**：就像微服务架构中，用户服务负责认证、订单服务负责交易、通知服务负责推送一样，Multi-Agent 中每个 Agent 专注于自己的专业领域，通过协作完成复杂任务。

- **Agent ≈ 开发团队成员、Task ≈ 任务工单、Crew ≈ 项目组**：这个类比非常直观。你在 Jira 中创建 Task，分配给团队成员（Agent），项目组（Crew）包含多个成员。任务按流程（Process）流转。

- **Process ≈ 团队协作流程**：Sequential（串行）就像你把任务从"待办"拖到"开发"再拖到"测试"；Hierarchical（层级）就像 Scrum Master 先评估任务，再分配给合适的团队成员。

## 今日产出

跑通 CrewAI 官方示例，理解 Agent-Task-Crew 的关系

## 复习问题

1. Multi-Agent 和单 Agent 有什么本质区别？
2. CrewAI 的 Agent、Task、Crew 分别对应什么角色？
3. Sequential 和 Hierarchical Process 有什么区别？

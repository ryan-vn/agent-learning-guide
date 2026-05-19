---
title: CrewAI Agent 角色设计
week: 6
day: 2
duration: 2小时
---

# CrewAI Agent 角色设计

> 第 6 周 / Day 2 | 预计 2小时

## 学习目标

今天深入学习 CrewAI 中 Agent 的角色设计。你将学习如何设计 Agent 的 role、goal、backstory，给不同 Agent 分配不同的工具，理解 memory、verbose、allow_delegation 等配置的作用，并亲手设计一个 3-Agent 协作团队。

## 学习内容

### 1. Agent 角色设计的核心要素

CrewAI Agent 的角色设计包含三个核心部分：

**Role（角色）**：Agent 的职位和身份，定义它的专业领域。

```python
# 好的 role 设计：明确、专业、有边界
analyst = Agent(
    role="数据分析师",      # 明确的专业身份
    goal="从数据中提取有价值的洞察",
    backstory="..."
)

# 差的 role 设计：模糊、无边界
agent = Agent(
    role="助手",            # 太模糊，什么都做
    goal="帮助用户",        # 没有专业方向
    backstory="..."
)
```

**Goal（目标）**：Agent 的工作目标，应该具体、可衡量。

```python
# 好的 goal：具体、有衡量标准
goal="分析数据集并生成包含至少 3 个关键发现的分析报告"

# 差的 goal：模糊、无法衡量
goal="做分析"  # 分析什么？产出什么？
```

**Backstory（背景故事）**：Agent 的背景设定，影响它思考问题的方式和输出的风格。这是最容易被忽视但又极其重要的部分。

```python
# 好的 backstory：丰富、具体、有指导性
backstory="""
你是一位在互联网行业工作 10 年的高级数据分析师。
你曾在阿里巴巴和字节跳动担任数据分析专家。
你擅长从海量数据中发现业务洞察，你的分析报告
以逻辑清晰、数据驱动、可操作性强著称。
你总是先确认数据质量，然后用多种维度交叉分析，
最后给出可落地的建议。
你的报告面向非技术管理层，所以要用通俗语言。
"""
```

### 2. 给 Agent 分配不同的 Tools

不同的 Agent 根据角色需要不同的工具。就像前端开发者和后端开发者使用的工具不同一样。

```python
from crewai import Agent
from crewai_tools import SerpDevTool, ScrapeWebsiteTool

# 研究员：需要搜索和网页抓取工具
researcher = Agent(
    role="市场研究员",
    goal="收集和分析市场信息",
    backstory="...",
    tools=[SerpDevTool(), ScrapeWebsiteTool()],
    llm=llm
)

# 数据分析师：需要计算工具
analyst = Agent(
    role="数据分析师",
    goal="分析数据并生成报告",
    backstory="...",
    tools=[CalculatorTool(), DataAnalysisTool()],
    llm=llm
)

# 写作编辑：可能不需要工具，只需要 LLM
editor = Agent(
    role="内容编辑",
    goal="审校和优化文章质量",
    backstory="...",
    llm=llm  # 不分配工具，纯用 LLM 能力
)
```

### 3. Agent 配置参数详解

```python
agent = Agent(
    role="角色",
    goal="目标",
    backstory="背景故事",
    llm=llm,
    
    # memory: 是否启用记忆（跨任务记忆）
    memory=True,  # Agent 会记住之前任务中学到的东西
    
    # verbose: 是否打印思考过程（调试用）
    verbose=True,  # 打印 Agent 的推理过程，开发时建议开启
    
    # allow_delegation: 是否允许将任务委托给其他 Agent
    allow_delegation=True,  # 当 Agent 觉得别人更适合时，可以转交
    
    # max_iter: 最大迭代次数
    max_iter=15,  # 防止 Agent 死循环
    
    # max_rpm: 每分钟最大请求数
    max_rpm=10  # 限制 API 调用频率
)
```

### 4. 设计 3-Agent 协作团队

下面是一个完整的"内容创作团队"示例：

```python
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4"
)

# 1. 分析师 Agent：负责研究分析
analyst = Agent(
    role="内容策略师",
    goal="分析目标受众需求，制定内容策略",
    backstory="""你是一位资深内容策略师，曾在多家头部新媒体公司
    工作过。你擅长分析受众画像、竞品内容和行业趋势，制定数据驱动
    的内容策略。你总是先做充分的调研，再给出建议。""",
    verbose=True,
    allow_delegation=False,
    llm=llm
)

# 2. 作家 Agent：负责撰写内容
writer = Agent(
    role="资深技术作家",
    goal="根据策略撰写高质量的技术文章",
    backstory="""你是一位有 8 年经验的技术作家，曾在 InfoQ、掘金
    等平台发表过大量技术文章。你的写作风格清晰简洁，善于用类比和
    实例解释复杂概念。你总是根据策略师的要求来调整文章的方向
    和风格。""",
    verbose=True,
    allow_delegation=False,
    llm=llm
)

# 3. 编辑 Agent：负责审校优化
editor = Agent(
    role="主编 / 审校编辑",
    goal="审查文章质量，确保内容准确、通顺、有吸引力",
    backstory="""你是一位严格的主编，对内容质量有极高要求。你
    的审校包括：事实准确性、逻辑连贯性、语言流畅度、结构清晰度。
    你会提出具体的修改建议，而不是泛泛的反馈。""",
    verbose=True,
    allow_delegation=False,
    llm=llm
)

# 定义任务
strategy_task = Task(
    description="分析「AI Agent 开发入门」这个主题的受众需求和内容策略",
    expected_output="一份内容策略文档，包含：目标受众画像、内容方向建议、竞品分析",
    agent=analyst
)

writing_task = Task(
    description="根据内容策略师的分析，撰写一篇面向前端工程师的 AI Agent 入门文章",
    expected_output="一篇 1500-2000 字的技术博客文章，Markdown 格式",
    agent=writer
)

review_task = Task(
    description="审校文章，检查事实准确性、语言流畅度，提出修改建议并输出最终版本",
    expected_output="审校意见 + 最终优化版文章",
    agent=editor
)

# 创建 Crew
content_crew = Crew(
    agents=[analyst, writer, editor],
    tasks=[strategy_task, writing_task, review_task],
    process=Process.sequential,
    verbose=True
)

# 运行
result = content_crew.kickoff()
print(result)
```

## 动手任务

- [ ] 学习 Agent role/goal/backstory 的设计原则
- [ ] 为 3 个不同的 Agent 设计详细的角色设定
- [ ] 尝试不同的 backstory 对输出质量的影响
- [ ] 测试 allow_delegation=True 和 False 的区别
- [ ] 完成"分析师 + 作家 + 编辑"3-Agent 协作团队的实现

## 推荐资源

1. [CrewAI Agents 文档](https://docs.crewai.com/concepts/agents)
2. [CrewAI Tools 文档](https://docs.crewai.com/concepts/tools)

## 前端类比

- **Agent 角色设计 ≈ 前端的组件职责划分（SRP 单一职责原则）**：就像你设计 React 组件时遵循单一职责原则 —— Button 组件只管按钮、Form 组件只管表单、Modal 组件只管弹窗。Multi-Agent 也是同样的道理，每个 Agent 职责明确、边界清晰。

- **backstory 就像 PRD 中的用户故事**：用户故事告诉开发者"作为 XX 角色，我需要 YY 功能，以便 ZZ"。backstory 告诉 Agent"你是 XX 角色，你的专业背景是 YY，你的工作风格是 ZZ"。都是为了帮助执行者理解自己的定位和目标。

- **好的角色设计是 Multi-Agent 成功的关键**：就像一个团队如果角色不清、职责不明，就会互相推诿、效率低下。Multi-Agent 系统也一样 —— Agent 之间职责不清会导致重复工作或遗漏任务。

## 今日产出

设计并实现一个 3-Agent 协作团队（分析师 + 作家 + 编辑）

## 复习问题

1. Agent 的 backstory 为什么重要？它影响什么？
2. allow_delegation 是什么意思？什么时候应该开启？
3. 如何避免 Agent 之间职责不清？

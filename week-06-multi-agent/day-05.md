---
title: 实战：软件开发协作 Agent
week: 6
day: 5
duration: 2-3小时
---

# 实战：软件开发协作 Agent

> 第 6 周 / Day 5 | 预计 2-3小时

## 学习目标

今天是第 6 周的综合实战日。你将使用 CrewAI 搭建一个「研究员-程序员-测试员」三角色协作的 Multi-Agent 系统，模拟真实软件开发团队的工作流程。通过这个项目，你将深入理解 Agent 之间如何传递信息、如何分工协作、以及如何处理协作中可能出现的决策不一致问题。

## 学习内容

### 1. 项目架构设计

整个系统模拟一个软件开发的完整流程：需求分析 -> 方案设计 -> 编码实现 -> 代码审查 -> 改进建议。

```
用户需求
    │
    ▼
┌──────────────┐    需求文档     ┌──────────────┐    代码实现    ┌──────────────┐
│   研究员 Agent │ ──────────→ │  程序员 Agent  │ ──────────→ │  测试员 Agent  │
│  分析需求      │              │  编写代码      │              │  审查代码      │
│  搜索文档      │              │  实现功能      │              │  提出改进      │
│  制定方案      │              │              │              │              │
└──────────────┘              └──────────────┘              └──────────────┘
```

### 2. 定义研究员 Agent

研究员负责分析用户需求、搜索相关文档和技术方案、制定开发方案：

```python
from crewai import Agent, Task, Crew, Process
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(
    model="glm-4",
    api_key="your-key",
    base_url="https://open.bigmodel.cn/api/paas/v4",
    temperature=0.7
)

researcher = Agent(
    role="高级技术研究员",
    goal="深入分析用户需求，调研相关技术方案，输出详细的技术设计文档",
    backstory="""你是一位拥有 10 年经验的高级技术研究员。
    你擅长需求分析、技术调研和架构设计。
    你的分析总是全面而深入，会考虑多种方案的优劣。
    你输出的设计文档清晰、结构化，包含技术选型建议和实现步骤。
    """,
    llm=llm,
    verbose=True,
    allow_delegation=False,
    max_iter=5
)
```

### 3. 定义程序员 Agent

程序员根据研究员的方案文档编写代码：

```python
programmer = Agent(
    role="高级 Python 工程师",
    goal="根据技术设计文档，编写高质量、可维护的 Python 代码",
    backstory="""你是一位 Python 技术栈的高级工程师，精通 FastAPI、LangChain、
    向量数据库等技术。你写的代码遵循 PEP 8 规范，注重类型注解和错误处理。
    你会为关键函数编写注释，代码结构清晰、模块化。
    """,
    llm=llm,
    verbose=True,
    allow_delegation=False,
    max_iter=5
)
```

### 4. 定义测试员 Agent

测试员审查代码、提出改进建议：

```python
tester = Agent(
    role="高级 QA 工程师",
    goal="审查代码质量，检查潜在 Bug 和安全问题，提出具体改进建议",
    backstory="""你是一位经验丰富的 QA 工程师和代码审查专家。
    你擅长发现代码中的潜在问题：边界条件、异常处理、安全性、性能问题。
    你的审查意见总是具体、可操作的，会指出具体的代码行和改进方案。
    你也会关注代码的可读性和可维护性。
    """,
    llm=llm,
    verbose=True,
    allow_delegation=False,
    max_iter=5
)
```

### 5. 定义任务并组装 Crew

为每个 Agent 分配具体的任务，并设定协作流程：

```python
from crewai import Task

# 任务 1：研究员 - 需求分析和技术方案
research_task = Task(
    description="""请分析以下用户需求并输出技术设计文档：

    用户需求：{user_requirement}

    请输出：
    1. 需求分析（功能点拆解、用户场景）
    2. 技术选型（框架、数据库、API 设计）
    3. 数据流设计
    4. 实现步骤（分步骤的详细实现计划）
    5. 潜在风险和注意事项
    """,
    expected_output="一份结构化的技术设计文档（Markdown 格式）",
    agent=researcher
)

# 任务 2：程序员 - 编写代码
code_task = Task(
    description="""根据研究员输出的技术设计文档，编写完整的 Python 代码实现。

    要求：
    1. 代码遵循 PEP 8 规范
    2. 包含类型注解
    3. 关键函数有 docstring
    4. 包含错误处理
    5. 代码可以直接运行或仅需少量配置即可运行
    """,
    expected_output="完整的 Python 代码文件（包含所有必要的导入和配置）",
    agent=programmer,
    context=[research_task]  # 依赖研究员的输出
)

# 任务 3：测试员 - 代码审查
review_task = Task(
    description="""审查程序员输出的代码，提出改进建议。

    审查维度：
    1. 代码正确性：是否有逻辑错误？
    2. 错误处理：异常情况是否都处理了？
    3. 安全性：是否有安全风险（如 SQL 注入、敏感信息泄露）？
    4. 性能：是否有明显的性能瓶颈？
    5. 可维护性：代码结构是否清晰？命名是否规范？
    6. 边界条件：极端输入是否能正确处理？

    输出格式：
    - 总体评价（优秀/良好/需要改进）
    - 具体问题列表（标注严重程度：高/中/低）
    - 改进建议（含代码示例）
    """,
    expected_output="代码审查报告（Markdown 格式，含具体改进建议）",
    agent=tester,
    context=[code_task]  # 依赖程序员的输出
)

# 组装团队
dev_crew = Crew(
    agents=[researcher, programmer, tester],
    tasks=[research_task, code_task, review_task],
    process=Process.sequential,  # 串行执行
    verbose=True
)
```

### 6. 运行并记录协作过程

```python
import json
from datetime import datetime

def run_dev_pipeline(requirement: str):
    """运行软件开发协作流水线"""
    result = dev_crew.kickoff(
        inputs={"user_requirement": requirement}
    )

    # 记录结果
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    output_file = f"dev_output_{timestamp}.md"

    with open(output_file, "w", encoding="utf-8") as f:
        f.write(f"# 软件开发协作输出\n\n")
        f.write(f"## 用户需求\n\n{requirement}\n\n")
        f.write(f"## 协作结果\n\n{result}\n")

    print(f"结果已保存到 {output_file}")
    return result

# 测试运行
result = run_dev_pipeline("""
    开发一个「AI 代码审查助手」：
    - 用户输入一段 Python 代码
    - AI 分析代码质量，给出评分（1-10）
    - 指出代码中的问题和改进建议
    - 支持 FastAPI 接口调用
""")
```

### 7. 分析协作质量

运行后分析以下几点：
- 研究员的需求分析是否全面？有没有遗漏的功能点？
- 程序员是否准确理解了设计文档？代码质量如何？
- 测试员发现了哪些问题？建议是否实用？
- 三个 Agent 之间的信息传递是否顺畅？

## 动手任务

- [ ] 定义三个 Agent（研究员、程序员、测试员）的角色设定
- [ ] 为每个 Agent 编写清晰的 backstory，确保职责分明
- [ ] 设计三个 Task 并设置 context 依赖关系
- [ ] 组装 Crew 并运行完整流水线
- [ ] 用 2-3 个不同的需求测试，对比输出质量
- [ ] 记录协作过程中的问题（如 Agent 之间信息丢失、理解偏差等）
- [ ] 尝试 Hierarchical 流程，对比与 Sequential 的差异
- [ ] 代码整理并上传 GitHub

## 推荐资源

1. 本周所有笔记和代码
2. [CrewAI 官方文档 - Tasks](https://docs.crewai.com/concepts/tasks)
3. [CrewAI 官方文档 - Crews](https://docs.crewai.com/concepts/crews)
4. [CrewAI GitHub 示例](https://github.com/crewAIInc/crewAI-examples)

## 前端类比

- **Multi-Agent 系统很像真实的团队协作，沟通成本和协作效率是核心问题**：就像前端团队中，产品经理写 PRD、前端开发写代码、测试工程师做 QA 一样。每个角色的输出是下一个角色的输入，信息在传递过程中可能丢失或变形。这和真实团队协作中「PRD 写不清楚导致开发理解偏差」的问题一模一样。

- **context 依赖关系就像 CI/CD Pipeline 的阶段依赖**：stage-1（构建）完成后才能执行 stage-2（测试）。CrewAI 的 context=[research_task] 告诉程序员：「研究员的输出是你的输入」，这和 `stage("test").dependsOn("build")` 是一个道理。

- **Agent 的 backstory 类似团队的角色 JD（职位描述）**：JD 写得越清晰，团队成员越清楚自己该做什么。同理，Agent 的 role + goal + backstory 写得越好，Agent 的输出质量越高。这是 Multi-Agent 系统优化的核心杠杆。

## 今日产出

一个完整的软件开发协作 Multi-Agent 系统，代码上传 GitHub

## 复习问题

1. 你的 Multi-Agent 系统中 Agent 之间如何传递信息？
2. 协作过程中有没有出现 Agent 决策不一致的情况？
3. 如何评估 Multi-Agent 系统的效果？

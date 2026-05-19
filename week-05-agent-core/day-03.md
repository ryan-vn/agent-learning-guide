---
title: 自定义工具开发实战
week: 5
day: 3
duration: 2-3小时
---

# 自定义工具开发实战

> 第 5 周 / Day 3 | 预计 2-3小时

## 学习目标

今天你将深入学习如何开发生产级的自定义工具。你将封装 HTTP API 调用、数据库查询、文件操作等常见场景为 Agent 工具，并学习使用 tenacity 库实现工具的错误处理和重试机制，让 Agent 的工具调用更加健壮可靠。

## 学习内容

### 1. 封装 HTTP API 调用为工具

在真实场景中，Agent 经常需要调用外部 API 获取数据。将 HTTP API 封装为工具时，需要注意参数校验、超时处理和错误返回。

```python
from langchain_core.tools import tool
import httpx

@tool
def search_web(query: str, num_results: int = 3) -> str:
    """搜索互联网获取最新信息。
    
    当用户询问需要实时数据的最新信息时使用此工具，如新闻、股价、赛事结果等。
    
    Args:
        query: 搜索关键词，应简洁明了
        num_results: 返回结果数量，默认 3 条
    
    Returns:
        搜索结果的摘要文本，每条结果包含标题和摘要
    """
    try:
        response = httpx.get(
            "https://api.example.com/search",
            params={"q": query, "n": num_results},
            timeout=10.0
        )
        response.raise_for_status()
        data = response.json()
        
        results = []
        for item in data.get("results", [])[:num_results]:
            results.append(f"- {item['title']}: {item['snippet']}")
        
        return "\n".join(results) if results else "未找到相关结果"
    
    except httpx.TimeoutException:
        return "搜索请求超时，请稍后重试"
    except httpx.HTTPStatusError as e:
        return f"搜索服务返回错误: {e.response.status_code}"
    except Exception as e:
        return f"搜索出错: {str(e)}"
```

### 2. 封装数据库查询为工具

Agent 可以通过数据库工具查询和操作数据。封装数据库工具时，要注意 SQL 注入防护和查询结果格式化。

```python
import sqlite3
from langchain_core.tools import tool

@tool
def query_database(sql_query: str) -> str:
    """查询业务数据库获取结构化数据。
    
    可用表: users(id, name, email, created_at), orders(id, user_id, amount, status, created_at)
    
    Args:
        sql_query: SQL 查询语句，只支持 SELECT 查询
    
    Returns:
        查询结果的 JSON 格式字符串，最多返回 50 条记录
    """
    # 安全检查：只允许 SELECT 语句
    if not sql_query.strip().upper().startswith("SELECT"):
        return "错误：只允许执行 SELECT 查询语句"
    
    try:
        conn = sqlite3.connect("business.db")
        cursor = conn.cursor()
        cursor.execute(sql_query)
        
        # 获取列名
        columns = [desc[0] for desc in cursor.description]
        rows = cursor.fetchmany(50)
        
        # 格式化为易读的文本
        result_lines = [f"| {' | '.join(columns)} |"]
        result_lines.append(f"| {'- | ' * len(columns)}")
        for row in rows:
            result_lines.append(f"| {' | '.join(str(v) for v in row)} |")
        
        conn.close()
        
        return "\n".join(result_lines) if rows else "查询结果为空"
    
    except sqlite3.Error as e:
        return f"数据库查询错误: {str(e)}"
```

### 3. 封装文件操作为工具

文件操作工具让 Agent 能够读写文件、搜索文件内容，这对于代码助手、文档处理等场景非常有用。

```python
import os
from pathlib import Path
from langchain_core.tools import tool

@tool
def read_file(file_path: str) -> str:
    """读取指定文件的内容。
    
    Args:
        file_path: 文件的绝对路径或相对路径
    
    Returns:
        文件内容文本，如果文件过大则返回前 5000 个字符
    """
    try:
        path = Path(file_path).expanduser().resolve()
        # 安全检查：防止读取敏感文件
        if not path.exists():
            return f"错误：文件 {file_path} 不存在"
        if path.is_dir():
            return f"错误：{file_path} 是一个目录，不是文件"
        
        content = path.read_text(encoding="utf-8")
        if len(content) > 5000:
            return content[:5000] + "\n\n...（文件过长，已截断）"
        return content
    except Exception as e:
        return f"读取文件错误: {str(e)}"

@tool
def search_files(directory: str, pattern: str) -> str:
    """在指定目录中搜索匹配的文件。
    
    Args:
        directory: 要搜索的目录路径
        pattern: 文件名匹配模式，支持通配符，如 "*.py"、"*.md"
    
    Returns:
        匹配的文件列表，每行一个完整路径
    """
    try:
        dir_path = Path(directory).expanduser().resolve()
        if not dir_path.is_dir():
            return f"错误：{directory} 不是一个有效的目录"
        
        matched = list(dir_path.rglob(pattern))
        if not matched:
            return f"在 {directory} 中未找到匹配 '{pattern}' 的文件"
        
        # 限制返回数量
        files = [str(f) for f in matched[:20]]
        return "\n".join(files)
    except Exception as e:
        return f"搜索文件错误: {str(e)}"
```

### 4. 学习工具的错误处理和重试机制（tenacity 库）

在生产环境中，外部 API 调用经常会因为网络抖动、服务限流等原因失败。使用 tenacity 库可以为工具添加自动重试机制。

```python
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type
import httpx

@tool
@retry(
    stop=stop_after_attempt(3),                    # 最多重试 3 次
    wait=wait_exponential(multiplier=1, min=1, max=10),  # 指数退避
    retry=retry_if_exception_type(httpx.TimeoutException),  # 只重试超时错误
)
def call_external_api(endpoint: str, params: dict = None) -> str:
    """调用外部 API 接口。
    
    此工具具有自动重试机制，遇到超时会自动重试最多 3 次。
    
    Args:
        endpoint: API 端点 URL
        params: 请求参数字典
    """
    response = httpx.get(endpoint, params=params, timeout=10.0)
    response.raise_for_status()
    return response.text
```

## 动手任务

- [ ] 封装一个 HTTP API 调用工具（可以对接真实或模拟 API）
- [ ] 封装一个数据库查询工具（用 SQLite 模拟业务数据）
- [ ] 封装文件操作工具（读取文件 + 搜索文件）
- [ ] 使用 tenacity 为至少一个工具添加重试机制
- [ ] 测试所有工具的错误场景（超时、无效参数、服务不可用）

## 推荐资源

1. [LangChain Tool Error Handling](https://python.langchain.com/docs/how_to/tool_runtime_error_handling/)
2. [tenacity - Python 重试库](https://github.com/jd/tenacity)

## 前端类比

- **工具开发就像写后端 API**：需要输入校验（validate params）、错误处理（try/catch）、返回值规范化（统一 response format）。你在前端调用后端 API 时最讨厌什么？不明确的错误信息、没有校验的参数、不稳定的接口。所以你写工具时也要避免这些问题。

- **tenacity ≈ axios-retry 或 SWR 的重试机制**：前端中你用 axios-retry 来自动重试失败的请求，用 SWR 的 errorRetry 来处理数据获取错误。tenacity 在 Python 中做的事情完全一样 —— 遇到可恢复的错误时自动重试，用指数退避避免雪崩。

- **工具设计原则：单一职责、描述清晰、错误友好**：这和前端组件设计原则一模一样。每个组件/工具只做一件事，props/description 清晰定义接口，出错时给出友好的提示而非 stack trace。

## 今日产出

构建一个包含 5+ 工具的工具集，每个工具有完善的错误处理

## 复习问题

1. 工具的错误处理为什么重要？不加会怎样？
2. tenacity 库的重试机制和前端的 axios-retry 有什么类似之处？
3. 工具的输入参数如何校验？

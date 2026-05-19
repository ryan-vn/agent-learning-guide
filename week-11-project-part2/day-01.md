---
title: 性能优化 & 错误处理
week: 11
day: 1
duration: 2-3小时
---

# 性能优化 & 错误处理

> 第 11 周 / Day 1 | 预计 2-3小时

## 学习目标

对综合项目进行性能优化和错误处理完善，让系统从「能跑」变成「能上线」。

## 学习内容

### 1. 添加 Redis 缓存

AI 应用中最大的性能瓶颈是 LLM API 调用（通常 1-10 秒）。通过 Redis 缓存可以大幅减少重复调用：

**缓存策略：**
- **LLM 响应缓存**：相同问题（或语义相似问题）直接返回缓存结果
- **Embedding 缓存**：相同文本的向量化结果缓存（Embedding 调用也花钱）
- **RAG 检索结果缓存**：相同查询的检索结果缓存
- **设置 TTL**：缓存不是永久的，根据业务设置过期时间（如 1 小时）

```python
import hashlib
import redis
import json

r = redis.Redis(host='localhost', port=6379, db=0)

def get_cache_key(prefix: str, content: str) -> str:
    """生成缓存键：prefix + 内容的 hash"""
    content_hash = hashlib.md5(content.encode()).hexdigest()[:12]
    return f"agent:{prefix}:{content_hash}"

def cached_llm_call(prompt: str, model_func):
    cache_key = get_cache_key("llm", prompt)
    cached = r.get(cache_key)
    if cached:
        return json.loads(cached)
    result = model_func(prompt)
    r.setex(cache_key, 3600, json.dumps(result))  # 1小时过期
    return result
```

### 2. 优雅的错误处理 & 降级策略

Agent 系统中工具调用可能失败（网络超时、API 限流、数据不存在），需要设计降级策略：

**错误处理层级：**
- **工具级重试**：单个工具调用失败，自动重试 2-3 次（tenacity）
- **工具级降级**：某个工具不可用时，尝试替代方案或跳过
- **Agent 级兜底**：所有工具都失败时，用纯 LLM 回答兜底
- **全局异常捕获**：FastAPI 的 exception_handler 捕获未预期错误

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(stop=stop_after_attempt(3), wait=wait_exponential(min=1, max=10))
def call_search_tool(query: str):
    """带重试的搜索工具调用"""
    # 网络请求可能失败，自动重试
    response = requests.get(f"https://api.search.com?q={query}", timeout=5)
    response.raise_for_status()
    return response.json()
```

### 3. 接入 LangFuse 链路追踪

在第 9 周你已经学习了 LangFuse，现在把它接入项目：

- 追踪每个用户请求的完整链路（意图识别 -> 检索 -> LLM 生成）
- 记录每一步的耗时和 Token 消耗
- 发现性能瓶颈（哪一步最慢？）

### 4. 性能测量

用数据说话，记录优化前后的对比：
- 平均响应时间（P50 / P90 / P99）
- 缓存命中率
- Token 消耗变化
- 错误率

## 动手任务

- [ ] 为 LLM 响应和 Embedding 添加 Redis 缓存
- [ ] 实现工具调用的重试和降级策略
- [ ] 接入 LangFuse 链路追踪
- [ ] 记录优化前后的性能对比数据

## 推荐资源

1. 复用第 9 周监控代码
2. 复用第 10 周项目实战代码
3. [tenacity 重试库文档](https://github.com/jd/tenacity)

## 前端类比

- **缓存策略** ≈ 前端的 HTTP 缓存 / Service Worker 缓存：相同请求直接返回缓存，减少网络开销
- **重试机制** ≈ axios-retry 或 SWR 的自动重试
- **降级策略** ≈ 前端的 Error Boundary + 骨架屏：主功能挂了给用户一个可接受的替代
- **性能测量** ≈ Lighthouse / Web Vitals：先测量，再优化，不凭感觉

## 今日产出

优化后的系统：响应速度提升 50%+，错误处理完善，有性能对比数据。

## 复习问题

1. 你在项目中做了哪些优化？效果如何？
2. 如果面试官问「你的系统有什么技术亮点」，你会怎么说？
3. 你的系统的性能瓶颈在哪里？

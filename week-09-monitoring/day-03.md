---
title: Token 消耗追踪 & 成本控制
week: 9
day: 3
duration: 2小时
---

# Token 消耗追踪 & 成本控制

> 第 9 周 / Day 3 | 预计 2小时

## 学习目标

- 理解 Token 消耗的产生环节和追踪方法
- 实现 Token 消耗统计中间件
- 学习 Prompt 缓存策略，设计成本控制方案（日预算、用户配额）

## 学习内容

### 1. Token 消耗在哪里产生

```
一个 Agent 请求的 Token 消耗分析：

┌──────────────────────────────────────────────────────────┐
│  用户: "帮我分析 React 19 的新特性"                         │
│                                                          │
│  [1] System Prompt (每次请求都要发送)                      │
│      → ~200 tokens                                       │
│                                                          │
│  [2] 对话历史 (之前的消息)                                  │
│      → ~500 tokens (5 轮对话)                             │
│                                                          │
│  [3] RAG 检索到的文档片段                                  │
│      → ~1000 tokens (3 个 chunk)                         │
│                                                          │
│  [4] LLM 第一次调用 (意图识别 + 工具选择)                   │
│      Input: ~1700 tokens                                 │
│      Output: ~50 tokens                                  │
│                                                          │
│  [5] 工具调用结果 (web_search 返回内容)                     │
│      → ~500 tokens (注入到下一次 LLM 调用)                 │
│                                                          │
│  [6] LLM 第二次调用 (基于工具结果生成回答)                   │
│      Input: ~2750 tokens                                 │
│      Output: ~300 tokens                                 │
│                                                          │
│  ══════════════════════════════════════════════════════   │
│  总计: Input ~4450 + Output ~350 = ~4800 tokens          │
│  按智谱 glm-4 定价: ~0.024 元/次                         │
└──────────────────────────────────────────────────────────┘
```

### 2. LangChain Token 使用追踪

```python
from langchain_community.chat_models import ChatZhipuAI
from langchain_core.messages import HumanMessage, SystemMessage

llm = ChatZhipuAI(model="glm-4", temperature=0.7)

# 方法 1: 从 response_metadata 获取 Token 用量
response = llm.invoke("你好")
print(response.response_metadata)
# {'token_usage': {'prompt_tokens': 5, 'completion_tokens': 10, 'total_tokens': 15}}

prompt_tokens = response.response_metadata.get("token_usage", {}).get("prompt_tokens", 0)
completion_tokens = response.response_metadata.get("token_usage", {}).get("completion_tokens", 0)

# 方法 2: 使用 get_num_tokens() 预估 Token 数
from langchain_community.callbacks import get_openai_callback

with get_openai_callback() as cb:
    result = llm.invoke("写一首关于春天的诗")
    print(f"Token 用量: {cb.total_tokens}")
    print(f"Prompt Tokens: {cb.prompt_tokens}")
    print(f"Completion Tokens: {cb.completion_tokens}")
    print(f"预估成本: ${cb.total_cost}")
```

### 3. Token 消耗统计服务

```python
from dataclasses import dataclass, field
from datetime import date
from collections import defaultdict
import json

@dataclass
class TokenUsageRecord:
    request_id: str
    user_id: str
    model: str
    prompt_tokens: int
    completion_tokens: int
    total_tokens: int
    timestamp: str
    endpoint: str

class TokenTracker:
    """Token 消耗追踪器"""
    
    def __init__(self):
        # 按日期统计
        self.daily_usage: dict[str, dict] = defaultdict(lambda: {
            "total_tokens": 0,
            "total_cost": 0.0,
            "request_count": 0,
        })
        # 按用户统计
        self.user_usage: dict[str, dict] = defaultdict(lambda: {
            "total_tokens": 0,
            "request_count": 0,
        })
        # 按接口统计
        self.endpoint_usage: dict[str, dict] = defaultdict(lambda: {
            "total_tokens": 0,
            "request_count": 0,
            "avg_latency_ms": 0,
        })
    
    def record(self, record: TokenUsageRecord):
        today = record.timestamp[:10]
        
        # 更新日统计
        self.daily_usage[today]["total_tokens"] += record.total_tokens
        self.daily_usage[today]["request_count"] += 1
        self.daily_usage[today]["total_cost"] += self._estimate_cost(
            record.model, record.prompt_tokens, record.completion_tokens
        )
        
        # 更新用户统计
        self.user_usage[record.user_id]["total_tokens"] += record.total_tokens
        self.user_usage[record.user_id]["request_count"] += 1
    
    def _estimate_cost(self, model: str, prompt: int, completion: int) -> float:
        """估算成本（基于智谱定价）"""
        prices = {
            "glm-4": {"input": 0.0001, "output": 0.0001},      # 每 token 单价
            "glm-4-flash": {"input": 0.00001, "output": 0.00001},
        }
        price = prices.get(model, prices["glm-4"])
        return prompt * price["input"] + completion * price["output"]
    
    def get_daily_report(self, date_str: str) -> dict:
        return self.daily_usage.get(date_str, {
            "total_tokens": 0, "total_cost": 0, "request_count": 0
        })
    
    def get_user_report(self, user_id: str) -> dict:
        return self.user_usage.get(user_id, {
            "total_tokens": 0, "request_count": 0
        })
    
    def check_budget(self, date_str: str, daily_budget_tokens: int) -> bool:
        """检查是否超出日预算"""
        usage = self.daily_usage[date_str]["total_tokens"]
        return usage < daily_budget_tokens


# 全局追踪器实例
token_tracker = TokenTracker()
```

### 4. Token 统计中间件

```python
from fastapi import Request
from starlette.middleware.base import BaseHTTPMiddleware
import time, uuid

class TokenTrackingMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request_id = str(uuid.uuid4())[:8]
        start_time = time.time()
        
        # 在请求状态中存储 request_id
        request.state.request_id = request_id
        
        response = await call_next(request)
        
        # 从响应头读取 Token 用量（由 LLM 服务层设置）
        tokens_used = response.headers.get("X-Tokens-Used", "0")
        
        print(json.dumps({
            "event": "token_usage",
            "request_id": request_id,
            "tokens": int(tokens_used),
            "path": request.url.path,
            "duration_ms": round((time.time() - start_time) * 1000, 2),
        }, ensure_ascii=False))
        
        return response
```

### 5. Prompt 缓存策略

```python
import hashlib
import json
from functools import lru_cache

class PromptCache:
    """Prompt 缓存：相同输入直接返回缓存结果"""
    
    def __init__(self, max_size: int = 1000):
        self._cache = {}
        self._max_size = max_size
        self._hits = 0
        self._misses = 0
    
    def _make_key(self, prompt: str, model: str, temperature: float) -> str:
        """生成缓存键"""
        raw = f"{model}:{temperature}:{prompt}"
        return hashlib.md5(raw.encode()).hexdigest()
    
    def get(self, prompt: str, model: str, temperature: float) -> str | None:
        key = self._make_key(prompt, model, temperature)
        if key in self._cache:
            self._hits += 1
            return self._cache[key]
        self._misses += 1
        return None
    
    def set(self, prompt: str, model: str, temperature: float, response: str):
        key = self._make_key(prompt, model, temperature)
        if len(self._cache) >= self._max_size:
            # 简单的 LRU：删除最早的条目
            oldest_key = next(iter(self._cache))
            del self._cache[oldest_key]
        self._cache[key] = response
    
    @property
    def hit_rate(self) -> float:
        total = self._hits + self._misses
        return self._hits / total if total > 0 else 0.0
    
    @property
    def stats(self) -> dict:
        return {
            "hits": self._hits,
            "misses": self._misses,
            "hit_rate": f"{self.hit_rate:.1%}",
            "cache_size": len(self._cache),
        }


# 使用示例
prompt_cache = PromptCache()

async def cached_llm_call(prompt: str, model: str = "glm-4", temperature: float = 0.7):
    # 尝试从缓存获取
    cached = prompt_cache.get(prompt, model, temperature)
    if cached:
        return cached, True  # 返回结果和缓存命中标记
    
    # 缓存未命中，调用 LLM
    response = await llm.ainvoke(prompt)
    result = response.content
    
    # 写入缓存（只有 temperature=0 时缓存才有意义）
    if temperature == 0:
        prompt_cache.set(prompt, model, temperature, result)
    
    return result, False
```

### 6. 成本控制方案

```python
class CostController:
    """成本控制器：日预算 + 用户配额"""
    
    def __init__(
        self,
        daily_budget_tokens: int = 1_000_000,  # 日预算 100 万 tokens
        user_quota_tokens: int = 50_000,        # 每用户日配额 5 万 tokens
    ):
        self.daily_budget = daily_budget_tokens
        self.user_quota = user_quota_tokens
    
    def check_request(
        self,
        user_id: str,
        estimated_tokens: int,
        tracker: TokenTracker
    ) -> tuple[bool, str]:
        """检查请求是否允许执行"""
        today = time.strftime("%Y-%m-%d")
        
        # 检查日预算
        daily_usage = tracker.get_daily_report(today)
        if daily_usage["total_tokens"] + estimated_tokens > self.daily_budget:
            return False, "系统日 Token 预算已用完，请明天再试"
        
        # 检查用户配额
        user_usage = tracker.get_user_report(user_id)
        if user_usage["total_tokens"] + estimated_tokens > self.user_quota:
            return False, f"您的 Token 配额已用完（{self.user_quota} tokens/天）"
        
        return True, "OK"


# 在 API 中使用
cost_controller = CostController()

@app.post("/chat")
async def chat(request: Request, body: ChatRequest):
    # 预估 Token 消耗（粗略：输入字数 * 2）
    estimated = len(body.message) * 2
    
    allowed, message = cost_controller.check_request("user-123", estimated, token_tracker)
    if not allowed:
        raise HTTPException(status_code=429, detail=message)
    
    # 正常处理请求...
```

### 7. Token 消耗预估参考

| 模型 | 输入价格 (元/千token) | 输出价格 (元/千token) | 适合场景 |
|------|----------------------|----------------------|---------|
| glm-4-flash | 0.001 | 0.001 | 简单对话、分类 |
| glm-4 | 0.1 | 0.1 | 复杂推理、代码生成 |
| glm-4-plus | 0.5 | 0.5 | 高质量生成 |

## 动手任务

- [ ] 实现 TokenTracker，追踪每次 LLM 调用的 Token 消耗
- [ ] 实现 PromptCache，对 temperature=0 的请求进行缓存
- [ ] 实现 CostController，添加日预算和用户配额检查
- [ ] 创建命令行统计面板，能按日/按用户查看 Token 消耗
- [ ] 测试缓存命中率，目标 > 30%（用重复问题测试）

## 推荐资源

1. LangChain Token 使用追踪：https://python.langchain.com/docs/how_to/chat_token_usage_tracking/
2. LiteLLM 缓存文档：https://docs.litellm.ai/docs/caching
3. 智谱 API 定价：https://open.bigmodel.cn/pricing

## 前端类比

- Token 消耗 ≈ 前端的带宽消耗，需要持续监控
- Prompt 缓存 ≈ HTTP 缓存（相同请求直接返回缓存结果，减少重复计算）
- 日预算 / 用户配额 ≈ 前端的 API Rate Limit（如 GitHub API 每小时 5000 次）
- Token 统计面板 ≈ 前端的 Chrome DevTools Network 面板（查看请求大小和数量）

## 今日产出

实现 Token 消耗统计系统（命令行版），包含追踪、缓存、成本控制三大功能，能按日/按用户查看消耗。

## 复习问题

1. Token 消耗在哪些环节产生？
2. Prompt 缓存为什么能省钱？
3. 如何估算一个 Agent 系统的月度成本？

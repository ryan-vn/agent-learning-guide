---
title: Redis 缓存策略
week: 9
day: 4
duration: 2小时
---

# Redis 缓存策略

> 第 9 周 / Day 4 | 预计 2小时

## 学习目标

- 学习 Redis 基础（String、Hash、过期策略）
- 为 LLM 响应和 Embedding 结果添加 Redis 缓存
- 实现缓存命中率统计和缓存策略管理

## 学习内容

### 1. Redis 基础概念

```
Redis 是什么？
  - 内存键值数据库，读写速度极快（~10万次/秒）
  - 支持多种数据结构：String、Hash、List、Set、Sorted Set
  - 支持过期策略（TTL）：自动清理过期数据

Redis 在 AI 应用中的用途：
  ┌─────────────────────────────────────────┐
  │  1. LLM 响应缓存                         │
  │     相同问题 -> 直接返回缓存答案           │
  │                                          │
  │  2. Embedding 向量缓存                    │
  │     相同文本 -> 直接返回向量，不重复调用     │
  │                                          │
  │  3. 会话状态存储                          │
  │     用户对话历史 -> Redis 存储              │
  │                                          │
  │  4. 限流计数器                            │
  │     每分钟请求次数 -> Redis 计数           │
  └─────────────────────────────────────────┘
```

### 2. Redis 基本操作

```python
import redis

# 连接 Redis
r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)

# String 操作
r.set("key", "value")                    # 设置键值
r.get("key")                             # 获取值
r.setex("key", 3600, "value")            # 设置键值，60 分钟后过期
r.ttl("key")                             # 查看剩余过期时间（秒）
r.delete("key")                          # 删除键

# Hash 操作（适合存储结构化数据）
r.hset("user:123", mapping={
    "name": "vincent",
    "role": "developer",
    "token_quota": 50000,
})
r.hget("user:123", "name")               # 获取单个字段
r.hgetall("user:123")                    # 获取所有字段

# 自增操作（适合限流计数）
r.incr("rate_limit:user:123")            # 计数 +1
r.expire("rate_limit:user:123", 60)      # 60 秒后过期（即每分钟窗口）
```

### 3. Redis 过期策略

| 策略 | 说明 | 适用场景 |
|------|------|---------|
| 固定过期（TTL） | 设定 N 秒后自动删除 | LLM 缓存（知识可能变化） |
| 滑动过期 | 每次访问刷新过期时间 | 会话状态（活跃用户不丢失） |
| LRU 淘汰 | 内存满时淘汰最近最少使用 | 内存受限的场景 |
| 不过期 | 手动管理 | 配置数据 |

### 4. LLM 响应缓存

```python
import redis
import hashlib
import json
import time

class LLMCache:
    """基于 Redis 的 LLM 响应缓存"""
    
    def __init__(self, redis_client: redis.Redis, ttl: int = 3600):
        self.redis = redis_client
        self.ttl = ttl
        self._hits = 0
        self._misses = 0
        self._prefix = "llm:cache:"
    
    def _make_key(self, prompt: str, model: str, temperature: float) -> str:
        """生成缓存键：hash(模型+温度+提示词)"""
        raw = f"{model}:{temperature}:{prompt}"
        hash_val = hashlib.md5(raw.encode()).hexdigest()
        return f"{self._prefix}{hash_val}"
    
    def get(self, prompt: str, model: str = "glm-4", 
            temperature: float = 0.0) -> dict | None:
        """获取缓存的 LLM 响应"""
        key = self._make_key(prompt, model, temperature)
        cached = self.redis.get(key)
        
        if cached:
            self._hits += 1
            data = json.loads(cached)
            return {
                "content": data["content"],
                "tokens": data["tokens"],
                "from_cache": True,
            }
        
        self._misses += 1
        return None
    
    def set(self, prompt: str, content: str, tokens: int,
            model: str = "glm-4", temperature: float = 0.0):
        """缓存 LLM 响应"""
        key = self._make_key(prompt, model, temperature)
        data = json.dumps({
            "content": content,
            "tokens": tokens,
            "cached_at": time.time(),
        }, ensure_ascii=False)
        
        # 只缓存 temperature=0 的确定性结果
        if temperature == 0:
            self.redis.setex(key, self.ttl, data)
    
    def invalidate(self, prompt: str, model: str = "glm-4"):
        """手动使缓存失效"""
        key = self._make_key(prompt, model, 0.0)
        self.redis.delete(key)
    
    @property
    def stats(self) -> dict:
        total = self._hits + self._misses
        return {
            "hits": self._hits,
            "misses": self._misses,
            "hit_rate": f"{(self._hits / total * 100):.1f}%" if total > 0 else "0%",
        }


# FastAPI 依赖注入
def get_llm_cache() -> LLMCache:
    redis_client = redis.Redis(host="redis", port=6379, db=0, decode_responses=True)
    return LLMCache(redis_client, ttl=3600)


# 在路由中使用
@app.post("/chat")
async def chat(body: ChatRequest, cache: LLMCache = Depends(get_llm_cache)):
    # 只对确定性请求缓存
    if body.temperature == 0:
        cached = cache.get(body.message, model="glm-4", temperature=0)
        if cached:
            return cached
    
    # 调用 LLM
    result = await llm.ainvoke(body.message)
    response = {
        "content": result.content,
        "tokens": result.response_metadata.get("token_usage", {}).get("total_tokens", 0),
        "from_cache": False,
    }
    
    # 写入缓存
    if body.temperature == 0:
        cache.set(body.message, response["content"], response["tokens"])
    
    return response
```

### 5. Embedding 缓存

```python
class EmbeddingCache:
    """Embedding 向量缓存"""
    
    def __init__(self, redis_client: redis.Redis, ttl: int = 86400 * 7):
        self.redis = redis_client
        self.ttl = ttl  # 7 天过期（文本向量变化少）
        self._prefix = "embedding:cache:"
    
    def _make_key(self, text: str, model: str) -> str:
        hash_val = hashlib.md5(f"{model}:{text}".encode()).hexdigest()
        return f"{self._prefix}{hash_val}"
    
    def get(self, text: str, model: str = "embedding-3") -> list[float] | None:
        """获取缓存的 Embedding 向量"""
        key = self._make_key(text, model)
        cached = self.redis.get(key)
        if cached:
            return json.loads(cached)
        return None
    
    def set(self, text: str, embedding: list[float], model: str = "embedding-3"):
        """缓存 Embedding 向量"""
        key = self._make_key(text, model)
        self.redis.setex(key, self.ttl, json.dumps(embedding))
    
    def batch_get(self, texts: list[str], model: str = "embedding-3") -> tuple[list, list[int]]:
        """批量获取缓存，返回 (缓存结果, 未命中的索引)"""
        cached_results = [None] * len(texts)
        miss_indices = []
        
        for i, text in enumerate(texts):
            cached = self.get(text, model)
            if cached:
                cached_results[i] = cached
            else:
                miss_indices.append(i)
        
        return cached_results, miss_indices
```

### 6. 会话状态存储

```python
class SessionStore:
    """基于 Redis 的会话存储"""
    
    def __init__(self, redis_client: redis.Redis, ttl: int = 3600):
        self.redis = redis_client
        self.ttl = ttl
        self._prefix = "session:"
    
    def get_messages(self, session_id: str) -> list[dict]:
        """获取会话消息历史"""
        key = f"{self._prefix}{session_id}"
        data = self.redis.lrange(key, 0, -1)
        return [json.loads(msg) for msg in data]
    
    def add_message(self, session_id: str, role: str, content: str):
        """添加消息到会话"""
        key = f"{self._prefix}{session_id}"
        message = json.dumps({"role": role, "content": content}, ensure_ascii=False)
        self.redis.rpush(key, message)
        self.redis.expire(key, self.ttl)  # 滑动过期
    
    def clear_session(self, session_id: str):
        """清除会话"""
        key = f"{self._prefix}{session_id}"
        self.redis.delete(key)
    
    def trim_session(self, session_id: str, max_messages: int = 20):
        """限制会话消息数量（保留最近的 N 条）"""
        key = f"{self._prefix}{session_id}"
        self.redis.ltrim(key, -max_messages, -1)
```

### 7. 缓存键设计规范

```
缓存键命名规范: {业务}:{类型}:{标识}

LLM 响应缓存:  llm:cache:{md5(model:temp:prompt)}
Embedding 缓存: embedding:cache:{md5(model:text)}
会话存储:      session:{session_id}
限流计数:      rate_limit:{user_id}:{minute}
Token 统计:    token_usage:{date}:{user_id}
```

## 动手任务

- [ ] 使用 Docker 启动 Redis（`docker run -d -p 6379:6379 redis:7-alpine`）
- [ ] 实现 LLMCache，对 temperature=0 的请求进行缓存
- [ ] 实现 EmbeddingCache，缓存 Embedding 向量结果
- [ ] 实现 SessionStore，将会话状态从内存迁移到 Redis
- [ ] 添加缓存命中率统计接口 GET /cache/stats
- [ ] 测试缓存效果，用重复问题验证命中率 > 30%

## 推荐资源

1. Redis 官方文档：https://redis.io/documentation
2. FastAPI + Redis 教程：https://testdriven.io/blog/fastapi-redis/
3. Redis Python 客户端：https://redis.readthedocs.io/

## 前端类比

- Redis 缓存 ≈ 前端的 Service Worker / HTTP Cache
- 缓存键设计 ≈ 前端的 cache key（如 SWR 的 key 规则）
- TTL 过期策略 ≈ 前端的 `cache-control: max-age=3600`
- 滑动过期 ≈ 前端的 session 超时（活跃用户自动续期）
- LRU 淘汰 ≈ 浏览器缓存空间不足时淘汰最久未用的资源
- 批量缓存查询 ≈ 前端的 Promise.all + 缓存检查

## 今日产出

为 Agent API 添加 Redis 缓存层，包含 LLM 缓存、Embedding 缓存、会话存储三大功能，缓存命中率 > 30%。

## 复习问题

1. Redis 的过期策略有哪些？
2. 缓存键应该如何设计？
3. 什么时候不能用缓存？

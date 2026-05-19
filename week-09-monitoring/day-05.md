---
title: 综合监控实践
week: 9
day: 5
duration: 2小时
---

# 综合监控实践

> 第 9 周 / Day 5 | 预计 2小时

## 学习目标

整合本周学习的所有监控能力——链路追踪、结构化日志、Token 统计和缓存体系，构建一个统一的监控仪表盘。制定监控告警规则，编写监控最佳实践总结文档。

## 学习内容

### 1. 可观测性三支柱

生产级的监控系统通常包含三大支柱：

- **日志（Logs）**：记录离散的事件，用于事后排查。如「某次 LLM 调用返回了错误」
- **指标（Metrics）**：可聚合的数值数据，用于趋势分析和告警。如「QPS、P99 延迟、错误率」
- **追踪（Traces）**：记录请求的完整调用链路，用于性能分析和 Debug。如「这个请求经过了哪些步骤、每步耗时多少」

对于 AI Agent 应用，还需要第四个支柱：
- **评估（Evaluation）**：评估 Agent 输出的质量，如 Faithfulness、Answer Relevancy（第 5 周学过 RAGAs）

### 2. 整合监控能力

将本周所有监控能力整合到一个统一的管理模块中：

```python
# app/core/monitoring.py
from langfuse.callback import CallbackHandler
from structlog import get_logger
import redis

logger = structlog.get_logger()

class MonitoringManager:
    """统一的监控管理器"""

    def __init__(self, settings):
        # 链路追踪
        self.langfuse_handler = CallbackHandler(
            public_key=settings.LANGFUSE_PUBLIC_KEY,
            secret_key=settings.LANGFUSE_SECRET_KEY,
            host=settings.LANGFUSE_HOST,
        )

        # Token 追踪
        self.token_tracker = TokenTracker()

        # 缓存
        self.llm_cache = LLMCache(redis.from_url(settings.REDIS_URL))
        self.embed_cache = EmbeddingCache(redis.from_url(settings.REDIS_URL))

    def get_callbacks(self):
        """获取所有回调处理器"""
        return [self.langfuse_handler, self.token_tracker]

    def get_stats(self) -> dict:
        """获取所有监控指标"""
        return {
            "tokens": {
                "total_prompt": self.token_tracker.total_prompt_tokens,
                "total_completion": self.token_tracker.total_completion_tokens,
                "total_calls": self.token_tracker.total_calls,
            },
            "cache": {
                "llm_hit_rate": f"{self.llm_cache.hit_rate:.1%}",
                "llm_hits": self.llm_cache.hits,
                "llm_misses": self.llm_cache.misses,
            },
        }

# 全局单例
monitoring = MonitoringManager(settings)
```

### 3. 命令行监控仪表盘

使用 `rich` 库实现一个简单的命令行仪表盘：

```python
# pip install rich
from rich.console import Console
from rich.table import Table
from rich.panel import Panel

console = Console()

def display_dashboard(stats: dict):
    console.clear()
    console.print(Panel("[bold blue]Agent API 监控仪表盘[/bold blue]"))

    # Token 统计表
    token_table = Table(title="Token 消耗统计")
    token_table.add_column("指标", style="cyan")
    token_table.add_column("值", style="green")
    token_table.add_row("总 Prompt Token", str(stats["tokens"]["total_prompt"]))
    token_table.add_row("总 Completion Token", str(stats["tokens"]["total_completion"]))
    token_table.add_row("总调用次数", str(stats["tokens"]["total_calls"]))
    console.print(token_table)

    # 缓存统计表
    cache_table = Table(title="缓存统计")
    cache_table.add_column("指标", style="cyan")
    cache_table.add_column("值", style="green")
    cache_table.add_row("LLM 缓存命中率", stats["cache"]["llm_hit_rate"])
    cache_table.add_row("缓存命中次数", str(stats["cache"]["llm_hits"]))
    cache_table.add_row("缓存未命中次数", str(stats["cache"]["llm_misses"]))
    console.print(cache_table)

# 定时刷新（每 5 秒）
import time
while True:
    stats = requests.get("http://localhost:8000/stats/all").json()
    display_dashboard(stats)
    time.sleep(5)
```

### 4. 监控告警规则

定义关键告警阈值，当指标异常时自动通知：

```python
# app/core/alerting.py

class AlertRule:
    def __init__(self, name, metric, threshold, operator=">"):
        self.name = name
        self.metric = metric
        self.threshold = threshold
        self.operator = operator

# 告警规则配置
ALERT_RULES = [
    AlertRule("错误率过高", "error_rate", 0.05),         # 错误率 > 5%
    AlertRule("P99 延迟过高", "p99_latency_ms", 5000),   # P99 延迟 > 5s
    AlertRule("Token 日消耗超预算", "daily_tokens", 800000),  # 日 Token > 80 万
    AlertRule("缓存命中率过低", "cache_hit_rate", 0.1, "<"),  # 命中率 < 10%
]

def check_alerts(stats: dict) -> list[str]:
    """检查所有告警规则"""
    alerts = []

    # 检查错误率
    error_rate = stats.get("error_rate", 0)
    if error_rate > 0.05:
        alerts.append(f"[ALERT] 错误率 {error_rate:.1%} 超过阈值 5%")

    # 检查 Token 消耗
    daily_tokens = stats.get("daily_tokens", 0)
    if daily_tokens > 800000:
        alerts.append(f"[ALERT] Token 日消耗 {daily_tokens} 超过预算 80 万")

    # 检查缓存命中率
    hit_rate = stats.get("cache_hit_rate", 1.0)
    if hit_rate < 0.1:
        alerts.append(f"[ALERT] 缓存命中率 {hit_rate:.1%} 过低")

    return alerts
```

### 5. 监控最佳实践总结

```python
# 监控最佳实践清单

BEST_PRACTICES = """
AI Agent 应用监控最佳实践：

1. 日志
   - 使用结构化 JSON 日志，方便日志平台采集
   - 开发环境 DEBUG，生产环境 INFO
   - LLM 调用要记录完整 prompt/response（DEBUG 级别）
   - 每个请求生成唯一 request_id，贯穿整个调用链

2. 链路追踪
   - 使用 LangFuse/LangSmith 追踪每次 Agent 调用
   - 记录每个步骤的耗时和 Token 消耗
   - 为 Trace 添加有意义的 tags（如 session_id, user_id）

3. Token 管理
   - 实时监控每次 LLM 调用的 Token 消耗
   - 设置日预算和用户配额
   - 实现缓存策略降低 Token 成本
   - 定期分析高消耗请求，优化 Prompt

4. 缓存
   - LLM 响应和 Embedding 结果都应该缓存
   - 根据数据时效性设置合理的 TTL
   - 监控缓存命中率，目标 > 30%
   - 实时数据（天气、股票）不应缓存

5. 告警
   - 错误率 > 5% 立即告警
   - Token 消耗接近日预算 80% 告警
   - API 响应 P99 > 5s 告警
"""
```

## 动手任务

- [ ] 创建 `monitoring.py` 统一管理所有监控组件
- [ ] 实现命令行监控仪表盘（使用 rich 库）
- [ ] 实现 `/stats/all` 接口返回所有监控指标的汇总
- [ ] 定义 3-5 条告警规则，实现告警检查逻辑
- [ ] 编写监控最佳实践总结文档
- [ ] 运行仪表盘，发送测试请求观察指标变化

## 推荐资源

1. 可观测性三支柱: https://www.cncf.io/wp-content/uploads/2022/06/observability_pillars_final.pdf
2. LangFuse Dashboard: https://langfuse.com/docs/traces
3. Rich 库文档: https://rich.readthedocs.io/
4. Grafana + Prometheus: https://grafana.com/tutorials/grafana-fundamentals/

## 前端类比

- **可观测性三支柱**（日志、指标、追踪）对应前端的：Console 日志、Performance API（FCP/LCP 指标）、Sentry Error Tracking
- **监控仪表盘** 类似前端的 Chrome DevTools Performance 面板，可视化查看系统运行状况
- **告警规则** 类似 Sentry 的 Alert Rules 或 Lighthouse 的 CI 阈值检查，指标异常时自动通知
- **有了监控才能做性能优化**，否则就是盲人摸象。这和前端性能优化一个道理：先 Lighthouse 跑分，再针对性优化

## 今日产出

## 复习问题

1. 一个完整的 AI 应用监控体系应该包含哪些部分？
2. 如何用监控数据来优化 Agent 的性能和成本？
3. 生产环境的监控和开发环境有什么不同？

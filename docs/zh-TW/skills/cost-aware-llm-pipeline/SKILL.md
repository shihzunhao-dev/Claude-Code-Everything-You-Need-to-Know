---
name: cost-aware-llm-pipeline
description: LLM API 使用的成本最佳化模式——依任務複雜度路由模型、預算追蹤、重試邏輯和 prompt caching。
origin: ECC
---

# 成本感知 LLM Pipeline

在維持品質的同時控制 LLM API 成本的模式。將模型路由、預算追蹤、重試邏輯和 prompt caching 組合成可組合的 pipeline。

## 何時啟用

- 建構呼叫 LLM API（Claude、GPT 等）的應用程式
- 處理複雜度不一的批次項目
- 需要在 API 支出預算內運作
- 在不犧牲複雜任務品質的情況下最佳化成本

## 核心概念

### 1. 依任務複雜度路由模型

自動為簡單任務選擇較便宜的模型，將昂貴的模型保留給複雜任務。

```python
MODEL_SONNET = "claude-sonnet-4-6"
MODEL_HAIKU = "claude-haiku-4-5-20251001"

_SONNET_TEXT_THRESHOLD = 10_000  # 字元數
_SONNET_ITEM_THRESHOLD = 30     # 項目數

def select_model(
    text_length: int,
    item_count: int,
    force_model: str | None = None,
) -> str:
    """依任務複雜度選擇模型。"""
    if force_model is not None:
        return force_model
    if text_length >= _SONNET_TEXT_THRESHOLD or item_count >= _SONNET_ITEM_THRESHOLD:
        return MODEL_SONNET  # 複雜任務
    return MODEL_HAIKU  # 簡單任務（便宜 3-4 倍）
```

### 2. 不可變的成本追蹤

使用凍結資料類別追蹤累計支出。每次 API 呼叫回傳新的追蹤器——絕不改變狀態。

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CostRecord:
    model: str
    input_tokens: int
    output_tokens: int
    cost_usd: float

@dataclass(frozen=True, slots=True)
class CostTracker:
    budget_limit: float = 1.00
    records: tuple[CostRecord, ...] = ()

    def add(self, record: CostRecord) -> "CostTracker":
        """回傳帶新增紀錄的新追蹤器（絕不改變 self）。"""
        return CostTracker(
            budget_limit=self.budget_limit,
            records=(*self.records, record),
        )

    @property
    def total_cost(self) -> float:
        return sum(r.cost_usd for r in self.records)

    @property
    def over_budget(self) -> bool:
        return self.total_cost > self.budget_limit
```

### 3. 精確的重試邏輯

只對暫時性錯誤重試。對認證或錯誤請求錯誤快速失敗。

```python
from anthropic import (
    APIConnectionError,
    InternalServerError,
    RateLimitError,
)

_RETRYABLE_ERRORS = (APIConnectionError, RateLimitError, InternalServerError)
_MAX_RETRIES = 3

def call_with_retry(func, *, max_retries: int = _MAX_RETRIES):
    """只對暫時性錯誤重試，其他情況快速失敗。"""
    for attempt in range(max_retries):
        try:
            return func()
        except _RETRYABLE_ERRORS:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # 指數退避
    # AuthenticationError、BadRequestError 等 → 立即拋出
```

### 4. Prompt Caching

快取長系統 prompt，避免每次請求都重新發送。

```python
messages = [
    {
        "role": "user",
        "content": [
            {
                "type": "text",
                "text": system_prompt,
                "cache_control": {"type": "ephemeral"},  # 快取此內容
            },
            {
                "type": "text",
                "text": user_input,  # 可變部分
            },
        ],
    }
]
```

## 組合

在單一 pipeline 函式中組合所有四種技術：

```python
def process(text: str, config: Config, tracker: CostTracker) -> tuple[Result, CostTracker]:
    # 1. 路由模型
    model = select_model(len(text), estimated_items, config.force_model)

    # 2. 檢查預算
    if tracker.over_budget:
        raise BudgetExceededError(tracker.total_cost, tracker.budget_limit)

    # 3. 帶重試 + caching 的呼叫
    response = call_with_retry(lambda: client.messages.create(
        model=model,
        messages=build_cached_messages(system_prompt, text),
    ))

    # 4. 追蹤成本（不可變）
    record = CostRecord(model=model, input_tokens=..., output_tokens=..., cost_usd=...)
    tracker = tracker.add(record)

    return parse_result(response), tracker
```

## 定價參考（2025-2026）

| 模型 | 輸入（$/100萬 token） | 輸出（$/100萬 token） | 相對成本 |
|------|---------------------|---------------------|---------|
| Haiku 4.5 | $0.80 | $4.00 | 1x |
| Sonnet 4.6 | $3.00 | $15.00 | ~4x |
| Opus 4.5 | $15.00 | $75.00 | ~19x |

## 最佳實踐

- **從最便宜的模型開始**，只有在達到複雜度閾值時才路由到昂貴的模型
- **設定明確的預算限制**，在批次處理前設定——提早失敗而非過度支出
- **記錄模型選擇決策**，以便根據真實資料調整閾值
- **對超過 1024 token 的系統 prompt 使用 prompt caching**——可節省成本和延遲
- **絕不對認證或驗證錯誤重試**——只對暫時性失敗（網路、速率限制、伺服器錯誤）

## 應避免的反模式

- 不論複雜度，對所有請求使用最昂貴的模型
- 對所有錯誤重試（在永久性失敗上浪費預算）
- 改變成本追蹤狀態（使除錯和審計困難）
- 在整個程式碼庫中硬編碼模型名稱（使用常數或設定）
- 對重複性系統 prompt 忽視 prompt caching

## 何時使用

- 任何呼叫 Claude、OpenAI 或類似 LLM API 的應用程式
- 成本快速累積的批次處理 pipeline
- 需要智慧路由的多模型架構
- 需要預算防護的生產環境系統

---
name: regex-vs-llm-structured-text
description: 解析結構化文字時在 regex 和 LLM 之間做選擇的決策框架——從 regex 開始，只對低信心邊緣案例使用 LLM。
origin: ECC
---

# Regex 與 LLM 的結構化文字解析

解析結構化文字（測驗、表單、發票、文件）的實用決策框架。核心洞見：regex 能廉價且確定性地處理 95-98% 的案例。昂貴的 LLM 呼叫保留給剩餘的邊緣案例。

## 啟動時機

- 解析具有重複模式的結構化文字（問題、表單、表格）
- 決定文字擷取時使用 regex 還是 LLM
- 建立結合兩種方式的混合 pipeline
- 最佳化文字處理的成本/精確度取捨

## 決策框架

```
文字格式是否一致且重複？
├── 是（>90% 遵循模式）→ 從 Regex 開始
│   ├── Regex 處理 95%+ → 完成，不需要 LLM
│   └── Regex 處理 <95% → 只對邊緣案例加入 LLM
└── 否（自由格式，高度可變）→ 直接使用 LLM
```

## 架構模式

```
來源文字
    │
    ▼
[Regex 解析器] ─── 擷取結構（95-98% 精確度）
    │
    ▼
[文字清理器] ─── 移除雜訊（標記、頁碼、偽影）
    │
    ▼
[信心評分器] ─── 標記低信心擷取結果
    │
    ├── 高信心（≥0.95）→ 直接輸出
    │
    └── 低信心（<0.95）→ [LLM 驗證器] → 輸出
```

## 實作

### 1. Regex 解析器（處理大多數情況）

```python
import re
from dataclasses import dataclass

@dataclass(frozen=True)
class ParsedItem:
    id: str
    text: str
    choices: tuple[str, ...]
    answer: str
    confidence: float = 1.0

def parse_structured_text(content: str) -> list[ParsedItem]:
    """使用 regex 模式解析結構化文字。"""
    pattern = re.compile(
        r"(?P<id>\d+)\.\s*(?P<text>.+?)\n"
        r"(?P<choices>(?:[A-D]\..+?\n)+)"
        r"Answer:\s*(?P<answer>[A-D])",
        re.MULTILINE | re.DOTALL,
    )
    items = []
    for match in pattern.finditer(content):
        choices = tuple(
            c.strip() for c in re.findall(r"[A-D]\.\s*(.+)", match.group("choices"))
        )
        items.append(ParsedItem(
            id=match.group("id"),
            text=match.group("text").strip(),
            choices=choices,
            answer=match.group("answer"),
        ))
    return items
```

### 2. 信心評分

標記可能需要 LLM review 的項目：

```python
@dataclass(frozen=True)
class ConfidenceFlag:
    item_id: str
    score: float
    reasons: tuple[str, ...]

def score_confidence(item: ParsedItem) -> ConfidenceFlag:
    """評分擷取信心並標記問題。"""
    reasons = []
    score = 1.0

    if len(item.choices) < 3:
        reasons.append("few_choices")
        score -= 0.3

    if not item.answer:
        reasons.append("missing_answer")
        score -= 0.5

    if len(item.text) < 10:
        reasons.append("short_text")
        score -= 0.2

    return ConfidenceFlag(
        item_id=item.id,
        score=max(0.0, score),
        reasons=tuple(reasons),
    )

def identify_low_confidence(
    items: list[ParsedItem],
    threshold: float = 0.95,
) -> list[ConfidenceFlag]:
    """回傳低於信心閾值的項目。"""
    flags = [score_confidence(item) for item in items]
    return [f for f in flags if f.score < threshold]
```

### 3. LLM 驗證器（僅用於邊緣案例）

```python
def validate_with_llm(
    item: ParsedItem,
    original_text: str,
    client,
) -> ParsedItem:
    """使用 LLM 修正低信心的擷取結果。"""
    response = client.messages.create(
        model="claude-haiku-4-5-20251001",  # 最便宜的驗證模型
        max_tokens=500,
        messages=[{
            "role": "user",
            "content": (
                f"Extract the question, choices, and answer from this text.\n\n"
                f"Text: {original_text}\n\n"
                f"Current extraction: {item}\n\n"
                f"Return corrected JSON if needed, or 'CORRECT' if accurate."
            ),
        }],
    )
    # 解析 LLM 回應並回傳已修正的項目...
    return corrected_item
```

### 4. 混合 Pipeline

```python
def process_document(
    content: str,
    *,
    llm_client=None,
    confidence_threshold: float = 0.95,
) -> list[ParsedItem]:
    """完整 pipeline：regex -> 信心檢查 -> 邊緣案例用 LLM。"""
    # 步驟 1：Regex 擷取（處理 95-98%）
    items = parse_structured_text(content)

    # 步驟 2：信心評分
    low_confidence = identify_low_confidence(items, confidence_threshold)

    if not low_confidence or llm_client is None:
        return items

    # 步驟 3：LLM 驗證（只針對被標記的項目）
    low_conf_ids = {f.item_id for f in low_confidence}
    result = []
    for item in items:
        if item.id in low_conf_ids:
            result.append(validate_with_llm(item, content, llm_client))
        else:
            result.append(item)

    return result
```

## 實際指標

來自生產環境測驗解析 pipeline（410 個項目）：

| 指標 | 數值 |
|--------|-------|
| Regex 成功率 | 98.0% |
| 低信心項目 | 8（2.0%） |
| 需要的 LLM 呼叫 | ~5 |
| 相較於全 LLM 的節省成本 | ~95% |
| 測試覆蓋率 | 93% |

## 最佳實踐

- **從 regex 開始** — 即使不完美的 regex 也能給你一個可改善的基準
- **使用信心評分** 以程式化方式識別需要 LLM 協助的內容
- **使用最便宜的 LLM** 進行驗證（Haiku 等級的模型已足夠）
- **永遠不要修改** 已解析的項目——從清理/驗證步驟回傳新實例
- **TDD 很適合**解析器——先為已知模式撰寫測試，再處理邊緣案例
- **記錄指標**（regex 成功率、LLM 呼叫次數）以追蹤 pipeline 健康狀況

## 應避免的反模式

- 當 regex 處理 95%+ 的案例時，仍將所有文字送給 LLM（昂貴且慢）
- 對自由格式、高度可變的文字使用 regex（LLM 在此更合適）
- 跳過信心評分並希望 regex「就是能用」
- 在清理/驗證步驟中修改已解析的物件
- 不測試邊緣案例（畸形輸入、缺失欄位、編碼問題）

## 使用時機

- 測驗/考試問題解析
- 表單資料擷取
- 發票/收據處理
- 文件結構解析（標題、章節、表格）
- 任何有重複模式且成本很重要的結構化文字

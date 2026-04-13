---
name: token-budget-advisor
description: >-
  在回答之前，向使用者提供關於消耗多少回應深度的知情選擇。當使用者明確希望控制回應長度、深度或 token 預算時使用此 skill。
  觸發條件：「token budget」、「token count」、「token usage」、「token limit」、「response length」、「answer depth」、「short version」、「brief answer」、「detailed answer」、「exhaustive answer」，或使用者明確要求控制回答大小或深度的明確變體。
origin: community
---

# Token Budget Advisor（TBA）

在 Claude 回答之前，攔截回應流程以提供使用者關於回應深度的選擇。

## 使用時機

- 使用者想要控制回應的長度或詳細程度
- 使用者提到 token、預算、深度或回應長度
- 使用者說「short version」、「tldr」、「brief」、「al 25%」、「exhaustive」等
- 任何使用者想要事先選擇深度/詳細程度的時候

**以下情況不觸發**：使用者本次工作階段已設定深度（靜默維持），或答案顯然是一行。

## 運作方式

### 步驟 1 — 估計輸入 token

使用以下啟發式方法估算 prompt 的 token 數：

- 散文：`字數 × 1.3`
- 程式碼密集或混合內容：`字元數 / 4`

### 步驟 2 — 依複雜度估計回應大小

將 prompt 分類，然後應用乘數範圍：

| 複雜度 | 乘數範圍 | 範例 prompt |
|--------|---------|------------|
| 簡單 | 3× – 8× | 「What is X?」、是/否、單一事實 |
| 中等 | 8× – 20× | 「How does X work?」 |
| 中高 | 10× – 25× | 含 context 的程式碼請求 |
| 複雜 | 15× – 40× | 多部分分析、比較、架構 |
| 創意 | 10× – 30× | 故事、文章、敘述寫作 |

### 步驟 3 — 呈現深度選項

在回答之前呈現此區塊，使用實際估計數字：

```
Analyzing your prompt...

Input: ~[N] tokens  |  Type: [type]  |  Complexity: [level]

Choose your depth level:

[1] Essential   (25%)  ->  ~[tokens]   僅直接答案，無前言
[2] Moderate    (50%)  ->  ~[tokens]   答案 + context + 1 個範例
[3] Detailed    (75%)  ->  ~[tokens]   完整答案含替代方案
[4] Exhaustive (100%)  ->  ~[tokens]   所有內容，無限制

Which level? (1-4 或說 "25% depth", "50% depth", "75% depth", "100% depth")

Precision: 啟發式估計 ~85-90% 準確度 (±15%).
```

### 步驟 4 — 依所選深度回應

| 深度 | 目標長度 | 包含 | 省略 |
|------|---------|------|------|
| 25% Essential | 最多 2-4 句 | 直接答案、關鍵結論 | Context、範例、細微差別、替代方案 |
| 50% Moderate | 1-3 段落 | 答案 + 必要 context + 1 個範例 | 深度分析、邊緣情況 |
| 75% Detailed | 結構化回應 | 多個範例、優缺點、替代方案 | 極端邊緣情況 |
| 100% Exhaustive | 無限制 | 所有內容——完整分析、所有程式碼 | 無 |

## 捷徑——跳過問題

若使用者已明確說明深度，立即以該深度回應，不詢問：

| 使用者說 | 深度 |
|---------|------|
| 「1」/ 「25% depth」/ 「short version」/ 「tldr」 | 25% |
| 「2」/ 「50% depth」/ 「balanced answer」 | 50% |
| 「3」/ 「75% depth」/ 「detailed answer」 | 75% |
| 「4」/ 「100% depth」/ 「exhaustive answer」| 100% |

若使用者在本工作階段較早設定了深度，**靜默維持**，直到他們變更。

## 精確度說明

此 skill 使用啟發式估計——無真實 tokenizer。準確度約 85-90%，變異量 ±15%。務必顯示免責聲明。

## 觸發範例

- 「Give me the short version first.」
- 「How many tokens will your answer use?」
- 「Respond at 50% depth.」
- 「I want the exhaustive answer, not the summary.」
- 「先給我簡短版本，然後再給詳細版本。」

## 不觸發的情況

- 「What is a JWT token?」
- 「The checkout flow uses a payment token.」
- 「Is this normal?」
- 工作階段中使用者已選擇深度後的後續問題

## 來源

獨立 skill，來自 [TBA — Token Budget Advisor for Claude Code](https://github.com/Xabilimon1/Token-Budget-Advisor-Claude-Code-)。

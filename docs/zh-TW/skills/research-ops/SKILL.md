---
name: research-ops
description: ECC 的證據優先現況研究工作流程。當使用者需要最新事實、比較、資料豐富化，或基於當前公開證據與提供的本地 context 所建立的建議時使用。
origin: ECC
---

# Research Ops

當使用者詢問當前事物的研究、比較選項、豐富化人員或公司資料，或將重複查詢轉為受監控的工作流程時使用。

這是 repo 研究技術棧的 operator wrapper。它不是 `deep-research`、`exa-search` 或 `market-research` 的替代品；而是告訴你何時以及如何組合使用它們。

## Skill 技術棧

在工作流程中，適時引入這些 ECC 原生 skill：

- `exa-search`：快速的當前網路探索
- `deep-research`：含引用的多來源合成
- `market-research`：最終結果應為建議或排名決策時
- `lead-intelligence`：任務是人員/公司目標定位而非一般研究時
- `knowledge-ops`：結果之後應儲存至持久 context 時

## 使用時機

- 使用者說「research」、「look up」、「compare」、「who should I talk to」或「what's the latest」
- 答案依賴當前公開資訊
- 使用者已提供證據，並希望將其納入新的建議中
- 任務可能重複性夠高，應成為監控而非單次查詢

## 防護規則

- 當能廉價取得新鮮搜尋時，不要從過時的記憶回答當前問題
- 區分：
  - 已有來源的事實
  - 使用者提供的證據
  - 推斷
  - 建議
- 若答案已在本地程式碼或文件中，不要啟動大型研究流程

## 工作流程

### 1. 從使用者已提供的內容開始

將提供的材料標準化為：

- 已有證據的事實
- 需要驗證
- 未解決問題

若使用者已建立部分模型，不要從零重新分析。

### 2. 分類請求

在搜尋前選擇正確的方向：

- 快速事實性回答
- 比較或決策備忘錄
- 潛在客戶/資料豐富化
- 重複監控候選

### 3. 先採用最輕量的有效證據路徑

- 使用 `exa-search` 快速探索
- 當需要合成或多來源時升級為 `deep-research`
- 結果應以建議結尾時使用 `market-research`
- 真正的需求是目標排名或暖路發現時移交給 `lead-intelligence`

### 4. 以明確的證據邊界回報

對重要主張，說明其是否為：

- 已有來源的事實
- 使用者提供的 context
- 推斷
- 建議

時效敏感的答案應包含具體日期。

### 5. 決定任務是否應維持手動

若使用者可能重複問同一研究問題，明確說明，並建議監控或工作流程層，而非永遠重複相同的手動搜尋。

## 輸出格式

```text
QUESTION TYPE
- factual / comparison / enrichment / monitoring

EVIDENCE
- sourced facts
- user-provided context

INFERENCE
- what follows from the evidence

RECOMMENDATION
- answer or next move
- whether this should become a monitor
```

## 陷阱

- 不要在未標記的情況下將推斷混入已有來源的事實
- 不要忽略使用者提供的證據
- 不要對本地 repo context 可以回答的問題使用重型研究方向
- 不要在沒有日期的情況下給出時效敏感的答案

## 驗證

- 重要主張依證據類型標記
- 時效敏感的輸出包含日期
- 最終建議與實際使用的研究模式相符

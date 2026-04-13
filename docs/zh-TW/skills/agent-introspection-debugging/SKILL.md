---
name: agent-introspection-debugging
description: 針對 AI agent 失敗的結構化自我除錯工作流程，使用捕獲、診斷、受控恢復和自省報告。
origin: ECC
---

# Agent 自省除錯

當 agent 執行反覆失敗、消耗 token 而沒有進展、在相同工具上循環，或偏離預期任務時，使用此 skill。

這是一個工作流程 skill，不是隱藏的執行時。它教導 agent 在升級給人類之前系統性地自我除錯。

## 何時啟用

- 最大工具呼叫/循環限制失敗
- 反覆重試但沒有向前推進
- Context 成長或 prompt 偏移開始降低輸出品質
- 預期與實際的檔案系統或環境狀態不符
- 工具失敗但可透過診斷和較小的修正動作恢復

## 範圍邊界

啟用此 skill 用於：
- 在盲目重試之前捕獲失敗狀態
- 診斷常見的 agent 特定失敗模式
- 應用受控恢復動作
- 產生結構化、人類可讀的除錯報告

不要將此 skill 作為以下情況的主要來源：
- 程式碼更改後的功能驗證；請使用 `verification-loop`
- 當已有更窄的 ECC skill 時的框架特定除錯
- 目前 harness 無法自動執行的執行時承諾

## 四階段循環

### 第一階段：失敗捕獲

在嘗試恢復之前，精確記錄失敗。

捕獲：
- 錯誤類型、訊息和可用時的堆疊追蹤
- 最後有意義的工具呼叫序列
- agent 正在嘗試做什麼
- 當前 context 壓力：重複的 prompt、過大的貼上日誌、重複的計劃或失控的注記
- 當前環境假設：工作目錄、分支、相關服務狀態、預期檔案

最小捕獲模板：

```markdown
## Failure Capture
- Session / task:
- Goal in progress:
- Error:
- Last successful step:
- Last failed tool / command:
- Repeated pattern seen:
- Environment assumptions to verify:
```

### 第二階段：根本原因診斷

在更改任何內容之前，將失敗與已知模式匹配。

| 模式 | 可能原因 | 檢查 |
| --- | --- | --- |
| 最大工具呼叫/重複相同命令 | 循環或無退出觀察者路徑 | 檢查最後 N 次工具呼叫是否有重複 |
| Context 溢出/推理品質降低 | 無界注記、重複計劃、過大日誌 | 檢查最近 context 中的重複和低信號大量內容 |
| `ECONNREFUSED` / 超時 | 服務不可用或端口錯誤 | 驗證服務健康狀況、URL 和端口假設 |
| `429` / 配額耗盡 | 重試風暴或缺少退避 | 計算重複呼叫並檢查重試間距 |
| 寫入後檔案遺失/陳舊差異 | 競爭條件、錯誤工作目錄或分支偏移 | 重新檢查路徑、工作目錄、git status 和實際檔案存在 |
| 「修復」後測試仍然失敗 | 錯誤假設 | 隔離確切的失敗測試並重新推導 bug |

診斷問題：
- 這是邏輯失敗、狀態失敗、環境失敗還是策略失敗？
- agent 是否失去了真正的目標並開始優化錯誤的子任務？
- 失敗是確定性的還是暫時性的？
- 能夠驗證診斷的最小可逆動作是什麼？

### 第三階段：受控恢復

用改變診斷面的最小動作進行恢復。

安全的恢復動作：
- 停止重複重試並重新陳述假設
- 刪除低信號 context 並只保留當前目標、阻礙和證據
- 重新檢查實際的檔案系統/分支/進程狀態
- 將任務縮小到一個失敗命令、一個檔案或一個測試
- 從推測性推理切換到直接觀察
- 當失敗是高風險或外部阻塞時，升級給人類

不要聲稱不支援的自動修復動作，例如「重置 agent 狀態」或「更新 harness config」，除非你確實通過當前環境中的真實工具在執行這些操作。

受控恢復清單：

```markdown
## Recovery Action
- Diagnosis chosen:
- Smallest action taken:
- Why this is safe:
- What evidence would prove the fix worked:
```

### 第四階段：自省報告

以使下一個 agent 或人類可以理解恢復情況的報告結束。

```markdown
## Agent Self-Debug Report
- Session / task:
- Failure:
- Root cause:
- Recovery action:
- Result: success | partial | blocked
- Token / time burn risk:
- Follow-up needed:
- Preventive change to encode later:
```

## 恢復啟發法

按順序優先考慮這些介入措施：

1. 用一句話重新陳述真正的目標。
2. 驗證世界狀態，而不是依賴記憶。
3. 縮小失敗範圍。
4. 執行一個判別性檢查。
5. 只有在此之後才重試。

壞的模式：
- 用稍微不同的措辭重試相同動作三次

好的模式：
- 捕獲失敗
- 分類模式
- 執行一個直接檢查
- 只有在檢查支持時才更改計劃

## 與 ECC 的整合

- 如果程式碼已更改，在恢復後使用 `verification-loop`。
- 當失敗模式值得轉化為 instinct 或後續 skill 時，使用 `continuous-learning-v2`。
- 當問題不是技術失敗而是決策模糊時，使用 `council`。
- 如果失敗來自衝突的本地狀態或存放庫偏移，使用 `workspace-surface-audit`。

## 輸出標準

當此 skill 啟用時，不要單獨以「我修復了它」結束。

始終提供：
- 失敗模式
- 根本原因假設
- 恢復動作
- 情況現在已改善或仍然阻塞的證據

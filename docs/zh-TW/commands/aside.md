---
description: 在不中斷或失去當前任務 context 的情況下回答快速的附帶問題。回答後自動恢復工作。
---

# Aside 指令

在任務進行中提問並立即取得簡潔的回答——然後從中斷處繼續。當前任務、檔案與 context 均不會被修改。

## 使用時機

- 您在 Claude 工作時對某事感到好奇，且不希望中斷進度
- 您需要對 Claude 正在編輯的程式碼進行快速說明
- 您想在不打亂任務的情況下取得決策的第二意見或釐清
- 您需要在 Claude 繼續前了解某個錯誤、概念或模式
- 您想問一個與當前任務無關的問題，而不必開啟新的 session

## 用法

```
/aside <您的問題>
/aside what does this function actually return?
/aside is this pattern thread-safe?
/aside why are we using X instead of Y here?
/aside what's the difference between foo() and bar()?
/aside should we be worried about the N+1 query we just added?
```

## 流程

### 步驟 1：凍結當前任務狀態

在回答任何問題之前，先在腦中記下：
- 當前的任務是什麼？（正在處理的檔案、功能或問題）
- 呼叫 `/aside` 的當下正在進行哪個步驟？
- 接下來本來要做什麼？

在 aside 期間，請勿觸碰、編輯、建立或刪除任何檔案。

### 步驟 2：直接回答問題

以最簡潔且完整有用的形式回答問題。

- 先給出答案，再給出推理
- 保持簡短——如需完整說明，可在任務結束後提供
- 若問題涉及當前正在處理的檔案或程式碼，請精確引用（若相關請提供檔案路徑與行號）
- 若回答需要讀取檔案，請讀取——但僅限讀取，不得寫入

回應格式如下：

```
ASIDE: [簡要重述問題]

[您的回答]

— Back to task: [一句話描述正在進行的工作]
```

### 步驟 3：恢復主要任務

提供回答後，立即從暫停的確切位置繼續進行中的任務。除非 aside 回答揭示了阻礙或重新考慮當前方法的理由（請參閱邊緣情況），否則無需請求許可再繼續。

---

## 邊緣情況

**未提供問題（`/aside` 後無任何內容）：**
回應：
```
ASIDE: no question provided

What would you like to know? (ask your question and I'll answer without losing the current task context)

— Back to task: [一句話描述正在進行的工作]
```

**問題揭示了當前任務的潛在問題：**
在恢復前清楚標記：
```
ASIDE: [答案]

WARNING: Note: This answer suggests [issue] with the current approach. Want to address this before continuing, or proceed as planned?
```
等待使用者決定後再恢復。

**問題實際上是任務重定向（而非附帶問題）：**
若問題暗示要變更正在建置的內容（例如 `/aside actually, let's use Redis instead`），請釐清：
```
ASIDE: That sounds like a direction change, not just a side question.
Do you want to:
  (a) Answer this as information only and keep the current plan
  (b) Pause the current task and change approach
```
等待使用者的回答——不要做任何假設。

**問題涉及當前開啟的檔案或程式碼：**
從當前 context 回答。若該檔案在本 session 中已被讀取，直接引用。若尚未讀取，現在讀取（唯讀）並以 file:line 的方式引用。

**呼叫 `/aside` 時沒有進行中的任務：**
仍使用標準格式，以保持回應形式一致：
```
ASIDE: [簡要重述問題]

[您的回答]

— Back to task: no active task to resume
```

**問題需要較長的回答：**
提供簡潔的核心回答，然後提議：
```
That's the short version. Want a deeper explanation after we finish [current task]?
```

**連續多個 `/aside` 問題：**
依序回答每個問題。最後一個答案後，恢復主要任務。不得在連續 aside 中遺失任務狀態。

**Aside 回答暗示需要變更程式碼：**
記下所需變更，但不在 aside 期間進行：
```
ASIDE: [答案]

 Worth fixing: [應變更的內容]。I'll flag this after the current task unless you want to address it now.
```

**問題含糊或過於模糊：**
提問一個釐清問題——取得回答所需資訊的最短問題。不要一次問多個問題。

---

## 輸出範例

```
User: /aside what does fetchWithRetry() actually do?

ASIDE: what does fetchWithRetry() do?

fetchWithRetry() (src/api/retry.ts:12) attempts the request up to 3 times with
exponential backoff (250ms → 500ms → 1s). It only retries on 5xx responses and
network errors — 4xx errors are treated as final and not retried.

— Back to task: refactoring the auth middleware in src/middleware/auth.ts
```

```
User: /aside is the approach we're taking thread-safe?

ASIDE: is the current approach thread-safe?

No — the shared cache object in src/cache/store.ts:34 is mutated without locking.
Under concurrent requests this is a race condition. It's low risk in a single-process
Node.js server but would be a real problem with worker threads or clustering.

WARNING: Note: This could affect the feature we're building. Want to address this now or continue and fix it in a follow-up?
```

---

## 注意事項

- aside 期間絕不修改檔案——僅限唯讀存取
- aside 是對話暫停，而非新任務——原始任務必須始終恢復
- 保持回答聚焦：目標是快速解除使用者的阻礙，而非進行長篇說明
- 若 aside 引發更大的討論，請先完成當前任務，除非 aside 揭示了阻礙
- 除非與任務結果明確相關，否則 aside 不會儲存至 session 檔案

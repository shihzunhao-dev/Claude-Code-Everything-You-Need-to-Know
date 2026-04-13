---
description: 從 ~/.claude/session-data/ 載入最近的 session 檔案，並在執行任何工作前完整恢復上次 session 結束時的情境。
---

# Resume Session 指令

載入最後儲存的 session 狀態，在進行任何工作前完整定向。
此指令是 `/save-session` 的對應指令。

## 使用時機

- 開始新 session 繼續前一天的工作
- 因 context 限制而開始新 session 後
- 從其他來源移交 session 檔案時（提供檔案路徑即可）
- 任何您有 session 檔案且希望 Claude 在繼續前完整吸收的時候

## 使用方式

```
/resume-session                                                      # 載入 ~/.claude/session-data/ 中最近的檔案
/resume-session 2024-01-15                                           # 載入該日期最近的 session
/resume-session ~/.claude/session-data/2024-01-15-abc123de-session.tmp  # 載入特定的短 ID session 檔案
/resume-session ~/.claude/sessions/2024-01-15-session.tmp               # 載入特定的舊格式檔案
```

## 流程

### 第 1 步：找到 session 檔案

若未提供引數：

1. 檢查 `~/.claude/session-data/`
2. 選取最近修改的 `*-session.tmp` 檔案
3. 若資料夾不存在或無符合的檔案，告知使用者：
   ```
   No session files found in ~/.claude/session-data/
   Run /save-session at the end of a session to create one.
   ```
   然後停止。

若提供了引數：

- 若看起來像日期（`YYYY-MM-DD`），先搜尋 `~/.claude/session-data/`，再搜尋舊版
  `~/.claude/sessions/`，找符合 `YYYY-MM-DD-session.tmp`（舊格式）或
  `YYYY-MM-DD-<shortid>-session.tmp`（當前格式）的檔案，
  並載入該日期最近修改的版本
- 若看起來像檔案路徑，直接讀取該檔案
- 若未找到，清楚回報並停止

### 第 2 步：讀取整個 session 檔案

讀取完整檔案。不要立即摘要。

### 第 3 步：確認理解

以以下確切格式回應結構化簡報：

```
SESSION LOADED: [實際解析的檔案路徑]
════════════════════════════════════════════════

PROJECT: [檔案中的專案名稱/主題]

WHAT WE'RE BUILDING:
[用自己的話撰寫 2-3 句摘要]

CURRENT STATE:
PASS: Working: [N] 個項目已確認
 In Progress: [列出進行中的檔案]
 Not Started: [列出已規劃但未動的]

WHAT NOT TO RETRY:
[列出每個失敗的方法及其原因 — 這很關鍵]

OPEN QUESTIONS / BLOCKERS:
[列出任何阻礙或未回答的問題]

NEXT STEP:
[若在檔案中定義了，列出確切的下一步]
[若未定義：「No next step defined — recommend reviewing 'What Has NOT Been Tried Yet' together before starting」]

════════════════════════════════════════════════
Ready to continue. What would you like to do?
```

### 第 4 步：等待使用者

**不要**自動開始工作。**不要**碰任何檔案。等待使用者說要做什麼。

若下一步在 session 檔案中已清楚定義，且使用者說「繼續」或「是」或類似 — 繼續執行該確切的下一步。

若未定義下一步 — 詢問使用者從哪裡開始，可以選擇性地從「What Has NOT Been Tried Yet」段落建議方法。

---

## 邊界情況

**同一日期有多個 session**（`2024-01-15-session.tmp`、`2024-01-15-abc123de-session.tmp`）：
載入該日期最近修改的符合檔案，無論是舊版無 ID 格式還是當前短 ID 格式。

**Session 檔案引用不再存在的檔案：**
在簡報期間記錄 — 「WARNING: `path/to/file.ts` referenced in session but not found on disk.」

**Session 檔案超過 7 天：**
記錄時間差 — 「WARNING: This session is from N days ago (threshold: 7 days). Things may have changed.」— 然後正常繼續。

**使用者直接提供檔案路徑（例如從隊友轉發）：**
讀取並遵循相同的簡報流程 — 無論來源，格式都相同。

**Session 檔案為空或格式錯誤：**
回報：「Session file found but appears empty or unreadable. You may need to create a new one with /save-session.」

---

## 輸出範例

```
SESSION LOADED: /Users/you/.claude/session-data/2024-01-15-abc123de-session.tmp
════════════════════════════════════════════════

PROJECT: my-app — JWT Authentication

WHAT WE'RE BUILDING:
使用儲存在 httpOnly cookie 中的 JWT token 進行使用者驗證。
Register 和 login endpoint 已部分完成。透過 middleware 保護路由
尚未開始。

CURRENT STATE:
PASS: Working: 3 個項目（register endpoint、JWT 產生、密碼雜湊）
 In Progress: app/api/auth/login/route.ts（token 有效，但 cookie 尚未設定）
 Not Started: middleware.ts、app/login/page.tsx

WHAT NOT TO RETRY:
FAIL: Next-Auth — 與自訂 Prisma adapter 衝突，每次請求都拋出 adapter 錯誤
FAIL: localStorage for JWT — 導致 SSR hydration 不符，與 Next.js 不相容

OPEN QUESTIONS / BLOCKERS:
- cookies().set() 是否在 Route Handler 中有效，或只在 Server Actions 中有效？

NEXT STEP:
在 app/api/auth/login/route.ts 中 — 使用
cookies().set('token', jwt, { httpOnly: true, secure: true, sameSite: 'strict' })
將 JWT 設定為 httpOnly cookie，然後用 Postman 測試回應中是否有 Set-Cookie header。

════════════════════════════════════════════════
Ready to continue. What would you like to do?
```

---

## 備註

- 載入 session 檔案時絕不修改它 — 它是唯讀的歷史紀錄
- 簡報格式是固定的 — 即使段落為空也不跳過
- 「What Not To Retry」必須始終顯示，即使只是說「None」— 太重要了不能遺漏
- 恢復後，使用者可能希望在新 session 結束時再次執行 `/save-session` 以建立新的日期檔案

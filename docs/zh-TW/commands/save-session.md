---
description: 將當前 session 狀態儲存至 ~/.claude/session-data/ 中的日期檔案，以便在未來的 session 中以完整情境恢復工作。
---

# Save Session 指令

捕捉此 session 中發生的一切 — 建置了什麼、什麼有效、什麼失敗、還剩什麼 — 並寫入日期檔案，讓下一個 session 能從這個 session 結束的地方繼續。

## 使用時機

- 關閉 Claude Code 前的工作 session 結束時
- 達到 context 限制前（先執行此指令，然後開始新 session）
- 解決複雜問題後想要記住它
- 任何需要將情境移交給未來 session 的時候

## 流程

### 第 1 步：蒐集情境

在撰寫檔案前，蒐集：

- 讀取此 session 中修改的所有檔案（使用 git diff 或從對話中回憶）
- 回顧討論過、嘗試過和決定的內容
- 記錄遇到的錯誤以及如何解決（或未解決）
- 若相關，確認當前的測試/建置狀態

### 第 2 步：若 sessions 資料夾不存在則建立

在使用者的 Claude 根目錄中建立正規的 sessions 資料夾：

```bash
mkdir -p ~/.claude/session-data
```

### 第 3 步：撰寫 session 檔案

建立 `~/.claude/session-data/YYYY-MM-DD-<short-id>-session.tmp`，使用今天的實際日期和符合 `session-manager.js` 中 `SESSION_FILENAME_REGEX` 強制規則的短 ID：

- 相容字元：字母 `a-z` / `A-Z`、數字 `0-9`、連字號 `-`、底線 `_`
- 相容最短長度：1 個字元
- 新檔案的建議風格：小寫字母、數字和連字號，8+ 個字元以避免衝突

有效範例：`abc123de`、`a1b2c3d4`、`frontend-worktree-1`、`ChezMoi_2`
新檔案應避免：`A`、`test_id1`、`ABC123de`

完整有效的檔名範例：`2024-01-15-abc123de-session.tmp`

舊版檔名 `YYYY-MM-DD-session.tmp` 仍然有效，但新的 session 檔案應優先使用短 ID 形式以避免同一天的衝突。

### 第 4 步：以以下所有段落填充檔案

誠實填寫每個段落。不要跳過段落 — 若段落確實沒有內容，寫「Nothing yet」或「N/A」。不完整的檔案比誠實的空段落更糟糕。

### 第 5 步：向使用者展示檔案

撰寫後，顯示完整內容並詢問：

```
Session saved to [實際解析的 session 檔案路徑]

這看起來正確嗎？在我們關閉前有任何需要修正或新增的嗎？
```

等待確認。若要求，進行修改。

---

## Session 檔案格式

```markdown
# Session: YYYY-MM-DD

**Started:** [若已知的大約時間]
**Last Updated:** [當前時間]
**Project:** [專案名稱或路徑]
**Topic:** [此 session 內容的一行摘要]

---

## 我們在建置什麼（What We Are Building）

[1-3 段描述功能、bug 修復或任務。包含足夠的
情境，使零記憶的人能理解目標。
包含：它做什麼、為什麼需要、如何融入更大的系統。]

---

## 有效的內容（What WORKED，附佐證）

[僅列出已確認有效的事項。對每個項目包含為什麼
您知道它有效 — 測試通過、在瀏覽器中執行、Postman 回傳 200 等。
若無佐證，改移至「尚未嘗試」。]

- **[有效的事項]** — 確認方式：[具體佐證]
- **[有效的事項]** — 確認方式：[具體佐證]

若尚未確認任何有效：「Nothing confirmed working yet — all approaches still in progress or untested.」

---

## 無效的內容（What Did NOT Work，及原因）

[這是最重要的段落。列出每個嘗試過但失敗的方法。
對每個失敗寫出確切原因，讓下一個 session 不會重試它。
要具體：「拋出 X 錯誤因為 Y」有用。「沒有效果」沒用。]

- **[嘗試的方法]** — 失敗原因：[確切原因/錯誤訊息]
- **[嘗試的方法]** — 失敗原因：[確切原因/錯誤訊息]

若無失敗：「No failed approaches yet.」

---

## 尚未嘗試的內容（What Has NOT Been Tried Yet）

[看起來有希望但尚未嘗試的方法。對話中的想法。
值得探索的替代解決方案。要足夠具體，讓下一個 session 知道確切要嘗試什麼。]

- [方法/想法]
- [方法/想法]

若無排隊的：「No specific untried approaches identified.」

---

## 檔案的當前狀態（Current State of Files）

[此 session 中觸碰過的每個檔案。精確說明每個檔案的狀態。]

| 檔案              | 狀態         | 備註                      |
| ----------------- | -------------- | -------------------------- |
| `path/to/file.ts` | PASS: Complete    | [它做什麼]             |
| `path/to/file.ts` |  In Progress | [已完成什麼，剩餘什麼] |
| `path/to/file.ts` | FAIL: Broken      | [什麼有問題]             |
| `path/to/file.ts` |  Not Started | [已規劃但未觸碰]  |

若無檔案被觸碰：「No files modified this session.」

---

## 做出的決策（Decisions Made）

[架構選擇、接受的取捨、選擇的方法及原因。
這些防止下一個 session 重新討論已決定的事項。]

- **[決策]** — 原因：[為什麼選擇此而非替代方案]

若無重大決策：「No major decisions made this session.」

---

## 阻礙與待解問題（Blockers & Open Questions）

[下一個 session 需要解決或調查的任何未解決事項。
提出但未回答的問題。等待中的外部依賴項。]

- [阻礙/待解問題]

若無：「No active blockers.」

---

## 確切的下一步（Exact Next Step）

[若已知：恢復時最重要的一件事。要足夠精確，
讓恢復時不需思考從哪裡開始。]

[若未知：「Next step not determined — review 'What Has NOT Been Tried Yet'
and 'Blockers' sections to decide on direction before starting.」]

---

## 環境與設定說明（Environment & Setup Notes）

[只在相關時填寫 — 執行專案所需的指令、所需的環境變數、
需要執行的服務等。若標準設定，可略過。]

[若無：完全省略此段落。]
```

---

## 輸出範例

```markdown
# Session: 2024-01-15

**Started:** ~下午 2 點
**Last Updated:** 下午 5:30
**Project:** my-app
**Topic:** 以 httpOnly cookie 建置 JWT 驗證

---

## 我們在建置什麼

Next.js 應用程式的使用者驗證系統。使用者以 email/密碼註冊，
收到儲存在 httpOnly cookie（而非 localStorage）中的 JWT，受保護的路由
透過 middleware 檢查有效 token。目標是在瀏覽器刷新時持續 session，
同時不將 token 暴露給 JavaScript。

---

## 有效的內容

- **`/api/auth/register` endpoint** — 確認方式：Postman POST 回傳 200 含 user
  物件，row 在 Supabase 儀表板可見，bcrypt hash 正確儲存
- **`lib/auth.ts` 中的 JWT 產生** — 確認方式：單元測試通過
  (`npm test -- auth.test.ts`)，jwt.io 解碼的 token 顯示正確的 payload
- **密碼雜湊** — 確認方式：`bcrypt.compare()` 在測試中回傳 true

---

## 無效的內容

- **Next-Auth 函式庫** — 失敗原因：與我們的自訂 Prisma adapter 衝突，
  每次請求拋出「Cannot use adapter with credentials provider in this configuration」。
  不值得除錯 — 對我們的設定太固執了。
- **在 localStorage 中儲存 JWT** — 失敗原因：SSR 渲染在 localStorage 可用前發生，
  導致每次頁面載入都出現 React hydration 不符錯誤。
  此方法與 Next.js SSR 根本上不相容。

---

## 尚未嘗試的內容

- 在 login route response 中將 JWT 儲存為 httpOnly cookie（最可能的解決方案）
- 使用 `next/headers` 的 `cookies()` 在 server components 中讀取 token
- 撰寫 middleware.ts 透過檢查 cookie 存在來保護路由

---

## 檔案的當前狀態

| 檔案                             | 狀態         | 備註                                           |
| -------------------------------- | -------------- | ----------------------------------------------- |
| `app/api/auth/register/route.ts` | PASS: Complete    | 有效，已測試                                   |
| `app/api/auth/login/route.ts`    |  In Progress | Token 產生但尚未設定 cookie      |
| `lib/auth.ts`                    | PASS: Complete    | JWT helpers，全部已測試                         |
| `middleware.ts`                  |  Not Started | 路由保護，需要先完成 cookie 讀取邏輯 |
| `app/login/page.tsx`             |  Not Started | UI 尚未開始                                  |

---

## 做出的決策

- **httpOnly cookie 而非 localStorage** — 原因：防止 XSS token 竊取，與 SSR 相容
- **自訂 auth 而非 Next-Auth** — 原因：Next-Auth 與我們的 Prisma 設定衝突，不值得費力

---

## 阻礙與待解問題

- `cookies().set()` 在 Route Handler 中是否有效，或只在 Server Actions 中有效？需要驗證。

---

## 確切的下一步

在 `app/api/auth/login/route.ts` 中，產生 JWT 後，使用 `cookies().set('token', jwt, { httpOnly: true, secure: true, sameSite: 'strict' })`
將其設定為 httpOnly cookie。
然後用 Postman 測試 — 回應應包含 `Set-Cookie` header。
```

---

## 備註

- 每個 session 有自己的檔案 — 絕不附加到先前 session 的檔案
- 「What Did NOT Work」段落是最關鍵的 — 沒有它，未來的 session 將盲目重試失敗的方法
- 若使用者要求在 session 中途儲存（而非僅在結束時），儲存目前已知的內容並清楚標記進行中的項目
- 此檔案旨在讓 Claude 在下一個 session 開始時透過 `/resume-session` 讀取
- 使用正規的全域 session 儲存：`~/.claude/session-data/`
- 對任何新的 session 檔案優先使用短 ID 檔名形式（`YYYY-MM-DD-<short-id>-session.tmp`）

---
description: Code review — local uncommitted changes or GitHub PR (pass PR number/URL for PR mode)
argument-hint: [pr-number | pr-url | blank for local review]
---

# 程式碼審查

> PR review 模式改編自 Wirasm 的 PRPs-agentic-eng，屬於 PRP workflow 系列的一部分。

**輸入**：$ARGUMENTS

---

## 模式選擇

若 `$ARGUMENTS` 包含 PR 編號、PR URL 或 `--pr`：
→ 跳至下方的 **PR 審查模式**。

否則：
→ 使用**本地審查模式**。

---

## 本地審查模式

對未提交變更進行全面的安全性和品質審查。

### 階段 1 — 收集

```bash
git diff --name-only HEAD
```

若無變更的檔案，停止：「沒有需要審查的內容。」

### 階段 2 — 審查

完整讀取每個變更的檔案。檢查：

**安全性問題（關鍵）：**
- 寫死的憑證、API 金鑰、Token
- SQL 注入弱點
- XSS 弱點
- 缺少輸入驗證
- 不安全的相依性
- 路徑遍歷風險

**程式碼品質（高）：**
- 函式 > 50 行
- 檔案 > 800 行
- 巢狀深度 > 4 層
- 缺少錯誤處理
- console.log 陳述式
- TODO/FIXME 註解
- 公開 API 缺少 JSDoc

**最佳實務（中）：**
- 變異模式（應使用不可變）
- 程式碼/註解中使用表情符號
- 新程式碼缺少測試
- 無障礙問題（a11y）

### 階段 3 — 報告

產生報告，包含：
- 嚴重性：關鍵、高、中、低
- 檔案位置和行號
- 問題描述
- 建議修復

若發現關鍵或高優先問題則阻擋提交。
絕不批准有安全弱點的程式碼。

---

## PR 審查模式

全面的 GitHub PR 審查——取得 diff、讀取完整檔案、執行驗證、發布審查。

### 階段 1 — 取得

解析輸入以確定 PR：

| 輸入 | 處理方式 |
|---|---|
| 數字（例如 `42`） | 作為 PR 編號使用 |
| URL（`github.com/.../pull/42`） | 擷取 PR 編號 |
| 分支名稱 | 透過 `gh pr list --head <branch>` 查找 PR |

```bash
gh pr view <NUMBER> --json number,title,body,author,baseRefName,headRefName,changedFiles,additions,deletions
gh pr diff <NUMBER>
```

若找不到 PR，停止並回報錯誤。儲存 PR 中繼資料供後續階段使用。

### 階段 2 — 上下文

建立審查上下文：

1. **專案規則** — 讀取 `CLAUDE.md`、`.claude/docs/` 及任何貢獻指南
2. **PRP 產出物** — 檢查 `.claude/PRPs/reports/` 和 `.claude/PRPs/plans/` 以取得與此 PR 相關的實作上下文
3. **PR 意圖** — 解析 PR 描述中的目標、關聯 issue、測試計畫
4. **變更的檔案** — 列出所有修改的檔案並依類型分類（原始碼、測試、設定、文件）

### 階段 3 — 審查

**完整**讀取每個變更的檔案（不只是 diff hunks——你需要周圍的上下文）。

對於 PR 審查，取得 PR head revision 的完整檔案內容：
```bash
gh pr diff <NUMBER> --name-only | while IFS= read -r file; do
  gh api "repos/{owner}/{repo}/contents/$file?ref=<head-branch>" --jq '.content' | base64 -d
done
```

跨 7 個類別套用審查清單：

| 類別 | 檢查項目 |
|---|---|
| **正確性** | 邏輯錯誤、差一錯誤、null 處理、邊界情況、競態條件 |
| **型別安全** | 型別不符、不安全轉型、`any` 使用、缺少泛型 |
| **模式符合性** | 符合專案慣例（命名、檔案結構、錯誤處理、import） |
| **安全性** | 注入、驗證漏洞、密鑰暴露、SSRF、路徑遍歷、XSS |
| **效能** | N+1 查詢、缺少索引、無限迴圈、記憶體洩漏、大型 payload |
| **完整性** | 缺少測試、缺少錯誤處理、未完成的遷移、缺少文件 |
| **可維護性** | 無用程式碼、魔法數字、深層巢狀、命名不清、缺少型別 |

為每個發現指定嚴重性：

| 嚴重性 | 意義 | 處理方式 |
|---|---|---|
| **關鍵** | 安全弱點或資料遺失風險 | 合併前必須修復 |
| **高** | 可能造成問題的 Bug 或邏輯錯誤 | 合併前應修復 |
| **中** | 程式碼品質問題或缺少最佳實務 | 建議修復 |
| **低** | 風格建議或次要建議 | 可選 |

### 階段 4 — 驗證

執行可用的驗證指令：

從設定檔（`package.json`、`Cargo.toml`、`go.mod`、`pyproject.toml` 等）偵測專案類型，然後執行適當的指令：

**Node.js / TypeScript**（有 `package.json`）：
```bash
npm run typecheck 2>/dev/null || npx tsc --noEmit 2>/dev/null  # 型別檢查
npm run lint                                                    # Lint
npm test                                                        # 測試
npm run build                                                   # 建置
```

**Rust**（有 `Cargo.toml`）：
```bash
cargo clippy -- -D warnings  # Lint
cargo test                   # 測試
cargo build                  # 建置
```

**Go**（有 `go.mod`）：
```bash
go vet ./...    # Lint
go test ./...   # 測試
go build ./...  # 建置
```

**Python**（有 `pyproject.toml` / `setup.py`）：
```bash
pytest  # 測試
```

只執行適用於偵測到的專案類型的指令。記錄每項的通過/失敗。

### 階段 5 — 決定

根據發現形成建議：

| 條件 | 決定 |
|---|---|
| 無關鍵/高優先問題，驗證通過 | **批准** |
| 只有中/低優先問題，驗證通過 | **批准**並附上意見 |
| 任何高優先問題或驗證失敗 | **要求變更** |
| 任何關鍵問題 | **阻擋** — 合併前必須修復 |

特殊情況：
- Draft PR → 一律使用**意見**（不批准/阻擋）
- 只有文件/設定變更 → 輕量審查，專注於正確性
- 明確的 `--approve` 或 `--request-changes` 旗標 → 覆蓋決定（但仍回報所有發現）

### 階段 6 — 報告

在 `.claude/PRPs/reviews/pr-<NUMBER>-review.md` 建立審查產出物：

```markdown
# PR 審查：#<NUMBER> — <TITLE>

**審查日期**：<date>
**作者**：<author>
**分支**：<head> → <base>
**決定**：批准 | 要求變更 | 阻擋

## 摘要
<1-2 句整體評估>

## 發現

### 關鍵
<發現或「無」>

### 高
<發現或「無」>

### 中
<發現或「無」>

### 低
<發現或「無」>

## 驗證結果

| 檢查 | 結果 |
|---|---|
| 型別檢查 | 通過 / 失敗 / 跳過 |
| Lint | 通過 / 失敗 / 跳過 |
| 測試 | 通過 / 失敗 / 跳過 |
| 建置 | 通過 / 失敗 / 跳過 |

## 已審查的檔案
<檔案列表，含變更類型：新增/修改/刪除>
```

### 階段 7 — 發布

將審查發布到 GitHub：

```bash
# 若批准
gh pr review <NUMBER> --approve --body "<審查摘要>"

# 若要求變更
gh pr review <NUMBER> --request-changes --body "<摘要含必要修復>"

# 若只留意見（Draft PR 或資訊性）
gh pr review <NUMBER> --comment --body "<摘要>"
```

對特定行的行內意見，使用 GitHub review comments API：
```bash
gh api "repos/{owner}/{repo}/pulls/<NUMBER>/comments" \
  -f body="<意見>" \
  -f path="<file>" \
  -F line=<line-number> \
  -f side="RIGHT" \
  -f commit_id="$(gh pr view <NUMBER> --json headRefOid --jq .headRefOid)"
```

或者，一次發布包含多個行內意見的單一審查：
```bash
gh api "repos/{owner}/{repo}/pulls/<NUMBER>/reviews" \
  -f event="COMMENT" \
  -f body="<整體摘要>" \
  --input comments.json  # [{"path": "file", "line": N, "body": "comment"}, ...]
```

### 階段 8 — 輸出

向使用者回報：

```
PR #<NUMBER>：<TITLE>
決定：<批准|要求變更|阻擋>

問題：<critical_count> 個關鍵，<high_count> 個高，<medium_count> 個中，<low_count> 個低
驗證：<pass_count>/<total_count> 項檢查通過

產出物：
  審查：.claude/PRPs/reviews/pr-<NUMBER>-review.md
  GitHub：<PR URL>

後續步驟：
  - <根據決定的情境建議>
```

---

## 邊界情況

- **無 `gh` CLI**：退回到僅本地審查（讀取 diff，跳過 GitHub 發布）。警告使用者。
- **分支已分叉**：建議在審查前執行 `git fetch origin && git rebase origin/<base>`。
- **大型 PR（>50 個檔案）**：警告審查範圍。優先審查原始碼變更，然後是測試，最後是設定/文件。

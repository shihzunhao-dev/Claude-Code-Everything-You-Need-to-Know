---
description: "從當前分支建立 GitHub PR（含未推送的 commit）— 自動探索模板、分析變更並推送"
argument-hint: "[base-branch] (預設：main)"
---

# 建立 Pull Request

> 改編自 Wirasm 的 PRPs-agentic-eng。屬於 PRP 工作流程系列。

**輸入**：`$ARGUMENTS` — 可選，可包含 base 分支名稱和/或旗標（例如 `--draft`）。

**解析 `$ARGUMENTS`**：
- 提取任何已識別的旗標（`--draft`）
- 將剩餘的非旗標文字視為 base 分支名稱
- 若未指定，預設 base 分支為 `main`

---

## 第 1 階段 — 驗證（VALIDATE）

檢查前提條件：

```bash
git branch --show-current
git status --short
git log origin/<base>..HEAD --oneline
```

| 檢查 | 條件 | 失敗時的行動 |
|---|---|---|
| 不在 base 分支上 | 當前分支 ≠ base | 停止：「Switch to a feature branch first.」 |
| 工作目錄乾淨 | 無未 commit 的變更 | 警告：「You have uncommitted changes. Commit or stash first. Use `/prp-commit` to commit.」 |
| 有超前的 commit | `git log origin/<base>..HEAD` 不為空 | 停止：「No commits ahead of `<base>`. Nothing to PR.」 |
| 無現有 PR | `gh pr list --head <branch> --json number` 為空 | 停止：「PR already exists: #<number>. Use `gh pr view <number> --web` to open it.」 |

若所有檢查通過，繼續進行。

---

## 第 2 階段 — 探索（DISCOVER）

### PR 模板

依序搜尋 PR 模板：

1. `.github/PULL_REQUEST_TEMPLATE/` 資料夾 — 若存在，列出檔案讓使用者選擇（或使用 `default.md`）
2. `.github/PULL_REQUEST_TEMPLATE.md`
3. `.github/pull_request_template.md`
4. `docs/pull_request_template.md`

若找到，讀取並使用其結構作為 PR 內容。

### Commit 分析

```bash
git log origin/<base>..HEAD --format="%h %s" --reverse
```

分析 commit 以決定：
- **PR 標題**：使用含類型前綴的慣例 commit 格式 — `feat: ...`、`fix: ...` 等
  - 若有多種類型，使用主要的一種
  - 若只有一個 commit，直接使用其訊息
- **變更摘要**：依類型/區域分組 commit

### 檔案分析

```bash
git diff origin/<base>..HEAD --stat
git diff origin/<base>..HEAD --name-only
```

將變更的檔案分類：來源、測試、文件、config、migration。

### PRP 產出物

檢查相關的 PRP 產出物：
- `.claude/PRPs/reports/` — 實作報告
- `.claude/PRPs/plans/` — 已執行的計劃
- `.claude/PRPs/prds/` — 相關 PRD

若存在，在 PR 內容中引用這些。

---

## 第 3 階段 — 推送（PUSH）

```bash
git push -u origin HEAD
```

若因分歧而推送失敗：
```bash
git fetch origin
git rebase origin/<base>
git push -u origin HEAD
```

若發生 rebase 衝突，停止並告知使用者。

---

## 第 4 階段 — 建立（CREATE）

### 使用模板

若在第 2 階段找到 PR 模板，使用 commit 和檔案分析填入每個段落。保留所有模板段落 — 若不適用則填寫「N/A」而非刪除。

### 無模板

使用此預設格式：

```markdown
## 摘要

<1-2 句描述此 PR 做了什麼以及為什麼>

## 變更

<依區域分組的變更項目清單>

## 變更的檔案

<變更檔案的表格或清單，含變更類型：Added/Modified/Deleted>

## 測試

<描述如何測試變更，或「Needs testing」>

## 相關 Issue

<以 Closes/Fixes/Relates to #N 連結的 issue，或「None」>
```

### 建立 PR

```bash
gh pr create \
  --title "<PR title>" \
  --base <base-branch> \
  --body "<PR body>"
  # 若 $ARGUMENTS 中解析到 --draft 旗標，加入 --draft
```

---

## 第 5 階段 — 驗證（VERIFY）

```bash
gh pr view --json number,url,title,state,baseRefName,headRefName,additions,deletions,changedFiles
gh pr checks --json name,status,conclusion 2>/dev/null || true
```

---

## 第 6 階段 — 輸出（OUTPUT）

回報給使用者：

```
PR #<number>: <title>
URL: <url>
Branch: <head> → <base>
Changes: +<additions> -<deletions> across <changedFiles> files

CI Checks: <狀態摘要 或 "pending" 或 "none configured">

引用的產出物：
  - <PR 內容中連結的任何 PRP 報告/計劃>

後續步驟：
  - gh pr view <number> --web   → 在瀏覽器中開啟
  - /code-review <number>       → 審查 PR
  - gh pr merge <number>        → 準備好時合併
```

---

## 邊界情況

- **無 `gh` CLI**：停止並顯示：「GitHub CLI (`gh`) is required. Install: <https://cli.github.com/>」
- **未驗證**：停止並顯示：「Run `gh auth login` first.」
- **需要強制推送**：若遠端已分歧且已完成 rebase，使用 `git push --force-with-lease`（絕不用 `--force`）。
- **多個 PR 模板**：若 `.github/PULL_REQUEST_TEMPLATE/` 有多個檔案，列出並請使用者選擇。
- **大型 PR（> 20 個檔案）**：警告 PR 大小。若變更在邏輯上可分離，建議拆分。

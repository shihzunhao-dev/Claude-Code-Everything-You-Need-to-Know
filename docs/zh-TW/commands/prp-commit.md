---
description: "以自然語言指定目標檔案的快速 commit — 用一般英文描述要 commit 的內容"
argument-hint: "[目標描述] (留空 = 所有變更)"
---

# Smart Commit

> 改編自 Wirasm 的 PRPs-agentic-eng。屬於 PRP 工作流程系列。

**輸入**：$ARGUMENTS

---

## 第 1 階段 — 評估（ASSESS）

```bash
git status --short
```

若輸出為空 → 停止：「Nothing to commit.」

向使用者顯示變更摘要（已新增、已修改、已刪除、未追蹤）。

---

## 第 2 階段 — 解析與暫存（INTERPRET & STAGE）

解析 `$ARGUMENTS` 以決定要暫存的內容：

| 輸入 | 解析方式 | Git 指令 |
|---|---|---|
| *(空白)* | 暫存所有內容 | `git add -A` |
| `staged` | 使用已暫存的內容 | *(不執行 git add)* |
| `*.ts` 或 `*.py` 等 | 暫存符合 glob 的檔案 | `git add '*.ts'` |
| `except tests` | 暫存全部，再移除測試 | `git add -A && git reset -- '**/*.test.*' '**/*.spec.*' '**/test_*' 2>/dev/null \|\| true` |
| `only new files` | 僅暫存未追蹤的檔案 | `git ls-files --others --exclude-standard \| grep . && git ls-files --others --exclude-standard \| xargs git add` |
| `the auth changes` | 從 status/diff 解析 — 找出與 auth 相關的檔案 | `git add <matched files>` |
| 特定檔名 | 暫存這些檔案 | `git add <files>` |

對於自然語言輸入（如「the auth changes」），交叉對照 `git status` 輸出和 `git diff` 以找出相關檔案。向使用者說明您暫存了哪些檔案以及原因。

```bash
git add <determined files>
```

暫存後，驗證：
```bash
git diff --cached --stat
```

若無暫存內容，停止：「No files matched your description.」

---

## 第 3 階段 — COMMIT

以命令式語氣撰寫單行 commit 訊息：

```
{type}: {description}
```

類型：
- `feat` — 新功能或能力
- `fix` — Bug 修復
- `refactor` — 不改變行為的程式碼重構
- `docs` — 文件變更
- `test` — 新增或更新測試
- `chore` — 建置、config、依賴項
- `perf` — 效能改善
- `ci` — CI/CD 變更

規則：
- 命令式語氣（「add feature」而非「added feature」）
- 類型前綴後使用小寫
- 結尾不加句點
- 不超過 72 個字元
- 描述「做了什麼」，而非「怎麼做的」

```bash
git commit -m "{type}: {description}"
```

---

## 第 4 階段 — 輸出（OUTPUT）

回報給使用者：

```
Committed: {hash_short}
Message:   {type}: {description}
Files:     {count} file(s) changed

Next steps:
  - git push           → 推送至遠端
  - /prp-pr            → 建立 pull request
  - /code-review       → 推送前先審查
```

---

## 範例

| 您輸入 | 發生的事 |
|---|---|
| `/prp-commit` | 暫存所有內容，自動產生訊息 |
| `/prp-commit staged` | 僅 commit 已暫存的內容 |
| `/prp-commit *.ts` | 暫存所有 TypeScript 檔案並 commit |
| `/prp-commit except tests` | 暫存除測試檔案以外的所有內容 |
| `/prp-commit the database migration` | 從 status 找出資料庫 migration 相關檔案並暫存 |
| `/prp-commit only new files` | 僅暫存未追蹤的新檔案 |

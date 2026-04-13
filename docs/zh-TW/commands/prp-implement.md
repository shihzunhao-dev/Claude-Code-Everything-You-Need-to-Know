---
description: 以嚴格驗證迴圈執行實作計劃
argument-hint: <path/to/plan.md>
---

> 改編自 Wirasm 的 PRPs-agentic-eng。屬於 PRP 工作流程系列。

# PRP Implement

逐步執行計劃檔案並持續驗證。每次變更都會立即驗證 — 絕不累積損壞的狀態。

**核心理念**：驗證迴圈能及早發現錯誤。每次變更後都要執行檢查。立即修復問題。

**黃金法則**：若驗證失敗，在繼續之前先修復。絕不累積損壞的狀態。

---

## 第 0 階段 — 偵測（DETECT）

### Package Manager 偵測

| 檔案存在 | Package Manager | 執行器 |
|---|---|---|
| `bun.lockb` | bun | `bun run` |
| `pnpm-lock.yaml` | pnpm | `pnpm run` |
| `yarn.lock` | yarn | `yarn` |
| `package-lock.json` | npm | `npm run` |
| `pyproject.toml` 或 `requirements.txt` | uv / pip | `uv run` 或 `python -m` |
| `Cargo.toml` | cargo | `cargo` |
| `go.mod` | go | `go` |

### 驗證腳本

檢查 `package.json`（或同等檔案）中可用的腳本：

```bash
# 針對 Node.js 專案
cat package.json | grep -A 20 '"scripts"'
```

記錄可用的指令：type-check、lint、test、build。

---

## 第 1 階段 — 載入（LOAD）

讀取計劃檔案：

```bash
cat "$ARGUMENTS"
```

從計劃中提取以下段落：
- **摘要（Summary）** — 正在建置的內容
- **參考模式（Patterns to Mirror）** — 要遵循的程式碼慣例
- **要變更的檔案（Files to Change）** — 要建立或修改的內容
- **逐步任務（Step-by-Step Tasks）** — 實作順序
- **驗證指令（Validation Commands）** — 如何驗證正確性
- **驗收標準（Acceptance Criteria）** — 完成定義

若檔案不存在或不是有效的計劃：
```
Error: Plan file not found or invalid.
Run /prp-plan <feature-description> to create a plan first.
```

**檢查點**：計劃已載入。所有段落已識別。任務已提取。

---

## 第 2 階段 — 準備（PREPARE）

### Git 狀態

```bash
git branch --show-current
git status --porcelain
```

### 分支決策

| 當前狀態 | 行動 |
|---|---|
| 在功能分支上 | 使用當前分支 |
| 在 main 上，工作目錄乾淨 | 建立功能分支：`git checkout -b feat/{plan-name}` |
| 在 main 上，工作目錄有變更 | **停止** — 請使用者先 stash 或 commit |
| 在此功能的 git worktree 中 | 使用該 worktree |

### 同步遠端

```bash
git pull --rebase origin $(git branch --show-current) 2>/dev/null || true
```

**檢查點**：在正確分支上。工作目錄就緒。遠端已同步。

---

## 第 3 階段 — 執行（EXECUTE）

依序處理計劃中的每個任務。

### 每個任務的迴圈

對**逐步任務**中的每個任務：

1. **閱讀 MIRROR 參考** — 開啟任務 MIRROR 欄位中參考的模式檔案。在撰寫程式碼前先理解慣例。

2. **實作** — 完全按照模式撰寫程式碼。套用 GOTCHA 警告。使用指定的 IMPORTS。

3. **立即驗證** — 在每次檔案變更後：
   ```bash
   # 執行 type-check（依專案調整指令）
   [type-check command from Phase 0]
   ```
   若 type-check 失敗 → 在繼續下一個檔案之前修復錯誤。

4. **追蹤進度** — 記錄：`[done] Task N: [task name] — complete`

### 處理偏差

若實作必須偏離計劃：
- 記錄**變更了什麼（WHAT）**
- 記錄**為什麼變更（WHY）**
- 以修正後的方式繼續
- 這些偏差將被記錄在報告中

**檢查點**：所有任務已執行。偏差已記錄。

---

## 第 4 階段 — 驗證（VALIDATE）

執行計劃中所有層級的驗證。在進行下一步前修復每個層級的問題。

### 第 1 層：靜態分析

```bash
# Type checking — 要求零錯誤
[project type-check command]

# Linting — 盡可能自動修復
[project lint command]
[project lint-fix command]
```

若 lint 錯誤在自動修復後仍存在，則手動修復。

### 第 2 層：單元測試

為每個新函式撰寫測試（如計劃的測試策略所指定）。

```bash
[project test command for affected area]
```

- 每個函式至少需要一個測試
- 涵蓋計劃中列出的邊界情況
- 若測試失敗 → 修復實作（而非測試，除非測試本身有誤）

### 第 3 層：建置檢查

```bash
[project build command]
```

建置必須零錯誤成功。

### 第 4 層：整合測試（如適用）

```bash
# 啟動伺服器、執行測試、停止伺服器
[project dev server command] &
SERVER_PID=$!

# 等待伺服器就緒（依需求調整 port）
SERVER_READY=0
for i in $(seq 1 30); do
  if curl -sf http://localhost:PORT/health >/dev/null 2>&1; then
    SERVER_READY=1
    break
  fi
  sleep 1
done

if [ "$SERVER_READY" -ne 1 ]; then
  kill "$SERVER_PID" 2>/dev/null || true
  echo "ERROR: Server failed to start within 30s" >&2
  exit 1
fi

[integration test command]
TEST_EXIT=$?

kill "$SERVER_PID" 2>/dev/null || true
wait "$SERVER_PID" 2>/dev/null || true

exit "$TEST_EXIT"
```

### 第 5 層：邊界情況測試

執行計劃測試策略檢查清單中的邊界情況。

**檢查點**：所有 5 個驗證層級通過。零錯誤。

---

## 第 5 階段 — 報告（REPORT）

### 建立實作報告

```bash
mkdir -p .claude/PRPs/reports
```

將報告寫入 `.claude/PRPs/reports/{plan-name}-report.md`：

```markdown
# 實作報告：[功能名稱]

## 摘要
[實作了什麼]

## 評估 vs 實際

| 指標 | 預測（計劃） | 實際 |
|---|---|---|
| 複雜度 | [來自計劃] | [實際] |
| 信心度 | [來自計劃] | [實際] |
| 變更檔案數 | [來自計劃] | [實際數量] |

## 已完成任務

| # | 任務 | 狀態 | 備註 |
|---|---|---|---|
| 1 | [task name] | [done] Complete | |
| 2 | [task name] | [done] Complete | 偏差 — [原因] |

## 驗證結果

| 層級 | 狀態 | 備註 |
|---|---|---|
| 靜態分析 | [done] Pass | |
| 單元測試 | [done] Pass | 撰寫了 N 個測試 |
| 建置 | [done] Pass | |
| 整合 | [done] Pass | 或 N/A |
| 邊界情況 | [done] Pass | |

## 變更檔案

| 檔案 | 動作 | 行數 |
|---|---|---|
| `path/to/file` | CREATED | +N |
| `path/to/file` | UPDATED | +N / -M |

## 與計劃的偏差
[列出所有偏差，包含 WHAT 和 WHY，或填寫「無」]

## 遇到的問題
[列出所有問題及其解決方式，或填寫「無」]

## 撰寫的測試

| 測試檔案 | 測試數 | 覆蓋率 |
|---|---|---|
| `path/to/test` | N 個測試 | [涵蓋範圍] |

## 後續步驟
- [ ] 透過 `/code-review` 進行程式碼審查
- [ ] 透過 `/prp-pr` 建立 PR
```

### 更新 PRD（如適用）

若此實作是針對 PRD 的某個階段：
1. 將階段狀態從 `in-progress` 更新為 `complete`
2. 新增報告路徑作為參考

### 歸檔計劃

```bash
mkdir -p .claude/PRPs/plans/completed
mv "$ARGUMENTS" .claude/PRPs/plans/completed/
```

**檢查點**：報告已建立。PRD 已更新。計劃已歸檔。

---

## 第 6 階段 — 輸出（OUTPUT）

回報給使用者：

```
## 實作完成

- **計劃**：[plan file path] → 已歸檔至 completed/
- **分支**：[current branch name]
- **狀態**：[done] 所有任務完成

### 驗證摘要

| 檢查 | 狀態 |
|---|---|
| Type Check | [done] |
| Lint | [done] |
| 測試 | [done]（撰寫了 N 個） |
| 建置 | [done] |
| 整合 | [done] 或 N/A |

### 變更檔案
- 已建立 [N] 個檔案，已更新 [M] 個檔案

### 偏差
[摘要或「無 — 完全按計劃實作」]

### 產出物
- 報告：`.claude/PRPs/reports/{name}-report.md`
- 已歸檔計劃：`.claude/PRPs/plans/completed/{name}.plan.md`

### PRD 進度（如適用）
| 階段 | 狀態 |
|---|---|
| Phase 1 | [done] Complete |
| Phase 2 | [next] |
| ... | ... |

> 後續步驟：執行 `/prp-pr` 建立 pull request，或先執行 `/code-review` 審查變更。
```

---

## 處理失敗

### Type Check 失敗
1. 仔細閱讀錯誤訊息
2. 修復來源檔案中的 type 錯誤
3. 重新執行 type-check
4. 僅在通過後繼續

### 測試失敗
1. 確認 bug 在實作還是測試中
2. 修復根本原因（通常是實作）
3. 重新執行測試
4. 僅在全部通過後繼續

### Lint 失敗
1. 先執行自動修復
2. 若錯誤仍存在，手動修復
3. 重新執行 lint
4. 僅在通過後繼續

### 建置失敗
1. 通常是 type 或 import 問題 — 檢查錯誤訊息
2. 修復有問題的檔案
3. 重新執行建置
4. 僅在成功後繼續

### 整合測試失敗
1. 確認伺服器是否正確啟動
2. 驗證 endpoint/route 是否存在
3. 確認請求格式符合預期
4. 修復後重新執行

---

## 成功標準

- **TASKS_COMPLETE**：計劃中所有任務已執行
- **TYPES_PASS**：零 type 錯誤
- **LINT_PASS**：零 lint 錯誤
- **TESTS_PASS**：所有測試通過，新測試已撰寫
- **BUILD_PASS**：建置成功
- **REPORT_CREATED**：實作報告已儲存
- **PLAN_ARCHIVED**：計劃已移至 `completed/`

---

## 後續步驟

- 執行 `/code-review` 在 commit 前審查變更
- 執行 `/prp-commit` 以描述性訊息 commit
- 執行 `/prp-pr` 建立 pull request
- 若 PRD 有更多階段，執行 `/prp-plan <next-phase>`

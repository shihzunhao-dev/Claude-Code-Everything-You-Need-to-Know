---
name: github-ops
description: 使用 gh CLI 進行 GitHub 儲存庫操作、自動化與管理。當用戶需要管理 GitHub issues、PR、CI 狀態、版本發布、貢獻者，或任何超出基本 git 指令的 GitHub 操作任務時使用。
origin: ECC
---

# GitHub Operations

使用 gh CLI 管理 GitHub 儲存庫，專注於社群健康、CI 可靠性與貢獻者體驗。

## 何時啟用

- 分類 issues（分類、標記、回應、去重複）
- 管理 PR（審查狀態、CI 檢查、過期 PR、合併準備）
- 除錯 CI/CD 失敗
- 準備版本發布與 changelog
- 監控 Dependabot 和安全警報
- 管理開源專案的貢獻者體驗
- 用戶說「檢查 GitHub」、「分類 issues」、「審查 PR」、「合併」、「發布」、「CI 壞了」

## 工具需求

- **gh CLI** 用於所有 GitHub API 操作
- 透過 `gh auth login` 設定儲存庫存取權

## Issue 分類

按類型和優先級分類每個 issue：

**類型：** bug、feature-request、question、documentation、enhancement、duplicate、invalid、good-first-issue

**優先級：** critical（影響中斷/安全）、high（重大影響）、medium（加分項）、low（外觀）

### 分類工作流程

1. 閱讀 issue 標題、正文和評論
2. 檢查是否與現有 issue 重複（關鍵字搜尋）
3. 透過 `gh issue edit --add-label` 套用適當標籤
4. 對於問題：起草並發布有幫助的回應
5. 對於需要更多資訊的 bug：詢問重現步驟
6. 對於適合新手的 issues：添加 `good-first-issue` 標籤
7. 對於重複：評論並附上原始 issue 連結，添加 `duplicate` 標籤

```bash
# 搜尋可能的重複
gh issue list --search "keyword" --state all --limit 20

# 添加標籤
gh issue edit <number> --add-label "bug,high-priority"

# 對 issue 評論
gh issue comment <number> --body "感謝您的回報。能否提供重現步驟？"
```

## PR 管理

### 審查清單

1. 檢查 CI 狀態：`gh pr checks <number>`
2. 檢查是否可合併：`gh pr view <number> --json mergeable`
3. 檢查年齡和最後活動
4. 標記超過 5 天沒有審查的 PR
5. 對社群 PR：確保有測試並遵循慣例

### 過期政策

- 超過 14 天沒有活動的 issues：添加 `stale` 標籤，評論詢問更新
- 超過 7 天沒有活動的 PR：評論詢問是否仍在進行
- 30 天後無回應的過期 issues 自動關閉（添加 `closed-stale` 標籤）

```bash
# 找到過期 issues（超過 14 天沒有活動）
gh issue list --label "stale" --state open

# 找到近期沒有活動的 PR
gh pr list --json number,title,updatedAt --jq '.[] | select(.updatedAt < "2026-03-01")'
```

## CI/CD 操作

當 CI 失敗時：

1. 檢查工作流程執行：`gh run view <run-id> --log-failed`
2. 識別失敗的步驟
3. 檢查是否是 flaky 測試還是真實失敗
4. 對於真實失敗：識別根本原因並建議修復
5. 對於 flaky 測試：記錄模式以供未來調查

```bash
# 列出近期失敗的執行
gh run list --status failure --limit 10

# 查看失敗執行的日誌
gh run view <run-id> --log-failed

# 重新執行失敗的工作流程
gh run rerun <run-id> --failed
```

## 版本發布管理

準備版本發布時：

1. 確認 main 上的所有 CI 都是綠色的
2. 審查未發布的變更：`gh pr list --state merged --base main`
3. 從 PR 標題生成 changelog
4. 建立版本發布：`gh release create`

```bash
# 列出上次發布以來合併的 PR
gh pr list --state merged --base main --search "merged:>2026-03-01"

# 建立版本發布
gh release create v1.2.0 --title "v1.2.0" --generate-notes

# 建立預發布版本
gh release create v1.3.0-rc1 --prerelease --title "v1.3.0 Release Candidate 1"
```

## 安全監控

```bash
# 檢查 Dependabot 警報
gh api repos/{owner}/{repo}/dependabot/alerts --jq '.[].security_advisory.summary'

# 檢查 secret 掃描警報
gh api repos/{owner}/{repo}/secret-scanning/alerts --jq '.[].state'

# 審查並自動合併安全的依賴更新
gh pr list --label "dependencies" --json number,title
```

- 審查並自動合併安全的依賴更新
- 立即標記任何 critical/high 嚴重性的警報
- 每週至少檢查一次新的 Dependabot 警報

## 品質閘道

在完成任何 GitHub 操作任務之前：
- 所有分類的 issues 都有適當的標籤
- 超過 7 天沒有審查或評論的 PR 不存在
- CI 失敗已被調查（不只是重新執行）
- 版本發布包含準確的 changelog
- 安全警報已被確認並追蹤

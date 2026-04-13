---
name: jira-integration
description: 當需要取得 Jira ticket、分析需求、更新 ticket 狀態、新增評論或轉換 issue 時使用此 skill。提供透過 MCP 或直接 REST 呼叫的 Jira API 模式。
origin: ECC
---

# Jira 整合 Skill

直接從 AI 程式碼工作流程取得、分析並更新 Jira ticket。支援 **MCP 型**（建議）和**直接 REST API** 兩種方式。

## 啟用時機

- 取得 Jira ticket 以了解需求
- 從 ticket 提取可測試的驗收標準
- 對 Jira issue 新增進度評論
- 轉換 ticket 狀態（待辦 → 進行中 → 完成）
- 將 merge request 或分支連結到 Jira issue
- 用 JQL 查詢搜尋 issue

## 先決條件

### 選項 A：MCP Server（建議）

安裝 `mcp-atlassian` MCP server。這會直接向 AI agent 公開 Jira 工具。

**需求：**
- Python 3.10+
- `uvx`（來自 `uv`），透過套件管理器或官方 `uv` 安裝文件安裝

**新增到 MCP config**（例如 `~/.claude.json` → `mcpServers`）：

```json
{
  "jira": {
    "command": "uvx",
    "args": ["mcp-atlassian==0.21.0"],
    "env": {
      "JIRA_URL": "https://YOUR_ORG.atlassian.net",
      "JIRA_EMAIL": "your.email@example.com",
      "JIRA_API_TOKEN": "your-api-token"
    },
    "description": "Jira issue tracking — search, create, update, comment, transition"
  }
}
```

> **安全性：** 絕不要硬編碼密鑰。偏好在系統環境（或密鑰管理器）中設定 `JIRA_URL`、`JIRA_EMAIL` 和 `JIRA_API_TOKEN`。只在本地未提交的 config 檔案中使用 MCP `env` 區塊。

**取得 Jira API token：**
1. 前往 <https://id.atlassian.com/manage-profile/security/api-tokens>
2. 點擊 **Create API token**
3. 複製 token — 儲存在環境中，絕不放入原始碼

### 選項 B：直接 REST API

若無法使用 MCP，透過 `curl` 或輔助腳本直接使用 Jira REST API v3。

**必要環境變數：**

| 變數 | 說明 |
|----------|-------------|
| `JIRA_URL` | 你的 Jira 實例 URL（例如 `https://yourorg.atlassian.net`） |
| `JIRA_EMAIL` | 你的 Atlassian 帳號 email |
| `JIRA_API_TOKEN` | 來自 id.atlassian.com 的 API token |

將這些儲存在 shell 環境、密鑰管理器或未追蹤的本地 env 檔案中。不要提交到 repo。

## MCP 工具參考

當 `mcp-atlassian` MCP server 設定完成後，這些工具可用：

| 工具 | 用途 | 範例 |
|------|---------|---------|
| `jira_search` | JQL 查詢 | `project = PROJ AND status = "In Progress"` |
| `jira_get_issue` | 以 key 取得完整 issue 詳情 | `PROJ-1234` |
| `jira_create_issue` | 建立 issue（Task、Bug、Story、Epic） | 新的 bug 回報 |
| `jira_update_issue` | 更新欄位（摘要、說明、負責人） | 變更負責人 |
| `jira_transition_issue` | 變更狀態 | 移至「In Review」 |
| `jira_add_comment` | 新增評論 | 進度更新 |
| `jira_get_sprint_issues` | 列出 sprint 中的 issue | 當前 sprint 審查 |
| `jira_create_issue_link` | 連結 issue（阻擋、相關） | 依賴關係追蹤 |
| `jira_get_issue_development_info` | 查看連結的 PR、分支、commit | 開發背景 |

> **提示：** 在轉換前，務必先呼叫 `jira_get_transitions` — 轉換 ID 因專案工作流程而異。

## 直接 REST API 參考

### 取得 Ticket

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234" | jq '{
    key: .key,
    summary: .fields.summary,
    status: .fields.status.name,
    priority: .fields.priority.name,
    type: .fields.issuetype.name,
    assignee: .fields.assignee.displayName,
    labels: .fields.labels,
    description: .fields.description
  }'
```

### 取得評論

```bash
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234?fields=comment" | jq '.fields.comment.comments[] | {
    author: .author.displayName,
    created: .created[:10],
    body: .body
  }'
```

### 新增評論

```bash
curl -s -X POST -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "body": {
      "version": 1,
      "type": "doc",
      "content": [{
        "type": "paragraph",
        "content": [{"type": "text", "text": "Your comment here"}]
      }]
    }
  }' \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/comment"
```

### 轉換 Ticket

```bash
# 1. 取得可用的轉換
curl -s -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions" | jq '.transitions[] | {id, name: .name}'

# 2. 執行轉換（替換 TRANSITION_ID）
curl -s -X POST -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"transition": {"id": "TRANSITION_ID"}}' \
  "$JIRA_URL/rest/api/3/issue/PROJ-1234/transitions"
```

### 用 JQL 搜尋

```bash
curl -s -G -u "$JIRA_EMAIL:$JIRA_API_TOKEN" \
  --data-urlencode "jql=project = PROJ AND status = 'In Progress'" \
  "$JIRA_URL/rest/api/3/search"
```

## 分析 Ticket

取得 ticket 用於開發或測試自動化時，提取：

### 1. 可測試的需求
- **功能需求** — 功能做什麼
- **驗收標準** — 必須滿足的條件
- **可測試行為** — 具體操作和預期結果
- **使用者角色** — 誰使用此功能及其權限
- **資料需求** — 需要什麼資料
- **整合點** — 涉及的 API、服務或系統

### 2. 所需測試類型
- **單元測試** — 個別函式和工具
- **整合測試** — API endpoint 和服務互動
- **E2E 測試** — 面向使用者的 UI 流程
- **API 測試** — Endpoint 合約和錯誤處理

### 3. 邊緣情況與錯誤情境
- 無效輸入（空白、太長、特殊字元）
- 未授權存取
- 網路失敗或逾時
- 並發使用者或競爭條件
- 邊界條件
- 缺少或 null 資料
- 狀態轉換（返回導覽、重新整理等）

### 4. 結構化分析輸出

```
Ticket: PROJ-1234
Summary: [ticket 標題]
Status: [當前狀態]
Priority: [High/Medium/Low]
Test Types: Unit, Integration, E2E

Requirements:
1. [需求 1]
2. [需求 2]

Acceptance Criteria:
- [ ] [標準 1]
- [ ] [標準 2]

Test Scenarios:
- Happy Path: [說明]
- Error Case: [說明]
- Edge Case: [說明]

Test Data Needed:
- [資料項目 1]
- [資料項目 2]

Dependencies:
- [依賴 1]
- [依賴 2]
```

## 更新 Ticket

### 何時更新

| 工作流程步驟 | Jira 更新 |
|---|---|
| 開始工作 | 轉換至「In Progress」 |
| 測試已撰寫 | 加上測試覆蓋摘要的評論 |
| 分支已建立 | 加上分支名稱的評論 |
| PR/MR 已建立 | 加上連結的評論，連結 issue |
| 測試通過 | 加上結果摘要的評論 |
| PR/MR 已合併 | 轉換至「Done」或「In Review」 |

### 評論範本

**開始工作：**
```
Starting implementation for this ticket.
Branch: feat/PROJ-1234-feature-name
```

**測試已實作：**
```
Automated tests implemented:

Unit Tests:
- [test file 1] — [涵蓋內容]
- [test file 2] — [涵蓋內容]

Integration Tests:
- [test file] — [涵蓋的 endpoint/流程]

All tests passing locally. Coverage: XX%
```

**PR 已建立：**
```
Pull request created:
[PR Title](https://github.com/org/repo/pull/XXX)

Ready for review.
```

**工作完成：**
```
Implementation complete.

PR merged: [連結]
Test results: All passing (X/Y)
Coverage: XX%
```

## 安全指南

- **絕不硬編碼** Jira API token 在原始碼或 skill 檔案中
- **務必使用**環境變數或密鑰管理器
- 在每個專案中將 **`.env` 加入 `.gitignore`**
- 若在 git 歷史中暴露，**立即輪換 token**
- 使用範圍限於必要專案的**最小權限** API token
- 在發出 API 呼叫前**驗證**憑證已設定 — 以清楚訊息快速失敗

## 疑難排解

| 錯誤 | 原因 | 修復 |
|---|---|---|
| `401 Unauthorized` | API token 無效或已過期 | 在 id.atlassian.com 重新產生 |
| `403 Forbidden` | Token 缺少專案權限 | 檢查 token 範圍和專案存取 |
| `404 Not Found` | 錯誤的 ticket key 或基礎 URL | 驗證 `JIRA_URL` 和 ticket key |
| `spawn uvx ENOENT` | IDE 無法在 PATH 找到 `uvx` | 使用完整路徑（例如 `~/.local/bin/uvx`）或在 `~/.zprofile` 設定 PATH |
| 連線逾時 | 網路/VPN 問題 | 檢查 VPN 連線和防火牆規則 |

## 最佳實踐

- 隨時更新 Jira，而非最後才一次更新
- 保持評論簡潔但具資訊量
- 連結而非複製 — 指向 PR、測試報告和儀表板
- 需要他人意見時使用 @mentions
- 開始前檢查連結的 issue 以了解完整功能範圍
- 若驗收標準模糊，在撰寫程式碼前先要求說明

---
description: 取得 Jira ticket、分析需求、更新狀態或新增評論。使用 jira-integration skill 及 MCP 或 REST API。
---

# Jira 指令

直接從工作流程與 Jira ticket 互動——取得 ticket、分析需求、新增評論、轉換狀態。

## 使用方式

```
/jira get <TICKET-KEY>          # 取得並分析 ticket
/jira comment <TICKET-KEY>      # 新增進度評論
/jira transition <TICKET-KEY>   # 變更 ticket 狀態
/jira search <JQL>              # 以 JQL 搜尋議題
```

## 指令功能說明

1. **取得與分析** — 取得 Jira ticket 並擷取需求、驗收條件、測試情境及相依性
2. **評論** — 新增結構化的進度更新至 ticket
3. **轉換** — 讓 ticket 在工作流程狀態間移動（待辦 → 進行中 → 完成）
4. **搜尋** — 使用 JQL 查詢找出議題

## 運作方式

### `/jira get <TICKET-KEY>`

1. 從 Jira 取得 ticket（透過 MCP `jira_get_issue` 或 REST API）
2. 擷取所有欄位：摘要、描述、驗收條件、優先級、標籤、關聯議題
3. 選擇性地取得評論以獲得更多背景
4. 產生結構化分析：

```
Ticket: PROJ-1234
Summary: [title]
Status: [status]
Priority: [priority]
Type: [Story/Bug/Task]

Requirements:
1. [extracted requirement]
2. [extracted requirement]

Acceptance Criteria:
- [ ] [criterion from ticket]

Test Scenarios:
- Happy Path: [description]
- Error Case: [description]
- Edge Case: [description]

Dependencies:
- [linked issues, APIs, services]

Recommended Next Steps:
- /plan to create implementation plan
- /tdd to implement with tests first
```

### `/jira comment <TICKET-KEY>`

1. 摘要當前 session 進度（建置了什麼、測試了什麼、提交了什麼）
2. 格式化為結構化評論
3. 發佈至 Jira ticket

### `/jira transition <TICKET-KEY>`

1. 取得 ticket 可用的轉換清單
2. 向使用者顯示選項
3. 執行所選的轉換

### `/jira search <JQL>`

1. 對 Jira 執行 JQL 查詢
2. 回傳符合議題的摘要表格

## 前置條件

此指令需要 Jira 認證。請選擇其中一種方式：

**選項 A — MCP Server（建議）：**
在 `mcpServers` 設定中加入 `jira`（參考 `mcp-configs/mcp-servers.json` 的範本）。

**選項 B — 環境變數：**
```bash
export JIRA_URL="https://yourorg.atlassian.net"
export JIRA_EMAIL="your.email@example.com"
export JIRA_API_TOKEN="your-api-token"
```

若認證資訊缺失，請停止並引導使用者完成設定。

## 與其他指令整合

分析 ticket 後：
- 使用 `/plan` 從需求建立實作計畫
- 使用 `/tdd` 以測試驅動開發方式實作
- 實作完成後使用 `/code-review`
- 使用 `/jira comment` 將進度回報至 ticket
- 工作完成後使用 `/jira transition` 移動 ticket

## 相關資源

- **Skill：** `skills/jira-integration/`
- **MCP 設定：** `mcp-configs/mcp-servers.json` → `jira`

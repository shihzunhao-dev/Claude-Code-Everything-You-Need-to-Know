---
name: autonomous-agent-harness
description: 將 Claude Code 轉化為具備持久記憶體、排程操作、電腦使用和任務隊列的完全自主 agent 系統。通過利用 Claude Code 的原生 cron、dispatch、MCP 工具和記憶體來取代獨立的 agent 框架（Hermes、AutoGPT）。當用戶想要持續自主操作、排程任務或自我導向的 agent loop 時使用。
origin: ECC
---

# Autonomous Agent Harness

僅使用原生功能和 MCP 伺服器將 Claude Code 轉化為持久、自我導向的 agent 系統。

## 何時啟用

- 用戶想要持續運行或按排程運行的 agent
- 設定週期性觸發的自動化工作流程
- 建立跨會話記住 context 的個人 AI 助理
- 用戶說「每天執行這個」、「定期檢查這個」、「持續監控」
- 想要複製 Hermes、AutoGPT 或類似自主 agent 框架的功能
- 需要將電腦使用與排程執行結合

## 架構

```
┌──────────────────────────────────────────────────────────────┐
│                    Claude Code Runtime                        │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Crons   │  │ Dispatch │  │ Memory   │  │ Computer    │ │
│  │ Schedule │  │ Remote   │  │ Store    │  │ Use         │ │
│  │ Tasks    │  │ Agents   │  │          │  │             │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬──────┘ │
│       │              │             │                │        │
│       ▼              ▼             ▼                ▼        │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              ECC Skill + Agent Layer                  │    │
│  │                                                      │    │
│  │  skills/     agents/     commands/     hooks/        │    │
│  └──────────────────────────────────────────────────────┘    │
│       │              │             │                │        │
│       ▼              ▼             ▼                ▼        │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              MCP Server Layer                        │    │
│  │                                                      │    │
│  │  memory    github    exa    supabase    browser-use  │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

## 核心元件

### 1. 持久記憶體

使用 Claude Code 的內建記憶體系統，搭配 MCP memory 伺服器來儲存結構化資料。

**內建記憶體**（`~/.claude/projects/*/memory/`）：
- 用戶偏好、回饋、專案 context
- 以帶有 frontmatter 的 markdown 檔案儲存
- 會話開始時自動載入

**MCP memory 伺服器**（結構化知識圖譜）：
- 實體、關係、觀察
- 可查詢的圖譜結構
- 跨會話持久化

**記憶體模式：**

```
# 短期：當前會話 context
使用 TodoWrite 進行會話內任務追蹤

# 中期：專案記憶體檔案
寫入 ~/.claude/projects/*/memory/ 以跨會話回憶

# 長期：MCP 知識圖譜
使用 mcp__memory__create_entities 儲存永久結構化資料
使用 mcp__memory__create_relations 進行關係映射
使用 mcp__memory__add_observations 添加已知實體的新事實
```

### 2. 排程操作（Crons）

使用 Claude Code 的排程任務來建立週期性 agent 操作。

**設定 cron：**

```
# 通過 MCP 工具
mcp__scheduled-tasks__create_scheduled_task({
  name: "daily-pr-review",
  schedule: "0 9 * * 1-5",  # 工作日上午 9 點
  prompt: "審查 affaan-m/everything-claude-code 所有開放的 PR。對每個 PR：檢查 CI 狀態、審查變更、標記問題。將摘要寫入記憶體。",
  project_dir: "/path/to/repo"
})

# 通過 claude -p（程式化模式）
echo "審查開放的 PR 並摘要" | claude -p --project /path/to/repo
```

**常用 cron 模式：**

| 模式 | 排程 | 使用案例 |
|---------|----------|----------|
| 每日站會 | `0 9 * * 1-5` | 審查 PR、issue、部署狀態 |
| 週報回顧 | `0 10 * * 1` | 程式碼品質指標、測試覆蓋率 |
| 每小時監控 | `0 * * * *` | 生產健康狀況、錯誤率檢查 |
| 夜間建置 | `0 2 * * *` | 執行完整測試套件、安全掃描 |
| 會前準備 | `*/30 * * * *` | 為即將舉行的會議準備 context |

### 3. Dispatch / 遠端 Agent

遠端觸發 Claude Code agent 以實現事件驅動工作流程。

**Dispatch 模式：**

```bash
# 從 CI/CD 觸發
curl -X POST "https://api.anthropic.com/dispatch" \
  -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
  -d '{"prompt": "主分支建置失敗。診斷並修復。", "project": "/repo"}'

# 從 webhook 觸發
# GitHub webhook → dispatch → Claude agent → 修復 → PR

# 從另一個 agent 觸發
claude -p "分析安全掃描的輸出並為發現的問題建立 issue"
```

### 4. 電腦使用

利用 Claude 的 computer-use MCP 進行實體世界互動。

**能力：**
- 瀏覽器自動化（導航、點擊、填表、截圖）
- 桌面控制（開啟應用、輸入、滑鼠控制）
- 超出 CLI 的檔案系統操作

**在 harness 中的使用案例：**
- Web UI 的自動化測試
- 表單填寫和資料輸入
- 基於截圖的監控
- 多應用工作流程

### 5. 任務隊列

管理跨會話邊界存活的持久任務隊列。

**實作：**

```
# 通過記憶體持久化任務
將任務隊列寫入 ~/.claude/projects/*/memory/task-queue.md

# 任務格式
---
name: task-queue
type: project
description: 自主操作的持久任務隊列
---

## 活躍任務
- [ ] PR #123：如果 CI 通過則審查並批准
- [ ] 監控部署：每 30 分鐘檢查 /health，持續 2 小時
- [ ] 研究：在 AI 工具領域找到 5 個潛在客戶

## 已完成
- [x] 每日站會：審查了 3 個 PR，2 個 issue
```

## 取代 Hermes

| Hermes 元件 | ECC 等效方案 | 方式 |
|------------------|---------------|-----|
| Gateway/Router | Claude Code dispatch + crons | 排程任務觸發 agent 會話 |
| 記憶體系統 | Claude memory + MCP memory 伺服器 | 內建持久化 + 知識圖譜 |
| 工具註冊表 | MCP 伺服器 | 動態載入的工具提供者 |
| 協調 | ECC skills + agents | Skill 定義引導 agent 行為 |
| 電腦使用 | computer-use MCP | 原生瀏覽器和桌面控制 |
| Context 管理器 | 會話管理 + 記憶體 | ECC 2.0 會話生命週期 |
| 任務隊列 | 記憶體持久化的任務清單 | TodoWrite + 記憶體檔案 |

## 設定指南

### 步驟 1：設定 MCP 伺服器

確保這些設定在 `~/.claude.json` 中：

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@anthropic/memory-mcp-server"]
    },
    "scheduled-tasks": {
      "command": "npx",
      "args": ["-y", "@anthropic/scheduled-tasks-mcp-server"]
    },
    "computer-use": {
      "command": "npx",
      "args": ["-y", "@anthropic/computer-use-mcp-server"]
    }
  }
}
```

### 步驟 2：建立基本 Crons

```bash
# 每日早晨簡報
claude -p "建立一個排程任務：每個工作日上午 9 點，審查我的 GitHub 通知、開放的 PR 和日曆。將早晨簡報寫入記憶體。"

# 持續學習
claude -p "建立一個排程任務：每週日晚上 8 點，提取本週會話中的模式並更新已學習的 skill。"
```

### 步驟 3：初始化記憶體圖譜

```bash
# 引導你的身份和 context
claude -p "為以下建立記憶體實體：我（用戶個人資料）、我的專案、我的主要聯絡人。添加當前優先事項的觀察。"
```

### 步驟 4：啟用電腦使用（可選）

授予 computer-use MCP 瀏覽器和桌面控制所需的權限。

## 工作流程範例

### 自主 PR 審查者
```
Cron：工作時間每 30 分鐘
1. 檢查監控 repo 上的新 PR
2. 對每個新 PR：
   - 本地拉取分支
   - 執行測試
   - 使用 code-reviewer agent 審查變更
   - 通過 GitHub MCP 發布審查評論
3. 用審查狀態更新記憶體
```

### 個人研究 Agent
```
Cron：每日早上 6 點
1. 檢查記憶體中儲存的搜索查詢
2. 對每個查詢執行 Exa 搜索
3. 摘要新發現
4. 與昨天的結果比較
5. 將摘要寫入記憶體
6. 標記高優先級項目以供早晨審查
```

### 會議準備 Agent
```
觸發：每個日曆活動前 30 分鐘
1. 讀取日曆活動詳情
2. 在記憶體中搜索參與者的 context
3. 拉取與參與者的最近電子郵件/Slack 討論串
4. 準備談話要點和議程建議
5. 將準備文件寫入記憶體
```

## 限制

- Cron 任務在隔離的會話中執行——除非通過記憶體，否則不與互動式會話共享 context。
- 電腦使用需要明確的權限授予。不要假設已有訪問權限。
- 遠端 dispatch 可能有速率限制。設計 cron 時使用適當的間隔。
- 記憶體檔案應保持簡潔。存檔舊資料，而不是讓檔案無限增長。
- 始終驗證排程任務是否成功完成。在 cron prompt 中添加錯誤處理。

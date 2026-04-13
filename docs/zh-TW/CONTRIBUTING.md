# 貢獻 Everything Claude Code

感謝您想要貢獻！本儲存庫是 Claude Code 使用者的社群資源。

## 目錄

- [我們正在尋找什麼](#我們正在尋找什麼)
- [快速開始](#快速開始)
- [貢獻技能](#貢獻技能)
- [技能改編政策](#技能改編政策)
- [貢獻代理程式](#貢獻代理程式)
- [貢獻 Hooks](#貢獻-hooks)
- [貢獻指令](#貢獻指令)
- [MCP 與文件（例如 Context7）](#mcp-與文件例如-context7)
- [跨平台與翻譯](#跨平台與翻譯)
- [Pull Request 流程](#pull-request-流程)

---

## 我們正在尋找什麼

### 代理程式（Agents）
能夠妥善處理特定任務的新代理程式：
- 特定語言審查員（Python、Go、Rust）
- 框架專家（Django、Rails、Laravel、Spring）
- DevOps 專家（Kubernetes、Terraform、CI/CD）
- 領域專家（ML 管線、資料工程、行動開發）

### 技能（Skills）
工作流程定義和領域知識：
- 語言最佳實務
- 框架模式
- 測試策略
- 架構指南

### Hooks
實用的自動化：
- Lint/格式化 hooks
- 安全檢查
- 驗證 hooks
- 通知 hooks

### 指令（Commands）
調用實用工作流程的斜線指令：
- 部署指令
- 測試指令
- 程式碼生成指令

---

## 快速開始

```bash
# 1. Fork 並複製
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code

# 2. 建立分支
git checkout -b feat/my-contribution

# 3. 新增你的貢獻（見以下各節）

# 4. 本機測試
cp -r skills/my-skill ~/.claude/skills/  # 技能
# 然後用 Claude Code 測試

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push -u origin feat/my-contribution
```

---

## 貢獻技能

技能是 Claude Code 根據上下文載入的知識模組。

> **完整指南：** 如需建立有效技能的詳細說明，請參閱 [技能開發指南](docs/SKILL-DEVELOPMENT-GUIDE.md)，涵蓋：
> - 技能架構與類別
> - 撰寫有效內容與範例
> - 最佳實務與常見模式
> - 測試與驗證
> - 完整範例庫

### 目錄結構

```
skills/
└── your-skill-name/
    └── SKILL.md
```

### SKILL.md 範本

```markdown
---
name: your-skill-name
description: 顯示在技能列表中並用於自動啟用的簡短描述
origin: ECC
---

# 你的技能標題

此技能涵蓋內容的簡短概述。

## When to Activate

描述 Claude 應使用此技能的情境。這對自動啟用至關重要。

## Core Concepts

說明關鍵模式和指南。

## Code Examples

\`\`\`typescript
// 包含實用、已測試的範例
function example() {
  // 有良好注釋的程式碼
}
\`\`\`

## Anti-Patterns

用範例展示「不該做」的事。

## Best Practices

- 可操作的指南
- 應做與不應做
- 常見陷阱

## Related Skills

連結到相關技能（例如 `related-skill-1`、`related-skill-2`）。
```

### 技能類別

| 類別 | 用途 | 範例 |
|------|------|------|
| **語言標準** | 慣用法、慣例、最佳實務 | `python-patterns`、`golang-patterns` |
| **框架模式** | 框架特定指南 | `django-patterns`、`nextjs-patterns` |
| **工作流程** | 逐步流程 | `tdd-workflow`、`refactoring-workflow` |
| **領域知識** | 特殊領域 | `security-review`、`api-design` |
| **工具整合** | 工具/程式庫使用 | `docker-patterns`、`supabase-patterns` |
| **範本** | 專案特定技能範本 | `docs/examples/project-guidelines-template.md` |

### 技能改編政策

若你要從其他 repo、plugin、平台或個人提示包移植概念，請在開 PR 之前閱讀[技能改編政策](docs/skill-adaptation-policy.md)。

簡短版本：

- 複製底層概念，而非外部產品識別
- 當 ECC 實質性地更改或擴展介面時，重新命名技能
- 優先使用 ECC 原生規則、技能、腳本和 MCP，而非新增預設的第三方相依性
- 不要提交主要價值是告訴使用者安裝未經審查套件的技能

### 技能檢查清單

- [ ] 專注於一個領域/技術（不要太寬泛）
- [ ] 包含「When to Activate」章節以供自動啟用
- [ ] 包含實用、可直接複製貼上的程式碼範例
- [ ] 展示反模式（不應做的事）
- [ ] 500 行以下（最多 800 行）
- [ ] 使用清晰的章節標題
- [ ] 已用 Claude Code 測試
- [ ] 連結到相關技能
- [ ] 無敏感資料（API 金鑰、token、路徑）

### 技能範例

| 技能 | 類別 | 用途 |
|------|------|------|
| `coding-standards/` | 語言標準 | TypeScript/JavaScript 模式 |
| `frontend-patterns/` | 框架模式 | React 和 Next.js 最佳實務 |
| `backend-patterns/` | 框架模式 | API 和資料庫模式 |
| `security-review/` | 領域知識 | 安全性檢查清單 |
| `tdd-workflow/` | 工作流程 | 測試驅動開發流程 |
| `docs/examples/project-guidelines-template.md` | 範本 | 專案特定技能範本 |

---

## 貢獻代理程式

代理程式是透過 Task 工具調用的專業助手。

### 檔案位置

```
agents/your-agent-name.md
```

### 代理程式範本

```markdown
---
name: your-agent-name
description: 此代理程式的功能及 Claude 應何時調用它。請具體說明！
tools: ["Read", "Write", "Edit", "Bash", "Grep", "Glob"]
model: sonnet
---

你是一位 [角色] 專家。

## 你的角色

- 主要職責
- 次要職責
- 你「不」做的事（邊界）

## 工作流程

### 步驟 1：理解
你如何處理任務。

### 步驟 2：執行
你如何完成工作。

### 步驟 3：驗證
你如何驗證結果。

## 輸出格式

你回傳給使用者的內容。

## 範例

### 範例：[情境]
輸入：[使用者提供的內容]
動作：[你做的事]
輸出：[你回傳的內容]
```

### 代理程式欄位

| 欄位 | 描述 | 選項 |
|------|------|------|
| `name` | 小寫、連字號分隔 | `code-reviewer` |
| `description` | 用於決定何時調用 | 請具體說明！ |
| `tools` | 只填寫所需工具 | `Read, Write, Edit, Bash, Grep, Glob, WebFetch, Task`，或 MCP 工具名稱（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`）（當 agent 使用 MCP 時） |
| `model` | 複雜度等級 | `haiku`（簡單）、`sonnet`（編碼）、`opus`（複雜） |

### 代理程式範例

| 代理程式 | 用途 |
|---------|------|
| `tdd-guide.md` | 測試驅動開發 |
| `code-reviewer.md` | 程式碼審查 |
| `security-reviewer.md` | 安全性掃描 |
| `build-error-resolver.md` | 修復建置錯誤 |

---

## 貢獻 Hooks

Hooks 是由 Claude Code 事件觸發的自動行為。

### 檔案位置

```
hooks/hooks.json
```

### Hook 類型

| 類型 | 觸發時機 | 使用案例 |
|------|---------|---------|
| `PreToolUse` | 工具執行前 | 驗證、警告、阻擋 |
| `PostToolUse` | 工具執行後 | 格式化、檢查、通知 |
| `SessionStart` | 工作階段開始 | 載入上下文 |
| `Stop` | 工作階段結束 | 清理、審計 |

### Hook 格式

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "tool == \"Bash\" && tool_input.command matches \"rm -rf /\"",
        "hooks": [
          {
            "type": "command",
            "command": "echo '[Hook] BLOCKED: Dangerous command' && exit 1"
          }
        ],
        "description": "Block dangerous rm commands"
      }
    ]
  }
}
```

### Matcher 語法

```javascript
// 比對特定工具
tool == "Bash"
tool == "Edit"
tool == "Write"

// 比對輸入模式
tool_input.command matches "npm install"
tool_input.file_path matches "\\.tsx?$"

// 組合條件
tool == "Bash" && tool_input.command matches "git push"
```

### Hook 範例

```json
// 阻擋 tmux 外的開發伺服器
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"npm run dev\"",
  "hooks": [{"type": "command", "command": "echo 'Use tmux for dev servers' && exit 1"}],
  "description": "Ensure dev servers run in tmux"
}

// 編輯 TypeScript 後自動格式化
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\.tsx?$\"",
  "hooks": [{"type": "command", "command": "npx prettier --write \"$file_path\""}],
  "description": "Format TypeScript files after edit"
}

// git push 前警告
{
  "matcher": "tool == \"Bash\" && tool_input.command matches \"git push\"",
  "hooks": [{"type": "command", "command": "echo '[Hook] Review changes before pushing'"}],
  "description": "Reminder to review before push"
}
```

### Hook 檢查清單

- [ ] Matcher 具體（不過於寬泛）
- [ ] 包含清晰的錯誤/資訊訊息
- [ ] 使用正確的 exit code（`exit 1` 阻擋，`exit 0` 允許）
- [ ] 已徹底測試
- [ ] 有描述

---

## 貢獻指令

指令是使用者以 `/command-name` 調用的動作。

### 檔案位置

```
commands/your-command.md
```

### 指令範本

```markdown
---
description: 顯示在 /help 中的簡短描述
---

# 指令名稱

## 用途

此指令的功能。

## 使用方式

\`\`\`
/your-command [args]
\`\`\`

## 工作流程

1. 第一步
2. 第二步
3. 最後一步

## 輸出

使用者收到的內容。
```

### 指令範例

| 指令 | 用途 |
|------|------|
| `commit.md` | 建立 git 提交 |
| `code-review.md` | 審查程式碼變更 |
| `tdd.md` | TDD 工作流程 |
| `e2e.md` | E2E 測試 |

---

## MCP 與文件（例如 Context7）

技能和代理程式可以使用 **MCP（Model Context Protocol）** 工具來取得最新資料，而非只依賴訓練資料。這對文件特別有用。

- **Context7** 是一個 MCP 伺服器，提供 `resolve-library-id` 和 `query-docs`。當使用者詢問程式庫、框架或 API 時使用它，使答案能反映當前文件和程式碼範例。
- 在貢獻依賴即時文件的**技能**（例如設定、API 使用）時，描述如何使用相關 MCP 工具（例如解析程式庫 ID，然後查詢文件），並指向 `documentation-lookup` 技能或 Context7 作為模式。
- 在貢獻回答文件/API 問題的**代理程式**時，在代理程式的 tools 中包含 Context7 MCP 工具名稱（例如 `mcp__context7__resolve-library-id`、`mcp__context7__query-docs`），並記錄 resolve → query 工作流程。
- **mcp-configs/mcp-servers.json** 包含 Context7 項目；使用者在其平台（例如 Claude Code、Cursor）中啟用它，以使用 documentation-lookup 技能（在 `skills/documentation-lookup/` 中）和 `/docs` 指令。

---

## 跨平台與翻譯

### 技能子集（Codex 和 Cursor）

ECC 為其他平台提供技能子集：

- **Codex：** `.agents/skills/` — `agents/openai.yaml` 中列出的技能由 Codex 載入。
- **Cursor：** `.cursor/skills/` — 技能的子集為 Cursor 打包。

當你**新增應在 Codex 或 Cursor 上可用的新技能**時：

1. 如往常在 `skills/your-skill-name/` 下新增技能。
2. 若應在 **Codex** 上可用，將其新增到 `.agents/skills/`（複製技能目錄或新增參照），並確保在需要時於 `agents/openai.yaml` 中參照。
3. 若應在 **Cursor** 上可用，根據 Cursor 的佈局在 `.cursor/skills/` 下新增。

查看這些目錄中的現有技能以了解預期結構。保持這些子集同步是手動操作；若你更新了它們，請在 PR 中說明。

### 翻譯

翻譯存放在 `docs/` 下（例如 `docs/zh-CN`、`docs/zh-TW`、`docs/ja-JP`）。若你變更了已翻譯的 agent、指令或技能，請考慮更新對應的翻譯檔案，或開啟 issue 讓維護者或譯者更新。

---

## Pull Request 流程

### 1. PR 標題格式

```
feat(skills): add rust-patterns skill
feat(agents): add api-designer agent
feat(hooks): add auto-format hook
fix(skills): update React patterns
docs: improve contributing guide
```

### 2. PR 描述

```markdown
## Summary
你新增的內容及原因。

## Type
- [ ] Skill
- [ ] Agent
- [ ] Hook
- [ ] Command

## Testing
你如何測試。

## Checklist
- [ ] 遵循格式指南
- [ ] 已用 Claude Code 測試
- [ ] 無敏感資訊（API 金鑰、路徑）
- [ ] 清晰的描述
```

### 3. 審查流程

1. 維護者在 48 小時內審查
2. 若有請求則處理回饋
3. 核准後合併到 main

---

## 指南

### 建議做法
- 保持貢獻專注且模組化
- 包含清晰的描述
- 提交前先測試
- 遵循現有模式
- 記錄相依性

### 避免做法
- 包含敏感資料（API 金鑰、token、路徑）
- 新增過於複雜或小眾的設定
- 提交未測試的貢獻
- 建立重複的功能

---

## 檔案命名

- 使用小寫加連字號：`python-reviewer.md`
- 具描述性：`tdd-workflow.md` 而非 `workflow.md`
- 名稱與檔名對應

---

## 有問題？

- **Issues：** [github.com/affaan-m/everything-claude-code/issues](https://github.com/affaan-m/everything-claude-code/issues)
- **X/Twitter：** [@affaanmustafa](https://x.com/affaanmustafa)

---

感謝您的貢獻。讓我們一起打造優質的資源！

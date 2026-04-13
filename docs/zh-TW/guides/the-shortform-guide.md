# Claude Code 完整速查指南

![標題：Anthropic Hackathon 得獎作品 - Claude Code 技巧與訣竅](./assets/images/shortform/00-header.png)

---

**自二月實驗性推出以來一直是 Claude Code 的忠實用戶，並與 [@DRodriguezFX](https://x.com/DRodriguezFX) 合作，完全使用 Claude Code 打造 [zenith.chat](https://zenith.chat)，贏得 Anthropic x Forum Ventures hackathon。**

以下是我使用 10 個月後的完整設定：skills、hooks、subagents、MCPs、plugins，以及真正有效的做法。

---

## Skills 與指令

Skills 是主要的工作流程介面。它們像是有範疇的工作流程套件：可重複使用的 prompt、結構、輔助檔案，以及在需要特定執行模式時使用的 codemaps。

與 Opus 4.5 進行長時間 coding 後，想清除死碼和散落的 .md 檔案？執行 `/refactor-clean`。需要測試？`/tdd`、`/e2e`、`/test-coverage`。那些斜線項目很方便，但真正持久的單位是底層的 skill。Skills 也可以包含 codemaps——讓 Claude 快速瀏覽程式碼庫而不需耗費大量 context 進行探索的方式。

![終端機顯示鏈式指令](./assets/images/shortform/02-chaining-commands.jpeg)
*將指令鏈接在一起*

ECC 仍然提供 `commands/` 層，但最好將其視為遷移期間的舊版斜線項目相容性。持久的邏輯應存放於 skills 中。

- **Skills**：`~/.claude/skills/` - 標準工作流程定義
- **Commands**：`~/.claude/commands/` - 仍需要時使用的舊版斜線項目 shim

```bash
# Skill 結構範例
~/.claude/skills/
  pmx-guidelines.md      # 專案特定模式
  coding-standards.md    # 語言最佳實務
  tdd-workflow/          # 含 SKILL.md 的多檔案 skill
  security-review/       # 基於檢查清單的 skill
```

---

## Hooks

Hooks 是基於觸發器的自動化，會在特定事件發生時啟動。與 skills 不同，它們受限於 tool 呼叫和生命週期事件。

**Hook 類型：**

1. **PreToolUse** - 在 tool 執行之前（驗證、提醒）
2. **PostToolUse** - 在 tool 完成之後（格式化、回饋循環）
3. **UserPromptSubmit** - 當你送出訊息時
4. **Stop** - 當 Claude 完成回應時
5. **PreCompact** - 在 context 壓縮之前
6. **Notification** - 權限請求

**範例：在長時間執行的指令前提醒使用 tmux**

```json
{
  "PreToolUse": [
    {
      "matcher": "tool == \"Bash\" && tool_input.command matches \"(npm|pnpm|yarn|cargo|pytest)\"",
      "hooks": [
        {
          "type": "command",
          "command": "if [ -z \"$TMUX\" ]; then echo '[Hook] Consider tmux for session persistence' >&2; fi"
        }
      ]
    }
  ]
}
```

![PostToolUse hook 回饋](./assets/images/shortform/03-posttooluse-hook.png)
*執行 PostToolUse hook 時，在 Claude Code 中獲得回饋的範例*

**專業技巧：** 使用 `hookify` plugin 以對話方式建立 hooks，而非手動撰寫 JSON。執行 `/hookify` 並描述你想要的內容。

---

## Subagents

Subagents 是你的 orchestrator（主 Claude）可以委派任務的程序，具有有限的範疇。它們可以在背景或前台執行，為主 agent 釋放 context。

Subagents 與 skills 配合良好——能夠執行部分 skills 的 subagent 可以被委派任務並自主使用這些 skills。它們也可以透過特定的 tool 權限進行沙箱化。

```bash
# Subagent 結構範例
~/.claude/agents/
  planner.md           # 功能實作規劃
  architect.md         # 系統設計決策
  tdd-guide.md         # 測試驅動開發
  code-reviewer.md     # 品質/安全審查
  security-reviewer.md # 漏洞分析
  build-error-resolver.md
  e2e-runner.md
  refactor-cleaner.md
```

為每個 subagent 設定允許的 tools、MCPs 和權限，以實現適當的範疇控制。

---

## Rules 與記憶體

你的 `.rules` 資料夾存放 `.md` 檔案，包含 Claude 應該「始終遵循」的最佳實務。有兩種方式：

1. **單一 CLAUDE.md** - 所有內容放在一個檔案（使用者或專案層級）
2. **Rules 資料夾** - 依關注點分組的模組化 `.md` 檔案

```bash
~/.claude/rules/
  security.md      # 不硬編碼密鑰，驗證輸入
  coding-style.md  # 不可變性，檔案組織
  testing.md       # TDD 工作流程，80% 覆蓋率
  git-workflow.md  # Commit 格式，PR 流程
  agents.md        # 何時委派給 subagents
  performance.md   # 模型選擇，context 管理
```

**Rules 範例：**

- 程式碼庫中不使用 emoji
- 前端避免紫色調
- 部署前必須測試程式碼
- 優先採用模組化程式碼而非大型檔案
- 絕不 commit console.log

---

## MCPs（Model Context Protocol）

MCPs 讓 Claude 直接連接外部服務。這不是 API 的替代品——它是圍繞 API 的 prompt 驅動包裝器，在瀏覽資訊時提供更多彈性。

**範例：** Supabase MCP 讓 Claude 可以直接提取特定資料、在上游執行 SQL，無需複製貼上。資料庫、部署平台等同理。

![Supabase MCP 列出資料表](./assets/images/shortform/04-supabase-mcp.jpeg)
*Supabase MCP 列出 public schema 中資料表的範例*

**Claude 中的 Chrome：** 是一個內建的 plugin MCP，讓 Claude 能自主控制你的瀏覽器——點擊瀏覽以了解運作方式。

**重要：Context Window 管理**

對 MCPs 要有選擇性。我將所有 MCPs 保存在使用者設定中，但**停用所有未使用的**。前往 `/plugins` 向下捲動，或執行 `/mcp`。

![/plugins 介面](./assets/images/shortform/05-plugins-interface.jpeg)
*使用 /plugins 瀏覽 MCPs，查看目前已安裝的 MCPs 及其狀態*

啟用太多 tools，你 200k 的 context window 在壓縮前可能只剩 70k。效能會顯著下降。

**經驗法則：** 設定中保留 20-30 個 MCPs，但啟用數量保持在 10 個以下 / 活躍 tools 保持在 80 個以下。

```bash
# 查看已啟用的 MCPs
/mcp

# 在 ~/.claude/settings.json 或目前 repo 的 .mcp.json 中停用未使用的
```

---

## Plugins

Plugins 將 tools 打包以便輕鬆安裝，取代繁瑣的手動設定。一個 plugin 可以是 skill + MCP 的組合，或是 hooks/tools 的套件。

**安裝 plugins：**

```bash
# 新增市集
# @mixedbread-ai 的 mgrep plugin
claude plugin marketplace add https://github.com/mixedbread-ai/mgrep

# 開啟 Claude，執行 /plugins，找到新市集，從那裡安裝
```

![Marketplaces 標籤顯示 mgrep](./assets/images/shortform/06-marketplaces-mgrep.jpeg)
*顯示新安裝的 Mixedbread-Grep 市集*

**LSP Plugins** 在你經常在編輯器外使用 Claude Code 時特別有用。Language Server Protocol 讓 Claude 獲得即時型別檢查、跳至定義和智慧補全功能，無需開啟 IDE。

```bash
# 已啟用的 plugins 範例
typescript-lsp@claude-plugins-official  # TypeScript 智慧功能
pyright-lsp@claude-plugins-official     # Python 型別檢查
hookify@claude-plugins-official         # 以對話方式建立 hooks
mgrep@Mixedbread-Grep                   # 比 ripgrep 更好的搜尋
```

與 MCPs 相同的警告——注意你的 context window。

---

## 技巧與訣竅

### 鍵盤快捷鍵

- `Ctrl+U` - 刪除整行（比連按退格鍵更快）
- `!` - 快速 bash 指令前綴
- `@` - 搜尋檔案
- `/` - 啟動斜線指令
- `Shift+Enter` - 多行輸入
- `Tab` - 切換思考顯示
- `Esc Esc` - 中斷 Claude / 還原程式碼

### 並行工作流程

- **Fork**（`/fork`）- Fork 對話，以並行方式執行不重疊的任務，而非發送排隊訊息
- **Git Worktrees** - 讓多個 Claude 並行工作而不產生衝突。每個 worktree 是獨立的 checkout

```bash
git worktree add ../feature-branch feature-branch
# 現在在每個 worktree 中執行獨立的 Claude 實例
```

### 長時間執行指令使用 tmux

串流並監看 Claude 執行的 logs/bash 程序：

<https://github.com/user-attachments/assets/shortform/07-tmux-video.mp4>

```bash
tmux new -s dev
# Claude 在這裡執行指令，你可以分離再重新附加
tmux attach -t dev
```

### mgrep > grep

`mgrep` 比 ripgrep/grep 有顯著改進。透過 plugin 市集安裝，然後使用 `/mgrep` skill。支援本地搜尋和網路搜尋。

```bash
mgrep "function handleSubmit"  # 本地搜尋
mgrep --web "Next.js 15 app router changes"  # 網路搜尋
```

### 其他實用指令

- `/rewind` - 返回先前的狀態
- `/statusline` - 自訂顯示分支、context 百分比、todos
- `/checkpoints` - 檔案層級的復原點
- `/compact` - 手動觸發 context 壓縮

### GitHub Actions CI/CD

在你的 PR 上設定程式碼審查搭配 GitHub Actions。設定後 Claude 可以自動審查 PR。

![Claude bot 核准 PR](./assets/images/shortform/08-github-pr-review.jpeg)
*Claude 核准 bug 修復 PR*

### 沙箱化

對高風險操作使用沙箱模式——Claude 在受限環境中執行，不影響你的實際系統。

---

## 關於編輯器

你的編輯器選擇對 Claude Code 工作流程有顯著影響。雖然 Claude Code 可在任何終端機中運作，但搭配功能強大的編輯器可解鎖即時檔案追蹤、快速導覽和整合指令執行。

### Zed（我的偏好）

我使用 [Zed](https://zed.dev)——以 Rust 撰寫，所以真的很快。瞬間開啟，處理龐大的程式碼庫毫不費力，幾乎不佔用系統資源。

**為何 Zed + Claude Code 是絕佳組合：**

- **速度** - 基於 Rust 的效能意味著 Claude 快速編輯檔案時不會卡頓。你的編輯器跟得上
- **Agent Panel 整合** - Zed 的 Claude 整合讓你在 Claude 編輯時即時追蹤檔案變更。無需離開編輯器即可跳轉至 Claude 參考的檔案
- **CMD+Shift+R 指令面板** - 在可搜尋的 UI 中快速存取所有自訂斜線指令、除錯工具、建置腳本
- **極低資源使用** - 在繁重操作期間不會與 Claude 競爭 RAM/CPU。執行 Opus 時尤其重要
- **Vim 模式** - 如果你喜歡，支援完整的 vim 鍵盤綁定

![Zed 編輯器與自訂指令](./assets/images/shortform/09-zed-editor.jpeg)
*使用 CMD+Shift+R 的 Zed 編輯器自訂指令下拉選單。右下角的靶心圖示顯示 Following 模式。*

**編輯器通用技巧：**

1. **分割螢幕** - 一側是帶有 Claude Code 的終端機，另一側是編輯器
2. **Ctrl + G** - 快速在 Zed 中開啟 Claude 目前正在處理的檔案
3. **自動儲存** - 啟用自動儲存，確保 Claude 讀取的檔案始終是最新的
4. **Git 整合** - 在 commit 前使用編輯器的 git 功能審查 Claude 的變更
5. **檔案監視器** - 大多數編輯器會自動重新載入已變更的檔案，確認此功能已啟用

### VSCode / Cursor

這也是可行的選擇，與 Claude Code 配合良好。你可以在終端機格式中使用，透過 `\ide` 與編輯器自動同步以啟用 LSP 功能（現在與 plugins 有些重疊）。或者選擇與編輯器更整合、具有相符 UI 的擴充功能。

![VS Code Claude Code 擴充功能](./assets/images/shortform/10-vscode-extension.jpeg)
*VS Code 擴充功能提供直接整合到 IDE 中的原生圖形介面。*

---

## 我的設定

### Plugins

**已安裝：**（我通常一次只啟用其中 4-5 個）

```markdown
ralph-wiggum@claude-code-plugins       # 循環自動化
frontend-design@claude-code-plugins    # UI/UX 模式
commit-commands@claude-code-plugins    # Git 工作流程
security-guidance@claude-code-plugins  # 安全檢查
pr-review-toolkit@claude-code-plugins  # PR 自動化
typescript-lsp@claude-plugins-official # TS 智慧功能
hookify@claude-plugins-official        # Hook 建立
code-simplifier@claude-plugins-official
feature-dev@claude-code-plugins
explanatory-output-style@claude-code-plugins
code-review@claude-code-plugins
context7@claude-plugins-official       # 即時文件
pyright-lsp@claude-plugins-official    # Python 型別
mgrep@Mixedbread-Grep                  # 更好的搜尋
```

### MCP Servers

**已設定（使用者層級）：**

```json
{
  "github": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-github"] },
  "firecrawl": { "command": "npx", "args": ["-y", "firecrawl-mcp"] },
  "supabase": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server-supabase@latest", "--project-ref=YOUR_REF"]
  },
  "memory": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-memory"] },
  "sequential-thinking": {
    "command": "npx",
    "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
  },
  "vercel": { "type": "http", "url": "https://mcp.vercel.com" },
  "railway": { "command": "npx", "args": ["-y", "@railway/mcp-server"] },
  "cloudflare-docs": { "type": "http", "url": "https://docs.mcp.cloudflare.com/mcp" },
  "cloudflare-workers-bindings": {
    "type": "http",
    "url": "https://bindings.mcp.cloudflare.com/mcp"
  },
  "clickhouse": { "type": "http", "url": "https://mcp.clickhouse.cloud/mcp" },
  "AbletonMCP": { "command": "uvx", "args": ["ableton-mcp"] },
  "magic": { "command": "npx", "args": ["-y", "@magicuidesign/mcp@latest"] }
}
```

這是關鍵——我設定了 14 個 MCPs，但每個專案只啟用約 5-6 個。保持 context window 健康。

### 主要 Hooks

```json
{
  "PreToolUse": [
    { "matcher": "npm|pnpm|yarn|cargo|pytest", "hooks": ["tmux reminder"] },
    { "matcher": "Write && .md file", "hooks": ["block unless README/CLAUDE"] },
    { "matcher": "git push", "hooks": ["open editor for review"] }
  ],
  "PostToolUse": [
    { "matcher": "Edit && .ts/.tsx/.js/.jsx", "hooks": ["prettier --write"] },
    { "matcher": "Edit && .ts/.tsx", "hooks": ["tsc --noEmit"] },
    { "matcher": "Edit", "hooks": ["grep console.log warning"] }
  ],
  "Stop": [
    { "matcher": "*", "hooks": ["check modified files for console.log"] }
  ]
}
```

### 自訂 Status Line

顯示使用者、目錄、帶有 dirty 指示器的 git 分支、剩餘 context 百分比、模型、時間和 todo 數量：

![自訂 status line](./assets/images/shortform/11-statusline.jpeg)
*我的 Mac 根目錄中的 statusline 範例*

```
affoon:~ ctx:65% Opus 4.5 19:52
▌▌ plan mode on (shift+tab to cycle)
```

### Rules 結構

```
~/.claude/rules/
  security.md      # 強制安全檢查
  coding-style.md  # 不可變性，檔案大小限制
  testing.md       # TDD，80% 覆蓋率
  git-workflow.md  # Conventional commits
  agents.md        # Subagent 委派規則
  patterns.md      # API 回應格式
  performance.md   # 模型選擇（Haiku vs Sonnet vs Opus）
  hooks.md         # Hook 文件
```

### Subagents

```
~/.claude/agents/
  planner.md           # 分解功能
  architect.md         # 系統設計
  tdd-guide.md         # 先寫測試
  code-reviewer.md     # 品質審查
  security-reviewer.md # 漏洞掃描
  build-error-resolver.md
  e2e-runner.md        # Playwright 測試
  refactor-cleaner.md  # 移除死碼
  doc-updater.md       # 保持文件同步
```

---

## 重點整理

1. **不要過度複雜化** - 將設定視為微調，而非架構
2. **Context window 是珍貴資源** - 停用未使用的 MCPs 和 plugins
3. **並行執行** - fork 對話，使用 git worktrees
4. **自動化重複性工作** - hooks 用於格式化、linting、提醒
5. **限定 subagents 的範疇** - 有限的 tools = 專注的執行

---

## 參考資料

- [Plugins 參考](https://code.claude.com/docs/en/plugins-reference)
- [Hooks 文件](https://code.claude.com/docs/en/hooks)
- [Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [互動模式](https://code.claude.com/docs/en/interactive-mode)
- [記憶體系統](https://code.claude.com/docs/en/memory)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [MCP 概覽](https://code.claude.com/docs/en/mcp-overview)

---

**注意：** 這是詳細內容的子集。進階模式請參閱[完整指南](./the-longform-guide.md)。

---

*在紐約市的 Anthropic x Forum Ventures hackathon 中，與 [@DRodriguezFX](https://x.com/DRodriguezFX) 合作打造 [zenith.chat](https://zenith.chat) 獲獎*

# 儲存庫評估 vs 目前設定

**日期：** 2026-03-21
**分支：** `claude/evaluate-repo-comparison-ASZ9Y`

---

## 目前設定（`~/.claude/`）

目前的 Claude Code 安裝幾乎是最精簡的：

| 元件 | 目前 |
|------|------|
| Agents | 0 |
| Skills | 0 已安裝 |
| Commands | 0 |
| Hooks | 1（Stop: git check） |
| Rules | 0 |
| MCP configs | 0 |

**已安裝的 hooks：**
- `Stop` → `stop-hook-git-check.sh` — 若有未 commit 的變更或未推送的 commits，則封鎖 session 結束

**已安裝的權限：**
- `Skill` — 允許 skill 呼叫

**Plugins：** 僅 `blocklist.json`（無已安裝的活躍 plugins）

---

## 此儲存庫（`everything-claude-code` v1.9.0）

| 元件 | 儲存庫 |
|------|--------|
| Agents | 28 |
| Skills | 116 |
| Commands | 59 |
| Rules 集 | 12 種語言 + 通用（60+ 個 rule 檔案） |
| Hooks | 完整系統（PreToolUse, PostToolUse, SessionStart, Stop） |
| MCP configs | 1（Context7 + 其他） |
| Schemas | 9 個 JSON 驗證器 |
| Scripts/CLI | 46+ 個 Node.js 模組 + 多個 CLI |
| Tests | 58 個測試檔案 |
| 安裝 profiles | core, developer, security, research, full |
| 支援的 harnesses | Claude Code, Codex, Cursor, OpenCode |

---

## 缺口分析

### Hooks
- **目前：** 1 個 Stop hook（git 衛生檢查）
- **儲存庫：** 完整的 hook 矩陣，涵蓋：
  - 危險命令封鎖（`rm -rf`、force push）
  - 檔案編輯時自動格式化
  - Dev server tmux 強制執行
  - 成本追蹤
  - Session 評估和治理擷取
  - MCP 健康監控

### Agents（缺少 28 個）
儲存庫為每個主要工作流程提供專業 agents：
- 語言審查器：TypeScript, Python, Go, Java, Kotlin, Rust, C++, Flutter
- 建置解析器：Go, Java, Kotlin, Rust, C++, PyTorch
- 工作流程 agents：planner, tdd-guide, code-reviewer, security-reviewer, architect
- 自動化：loop-operator, doc-updater, refactor-cleaner, harness-optimizer

### Skills（缺少 116 個）
涵蓋以下領域的知識模組：
- 語言模式（Python, Go, Kotlin, Rust, C++, Java, Swift, Perl, Laravel, Django）
- 測試策略（TDD, E2E, 覆蓋率）
- 架構模式（backend, frontend, API 設計, 資料庫遷移）
- AI/ML 工作流程（Claude API, eval harness, agent 迴圈, 成本感知 pipelines）
- 商業工作流程（投資者資料, 市場研究, 內容引擎）

### Commands（缺少 59 個）
- `/tdd`, `/plan`, `/e2e`, `/code-review` — 核心開發工作流程
- `/sessions`, `/save-session`, `/resume-session` — session 持久化
- `/orchestrate`, `/multi-plan`, `/multi-execute` — 多 agent 協調
- `/learn`, `/skill-create`, `/evolve` — 持續改進
- `/build-fix`, `/verify`, `/quality-gate` — 建置/品質自動化

### Rules（缺少 60+ 個檔案）
針對以下語言的語言特定程式碼風格、模式、測試和安全指南：
TypeScript, Python, Go, Java, Kotlin, Rust, C++, C#, Swift, Perl, PHP 以及通用/跨語言 rules。

---

## 建議

### 立即價值（core 安裝）
執行 `ecc install --profile core` 以取得：
- 核心 agents（code-reviewer, planner, tdd-guide, security-reviewer）
- 必要 skills（tdd-workflow, coding-standards, security-review）
- 關鍵 commands（/tdd, /plan, /code-review, /build-fix）

### 完整安裝
執行 `ecc install --profile full` 以取得全部 28 個 agents、116 個 skills 和 59 個 commands。

### Hooks 升級
目前的 Stop hook 很紮實。儲存庫的 `hooks.json` 新增：
- 危險命令封鎖（安全性）
- 自動格式化（品質）
- 成本追蹤（可觀測性）
- Session 評估（學習）

### Rules
新增語言 rules（例如 TypeScript、Python）可提供永遠啟用的程式碼撰寫指南，無需依賴每次 session 的提示。

---

## 目前設定的優點

- `stop-hook-git-check.sh` Stop hook 具備生產品質，已強制執行良好的 git 衛生規範
- `Skill` 權限設定正確
- 設定乾淨，無衝突或垃圾

---

## 摘要

目前的設定本質上是一個空白板，帶有一個實作良好的 git 衛生 hook。此儲存庫提供了一個完整、經生產驗證的增強層，涵蓋 agents、skills、commands、hooks 和 rules，並具有選擇性安裝系統，讓您可以精確新增所需內容，而不會讓設定過於臃腫。

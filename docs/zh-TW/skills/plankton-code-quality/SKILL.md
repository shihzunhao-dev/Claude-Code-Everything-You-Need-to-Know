---
name: plankton-code-quality
description: "使用 Plankton 進行寫入時程式碼品質強制執行 — 透過 hook 在每次檔案編輯時自動格式化、lint 和 Claude 驅動修復。"
origin: community
---

# Plankton 程式碼品質 Skill

Plankton（致謝：@alxfazio）的整合參考，這是一個用於 Claude Code 的寫入時程式碼品質強制執行系統。Plankton 透過 PostToolUse hook 在每次檔案編輯時執行格式化工具和 linter，然後啟動 Claude 子程序來修復 agent 未能捕捉到的違規。

## 何時使用

- 你希望在每次檔案編輯時自動格式化和 lint（而不僅僅在 commit 時）
- 你需要防範 agent 修改 linter 設定來通過檢查而非修復程式碼
- 你想要分層模型路由進行修復（Haiku 處理簡單樣式、Sonnet 處理邏輯、Opus 處理型別）
- 你使用多種語言（Python、TypeScript、Shell、YAML、JSON、TOML、Markdown、Dockerfile）

## 運作方式

### 三階段架構

每當 Claude Code 編輯或寫入檔案時，Plankton 的 `multi_linter.sh` PostToolUse hook 會執行：

```
Phase 1: 自動格式化（靜默）
├─ 執行格式化工具（ruff format、biome、shfmt、taplo、markdownlint）
├─ 靜默修復 40-50% 的問題
└─ 不向主 agent 輸出

Phase 2: 收集違規（JSON）
├─ 執行 linter 並收集無法自動修復的違規
├─ 回傳結構化 JSON：{line, column, code, message, linter}
└─ 仍不向主 agent 輸出

Phase 3: 委派 + 驗證
├─ 啟動 claude -p 子程序，傳入違規 JSON
├─ 根據違規複雜度路由至模型層級：
│   ├─ Haiku：格式化、import、樣式（E/W/F codes）— 120s 逾時
│   ├─ Sonnet：複雜度、重構（C901、PLR codes）— 300s 逾時
│   └─ Opus：型別系統、深度推理（unresolved-attribute）— 600s 逾時
├─ 重新執行 Phase 1+2 以驗證修復
└─ 乾淨則 Exit 0，仍有違規則 Exit 2（回報給主 agent）
```

### 主 Agent 看到什麼

| 情境 | Agent 看到 | Hook exit |
|----------|-----------|-----------|
| 無違規 | 無 | 0 |
| 子程序全部修復 | 無 | 0 |
| 子程序修復後仍有違規 | `[hook] N violation(s) remain` | 2 |
| 建議性（重複、舊工具） | `[hook:advisory] ...` | 0 |

主 agent 只會看到子程序無法修復的問題。大多數品質問題都是透明地解決的。

### 設定保護（防範規則繞過）

LLM 會修改 `.ruff.toml` 或 `biome.json` 來停用規則而非修復程式碼。Plankton 透過三層防護來阻擋：

1. **PreToolUse hook** — `protect_linter_configs.sh` 在編輯發生前阻擋所有 linter 設定的修改
2. **Stop hook** — `stop_config_guardian.sh` 在 session 結束時透過 `git diff` 偵測設定變更
3. **受保護檔案清單** — `.ruff.toml`、`biome.json`、`.shellcheckrc`、`.yamllint`、`.hadolint.yaml` 等

### 套件管理器強制執行

Bash 上的 PreToolUse hook 會阻擋舊式套件管理器：
- `pip`、`pip3`、`poetry`、`pipenv` → 阻擋（使用 `uv`）
- `npm`、`yarn`、`pnpm` → 阻擋（使用 `bun`）
- 允許的例外：`npm audit`、`npm view`、`npm publish`

## 設定

### 快速開始

> **注意：** Plankton 需要從其儲存庫手動安裝。安裝前請先審閱程式碼。

```bash
# 安裝核心相依套件
brew install jaq ruff uv

# 安裝 Python linter
uv sync --all-extras

# 啟動 Claude Code — hook 自動啟用
claude
```

無需安裝指令，無需 plugin 設定。當你在 Plankton 目錄中執行 Claude Code 時，`.claude/settings.json` 中的 hook 會自動被載入。

### 個別專案整合

要在你自己的專案中使用 Plankton hook：

1. 將 `.claude/hooks/` 目錄複製到你的專案
2. 複製 `.claude/settings.json` hook 設定
3. 複製 linter 設定檔（`.ruff.toml`、`biome.json` 等）
4. 安裝你所使用語言的 linter

### 語言特定相依套件

| 語言 | 必需 | 選用 |
|----------|----------|----------|
| Python | `ruff`、`uv` | `ty`（型別）、`vulture`（死碼）、`bandit`（安全） |
| TypeScript/JS | `biome` | `oxlint`、`semgrep`、`knip`（死 export） |
| Shell | `shellcheck`、`shfmt` | — |
| YAML | `yamllint` | — |
| Markdown | `markdownlint-cli2` | — |
| Dockerfile | `hadolint`（>= 2.12.0） | — |
| TOML | `taplo` | — |
| JSON | `jaq` | — |

## 與 ECC 搭配使用

### 互補而非重疊

| 面向 | ECC | Plankton |
|---------|-----|----------|
| 程式碼品質強制 | PostToolUse hook（Prettier、tsc） | PostToolUse hook（20+ linter + 子程序修復） |
| 安全掃描 | AgentShield、security-reviewer agent | Bandit（Python）、Semgrep（TypeScript） |
| 設定保護 | — | PreToolUse 阻擋 + Stop hook 偵測 |
| 套件管理器 | 偵測 + 設定 | 強制執行（阻擋舊式 PM） |
| CI 整合 | — | Pre-commit hook 用於 git |
| 模型路由 | 手動（`/model opus`） | 自動（違規複雜度 → 層級） |

### 建議搭配方式

1. 安裝 ECC 作為你的 plugin（agent、skill、command、rule）
2. 加入 Plankton hook 進行寫入時品質強制
3. 使用 AgentShield 進行安全稽核
4. 使用 ECC 的 verification-loop 作為 PR 前的最終閘門

### 避免 Hook 衝突

如果同時執行 ECC 和 Plankton hook：
- ECC 的 Prettier hook 和 Plankton 的 biome 格式化工具可能在 JS/TS 檔案上衝突
- 解決方式：使用 Plankton 時停用 ECC 的 Prettier PostToolUse hook（Plankton 的 biome 更全面）
- 兩者可以在不同檔案類型上共存（ECC 處理 Plankton 未涵蓋的部分）

## 設定參考

Plankton 的 `.claude/hooks/config.json` 控制所有行為：

```json
{
  "languages": {
    "python": true,
    "shell": true,
    "yaml": true,
    "json": true,
    "toml": true,
    "dockerfile": true,
    "markdown": true,
    "typescript": {
      "enabled": true,
      "js_runtime": "auto",
      "biome_nursery": "warn",
      "semgrep": true
    }
  },
  "phases": {
    "auto_format": true,
    "subprocess_delegation": true
  },
  "subprocess": {
    "tiers": {
      "haiku":  { "timeout": 120, "max_turns": 10 },
      "sonnet": { "timeout": 300, "max_turns": 10 },
      "opus":   { "timeout": 600, "max_turns": 15 }
    },
    "volume_threshold": 5
  }
}
```

**關鍵設定：**
- 停用你不使用的語言以加速 hook
- `volume_threshold` — 違規數超過此值會自動升級至更高層級模型
- `subprocess_delegation: false` — 完全跳過 Phase 3（僅回報違規）

## 環境變數覆寫

| 變數 | 用途 |
|----------|---------|
| `HOOK_SKIP_SUBPROCESS=1` | 跳過 Phase 3，直接回報違規 |
| `HOOK_SUBPROCESS_TIMEOUT=N` | 覆寫層級逾時 |
| `HOOK_DEBUG_MODEL=1` | 記錄模型選擇決策 |
| `HOOK_SKIP_PM=1` | 略過套件管理器強制執行 |

## 參考資料

- Plankton（致謝：@alxfazio）
- Plankton REFERENCE.md — 完整架構文件（致謝：@alxfazio）
- Plankton SETUP.md — 詳細安裝指南（致謝：@alxfazio）

## ECC v1.8 新增

### 可複製的 Hook Profile

設定嚴格品質行為：

```bash
export ECC_HOOK_PROFILE=strict
export ECC_QUALITY_GATE_FIX=true
export ECC_QUALITY_GATE_STRICT=true
```

### 語言閘門表

- TypeScript/JavaScript：偏好 Biome，Prettier 為備選
- Python：Ruff format/check
- Go：gofmt

### 設定竄改防護

在品質強制執行期間，標記同一迭代中的設定檔變更：

- `biome.json`、`.eslintrc*`、`prettier.config*`、`tsconfig.json`、`pyproject.toml`

若設定被修改以抑制違規，需在合併前進行明確審閱。

### CI 整合模式

在 CI 中使用與本機 hook 相同的指令：

1. 執行格式化檢查
2. 執行 lint/型別檢查
3. 嚴格模式下快速失敗
4. 發布修復摘要

### 健康指標

追蹤：
- 被閘門標記的編輯次數
- 平均修復時間
- 按類別的重複違規
- 因閘門失敗導致的合併阻擋

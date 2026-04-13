---
name: continuous-learning-v2
description: Instinct-based learning system that observes sessions via hooks, creates atomic instincts with confidence scoring, and evolves them into skills/commands/agents. v2.1 adds project-scoped instincts to prevent cross-project contamination.
origin: ECC
version: 2.1.0
---

# 持續學習 v2.1 - 基於本能的架構

進階學習系統，透過原子「本能」（帶信心評分的小型學習行為）將你的 Claude Code 工作階段轉化為可重用知識。

**v2.1** 新增**專案範圍本能** — React 模式留在你的 React 專案，Python 慣例留在你的 Python 專案，通用模式（例如「始終驗證輸入」）則全域共享。

## 何時啟用

- 設定從 Claude Code 工作階段自動學習
- 透過 hooks 配置基於本能的行為提取
- 調整學習行為的信心門檻
- 檢視、匯出或匯入本能庫
- 將本能演化為完整技能、指令或 agent
- 管理專案範圍與全域本能
- 將本能從專案範圍提升為全域範圍

## v2.1 的新功能

| 功能 | v2.0 | v2.1 |
|------|------|------|
| 儲存 | 全域（~/.claude/homunculus/） | 專案範圍（projects/<hash>/） |
| 範圍 | 所有本能適用於各處 | 專案範圍 + 全域 |
| 偵測 | 無 | git remote URL / repo 路徑 |
| 提升 | 不適用 | 在 2+ 個專案中出現時，專案 → 全域 |
| 指令 | 4 個（status/evolve/export/import） | 6 個（+promote/projects） |
| 跨專案 | 有污染風險 | 預設隔離 |

## v2 的新功能（相較 v1）

| 功能 | v1 | v2 |
|------|----|----|
| 觀察 | Stop hook（工作階段結束） | PreToolUse/PostToolUse（100% 可靠） |
| 分析 | 主要上下文 | 背景 agent（Haiku） |
| 粒度 | 完整技能 | 原子「本能」 |
| 信心 | 無 | 0.3-0.9 加權 |
| 演化 | 直接到技能 | 本能 → 聚類 → 技能/指令/agent |
| 分享 | 無 | 匯出/匯入本能 |

## 本能模型

本能是一個小型學習行為：

```yaml
---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.7
domain: "code-style"
source: "session-observation"
scope: project
project_id: "a1b2c3d4e5f6"
project_name: "my-react-app"
---

# 偏好函式風格

## 動作
適當時使用函式模式而非類別。

## 證據
- 觀察到 5 次函式模式偏好
- 使用者在 2025-01-15 將基於類別的方法修正為函式
```

**屬性：**
- **原子性** — 一個觸發器，一個動作
- **信心加權** — 0.3 = 試探性，0.9 = 近乎確定
- **領域標記** — code-style、testing、git、debugging、workflow 等
- **證據支持** — 追蹤建立它的觀察
- **範圍感知** — `project`（預設）或 `global`

## 運作方式

```
工作階段活動（在 git repo 中）
      |
      | Hooks 捕獲提示 + 工具使用（100% 可靠）
      | + 偵測專案上下文（git remote / repo 路徑）
      v
+---------------------------------------------+
|  projects/<project-hash>/observations.jsonl  |
|   （提示、工具呼叫、結果、專案）             |
+---------------------------------------------+
      |
      | Observer agent 讀取（背景、Haiku）
      v
+---------------------------------------------+
|          模式偵測                            |
|   * 使用者修正 → 本能                        |
|   * 錯誤解決 → 本能                          |
|   * 重複工作流程 → 本能                      |
|   * 範圍決策：專案或全域？                   |
+---------------------------------------------+
      |
      | 建立/更新
      v
+---------------------------------------------+
|  projects/<project-hash>/instincts/personal/ |
|   * prefer-functional.yaml (0.7) [project]   |
|   * use-react-hooks.yaml (0.9) [project]     |
+---------------------------------------------+
|  instincts/personal/  (全域)                 |
|   * always-validate-input.yaml (0.85) [global]|
|   * grep-before-edit.yaml (0.6) [global]     |
+---------------------------------------------+
      |
      | /evolve 聚類 + /promote
      v
+---------------------------------------------+
|  projects/<hash>/evolved/（專案範圍）        |
|  evolved/（全域）                            |
|   * commands/new-feature.md                  |
|   * skills/testing-workflow.md               |
|   * agents/refactor-specialist.md            |
+---------------------------------------------+
```

## 專案偵測

系統自動偵測你的當前專案：

1. **`CLAUDE_PROJECT_DIR` 環境變數**（最高優先）
2. **`git remote get-url origin`** — 雜湊處理以建立可攜帶的專案 ID（同一個 repo 在不同機器上可得到相同 ID）
3. **`git rev-parse --show-toplevel`** — 使用 repo 路徑的備援方案（機器特定）
4. **全域備援** — 如果未偵測到專案，本能進入全域範圍

每個專案獲得一個 12 字元的雜湊 ID（例如 `a1b2c3d4e5f6`）。位於 `~/.claude/homunculus/projects.json` 的登錄檔案將 ID 對應到易讀名稱。

## 快速開始

### 1. 啟用觀察 Hooks

新增到你的 `~/.claude/settings.json`。

**如果以 plugin 形式安裝**（建議）：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }]
  }
}
```

**如果手動安裝**到 `~/.claude/skills`：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }]
  }
}
```

### 2. 初始化目錄結構

系統在首次使用時自動建立目錄，但你也可以手動建立：

```bash
# 全域目錄
mkdir -p ~/.claude/homunculus/{instincts/{personal,inherited},evolved/{agents,skills,commands},projects}

# 專案目錄在 hook 首次在 git repo 中執行時自動建立
```

### 3. 使用本能指令

```bash
/instinct-status     # 顯示學習本能（專案 + 全域）
/evolve              # 將相關本能聚類為技能/指令
/instinct-export     # 匯出本能到檔案
/instinct-import     # 從他人匯入本能
/promote             # 將專案本能提升為全域範圍
/projects            # 列出所有已知專案及其本能數量
```

## 指令

| 指令 | 描述 |
|------|------|
| `/instinct-status` | 顯示所有本能（專案範圍 + 全域）及其信心 |
| `/evolve` | 將相關本能聚類為技能/指令，建議提升候選 |
| `/instinct-export` | 匯出本能（可依範圍/領域篩選） |
| `/instinct-import <file>` | 以範圍控制匯入本能 |
| `/promote [id]` | 將專案本能提升為全域範圍 |
| `/projects` | 列出所有已知專案及其本能數量 |

## 設定

編輯 `config.json` 以控制背景觀察者：

```json
{
  "version": "2.1",
  "observer": {
    "enabled": false,
    "run_interval_minutes": 5,
    "min_observations_to_analyze": 20
  }
}
```

| 鍵值 | 預設 | 描述 |
|------|------|------|
| `observer.enabled` | `false` | 啟用背景觀察者 agent |
| `observer.run_interval_minutes` | `5` | 觀察者分析觀察的頻率 |
| `observer.min_observations_to_analyze` | `20` | 分析執行前的最少觀察數量 |

其他行為（觀察捕獲、本能門檻、專案範圍、提升標準）透過 `instinct-cli.py` 和 `observe.sh` 的程式碼預設值配置。

## 檔案結構

```
~/.claude/homunculus/
+-- identity.json           # 你的個人資料、技術水平
+-- projects.json           # 登錄：專案雜湊 -> 名稱/路徑/remote
+-- observations.jsonl      # 全域觀察（備援）
+-- instincts/
|   +-- personal/           # 全域自動學習本能
|   +-- inherited/          # 全域匯入本能
+-- evolved/
|   +-- agents/             # 全域產生的 agent
|   +-- skills/             # 全域產生的技能
|   +-- commands/           # 全域產生的指令
+-- projects/
    +-- a1b2c3d4e5f6/       # 專案雜湊（來自 git remote URL）
    |   +-- project.json    # 每個專案的 metadata 鏡像（id/name/root/remote）
    |   +-- observations.jsonl
    |   +-- observations.archive/
    |   +-- instincts/
    |   |   +-- personal/   # 專案特定自動學習
    |   |   +-- inherited/  # 專案特定匯入
    |   +-- evolved/
    |       +-- skills/
    |       +-- commands/
    |       +-- agents/
    +-- f6e5d4c3b2a1/       # 另一個專案
        +-- ...
```

## 範圍決策指南

| 模式類型 | 範圍 | 範例 |
|---------|------|------|
| 語言/框架慣例 | **project** | 「使用 React hooks」、「遵循 Django REST 模式」 |
| 檔案結構偏好 | **project** | 「測試放在 `__tests__`/」、「元件放在 src/components/」 |
| 程式碼風格 | **project** | 「使用函式風格」、「偏好 dataclass」 |
| 錯誤處理策略 | **project** | 「使用 Result type 處理錯誤」 |
| 安全實務 | **global** | 「驗證使用者輸入」、「淨化 SQL」 |
| 通用最佳實務 | **global** | 「先寫測試」、「始終處理錯誤」 |
| 工具工作流程偏好 | **global** | 「編輯前先 Grep」、「寫入前先讀取」 |
| Git 實務 | **global** | 「慣例式提交」、「小而專注的提交」 |

## 本能提升（專案 → 全域）

當相同的本能在多個專案中以高信心出現時，它是提升到全域範圍的候選。

**自動提升標準：**
- 相同的本能 ID 在 2+ 個專案中
- 平均信心 >= 0.8

**如何提升：**

```bash
# 提升特定本能
python3 instinct-cli.py promote prefer-explicit-errors

# 自動提升所有符合條件的本能
python3 instinct-cli.py promote

# 預覽而不進行變更
python3 instinct-cli.py promote --dry-run
```

`/evolve` 指令也會建議提升候選。

## 信心評分

信心隨時間演化：

| 分數 | 意義 | 行為 |
|------|------|------|
| 0.3 | 試探性 | 建議但不強制 |
| 0.5 | 中等 | 相關時應用 |
| 0.7 | 強烈 | 自動批准應用 |
| 0.9 | 近乎確定 | 核心行為 |

**信心增加**當：
- 重複觀察到模式
- 使用者不修正建議行為
- 來自其他來源的類似本能同意

**信心減少**當：
- 使用者明確修正行為
- 長期未觀察到模式
- 出現矛盾證據

## 為何 Hooks vs Skills 用於觀察？

> "v1 依賴技能進行觀察。技能是機率性的——它們根據 Claude 的判斷觸發約 50-80% 的時間。"

Hooks **100% 的時間**確定性地觸發。這意味著：
- 每個工具呼叫都被觀察
- 無模式被遺漏
- 學習是全面的

## 向後相容性

v2.1 完全相容 v2.0 和 v1：
- `~/.claude/homunculus/instincts/` 中現有的全域本能仍作為全域本能運作
- v1 的現有 `~/.claude/skills/learned/` 技能仍可運作
- Stop hook 仍執行（但現在也餵入 v2）
- 漸進遷移：兩者並行執行

## 隱私

- 觀察保持在你的機器**本機**
- 專案範圍本能按專案隔離
- 只有**本能**（模式）可被匯出——不包含原始觀察
- 不會分享實際程式碼或對話內容
- 你控制匯出和提升的內容

## 相關

- [ECC-Tools GitHub App](https://github.com/apps/ecc-tools) - 從 repo 歷史產生本能
- Homunculus - 啟發 v2 本能型架構的社區專案（原子觀察、信心評分、本能演化管線）
- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持續學習章節

---

*基於本能的學習：一次一個專案，教導 Claude 你的模式。*

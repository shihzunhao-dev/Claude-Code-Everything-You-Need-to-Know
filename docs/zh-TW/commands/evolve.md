---
name: evolve
description: 分析 instinct 並建議或產生演化結構
command: true
---

# Evolve 指令

## 實作

使用 plugin 根路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" evolve [--generate]
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝時）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py evolve [--generate]
```

分析 instinct 並將相關的 instinct 叢集為更高層次的結構：
- **Commands**：當 instinct 描述使用者主動呼叫的操作時
- **Skills**：當 instinct 描述自動觸發的行為時
- **Agents**：當 instinct 描述複雜的多步驟流程時

## 用法

```
/evolve                    # 分析所有 instinct 並建議演化方向
/evolve --generate         # 同時在 evolved/{skills,commands,agents} 下產生檔案
```

## 演化規則

### → Command（使用者主動呼叫）
當 instinct 描述使用者會明確請求的操作時：
- 多個關於「當使用者要求...」的 instinct
- 帶有「建立新 X 時」觸發器的 instinct
- 遵循可重複序列的 instinct

範例：
- `new-table-step1`：「新增資料庫資料表時，建立 migration」
- `new-table-step2`：「新增資料庫資料表時，更新 schema」
- `new-table-step3`：「新增資料庫資料表時，重新產生型別」

→ 建立：**new-table** command

### → Skill（自動觸發）
當 instinct 描述應自動發生的行為時：
- 模式比對觸發器
- 錯誤處理回應
- 程式碼風格強制執行

範例：
- `prefer-functional`：「撰寫函式時，偏好函式式風格」
- `use-immutable`：「修改狀態時，使用不可變模式」
- `avoid-classes`：「設計模組時，避免基於類別的設計」

→ 建立：`functional-patterns` skill

### → Agent（需要深度/隔離）
當 instinct 描述受益於隔離的複雜多步驟流程時：
- 除錯工作流程
- 重構序列
- 研究任務

範例：
- `debug-step1`：「除錯時，先檢查 log」
- `debug-step2`：「除錯時，隔離失敗的元件」
- `debug-step3`：「除錯時，建立最小可重現案例」
- `debug-step4`：「除錯時，以測試驗證修復」

→ 建立：**debugger** agent

## 執行步驟

1. 偵測當前專案 context
2. 讀取專案與全域 instinct（ID 衝突時專案優先）
3. 依觸發器/領域模式將 instinct 分組
4. 識別：
   - Skill 候選（2 個以上 instinct 的觸發器叢集）
   - Command 候選（高信心度的工作流程 instinct）
   - Agent 候選（較大的高信心度叢集）
5. 顯示晉升候選（專案 -> 全域），若適用
6. 若傳入 `--generate`，將檔案寫入：
   - 專案範圍：`~/.claude/homunculus/projects/<project-id>/evolved/`
   - 全域備用：`~/.claude/homunculus/evolved/`

## 輸出格式

```
============================================================
  EVOLVE ANALYSIS - 12 instincts
  Project: my-app (a1b2c3d4e5f6)
  Project-scoped: 8 | Global: 4
============================================================

High confidence instincts (>=80%): 5

## SKILL CANDIDATES
1. Cluster: "adding tests"
   Instincts: 3
   Avg confidence: 82%
   Domains: testing
   Scopes: project

## COMMAND CANDIDATES (2)
  /adding-tests
    From: test-first-workflow [project]
    Confidence: 84%

## AGENT CANDIDATES (1)
  adding-tests-agent
    Covers 3 instincts
    Avg confidence: 82%
```

## 旗標

- `--generate`：除分析輸出外，同時產生演化後的檔案

## 產生的檔案格式

### Command
```markdown
---
name: new-table
description: Create a new database table with migration, schema update, and type generation
command: /new-table
evolved_from:
  - new-table-migration
  - update-schema
  - regenerate-types
---

# New Table Command

[Generated content based on clustered instincts]

## Steps
1. ...
2. ...
```

### Skill
```markdown
---
name: functional-patterns
description: Enforce functional programming patterns
evolved_from:
  - prefer-functional
  - use-immutable
  - avoid-classes
---

# Functional Patterns Skill

[Generated content based on clustered instincts]
```

### Agent
```markdown
---
name: debugger
description: Systematic debugging agent
model: sonnet
evolved_from:
  - debug-check-logs
  - debug-isolate
  - debug-reproduce
---

# Debugger Agent

[Generated content based on clustered instincts]
```

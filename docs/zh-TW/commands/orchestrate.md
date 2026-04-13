# Orchestrate 指令

複雜任務的循序 Agent 工作流程。

## 使用方式

`/orchestrate [workflow-type] [task-description]`

## 工作流程類型

### feature
完整的功能實作工作流程：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
Bug 調查和修復工作流程：
```
planner -> tdd-guide -> code-reviewer
```

### refactor
安全重構工作流程：
```
architect -> code-reviewer -> tdd-guide
```

### security
以安全性為焦點的審查：
```
security-reviewer -> code-reviewer -> architect
```

## 執行模式

對工作流程中的每個 Agent：

1. **呼叫 Agent**，帶入前一個 Agent 的上下文
2. **收集輸出**作為結構化交接文件
3. **傳遞給下一個 Agent**
4. **彙整結果**為最終報告

## 交接文件格式

Agent 之間，建立交接文件：

```markdown
## 交接：[前一個 Agent] -> [下一個 Agent]

### 上下文
[完成事項的摘要]

### 發現
[關鍵發現或決策]

### 修改的檔案
[觸及的檔案列表]

### 開放問題
[下一個 Agent 的未解決項目]

### 建議
[建議的後續步驟]
```

## 最終報告格式

```
協調報告
====================
工作流程：feature
任務：新增使用者驗證
Agents：planner -> tdd-guide -> code-reviewer -> security-reviewer

摘要
-------
[一段摘要]

AGENT 輸出
-------------
Planner：[摘要]
TDD Guide：[摘要]
Code Reviewer：[摘要]
Security Reviewer：[摘要]

變更的檔案
-------------
[列出所有修改的檔案]

測試結果
------------
[測試通過/失敗摘要]

安全性狀態
---------------
[安全性發現]

建議
--------------
[發布 / 需要改進 / 阻擋]
```

## 平行執行

對於獨立的檢查，平行執行 Agents：

```markdown
### 平行階段
同時執行：
- code-reviewer（品質）
- security-reviewer（安全性）
- architect（設計）

### 合併結果
將輸出合併為單一報告
```

對於使用獨立 git worktree 的外部 tmux pane 工作者，使用 `node scripts/orchestrate-worktrees.js plan.json --execute`。內建的協調模式在同一程序內執行；此輔助工具用於長時間執行或跨 harness 的工作階段。

當工作者需要存取主 checkout 中的未提交或未追蹤本地檔案時，在計畫檔案中新增 `seedPaths`。ECC 在 `git worktree add` 後，只將這些選定的路徑覆蓋到每個工作者的 worktree 中，讓分支保持隔離，同時仍能存取進行中的本地 script、計畫或文件。

```json
{
  "sessionName": "workflow-e2e",
  "seedPaths": [
    "scripts/orchestrate-worktrees.js",
    "scripts/lib/tmux-worktree-orchestrator.js",
    ".claude/plan/workflow-e2e-test.json"
  ],
  "workers": [
    { "name": "docs", "task": "Update orchestration docs." }
  ]
}
```

要匯出即時 tmux/worktree 工作階段的控制平面快照，執行：

```bash
node scripts/orchestration-status.js .claude/plan/workflow-visual-proof.json
```

快照包含工作階段活動、tmux pane 中繼資料、工作者狀態、目標、seeded overlays 和最近的交接摘要（JSON 格式）。

## 操作者指揮中心交接

當工作流程跨越多個工作階段、worktree 或 tmux pane 時，在最終交接中附加控制平面區塊：

```markdown
CONTROL PLANE
-------------
Sessions:
- 使用中工作階段 ID 或別名
- 每個使用中工作者的分支 + worktree 路徑
- 適用時的 tmux pane 或分離工作階段名稱

Diffs:
- git status 摘要
- 觸及檔案的 git diff --stat
- 合併/衝突風險說明

Approvals:
- 待處理的使用者批准
- 等待確認的阻擋步驟

Telemetry:
- 最後活動時間戳或閒置訊號
- 預估 token 或成本偏移
- hooks 或審查者觸發的 policy 事件
```

這讓規劃者、實作者、審查者和迴圈工作者從操作者介面清晰可見。

## 參數

$ARGUMENTS:
- `feature <description>` - 完整功能工作流程
- `bugfix <description>` - Bug 修復工作流程
- `refactor <description>` - 重構工作流程
- `security <description>` - 安全性審查工作流程
- `custom <agents> <description>` - 自訂 Agent 序列

## 自訂工作流程範例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "重新設計快取層"
```

## 提示

1. **複雜功能從 planner 開始**
2. **合併前總是包含 code-reviewer**
3. **對驗證/支付/PII 使用 security-reviewer**
4. **保持交接簡潔** - 專注於下一個 Agent 需要的內容
5. **如有需要，在 Agents 之間執行 verification**

---
name: agent-eval
description: 對編程 agent（Claude Code、Aider、Codex 等）在自訂任務上進行對比測試，評估通過率、成本、時間和一致性指標
origin: ECC
tools: Read, Write, Edit, Bash, Grep, Glob
---

# Agent Eval Skill

一個輕量級 CLI 工具，用於在可重現的任務上對編程 agent 進行對比測試。所有「哪個編程 agent 最好？」的比較都基於感覺——這個工具將其系統化。

## 何時啟用

- 在你自己的程式碼庫上比較編程 agent（Claude Code、Aider、Codex 等）
- 在採用新工具或模型前衡量 agent 效能
- 當 agent 更新其模型或工具時執行回歸測試
- 為團隊產生有資料支撐的 agent 選擇決策

## 安裝

> **注意：** 在審查原始碼後，從其存放庫安裝 agent-eval。

## 核心概念

### YAML 任務定義

以宣告方式定義任務。每個任務指定要做什麼、要修改哪些檔案，以及如何判斷成功：

```yaml
name: add-retry-logic
description: Add exponential backoff retry to the HTTP client
repo: ./my-project
files:
  - src/http_client.py
prompt: |
  Add retry logic with exponential backoff to all HTTP requests.
  Max 3 retries. Initial delay 1s, max delay 30s.
judge:
  - type: pytest
    command: pytest tests/test_http_client.py -v
  - type: grep
    pattern: "exponential_backoff|retry"
    files: src/http_client.py
commit: "abc1234"  # pin to specific commit for reproducibility
```

### Git Worktree 隔離

每次 agent 執行都有自己的 git worktree——無需 Docker。這提供了可重現性隔離，使 agent 無法相互干擾或破壞基礎存放庫。

### 收集的指標

| 指標 | 測量內容 |
|--------|-----------------|
| 通過率 | agent 是否產生了通過判斷器的程式碼？ |
| 成本 | 每個任務的 API 費用（可用時）|
| 時間 | 完成的實際時鐘秒數 |
| 一致性 | 重複執行的通過率（例如，3/3 = 100%）|

## 工作流程

### 1. 定義任務

建立一個 `tasks/` 資料夾，每個任務對應一個 YAML 檔案：

```bash
mkdir tasks
# Write task definitions (see template above)
```

### 2. 執行 Agent

對你的任務執行 agent：

```bash
agent-eval run --task tasks/add-retry-logic.yaml --agent claude-code --agent aider --runs 3
```

每次執行：
1. 從指定的 commit 建立一個全新的 git worktree
2. 將 prompt 傳遞給 agent
3. 執行判斷條件
4. 記錄通過/失敗、成本和時間

### 3. 比較結果

產生比較報告：

```bash
agent-eval report --format table
```

```
Task: add-retry-logic (3 runs each)
┌──────────────┬───────────┬────────┬────────┬─────────────┐
│ Agent        │ Pass Rate │ Cost   │ Time   │ Consistency │
├──────────────┼───────────┼────────┼────────┼─────────────┤
│ claude-code  │ 3/3       │ $0.12  │ 45s    │ 100%        │
│ aider        │ 2/3       │ $0.08  │ 38s    │  67%        │
└──────────────┴───────────┴────────┴────────┴─────────────┘
```

## 判斷器類型

### 程式碼型（確定性）

```yaml
judge:
  - type: pytest
    command: pytest tests/ -v
  - type: command
    command: npm run build
```

### 模式型

```yaml
judge:
  - type: grep
    pattern: "class.*Retry"
    files: src/**/*.py
```

### 模型型（LLM-as-judge）

```yaml
judge:
  - type: llm
    prompt: |
      Does this implementation correctly handle exponential backoff?
      Check for: max retries, increasing delays, jitter.
```

## 最佳實踐

- **從 3-5 個任務開始**，代表你的實際工作量，而不是玩具範例
- **每個 agent 至少執行 3 次試驗**以捕捉變異——agent 是非確定性的
- **在任務 YAML 中固定 commit**，以便結果在數天/數週內可重現
- **每個任務至少包含一個確定性判斷器**（測試、建置）——LLM 判斷器會增加雜訊
- **追蹤成本和通過率**——95% 的 agent 但成本是 10 倍可能不是正確選擇
- **對任務定義進行版本控制**——它們是測試固定裝置，將其視為程式碼

## 連結

- 存放庫：[github.com/joaquinhuigomez/agent-eval](https://github.com/joaquinhuigomez/agent-eval)

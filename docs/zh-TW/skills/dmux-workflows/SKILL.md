---
name: dmux-workflows
description: 使用 dmux（tmux 面板管理器）進行多 agent 協調。當用戶需要在多個終端面板中並行執行多個 agent 工作流程時使用。
origin: ECC
---

# Dmux Workflows

## 何時使用

- 需要並行執行多個 agent 任務
- 協調多個獨立工作流程的進度
- 在不同終端面板中監控多個服務或進程
- 設定開發環境（伺服器、監控、測試）

## Dmux 概述

Dmux 是一個 tmux 工作階段管理工具，允許以程式化方式建立和管理多個終端面板，特別適合多 agent 工作流程。

## 基本設定

```bash
# 安裝 dmux（若尚未安裝）
pip install dmux

# 或使用 npm
npm install -g dmux
```

## 工作流程設定

### 設定檔結構

```yaml
# dmux.yml
session: my-project
windows:
  - name: development
    panes:
      - name: backend
        command: "cd backend && npm run dev"
      - name: frontend
        command: "cd frontend && npm run dev"
      - name: database
        command: "docker compose up postgres redis"
  
  - name: agents
    panes:
      - name: agent-1
        command: "claude --agent researcher"
      - name: agent-2
        command: "claude --agent coder"
      - name: agent-3
        command: "claude --agent reviewer"
  
  - name: monitoring
    panes:
      - name: logs
        command: "tail -f logs/app.log"
      - name: metrics
        command: "watch -n 5 docker stats"
```

### 啟動工作階段

```bash
# 建立並啟動所有面板
dmux start

# 啟動特定視窗
dmux start --window development

# 連接到已存在的工作階段
dmux attach
```

## 多 Agent 工作流程模式

### 平行研究模式

```yaml
# research-workflow.yml
session: research
windows:
  - name: research-agents
    layout: tiled
    panes:
      - name: topic-1
        command: |
          claude -p "Research topic: machine learning deployment.
          Focus on: container orchestration, monitoring, scaling.
          Output findings to ./research/ml-deployment.md"
      
      - name: topic-2
        command: |
          claude -p "Research topic: database optimization.
          Focus on: indexing strategies, query optimization, caching.
          Output findings to ./research/db-optimization.md"
      
      - name: synthesizer
        command: |
          # 等待其他 agent 完成後合成結果
          while [ ! -f research/ml-deployment.md ] || [ ! -f research/db-optimization.md ]; do
            sleep 5
          done
          claude -p "Synthesize the research in ./research/ into a coherent report"
```

### 代碼生成與審查流水線

```yaml
session: code-pipeline
windows:
  - name: pipeline
    panes:
      - name: generator
        command: |
          claude -p "Generate REST API endpoints for user management.
          Save to ./src/routes/users.ts"
      
      - name: test-writer
        command: |
          # 監控 generator 完成
          inotifywait -e close_write ./src/routes/users.ts
          claude -p "Write tests for ./src/routes/users.ts.
          Save to ./tests/users.test.ts"
      
      - name: reviewer
        command: |
          # 監控測試寫入完成
          inotifywait -e close_write ./tests/users.test.ts
          claude -p "Review ./src/routes/users.ts and ./tests/users.test.ts.
          Check for security issues, test coverage, code quality."
```

### 開發環境設定

```yaml
session: dev-env
windows:
  - name: services
    panes:
      - name: api
        command: "cd api && npm run dev:watch"
      
      - name: worker
        command: "cd api && npm run worker:dev"
      
      - name: db
        command: "docker compose up -d && docker compose logs -f postgres"
  
  - name: testing
    panes:
      - name: unit-tests
        command: "cd api && npm run test:watch"
      
      - name: e2e-tests
        command: "cd e2e && npx playwright test --ui"
  
  - name: tools
    panes:
      - name: claude
        command: "claude"
      
      - name: git
        command: "lazygit"
```

## 面板間通訊

### 透過檔案系統

```bash
# Agent 1 寫入結果
echo "Research complete" > /tmp/agent1-status

# Agent 2 等待 Agent 1 完成
while [ ! -f /tmp/agent1-status ]; do sleep 1; done
```

### 透過 tmux 訊息

```bash
# 向特定面板發送命令
tmux send-keys -t session:window.pane "command" Enter

# 讀取面板輸出
tmux capture-pane -t session:window.pane -p
```

## 實用指令

```bash
# 列出所有工作階段
dmux list

# 停止工作階段
dmux stop

# 停止特定視窗
dmux stop --window agents

# 在所有面板執行命令
dmux exec --all "git pull"

# 截圖（記錄當前狀態）
dmux snapshot > session-state.txt
```

## 使用建議

- 每個面板保持單一職責
- 使用有意義的面板名稱便於追蹤
- 在面板間使用明確的同步點（檔案、訊號）
- 設定日誌記錄以便事後審查
- 對長時間執行的任務設定逾時機制

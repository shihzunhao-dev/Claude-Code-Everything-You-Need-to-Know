---
name: instinct-status
description: 顯示已學習的 instinct（專案 + 全域）及其信心度
command: true
---

# Instinct Status 指令

顯示當前專案的已學習 instinct 以及全域 instinct，並依領域分組。

## 實作方式

使用 plugin 根目錄路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" status
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝時），使用：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py status
```

## 使用方式

```
/instinct-status
```

## 執行步驟

1. 偵測當前專案環境（git remote/路徑 hash）
2. 從 `~/.claude/homunculus/projects/<project-id>/instincts/` 讀取專案 instinct
3. 從 `~/.claude/homunculus/instincts/` 讀取全域 instinct
4. 依優先順序規則合併（當 ID 衝突時，專案覆蓋全域）
5. 依領域分組顯示，附帶信心度條形圖與觀測統計

## 輸出格式

```
============================================================
  INSTINCT STATUS - 12 total
============================================================

  Project: my-app (a1b2c3d4e5f6)
  Project instincts: 8
  Global instincts:  4

## PROJECT-SCOPED (my-app)
  ### WORKFLOW (3)
    ███████░░░  70%  grep-before-edit [project]
              trigger: when modifying code

## GLOBAL (apply to all projects)
  ### SECURITY (2)
    █████████░  85%  validate-user-input [global]
              trigger: when handling user input
```

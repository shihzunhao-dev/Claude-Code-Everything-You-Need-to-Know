---
name: projects
description: 列出已知專案及其 instinct 統計資料
command: true
---

# Projects 指令

列出 continuous-learning-v2 的專案 registry 項目與各專案的 instinct/觀測計數。

## 實作方式

使用 plugin 根目錄路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" projects
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝時）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py projects
```

## 使用方式

```bash
/projects
```

## 執行步驟

1. 讀取 `~/.claude/homunculus/projects.json`
2. 對每個專案顯示：
   - 專案名稱、id、根目錄、remote
   - 個人與繼承的 instinct 計數
   - 觀測事件計數
   - 最後存取時間戳記
3. 同時顯示全域 instinct 總計

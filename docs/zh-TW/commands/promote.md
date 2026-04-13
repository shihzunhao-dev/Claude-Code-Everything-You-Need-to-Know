---
name: promote
description: 將專案範圍的 instinct 提升至全域範圍
command: true
---

# Promote 指令

在 continuous-learning-v2 中，將 instinct 從專案範圍提升至全域範圍。

## 實作方式

使用 plugin 根目錄路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" promote [instinct-id] [--force] [--dry-run]
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝時）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py promote [instinct-id] [--force] [--dry-run]
```

## 使用方式

```bash
/promote                      # 自動偵測提升候選項目
/promote --dry-run            # 預覽自動提升的候選項目
/promote --force              # 不經確認直接提升所有符合條件的候選項目
/promote grep-before-edit     # 從當前專案提升指定的單一 instinct
```

## 執行步驟

1. 偵測當前專案
2. 若提供了 `instinct-id`，只提升該 instinct（若存在於當前專案中）
3. 否則，找出跨專案的候選項目，條件為：
   - 出現在至少 2 個專案中
   - 達到信心度門檻
4. 將提升的 instinct 寫入 `~/.claude/homunculus/instincts/personal/`，並設定 `scope: global`

---
name: prune
description: 刪除超過 30 天且從未被晉升的待處理 instinct
command: true
---

# 清除待處理 Instinct

移除自動產生但從未被審查或晉升的過期待處理 instinct。

## 實作

使用 plugin 根路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" prune
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py prune
```

## 使用方式

```
/prune                    # 刪除超過 30 天的 instinct
/prune --max-age 60      # 自訂年齡閾值（天）
/prune --dry-run         # 預覽而不實際刪除
```

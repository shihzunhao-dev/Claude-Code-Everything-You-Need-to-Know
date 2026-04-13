---
description: 透過分析對話模式或明確的使用者指令，建立 hook 規則以防止不想要的行為
---

透過分析對話模式或明確的使用者指令，建立 hook 規則以防止不想要的 Claude Code 行為。

## 使用方式

`/hookify [描述要防止的行為]`

若未提供任何引數，則分析當前對話以找出值得防止的行為。

## 工作流程

### 步驟 1：蒐集行為資訊

- 有引數時：解析使用者對不想要行為的描述
- 無引數時：使用 `conversation-analyzer` agent 找出：
  - 明確的更正指令
  - 對重複錯誤的不滿反應
  - 被還原的變更
  - 反覆出現的相似問題

### 步驟 2：呈現發現結果

向使用者顯示：

- 行為描述
- 建議的事件類型
- 建議的 pattern 或 matcher
- 建議的動作

### 步驟 3：產生規則檔案

針對每條已核准的規則，建立檔案 `.claude/hookify.{name}.local.md`：

```yaml
---
name: rule-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "regex pattern"
---
規則觸發時顯示的訊息。
```

### 步驟 4：確認

回報已建立的規則，以及如何使用 `/hookify-list` 與 `/hookify-configure` 管理它們。

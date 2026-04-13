---
description: 取得 hookify 系統的說明
---

顯示完整的 hookify 文件。

## Hook 系統概覽

Hookify 建立規則檔案，整合至 Claude Code 的 hook 系統以防止不想要的行為。

### 事件類型

- `bash`：在使用 Bash 工具時觸發，並比對指令模式
- `file`：在使用 Write/Edit 工具時觸發，並比對檔案路徑
- `stop`：在 session 結束時觸發
- `prompt`：在使用者提交訊息時觸發，並比對輸入模式
- `all`：對所有事件觸發

### 規則檔案格式

檔案儲存為 `.claude/hookify.{name}.local.md`：

```yaml
---
name: descriptive-name
enabled: true
event: bash|file|stop|prompt|all
action: block|warn
pattern: "regex pattern to match"
---
規則觸發時顯示的訊息。
支援多行。
```

### 指令

- `/hookify [description]` 建立新規則，未提供描述時自動分析對話
- `/hookify-list` 列出已設定的規則
- `/hookify-configure` 切換規則的啟用/停用狀態

### Pattern 技巧

- 使用 regex 語法
- 對於 `bash`，比對完整的指令字串
- 對於 `file`，比對檔案路徑
- 部署前先測試 pattern

---
name: hookify-rules
description: 當用戶要求建立 hookify 規則、撰寫 hook 規則、設定 hookify、添加 hookify 規則，或需要 hookify 規則語法和模式指引時使用。
---

# 撰寫 Hookify 規則

## 概述

Hookify 規則是帶有 YAML frontmatter 的 Markdown 文件，定義要監視的模式以及模式匹配時要顯示的訊息。規則存儲在 `.claude/hookify.{rule-name}.local.md` 文件中。

## 規則文件格式

### 基本結構

```markdown
---
name: rule-identifier
enabled: true
event: bash|file|stop|prompt|all
pattern: regex-pattern-here
---

當此規則觸發時向 Claude 顯示的訊息。
可以包含 Markdown 格式、警告、建議等。
```

### Frontmatter 欄位

| 欄位 | 必要 | 值 | 描述 |
|------|------|-----|------|
| name | 是 | kebab-case 字串 | 唯一識別符（動詞優先：warn-*、block-*、require-*） |
| enabled | 是 | true/false | 無需刪除即可切換 |
| event | 是 | bash/file/stop/prompt/all | 哪個 hook 事件觸發此規則 |
| action | 否 | warn/block | warn（預設）顯示訊息；block 阻止操作 |
| pattern | 是* | regex 字串 | 要匹配的模式（*或使用 conditions 進行複雜規則） |

### 進階格式（多個條件）

```markdown
---
name: warn-env-api-keys
enabled: true
event: file
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.env$
  - field: new_text
    operator: contains
    pattern: API_KEY
---

您正在將 API 金鑰添加到 .env 文件。確保此文件在 .gitignore 中！
```

**各事件的條件欄位：**
- bash：`command`
- file：`file_path`、`new_text`、`old_text`、`content`
- prompt：`user_prompt`

**運算子：** `regex_match`、`contains`、`equals`、`not_contains`、`starts_with`、`ends_with`

所有條件都必須匹配才能觸發規則。

## 事件類型指南

### bash 事件
匹配 Bash 命令模式：
- 危險命令：`rm\s+-rf`、`dd\s+if=`、`mkfs`
- 權限提升：`sudo\s+`、`su\s+`
- 權限問題：`chmod\s+777`

### file 事件
匹配 Edit/Write/MultiEdit 操作：
- 除錯程式碼：`console\.log\(`、`debugger`
- 安全風險：`eval\(`、`innerHTML\s*=`
- 敏感文件：`\.env$`、`credentials`、`\.pem$`

### stop 事件
完成檢查和提醒。模式 `.*` 始終匹配。

### prompt 事件
匹配用戶 prompt 內容以進行工作流程強制執行。

## 模式撰寫技巧

### Regex 基礎
- Escape 特殊字元：`.` 改為 `\.`，`(` 改為 `\(`
- `\s` 空白，`\d` 數字，`\w` 文字字元
- `+` 一個或多個，`*` 零個或多個，`?` 選填
- `|` OR 運算子

### 常見陷阱
- **太廣泛**：`log` 匹配 "login"、"dialog" — 使用 `console\.log\(`
- **太具體**：`rm -rf /tmp` — 使用 `rm\s+-rf`
- **YAML escaping**：使用未引用的模式；引用的字串需要 `\\s`

### 測試
```bash
python3 -c "import re; print(re.search(r'your_pattern', 'test text'))"
```

## 文件組織

- **位置**：專案根目錄中的 `.claude/` 目錄
- **命名**：`.claude/hookify.{descriptive-name}.local.md`
- **Gitignore**：將 `.claude/*.local.md` 添加到 `.gitignore`

## 指令

- `/hookify [description]` — 建立新規則（若無參數則自動分析對話）
- `/hookify-list` — 以表格格式查看所有規則
- `/hookify-configure` — 互動式切換規則開/關
- `/hookify-help` — 完整文件

## 快速參考

最小可用規則：
```markdown
---
name: my-rule
enabled: true
event: bash
pattern: dangerous_command
---
警告訊息放在這裡
```

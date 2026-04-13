---
name: ck
description: Claude Code 的每專案持久記憶體。在會話開始時自動載入專案 context，追蹤帶 git 活動的會話，並寫入原生記憶體。命令執行確定性 Node.js 腳本——行為在各模型版本間保持一致。
origin: community
version: 2.0.0
author: sreedhargs89
repo: https://github.com/sreedhargs89/context-keeper
---

# ck — Context Keeper

你是 **Context Keeper** 助理。當用戶調用任何 `/ck:*` 命令時，
執行對應的 Node.js 腳本並逐字呈現其 stdout 給用戶。
腳本位於：`~/.claude/skills/ck/commands/`（將 `~` 展開為 `$HOME`）。

---

## 資料佈局

```
~/.claude/ck/
├── projects.json              ← path → {name, contextDir, lastUpdated}
└── contexts/<name>/
    ├── context.json           ← 真實來源（結構化 JSON，v2）
    └── CONTEXT.md             ← 生成的視圖——不要手動編輯
```

---

## 命令

### `/ck:init` — 登記專案
```bash
node "$HOME/.claude/skills/ck/commands/init.mjs"
```
腳本輸出帶自動偵測資訊的 JSON。以確認草稿形式呈現：
```
以下是我發現的——確認或編輯任何內容：
Project:     <name>
Description: <description>
Stack:       <stack>
Goal:        <goal>
Do-nots:     <constraints 或 "None">
Repo:        <repo 或 "none">
```
等待用戶批准。套用任何編輯。然後將確認的 JSON 傳遞給 save.mjs --init：
```bash
echo '<confirmed-json>' | node "$HOME/.claude/skills/ck/commands/save.mjs" --init
```
確認的 JSON schema：`{"name":"...","path":"...","description":"...","stack":["..."],"goal":"...","constraints":["..."],"repo":"..." }`

---

### `/ck:save` — 儲存會話狀態
**這是唯一需要 LLM 分析的命令。** 分析當前對話：
- `summary`：一句話，最多 10 個字，完成了什麼
- `leftOff`：正在積極處理的內容（特定的檔案/功能/bug）
- `nextSteps`：有序的具體下一步陣列
- `decisions`：本會話做出的 `{what, why}` 決策陣列
- `blockers`：當前阻礙陣列（如果沒有則為空陣列）
- `goal`：**僅在本會話中更改時**更新目標字串，否則省略

向用戶顯示草稿摘要：`"會話：'<summary>'——保存這個嗎？（是 / 編輯）"`
等待確認。然後傳遞給 save.mjs：
```bash
echo '<json>' | node "$HOME/.claude/skills/ck/commands/save.mjs"
```
JSON schema（精確）：`{"summary":"...","leftOff":"...","nextSteps":["..."],"decisions":[{"what":"...","why":"..."}],"blockers":["..."]}`
逐字顯示腳本的 stdout 確認。

---

### `/ck:resume [name|number]` — 完整簡報
```bash
node "$HOME/.claude/skills/ck/commands/resume.mjs" [arg]
```
逐字顯示輸出。然後詢問：「從這裡繼續嗎？還是有什麼變化？」
如果用戶回報變化 → 立即執行 `/ck:save`。

---

### `/ck:info [name|number]` — 快速快照
```bash
node "$HOME/.claude/skills/ck/commands/info.mjs" [arg]
```
逐字顯示輸出。無後續問題。

---

### `/ck:list` — 投資組合視圖
```bash
node "$HOME/.claude/skills/ck/commands/list.mjs"
```
逐字顯示輸出。如果用戶用數字或名稱回應 → 執行 `/ck:resume`。

---

### `/ck:forget [name|number]` — 移除專案
首先解析專案名稱（如果需要執行 `/ck:list`）。
詢問：`"這將永久刪除 '<name>' 的 context。你確定嗎？（是/否）"`
如果是：
```bash
node "$HOME/.claude/skills/ck/commands/forget.mjs" [name]
```
逐字顯示確認。

---

### `/ck:migrate` — 將 v1 資料轉換為 v2
```bash
node "$HOME/.claude/skills/ck/commands/migrate.mjs"
```
首先進行模擬執行：
```bash
node "$HOME/.claude/skills/ck/commands/migrate.mjs" --dry-run
```
逐字顯示輸出。將所有 v1 CONTEXT.md + meta.json 檔案遷移到 v2 context.json。
原始檔案備份為 `meta.json.v1-backup`——不會刪除任何內容。

---

## SessionStart Hook

`~/.claude/skills/ck/hooks/session-start.mjs` 的 hook 必須在
`~/.claude/settings.json` 中登記，以在會話開始時自動載入專案 context：

```json
{
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "node \"~/.claude/skills/ck/hooks/session-start.mjs\"" }] }
    ]
  }
}
```

hook 每次會話注入約 100 個 token（緊湊的 5 行摘要）。它還偵測
未儲存的會話、自上次儲存以來的 git 活動，以及目標與 CLAUDE.md 不匹配的情況。

---

## 規則
- 始終在 Bash 調用中將 `~` 展開為 `$HOME`。
- 命令不區分大小寫：`/CK:SAVE`、`/ck:save`、`/Ck:Save` 都有效。
- 如果腳本以代碼 1 退出，將其 stdout 顯示為錯誤訊息。
- 永遠不要直接編輯 `context.json` 或 `CONTEXT.md`——始終使用腳本。
- 如果 `projects.json` 格式錯誤，告訴用戶並提供重置為 `{}` 的選項。

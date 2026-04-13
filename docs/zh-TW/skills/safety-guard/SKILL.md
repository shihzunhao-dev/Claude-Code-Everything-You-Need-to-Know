---
name: safety-guard
description: 在生產系統上工作或以自主方式執行 agent 時，使用此 skill 防止破壞性操作。
origin: ECC
---

# Safety Guard — 防止破壞性操作

## 使用時機

- 在生產系統上工作時
- Agent 以自主方式執行時（全自動模式）
- 想要將編輯限制在特定目錄時
- 執行敏感操作時（migration、部署、資料變更）

## 運作方式

三種保護模式：

### 模式 1：謹慎模式（Careful Mode）

在執行前攔截破壞性指令並發出警告：

```
監控的模式：
- rm -rf（尤其是 /、~ 或專案根目錄）
- git push --force
- git reset --hard
- git checkout .（捨棄所有變更）
- DROP TABLE / DROP DATABASE
- docker system prune
- kubectl delete
- chmod 777
- sudo rm
- npm publish（意外發布）
- 任何帶有 --no-verify 的指令
```

偵測到時：顯示指令的作用，要求確認，並建議更安全的替代方案。

### 模式 2：凍結模式（Freeze Mode）

將檔案編輯鎖定在特定目錄樹：

```
/safety-guard freeze src/components/
```

任何在 `src/components/` 以外的 Write/Edit 都會被阻止並附上說明。適合在希望 agent 專注在某個區域而不觸碰無關程式碼時使用。

### 模式 3：守護模式（Guard Mode，謹慎模式 + 凍結模式合併）

兩種保護同時啟用。為自主 agent 提供最高安全性。

```
/safety-guard guard --dir src/api/ --allow-read-all
```

Agent 可以讀取任何內容，但只能寫入 `src/api/`。破壞性指令在任何地方都被阻止。

### 解除

```
/safety-guard off
```

## 實作

使用 PreToolUse hook 攔截 Bash、Write、Edit 和 MultiEdit 工具呼叫。在允許執行前，根據啟用的規則檢查指令/路徑。

## 整合

- 預設為 `codex -a never` 工作階段啟用
- 與 ECC 2.0 的可觀測性風險評分配對使用
- 將所有被阻止的操作記錄至 `~/.claude/safety-guard.log`

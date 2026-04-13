---
name: nanoclaw-repl
description: 操作和擴展 NanoClaw v2，ECC 基於 claude -p 建立的零依賴 session 感知 REPL。
origin: ECC
---

# NanoClaw REPL

當執行或擴展 `scripts/claw.js` 時使用此 skill。

## 功能

- 以 Markdown 為後端的持久 session
- 使用 `/model` 切換模型
- 使用 `/load` 動態載入 skill
- 使用 `/branch` 進行 session 分支
- 使用 `/search` 進行跨 session 搜尋
- 使用 `/compact` 進行歷史壓縮
- 使用 `/export` 匯出為 md/json/txt
- 使用 `/metrics` 查看 session 指標

## 操作指引

1. 保持 session 聚焦於任務。
2. 在高風險變更前進行分支。
3. 在主要里程碑後進行壓縮。
4. 在分享或封存前進行匯出。

## 擴展規則

- 保持零外部執行時依賴
- 保持 Markdown 作為資料庫的相容性
- 保持命令處理器確定性且本地化

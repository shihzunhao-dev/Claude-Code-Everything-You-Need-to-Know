---
description: nanoclaw-repl skill 的舊版 slash 進入點 shim。建議直接使用該 skill。
---

# Claw 指令（舊版 Shim）

僅在您仍因習慣而使用 `/claw` 時使用此指令。維護中的實作位於 `skills/nanoclaw-repl/SKILL.md`。

## 正式入口

- 建議直接使用 `nanoclaw-repl` skill。
- 保留此檔案僅作為在指令優先用法逐步淘汰期間的相容性進入點。

## 引數

`$ARGUMENTS`

## 委派

套用 `nanoclaw-repl` skill，並將回應聚焦於操作或擴展 `scripts/claw.js`。
- 若使用者想要執行它，使用 `node scripts/claw.js` 或 `npm run claw`。
- 若使用者想要擴展它，請保留零依賴與 markdown 支援的 session 模型。
- 若請求實際上是關於長時間執行的協調而非 NanoClaw 本身，請重新導向至 `dmux-workflows` 或 `autonomous-agent-harness`。

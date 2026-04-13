---
description: agent-sort skill 的舊版 slash 進入點 shim。建議直接使用該 skill。
---

# Agent Sort（舊版 Shim）

僅在您仍透過 `/agent-sort` 呼叫時使用此指令。維護中的工作流程位於 `skills/agent-sort/SKILL.md`。

## 正式入口

- 建議直接使用 `agent-sort` skill。
- 保留此檔案僅作為相容性進入點。

## 引數

`$ARGUMENTS`

## 委派

套用 `agent-sort` skill。
- 以具體的 repo 證據對 ECC 介面進行分類。
- 將結果限縮為 DAILY 與 LIBRARY 兩類。
- 若之後需要變更安裝設定，請移交給 `configure-ecc`，而非在此重新實作安裝邏輯。

---
description: claude-devfleet skill 的舊版 slash 進入點 shim。建議直接使用該 skill。
---

# DevFleet（舊版 Shim）

僅在您仍呼叫 `/devfleet` 時使用此指令。維護中的工作流程位於 `skills/claude-devfleet/SKILL.md`。

## 正式入口

- 建議直接使用 `claude-devfleet` skill。
- 保留此檔案僅作為在指令優先用法逐步淘汰期間的相容性進入點。

## 引數

`$ARGUMENTS`

## 委派

套用 `claude-devfleet` skill。
- 根據使用者的描述進行規劃，顯示 DAG，並在派遣前取得核准——除非使用者已表示可以繼續。
- 對於長時間執行的任務，優先使用輪詢狀態而非阻塞等待。
- 從結構化任務報告中回報任務 ID、已變更的檔案、失敗項目與後續步驟。

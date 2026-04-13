---
description: documentation-lookup skill 的舊版 slash 進入點 shim。建議直接使用該 skill。
---

# Docs 指令（舊版 Shim）

僅在您仍使用 `/docs` 時使用此指令。維護中的工作流程位於 `skills/documentation-lookup/SKILL.md`。

## 正式入口

- 建議直接使用 `documentation-lookup` skill。
- 保留此檔案僅作為相容性進入點。

## 引數

`$ARGUMENTS`

## 委派

套用 `documentation-lookup` skill。
- 若缺少函式庫或問題，請詢問缺少的部分。
- 透過 Context7 使用即時文件，而非依賴訓練資料。
- 僅回傳當前的答案與所需的最少程式碼/範例內容。

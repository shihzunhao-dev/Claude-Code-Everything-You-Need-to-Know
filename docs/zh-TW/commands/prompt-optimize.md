---
description: prompt-optimizer skill 的舊版 slash 入口 shim。建議直接使用 skill。
---

# Prompt Optimize（舊版 Shim）

僅在您仍使用 `/prompt-optimize` 呼叫時使用此檔案。維護中的工作流程位於 `skills/prompt-optimizer/SKILL.md`。

## 正規入口

- 建議直接使用 `prompt-optimizer` skill。
- 僅將此檔案保留為相容性入口點。

## 參數

`$ARGUMENTS`

## 委派

套用 `prompt-optimizer` skill。
- 僅提供建議：最佳化 prompt，不執行任務。
- 回傳建議的 ECC 元件及可直接執行的 prompt。
- 若使用者實際上想直接執行，請告知並請其改用一般的任務請求，而非繼續停留在 shim 中。

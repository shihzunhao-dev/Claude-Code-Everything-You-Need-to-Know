---
description: context-budget skill 的舊版 slash 進入點 shim。建議直接使用該 skill。
---

# Context Budget 最佳化器（舊版 Shim）

僅在您仍透過 `/context-budget` 呼叫時使用此指令。維護中的工作流程位於 `skills/context-budget/SKILL.md`。

## 正式入口

- 建議直接使用 `context-budget` skill。
- 保留此檔案僅作為相容性進入點。

## 引數

$ARGUMENTS

## 委派

套用 `context-budget` skill。
- 若使用者有提供 `--verbose`，請一併傳入。
- 除非使用者另有指定，否則假設 context 視窗為 200K。
- 直接回傳 skill 的庫存清單、問題偵測與優先節省報告，不在此處重新實作掃描邏輯。

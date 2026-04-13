---
description: 使用專業 agent 進行全面的 PR 審查
---

使用多視角方式對 pull request 進行全面審查。

## 使用方式

`/review-pr [PR-number-or-URL] [--focus=comments|tests|errors|types|code|simplify]`

若未指定 PR，審查當前分支的 PR。若未指定 focus，執行完整審查堆疊。

## 步驟

1. 識別 PR：
   - 使用 `gh pr view` 取得 PR 詳情、變更的檔案和 diff
2. 找出專案指引：
   - 尋找 `CLAUDE.md`、lint config、TypeScript config、repo 慣例
3. 執行專業審查 agent：
   - `code-reviewer`
   - `comment-analyzer`
   - `pr-test-analyzer`
   - `silent-failure-hunter`
   - `type-design-analyzer`
   - `code-simplifier`
4. 彙整結果：
   - 去除重疊的發現
   - 依嚴重性排序
5. 依嚴重性分組回報發現

## 信心規則

僅回報信心 >= 80 的問題：

- Critical：bug、安全性、資料遺失
- Important：缺少測試、品質問題、風格違規
- Advisory：僅在明確要求時才給建議

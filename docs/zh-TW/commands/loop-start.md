# Loop Start 指令

以安全預設值啟動受管理的自主循環模式。

## 使用方式

`/loop-start [pattern] [--mode safe|fast]`

- `pattern`：`sequential`、`continuous-pr`、`rfc-dag`、`infinite`
- `--mode`：
  - `safe`（預設）：嚴格的品質把關與 checkpoint
  - `fast`：減少把關以提升速度

## 流程

1. 確認 repository 狀態與分支策略。
2. 選擇循環模式與模型層級策略。
3. 為所選模式啟用必要的 hook/profile。
4. 建立循環計畫，並在 `.claude/plans/` 下寫入 runbook。
5. 印出啟動與監控循環所需的指令。

## 必要安全性檢查

- 在第一次循環迭代前確認測試通過。
- 確認 `ECC_HOOK_PROFILE` 未被全域停用。
- 確認循環有明確的停止條件。

## 引數

$ARGUMENTS:
- `<pattern>` 可選（`sequential|continuous-pr|rfc-dag|infinite`）
- `--mode safe|fast` 可選

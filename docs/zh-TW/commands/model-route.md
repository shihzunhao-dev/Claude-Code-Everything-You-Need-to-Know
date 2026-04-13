# Model Route 指令

根據任務複雜度與預算，推薦最適合當前任務的模型層級。

## 使用方式

`/model-route [task-description] [--budget low|med|high]`

## 路由啟發式規則

- `haiku`：確定性高、低風險的機械式變更
- `sonnet`：實作與重構的預設選擇
- `opus`：架構設計、深度審查、需求模糊的情況

## 必要輸出

- 推薦的模型
- 信心等級
- 此模型適合的原因
- 第一次嘗試失敗時的備用模型

## 引數

$ARGUMENTS:
- `[task-description]` 可選的自由文字
- `--budget low|med|high` 可選

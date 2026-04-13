從 $ARGUMENTS 解析以下內容：
1. `brief` — 使用者對要建置內容的單行描述
2. `--max-iterations N` — （可選，預設 15）generator-evaluator 的最大循環次數
3. `--pass-threshold N` — （可選，預設 7.0）通過的加權分數
4. `--skip-planner` — （可選）跳過 planner，假設 spec.md 已存在
5. `--eval-mode MODE` — （可選，預設 "playwright"）可選項：playwright、screenshot、code-only

## GAN 風格 Harness 建置

此指令協調一個受 Anthropic 2026 年 3 月 harness 設計論文啟發的三 agent 建置循環。

### 第 0 階段：設定
1. 在專案根目錄建立 `gan-harness/` 資料夾
2. 建立子資料夾：`gan-harness/feedback/`、`gan-harness/screenshots/`
3. 若尚未初始化，執行 git init
4. 記錄開始時間與設定

### 第 1 階段：規劃（Planner Agent）
除非設定了 `--skip-planner`：
1. 透過 Task tool 使用使用者的 brief 啟動 `gan-planner` agent
2. 等待其產生 `gan-harness/spec.md` 與 `gan-harness/eval-rubric.md`
3. 向使用者顯示規格摘要
4. 繼續進入第 2 階段

### 第 2 階段：Generator-Evaluator 循環
```
iteration = 1
while iteration <= max_iterations:

    # GENERATE
    透過 Task tool 啟動 gan-generator agent：
    - 讀取 spec.md
    - 若 iteration > 1：讀取 feedback/feedback-{iteration-1}.md
    - 建置/改善應用程式
    - 確保開發伺服器正在執行
    - Commit 變更

    # 等待 generator 完成

    # EVALUATE
    透過 Task tool 啟動 gan-evaluator agent：
    - 讀取 eval-rubric.md 與 spec.md
    - 測試即時應用程式（模式：playwright/screenshot/code-only）
    - 依照 rubric 評分
    - 將 feedback 寫入 feedback/feedback-{iteration}.md

    # 等待 evaluator 完成

    # 檢查分數
    讀取 feedback/feedback-{iteration}.md
    提取加權總分

    if score >= pass_threshold:
        記錄「在第 {iteration} 次迭代以分數 {score} 通過」
        Break

    if iteration >= 3 and 最後 2 次迭代分數未改善:
        記錄「偵測到 PLATEAU — 提前停止」
        Break

    iteration += 1
```

### 第 3 階段：摘要
1. 讀取所有 feedback 檔案
2. 顯示最終分數與迭代歷程
3. 顯示分數進展：`iteration 1: 4.2 → iteration 2: 5.8 → ... → iteration N: 7.5`
4. 列出最終評估的任何剩餘問題
5. 報告總時間與預估成本

### 輸出

```markdown
## GAN Harness Build Report

**Brief:** [原始提示]
**Result:** PASS/FAIL
**Iterations:** N / max
**Final Score:** X.X / 10

### Score Progression
| Iter | Design | Originality | Craft | Functionality | Total |
|------|--------|-------------|-------|---------------|-------|
| 1 | ... | ... | ... | ... | X.X |
| 2 | ... | ... | ... | ... | X.X |
| N | ... | ... | ... | ... | X.X |

### Remaining Issues
- [最終評估的任何問題]

### Files Created
- gan-harness/spec.md
- gan-harness/eval-rubric.md
- gan-harness/feedback/feedback-001.md 至 feedback-NNN.md
- gan-harness/generator-state.md
- gan-harness/build-report.md
```

將完整報告寫入 `gan-harness/build-report.md`。

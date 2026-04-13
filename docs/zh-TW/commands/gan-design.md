從 $ARGUMENTS 解析以下內容：
1. `brief` — 使用者對要建立的設計的描述
2. `--max-iterations N` — （可選，預設 10）設計-評估的最大循環次數
3. `--pass-threshold N` — （可選，預設 7.5）通過的加權分數（設計模式的預設值較高）

## GAN 風格設計 Harness

一個聚焦於前端設計品質的雙 agent 循環（Generator + Evaluator）。無需 planner——brief 本身即為規格。

這正是 Anthropic 在其前端設計實驗中使用的模式，他們在其中看到了創意突破，例如使用 CSS perspective 和門道導覽的 3D 荷蘭藝術博物館。

### 設定
1. 建立 `gan-harness/` 資料夾
2. 直接將 brief 寫入 `gan-harness/spec.md`
3. 編寫以設計為重點的 `gan-harness/eval-rubric.md`，對設計品質與原創性賦予額外權重

### 設計專屬評估 Rubric
```markdown
### Design Quality (weight: 0.35)
### Originality (weight: 0.30)
### Craft (weight: 0.25)
### Functionality (weight: 0.10)
```

注意：原創性權重較高（0.30 vs 0.20），以推動創意突破。功能性權重較低，因為設計模式聚焦於視覺品質。

### 循環
與 `/project:gan-build` 第 2 階段相同，但：
- 跳過 planner
- 使用以設計為重點的 rubric
- Generator 提示強調視覺品質勝於功能完整性
- Evaluator 提示強調「這是否會贏得設計獎？」勝於「所有功能是否正常運作？」

### 與 gan-build 的主要差異
告知 Generator：「您的主要目標是視覺卓越。令人驚豔的半成品應用程式勝過功能完整但醜陋的應用程式。追求創意突破——非凡的版式、自訂動畫、獨特的色彩運用。」

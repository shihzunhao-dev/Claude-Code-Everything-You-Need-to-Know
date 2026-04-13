# GAN 風格 Harness 範例

展示如何在不同專案類型中使用 Generator-Evaluator harness 的範例。

## 快速開始

```bash
# 全端 web app（使用所有三個 agent）
./scripts/gan-harness.sh "Build a project management app with Kanban boards and team collaboration"

# 前端設計（跳過 planner，專注於設計迭代）
GAN_SKIP_PLANNER=true ./scripts/gan-harness.sh "Create a stunning landing page for a crypto portfolio tracker"

# 僅 API（不需要瀏覽器測試）
GAN_EVAL_MODE=code-only ./scripts/gan-harness.sh "Build a REST API for a recipe sharing platform with search and ratings"

# 精簡預算（較少迭代次數，較低門檻）
GAN_MAX_ITERATIONS=5 GAN_PASS_THRESHOLD=6.5 ./scripts/gan-harness.sh "Build a todo app with categories and due dates"
```

## 範例：使用指令

```bash
# 在 Claude Code 互動模式中：
/project:gan-build "Build a music streaming dashboard with playlists, visualizer, and social features"

# 帶選項：
/project:gan-build "Build a recipe sharing platform" --max-iterations 10 --pass-threshold 7.5 --eval-mode screenshot
```

## 範例：手動三 Agent 執行

若要最大程度控制，可分別執行每個 agent：

```bash
# 步驟 1：規劃（產生 spec.md）
claude -p --model opus "$(cat agents/gan-planner.md)

Your brief: 'Build a retro game maker with sprite editor and level designer'

Write the full spec to gan-harness/spec.md and eval rubric to gan-harness/eval-rubric.md."

# 步驟 2：產生（迭代 1）
claude -p --model opus "$(cat agents/gan-generator.md)

Iteration 1. Read gan-harness/spec.md. Build the initial application.
Start dev server on port 3000. Commit as iteration-001."

# 步驟 3：評估（迭代 1）
claude -p --model opus "$(cat agents/gan-evaluator.md)

Iteration 1. Read gan-harness/eval-rubric.md.
Test http://localhost:3000. Write feedback to gan-harness/feedback/feedback-001.md.
Be ruthlessly strict."

# 步驟 4：產生（迭代 2——讀取 feedback）
claude -p --model opus "$(cat agents/gan-generator.md)

Iteration 2. Read gan-harness/feedback/feedback-001.md FIRST.
Address every issue. Then read gan-harness/spec.md for remaining features.
Commit as iteration-002."

# 重複步驟 3-4 直到滿意
```

## 範例：自訂評估標準

對於非視覺化專案（API、CLI、函式庫），自訂評估 rubric：

```bash
mkdir -p gan-harness
cat > gan-harness/eval-rubric.md << 'EOF'
# API Evaluation Rubric

### Correctness (weight: 0.4)
- Do all endpoints return expected data?
- Are edge cases handled (empty inputs, large payloads)?
- Do error responses have proper status codes?

### Performance (weight: 0.2)
- Response times under 100ms for simple queries?
- Database queries optimized (no N+1)?
- Pagination implemented for list endpoints?

### Security (weight: 0.2)
- Input validation on all endpoints?
- SQL injection prevention?
- Rate limiting implemented?
- Authentication properly enforced?

### Documentation (weight: 0.2)
- OpenAPI spec generated?
- All endpoints documented?
- Example requests/responses provided?
EOF

GAN_SKIP_PLANNER=true GAN_EVAL_MODE=code-only ./scripts/gan-harness.sh "Build a REST API for task management"
```

## 專案類型與建議設定

| 專案類型 | Eval 模式 | 迭代次數 | 門檻 | 預估成本 |
|---------|-----------|---------|------|---------|
| 全端 web app | playwright | 10-15 | 7.0 | $100-200 |
| Landing page | screenshot | 5-8 | 7.5 | $30-60 |
| REST API | code-only | 5-8 | 7.0 | $30-60 |
| CLI 工具 | code-only | 3-5 | 6.5 | $15-30 |
| 資料 dashboard | playwright | 8-12 | 7.0 | $60-120 |
| 遊戲 | playwright | 10-15 | 7.0 | $100-200 |

## 理解輸出

每次執行後，請檢查：

1. **`gan-harness/build-report.md`** — 含分數進展的最終摘要
2. **`gan-harness/feedback/`** — 所有評估 feedback（有助於理解品質演進）
3. **`gan-harness/spec.md`** — 完整 spec（若想手動繼續時很有用）
4. **分數進展** — 應顯示穩定提升。停滯表示模型已達到上限。

## 提示

1. **從明確的簡報開始** — "Build X with Y and Z" 優於 "make something cool"
2. **不要少於 5 次迭代** — 前 2-3 次迭代通常低於門檻
3. **UI 專案使用 `playwright` 模式** — 僅截圖會遺漏互動 bug
4. **審查 feedback 檔案** — 即使最終分數通過，feedback 仍包含有價值的洞察
5. **迭代 spec** — 若結果令人失望，改進 `spec.md` 並以 `--skip-planner` 重新執行

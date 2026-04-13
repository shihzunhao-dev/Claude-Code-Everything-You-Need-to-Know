# Harness Audit 指令

執行確定性的 repository harness 稽核並回傳優先順序評分卡。

## 用法

`/harness-audit [scope] [--format text|json] [--root path]`

- `scope`（可選）：`repo`（預設）、`hooks`、`skills`、`commands`、`agents`
- `--format`：輸出樣式（預設 `text`，自動化使用 `json`）
- `--root`：稽核指定路徑而非當前工作目錄

## 確定性引擎

始終執行：

```bash
node scripts/harness-audit.js <scope> --format <text|json> [--root <path>]
```

此腳本是評分與檢查的唯一來源。請勿發明額外的維度或臨時分數。

Rubric 版本：`2026-03-30`。

腳本計算 7 個固定類別（每項 `0-10` 正規化）：

1. Tool Coverage（工具覆蓋）
2. Context Efficiency（Context 效率）
3. Quality Gates（品質閘道）
4. Memory Persistence（記憶體持久性）
5. Eval Coverage（評估覆蓋）
6. Security Guardrails（安全防護）
7. Cost Efficiency（成本效率）

分數由明確的檔案/規則檢查推導而來，對同一個 commit 可重現。
腳本預設稽核當前工作目錄，並自動偵測目標是 ECC repo 本身還是使用 ECC 的消費者專案。

## 輸出合約

回傳：

1. `overall_score`，滿分為 `max_score`（`repo` 為 70；範圍稽核較小）
2. 類別分數與具體發現
3. 帶有精確檔案路徑的失敗檢查
4. 確定性輸出中的前 3 項行動（`top_actions`）
5. 建議下一步套用的 ECC skills

## 清單

- 直接使用腳本輸出；請勿手動重新評分。
- 若要求 `--format json`，直接回傳腳本 JSON 不做修改。
- 若要求文字，摘要失敗的檢查與前幾項行動。
- 包含來自 `checks[]` 與 `top_actions[]` 的精確檔案路徑。

## 範例結果

```text
Harness Audit (repo): 66/70
- Tool Coverage: 10/10 (10/10 pts)
- Context Efficiency: 9/10 (9/10 pts)
- Quality Gates: 10/10 (10/10 pts)

Top 3 Actions:
1) [Security Guardrails] Add prompt/tool preflight security guards in hooks/hooks.json. (hooks/hooks.json)
2) [Tool Coverage] Sync commands/harness-audit.md and .opencode/commands/harness-audit.md. (.opencode/commands/harness-audit.md)
3) [Eval Coverage] Increase automated test coverage across scripts/hooks/lib. (tests/)
```

## 引數

$ARGUMENTS:
- `repo|hooks|skills|commands|agents`（可選範圍）
- `--format text|json`（可選輸出格式）

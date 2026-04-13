---
name: autonomous-loops
description: "Claude Code 自主 loop 的模式和架構——從簡單的順序 pipeline 到 RFC 驅動的多 agent DAG 系統。"
origin: ECC
---

# Autonomous Loops Skill

> 相容性說明（v1.8.0）：`autonomous-loops` 保留一個版本。
> 正式 skill 名稱現在是 `continuous-agent-loop`。新的 loop 指導
> 應在那裡撰寫，此 skill 保留可用以避免破壞現有工作流程。

用於自主運行 Claude Code loop 的模式、架構和參考實作。涵蓋從簡單的 `claude -p` pipeline 到完整 RFC 驅動多 agent DAG 協調的所有內容。

## 何時使用

- 設定無需人工干預即可運行的自主開發工作流程
- 為你的問題選擇正確的 loop 架構（簡單 vs 複雜）
- 建立 CI/CD 風格的持續開發 pipeline
- 帶合併協調的並行 agent 運行
- 跨 loop 迭代實作 context 持久化
- 為自主工作流程添加品質關卡和清理流程

## Loop 模式光譜

從最簡單到最複雜：

| 模式 | 複雜度 | 最適合 |
|---------|-----------|----------|
| [順序 Pipeline](#1-sequential-pipeline-claude--p) | 低 | 每日開發步驟、腳本化工作流程 |
| [NanoClaw REPL](#2-nanoclaw-repl) | 低 | 互動式持久會話 |
| [無限 Agentic Loop](#3-infinite-agentic-loop) | 中 | 並行內容生成、規格驅動工作 |
| [Continuous Claude PR Loop](#4-continuous-claude-pr-loop) | 中 | 帶 CI 關卡的多日迭代專案 |
| [De-Sloppify 模式](#5-the-de-sloppify-pattern) | 附加 | 任何 Implementer 步驟後的品質清理 |
| [Ralphinho / RFC 驅動 DAG](#6-ralphinho--rfc-driven-dag-orchestration) | 高 | 大型功能、帶合併隊列的多單元並行工作 |

---

## 1. 順序 Pipeline（`claude -p`）

**最簡單的 loop。** 將每日開發分解為一系列非互動式的 `claude -p` 調用。每次調用都是具有清晰 prompt 的聚焦步驟。

### 核心洞見

> 如果你連這樣的 loop 都想不通，意味著你甚至無法在互動模式下驅動 LLM 來修復你的程式碼。

`-p` flag 以 prompt 非互動式運行 Claude Code，完成後退出。鏈式調用以建立 pipeline：

```bash
#!/bin/bash
# daily-dev.sh — 功能分支的順序 pipeline

set -e

# 步驟 1：實作功能
claude -p "讀取 docs/auth-spec.md 中的規格。在 src/auth/ 中實作 OAuth2 登入。先寫測試（TDD）。不要建立任何新的文件檔案。"

# 步驟 2：De-sloppify（清理流程）
claude -p "審查前一個 commit 變更的所有檔案。移除任何不必要的類型測試、過度防禦性檢查或語言特性測試（如測試 TypeScript generics 是否有效）。保留真正的業務邏輯測試。清理後執行測試套件。"

# 步驟 3：驗證
claude -p "執行完整的建置、lint、類型檢查和測試套件。修復任何失敗。不要添加新功能。"

# 步驟 4：提交
claude -p "為所有已暫存的變更建立 conventional commit。使用 'feat: add OAuth2 login flow' 作為訊息。"
```

### 關鍵設計原則

1. **每個步驟都是隔離的** — 每個 `claude -p` 調用都有新的 context window，步驟間沒有 context 洩漏。
2. **順序很重要** — 步驟按順序執行。每個步驟建立在前一個步驟留下的檔案系統狀態之上。
3. **負面指令很危險** — 不要說「不要測試類型系統」。改為添加一個單獨的清理步驟（見 [De-Sloppify 模式](#5-the-de-sloppify-pattern)）。
4. **退出碼會傳播** — `set -e` 在失敗時停止 pipeline。

### 變體

**使用模型路由：**
```bash
# 用 Opus 研究（深度推理）
claude -p --model opus "分析程式碼庫架構並寫一個添加快取的計劃..."

# 用 Sonnet 實作（快速、有能力）
claude -p "按照 docs/caching-plan.md 中的計劃實作快取層..."

# 用 Opus 審查（徹底）
claude -p --model opus "審查所有變更以發現安全問題、競態條件和邊界情況..."
```

**使用環境 context：**
```bash
# 通過檔案傳遞 context，而不是 prompt 長度
echo "重點領域：auth 模組、API 速率限制" > .claude-context.md
claude -p "讀取 .claude-context.md 以了解優先事項。按順序處理它們。"
rm .claude-context.md
```

**使用 `--allowedTools` 限制：**
```bash
# 只讀分析流程
claude -p --allowedTools "Read,Grep,Glob" "審計此程式碼庫的安全漏洞..."

# 只寫實作流程
claude -p --allowedTools "Read,Write,Edit,Bash" "實作 security-audit.md 中的修復..."
```

---

## 2. NanoClaw REPL

**ECC 的內建持久 loop。** 一個會話感知的 REPL，以完整的對話歷史同步調用 `claude -p`。

```bash
# 啟動預設會話
node scripts/claw.js

# 帶 skill context 的命名會話
CLAW_SESSION=my-project CLAW_SKILLS=tdd-workflow,security-review node scripts/claw.js
```

### 運作方式

1. 從 `~/.claude/claw/{session}.md` 載入對話歷史
2. 每條用戶訊息以完整歷史作為 context 發送到 `claude -p`
3. 回應附加到會話檔案（Markdown 作為資料庫）
4. 會話跨重啟持久化

### NanoClaw vs 順序 Pipeline

| 使用案例 | NanoClaw | 順序 Pipeline |
|----------|----------|-------------------|
| 互動式探索 | 是 | 否 |
| 腳本化自動化 | 否 | 是 |
| 會話持久化 | 內建 | 手動 |
| Context 積累 | 每輪增長 | 每步驟全新 |
| CI/CD 整合 | 差 | 優秀 |

詳細資訊請參見 `/claw` 命令文件。

---

## 3. 無限 Agentic Loop

**兩個 prompt 系統**，為規格驅動的生成協調並行子 agent。由 disler 開發（致謝：@disler）。

### 架構：兩個 Prompt 系統

```
PROMPT 1（協調者）              PROMPT 2（子 Agent）
┌─────────────────────┐             ┌──────────────────────┐
│ 解析規格檔案         │             │ 接收完整 context      │
│ 掃描輸出目錄         │  部署       │ 讀取分配的編號        │
│ 規劃迭代             │────────────│ 嚴格遵循規格          │
│ 分配創意方向         │  N 個 agent │ 生成唯一輸出          │
│ 管理波次             │             │ 儲存到輸出目錄        │
└─────────────────────┘             └──────────────────────┘
```

### 模式

1. **規格分析** — 協調者讀取定義生成內容的規格檔案（Markdown）
2. **目錄偵察** — 掃描現有輸出以找到最高迭代編號
3. **並行部署** — 啟動 N 個子 agent，每個都有：
   - 完整規格
   - 獨特的創意方向
   - 特定迭代編號（無衝突）
   - 現有迭代的快照（確保唯一性）
4. **波次管理** — 對於無限模式，部署 3-5 個 agent 的波次直到 context 耗盡

### 通過 Claude Code Commands 實作

建立 `.claude/commands/infinite.md`：

```markdown
從 $ARGUMENTS 解析以下參數：
1. spec_file — 規格 markdown 的路徑
2. output_dir — 迭代儲存的位置
3. count — 整數 1-N 或 "infinite"

PHASE 1：讀取並深入理解規格。
PHASE 2：列出 output_dir，找到最高迭代編號。從 N+1 開始。
PHASE 3：規劃創意方向——每個 agent 獲得不同的主題/方法。
PHASE 4：並行部署子 agent（Task 工具）。每個接收：
  - 完整規格文字
  - 當前目錄快照
  - 分配的迭代編號
  - 獨特的創意方向
PHASE 5（無限模式）：以 3-5 個 agent 的波次循環直到 context 不足。
```

**調用：**
```bash
/project:infinite specs/component-spec.md src/ 5
/project:infinite specs/component-spec.md src/ infinite
```

### 批次策略

| 數量 | 策略 |
|-------|----------|
| 1-5 | 所有 agent 同時 |
| 6-20 | 每批 5 個 |
| infinite | 3-5 個波次，逐漸複雜化 |

### 關鍵洞見：通過分配確保唯一性

不要依賴 agent 自我差異化。協調者**分配**每個 agent 特定的創意方向和迭代編號。這防止並行 agent 之間出現重複概念。

---

## 4. Continuous Claude PR Loop

**生產級 shell 腳本**，在持續 loop 中運行 Claude Code，建立 PR，等待 CI，並自動合併。由 AnandChowdhary 建立（致謝：@AnandChowdhary）。

### 核心 Loop

```
┌─────────────────────────────────────────────────────┐
│  CONTINUOUS CLAUDE ITERATION                        │
│                                                     │
│  1. 建立分支（continuous-claude/iteration-N）        │
│  2. 用增強 prompt 執行 claude -p                    │
│  3. （可選）審查者流程——單獨的 claude -p            │
│  4. 提交變更（claude 生成訊息）                     │
│  5. 推送 + 建立 PR（gh pr create）                  │
│  6. 等待 CI 檢查（輪詢 gh pr checks）               │
│  7. CI 失敗？→ 自動修復流程（claude -p）            │
│  8. 合併 PR（squash/merge/rebase）                  │
│  9. 返回 main → 重複                                │
│                                                     │
│  限制方式：--max-runs N | --max-cost $X             │
│            --max-duration 2h | 完成信號             │
└─────────────────────────────────────────────────────┘
```

### 安裝

> **警告：** 在審查程式碼後從其 repository 安裝 continuous-claude。不要直接將外部腳本 pipe 到 bash。

### 使用方式

```bash
# 基本：10 次迭代
continuous-claude --prompt "為所有未測試的函式添加單元測試" --max-runs 10

# 成本限制
continuous-claude --prompt "修復所有 linter 錯誤" --max-cost 5.00

# 時間限制
continuous-claude --prompt "改善測試覆蓋率" --max-duration 8h

# 帶程式碼審查流程
continuous-claude \
  --prompt "添加認證功能" \
  --max-runs 10 \
  --review-prompt "執行 npm test && npm run lint，修復任何失敗"

# 通過 worktree 並行
continuous-claude --prompt "添加測試" --max-runs 5 --worktree tests-worker &
continuous-claude --prompt "重構程式碼" --max-runs 5 --worktree refactor-worker &
wait
```

### 跨迭代 Context：SHARED_TASK_NOTES.md

關鍵創新：`SHARED_TASK_NOTES.md` 檔案跨迭代持久化：

```markdown
## 進度
- [x] 添加了 auth 模組的測試（迭代 1）
- [x] 修復了 token refresh 的邊界情況（迭代 2）
- [ ] 仍需要：速率限制測試、錯誤邊界測試

## 下一步
- 下次聚焦在速率限制模組
- tests/helpers.ts 中的 mock 設定可以重用
```

Claude 在迭代開始時讀取此檔案，在迭代結束時更新它。這橋接了獨立 `claude -p` 調用之間的 context 差距。

### CI 失敗恢復

當 PR 檢查失敗時，Continuous Claude 自動：
1. 通過 `gh run list` 獲取失敗的執行 ID
2. 生成帶 CI 修復 context 的新 `claude -p`
3. Claude 通過 `gh run view` 檢查日誌、修復程式碼、提交、推送
4. 重新等待檢查（最多 `--ci-retry-max` 次嘗試）

### 完成信號

Claude 可以通過輸出一個魔術短語來發出「我完成了」的信號：

```bash
continuous-claude \
  --prompt "修復 issue tracker 中的所有 bug" \
  --completion-signal "CONTINUOUS_CLAUDE_PROJECT_COMPLETE" \
  --completion-threshold 3  # 連續 3 次信號後停止
```

三次連續迭代發出完成信號後停止 loop，防止在已完成的工作上浪費執行。

### 關鍵設定

| Flag | 用途 |
|------|---------|
| `--max-runs N` | N 次成功迭代後停止 |
| `--max-cost $X` | 花費 $X 後停止 |
| `--max-duration 2h` | 時間到後停止 |
| `--merge-strategy squash` | squash、merge 或 rebase |
| `--worktree <name>` | 通過 git worktree 並行執行 |
| `--disable-commits` | 模擬模式（無 git 操作） |
| `--review-prompt "..."` | 每次迭代添加審查者流程 |
| `--ci-retry-max N` | 自動修復 CI 失敗（預設：1） |

---

## 5. De-Sloppify 模式

**任何 loop 的附加模式。** 在每個 Implementer 步驟後添加一個專用的清理/重構步驟。

### 問題

當你要求 LLM 用 TDD 實作時，它對「寫測試」理解得太字面：
- 驗證 TypeScript 類型系統工作的測試（測試 `typeof x === 'string'`）
- 類型系統已保證的過度防禦性執行時檢查
- 測試框架行為而不是業務邏輯的測試
- 模糊實際程式碼的過多錯誤處理

### 為什麼不用負面指令？

將「不要測試類型系統」或「不要添加不必要的檢查」添加到 Implementer prompt 有下游效應：
- 模型對所有測試變得謹慎
- 它跳過合法的邊界情況測試
- 品質不可預測地降級

### 解決方案：單獨的流程

不要約束 Implementer，讓它徹底。然後添加一個聚焦的清理 agent：

```bash
# 步驟 1：實作（讓它徹底）
claude -p "用完整 TDD 實作功能。在測試方面要徹底。"

# 步驟 2：De-sloppify（單獨的 context，聚焦清理）
claude -p "審查工作樹中的所有變更。移除：
- 驗證語言/框架行為而不是業務邏輯的測試
- 類型系統已強制執行的冗餘類型檢查
- 對不可能狀態的過度防禦性錯誤處理
- Console.log 語句
- 被注釋掉的程式碼

保留所有業務邏輯測試。清理後執行測試套件以確保沒有任何破損。"
```

### 在 Loop Context 中

```bash
for feature in "${features[@]}"; do
  # 實作
  claude -p "用 TDD 實作 $feature。"

  # De-sloppify
  claude -p "清理流程：審查變更，移除測試/程式碼 slop，執行測試。"

  # 驗證
  claude -p "執行建置 + lint + 測試。修復任何失敗。"

  # 提交
  claude -p "提交訊息：feat: add $feature"
done
```

### 關鍵洞見

> 與其添加有下游品質效應的負面指令，不如添加一個單獨的 de-sloppify 流程。兩個聚焦的 agent 勝過一個受約束的 agent。

---

## 6. Ralphinho / RFC 驅動 DAG 協調

**最複雜的模式。** RFC 驅動的多 agent pipeline，將規格分解為依賴 DAG，通過分層品質 pipeline 運行每個單元，並通過 agent 驅動的合併隊列落地。由 enitrat 建立（致謝：@enitrat）。

### 架構概覽

```
RFC/PRD 文件
       │
       ▼
  分解（AI）
  將 RFC 分解為帶依賴 DAG 的工作單元
       │
       ▼
┌──────────────────────────────────────────────────────┐
│  RALPH LOOP（最多 3 次）                              │
│                                                      │
│  對每個 DAG 層（按依賴順序）：                        │
│                                                      │
│  ┌── 品質 Pipeline（每單元並行）────────────────────┐  │
│  │  每個單元在自己的 worktree 中：                  │  │
│  │  研究 → 計劃 → 實作 → 測試 → 審查               │  │
│  │  （深度因複雜度層級而異）                         │  │
│  └──────────────────────────────────────────────────┘  │
│                                                      │
│  ┌── 合併隊列 ─────────────────────────────────────┐  │
│  │  Rebase 到 main → 執行測試 → 落地或驅逐         │  │
│  │  被驅逐的單元以衝突 context 重新進入             │  │
│  └──────────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### RFC 分解

AI 讀取 RFC 並產生工作單元：

```typescript
interface WorkUnit {
  id: string;              // kebab-case 識別符
  name: string;            // 人類可讀名稱
  rfcSections: string[];   // 此單元涉及的 RFC 章節
  description: string;     // 詳細描述
  deps: string[];          // 依賴（其他單元 ID）
  acceptance: string[];    // 具體驗收標準
  tier: "trivial" | "small" | "medium" | "large";
}
```

**分解規則：**
- 優先選擇更少、更連貫的單元（最小化合併風險）
- 最小化跨單元檔案重疊（避免衝突）
- 測試與實作放在一起（永遠不要分開「實作 X」+「測試 X」）
- 只在真正存在程式碼依賴時才設置依賴

依賴 DAG 決定執行順序：
```
層 0：[unit-a, unit-b]     ← 無依賴，並行執行
層 1：[unit-c]             ← 依賴 unit-a
層 2：[unit-d, unit-e]     ← 依賴 unit-c
```

### 複雜度層級

不同層級獲得不同的 pipeline 深度：

| 層級 | Pipeline 階段 |
|------|----------------|
| **trivial** | 實作 → 測試 |
| **small** | 實作 → 測試 → 程式碼審查 |
| **medium** | 研究 → 計劃 → 實作 → 測試 → PRD 審查 + 程式碼審查 → 審查修復 |
| **large** | 研究 → 計劃 → 實作 → 測試 → PRD 審查 + 程式碼審查 → 審查修復 → 最終審查 |

### 單獨 Context Window（消除作者偏見）

每個階段在其自己的 agent 進程中以其自己的 context window 運行：

| 階段 | 模型 | 用途 |
|-------|-------|---------|
| 研究 | Sonnet | 讀取程式碼庫 + RFC，產生 context 文件 |
| 計劃 | Opus | 設計實作步驟 |
| 實作 | Codex | 按計劃編寫程式碼 |
| 測試 | Sonnet | 執行建置 + 測試套件 |
| PRD 審查 | Sonnet | 規格合規性檢查 |
| 程式碼審查 | Opus | 品質 + 安全檢查 |
| 審查修復 | Codex | 解決審查問題 |
| 最終審查 | Opus | 品質關卡（僅限 large 層級） |

**關鍵設計：** 審查者從未編寫過它所審查的程式碼。這消除了作者偏見——自我審查中最常見的遺漏問題來源。

### 帶驅逐的合併隊列

品質 pipeline 完成後，單元進入合併隊列：

```
單元分支
    │
    ├─ Rebase 到 main
    │   └─ 衝突？→ 驅逐（捕獲衝突 context）
    │
    ├─ 執行建置 + 測試
    │   └─ 失敗？→ 驅逐（捕獲測試輸出）
    │
    └─ 通過 → 快進 main，推送，刪除分支
```

**檔案重疊智能：**
- 非重疊單元推測性並行落地
- 重疊單元逐一落地，每次 rebase

**驅逐恢復：**
被驅逐時，完整 context 被捕獲（衝突檔案、diff、測試輸出）並在下一個 Ralph 流程中反饋給實作者：

```markdown
## 合併衝突——下次落地前解決

你之前的實作與先落地的另一個單元衝突。
重新構建你的變更以避免下面的衝突檔案/行。

{帶 diff 的完整驅逐 context}
```

### 階段間資料流

```
research.contextFilePath ──────────────────→ plan
plan.implementationSteps ──────────────────→ implement
implement.{filesCreated, whatWasDone} ─────→ test, reviews
test.failingSummary ───────────────────────→ reviews, implement（下一次）
reviews.{feedback, issues} ────────────────→ review-fix → implement（下一次）
final-review.reasoning ────────────────────→ implement（下一次）
evictionContext ───────────────────────────→ implement（合併衝突後）
```

### Worktree 隔離

每個單元在隔離的 worktree 中執行（使用 jj/Jujutsu，而非 git）：
```
/tmp/workflow-wt-{unit-id}/
```

同一單元的 Pipeline 階段**共享** worktree，跨研究 → 計劃 → 實作 → 測試 → 審查保留狀態（context 檔案、計劃檔案、程式碼變更）。

### 關鍵設計原則

1. **確定性執行** — 預先分解鎖定並行性和順序
2. **在槓桿點進行人工審查** — 工作計劃是最高槓桿的干預點
3. **關注點分離** — 每個階段在單獨的 context window 中由單獨的 agent 處理
4. **帶 context 的衝突恢復** — 完整的驅逐 context 使智能重新執行成為可能，而不是盲目重試
5. **層級驅動的深度** — 簡單變更跳過研究/審查；大型變更獲得最大審查
6. **可恢復的工作流程** — 完整狀態持久化到 SQLite；可從任何點恢復

### 何時使用 Ralphinho vs 更簡單的模式

| 信號 | 使用 Ralphinho | 使用更簡單的模式 |
|--------|--------------|-------------------|
| 多個相互依賴的工作單元 | 是 | 否 |
| 需要並行實作 | 是 | 否 |
| 合併衝突可能 | 是 | 否（順序就好） |
| 單檔案變更 | 否 | 是（順序 pipeline） |
| 多日專案 | 是 | 也許（continuous-claude） |
| 規格/RFC 已寫好 | 是 | 也許 |
| 對一件事快速迭代 | 否 | 是（NanoClaw 或 pipeline） |

---

## 選擇正確的模式

### 決策矩陣

```
任務是單個聚焦的變更嗎？
├─ 是 → 順序 Pipeline 或 NanoClaw
└─ 否 → 有書面規格/RFC 嗎？
         ├─ 是 → 需要並行實作嗎？
         │        ├─ 是 → Ralphinho（DAG 協調）
         │        └─ 否 → Continuous Claude（迭代 PR loop）
         └─ 否 → 需要同一事物的多個變體嗎？
                  ├─ 是 → 無限 Agentic Loop（規格驅動生成）
                  └─ 否 → 帶 de-sloppify 的順序 Pipeline
```

### 組合模式

這些模式可以很好地組合：

1. **順序 Pipeline + De-Sloppify** — 最常見的組合。每個實作步驟都獲得清理流程。

2. **Continuous Claude + De-Sloppify** — 為每次迭代添加帶 de-sloppify 指令的 `--review-prompt`。

3. **任何 loop + 驗證** — 在提交前使用 ECC 的 `/verify` 命令或 `verification-loop` skill 作為關卡。

4. **在更簡單的 loop 中使用 Ralphinho 的分層方法** — 即使在順序 pipeline 中，也可以將簡單任務路由到 Haiku，複雜任務路由到 Opus：
   ```bash
   # 簡單格式修復
   claude -p --model haiku "修復 src/utils.ts 中的匯入順序"

   # 複雜架構變更
   claude -p --model opus "重構 auth 模組以使用策略模式"
   ```

---

## 反模式

### 常見錯誤

1. **沒有退出條件的無限 loop** — 始終有 max-runs、max-cost、max-duration 或完成信號。

2. **迭代間沒有 context 橋接** — 每個 `claude -p` 調用全新開始。使用 `SHARED_TASK_NOTES.md` 或檔案系統狀態橋接 context。

3. **重試同一個失敗** — 如果迭代失敗，不要只是重試。捕獲錯誤 context 並將其提供給下一次嘗試。

4. **負面指令代替清理流程** — 不要說「不要做 X」。添加一個單獨的流程來移除 X。

5. **所有 agent 在一個 context window** — 對於複雜工作流程，將關注點分離到不同的 agent 進程。審查者永遠不應該是作者。

6. **忽略並行工作中的檔案重疊** — 如果兩個並行 agent 可能編輯同一個檔案，你需要一個合併策略（順序落地、rebase 或衝突解決）。

---

## 參考資料

| 專案 | 作者 | 連結 |
|---------|--------|------|
| Ralphinho | enitrat | 致謝：@enitrat |
| Infinite Agentic Loop | disler | 致謝：@disler |
| Continuous Claude | AnandChowdhary | 致謝：@AnandChowdhary |
| NanoClaw | ECC | 此 repo 中的 `/claw` 命令 |
| Verification Loop | ECC | 此 repo 中的 `skills/verification-loop/` |

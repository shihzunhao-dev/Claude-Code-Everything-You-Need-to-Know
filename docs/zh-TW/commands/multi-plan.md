# Plan - 多模型協作規劃

多模型協作規劃——情境取得 + 雙模型分析 → 產生逐步實作計畫。

$ARGUMENTS

---

## 核心協定

- **語言協定**：與工具/模型互動時使用**英文**，與使用者溝通則使用其語言
- **強制並行**：Codex/Gemini 呼叫必須使用 `run_in_background: true`（包括單一模型呼叫，以避免阻塞主執行緒）
- **程式碼主權**：外部模型**無任何檔案系統寫入權限**，所有修改由 Claude 執行
- **止損機制**：當前階段輸出未通過驗證前，不得進入下一階段
- **僅限規劃**：此指令允許讀取情境並寫入 `.claude/plan/*` 計畫檔案，但**絕不修改生產程式碼**

---

## 多模型呼叫規格

**呼叫語法**（並行時使用 `run_in_background: true`）：

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <enhanced requirement>
Context: <retrieved project context>
</TASK>
OUTPUT: Step-by-step implementation plan with pseudo-code. DO NOT modify any files.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**模型參數說明**：
- `{{GEMINI_MODEL_FLAG}}`：使用 `--backend gemini` 時，替換為 `--gemini-model gemini-3-pro-preview`（注意尾部空格）；codex 時使用空字串

**Role Prompts**：

| 階段 | Codex | Gemini |
|-------|-------|--------|
| 分析 | `~/.claude/.ccg/prompts/codex/analyzer.md` | `~/.claude/.ccg/prompts/gemini/analyzer.md` |
| 規劃 | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/architect.md` |

**Session 重用**：每次呼叫會回傳 `SESSION_ID: xxx`（通常由 wrapper 輸出），**必須儲存**供後續 `/ccg:execute` 使用。

**等待背景任務**（最大 timeout 600000ms = 10 分鐘）：

```
TaskOutput({ task_id: "<task_id>", block: true, timeout: 600000 })
```

**重要說明**：
- 必須指定 `timeout: 600000`，否則預設的 30 秒會導致提前 timeout
- 10 分鐘後仍未完成時，繼續用 `TaskOutput` 輪詢，**絕不終止程序**
- 若因 timeout 而跳過等待，**必須呼叫 `AskUserQuestion` 詢問使用者是否繼續等待或終止任務**

---

## 執行工作流程

**規劃任務**：$ARGUMENTS

### 第 1 階段：完整情境取得

`[Mode: Research]`

#### 1.1 Prompt 增強（必須先執行）

**若 ace-tool MCP 可用**，呼叫 `mcp__ace-tool__enhance_prompt` 工具：

```
mcp__ace-tool__enhance_prompt({
  prompt: "$ARGUMENTS",
  conversation_history: "<最後 5-10 輪對話>",
  project_root: "$PWD"
})
```

等待增強後的 prompt，**以增強結果取代原始 $ARGUMENTS** 供所有後續階段使用。

**若 ace-tool MCP 不可用**：跳過此步驟，直接使用原始 `$ARGUMENTS`。

#### 1.2 情境取得

**若 ace-tool MCP 可用**，呼叫 `mcp__ace-tool__search_context` 工具：

```
mcp__ace-tool__search_context({
  query: "<基於增強後需求的語義查詢>",
  project_root: "$PWD"
})
```

- 用自然語言建立語義查詢（Where/What/How）
- **絕不基於假設回答**

**若 ace-tool MCP 不可用**，使用 Claude Code 內建工具作為備選：
1. **Glob**：依模式找到相關檔案（如 `Glob("**/*.ts")`、`Glob("src/**/*.py")`）
2. **Grep**：搜尋關鍵符號、函式名稱、類別定義（如 `Grep("className|functionName")`）
3. **Read**：讀取發現的檔案以蒐集完整情境
4. **Task（Explore agent）**：更深入的探索，使用 `subagent_type: "Explore"` 的 `Task` 在程式碼庫中搜尋

#### 1.3 完整性檢查

- 必須取得相關類別、函式、變數的**完整定義與簽章**
- 若情境不足，觸發**遞迴取得**
- 輸出優先順序：入口檔案 + 行號 + 關鍵符號名稱；只有在必要時才加入最少量的程式碼片段以消除歧義

#### 1.4 需求對齊

- 若需求仍有模糊之處，**必須**輸出引導性問題給使用者
- 直到需求邊界清楚（無遺漏、無冗餘）

### 第 2 階段：多模型協作分析

`[Mode: Analysis]`

#### 2.1 分發輸入

**並行呼叫** Codex 和 Gemini（`run_in_background: true`）：

將**原始需求**（不帶預設意見）分發給兩個模型：

1. **Codex 後端分析**：
   - ROLE_FILE：`~/.claude/.ccg/prompts/codex/analyzer.md`
   - 關注：技術可行性、架構影響、效能考量、潛在風險
   - OUTPUT：多角度方案 + 優缺點分析

2. **Gemini 前端分析**：
   - ROLE_FILE：`~/.claude/.ccg/prompts/gemini/analyzer.md`
   - 關注：UI/UX 影響、使用者體驗、視覺設計
   - OUTPUT：多角度方案 + 優缺點分析

使用 `TaskOutput` 等待兩個模型的完整結果。**儲存 SESSION_ID**（`CODEX_SESSION` 和 `GEMINI_SESSION`）。

#### 2.2 交叉驗證

整合各角度觀點並迭代優化：

1. **識別共識**（強信號）
2. **識別分歧**（需要權衡）
3. **互補優勢**：後端邏輯遵循 Codex，前端設計遵循 Gemini
4. **邏輯推理**：消除方案中的邏輯漏洞

#### 2.3（選擇性但建議）雙模型計畫草稿

為降低 Claude 綜合計畫時遺漏的風險，可並行讓兩個模型輸出「計畫草稿」（仍**不允許**修改檔案）：

1. **Codex 計畫草稿**（後端權威）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/codex/architect.md`
   - OUTPUT：逐步計畫 + 虛擬碼（關注：資料流/邊界案例/錯誤處理/測試策略）

2. **Gemini 計畫草稿**（前端權威）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/gemini/architect.md`
   - OUTPUT：逐步計畫 + 虛擬碼（關注：資訊架構/互動/無障礙性/視覺一致性）

使用 `TaskOutput` 等待兩個模型的完整結果，記錄兩者建議的主要差異。

#### 2.4 產生實作計畫（Claude 最終版）

綜合兩個分析，產生**逐步實作計畫**：

```markdown
## Implementation Plan: <Task Name>

### Task Type
- [ ] Frontend (→ Gemini)
- [ ] Backend (→ Codex)
- [ ] Fullstack (→ Parallel)

### Technical Solution
<從 Codex + Gemini 分析綜合出的最佳方案>

### Implementation Steps
1. <Step 1> - Expected deliverable
2. <Step 2> - Expected deliverable
...

### Key Files
| File | Operation | Description |
|------|-----------|-------------|
| path/to/file.ts:L10-L50 | Modify | Description |

### Risks and Mitigation
| Risk | Mitigation |
|------|------------|

### SESSION_ID (for /ccg:execute use)
- CODEX_SESSION: <session_id>
- GEMINI_SESSION: <session_id>
```

### 第 2 階段結束：計畫交付（非執行）

**`/ccg:plan` 的職責到此結束，必須執行以下動作**：

1. 向使用者呈現完整的實作計畫（包括虛擬碼）
2. 將計畫儲存至 `.claude/plan/<feature-name>.md`（從需求中擷取功能名稱，如 `user-auth`、`payment-module`）
3. 以**粗體文字**輸出提示（必須使用實際儲存的檔案路徑）：

---
**計畫已產生並儲存至 `.claude/plan/actual-feature-name.md`**

**請審查以上計畫。你可以：**
- **修改計畫**：告訴我需要調整的內容，我會更新計畫
- **執行計畫**：複製以下指令至新的 session

```
/ccg:execute .claude/plan/actual-feature-name.md
```
---

**注意**：上方的 `actual-feature-name.md` 必須替換為實際儲存的檔案名稱！

4. **立即終止當前回應**（到此停止。不再進行任何工具呼叫。）

**絕對禁止**：
- 詢問使用者「Y/N」然後自動執行（執行是 `/ccg:execute` 的職責）
- 任何對生產程式碼的寫入操作
- 自動呼叫 `/ccg:execute` 或任何實作動作
- 使用者未明確請求修改時繼續觸發模型呼叫

---

## 計畫儲存

規劃完成後，將計畫儲存至：

- **首次規劃**：`.claude/plan/<feature-name>.md`
- **迭代版本**：`.claude/plan/<feature-name>-v2.md`、`.claude/plan/<feature-name>-v3.md`...

計畫檔案應在向使用者呈現計畫前完成寫入。

---

## 計畫修改流程

若使用者請求修改計畫：

1. 根據使用者回饋調整計畫內容
2. 更新 `.claude/plan/<feature-name>.md` 檔案
3. 重新呈現修改後的計畫
4. 提示使用者再次審查或執行

---

## 後續步驟

使用者核准後，**手動**執行：

```bash
/ccg:execute .claude/plan/<feature-name>.md
```

---

## 核心規則

1. **只規劃，不實作** — 此指令不執行任何程式碼變更
2. **不問 Y/N** — 只呈現計畫，讓使用者決定後續步驟
3. **信任規則** — 後端遵循 Codex，前端遵循 Gemini
4. 外部模型**無任何檔案系統寫入權限**
5. **SESSION_ID 傳遞** — 計畫末尾必須包含 `CODEX_SESSION` / `GEMINI_SESSION`（供 `/ccg:execute resume <SESSION_ID>` 使用）

# Execute - 多模型協作執行

多模型協作執行——從計畫取得原型 → Claude 重構並實作 → 多模型稽核與交付。

$ARGUMENTS

---

## 核心協定

- **語言協定**：與工具/模型互動時使用**英文**，與使用者溝通則使用其語言
- **程式碼主權**：外部模型**無任何檔案系統寫入權限**，所有修改由 Claude 執行
- **骯髒原型重構**：將 Codex/Gemini 的 Unified Diff 視為「骯髒原型」，必須重構為生產級程式碼
- **止損機制**：當前階段輸出未通過驗證前，不得進入下一階段
- **前置條件**：只有在使用者明確回覆「Y」確認 `/ccg:plan` 輸出後才執行（若缺少，必須先確認）

---

## 多模型呼叫規格

**呼叫語法**（並行時使用 `run_in_background: true`）：

```
# Resume session 呼叫（建議）- 實作原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <task description>
Context: <plan content + target files>
</TASK>
OUTPUT: Unified Diff Patch ONLY. Strictly prohibit any actual modifications.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})

# 新 session 呼叫 - 實作原型
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}- \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Requirement: <task description>
Context: <plan content + target files>
</TASK>
OUTPUT: Unified Diff Patch ONLY. Strictly prohibit any actual modifications.
EOF",
  run_in_background: true,
  timeout: 3600000,
  description: "Brief description"
})
```

**稽核呼叫語法**（程式碼審查/稽核）：

```
Bash({
  command: "~/.claude/bin/codeagent-wrapper {{LITE_MODE_FLAG}}--backend <codex|gemini> {{GEMINI_MODEL_FLAG}}resume <SESSION_ID> - \"$PWD\" <<'EOF'
ROLE_FILE: <role prompt path>
<TASK>
Scope: Audit the final code changes.
Inputs:
- The applied patch (git diff / final unified diff)
- The touched files (relevant excerpts if needed)
Constraints:
- Do NOT modify any files.
- Do NOT output tool commands that assume filesystem access.
</TASK>
OUTPUT:
1) A prioritized list of issues (severity, file, rationale)
2) Concrete fixes; if code changes are needed, include a Unified Diff Patch in a fenced code block.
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
| 實作 | `~/.claude/.ccg/prompts/codex/architect.md` | `~/.claude/.ccg/prompts/gemini/frontend.md` |
| 審查 | `~/.claude/.ccg/prompts/codex/reviewer.md` | `~/.claude/.ccg/prompts/gemini/reviewer.md` |

**Session 重用**：若 `/ccg:plan` 提供了 SESSION_ID，使用 `resume <SESSION_ID>` 重用情境。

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

**執行任務**：$ARGUMENTS

### 第 0 階段：讀取計畫

`[Mode: Prepare]`

1. **識別輸入類型**：
   - 計畫檔案路徑（如 `.claude/plan/xxx.md`）
   - 直接的任務描述

2. **讀取計畫內容**：
   - 若提供計畫檔案路徑，讀取並解析
   - 擷取：任務類型、實作步驟、關鍵檔案、SESSION_ID

3. **執行前確認**：
   - 若輸入為「直接任務描述」或計畫缺少 `SESSION_ID`/關鍵檔案：先與使用者確認
   - 若無法確認使用者已回覆「Y」確認計畫：執行前必須再次確認

4. **任務類型路由**：

   | 任務類型 | 偵測方式 | 路由 |
   |-----------|-----------|-------|
   | **前端** | 頁面、元件、UI、樣式、版面 | Gemini |
   | **後端** | API、介面、資料庫、邏輯、演算法 | Codex |
   | **全端** | 同時包含前端與後端 | Codex ∥ Gemini 並行 |

---

### 第 1 階段：快速情境取得

`[Mode: Retrieval]`

**若 ace-tool MCP 可用**，使用它進行快速情境取得：

根據計畫中的「關鍵檔案」清單，呼叫 `mcp__ace-tool__search_context`：

```
mcp__ace-tool__search_context({
  query: "<基於計畫內容的語義查詢，包括關鍵檔案、模組、函式名稱>",
  project_root: "$PWD"
})
```

**取得策略**：
- 從計畫的「關鍵檔案」表格中擷取目標路徑
- 建立涵蓋以下內容的語義查詢：入口檔案、相依模組、相關型別定義
- 若結果不足，進行 1-2 次遞迴取得

**若 ace-tool MCP 不可用**，使用 Claude Code 內建工具作為備選：
1. **Glob**：從計畫的「關鍵檔案」表格找到目標檔案（如 `Glob("src/components/**/*.tsx")`）
2. **Grep**：搜尋關鍵符號、函式名稱、型別定義
3. **Read**：讀取發現的檔案以蒐集完整情境
4. **Task（Explore agent）**：更廣泛的探索，使用 `subagent_type: "Explore"` 的 `Task`

**取得後**：
- 整理取得的程式碼片段
- 確認實作所需的完整情境
- 繼續至第 3 階段

---

### 第 3 階段：取得原型

`[Mode: Prototype]`

**根據任務類型路由**：

#### 路由 A：前端/UI/樣式 → Gemini

**限制**：情境 < 32k token

1. 呼叫 Gemini（使用 `~/.claude/.ccg/prompts/gemini/frontend.md`）
2. 輸入：計畫內容 + 取得的情境 + 目標檔案
3. OUTPUT：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Gemini 是前端設計權威，其 CSS/React/Vue 原型是最終視覺基準**
5. **警告**：忽略 Gemini 的後端邏輯建議
6. 若計畫包含 `GEMINI_SESSION`：優先使用 `resume <GEMINI_SESSION>`

#### 路由 B：後端/邏輯/演算法 → Codex

1. 呼叫 Codex（使用 `~/.claude/.ccg/prompts/codex/architect.md`）
2. 輸入：計畫內容 + 取得的情境 + 目標檔案
3. OUTPUT：`Unified Diff Patch ONLY. Strictly prohibit any actual modifications.`
4. **Codex 是後端邏輯權威，善用其邏輯推理與除錯能力**
5. 若計畫包含 `CODEX_SESSION`：優先使用 `resume <CODEX_SESSION>`

#### 路由 C：全端 → 並行呼叫

1. **並行呼叫**（`run_in_background: true`）：
   - Gemini：處理前端部分
   - Codex：處理後端部分
2. 使用 `TaskOutput` 等待兩個模型的完整結果
3. 各自使用計畫中對應的 `SESSION_ID` 進行 `resume`（若缺少則建立新 session）

**遵循上方「多模型呼叫規格」中的 `重要說明`**

---

### 第 4 階段：程式碼實作

`[Mode: Implement]`

**Claude 作為程式碼主權者執行以下步驟**：

1. **讀取 Diff**：解析 Codex/Gemini 回傳的 Unified Diff Patch

2. **心理沙箱**：
   - 模擬將 Diff 套用至目標檔案
   - 檢查邏輯一致性
   - 識別潛在的衝突或副作用

3. **重構與清理**：
   - 將「骯髒原型」重構為**高可讀性、可維護性的企業級程式碼**
   - 移除冗餘程式碼
   - 確保符合專案現有程式碼標準
   - **除非必要，不要產生註解/文件**，程式碼應自我說明

4. **最小範圍**：
   - 變更限制在需求範圍內
   - **強制審查**副作用
   - 進行有針對性的修正

5. **套用變更**：
   - 使用 Edit/Write 工具執行實際修改
   - **只修改必要的程式碼**，絕不影響使用者其他現有功能

6. **自我驗證**（強烈建議）：
   - 執行專案現有的 lint / typecheck / 測試（優先使用最小相關範圍）
   - 若失敗：先修復迴歸問題，再繼續至第 5 階段

---

### 第 5 階段：稽核與交付

`[Mode: Audit]`

#### 5.1 自動稽核

**變更生效後，必須立即並行呼叫** Codex 和 Gemini 進行程式碼審查：

1. **Codex 審查**（`run_in_background: true`）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/codex/reviewer.md`
   - 輸入：變更的 Diff + 目標檔案
   - 關注：安全性、效能、錯誤處理、邏輯正確性

2. **Gemini 審查**（`run_in_background: true`）：
   - ROLE_FILE：`~/.claude/.ccg/prompts/gemini/reviewer.md`
   - 輸入：變更的 Diff + 目標檔案
   - 關注：無障礙設計、設計一致性、使用者體驗

使用 `TaskOutput` 等待兩個模型的完整審查結果。優先重用第 3 階段的 session（`resume <SESSION_ID>`）以保持情境一致性。

#### 5.2 整合與修復

1. 綜合 Codex + Gemini 的審查回饋
2. 依信任規則權衡：後端遵循 Codex，前端遵循 Gemini
3. 執行必要的修復
4. 視需要重複第 5.1 步驟（直到風險可接受為止）

#### 5.3 交付確認

稽核通過後，向使用者回報：

```markdown
## 執行完成

### 變更摘要
| 檔案 | 操作 | 描述 |
|------|-----------|-------------|
| path/to/file.ts | Modified | Description |

### 稽核結果
- Codex: <Passed/Found N issues>
- Gemini: <Passed/Found N issues>

### 建議事項
1. [ ] <建議的測試步驟>
2. [ ] <建議的驗證步驟>
```

---

## 核心規則

1. **程式碼主權** — 所有檔案修改由 Claude 執行，外部模型無寫入權限
2. **骯髒原型重構** — Codex/Gemini 輸出視為草稿，必須重構
3. **信任規則** — 後端遵循 Codex，前端遵循 Gemini
4. **最小化變更** — 只修改必要的程式碼，無副作用
5. **強制稽核** — 變更後必須執行多模型程式碼審查

---

## 使用方式

```bash
# 執行計畫檔案
/ccg:execute .claude/plan/feature-name.md

# 直接執行任務（適用於已在情境中討論過的計畫）
/ccg:execute implement user authentication based on previous plan
```

---

## 與 /ccg:plan 的關係

1. `/ccg:plan` 產生計畫 + SESSION_ID
2. 使用者回覆「Y」確認
3. `/ccg:execute` 讀取計畫、重用 SESSION_ID、執行實作

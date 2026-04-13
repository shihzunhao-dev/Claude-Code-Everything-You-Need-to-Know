---
description: 對抗性雙重審查收斂迴圈 — 兩個獨立的模型審查者必須都核准才能交付程式碼。
---

# Santa Loop

使用 santa-method skill 的對抗性雙重審查收斂迴圈。兩個獨立的審查者 — 不同的模型、無共享情境 — 必須都回傳 NICE 才能交付程式碼。

## 目的

對當前任務輸出執行兩個獨立審查者（Claude Opus + 外部模型）。兩者都必須回傳 NICE 才能推送程式碼。若任何一個回傳 NAUGHTY，修復所有標記的問題、commit，並以全新審查者重新執行 — 最多 3 輪。

## 使用方式

```
/santa-loop [file-or-glob | description]
```

## 工作流程

### 第 1 步：識別要審查的內容

從 `$ARGUMENTS` 確定範圍，或退而使用未 commit 的變更：

```bash
git diff --name-only HEAD
```

讀取所有已變更的檔案以建立完整的審查情境。若 `$ARGUMENTS` 指定路徑、檔案或描述，則使用該範圍。

### 第 2 步：建立評分標準

針對受審查的檔案類型建構適當的評分標準。每個標準必須有客觀的 PASS/FAIL 條件。至少包含：

| 標準 | 通過條件 |
|-----------|---------------|
| 正確性 | 邏輯健全，無 bug，處理邊界情況 |
| 安全性 | 無密鑰、injection、XSS 或 OWASP Top 10 問題 |
| 錯誤處理 | 明確處理錯誤，無靜默吞掉 |
| 完整性 | 所有需求均已處理，無遺漏案例 |
| 內部一致性 | 檔案間或段落間無矛盾 |
| 無迴歸 | 變更不破壞現有行為 |

根據檔案類型新增領域特定標準（例如 TS 的型別安全、Rust 的記憶體安全、SQL 的 migration 安全）。

### 第 3 步：雙重獨立審查

使用 Agent tool **平行**啟動兩個審查者（在單一訊息中同時執行）。兩者都必須在繼續到裁決關卡前完成。

每個審查者評估每個評分標準為 PASS 或 FAIL，然後回傳結構化 JSON：

```json
{
  "verdict": "PASS" | "FAIL",
  "checks": [
    {"criterion": "...", "result": "PASS|FAIL", "detail": "..."}
  ],
  "critical_issues": ["..."],
  "suggestions": ["..."]
}
```

裁決關卡（第 4 步）將其對應至 NICE/NAUGHTY：兩者 PASS → NICE，任一 FAIL → NAUGHTY。

#### 審查者 A：Claude Agent（始終執行）

使用完整評分標準和所有受審查檔案啟動 Agent（subagent_type: `code-reviewer`, model: `opus`）。prompt 必須包含：
- 完整評分標準
- 所有受審查的檔案內容
- 「您是獨立的品質審查者。您沒有看過任何其他審查。您的工作是找出問題，而非核准。」
- 回傳上述結構化 JSON 裁決

#### 審查者 B：外部模型（僅在無外部 CLI 時退回 Claude）

首先，偵測哪些 CLI 可用：
```bash
command -v codex >/dev/null 2>&1 && echo "codex" || true
command -v gemini >/dev/null 2>&1 && echo "gemini" || true
```

建立審查者 prompt（與審查者 A 相同的評分標準和指示）並寫入唯一的暫存檔案：
```bash
PROMPT_FILE=$(mktemp /tmp/santa-reviewer-b-XXXXXX.txt)
cat > "$PROMPT_FILE" << 'EOF'
... 完整評分標準 + 檔案內容 + 審查者指示 ...
EOF
```

使用第一個可用的 CLI：

**Codex CLI**（若已安裝）
```bash
codex exec --sandbox read-only -m gpt-5.4 -C "$(pwd)" - < "$PROMPT_FILE"
rm -f "$PROMPT_FILE"
```

**Gemini CLI**（若已安裝且 codex 未安裝）
```bash
gemini -p "$(cat "$PROMPT_FILE")" -m gemini-2.5-pro
rm -f "$PROMPT_FILE"
```

**Claude Agent 退回**（僅在 `codex` 和 `gemini` 均未安裝時）
啟動第二個 Claude Agent（subagent_type: `code-reviewer`, model: `opus`）。記錄警告：兩個審查者共用相同的模型系列 — 未實現真正的模型多樣性，但情境隔離仍然有效。

在所有情況下，審查者必須回傳與審查者 A 相同的結構化 JSON 裁決。

### 第 4 步：裁決關卡

- **兩者 PASS** → **NICE** — 繼續第 6 步（推送）
- **任一 FAIL** → **NAUGHTY** — 合併兩個審查者的所有關鍵問題，去重複，繼續第 5 步

### 第 5 步：修復週期（NAUGHTY 路徑）

1. 顯示兩個審查者的所有關鍵問題
2. 修復每個標記的問題 — 只變更被標記的內容，無附帶重構
3. 在單一 commit 中 commit 所有修復：
   ```
   fix: address santa-loop review findings (round N)
   ```
4. 以**全新審查者**重新執行第 3 步（不記得先前的輪次）
5. 重複直到兩者都回傳 PASS

**最多 3 次迭代。** 若 3 輪後仍然 NAUGHTY，停止並呈現剩餘問題：

```
SANTA LOOP ESCALATION（超過 3 次迭代）

3 輪後仍剩餘的問題：
- [列出兩個審查者的所有未解決關鍵問題]

在繼續之前需要手動審查。
```

**不要**推送。

### 第 6 步：推送（NICE 路徑）

當兩個審查者都回傳 PASS 時：

```bash
git push -u origin HEAD
```

### 第 7 步：最終報告

列印輸出報告（見下方輸出段落）。

## 輸出

```
SANTA VERDICT: [NICE / NAUGHTY（已升級）]

審查者 A（Claude Opus）：  [PASS/FAIL]
審查者 B（[使用的模型]）：  [PASS/FAIL]

一致性：
  兩者都標記：    [兩者都發現的問題]
  僅審查者 A：    [只有 A 發現的問題]
  僅審查者 B：    [只有 B 發現的問題]

迭代次數：[N]/3
結果：    [已推送 / 已升級給使用者]
```

## 備註

- 審查者 A（Claude Opus）始終執行 — 無論工具情況如何，保證至少有一個強力審查者。
- 模型多樣性是審查者 B 的目標。GPT-5.4 或 Gemini 2.5 Pro 提供真正的獨立性 — 不同的訓練資料、不同的偏見、不同的盲點。僅 Claude 的退回仍透過情境隔離提供價值，但失去了模型多樣性。
- 使用最強的可用模型：Opus 用於審查者 A，GPT-5.4 或 Gemini 2.5 Pro 用於審查者 B。
- 外部審查者以 `--sandbox read-only`（Codex）執行，以防止審查期間修改 repo。
- 每輪使用全新審查者以防止來自先前發現的錨定偏誤。
- 評分標準是最重要的輸入。若審查者例行核准或標記主觀風格問題，請收緊評分標準。
- Commit 在 NAUGHTY 輪次發生，以便即使迴圈中斷也能保留修復。
- 推送只在 NICE 後發生 — 絕不在迴圈中途。

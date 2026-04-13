---
name: rules-distill
description: 掃描 skill 以萃取跨領域原則，並將其提煉為 rule——附加至、修訂或建立新的 rule 檔案。
origin: ECC
---

# Rules Distill

掃描已安裝的 skill，萃取出現在多個 skill 中的跨領域原則，並將其提煉為 rule——附加至現有 rule 檔案、修訂過時內容，或建立新的 rule 檔案。

應用「確定性收集 + LLM 判斷」原則：script 詳盡收集事實，然後由 LLM 跨讀完整 context 並做出裁決。

## 使用時機

- 定期 rule 維護（每月或安裝新 skill 之後）
- 在 skill-stocktake 發現應成為 rule 的模式之後
- 當 rule 相較於正在使用的 skill 感覺不完整時

## 運作方式

rule 提煉流程分三個階段：

### 階段 1：清查（確定性收集）

#### 1a. 收集 skill 清查

```bash
bash ~/.claude/skills/rules-distill/scripts/scan-skills.sh
```

#### 1b. 收集 rule 索引

```bash
bash ~/.claude/skills/rules-distill/scripts/scan-rules.sh
```

#### 1c. 呈現給使用者

```
Rules Distillation — Phase 1: Inventory
────────────────────────────────────────
Skills: {N} files scanned
Rules:  {M} files ({K} headings indexed)

Proceeding to cross-read analysis...
```

### 階段 2：交叉閱讀、匹配與裁決（LLM 判斷）

萃取和匹配在單一流程中統一完成。Rule 檔案夠小（總計約 800 行），可將完整文字提供給 LLM——無需 grep 預先過濾。

#### 批次處理

依描述將 skill 分組為**主題叢集**。以完整 rule 文字對每個叢集啟動一個 subagent 進行分析。

#### 跨批次合併

所有批次完成後，跨批次合併候選項：
- 去除具有相同或重疊原則的候選項
- 使用**所有**批次的證據重新檢查「2+ 個 skill」要求——每個批次各出現 1 個 skill 但總計 2+ 個 skill 的原則有效

#### Subagent Prompt

以下列 prompt 啟動通用 Agent：

````
You are an analyst who cross-reads skills to extract principles that should be promoted to rules.

## Input
- Skills: {full text of skills in this batch}
- Existing rules: {full text of all rule files}

## Extraction Criteria

Include a candidate ONLY if ALL of these are true:

1. **Appears in 2+ skills**: Principles found in only one skill should stay in that skill
2. **Actionable behavior change**: Can be written as "do X" or "don't do Y" — not "X is important"
3. **Clear violation risk**: What goes wrong if this principle is ignored (1 sentence)
4. **Not already in rules**: Check the full rules text — including concepts expressed in different words

## Matching & Verdict

For each candidate, compare against the full rules text and assign a verdict:

- **Append**: Add to an existing section of an existing rule file
- **Revise**: Existing rule content is inaccurate or insufficient — propose a correction
- **New Section**: Add a new section to an existing rule file
- **New File**: Create a new rule file
- **Already Covered**: Sufficiently covered in existing rules (even if worded differently)
- **Too Specific**: Should remain at the skill level

## Output Format (per candidate)

```json
{
  "principle": "1-2 sentences in 'do X' / 'don't do Y' form",
  "evidence": ["skill-name: §Section", "skill-name: §Section"],
  "violation_risk": "1 sentence",
  "verdict": "Append / Revise / New Section / New File / Already Covered / Too Specific",
  "target_rule": "filename §Section, or 'new'",
  "confidence": "high / medium / low",
  "draft": "Draft text for Append/New Section/New File verdicts",
  "revision": {
    "reason": "Why the existing content is inaccurate or insufficient (Revise only)",
    "before": "Current text to be replaced (Revise only)",
    "after": "Proposed replacement text (Revise only)"
  }
}
```
````

### 階段 3：使用者審查與執行

#### 摘要表格

```
# Rules Distillation Report

## Summary
Skills scanned: {N} | Rules: {M} files | Candidates: {K}

| # | Principle | Verdict | Target | Confidence |
|---|-----------|---------|--------|------------|
| 1 | ... | Append | security.md §Input Validation | high |
| 2 | ... | Revise | testing.md §TDD | medium |
```

#### 使用者操作

使用者以編號回應：
- **Approve**：照原樣套用草稿至 rule
- **Modify**：套用前編輯草稿
- **Skip**：不套用此候選項

**絕不自動修改 rule。務必要求使用者批准。**

#### 儲存結果

將結果儲存在 skill 目錄中（`results.json`）：

```json
{
  "distilled_at": "2026-03-18T10:30:42Z",
  "skills_scanned": 56,
  "rules_scanned": 22,
  "candidates": {
    "llm-output-trust-boundary": {
      "principle": "Treat LLM output as untrusted when stored or re-injected",
      "verdict": "Append",
      "target": "rules/common/security.md",
      "evidence": ["llm-memory-trust-boundary", "llm-social-agent-anti-pattern"],
      "status": "applied"
    }
  }
}
```

## 設計原則

- **What，非 How**：只萃取原則（rule 的領域）。程式碼範例和指令留在 skill 中。
- **連結回去**：草稿文字應包含 `See skill: [name]` 參照，讓讀者找到詳細的 How。
- **確定性收集，LLM 判斷**：script 保證完整性；LLM 保證 context 理解。
- **反抽象化防護**：三層過濾器（2+ skill 證據、可操作行為測試、違反風險）防止過於抽象的原則進入 rule。

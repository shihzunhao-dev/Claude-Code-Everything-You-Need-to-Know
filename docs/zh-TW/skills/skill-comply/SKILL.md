---
name: skill-comply
description: 視覺化 skill、rule 和 agent 定義是否真正被遵循——在 3 個 prompt 嚴格程度層級自動產生情境、執行 agent、分類行為序列，並以完整工具呼叫時間軸回報合規率。
origin: ECC
tools: Read, Bash
---

# skill-comply：自動化合規衡量

透過以下方式衡量編碼 agent 是否真正遵循 skill、rule 或 agent 定義：
1. 從任何 .md 檔案自動產生預期的行為序列（spec）
2. 以遞減的 prompt 嚴格程度自動產生情境（支持性 → 中立 → 競爭性）
3. 執行 `claude -p` 並透過 stream-json 捕獲工具呼叫追蹤
4. 使用 LLM（非 regex）針對 spec 步驟分類工具呼叫
5. 確定性地檢查時間順序
6. 產生含 spec、prompt 和時間軸的獨立報告

## 支援的目標

- **Skill**（`skills/*/SKILL.md`）：工作流程 skill，如 search-first、TDD 指南
- **Rule**（`rules/common/*.md`）：強制性 rule，如 testing.md、security.md、git-workflow.md
- **Agent 定義**（`agents/*.md`）：agent 是否在預期時被呼叫（目前不支援內部工作流程驗證）

## 啟動時機

- 使用者執行 `/skill-comply <path>`
- 使用者問「這個 rule 真的被遵循嗎？」
- 新增 rule/skill 後，驗證 agent 合規性
- 作為品質維護的定期工作

## 使用方式

```bash
# 完整執行
uv run python -m scripts.run ~/.claude/rules/common/testing.md

# 試執行（無成本，僅 spec + 情境）
uv run python -m scripts.run --dry-run ~/.claude/skills/search-first/SKILL.md

# 自訂 model
uv run python -m scripts.run --gen-model haiku --model sonnet <path>
```

## 核心概念：Prompt 獨立性

衡量 skill/rule 在 prompt 未明確支持的情況下是否被遵循。

## 報告內容

報告是獨立的，包含：
1. 預期的行為序列（自動產生的 spec）
2. 情境 prompt（在每個嚴格程度層級問了什麼）
3. 每個情境的合規分數
4. 含 LLM 分類標籤的工具呼叫時間軸

### 進階（選擇性）

對於熟悉 hook 的使用者，報告還包含針對合規率低的步驟的 hook 推廣建議。這是資訊性的——主要價值是合規可視化本身。

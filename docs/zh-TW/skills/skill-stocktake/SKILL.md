---
description: 當稽核 Claude skill 和 command 的品質時使用。支援快速掃描（僅變更的 skill）和完整清查模式，含循序 subagent 批次評估。
origin: ECC
---

# skill-stocktake

Slash command（`/skill-stocktake`），使用品質清單 + AI 整體判斷稽核所有 Claude skill 和 command。支援兩種模式：快速掃描（最近變更的 skill）和完整清查（全面審查）。

## 範圍

此 command 針對**相對於呼叫目錄**的以下路徑：

| 路徑 | 說明 |
|------|------|
| `~/.claude/skills/` | 全域 skill（所有專案） |
| `{cwd}/.claude/skills/` | 專案層級 skill（若目錄存在） |

## 模式

| 模式 | 觸發條件 | 時長 |
|------|---------|------|
| 快速掃描 | `results.json` 存在（預設） | 5–10 分鐘 |
| 完整清查 | `results.json` 不存在，或 `/skill-stocktake full` | 20–30 分鐘 |

**結果快取：** `~/.claude/skills/skill-stocktake/results.json`

## 快速掃描流程

重新評估自上次執行以來變更的 skill（5–10 分鐘）。

## 完整清查流程

### 階段 1 — 清查

執行：`bash ~/.claude/skills/skill-stocktake/scripts/scan.sh`

呈現掃描摘要和清查表格。

### 階段 2 — 品質評估

使用完整清查和清單啟動 Agent tool subagent（通用 agent）。

每個 skill 針對此清單進行評估：

```
- [ ] 已檢查與其他 skill 的內容重疊
- [ ] 已檢查與 MEMORY.md / CLAUDE.md 的重疊
- [ ] 已驗證技術參考的新鮮度（若存在工具名稱/CLI flag/API，使用 WebSearch）
- [ ] 已考慮使用頻率
```

裁決標準：

| 裁決 | 意義 |
|------|------|
| Keep | 有用且是最新的 |
| Improve | 值得保留，但需要具體改善 |
| Update | 參考的技術已過時（使用 WebSearch 驗證） |
| Retire | 低品質、陳舊或成本不對稱 |
| Merge into [X] | 與另一個 skill 有大量重疊；說明合併目標 |

評估是**整體 AI 判斷**——不是數字評分。引導維度：
- **可操作性**：可立即執行的程式碼範例、指令或步驟
- **範圍適配**：名稱、觸發條件和內容一致；不太寬也不太窄
- **唯一性**：價值不能被 MEMORY.md / CLAUDE.md / 另一個 skill 取代
- **時效性**：技術參考在當前環境中有效

### 階段 3 — 摘要表格

| Skill | 7d 使用 | 裁決 | 原因 |
|-------|---------|------|------|

### 階段 4 — 整合

1. **Retire / Merge**：在與使用者確認前提供每個檔案的詳細理由
2. **Improve**：提供具體改善建議含理由
3. **Update**：呈現已檢查來源的更新內容
4. 檢查 MEMORY.md 行數；若超過 100 行則建議壓縮

## 結果檔案 Schema

`~/.claude/skills/skill-stocktake/results.json`：

```json
{
  "evaluated_at": "2026-02-21T10:00:00Z",
  "mode": "full",
  "batch_progress": {
    "total": 80,
    "evaluated": 80,
    "status": "completed"
  },
  "skills": {
    "skill-name": {
      "path": "~/.claude/skills/skill-name/SKILL.md",
      "verdict": "Keep",
      "reason": "具體、可操作、對 X 工作流程有獨特價值",
      "mtime": "2026-01-15T08:30:00Z"
    }
  }
}
```

## 注意事項

- 評估是盲目的：無論來源如何（ECC、自行撰寫、自動萃取），所有 skill 都使用相同的清單
- 封存/刪除操作始終需要明確的使用者確認
- 沒有依 skill 來源的裁決分支

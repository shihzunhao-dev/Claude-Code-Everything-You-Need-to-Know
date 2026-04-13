---
name: strategic-compact
description: Suggests manual context compaction at logical intervals to preserve context through task phases rather than arbitrary auto-compaction.
origin: ECC
---

# 策略性壓縮技能

在工作流程的策略點建議手動 `/compact`，而非依賴任意的自動壓縮。

## 何時啟用

- 執行接近上下文限制的長工作階段（200K+ token）
- 處理多階段任務（研究 → 計畫 → 實作 → 測試）
- 在同一個工作階段中切換不相關的任務
- 完成重大里程碑並開始新工作後
- 當回應速度變慢或變得不連貫時（上下文壓力）

## 為什麼需要策略性壓縮？

自動壓縮在任意點觸發：
- 經常在任務中途，丟失重要上下文
- 不知道邏輯任務邊界
- 可能中斷複雜的多步驟操作

邏輯邊界的策略性壓縮：
- **探索後、執行前** — 壓縮研究上下文，保留實作計畫
- **完成里程碑後** — 為下一階段重新開始
- **主要上下文轉換前** — 在不同任務前清除探索上下文

## 運作方式

`suggest-compact.js` 腳本在 PreToolUse（Edit/Write）執行並：

1. **追蹤工具呼叫** — 計算工作階段中的工具呼叫次數
2. **門檻偵測** — 在可設定門檻建議（預設：50 次呼叫）
3. **定期提醒** — 門檻後每 25 次呼叫提醒一次

## Hook 設定

新增到你的 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      }
    ]
  }
}
```

## 設定

環境變數：
- `COMPACT_THRESHOLD` — 第一次建議前的工具呼叫次數（預設：50）

## 壓縮決策指南

使用此表格決定何時壓縮：

| 階段轉換 | 壓縮？ | 原因 |
|---------|-------|------|
| 研究 → 規劃 | 是 | 研究上下文龐大；計畫是精煉後的輸出 |
| 規劃 → 實作 | 是 | 計畫已在 TodoWrite 或檔案中；釋放上下文供程式碼使用 |
| 實作 → 測試 | 視情況 | 若測試參照近期程式碼則保留；若切換焦點則壓縮 |
| 除錯 → 下一個功能 | 是 | 除錯追蹤會污染不相關工作的上下文 |
| 實作中途 | 否 | 丟失變數名稱、檔案路徑和部分狀態代價高昂 |
| 失敗方法後 | 是 | 嘗試新方法前清除死路推理 |

## 壓縮後的存留內容

了解什麼會持續存在有助於你放心壓縮：

| 存留 | 消失 |
|------|------|
| CLAUDE.md 指示 | 中間推理和分析 |
| TodoWrite 任務列表 | 你之前讀取的檔案內容 |
| 記憶檔案（`~/.claude/memory/`） | 多步驟對話上下文 |
| Git 狀態（提交、分支） | 工具呼叫歷史和計數 |
| 磁碟上的檔案 | 口頭陳述的細緻使用者偏好 |

## 最佳實務

1. **規劃後壓縮** — 計畫確定後，壓縮以重新開始
2. **除錯後壓縮** — 繼續前清除錯誤解決上下文
3. **不要在實作中途壓縮** — 為相關變更保留上下文
4. **閱讀建議** — Hook 告訴你*何時*，你決定*是否*
5. **壓縮前先寫入** — 壓縮前將重要上下文儲存到檔案或記憶
6. **使用帶摘要的 `/compact`** — 新增自訂訊息：`/compact Focus on implementing auth middleware next`

## Token 優化模式

### 觸發表延遲載入
與其在工作階段開始時載入完整技能內容，不如使用觸發表將關鍵字對應到技能路徑。技能只在觸發時載入，將基準上下文減少 50%+：

| 觸發詞 | 技能 | 載入時機 |
|--------|------|---------|
| "test"、"tdd"、"coverage" | tdd-workflow | 使用者提到測試 |
| "security"、"auth"、"xss" | security-review | 安全性相關工作 |
| "deploy"、"ci/cd" | deployment-patterns | 部署上下文 |

### 上下文組成感知
監控什麼在消耗你的上下文視窗：
- **CLAUDE.md 檔案** — 始終載入，保持精簡
- **已載入技能** — 每個技能增加 1-5K token
- **對話歷史** — 隨每次交流增長
- **工具結果** — 檔案讀取、搜尋結果增加負擔

### 重複指示偵測
上下文重複的常見來源：
- `~/.claude/rules/` 和專案 `.claude/rules/` 中的相同規則
- 重複 CLAUDE.md 指示的技能
- 涵蓋重疊領域的多個技能

### 上下文優化工具
- `token-optimizer` MCP — 透過內容去重複達到自動化 95%+ token 縮減
- `context-mode` — 上下文虛擬化（已展示從 315KB 降至 5.4KB）

## 相關

- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) — Token 優化章節
- 記憶持久性 hooks — 用於壓縮後存活的狀態
- `continuous-learning` 技能 — 工作階段結束前提取模式

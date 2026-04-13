---
name: blueprint
description: >-
  將單行目標轉化為多會話、多 agent 工程專案的逐步建設計劃。每個步驟都有自包含的 context 簡報，讓全新的 agent 可以冷啟動執行。
  包含對抗性審查關卡、依賴圖、並行步驟偵測、反模式目錄和計劃變更協議。
  觸發條件：用戶請求複雜多 PR 任務的計劃、藍圖或路線圖，或描述需要多個會話的工作。
  不觸發條件：任務可在單個 PR 完成或少於 3 個工具調用，或用戶說「直接做」。
origin: community
---

# Blueprint — 建設計劃生成器

將單行目標轉化為任何 coding agent 都能冷啟動執行的逐步建設計劃。

## 何時使用

- 將大型功能分解為具有明確依賴順序的多個 PR
- 規劃跨多個會話的重構或遷移
- 協調跨子 agent 的並行工作流
- 任何會話間上下文丟失導致返工的任務

**不使用**於可在單個 PR 完成、少於 3 個工具調用，或用戶說「直接做」的任務。

## 運作方式

Blueprint 執行 5 階段流程：

1. **研究** — 預檢查（git、gh auth、remote、預設分支），然後讀取專案結構、現有計劃和記憶體檔案以收集 context。
2. **設計** — 將目標分解為一個 PR 大小的步驟（通常 3-12 個）。為每個步驟分配依賴邊、並行/串行順序、模型層級（最強 vs 預設）和回滾策略。
3. **草稿** — 將自包含的 Markdown 計劃檔案寫入 `plans/`。每個步驟包括 context 簡報、任務清單、驗證命令和退出標準——讓全新的 agent 無需閱讀前面步驟即可執行任何步驟。
4. **審查** — 將對抗性審查委託給最強模型子 agent（如 Opus），針對清單和反模式目錄進行審查。在最終確定前修復所有關鍵發現。
5. **登記** — 儲存計劃、更新記憶體索引，並向用戶呈現步驟數和並行性摘要。

Blueprint 自動偵測 git/gh 可用性。有 git + GitHub CLI 時，生成完整的分支/PR/CI 工作流計劃。沒有時，切換到直接模式（就地編輯，無分支）。

## 範例

### 基本使用

```
/blueprint myapp "將資料庫遷移到 PostgreSQL"
```

生成 `plans/myapp-migrate-database-to-postgresql.md`，包含以下步驟：
- 步驟 1：添加 PostgreSQL driver 和連線 config
- 步驟 2：為每個資料表建立遷移腳本
- 步驟 3：更新 repository 層以使用新的 driver
- 步驟 4：針對 PostgreSQL 添加整合測試
- 步驟 5：移除舊的資料庫程式碼和 config

### 多 agent 專案

```
/blueprint chatbot "將 LLM providers 提取到 plugin 系統"
```

生成一個盡可能並行步驟的計劃（例如，「實作 Anthropic plugin」和「實作 OpenAI plugin」在 plugin 介面步驟完成後並行執行），模型層級分配（介面設計步驟用最強模型，實作用預設模型），以及每個步驟後驗證的不變量（例如，「所有現有測試通過」、「核心中沒有 provider 匯入」）。

## 主要功能

- **冷啟動執行** — 每個步驟包括自包含的 context 簡報。不需要先前的 context。
- **對抗性審查關卡** — 每個計劃由最強模型子 agent 針對涵蓋完整性、依賴正確性和反模式偵測的清單進行審查。
- **分支/PR/CI 工作流** — 內建於每個步驟。在沒有 git/gh 時優雅降級到直接模式。
- **並行步驟偵測** — 依賴圖識別沒有共享檔案或輸出依賴的步驟。
- **計劃變更協議** — 步驟可以拆分、插入、跳過、重新排序或放棄，帶有正式協議和審計追蹤。
- **零執行風險** — 純 Markdown skill。整個 repository 只包含 `.md` 檔案——沒有 hooks、shell 腳本、可執行程式碼、`package.json` 或建置步驟。安裝或調用時不會執行任何內容，除了 Claude Code 的原生 Markdown skill 載入器。

## 安裝

此 skill 隨 Everything Claude Code 一起提供。安裝 ECC 後無需單獨安裝。

### 完整 ECC 安裝

如果你在 ECC repository 的 checkout 中工作，用以下命令驗證 skill 是否存在：

```bash
test -f skills/blueprint/SKILL.md
```

若要稍後更新，在更新前審查 ECC diff：

```bash
cd /path/to/everything-claude-code
git fetch origin main
git log --oneline HEAD..origin/main       # 更新前審查新提交
git checkout <reviewed-full-sha>          # 固定到特定審查過的 commit
```

### 獨立 vendor 安裝

如果你在完整 ECC 安裝之外單獨 vendor 此 skill，從 ECC repository 將審查過的檔案複製到 `~/.claude/skills/blueprint/SKILL.md`。Vendor 的副本沒有 git remote，所以通過從審查過的 ECC commit 重新複製檔案來更新，而不是執行 `git pull`。

## 要求

- Claude Code（用於 `/blueprint` slash command）
- Git + GitHub CLI（可選——啟用完整的分支/PR/CI 工作流；Blueprint 偵測到缺少時自動切換到直接模式）

## 來源

靈感來自 antbotlab/blueprint——上游專案和參考設計。

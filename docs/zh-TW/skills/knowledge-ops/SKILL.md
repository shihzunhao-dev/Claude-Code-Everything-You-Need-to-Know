---
name: knowledge-ops
description: 跨多個儲存層（本地檔案、MCP memory、向量存儲、Git repo）的知識庫管理、擷取、同步和檢索。當使用者想要儲存、整理、同步、去重或搜尋其知識系統時使用。
origin: ECC
---

# 知識操作

管理多層知識系統，用於跨多個存儲擷取、整理、同步和檢索知識。

偏好即時工作區模型：
- 程式碼工作在真實的已複製 repo 中
- 活躍執行上下文在 GitHub、Linear 和 repo 本地的 working-context 檔案中
- 較廣泛的面向人的筆記可放在非 repo 的 context/archive 資料夾
- 持久的跨機器記憶屬於知識庫，而非影子 repo 工作區

## 啟用時機

- 使用者想要將資訊儲存到知識庫
- 將文件、對話或資料擷取到結構化存儲
- 跨系統同步知識（本地檔案、MCP memory、Supabase、Git repo）
- 去重或整理現有知識
- 使用者說「save this to KB」、「sync knowledge」、「what do I know about X」、「ingest this」、「update the knowledge base」
- 任何超出簡單記憶回憶的知識管理任務

## 知識架構

### 第 1 層：活躍執行真相
- **來源：** GitHub issue、PR、討論、release note、Linear issue/projects/docs
- **用於：** 工作的當前運作狀態
- **規則：** 若某事影響活躍的工程計畫、路線圖、推出或發布，優先放在這裡

### 第 2 層：Claude Code Memory（快速存取）
- **路徑：** `~/.claude/projects/*/memory/`
- **格式：** 帶有 frontmatter 的 Markdown 檔案
- **類型：** 使用者偏好、回饋、專案上下文、參考資料
- **用於：** 跨對話持久的快速存取上下文
- **Session 開始時自動載入**

### 第 3 層：MCP Memory Server（結構化知識圖）
- **存取：** MCP memory 工具（create_entities、create_relations、add_observations、search_nodes）
- **用於：** 跨所有已儲存記憶的語義搜尋、關係映射
- **具有可查詢圖結構的跨 session 持久性**

### 第 4 層：知識庫 repo / 持久文件存儲
- **用於：** 精選的持久筆記、session 匯出、合成研究、operator memory、長篇文件
- **規則：** 這是跨機器上下文的首選持久存儲，當內容不是 repo 擁有的程式碼時

### 第 5 層：外部資料存儲（Supabase、PostgreSQL 等）
- **用於：** 結構化資料、大型文件存儲、全文搜尋
- **適合：** 對 memory 檔案來說太大的文件、需要 SQL 查詢的資料

### 第 6 層：本地 context/archive 資料夾
- **用於：** 面向人的筆記、已封存的計畫、本地媒體整理、臨時非程式碼文件
- **規則：** 可寫入以儲存資訊，但不是影子程式碼工作區
- **不用於：** 活躍的程式碼變更或應存在於上游的 repo 真相

## 擷取工作流程

當需要捕獲新知識時：

### 1. 分類
這是什麼類型的知識？
- 業務決策 -> memory 檔案（專案類型）+ MCP memory
- 活躍路線圖 / 發布 / 實作狀態 -> 首先 GitHub + Linear
- 個人偏好 -> memory 檔案（使用者/回饋類型）
- 參考資訊 -> memory 檔案（參考類型）+ MCP memory
- 大型文件 -> 外部資料存儲 + memory 中的摘要
- 對話/session -> 知識庫 repo + memory 中的短摘要

### 2. 去重
檢查此知識是否已存在：
- 搜尋 memory 檔案中的現有條目
- 用相關詞查詢 MCP memory
- 在建立另一個本地筆記前，檢查 GitHub 或 Linear 中是否已存在資訊
- 不要建立重複。改為更新現有條目。

### 3. 儲存
寫入適當的層：
- 始終更新 Claude Code memory 以便快速存取
- 使用 MCP memory 進行語義可搜尋性和關係映射
- 當資訊改變即時專案真相時，先更新 GitHub / Linear
- 為持久的長篇新增提交到知識庫 repo

### 4. 索引
更新任何相關的索引或摘要檔案。

## 同步操作

### 對話同步
定期將對話歷史同步到知識庫：
- 來源：Claude session 檔案、Codex session、其他 agent session
- 目的地：知識庫 repo
- 產生 session 索引以便快速瀏覽
- Commit 並推送

### 工作區狀態同步
將重要的工作區設定和腳本鏡像到知識庫：
- 產生目錄圖
- 提交前刪改敏感 config
- 追蹤隨時間的變化
- 不要將知識庫或 archive 資料夾當作即時程式碼工作區

### GitHub / Linear 同步
當資訊影響活躍執行時：
- 更新相關的 GitHub issue、PR、討論、release note 或路線圖討論串
- 當工作需要持久規劃上下文時，將支援文件附加到 Linear
- 只有在仍能增加價值時，才事後在本地鏡像筆記

### 跨來源知識同步
從多個來源彙集知識到一個地方：
- Claude/ChatGPT/Grok 對話匯出
- 瀏覽器書籤
- GitHub 活動事件
- 撰寫狀態摘要，commit 並推送

## Memory 模式

```
# 短期：當前 session 上下文
使用 TodoWrite 進行 session 內任務追蹤

# 中期：專案 memory 檔案
寫入 ~/.claude/projects/*/memory/ 以跨 session 回憶

# 長期：GitHub / Linear / KB
將活躍執行真相放在 GitHub + Linear
將持久合成上下文放在知識庫 repo

# 語義層：MCP 知識圖
使用 mcp__memory__create_entities 儲存永久結構化資料
使用 mcp__memory__create_relations 進行關係映射
使用 mcp__memory__add_observations 新增已知實體的新事實
使用 mcp__memory__search_nodes 尋找現有知識
```

## 最佳實踐

- 保持 memory 檔案簡潔。封存舊資料而非讓檔案無限增長。
- 在所有知識檔案上使用 frontmatter（YAML）作為元資料。
- 儲存前去重。先搜尋，再建立或更新。
- 每個事實集偏好一個標準位置。避免跨本地筆記、repo 檔案和追蹤文件的平行副本。
- 提交到 Git 前刪改敏感資訊（API 金鑰、密碼）。
- 對知識檔案使用一致的命名慣例（lowercase-kebab-case）。
- 為條目加上主題/分類 tag 以便更容易檢索。

## 品質把關

完成任何知識操作前：
- 未建立重複條目
- 任何 Git 追蹤的檔案中的敏感資料已刪改
- 索引和摘要已更新
- 為資料類型選擇了適當的儲存層
- 在相關處新增了交叉參考

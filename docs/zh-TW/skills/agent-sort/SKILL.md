---
name: agent-sort
description: 通過使用平行存放庫感知審查，將 skill、命令、規則、hook 和額外項目分類到 DAILY 和 LIBRARY 桶中，為特定存放庫建立有證據支撐的 ECC 安裝計劃。當 ECC 應該修剪為專案實際需要的內容而不是載入完整套件時使用。
origin: ECC
---

# Agent Sort

當存放庫需要特定於專案的 ECC 介面而不是預設的完整安裝時，使用此 skill。

目標不是猜測什麼「感覺有用」。目標是用實際程式碼庫的證據對 ECC 組件進行分類。

## 何時使用

- 專案只需要 ECC 的一個子集，完整安裝太嘈雜
- 存放庫的技術棧很清楚，但沒有人想要逐一手動整理 skill
- 團隊想要有 grep 證據支撐的可重複安裝決策，而不是意見
- 你需要分離始終載入的日常工作流程介面和可搜索的庫/參考介面
- 存放庫已偏移到錯誤的語言、規則或 hook 集，需要清理

## 不可談判的規則

- 以當前存放庫作為真理來源，而非通用偏好
- 每個 DAILY 決策必須引用具體的存放庫證據
- LIBRARY 不意味著「刪除」；它意味著「保持可訪問但預設不載入」
- 不要安裝當前存放庫無法使用的 hook、規則或腳本
- 優先使用 ECC 原生介面；不要引入第二個安裝系統

## 輸出物

按順序產生這些產物：

1. DAILY 清單
2. LIBRARY 清單
3. 安裝計劃
4. 驗證報告
5. 可選的 `skill-library` 路由器（如果專案需要）

## 分類模型

只使用兩個桶：

- `DAILY`
  - 應在此存放庫的每個會話中載入
  - 與存放庫的語言、框架、工作流程或操作介面強匹配
- `LIBRARY`
  - 有用但不值得預設載入
  - 應通過搜索、路由器 skill 或選擇性手動使用保持可訪問

## 證據來源

在進行任何分類之前使用存放庫本地證據：

- 檔案副檔名
- 套件管理器和 lockfile
- 框架 config
- CI 和 hook config
- 建置/測試腳本
- import 和依賴清單
- 明確描述技術棧的存放庫文件

有用的命令包括：

```bash
rg --files
rg -n "typescript|react|next|supabase|django|spring|flutter|swift"
cat package.json
cat pyproject.toml
cat Cargo.toml
cat pubspec.yaml
cat go.mod
```

## 平行審查階段

如果可用平行子 agent，將審查分為以下幾個階段：

1. Agents
   - 分類 `agents/*`
2. Skills
   - 分類 `skills/*`
3. Commands
   - 分類 `commands/*`
4. Rules
   - 分類 `rules/*`
5. Hooks 和腳本
   - 分類 hook 介面、MCP 健康檢查、輔助腳本和 OS 相容性
6. 額外項目
   - 分類 context、範例、MCP config、模板和指引文件

如果子 agent 不可用，則依序執行相同的階段。

## 核心工作流程

### 1. 讀取存放庫

在分類任何內容之前確立真實的技術棧：

- 使用的語言
- 使用的框架
- 主要套件管理器
- 測試技術棧
- Lint/格式化技術棧
- 部署/執行時介面
- 已存在的操作者整合

### 2. 建立證據表

對每個候選介面，記錄：

- 組件路徑
- 組件類型
- 建議的桶
- 存放庫證據
- 簡短理由

使用此格式：

```text
skills/frontend-patterns | skill | DAILY | 84 .tsx files, next.config.ts present | core frontend stack
skills/django-patterns   | skill | LIBRARY | no .py files, no pyproject.toml       | not active in this repo
rules/typescript/*       | rules | DAILY | package.json + tsconfig.json            | active TS repo
rules/python/*           | rules | LIBRARY | zero Python source files             | keep accessible only
```

### 3. 決定 DAILY vs LIBRARY

當以下情況時提升至 `DAILY`：

- 存放庫明確使用匹配的技術棧
- 組件足夠通用，可在每個會話中提供幫助
- 存放庫已依賴相應的執行時或工作流程

當以下情況時降級至 `LIBRARY`：

- 組件不在技術棧中
- 存放庫以後可能需要它，但不是每天
- 它增加 context 開銷而沒有即時相關性

### 4. 建立安裝計劃

將分類轉化為動作：

- DAILY skill → 安裝或保留在 `.claude/skills/`
- DAILY 命令 → 僅在仍然有用時保留為明確的 shim
- DAILY 規則 → 只安裝匹配的語言集
- DAILY hook/腳本 → 只保留相容的
- LIBRARY 介面 → 通過搜索或 `skill-library` 保持可訪問

如果存放庫已使用選擇性安裝，則更新該計劃而不是建立另一個系統。

### 5. 建立可選的庫路由器

如果專案想要可搜索的庫介面，建立：

- `.claude/skills/skill-library/SKILL.md`

該路由器應包含：

- DAILY vs LIBRARY 的簡短說明
- 分組的觸發關鍵字
- 庫參考所在的位置

不要在路由器內重複每個 skill 的主體。

### 6. 驗證結果

應用計劃後，驗證：

- 每個 DAILY 檔案都存在於預期位置
- 陳舊的語言規則沒有保持活躍
- 不相容的 hook 沒有被安裝
- 結果安裝實際上與存放庫技術棧匹配

回傳一個包含以下內容的緊湊報告：

- DAILY 數量
- LIBRARY 數量
- 刪除的陳舊介面
- 未解決的問題

## 交接

如果下一步是互動式安裝或修復，交接給：

- `configure-ecc`

如果下一步是重疊清理或目錄審查，交接給：

- `skill-stocktake`

如果下一步是更廣泛的 context 修剪，交接給：

- `strategic-compact`

## 輸出格式

按以下順序回傳結果：

```text
STACK
- language/framework/runtime summary

DAILY
- always-loaded items with evidence

LIBRARY
- searchable/reference items with evidence

INSTALL PLAN
- what should be installed, removed, or routed

VERIFICATION
- checks run and remaining gaps
```

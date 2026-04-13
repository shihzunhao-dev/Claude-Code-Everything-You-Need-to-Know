---
name: search-first
description: 先研究後編碼的工作流程。在撰寫自訂程式碼之前，先搜尋現有工具、函式庫和模式。呼叫 researcher agent。
origin: ECC
---

# /search-first — 先研究再編碼

系統化「先搜尋現有解決方案再實作」的工作流程。

## 觸發時機

以下情況使用此 skill：
- 開始一個可能有現有解決方案的新功能
- 新增依賴或整合
- 使用者說「add X functionality」而你正要寫程式碼
- 建立新的 utility、helper 或抽象之前

## 工作流程

```
┌─────────────────────────────────────────────┐
│  1. 需求分析                                │
│     定義需要什麼功能                         │
│     識別語言/框架限制                        │
├─────────────────────────────────────────────┤
│  2. 並行搜尋（researcher agent）            │
│     npm/PyPI | MCP/Skills | GitHub/Web      │
├─────────────────────────────────────────────┤
│  3. 評估                                    │
│     評分候選項（功能、維護性、              │
│     社群、文件、授權、依賴）                 │
├─────────────────────────────────────────────┤
│  4. 決策                                    │
│     直接採用 | 擴展/包裝 | 自訂建置        │
├─────────────────────────────────────────────┤
│  5. 實作                                    │
│     安裝套件 / 設定 MCP /                   │
│     撰寫最少自訂程式碼                      │
└─────────────────────────────────────────────┘
```

## 決策矩陣

| 訊號 | 操作 |
|------|------|
| 完全匹配、維護良好、MIT/Apache | **採用**——直接安裝使用 |
| 部分匹配、良好基礎 | **擴展**——安裝 + 撰寫薄包裝層 |
| 多個弱匹配 | **組合**——結合 2-3 個小套件 |
| 找不到合適的 | **建置**——撰寫自訂，但基於研究 |

## 使用方式

### 快速模式（內聯）

在撰寫 utility 或新增功能之前，在腦中執行：

0. 這在 repo 中已存在嗎？先用 `rg` 搜尋相關模組/測試
1. 這是個常見問題嗎？搜尋 npm/PyPI
2. 有 MCP 可以做到嗎？檢查 `~/.claude/settings.json` 並搜尋
3. 有此 skill 嗎？檢查 `~/.claude/skills/`
4. 有 GitHub 實作/模板嗎？在撰寫全新程式碼之前搜尋有維護的 OSS

### 完整模式（agent）

對於非微不足道的功能，啟動 researcher agent：

```
Task(subagent_type="general-purpose", prompt="
  Research existing tools for: [DESCRIPTION]
  Language/framework: [LANG]
  Constraints: [ANY]

  Search: npm/PyPI, MCP servers, Claude Code skills, GitHub
  Return: Structured comparison with recommendation
")
```

## 各類別搜尋捷徑

### 開發工具
- Linting → `eslint`, `ruff`, `textlint`, `markdownlint`
- 格式化 → `prettier`, `black`, `gofmt`
- 測試 → `jest`, `pytest`, `go test`
- Pre-commit → `husky`, `lint-staged`, `pre-commit`

### AI/LLM 整合
- Claude SDK → Context7 取得最新文件
- Prompt 管理 → 檢查 MCP server
- 文件處理 → `unstructured`, `pdfplumber`, `mammoth`

### 資料與 API
- HTTP client → `httpx`（Python）、`ky`/`got`（Node）
- 驗證 → `zod`（TS）、`pydantic`（Python）
- 資料庫 → 先檢查 MCP server

## 整合點

### 與 planner agent
planner 應在架構審查前呼叫 researcher：
- Researcher 識別可用工具
- Planner 將其納入實作計畫
- 避免在計畫中「重複造輪子」

### 與 architect agent
architect 應諮詢 researcher 以了解：
- 技術棧決策
- 整合模式發現
- 現有參考架構

## 範例

### 範例 1：「Add dead link checking」
```
需求：檢查 markdown 檔案中的失效連結
搜尋：npm "markdown dead link checker"
找到：textlint-rule-no-dead-link（評分：9/10）
操作：採用——npm install textlint-rule-no-dead-link
結果：零自訂程式碼，經過驗證的解決方案
```

### 範例 2：「Add HTTP client wrapper」
```
需求：具有重試和逾時處理的彈性 HTTP client
搜尋：npm "http client retry"
找到：got（Node）含 retry plugin、httpx（Python）含內建重試
操作：採用——直接使用 got/httpx 含重試設定
結果：零自訂程式碼，已驗證的函式庫
```

## 反模式

- **直接跳到程式碼**：在不檢查是否存在的情況下撰寫 utility
- **忽略 MCP**：不檢查 MCP server 是否已提供該功能
- **過度自訂**：將函式庫包裝得失去其優點
- **依賴膨脹**：為一個小功能安裝大型套件

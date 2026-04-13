---
name: exa-search
description: 透過 Exa MCP 進行神經搜尋。當用戶需要使用語義搜尋在網路上查找相關內容、文章或資源時使用。
origin: ECC
---

# Exa Search

## 何時使用

- 查找語義相關的網頁內容（不只是精確關鍵字匹配）
- 發現有影響力的文章、部落格或研究
- 搜尋特定網域或網站的內容
- 查找類似某個已知來源的資源
- 進行主題探索與內容發現

## Exa vs 傳統搜尋

| 特性 | Exa（神經搜尋） | 傳統關鍵字搜尋 |
|------|---------------|--------------|
| 語義理解 | 優秀 | 有限 |
| 精確術語匹配 | 一般 | 優秀 |
| 內容相似度 | 優秀 | 有限 |
| 即時索引 | 一般 | 優秀 |

## 工具使用

### 基本搜尋

```
exa_search:
  query: "machine learning model deployment best practices"
  num_results: 10
  use_autoprompt: true
```

### 進階搜尋選項

```
exa_search:
  query: "your search query"
  num_results: 10          # 返回結果數量（1-100）
  use_autoprompt: true     # 讓 Exa 優化查詢
  type: "neural"           # "neural"（語義）或 "keyword"（關鍵字）
  include_domains:          # 限制特定網域
    - "github.com"
    - "arxiv.org"
  exclude_domains:          # 排除特定網域
    - "pinterest.com"
  start_published_date: "2024-01-01"  # 過濾日期
  end_published_date: "2024-12-31"
```

### 取得完整內容

```
exa_get_contents:
  ids:                     # 從搜尋結果中取得的 ID
    - "id1"
    - "id2"
  text: true               # 取得文字內容
  highlights: true         # 取得相關摘錄
```

### 查找相似內容

```
exa_find_similar:
  url: "https://example.com/article"  # 找類似此 URL 的內容
  num_results: 5
  exclude_source_domain: true
```

## 有效的查詢策略

### 神經搜尋查詢（type: neural）

使用自然語言描述你要找的概念：
- "在 Kubernetes 上部署機器學習模型的最佳實踐"
- "Rust 相比 Go 在系統程式設計的優勢"
- "解釋 attention mechanism 在 transformer 架構中的作用"

### 關鍵字搜尋查詢（type: keyword）

使用精確術語：
- `"React Server Components" tutorial 2024`
- `claude API rate limiting error handling`
- `PostgreSQL JSONB indexing performance`

### 使用 use_autoprompt

啟用 `use_autoprompt: true` 讓 Exa 重新表述你的查詢以獲得更好的結果。對於不確定如何措辭的搜尋特別有用。

## 工作流程整合

### 研究工作流程

```
1. exa_search — 廣泛探索主題
2. 審查標題與摘要，找出最相關的來源
3. exa_get_contents — 深入讀取最有前途的結果
4. 若需要更多，使用 exa_find_similar 從好文章出發找更多
```

### 驗證工作流程

```
1. 識別需要驗證的具體主張
2. exa_search — 使用關鍵字搜尋找到一手來源
3. include_domains 限縮到可信來源（arxiv.org、官方文件）
4. exa_get_contents — 取得完整原文以確認細節
```

## 注意事項

- Exa 索引並非即時，對於剛發布的內容可能找不到
- 神經搜尋適合探索，關鍵字搜尋適合精確查找
- 結合 Exa 搜尋與 Firecrawl 抓取可獲得最佳結果
- 對搜尋結果的可信度持批判態度，驗證來源

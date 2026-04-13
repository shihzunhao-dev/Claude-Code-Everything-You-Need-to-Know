---
name: documentation-lookup
description: 透過 Context7 MCP 取得即時函式庫文件。當用戶需要查詢特定函式庫、框架或工具的最新 API 文件、使用範例或設定選項時使用。
origin: ECC
---

# Documentation Lookup

## 何時使用

- 查詢特定函式庫或框架的 API 文件
- 確認函式簽名、參數或回傳類型
- 查找使用範例或最佳實踐
- 驗證版本特定的行為差異
- 探索函式庫功能以評估適用性

## 工具：Context7 MCP

Context7 提供即時、版本準確的文件存取，直接從官方來源提取。

### 基本使用

```
# 步驟 1：解析函式庫 ID
resolve-library-id: "react"
→ 返回：/facebook/react

# 步驟 2：取得文件
get-library-docs:
  libraryId: "/facebook/react"
  topic: "hooks"
  tokens: 5000
```

### 支援的函式庫範例

| 函式庫 | 查詢方式 |
|--------|---------|
| React | `resolve-library-id: "react"` |
| Next.js | `resolve-library-id: "next.js"` |
| Tailwind CSS | `resolve-library-id: "tailwindcss"` |
| Prisma | `resolve-library-id: "prisma"` |
| FastAPI | `resolve-library-id: "fastapi"` |
| Django | `resolve-library-id: "django"` |

## 工作流程

### 1. 識別需要查詢的函式庫

確定：
- 函式庫名稱（如 `react`、`express`、`sqlalchemy`）
- 要查詢的具體主題或功能
- 是否需要特定版本的文件

### 2. 解析函式庫識別碼

```
resolve-library-id: "{library-name}"
```

若返回多個結果，選擇最相關的（通常是官方套件，非 fork）。

### 3. 取得相關文件

```
get-library-docs:
  libraryId: "{resolved-id}"
  topic: "{specific-topic}"
  tokens: 5000  # 根據需要調整
```

**topic 範例：**
- `"authentication"` — 認證流程
- `"middleware"` — 中介軟體設定
- `"testing"` — 測試工具
- `"hooks"` — React hooks
- `"migration"` — 資料庫遷移

### 4. 整合文件資訊

取得文件後：
- 確認 API 簽名與目前使用方式是否匹配
- 注意棄用警告
- 提取相關程式碼範例
- 確認版本相容性

## 最佳實踐

### 查詢策略

**明確具體：** 使用 `"useState hook"` 而非 `"hooks"`  
**版本感知：** 提及版本號可幫助過濾相關內容  
**迭代查詢：** 從廣泛的主題開始，然後縮小範圍

### 何時不使用 Context7

- 內部或私有函式庫（Context7 只索引公開函式庫）
- 極新發布的版本（索引可能有延遲）
- 非常冷門的函式庫（可能未被索引）

替代方案：直接使用 firecrawl 抓取官方文件網站。

## 輸出格式

查詢後，提供：

```
函式庫：{名稱} v{版本}
來源：{Context7 解析的 ID}

相關 API：
{從文件中擷取的 API 說明}

使用範例：
{程式碼範例}

注意事項：
{棄用警告、版本差異、重要說明}
```

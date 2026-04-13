---
name: api-connector-builder
description: 通過精確匹配目標存放庫的現有整合模式來建立新的 API connector 或 provider。當需要在不發明第二個架構的情況下添加一個整合時使用。
origin: ECC direct-port adaptation
version: "1.0.0"
---

# API Connector 建構器

當工作是添加存放庫原生整合介面，而不僅僅是通用 HTTP 客戶端時使用。

重點是匹配宿主存放庫的模式：

- connector 佈局
- config schema
- 身份驗證模型
- 錯誤處理
- 測試風格
- 注冊/發現連線

## 何時使用

- 「為這個專案建立一個 Jira connector」
- 「按照現有模式添加一個 Slack provider」
- 「為這個 API 建立一個新整合」
- 「建立一個匹配存放庫 connector 風格的 plugin」

## 護欄

- 當存放庫已有一個時，不要發明新的整合架構
- 不要僅從廠商文件開始；先從現有的存放庫內 connector 開始
- 如果存放庫期望注冊連線、測試和文件，不要在傳輸程式碼處停止
- 如果存放庫有更新的當前模式，不要複製舊的 connector

## 工作流程

### 1. 學習慣例風格

檢查至少 2 個現有的 connector/provider 並映射：

- 檔案佈局
- 抽象邊界
- config 模型
- 重試/分頁慣例
- 注冊 hook
- 測試固定裝置和命名

### 2. 縮小目標整合範圍

只定義存放庫實際需要的介面：

- 身份驗證流程
- 關鍵實體
- 核心讀/寫操作
- 分頁和速率限制
- Webhook 或輪詢模型

### 3. 在存放庫原生層中建立

典型的分片：

- config/schema
- 客戶端/傳輸
- 映射層
- connector/provider 入口點
- 注冊
- 測試

### 4. 對比來源模式驗證

新的 connector 在程式碼庫中應該看起來很自然，而不是從不同的生態系統匯入的。

## 參考結構

### Provider 風格

```text
providers/
  existing_provider/
    __init__.py
    provider.py
    config.py
```

### Connector 風格

```text
integrations/
  existing/
    client.py
    models.py
    connector.py
```

### TypeScript plugin 風格

```text
src/integrations/
  existing/
    index.ts
    client.ts
    types.ts
    test.ts
```

## 品質清單

- [ ] 匹配現有的存放庫內整合模式
- [ ] 存在 config 驗證
- [ ] 身份驗證和錯誤處理是明確的
- [ ] 分頁/重試行為遵循存放庫規範
- [ ] 注冊/發現連線完整
- [ ] 測試反映宿主存放庫的風格
- [ ] 如果存放庫預期，文件/範例已更新

## 相關 Skill

- `backend-patterns`
- `mcp-server-patterns`
- `github-ops`

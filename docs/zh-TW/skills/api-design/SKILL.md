---
name: api-design
description: REST API 設計模式，包括資源命名、狀態碼、分頁、過濾、錯誤回應、版本控制和速率限制，適用於生產 API。
origin: ECC
---

# API 設計模式

設計一致且對開發者友好的 REST API 的慣例和最佳實踐。

## 何時啟用

- 設計新的 API endpoint
- 審查現有的 API 契約
- 添加分頁、過濾或排序
- 為 API 實作錯誤處理
- 規劃 API 版本控制策略
- 建立面向公眾或合作夥伴的 API

## 資源設計

### URL 結構

```
# 資源是名詞，複數，小寫，kebab-case
GET    /api/v1/users
GET    /api/v1/users/:id
POST   /api/v1/users
PUT    /api/v1/users/:id
PATCH  /api/v1/users/:id
DELETE /api/v1/users/:id

# 關係的子資源
GET    /api/v1/users/:id/orders
POST   /api/v1/users/:id/orders

# 不映射到 CRUD 的動作（謹慎使用動詞）
POST   /api/v1/orders/:id/cancel
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
```

### 命名規則

```
# 良好
/api/v1/team-members          # kebab-case 用於多詞資源
/api/v1/orders?status=active  # query 參數用於過濾
/api/v1/users/123/orders      # 嵌套資源用於所有權

# 不良
/api/v1/getUsers              # URL 中有動詞
/api/v1/user                  # 單數（使用複數）
/api/v1/team_members          # URL 中使用 snake_case
/api/v1/users/123/getOrders   # 嵌套資源中有動詞
```

## HTTP 方法和狀態碼

### 方法語義

| 方法 | 冪等 | 安全 | 用途 |
|--------|-----------|------|---------|
| GET | 是 | 是 | 取得資源 |
| POST | 否 | 否 | 建立資源、觸發動作 |
| PUT | 是 | 否 | 完整替換資源 |
| PATCH | 否* | 否 | 部分更新資源 |
| DELETE | 是 | 否 | 刪除資源 |

*PATCH 可以通過適當的實作實現冪等

### 狀態碼參考

```
# 成功
200 OK                    — GET, PUT, PATCH（有回應本體）
201 Created               — POST（包含 Location 標頭）
204 No Content            — DELETE, PUT（無回應本體）

# 客戶端錯誤
400 Bad Request           — 驗證失敗、格式錯誤的 JSON
401 Unauthorized          — 缺少或無效的身份驗證
403 Forbidden             — 已驗證但未授權
404 Not Found             — 資源不存在
409 Conflict              — 重複條目、狀態衝突
422 Unprocessable Entity  — 語義無效（有效 JSON，資料錯誤）
429 Too Many Requests     — 超出速率限制

# 伺服器錯誤
500 Internal Server Error — 意外失敗（永遠不暴露詳情）
502 Bad Gateway           — 上游服務失敗
503 Service Unavailable   — 臨時過載，包含 Retry-After
```

### 常見錯誤

```
# 不良：所有情況都回傳 200
{ "status": 200, "success": false, "error": "Not found" }

# 良好：語義使用 HTTP 狀態碼
HTTP/1.1 404 Not Found
{ "error": { "code": "not_found", "message": "User not found" } }

# 不良：驗證錯誤回傳 500
# 良好：400 或 422 帶有欄位級詳情

# 不良：建立資源回傳 200
# 良好：回傳 201 帶有 Location 標頭
HTTP/1.1 201 Created
Location: /api/v1/users/abc-123
```

## 回應格式

### 成功回應

```json
{
  "data": {
    "id": "abc-123",
    "email": "alice@example.com",
    "name": "Alice",
    "created_at": "2025-01-15T10:30:00Z"
  }
}
```

### 集合回應（帶分頁）

```json
{
  "data": [
    { "id": "abc-123", "name": "Alice" },
    { "id": "def-456", "name": "Bob" }
  ],
  "meta": {
    "total": 142,
    "page": 1,
    "per_page": 20,
    "total_pages": 8
  },
  "links": {
    "self": "/api/v1/users?page=1&per_page=20",
    "next": "/api/v1/users?page=2&per_page=20",
    "last": "/api/v1/users?page=8&per_page=20"
  }
}
```

### 錯誤回應

```json
{
  "error": {
    "code": "validation_error",
    "message": "Request validation failed",
    "details": [
      {
        "field": "email",
        "message": "Must be a valid email address",
        "code": "invalid_format"
      },
      {
        "field": "age",
        "message": "Must be between 0 and 150",
        "code": "out_of_range"
      }
    ]
  }
}
```

## 分頁

### 基於偏移（簡單）

```
GET /api/v1/users?page=2&per_page=20

# 實作
SELECT * FROM users
ORDER BY created_at DESC
LIMIT 20 OFFSET 20;
```

**優點：** 易於實作，支援「跳到第 N 頁」
**缺點：** 大偏移時很慢（OFFSET 100000），並行插入時不一致

### 基於游標（可擴展）

```
GET /api/v1/users?cursor=eyJpZCI6MTIzfQ&limit=20

# 實作
SELECT * FROM users
WHERE id > :cursor_id
ORDER BY id ASC
LIMIT 21;  -- 多取一個以確定是否有下一頁
```

```json
{
  "data": [...],
  "meta": {
    "has_next": true,
    "next_cursor": "eyJpZCI6MTQzfQ"
  }
}
```

**優點：** 無論位置如何性能一致，並行插入時穩定
**缺點：** 無法跳到任意頁面，游標是不透明的

### 何時使用哪種

| 使用案例 | 分頁類型 |
|----------|----------------|
| 管理後台、小資料集（<10K）| 偏移 |
| 無限滾動、feed、大資料集 | 游標 |
| 公開 API | 游標（預設）帶偏移（可選）|
| 搜索結果 | 偏移（使用者期望頁碼）|

## 過濾、排序和搜索

### 過濾

```
# 簡單等式
GET /api/v1/orders?status=active&customer_id=abc-123

# 比較運算符（使用括號表示法）
GET /api/v1/products?price[gte]=10&price[lte]=100
GET /api/v1/orders?created_at[after]=2025-01-01

# 多個值（逗號分隔）
GET /api/v1/products?category=electronics,clothing

# 嵌套欄位（點表示法）
GET /api/v1/orders?customer.country=US
```

### 排序

```
# 單個欄位（- 前綴表示降序）
GET /api/v1/products?sort=-created_at

# 多個欄位（逗號分隔）
GET /api/v1/products?sort=-featured,price,-created_at
```

### 全文搜索

```
# 搜索查詢參數
GET /api/v1/products?q=wireless+headphones

# 欄位特定搜索
GET /api/v1/users?email=alice
```

## 速率限制

### 標頭

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000

# 超出時
HTTP/1.1 429 Too Many Requests
Retry-After: 60
{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Rate limit exceeded. Try again in 60 seconds."
  }
}
```

### 速率限制層級

| 層級 | 限制 | 視窗 | 使用案例 |
|------|-------|--------|----------|
| 匿名 | 30/分鐘 | 每 IP | 公開 endpoint |
| 已驗證 | 100/分鐘 | 每用戶 | 標準 API 訪問 |
| 高級 | 1000/分鐘 | 每 API 金鑰 | 付費 API 計劃 |
| 內部 | 10000/分鐘 | 每服務 | 服務對服務 |

## 版本控制

### URL 路徑版本控制（推薦）

```
/api/v1/users
/api/v2/users
```

**優點：** 明確、易於路由、可快取
**缺點：** 版本之間 URL 變更

### 版本控制策略

```
1. 從 /api/v1/ 開始——在需要之前不要版本控制
2. 最多維護 2 個活躍版本（當前 + 前一個）
3. 棄用時間表：
   - 宣布棄用（公開 API 提前 6 個月通知）
   - 添加 Sunset 標頭：Sunset: Sat, 01 Jan 2026 00:00:00 GMT
   - 在 sunset 日期後回傳 410 Gone
4. 非破壞性變更不需要新版本：
   - 向回應添加新欄位
   - 添加新的可選查詢參數
   - 添加新 endpoint
5. 破壞性變更需要新版本：
   - 刪除或重新命名欄位
   - 更改欄位類型
   - 更改 URL 結構
   - 更改身份驗證方法
```

## API 設計清單

在發布新 endpoint 之前：

- [ ] 資源 URL 遵循命名慣例（複數、kebab-case、無動詞）
- [ ] 使用正確的 HTTP 方法（GET 讀取、POST 建立等）
- [ ] 回傳適當的狀態碼（不是所有都 200）
- [ ] 使用 schema 驗證輸入（Zod、Pydantic、Bean Validation）
- [ ] 錯誤回應遵循帶有 code 和 message 的標準格式
- [ ] 列表 endpoint 實作分頁（游標或偏移）
- [ ] 需要身份驗證（或明確標記為公開）
- [ ] 檢查授權（用戶只能訪問自己的資源）
- [ ] 設定了速率限制
- [ ] 回應不洩漏內部詳情（堆疊追蹤、SQL 錯誤）
- [ ] 與現有 endpoint 命名一致（camelCase vs snake_case）
- [ ] 已記錄（OpenAPI/Swagger 規格已更新）

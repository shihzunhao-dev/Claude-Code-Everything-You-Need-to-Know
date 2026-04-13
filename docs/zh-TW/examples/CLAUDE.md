# 範例專案 CLAUDE.md

這是一個專案層級的 CLAUDE.md 範例檔案。請將此檔案放置於專案根目錄。

## 專案概覽

[專案的簡短說明——功能、技術棧]

## 重要規則

### 1. 程式碼組織

- 多個小檔案優於少量大檔案
- 高內聚，低耦合
- 每個檔案通常 200-400 行，最多 800 行
- 依功能/領域組織，而非依類型

### 2. 程式碼風格

- 程式碼、註解或文件中不使用 emoji
- 始終保持不可變性——不要修改物件或陣列
- 正式環境程式碼中不使用 console.log
- 使用 try/catch 進行適當的錯誤處理
- 以 Zod 或類似工具進行輸入驗證

### 3. 測試

- TDD：先寫測試
- 最低 80% 覆蓋率
- 工具函式的單元測試
- API 的整合測試
- 關鍵流程的 E2E 測試

### 4. 安全性

- 不使用硬編碼的 secrets
- 敏感資料使用環境變數
- 驗證所有使用者輸入
- 只使用參數化查詢
- 啟用 CSRF 保護

## 檔案結構

```
src/
|-- app/              # Next.js app router
|-- components/       # 可重用 UI 元件
|-- hooks/            # 自訂 React hooks
|-- lib/              # 工具函式庫
|-- types/            # TypeScript 型別定義
```

## 主要模式

### API 回應格式

```typescript
interface ApiResponse<T> {
  success: boolean
  data?: T
  error?: string
}
```

### 錯誤處理

```typescript
try {
  const result = await operation()
  return { success: true, data: result }
} catch (error) {
  console.error('Operation failed:', error)
  return { success: false, error: 'User-friendly message' }
}
```

## 環境變數

```bash
# 必填
DATABASE_URL=
API_KEY=

# 選填
DEBUG=false
```

## 可用指令

- `/tdd` - 測試驅動開發工作流程
- `/plan` - 建立實作計畫
- `/code-review` - 審查程式碼品質
- `/build-fix` - 修復 build 錯誤

## Git 工作流程

- Conventional commits：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- 永不直接 commit 到 main
- PR 需要審查
- 合併前所有測試必須通過

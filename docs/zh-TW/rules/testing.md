# 測試需求

## 最低測試覆蓋率：80%

測試類型（全部必要）：
1. **單元測試** - 個別函式、工具、元件
2. **整合測試** - API 端點、資料庫操作
3. **E2E 測試** - 關鍵使用者流程（框架依語言選擇）

## 測試驅動開發

強制工作流程：
1. 先撰寫測試（RED）
2. 執行測試 - 應該失敗
3. 撰寫最小實作（GREEN）
4. 執行測試 - 應該通過
5. 重構（IMPROVE）
6. 驗證覆蓋率（80%+）

## 測試失敗疑難排解

1. 使用 **tdd-guide** Agent
2. 檢查測試隔離
3. 驗證 mock 是否正確
4. 修復實作，而非測試（除非測試是錯的）

## Agent 支援

- **tdd-guide** - 主動用於新功能，強制先撰寫測試

## 測試結構（AAA 模式）

測試優先使用 Arrange-Act-Assert 結構：

```typescript
test('正確計算相似度', () => {
  // Arrange
  const vector1 = [1, 0, 0]
  const vector2 = [0, 1, 0]

  // Act
  const similarity = calculateCosineSimilarity(vector1, vector2)

  // Assert
  expect(similarity).toBe(0)
})
```

### 測試命名

使用能說明測試行為的描述性名稱：

```typescript
test('當沒有市場符合查詢時回傳空陣列', () => {})
test('當 API 金鑰缺失時拋出錯誤', () => {})
test('當 Redis 無法使用時退而使用子字串搜尋', () => {})
```

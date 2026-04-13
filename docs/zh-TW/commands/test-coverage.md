# 測試覆蓋率

分析測試覆蓋率、識別缺口，並產生缺少的測試以達到 80% 以上覆蓋率。

## 步驟 1：偵測測試框架

| 指示檔案 | 覆蓋率指令 |
|----------|-----------|
| `jest.config.*` 或 `package.json` jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / `pyproject.toml` pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| `pom.xml` 含 JaCoCo | `mvn test jacoco:report` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

## 步驟 2：分析覆蓋率報告

1. 執行覆蓋率指令
2. 解析輸出（JSON 摘要或終端機輸出）
3. 列出**低於 80% 覆蓋率**的檔案，按最差排序
4. 對每個覆蓋不足的檔案，識別：
   - 未測試的函式或方法
   - 缺少的分支覆蓋（if/else、switch、錯誤路徑）
   - 膨脹分母的無用程式碼

## 步驟 3：產生缺少的測試

對每個覆蓋不足的檔案，依此優先順序產生測試：

1. **正常流程** — 以有效輸入的核心功能
2. **錯誤處理** — 無效輸入、缺少資料、網路失敗
3. **邊界情況** — 空陣列、null/undefined、邊界值（0、-1、MAX_INT）
4. **分支覆蓋** — 每個 if/else、switch case、三元運算

### 測試產生規則

- 將測試置於原始碼旁：`foo.ts` → `foo.test.ts`（或專案慣例）
- 使用專案中現有的測試模式（import 風格、斷言函式庫、mock 方式）
- Mock 外部相依性（資料庫、API、檔案系統）
- 每個測試應獨立 — 測試之間不共享可變狀態
- 使用描述性名稱：`test_create_user_with_duplicate_email_returns_409`

## 步驟 4：驗證

1. 執行完整測試套件 — 所有測試必須通過
2. 重新執行覆蓋率 — 確認改善
3. 若仍低於 80%，對剩餘缺口重複步驟 3

## 步驟 5：報告

顯示前後比較：

```
覆蓋率報告
──────────────────────────────
檔案                      前    後
src/services/auth.ts      45%   88%
src/utils/validation.ts   32%   82%
──────────────────────────────
整體：                    67%   84%  PASS:
```

## 重點區域

- 具有複雜分支的函式（高循環複雜度）
- 錯誤處理器和 catch 區塊
- 整個程式碼庫中使用的工具函式
- API endpoint 處理器（request → response 流程）
- 邊界情況：null、undefined、空字串、空陣列、零、負數

# 更新程式碼地圖

分析程式碼庫結構並產生節省 token 的架構文件。

## 步驟 1：掃描專案結構

1. 識別專案類型（monorepo、單一應用程式、函式庫、微服務）
2. 找出所有原始碼目錄（src/、lib/、app/、packages/）
3. 對應進入點（main.ts、index.ts、app.py、main.go 等）

## 步驟 2：產生程式碼地圖

在 `docs/CODEMAPS/`（或 `.reports/codemaps/`）建立或更新程式碼地圖：

| 檔案 | 內容 |
|------|------|
| `architecture.md` | 高層次系統圖、服務邊界、資料流 |
| `backend.md` | API 路由、中介軟體鏈、service → repository 對應 |
| `frontend.md` | 頁面樹、元件層級、狀態管理流程 |
| `data.md` | 資料庫資料表、關聯、遷移歷史 |
| `dependencies.md` | 外部服務、第三方整合、共用函式庫 |

### 程式碼地圖格式

每個程式碼地圖應節省 token——針對 AI 上下文使用進行最佳化：

```markdown
# 後端架構

## 路由
POST /api/users → UserController.create → UserService.create → UserRepo.insert
GET  /api/users/:id → UserController.get → UserService.findById → UserRepo.findById

## 關鍵檔案
src/services/user.ts（商業邏輯，120 行）
src/repos/user.ts（資料庫存取，80 行）

## 相依性
- PostgreSQL（主要資料儲存）
- Redis（session cache、速率限制）
- Stripe（付款處理）
```

## 步驟 3：差異偵測

1. 若先前的程式碼地圖存在，計算差異百分比
2. 若變更 > 30%，顯示差異並在覆寫前請求使用者批准
3. 若變更 <= 30%，就地更新

## 步驟 4：新增中繼資料

為每個程式碼地圖新增新鮮度標頭：

```markdown
<!-- Generated: 2026-02-11 | Files scanned: 142 | Token estimate: ~800 -->
```

## 步驟 5：儲存分析報告

將摘要寫入 `.reports/codemap-diff.txt`：
- 自上次掃描以來新增/移除/修改的檔案
- 偵測到的新相依性
- 架構變更（新路由、新服務等）
- 90 天以上未更新的文件過期警告

## 提示

- 專注於**高層次結構**，而非實作細節
- 優先使用**檔案路徑和函式簽名**而非完整程式碼區塊
- 讓每個程式碼地圖保持在 **1000 token 以下**，以便高效載入上下文
- 使用 ASCII 圖示表示資料流，而非冗長的描述
- 在主要功能新增或重構工作階段後執行

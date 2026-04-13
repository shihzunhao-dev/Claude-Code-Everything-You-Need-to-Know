---
name: codebase-onboarding
description: 分析不熟悉的程式碼庫並生成帶架構映射、關鍵入口點、慣例和入門 CLAUDE.md 的結構化入職指南。在加入新專案或首次在 repo 中設定 Claude Code 時使用。
origin: ECC
---

# Codebase Onboarding

系統性地分析不熟悉的程式碼庫並產生結構化的入職指南。專為加入新專案或首次在現有 repo 中設定 Claude Code 的開發者設計。

## 何時使用

- 首次用 Claude Code 開啟專案
- 加入新團隊或 repository
- 用戶詢問「幫我理解這個程式碼庫」
- 用戶要求為專案生成 CLAUDE.md
- 用戶說「讓我入職」或「帶我看這個 repo」

## 運作方式

### 第一階段：偵察

在不讀取每個檔案的情況下收集關於專案的原始信號。並行執行這些檢查：

```
1. 套件清單偵測
   → package.json、go.mod、Cargo.toml、pyproject.toml、pom.xml、build.gradle、
     Gemfile、composer.json、mix.exs、pubspec.yaml

2. 框架指紋識別
   → next.config.*、nuxt.config.*、angular.json、vite.config.*、
     django settings、flask app factory、fastapi main、rails config

3. 入口點識別
   → main.*、index.*、app.*、server.*、cmd/、src/main/

4. 目錄結構快照
   → 目錄樹的前 2 層，忽略 node_modules、vendor、
     .git、dist、build、__pycache__、.next

5. Config 和工具偵測
   → .eslintrc*、.prettierrc*、tsconfig.json、Makefile、Dockerfile、
     docker-compose*、.github/workflows/、.env.example、CI configs

6. 測試結構偵測
   → tests/、test/、__tests__/、*_test.go、*.spec.ts、*.test.js、
     pytest.ini、jest.config.*、vitest.config.*
```

### 第二階段：架構映射

從偵察資料識別：

**技術棧**
- 語言和版本約束
- 框架和主要程式庫
- 資料庫和 ORM
- 建置工具和 bundler
- CI/CD 平台

**架構模式**
- Monolith、monorepo、微服務或 serverless
- 前端/後端分割或全端
- API 風格：REST、GraphQL、gRPC、tRPC

**關鍵目錄**
將頂層目錄映射到其用途：

<!-- React 專案範例——替換為偵測到的目錄 -->
```
src/components/  → React UI 元件
src/api/         → API 路由 handler
src/lib/         → 共享工具
src/db/          → 資料庫模型和遷移
tests/           → 測試套件
scripts/         → 建置和部署腳本
```

**資料流**
追蹤從入口到回應的一個請求：
- 請求在哪裡進入？（router、handler、controller）
- 如何驗證？（middleware、schema、guard）
- 業務邏輯在哪裡？（services、models、use cases）
- 如何到達資料庫？（ORM、原始查詢、repositories）

### 第三階段：慣例偵測

識別程式碼庫已遵循的模式：

**命名慣例**
- 檔案命名：kebab-case、camelCase、PascalCase、snake_case
- 元件/類別命名模式
- 測試檔案命名：`*.test.ts`、`*.spec.ts`、`*_test.go`

**程式碼模式**
- 錯誤處理風格：try/catch、Result 類型、錯誤碼
- 依賴注入或直接匯入
- 狀態管理方式
- 非同步模式：callbacks、promises、async/await、channels

**Git 慣例**
- 從最近分支推斷分支命名
- 從最近 commit 推斷 commit 訊息風格
- PR 工作流程（squash、merge、rebase）
- 如果 repo 沒有 commit 或只有淺歷史（如 `git clone --depth 1`），跳過此部分並注明「Git 歷史不可用或太淺無法偵測慣例」

### 第四階段：生成入職 Artifact

產生兩個輸出：

#### 輸出 1：入職指南

```markdown
# 入職指南：[專案名稱]

## 概覽
[2-3 句：此專案做什麼以及服務誰]

## 技術棧
<!-- Next.js 專案範例——替換為偵測到的技術棧 -->
| 層 | 技術 | 版本 |
|-------|-----------|---------|
| 語言 | TypeScript | 5.x |
| 框架 | Next.js | 14.x |
| 資料庫 | PostgreSQL | 16 |
| ORM | Prisma | 5.x |
| 測試 | Jest + Playwright | - |

## 架構
[元件如何連接的圖表或描述]

## 關鍵入口點
<!-- Next.js 專案範例——替換為偵測到的路徑 -->
- **API 路由**：`src/app/api/` — Next.js 路由 handler
- **UI 頁面**：`src/app/(dashboard)/` — 已認證頁面
- **資料庫**：`prisma/schema.prisma` — 資料模型真實來源
- **Config**：`next.config.ts` — 建置和執行時 config

## 目錄映射
[頂層目錄 → 用途映射]

## 請求生命週期
[追蹤從入口到回應的一個 API 請求]

## 慣例
- [檔案命名模式]
- [錯誤處理方式]
- [測試模式]
- [Git 工作流程]

## 常見任務
<!-- Node.js 專案範例——替換為偵測到的命令 -->
- **執行開發伺服器**：`npm run dev`
- **執行測試**：`npm test`
- **執行 linter**：`npm run lint`
- **資料庫遷移**：`npx prisma migrate dev`
- **建置生產版本**：`npm run build`

## 去哪裡找
<!-- Next.js 專案範例——替換為偵測到的路徑 -->
| 我想... | 看這裡... |
|--------------|-----------|
| 添加 API endpoint | `src/app/api/` |
| 添加 UI 頁面 | `src/app/(dashboard)/` |
| 添加資料表 | `prisma/schema.prisma` |
| 添加測試 | `tests/` 符合源路徑 |
| 更改建置 config | `next.config.ts` |
```

#### 輸出 2：入門 CLAUDE.md

根據偵測到的慣例生成或更新專案特定的 CLAUDE.md。如果 `CLAUDE.md` 已存在，先讀取它再增強——保留現有的專案特定指令，並清楚說明添加或更改了什麼。

```markdown
# 專案指令

## 技術棧
[偵測到的技術棧摘要]

## 程式碼風格
- [偵測到的命名慣例]
- [偵測到的遵循模式]

## 測試
- 執行測試：`[偵測到的測試命令]`
- 測試模式：[偵測到的測試檔案慣例]
- 覆蓋率：[如果已設定，覆蓋率命令]

## 建置和執行
- 開發：`[偵測到的開發命令]`
- 建置：`[偵測到的建置命令]`
- Lint：`[偵測到的 lint 命令]`

## 專案結構
[關鍵目錄 → 用途映射]

## 慣例
- [如果可偵測，commit 風格]
- [如果可偵測，PR 工作流程]
- [錯誤處理模式]
```

## 最佳實踐

1. **不要讀取所有內容** — 偵察應使用 Glob 和 Grep，而不是讀取每個檔案。只有在信號模糊時才選擇性地讀取。
2. **驗證，不要猜測** — 如果框架從 config 中偵測到，但實際程式碼使用不同的，信任程式碼。
3. **尊重現有的 CLAUDE.md** — 如果已存在，增強它而不是替換它。說明什麼是新的 vs 現有的。
4. **保持簡潔** — 入職指南應在 2 分鐘內可掃描。細節屬於程式碼，而不是指南。
5. **標記未知** — 如果無法自信地偵測慣例，說出來而不是猜測。「無法確定測試執行器」比錯誤答案好。

## 要避免的反模式

- 生成超過 100 行的 CLAUDE.md——保持聚焦
- 列出每個依賴——只突顯影響程式碼編寫方式的
- 描述明顯的目錄名稱——`src/` 不需要解釋
- 複製 README——入職指南添加 README 缺少的結構性洞見

## 範例

### 範例 1：首次進入新 repo
**用戶**：「讓我入職這個程式碼庫」
**動作**：執行完整的 4 階段工作流程 → 產生入職指南 + 入門 CLAUDE.md
**輸出**：入職指南直接列印到對話，加上寫入專案根目錄的 `CLAUDE.md`

### 範例 2：為現有專案生成 CLAUDE.md
**用戶**：「為這個專案生成一個 CLAUDE.md」
**動作**：執行第 1-3 階段，跳過入職指南，只產生 CLAUDE.md
**輸出**：帶偵測到的慣例的專案特定 `CLAUDE.md`

### 範例 3：增強現有 CLAUDE.md
**用戶**：「用當前專案慣例更新 CLAUDE.md」
**動作**：讀取現有 CLAUDE.md，執行第 1-3 階段，合併新發現
**輸出**：更新的 `CLAUDE.md`，清楚標記添加內容

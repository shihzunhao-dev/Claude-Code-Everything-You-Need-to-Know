# Everything Claude Code (ECC) — Agent 說明

這是一個**生產就緒的 AI 程式碼 plugin**，提供 47 個專業 agents、181 個 skills、79 個 commands，以及自動化 hook 工作流程，用於軟體開發。

**版本：** 1.10.0

## 核心原則

1. **Agent 優先** — 將領域任務委派給專業 agents
2. **測試驅動** — 先寫測試再實作，需達 80%+ 覆蓋率
3. **安全優先** — 絕不妥協安全性；驗證所有輸入
4. **不可變性** — 永遠建立新物件，絕不修改現有物件
5. **先規劃後執行** — 複雜功能在撰寫程式碼前先規劃

## 可用的 Agents

| Agent | 用途 | 使用時機 |
|-------|------|---------|
| planner | 實作規劃 | 複雜功能、重構 |
| architect | 系統設計與可擴展性 | 架構決策 |
| tdd-guide | 測試驅動開發 | 新功能、bug 修復 |
| code-reviewer | 程式碼品質與可維護性 | 撰寫/修改程式碼後 |
| security-reviewer | 弱點偵測 | commit 前、敏感程式碼 |
| build-error-resolver | 修復建置/型別錯誤 | 建置失敗時 |
| e2e-runner | End-to-end Playwright 測試 | 關鍵使用者流程 |
| refactor-cleaner | 死碼清理 | 程式碼維護 |
| doc-updater | 文件與 codemap | 更新文件 |
| cpp-reviewer | C/C++ 程式碼審查 | C 和 C++ 專案 |
| cpp-build-resolver | C/C++ 建置錯誤 | C 和 C++ 建置失敗 |
| docs-lookup | 透過 Context7 查詢文件 | API/文件問題 |
| go-reviewer | Go 程式碼審查 | Go 專案 |
| go-build-resolver | Go 建置錯誤 | Go 建置失敗 |
| kotlin-reviewer | Kotlin 程式碼審查 | Kotlin/Android/KMP 專案 |
| kotlin-build-resolver | Kotlin/Gradle 建置錯誤 | Kotlin 建置失敗 |
| database-reviewer | PostgreSQL/Supabase 專家 | Schema 設計、查詢最佳化 |
| python-reviewer | Python 程式碼審查 | Python 專案 |
| java-reviewer | Java 和 Spring Boot 程式碼審查 | Java/Spring Boot 專案 |
| java-build-resolver | Java/Maven/Gradle 建置錯誤 | Java 建置失敗 |
| loop-operator | 自主迴圈執行 | 安全執行迴圈、監控停頓、介入處理 |
| harness-optimizer | Harness 設定調校 | 可靠性、成本、吞吐量 |
| rust-reviewer | Rust 程式碼審查 | Rust 專案 |
| rust-build-resolver | Rust 建置錯誤 | Rust 建置失敗 |
| pytorch-build-resolver | PyTorch 執行時期/CUDA/訓練錯誤 | PyTorch 建置/訓練失敗 |
| typescript-reviewer | TypeScript/JavaScript 程式碼審查 | TypeScript/JavaScript 專案 |

## Agent 協調

主動使用 agents 無需使用者提示：
- 複雜功能請求 → **planner**
- 剛撰寫/修改的程式碼 → **code-reviewer**
- Bug 修復或新功能 → **tdd-guide**
- 架構決策 → **architect**
- 安全敏感的程式碼 → **security-reviewer**
- 自主迴圈/迴圈監控 → **loop-operator**
- Harness 設定可靠性與成本 → **harness-optimizer**

對獨立操作使用並行執行 — 同時啟動多個 agents。

## 安全指南

**任何 commit 之前：**
- 無硬編碼 secrets（API keys、密碼、tokens）
- 所有使用者輸入已驗證
- SQL injection 防護（參數化查詢）
- XSS 防護（已清理的 HTML）
- CSRF 保護已啟用
- 驗證/授權已確認
- 所有 endpoints 啟用速率限制
- 錯誤訊息不洩露敏感資料

**Secret 管理：** 絕不硬編碼 secrets。使用環境變數或 secret manager。啟動時驗證所需的 secrets。立即輪換任何已暴露的 secrets。

**若發現安全問題：** 停止 → 使用 security-reviewer agent → 修復 CRITICAL 問題 → 輪換已暴露的 secrets → 審查程式碼庫中的類似問題。

## 程式碼風格

**不可變性（關鍵）：** 永遠建立新物件，絕不修改。回傳包含已套用變更的新副本。

**檔案組織：** 多個小型檔案優於少量大型檔案。典型 200-400 行，最多 800 行。依功能/領域組織，而非依型別。高內聚，低耦合。

**錯誤處理：** 在每一層處理錯誤。在 UI 程式碼中提供使用者友善的訊息。在伺服器端記錄詳細 context。絕不靜默吞掉錯誤。

**輸入驗證：** 在系統邊界驗證所有使用者輸入。使用基於 schema 的驗證。快速失敗並提供清晰的訊息。絕不信任外部資料。

**程式碼品質檢查清單：**
- 函式小型（<50 行），檔案聚焦（<800 行）
- 無深層嵌套（>4 層）
- 適當的錯誤處理，無硬編碼值
- 可讀的、命名良好的識別符

## 測試要求

**最低覆蓋率：80%**

測試型別（全部必需）：
1. **Unit tests** — 個別函式、工具函數、元件
2. **Integration tests** — API endpoints、資料庫操作
3. **E2E tests** — 關鍵使用者流程

**TDD 工作流程（強制）：**
1. 先寫測試（RED）— 測試應失敗
2. 撰寫最小實作（GREEN）— 測試應通過
3. 重構（IMPROVE）— 確認覆蓋率 80%+

測試失敗疑難排解：檢查測試隔離 → 確認 mocks → 修復實作（而非測試，除非測試有誤）。

## 開發工作流程

1. **規劃** — 使用 planner agent，識別相依性和風險，分解為階段
2. **TDD** — 使用 tdd-guide agent，先寫測試，實作，重構
3. **審查** — 立即使用 code-reviewer agent，處理 CRITICAL/HIGH 問題
4. **在正確的地方記錄知識**
   - 個人除錯記錄、偏好和臨時 context → 自動記憶體
   - 團隊/專案知識（架構決策、API 變更、操作手冊）→ 專案現有文件結構
   - 若目前任務已產生相關文件或程式碼註解，請勿在其他地方重複相同資訊
   - 若無明顯的專案文件位置，在建立新的頂層檔案前先詢問
5. **Commit** — 慣例 commits 格式，全面的 PR 摘要

## Workflow 介面政策

- `skills/` 是標準的 workflow 介面。
- 新的 workflow 貢獻應先落地於 `skills/`。
- `commands/` 是舊版斜線輸入相容性介面，只有在遷移或跨 harness 一致性仍需要墊片時才應新增或更新。

## Git Workflow

**Commit 格式：** `<type>: <description>` — 型別：feat, fix, refactor, docs, test, chore, perf, ci

**PR 工作流程：** 分析完整 commit 歷史 → 起草全面摘要 → 包含測試計畫 → 使用 `-u` flag 推送。

## 架構模式

**API 回應格式：** 包含成功指示器、資料 payload、錯誤訊息和分頁元資料的一致信封。

**Repository 模式：** 將資料存取封裝在標準介面後面（findAll、findById、create、update、delete）。業務邏輯依賴抽象介面，而非儲存機制。

**Skeleton 專案：** 搜尋久經考驗的模板，使用並行 agents 評估（安全性、可擴展性、相關性），克隆最佳匹配，在經驗證的結構內迭代。

## 效能

**Context 管理：** 對大型重構和多檔案功能避免使用 context window 的最後 20%。較低敏感度任務（單一編輯、文件、簡單修復）可容忍較高的使用率。

**建置疑難排解：** 使用 build-error-resolver agent → 分析錯誤 → 漸進式修復 → 每次修復後驗證。

## 專案結構

```
agents/          — 47 個專業 subagents
skills/          — 181 個 workflow skills 和領域知識
commands/        — 79 個斜線 commands
hooks/           — 觸發式自動化
rules/           — 永遠遵循的指南（通用 + 各語言）
scripts/         — 跨平台 Node.js 工具
mcp-configs/     — 14 個 MCP 伺服器設定
tests/           — 測試套件
```

`commands/` 仍保留在儲存庫中以維持相容性，但長期方向是 skills-first。

## 成功指標

- 所有測試通過，覆蓋率 80%+
- 無安全弱點
- 程式碼可讀且可維護
- 效能可接受
- 使用者需求已滿足

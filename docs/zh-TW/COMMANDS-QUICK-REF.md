# 指令快速參考

> 全域安裝了 59 個 slash command。在任何 Claude Code 工作階段中輸入 `/` 即可呼叫。

---

## 核心工作流程

| 指令 | 功能說明 |
|---------|-------------|
| `/plan` | 重述需求、評估風險、撰寫逐步實作計畫 — **等待您確認後才會異動程式碼** |
| `/tdd` | 強制執行測試驅動開發：建立介面骨架 → 撰寫失敗測試 → 實作 → 驗證 80%+ 覆蓋率 |
| `/code-review` | 對已變更的檔案進行全面的程式碼品質、安全性與可維護性審查 |
| `/build-fix` | 偵測並修復建置錯誤 — 自動委派給正確的 build-resolver agent |
| `/verify` | 執行完整驗證循環：build → lint → test → type-check |
| `/quality-gate` | 依據專案標準進行品質閘道檢查 |

---

## 測試

| 指令 | 功能說明 |
|---------|-------------|
| `/tdd` | 通用 TDD 工作流程（支援任何語言） |
| `/e2e` | 產生並執行 Playwright 端對端測試，擷取截圖／影片／trace |
| `/test-coverage` | 回報測試覆蓋率，識別缺口 |
| `/go-test` | Go 的 TDD 工作流程（table-driven，使用 `go test -cover` 達到 80%+ 覆蓋率） |
| `/kotlin-test` | Kotlin 的 TDD（Kotest + Kover） |
| `/rust-test` | Rust 的 TDD（cargo test，整合測試） |
| `/cpp-test` | C++ 的 TDD（GoogleTest + gcov/lcov） |

---

## 程式碼審查

| 指令 | 功能說明 |
|---------|-------------|
| `/code-review` | 通用程式碼審查 |
| `/python-review` | Python — PEP 8、type hint、安全性、慣用語模式 |
| `/go-review` | Go — 慣用語模式、並發安全性、錯誤處理 |
| `/kotlin-review` | Kotlin — null 安全性、coroutine 安全性、clean architecture |
| `/rust-review` | Rust — 所有權、生命週期、unsafe 使用 |
| `/cpp-review` | C++ — 記憶體安全性、現代慣用語、並發 |

---

## 建置修復

| 指令 | 功能說明 |
|---------|-------------|
| `/build-fix` | 自動偵測語言並修復建置錯誤 |
| `/go-build` | 修復 Go 建置錯誤與 `go vet` 警告 |
| `/kotlin-build` | 修復 Kotlin/Gradle 編譯器錯誤 |
| `/rust-build` | 修復 Rust 建置與 borrow checker 問題 |
| `/cpp-build` | 修復 C++ CMake 與 linker 問題 |
| `/gradle-build` | 修復 Android / KMP 的 Gradle 錯誤 |

---

## 規劃與架構

| 指令 | 功能說明 |
|---------|-------------|
| `/plan` | 含風險評估的實作計畫 |
| `/multi-plan` | 多模型協作規劃 |
| `/multi-workflow` | 多模型協作開發 |
| `/multi-backend` | 以後端為主的多模型開發 |
| `/multi-frontend` | 以前端為主的多模型開發 |
| `/multi-execute` | 多模型協作執行 |
| `/orchestrate` | tmux/worktree 多 agent 編排指引 |
| `/devfleet` | 透過 DevFleet 編排並行的 Claude Code agent |

---

## 工作階段管理

| 指令 | 功能說明 |
|---------|-------------|
| `/save-session` | 將當前工作階段狀態儲存至 `~/.claude/session-data/` |
| `/resume-session` | 從標準 session 儲存庫載入最近一次儲存的工作階段並從上次中斷處繼續 |
| `/sessions` | 瀏覽、搜尋並管理 `~/.claude/session-data/` 中含別名的工作階段歷史（同時相容讀取 `~/.claude/sessions/` 的舊版資料） |
| `/checkpoint` | 在當前工作階段標記一個 checkpoint |
| `/aside` | 回答快速的補充問題，同時不遺失當前任務的 context |
| `/context-budget` | 分析 context window 使用量 — 找出 token 開銷並進行優化 |

---

## 學習與改善

| 指令 | 功能說明 |
|---------|-------------|
| `/learn` | 從當前工作階段萃取可重用的模式 |
| `/learn-eval` | 萃取模式並在儲存前自我評估品質 |
| `/evolve` | 分析已學習的 instinct，建議進化後的 skill 結構 |
| `/promote` | 將專案範圍的 instinct 提升至全域範圍 |
| `/instinct-status` | 顯示所有已學習的 instinct（專案 + 全域）及信心分數 |
| `/instinct-export` | 將 instinct 匯出至檔案 |
| `/instinct-import` | 從檔案或 URL 匯入 instinct |
| `/skill-create` | 分析本地 git 歷史 → 產生可重用的 skill |
| `/skill-health` | 含分析資料的 skill 組合健康度儀表板 |
| `/rules-distill` | 掃描 skill，萃取跨領域原則，提煉成 rule |

---

## 重構與清理

| 指令 | 功能說明 |
|---------|-------------|
| `/refactor-clean` | 移除死碼、整合重複內容、清理程式碼結構 |
| `/prompt-optimize` | 分析草稿 prompt 並輸出經 ECC 強化的優化版本 |

---

## 文件與研究

| 指令 | 功能說明 |
|---------|-------------|
| `/docs` | 透過 Context7 查詢最新的函式庫／API 文件 |
| `/update-docs` | 更新專案文件 |
| `/update-codemaps` | 重新產生程式碼庫的 codemap |

---

## 循環與自動化

| 指令 | 功能說明 |
|---------|-------------|
| `/loop-start` | 依指定間隔啟動週期性 agent 循環 |
| `/loop-status` | 檢查執行中循環的狀態 |
| `/claw` | 啟動 NanoClaw v2 — 持久性 REPL，具備模型路由、skill 熱載入、分支與指標功能 |

---

## 專案與基礎設施

| 指令 | 功能說明 |
|---------|-------------|
| `/projects` | 列出已知專案及其 instinct 統計資料 |
| `/harness-audit` | 審查 agent harness 設定的可靠性與成本 |
| `/eval` | 執行評估 harness |
| `/model-route` | 將任務路由至正確的模型（Haiku／Sonnet／Opus） |
| `/pm2` | PM2 process manager 初始化 |
| `/setup-pm` | 設定 package manager（npm／pnpm／yarn／bun） |

---

## 快速決策指引

```
開始新功能？               → 先 /plan，再 /tdd
剛寫完程式碼？             → /code-review
建置失敗？                 → /build-fix
需要最新文件？             → /docs <library>
工作階段即將結束？         → /save-session 或 /learn-eval
隔天繼續工作？             → /resume-session
Context 越來越沉重？       → /context-budget 然後 /checkpoint
想萃取本次學到的內容？     → /learn-eval 然後 /evolve
執行重複性任務？           → /loop-start
```

**語言：** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | 繁體中文 | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md)

# Everything Claude Code

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![npm ecc-agentshield](https://img.shields.io/npm/dw/ecc-agentshield?label=ecc-agentshield%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-agentshield)
[![GitHub App Install](https://img.shields.io/badge/GitHub%20App-150%20installs-2ea44f?logo=github)](https://github.com/marketplace/ecc-tools)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?logo=gnu-bash&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?logo=go&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?logo=openjdk&logoColor=white)
![Perl](https://img.shields.io/badge/-Perl-39457E?logo=perl&logoColor=white)
![Markdown](https://img.shields.io/badge/-Markdown-000000?logo=markdown&logoColor=white)

> **140K+ stars** | **21K+ forks** | **170+ 貢獻者** | **12+ 語言生態系統** | **Anthropic 黑客松冠軍**

---

<div align="center">

**Language / 语言 / 語言 / Dil**

[**English**](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](.) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md)

</div>

---

**來自 Anthropic 黑客松冠軍的 AI agent 執行框架效能最佳化系統。**

不只是設定檔，而是一整套完整系統：skill 體系、instinct 行為、記憶體最佳化、持續學習、安全掃描，以及研究優先的開發模式。包含可直接用於生產環境的 agent、skill 模組、hook、rule、MCP 設定，以及相容傳統命令的適配層——所有內容均經過 10 個多月高強度日常使用與真實產品開發迭代打磨而成。

可在 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini** 及其他 AI agent 執行框架中通用。

---

## 指南

本倉庫僅包含原始程式碼。指南會解釋所有內容。

<table>
<tr>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2012378465664745795">
<img src="../../assets/images/guides/shorthand-guide.png" alt="The Shorthand Guide to Everything Claude Code" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2014040193557471352">
<img src="../../assets/images/guides/longform-guide.png" alt="The Longform Guide to Everything Claude Code" />
</a>
</td>
<td width="33%">
<a href="https://x.com/affaanmustafa/status/2033263813387223421">
<img src="../../assets/images/security/security-guide-header.png" alt="The Shorthand Guide to Everything Agentic Security" />
</a>
</td>
</tr>
<tr>
<td align="center"><b>精簡指南</b><br/>設定、基礎、理念。<b>請先閱讀這份。</b></td>
<td align="center"><b>詳細指南</b><br/>Token 最佳化、記憶體持久化、評估、平行化。</td>
<td align="center"><b>安全指南</b><br/>攻擊向量、沙箱技術、資料淨化、CVE 漏洞、AgentShield。</td>
</tr>
</table>

| 主題 | 你將學到什麼 |
|-------|-------------------|
| Token 最佳化 | 模型選擇、系統提示精簡、背景行程 |
| 記憶體持久化 | 自動跨 session 儲存 / 載入上下文的 hook |
| 持續學習 | 從 session 中自動擷取模式為可重複使用的 skill |
| 驗證迴圈 | Checkpoint vs 持續評估、grader 類型、pass@k 指標 |
| 平行化 | Git worktree、級聯方法、何時擴展實例 |
| 子 agent 編排 | 上下文問題、迭代檢索模式 |

---

## 最新更新

### v1.10.0 — 介面更新、Operator 工作流與 ECC 2.0 Alpha（2026 年 4 月）

- **公開介面同步至即時倉庫** — 中繼資料、目錄計數、plugin manifest 及安裝文件現已與實際 OSS 介面同步：38 個 agent、156 個 skill 及 72 個傳統命令適配層。
- **Operator 與外部工作流擴展** — `brand-voice`、`social-graph-ranker`、`connections-optimizer`、`customer-billing-ops`、`ecc-tools-cost-audit`、`google-workspace-ops`、`project-flow-ops` 及 `workspace-surface-audit` 完善了 operator 工作流。
- **媒體與發布工具** — `manim-video`、`remotion-video-creation` 及升級版社群發布介面，使技術說明與發布內容成為同一系統的一部分。
- **框架與產品介面成長** — `nestjs-patterns`、更豐富的 Codex/OpenCode 安裝介面及擴展的跨執行框架封裝，使倉庫不僅限於 Claude Code 使用。
- **ECC 2.0 alpha 已在倉庫中** — `ecc2/` 中的 Rust 控制平面原型現可在本機建置，並提供 `dashboard`、`start`、`sessions`、`status`、`stop`、`resume` 及 `daemon` 命令。可作為 alpha 版使用，尚非正式發布。
- **生態系統強化** — AgentShield、ECC Tools 成本控制、帳單入口及網站更新持續圍繞核心 plugin 發布，而非分散成獨立孤島。

### v1.9.0 — 選擇性安裝與語言擴展（2026 年 3 月）

- **選擇性安裝架構** — 以 manifest 驅動的安裝管線，搭配 `install-plan.js` 和 `install-apply.js` 進行目標元件安裝。狀態儲存區追蹤已安裝的內容並支援增量更新。
- **6 個新 agent** — `typescript-reviewer`、`pytorch-build-resolver`、`java-build-resolver`、`java-reviewer`、`kotlin-reviewer`、`kotlin-build-resolver` 將語言覆蓋範圍擴展至 10 種語言。
- **新增 skill** — `pytorch-patterns` 用於深度學習工作流、`documentation-lookup` 用於 API 參考研究、`bun-runtime` 及 `nextjs-turbopack` 用於現代 JS 工具鏈，另有 8 個營運領域 skill 及 `mcp-server-patterns`。
- **Session 與狀態基礎設施** — SQLite 狀態儲存區搭配查詢 CLI、結構化記錄用的 session adapter、skill 演進基礎供自我改善 skill 使用。
- **編排架構大修** — 執行框架稽核評分已確定性化、編排狀態及啟動器相容性強化、觀察者迴圈防護搭配 5 層防護機制。
- **觀察者可靠性** — 修復記憶體爆炸問題並加入節流與尾部取樣、修復沙箱存取問題、延遲啟動邏輯及重入防護。
- **12 種語言生態系統** — 新增 Java、PHP、Perl、Kotlin/Android/KMP、C++ 及 Rust 的 rule，與現有 TypeScript、Python、Go 及通用 rule 並列。
- **社群貢獻** — 韓文與中文翻譯、biome hook 最佳化、影片處理 skill、營運 skill、PowerShell 安裝程式、Antigravity IDE 支援。
- **CI 強化** — 19 個測試失敗修復、目錄計數強制執行、安裝 manifest 驗證及完整測試套件全數通過。

### v1.8.0 — 執行框架效能系統（2026 年 3 月）

- **執行框架優先的發布** — ECC 現明確定位為 agent 執行框架效能系統，而非僅是設定檔集合。
- **Hook 可靠性大修** — SessionStart 根目錄回退、Stop 階段 session 摘要、以及腳本式 hook 取代脆弱的內嵌單行命令。
- **Hook 執行時期控制** — `ECC_HOOK_PROFILE=minimal|standard|strict` 及 `ECC_DISABLED_HOOKS=...` 用於執行時期控制，無需編輯 hook 檔案。
- **新增執行框架命令** — `/harness-audit`、`/loop-start`、`/loop-status`、`/quality-gate`、`/model-route`。
- **NanoClaw v2** — 模型路由、skill 熱載入、session 分支 / 搜尋 / 匯出 / 壓縮 / 指標。
- **跨執行框架一致性** — 在 Claude Code、Cursor、OpenCode 及 Codex 之間收緊行為差異。
- **997 個內部測試通過** — hook / 執行時期重構與相容性更新後完整測試套件全數通過。

### v1.7.0 — 跨平台擴展與簡報建構器（2026 年 2 月）

- **Codex 應用程式 + CLI 支援** — 直接基於 `AGENTS.md` 的 Codex 支援、安裝程式目標定向及 Codex 文件
- **`frontend-slides` skill** — 零依賴 HTML 簡報建構器，搭配 PPTX 轉換指引及嚴格的 viewport 適配規則
- **5 個新的通用商務 / 內容 skill** — `article-writing`、`content-engine`、`market-research`、`investor-materials`、`investor-outreach`
- **更廣泛的工具涵蓋** — Cursor、Codex 及 OpenCode 支援已收緊，使同一倉庫可在所有主要執行框架間順利部署
- **992 個內部測試** — 在 plugin、hook、skill 及封裝方面擴展驗證與迴歸覆蓋

### v1.6.0 — Codex CLI、AgentShield 與 Marketplace（2026 年 2 月）

- **Codex CLI 支援** — 新增 `/codex-setup` 命令，產生 `codex.md` 以相容 OpenAI Codex CLI
- **7 個新 skill** — `search-first`、`swift-actor-persistence`、`swift-protocol-di-testing`、`regex-vs-llm-structured-text`、`content-hash-cache-pattern`、`cost-aware-llm-pipeline`、`skill-stocktake`
- **AgentShield 整合** — `/security-scan` skill 可直接在 Claude Code 中執行 AgentShield；1282 個測試、102 條規則
- **GitHub Marketplace** — ECC Tools GitHub App 已上架 [github.com/marketplace/ecc-tools](https://github.com/marketplace/ecc-tools)，提供免費 / 專業 / 企業方案
- **30+ 社群 PR 合併** — 來自 30 位貢獻者、涵蓋 6 種語言的貢獻
- **978 個內部測試** — 在 agent、skill、command、hook 及 rule 方面擴展驗證套件

### v1.4.1 — Bug 修復（2026 年 2 月）

- **修復 instinct 匯入內容遺失** — `parse_instinct_file()` 在 `/instinct-import` 過程中會靜默丟棄 frontmatter 之後的所有內容（Action、Evidence、Examples 區段）。（[#148](https://github.com/affaan-m/everything-claude-code/issues/148)、[#161](https://github.com/affaan-m/everything-claude-code/pull/161)）

### v1.4.0 — 多語言 Rule、安裝精靈與 PM2（2026 年 2 月）

- **互動式安裝精靈** — 新增 `configure-ecc` skill，提供引導式設定並支援合併 / 覆寫偵測
- **PM2 與多 agent 編排** — 6 個新命令（`/pm2`、`/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend`、`/multi-workflow`）用於管理複雜的多服務工作流
- **多語言 rule 架構** — Rule 從扁平檔案重構為 `common/` + `typescript/` + `python/` + `golang/` 目錄結構。僅安裝你需要的語言
- **簡體中文（zh-CN）翻譯** — 完整翻譯所有 agent、command、skill 及 rule（80+ 個檔案）
- **GitHub Sponsors 支援** — 透過 GitHub Sponsors 贊助專案
- **強化 CONTRIBUTING.md** — 每種貢獻類型都有詳細的 PR 範本

### v1.3.0 — OpenCode Plugin 支援（2026 年 2 月）

- **完整 OpenCode 整合** — 12 個 agent、24 個 command、16 個 skill，搭配透過 OpenCode plugin 系統的 hook 支援（20+ 種事件類型）
- **3 個原生自訂工具** — run-tests、check-coverage、security-audit
- **LLM 文件** — `llms.txt` 提供完整的 OpenCode 文件

### v1.2.0 — 統一 Command 與 Skill（2026 年 2 月）

- **Python/Django 支援** — Django 模式、安全性、TDD 及驗證 skill
- **Java Spring Boot skill** — Spring Boot 的模式、安全性、TDD 及驗證
- **Session 管理** — `/sessions` 命令用於 session 歷史記錄
- **持續學習 v2** — 基於 instinct 的學習，搭配信心評分、匯入 / 匯出、演進

完整變更日誌請參閱 [Releases](https://github.com/affaan-m/everything-claude-code/releases)。

---

## 快速開始

2 分鐘內快速上手：

### 第一步：安裝 Plugin

> 注意：Plugin 安裝方式較為便捷，但如果你的 Claude Code 版本無法正常解析自託管 marketplace 條目，建議使用下方的開源安裝腳本，穩定性更高。

```bash
# 新增 marketplace
/plugin marketplace add https://github.com/affaan-m/everything-claude-code

# 安裝 plugin
/plugin install ecc@ecc
```

### 第二步：安裝 Rule（必要）

> WARNING: **重要提示：** Claude Code plugin 無法自動發佈 `rules`，需要手動安裝：

> 如果你的本機 Claude 設定被清除或重設，這不代表你需要重新購買 ECC。先執行 `ecc list-installed`，然後執行 `ecc doctor` 和 `ecc repair` 再嘗試重新安裝。這通常能在不重建設定的情況下還原 ECC 管理的檔案。如果問題出在 ECC Tools 的帳號或 marketplace 存取權限，請另行處理帳單 / 帳號復原。

```bash
# 首先 clone 倉庫
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

# 安裝依賴（選擇你慣用的套件管理器）
npm install        # 或：pnpm install | yarn install | bun install

# macOS/Linux

# 推薦方式：完整安裝（full profile）
./install.sh --profile full

# 或僅為特定程式語言安裝
./install.sh typescript    # 也可安裝 python、golang、swift、php
# ./install.sh typescript python golang swift php
# ./install.sh --target cursor typescript
# ./install.sh --target antigravity typescript
# ./install.sh --target gemini --profile full
```

```powershell
# Windows PowerShell

# 推薦方式：完整安裝（full profile）
.\install.ps1 --profile full

# 或僅為特定程式語言安裝
.\install.ps1 typescript   # 也可安裝 python、golang、swift、php
# .\install.ps1 typescript python golang swift php
# .\install.ps1 --target cursor typescript
# .\install.ps1 --target antigravity typescript
# .\install.ps1 --target gemini --profile full

# 透過 npm 安裝的相容入口，支援全平台使用
npx ecc-install typescript
```

如需手動安裝說明，請查看 `rules/` 資料夾中的 README 文件。手動複製 rule 檔案時，請直接複製**整個語言目錄**（例如 `rules/common` 或 `rules/golang`），而非目錄內的個別檔案，以確保相對路徑參照正常、檔案名稱不會衝突。

### 第三步：開始使用

```bash
# Skill 是主要的工作流介面。
# 現有的斜線命令格式在 ECC 從 commands/ 遷移期間仍可使用。

# Plugin 安裝使用命名空間形式
/ecc:plan "Add user authentication"

# 手動安裝保持較短的斜線形式：
# /plan "Add user authentication"

# 查看可用命令
/plugin list ecc@ecc
```

**完成！** 你現在可以使用 47 個 agent、181 個 skill 及 79 個傳統命令適配層。

### multi-model 命令需要額外設定

> WARNING: `multi-*` 命令**不包含**在上方的基礎 plugin / rule 安裝中。
>
> 若要使用 `/multi-plan`、`/multi-execute`、`/multi-backend`、`/multi-frontend` 和 `/multi-workflow`，還需要額外安裝 `ccg-workflow` 執行時期。
>
> 透過 `npx ccg-workflow` 完成初始化安裝。
>
> 該執行時期會提供這些命令依賴的關鍵元件，包括：
> - `~/.claude/bin/codeagent-wrapper`
> - `~/.claude/.ccg/prompts/*`
>
> 未安裝 `ccg-workflow` 時，這些 `multi-*` 命令將無法正常執行。

---

## 跨平台支援

本 plugin 現已**全面支援 Windows、macOS 和 Linux**，並與主流 IDE（Cursor、OpenCode、Antigravity）及命令列工具深度整合。所有 hook 與腳本均已使用 Node.js 重寫，以實現最佳相容性。

### 套件管理器偵測

Plugin 會自動偵測你偏好的套件管理器（npm、pnpm、yarn 或 bun），優先順序如下：

1. **環境變數**：`CLAUDE_PACKAGE_MANAGER`
2. **專案設定**：`.claude/package-manager.json`
3. **package.json**：`packageManager` 欄位
4. **Lock 檔案**：從 package-lock.json、yarn.lock、pnpm-lock.yaml 或 bun.lockb 偵測
5. **全域設定**：`~/.claude/package-manager.json`
6. **備援**：第一個可用的套件管理器

設定你偏好的套件管理器：

```bash
# 透過環境變數
export CLAUDE_PACKAGE_MANAGER=pnpm

# 透過全域設定
node scripts/setup-package-manager.js --global pnpm

# 透過專案設定
node scripts/setup-package-manager.js --project bun

# 偵測目前設定
node scripts/setup-package-manager.js --detect
```

或在 Claude Code 中使用 `/setup-pm` 命令。

### Hook 執行時期控制

使用執行時期旗標調整嚴格度或暫時停用特定 hook：

```bash
# Hook 嚴格度設定檔（預設值：standard）
export ECC_HOOK_PROFILE=standard

# 以英文逗號分隔的 hook ID 列表，用於停用指定 hook
export ECC_DISABLED_HOOKS="pre:bash:tmux-reminder,post:edit:typecheck"
```

---

## 內容概覽

本倉庫是一個 **Claude Code plugin** - 可直接安裝或手動複製元件。

```
everything-claude-code/
|-- .claude-plugin/   # Plugin 與 marketplace manifest
|   |-- plugin.json         # Plugin 中繼資料與元件路徑
|   |-- marketplace.json    # 用於 /plugin marketplace add 的 marketplace 目錄
|
|-- agents/           # 36 個專用子 agent，用於任務委派
|   |-- planner.md           # 功能實作規劃
|   |-- architect.md         # 系統架構設計決策
|   |-- tdd-guide.md         # 測試驅動開發
|   |-- code-reviewer.md     # 程式碼品質與安全審查
|   |-- security-reviewer.md # 漏洞分析
|   |-- build-error-resolver.md
|   |-- e2e-runner.md        # Playwright E2E 測試
|   |-- refactor-cleaner.md  # 無效程式碼清理
|   |-- doc-updater.md       # 文件同步更新
|   |-- docs-lookup.md       # 文件 / API 查閱
|   |-- chief-of-staff.md    # 溝通梳理與文稿起草
|   |-- loop-operator.md     # 自主迴圈執行
|   |-- harness-optimizer.md # 執行框架設定調校
|   |-- cpp-reviewer.md      # C++ 程式碼審查
|   |-- cpp-build-resolver.md # C++ 建置錯誤修復
|   |-- go-reviewer.md       # Go 程式碼審查
|   |-- go-build-resolver.md # Go 建置錯誤修復
|   |-- python-reviewer.md   # Python 程式碼審查
|   |-- database-reviewer.md # 資料庫 / Supabase 審查
|   |-- typescript-reviewer.md # TypeScript/JavaScript 程式碼審查
|   |-- java-reviewer.md     # Java/Spring Boot 程式碼審查
|   |-- java-build-resolver.md # Java/Maven/Gradle 建置錯誤修復
|   |-- kotlin-reviewer.md   # Kotlin/Android/KMP 程式碼審查
|   |-- kotlin-build-resolver.md # Kotlin/Gradle 建置錯誤修復
|   |-- rust-reviewer.md     # Rust 程式碼審查
|   |-- rust-build-resolver.md # Rust 建置錯誤修復
|   |-- pytorch-build-resolver.md # PyTorch/CUDA 訓練錯誤修復
|
|-- skills/           # 工作流定義與領域知識庫
|   |-- coding-standards/           # 各語言最佳實務
|   |-- clickhouse-io/              # ClickHouse 分析、查詢與資料工程
|   |-- backend-patterns/           # API、資料庫、快取設計模式
|   |-- frontend-patterns/          # React、Next.js 開發模式
|   |-- frontend-slides/            # HTML 簡報與 PPTX 轉網頁工作流（新增）
|   |-- article-writing/            # 長篇寫作，保留指定風格、避免通用 AI 語氣（新增）
|   |-- content-engine/             # 多平台社群內容建立與複用工作流（新增）
|   |-- market-research/            # 附來源引用的市場、競品與投資方研究（新增）
|   |-- investor-materials/         # 融資簡報、單頁摘要、備忘錄與財務模型（新增）
|   |-- investor-outreach/          # 客製化融資觸及與跟進（新增）
|   |-- continuous-learning/        # 傳統 v1 Stop-hook 模式擷取
|   |-- continuous-learning-v2/     # 基於 instinct 的學習，附帶信心評分
|   |-- iterative-retrieval/        # 為子 agent 漸進式精煉上下文
|   |-- strategic-compact/          # 手動壓縮建議（詳細指南）
|   |-- tdd-workflow/               # TDD 方法論
|   |-- security-review/            # 安全檢查清單
|   |-- eval-harness/               # 驗證迴圈評估（詳細指南）
|   |-- verification-loop/          # 持續驗證機制（詳細指南）
|   |-- videodb/                    # 音影片擷取、檢索、編輯、生成與串流（新增）
|   |-- golang-patterns/            # Go 語言慣用寫法與最佳實務
|   |-- golang-testing/             # Go 測試模式、TDD 與基準測試
|   |-- cpp-coding-standards/       # 遵循 C++ Core Guidelines 的編碼規範（新增）
|   |-- cpp-testing/                # 基於 GoogleTest、CMake/CTest 的 C++ 測試（新增）
|   |-- django-patterns/            # Django 模式、模型與視圖（新增）
|   |-- django-security/            # Django 安全最佳實務（新增）
|   |-- django-tdd/                 # Django TDD 工作流（新增）
|   |-- django-verification/        # Django 驗證迴圈（新增）
|   |-- laravel-patterns/           # Laravel 架構模式（新增）
|   |-- laravel-security/           # Laravel 安全最佳實務（新增）
|   |-- laravel-tdd/                # Laravel TDD 工作流（新增）
|   |-- laravel-verification/       # Laravel 驗證迴圈（新增）
|   |-- python-patterns/            # Python 慣用寫法與最佳實務（新增）
|   |-- python-testing/             # 基於 pytest 的 Python 測試（新增）
|   |-- springboot-patterns/        # Java Spring Boot 模式（新增）
|   |-- springboot-security/        # Spring Boot 安全（新增）
|   |-- springboot-tdd/             # Spring Boot TDD（新增）
|   |-- springboot-verification/    # Spring Boot 驗證（新增）
|   |-- configure-ecc/              # 互動式安裝精靈（新增）
|   |-- security-scan/              # 整合 AgentShield 安全稽核（新增）
|   |-- java-coding-standards/      # Java 編碼規範（新增）
|   |-- jpa-patterns/               # JPA/Hibernate 模式（新增）
|   |-- postgres-patterns/          # PostgreSQL 最佳化模式（新增）
|   |-- nutrient-document-processing/ # 基於 Nutrient API 的文件處理（新增）
|   |-- docs/examples/project-guidelines-template.md  # 專案專屬 skill 範本
|   |-- database-migrations/        # 資料庫遷移模式（Prisma、Drizzle、Django、Go）（新增）
|   |-- api-design/                 # REST API 設計、分頁、錯誤回應（新增）
|   |-- deployment-patterns/        # CI/CD、Docker、健康檢查、回滾（新增）
|   |-- docker-patterns/            # Docker Compose、網路、Volume、容器安全（新增）
|   |-- e2e-testing/                # Playwright E2E 模式與 Page Object Model（新增）
|   |-- content-hash-cache-pattern/  # 用於檔案處理的 SHA-256 內容雜湊快取（新增）
|   |-- cost-aware-llm-pipeline/     # LLM 成本最佳化、模型路由、預算追蹤（新增）
|   |-- regex-vs-llm-structured-text/ # 文字解析：正規表示式與 LLM 選型決策框架（新增）
|   |-- swift-actor-persistence/     # 基於 Actor 的 Swift 執行緒安全資料持久化（新增）
|   |-- swift-protocol-di-testing/   # 基於 Protocol 的依賴注入，實作可測試 Swift 程式碼（新增）
|   |-- search-first/               # 先調研再寫程式碼工作流（新增）
|   |-- skill-stocktake/            # Skill 與 command 品質稽核（新增）
|   |-- liquid-glass-design/         # iOS 26 Liquid Glass 設計系統（新增）
|   |-- foundation-models-on-device/ # 基於 Apple FoundationModels 的端側大型模型（新增）
|   |-- swift-concurrency-6-2/       # Swift 6.2 簡潔並行程式設計（新增）
|   |-- perl-patterns/              # 現代 Perl 5.36+ 慣用寫法與最佳實務（新增）
|   |-- perl-security/              # Perl 安全模式、taint mode、安全 I/O（新增）
|   |-- perl-testing/               # 基於 Test2::V0、prove、Devel::Cover 的 Perl TDD（新增）
|   |-- autonomous-loops/           # 自主迴圈模式：序列管線、PR 迴圈、DAG 編排（新增）
|   |-- plankton-code-quality/      # 基於 Plankton hook 的即時程式碼品質管控（新增）
|
|-- commands/         # 傳統斜線命令相容層；請優先使用 skills/
|   |-- tdd.md              # /tdd - 測試驅動開發
|   |-- plan.md             # /plan - 實作規劃
|   |-- e2e.md              # /e2e - 產生 E2E 測試
|   |-- code-review.md      # /code-review - 程式碼品質審查
|   |-- build-fix.md        # /build-fix - 修復建置錯誤
|   |-- refactor-clean.md   # /refactor-clean - 清理無效程式碼
|   |-- learn.md            # /learn - Session 中擷取模式（詳細指南）
|   |-- learn-eval.md       # /learn-eval - 擷取、評估並儲存模式（新增）
|   |-- checkpoint.md       # /checkpoint - 儲存驗證狀態（詳細指南）
|   |-- verify.md           # /verify - 執行驗證迴圈（詳細指南）
|   |-- setup-pm.md         # /setup-pm - 設定套件管理器
|   |-- go-review.md        # /go-review - Go 程式碼審查（新增）
|   |-- go-test.md          # /go-test - Go TDD 工作流（新增）
|   |-- go-build.md         # /go-build - 修復 Go 建置錯誤（新增）
|   |-- skill-create.md     # /skill-create - 從 Git 歷史產生 skill（新增）
|   |-- instinct-status.md  # /instinct-status - 檢視已學習 instinct（新增）
|   |-- instinct-import.md  # /instinct-import - 匯入 instinct（新增）
|   |-- instinct-export.md  # /instinct-export - 匯出 instinct（新增）
|   |-- evolve.md           # /evolve - 將 instinct 聚類為 skill
|   |-- prune.md            # /prune - 刪除過期待處理 instinct（新增）
|   |-- pm2.md              # /pm2 - PM2 服務生命週期管理（新增）
|   |-- multi-plan.md       # /multi-plan - 多 agent 任務分解（新增）
|   |-- multi-execute.md    # /multi-execute - 多 agent 工作流編排（新增）
|   |-- multi-backend.md    # /multi-backend - 後端多服務編排（新增）
|   |-- multi-frontend.md   # /multi-frontend - 前端多服務編排（新增）
|   |-- multi-workflow.md   # /multi-workflow - 通用多服務工作流（新增）
|   |-- orchestrate.md      # /orchestrate - 多 agent 協同調度
|   |-- sessions.md         # /sessions - Session 歷史管理
|   |-- eval.md             # /eval - 按標準評估
|   |-- test-coverage.md    # /test-coverage - 測試覆蓋率分析
|   |-- update-docs.md      # /update-docs - 更新文件
|   |-- update-codemaps.md  # /update-codemaps - 更新程式碼映射
|   |-- python-review.md    # /python-review - Python 程式碼審查（新增）
|
|-- rules/            # 必須遵守的規範（複製到 ~/.claude/rules/）
|   |-- README.md            # 結構概覽與安裝指南
|   |-- common/              # 與語言無關的通用原則
|   |   |-- coding-style.md    # 不可變性、檔案組織規範
|   |   |-- git-workflow.md    # Commit 格式、PR 流程
|   |   |-- testing.md         # TDD、80% 覆蓋率要求
|   |   |-- performance.md     # 模型選擇、上下文管理
|   |   |-- patterns.md        # 設計模式、專案骨架
|   |   |-- hooks.md           # Hook 架構、TodoWrite
|   |   |-- agents.md          # 子 agent 委派時機
|   |   |-- security.md        # 強制安全檢查
|   |-- typescript/          # TypeScript/JavaScript 專屬規範
|   |-- python/              # Python 專屬規範
|   |-- golang/              # Go 專屬規範
|   |-- swift/               # Swift 專屬規範
|   |-- php/                 # PHP 專屬規範（新增）
|
|-- hooks/            # 基於觸發器的自動化邏輯
|   |-- README.md                 # Hook 文件、使用範例與自訂指南
|   |-- hooks.json                # 全部 hook 設定（PreToolUse、PostToolUse、Stop 等）
|   |-- memory-persistence/       # Session 生命週期 hook（詳細指南）
|   |-- strategic-compact/        # 上下文壓縮建議（詳細指南）
|
|-- scripts/          # 跨平台 Node.js 腳本（新增）
|   |-- lib/                     # 共用工具庫
|   |   |-- utils.js             # 跨平台檔案 / 路徑 / 系統工具
|   |   |-- package-manager.js   # 套件管理器偵測與選擇
|   |-- hooks/                   # Hook 實作
|   |   |-- session-start.js     # Session 啟動時載入上下文
|   |   |-- session-end.js       # Session 結束時儲存狀態
|   |   |-- pre-compact.js       # 上下文壓縮前狀態儲存
|   |   |-- suggest-compact.js   # 策略性壓縮建議
|   |   |-- evaluate-session.js  # 從 session 中擷取模式
|   |-- setup-package-manager.js # 互動式套件管理器設定
|
|-- tests/            # 測試套件（新增）
|   |-- lib/                     # 工具庫測試
|   |-- hooks/                   # Hook 測試
|   |-- run-all.js               # 執行全部測試
|
|-- contexts/         # 動態注入的系統提示上下文（詳細指南）
|   |-- dev.md              # 開發模式上下文
|   |-- review.md           # 程式碼審查模式上下文
|   |-- research.md         # 研究 / 探索模式上下文
|
|-- examples/         # 設定與 session 範例
|   |-- CLAUDE.md             # 專案級設定範例
|   |-- user-CLAUDE.md        # 使用者級設定範例
|   |-- saas-nextjs-CLAUDE.md   # 真實 SaaS 專案（Next.js + Supabase + Stripe）
|   |-- go-microservice-CLAUDE.md # 真實 Go 微服務（gRPC + PostgreSQL）
|   |-- django-api-CLAUDE.md      # 真實 Django REST API（DRF + Celery）
|   |-- laravel-api-CLAUDE.md     # 真實 Laravel API（PostgreSQL + Redis）（新增）
|   |-- rust-api-CLAUDE.md        # 真實 Rust API（Axum + SQLx + PostgreSQL）（新增）
|
|-- mcp-configs/      # MCP 伺服器設定
|   |-- mcp-servers.json    # GitHub、Supabase、Vercel、Railway 等設定
|
|-- marketplace.json  # 自託管 marketplace 設定（用於 /plugin marketplace add）
```

---

## 生態系統工具

### Skill 建立器

兩種從你的倉庫產生 Claude Code skill 的方法：

#### 選項 A：本機分析（內建）

使用 `/skill-create` 命令進行本機分析，無需外部服務：

```bash
/skill-create                    # 分析目前倉庫
/skill-create --instincts        # 同時為 continuous-learning-v2 產生 instinct
```

這會在本機分析你的 git 歷史並產生 SKILL.md 檔案。

#### 選項 B：GitHub App（進階）

用於進階功能（10k+ commit、自動 PR、團隊共享）：

[安裝 GitHub App](https://github.com/apps/skill-creator) | [ecc.tools](https://ecc.tools)

```bash
# 在任何 issue 上留言：
/skill-creator analyze

# 或在推送到預設分支時自動觸發
```

兩個選項都會建立：
- **SKILL.md 檔案** - 可直接用於 Claude Code 的 skill
- **Instinct 集合** - 用於 continuous-learning-v2
- **模式擷取** - 從你的 commit 歷史中學習

### AgentShield — 安全稽核工具

> 於 Claude Code 黑客松（Cerebral Valley x Anthropic，2026 年 2 月）開發完成。包含 1282 項測試、98% 覆蓋率、102 條靜態分析規則。

掃描你的 Claude Code 設定，偵測漏洞、錯誤設定與注入風險。

```bash
# 快速掃描（無需安裝）
npx ecc-agentshield scan

# 自動修復安全問題
npx ecc-agentshield scan --fix

# 以 3 個 Opus 4.6 agent 進行深度分析
npx ecc-agentshield scan --opus --stream

# 從零產生安全設定
npx ecc-agentshield init
```

**掃描範圍：** CLAUDE.md、settings.json、MCP 設定、hook、agent 定義與 skill 模組，涵蓋 5 大類別——密鑰偵測（14 種模式）、權限稽核、hook 注入分析、MCP 伺服器風險評估、agent 設定審查。

**`--opus` 參數**：啟動 3 個 Claude Opus 4.6 agent 組成紅隊 / 藍隊 / 稽核管線。攻擊者尋找利用鏈，防禦者評估防護機制，稽核者綜合產出優先序風險報告。採用對抗推理，而非單純模式匹配。

**輸出格式：** 終端（彩色等級 A-F）、JSON（CI 管線）、Markdown、HTML。發現嚴重問題時回傳退出碼 2，可用於建置門禁。

在 Claude Code 中使用 `/security-scan` 執行，或透過 [GitHub Action](https://github.com/affaan-m/agentshield) 整合到 CI。

[GitHub](https://github.com/affaan-m/agentshield) | [npm](https://www.npmjs.com/package/ecc-agentshield)

### 持續學習 v2

基於 instinct 的學習系統會自動學習你的模式：

```bash
/instinct-status        # 顯示附帶信心評分的已學習 instinct
/instinct-import <file> # 從他人匯入 instinct
/instinct-export        # 匯出你的 instinct 以供分享
/evolve                 # 將相關 instinct 聚類為 skill
```

完整文件請參閱 `skills/continuous-learning-v2/`。
僅當你明確需要傳統 v1 Stop-hook learned-skill 流程時，才保留 `continuous-learning/`。

---

## 環境需求

### Claude Code CLI 版本

**最低版本：v2.1.0 或更高**

由於 plugin 系統處理 hook 的機制發生變更，本 plugin 要求 Claude Code CLI 版本不低於 v2.1.0。

查看目前版本：
```bash
claude --version
```

### 重要提示：Hook 自動載入機制

> WARNING: **貢獻者請注意：** 請勿在 `.claude-plugin/plugin.json` 中新增 `"hooks"` 欄位。這已透過迴歸測試強制執行。

Claude Code v2.1+ 會**依照慣例自動載入**已安裝 plugin 中的 `hooks/hooks.json`。若在 `plugin.json` 中明確宣告該檔案，會觸發重複偵測錯誤：

```
Duplicate hooks file detected: ./hooks/hooks.json resolves to already-loaded file
```

**歷史說明：** 此問題曾在本倉庫中引發多次「修復-回滾」循環（[#29](https://github.com/affaan-m/everything-claude-code/issues/29)、[#52](https://github.com/affaan-m/everything-claude-code/issues/52)、[#103](https://github.com/affaan-m/everything-claude-code/issues/103)）。因 Claude Code 版本間行為變更導致混淆，現已新增迴歸測試，防止此問題再度出現。

---

## 安裝

### 選項 1：作為 Plugin 安裝（推薦）

使用本倉庫的最簡單方式——作為 Claude Code plugin 安裝：

```bash
# 將本倉庫新增為 marketplace
/plugin marketplace add https://github.com/affaan-m/everything-claude-code

# 安裝 plugin
/plugin install ecc@ecc
```

或直接新增到你的 `~/.claude/settings.json`：

```json
{
  "extraKnownMarketplaces": {
    "ecc": {
      "source": {
        "source": "github",
        "repo": "affaan-m/everything-claude-code"
      }
    }
  },
  "enabledPlugins": {
    "ecc@ecc": true
  }
}
```

這讓你可以即時存取所有 command、agent、skill 和 hook。

> **注意：** Claude Code plugin 系統不支援透過 plugin 發佈 `rules`（[上游限制](https://code.claude.com/docs/en/plugins-reference)）。你需要手動安裝 rule：
>
> ```bash
> # 首先 clone 倉庫
> git clone https://github.com/affaan-m/everything-claude-code.git
>
> # 方案 A：使用者級 rule（對所有專案生效）
> mkdir -p ~/.claude/rules
> cp -r everything-claude-code/rules/common ~/.claude/rules/
> cp -r everything-claude-code/rules/typescript ~/.claude/rules/   # 選擇你使用的技術棧
> cp -r everything-claude-code/rules/python ~/.claude/rules/
> cp -r everything-claude-code/rules/golang ~/.claude/rules/
> cp -r everything-claude-code/rules/php ~/.claude/rules/
>
> # 方案 B：專案級 rule（僅對目前專案生效）
> mkdir -p .claude/rules
> cp -r everything-claude-code/rules/common .claude/rules/
> cp -r everything-claude-code/rules/typescript .claude/rules/     # 選擇你使用的技術棧
> ```

---

### 選項 2：手動安裝

如果你偏好手動控制安裝內容：

```bash
# Clone 倉庫
git clone https://github.com/affaan-m/everything-claude-code.git

# 將 agent 複製到你的 Claude 設定目錄
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 複製 rule 目錄（通用 + 特定語言）
mkdir -p ~/.claude/rules
cp -r everything-claude-code/rules/common ~/.claude/rules/
cp -r everything-claude-code/rules/typescript ~/.claude/rules/   # 選擇你使用的技術棧
cp -r everything-claude-code/rules/python ~/.claude/rules/
cp -r everything-claude-code/rules/golang ~/.claude/rules/
cp -r everything-claude-code/rules/php ~/.claude/rules/

# 優先複製 skill 模組（主要工作流介面）
# 新使用者推薦：僅複製核心 / 通用 skill
cp -r everything-claude-code/.agents/skills/* ~/.claude/skills/
cp -r everything-claude-code/skills/search-first ~/.claude/skills/

# 選擇性：僅在需要時新增細分領域 / 框架專屬 skill
# for s in django-patterns django-tdd laravel-patterns springboot-patterns; do
# cp -r everything-claude-code/skills/$s ~/.claude/skills/
# done

# 選擇性：遷移期間保留傳統斜線命令相容性
mkdir -p ~/.claude/commands
cp everything-claude-code/commands/*.md ~/.claude/commands/
```

#### 將 hook 設定新增到 settings.json

將 `hooks/hooks.json` 中的 hook 設定複製到你的 `~/.claude/settings.json` 檔案中。

#### 設定 MCP 服務

從 `mcp-configs/mcp-servers.json` 中複製需要的 MCP 伺服器定義，貼到官方 Claude Code 設定檔 `~/.claude/settings.json` 中；若需要倉庫本機的 MCP 存取權限，可貼到專案級設定檔 `.mcp.json` 中。

如果你已自行執行 ECC 綁定的 MCP 服務，設定以下環境變數：

```bash
export ECC_DISABLED_MCPS="github,context7,exa,playwright,sequential-thinking,memory"
```

ECC 管理的安裝程式和 Codex 同步流程將跳過或移除這些服務，避免重複新增。

**重要提示：** 將設定中的 `YOUR_*_HERE` 預留位置替換為你真實的 API 金鑰。

---

## 關鍵概念

### Agent

子 agent 以有限範圍處理委派的任務。範例：

```markdown
---
name: code-reviewer
description: Reviews code for quality, security, and maintainability
tools: ["Read", "Grep", "Glob", "Bash"]
model: opus
---

You are a senior code reviewer...
```

### Skill

Skill 是主要的工作流介面。可以直接呼叫、自動建議，並可被 agent 重複使用。ECC 在遷移期間仍會提供 `commands/`，但新的工作流開發應優先放在 `skills/` 中。

```markdown
# TDD Workflow

1. Define interfaces first
2. Write failing tests (RED)
3. Implement minimal code (GREEN)
4. Refactor (IMPROVE)
5. Verify 80%+ coverage
```

### Hook

Hook 會在工具事件時觸發。範例——對 console.log 發出警告：

```json
{
  "matcher": "tool == \"Edit\" && tool_input.file_path matches \"\\\\.(ts|tsx|js|jsx)$\"",
  "hooks": [{
    "type": "command",
    "command": "#!/bin/bash\ngrep -n 'console\\.log' \"$file_path\" && echo '[Hook] Remove console.log' >&2"
  }]
}
```

### Rule

Rule 是必須始終遵守的指引，組織為 `common/`（語言無關）+ 特定語言目錄：

```
rules/
  common/          # 通用原則（必裝）
  typescript/      # TS/JS 專屬模式與工具
  python/          # Python 專屬模式與工具
  golang/          # Go 專屬模式與工具
  swift/           # Swift 專屬模式與工具
  php/             # PHP 專屬模式與工具
```

詳見 [`rules/README.md`](../../rules/README.md) 了解安裝與結構細節。

---

## 該使用哪個 Agent？

不確定從哪裡開始？使用此快速參考。Skill 是標準的工作流介面；以下的斜線命令是大多數使用者已熟悉的相容形式。

| 我想要... | 使用此命令 | 使用的 agent |
|-----------|----------|-------------|
| 規劃新功能 | `/ecc:plan "Add auth"` | planner |
| 設計系統架構 | `/ecc:plan` + architect agent | architect |
| 先寫測試再寫程式碼 | `/tdd` | tdd-guide |
| 審查剛寫的程式碼 | `/code-review` | code-reviewer |
| 修復失敗的建置 | `/build-fix` | build-error-resolver |
| 執行端對端測試 | `/e2e` | e2e-runner |
| 尋找安全漏洞 | `/security-scan` | security-reviewer |
| 移除無效程式碼 | `/refactor-clean` | refactor-cleaner |
| 更新文件 | `/update-docs` | doc-updater |
| 審查 Go 程式碼 | `/go-review` | go-reviewer |
| 審查 Python 程式碼 | `/python-review` | python-reviewer |
| 審查 TypeScript/JavaScript 程式碼 | *（直接呼叫 `typescript-reviewer`）* | typescript-reviewer |
| 稽核資料庫查詢 | *（自動委派）* | database-reviewer |

### 常見工作流

以下顯示的斜線命令形式，是因為它們仍然是最快速且最熟悉的進入點。底層而言，ECC 正在將這些工作流轉向以 skill 為優先的定義方式。

**開始新功能：**
```
/ecc:plan "Add user authentication with OAuth"
                                              → planner 建立實作藍圖
/tdd                                          → tdd-guide 強制先寫測試
/code-review                                  → code-reviewer 檢查你的成果
```

**修復 Bug：**
```
/tdd                                          → tdd-guide：寫一個重現 bug 的失敗測試
                                              → 實作修復，驗證測試通過
/code-review                                  → code-reviewer：捕捉迴歸問題
```

**準備上線：**
```
/security-scan                                → security-reviewer：OWASP Top 10 稽核
/e2e                                          → e2e-runner：關鍵使用者流程測試
/test-coverage                                → 驗證 80%+ 覆蓋率
```

---

## 常見問題

<details>
<summary><b>如何查看已安裝哪些 agent / command？</b></summary>

```bash
/plugin list ecc@ecc
```

這會顯示來自 plugin 的所有可用 agent、command 和 skill。
</details>

<details>
<summary><b>我的 hook 無法運作 / 出現「Duplicate hooks file」錯誤</b></summary>

這是最常見的問題。**請勿在 `.claude-plugin/plugin.json` 中新增 `"hooks"` 欄位。** Claude Code v2.1+ 會自動從已安裝的 plugin 載入 `hooks/hooks.json`。明確宣告會導致重複偵測錯誤。參閱 [#29](https://github.com/affaan-m/everything-claude-code/issues/29)、[#52](https://github.com/affaan-m/everything-claude-code/issues/52)、[#103](https://github.com/affaan-m/everything-claude-code/issues/103)。
</details>

<details>
<summary><b>我可以在自訂 API endpoint 或模型閘道上使用 ECC 搭配 Claude Code 嗎？</b></summary>

可以。ECC 不會寫死 Anthropic 託管的傳輸設定。它透過 Claude Code 正常的 CLI / plugin 介面在本機執行，因此可搭配：

- Anthropic 託管的 Claude Code
- 使用 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN` 的官方 Claude Code 閘道設定
- 相容的自訂 endpoint，只要使用 Claude Code 預期的 Anthropic API 即可

最小範例：

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```

如果你的閘道重新映射模型名稱，請在 Claude Code 中設定而非在 ECC 中。ECC 的 hook、skill、command 和 rule 在 `claude` CLI 正常運作後，對模型供應商是無感的。

官方參考文件：
- [Claude Code LLM 閘道文件](https://docs.anthropic.com/en/docs/claude-code/llm-gateway)
- [Claude Code 模型設定文件](https://docs.anthropic.com/en/docs/claude-code/model-config)

</details>

<details>
<summary><b>我的上下文視窗正在縮小 / Claude 用盡了上下文</b></summary>

太多 MCP 伺服器會吃掉你的上下文。每個 MCP 工具描述都會從你的 200k 視窗消耗 token，可能將其縮減至約 70k。

**修復方式：** 為每個專案停用未使用的 MCP：
```json
// 在你的專案 .claude/settings.json 中
{
  "disabledMcpServers": ["supabase", "railway", "vercel"]
}
```

保持啟用的 MCP 少於 10 個，活動工具少於 80 個。
</details>

<details>
<summary><b>我可以只使用部分元件（例如只要 agent）嗎？</b></summary>

可以。使用選項 2（手動安裝）並僅複製你需要的內容：

```bash
# 只要 agent
cp everything-claude-code/agents/*.md ~/.claude/agents/

# 只要 rule
mkdir -p ~/.claude/rules/
cp -r everything-claude-code/rules/common ~/.claude/rules/
```

每個元件都是完全獨立的。
</details>

<details>
<summary><b>可以在 Cursor / OpenCode / Codex / Antigravity 中使用嗎？</b></summary>

可以。ECC 是跨平台的：
- **Cursor**：在 `.cursor/` 中有預轉換的設定。參閱 [Cursor IDE 支援](#cursor-ide-支援)。
- **Gemini CLI**：透過 `.gemini/GEMINI.md` 及共享安裝程式管道的實驗性專案本機支援。
- **OpenCode**：在 `.opencode/` 中有完整 plugin 支援。參閱 [OpenCode 支援](#opencode-支援)。
- **Codex**：完整支援 macOS 應用程式和 CLI，搭配 adapter 偏移防護及 SessionStart 回退。參閱 PR [#257](https://github.com/affaan-m/everything-claude-code/pull/257)。
- **Antigravity**：在 `.agent/` 中有緊密整合的設定，支援工作流、skill 及扁平化 rule。參閱 [Antigravity 指南](../ANTIGRAVITY-GUIDE.md)。
- **非原生執行框架**：為 Grok 及類似介面提供手動回退路徑。參閱[手動適配指南](../MANUAL-ADAPTATION-GUIDE.md)。
- **Claude Code**：原生支援——這是主要目標。
</details>

<details>
<summary><b>如何貢獻新的 skill 或 agent？</b></summary>

參閱 [CONTRIBUTING.md](../../CONTRIBUTING.md)。簡短版本：
1. Fork 倉庫
2. 在 `skills/your-skill-name/SKILL.md` 中建立你的 skill（含 YAML frontmatter）
3. 或在 `agents/your-agent.md` 中建立 agent
4. 提交 PR 並清楚描述它做什麼、何時使用
</details>

---

## 執行測試

Plugin 包含完整的測試套件：

```bash
# 執行所有測試
node tests/run-all.js

# 執行個別測試檔案
node tests/lib/utils.test.js
node tests/lib/package-manager.test.js
node tests/hooks/hooks.test.js
```

---

## 貢獻

**歡迎且鼓勵貢獻。**

本倉庫旨在成為社群資源。如果你有：
- 實用的 agent 或 skill
- 巧妙的 hook
- 更好的 MCP 設定
- 改進的 rule

請貢獻！請參閱 [CONTRIBUTING.md](../../CONTRIBUTING.md) 了解指引。

### 貢獻構想

- 特定語言 skill（Rust、C#、Kotlin、Java）——Go、Python、Perl、Swift 及 TypeScript 已內建
- 特定框架設定（Rails、FastAPI）——Django、NestJS、Spring Boot 及 Laravel 已內建
- DevOps agent（Kubernetes、Terraform、AWS、Docker）
- 測試策略（多種測試框架、視覺迴歸測試）
- 領域專屬知識庫（機器學習、資料工程、行動端開發）

---

## Cursor IDE 支援

ECC 提供**完整的 Cursor IDE 支援**，包含 hook、rule、agent、skill、command 及 MCP 設定，均已適配 Cursor 的原生格式。

### 快速開始（Cursor）

```bash
# macOS/Linux
./install.sh --target cursor typescript
./install.sh --target cursor python golang swift php
```

```powershell
# Windows PowerShell
.\install.ps1 --target cursor typescript
.\install.ps1 --target cursor python golang swift php
```

### 包含內容

| 元件 | 數量 | 詳情 |
|------|------|------|
| Hook 事件 | 15 | sessionStart、beforeShellExecution、afterFileEdit、beforeMCPExecution、beforeSubmitPrompt 及另外 10 個 |
| Hook 腳本 | 16 | 透過共享 adapter 委派至 `scripts/hooks/` 的輕量 Node.js 腳本 |
| Rule | 34 | 9 個通用（alwaysApply）+ 25 個特定語言（TypeScript、Python、Go、Swift、PHP）|
| Agent | 共享 | 透過根目錄的 AGENTS.md（Cursor 原生讀取）|
| Skill | 共享 + 捆綁 | 透過根目錄 AGENTS.md 及 `.cursor/skills/` 中的翻譯附加內容 |
| Command | 共享 | 若已安裝，位於 `.cursor/commands/` |
| MCP 設定 | 共享 | 若已安裝，位於 `.cursor/mcp.json` |

### Hook 架構（DRY Adapter 模式）

Cursor 擁有**比 Claude Code 更多的 hook 事件**（20 vs 8）。`.cursor/hooks/adapter.js` 模組將 Cursor 的 stdin JSON 轉換為 Claude Code 的格式，使現有的 `scripts/hooks/*.js` 可以在不重複的情況下重複使用。

```
Cursor stdin JSON → adapter.js → 轉換 → scripts/hooks/*.js
                                        （與 Claude Code 共享）
```

關鍵 hook：
- **beforeShellExecution** — 阻擋在 tmux 外執行開發伺服器（exit 2）、git push 審查
- **afterFileEdit** — 自動格式化 + TypeScript 檢查 + console.log 警告
- **beforeSubmitPrompt** — 偵測提示中的密鑰（sk-、ghp_、AKIA 模式）
- **beforeTabFileRead** — 阻擋 Tab 讀取 .env、.key、.pem 檔案（exit 2）
- **beforeMCPExecution / afterMCPExecution** — MCP 稽核記錄

### Rule 格式

Cursor rule 使用含 `description`、`globs` 及 `alwaysApply` 的 YAML frontmatter：

```yaml
---
description: "TypeScript coding style extending common rules"
globs: ["**/*.ts", "**/*.tsx", "**/*.js", "**/*.jsx"]
alwaysApply: false
---
```

---

## Codex macOS 應用程式 + CLI 支援

ECC 為 macOS 應用程式和 CLI 提供**一流的 Codex 支援**，包含參考設定、Codex 專屬 AGENTS.md 補充及共享 skill。

### 快速開始（Codex 應用程式 + CLI）

```bash
# 在倉庫中執行 Codex CLI — AGENTS.md 和 .codex/ 會被自動偵測
codex

# 自動設定：將 ECC 資產（AGENTS.md、skill、MCP 伺服器）同步到 ~/.codex
npm install && bash scripts/sync-ecc-to-codex.sh
# 或：pnpm install && bash scripts/sync-ecc-to-codex.sh
# 或：yarn install && bash scripts/sync-ecc-to-codex.sh
# 或：bun install && bash scripts/sync-ecc-to-codex.sh

# 或手動：將參考設定複製到你的家目錄
cp .codex/config.toml ~/.codex/config.toml
```

同步腳本會使用**僅新增**策略，安全地將 ECC MCP 伺服器合併到你現有的 `~/.codex/config.toml` 中——永遠不會移除或修改你現有的伺服器。使用 `--dry-run` 預覽變更，或使用 `--update-mcp` 強制將 ECC 伺服器更新至最新推薦設定。

對於 Context7，ECC 使用標準 Codex 區段名稱 `[mcp_servers.context7]`，同時仍啟動 `@upstash/context7-mcp` 套件。如果你已有舊版 `[mcp_servers.context7-mcp]` 條目，`--update-mcp` 會將其遷移至標準區段名稱。

Codex macOS 應用程式：
- 開啟本倉庫作為你的工作區。
- 根目錄的 `AGENTS.md` 會被自動偵測。
- `.codex/config.toml` 和 `.codex/agents/*.toml` 最適合保持為專案本機設定。
- 參考 `.codex/config.toml` 刻意不鎖定 `model` 或 `model_provider`，因此 Codex 會使用其自身的目前預設值，除非你覆寫它。
- 選擇性：將 `.codex/config.toml` 複製到 `~/.codex/config.toml` 作為全域預設值；除非你也複製 `.codex/agents/`，否則多 agent 角色檔案請保持為專案本機。

### 包含內容

| 元件 | 數量 | 詳情 |
|------|------|------|
| Config | 1 | `.codex/config.toml` — 頂層核准 / 沙箱 / web_search、MCP 伺服器、通知、設定檔 |
| AGENTS.md | 2 | 根目錄（通用）+ `.codex/AGENTS.md`（Codex 專屬補充）|
| Skill | 30 | `.agents/skills/` — 每個 skill 含 SKILL.md + agents/openai.yaml |
| MCP 伺服器 | 6 | GitHub、Context7、Exa、Memory、Playwright、Sequential Thinking（透過 `--update-mcp` 同步可達 7 個，含 Supabase）|
| Profile | 2 | `strict`（唯讀沙箱）和 `yolo`（完全自動核准）|
| Agent 角色 | 3 | `.codex/agents/` — explorer、reviewer、docs-researcher |

### Skill

位於 `.agents/skills/` 的 skill 會被 Codex 自動載入：

| Skill | 說明 |
|-------|------|
| api-design | REST API 設計模式 |
| article-writing | 從筆記與語音參考進行長篇寫作 |
| backend-patterns | API 設計、資料庫、快取 |
| brand-voice | 從真實內容衍生的寫作風格設定檔 |
| bun-runtime | Bun 作為執行時期、套件管理器、打包器及測試執行器 |
| claude-api | 用於 Python 和 TypeScript 的 Anthropic Claude API 模式 |
| coding-standards | 通用編碼標準 |
| content-engine | 平台原生社群內容與重製 |
| crosspost | 跨 X、LinkedIn、Threads 的多平台內容發佈 |
| deep-research | 多來源研究，含綜合分析與來源引用 |
| dmux-workflows | 使用 tmux 面板管理器的多 agent 編排 |
| documentation-lookup | 透過 Context7 MCP 取得最新的函式庫與框架文件 |
| e2e-testing | Playwright E2E 測試 |
| eval-harness | 評估驅動開發 |
| everything-claude-code | 本專案的開發慣例與模式 |
| exa-search | 透過 Exa MCP 進行網頁、程式碼、公司研究的神經搜尋 |
| fal-ai-media | 統一的圖片、影片及音訊媒體生成 |
| frontend-patterns | React/Next.js 模式 |
| frontend-slides | HTML 簡報、PPTX 轉換、視覺風格探索 |
| investor-materials | 簡報、備忘錄、模型及單頁摘要 |
| investor-outreach | 客製化觸及、跟進及介紹文案 |
| market-research | 附來源引用的市場與競品研究 |
| mcp-server-patterns | 使用 Node/TypeScript SDK 建置 MCP 伺服器 |
| nextjs-turbopack | Next.js 16+ 和 Turbopack 增量打包 |
| security-review | 全面安全檢查清單 |
| strategic-compact | 上下文管理 |
| tdd-workflow | 測試驅動開發，80%+ 覆蓋率 |
| verification-loop | 建置、測試、lint、typecheck、安全 |
| video-editing | 使用 FFmpeg 和 Remotion 的 AI 輔助影片編輯工作流 |
| x-api | X/Twitter API 整合，用於發文與分析 |

### 主要限制

Codex **尚未提供與 Claude 相當的 hook 執行一致性**。ECC 在此的強制執行是基於指令的，透過 `AGENTS.md`、選擇性的 `model_instructions_file` 覆寫，以及沙箱 / 核准設定。

### 多 Agent 支援

目前 Codex 建置支援穩定的多 agent 工作流。

- 在 `.codex/config.toml` 中啟用 `features.multi_agent = true`
- 在 `[agents.<name>]` 下定義角色
- 將每個角色指向 `.codex/agents/` 下的檔案
- 在 CLI 中使用 `/agent` 檢視或引導子 agent

ECC 附帶三個範例角色設定：

| 角色 | 用途 |
|------|------|
| `explorer` | 編輯前的唯讀程式碼庫證據蒐集 |
| `reviewer` | 正確性、安全性及遺漏測試審查 |
| `docs_researcher` | 發布 / 文件變更前的文件與 API 驗證 |

---

## OpenCode 支援

ECC 提供**完整的 OpenCode 支援**，包含 plugin 和 hook。

### 快速開始

```bash
# 安裝 OpenCode
npm install -g opencode

# 在倉庫根目錄執行
opencode
```

設定會從 `.opencode/opencode.json` 自動偵測。

### 功能對等

| 功能 | Claude Code | OpenCode | 狀態 |
|------|------------|----------|------|
| Agent | 通過：47 個 agent | 通過：12 個 agent | **Claude Code 領先** |
| Command | 通過：79 個 command | 通過：31 個 command | **Claude Code 領先** |
| Skill | 通過：181 個 skill | 通過：37 個 skill | **Claude Code 領先** |
| Hook | 通過：8 種事件類型 | 通過：11 種事件 | **OpenCode 更多！** |
| Rule | 通過：29 條 rule | 通過：13 條指令 | **Claude Code 領先** |
| MCP 伺服器 | 通過：14 個伺服器 | 通過：完整 | **完全對等** |
| 自訂工具 | 通過：透過 hook | 通過：6 個原生工具 | **OpenCode 更好** |

### 透過 Plugin 的 Hook 支援

OpenCode 的 plugin 系統比 Claude Code 更精密，擁有 20+ 種事件類型：

| Claude Code Hook | OpenCode Plugin 事件 |
|-----------------|----------------------|
| PreToolUse | `tool.execute.before` |
| PostToolUse | `tool.execute.after` |
| Stop | `session.idle` |
| SessionStart | `session.created` |
| SessionEnd | `session.deleted` |

**額外的 OpenCode 事件**：`file.edited`、`file.watcher.updated`、`message.updated`、`lsp.client.diagnostics`、`tui.toast.show` 等。

### 可用的斜線命令適配層（31+）

| 命令 | 說明 |
|------|------|
| `/plan` | 建立實作計畫 |
| `/tdd` | 強制 TDD 工作流 |
| `/code-review` | 審查程式碼變更 |
| `/build-fix` | 修復建置錯誤 |
| `/e2e` | 產生 E2E 測試 |
| `/refactor-clean` | 移除無效程式碼 |
| `/orchestrate` | 多 agent 工作流 |
| `/learn` | 從 session 擷取模式 |
| `/checkpoint` | 儲存驗證狀態 |
| `/verify` | 執行驗證迴圈 |
| `/eval` | 按標準評估 |
| `/update-docs` | 更新文件 |
| `/update-codemaps` | 更新程式碼映射 |
| `/test-coverage` | 分析覆蓋率 |
| `/go-review` | Go 程式碼審查 |
| `/go-test` | Go TDD 工作流 |
| `/go-build` | 修復 Go 建置錯誤 |
| `/python-review` | Python 程式碼審查（PEP 8、型別提示、安全）|
| `/multi-plan` | 多模型協作規劃 |
| `/multi-execute` | 多模型協作執行 |
| `/multi-backend` | 後端多模型工作流 |
| `/multi-frontend` | 前端多模型工作流 |
| `/multi-workflow` | 完整多模型開發工作流 |
| `/pm2` | 自動產生 PM2 服務命令 |
| `/sessions` | 管理 session 歷史 |
| `/skill-create` | 從 git 產生 skill |
| `/instinct-status` | 檢視已學習 instinct |
| `/instinct-import` | 匯入 instinct |
| `/instinct-export` | 匯出 instinct |
| `/evolve` | 將 instinct 聚類為 skill |
| `/promote` | 將專案 instinct 提升為全域範圍 |
| `/projects` | 列出已知專案與 instinct 統計 |
| `/prune` | 刪除過期的待處理 instinct（30 天 TTL）|
| `/learn-eval` | 儲存前擷取並評估模式 |
| `/setup-pm` | 設定套件管理器 |
| `/harness-audit` | 稽核執行框架可靠性、評估準備度及風險態勢 |
| `/loop-start` | 啟動受控的 agent 迴圈執行模式 |
| `/loop-status` | 檢視活動迴圈狀態與 checkpoint |
| `/quality-gate` | 為路徑或整個倉庫執行品質閘門檢查 |
| `/model-route` | 按複雜度與預算將任務路由至模型 |

### Plugin 安裝

**選項 1：直接使用**
```bash
cd everything-claude-code
opencode
```

**選項 2：作為 npm 套件安裝**
```bash
npm install ecc-universal
```

然後新增到你的 `opencode.json`：
```json
{
  "plugin": ["ecc-universal"]
}
```

該 npm plugin 條目啟用 ECC 發佈的 OpenCode plugin 模組（hook / 事件及 plugin 工具）。
它**不會**自動將 ECC 的完整 command / agent / instruction 目錄新增到你的專案設定中。

要取得完整的 ECC OpenCode 設定，可以：
- 在本倉庫中執行 OpenCode，或
- 將捆綁的 `.opencode/` 設定資產複製到你的專案中，並在 `opencode.json` 中連結 `instructions`、`agent` 及 `command` 條目

### 文件

- **遷移指南**：`.opencode/MIGRATION.md`
- **OpenCode Plugin README**：`.opencode/README.md`
- **整合 Rule**：`.opencode/instructions/INSTRUCTIONS.md`
- **LLM 文件**：`llms.txt`（完整的 OpenCode LLM 文件）

---

## 跨工具功能對等

ECC 是**第一個最大化每個主要 AI 編碼工具的 plugin**。以下是各執行框架的比較：

| 功能 | Claude Code | Cursor IDE | Codex CLI | OpenCode |
|------|------------|------------|-----------|----------|
| **Agent** | 47 | 共享（AGENTS.md）| 共享（AGENTS.md）| 12 |
| **Command** | 79 | 共享 | 基於指令 | 31 |
| **Skill** | 181 | 共享 | 10（原生格式）| 37 |
| **Hook 事件** | 8 種類型 | 15 種類型 | 尚無 | 11 種類型 |
| **Hook 腳本** | 20+ 個腳本 | 16 個腳本（DRY adapter）| 不適用 | Plugin hook |
| **Rule** | 34（通用 + 語言）| 34（YAML frontmatter）| 基於指令 | 13 條指令 |
| **自訂工具** | 透過 hook | 透過 hook | 不適用 | 6 個原生工具 |
| **MCP 伺服器** | 14 | 共享（mcp.json）| 7（透過 TOML 解析器自動合併）| 完整 |
| **設定格式** | settings.json | hooks.json + rules/ | config.toml | opencode.json |
| **上下文檔案** | CLAUDE.md + AGENTS.md | AGENTS.md | AGENTS.md | AGENTS.md |
| **密鑰偵測** | 基於 hook | beforeSubmitPrompt hook | 基於沙箱 | 基於 hook |
| **自動格式化** | PostToolUse hook | afterFileEdit hook | 不適用 | file.edited hook |
| **版本** | Plugin | Plugin | 參考設定 | 1.10.0 |

**關鍵架構決策：**
- 根目錄的 **AGENTS.md** 是通用的跨工具檔案（所有 4 種工具都讀取）
- **DRY adapter 模式**讓 Cursor 重複使用 Claude Code 的 hook 腳本而不需複製
- **Skill 格式**（含 YAML frontmatter 的 SKILL.md）可在 Claude Code、Codex 及 OpenCode 間通用
- Codex 缺少 hook 的情況，透過 `AGENTS.md`、選擇性的 `model_instructions_file` 覆寫及沙箱權限來彌補

---

## 背景

自實驗性推出以來，我一直在使用 Claude Code。2025 年 9 月，與 [@DRodriguezFX](https://x.com/DRodriguezFX) 一起使用 Claude Code 建構 [zenith.chat](https://zenith.chat)，贏得了 Anthropic x Forum Ventures 黑客松。

這些設定在多個生產應用程式中經過了實戰測試。

---

## Token 最佳化

若不管理 token 消耗，Claude Code 的使用成本可能很高。這些設定可以在不犧牲品質的情況下大幅降低成本。

### 建議設定

新增到 `~/.claude/settings.json`：

```json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50"
  }
}
```

| 設定 | 預設值 | 建議值 | 影響 |
|------|--------|--------|------|
| `model` | opus | **sonnet** | 約 60% 成本降低；可處理 80%+ 的程式設計任務 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 每次請求隱藏思考成本約降低 70% |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | 更早壓縮——在長 session 中品質更好 |

僅在需要深度架構推理時切換到 Opus：
```
/model opus
```

### 日常工作流命令

| 命令 | 何時使用 |
|------|----------|
| `/model sonnet` | 大多數任務的預設 |
| `/model opus` | 複雜架構、除錯、深度推理 |
| `/clear` | 不相關任務之間（免費、即時重設）|
| `/compact` | 在邏輯任務斷點時（研究完成、里程碑達成）|
| `/cost` | 監控 session 期間的 token 花費 |

### 策略性壓縮

`strategic-compact` skill（包含在此 plugin 中）會在邏輯斷點建議 `/compact`，而非依賴 95% 上下文時的自動壓縮。詳見 `skills/strategic-compact/SKILL.md` 的完整決策指南。

**何時壓縮：**
- 研究 / 探索完成後、實作開始前
- 完成里程碑後、開始下一個之前
- 除錯完成後、繼續功能開發前
- 嘗試失敗的方法後、嘗試新方法前

**何時不壓縮：**
- 實作進行中（你會遺失變數名稱、檔案路徑、部分狀態）

### 上下文視窗管理

**重要：** 不要同時啟用所有 MCP。每個 MCP 工具描述都會從你的 200k 視窗消耗 token，可能將其縮減至約 70k。

- 每個專案保持啟用的 MCP 少於 10 個
- 活動工具少於 80 個
- 在專案設定中使用 `disabledMcpServers` 停用未使用的

### Agent Teams 成本警告

Agent Teams 會產生多個上下文視窗。每個團隊成員獨立消耗 token。僅在平行化能帶來明確價值的任務中使用（多模組工作、平行審查）。對於簡單的序列任務，子 agent 更節省 token。

---

## WARNING: 重要說明

### Token 最佳化

達到每日上限？請參閱 **[Token 最佳化指南](../token-optimization.md)** 以取得建議設定與工作流技巧。

快速優化：

```json
// ~/.claude/settings.json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50",
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku"
  }
}
```

在不相關任務之間使用 `/clear`，在邏輯斷點使用 `/compact`，使用 `/cost` 監控花費。

### 客製化

這些設定適合我的工作流。你應該：
1. 從與你有共鳴的部分開始
2. 為你的技術棧進行修改
3. 移除你不使用的
4. 新增你自己的模式

---

## 社群專案

基於 Everything Claude Code 建構或受其啟發的專案：

| 專案 | 說明 |
|------|------|
| [EVC](https://github.com/SaigonXIII/evc) | 行銷 agent 工作區——包含 42 條命令，面向內容營運、品牌管控與多通路發佈。[視覺化概覽](https://saigonxiii.github.io/evc)。|

用 ECC 做了專案？歡迎提交 PR 新增到這裡。

---

## 贊助者

本專案免費開源。贊助支持專案持續維護與功能迭代。

[**成為贊助者**](https://github.com/sponsors/affaan-m) | [贊助方案](../../SPONSORS.md) | [贊助計畫](../../SPONSORING.md)

---

## Star 歷史

[![Star History Chart](https://api.star-history.com/svg?repos=affaan-m/everything-claude-code&type=Date)](https://star-history.com/#affaan-m/everything-claude-code&Date)

---

## 連結

- **精簡指南（入門首選）：** [Everything Claude Code 精簡指南](https://x.com/affaanmustafa/status/2012378465664745795)
- **詳細指南（進階）：** [Everything Claude Code 完整版深度指南](https://x.com/affaanmustafa/status/2014040193557471352)
- **安全指南：** [安全指南](../../the-security-guide.md) | [推文詳解](https://x.com/affaanmustafa/status/2033263813387223421)
- **追蹤作者：** [@affaanmustafa](https://x.com/affaanmustafa)

---

## 授權條款

MIT - 自由使用，依需求修改，如果可以請回饋。

---

**如果這個倉庫對你有幫助，請給它一顆 Star。閱讀兩份指南。打造出色的作品。**

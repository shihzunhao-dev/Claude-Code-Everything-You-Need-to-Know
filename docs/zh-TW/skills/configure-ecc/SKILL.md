---
name: configure-ecc
description: Everything Claude Code 的互動式安裝精靈——引導使用者選擇並安裝 skill 和規則到使用者層級或專案層級目錄、驗證路徑，並可選擇性地最佳化已安裝的檔案。
origin: ECC
---

# 設定 Everything Claude Code（ECC）

Everything Claude Code 專案的互動式逐步安裝精靈。使用 `AskUserQuestion` 引導使用者選擇性安裝 skill 和規則，然後驗證正確性並提供最佳化。

## 何時啟用

- 使用者說「configure ecc」、「install ecc」、「setup everything claude code」或類似指令
- 使用者想從此專案選擇性安裝 skill 或規則
- 使用者想驗證或修復現有的 ECC 安裝
- 使用者想針對其專案最佳化已安裝的 skill 或規則

## 先決條件

此 skill 必須在啟用前可被 Claude Code 存取。兩種 bootstrap 方式：
1. **透過 plugin**：`/plugin install ecc@ecc`——plugin 會自動載入此 skill
2. **手動**：只複製此 skill 到 `~/.claude/skills/configure-ecc/SKILL.md`，然後說「configure ecc」來啟用

---

## 步驟 0：Clone ECC Repository

在任何安裝之前，將最新的 ECC 原始碼 clone 到 `/tmp`：

```bash
rm -rf /tmp/everything-claude-code
git clone https://github.com/affaan-m/everything-claude-code.git /tmp/everything-claude-code
```

將 `ECC_ROOT=/tmp/everything-claude-code` 設定為後續所有複製操作的來源。

如果 clone 失敗（網路問題等），使用 `AskUserQuestion` 詢問使用者提供現有 ECC clone 的本機路徑。

---

## 步驟 1：選擇安裝層級

使用 `AskUserQuestion` 詢問使用者安裝位置：

```
問題：「ECC 元件應該安裝在哪裡？」
選項：
  - 「使用者層級（~/.claude/）」— 「適用於你所有的 Claude Code 專案」
  - 「專案層級（.claude/）」— 「只適用於目前專案」
  - 「兩者」— 「共用/通用項目安裝在使用者層級，專案特定項目安裝在專案層級」
```

將選擇儲存為 `INSTALL_LEVEL`。設定目標目錄：
- 使用者層級：`TARGET=~/.claude`
- 專案層級：`TARGET=.claude`（相對於目前專案根目錄）
- 兩者：`TARGET_USER=~/.claude`，`TARGET_PROJECT=.claude`

如果目標目錄不存在則建立：
```bash
mkdir -p $TARGET/skills $TARGET/rules
```

---

## 步驟 2：選擇並安裝 Skill

### 2a：選擇範圍（核心 vs 小眾）

預設為**核心（新使用者推薦）**——複製 `.agents/skills/*` 加上 `skills/search-first/` 以支援研究優先工作流程。此套件涵蓋工程、評估、驗證、安全、策略性壓縮、前端設計和 Anthropic 跨職能 skill（article-writing、content-engine、market-research、frontend-slides）。

使用 `AskUserQuestion`（單選）：
```
問題：「只安裝核心 skill，還是包含小眾/框架套件？」
選項：
  - 「僅核心（推薦）」— 「tdd、e2e、evals、verification、research-first、security、frontend patterns、compacting、Anthropic 跨職能 skill」
  - 「核心 + 選定小眾」— 「核心安裝後新增框架/領域特定 skill」
  - 「僅小眾」— 「跳過核心，安裝特定框架/領域 skill」
預設：僅核心
```

如果使用者選擇小眾或核心 + 小眾，繼續進行下方的類別選擇，只包含他們選擇的小眾 skill。

### 2b：選擇 Skill 類別

以下有 7 個可選類別群組。後續的詳細確認列表涵蓋 8 個類別共 45 個 skill，加上 1 個獨立範本。使用 `AskUserQuestion` 並設定 `multiSelect: true`：

```
問題：「你想安裝哪些 skill 類別？」
選項：
  - 「框架與語言」— 「Django、Laravel、Spring Boot、Go、Python、Java、前端、後端模式」
  - 「資料庫」— 「PostgreSQL、ClickHouse、JPA/Hibernate 模式」
  - 「工作流程與品質」— 「TDD、verification、learning、security review、compaction」
  - 「研究與 API」— 「深度研究、Exa 搜尋、Claude API 模式」
  - 「社群與內容發佈」— 「X/Twitter API、crossposting 搭配 content-engine」
  - 「媒體生成」— 「fal.ai 圖片/影片/音訊搭配 VideoDB」
  - 「編排」— 「dmux 多 agent 工作流程」
  - 「所有 skill」— 「安裝所有可用 skill」
```

### 2c：確認個別 Skill

對每個選定類別，印出以下完整 skill 清單並請使用者確認或取消選取特定項目。如果清單超過 4 個項目，以文字印出清單並使用 `AskUserQuestion`，提供「安裝所有列出項目」選項，以及讓使用者貼上特定名稱的「其他」選項。

**類別：框架與語言（21 個 skill）**

| Skill | 說明 |
|-------|------|
| `backend-patterns` | 後端架構、API 設計、Node.js/Express/Next.js 伺服器端最佳實踐 |
| `coding-standards` | TypeScript、JavaScript、React、Node.js 的通用程式碼標準 |
| `django-patterns` | Django 架構、使用 DRF 的 REST API、ORM、caching、signals、middleware |
| `django-security` | Django 安全性：auth、CSRF、SQL injection、XSS 防護 |
| `django-tdd` | 使用 pytest-django、factory_boy、mocking、coverage 的 Django 測試 |
| `django-verification` | Django 驗證循環：migrations、linting、tests、security scans |
| `laravel-patterns` | Laravel 架構模式：routing、controllers、Eloquent、queues、caching |
| `laravel-security` | Laravel 安全性：auth、policies、CSRF、mass assignment、rate limiting |
| `laravel-tdd` | 使用 PHPUnit 和 Pest 的 Laravel 測試，factories、fakes、coverage |
| `laravel-verification` | Laravel 驗證：linting、static analysis、tests、security scans |
| `frontend-patterns` | React、Next.js、狀態管理、效能、UI 模式 |
| `frontend-slides` | 零依賴 HTML 簡報、樣式預覽和 PPTX 轉 Web |
| `golang-patterns` | 慣用 Go 模式，建立健壯 Go 應用程式的慣例 |
| `golang-testing` | Go 測試：table-driven tests、subtests、benchmarks、fuzzing |
| `java-coding-standards` | Spring Boot 的 Java 程式碼標準：命名、不可變性、Optional、streams |
| `python-patterns` | Pythonic 慣用語、PEP 8、型別提示、最佳實踐 |
| `python-testing` | 使用 pytest 的 Python 測試、TDD、fixtures、mocking、parametrization |
| `springboot-patterns` | Spring Boot 架構、REST API、分層服務、caching、async |
| `springboot-security` | Spring Security：authn/authz、validation、CSRF、secrets、rate limiting |
| `springboot-tdd` | 使用 JUnit 5、Mockito、MockMvc、Testcontainers 的 Spring Boot TDD |
| `springboot-verification` | Spring Boot 驗證：build、static analysis、tests、security scans |

**類別：資料庫（3 個 skill）**

| Skill | 說明 |
|-------|------|
| `clickhouse-io` | ClickHouse 模式、查詢最佳化、分析、資料工程 |
| `jpa-patterns` | JPA/Hibernate 實體設計、關聯、查詢最佳化、交易 |
| `postgres-patterns` | PostgreSQL 查詢最佳化、schema 設計、索引、安全性 |

**類別：工作流程與品質（8 個 skill）**

| Skill | 說明 |
|-------|------|
| `continuous-learning` | 舊版 v1 Stop-hook 會話模式提取；新安裝請優先選用 `continuous-learning-v2` |
| `continuous-learning-v2` | 基於本能的學習搭配信心評分，演進為 skill、agent 和可選舊版指令 shims |
| `eval-harness` | 評估驅動開發（EDD）的正式評估框架 |
| `iterative-retrieval` | 解決 subagent context 問題的漸進式 context 精煉 |
| `security-review` | 安全性檢查清單：auth、input、secrets、API、payment 功能 |
| `strategic-compact` | 在邏輯間隔建議手動 context 壓縮 |
| `tdd-workflow` | 強制執行 TDD 並達到 80%+ 覆蓋率：unit、integration、E2E |
| `verification-loop` | 驗證和品質循環模式 |

**類別：商業與內容（5 個 skill）**

| Skill | 說明 |
|-------|------|
| `article-writing` | 使用筆記、範例或來源文件，以指定語調撰寫長篇文章 |
| `content-engine` | 多平台社群內容、腳本和再利用工作流程 |
| `market-research` | 帶來源引用的市場、競爭者、基金和技術研究 |
| `investor-materials` | 投資人簡報、一頁摘要、投資備忘錄和財務模型 |
| `investor-outreach` | 個人化投資人冷郵件、暖式引薦和後續追蹤 |

**類別：研究與 API（3 個 skill）**

| Skill | 說明 |
|-------|------|
| `deep-research` | 使用 firecrawl 和 exa MCP 進行多來源深度研究，含引用報告 |
| `exa-search` | 透過 Exa MCP 進行神經搜尋，用於 Web、程式碼、公司和人員研究 |
| `claude-api` | Anthropic Claude API 模式：Messages、streaming、tool use、vision、batches、Agent SDK |

**類別：社群與內容發佈（2 個 skill）**

| Skill | 說明 |
|-------|------|
| `x-api` | X/Twitter API 整合，用於發文、threads、搜尋和分析 |
| `crosspost` | 多平台內容發佈，含平台原生調整 |

**類別：媒體生成（2 個 skill）**

| Skill | 說明 |
|-------|------|
| `fal-ai-media` | 透過 fal.ai MCP 統一 AI 媒體生成（圖片、影片、音訊） |
| `video-editing` | AI 輔助影片剪輯，用於剪輯、結構化和增強真實影片 |

**類別：編排（1 個 skill）**

| Skill | 說明 |
|-------|------|
| `dmux-workflows` | 使用 dmux 進行並行 agent 會話的多 agent 編排 |

**獨立項目**

| 項目 | 說明 |
|------|------|
| `docs/examples/project-guidelines-template.md` | 建立專案特定 skill 的範本 |

### 2d：執行安裝

對每個選定的 skill，複製整個 skill 目錄：
```bash
cp -r $ECC_ROOT/skills/<skill-name> $TARGET/skills/
```

注意：`continuous-learning` 和 `continuous-learning-v2` 有額外檔案（config.json、hooks、scripts）——確保複製整個目錄，而非只有 SKILL.md。

---

## 步驟 3：選擇並安裝規則

使用 `AskUserQuestion` 並設定 `multiSelect: true`：

```
問題：「你想安裝哪些規則集？」
選項：
  - 「通用規則（推薦）」— 「語言無關的原則：程式碼風格、git 工作流程、測試、安全性等（8 個檔案）」
  - 「TypeScript/JavaScript」— 「TS/JS 模式、hooks、使用 Playwright 的測試（5 個檔案）」
  - 「Python」— 「Python 模式、pytest、black/ruff 格式化（5 個檔案）」
  - 「Go」— 「Go 模式、table-driven tests、gofmt/staticcheck（5 個檔案）」
```

執行安裝：
```bash
# 通用規則（平坦複製到 rules/）
cp -r $ECC_ROOT/rules/common/* $TARGET/rules/

# 語言特定規則（平坦複製到 rules/）
cp -r $ECC_ROOT/rules/typescript/* $TARGET/rules/   # 如果已選取
cp -r $ECC_ROOT/rules/python/* $TARGET/rules/        # 如果已選取
cp -r $ECC_ROOT/rules/golang/* $TARGET/rules/        # 如果已選取
```

**重要**：如果使用者選取任何語言特定規則但未選取通用規則，發出警告：
> 「語言特定規則是通用規則的擴充。沒有通用規則安裝可能導致覆蓋不完整。是否也安裝通用規則？」

---

## 步驟 4：安裝後驗證

安裝後，執行以下自動化檢查：

### 4a：驗證檔案存在

列出所有已安裝的檔案並確認它們存在於目標位置：
```bash
ls -la $TARGET/skills/
ls -la $TARGET/rules/
```

### 4b：檢查路徑參考

掃描所有已安裝的 `.md` 檔案中的路徑參考：
```bash
grep -rn "~/.claude/" $TARGET/skills/ $TARGET/rules/
grep -rn "../common/" $TARGET/rules/
grep -rn "skills/" $TARGET/skills/
```

**對於專案層級安裝**，標記任何對 `~/.claude/` 路徑的參考：
- 如果 skill 參考 `~/.claude/settings.json`——這通常沒問題（settings 始終在使用者層級）
- 如果 skill 參考 `~/.claude/skills/` 或 `~/.claude/rules/`——如果只在專案層級安裝，這可能會損壞
- 如果 skill 參考另一個 skill 的名稱——檢查被參考的 skill 是否也已安裝

### 4c：檢查 Skill 之間的交叉參考

某些 skill 會參考其他 skill。驗證這些相依性：
- `django-tdd` 可能參考 `django-patterns`
- `laravel-tdd` 可能參考 `laravel-patterns`
- `springboot-tdd` 可能參考 `springboot-patterns`
- `continuous-learning-v2` 參考 `~/.claude/homunculus/` 目錄
- `python-testing` 可能參考 `python-patterns`
- `golang-testing` 可能參考 `golang-patterns`
- `crosspost` 參考 `content-engine` 和 `x-api`
- `deep-research` 參考 `exa-search`（互補的 MCP 工具）
- `fal-ai-media` 參考 `videodb`（互補的媒體 skill）
- `x-api` 參考 `content-engine` 和 `crosspost`
- 語言特定規則參考 `common/` 對應項目

### 4d：回報問題

對每個發現的問題，回報：
1. **檔案**：包含問題參考的檔案
2. **行號**：行號
3. **問題**：哪裡出問題（例如「參考 ~/.claude/skills/python-patterns 但 python-patterns 未安裝」）
4. **建議修復**：要做什麼（例如「安裝 python-patterns skill」或「更新路徑為 .claude/skills/」）

---

## 步驟 5：最佳化已安裝的檔案（選擇性）

使用 `AskUserQuestion`：

```
問題：「你想針對你的專案最佳化已安裝的檔案嗎？」
選項：
  - 「最佳化 skill」— 「移除不相關的章節、調整路徑、針對你的技術棧客製化」
  - 「最佳化規則」— 「調整覆蓋率目標、新增專案特定模式、自訂工具設定」
  - 「兩者都最佳化」— 「完整最佳化所有已安裝的檔案」
  - 「跳過」— 「保持原樣」
```

### 如果最佳化 skill：
1. 讀取每個已安裝的 SKILL.md
2. 詢問使用者其專案的技術棧（如果尚未知道）
3. 對每個 skill，建議刪除不相關的章節
4. 就地編輯安裝目標中的 SKILL.md 檔案（不是來源 repo）
5. 修復步驟 4 中發現的任何路徑問題

### 如果最佳化規則：
1. 讀取每個已安裝的規則 .md 檔案
2. 詢問使用者其偏好：
   - 測試覆蓋率目標（預設 80%）
   - 偏好的格式化工具
   - Git 工作流程慣例
   - 安全性需求
3. 就地編輯安裝目標中的規則檔案

**關鍵**：只修改安裝目標（`$TARGET/`）中的檔案，絕不修改來源 ECC repository（`$ECC_ROOT/`）中的檔案。

---

## 步驟 6：安裝摘要

從 `/tmp` 清理已 clone 的 repository：

```bash
rm -rf /tmp/everything-claude-code
```

然後印出摘要報告：

```
## ECC 安裝完成

### 安裝目標
- 層級：[使用者層級 / 專案層級 / 兩者]
- 路徑：[目標路徑]

### 已安裝的 Skill（[數量]）
- skill-1、skill-2、skill-3...

### 已安裝的規則（[數量]）
- common（8 個檔案）
- typescript（5 個檔案）
- ...

### 驗證結果
- 發現 [數量] 個問題，已修復 [數量] 個
- [列出任何剩餘問題]

### 已套用的最佳化
- [列出已做的變更，或「無」]
```

---

## 疑難排解

### 「Claude Code 未識別到 Skill」
- 確認 skill 目錄包含 `SKILL.md` 檔案（不只是散落的 .md 檔案）
- 使用者層級：檢查 `~/.claude/skills/<skill-name>/SKILL.md` 是否存在
- 專案層級：檢查 `.claude/skills/<skill-name>/SKILL.md` 是否存在

### 「規則無法運作」
- 規則是平坦檔案，不在子目錄中：`$TARGET/rules/coding-style.md`（正確）vs `$TARGET/rules/common/coding-style.md`（平坦安裝時不正確）
- 安裝規則後重新啟動 Claude Code

### 「專案層級安裝後的路徑參考錯誤」
- 某些 skill 假設 `~/.claude/` 路徑。執行步驟 4 驗證來找到並修復這些問題。
- 對於 `continuous-learning-v2`，`~/.claude/homunculus/` 目錄始終在使用者層級——這是預期行為，不是錯誤。

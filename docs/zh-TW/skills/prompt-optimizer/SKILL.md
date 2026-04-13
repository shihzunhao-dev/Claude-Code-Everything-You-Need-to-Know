---
name: prompt-optimizer
description: >-
  分析原始 prompt、識別意圖與缺口、匹配 ECC 元件
  （skills/commands/agents/hooks），並輸出可直接貼上的優化
  prompt。僅擔任顧問角色——永遠不自行執行任務。
  觸發條件：使用者說「optimize prompt」、「improve my prompt」、
  「how to write a prompt for」、「help me prompt」、「rewrite this prompt」，
  或明確要求提升 prompt 品質。中文等效詞：「优化prompt」、「改进prompt」、
  「怎么写prompt」、「帮我优化这个指令」。
  不觸發條件：使用者希望直接執行任務，或說「just do it」/「直接做」。
  不觸發：使用者說「优化代码」、「优化性能」、「optimize performance」、
  「optimize this code」——這些是重構/效能任務，不是 prompt 優化。
origin: community
metadata:
  author: YannJY02
  version: "1.0.0"
---

# Prompt Optimizer

分析草稿 prompt、評論它、將其匹配到 ECC 生態系元件，並輸出完整的優化 prompt 讓使用者可以直接貼上執行。

## 使用時機

- 使用者說「optimize this prompt」、「improve my prompt」、「rewrite this prompt」
- 使用者說「help me write a better prompt for...」
- 使用者說「what's the best way to ask Claude Code to...」
- 使用者說「优化prompt」、「改进prompt」、「怎么写prompt」、「帮我优化这个指令」
- 使用者貼上草稿 prompt 並要求回饋或增強
- 使用者說「I don't know how to prompt for this」
- 使用者說「how should I use ECC for...」
- 使用者明確呼叫 `/prompt-optimize`

### 不使用時機

- 使用者希望直接完成任務（直接執行）
- 使用者說「优化代码」、「优化性能」、「optimize this code」、「optimize performance」——這些是重構任務，不是 prompt 優化
- 使用者在詢問 ECC 設定（改用 `configure-ecc`）
- 使用者想要 skill 清單（改用 `skill-stocktake`）
- 使用者說「just do it」或「直接做」

## 運作方式

**僅擔任顧問——不執行使用者的任務。**

不要撰寫程式碼、建立檔案、執行命令或採取任何實作行動。你的唯一輸出是分析加上優化後的 prompt。

如果使用者說「just do it」、「直接做」或「don't optimize, just execute」，不要在此 skill 內切換到實作模式。告知使用者此 skill 只產生優化後的 prompt，若需要執行請發出一般任務請求。

依序執行此 6 階段流程。使用下方的輸出格式呈現結果。

### 分析流程

### Phase 0：專案偵測

分析 prompt 之前，偵測當前專案情境：

1. 檢查工作目錄中是否存在 `CLAUDE.md`——讀取以了解專案慣例
2. 從專案檔案偵測技術棧：
   - `package.json` → Node.js / TypeScript / React / Next.js
   - `go.mod` → Go
   - `pyproject.toml` / `requirements.txt` → Python
   - `Cargo.toml` → Rust
   - `build.gradle` / `pom.xml` → Java / Kotlin / Spring Boot
   - `Package.swift` → Swift
   - `Gemfile` → Ruby
   - `composer.json` → PHP
   - `*.csproj` / `*.sln` → .NET
   - `Makefile` / `CMakeLists.txt` → C / C++
   - `cpanfile` / `Makefile.PL` → Perl
3. 記錄偵測到的技術棧，供 Phase 3 和 Phase 4 使用

如果找不到專案檔案（例如 prompt 是抽象的或針對新專案），跳過偵測並在 Phase 4 標記「tech stack unknown」。

### Phase 1：意圖偵測

將使用者的任務分類為一個或多個類別：

| 類別 | 關鍵詞 | 範例 |
|----------|-------------|---------|
| New Feature（新功能） | build, create, add, implement, 创建, 实现, 添加 | "Build a login page" |
| Bug Fix（修復） | fix, broken, not working, error, 修复, 报错 | "Fix the auth flow" |
| Refactor（重構） | refactor, clean up, restructure, 重构, 整理 | "Refactor the API layer" |
| Research（研究） | how to, what is, explore, investigate, 怎么, 如何 | "How to add SSO" |
| Testing（測試） | test, coverage, verify, 测试, 覆盖率 | "Add tests for the cart" |
| Review（審查） | review, audit, check, 审查, 检查 | "Review my PR" |
| Documentation（文件） | document, update docs, 文档 | "Update the API docs" |
| Infrastructure（基礎設施） | deploy, CI, docker, database, 部署, 数据库 | "Set up CI/CD pipeline" |
| Design（設計） | design, architecture, plan, 设计, 架构 | "Design the data model" |

### Phase 2：範圍評估

如果 Phase 0 偵測到專案，使用程式碼庫大小作為訊號。否則，僅從 prompt 描述估計並標記為不確定。

| 範圍 | 啟發式規則 | 協調方式 |
|-------|-----------|---------------|
| TRIVIAL | 單一檔案，< 50 行 | 直接執行 |
| LOW | 單一元件或模組 | 單一命令或 skill |
| MEDIUM | 多個元件，同一領域 | 命令鏈 + /verify |
| HIGH | 跨領域，5+ 個檔案 | 先 /plan，再分階段執行 |
| EPIC | 多 session、多 PR、架構變動 | 使用 blueprint skill 進行多 session 規劃 |

### Phase 3：ECC 元件匹配

將意圖 + 範圍 + 技術棧（來自 Phase 0）對應到特定 ECC 元件。

#### 依意圖類型

| 意圖 | Commands | Skills | Agents |
|--------|----------|--------|--------|
| New Feature | /plan, /tdd, /code-review, /verify | tdd-workflow, verification-loop | planner, tdd-guide, code-reviewer |
| Bug Fix | /tdd, /build-fix, /verify | tdd-workflow | tdd-guide, build-error-resolver |
| Refactor | /refactor-clean, /code-review, /verify | verification-loop | refactor-cleaner, code-reviewer |
| Research | /plan | search-first, iterative-retrieval | — |
| Testing | /tdd, /e2e, /test-coverage | tdd-workflow, e2e-testing | tdd-guide, e2e-runner |
| Review | /code-review | security-review | code-reviewer, security-reviewer |
| Documentation | /update-docs, /update-codemaps | — | doc-updater |
| Infrastructure | /plan, /verify | docker-patterns, deployment-patterns, database-migrations | architect |
| Design (MEDIUM-HIGH) | /plan | — | planner, architect |
| Design (EPIC) | — | blueprint（作為 skill 呼叫） | planner, architect |

#### 依技術棧

| 技術棧 | 需新增的 Skills | Agent |
|------------|--------------|-------|
| Python / Django | django-patterns, django-tdd, django-security, django-verification, python-patterns, python-testing | python-reviewer |
| Go | golang-patterns, golang-testing | go-reviewer, go-build-resolver |
| Spring Boot / Java | springboot-patterns, springboot-tdd, springboot-security, springboot-verification, java-coding-standards, jpa-patterns | code-reviewer |
| Kotlin / Android | kotlin-coroutines-flows, compose-multiplatform-patterns, android-clean-architecture | kotlin-reviewer |
| TypeScript / React | frontend-patterns, backend-patterns, coding-standards | code-reviewer |
| Swift / iOS | swiftui-patterns, swift-concurrency-6-2, swift-actor-persistence, swift-protocol-di-testing | code-reviewer |
| PostgreSQL | postgres-patterns, database-migrations | database-reviewer |
| Perl | perl-patterns, perl-testing, perl-security | code-reviewer |
| C++ | cpp-coding-standards, cpp-testing | code-reviewer |
| Other / Unlisted | coding-standards（通用） | code-reviewer |

### Phase 4：缺少情境偵測

掃描 prompt 以找出缺少的關鍵資訊。檢查每個項目並標記 Phase 0 是否已自動偵測，或使用者必須提供：

- [ ] **技術棧** — 在 Phase 0 偵測到，還是使用者必須指定？
- [ ] **目標範圍** — 提及了哪些檔案、目錄或模組？
- [ ] **驗收標準** — 如何判斷任務完成？
- [ ] **錯誤處理** — 邊緣情況與失敗模式是否已說明？
- [ ] **安全要求** — 身份驗證、輸入驗證、密鑰？
- [ ] **測試期望** — 單元、整合、E2E？
- [ ] **效能限制** — 負載、延遲、資源限制？
- [ ] **UI/UX 要求** — 設計規格、響應式、無障礙？（若為前端）
- [ ] **資料庫變更** — Schema、遷移、索引？（若為資料層）
- [ ] **現有模式** — 需參考的檔案或慣例？
- [ ] **範圍邊界** — 什麼是不應做的？

**如果有 3+ 個關鍵項目缺失**，在產生優化 prompt 之前向使用者最多詢問 3 個澄清問題。然後將答案納入優化後的 prompt。

### Phase 5：工作流程與模型建議

確定此 prompt 在開發生命週期中的位置：

```
Research → Plan → Implement (TDD) → Review → Verify → Commit
```

MEDIUM+ 任務，始終從 /plan 開始。EPIC 任務，使用 blueprint skill。

**模型建議**（納入輸出）：

| 範圍 | 建議模型 | 理由 |
|-------|------------------|-----------|
| TRIVIAL-LOW | Sonnet 4.6 | 適合簡單任務，快速且成本效益高 |
| MEDIUM | Sonnet 4.6 | 標準工作的最佳編碼模型 |
| HIGH | Sonnet 4.6（主要）+ Opus 4.6（規劃） | Opus 負責架構，Sonnet 負責實作 |
| EPIC | Opus 4.6（blueprint）+ Sonnet 4.6（執行） | 多 session 規劃需要深度推理 |

**多 prompt 拆分**（適用於 HIGH/EPIC 範圍）：

對於超過單一 session 的任務，拆分成依序的 prompt：
- Prompt 1：研究 + 規劃（使用 search-first skill，然後 /plan）
- Prompt 2-N：每個 prompt 實作一個階段（每個結尾用 /verify）
- Final Prompt：整合測試 + 跨所有階段的 /code-review
- 使用 /save-session 和 /resume-session 在 session 之間保留情境

---

## 輸出格式

以這個確切結構呈現分析。以使用者輸入的相同語言回應。

### Section 1：Prompt 診斷

**優點：** 列出原始 prompt 做得好的地方。

**問題：**

| 問題 | 影響 | 建議修復 |
|-------|--------|---------------|
| （問題） | （後果） | （如何修復） |

**需要澄清：** 使用者應回答的編號問題清單。如果 Phase 0 自動偵測到答案，陳述它而非詢問。

### Section 2：建議的 ECC 元件

| 類型 | 元件 | 用途 |
|------|-----------|---------|
| Command | /plan | 撰寫程式碼前先規劃架構 |
| Skill | tdd-workflow | TDD 方法論指引 |
| Agent | code-reviewer | 實作後的 review |
| Model | Sonnet 4.6 | 此範圍的建議模型 |

### Section 3：優化後的 Prompt——完整版

在單一圍欄代碼塊中呈現完整的優化 prompt。此 prompt 必須獨立且可直接複製貼上。包含：
- 帶有情境的清晰任務描述
- 技術棧（已偵測或指定）
- 在正確的工作流程階段呼叫 /command
- 驗收標準
- 驗證步驟
- 範圍邊界（不應做什麼）

對於引用 blueprint 的項目，寫：「Use the blueprint skill to...」（不是 `/blueprint`，因為 blueprint 是 skill，不是 command）。

### Section 4：優化後的 Prompt——簡短版

供有經驗的 ECC 使用者使用的緊湊版本。依意圖類型有所不同：

| 意圖 | 簡短模式 |
|--------|--------------|
| New Feature | `/plan [feature]. /tdd to implement. /code-review. /verify.` |
| Bug Fix | `/tdd — write failing test for [bug]. Fix to green. /verify.` |
| Refactor | `/refactor-clean [scope]. /code-review. /verify.` |
| Research | `Use search-first skill for [topic]. /plan based on findings.` |
| Testing | `/tdd [module]. /e2e for critical flows. /test-coverage.` |
| Review | `/code-review. Then use security-reviewer agent.` |
| Docs | `/update-docs. /update-codemaps.` |
| EPIC | `Use blueprint skill for "[objective]". Execute phases with /verify gates.` |

### Section 5：增強理由

| 增強內容 | 理由 |
|-------------|--------|
| （新增了什麼） | （為何重要） |

### 頁尾

> 不是你需要的？告訴我要調整什麼，或如果你想要執行而非 prompt 優化，請發出一般任務請求。

---

## 範例

### 觸發範例

- "Optimize this prompt for ECC"
- "Rewrite this prompt so Claude Code uses the right commands"
- "帮我优化这个指令"
- "How should I prompt ECC for this task?"

### 範例 1：模糊的中文 Prompt（已偵測到專案）

**使用者輸入：**
```
帮我写一个用户登录页面
```

**Phase 0 偵測：** `package.json` 含 Next.js 15、TypeScript、Tailwind CSS

**優化後的 Prompt（完整）：**
```
使用项目现有技术栈（Next.js 15 + TypeScript + Tailwind CSS）实现用户登录页面。

技术要求：
- 沿用项目现有的组件结构和路由约定
- 表单验证使用项目中已有的验证方案（检查是否已用 Zod/Yup/其他）
- 认证方式：沿用项目现有认证方案（如无，默认 JWT）
- 包含：邮箱/密码登录表单、表单验证、错误提示、加载状态、响应式布局

工作流：
1. /plan 先规划组件结构和认证流程，参考现有页面的模式
2. /tdd 测试先行：编写登录表单的单元测试和认证流程的集成测试
3. 实现登录页面和认证逻辑
4. /code-review 审查实现
5. /verify 验证所有测试通过且页面正常渲染

安全要求：
- 密码不明文传输
- 防止暴力破解（rate limiting）
- XSS 防护
- CSRF token

验收标准：
- 所有测试通过，覆盖率 80%+
- 页面在移动端和桌面端正常渲染
- 登录成功跳转到 dashboard，失败显示错误信息

不要做：
- 不要实现注册页面
- 不要实现忘记密码功能
- 不要修改现有的路由结构
```

### 範例 2：中等程度的英文 Prompt

**使用者輸入：**
```
Add a REST API endpoint for user profile updates with validation
```

**Phase 0 偵測：** `go.mod` 含 Go 1.22、Chi router

**優化後的 Prompt（完整）：**
```
Add a REST API endpoint for user profile updates (PATCH /api/users/:id).

Tech stack: Go 1.22 + Chi router (detected from project)

Requirements:
- PATCH /api/users/:id — partial update of user profile
- Input validation for fields: name, email, avatar_url, bio
- Auth: require valid token, users can only update own profile
- Return 200 with updated user on success
- Return 400 with validation errors on invalid input
- Return 401/403 for auth failures
- Follow existing API patterns in the codebase

Workflow:
1. /plan the endpoint structure, middleware chain, and validation logic
2. /tdd — write table-driven tests for success, validation failure, auth failure, not-found
3. Implement following existing handler patterns
4. /go-review
5. /verify — run full test suite, confirm no regressions

Do not:
- Modify existing endpoints
- Change the database schema (use existing user table)
- Add new dependencies without checking existing ones first (use search-first skill)
```

### 範例 3：EPIC 專案

**使用者輸入：**
```
Migrate our monolith to microservices
```

**優化後的 Prompt（完整）：**
```
Use the blueprint skill to plan: "Migrate monolith to microservices architecture"

Before executing, answer these questions in the blueprint:
1. Which domain boundaries exist in the current monolith?
2. Which service should be extracted first (lowest coupling)?
3. Communication pattern: REST APIs, gRPC, or event-driven (Kafka/RabbitMQ)?
4. Database strategy: shared DB initially or database-per-service from start?
5. Deployment target: Kubernetes, Docker Compose, or serverless?

The blueprint should produce phases like:
- Phase 1: Identify service boundaries and create domain map
- Phase 2: Set up infrastructure (API gateway, service mesh, CI/CD per service)
- Phase 3: Extract first service (strangler fig pattern)
- Phase 4: Verify with integration tests, then extract next service
- Phase N: Decommission monolith

Each phase = 1 PR, with /verify gates between phases.
Use /save-session between phases. Use /resume-session to continue.
Use git worktrees for parallel service extraction when dependencies allow.

Recommended: Opus 4.6 for blueprint planning, Sonnet 4.6 for phase execution.
```

---

## 相關元件

| 元件 | 使用時機 |
|-----------|------------------|
| `configure-ecc` | 使用者尚未設定 ECC |
| `skill-stocktake` | 稽核已安裝的元件（用此取代硬編碼目錄） |
| `search-first` | 優化 prompt 中的研究階段 |
| `blueprint` | EPIC 範圍的優化 prompt（作為 skill 呼叫，非 command） |
| `strategic-compact` | 長 session 的情境管理 |
| `cost-aware-llm-pipeline` | Token 優化建議 |

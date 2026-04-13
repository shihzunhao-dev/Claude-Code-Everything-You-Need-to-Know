# 工作 Context

最後更新：2026-04-08

## 目的

ECC plugin 的公開儲存庫，包含 agents、skills、commands、hooks、rules、安裝介面，以及 ECC 2.0 平台建置。

## 目前狀態

- 預設分支：`main`
- 公開發佈版本已對齊至 `v1.10.0`
- 公開目錄實際數量：`47` agents、`79` commands、`181` skills
- 公開 plugin slug 現為 `ecc`；舊版 `everything-claude-code` 安裝路徑仍保持相容性支援
- 發佈討論：`#1272`
- ECC 2.0 已在程式碼樹中存在且可建置，但仍處於 alpha 而非 GA 狀態
- 主要進行中的工作：
  - 維持預設分支正常運作
  - 在公開 PR backlog 歸零後，繼續從 `main` 進行 issue 驅動的修復
  - 繼續 ECC 2.0 control-plane 和 operator-surface 建置

## 目前限制

- 不得僅憑標題或 commit 摘要進行合併。
- 不得在已發佈的 ECC 介面中任意安裝外部執行時期套件。
- 有重疊的 skills、hooks 或 agents 在重疊程度明顯且不需要執行時期分離時應加以整合。

## 進行中的佇列

- PR backlog：已縮減但仍在活躍中；僅直接移植安全的 ECC 原生變更，並關閉重疊、過時的生成器，以及未審核的外部執行時期通道
- 上游分支 backlog 仍需選擇性挖掘與清理：
  - `origin/feat/hermes-generated-ops-skills` 仍有三個唯一 commit，但只應從中取回可重用的 ECC 原生 skills
  - 多個 `origin/ecc-tools/*` 自動化分支已過時，在確認不含唯一價值後應予以刪除
- 產品：
  - 選擇性安裝清理
  - control plane 基礎元件
  - operator surface
  - 自我改進 skills
  - 保持 `agent.yaml` 匯出與已發佈 `commands/` 和 `skills/` 資料夾的一致性，避免現代安裝介面靜默遺失 command 註冊
- Skill 品質：
  - 重寫面向內容的 skills，使用基於來源的語音建模
  - 移除通用 LLM 修辭、罐頭 CTA 模式，以及強制平台刻板印象
  - 繼續逐一審核重疊或低信號的 skill 內容
  - 將儲存庫指引和貢獻流程移往 skills-first，僅保留 commands 作為明確的相容性墊片
  - 新增包裝連接介面的 operator skills，而非只公開原始 API 或不相連的基礎元件
  - 落地標準語音系統、網路最佳化通道，以及可重用的 Manim 說明通道
- 安全性：
  - 維持相依套件的乾淨狀態
  - 保持自包含的 hook 和 MCP 行為

## 開放 PR 分類

- 2026-04-01 因 backlog 衛生/合併政策關閉：
  - `#1069` `feat: add everything-claude-code ECC bundle`
  - `#1068` `feat: add everything-claude-code-conventions ECC bundle`
  - `#1080` `feat: add everything-claude-code ECC bundle`
  - `#1079` `feat: add everything-claude-code-conventions ECC bundle`
  - `#1064` `chore(deps-dev): bump @eslint/js from 9.39.2 to 10.0.1`
  - `#1063` `chore(deps-dev): bump eslint from 9.39.2 to 10.1.0`
- 2026-04-01 因內容來自外部生態系統，僅能透過手動 ECC 原生重新移植才能落地而關閉：
  - `#852` openclaw-user-profiler
  - `#851` openclaw-soul-forge
  - `#640` harper skills
- 下一步需完整 diff 審核的原生支援候選：
  - `#1055` Dart / Flutter 支援
  - `#1043` C# reviewer 和 .NET skills
- 審核後直接移植的候選（已落地）：
  - `#1078` 管理式 Claude hook 重新安裝的 hook-id 去重複
  - `#844` ui-demo skill
  - `#1110` 安裝時 Claude hook 根路徑解析
  - `#1106` 可攜式 Codex Context7 key 萃取
  - `#1107` Codex baseline 合併和範例 agent-role 同步
  - `#1119` 仍包含安全低風險修復的過時 CI/lint 清理
- 完整審核後在 ECC 內移植或重建：
  - `#894` Jira 整合
  - `#814` + `#808` 重建為單一整合的 Opencode 和跨 harness 介面通知通道

## 介面

- 公開真相：GitHub issues 和 PRs
- 內部執行真相：ECC 計畫下連結的 Linear 工作項目
- 目前連結的 Linear 項目：
  - `ECC-206` 生態系統 CI baseline
  - `ECC-207` PR backlog 審核和合併政策執行
  - `ECC-208` context 衛生
  - `ECC-210` skills-first workflow 遷移和 command 相容性退役

## 更新規則

此檔案僅保留目前 sprint、阻礙因素和下一步行動的詳細內容。完成的工作在不再積極影響執行時，應摘要歸入封存或儲存庫文件。

## 最新執行記錄

- 2026-04-05：透過將 `coding-standards` 縮小為跨專案慣例基準層（而非刪除），繼續 `#1213` 重疊清理。該 skill 現在明確將詳細的 React/UI 指引指向 `frontend-patterns`，將後端/API 結構指向 `backend-patterns` / `api-design`，並只保留可重用的命名、可讀性、不可變性和程式碼品質期望。
- 2026-04-05：在 `#1287` 顯示已發佈的 `v1.10.0` artifact 仍是過時版本後，為 OpenCode 發佈路徑新增打包回歸防護。`tests/scripts/build-opencode.test.js` 現在會驗證 `npm pack --dry-run` 的 tarball 包含 `.opencode/dist/index.js` 加上已編譯的 plugin/tool 進入點，以防未來發佈時靜默遺漏已建置的 OpenCode payload。
- 2026-04-05：為 `#829` 以 ECC 原生自除錯框架形式落地 `skills/agent-introspection-debugging`。這是刻意以指引優先而非假執行時期自動化：擷取失敗狀態、分類模式、套用最小的封閉復原動作，然後發出結構化的自省報告，並在適當時移交給 `verification-loop` / `continuous-learning-v2`。
- 2026-04-05：修復最新直接移植後的 `main` npm CI 中斷。`package-lock.json` 在 `globals` devDependency 上落後於 `package.json`（`^17.1.0` vs `^17.4.0`），導致所有基於 npm 的 GitHub Actions 工作在 `npm ci` 時失敗。僅更新了 lock 檔案，確認 `npm ci --ignore-scripts`，並保持混合鎖定的工作區其他部分不變。
- 2026-04-05：直接移植 `#1221` 的有用可發現性部分，但不複製第二個醫療合規系統。新增 `skills/hipaa-compliance/SKILL.md` 作為細薄的 HIPAA 專用進入點，指向標準的 `healthcare-phi-compliance` / `healthcare-reviewer` 通道，並將兩個醫療隱私 skills 連接至 `security` 安裝模組以供選擇性安裝。
- 2026-04-05：從 `#1222` 直接移植已審核的 blockchain/web3 安全通道至 `main`，形成四個自包含 skills：`defi-amm-security`、`evm-token-decimals`、`llm-trading-agent-security` 和 `nodejs-keccak256`。這些現在是 `security` 安裝模組的一部分，而非未合併的 fork PR。
- 2026-04-05：完成 `#1203` 的有用取回工作，直接在 `main` 上進行。`skills/security-bounty-hunter`、`skills/api-connector-builder` 和 `skills/dashboard-builder` 現在以 ECC 原生重寫版本存在於程式碼樹中，而非原始較薄的社群草稿。原始 PR 應視為已被取代而非合併。
- 2026-04-02：`ECC-Tools/main` 發佈 `9566637`（`fix: prefer commit lookup over git ref resolution`）。PR 分析問題現已在應用程式儲存庫中修復，透過在 `git.getRef` 之前優先使用明確的 commit 解析，並為 pull refs 和純分支 refs 新增回歸覆蓋。此儲存庫中的公開追蹤 issue `#1184` 已標記為上游解決而關閉。
- 2026-04-02：將 `#1043` 的乾淨原生支援核心直接移植至 `main`：`agents/csharp-reviewer.md`、`skills/dotnet-patterns/SKILL.md` 和 `skills/csharp-testing/SKILL.md`。這填補了現有 C# rule/docs 提及與實際已發佈的 C# 審查/測試指引之間的缺口。
- 2026-04-02：將 `#1055` 的乾淨原生支援核心直接移植至 `main`：`agents/dart-build-resolver.md`、`commands/flutter-build.md`、`commands/flutter-review.md`、`commands/flutter-test.md`、`rules/dart/*` 和 `skills/dart-flutter-patterns/SKILL.md`。skill 路徑已連接至目前的 `framework-language` 模組，而非重播舊版 PR 的獨立 `flutter-dart` 模組佈局。
- 2026-04-02：完整 diff 審核後關閉 `#1081`。該 PR 只是在標準的 `x-api` skill 中新增了外部 X/Twitter 後端（`Xquik` / `x-twitter-scraper`）的廠商行銷文件，而非貢獻 ECC 原生能力。
- 2026-04-02：直接移植 `#894` 的有用 Jira 通道，但已淨化以符合目前的供應鏈政策。`commands/jira.md`、`skills/jira-integration/SKILL.md` 和 `mcp-configs/mcp-servers.json` 中固定的 `jira` MCP 範本已在程式碼樹中，而 skill 不再告訴使用者透過 `curl | bash` 安裝 `uv`。`jira-integration` 分類在 `operator-workflows` 下以供選擇性安裝。
- 2026-04-02：完整 diff 審核後關閉 `#1125`。bundle/skill-router 通道硬編碼了許多不存在或非標準的介面，並建立了第二個路由抽象層而非小型 ECC 原生索引層。
- 2026-04-02：完整 diff 審核後關閉 `#1124`。新增的 agent 名冊雖然用心撰寫，但它複製了現有的 ECC agent 介面，形成第二個競爭目錄（`dispatch`、`explore`、`verifier`、`executor` 等），而非強化已存在於程式碼樹中的標準 agents。
- 2026-04-02：完整 diff 審核後關閉了整個 Argus 群集 `#1098`、`#1099`、`#1100`、`#1101` 和 `#1102`。所有五個 PR 都有相同的常見失敗模式：外部多 CLI 調度被視為已發佈 ECC 介面的第一類執行時期相依性。任何有用的協議想法都應在不假設外部 CLI 展開的情況下，重新移植至 ECC 原生的協調、審查或反思通道。
- 2026-04-02：之前開放的原生支援/整合佇列（`#1081`、`#1055`、`#1043`、`#894`）現已透過直接移植或關閉政策完全解決。目前的公開 PR 佇列為零；下一個重點繼續是 issue 驅動的主線修復和 CI 健康，而非 backlog PR 接收。
- 2026-04-01：在 lock 檔案和 hook 驗證修復後，`main` CI 本機還原為 `1723/1723` 測試通過。
- 2026-04-01：自動生成的 ECC bundle PR `#1068` 和 `#1069` 被關閉而非合併；有用的想法必須在明確的 diff 審核後手動移植。
- 2026-04-01：主要版本 ESLint 升版 PR `#1063` 和 `#1064` 已關閉；僅在計畫的 ESLint 10 遷移通道中重新審視。
- 2026-04-01：通知 PR `#808` 和 `#814` 被識別為重疊，應重建為一個統一功能而非以並行分支落地。
- 2026-04-01：外部來源 skill PR `#640`、`#851` 和 `#852` 在新的接收政策下關閉；日後從已審核的來源複製想法，而非直接合併有品牌/來源匯入的 PR。
- 2026-04-01：`ecc2/Cargo.lock` 上剩餘的低 GitHub advisory 已透過將 `ratatui` 移至 `0.30` 搭配 `crossterm_0_28` 來處理，這將傳遞的 `lru` 從 `0.12.5` 更新至 `0.16.3`。`cargo build --manifest-path ecc2/Cargo.toml` 仍然通過。
- 2026-04-01：`#834` 的安全核心直接移植至 `main` 而非整體合併 PR。這包括更嚴格的安裝計畫驗證、跳過不支援模組樹的 antigravity 目標過濾、追蹤英文和 zh-CN 文件的目錄同步，以及專用的 `catalog:sync` 寫入模式。
- 2026-04-01：儲存庫目錄真相現已同步至跨追蹤英文和 zh-CN 文件的 `36` agents、`68` commands 和 `142` skills。
- 2026-04-01：文件、scripts 和測試中的舊式 emoji 和非必要符號使用已正規化，以在不削弱檢查本身的情況下保持 unicode 安全通道的綠燈狀態。
- 2026-04-01：`#834` 剩餘的自包含部分 `docs/zh-CN/skills/browser-qa/SKILL.md` 直接移植至儲存庫。commit 後，`#834` 應以「直接移植取代」為由關閉。
- 2026-04-01：內容 skill 清理開始，包括 `content-engine`、`crosspost`、`article-writing` 和 `investor-outreach`。新方向是來源優先的語音擷取、明確的反刻板禁令，以及不強制平台角色轉換。
- 2026-04-01：`node scripts/ci/check-unicode-safety.js --write` 已清理剩餘包含 emoji 的 Markdown 檔案，包括幾個 `remotion-video-creation` 規則文件和一個舊的本機計畫記錄。
- 2026-04-01：核心英文儲存庫介面已轉向 skills-first 立場。README、AGENTS、plugin 元資料和貢獻者說明現在將 `skills/` 視為標準，將 `commands/` 視為遷移期間的舊版斜線輸入相容性。
- 2026-04-01：後續 bundle 清理關閉了 `#1080` 和 `#1079`，這些是生成的 `.claude/` bundle PR，複製了 command-first 腳手架而非發佈標準 ECC 來源變更。
- 2026-04-01：將 `#1078` 的有用核心直接移植至 `main`，但收緊了實作，使舊版無 id 的 hook 安裝在第一次重新安裝時（而非第二次）能夠乾淨地去重複。在 `hooks/hooks.json` 中新增穩定的 hook id、`mergeHookEntries()` 中的語義回退別名，以及涵蓋從無 id 設定升級的回歸測試。
- 2026-04-01：將明顯的 command/skill 重複項目整合為薄型舊版墊片，使 `skills/` 現在持有 NanoClaw、context-budget、DevFleet、文件查詢、E2E、evals、協調、prompt 最佳化、rules 蒸餾、TDD 和驗證的維護主體。
- 2026-04-01：將 `#844` 的自包含核心直接移植至 `main`，形成 `skills/ui-demo/SKILL.md`，並在 `media-generation` 安裝模組下註冊，而非整體合併 PR。
- 2026-04-01：新增第一個連接工作流程 operator 通道作為 ECC 原生 skills，而非保留介面為原始 plugin 或 API：`workspace-surface-audit`、`customer-billing-ops`、`project-flow-ops` 和 `google-workspace-ops`。這些在新的 `operator-workflows` 安裝模組下追蹤。
- 2026-04-01：將未解決的 hook 路徑 PR 通道中的真正修復直接移植至活躍安裝程式。Claude 安裝現在在 `settings.json` 和已複製的 `hooks/hooks.json` 中都以具體安裝根目錄取代 `${CLAUDE_PLUGIN_ROOT}`，這使 PreToolUse/PostToolUse hook 在 plugin 管理的環境注入之外也能正常運作。
- 2026-04-01：以可攜式 Node 解析器取代 `scripts/sync-ecc-to-codex.sh` 中僅限 GNU 的 `grep -P` 解析器，用於 Context7 key 萃取。新增來源級回歸覆蓋，以防 BSD/macOS 同步回退至非可攜式解析。
- 2026-04-01：直接移植後的目標回歸套件為綠燈：`tests/scripts/install-apply.test.js`、`tests/scripts/sync-ecc-to-codex.test.js` 和 `tests/scripts/codex-hooks.test.js`。
- 2026-04-01：將 `#1107` 的有用核心直接移植至 `main`，作為僅新增的 Codex baseline 合併。`scripts/sync-ecc-to-codex.sh` 現在從 `.codex/config.toml` 填入缺少的非 MCP 預設值，將範例 agent role 檔案同步至 `~/.codex/agents`，並保留使用者設定而非取代它。新增針對稀疏設定和隱式父表的回歸覆蓋。
- 2026-04-01：將 `#1119` 的安全低風險清理直接移植至 `main`，而非保留過時的 CI PR 開放。這包括 `.mjs` eslint 處理、更嚴格的 null 檢查、bash-log 測試中的 Windows 家目錄覆蓋，以及更長的 Trae shell 測試逾時。
- 2026-04-01：新增 `brand-voice` 作為標準來源衍生的寫作風格系統，並將內容通道連接為將其視為共享語音真相來源，而非跨 skills 複製部分風格啟發式方法。
- 2026-04-01：新增 `connections-optimizer` 作為 X 和 LinkedIn 的審查優先社交圖譜重組工作流程，包含明確的修剪模式、瀏覽器回退期望，以及 Apple Mail 草稿指引。
- 2026-04-01：新增 `manim-video` 作為可重用的技術說明通道，並以入門網路圖場景為其播種，使啟動和系統動畫不依賴一次性臨時 script。
- 2026-04-02：重新萃取 `social-graph-ranker` 作為獨立基礎元件，因為加權橋接衰減模型在完整的潛在客戶工作流程之外也可重用。`lead-intelligence` 現在指向它以進行標準圖譜排名，而非內嵌完整的演算法說明，而 `connections-optimizer` 仍然是修剪、新增和出站審查包的更廣泛 operator 層。
- 2026-04-02：對寫作通道套用相同的整合規則。`brand-voice` 仍然是標準語音系統，而 `content-engine`、`crosspost`、`article-writing` 和 `investor-outreach` 現在只保留工作流程專用指引，而非複製第二個 Affaan/ECC 語音模型或在多個地方重複完整的禁令清單。
- 2026-04-02：在現有政策下關閉新的自動生成 bundle PR `#1182` 和 `#1183`。生成器輸出中的有用想法必須手動移植至標準儲存庫介面，而非整體合併 `.claude`/bundle PR。
- 2026-04-02：將 `#1164` 的安全單檔案 macOS 觀察器修復直接移植至 `main`，作為 `continuous-learning-v2` 延遲啟動鎖定的 POSIX `mkdir` 回退，然後將 PR 標記為直接移植取代而關閉。
- 2026-04-02：將 `#1153` 的安全核心直接移植至 `main`：協調/文件介面的 markdownlint 清理，以及 `install-apply` / `repair` 測試中的 Windows `USERPROFILE` 和路徑正規化修復。安裝儲存庫相依套件後的本機驗證：`node tests/scripts/install-apply.test.js`、`node tests/scripts/repair.test.js` 和目標 `yarn markdownlint` 均通過。
- 2026-04-02：將 `#1122` 的安全 web/frontend rules 通道直接移植至 `rules/web/`，但調整了 `rules/web/hooks.md` 以優先使用專案本地工具，避免遠端一次性套件執行範例。
- 2026-04-02：將 `#1127` 的設計品質提醒調整至目前的 ECC hook 架構，包含本機 `scripts/hooks/design-quality-check.js`、Claude `hooks/hooks.json` 連接、Cursor `after-file-edit.js` 連接，以及 `tests/hooks/design-quality-check.test.js` 中的專用 hook 覆蓋。
- 2026-04-02：在 `main` 的 `16e9b17` 中修復 `#1141`。觀察器生命週期現在是 session 感知的，而非純粹分離的：`SessionStart` 寫入專案範圍的租約，`SessionEnd` 移除該租約並在最後一個租約消失時停止觀察器，`observe.sh` 記錄專案活動，而 `observer-loop.sh` 現在在沒有租約剩餘時於閒置時退出。目標驗證通過：`bash -n`、`node tests/hooks/observer-memory.test.js`、`node tests/integration/hooks.test.js`、`node scripts/ci/validate-hooks.js hooks/hooks.json` 和 `node scripts/ci/check-unicode-safety.js`。
- 2026-04-02：透過使 `scripts/lib/utils.js#getHomeDir()` 在回退到 `os.homedir()` 之前優先使用明確的 `HOME` / `USERPROFILE` 覆蓋，修復了 `#1070` 背後剩餘的僅限 Windows 的 hook 回歸。這為 Windows 上的 hook 整合執行還原了測試隔離的觀察器狀態路徑。在 `tests/lib/utils.test.js` 中新增回歸覆蓋。目標驗證通過：`node tests/lib/utils.test.js`、`node tests/integration/hooks.test.js`、`node tests/hooks/observer-memory.test.js` 和 `node scripts/ci/check-unicode-safety.js`。
- 2026-04-02：將 `#1022` 的 NestJS 支援直接移植至 `main`，形成 `skills/nestjs-patterns/SKILL.md`，並連接至 `framework-language` 安裝模組。之後同步儲存庫目錄（`38` agents、`72` commands、`156` skills），並更新文件以使 NestJS 不再列為未填充的框架缺口。
- 2026-04-05：發佈 `846ffb7`（`chore: ship v1.10.0 release surface refresh`）。這更新了 README/plugin 元資料/套件版本、同步了明確的 plugin agent 清單、更新了過時的 star/fork/貢獻者計數、建立了 `docs/releases/1.10.0/*`、標記並發佈了 `v1.10.0`，並在 `#1272` 發佈了公告討論。
- 2026-04-05：在 `6eba30f` 中取回可重用的 Hermes 分支 operator skills，而未重播整個分支。新增了 `skills/github-ops`、`skills/knowledge-ops` 和 `skills/hookify-rules`，連接至安裝模組，並將儲存庫重新同步至 `159` skills。`knowledge-ops` 已明確調整至目前的工作區模型：克隆儲存庫中的即時程式碼、GitHub/Linear 中的活躍真相、KB/封存層中的更廣泛非程式碼 context。
- 2026-04-05：在 `db6d52e` 中修復了剩餘的 OpenCode npm-publish 缺口。根套件現在在 `prepack` 期間建置 `.opencode/dist`，在已發佈的 tarball 中包含已編譯的 OpenCode plugin 資產，並包含專用的回歸測試（`tests/scripts/build-opencode.test.js`），使套件不再僅為該介面發佈原始 TypeScript 來源。
- 2026-04-05：新增 `skills/council`，從 `#1193` 直接移植了安全的 `code-tour` 通道，並將儲存庫重新同步至 `162` skills。`code-tour` 保持自包含，只生成具有真實檔案/行錨點的 `.tours/*.tour` artifacts；skill 內不假設外部執行時期或擴充功能安裝。
- 2026-04-05：在部署 `ECC-Tools/main` 修復 `f615905` 後，關閉了最新的自動生成 ECC bundle PR 波次（`#1275`-`#1281`），該修復現在阻止儲存庫級別的 issue-comment `/analyze` 請求開啟重複的 bundle PR，同時仍允許 PR-thread 重試分析針對不可變的 head SHA 執行。
- 2026-04-05：透過從 issue `#916` 直接移植 `agents/seo-specialist.md` 和 `skills/seo/SKILL.md` 至 `main`，然後將 `skills/seo` 連接至 `business-content`，填補了 SEO 缺口。這解決了 `team-builder` 對 SEO 專家的過時引用，並在不整體合併過時 PR 的情況下將公開目錄提升至 `39` agents 和 `163` skills。
- 2026-04-05：將 `#1214` 的有用通用規則差異直接取回至 `rules/common/coding-style.md` 和 `rules/common/testing.md`（KISS/DRY/YAGNI 提醒、命名慣例、程式碼異味指引，以及 AAA 風格測試指引），然後關閉了原始的混合刪除 PR。該 PR 中廣泛的 skill 刪除被刻意地不重播。
- 2026-04-05：在 `bf5961e` 中修復了 `.github/workflows/monthly-metrics.yml` 中的過時行 bug。工作流程現在更新 issue `#1087` 中目前月份的行，而非在月份已存在時提早返回，而已分派的執行將四月快照更新至目前的 star/fork/發佈計數。
- 2026-04-05：以小型 ECC 原生 operator skill 形式從分歧的 Hermes 分支取回有用的成本控制工作流程，而非重播分支。`skills/ecc-tools-cost-audit/SKILL.md` 現在連接至 `operator-workflows`，並專注於姊妹 `ECC-Tools` 儲存庫中的 webhook -> queue -> worker 追蹤、燃燒遏制、配額繞過、付費模型洩漏和重試展開。
- 2026-04-05：在 `753da37` 中新增 `skills/council/SKILL.md` 作為 ECC 原生四聲部決策工作流程。保留了 PR `#1254` 中有用的協議，但明確移除了影子 `~/.claude/notes` 寫入路徑，改為在決策差異重要時使用 `knowledge-ops`、`/save-session` 或直接的 GitHub/Linear 更新。
- 2026-04-05：將 PR `#1243` 中安全的 `globals` 版本升級作為 council 通道的一部分直接移植至 `main`，並將 PR 標記為取代而關閉。
- 2026-04-05：完整審核後關閉 PR `#1232`。提議的 `skill-scout` 工作流程與目前的 `search-first`、`/skill-create` 和 `skill-stocktake` 重疊；若日後需要專用的 marketplace 發現層，應在目前的安裝/目錄模型之上重建，而非以並行發現路徑落地。
- 2026-04-05：將 PR `#1209` 中安全的本地化 README 切換器修復直接移植至 `main`，而非整體合併文件 PR。導覽現在在本地化 README 切換器中一致包含 `Português (Brasil)` 和 `Türkçe`，而較新的本地化正文保持完整。
- 2026-04-05：從 `main` 移除了過時的 InsAIts 已發佈介面。ECC 不再為 `insa-its` 發佈外部 Python MCP 進入點、opt-in hook 連接、包裝器/監視器 script 或目前的文件提及；changelog 歷史記錄保留，但即時產品介面現在完全是 ECC 原生的。
- 2026-04-05：在不重播整個分支的情況下取回可重用的 Hermes 生成 operator 工作流程通道。新增了六個 ECC 原生頂層 skills，而非舊的嵌套 `skills/hermes-generated/*` 樹：`automation-audit-ops`、`email-ops`、`finance-billing-ops`、`messages-ops`、`research-ops` 和 `terminal-ops`。`research-ops` 現在包裝現有的研究堆疊，而其他五個在不引入任何外部執行時期假設的情況下擴展 `operator-workflows`。
- 2026-04-05：新增 `skills/product-capability` 和 `docs/examples/product-capability-template.md` 作為 issue `#1185` 的標準 PRD 至 SRS 通道。這是模糊的產品意圖與實作之間的 ECC 原生能力合約步驟，它位於 `business-content` 中，而非生成並行計畫子系統。
- 2026-04-05：收緊 `product-lens`，使其不再與新的能力合約通道重疊。`product-lens` 現在明確擁有產品診斷/簡報驗證，而 `product-capability` 擁有實作就緒的能力計畫和 SRS 風格約束。
- 2026-04-05：透過從匯出的清單/文件中移除對已刪除的 `project-guidelines-example` skill 的過時引用，並將 `continuous-learning` v1 標記為有明確移交至 `continuous-learning-v2` 的支援舊版路徑，繼續 `#1213` 清理。
- 2026-04-05：從 `docs/ko-KR` 和 `docs/zh-CN` 移除了最後的孤立本地化 `project-guidelines-example` 文件。範本現在只存在於 `docs/examples/project-guidelines-template.md`，這與目前的儲存庫介面相符，避免為已刪除的 skill 發佈已翻譯的文件。
- 2026-04-05：新增 `docs/HERMES-OPENCLAW-MIGRATION.md` 作為 issue `#1051` 目前的公開遷移指南。它將 Hermes/OpenClaw 重新定位為要從中提煉的來源系統，而非最終執行時期，並將排程器、調度、記憶體、skill 和服務層對應至已存在的 ECC 原生介面和 ECC 2.0 backlog。
- 2026-04-05：從 issue `#916` 以 ECC 原生選擇性安裝工作流程形式落地 `skills/agent-sort` 和舊版 `/agent-sort` 墊片。它使用具體的儲存庫證據將 agents、skills、commands、rules、hooks 和附加項目分類為 DAILY 與 LIBRARY 儲存桶，然後將安裝變更移交給 `configure-ecc` 而非創造並行安裝程式。目錄真相現為 `39` agents、`73` commands 和 `179` skills。
- 2026-04-05：將安全的僅 README 的 `#1285` 切片直接移植至 `main` 而非合併分支：新增小型 `Community Projects` 區塊，讓下游團隊可以連結建構在 ECC 之上的公開工作，而不更改安裝、安全性或執行時期介面。在審查時拒絕 `#1286`，因為它新增了不符合目前供應鏈政策的外部第三方 GitHub Action（`hashgraph-online/codex-plugin-scanner`）。
- 2026-04-05：透過完整 diff 重新審核 `origin/feat/hermes-generated-ops-skills`。該分支仍不可合併：它刪除了目前的 ECC 原生介面、回歸打包/安裝元資料，並移除了較新的 `main` 內容。繼續選擇性取回政策而非分支合併。
- 2026-04-05：選擇性取回 Hermes 分支的 `skills/frontend-design` 作為自包含的 ECC 原生 skill，將其鏡像至 `.agents`，連接至 `framework-language`，並在驗證後將目錄重新同步至 `180` skills。該分支本身在每個剩餘的唯一檔案被刻意移植或拒絕之前仍為僅供參考。
- 2026-04-05：選擇性取回 `hookify` 命令套件加上來自 Hermes 分支的支援 `conversation-analyzer` agent。`hookify-rules` 已作為標準 skill 存在；此次取回還原了面向使用者的命令介面（`/hookify`、`/hookify-help`、`/hookify-list`、`/hookify-configure`），而不引入任何外部執行時期或分支範圍的回歸。目錄真相現為 `40` agents、`77` commands 和 `180` skills。
- 2026-04-05：選擇性取回 Hermes 分支的自包含審查/開發套件：`review-pr`、`feature-dev` 和支援的分析器/架構 agents（`code-architect`、`code-explorer`、`code-simplifier`、`comment-analyzer`、`pr-test-analyzer`、`silent-failure-hunter`、`type-design-analyzer`）。這在不合併分支更廣泛回歸的情況下，在 PR 審查和功能規劃周圍新增了 ECC 原生命令介面。目錄真相現為 `47` agents、`79` commands 和 `180` skills。
- 2026-04-05：從 Hermes 分支移植 `docs/HERMES-SETUP.md` 作為遷移通道的清理版 operator 拓撲文件。這是對 `#1051` 的僅文件支援，不是執行時期變更，也不代表 Hermes 分支本身可合併。
- 2026-04-05：完成對 `origin/feat/hermes-generated-ops-skills` 的有用取回工作。剩餘的唯一檔案被明確拒絕：
  - 重複的 git helper commands（`commit`、`commit-push-pr`、`clean-gone`）與目前的 checkpoint / publish 流程重疊
  - `scripts/hooks/security-reminder*` 新增了目前執行時期政策不支持的新 Python 支援的 hook 路徑
  - `skills/oura-health` 和 `skills/pmx-guidelines` 是使用者或專案特定的，不是標準 ECC 介面
  - `docs/releases/2.0.0-preview/*` 是過早的附帶物，應日後從目前的產品真相重建
  - 嵌套的 `skills/hermes-generated/*` 已被已移植至 `main` 的頂層 ECC 原生 operator skills 取代
- 2026-04-08：透過在 `agent.yaml` 中還原標準的 `commands:` 區段，並新增 `tests/ci/agent-yaml-surface.test.js` 以強制 YAML 匯出介面與真實 `commands/` 資料夾之間的精確一致性，修復了 `#1327` 中報告的命令匯出回歸。使用完整儲存庫測試掃描驗證：`1764/1764` 通過。

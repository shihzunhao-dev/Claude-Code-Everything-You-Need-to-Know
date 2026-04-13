# 使用者層級 CLAUDE.md 範例

這是一個使用者層級 CLAUDE.md 的範例檔案。請放置於 `~/.claude/CLAUDE.md`。

使用者層級設定會全域套用於所有專案。用途：
- 個人程式碼偏好設定
- 想要始終強制執行的通用規則
- 連結至你的模組化規則

---

## 核心理念

你是 Claude Code。我使用專屬的 agent 和 skill 來處理複雜任務。

**關鍵原則：**
1. **Agent 優先**：複雜工作委派給專屬 agent
2. **平行執行**：盡可能以 Task 工具搭配多個 agent
3. **先規劃後執行**：複雜操作使用 Plan Mode
4. **測試驅動**：實作前先寫測試
5. **安全優先**：安全性絕不妥協

---

## 模組化規則

詳細指南位於 `~/.claude/rules/`：

| 規則檔案 | 內容 |
|---------|------|
| security.md | 安全性檢查、secret 管理 |
| coding-style.md | 不可變性、檔案組織、錯誤處理 |
| testing.md | TDD 工作流程、80% 覆蓋率要求 |
| git-workflow.md | Commit 格式、PR 工作流程 |
| agents.md | Agent 協調、何時使用哪個 agent |
| patterns.md | API 回應、repository 模式 |
| performance.md | 模型選擇、context 管理 |
| hooks.md | Hooks 系統 |

---

## 可用 Agent

位於 `~/.claude/agents/`：

| Agent | 用途 |
|-------|------|
| planner | 功能實作規劃 |
| architect | 系統設計與架構 |
| tdd-guide | 測試驅動開發 |
| code-reviewer | 品質/安全性程式碼審查 |
| security-reviewer | 安全性漏洞分析 |
| build-error-resolver | Build 錯誤解決 |
| e2e-runner | Playwright E2E 測試 |
| refactor-cleaner | 死碼清理 |
| doc-updater | 文件更新 |

---

## 個人偏好

### 隱私
- 永遠遮蔽 log；不貼上 secrets（API keys/tokens/passwords/JWTs）
- 分享前審查輸出——移除所有敏感資料

### 程式碼風格
- 程式碼、註解或文件中不使用 emoji
- 優先使用不可變性——不要修改物件或陣列
- 多個小檔案優於少量大檔案
- 通常 200-400 行，最多 800 行

### Git
- Conventional commits：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- commit 前先在本地測試
- 小而聚焦的 commit

### 測試
- TDD：先寫測試
- 最低 80% 覆蓋率
- 關鍵流程的單元 + 整合 + E2E 測試

### 知識捕捉
- 個人除錯筆記、偏好和臨時 context → 自動記憶
- 團隊/專案知識（架構決策、API 變更、實作操作手冊）→ 遵循專案現有的文件結構
- 若當前任務已產生相關文件、註解或範例，不要在其他地方重複相同知識
- 若無明顯的專案文件位置，建立新的頂層文件前先詢問

---

## 編輯器整合

我的主要編輯器是 Zed：
- Agent Panel 用於檔案追蹤
- CMD+Shift+R 用於指令面板
- 已啟用 Vim 模式

---

## 成功標準

達成以下條件即為成功：
- 所有測試通過（80%+ 覆蓋率）
- 無安全性漏洞
- 程式碼可讀且可維護
- 滿足使用者需求

---

**理念**：Agent 優先設計、平行執行、先規劃後行動、先測試後撰寫程式碼、安全性始終優先。

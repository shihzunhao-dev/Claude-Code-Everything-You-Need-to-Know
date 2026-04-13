---
name: workspace-surface-audit
description: 稽核活躍的 repo、MCP server、plugin、connector、環境介面和工具配置，然後推薦最高價值的 ECC 原生 skill、hook、agent 和 operator 工作流程。當使用者想要設定 Claude Code 或了解其環境中實際可用的能力時使用。
origin: ECC
---

# Workspace Surface Audit

唯讀稽核 skill，回答「此工作空間和機器現在實際上能做什麼，以及接下來應該新增或啟用什麼？」這個問題。

這是 ECC 原生的設定稽核 plugin 答案。除非使用者明確要求後續實作，否則不修改檔案。

## 使用時機

- 使用者說「set up Claude Code」、「recommend automations」、「what plugins or MCPs should I use?」或「what am I missing?」
- 在安裝更多 skill、hook 或 connector 之前稽核機器或 repo
- 將官方市集 plugin 與 ECC 原生覆蓋範圍進行比較
- 審查 `.env`、`.mcp.json`、plugin 設定或已連接應用程式介面以找出缺失的工作流程層
- 決定某個能力應該是 skill、hook、agent、MCP 還是外部 connector

## 不可違反的規則

- 絕不印出機密值。只呈現提供者名稱、能力名稱、檔案路徑，以及 key 或 config 是否存在。
- 當 ECC 能合理擁有該介面時，優先選擇 ECC 原生工作流程，而非「安裝另一個 plugin」的建議。
- 將外部 plugin 視為基準和靈感，而非權威性的產品邊界。
- 清楚區分三件事：
  - 現在已可用
  - 可用但在 ECC 中沒有良好包裝
  - 不可用且需要新的整合

## 稽核輸入

只檢查需要很好地回答問題的檔案和設定：

1. Repo 介面
   - `package.json`、lockfile、語言標記、框架設定、`README.md`
   - `.mcp.json`、`.lsp.json`、`.claude/settings*.json`、`.codex/*`
   - `AGENTS.md`、`CLAUDE.md`、安裝清單、hook 設定
2. 環境介面
   - 活躍 repo 和明顯相鄰 ECC 工作空間中的 `.env*` 檔案
   - 只呈現 key 名稱，例如 `STRIPE_API_KEY`、`TWILIO_AUTH_TOKEN`、`FAL_KEY`
3. 已連接工具介面
   - 已安裝的 plugin、已啟用的 connector、MCP server、LSP 和應用程式整合
4. ECC 介面
   - 已存在且與工作空間相關的 skill、command、hook、agent 和安裝模組

## 稽核流程

### 第 1 階段：清查現有內容

產生簡潔的清單：

- 活躍的工具目標
- 已安裝的 plugin 和已連接的應用程式
- 已設定的 MCP server
- 已設定的 LSP server
- key 名稱所隱含的環境支援服務
- 與工作空間相關的現有 ECC skill

若介面只以原始形式存在，明確指出。例如：

- 「Stripe 透過已連接的應用程式可用，但 ECC 缺少計費運營 skill」
- 「Google Drive 已連接，但沒有 ECC 原生的 Google Workspace operator 工作流程」

### 第 2 階段：對照官方和已安裝介面進行基準測試

將工作空間與以下內容進行比較：

- 與設定、審查、文件、設計或工作流程品質重疊的官方 Claude plugin
- Claude 或 Codex 中已本地安裝的 plugin
- 使用者目前已連接的應用程式介面

不要只列出名稱。對於每個比較，回答：

1. 它們實際上做什麼
2. ECC 是否已有同等功能
3. ECC 是否只有原始能力
4. ECC 是否完全缺少該工作流程

### 第 3 階段：將缺口轉化為 ECC 決策

對於每個真實的缺口，推薦正確的 ECC 原生形式：

| 缺口類型 | 偏好的 ECC 形式 |
|---------|---------------|
| 可重複的 operator 工作流程 | Skill |
| 自動執行或副作用 | Hook |
| 專業委派角色 | Agent |
| 外部工具橋接 | MCP server 或 connector |
| 安裝/引導指引 | 設定或稽核 skill |

當需求是運營性而非基礎設施性時，預設使用協調現有工具的面向使用者 skill。

## 輸出格式

依序返回五個部分：

1. **現有介面**
   - 現在已可直接使用的內容
2. **同等功能**
   - ECC 已符合或超過基準的地方
3. **僅有原始能力的缺口**
   - 工具存在，但 ECC 缺少乾淨的 operator skill
4. **缺少的整合**
   - 尚未可用的能力
5. **前 3-5 個下一步行動**
   - 具體的 ECC 原生新增項目，依影響力排序

## 推薦規則

- 每個類別最多推薦 1-2 個最高價值的想法。
- 偏好具有明顯使用者意圖和業務價值的 skill：
  - 設定稽核
  - 計費/客戶運營
  - issue/計畫運營
  - Google Workspace 運營
  - 部署/運營控制
- 若 connector 是特定公司的，只有在對使用者的工作流程真正可用或顯然有用時才推薦。
- 若 ECC 已有強大的原始能力，建議包裝 skill 而非發明全新的子系統。

## 良好結果

- 使用者可以立即看到什麼已連接、什麼缺失，以及 ECC 接下來應擁有什麼。
- 推薦的內容具體到無需再進行探索即可在 repo 中實作。
- 最終答案圍繞工作流程而非 API 品牌來組織。

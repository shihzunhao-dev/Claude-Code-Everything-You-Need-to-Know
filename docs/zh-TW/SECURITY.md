# 安全政策

## 支援的版本

| 版本 | 支援狀態 |
| ---- | -------- |
| 1.9.x | :white_check_mark: |
| 1.8.x | :white_check_mark: |
| < 1.8 | :x: |

## 回報弱點

若您在 ECC 中發現安全弱點，請以負責任的方式回報。

**請勿為安全弱點開啟公開的 GitHub issue。**

請改為傳送電子郵件至 **<security@ecc.tools>**，並附上：

- 弱點描述
- 重現步驟
- 受影響的版本
- 任何潛在的影響評估

您可以預期：

- 48 小時內**確認收到**
- 7 天內**狀態更新**
- 關鍵問題 30 天內**修復或緩解**

若弱點被接受，我們將：

- 在發行記錄中給予您署名（除非您希望保持匿名）
- 及時修復問題
- 與您協調揭露時間

若弱點被拒絕，我們將說明原因，並提供是否應在其他地方回報的指引。

## 範圍

此政策涵蓋：

- ECC plugin 及此儲存庫中的所有 scripts
- 在您的機器上執行的 hook scripts
- 安裝/解除安裝/修復生命週期 scripts
- ECC 隨附的 MCP 設定
- AgentShield 安全掃描器（[github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)）

## 安全資源

- **AgentShield**：掃描您的 agent 設定以查找弱點 — `npx ecc-agentshield scan`
- **安全指南**：[The Shorthand Guide to Everything Agentic Security](./the-security-guide.md)
- **OWASP MCP Top 10**：[owasp.org/www-project-mcp-top-10](https://owasp.org/www-project-mcp-top-10/)
- **OWASP Agentic Applications Top 10**：[genai.owasp.org](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)

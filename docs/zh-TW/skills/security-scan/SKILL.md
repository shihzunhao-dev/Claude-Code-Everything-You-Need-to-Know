---
name: security-scan
description: 使用 AgentShield 掃描你的 Claude Code 設定（.claude/ 目錄）以發現安全漏洞、錯誤設定和 injection 風險。檢查 CLAUDE.md、settings.json、MCP server、hook 和 agent 定義。
origin: ECC
---

# Security Scan Skill

使用 [AgentShield](https://github.com/affaan-m/agentshield) 稽核你的 Claude Code 設定以發現安全問題。

## 啟動時機

- 設定新的 Claude Code 專案時
- 修改 `.claude/settings.json`、`CLAUDE.md` 或 MCP 設定後
- 在 commit 設定變更之前
- 進入具有現有 Claude Code 設定的新 repo 時
- 定期的安全性健康檢查

## 掃描內容

| 檔案 | 檢查項目 |
|------|---------|
| `CLAUDE.md` | 硬式編碼密鑰、自動執行指令、prompt injection 模式 |
| `settings.json` | 過於寬鬆的允許清單、缺少拒絕清單、危險的 bypass flag |
| `mcp.json` | 有風險的 MCP server、硬式編碼 env 密鑰、npx 供應鏈風險 |
| `hooks/` | 透過插值的 command injection、資料外洩、靜默錯誤抑制 |
| `agents/*.md` | 不受限制的工具存取、prompt injection 攻擊面、缺少 model 規格 |

## 前置條件

AgentShield 必須安裝。如有需要，檢查並安裝：

```bash
# 檢查是否已安裝
npx ecc-agentshield --version

# 全域安裝（推薦）
npm install -g ecc-agentshield

# 或直接透過 npx 執行（無需安裝）
npx ecc-agentshield scan .
```

## 使用方式

### 基本掃描

```bash
# 掃描當前專案
npx ecc-agentshield scan

# 掃描特定路徑
npx ecc-agentshield scan --path /path/to/.claude

# 以最低嚴重性過濾掃描
npx ecc-agentshield scan --min-severity medium
```

### 輸出格式

```bash
# 終端輸出（預設）——有顏色的報告含等級
npx ecc-agentshield scan

# JSON——用於 CI/CD 整合
npx ecc-agentshield scan --format json

# Markdown——用於文件
npx ecc-agentshield scan --format markdown

# HTML——自包含深色主題報告
npx ecc-agentshield scan --format html > security-report.html
```

### 自動修復

套用安全的自動可修復項目：

```bash
npx ecc-agentshield scan --fix
```

### Opus 深度分析

執行對抗性三 agent pipeline 進行更深入分析：

```bash
export ANTHROPIC_API_KEY=your-key
npx ecc-agentshield scan --opus --stream
```

執行：
1. **攻擊者（紅隊）**——找出攻擊向量
2. **防禦者（藍隊）**——建議強化措施
3. **稽核者（最終裁決）**——綜合兩方觀點

### 初始化安全設定

從頭建立新的安全 `.claude/` 設定：

```bash
npx ecc-agentshield init
```

### GitHub Action

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: '.'
    min-severity: 'medium'
    fail-on-findings: true
```

## 嚴重性等級

| 等級 | 分數 | 意義 |
|------|------|------|
| A | 90-100 | 安全設定 |
| B | 75-89 | 次要問題 |
| C | 60-74 | 需要關注 |
| D | 40-59 | 重大風險 |
| F | 0-39 | 關鍵漏洞 |

## 解讀結果

### 關鍵發現（立即修復）
- 設定檔中硬式編碼的 API key 或 token
- 允許清單中的 `Bash(*)`（不受限制的 shell 存取）
- 透過 `${file}` 插值的 hook command injection
- 執行 shell 的 MCP server

### 高優先級發現（生產前修復）
- CLAUDE.md 中的自動執行指令（prompt injection 向量）
- 權限中缺少拒絕清單
- 具有不必要 Bash 存取的 agent

### 中等發現（建議修復）
- hook 中靜默錯誤抑制
- 缺少 PreToolUse 安全 hook
- MCP server 設定中的 `npx -y` 自動安裝

## 連結

- **GitHub**：[github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)
- **npm**：[npmjs.com/package/ecc-agentshield](https://www.npmjs.com/package/ecc-agentshield)

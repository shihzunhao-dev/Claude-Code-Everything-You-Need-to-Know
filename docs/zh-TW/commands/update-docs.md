# 更新文件

從單一真相來源同步文件。

## 步驟 1：識別真相來源

| 來源 | 產生內容 |
|------|----------|
| `package.json` scripts | 可用指令參考 |
| `.env.example` | 環境變數文件 |
| `openapi.yaml` / 路由檔案 | API endpoint 參考 |
| 原始碼 exports | 公開 API 文件 |
| `Dockerfile` / `docker-compose.yml` | 基礎設施設定文件 |

## 步驟 2：產生 Script 參考

1. 讀取 `package.json`（或 `Makefile`、`Cargo.toml`、`pyproject.toml`）
2. 擷取所有 scripts/指令及其描述
3. 產生參考表：

```markdown
| 指令 | 描述 |
|------|------|
| `npm run dev` | 以熱重載啟動開發伺服器 |
| `npm run build` | 含型別檢查的正式環境建置 |
| `npm test` | 執行含覆蓋率的測試套件 |
```

## 步驟 3：產生環境文件

1. 讀取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 擷取所有變數及其用途
3. 分類為必要與可選
4. 記錄預期格式和有效值

```markdown
| 變數 | 必要 | 描述 | 範例 |
|------|------|------|------|
| `DATABASE_URL` | 是 | PostgreSQL 連線字串 | `postgres://user:pass@host:5432/db` |
| `LOG_LEVEL` | 否 | 記錄詳細程度（預設：info） | `debug`、`info`、`warn`、`error` |
```

## 步驟 4：更新貢獻指南

產生或更新 `docs/CONTRIBUTING.md`，包含：
- 開發環境設定（必要條件、安裝步驟）
- 可用的 scripts 及其用途
- 測試程序（如何執行、如何撰寫新測試）
- 程式碼風格強制執行（linter、formatter、pre-commit hooks）
- PR 提交清單

## 步驟 5：更新 Runbook

產生或更新 `docs/RUNBOOK.md`，包含：
- 部署程序（逐步說明）
- 健康檢查 endpoint 和監控
- 常見問題及其修復
- 回滾程序
- 警報和升級路徑

## 步驟 6：過期檢查

1. 找出 90 天以上未修改的文件檔案
2. 對照近期原始碼變更進行交叉比對
3. 標記可能過期的文件以供手動審查

## 步驟 7：顯示摘要

```
文件更新
──────────────────────────────
已更新：  docs/CONTRIBUTING.md（scripts 表）
已更新：  docs/ENV.md（3 個新變數）
已標記：  docs/DEPLOY.md（142 天過期）
已跳過：  docs/API.md（未偵測到變更）
──────────────────────────────
```

## 規則

- **單一真相來源**：永遠從程式碼產生，絕不手動編輯產生的區段
- **保留手動區段**：只更新產生的區段；保留手寫的說明文字不變
- **標記產生的內容**：在產生的區段周圍使用 `<!-- AUTO-GENERATED -->` 標記
- **未經要求不建立文件**：只有在指令明確要求時才建立新文件檔案

---
name: opensource-pipeline
description: "開源 pipeline：fork、sanitize 和打包私有專案以安全公開發布。串接 3 個 agent（forker、sanitizer、packager）。觸發詞：'/opensource'、'open source this'、'make this public'、'prepare for open source'。"
origin: ECC
---

# 開源 Pipeline Skill

透過 3 階段 pipeline 安全地開源任何專案：**Fork**（移除密鑰）→ **Sanitize**（驗證乾淨）→ **Package**（CLAUDE.md + setup.sh + README）。

## 啟用時機

- 使用者說「open source this project」或「make this public」
- 使用者想要準備私有 repo 以公開發布
- 使用者需要在推送到 GitHub 前移除密鑰
- 使用者呼叫 `/opensource fork`、`/opensource verify` 或 `/opensource package`

## 命令

| 命令 | 動作 |
|---------|--------|
| `/opensource fork PROJECT` | 完整 pipeline：fork + sanitize + package |
| `/opensource verify PROJECT` | 在現有 repo 上執行 sanitizer |
| `/opensource package PROJECT` | 產生 CLAUDE.md + setup.sh + README |
| `/opensource list` | 顯示所有暫存專案 |
| `/opensource status PROJECT` | 顯示暫存專案的報告 |

## 協議

### /opensource fork PROJECT

**完整 pipeline — 主要工作流程。**

#### 步驟 1：收集參數

解析專案路徑。若 PROJECT 包含 `/`，視為路徑（絕對或相對）。否則檢查：當前工作目錄、`$HOME/PROJECT`，然後詢問使用者。

```
SOURCE_PATH="<已解析的絕對路徑>"
STAGING_PATH="$HOME/opensource-staging/${PROJECT_NAME}"
```

詢問使用者：
1. 「哪個專案？」（若未找到）
2. 「授權條款？（MIT / Apache-2.0 / GPL-3.0 / BSD-3-Clause）」
3. 「GitHub 組織或使用者名稱？」（預設：透過 `gh api user -q .login` 偵測）
4. 「GitHub repo 名稱？」（預設：專案名稱）
5. 「README 的說明？」（分析專案以建議）

#### 步驟 2：建立暫存目錄

```bash
mkdir -p $HOME/opensource-staging/
```

#### 步驟 3：執行 Forker Agent

生成 `opensource-forker` agent：

```
Agent(
  description="Fork {PROJECT} for open-source",
  subagent_type="opensource-forker",
  prompt="""
Fork project for open-source release.

Source: {SOURCE_PATH}
Target: {STAGING_PATH}
License: {chosen_license}

Follow the full forking protocol:
1. Copy files (exclude .git, node_modules, __pycache__, .venv)
2. Strip all secrets and credentials
3. Replace internal references with placeholders
4. Generate .env.example
5. Clean git history
6. Generate FORK_REPORT.md in {STAGING_PATH}/FORK_REPORT.md
"""
)
```

等待完成。讀取 `{STAGING_PATH}/FORK_REPORT.md`。

#### 步驟 4：執行 Sanitizer Agent

生成 `opensource-sanitizer` agent：

```
Agent(
  description="Verify {PROJECT} sanitization",
  subagent_type="opensource-sanitizer",
  prompt="""
Verify sanitization of open-source fork.

Project: {STAGING_PATH}
Source (for reference): {SOURCE_PATH}

Run ALL scan categories:
1. Secrets scan (CRITICAL)
2. PII scan (CRITICAL)
3. Internal references scan (CRITICAL)
4. Dangerous files check (CRITICAL)
5. Configuration completeness (WARNING)
6. Git history audit

Generate SANITIZATION_REPORT.md inside {STAGING_PATH}/ with PASS/FAIL verdict.
"""
)
```

等待完成。讀取 `{STAGING_PATH}/SANITIZATION_REPORT.md`。

**若 FAIL：** 向使用者顯示發現。詢問：「修復這些並重新掃描，還是中止？」
- 若修復：應用修復，重新執行 sanitizer（最多 3 次重試 — 3 次 FAIL 後，呈現所有發現並要求使用者手動修復）
- 若中止：清理暫存目錄

**若 PASS 或 PASS WITH WARNINGS：** 繼續到步驟 5。

#### 步驟 5：執行 Packager Agent

生成 `opensource-packager` agent：

```
Agent(
  description="Package {PROJECT} for open-source",
  subagent_type="opensource-packager",
  prompt="""
Generate open-source packaging for project.

Project: {STAGING_PATH}
License: {chosen_license}
Project name: {PROJECT_NAME}
Description: {description}
GitHub repo: {github_repo}

Generate:
1. CLAUDE.md (commands, architecture, key files)
2. setup.sh (one-command bootstrap, make executable)
3. README.md (or enhance existing)
4. LICENSE
5. CONTRIBUTING.md
6. .github/ISSUE_TEMPLATE/ (bug_report.md, feature_request.md)
"""
)
```

#### 步驟 6：最終審查

向使用者呈現：
```
Open-Source Fork Ready: {PROJECT_NAME}

Location: {STAGING_PATH}
License: {license}
Files generated:
  - CLAUDE.md
  - setup.sh (executable)
  - README.md
  - LICENSE
  - CONTRIBUTING.md
  - .env.example ({N} variables)

Sanitization: {sanitization_verdict}

Next steps:
  1. Review: cd {STAGING_PATH}
  2. Create repo: gh repo create {github_org}/{github_repo} --public
  3. Push: git remote add origin ... && git push -u origin main

Proceed with GitHub creation? (yes/no/review first)
```

#### 步驟 7：GitHub 發布（使用者批准後）

```bash
cd "{STAGING_PATH}"
gh repo create "{github_org}/{github_repo}" --public --source=. --push --description "{description}"
```

---

### /opensource verify PROJECT

獨立執行 sanitizer。解析路徑：若 PROJECT 包含 `/`，視為路徑。否則檢查 `$HOME/opensource-staging/PROJECT`，然後 `$HOME/PROJECT`，再當前目錄。

```
Agent(
  subagent_type="opensource-sanitizer",
  prompt="Verify sanitization of: {resolved_path}. Run all 6 scan categories and generate SANITIZATION_REPORT.md."
)
```

---

### /opensource package PROJECT

獨立執行 packager。詢問「授權條款？」和「說明？」，然後：

```
Agent(
  subagent_type="opensource-packager",
  prompt="Package: {resolved_path} ..."
)
```

---

### /opensource list

```bash
ls -d $HOME/opensource-staging/*/
```

顯示每個專案及 pipeline 進度（FORK_REPORT.md、SANITIZATION_REPORT.md、CLAUDE.md 是否存在）。

---

### /opensource status PROJECT

```bash
cat $HOME/opensource-staging/${PROJECT}/SANITIZATION_REPORT.md
cat $HOME/opensource-staging/${PROJECT}/FORK_REPORT.md
```

## 暫存目錄佈局

```
$HOME/opensource-staging/
  my-project/
    FORK_REPORT.md           # 來自 forker agent
    SANITIZATION_REPORT.md   # 來自 sanitizer agent
    CLAUDE.md                # 來自 packager agent
    setup.sh                 # 來自 packager agent
    README.md                # 來自 packager agent
    .env.example             # 來自 forker agent
    ...                      # 已 sanitize 的專案檔案
```

## 反模式

- **絕不**在未獲使用者批准的情況下推送到 GitHub
- **絕不**跳過 sanitizer — 它是安全閘門
- **絕不**在未修復所有關鍵發現的情況下在 sanitizer FAIL 後繼續
- **絕不**在暫存目錄中留下 `.env`、`*.pem` 或 `credentials.json`

## 最佳實踐

- 對新發布務必執行完整 pipeline（fork → sanitize → package）
- 暫存目錄在明確清理之前持久存在 — 用它進行審查
- 在發布前任何手動修復後重新執行 sanitizer
- 將密鑰參數化而非刪除它們 — 保留專案功能

## 相關 Skill

參見 `security-review` 了解 sanitizer 使用的密鑰偵測模式。

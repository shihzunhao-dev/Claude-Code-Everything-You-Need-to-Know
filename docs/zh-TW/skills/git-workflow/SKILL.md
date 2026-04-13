---
name: git-workflow
description: Git 分支策略、conventional commits、merge vs rebase。當用戶需要設計 Git 工作流程、撰寫 commit 訊息，或決定合併策略時使用。
origin: ECC
---

# Git Workflow

## 何時使用

- 設計團隊的 Git 分支策略
- 撰寫符合 conventional commits 規範的 commit 訊息
- 決定何時使用 merge vs rebase
- 設定 Git hooks 和 CI/CD 整合
- 整理雜亂的 commit 歷史

## Conventional Commits

### 格式

```
<類型>[可選的範圍]: <描述>

[可選的正文]

[可選的頁尾]
```

### 類型

| 類型 | 用途 | 版本影響 |
|------|------|---------|
| `feat` | 新功能 | minor 版本 |
| `fix` | Bug 修復 | patch 版本 |
| `BREAKING CHANGE` | 不相容的 API 變更 | major 版本 |
| `docs` | 文件更新 | 無 |
| `style` | 格式調整（不影響邏輯） | 無 |
| `refactor` | 重構（不是新功能或 bug 修復） | 無 |
| `perf` | 效能改善 | patch |
| `test` | 添加或修正測試 | 無 |
| `chore` | 維護任務（依賴更新等） | 無 |
| `ci` | CI/CD 設定變更 | 無 |

### 範例

```bash
# 新功能
feat(auth): add OAuth2 login with Google

# Bug 修復
fix(api): handle null response from payment gateway

Closes #123

# 不相容的變更
feat(api)!: rename user endpoint from /users to /accounts

BREAKING CHANGE: The /users endpoint has been removed.
Please update all clients to use /accounts instead.

# 較簡單的格式
docs: update README with Docker setup instructions
chore(deps): upgrade react from 18.2 to 18.3
test: add unit tests for OrderService
```

## 分支策略

### GitHub Flow（推薦給大多數團隊）

```
main（永遠可部署）
  ├── feature/add-payment
  ├── fix/login-bug
  └── docs/update-api-docs
```

**規則：**
1. `main` 分支永遠保持可部署狀態
2. 所有工作在功能分支進行
3. 定期推送至遠端（備份 + 協作）
4. 透過 PR/MR 合併至 main
5. PR 合併後立即部署

### Git Flow（適合有版本發布的產品）

```
main（生產版本）
develop（下個版本的整合分支）
  ├── feature/新功能
  ├── release/v1.2.0（預備發布）
  └── hotfix/緊急修復
```

### 分支命名慣例

```
feature/<ticket-id>-brief-description
  feature/AUTH-123-google-oauth

fix/<ticket-id>-brief-description
  fix/BUG-456-payment-null-response

release/v<major>.<minor>.<patch>
  release/v2.1.0

hotfix/<ticket-id>-description
  hotfix/PROD-789-fix-login-crash
```

## Merge vs Rebase

### 使用 Merge（保留歷史）

```bash
# 合併功能分支到 main（保留完整歷史）
git checkout main
git merge --no-ff feature/my-feature

# 何時使用 merge：
# - 公共分支（main、develop）
# - 需要明確的合併點記錄
# - 多人協作的分支
```

### 使用 Rebase（線性歷史）

```bash
# 在功能分支上，重新基於最新的 main
git checkout feature/my-feature
git rebase main

# 推送前（本地整理）
git rebase -i HEAD~5  # 整理最後 5 個 commits

# 何時使用 rebase：
# - 本地功能分支
# - 整理推送前的 commits
# - 保持乾淨的線性歷史

# 黃金法則：永遠不要 rebase 已推送的公共分支！
```

### Squash Merge（推薦的 PR 合併策略）

```bash
# 將功能分支的多個 commits 壓縮成一個
git merge --squash feature/my-feature
git commit -m "feat(auth): add Google OAuth login"

# 優點：
# - 每個功能對應一個乾淨的 commit
# - 容易 revert 整個功能
# - main 分支歷史清晰
```

## 實用指令

### 整理 Commits（Interactive Rebase）

```bash
# 整理最近的 commits
git rebase -i HEAD~5

# 可用的操作：
# pick   保留此 commit
# reword 修改 commit 訊息
# squash 合併到前一個 commit
# fixup  合併到前一個 commit（丟棄此 commit 訊息）
# drop   刪除此 commit
```

### 救援操作

```bash
# 查看所有操作歷史（可以找回刪除的 commits）
git reflog

# 撤銷最後一個 commit（保留變更）
git reset --soft HEAD~1

# 撤銷最後一個 commit（丟棄變更）
git reset --hard HEAD~1  # 謹慎使用！

# 撤銷特定 commit（安全，建立新的 revert commit）
git revert <commit-hash>
```

### Git Hooks

```bash
# pre-commit hook：執行 lint 和格式化
# .git/hooks/pre-commit 或使用 husky

#!/bin/sh
npm run lint
npm run format:check

# commit-msg hook：驗證 commit 訊息格式
# 使用 commitlint
npx --no-install commitlint --edit "$1"
```

## 設定 Commitlint

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'feat', 'fix', 'docs', 'style', 'refactor',
      'perf', 'test', 'chore', 'ci', 'revert'
    ]],
    'subject-max-length': [2, 'always', 100],
    'body-max-line-length': [2, 'always', 200],
  }
};
```

## PR/MR 最佳實踐

```markdown
## 變更摘要
簡短說明這個 PR 做了什麼以及為什麼。

## 測試計畫
- [ ] 單元測試已通過
- [ ] 整合測試已通過
- [ ] 在 staging 環境測試過
- [ ] 已對以下情境進行人工測試：

## 截圖（若有 UI 變更）
before/after 截圖

## 注意事項
- 相依的 PR：#123
- 需要同時部署的設定變更
```

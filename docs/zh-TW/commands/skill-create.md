---
name: skill-create
description: 分析本地 git 歷史以提取程式碼模式並產生 SKILL.md 檔案。Skill Creator GitHub App 的本地版本。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
---

# /skill-create — 本地 Skill 產生

分析您的 repository 的 git 歷史以提取程式碼模式，並產生教導 Claude 您團隊實踐的 SKILL.md 檔案。

## 使用方式

```bash
/skill-create                    # 分析當前 repo
/skill-create --commits 100      # 分析最近 100 個 commit
/skill-create --output ./skills  # 自訂輸出資料夾
/skill-create --instincts        # 同時為 continuous-learning-v2 產生 instinct
```

## 執行的內容

1. **解析 Git 歷史** — 分析 commit、檔案變更和模式
2. **偵測模式** — 識別重複出現的工作流程和慣例
3. **產生 SKILL.md** — 建立有效的 Claude Code skill 檔案
4. **選擇性建立 Instinct** — 用於 continuous-learning-v2 系統

## 分析步驟

### 第 1 步：蒐集 Git 資料

```bash
# 取得最近的 commit 及檔案變更
git log --oneline -n ${COMMITS:-200} --name-only --pretty=format:"%H|%s|%ad" --date=short

# 依檔案取得 commit 頻率
git log --oneline -n 200 --name-only | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# 取得 commit 訊息模式
git log --oneline -n 200 | cut -d' ' -f2- | head -50
```

### 第 2 步：偵測模式

尋找以下類型的模式：

| 模式 | 偵測方法 |
|---------|-----------------|
| **Commit 慣例** | commit 訊息的正規表達式（feat:、fix:、chore:）|
| **檔案共同變更** | 總是一起變更的檔案 |
| **工作流程順序** | 重複的檔案變更模式 |
| **架構** | 資料夾結構和命名慣例 |
| **測試模式** | 測試檔案位置、命名、覆蓋率 |

### 第 3 步：產生 SKILL.md

輸出格式：

```markdown
---
name: {repo-name}-patterns
description: Coding patterns extracted from {repo-name}
version: 1.0.0
source: local-git-analysis
analyzed_commits: {count}
---

# {Repo Name} Patterns

## Commit Conventions
{detected commit message patterns}

## Code Architecture
{detected folder structure and organization}

## Workflows
{detected repeating file change patterns}

## Testing Patterns
{detected test conventions}
```

### 第 4 步：產生 Instinct（若使用 --instincts）

用於 continuous-learning-v2 整合：

```yaml
---
id: {repo}-commit-convention
trigger: "when writing a commit message"
confidence: 0.8
domain: git
source: local-repo-analysis
---

# Use Conventional Commits

## Action
Prefix commits with: feat:, fix:, chore:, docs:, test:, refactor:

## Evidence
- Analyzed {n} commits
- {percentage}% follow conventional commit format
```

## 輸出範例

在 TypeScript 專案上執行 `/skill-create` 可能產生：

```markdown
---
name: my-app-patterns
description: Coding patterns from my-app repository
version: 1.0.0
source: local-git-analysis
analyzed_commits: 150
---

# My App Patterns

## Commit Conventions

此專案使用**慣例式 commit**：
- `feat:` — 新功能
- `fix:` — Bug 修復
- `chore:` — 維護任務
- `docs:` — 文件更新

## Code Architecture

```
src/
├── components/     # React components (PascalCase.tsx)
├── hooks/          # Custom hooks (use*.ts)
├── utils/          # Utility functions
├── types/          # TypeScript type definitions
└── services/       # API and external services
```

## Workflows

### 新增元件
1. 建立 `src/components/ComponentName.tsx`
2. 在 `src/components/__tests__/ComponentName.test.tsx` 新增測試
3. 從 `src/components/index.ts` export

### 資料庫 Migration
1. 修改 `src/db/schema.ts`
2. 執行 `pnpm db:generate`
3. 執行 `pnpm db:migrate`

## Testing Patterns

- 測試檔案：`__tests__/` 資料夾或 `.test.ts` 後綴
- 覆蓋率目標：80%+
- 框架：Vitest
```

## GitHub App 整合

若要獲得進階功能（10k+ commit、團隊共享、自動 PR），使用 [Skill Creator GitHub App](https://github.com/apps/skill-creator)：

- 安裝：[github.com/apps/skill-creator](https://github.com/apps/skill-creator)
- 在任何 issue 上評論 `/skill-creator analyze`
- 收到含產生 skill 的 PR

## 相關指令

- `/instinct-import` — 匯入產生的 instinct
- `/instinct-status` — 查看已學習的 instinct
- `/evolve` — 將 instinct 叢集成 skill/agent

---

*屬於 [Everything Claude Code](https://github.com/affaan-m/everything-claude-code)*

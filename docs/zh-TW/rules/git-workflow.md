# Git 工作流程

## Commit 訊息格式

```
<type>: <description>

<optional body>
```

類型：feat、fix、refactor、docs、test、chore、perf、ci

注意：歸屬透過 ~/.claude/settings.json 全域停用。

## Pull Request 工作流程

建立 PR 時：
1. 分析完整 commit 歷史（不只是最新 commit）
2. 使用 `git diff [base-branch]...HEAD` 查看所有變更
3. 起草全面的 PR 摘要
4. 包含帶 TODO 的測試計畫
5. 如果是新分支，使用 `-u` flag 推送

> 關於 git 操作前的完整開發流程（規劃、TDD、程式碼審查），
> 請參閱 [development-workflow.md](./development-workflow.md)。

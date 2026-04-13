---
description: 列出所有已設定的 hookify 規則
---

以格式化表格找出並顯示所有 hookify 規則。

## 步驟

1. 找出所有 `.claude/hookify.*.local.md` 檔案
2. 讀取每個檔案的 frontmatter：
   - `name`
   - `enabled`
   - `event`
   - `action`
   - `pattern`
3. 以表格形式顯示：

| Rule | Enabled | Event | Pattern | File |
|------|---------|-------|---------|------|

4. 顯示規則數量，並提醒使用者之後可使用 `/hookify-configure` 變更狀態。

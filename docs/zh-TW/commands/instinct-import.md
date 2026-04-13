---
name: instinct-import
description: 從檔案或 URL 將 instinct 匯入至專案/全域範圍
command: true
---

# Instinct Import 指令

## 實作方式

使用 plugin 根目錄路徑執行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" import <file-or-url> [--dry-run] [--force] [--min-confidence 0.7] [--scope project|global]
```

若未設定 `CLAUDE_PLUGIN_ROOT`（手動安裝時）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py import <file-or-url>
```

從本機檔案路徑或 HTTP(S) URL 匯入 instinct。

## 使用方式

```
/instinct-import team-instincts.yaml
/instinct-import https://github.com/org/repo/instincts.yaml
/instinct-import team-instincts.yaml --dry-run
/instinct-import team-instincts.yaml --scope global --force
```

## 執行步驟

1. 取得 instinct 檔案（本機路徑或 URL）
2. 解析並驗證格式
3. 與現有 instinct 進行重複檢查
4. 合併或新增 instinct
5. 儲存至繼承的 instinct 資料夾：
   - 專案範圍：`~/.claude/homunculus/projects/<project-id>/instincts/inherited/`
   - 全域範圍：`~/.claude/homunculus/instincts/inherited/`

## 匯入流程

```
 Importing instincts from: team-instincts.yaml
================================================

Found 12 instincts to import.

Analyzing conflicts...

## New Instincts (8)
These will be added:
  ✓ use-zod-validation (confidence: 0.7)
  ✓ prefer-named-exports (confidence: 0.65)
  ✓ test-async-functions (confidence: 0.8)
  ...

## Duplicate Instincts (3)
Already have similar instincts:
  WARNING: prefer-functional-style
     Local: 0.8 confidence, 12 observations
     Import: 0.7 confidence
     → Keep local (higher confidence)

  WARNING: test-first-workflow
     Local: 0.75 confidence
     Import: 0.9 confidence
     → Update to import (higher confidence)

Import 8 new, update 1?
```

## 合併行為

當匯入的 instinct 與現有 ID 重複時：
- 信心度較高的匯入項目成為更新候選
- 信心度相等或較低的匯入項目會被略過
- 除非使用 `--force`，否則需要使用者確認

## 來源追蹤

匯入的 instinct 會標記：
```yaml
source: inherited
scope: project
imported_from: "team-instincts.yaml"
project_id: "a1b2c3d4e5f6"
project_name: "my-project"
```

## 旗標說明

- `--dry-run`：預覽而不實際匯入
- `--force`：略過確認提示
- `--min-confidence <n>`：僅匯入超過門檻的 instinct
- `--scope <project|global>`：選擇目標範圍（預設：`project`）

## 輸出結果

匯入完成後：
```
PASS: Import complete!

Added: 8 instincts
Updated: 1 instinct
Skipped: 3 instincts (equal/higher confidence already exists)

New instincts saved to: ~/.claude/homunculus/instincts/inherited/

Run /instinct-status to see all instincts.
```

---
name: instinct-export
description: 將 instinct 從專案/全域範圍匯出至檔案
command: /instinct-export
---

# Instinct Export 指令

將 instinct 匯出為可分享的格式。適合用於：
- 與隊友分享
- 轉移到新機器
- 貢獻至專案慣例

## 使用方式

```
/instinct-export                           # 匯出所有個人 instinct
/instinct-export --domain testing          # 僅匯出 testing 領域的 instinct
/instinct-export --min-confidence 0.7      # 僅匯出高信心度的 instinct
/instinct-export --output team-instincts.yaml
/instinct-export --scope project --output project-instincts.yaml
```

## 執行步驟

1. 偵測當前專案環境
2. 依選定的範圍載入 instinct：
   - `project`：僅限當前專案
   - `global`：僅限全域
   - `all`：專案 + 全域合併（預設）
3. 套用篩選條件（`--domain`、`--min-confidence`）
4. 將 YAML 格式的匯出結果寫入檔案（若未指定輸出路徑則輸出至 stdout）

## 輸出格式

建立一個 YAML 檔案：

```yaml
# Instincts Export
# Generated: 2025-01-22
# Source: personal
# Count: 12 instincts

---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.8
domain: code-style
source: session-observation
scope: project
project_id: a1b2c3d4e5f6
project_name: my-app
---

# Prefer Functional Style

## Action
Use functional patterns over classes.
```

## 旗標說明

- `--domain <name>`：僅匯出指定領域
- `--min-confidence <n>`：最低信心度門檻
- `--output <file>`：輸出檔案路徑（省略時輸出至 stdout）
- `--scope <project|global|all>`：匯出範圍（預設：`all`）

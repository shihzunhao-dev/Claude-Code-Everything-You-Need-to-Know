---
name: canary-watch
description: 使用此 skill 在部署、合併或依賴升級後監控已部署的 URL 是否出現回歸。
origin: ECC
---

# Canary Watch — 部署後監控

## 何時使用

- 部署到生產環境或 staging 後
- 合併高風險 PR 後
- 想驗證修復是否真的解決了問題時
- 發布窗口期間的持續監控
- 依賴升級後

## 運作方式

監控已部署的 URL 是否出現回歸。在停止或監控窗口到期之前循環執行。

### 監控內容

```
1. HTTP 狀態——頁面是否回傳 200？
2. Console 錯誤——之前沒有的新錯誤？
3. 網路失敗——失敗的 API 調用、5xx 回應？
4. 效能——LCP/CLS/INP 相對基準線的回歸？
5. 內容——關鍵元素是否消失？（h1、nav、footer、CTA）
6. API 健康——關鍵 endpoint 是否在 SLA 內回應？
```

### 監控模式

**快速檢查**（預設）：單次掃描，回報結果
```
/canary-watch https://myapp.com
```

**持續監控**：每 N 分鐘檢查 M 小時
```
/canary-watch https://myapp.com --interval 5m --duration 2h
```

**差異模式**：比較 staging vs 生產環境
```
/canary-watch --compare https://staging.myapp.com https://myapp.com
```

### 警報閾值

```yaml
critical:  # 立即警報
  - HTTP 狀態 != 200
  - Console 錯誤數量 > 5（僅新錯誤）
  - LCP > 4s
  - API endpoint 回傳 5xx

warning:   # 在報告中標記
  - LCP 比基準線增加 > 500ms
  - CLS > 0.1
  - 新的 console 警告
  - 回應時間 > 基準線的 2 倍

info:      # 僅記錄
  - 輕微效能變化
  - 新的網路請求（添加了第三方腳本？）
```

### 通知

當跨越嚴重閾值時：
- 桌面通知（macOS/Linux）
- 可選：Slack/Discord webhook
- 記錄到 `~/.claude/canary-watch.log`

## 輸出

```markdown
## Canary 報告 — myapp.com — 2026-03-23 03:15 PST

### 狀態：健康 ✓

| 檢查 | 結果 | 基準線 | 差異 |
|-------|--------|----------|-------|
| HTTP | 200 ✓ | 200 | — |
| Console 錯誤 | 0 ✓ | 0 | — |
| LCP | 1.8s ✓ | 1.6s | +200ms |
| CLS | 0.01 ✓ | 0.01 | — |
| API /health | 145ms ✓ | 120ms | +25ms |

### 未偵測到回歸。部署正常。
```

## 整合

與以下配合使用：
- `/browser-qa` 用於部署前驗證
- Hooks：在 `git push` 上添加為 PostToolUse hook 以在部署後自動檢查
- CI：在部署步驟後在 GitHub Actions 中執行

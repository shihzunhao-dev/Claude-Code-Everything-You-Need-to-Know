---
name: dashboard-builder
description: 為 Grafana 和 SigNoz 建構監控 dashboard。當用戶需要建立或修改可觀測性 dashboard、定義指標與 panel、設定警示，或設計服務健康視圖時使用。
origin: ECC
---

# Dashboard Builder

## 何時使用

- 為服務或基礎設施建立新的監控 dashboard
- 在現有 dashboard 新增或修改 panel
- 設計警示規則與閾值
- 建立 SLO/SLA 追蹤視圖
- 遷移或標準化 dashboard 組態

## 支援的平台

- **Grafana** — 通用指標、日誌、trace 視覺化
- **SigNoz** — OpenTelemetry 原生的 APM 與分散式追蹤

## 工作流程

### 1. 定義目的

在建構前先釐清：

- 這個 dashboard 服務於誰（開發人員、SRE、管理層）
- 需要回答什麼問題
- 主要信號：延遲、錯誤率、吞吐量、飽和度（RED/USE 方法）
- 更新頻率與資料保留需求

### 2. 組織 Panel 配置

遵循視覺層次：

```
列 1：關鍵健康指標（服務狀態、SLO 合規）
列 2：吞吐量與錯誤率（請求/秒、錯誤率 %）
列 3：延遲分佈（p50、p95、p99）
列 4：資源使用（CPU、記憶體、磁碟）
列 5：依賴狀態（資料庫、快取、下游服務）
```

### 3. Grafana Dashboard JSON 結構

```json
{
  "title": "Service Health — {service-name}",
  "uid": "unique-dashboard-id",
  "tags": ["service", "production"],
  "refresh": "30s",
  "time": { "from": "now-1h", "to": "now" },
  "panels": [
    {
      "type": "stat",
      "title": "Error Rate",
      "targets": [
        {
          "expr": "rate(http_requests_total{status=~\"5..\"}[5m]) / rate(http_requests_total[5m])",
          "legendFormat": "Error Rate"
        }
      ],
      "thresholds": {
        "steps": [
          { "value": 0, "color": "green" },
          { "value": 0.01, "color": "yellow" },
          { "value": 0.05, "color": "red" }
        ]
      }
    }
  ]
}
```

### 4. 警示規則

設定警示時包含：

- **條件**：觸發警示的 PromQL/NRQL 運算式
- **閾值**：警告與嚴重等級
- **評估間隔**：多久評估一次規則
- **通知頻道**：Slack、PagerDuty、email
- **靜音期**：避免在維護期間發送警示

```yaml
# Grafana 警示規則範例
apiVersion: 1
groups:
  - name: service-alerts
    rules:
      - alert: HighErrorRate
        expr: error_rate > 0.05
        for: 5m
        annotations:
          summary: "Error rate exceeded 5%"
        labels:
          severity: critical
```

### 5. SigNoz 設定

SigNoz 使用 OpenTelemetry 資料：

- 透過 APM tab 建立服務層級的 dashboard
- 使用內建的 trace 視圖進行依賴分析
- 在「Alerts」建立基於 PromQL 的警示
- 在「Logs」設定日誌基礎的監控

## Dashboard 品質檢查清單

- [ ] Panel 標題清晰描述所顯示的內容
- [ ] 所有指標都有適當的單位（ms、req/s、%）
- [ ] 閾值顏色一致（綠=健康、黃=警告、紅=嚴重）
- [ ] 時間範圍預設值對受眾有意義
- [ ] 警示設定了正確的收件人
- [ ] Dashboard 有版本標籤與負責人說明
- [ ] 包含連結至 runbook 或文件

---
name: deployment-patterns
description: CI/CD、Docker、藍綠/金絲雀/滾動部署策略。當用戶需要設計、實作或除錯部署流水線、容器化策略，或零停機部署模式時使用。
origin: ECC
---

# Deployment Patterns

## 何時使用

- 設計或改善 CI/CD 流水線
- 選擇適合工作負載的部署策略
- 容器化應用程式
- 實作零停機部署
- 除錯部署失敗或回滾問題

## 部署策略

### 藍綠部署（Blue-Green）

兩個相同的環境（藍色=目前，綠色=新版）：

```yaml
# 流量切換範例（Nginx）
upstream backend {
  server green-service:8080;  # 切換前改為 blue-service
}
```

**優點：** 即時回滾、無停機  
**缺點：** 資源成本加倍、資料庫遷移複雜  
**適用情境：** 高流量生產服務、需要快速回滾

### 金絲雀部署（Canary）

逐漸將流量移轉至新版本：

```yaml
# Kubernetes 金絲雀範例
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: my-service
spec:
  http:
  - route:
    - destination:
        host: my-service-stable
      weight: 90
    - destination:
        host: my-service-canary
      weight: 10
```

**優點：** 降低風險、可以監控真實流量影響  
**缺點：** 部署時間較長、需要功能旗標或版本路由  
**適用情境：** 重大功能變更、API 版本控制

### 滾動部署（Rolling）

逐漸以新版本替換實例：

```yaml
# Kubernetes 滾動更新
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

**優點：** 資源效率高、Kubernetes 原生支援  
**缺點：** 混合版本並行運行、回滾較慢  
**適用情境：** 無狀態服務、向後相容的變更

## CI/CD 流水線結構

```yaml
# GitHub Actions 範例
name: Deploy

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test

  build:
    needs: test
    steps:
      - name: Build Docker image
        run: docker build -t $IMAGE_TAG .
      - name: Push to registry
        run: docker push $IMAGE_TAG

  deploy:
    needs: build
    environment: production
    steps:
      - name: Deploy to Kubernetes
        run: kubectl set image deployment/app app=$IMAGE_TAG
      - name: Verify rollout
        run: kubectl rollout status deployment/app
```

## Docker 最佳實踐

### 多階段建置

```dockerfile
# 建置階段
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# 執行階段
FROM node:20-alpine AS runtime
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

### 容器安全

- 使用非 root 使用者執行
- 固定基礎映像版本（非 `latest`）
- 掃描映像的已知 CVE
- 最小化映像層與安裝的套件

## 資料庫遷移策略

部署包含資料庫變更時：

1. **向前相容遷移**：先執行遷移，再部署程式碼
2. **Feature flag**：功能旗標隱藏新欄位直到遷移完成
3. **雙重寫入**：在舊欄位與新欄位都寫入（遷移期間）
4. **回滾計畫**：每個遷移都要有對應的降版腳本

## 部署就緒檢查清單

- [ ] 健康檢查端點已實作（`/health`、`/ready`）
- [ ] 優雅關機處理（SIGTERM 信號）
- [ ] 環境變數/密鑰已設定
- [ ] 日誌格式結構化（JSON）
- [ ] 指標已暴露給監控系統
- [ ] 已定義回滾程序
- [ ] 資料庫遷移已測試並可回滾

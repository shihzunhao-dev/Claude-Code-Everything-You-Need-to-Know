---
name: docker-patterns
description: Docker Compose、網路、volumes、容器安全模式。當用戶需要容器化應用程式、設定多容器環境，或實作容器安全最佳實踐時使用。
origin: ECC
---

# Docker Patterns

## 何時使用

- 容器化新的或現有的應用程式
- 設定 Docker Compose 多服務環境
- 配置容器網路與 volumes
- 實作容器安全最佳實踐
- 優化 Docker 映像大小與建置速度

## Dockerfile 最佳實踐

### 多階段建置

```dockerfile
# Node.js 應用程式範例
FROM node:20-alpine AS dependencies
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runtime
WORKDIR /app

# 建立非 root 使用者
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

COPY --from=dependencies /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist

USER appuser
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/index.js"]
```

### Python 應用程式

```dockerfile
FROM python:3.12-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

FROM base AS dependencies
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM base AS runtime
WORKDIR /app
RUN useradd --create-home --shell /bin/bash appuser
COPY --from=dependencies /usr/local/lib/python3.12 /usr/local/lib/python3.12
COPY --chown=appuser:appuser . .
USER appuser
EXPOSE 8000
CMD ["gunicorn", "app.wsgi:application", "--bind", "0.0.0.0:8000"]
```

### .dockerignore

```
# .dockerignore
node_modules/
.git/
.env
.env.*
*.log
dist/
__pycache__/
*.pyc
.pytest_cache/
coverage/
.DS_Store
README.md
docker-compose*.yml
```

## Docker Compose

### 完整的多服務設定

```yaml
# docker-compose.yml
version: '3.9'

services:
  api:
    build:
      context: ./api
      dockerfile: Dockerfile
      target: runtime
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:${DB_PASSWORD}@db:5432/app
      - REDIS_URL=redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - app-network
    volumes:
      - uploads:/app/uploads
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: '0.5'

  db:
    image: postgres:15-alpine
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    networks:
      - app-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD} --maxmemory 256mb --maxmemory-policy allkeys-lru
    volumes:
      - redis-data:/data
    networks:
      - app-network
    healthcheck:
      test: ["CMD", "redis-cli", "--pass", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    restart: unless-stopped

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - api
    networks:
      - app-network
    restart: unless-stopped

networks:
  app-network:
    driver: bridge

volumes:
  postgres-data:
  redis-data:
  uploads:
```

### 開發環境覆蓋

```yaml
# docker-compose.override.yml（開發環境）
services:
  api:
    build:
      target: development
    volumes:
      - ./api:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
    command: npm run dev:watch

  db:
    ports:
      - "5432:5432"  # 在開發環境暴露資料庫端口

  redis:
    ports:
      - "6379:6379"
```

## 容器網路

### 網路隔離模式

```yaml
networks:
  # 公開網路（面向 internet）
  frontend:
    driver: bridge
  
  # 內部網路（服務間通訊）
  backend:
    driver: bridge
    internal: true  # 禁止外部訪問
  
  # 資料庫網路（最嚴格隔離）
  database:
    driver: bridge
    internal: true

services:
  nginx:
    networks:
      - frontend
      - backend
  
  api:
    networks:
      - backend
      - database
  
  db:
    networks:
      - database  # 只有 api 可以訪問
```

## Volumes 管理

```yaml
volumes:
  # 持久化資料（不隨容器刪除而消失）
  postgres-data:
    driver: local
  
  # 綁定掛載（適合開發環境的即時同步）
  # 在服務定義中使用：
  # volumes:
  #   - ./local-dir:/container-dir

  # 臨時存儲（容器重啟後清空，但比容器內部快）
  tmp-cache:
    driver: tmpfs
```

## 容器安全

### 安全設定清單

```yaml
services:
  api:
    # 以非 root 使用者執行
    user: "1000:1000"
    
    # 唯讀根檔案系統
    read_only: true
    
    # 允許寫入的必要目錄
    tmpfs:
      - /tmp
      - /app/cache
    
    # 限制 Linux capabilities
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE  # 只在需要綁定低於 1024 的端口時
    
    # 防止權限提升
    security_opt:
      - no-new-privileges:true
    
    # 資源限制
    deploy:
      resources:
        limits:
          memory: 512M
          cpus: '0.5'
        reservations:
          memory: 256M
```

### 密鑰管理

```yaml
# 使用 Docker secrets（Swarm 模式）或環境變數
secrets:
  db_password:
    external: true

services:
  api:
    secrets:
      - db_password
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password

# 讀取 secret 的程式碼
import os

password = open(os.environ['DB_PASSWORD_FILE']).read().strip()
```

## 常用指令

```bash
# 建置並啟動
docker compose up --build -d

# 查看日誌
docker compose logs -f api

# 進入容器
docker compose exec api sh

# 清理未使用的資源
docker system prune -a --volumes

# 確認映像安全性（使用 trivy）
trivy image my-app:latest

# 檢查映像大小
docker images my-app:latest
```

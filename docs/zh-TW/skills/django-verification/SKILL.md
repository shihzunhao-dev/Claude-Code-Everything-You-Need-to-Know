---
name: django-verification
description: Django 驗證迴圈：12 階段部署前檢查清單。當用戶需要在部署前全面驗證 Django 應用程式時使用。
origin: ECC
---

# Django Verification

## 何時使用

- 在部署至生產環境之前
- 審查 Django 應用程式的整體健康狀況
- 驗證程式碼變更不會破壞現有功能
- 設定 CI/CD 流水線的驗證步驟

## 12 階段驗證清單

### 階段 1：環境設定

```bash
# 確認設定載入正確
python manage.py check --deploy

# 輸出範例（修復所有警告）：
# WARNINGS:
# ?: (security.W004) You have not set a value for SECURE_HSTS_SECONDS
# ?: (security.W008) Your SECRET_KEY has less than 50 characters.
```

### 階段 2：資料庫遷移

```bash
# 確認沒有未套用的遷移
python manage.py showmigrations | grep "\[ \]"
# 預期輸出：空（所有遷移都已套用）

# 確認沒有遺失的遷移（模型有變更但沒有對應遷移）
python manage.py makemigrations --check
# 預期輸出：No changes detected
```

### 階段 3：靜態檔案

```bash
# 收集靜態檔案
python manage.py collectstatic --no-input

# 確認靜態檔案伺服正常（生產環境使用 whitenoise 或 CDN）
python manage.py findstatic admin/css/base.css
```

### 階段 4：安全檢查

```bash
# Django 內建安全檢查
python manage.py check --deploy

# 手動確認事項：
# □ DEBUG=False
# □ SECRET_KEY 不在版本控制中
# □ ALLOWED_HOSTS 已正確設定
# □ 資料庫憑證使用環境變數
```

### 階段 5：依賴安全性

```bash
# 檢查已知漏洞
pip install safety
safety check -r requirements.txt

# 更新有漏洞的套件
pip audit
```

### 階段 6：程式碼品質

```bash
# Linting
flake8 apps/ --max-line-length=100

# 類型檢查
mypy apps/ --ignore-missing-imports

# 程式碼格式
black --check apps/
isort --check-only apps/
```

### 階段 7：單元測試

```bash
# 執行所有測試
pytest apps/ -v

# 確認覆蓋率達到閾值
pytest --cov=apps --cov-fail-under=80

# 執行特定應用的測試
pytest apps/users/ apps/products/ -v
```

### 階段 8：整合測試

```bash
# 執行 API 測試
pytest apps/ -m "integration" -v

# 測試資料庫連線
python manage.py dbshell --command="\conninfo"

# 測試 Redis 連線（若使用）
python -c "import redis; r = redis.from_url('redis://localhost'); r.ping()"
```

### 階段 9：效能驗證

```python
# 使用 django-silk 或 django-debug-toolbar 識別慢查詢
# 確認沒有 N+1 查詢

# 檢查慢查詢日誌
# 在 settings.py 中設定：
LOGGING = {
    'loggers': {
        'django.db.backends': {
            'level': 'DEBUG',
            'handlers': ['console'],
        },
    }
}
```

### 階段 10：API 契約驗證

```bash
# 若使用 drf-spectacular，確認 schema 有效
python manage.py spectacular --validate

# 執行 API 端對端測試
pytest apps/ -m "e2e" -v
```

### 階段 11：日誌與監控

確認以下項目：
- 結構化日誌已設定（JSON 格式）
- Sentry 或錯誤追蹤已整合
- 健康檢查端點存在且可用
- 指標收集已啟用

```python
# 健康檢查端點範例
from django.http import JsonResponse
from django.db import connection

def health_check(request):
    try:
        connection.ensure_connection()
        db_ok = True
    except Exception:
        db_ok = False
    
    status = 200 if db_ok else 503
    return JsonResponse({
        'status': 'healthy' if db_ok else 'unhealthy',
        'database': 'ok' if db_ok else 'error',
    }, status=status)
```

### 階段 12：部署驗證

```bash
# 生產環境煙霧測試（部署後）
curl -f https://api.example.com/health/ || exit 1
curl -f https://api.example.com/api/products/ -H "Accept: application/json" || exit 1

# 確認非預期的路由沒有暴露
curl -f https://api.example.com/admin/ -o /dev/null -w "%{http_code}"
# 預期：302（重導向至登入），不應是 200（直接訪問）
```

## CI/CD 整合

```yaml
# .github/workflows/django-verify.yml
name: Django Verification

on: [push, pull_request]

jobs:
  verify:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: postgres
          POSTGRES_PASSWORD: postgres

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      
      - name: Install dependencies
        run: pip install -r requirements/test.txt
      
      - name: Run checks
        run: |
          python manage.py check --deploy
          python manage.py makemigrations --check
      
      - name: Run tests
        run: pytest --cov=apps --cov-fail-under=80
      
      - name: Security scan
        run: safety check -r requirements/base.txt
```

## 驗證失敗處理

| 失敗階段 | 嚴重程度 | 行動 |
|---------|---------|------|
| 遷移缺失 | CRITICAL | 不允許部署 |
| 安全警告 | HIGH | 修復後部署 |
| 測試失敗 | HIGH | 不允許部署 |
| 覆蓋率不足 | MEDIUM | 加強測試後部署 |
| Linting 警告 | LOW | 記錄並計劃修復 |

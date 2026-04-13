---
name: django-security
description: Django 安全性：CSRF、XSS、SQL injection、RBAC、速率限制。當用戶需要強化 Django 應用程式安全、審查安全漏洞，或實作存取控制時使用。
origin: ECC
---

# Django Security

## 何時使用

- 審查 Django 應用程式的安全漏洞
- 實作身份驗證與授權系統
- 設定 CSRF、XSS、SQL injection 防護
- 建立速率限制以防止暴力攻擊
- 設定安全的生產環境設定

## 安全設定基線

```python
# settings/production.py

# HTTPS 強制
SECURE_SSL_REDIRECT = True
SECURE_HSTS_SECONDS = 31536000
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True

# Cookie 安全
SESSION_COOKIE_SECURE = True
SESSION_COOKIE_HTTPONLY = True
SESSION_COOKIE_SAMESITE = 'Lax'
CSRF_COOKIE_SECURE = True
CSRF_COOKIE_HTTPONLY = True

# 內容安全策略（使用 django-csp）
CSP_DEFAULT_SRC = ("'self'",)
CSP_SCRIPT_SRC = ("'self'", "'nonce-{nonce}'")
CSP_STYLE_SRC = ("'self'", "'unsafe-inline'")

# 其他安全標頭
X_FRAME_OPTIONS = 'DENY'
SECURE_CONTENT_TYPE_NOSNIFF = True
SECURE_BROWSER_XSS_FILTER = True

# 密碼安全
AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator'},
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator',
     'OPTIONS': {'min_length': 12}},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]
```

## CSRF 防護

Django 預設啟用 CSRF，但需注意以下情況：

```python
# API 視圖通常需要停用 CSRF（使用 Token 認證代替）
from rest_framework.authentication import TokenAuthentication
from rest_framework.permissions import IsAuthenticated

class MyAPIView(APIView):
    authentication_classes = [TokenAuthentication]
    permission_classes = [IsAuthenticated]
    # CSRF 不適用於 Token 認證

# 若確實需要在視圖中停用 CSRF（謹慎使用）
from django.views.decorators.csrf import csrf_exempt

@csrf_exempt  # 只在有充分理由時使用
def webhook_endpoint(request):
    # 改用 webhook 簽名驗證
    verify_webhook_signature(request)
    # ...
```

## SQL Injection 防護

```python
# 危險：原始 SQL 字串拼接
def get_user(username):
    # 永遠不要這樣做！
    return User.objects.raw(f"SELECT * FROM users WHERE username = '{username}'")

# 安全：使用 ORM（自動參數化）
def get_user(username):
    return User.objects.get(username=username)

# 若必須使用原始 SQL，使用參數化查詢
from django.db import connection

def search_products(name, min_price):
    with connection.cursor() as cursor:
        cursor.execute(
            "SELECT * FROM products WHERE name LIKE %s AND price >= %s",
            [f'%{name}%', min_price]  # 永遠使用參數，不要字串拼接
        )
        return cursor.fetchall()

# 使用 extra() 時也需要安全使用
Product.objects.extra(
    where=['name LIKE %s'],
    params=[f'%{search_term}%']
)
```

## XSS 防護

```python
# Django 模板自動 escape HTML
# {{ user_input }} 自動安全

# 只在信任的內容上使用 |safe 過濾器
{{ sanitized_html_content|safe }}  # 只有在確認已清理後才使用

# 在 Python 程式碼中 escape
from django.utils.html import escape, format_html

def render_comment(comment_text):
    # escape() 確保安全
    safe_text = escape(comment_text)
    return format_html('<p class="comment">{}</p>', comment_text)
    # format_html 自動 escape 參數
```

## 角色型存取控制（RBAC）

```python
# models.py - 自訂權限
class Product(models.Model):
    class Meta:
        permissions = [
            ('can_publish', 'Can publish products'),
            ('can_feature', 'Can feature products on homepage'),
            ('view_analytics', 'Can view product analytics'),
        ]

# 在視圖中使用
from rest_framework.permissions import BasePermission

class CanPublishProducts(BasePermission):
    message = 'You do not have permission to publish products.'
    
    def has_permission(self, request, view):
        return request.user.has_perm('products.can_publish')
    
    def has_object_permission(self, request, view, obj):
        # 物件層級權限：只能發布自己的產品
        return obj.created_by == request.user or request.user.is_staff

class ProductPublishView(APIView):
    permission_classes = [IsAuthenticated, CanPublishProducts]

# 使用 Django Guardian 進行物件層級權限
from guardian.shortcuts import assign_perm, remove_perm

# 授予權限
assign_perm('products.can_publish', user, product_instance)

# 撤銷權限
remove_perm('products.can_publish', user, product_instance)
```

### 角色系統

```python
# 使用 django-role-permissions 或自訂方案
from django.contrib.auth.models import Group

class UserRole:
    ADMIN = 'admin'
    MANAGER = 'manager'
    EDITOR = 'editor'
    VIEWER = 'viewer'

def assign_role(user, role: str):
    group, _ = Group.objects.get_or_create(name=role)
    user.groups.add(group)
    
def has_role(user, role: str) -> bool:
    return user.groups.filter(name=role).exists()
```

## 速率限制

```python
# 使用 django-ratelimit
from django_ratelimit.decorators import ratelimit
from django_ratelimit.exceptions import Ratelimited

@ratelimit(key='ip', rate='10/m', block=True)
def login_view(request):
    # 每個 IP 每分鐘最多 10 次請求
    pass

@ratelimit(key='user', rate='100/h', block=False)
def api_endpoint(request):
    if getattr(request, 'limited', False):
        return Response({'error': 'Rate limit exceeded'}, status=429)
    # 繼續處理

# 在 DRF 中使用
from rest_framework.throttling import UserRateThrottle, AnonRateThrottle

class BurstRateThrottle(UserRateThrottle):
    scope = 'burst'

class SustainedRateThrottle(UserRateThrottle):
    scope = 'sustained'

# settings.py
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',
        'user': '1000/day',
        'burst': '60/min',
        'sustained': '1000/day',
    }
}
```

## 敏感資料保護

```python
# 使用 django-encrypted-fields 加密敏感欄位
from encrypted_fields.fields import EncryptedCharField

class UserProfile(models.Model):
    ssn = EncryptedCharField(max_length=11, blank=True)
    # 存入資料庫時自動加密，讀取時自動解密

# 密碼雜湊（Django 內建）
from django.contrib.auth.hashers import make_password, check_password

hashed = make_password('my_password')  # bcrypt/argon2 雜湊
is_valid = check_password('my_password', hashed)

# 設定最強的密碼雜湊演算法
PASSWORD_HASHERS = [
    'django.contrib.auth.hashers.Argon2PasswordHasher',
    'django.contrib.auth.hashers.PBKDF2PasswordHasher',
]
```

## 安全審查清單

```
認證與授權：
□ 所有 API 端點都有適當的 permission_classes
□ 物件層級權限正確實作
□ JWT/Token 使用短期過期時間
□ 刷新 Token 安全存儲

輸入驗證：
□ 所有用戶輸入都經過 Serializer 驗證
□ 文件上傳有類型和大小限制
□ URL 參數已驗證（不依賴 URL 作為安全邊界）

資料保護：
□ 敏感欄位已加密
□ 日誌中不包含密碼、token 或個人資料
□ API 回應不暴露不必要的敏感欄位

基礎設施：
□ DEBUG=False 在生產環境
□ SECRET_KEY 使用強隨機值且不在版本控制中
□ 資料庫憑證使用環境變數
□ 所有依賴項已更新（無已知 CVE）
```

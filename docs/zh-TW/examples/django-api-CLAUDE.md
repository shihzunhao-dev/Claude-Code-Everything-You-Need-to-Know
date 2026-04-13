# Django REST API — 專案 CLAUDE.md

> Django REST Framework API 搭配 PostgreSQL 和 Celery 的實際範例。
> 複製此檔案到你的專案根目錄並依服務自訂。

## 專案概覽

**技術棧：** Python 3.12+、Django 5.x、Django REST Framework、PostgreSQL、Celery + Redis、pytest、Docker Compose

**架構：** 依業務領域以 app 分割的領域驅動設計。API 層使用 DRF，非同步任務使用 Celery，測試使用 pytest。所有 endpoint 回傳 JSON——不渲染 template。

## 重要規則

### Python 慣例

- 所有函式簽名加上型別提示——使用 `from __future__ import annotations`
- 不使用 `print()` 陳述式——使用 `logging.getLogger(__name__)`
- 字串格式化使用 f-string，不使用 `%` 或 `.format()`
- 檔案操作使用 `pathlib.Path`，不使用 `os.path`
- import 以 isort 排序：stdlib、第三方、本地（由 ruff 強制執行）

### 資料庫

- 所有查詢使用 Django ORM——只在 `.raw()` 搭配參數化查詢時才使用原始 SQL
- Migration 要 commit 到 git——正式環境絕不使用 `--fake`
- 使用 `select_related()` 和 `prefetch_related()` 防止 N+1 查詢
- 所有 model 必須有 `created_at` 和 `updated_at` 自動欄位
- 在 `filter()`、`order_by()` 或 `WHERE` 子句中使用的任何欄位都要建立索引

```python
# 錯誤：N+1 查詢
orders = Order.objects.all()
for order in orders:
    print(order.customer.name)  # 每筆訂單都會打一次 DB

# 正確：單一查詢搭配 join
orders = Order.objects.select_related("customer").all()
```

### 認證

- JWT 透過 `djangorestframework-simplejwt`——access token（15 分鐘）+ refresh token（7 天）
- 每個 view 都要設定 permission class——不依賴預設值
- 以 `IsAuthenticated` 為基礎，為物件層級存取新增自訂 permission
- 啟用 token blacklist 以支援登出

### Serializer

- 簡單 CRUD 使用 `ModelSerializer`，複雜驗證使用 `Serializer`
- 當輸入/輸出形狀不同時，分開使用讀取和寫入 serializer
- 在 serializer 層驗證，不在 view 中——view 應保持精簡

```python
class CreateOrderSerializer(serializers.Serializer):
    product_id = serializers.UUIDField()
    quantity = serializers.IntegerField(min_value=1, max_value=100)

    def validate_product_id(self, value):
        if not Product.objects.filter(id=value, active=True).exists():
            raise serializers.ValidationError("Product not found or inactive")
        return value

class OrderDetailSerializer(serializers.ModelSerializer):
    customer = CustomerSerializer(read_only=True)
    product = ProductSerializer(read_only=True)

    class Meta:
        model = Order
        fields = ["id", "customer", "product", "quantity", "total", "status", "created_at"]
```

### 錯誤處理

- 使用 DRF exception handler 以獲得一致的錯誤回應
- 在 `core/exceptions.py` 中為業務邏輯定義自訂例外
- 絕不將內部錯誤細節暴露給客戶端

```python
# core/exceptions.py
from rest_framework.exceptions import APIException

class InsufficientStockError(APIException):
    status_code = 409
    default_detail = "Insufficient stock for this order"
    default_code = "insufficient_stock"
```

### 程式碼風格

- 程式碼或註解中不使用 emoji
- 最大行長：120 字元（由 ruff 強制執行）
- 類別：PascalCase，函式/變數：snake_case，常數：UPPER_SNAKE_CASE
- View 保持精簡——業務邏輯放在 service 函式或 model method 中

## 檔案結構

```
config/
  settings/
    base.py              # 共用設定
    local.py             # 開發覆寫（DEBUG=True）
    production.py        # 正式環境設定
  urls.py                # 根 URL 設定
  celery.py              # Celery app 設定
apps/
  accounts/              # 使用者認證、註冊、個人檔案
    models.py
    serializers.py
    views.py
    services.py          # 業務邏輯
    tests/
      test_views.py
      test_services.py
      factories.py       # Factory Boy factories
  orders/                # 訂單管理
    models.py
    serializers.py
    views.py
    services.py
    tasks.py             # Celery tasks
    tests/
  products/              # 商品目錄
    models.py
    serializers.py
    views.py
    tests/
core/
  exceptions.py          # 自訂 API 例外
  permissions.py         # 共用 permission class
  pagination.py          # 自訂分頁
  middleware.py          # 請求記錄、計時
  tests/
```

## 主要模式

### Service 層

```python
# apps/orders/services.py
from django.db import transaction

def create_order(*, customer, product_id: uuid.UUID, quantity: int) -> Order:
    """建立帶有庫存驗證和付款保留的訂單。"""
    product = Product.objects.select_for_update().get(id=product_id)

    if product.stock < quantity:
        raise InsufficientStockError()

    with transaction.atomic():
        order = Order.objects.create(
            customer=customer,
            product=product,
            quantity=quantity,
            total=product.price * quantity,
        )
        product.stock -= quantity
        product.save(update_fields=["stock", "updated_at"])

    # 非同步：發送確認信
    send_order_confirmation.delay(order.id)
    return order
```

### View 模式

```python
# apps/orders/views.py
class OrderViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated]
    pagination_class = StandardPagination

    def get_serializer_class(self):
        if self.action == "create":
            return CreateOrderSerializer
        return OrderDetailSerializer

    def get_queryset(self):
        return (
            Order.objects
            .filter(customer=self.request.user)
            .select_related("product", "customer")
            .order_by("-created_at")
        )

    def perform_create(self, serializer):
        order = create_order(
            customer=self.request.user,
            product_id=serializer.validated_data["product_id"],
            quantity=serializer.validated_data["quantity"],
        )
        serializer.instance = order
```

### 測試模式（pytest + Factory Boy）

```python
# apps/orders/tests/factories.py
import factory
from apps.accounts.tests.factories import UserFactory
from apps.products.tests.factories import ProductFactory

class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = "orders.Order"

    customer = factory.SubFactory(UserFactory)
    product = factory.SubFactory(ProductFactory, stock=100)
    quantity = 1
    total = factory.LazyAttribute(lambda o: o.product.price * o.quantity)

# apps/orders/tests/test_views.py
import pytest
from rest_framework.test import APIClient

@pytest.mark.django_db
class TestCreateOrder:
    def setup_method(self):
        self.client = APIClient()
        self.user = UserFactory()
        self.client.force_authenticate(self.user)

    def test_create_order_success(self):
        product = ProductFactory(price=29_99, stock=10)
        response = self.client.post("/api/orders/", {
            "product_id": str(product.id),
            "quantity": 2,
        })
        assert response.status_code == 201
        assert response.data["total"] == 59_98

    def test_create_order_insufficient_stock(self):
        product = ProductFactory(stock=0)
        response = self.client.post("/api/orders/", {
            "product_id": str(product.id),
            "quantity": 1,
        })
        assert response.status_code == 409

    def test_create_order_unauthenticated(self):
        self.client.force_authenticate(None)
        response = self.client.post("/api/orders/", {})
        assert response.status_code == 401
```

## 環境變數

```bash
# Django
SECRET_KEY=
DEBUG=False
ALLOWED_HOSTS=api.example.com

# 資料庫
DATABASE_URL=postgres://user:pass@localhost:5432/myapp

# Redis（Celery broker + cache）
REDIS_URL=redis://localhost:6379/0

# JWT
JWT_ACCESS_TOKEN_LIFETIME=15       # 分鐘
JWT_REFRESH_TOKEN_LIFETIME=10080   # 分鐘（7 天）

# Email
EMAIL_BACKEND=django.core.mail.backends.smtp.EmailBackend
EMAIL_HOST=smtp.example.com
```

## 測試策略

```bash
# 執行所有測試
pytest --cov=apps --cov-report=term-missing

# 執行特定 app 測試
pytest apps/orders/tests/ -v

# 平行執行
pytest -n auto

# 只執行上次失敗的測試
pytest --lf
```

## ECC 工作流程

```bash
# 規劃
/plan "Add order refund system with Stripe integration"

# 以 TDD 開發
/tdd                    # pytest-based TDD 工作流程

# 審查
/python-review          # Python 專屬程式碼審查
/security-scan          # Django 安全性稽核
/code-review            # 一般品質檢查

# 驗證
/verify                 # Build、lint、測試、安全性掃描
```

## Git 工作流程

- `feat:` 新功能，`fix:` 錯誤修復，`refactor:` 程式碼變更
- 從 `main` 建立功能分支，需要 PR
- CI：ruff（lint + format）、mypy（型別）、pytest（測試）、safety（依賴檢查）
- 部署：Docker image，以 Kubernetes 或 Railway 管理

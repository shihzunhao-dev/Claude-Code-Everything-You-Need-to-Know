---
name: django-tdd
description: 使用 pytest-django、factory_boy、DRF 測試進行 TDD。當用戶需要為 Django 應用程式撰寫測試、設定測試環境，或實踐測試驅動開發時使用。
origin: ECC
---

# Django TDD

## 何時使用

- 為 Django 模型、視圖或 API 端點撰寫測試
- 設定 pytest-django 測試環境
- 使用 factory_boy 建立測試固件
- 實踐 TDD（先寫測試，再實作）
- 設定測試覆蓋率報告

## 環境設定

```bash
# 安裝依賴
pip install pytest pytest-django factory-boy faker pytest-cov pytest-mock

# pytest.ini 或 pyproject.toml
[pytest]
DJANGO_SETTINGS_MODULE = config.settings.test
python_files = test_*.py *_test.py
python_classes = Test*
python_functions = test_*
addopts = --cov=apps --cov-report=html --cov-fail-under=80
```

```python
# config/settings/test.py
from .base import *

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': ':memory:',  # 使用記憶體資料庫加速測試
    }
}

# 停用不需要的中介軟體
PASSWORD_HASHERS = ['django.contrib.auth.hashers.MD5PasswordHasher']

# 使用快速 email backend
EMAIL_BACKEND = 'django.core.mail.backends.locmem.EmailBackend'

# 停用 Celery 任務（同步執行）
CELERY_TASK_ALWAYS_EAGER = True
```

## Factory Boy

```python
# factories.py
import factory
from factory.django import DjangoModelFactory
from factory import Faker, SubFactory, LazyAttribute
from django.contrib.auth import get_user_model
from .models import Product, Category, Order, OrderItem

User = get_user_model()

class UserFactory(DjangoModelFactory):
    class Meta:
        model = User
    
    username = Faker('user_name')
    email = Faker('email')
    first_name = Faker('first_name')
    last_name = Faker('last_name')
    password = factory.PostGenerationMethodCall('set_password', 'testpass123')
    
    class Params:
        is_admin = factory.Trait(is_staff=True, is_superuser=True)

class CategoryFactory(DjangoModelFactory):
    class Meta:
        model = Category
    
    name = Faker('word')
    slug = factory.LazyAttribute(lambda o: o.name.lower().replace(' ', '-'))

class ProductFactory(DjangoModelFactory):
    class Meta:
        model = Product
    
    name = Faker('product_name', locale='en_US')
    description = Faker('paragraph')
    price = factory.Faker('pydecimal', left_digits=3, right_digits=2, positive=True)
    category = SubFactory(CategoryFactory)
    created_by = SubFactory(UserFactory)
    is_active = True

class OrderFactory(DjangoModelFactory):
    class Meta:
        model = Order
    
    user = SubFactory(UserFactory)
    status = 'pending'
    
    @factory.post_generation
    def items(self, create, extracted, **kwargs):
        if not create:
            return
        if extracted:
            for item in extracted:
                self.items.add(item)
```

## 模型測試

```python
# tests/test_models.py
import pytest
from decimal import Decimal
from .factories import ProductFactory, OrderFactory, UserFactory

@pytest.mark.django_db
class TestProductModel:
    def test_product_creation(self):
        product = ProductFactory()
        assert product.id is not None
        assert product.is_active is True
    
    def test_product_str(self):
        product = ProductFactory(name='Test Product')
        assert str(product) == 'Test Product'
    
    def test_product_price_validation(self):
        with pytest.raises(Exception):
            ProductFactory(price=Decimal('-10.00'))
    
    def test_product_category_relationship(self):
        product = ProductFactory()
        assert product.category is not None
        assert product in product.category.products.all()

@pytest.mark.django_db
class TestOrderModel:
    def test_order_total_calculation(self):
        order = OrderFactory()
        # 添加商品
        product = ProductFactory(price=Decimal('25.00'))
        order.items.create(product=product, quantity=3, unit_price=product.price)
        
        assert order.total == Decimal('75.00')
```

## API 測試

```python
# tests/test_views.py
import pytest
from rest_framework.test import APIClient
from rest_framework import status
from .factories import ProductFactory, UserFactory

@pytest.fixture
def api_client():
    return APIClient()

@pytest.fixture
def authenticated_client(api_client):
    user = UserFactory()
    api_client.force_authenticate(user=user)
    return api_client, user

@pytest.mark.django_db
class TestProductAPI:
    def test_list_products_unauthenticated(self, api_client):
        ProductFactory.create_batch(3)
        response = api_client.get('/api/products/')
        assert response.status_code == status.HTTP_200_OK
        assert len(response.data['results']) == 3
    
    def test_create_product_requires_auth(self, api_client):
        data = {'name': 'New Product', 'price': '29.99', 'category_id': 1}
        response = api_client.post('/api/products/', data)
        assert response.status_code == status.HTTP_401_UNAUTHORIZED
    
    def test_create_product_authenticated(self, authenticated_client):
        client, user = authenticated_client
        category = CategoryFactory()
        data = {
            'name': 'New Product',
            'price': '29.99',
            'description': 'A great product',
            'category_id': category.id
        }
        response = client.post('/api/products/', data)
        assert response.status_code == status.HTTP_201_CREATED
        assert response.data['name'] == 'New Product'
        assert response.data['created_by'] == user.id
    
    def test_update_product_own_only(self, authenticated_client):
        client, user = authenticated_client
        own_product = ProductFactory(created_by=user)
        other_product = ProductFactory()
        
        # 可以更新自己的產品
        response = client.patch(f'/api/products/{own_product.id}/', {'price': '39.99'})
        assert response.status_code == status.HTTP_200_OK
        
        # 不能更新他人的產品
        response = client.patch(f'/api/products/{other_product.id}/', {'price': '39.99'})
        assert response.status_code == status.HTTP_403_FORBIDDEN
    
    def test_product_search(self, api_client):
        ProductFactory(name='Blue Widget')
        ProductFactory(name='Red Gadget')
        ProductFactory(name='Blue Gadget')
        
        response = api_client.get('/api/products/?search=Blue')
        assert response.status_code == status.HTTP_200_OK
        assert len(response.data['results']) == 2
```

## Service 層測試

```python
# tests/test_services.py
import pytest
from unittest.mock import patch, MagicMock
from .services import OrderService
from .factories import ProductFactory, UserFactory
from .exceptions import InsufficientStockError

@pytest.mark.django_db
class TestOrderService:
    def test_create_order_success(self):
        user = UserFactory()
        product = ProductFactory(price=Decimal('25.00'), stock=10)
        
        order = OrderService.create_order(
            user=user,
            items=[{'product_id': product.id, 'quantity': 2}]
        )
        
        assert order.user == user
        assert order.total == Decimal('50.00')
        product.refresh_from_db()
        assert product.stock == 8
    
    def test_create_order_insufficient_stock(self):
        user = UserFactory()
        product = ProductFactory(stock=1)
        
        with pytest.raises(InsufficientStockError):
            OrderService.create_order(
                user=user,
                items=[{'product_id': product.id, 'quantity': 5}]
            )
    
    def test_create_order_atomic_transaction(self):
        """確認失敗時不會部分更新庫存"""
        user = UserFactory()
        product1 = ProductFactory(stock=10)
        product2 = ProductFactory(stock=0)  # 會導致失敗
        
        with pytest.raises(InsufficientStockError):
            OrderService.create_order(
                user=user,
                items=[
                    {'product_id': product1.id, 'quantity': 1},
                    {'product_id': product2.id, 'quantity': 1},
                ]
            )
        
        # 確認第一個產品的庫存未被扣減
        product1.refresh_from_db()
        assert product1.stock == 10
    
    @patch('apps.orders.services.send_order_confirmation')
    def test_send_confirmation_email(self, mock_send):
        user = UserFactory()
        product = ProductFactory(stock=5)
        
        OrderService.create_order(
            user=user,
            items=[{'product_id': product.id, 'quantity': 1}]
        )
        
        mock_send.delay.assert_called_once()
```

## TDD 工作流程

```
1. RED：撰寫失敗的測試
   pytest tests/test_services.py::TestOrderService::test_create_order -v
   → 預期輸出：FAILED（功能未實作）

2. GREEN：實作最小程式碼讓測試通過
   → 在 services.py 中實作 OrderService.create_order
   pytest tests/test_services.py::TestOrderService::test_create_order -v
   → 預期輸出：PASSED

3. REFACTOR：改善程式碼品質
   → 重構實作，確保測試仍然通過
   pytest tests/ -v
   → 所有測試通過

4. 重複：進行下一個功能
```

## 覆蓋率報告

```bash
# 執行測試並產生覆蓋率報告
pytest --cov=apps --cov-report=html --cov-report=term-missing

# 開啟 HTML 報告
open htmlcov/index.html

# 設定最低覆蓋率閾值
# 在 pytest.ini 中：--cov-fail-under=80
```

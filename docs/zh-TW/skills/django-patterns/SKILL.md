---
name: django-patterns
description: Django REST Framework、ORM、快取、signals、middleware 模式。當用戶需要在 Django 應用程式中實作後端功能、API 端點，或最佳化資料庫查詢時使用。
origin: ECC
---

# Django Patterns

## 何時使用

- 設計 Django REST Framework API 端點
- 最佳化 Django ORM 查詢（避免 N+1 問題）
- 實作快取策略（Redis、memcached）
- 使用 signals 實作解耦的事件驅動邏輯
- 撰寫自訂 middleware
- 設計 Django 應用程式架構

## 專案結構

```
myproject/
├── manage.py
├── config/
│   ├── settings/
│   │   ├── base.py
│   │   ├── development.py
│   │   └── production.py
│   ├── urls.py
│   └── wsgi.py
├── apps/
│   ├── users/
│   │   ├── models.py
│   │   ├── views.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   ├── services.py      # 業務邏輯
│   │   └── tests/
│   └── products/
└── requirements/
    ├── base.txt
    ├── development.txt
    └── production.txt
```

## Django REST Framework

### Serializer

```python
from rest_framework import serializers
from .models import Product, Category

class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ['id', 'name', 'slug']

class ProductSerializer(serializers.ModelSerializer):
    category = CategorySerializer(read_only=True)
    category_id = serializers.PrimaryKeyRelatedField(
        queryset=Category.objects.all(),
        source='category',
        write_only=True
    )
    price_display = serializers.SerializerMethodField()
    
    class Meta:
        model = Product
        fields = [
            'id', 'name', 'description', 'price',
            'price_display', 'category', 'category_id',
            'created_at'
        ]
        read_only_fields = ['id', 'created_at']
    
    def get_price_display(self, obj):
        return f"${obj.price:.2f}"
    
    def validate_price(self, value):
        if value < 0:
            raise serializers.ValidationError("Price cannot be negative")
        return value
```

### ViewSet

```python
from rest_framework import viewsets, permissions, filters
from rest_framework.decorators import action
from rest_framework.response import Response
from django_filters.rest_framework import DjangoFilterBackend

class ProductViewSet(viewsets.ModelViewSet):
    serializer_class = ProductSerializer
    permission_classes = [permissions.IsAuthenticatedOrReadOnly]
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    filterset_fields = ['category', 'is_active']
    search_fields = ['name', 'description']
    ordering_fields = ['price', 'created_at']
    ordering = ['-created_at']
    
    def get_queryset(self):
        return Product.objects.select_related('category').filter(is_active=True)
    
    def perform_create(self, serializer):
        serializer.save(created_by=self.request.user)
    
    @action(detail=True, methods=['post'])
    def publish(self, request, pk=None):
        product = self.get_object()
        product.is_published = True
        product.save(update_fields=['is_published'])
        return Response({'status': 'published'})
    
    @action(detail=False, methods=['get'])
    def featured(self, request):
        featured = self.get_queryset().filter(is_featured=True)[:10]
        serializer = self.get_serializer(featured, many=True)
        return Response(serializer.data)
```

## ORM 最佳實踐

### 避免 N+1 查詢

```python
# 差：N+1 問題
orders = Order.objects.all()
for order in orders:
    print(order.user.name)       # 每個 order 一次查詢
    print(order.product.name)    # 每個 order 又一次查詢

# 好：使用 select_related（ForeignKey/OneToOne）
orders = Order.objects.select_related('user', 'product').all()

# 好：使用 prefetch_related（ManyToMany/反向 FK）
orders = Order.objects.prefetch_related('items', 'items__product').all()
```

### 高效批次操作

```python
# 批次建立（一次 SQL INSERT）
Product.objects.bulk_create([
    Product(name='A', price=10),
    Product(name='B', price=20),
    Product(name='C', price=30),
], batch_size=500)

# 批次更新（一次 SQL UPDATE）
Product.objects.filter(category__name='Old').update(category=new_category)

# 批次更新不同值（多次 SQL，但避免 Python 迴圈）
from django.db.models import Case, When, Value

Product.objects.bulk_update(products_list, ['price', 'stock'], batch_size=500)
```

### 只取需要的欄位

```python
# 只取需要的欄位
names = Product.objects.values_list('name', flat=True)

# values() 返回字典（比完整物件更快）
product_data = Product.objects.values('id', 'name', 'price')

# defer() 延遲載入大型欄位
products = Product.objects.defer('description', 'full_content')

# only() 只取指定欄位
products = Product.objects.only('id', 'name', 'price')
```

## 快取

```python
from django.core.cache import cache
from django.views.decorators.cache import cache_page
from django.utils.decorators import method_decorator

# 函數層級快取
def get_featured_products():
    cache_key = 'featured_products'
    products = cache.get(cache_key)
    
    if products is None:
        products = list(Product.objects.filter(is_featured=True).values())
        cache.set(cache_key, products, timeout=60 * 15)  # 15 分鐘
    
    return products

# 視圖層級快取
@method_decorator(cache_page(60 * 5), name='dispatch')  # 5 分鐘
class ProductListView(ListAPIView):
    pass

# 低層次快取
from django.core.cache import caches

redis_cache = caches['redis']
redis_cache.set_many({'key1': 'val1', 'key2': 'val2'}, timeout=300)
results = redis_cache.get_many(['key1', 'key2'])
```

## Signals

```python
from django.db.models.signals import post_save, pre_delete
from django.dispatch import receiver

@receiver(post_save, sender=Order)
def order_created(sender, instance, created, **kwargs):
    if created:
        # 傳送確認郵件
        send_order_confirmation.delay(instance.id)
        # 更新庫存
        instance.product.stock -= instance.quantity
        instance.product.save(update_fields=['stock'])

@receiver(pre_delete, sender=User)
def cleanup_user_data(sender, instance, **kwargs):
    # 在刪除用戶前清理相關資料
    instance.profile.delete()
    cache.delete(f'user_data_{instance.id}')

# 在 apps.py 中確保 signals 被載入
class UsersConfig(AppConfig):
    name = 'apps.users'
    
    def ready(self):
        import apps.users.signals  # noqa
```

## 自訂 Middleware

```python
import time
import logging

logger = logging.getLogger(__name__)

class RequestLoggingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response
    
    def __call__(self, request):
        start_time = time.time()
        
        response = self.get_response(request)
        
        duration = time.time() - start_time
        logger.info(
            "Request processed",
            extra={
                'method': request.method,
                'path': request.path,
                'status_code': response.status_code,
                'duration_ms': round(duration * 1000, 2),
                'user_id': request.user.id if request.user.is_authenticated else None,
            }
        )
        
        return response

# settings.py 中啟用
MIDDLEWARE = [
    'apps.core.middleware.RequestLoggingMiddleware',
    # ... 其他 middleware
]
```

## 服務層模式

將業務邏輯從 views 分離到 services：

```python
# services.py
from decimal import Decimal
from django.db import transaction

class OrderService:
    @staticmethod
    @transaction.atomic
    def create_order(user, items: list[dict]) -> Order:
        """
        建立訂單並更新庫存
        items: [{'product_id': 1, 'quantity': 2}, ...]
        """
        # 驗證庫存
        for item in items:
            product = Product.objects.select_for_update().get(id=item['product_id'])
            if product.stock < item['quantity']:
                raise InsufficientStockError(f"Insufficient stock for {product.name}")
        
        # 建立訂單
        total = Decimal('0')
        order = Order.objects.create(user=user, status='pending')
        
        for item in items:
            product = Product.objects.get(id=item['product_id'])
            subtotal = product.price * item['quantity']
            OrderItem.objects.create(
                order=order,
                product=product,
                quantity=item['quantity'],
                unit_price=product.price
            )
            product.stock -= item['quantity']
            product.save(update_fields=['stock'])
            total += subtotal
        
        order.total = total
        order.save(update_fields=['total'])
        
        return order

# views.py 使用服務
class CreateOrderView(CreateAPIView):
    def create(self, request, *args, **kwargs):
        try:
            order = OrderService.create_order(
                user=request.user,
                items=request.data['items']
            )
            return Response(OrderSerializer(order).data, status=201)
        except InsufficientStockError as e:
            return Response({'error': str(e)}, status=400)
```

# Laravel API — 專案 CLAUDE.md

> Laravel API 搭配 PostgreSQL、Redis 和 queue 的實際範例。
> 複製此檔案到你的專案根目錄並依服務自訂。

## 專案概覽

**技術棧：** PHP 8.2+、Laravel 11.x、PostgreSQL、Redis、Horizon、PHPUnit/Pest、Docker Compose

**架構：** 模組化 Laravel app，採用 controllers -> services -> actions 架構，Eloquent ORM，queue 用於非同步工作，Form Request 用於驗證，API Resource 用於一致的 JSON 回應。

## 重要規則

### PHP 慣例

- 所有 PHP 檔案加上 `declare(strict_types=1)`
- 所有地方使用型別化屬性和回傳型別
- service 和 action 優先使用 `final` class
- 已 commit 的程式碼中不使用 `dd()` 或 `dump()`
- 以 Laravel Pint 格式化（PSR-12）

### API 回應信封

所有 API 回應使用一致的信封格式：

```json
{
  "success": true,
  "data": {"...": "..."},
  "error": null,
  "meta": {"page": 1, "per_page": 25, "total": 120}
}
```

### 資料庫

- Migration 要 commit 到 git
- 使用 Eloquent 或 query builder（除非參數化，否則不用原始 SQL）
- 在 `where` 或 `orderBy` 中使用的欄位要建立索引
- 避免在 service 中修改 model 實例；優先透過 repository 或 query builder 建立/更新

### 認證

- API 認證透過 Sanctum
- 使用 policy 進行 model 層級授權
- 在 controller 和 service 中強制執行認證

### 驗證

- 使用 Form Request 進行驗證
- 將輸入轉換為 DTO 供業務邏輯使用
- 絕不信任請求 payload 中的衍生欄位

### 錯誤處理

- 在 service 中拋出 domain exception
- 在 `bootstrap/app.php` 透過 `withExceptions` 將 exception 對應到 HTTP 回應
- 絕不將內部錯誤暴露給客戶端

### 程式碼風格

- 程式碼或註解中不使用 emoji
- 最大行長：120 字元
- Controller 保持精簡；service 和 action 持有業務邏輯

## 檔案結構

```
app/
  Actions/
  Console/
  Events/
  Exceptions/
  Http/
    Controllers/
    Middleware/
    Requests/
    Resources/
  Jobs/
  Models/
  Policies/
  Providers/
  Services/
  Support/
config/
database/
  factories/
  migrations/
  seeders/
routes/
  api.php
  web.php
```

## 主要模式

### Service 層

```php
<?php

declare(strict_types=1);

final class CreateOrderAction
{
    public function __construct(private OrderRepository $orders) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->orders->create($data);
    }
}

final class OrderService
{
    public function __construct(private CreateOrderAction $createOrder) {}

    public function placeOrder(CreateOrderData $data): Order
    {
        return $this->createOrder->handle($data);
    }
}
```

### Controller 模式

```php
<?php

declare(strict_types=1);

final class OrdersController extends Controller
{
    public function __construct(private OrderService $service) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->service->placeOrder($request->toDto());

        return response()->json([
            'success' => true,
            'data' => OrderResource::make($order),
            'error' => null,
            'meta' => null,
        ], 201);
    }
}
```

### Policy 模式

```php
<?php

declare(strict_types=1);

use App\Models\Order;
use App\Models\User;

final class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $order->user_id === $user->id;
    }
}
```

### Form Request + DTO

```php
<?php

declare(strict_types=1);

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return (bool) $this->user();
    }

    public function rules(): array
    {
        return [
            'items' => ['required', 'array', 'min:1'],
            'items.*.sku' => ['required', 'string'],
            'items.*.quantity' => ['required', 'integer', 'min:1'],
        ];
    }

    public function toDto(): CreateOrderData
    {
        return new CreateOrderData(
            userId: (int) $this->user()->id,
            items: $this->validated('items'),
        );
    }
}
```

### API Resource

```php
<?php

declare(strict_types=1);

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

final class OrderResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'status' => $this->status,
            'total' => $this->total,
            'created_at' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

### Queue Job

```php
<?php

declare(strict_types=1);

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use App\Repositories\OrderRepository;
use App\Services\OrderMailer;

final class SendOrderConfirmation implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(private int $orderId) {}

    public function handle(OrderRepository $orders, OrderMailer $mailer): void
    {
        $order = $orders->findOrFail($this->orderId);
        $mailer->sendOrderConfirmation($order);
    }
}
```

### 測試模式（Pest）

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use function Pest\Laravel\actingAs;
use function Pest\Laravel\assertDatabaseHas;
use function Pest\Laravel\postJson;

uses(RefreshDatabase::class);

test('user can place order', function () {
    $user = User::factory()->create();

    actingAs($user);

    $response = postJson('/api/orders', [
        'items' => [['sku' => 'sku-1', 'quantity' => 2]],
    ]);

    $response->assertCreated();
    assertDatabaseHas('orders', ['user_id' => $user->id]);
});
```

### 測試模式（PHPUnit）

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class OrdersControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_user_can_place_order(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->postJson('/api/orders', [
            'items' => [['sku' => 'sku-1', 'quantity' => 2]],
        ]);

        $response->assertCreated();
        $this->assertDatabaseHas('orders', ['user_id' => $user->id]);
    }
}
```

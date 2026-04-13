---
name: laravel-patterns
description: Laravel 架構模式、路由/控制器、Eloquent ORM、服務層、隊列、事件、快取和 API 資源，適用於生產環境應用。
origin: ECC
---

# Laravel 開發模式

適用於可擴展、可維護應用的生產級 Laravel 架構模式。

## 使用時機

- 建立 Laravel 網頁應用或 API
- 組織控制器、服務和領域邏輯
- 使用 Eloquent 模型和關聯關係
- 設計帶有資源和分頁的 API
- 新增隊列、事件、快取和背景工作

## 如何運作

- 圍繞清晰邊界組織應用（控制器 -> 服務/操作 -> 模型）。
- 使用明確綁定和範圍綁定讓路由可預測；仍強制授權進行存取控制。
- 偏好型別化模型、cast 和 scope 以保持領域邏輯一致。
- 將 IO 密集的工作放在隊列中，快取昂貴的讀取。
- 在 `config/*` 中集中管理設定，並讓環境明確。

## 範例

### 專案結構

使用帶有清晰層次邊界的傳統 Laravel 佈局（HTTP、服務/操作、模型）。

### 建議佈局

```
app/
├── Actions/            # 單一用途的使用案例
├── Console/
├── Events/
├── Exceptions/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   ├── Requests/       # 表單請求驗證
│   └── Resources/      # API 資源
├── Jobs/
├── Models/
├── Policies/
├── Providers/
├── Services/           # 協調領域服務
└── Support/
config/
database/
├── factories/
├── migrations/
└── seeders/
resources/
├── views/
└── lang/
routes/
├── api.php
├── web.php
└── console.php
```

### 控制器 -> 服務 -> 操作

保持控制器精簡。在服務中放置協調邏輯，在操作中放置單一用途邏輯。

```php
final class CreateOrderAction
{
    public function __construct(private OrderRepository $orders) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->orders->create($data);
    }
}

final class OrdersController extends Controller
{
    public function __construct(private CreateOrderAction $createOrder) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->createOrder->handle($request->toDto());

        return response()->json([
            'success' => true,
            'data' => OrderResource::make($order),
            'error' => null,
            'meta' => null,
        ], 201);
    }
}
```

### 路由和控制器

偏好 route-model binding 和資源控制器以保持清晰。

```php
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->group(function () {
    Route::apiResource('projects', ProjectController::class);
});
```

### Route Model Binding（範圍）

使用範圍綁定防止跨租戶存取。

```php
Route::scopeBindings()->group(function () {
    Route::get('/accounts/{account}/projects/{project}', [ProjectController::class, 'show']);
});
```

### 巢狀路由和綁定名稱

- 保持前綴和路徑一致以避免雙重巢狀（例如 `conversation` vs `conversations`）。
- 使用與綁定模型匹配的單一參數名稱（例如 `{conversation}` 對應 `Conversation`）。
- 巢狀時偏好範圍綁定以強制父子關係。

```php
use App\Http\Controllers\Api\ConversationController;
use App\Http\Controllers\Api\MessageController;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->prefix('conversations')->group(function () {
    Route::post('/', [ConversationController::class, 'store'])->name('conversations.store');

    Route::scopeBindings()->group(function () {
        Route::get('/{conversation}', [ConversationController::class, 'show'])
            ->name('conversations.show');

        Route::post('/{conversation}/messages', [MessageController::class, 'store'])
            ->name('conversation-messages.store');

        Route::get('/{conversation}/messages/{message}', [MessageController::class, 'show'])
            ->name('conversation-messages.show');
    });
});
```

若要讓參數解析為不同的模型類別，定義明確綁定。對於自訂綁定邏輯，使用 `Route::bind()` 或在模型上實作 `resolveRouteBinding()`。

```php
use App\Models\AiConversation;
use Illuminate\Support\Facades\Route;

Route::model('conversation', AiConversation::class);
```

### 服務容器綁定

在服務提供者中將介面綁定到實作以清晰地連接依賴。

```php
use App\Repositories\EloquentOrderRepository;
use App\Repositories\OrderRepository;
use Illuminate\Support\ServiceProvider;

final class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(OrderRepository::class, EloquentOrderRepository::class);
    }
}
```

### Eloquent 模型模式

#### 模型設定

```php
final class Project extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'owner_id', 'status'];

    protected $casts = [
        'status' => ProjectStatus::class,
        'archived_at' => 'datetime',
    ];

    public function owner(): BelongsTo
    {
        return $this->belongsTo(User::class, 'owner_id');
    }

    public function scopeActive(Builder $query): Builder
    {
        return $query->whereNull('archived_at');
    }
}
```

#### 自訂 Cast 和值物件

使用 enum 或值物件進行嚴格型別化。

```php
use Illuminate\Database\Eloquent\Casts\Attribute;

protected $casts = [
    'status' => ProjectStatus::class,
];
```

```php
protected function budgetCents(): Attribute
{
    return Attribute::make(
        get: fn (int $value) => Money::fromCents($value),
        set: fn (Money $money) => $money->toCents(),
    );
}
```

#### 積極載入以避免 N+1

```php
$orders = Order::query()
    ->with(['customer', 'items.product'])
    ->latest()
    ->paginate(25);
```

#### 複雜過濾器的查詢物件

```php
final class ProjectQuery
{
    public function __construct(private Builder $query) {}

    public function ownedBy(int $userId): self
    {
        $query = clone $this->query;

        return new self($query->where('owner_id', $userId));
    }

    public function active(): self
    {
        $query = clone $this->query;

        return new self($query->whereNull('archived_at'));
    }

    public function builder(): Builder
    {
        return $this->query;
    }
}
```

#### 全域 Scope 和軟刪除

使用全域 scope 進行預設過濾，使用 `SoftDeletes` 進行可恢復的記錄。
對同一過濾器使用全域 scope 或命名 scope，而非兩者，除非你打算有分層行為。

```php
use Illuminate\Database\Eloquent\SoftDeletes;
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    use SoftDeletes;

    protected static function booted(): void
    {
        static::addGlobalScope('active', function (Builder $builder): void {
            $builder->whereNull('archived_at');
        });
    }
}
```

#### 可重用過濾器的查詢 Scope

```php
use Illuminate\Database\Eloquent\Builder;

final class Project extends Model
{
    public function scopeOwnedBy(Builder $query, int $userId): Builder
    {
        return $query->where('owner_id', $userId);
    }
}

// 在服務、repository 等中
$projects = Project::ownedBy($user->id)->get();
```

#### 多步驟更新的交易

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function (): void {
    $order->update(['status' => 'paid']);
    $order->items()->update(['paid_at' => now()]);
});
```

### 資料庫遷移

#### 命名慣例

- 檔案名稱使用時間戳：`YYYY_MM_DD_HHMMSS_create_users_table.php`
- 遷移使用匿名類別（沒有命名類別）；檔案名稱傳達意圖
- 資料表名稱預設為 `snake_case` 且複數

#### 範例遷移

```php
use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('orders', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('customer_id')->constrained()->cascadeOnDelete();
            $table->string('status', 32)->index();
            $table->unsignedInteger('total_cents');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('orders');
    }
};
```

### 表單請求和驗證

在表單請求中保持驗證，並將輸入轉換為 DTO。

```php
use App\Models\Order;

final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('create', Order::class) ?? false;
    }

    public function rules(): array
    {
        return [
            'customer_id' => ['required', 'integer', 'exists:customers,id'],
            'items' => ['required', 'array', 'min:1'],
            'items.*.sku' => ['required', 'string'],
            'items.*.quantity' => ['required', 'integer', 'min:1'],
        ];
    }

    public function toDto(): CreateOrderData
    {
        return new CreateOrderData(
            customerId: (int) $this->validated('customer_id'),
            items: $this->validated('items'),
        );
    }
}
```

### API 資源

使用資源和分頁保持 API 回應一致。

```php
$projects = Project::query()->active()->paginate(25);

return response()->json([
    'success' => true,
    'data' => ProjectResource::collection($projects->items()),
    'error' => null,
    'meta' => [
        'page' => $projects->currentPage(),
        'per_page' => $projects->perPage(),
        'total' => $projects->total(),
    ],
]);
```

### 事件、工作和隊列

- 為副作用（電子郵件、分析）發送領域事件
- 對慢速工作（報告、匯出、webhook）使用隊列工作
- 偏好帶有重試和退避的冪等處理器

### 快取

- 快取讀取密集的 endpoint 和昂貴的查詢
- 在模型事件（created/updated/deleted）上使快取失效
- 快取相關資料時使用 tag 以便輕鬆失效

### 設定和環境

- 將密鑰保持在 `.env` 中，設定保持在 `config/*.php`
- 使用每個環境的設定覆蓋，並在生產環境使用 `config:cache`

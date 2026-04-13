---
name: laravel-tdd
description: 使用 PHPUnit 和 Pest 的 Laravel 測試驅動開發，涵蓋 factory、資料庫測試、fake 和覆蓋率目標。
origin: ECC
---

# Laravel TDD 工作流程

使用 PHPUnit 和 Pest 的 Laravel 應用測試驅動開發，目標 80%+ 覆蓋率（單元 + 功能）。

## 使用時機

- Laravel 中的新功能或 endpoint
- Bug 修復或重構
- 測試 Eloquent 模型、policy、工作和通知
- 新測試偏好 Pest，除非專案已標準化使用 PHPUnit

## 如何運作

### 紅-綠-重構循環

1) 撰寫失敗的測試
2) 實作最小的變更以通過
3) 在保持測試綠色的同時重構

### 測試層次

- **Unit**：純 PHP 類別、值物件、服務
- **Feature**：HTTP endpoint、驗證、表單驗證、policy
- **Integration**：資料庫 + 隊列 + 外部邊界

根據範圍選擇層次：

- 對純業務邏輯和服務使用 **Unit** 測試。
- 對 HTTP、驗證、表單驗證和回應形狀使用 **Feature** 測試。
- 當一起驗證 DB/隊列/外部服務時使用 **Integration** 測試。

### 資料庫策略

- 大多數功能/整合測試使用 `RefreshDatabase`（每次測試執行遷移一次，然後在支援時用交易包裝每個測試；記憶體資料庫可能每次測試重新遷移）
- 當 schema 已遷移且只需要每次測試回滾時使用 `DatabaseTransactions`
- 當需要每次測試完整的 migrate/fresh 且能負擔成本時使用 `DatabaseMigrations`

對觸及資料庫的測試使用 `RefreshDatabase` 作為預設值：對於支援交易的資料庫，它每次測試執行遷移一次（透過靜態標誌）並用交易包裝每個測試；對於 `:memory:` SQLite 或沒有交易的連線，它在每次測試前遷移。當 schema 已遷移且只需要每次測試回滾時使用 `DatabaseTransactions`。

### 測試框架選擇

- 當可用時，新測試預設使用 **Pest**。
- 只有當專案已標準化使用 PHPUnit 或需要 PHPUnit 特定工具時才使用 **PHPUnit**。

## 範例

### PHPUnit 範例

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_owner_can_create_project(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->postJson('/api/projects', [
            'name' => 'New Project',
        ]);

        $response->assertCreated();
        $this->assertDatabaseHas('projects', ['name' => 'New Project']);
    }
}
```

### 功能測試範例（HTTP 層）

```php
use App\Models\Project;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectIndexTest extends TestCase
{
    use RefreshDatabase;

    public function test_projects_index_returns_paginated_results(): void
    {
        $user = User::factory()->create();
        Project::factory()->count(3)->for($user)->create();

        $response = $this->actingAs($user)->getJson('/api/projects');

        $response->assertOk();
        $response->assertJsonStructure(['success', 'data', 'error', 'meta']);
    }
}
```

### Pest 範例

```php
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

use function Pest\Laravel\actingAs;
use function Pest\Laravel\assertDatabaseHas;

uses(RefreshDatabase::class);

test('owner can create project', function () {
    $user = User::factory()->create();

    $response = actingAs($user)->postJson('/api/projects', [
        'name' => 'New Project',
    ]);

    $response->assertCreated();
    assertDatabaseHas('projects', ['name' => 'New Project']);
});
```

### 功能測試 Pest 範例（HTTP 層）

```php
use App\Models\Project;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;

use function Pest\Laravel\actingAs;

uses(RefreshDatabase::class);

test('projects index returns paginated results', function () {
    $user = User::factory()->create();
    Project::factory()->count(3)->for($user)->create();

    $response = actingAs($user)->getJson('/api/projects');

    $response->assertOk();
    $response->assertJsonStructure(['success', 'data', 'error', 'meta']);
});
```

### Factory 和狀態

- 使用 factory 處理測試資料
- 為邊緣情況定義狀態（archived、admin、trial）

```php
$user = User::factory()->state(['role' => 'admin'])->create();
```

### 資料庫測試

- 使用 `RefreshDatabase` 保持乾淨狀態
- 保持測試隔離且確定
- 偏好 `assertDatabaseHas` 而非手動查詢

### 持久化測試範例

```php
use App\Models\Project;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class ProjectRepositoryTest extends TestCase
{
    use RefreshDatabase;

    public function test_project_can_be_retrieved_by_slug(): void
    {
        $project = Project::factory()->create(['slug' => 'alpha']);

        $found = Project::query()->where('slug', 'alpha')->firstOrFail();

        $this->assertSame($project->id, $found->id);
    }
}
```

### 副作用的 Fake

- `Bus::fake()` 用於工作
- `Queue::fake()` 用於隊列工作
- `Mail::fake()` 和 `Notification::fake()` 用於通知
- `Event::fake()` 用於領域事件

```php
use Illuminate\Support\Facades\Queue;

Queue::fake();

dispatch(new SendOrderConfirmation($order->id));

Queue::assertPushed(SendOrderConfirmation::class);
```

```php
use Illuminate\Support\Facades\Notification;

Notification::fake();

$user->notify(new InvoiceReady($invoice));

Notification::assertSentTo($user, InvoiceReady::class);
```

### 驗證測試（Sanctum）

```php
use Laravel\Sanctum\Sanctum;

Sanctum::actingAs($user);

$response = $this->getJson('/api/projects');
$response->assertOk();
```

### HTTP 和外部服務

- 使用 `Http::fake()` 隔離外部 API
- 使用 `Http::assertSent()` 斷言外發 payload

### 覆蓋率目標

- 強制執行 80%+ 的單元 + 功能測試覆蓋率
- 在 CI 中使用 `pcov` 或 `XDEBUG_MODE=coverage`

### 測試命令

- `php artisan test`
- `vendor/bin/phpunit`
- `vendor/bin/pest`

### 測試設定

- 使用 `phpunit.xml` 設定 `DB_CONNECTION=sqlite` 和 `DB_DATABASE=:memory:` 進行快速測試
- 為測試保持獨立的環境以避免觸及 dev/prod 資料

### 授權測試

```php
use Illuminate\Support\Facades\Gate;

$this->assertTrue(Gate::forUser($user)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

### Inertia 功能測試

使用 Inertia.js 時，使用 Inertia 測試輔助程式斷言元件名稱和 props。

```php
use App\Models\User;
use Inertia\Testing\AssertableInertia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

final class DashboardInertiaTest extends TestCase
{
    use RefreshDatabase;

    public function test_dashboard_inertia_props(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)->get('/dashboard');

        $response->assertOk();
        $response->assertInertia(fn (AssertableInertia $page) => $page
            ->component('Dashboard')
            ->where('user.id', $user->id)
            ->has('projects')
        );
    }
}
```

偏好 `assertInertia` 而非原始 JSON 斷言，以保持測試與 Inertia 回應對齊。

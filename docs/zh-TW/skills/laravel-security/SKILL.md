---
name: laravel-security
description: Laravel 安全性最佳實踐，涵蓋驗證/授權、驗證、CSRF、大量賦值、檔案上傳、密鑰、速率限制和安全部署。
origin: ECC
---

# Laravel 安全性最佳實踐

Laravel 應用的全面安全指南，防護常見漏洞。

## 啟用時機

- 新增驗證或授權
- 處理使用者輸入和檔案上傳
- 建立新的 API endpoint
- 管理密鑰和環境設定
- 強化生產部署

## 如何運作

- Middleware 提供基本保護（透過 `VerifyCsrfToken` 的 CSRF、透過 `SecurityHeaders` 的安全標頭）。
- Guard 和 policy 強制存取控制（`auth:sanctum`、`$this->authorize`、policy middleware）。
- Form Request 在到達服務前驗證和塑造輸入（`UploadInvoiceRequest`）。
- 速率限制新增濫用保護（`RateLimiter::for('login')`）以及驗證控制。
- 資料安全來自加密 cast、大量賦值 guard 和已簽名路由（`URL::temporarySignedRoute` + `signed` middleware）。

## 核心安全設定

- 生產環境中 `APP_DEBUG=false`
- 必須設定 `APP_KEY` 並在洩露時輪換
- 設定 `SESSION_SECURE_COOKIE=true` 和 `SESSION_SAME_SITE=lax`（或敏感應用使用 `strict`）
- 設定受信任代理以正確偵測 HTTPS

## Session 和 Cookie 強化

- 設定 `SESSION_HTTP_ONLY=true` 防止 JavaScript 存取
- 高風險流程使用 `SESSION_SAME_SITE=strict`
- 登入和權限變更時重新產生 session

## 驗證和 Token

- 使用 Laravel Sanctum 或 Passport 進行 API 驗證
- 敏感資料偏好帶有刷新流程的短期 token
- 登出和帳號被攻破時撤銷 token

範例路由保護：

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
```

## 密碼安全

- 使用 `Hash::make()` 雜湊密碼，絕不儲存明文
- 使用 Laravel 的密碼 broker 進行重設流程

```php
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\Rules\Password;

$validated = $request->validate([
    'password' => ['required', 'string', Password::min(12)->letters()->mixedCase()->numbers()->symbols()],
]);

$user->update(['password' => Hash::make($validated['password'])]);
```

## 授權：Policy 和 Gate

- 使用 policy 進行模型級別授權
- 在控制器和服務中強制授權

```php
$this->authorize('update', $project);
```

使用 policy middleware 進行路由級別強制執行：

```php
use Illuminate\Support\Facades\Route;

Route::put('/projects/{project}', [ProjectController::class, 'update'])
    ->middleware(['auth:sanctum', 'can:update,project']);
```

## 驗證和資料 Sanitize

- 始終使用 Form Request 驗證輸入
- 使用嚴格的驗證規則和型別檢查
- 絕不信任請求 payload 中的衍生欄位

## 大量賦值保護

- 使用 `$fillable` 或 `$guarded`，避免 `Model::unguard()`
- 偏好 DTO 或明確的屬性映射

## SQL Injection 防護

- 使用 Eloquent 或查詢建構器參數綁定
- 除非嚴格必要，否則避免原始 SQL

```php
DB::select('select * from users where email = ?', [$email]);
```

## XSS 防護

- Blade 預設跳脫輸出（`{{ }}`）
- 只對受信任的、已 sanitize 的 HTML 使用 `{!! !!}`
- 使用專用庫 sanitize 富文字

## CSRF 保護

- 保持 `VerifyCsrfToken` middleware 啟用
- 在表單中包含 `@csrf`，並為 SPA 請求發送 XSRF token

對於使用 Sanctum 的 SPA 驗證，確保設定了 stateful 請求：

```php
// config/sanctum.php
'stateful' => explode(',', env('SANCTUM_STATEFUL_DOMAINS', 'localhost')),
```

## 檔案上傳安全

- 驗證檔案大小、MIME 類型和副檔名
- 盡可能將上傳儲存在公開路徑之外
- 若需要則掃描檔案是否有惡意軟體

```php
final class UploadInvoiceRequest extends FormRequest
{
    public function authorize(): bool
    {
        return (bool) $this->user()?->can('upload-invoice');
    }

    public function rules(): array
    {
        return [
            'invoice' => ['required', 'file', 'mimes:pdf', 'max:5120'],
        ];
    }
}
```

```php
$path = $request->file('invoice')->store(
    'invoices',
    config('filesystems.private_disk', 'local') // 將此設定為非公開磁碟
);
```

## 速率限制

- 在驗證和寫入 endpoint 上套用 `throttle` middleware
- 對登入、密碼重設和 OTP 使用更嚴格的限制

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(5)->by($request->ip()),
        Limit::perMinute(5)->by(strtolower((string) $request->input('email'))),
    ];
});
```

## 密鑰和憑證

- 絕不將密鑰提交到原始碼控制
- 使用環境變數和密鑰管理器
- 洩露後輪換金鑰並使 session 失效

## 加密屬性

對靜態敏感欄位使用加密 cast。

```php
protected $casts = [
    'api_token' => 'encrypted',
];
```

## 安全標頭

- 在適當的地方新增 CSP、HSTS 和框架保護
- 使用受信任代理設定強制 HTTPS 重新導向

範例設定標頭的 middleware：

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

final class SecurityHeaders
{
    public function handle(Request $request, \Closure $next): Response
    {
        $response = $next($request);

        $response->headers->add([
            'Content-Security-Policy' => "default-src 'self'",
            'Strict-Transport-Security' => 'max-age=31536000', // 只有當所有子網域都是 HTTPS 時才新增 includeSubDomains/preload
            'X-Frame-Options' => 'DENY',
            'X-Content-Type-Options' => 'nosniff',
            'Referrer-Policy' => 'no-referrer',
        ]);

        return $response;
    }
}
```

## CORS 和 API 暴露

- 在 `config/cors.php` 中限制來源
- 對已驗證的路由避免使用萬用字元來源

```php
// config/cors.php
return [
    'paths' => ['api/*', 'sanctum/csrf-cookie'],
    'allowed_methods' => ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
    'allowed_origins' => ['https://app.example.com'],
    'allowed_headers' => [
        'Content-Type',
        'Authorization',
        'X-Requested-With',
        'X-XSRF-TOKEN',
        'X-CSRF-TOKEN',
    ],
    'supports_credentials' => true,
];
```

## Logging 和個人資訊

- 絕不記錄密碼、token 或完整卡片資料
- 在結構化 log 中刪改敏感欄位

```php
use Illuminate\Support\Facades\Log;

Log::info('User updated profile', [
    'user_id' => $user->id,
    'email' => '[REDACTED]',
    'token' => '[REDACTED]',
]);
```

## 依賴安全性

- 定期執行 `composer audit`
- 謹慎固定依賴，並在 CVE 時立即更新

## 已簽名 URL

使用已簽名路由進行臨時、防篡改的連結。

```php
use Illuminate\Support\Facades\URL;

$url = URL::temporarySignedRoute(
    'downloads.invoice',
    now()->addMinutes(15),
    ['invoice' => $invoice->id]
);
```

```php
use Illuminate\Support\Facades\Route;

Route::get('/invoices/{invoice}/download', [InvoiceController::class, 'download'])
    ->name('downloads.invoice')
    ->middleware('signed');
```

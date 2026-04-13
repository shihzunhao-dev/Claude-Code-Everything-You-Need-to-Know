---
name: laravel-verification
description: "Laravel 專案的驗證循環：環境檢查、linting、靜態分析、帶覆蓋率的測試、安全掃描和部署就緒性。"
origin: ECC
---

# Laravel 驗證循環

在 PR 之前、重大變更之後和部署前執行。

## 使用時機

- 在開啟 Laravel 專案的 pull request 之前
- 重大重構或依賴升級之後
- 暫存或生產環境的部署前驗證
- 執行完整的 lint -> 測試 -> 安全 -> 部署就緒 pipeline

## 如何運作

- 從環境檢查到部署就緒性，依序執行各階段，使每一層都建立在前一層之上。
- 環境和 Composer 檢查是其他一切的前提；若它們失敗則立即停止。
- 在執行完整測試和覆蓋率之前，Linting/靜態分析應該是乾淨的。
- 安全和遷移審查在測試之後進行，因此你在資料或發布步驟之前先驗證行為。
- 建置/部署就緒性和隊列/排程器檢查是最終閘門；任何失敗都會阻擋發布。

## 第 1 階段：環境檢查

```bash
php -v
composer --version
php artisan --version
```

- 驗證 `.env` 存在且必要的金鑰存在
- 確認生產環境的 `APP_DEBUG=false`
- 確認 `APP_ENV` 匹配目標部署（`production`、`staging`）

若本地使用 Laravel Sail：

```bash
./vendor/bin/sail php -v
./vendor/bin/sail artisan --version
```

## 第 1.5 階段：Composer 和自動載入

```bash
composer validate
composer dump-autoload -o
```

## 第 2 階段：Linting 和靜態分析

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
```

若你的專案使用 Psalm 而非 PHPStan：

```bash
vendor/bin/psalm
```

## 第 3 階段：測試和覆蓋率

```bash
php artisan test
```

覆蓋率（CI）：

```bash
XDEBUG_MODE=coverage php artisan test --coverage
```

CI 範例（格式化 -> 靜態分析 -> 測試）：

```bash
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
```

## 第 4 階段：安全和依賴檢查

```bash
composer audit
```

## 第 5 階段：資料庫和遷移

```bash
php artisan migrate --pretend
php artisan migrate:status
```

- 謹慎審查破壞性遷移
- 確保遷移檔案名稱遵循 `Y_m_d_His_*`（例如 `2025_03_14_154210_create_orders_table.php`）並清楚描述變更
- 確保可以回滾
- 驗證 `down()` 方法，避免在沒有明確備份的情況下造成不可逆的資料損失

## 第 6 階段：建置和部署就緒性

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

- 確保快取預熱在生產設定中成功
- 驗證隊列 worker 和排程器已設定
- 確認 `storage/` 和 `bootstrap/cache/` 在目標環境中可寫入

## 第 7 階段：隊列和排程器檢查

```bash
php artisan schedule:list
php artisan queue:failed
```

若使用 Horizon：

```bash
php artisan horizon:status
```

若 `queue:monitor` 可用，使用它在不處理工作的情況下檢查積壓：

```bash
php artisan queue:monitor default --max=100
```

主動驗證（僅限暫存）：分派一個無操作工作到專用隊列，並執行單一 worker 處理它（確保設定了非 `sync` 的隊列連線）。

```bash
php artisan tinker --execute="dispatch((new App\\Jobs\\QueueHealthcheck())->onQueue('healthcheck'))"
php artisan queue:work --once --queue=healthcheck
```

驗證工作產生了預期的副作用（log 條目、healthcheck 資料表列或指標）。

只在非生產環境執行此操作，其中處理測試工作是安全的。

## 範例

最小流程：

```bash
php -v
composer --version
php artisan --version
composer validate
vendor/bin/pint --test
vendor/bin/phpstan analyse
php artisan test
composer audit
php artisan migrate --pretend
php artisan config:cache
php artisan queue:failed
```

CI 風格 pipeline：

```bash
composer validate
composer dump-autoload -o
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
composer audit
php artisan migrate --pretend
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan schedule:list
```

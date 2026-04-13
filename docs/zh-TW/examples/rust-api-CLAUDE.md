# Rust API Service — 專案 CLAUDE.md

> Rust API service 搭配 Axum、PostgreSQL 和 Docker 的實際範例。
> 複製此檔案到你的專案根目錄並依服務自訂。

## 專案概覽

**技術棧：** Rust 1.78+、Axum（web framework）、SQLx（非同步資料庫）、PostgreSQL、Tokio（非同步 runtime）、Docker

**架構：** handler → service → repository 分層架構。Axum 用於 HTTP，SQLx 用於編譯期型別檢查 SQL，Tower middleware 用於跨切關注點。

## 重要規則

### Rust 慣例

- library crate 使用 `thiserror`，binary crate 或測試才使用 `anyhow`
- 正式環境程式碼不使用 `.unwrap()` 或 `.expect()`——以 `?` 傳遞錯誤
- 函式參數優先使用 `&str` 而非 `String`；當所有權轉移時回傳 `String`
- 使用帶 `#![deny(clippy::all, clippy::pedantic)]` 的 `clippy`——修復所有警告
- 所有公開型別派生 `Debug`；只在需要時派生 `Clone`、`PartialEq`
- 除非附有 `// SAFETY:` 註解，否則不使用 `unsafe` 區塊

### 資料庫

- 所有查詢使用 SQLx 的 `query!` 或 `query_as!` 巨集——在編譯期對 schema 進行驗證
- Migration 放在 `migrations/` 使用 `sqlx migrate`——絕不直接修改資料庫
- 使用 `sqlx::Pool<Postgres>` 作為共享狀態——絕不為每個請求建立連線
- 所有查詢使用參數化佔位符（`$1`、`$2`）——絕不使用字串格式化

```rust
// 錯誤：字串插值（SQL injection 風險）
let q = format!("SELECT * FROM users WHERE id = '{}'", id);

// 正確：參數化查詢，編譯期檢查
let user = sqlx::query_as!(User, "SELECT * FROM users WHERE id = $1", id)
    .fetch_optional(&pool)
    .await?;
```

### 錯誤處理

- 每個模組使用 `thiserror` 定義 domain error enum
- 透過 `IntoResponse` 將錯誤對應到 HTTP 回應——絕不暴露內部細節
- 使用 `tracing` 進行結構化記錄——絕不使用 `println!` 或 `eprintln!`

```rust
use thiserror::Error;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("Resource not found")]
    NotFound,
    #[error("Validation failed: {0}")]
    Validation(String),
    #[error("Unauthorized")]
    Unauthorized,
    #[error(transparent)]
    Internal(#[from] anyhow::Error),
}

impl IntoResponse for AppError {
    fn into_response(self) -> Response {
        let (status, message) = match &self {
            Self::NotFound => (StatusCode::NOT_FOUND, self.to_string()),
            Self::Validation(msg) => (StatusCode::BAD_REQUEST, msg.clone()),
            Self::Unauthorized => (StatusCode::UNAUTHORIZED, self.to_string()),
            Self::Internal(err) => {
                tracing::error!(?err, "internal error");
                (StatusCode::INTERNAL_SERVER_ERROR, "Internal error".into())
            }
        };
        (status, Json(json!({ "error": message }))).into_response()
    }
}
```

### 測試

- 單元測試放在每個原始碼檔案的 `#[cfg(test)]` 模組中
- 整合測試放在 `tests/` 目錄，使用真實的 PostgreSQL（Testcontainer 或 Docker）
- 資料庫測試使用 `#[sqlx::test]`，自動執行 migration 和 rollback
- 以 `mockall` 或 `wiremock` mock 外部服務

### 程式碼風格

- 最大行長：100 字元（由 rustfmt 強制執行）
- 匯入分組：`std`、外部 crate、`crate`/`super`——以空行分隔
- 模組：每個模組一個檔案，`mod.rs` 僅用於重新匯出
- 型別：PascalCase，函式/變數：snake_case，常數：UPPER_SNAKE_CASE

## 檔案結構

```
src/
  main.rs              # 進入點、伺服器設定、優雅關閉
  lib.rs               # 整合測試的重新匯出
  config.rs            # 以 envy 或 figment 載入環境設定
  router.rs            # 含所有路由的 Axum router
  middleware/
    auth.rs            # JWT 擷取和驗證
    logging.rs         # 請求/回應 tracing
  handlers/
    mod.rs             # 路由 handler（精簡——委派給 service）
    users.rs
    orders.rs
  services/
    mod.rs             # 業務邏輯
    users.rs
    orders.rs
  repositories/
    mod.rs             # 資料庫存取（SQLx 查詢）
    users.rs
    orders.rs
  domain/
    mod.rs             # Domain 型別、error enum
    user.rs
    order.rs
migrations/
  001_create_users.sql
  002_create_orders.sql
tests/
  common/mod.rs        # 共用測試輔助函式、測試伺服器設定
  api_users.rs         # 使用者 endpoint 的整合測試
  api_orders.rs        # 訂單 endpoint 的整合測試
```

## 主要模式

### Handler（精簡）

```rust
async fn create_user(
    State(ctx): State<AppState>,
    Json(payload): Json<CreateUserRequest>,
) -> Result<(StatusCode, Json<UserResponse>), AppError> {
    let user = ctx.user_service.create(payload).await?;
    Ok((StatusCode::CREATED, Json(UserResponse::from(user))))
}
```

### Service（業務邏輯）

```rust
impl UserService {
    pub async fn create(&self, req: CreateUserRequest) -> Result<User, AppError> {
        if self.repo.find_by_email(&req.email).await?.is_some() {
            return Err(AppError::Validation("Email already registered".into()));
        }

        let password_hash = hash_password(&req.password)?;
        let user = self.repo.insert(&req.email, &req.name, &password_hash).await?;

        Ok(user)
    }
}
```

### Repository（資料存取）

```rust
impl UserRepository {
    pub async fn find_by_email(&self, email: &str) -> Result<Option<User>, sqlx::Error> {
        sqlx::query_as!(User, "SELECT * FROM users WHERE email = $1", email)
            .fetch_optional(&self.pool)
            .await
    }

    pub async fn insert(
        &self,
        email: &str,
        name: &str,
        password_hash: &str,
    ) -> Result<User, sqlx::Error> {
        sqlx::query_as!(
            User,
            r#"INSERT INTO users (email, name, password_hash)
               VALUES ($1, $2, $3) RETURNING *"#,
            email, name, password_hash,
        )
        .fetch_one(&self.pool)
        .await
    }
}
```

### 整合測試

```rust
#[tokio::test]
async fn test_create_user() {
    let app = spawn_test_app().await;

    let response = app
        .client
        .post(&format!("{}/api/v1/users", app.address))
        .json(&json!({
            "email": "alice@example.com",
            "name": "Alice",
            "password": "securepassword123"
        }))
        .send()
        .await
        .expect("Failed to send request");

    assert_eq!(response.status(), StatusCode::CREATED);
    let body: serde_json::Value = response.json().await.unwrap();
    assert_eq!(body["email"], "alice@example.com");
}

#[tokio::test]
async fn test_create_user_duplicate_email() {
    let app = spawn_test_app().await;
    // 建立第一個使用者
    create_test_user(&app, "alice@example.com").await;
    // 嘗試重複
    let response = create_user_request(&app, "alice@example.com").await;
    assert_eq!(response.status(), StatusCode::BAD_REQUEST);
}
```

## 環境變數

```bash
# 伺服器
HOST=0.0.0.0
PORT=8080
RUST_LOG=info,tower_http=debug

# 資料庫
DATABASE_URL=postgres://user:pass@localhost:5432/myapp

# 認證
JWT_SECRET=your-secret-key-min-32-chars
JWT_EXPIRY_HOURS=24

# 選填
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

## 測試策略

```bash
# 執行所有測試
cargo test

# 帶輸出執行
cargo test -- --nocapture

# 執行特定測試模組
cargo test api_users

# 檢查覆蓋率（需要 cargo-llvm-cov）
cargo llvm-cov --html
open target/llvm-cov/html/index.html

# Lint
cargo clippy -- -D warnings

# 格式檢查
cargo fmt -- --check
```

## ECC 工作流程

```bash
# 規劃
/plan "Add order fulfillment with Stripe payment"

# 以 TDD 開發
/tdd                    # cargo test-based TDD 工作流程

# 審查
/code-review            # Rust 專屬程式碼審查
/security-scan          # 依賴稽核 + unsafe 掃描

# 驗證
/verify                 # Build、clippy、測試、安全性掃描
```

## Git 工作流程

- `feat:` 新功能，`fix:` 錯誤修復，`refactor:` 程式碼變更
- 從 `main` 建立功能分支，需要 PR
- CI：`cargo fmt --check`、`cargo clippy`、`cargo test`、`cargo audit`
- 部署：以 `scratch` 或 `distroless` 基底映像進行 Docker 多階段 build

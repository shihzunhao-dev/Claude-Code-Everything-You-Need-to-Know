---
name: rust-patterns
description: 慣用 Rust 模式、所有權、錯誤處理、trait、並發及建構安全高效能應用程式的最佳實踐。
origin: ECC
---

# Rust 開發模式

建構安全、高效能且可維護應用程式的慣用 Rust 模式與最佳實踐。

## 使用時機

- 撰寫新的 Rust 程式碼
- 審查 Rust 程式碼
- 重構現有 Rust 程式碼
- 設計 crate 結構和模組佈局

## 運作方式

此 skill 在六個關鍵領域執行慣用 Rust 慣例：所有權與借用（在編譯期防止資料競爭）、使用 `thiserror` 的函式庫和 `anyhow` 的應用程式進行 `Result`/`?` 錯誤傳遞、列舉和窮舉模式匹配使非法狀態無法表示、trait 和泛型實現零成本抽象、透過 `Arc<Mutex<T>>`、channel 和 async/await 實現安全並發，以及按領域組織的最小化 `pub` 介面。

## 核心原則

### 1. 所有權與借用

Rust 的所有權系統在編譯期防止資料競爭和記憶體錯誤。

```rust
// 好的做法：不需要所有權時傳遞參考
fn process(data: &[u8]) -> usize {
    data.len()
}

// 好的做法：只有在需要儲存或消費時才取得所有權
fn store(data: Vec<u8>) -> Record {
    Record { payload: data }
}

// 不好的做法：為了繞過 borrow checker 而不必要地 clone
fn process_bad(data: &Vec<u8>) -> usize {
    let cloned = data.clone(); // 浪費——直接借用即可
    cloned.len()
}
```

### 使用 `Cow` 實現靈活所有權

```rust
use std::borrow::Cow;

fn normalize(input: &str) -> Cow<'_, str> {
    if input.contains(' ') {
        Cow::Owned(input.replace(' ', "_"))
    } else {
        Cow::Borrowed(input) // 不需要修改時的零成本
    }
}
```

## 錯誤處理

### 使用 `Result` 和 `?`——生產環境中絕不使用 `unwrap()`

```rust
// 好的做法：帶有上下文的錯誤傳遞
use anyhow::{Context, Result};

fn load_config(path: &str) -> Result<Config> {
    let content = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read config from {path}"))?;
    let config: Config = toml::from_str(&content)
        .with_context(|| format!("failed to parse config from {path}"))?;
    Ok(config)
}

// 不好的做法：錯誤時 panic
fn load_config_bad(path: &str) -> Config {
    let content = std::fs::read_to_string(path).unwrap(); // Panic!
    toml::from_str(&content).unwrap()
}
```

### 函式庫錯誤使用 `thiserror`，應用程式錯誤使用 `anyhow`

```rust
// 函式庫程式碼：結構化、有型別的錯誤
use thiserror::Error;

#[derive(Debug, Error)]
pub enum StorageError {
    #[error("record not found: {id}")]
    NotFound { id: String },
    #[error("connection failed")]
    Connection(#[from] std::io::Error),
    #[error("invalid data: {0}")]
    InvalidData(String),
}

// 應用程式程式碼：靈活的錯誤處理
use anyhow::{bail, Result};

fn run() -> Result<()> {
    let config = load_config("app.toml")?;
    if config.workers == 0 {
        bail!("worker count must be > 0");
    }
    Ok(())
}
```

### `Option` 組合子優於巢狀匹配

```rust
// 好的做法：組合子鏈
fn find_user_email(users: &[User], id: u64) -> Option<String> {
    users.iter()
        .find(|u| u.id == id)
        .map(|u| u.email.clone())
}

// 不好的做法：深度巢狀匹配
fn find_user_email_bad(users: &[User], id: u64) -> Option<String> {
    match users.iter().find(|u| u.id == id) {
        Some(user) => match &user.email {
            email => Some(email.clone()),
        },
        None => None,
    }
}
```

## 列舉與模式匹配

### 以列舉建模狀態

```rust
// 好的做法：不可能的狀態無法表示
enum ConnectionState {
    Disconnected,
    Connecting { attempt: u32 },
    Connected { session_id: String },
    Failed { reason: String, retries: u32 },
}

fn handle(state: &ConnectionState) {
    match state {
        ConnectionState::Disconnected => connect(),
        ConnectionState::Connecting { attempt } if *attempt > 3 => abort(),
        ConnectionState::Connecting { .. } => wait(),
        ConnectionState::Connected { session_id } => use_session(session_id),
        ConnectionState::Failed { retries, .. } if *retries < 5 => retry(),
        ConnectionState::Failed { reason, .. } => log_failure(reason),
    }
}
```

### 窮舉匹配——業務邏輯不使用萬用字元

```rust
// 好的做法：明確處理每個變體
match command {
    Command::Start => start_service(),
    Command::Stop => stop_service(),
    Command::Restart => restart_service(),
    // 新增變體後強制在此處理
}

// 不好的做法：萬用字元隱藏新變體
match command {
    Command::Start => start_service(),
    _ => {} // 靜默忽略 Stop、Restart 和未來的變體
}
```

## Trait 與泛型

### 接受泛型，返回具體型別

```rust
// 好的做法：泛型輸入，具體輸出
fn read_all(reader: &mut impl Read) -> std::io::Result<Vec<u8>> {
    let mut buf = Vec::new();
    reader.read_to_end(&mut buf)?;
    Ok(buf)
}

// 好的做法：多個約束的 trait bound
fn process<T: Display + Send + 'static>(item: T) -> String {
    format!("processed: {item}")
}
```

### 動態分派使用 trait 物件

```rust
// 需要異質集合或外掛系統時使用
trait Handler: Send + Sync {
    fn handle(&self, request: &Request) -> Response;
}

struct Router {
    handlers: Vec<Box<dyn Handler>>,
}

// 需要效能時使用泛型（單態化）
fn fast_process<H: Handler>(handler: &H, request: &Request) -> Response {
    handler.handle(request)
}
```

### Newtype 模式確保型別安全

```rust
// 好的做法：不同型別防止混淆參數
struct UserId(u64);
struct OrderId(u64);

fn get_order(user: UserId, order: OrderId) -> Result<Order> {
    // 不能意外交換 user 和 order ID
    todo!()
}

// 不好的做法：容易交換參數
fn get_order_bad(user_id: u64, order_id: u64) -> Result<Order> {
    todo!()
}
```

## 結構體與資料建模

### Builder 模式用於複雜建構

```rust
struct ServerConfig {
    host: String,
    port: u16,
    max_connections: usize,
}

impl ServerConfig {
    fn builder(host: impl Into<String>, port: u16) -> ServerConfigBuilder {
        ServerConfigBuilder { host: host.into(), port, max_connections: 100 }
    }
}

struct ServerConfigBuilder { host: String, port: u16, max_connections: usize }

impl ServerConfigBuilder {
    fn max_connections(mut self, n: usize) -> Self { self.max_connections = n; self }
    fn build(self) -> ServerConfig {
        ServerConfig { host: self.host, port: self.port, max_connections: self.max_connections }
    }
}

// 使用方式：ServerConfig::builder("localhost", 8080).max_connections(200).build()
```

## 迭代器與閉包

### 優先使用迭代器鏈而非手動迴圈

```rust
// 好的做法：宣告式、延遲、可組合
let active_emails: Vec<String> = users.iter()
    .filter(|u| u.is_active)
    .map(|u| u.email.clone())
    .collect();

// 不好的做法：命令式累積
let mut active_emails = Vec::new();
for user in &users {
    if user.is_active {
        active_emails.push(user.email.clone());
    }
}
```

### 使用帶有型別標注的 `collect()`

```rust
// 收集到不同型別
let names: Vec<_> = items.iter().map(|i| &i.name).collect();
let lookup: HashMap<_, _> = items.iter().map(|i| (i.id, i)).collect();
let combined: String = parts.iter().copied().collect();

// 收集 Result——遇到第一個錯誤時短路
let parsed: Result<Vec<i32>, _> = strings.iter().map(|s| s.parse()).collect();
```

## 並發

### `Arc<Mutex<T>>` 用於共享可變狀態

```rust
use std::sync::{Arc, Mutex};

let counter = Arc::new(Mutex::new(0));
let handles: Vec<_> = (0..10).map(|_| {
    let counter = Arc::clone(&counter);
    std::thread::spawn(move || {
        let mut num = counter.lock().expect("mutex poisoned");
        *num += 1;
    })
}).collect();

for handle in handles {
    handle.join().expect("worker thread panicked");
}
```

### Channel 用於訊息傳遞

```rust
use std::sync::mpsc;

let (tx, rx) = mpsc::sync_channel(16); // 具有背壓的有界 channel

for i in 0..5 {
    let tx = tx.clone();
    std::thread::spawn(move || {
        tx.send(format!("message {i}")).expect("receiver disconnected");
    });
}
drop(tx); // 關閉 sender 讓 rx 迭代器終止

for msg in rx {
    println!("{msg}");
}
```

### 使用 Tokio 的 async

```rust
use tokio::time::Duration;

async fn fetch_with_timeout(url: &str) -> Result<String> {
    let response = tokio::time::timeout(
        Duration::from_secs(5),
        reqwest::get(url),
    )
    .await
    .context("request timed out")?
    .context("request failed")?;

    response.text().await.context("failed to read body")
}

// 並發啟動任務
async fn fetch_all(urls: Vec<String>) -> Vec<Result<String>> {
    let handles: Vec<_> = urls.into_iter()
        .map(|url| tokio::spawn(async move {
            fetch_with_timeout(&url).await
        }))
        .collect();

    let mut results = Vec::with_capacity(handles.len());
    for handle in handles {
        results.push(handle.await.unwrap_or_else(|e| panic!("spawned task panicked: {e}")));
    }
    results
}
```

## Unsafe 程式碼

### Unsafe 可接受的情況

```rust
// 可接受：有文件化不變量的 FFI 邊界（Rust 2024+）
/// # Safety
/// `ptr` must be a valid, aligned pointer to an initialized `Widget`.
unsafe fn widget_from_raw<'a>(ptr: *const Widget) -> &'a Widget {
    // SAFETY: caller guarantees ptr is valid and aligned
    unsafe { &*ptr }
}

// 可接受：有正確性證明的效能關鍵路徑
// SAFETY: index is always < len due to the loop bound
unsafe { slice.get_unchecked(index) }
```

### Unsafe 不可接受的情況

```rust
// 不好：使用 unsafe 繞過 borrow checker
// 不好：為了方便而使用 unsafe
// 不好：沒有 Safety 注釋的 unsafe
// 不好：在不相關型別之間 transmute
```

## 模組系統與 Crate 結構

### 按領域而非按型別組織

```text
my_app/
├── src/
│   ├── main.rs
│   ├── lib.rs
│   ├── auth/          # 領域模組
│   │   ├── mod.rs
│   │   ├── token.rs
│   │   └── middleware.rs
│   ├── orders/        # 領域模組
│   │   ├── mod.rs
│   │   ├── model.rs
│   │   └── service.rs
│   └── db/            # 基礎設施
│       ├── mod.rs
│       └── pool.rs
├── tests/             # 整合測試
├── benches/           # 基準測試
└── Cargo.toml
```

### 可見性——最小化暴露

```rust
// 好的做法：pub(crate) 用於內部共享
pub(crate) fn validate_input(input: &str) -> bool {
    !input.is_empty()
}

// 好的做法：從 lib.rs 重新匯出公開 API
pub mod auth;
pub use auth::AuthMiddleware;

// 不好的做法：讓所有東西都 pub
pub fn internal_helper() {} // 應該是 pub(crate) 或私有
```

## 工具整合

### 必要指令

```bash
# 建置與檢查
cargo build
cargo check              # 不產生程式碼的快速型別檢查
cargo clippy             # Lint 和建議
cargo fmt                # 格式化程式碼

# 測試
cargo test
cargo test -- --nocapture    # 顯示 println 輸出
cargo test --lib             # 只執行單元測試
cargo test --test integration # 只執行整合測試

# 相依套件
cargo audit              # 安全稽核
cargo tree               # 相依樹
cargo update             # 更新相依套件

# 效能
cargo bench              # 執行基準測試
```

## 快速參考：Rust 慣用語

| 慣用語 | 說明 |
|--------|------|
| 借用，不要 clone | 傳遞 `&T` 而非 clone，除非需要所有權 |
| 使非法狀態無法表示 | 使用列舉僅建模有效狀態 |
| `?` 優於 `unwrap()` | 傳遞錯誤，絕不在函式庫/生產程式碼中 panic |
| 解析，不要驗證 | 在邊界將非結構化資料轉換為有型別的結構體 |
| Newtype 確保型別安全 | 將基本型別包裝在 newtype 中防止參數混淆 |
| 優先使用迭代器而非迴圈 | 宣告式鏈更清晰且通常更快 |
| `#[must_use]` 用於 Result | 確保呼叫者處理返回值 |
| `Cow` 實現靈活所有權 | 借用足夠時避免分配 |
| 窮舉匹配 | 業務關鍵列舉不使用萬用字元 `_` |
| 最小化 `pub` 介面 | 內部 API 使用 `pub(crate)` |

## 要避免的反模式

```rust
// 不好：生產程式碼中的 .unwrap()
let value = map.get("key").unwrap();

// 不好：在不理解原因的情況下 .clone() 來滿足 borrow checker
let data = expensive_data.clone();
process(&original, &data);

// 不好：&str 就足夠時使用 String
fn greet(name: String) { /* 應該是 &str */ }

// 不好：函式庫中使用 Box<dyn Error>（改用 thiserror）
fn parse(input: &str) -> Result<Data, Box<dyn std::error::Error>> { todo!() }

// 不好：忽略 must_use 警告
let _ = validate(input); // 靜默丟棄 Result

// 不好：在 async 上下文中阻塞
async fn bad_async() {
    std::thread::sleep(Duration::from_secs(1)); // 阻塞執行器！
    // 應使用：tokio::time::sleep(Duration::from_secs(1)).await;
}
```

**記住**：能編譯就可能是正確的——但前提是避免 `unwrap()`、最小化 `unsafe`，並讓型別系統為你工作。

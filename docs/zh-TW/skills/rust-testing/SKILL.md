---
name: rust-testing
description: Rust 測試模式，涵蓋單元測試、整合測試、async 測試、屬性測試、mocking 和覆蓋率，遵循 TDD 方法論。
origin: ECC
---

# Rust 測試模式

遵循 TDD 方法論撰寫可靠、可維護測試的完整 Rust 測試模式。

## 使用時機

- 撰寫新的 Rust 函式、方法或 trait
- 為現有程式碼增加測試覆蓋率
- 為效能關鍵程式碼建立基準測試
- 為輸入驗證實作屬性測試
- 在 Rust 專案中遵循 TDD 工作流程

## 運作方式

1. **識別目標程式碼** — 找出要測試的函式、trait 或模組
2. **撰寫測試** — 在 `#[cfg(test)]` 模組使用 `#[test]`，或使用 rstest 的參數化測試，或使用 proptest 的屬性測試
3. **Mock 相依套件** — 使用 mockall 隔離被測單元
4. **執行測試（RED）** — 確認測試以預期錯誤失敗
5. **實作（GREEN）** — 撰寫最小程式碼以通過測試
6. **重構** — 在測試保持綠色的情況下改善程式碼
7. **檢查覆蓋率** — 使用 cargo-llvm-cov，目標 80% 以上

## Rust 的 TDD 工作流程

### RED-GREEN-REFACTOR 循環

```
RED     → 先撰寫失敗的測試
GREEN   → 撰寫最小程式碼通過測試
REFACTOR → 在測試保持綠色的情況下改善程式碼
REPEAT  → 繼續下一個需求
```

### Rust 中的逐步 TDD

```rust
// RED：先撰寫測試，使用 todo!() 作為佔位符
pub fn add(a: i32, b: i32) -> i32 { todo!() }

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn test_add() { assert_eq!(add(2, 3), 5); }
}
// cargo test → 在 'not yet implemented' 時 panic
```

```rust
// GREEN：將 todo!() 替換為最小實作
pub fn add(a: i32, b: i32) -> i32 { a + b }
// cargo test → PASS，然後在測試保持綠色的情況下 REFACTOR
```

## 單元測試

### 模組級測試組織

```rust
// src/user.rs
pub struct User {
    pub name: String,
    pub email: String,
}

impl User {
    pub fn new(name: impl Into<String>, email: impl Into<String>) -> Result<Self, String> {
        let email = email.into();
        if !email.contains('@') {
            return Err(format!("invalid email: {email}"));
        }
        Ok(Self { name: name.into(), email })
    }

    pub fn display_name(&self) -> &str {
        &self.name
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn creates_user_with_valid_email() {
        let user = User::new("Alice", "alice@example.com").unwrap();
        assert_eq!(user.display_name(), "Alice");
        assert_eq!(user.email, "alice@example.com");
    }

    #[test]
    fn rejects_invalid_email() {
        let result = User::new("Bob", "not-an-email");
        assert!(result.is_err());
        assert!(result.unwrap_err().contains("invalid email"));
    }
}
```

### 斷言巨集

```rust
assert_eq!(2 + 2, 4);                                    // 相等
assert_ne!(2 + 2, 5);                                    // 不等
assert!(vec![1, 2, 3].contains(&2));                     // 布林
assert_eq!(value, 42, "expected 42 but got {value}");    // 自訂訊息
assert!((0.1_f64 + 0.2 - 0.3).abs() < f64::EPSILON);   // 浮點數比較
```

## 錯誤與 Panic 測試

### 測試 `Result` 返回值

```rust
#[test]
fn parse_returns_error_for_invalid_input() {
    let result = parse_config("}{invalid");
    assert!(result.is_err());

    // 斷言特定錯誤變體
    let err = result.unwrap_err();
    assert!(matches!(err, ConfigError::ParseError(_)));
}

#[test]
fn parse_succeeds_for_valid_input() -> Result<(), Box<dyn std::error::Error>> {
    let config = parse_config(r#"{"port": 8080}"#)?;
    assert_eq!(config.port, 8080);
    Ok(()) // 任何 ? 返回 Err 時測試失敗
}
```

### 測試 Panic

```rust
#[test]
#[should_panic]
fn panics_on_empty_input() {
    process(&[]);
}

#[test]
#[should_panic(expected = "index out of bounds")]
fn panics_with_specific_message() {
    let v: Vec<i32> = vec![];
    let _ = v[0];
}
```

## 整合測試

### 檔案結構

```text
my_crate/
├── src/
│   └── lib.rs
├── tests/              # 整合測試
│   ├── api_test.rs     # 每個檔案是獨立的測試二進位
│   ├── db_test.rs
│   └── common/         # 共用測試工具
│       └── mod.rs
```

### 撰寫整合測試

```rust
// tests/api_test.rs
use my_crate::{App, Config};

#[test]
fn full_request_lifecycle() {
    let config = Config::test_default();
    let app = App::new(config);

    let response = app.handle_request("/health");
    assert_eq!(response.status, 200);
    assert_eq!(response.body, "OK");
}
```

## Async 測試

### 使用 Tokio

```rust
#[tokio::test]
async fn fetches_data_successfully() {
    let client = TestClient::new().await;
    let result = client.get("/data").await;
    assert!(result.is_ok());
    assert_eq!(result.unwrap().items.len(), 3);
}

#[tokio::test]
async fn handles_timeout() {
    use std::time::Duration;
    let result = tokio::time::timeout(
        Duration::from_millis(100),
        slow_operation(),
    ).await;

    assert!(result.is_err(), "should have timed out");
}
```

## 測試組織模式

### 使用 `rstest` 的參數化測試

```rust
use rstest::{rstest, fixture};

#[rstest]
#[case("hello", 5)]
#[case("", 0)]
#[case("rust", 4)]
fn test_string_length(#[case] input: &str, #[case] expected: usize) {
    assert_eq!(input.len(), expected);
}

// Fixture
#[fixture]
fn test_db() -> TestDb {
    TestDb::new_in_memory()
}

#[rstest]
fn test_insert(test_db: TestDb) {
    test_db.insert("key", "value");
    assert_eq!(test_db.get("key"), Some("value".into()));
}
```

### 測試輔助函式

```rust
#[cfg(test)]
mod tests {
    use super::*;

    /// 建立具有合理預設值的測試使用者。
    fn make_user(name: &str) -> User {
        User::new(name, &format!("{name}@test.com")).unwrap()
    }

    #[test]
    fn user_display() {
        let user = make_user("alice");
        assert_eq!(user.display_name(), "alice");
    }
}
```

## 使用 `proptest` 的屬性測試

### 基本屬性測試

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn encode_decode_roundtrip(input in ".*") {
        let encoded = encode(&input);
        let decoded = decode(&encoded).unwrap();
        assert_eq!(input, decoded);
    }

    #[test]
    fn sort_preserves_length(mut vec in prop::collection::vec(any::<i32>(), 0..100)) {
        let original_len = vec.len();
        vec.sort();
        assert_eq!(vec.len(), original_len);
    }

    #[test]
    fn sort_produces_ordered_output(mut vec in prop::collection::vec(any::<i32>(), 0..100)) {
        vec.sort();
        for window in vec.windows(2) {
            assert!(window[0] <= window[1]);
        }
    }
}
```

### 自訂策略

```rust
use proptest::prelude::*;

fn valid_email() -> impl Strategy<Value = String> {
    ("[a-z]{1,10}", "[a-z]{1,5}")
        .prop_map(|(user, domain)| format!("{user}@{domain}.com"))
}

proptest! {
    #[test]
    fn accepts_valid_emails(email in valid_email()) {
        assert!(User::new("Test", &email).is_ok());
    }
}
```

## 使用 `mockall` 的 Mocking

### 基於 Trait 的 Mocking

```rust
use mockall::{automock, predicate::eq};

#[automock]
trait UserRepository {
    fn find_by_id(&self, id: u64) -> Option<User>;
    fn save(&self, user: &User) -> Result<(), StorageError>;
}

#[test]
fn service_returns_user_when_found() {
    let mut mock = MockUserRepository::new();
    mock.expect_find_by_id()
        .with(eq(42))
        .times(1)
        .returning(|_| Some(User { id: 42, name: "Alice".into() }));

    let service = UserService::new(Box::new(mock));
    let user = service.get_user(42).unwrap();
    assert_eq!(user.name, "Alice");
}

#[test]
fn service_returns_none_when_not_found() {
    let mut mock = MockUserRepository::new();
    mock.expect_find_by_id()
        .returning(|_| None);

    let service = UserService::new(Box::new(mock));
    assert!(service.get_user(99).is_none());
}
```

## Doc 測試

### 可執行的文件

```rust
/// 將兩個數字相加。
///
/// # Examples
///
/// ```
/// use my_crate::add;
///
/// assert_eq!(add(2, 3), 5);
/// assert_eq!(add(-1, 1), 0);
/// ```
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

/// 解析 config 字串。
///
/// # Errors
///
/// 若輸入不是有效的 TOML，返回 `Err`。
///
/// ```no_run
/// use my_crate::parse_config;
///
/// let config = parse_config(r#"port = 8080"#).unwrap();
/// assert_eq!(config.port, 8080);
/// ```
///
/// ```no_run
/// use my_crate::parse_config;
///
/// assert!(parse_config("}{invalid").is_err());
/// ```
pub fn parse_config(input: &str) -> Result<Config, ParseError> {
    todo!()
}
```

## 使用 Criterion 的基準測試

```toml
# Cargo.toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }

[[bench]]
name = "benchmark"
harness = false
```

```rust
// benches/benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci(n: u64) -> u64 {
    match n {
        0 | 1 => n,
        _ => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

fn bench_fibonacci(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fibonacci(black_box(20))));
}

criterion_group!(benches, bench_fibonacci);
criterion_main!(benches);
```

## 測試覆蓋率

### 執行覆蓋率

```bash
# 安裝：cargo install cargo-llvm-cov（或在 CI 中使用 taiki-e/install-action）
cargo llvm-cov                    # 摘要
cargo llvm-cov --html             # HTML 報告
cargo llvm-cov --lcov > lcov.info # CI 用 LCOV 格式
cargo llvm-cov --fail-under-lines 80  # 低於門檻時失敗
```

### 覆蓋率目標

| 程式碼類型 | 目標 |
|-----------|------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90% 以上 |
| 一般程式碼 | 80% 以上 |
| 生成的 / FFI binding | 排除 |

## 測試指令

```bash
cargo test                        # 執行所有測試
cargo test -- --nocapture         # 顯示 println 輸出
cargo test test_name              # 執行符合模式的測試
cargo test --lib                  # 只執行單元測試
cargo test --test api_test        # 只執行整合測試
cargo test --doc                  # 只執行 doc 測試
cargo test --no-fail-fast         # 第一個失敗後不停止
cargo test -- --ignored           # 執行被忽略的測試
```

## 最佳實踐

**要做的：**
- 先撰寫測試（TDD）
- 單元測試使用 `#[cfg(test)]` 模組
- 測試行為，而非實作
- 使用能解釋情境的描述性測試名稱
- 優先使用 `assert_eq!` 而非 `assert!` 以獲得更好的錯誤訊息
- 在返回 `Result` 的測試中使用 `?` 以獲得更清晰的錯誤輸出
- 保持測試相互獨立——不共享可變狀態

**不要做的：**
- 當可以測試 `Result::is_err()` 時使用 `#[should_panic]`
- Mock 所有東西——在可行時優先使用整合測試
- 忽略不穩定的測試——修復或隔離它們
- 在測試中使用 `sleep()`——使用 channel、barrier 或 `tokio::time::pause()`
- 跳過錯誤路徑測試

## CI 整合

```yaml
# GitHub Actions
test:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - uses: dtolnay/rust-toolchain@stable
      with:
        components: clippy, rustfmt

    - name: Check formatting
      run: cargo fmt --check

    - name: Clippy
      run: cargo clippy -- -D warnings

    - name: Run tests
      run: cargo test

    - uses: taiki-e/install-action@cargo-llvm-cov

    - name: Coverage
      run: cargo llvm-cov --fail-under-lines 80
```

**記住**：測試即文件。它們展示了程式碼的預期使用方式。清晰地撰寫並保持更新。

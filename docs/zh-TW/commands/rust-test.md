---
description: 為 Rust 強制執行 TDD 工作流程。先寫測試，再實作。以 cargo-llvm-cov 驗證 80%+ 覆蓋率。
---

# Rust TDD 指令

此指令使用 `#[test]`、rstest、proptest 和 mockall 對 Rust 程式碼強制執行測試驅動開發方法論。

## 此指令執行的內容

1. **定義型別/Trait**：用 `todo!()` 建立函式簽名骨架
2. **撰寫測試**：建立全面的測試模組（RED）
3. **執行測試**：驗證測試因正確原因失敗
4. **實作程式碼**：撰寫最小程式碼以通過（GREEN）
5. **重構**：在測試保持綠色的同時改善
6. **檢查覆蓋率**：以 cargo-llvm-cov 確保 80%+ 覆蓋率

## 使用時機

在以下情況使用 `/rust-test`：
- 實作新的 Rust 函式、方法或 trait
- 為現有 Rust 程式碼新增測試覆蓋率
- 修復 bug（先寫失敗的測試）
- 建置關鍵業務邏輯
- 學習 Rust 中的 TDD 工作流程

## TDD 週期

```
RED     -> 先寫失敗的測試
GREEN   -> 實作最小程式碼以通過
REFACTOR -> 改善程式碼，測試保持綠色
REPEAT  -> 下一個測試案例
```

## 範例 Session

````text
使用者：/rust-test I need a function to validate user registration

Agent：
# TDD Session：Registration Validator

## 第 1 步：定義介面

```rust
// src/validator.rs
pub struct RegistrationRequest {
    pub name: String,
    pub email: String,
    pub password: String,
}

pub enum ValidationResult {
    Valid,
    Invalid(Vec<String>),
}

pub fn validate_registration(request: &RegistrationRequest) -> ValidationResult {
    todo!()
}
```

## 第 2 步：撰寫測試（RED）

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn valid_registration_returns_valid() {
        let request = RegistrationRequest {
            name: "Alice".into(),
            email: "alice@example.com".into(),
            password: "SecureP@ss1".into(),
        };
        assert!(matches!(validate_registration(&request), ValidationResult::Valid));
    }

    #[test]
    fn blank_name_returns_invalid() {
        let request = RegistrationRequest {
            name: "".into(),
            email: "alice@example.com".into(),
            password: "SecureP@ss1".into(),
        };
        match validate_registration(&request) {
            ValidationResult::Invalid(errors) => {
                assert!(errors.contains(&"Name is required".to_string()));
            }
            ValidationResult::Valid => panic!("expected Invalid"),
        }
    }

    #[test]
    fn invalid_email_returns_invalid() {
        let request = RegistrationRequest {
            name: "Alice".into(),
            email: "not-an-email".into(),
            password: "SecureP@ss1".into(),
        };
        assert!(matches!(
            validate_registration(&request),
            ValidationResult::Invalid(_)
        ));
    }

    #[test]
    fn short_password_returns_invalid() {
        let request = RegistrationRequest {
            name: "Alice".into(),
            email: "alice@example.com".into(),
            password: "short".into(),
        };
        assert!(matches!(
            validate_registration(&request),
            ValidationResult::Invalid(_)
        ));
    }
}
```

## 第 3 步：執行測試 — 驗證失敗

```bash
$ cargo test
running 4 tests
test tests::valid_registration_returns_valid ... FAILED (not yet implemented)
test tests::blank_name_returns_invalid ... FAILED
test tests::invalid_email_returns_invalid ... FAILED
test tests::short_password_returns_invalid ... FAILED
```

測試如預期失敗（todo! panic）。

## 第 4 步：實作最小程式碼（GREEN）

```rust
pub fn validate_registration(request: &RegistrationRequest) -> ValidationResult {
    let mut errors = Vec::new();

    if request.name.trim().is_empty() {
        errors.push("Name is required".into());
    }
    if !request.email.contains('@') {
        errors.push("Invalid email format".into());
    }
    if request.password.len() < 8 {
        errors.push("Password must be at least 8 characters".into());
    }

    if errors.is_empty() {
        ValidationResult::Valid
    } else {
        ValidationResult::Invalid(errors)
    }
}
```

## 第 5 步：執行測試 — 驗證通過

```bash
$ cargo test
running 4 tests
test tests::valid_registration_returns_valid ... ok
test tests::blank_name_returns_invalid ... ok
test tests::invalid_email_returns_invalid ... ok
test tests::short_password_returns_invalid ... ok

test result: ok. 4 passed; 0 failed
```

所有測試通過！

## 第 6 步：檢查覆蓋率

```bash
$ cargo llvm-cov
Coverage: 100.0% of lines
```

覆蓋率：100%

## TDD 完成！
````

## 測試模式

### 單元測試

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn adds_two_numbers() {
        assert_eq!(add(2, 3), 5);
    }

    #[test]
    fn handles_error() -> Result<(), Box<dyn std::error::Error>> {
        let result = parse_config(r#"port = 8080"#)?;
        assert_eq!(result.port, 8080);
        Ok(())
    }
}
```

### 使用 rstest 的參數化測試

```rust
use rstest::{rstest, fixture};

#[rstest]
#[case("hello", 5)]
#[case("", 0)]
#[case("rust", 4)]
fn test_string_length(#[case] input: &str, #[case] expected: usize) {
    assert_eq!(input.len(), expected);
}
```

### 非同步測試

```rust
#[tokio::test]
async fn fetches_data_successfully() {
    let client = TestClient::new().await;
    let result = client.get("/data").await;
    assert!(result.is_ok());
}
```

### 屬性化測試

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn encode_decode_roundtrip(input in ".*") {
        let encoded = encode(&input);
        let decoded = decode(&encoded).unwrap();
        assert_eq!(input, decoded);
    }
}
```

## 覆蓋率指令

```bash
# 摘要報告
cargo llvm-cov

# HTML 報告
cargo llvm-cov --html

# 低於閾值時失敗
cargo llvm-cov --fail-under-lines 80

# 執行特定測試
cargo test test_name

# 顯示輸出執行
cargo test -- --nocapture

# 不在第一次失敗時停止
cargo test --no-fail-fast
```

## 覆蓋率目標

| 程式碼類型 | 目標 |
|-----------|--------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 產生的 / FFI binding | 排除 |

## TDD 最佳實踐

**做：**
- 在任何實作之前先寫測試
- 每次變更後執行測試
- 使用 `assert_eq!` 而非 `assert!` 以獲得更好的錯誤訊息
- 在回傳 `Result` 的測試中使用 `?` 以獲得更乾淨的輸出
- 測試行為，而非實作
- 包含邊界情況（空值、邊界、錯誤路徑）

**不做：**
- 在測試之前撰寫實作
- 跳過 RED 階段
- 當 `Result::is_err()` 可用時使用 `#[should_panic]`
- 在測試中使用 `sleep()` — 使用 channel 或 `tokio::time::pause()`
- 模擬所有東西 — 在可行時偏好整合測試

## 相關指令

- `/rust-build` — 修復建置錯誤
- `/rust-review` — 實作後審查程式碼
- `/verify` — 執行完整驗證迴圈

## 相關

- Skill：`skills/rust-testing/`
- Skill：`skills/rust-patterns/`

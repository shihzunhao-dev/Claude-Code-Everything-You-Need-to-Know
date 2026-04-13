---
description: 以漸進方式修復 Rust 建置錯誤、borrow checker 問題和依賴項問題。調用 rust-build-resolver agent 進行最小化、精確的修復。
---

# Rust 建置與修復

此指令調用 **rust-build-resolver** agent，以最小化變更漸進修復 Rust 建置錯誤。

## 此指令執行的內容

1. **執行診斷**：執行 `cargo check`、`cargo clippy`、`cargo fmt --check`
2. **解析錯誤**：識別錯誤碼和受影響的檔案
3. **漸進修復**：一次修復一個錯誤
4. **驗證每次修復**：每次變更後重新執行 `cargo check`
5. **回報摘要**：顯示修復了什麼以及剩餘什麼

## 使用時機

在以下情況使用 `/rust-build`：
- `cargo build` 或 `cargo check` 出現錯誤失敗
- `cargo clippy` 回報警告
- Borrow checker 或 lifetime 錯誤阻礙編譯
- Cargo 依賴項解析失敗
- 拉取導致建置損壞的變更後

## 執行的診斷指令

```bash
# 主要建置檢查
cargo check 2>&1

# Lint 和建議
cargo clippy -- -D warnings 2>&1

# 格式化檢查
cargo fmt --check 2>&1

# 依賴項問題
cargo tree --duplicates

# 安全稽核（若可用）
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 範例 Session

````text
使用者：/rust-build

Agent：
# Rust 建置解決

## 初始診斷

```bash
$ cargo check
error[E0502]: cannot borrow `map` as mutable because it is also borrowed as immutable
  --> src/service/cache.rs:25:5
error[E0308]: mismatched types
  --> src/handler/api.rs:42:12
error[E0425]: cannot find value `db` in this scope
  --> src/handler/api.rs:58:9
```

發現錯誤：3 個

## 修復 1：Borrow Checker 錯誤

檔案：src/service/cache.rs:25
錯誤：E0502 — cannot borrow `map` as mutable because also borrowed as immutable
原因：可變 insert 期間不可變借用仍活躍

```rust
// 已變更：重構以在可變存取前結束不可變借用
if !map.contains_key("key") {
    map.insert("key".into(), default);
}
```

```bash
$ cargo check
# 剩餘 2 個錯誤
```

## 修復 2：型別不符

檔案：src/handler/api.rs:42
錯誤：E0308 — mismatched types：expected `usize`, found `&str`

```rust
// 變更
let count = params.get("count");
// 改為
let count: usize = params.get("count")
    .and_then(|s| s.parse().ok())
    .unwrap_or(0);
```

```bash
$ cargo check
# 剩餘 1 個錯誤
```

## 修復 3：未解析的名稱

檔案：src/handler/api.rs:58
錯誤：E0425 — cannot find value `db` in this scope
原因：缺少 import

```rust
// 已新增
use crate::db;
```

```bash
$ cargo check
# 建置成功！
```

## 最終驗證

```bash
$ cargo clippy -- -D warnings
# 無警告

$ cargo test
running 6 tests
test service::cache::tests::test_insert ... ok
test service::cache::tests::test_get ... ok
test handler::api::tests::test_parse_count ... ok
test handler::api::tests::test_missing_count ... ok
test handler::api::tests::test_db_import ... ok
test handler::api::tests::test_response ... ok

test result: ok. 6 passed; 0 failed; 0 ignored
```

## 摘要

| 指標 | 數量 |
|--------|-------|
| 已修復建置錯誤 | 3 |
| 已修復 Clippy 警告 | 0 |
| 已修改檔案 | 2 |
| 剩餘問題 | 0 |

建置狀態：成功
````

## 常見修復的錯誤

| 錯誤 | 典型修復 |
|-------|-------------|
| `cannot borrow as mutable` | 重構以先結束不可變借用；僅在有理由時才 clone |
| `does not live long enough` | 使用 owned type 或新增 lifetime 標記 |
| `cannot move out of` | 重構以取得所有權；clone 作為最後手段 |
| `mismatched types` | 新增 `.into()`、`as` 或明確轉換 |
| `trait X not implemented` | 新增 `#[derive(Trait)]` 或手動實作 |
| `unresolved import` | 新增至 Cargo.toml 或修復 `use` 路徑 |
| `cannot find value` | 新增 import 或修復路徑 |

## 修復策略

1. **建置錯誤優先** — 程式碼必須能編譯
2. **Clippy 警告其次** — 修復可疑的結構
3. **格式化第三** — `cargo fmt` 合規
4. **一次一個修復** — 驗證每次變更
5. **最小化變更** — 不重構，只修復

## 停止條件

Agent 在以下情況停止並回報：
- 同一錯誤在 3 次嘗試後仍存在
- 修復引入更多錯誤
- 需要架構變更
- Borrow checker 錯誤需要重新設計資料所有權

## 相關指令

- `/rust-test` — 建置成功後執行測試
- `/rust-review` — 審查程式碼品質
- `/verify` — 完整驗證迴圈

## 相關

- Agent：`agents/rust-build-resolver.md`
- Skill：`skills/rust-patterns/`

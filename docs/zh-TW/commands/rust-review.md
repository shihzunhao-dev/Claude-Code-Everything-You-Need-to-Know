---
description: 全面的 Rust 程式碼審查，涵蓋所有權、lifetime、錯誤處理、unsafe 使用和慣用模式。調用 rust-reviewer agent。
---

# Rust 程式碼審查

此指令調用 **rust-reviewer** agent 進行全面的 Rust 特定程式碼審查。

## 此指令執行的內容

1. **驗證自動化檢查**：執行 `cargo check`、`cargo clippy -- -D warnings`、`cargo fmt --check` 和 `cargo test` — 若任何一個失敗則停止
2. **識別 Rust 變更**：透過 `git diff HEAD~1`（或 PR 的 `git diff main...HEAD`）找出已修改的 `.rs` 檔案
3. **執行安全稽核**：若可用則執行 `cargo audit`
4. **安全性掃描**：檢查 unsafe 使用、command injection、硬編碼密鑰
5. **所有權審查**：分析不必要的 clone、lifetime 問題、借用模式
6. **產生報告**：依嚴重性分類問題

## 使用時機

在以下情況使用 `/rust-review`：
- 撰寫或修改 Rust 程式碼後
- commit Rust 變更前
- 審查含 Rust 程式碼的 pull request
- 剛加入新的 Rust 程式碼庫時
- 學習慣用 Rust 模式

## 審查類別

### CRITICAL（必須修復）
- 生產程式碼路徑中未檢查的 `unwrap()`/`expect()`
- `unsafe` 沒有記錄不變量的 `// SAFETY:` 注釋
- 查詢中透過字串插值的 SQL injection
- 透過 `std::process::Command` 中未驗證輸入的 command injection
- 硬編碼憑證
- 透過原始指標的 use-after-free

### HIGH（應該修復）
- 為滿足 borrow checker 而進行的不必要 `.clone()`
- 應使用 `&str` 或 `impl AsRef<str>` 的地方使用了 `String` 參數
- 在 async context 中阻塞（`std::thread::sleep`、`std::fs`）
- 共享型別缺少 `Send`/`Sync` bound
- 業務關鍵 enum 上的萬用字元 `_ =>` match
- 大型函式（> 50 行）

### MEDIUM（考慮修復）
- 熱路徑中不必要的分配
- 在已知大小時缺少 `with_capacity`
- 無理由地抑制 clippy 警告
- 公開 API 缺少 `///` 文件
- 考慮在非 `must_use` 的回傳型別上加 `#[must_use]`（當忽略回傳值可能是 bug 時）

## 自動執行的檢查

```bash
# 建置關卡（審查前必須通過）
cargo check

# Lint 和建議
cargo clippy -- -D warnings

# 格式化
cargo fmt --check

# 測試
cargo test

# 安全稽核（若可用）
if command -v cargo-audit >/dev/null; then cargo audit; else echo "cargo-audit not installed"; fi
```

## 使用範例

````text
使用者：/rust-review

Agent：
# Rust 程式碼審查報告

## 審查的檔案
- src/service/user.rs（已修改）
- src/handler/api.rs（已修改）

## 靜態分析結果
- 建置：成功
- Clippy：無警告
- 格式化：通過
- 測試：全部通過

## 發現的問題

[CRITICAL] 生產路徑中未檢查的 unwrap
檔案：src/service/user.rs:28
問題：在資料庫查詢結果上使用 `.unwrap()`
```rust
let user = db.find_by_id(id).unwrap();  // 找不到使用者時 panic
```
修復：用 context 傳播錯誤
```rust
let user = db.find_by_id(id)
    .context("failed to fetch user")?;
```

[HIGH] 不必要的 Clone
檔案：src/handler/api.rs:45
問題：為滿足 borrow checker 而 clone String
```rust
let name = user.name.clone();
process(&user, &name);
```
修復：重構以避免 clone
```rust
let result = process_name(&user.name);
use_user(&user, result);
```

## 摘要
- CRITICAL：1
- HIGH：1
- MEDIUM：0

建議：在修復 CRITICAL 問題前阻止合併
````

## 核准標準

| 狀態 | 條件 |
|--------|-----------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| 阻止 | 發現 CRITICAL 或 HIGH 問題 |

## 與其他指令整合

- 先使用 `/rust-test` 確保測試通過
- 若建置錯誤發生，使用 `/rust-build`
- commit 前使用 `/rust-review`
- 使用 `/code-review` 處理非 Rust 特定的問題

## 相關

- Agent：`agents/rust-reviewer.md`
- Skills：`skills/rust-patterns/`、`skills/rust-testing/`

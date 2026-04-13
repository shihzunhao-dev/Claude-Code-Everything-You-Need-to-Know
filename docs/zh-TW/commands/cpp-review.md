---
description: 針對記憶體安全、現代 C++ 慣用法、並發與安全性進行全面的 C++ 程式碼審查。呼叫 cpp-reviewer agent。
---

# C++ 程式碼審查

此指令呼叫 **cpp-reviewer** agent，進行全面的 C++ 專屬程式碼審查。

## 此指令的功能

1. **識別 C++ 變更**：透過 `git diff` 找出修改過的 `.cpp`、`.hpp`、`.cc`、`.h` 檔案
2. **執行靜態分析**：執行 `clang-tidy` 與 `cppcheck`
3. **記憶體安全掃描**：檢查原始的 new/delete、緩衝區溢位、use-after-free
4. **並發審查**：分析執行緒安全、mutex 使用、資料競爭
5. **現代 C++ 檢查**：驗證程式碼是否遵循 C++17/20 慣例與最佳實踐
6. **產生報告**：依嚴重程度分類問題

## 使用時機

在以下情況使用 `/cpp-review`：
- 編寫或修改 C++ 程式碼後
- 提交 C++ 變更前
- 審查包含 C++ 程式碼的 pull request
- 熟悉新的 C++ 程式碼庫
- 檢查記憶體安全問題

## 審查類別

### CRITICAL（必須修復）
- 沒有 RAII 的原始 `new`/`delete`
- 緩衝區溢位與 use-after-free
- 沒有同步機制的資料競爭
- 透過 `system()` 的指令注入
- 讀取未初始化的變數
- 空指標解參考

### HIGH（應該修復）
- 違反 Rule of Five
- 缺少 `std::lock_guard` / `std::scoped_lock`
- 未正確管理生命週期的 detached thread
- 使用 C 風格轉型而非 `static_cast`/`dynamic_cast`
- 缺少 `const` 正確性

### MEDIUM（考慮修復）
- 不必要的複製（應傳遞 `const&` 卻傳值）
- 已知大小的容器未呼叫 `reserve()`
- 在標頭檔中使用 `using namespace std;`
- 重要回傳值缺少 `[[nodiscard]]`
- 過於複雜的 template metaprogramming

## 自動執行的檢查

```bash
# 靜態分析
clang-tidy --checks='*,-llvmlibc-*' src/*.cpp -- -std=c++17

# 額外分析
cppcheck --enable=all --suppress=missingIncludeSystem src/

# 帶警告建置
cmake --build build -- -Wall -Wextra -Wpedantic
```

## 使用範例

```text
User: /cpp-review

Agent:
# C++ Code Review Report

## Files Reviewed
- src/handler/user.cpp (modified)
- src/service/auth.cpp (modified)

## Static Analysis Results
✓ clang-tidy: 2 warnings
✓ cppcheck: No issues

## Issues Found

[CRITICAL] Memory Leak
File: src/service/auth.cpp:45
Issue: Raw `new` without matching `delete`
```cpp
auto* session = new Session(userId);  // Memory leak!
cache[userId] = session;
```
Fix: Use `std::unique_ptr`
```cpp
auto session = std::make_unique<Session>(userId);
cache[userId] = std::move(session);
```

[HIGH] Missing const Reference
File: src/handler/user.cpp:28
Issue: Large object passed by value
```cpp
void processUser(User user) {  // Unnecessary copy
```
Fix: Pass by const reference
```cpp
void processUser(const User& user) {
```

## Summary
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

Recommendation: FAIL: Block merge until CRITICAL issue is fixed
```

## 核准標準

| 狀態 | 條件 |
|--------|-----------|
| PASS: 核准 | 無 CRITICAL 或 HIGH 問題 |
| WARNING: 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| FAIL: 阻擋 | 發現 CRITICAL 或 HIGH 問題 |

## 與其他指令的整合

- 先使用 `/cpp-test` 確保測試通過
- 若發生建置錯誤，使用 `/cpp-build`
- 提交前使用 `/cpp-review`
- 非 C++ 特定問題使用 `/code-review`

## 相關資源

- Agent：`agents/cpp-reviewer.md`
- Skills：`skills/cpp-coding-standards/`、`skills/cpp-testing/`

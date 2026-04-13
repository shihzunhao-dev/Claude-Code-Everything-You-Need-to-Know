---
description: 以漸進方式修復 C++ 建置錯誤、CMake 問題與 linker 問題。呼叫 cpp-build-resolver agent 進行最小幅度的精確修復。
---

# C++ 建置與修復

此指令呼叫 **cpp-build-resolver** agent，以最小幅度的變更漸進式修復 C++ 建置錯誤。

## 此指令的功能

1. **執行診斷**：執行 `cmake --build`、`clang-tidy`、`cppcheck`
2. **解析錯誤**：依檔案分組並按嚴重程度排序
3. **漸進修復**：一次修復一個錯誤
4. **驗證每次修復**：每次變更後重新執行建置
5. **報告摘要**：顯示已修復的項目與剩餘問題

## 使用時機

在以下情況使用 `/cpp-build`：
- `cmake --build build` 因錯誤失敗
- Linker 錯誤（未定義的參考、多重定義）
- Template 實例化失敗
- Include / 依賴問題
- 拉取變更後建置中斷

## 執行的診斷指令

```bash
# CMake 設定
cmake -B build -S .

# 建置
cmake --build build 2>&1 | head -100

# 靜態分析（若可用）
clang-tidy src/*.cpp -- -std=c++17
cppcheck --enable=all src/
```

## 範例 Session

```text
User: /cpp-build

Agent:
# C++ Build Resolution

## Initial Diagnostics

```bash
$ cmake --build build
src/service/user.cpp:25:15: error: use of undeclared identifier 'UserRepository'
src/handler/api.cpp:42:9: error: no matching function for call to 'process'
src/handler/api.cpp:58:1: error: non-void function does not return a value
```

Errors found: 3

## Fix 1: Undeclared Identifier

File: src/service/user.cpp:25
Error: use of undeclared identifier 'UserRepository'
Cause: Missing include

```cpp
// Added include
#include "repository/user_repository.hpp"
```

```bash
$ cmake --build build
# 2 errors remaining
```

## Fix 2: No Matching Function

File: src/handler/api.cpp:42
Error: no matching function for call to 'process'

```cpp
// Changed
process(params.get("count"));
// To
process(std::stoi(params.get("count")));
```

```bash
$ cmake --build build
# 1 error remaining
```

## Fix 3: Missing Return

File: src/handler/api.cpp:58
Error: non-void function does not return a value

```cpp
std::optional<User> getUser(const std::string& id) {
    if (id.empty()) {
        return std::nullopt;
    }
    auto user = findUser(id);
    // Added missing return
    return user;
}
```

```bash
$ cmake --build build
# Build successful!
```

## Final Verification

```bash
$ ctest --test-dir build --output-on-failure
Test project build
    1/5 Test #1: unit_tests ........   Passed    0.02 sec
    2/5 Test #2: integration_tests    Passed    0.15 sec
All tests passed.
```

## Summary

| Metric | Count |
|--------|-------|
| Build errors fixed | 3 |
| Linker errors fixed | 0 |
| Files modified | 2 |
| Remaining issues | 0 |

Build Status: PASS: SUCCESS
```

## 常見修復的錯誤

| 錯誤 | 典型修復方式 |
|-------|-------------|
| `undeclared identifier` | 新增 `#include` 或修正拼字錯誤 |
| `no matching function` | 修正引數型別或新增多載 |
| `undefined reference` | 連結函式庫或新增實作 |
| `multiple definition` | 使用 `inline` 或移至 .cpp |
| `incomplete type` | 以 `#include` 取代前向宣告 |
| `no member named X` | 修正成員名稱或 include |
| `cannot convert X to Y` | 新增適當的型別轉換 |
| `CMake Error` | 修正 CMakeLists.txt 設定 |

## 修復策略

1. **先修編譯錯誤** — 程式碼必須能夠編譯
2. **再修 Linker 錯誤** — 解決未定義參考
3. **最後修警告** — 以 `-Wall -Wextra` 修復
4. **一次修一個** — 驗證每次變更
5. **最小幅度變更** — 不重構，只修復

## 停止條件

Agent 將在以下情況停止並報告：
- 同一錯誤在 3 次嘗試後仍持續
- 修復引入了更多錯誤
- 需要進行架構層面的變更
- 缺少外部依賴

## 相關指令

- `/cpp-test` — 建置成功後執行測試
- `/cpp-review` — 審查程式碼品質
- `/verify` — 完整驗證循環

## 相關資源

- Agent：`agents/cpp-build-resolver.md`
- Skill：`skills/cpp-coding-standards/`

---
description: 為 C++ 強制執行 TDD 工作流程。先編寫 GoogleTest 測試，再實作。使用 gcov/lcov 驗證覆蓋率。
---

# C++ TDD 指令

此指令使用 CMake/CTest 搭配 GoogleTest/GoogleMock，為 C++ 程式碼強制執行測試驅動開發方法論。

## 此指令的功能

1. **定義介面**：先建立類別/函式的骨架簽名
2. **編寫測試**：建立完整的 GoogleTest 測試案例（RED）
3. **執行測試**：確認測試因正確原因而失敗
4. **實作程式碼**：編寫通過測試所需的最少程式碼（GREEN）
5. **重構**：在測試維持通過的情況下改善程式碼
6. **檢查覆蓋率**：確保覆蓋率達 80% 以上

## 使用時機

在以下情況使用 `/cpp-test`：
- 實作新的 C++ 函式或類別
- 為現有程式碼補充測試覆蓋率
- 修復 bug（先撰寫失敗的測試）
- 建置關鍵業務邏輯
- 學習 C++ 中的 TDD 工作流程

## TDD 循環

```
RED     → 撰寫失敗的 GoogleTest 測試
GREEN   → 實作通過測試所需的最少程式碼
REFACTOR → 改善程式碼，測試維持通過
REPEAT  → 下一個測試案例
```

## 範例 Session

````
User: /cpp-test I need a function to validate email addresses

Agent:
# TDD Session: Email Validator

## Step 1: Define Interface

```cpp
// validator/email.hpp
#pragma once
#include <string>
#include <expected>

enum class EmailError {
    Empty,
    InvalidFormat
};

std::expected<void, EmailError> validate_email(const std::string& email);
```

## Step 2: Write Tests (RED)

```cpp
// validator/email_test.cpp
#include <gtest/gtest.h>
#include "email.hpp"

TEST(ValidateEmail, AcceptsSimpleEmail) {
    auto result = validate_email("user@example.com");
    EXPECT_TRUE(result.has_value());
}

TEST(ValidateEmail, AcceptsSubdomain) {
    EXPECT_TRUE(validate_email("user@mail.example.com").has_value());
}

TEST(ValidateEmail, AcceptsPlus) {
    EXPECT_TRUE(validate_email("user+tag@example.com").has_value());
}

TEST(ValidateEmail, RejectsEmpty) {
    auto result = validate_email("");
    ASSERT_FALSE(result.has_value());
    EXPECT_EQ(result.error(), EmailError::Empty);
}

TEST(ValidateEmail, RejectsNoAtSign) {
    EXPECT_FALSE(validate_email("userexample.com").has_value());
}

TEST(ValidateEmail, RejectsNoDomain) {
    EXPECT_FALSE(validate_email("user@").has_value());
}

TEST(ValidateEmail, RejectsNoLocalPart) {
    EXPECT_FALSE(validate_email("@example.com").has_value());
}
```

## Step 3: Run Tests - Verify FAIL

```bash
$ cmake --build build && ctest --test-dir build --output-on-failure

1/1 Test #1: email_validator_test .....***Failed
    --- undefined reference to `validate_email`

FAIL
```

✓ Tests fail as expected (unimplemented).

## Step 4: Implement Minimal Code (GREEN)

```cpp
// validator/email.cpp
#include "email.hpp"
#include <regex>

std::expected<void, EmailError> validate_email(const std::string& email) {
    if (email.empty()) {
        return std::unexpected(EmailError::Empty);
    }
    static const std::regex pattern(R"([a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,})");
    if (!std::regex_match(email, pattern)) {
        return std::unexpected(EmailError::InvalidFormat);
    }
    return {};
}
```

## Step 5: Run Tests - Verify PASS

```bash
$ cmake --build build && ctest --test-dir build --output-on-failure

1/1 Test #1: email_validator_test .....   Passed    0.01 sec

100% tests passed.
```

✓ All tests passing!

## Step 6: Check Coverage

```bash
$ cmake -DCMAKE_CXX_FLAGS="--coverage" -B build && cmake --build build
$ ctest --test-dir build
$ lcov --capture --directory build --output-file coverage.info
$ lcov --list coverage.info

validator/email.cpp     | 100%
```

✓ Coverage: 100%

## TDD Complete!
````

## 測試模式

### 基本測試
```cpp
TEST(SuiteName, TestName) {
    EXPECT_EQ(add(2, 3), 5);
    EXPECT_NE(result, nullptr);
    EXPECT_TRUE(is_valid);
    EXPECT_THROW(func(), std::invalid_argument);
}
```

### Fixtures
```cpp
class DatabaseTest : public ::testing::Test {
protected:
    void SetUp() override { db_ = create_test_db(); }
    void TearDown() override { db_.reset(); }
    std::unique_ptr<Database> db_;
};

TEST_F(DatabaseTest, InsertsRecord) {
    db_->insert("key", "value");
    EXPECT_EQ(db_->get("key"), "value");
}
```

### 參數化測試
```cpp
class PrimeTest : public ::testing::TestWithParam<std::pair<int, bool>> {};

TEST_P(PrimeTest, ChecksPrimality) {
    auto [input, expected] = GetParam();
    EXPECT_EQ(is_prime(input), expected);
}

INSTANTIATE_TEST_SUITE_P(Primes, PrimeTest, ::testing::Values(
    std::make_pair(2, true),
    std::make_pair(4, false),
    std::make_pair(7, true)
));
```

## 覆蓋率指令

```bash
# 帶覆蓋率建置
cmake -DCMAKE_CXX_FLAGS="--coverage" -DCMAKE_EXE_LINKER_FLAGS="--coverage" -B build

# 執行測試
cmake --build build && ctest --test-dir build

# 產生覆蓋率報告
lcov --capture --directory build --output-file coverage.info
lcov --remove coverage.info '/usr/*' --output-file coverage.info
genhtml coverage.info --output-directory coverage_html
```

## 覆蓋率目標

| 程式碼類型 | 目標 |
|-----------|--------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 自動產生的程式碼 | 排除 |

## TDD 最佳實踐

**應該：**
- 在任何實作之前先撰寫測試
- 每次變更後執行測試
- 適時使用 `EXPECT_*`（繼續執行）而非 `ASSERT_*`（停止執行）
- 測試行為而非實作細節
- 包含邊緣案例（空值、null、最大值、邊界條件）

**不應該：**
- 在測試之前撰寫實作
- 跳過 RED 階段
- 直接測試私有方法（透過公開 API 測試）
- 在測試中使用 `sleep`
- 忽略不穩定的測試

## 相關指令

- `/cpp-build` — 修復建置錯誤
- `/cpp-review` — 實作後審查程式碼
- `/verify` — 執行完整驗證循環

## 相關資源

- Skill：`skills/cpp-testing/`
- Skill：`skills/tdd-workflow/`

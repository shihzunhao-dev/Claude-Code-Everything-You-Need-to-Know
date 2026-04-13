---
description: 強制執行 Kotlin 的 TDD 工作流程。先用 Kotest 撰寫測試，再實作。以 Kover 驗證 80%+ 覆蓋率。
---

# Kotlin TDD 指令

此指令強制執行 Kotlin 程式碼的測試驅動開發方法論，使用 Kotest、MockK 與 Kover。

## 指令功能說明

1. **定義型別/介面**：先建立函式簽章的骨架
2. **撰寫 Kotest 測試**：建立完整的測試規格（RED）
3. **執行測試**：確認測試因正確原因而失敗
4. **實作程式碼**：撰寫最小化程式碼以通過測試（GREEN）
5. **重構**：在測試保持綠燈的情況下改善程式碼
6. **檢查覆蓋率**：以 Kover 確保 80%+ 的覆蓋率

## 使用時機

在以下情況使用 `/kotlin-test`：
- 實作新的 Kotlin 函式或類別
- 為現有 Kotlin 程式碼新增測試覆蓋率
- 修復 bug（先撰寫失敗測試）
- 建置關鍵業務邏輯
- 學習 Kotlin 的 TDD 工作流程

## TDD 循環

```
RED     -> 撰寫失敗的 Kotest 測試
GREEN   -> 實作最小化程式碼以通過測試
REFACTOR -> 改善程式碼，測試保持綠燈
REPEAT  -> 進行下一個測試案例
```

## 範例 Session

````text
User: /kotlin-test I need a function to validate user registration requests

Agent:
# TDD Session: Registration Validator

## Step 1: Define Interface

```kotlin
// validator/RegistrationValidator.kt
package com.example.validator

data class RegistrationRequest(
    val name: String,
    val email: String,
    val password: String,
)

sealed class ValidationResult {
    data object Valid : ValidationResult()
    data class Invalid(val errors: List<String>) : ValidationResult()
}

fun validateRegistration(request: RegistrationRequest): ValidationResult {
    TODO("not implemented")
}
```

## Step 2: Write Kotest Tests (RED)

```kotlin
// validator/RegistrationValidatorTest.kt
package com.example.validator

import io.kotest.core.spec.style.FunSpec
import io.kotest.matchers.shouldBe
import io.kotest.matchers.types.shouldBeInstanceOf

class RegistrationValidatorTest : FunSpec({
    test("valid registration returns Valid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "alice@example.com",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        result.shouldBeInstanceOf<ValidationResult.Valid>()
    }

    test("blank name returns Invalid") {
        val request = RegistrationRequest(
            name = "",
            email = "alice@example.com",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Name is required")
    }

    test("invalid email returns Invalid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "not-an-email",
            password = "SecureP@ss1",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Invalid email format")
    }

    test("short password returns Invalid") {
        val request = RegistrationRequest(
            name = "Alice",
            email = "alice@example.com",
            password = "short",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors shouldBe listOf("Password must be at least 8 characters")
    }

    test("multiple errors returns all errors") {
        val request = RegistrationRequest(
            name = "",
            email = "bad",
            password = "short",
        )

        val result = validateRegistration(request)

        val invalid = result.shouldBeInstanceOf<ValidationResult.Invalid>()
        invalid.errors.size shouldBe 3
    }
})
```

## Step 3: Run Tests - Verify FAIL

```bash
$ ./gradlew test

RegistrationValidatorTest > valid registration returns Valid FAILED
  kotlin.NotImplementedError: An operation is not implemented

FAILED (5 tests, 0 passed, 5 failed)
```

✓ Tests fail as expected (NotImplementedError).

## Step 4: Implement Minimal Code (GREEN)

```kotlin
// validator/RegistrationValidator.kt
package com.example.validator

private val EMAIL_REGEX = Regex("^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}$")
private const val MIN_PASSWORD_LENGTH = 8

fun validateRegistration(request: RegistrationRequest): ValidationResult {
    val errors = buildList {
        if (request.name.isBlank()) add("Name is required")
        if (!EMAIL_REGEX.matches(request.email)) add("Invalid email format")
        if (request.password.length < MIN_PASSWORD_LENGTH) add("Password must be at least $MIN_PASSWORD_LENGTH characters")
    }

    return if (errors.isEmpty()) ValidationResult.Valid
    else ValidationResult.Invalid(errors)
}
```

## Step 5: Run Tests - Verify PASS

```bash
$ ./gradlew test

RegistrationValidatorTest > valid registration returns Valid PASSED
RegistrationValidatorTest > blank name returns Invalid PASSED
RegistrationValidatorTest > invalid email returns Invalid PASSED
RegistrationValidatorTest > short password returns Invalid PASSED
RegistrationValidatorTest > multiple errors returns all errors PASSED

PASSED (5 tests, 5 passed, 0 failed)
```

✓ All tests passing!

## Step 6: Check Coverage

```bash
$ ./gradlew koverHtmlReport

Coverage: 100.0% of statements
```

✓ Coverage: 100%

## TDD Complete!
````

## 測試模式

### StringSpec（最簡單）

```kotlin
class CalculatorTest : StringSpec({
    "add two positive numbers" {
        Calculator.add(2, 3) shouldBe 5
    }
})
```

### BehaviorSpec（BDD）

```kotlin
class OrderServiceTest : BehaviorSpec({
    Given("a valid order") {
        When("placed") {
            Then("should be confirmed") { /* ... */ }
        }
    }
})
```

### 資料驅動測試

```kotlin
class ParserTest : FunSpec({
    context("valid inputs") {
        withData("2026-01-15", "2026-12-31", "2000-01-01") { input ->
            parseDate(input).shouldNotBeNull()
        }
    }
})
```

### Coroutine 測試

```kotlin
class AsyncServiceTest : FunSpec({
    test("concurrent fetch completes") {
        runTest {
            val result = service.fetchAll()
            result.shouldNotBeEmpty()
        }
    }
})
```

## 覆蓋率指令

```bash
# 執行測試並產生覆蓋率報告
./gradlew koverHtmlReport

# 驗證覆蓋率門檻
./gradlew koverVerify

# XML 報告（供 CI 使用）
./gradlew koverXmlReport

# 開啟 HTML 報告
open build/reports/kover/html/index.html

# 執行指定測試類別
./gradlew test --tests "com.example.UserServiceTest"

# 以詳細輸出執行
./gradlew test --info
```

## 覆蓋率目標

| 程式碼類型 | 目標 |
|-----------|--------|
| 關鍵業務邏輯 | 100% |
| 公開 API | 90%+ |
| 一般程式碼 | 80%+ |
| 產生的程式碼 | 排除 |

## TDD 最佳實踐

**應該做：**
- 在任何實作之前先撰寫測試
- 每次變更後執行測試
- 使用 Kotest matchers 撰寫富表達力的斷言
- 對 suspend 函式使用 MockK 的 `coEvery`/`coVerify`
- 測試行為，而非實作細節
- 涵蓋邊界案例（空值、null、最大值）

**不應該做：**
- 在測試之前撰寫實作
- 跳過 RED 階段
- 直接測試私有函式
- 在 coroutine 測試中使用 `Thread.sleep()`
- 忽略不穩定的測試

## 相關指令

- `/kotlin-build` — 修復建置錯誤
- `/kotlin-review` — 實作後審查程式碼
- `/verify` — 執行完整驗證循環

## 相關資源

- Skill：`skills/kotlin-testing/`
- Skill：`skills/tdd-workflow/`

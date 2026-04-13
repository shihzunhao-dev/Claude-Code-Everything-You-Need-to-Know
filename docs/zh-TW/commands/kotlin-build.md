---
description: 以漸進式方式修復 Kotlin/Gradle 建置錯誤、編譯器警告與相依套件問題。呼叫 kotlin-build-resolver agent 進行最小化、精準的修復。
---

# Kotlin 建置與修復

此指令呼叫 **kotlin-build-resolver** agent，以最小化變更漸進式修復 Kotlin 建置錯誤。

## 指令功能說明

1. **執行診斷**：執行 `./gradlew build`、`detekt`、`ktlintCheck`
2. **解析錯誤**：依檔案分組並按嚴重程度排序
3. **漸進式修復**：一次修復一個錯誤
4. **驗證每次修復**：每次變更後重新執行建置
5. **回報摘要**：顯示已修復的項目與尚未解決的問題

## 使用時機

在以下情況使用 `/kotlin-build`：
- `./gradlew build` 因錯誤失敗
- Kotlin 編譯器回報錯誤
- `./gradlew detekt` 回報違規
- Gradle 相依套件解析失敗
- 拉取更新後建置中斷

## 執行的診斷指令

```bash
# 主要建置檢查
./gradlew build 2>&1

# 靜態分析
./gradlew detekt 2>&1 || echo "detekt not configured"
./gradlew ktlintCheck 2>&1 || echo "ktlint not configured"

# 相依套件問題
./gradlew dependencies --configuration runtimeClasspath 2>&1 | head -100

# 當快取或相依套件 metadata 有疑慮時，選擇性進行深度重新整理
./gradlew build --refresh-dependencies
```

## 範例 Session

````text
User: /kotlin-build

Agent:
# Kotlin Build Resolution

## Initial Diagnostics

```bash
$ ./gradlew build
e: src/main/kotlin/com/example/service/UserService.kt:25:15 Unresolved reference: UserRepository
e: src/main/kotlin/com/example/routes/UserRoutes.kt:42:9 Type mismatch: inferred type is String but Int was expected
e: src/main/kotlin/com/example/routes/UserRoutes.kt:58:5 'when' expression must be exhaustive
```

Errors found: 3

## Fix 1: Unresolved Reference

File: src/main/kotlin/com/example/service/UserService.kt:25
Error: Unresolved reference: UserRepository
Cause: Missing import

```kotlin
// Added import
import com.example.repository.UserRepository
```

```bash
$ ./gradlew build
# 2 errors remaining
```

## Fix 2: Type Mismatch

File: src/main/kotlin/com/example/routes/UserRoutes.kt:42
Error: Type mismatch: inferred type is String but Int was expected

```kotlin
// Changed
val count = call.parameters["count"]
// To
val count = call.parameters["count"]?.toIntOrNull()
    ?: return@get call.respond(HttpStatusCode.BadRequest, "Invalid count")
```

```bash
$ ./gradlew build
# 1 error remaining
```

## Fix 3: Non-Exhaustive When

File: src/main/kotlin/com/example/routes/UserRoutes.kt:58
Error: 'when' expression must be exhaustive

```kotlin
// Added missing branch
when (user.role) {
    Role.ADMIN -> handleAdmin(user)
    Role.USER -> handleUser(user)
    Role.MODERATOR -> handleModerator(user) // Added
}
```

```bash
$ ./gradlew build
# Build successful!
```

## Final Verification

```bash
$ ./gradlew detekt
# No issues

$ ./gradlew test
# All tests passed
```

## Summary

| Metric | Count |
|--------|-------|
| Build errors fixed | 3 |
| Detekt issues fixed | 0 |
| Files modified | 2 |
| Remaining issues | 0 |

Build Status: PASS: SUCCESS
````

## 常見錯誤修復

| 錯誤 | 典型修復方式 |
|-------|-------------|
| `Unresolved reference: X` | 新增 import 或相依套件 |
| `Type mismatch` | 修正型別轉換或賦值 |
| `'when' must be exhaustive` | 新增缺少的 sealed class 分支 |
| `Suspend function can only be called from coroutine` | 新增 `suspend` 修飾詞 |
| `Smart cast impossible` | 使用本地 `val` 或 `let` |
| `None of the following candidates is applicable` | 修正引數型別 |
| `Could not resolve dependency` | 修正版本或新增 repository |

## 修復策略

1. **優先修復建置錯誤** — 程式碼必須能夠編譯
2. **其次修復 Detekt 違規** — 修復程式碼品質問題
3. **再次修復 ktlint 警告** — 修復格式問題
4. **一次一個修復** — 驗證每次變更
5. **最小化變更** — 不重構，只修復

## 停止條件

agent 在以下情況會停止並回報：
- 同一錯誤在 3 次嘗試後仍然存在
- 修復引入更多錯誤
- 需要架構層級的變更
- 缺少外部相依套件

## 相關指令

- `/kotlin-test` — 建置成功後執行測試
- `/kotlin-review` — 審查程式碼品質
- `/verify` — 完整驗證循環

## 相關資源

- Agent：`agents/kotlin-build-resolver.md`
- Skill：`skills/kotlin-patterns/`

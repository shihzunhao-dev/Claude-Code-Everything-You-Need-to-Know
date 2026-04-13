---
name: kotlin-patterns
description: 慣用的 Kotlin 模式、最佳實踐和慣例，用於使用 coroutine、null 安全和 DSL builder 建立健壯、高效且可維護的 Kotlin 應用程式。
origin: ECC
---

# Kotlin 開發模式

用於建立健壯、高效且可維護應用程式的慣用 Kotlin 模式和最佳實踐。

## 使用時機

- 撰寫新的 Kotlin 程式碼
- 審查 Kotlin 程式碼
- 重構現有 Kotlin 程式碼
- 設計 Kotlin 模組或程式庫
- 設定 Gradle Kotlin DSL 建置

## 如何運作

此 skill 跨七個關鍵領域強制執行慣用的 Kotlin 慣例：使用型別系統和 safe-call 運算子的 null 安全、透過 `val` 和資料類別上的 `copy()` 實現不可變性、使用 sealed class 和 interface 進行窮舉型別階層、使用 coroutine 和 `Flow` 的結構化並發、使用 extension function 在不繼承的情況下添加行為、使用 `@DslMarker` 和 lambda receiver 的型別安全 DSL builder，以及用於建置設定的 Gradle Kotlin DSL。

## 範例

**使用 Elvis 運算子的 null 安全：**
```kotlin
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}
```

**使用 sealed class 進行窮舉結果：**
```kotlin
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}
```

**使用 async/await 的結構化並發：**
```kotlin
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val user = async { userService.getUser(userId) }
        val posts = async { postService.getUserPosts(userId) }
        UserProfile(user = user.await(), posts = posts.await())
    }
```

## 核心原則

### 1. Null 安全

Kotlin 的型別系統區分可空和非可空型別。完全利用它。

```kotlin
// 好：預設使用非可空型別
fun getUser(id: String): User {
    return userRepository.findById(id)
        ?: throw UserNotFoundException("User $id not found")
}

// 好：safe call 和 Elvis 運算子
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user?.email ?: "unknown@example.com"
}

// 壞：強制解包可空型別
fun getUserEmail(userId: String): String {
    val user = userRepository.findById(userId)
    return user!!.email // 如果為 null 則拋出 NPE
}
```

### 2. 預設不可變性

偏好 `val` 而非 `var`，偏好不可變集合而非可變集合。

```kotlin
// 好：不可變資料
data class User(
    val id: String,
    val name: String,
    val email: String,
)

// 好：使用 copy() 轉換
fun updateEmail(user: User, newEmail: String): User =
    user.copy(email = newEmail)

// 好：不可變集合
val users: List<User> = listOf(user1, user2)
val filtered = users.filter { it.email.isNotBlank() }

// 壞：可變狀態
var currentUser: User? = null // 避免可變全域狀態
val mutableUsers = mutableListOf<User>() // 除非真正需要否則避免
```

### 3. 運算式主體和單運算式函式

使用運算式主體撰寫簡潔、可讀的函式。

```kotlin
// 好：運算式主體
fun isAdult(age: Int): Boolean = age >= 18

fun formatFullName(first: String, last: String): String =
    "$first $last".trim()

fun User.displayName(): String =
    name.ifBlank { email.substringBefore('@') }

// 好：When 作為運算式
fun statusMessage(code: Int): String = when (code) {
    200 -> "OK"
    404 -> "Not Found"
    500 -> "Internal Server Error"
    else -> "Unknown status: $code"
}

// 壞：不必要的區塊主體
fun isAdult(age: Int): Boolean {
    return age >= 18
}
```

### 4. 值物件使用 Data Class

對主要用於儲存資料的型別使用 data class。

```kotlin
// 好：帶有 copy、equals、hashCode、toString 的 data class
data class CreateUserRequest(
    val name: String,
    val email: String,
    val role: Role = Role.USER,
)

// 好：用於型別安全的 value class（執行期零開銷）
@JvmInline
value class UserId(val value: String) {
    init {
        require(value.isNotBlank()) { "UserId cannot be blank" }
    }
}

@JvmInline
value class Email(val value: String) {
    init {
        require('@' in value) { "Invalid email: $value" }
    }
}

fun getUser(id: UserId): User = userRepository.findById(id)
```

## Sealed Class 和 Interface

### 建模受限階層

```kotlin
// 好：Sealed class 用於窮舉 when
sealed class Result<out T> {
    data class Success<T>(val data: T) : Result<T>()
    data class Failure(val error: AppError) : Result<Nothing>()
    data object Loading : Result<Nothing>()
}

fun <T> Result<T>.getOrNull(): T? = when (this) {
    is Result.Success -> data
    is Result.Failure -> null
    is Result.Loading -> null
}

fun <T> Result<T>.getOrThrow(): T = when (this) {
    is Result.Success -> data
    is Result.Failure -> throw error.toException()
    is Result.Loading -> throw IllegalStateException("Still loading")
}
```

### Sealed Interface 用於 API 回應

```kotlin
sealed interface ApiError {
    val message: String

    data class NotFound(override val message: String) : ApiError
    data class Unauthorized(override val message: String) : ApiError
    data class Validation(
        override val message: String,
        val field: String,
    ) : ApiError
    data class Internal(
        override val message: String,
        val cause: Throwable? = null,
    ) : ApiError
}

fun ApiError.toStatusCode(): Int = when (this) {
    is ApiError.NotFound -> 404
    is ApiError.Unauthorized -> 401
    is ApiError.Validation -> 422
    is ApiError.Internal -> 500
}
```

## Scope Function

### 何時使用各種 Scope Function

```kotlin
// let：轉換可空或作用域結果
val length: Int? = name?.let { it.trim().length }

// apply：設定物件（回傳物件）
val user = User().apply {
    name = "Alice"
    email = "alice@example.com"
}

// also：副作用（回傳物件）
val user = createUser(request).also { logger.info("Created user: ${it.id}") }

// run：使用 receiver 執行區塊（回傳結果）
val result = connection.run {
    prepareStatement(sql)
    executeQuery()
}

// with：run 的非 extension 形式
val csv = with(StringBuilder()) {
    appendLine("name,email")
    users.forEach { appendLine("${it.name},${it.email}") }
    toString()
}
```

### 反模式

```kotlin
// 壞：巢狀 scope function
user?.let { u ->
    u.address?.let { addr ->
        addr.city?.let { city ->
            println(city) // 難以閱讀
        }
    }
}

// 好：改用串聯 safe call
val city = user?.address?.city
city?.let { println(it) }
```

## Extension Function

### 在不繼承的情況下新增功能

```kotlin
// 好：領域特定 extension
fun String.toSlug(): String =
    lowercase()
        .replace(Regex("[^a-z0-9\\s-]"), "")
        .replace(Regex("\\s+"), "-")
        .trim('-')

fun Instant.toLocalDate(zone: ZoneId = ZoneId.systemDefault()): LocalDate =
    atZone(zone).toLocalDate()

// 好：集合 extension
fun <T> List<T>.second(): T = this[1]

fun <T> List<T>.secondOrNull(): T? = getOrNull(1)

// 好：作用域 extension（不污染全域命名空間）
class UserService {
    private fun User.isActive(): Boolean =
        status == Status.ACTIVE && lastLogin.isAfter(Instant.now().minus(30, ChronoUnit.DAYS))

    fun getActiveUsers(): List<User> = userRepository.findAll().filter { it.isActive() }
}
```

## Coroutine

### 結構化並發

```kotlin
// 好：使用 coroutineScope 的結構化並發
suspend fun fetchUserWithPosts(userId: String): UserProfile =
    coroutineScope {
        val userDeferred = async { userService.getUser(userId) }
        val postsDeferred = async { postService.getUserPosts(userId) }

        UserProfile(
            user = userDeferred.await(),
            posts = postsDeferred.await(),
        )
    }

// 好：當子任務可以獨立失敗時使用 supervisorScope
suspend fun fetchDashboard(userId: String): Dashboard =
    supervisorScope {
        val user = async { userService.getUser(userId) }
        val notifications = async { notificationService.getRecent(userId) }
        val recommendations = async { recommendationService.getFor(userId) }

        Dashboard(
            user = user.await(),
            notifications = try {
                notifications.await()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                emptyList()
            },
            recommendations = try {
                recommendations.await()
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                emptyList()
            },
        )
    }
```

### Flow 用於響應式串流

```kotlin
// 好：帶有適當錯誤處理的冷 Flow
fun observeUsers(): Flow<List<User>> = flow {
    while (currentCoroutineContext().isActive) {
        val users = userRepository.findAll()
        emit(users)
        delay(5.seconds)
    }
}.catch { e ->
    logger.error("Error observing users", e)
    emit(emptyList())
}

// 好：Flow 運算子
fun searchUsers(query: Flow<String>): Flow<List<User>> =
    query
        .debounce(300.milliseconds)
        .distinctUntilChanged()
        .filter { it.length >= 2 }
        .mapLatest { q -> userRepository.search(q) }
        .catch { emit(emptyList()) }
```

### 取消和清理

```kotlin
// 好：尊重取消
suspend fun processItems(items: List<Item>) {
    items.forEach { item ->
        ensureActive() // 在昂貴的工作前檢查取消
        processItem(item)
    }
}

// 好：使用 try/finally 清理
suspend fun acquireAndProcess() {
    val resource = acquireResource()
    try {
        resource.process()
    } finally {
        withContext(NonCancellable) {
            resource.release() // 即使取消也要釋放
        }
    }
}
```

## 委派

### 屬性委派

```kotlin
// 惰性初始化
val expensiveData: List<User> by lazy {
    userRepository.findAll()
}

// 可觀察屬性
var name: String by Delegates.observable("initial") { _, old, new ->
    logger.info("Name changed from '$old' to '$new'")
}

// Map 支援的屬性
class Config(private val map: Map<String, Any?>) {
    val host: String by map
    val port: Int by map
    val debug: Boolean by map
}

val config = Config(mapOf("host" to "localhost", "port" to 8080, "debug" to true))
```

### Interface 委派

```kotlin
// 好：委派 interface 實作
class LoggingUserRepository(
    private val delegate: UserRepository,
    private val logger: Logger,
) : UserRepository by delegate {
    // 只覆寫需要新增 logging 的方法
    override suspend fun findById(id: String): User? {
        logger.info("Finding user by id: $id")
        return delegate.findById(id).also {
            logger.info("Found user: ${it?.name ?: "null"}")
        }
    }
}
```

## DSL Builder

### 型別安全 Builder

```kotlin
// 好：使用 @DslMarker 的 DSL
@DslMarker
annotation class HtmlDsl

@HtmlDsl
class HTML {
    private val children = mutableListOf<Element>()

    fun head(init: Head.() -> Unit) {
        children += Head().apply(init)
    }

    fun body(init: Body.() -> Unit) {
        children += Body().apply(init)
    }

    override fun toString(): String = children.joinToString("\n")
}

fun html(init: HTML.() -> Unit): HTML = HTML().apply(init)

// 用法
val page = html {
    head { title("My Page") }
    body {
        h1("Welcome")
        p("Hello, World!")
    }
}
```

### 設定 DSL

```kotlin
data class ServerConfig(
    val host: String = "0.0.0.0",
    val port: Int = 8080,
    val ssl: SslConfig? = null,
    val database: DatabaseConfig? = null,
)

data class SslConfig(val certPath: String, val keyPath: String)
data class DatabaseConfig(val url: String, val maxPoolSize: Int = 10)

class ServerConfigBuilder {
    var host: String = "0.0.0.0"
    var port: Int = 8080
    private var ssl: SslConfig? = null
    private var database: DatabaseConfig? = null

    fun ssl(certPath: String, keyPath: String) {
        ssl = SslConfig(certPath, keyPath)
    }

    fun database(url: String, maxPoolSize: Int = 10) {
        database = DatabaseConfig(url, maxPoolSize)
    }

    fun build(): ServerConfig = ServerConfig(host, port, ssl, database)
}

fun serverConfig(init: ServerConfigBuilder.() -> Unit): ServerConfig =
    ServerConfigBuilder().apply(init).build()

// 用法
val config = serverConfig {
    host = "0.0.0.0"
    port = 443
    ssl("/certs/cert.pem", "/certs/key.pem")
    database("jdbc:postgresql://localhost:5432/mydb", maxPoolSize = 20)
}
```

## Sequence 用於惰性求值

```kotlin
// 好：對多步驟操作的大型集合使用 sequence
val result = users.asSequence()
    .filter { it.isActive }
    .map { it.email }
    .filter { it.endsWith("@company.com") }
    .take(10)
    .toList()

// 好：產生無限 sequence
val fibonacci: Sequence<Long> = sequence {
    var a = 0L
    var b = 1L
    while (true) {
        yield(a)
        val next = a + b
        a = b
        b = next
    }
}

val first20 = fibonacci.take(20).toList()
```

## Gradle Kotlin DSL

### build.gradle.kts 設定

```kotlin
// 查看最新版本：https://kotlinlang.org/docs/releases.html
plugins {
    kotlin("jvm") version "2.3.10"
    kotlin("plugin.serialization") version "2.3.10"
    id("io.ktor.plugin") version "3.4.0"
    id("org.jetbrains.kotlinx.kover") version "0.9.7"
    id("io.gitlab.arturbosch.detekt") version "1.23.8"
}

group = "com.example"
version = "1.0.0"

kotlin {
    jvmToolchain(21)
}

dependencies {
    // Ktor
    implementation("io.ktor:ktor-server-core:3.4.0")
    implementation("io.ktor:ktor-server-netty:3.4.0")
    implementation("io.ktor:ktor-server-content-negotiation:3.4.0")
    implementation("io.ktor:ktor-serialization-kotlinx-json:3.4.0")

    // Exposed
    implementation("org.jetbrains.exposed:exposed-core:1.0.0")
    implementation("org.jetbrains.exposed:exposed-dao:1.0.0")
    implementation("org.jetbrains.exposed:exposed-jdbc:1.0.0")
    implementation("org.jetbrains.exposed:exposed-kotlin-datetime:1.0.0")

    // Koin
    implementation("io.insert-koin:koin-ktor:4.2.0")

    // Coroutines
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")

    // Testing
    testImplementation("io.kotest:kotest-runner-junit5:6.1.4")
    testImplementation("io.kotest:kotest-assertions-core:6.1.4")
    testImplementation("io.kotest:kotest-property:6.1.4")
    testImplementation("io.mockk:mockk:1.14.9")
    testImplementation("io.ktor:ktor-server-test-host:3.4.0")
    testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.10.2")
}

tasks.withType<Test> {
    useJUnitPlatform()
}

detekt {
    config.setFrom(files("config/detekt/detekt.yml"))
    buildUponDefaultConfig = true
}
```

## 錯誤處理模式

### 領域操作使用 Result 型別

```kotlin
// 好：使用 Kotlin 的 Result 或自訂 sealed class
suspend fun createUser(request: CreateUserRequest): Result<User> = runCatching {
    require(request.name.isNotBlank()) { "Name cannot be blank" }
    require('@' in request.email) { "Invalid email format" }

    val user = User(
        id = UserId(UUID.randomUUID().toString()),
        name = request.name,
        email = Email(request.email),
    )
    userRepository.save(user)
    user
}

// 好：串聯結果
val displayName = createUser(request)
    .map { it.name }
    .getOrElse { "Unknown" }
```

### require、check、error

```kotlin
// 好：帶有清晰訊息的前置條件
fun withdraw(account: Account, amount: Money): Account {
    require(amount.value > 0) { "Amount must be positive: $amount" }
    check(account.balance >= amount) { "Insufficient balance: ${account.balance} < $amount" }

    return account.copy(balance = account.balance - amount)
}
```

## 集合操作

### 慣用集合處理

```kotlin
// 好：串聯操作
val activeAdminEmails: List<String> = users
    .filter { it.role == Role.ADMIN && it.isActive }
    .sortedBy { it.name }
    .map { it.email }

// 好：分組和聚合
val usersByRole: Map<Role, List<User>> = users.groupBy { it.role }

val oldestByRole: Map<Role, User?> = users.groupBy { it.role }
    .mapValues { (_, users) -> users.minByOrNull { it.createdAt } }

// 好：associate 用於建立 map
val usersById: Map<UserId, User> = users.associateBy { it.id }

// 好：partition 用於分割
val (active, inactive) = users.partition { it.isActive }
```

## 快速參考：Kotlin 慣用語

| 慣用語 | 描述 |
|-------|-------------|
| `val` 優於 `var` | 偏好不可變變數 |
| `data class` | 用於帶有 equals/hashCode/copy 的值物件 |
| `sealed class/interface` | 用於受限型別階層 |
| `value class` | 用於零開銷的型別安全包裝器 |
| 運算式 `when` | 窮舉模式匹配 |
| Safe call `?.` | Null 安全成員存取 |
| Elvis `?:` | 可空型別的預設值 |
| `let`/`apply`/`also`/`run`/`with` | 清晰程式碼的 scope function |
| Extension function | 不繼承地新增行為 |
| `copy()` | data class 的不可變更新 |
| `require`/`check` | 前置條件斷言 |
| Coroutine `async`/`await` | 結構化並發執行 |
| `Flow` | 冷響應式串流 |
| `sequence` | 惰性求值 |
| 委派 `by` | 不繼承地重用實作 |

## 要避免的反模式

```kotlin
// 壞：強制解包可空型別
val name = user!!.name

// 壞：來自 Java 的平台型別洩漏
fun getLength(s: String) = s.length // 安全
fun getLength(s: String?) = s?.length ?: 0 // 處理來自 Java 的 null

// 壞：可變 data class
data class MutableUser(var name: String, var email: String)

// 壞：使用例外進行控制流程
try {
    val user = findUser(id)
} catch (e: NotFoundException) {
    // 不要對預期情況使用例外
}

// 好：使用可空回傳或 Result
val user: User? = findUserOrNull(id)

// 壞：忽略 coroutine scope
GlobalScope.launch { /* 避免 GlobalScope */ }

// 好：使用結構化並發
coroutineScope {
    launch { /* 正確作用域 */ }
}

// 壞：深度巢狀 scope function
user?.let { u ->
    u.address?.let { a ->
        a.city?.let { c -> process(c) }
    }
}

// 好：直接 null 安全串聯
user?.address?.city?.let { process(it) }
```

**記住**：Kotlin 程式碼應該簡潔但可讀。利用型別系統確保安全性，偏好不可變性，並使用 coroutine 進行並發。有疑問時，讓編譯器幫助你。

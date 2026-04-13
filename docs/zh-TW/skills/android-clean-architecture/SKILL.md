---
name: android-clean-architecture
description: Android 和 Kotlin Multiplatform 專案的 Clean Architecture 模式——模組結構、依賴規則、UseCase、Repository 和資料層模式。
origin: ECC
---

# Android Clean Architecture

Android 和 KMP 專案的 Clean Architecture 模式。涵蓋模組邊界、依賴反轉、UseCase/Repository 模式，以及使用 Room、SQLDelight 和 Ktor 的資料層設計。

## 何時啟用

- 組織 Android 或 KMP 專案模組
- 實作 UseCase、Repository 或 DataSource
- 設計層（domain、data、presentation）之間的資料流
- 使用 Koin 或 Hilt 設定依賴注入
- 在分層架構中使用 Room、SQLDelight 或 Ktor

## 模組結構

### 推薦的佈局

```
project/
├── app/                  # Android 入口點、DI 連線、Application class
├── core/                 # 共用工具、基礎 class、錯誤類型
├── domain/               # UseCase、domain 模型、repository 介面（純 Kotlin）
├── data/                 # Repository 實作、DataSource、DB、網路
├── presentation/         # 畫面、ViewModel、UI 模型、導覽
├── design-system/        # 可重用 Compose 組件、主題、排版
└── feature/              # 功能模組（可選，用於較大專案）
    ├── auth/
    ├── settings/
    └── profile/
```

### 依賴規則

```
app → presentation, domain, data, core
presentation → domain, design-system, core
data → domain, core
domain → core (or no dependencies)
core → (nothing)
```

**重要**：`domain` 絕不能依賴 `data`、`presentation` 或任何框架。它只包含純 Kotlin。

## Domain 層

### UseCase 模式

每個 UseCase 代表一個業務操作。使用 `operator fun invoke` 來獲得乾淨的呼叫點：

```kotlin
class GetItemsByCategoryUseCase(
    private val repository: ItemRepository
) {
    suspend operator fun invoke(category: String): Result<List<Item>> {
        return repository.getItemsByCategory(category)
    }
}

// Flow-based UseCase for reactive streams
class ObserveUserProgressUseCase(
    private val repository: UserRepository
) {
    operator fun invoke(userId: String): Flow<UserProgress> {
        return repository.observeProgress(userId)
    }
}
```

### Domain 模型

Domain 模型是純 Kotlin 資料 class——沒有框架注解：

```kotlin
data class Item(
    val id: String,
    val title: String,
    val description: String,
    val tags: List<String>,
    val status: Status,
    val category: String
)

enum class Status { DRAFT, ACTIVE, ARCHIVED }
```

### Repository 介面

在 domain 中定義，在 data 中實作：

```kotlin
interface ItemRepository {
    suspend fun getItemsByCategory(category: String): Result<List<Item>>
    suspend fun saveItem(item: Item): Result<Unit>
    fun observeItems(): Flow<List<Item>>
}
```

## 資料層

### Repository 實作

協調本地和遠端資料來源：

```kotlin
class ItemRepositoryImpl(
    private val localDataSource: ItemLocalDataSource,
    private val remoteDataSource: ItemRemoteDataSource
) : ItemRepository {

    override suspend fun getItemsByCategory(category: String): Result<List<Item>> {
        return runCatching {
            val remote = remoteDataSource.fetchItems(category)
            localDataSource.insertItems(remote.map { it.toEntity() })
            localDataSource.getItemsByCategory(category).map { it.toDomain() }
        }
    }

    override suspend fun saveItem(item: Item): Result<Unit> {
        return runCatching {
            localDataSource.insertItems(listOf(item.toEntity()))
        }
    }

    override fun observeItems(): Flow<List<Item>> {
        return localDataSource.observeAll().map { entities ->
            entities.map { it.toDomain() }
        }
    }
}
```

### Mapper 模式

將 mapper 作為擴展函數保留在資料模型附近：

```kotlin
// In data layer
fun ItemEntity.toDomain() = Item(
    id = id,
    title = title,
    description = description,
    tags = tags.split("|"),
    status = Status.valueOf(status),
    category = category
)

fun ItemDto.toEntity() = ItemEntity(
    id = id,
    title = title,
    description = description,
    tags = tags.joinToString("|"),
    status = status,
    category = category
)
```

### Room 資料庫（Android）

```kotlin
@Entity(tableName = "items")
data class ItemEntity(
    @PrimaryKey val id: String,
    val title: String,
    val description: String,
    val tags: String,
    val status: String,
    val category: String
)

@Dao
interface ItemDao {
    @Query("SELECT * FROM items WHERE category = :category")
    suspend fun getByCategory(category: String): List<ItemEntity>

    @Upsert
    suspend fun upsert(items: List<ItemEntity>)

    @Query("SELECT * FROM items")
    fun observeAll(): Flow<List<ItemEntity>>
}
```

### SQLDelight（KMP）

```sql
-- Item.sq
CREATE TABLE ItemEntity (
    id TEXT NOT NULL PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    tags TEXT NOT NULL,
    status TEXT NOT NULL,
    category TEXT NOT NULL
);

getByCategory:
SELECT * FROM ItemEntity WHERE category = ?;

upsert:
INSERT OR REPLACE INTO ItemEntity (id, title, description, tags, status, category)
VALUES (?, ?, ?, ?, ?, ?);

observeAll:
SELECT * FROM ItemEntity;
```

### Ktor 網路客戶端（KMP）

```kotlin
class ItemRemoteDataSource(private val client: HttpClient) {

    suspend fun fetchItems(category: String): List<ItemDto> {
        return client.get("api/items") {
            parameter("category", category)
        }.body()
    }
}

// HttpClient setup with content negotiation
val httpClient = HttpClient {
    install(ContentNegotiation) { json(Json { ignoreUnknownKeys = true }) }
    install(Logging) { level = LogLevel.HEADERS }
    defaultRequest { url("https://api.example.com/") }
}
```

## 依賴注入

### Koin（KMP 友好）

```kotlin
// Domain module
val domainModule = module {
    factory { GetItemsByCategoryUseCase(get()) }
    factory { ObserveUserProgressUseCase(get()) }
}

// Data module
val dataModule = module {
    single<ItemRepository> { ItemRepositoryImpl(get(), get()) }
    single { ItemLocalDataSource(get()) }
    single { ItemRemoteDataSource(get()) }
}

// Presentation module
val presentationModule = module {
    viewModelOf(::ItemListViewModel)
    viewModelOf(::DashboardViewModel)
}
```

### Hilt（僅限 Android）

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds
    abstract fun bindItemRepository(impl: ItemRepositoryImpl): ItemRepository
}

@HiltViewModel
class ItemListViewModel @Inject constructor(
    private val getItems: GetItemsByCategoryUseCase
) : ViewModel()
```

## 錯誤處理

### Result/Try 模式

使用 `Result<T>` 或自訂密封類型進行錯誤傳播：

```kotlin
sealed interface Try<out T> {
    data class Success<T>(val value: T) : Try<T>
    data class Failure(val error: AppError) : Try<Nothing>
}

sealed interface AppError {
    data class Network(val message: String) : AppError
    data class Database(val message: String) : AppError
    data object Unauthorized : AppError
}

// In ViewModel — map to UI state
viewModelScope.launch {
    when (val result = getItems(category)) {
        is Try.Success -> _state.update { it.copy(items = result.value, isLoading = false) }
        is Try.Failure -> _state.update { it.copy(error = result.error.toMessage(), isLoading = false) }
    }
}
```

## Convention Plugin（Gradle）

對於 KMP 專案，使用 convention plugin 減少建置檔案重複：

```kotlin
// build-logic/src/main/kotlin/kmp-library.gradle.kts
plugins {
    id("org.jetbrains.kotlin.multiplatform")
}

kotlin {
    androidTarget()
    iosX64(); iosArm64(); iosSimulatorArm64()
    sourceSets {
        commonMain.dependencies { /* shared deps */ }
        commonTest.dependencies { implementation(kotlin("test")) }
    }
}
```

在模組中應用：

```kotlin
// domain/build.gradle.kts
plugins { id("kmp-library") }
```

## 應避免的反模式

- 在 `domain` 中匯入 Android 框架 class——保持純 Kotlin
- 向 UI 層暴露資料庫實體或 DTO——始終映射到 domain 模型
- 在 ViewModel 中放置業務邏輯——提取到 UseCase
- 使用 `GlobalScope` 或非結構化協程——使用 `viewModelScope` 或結構化並行
- 臃腫的 repository 實作——分割為聚焦的 DataSource
- 循環模組依賴——如果 A 依賴 B，B 不得依賴 A

## 參考

請見 skill：`compose-multiplatform-patterns`，了解 UI 模式。
請見 skill：`kotlin-coroutines-flows`，了解非同步模式。

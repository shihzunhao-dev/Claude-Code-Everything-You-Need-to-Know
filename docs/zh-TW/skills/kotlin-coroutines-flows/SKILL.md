---
name: kotlin-coroutines-flows
description: Android 和 KMP 的 Kotlin Coroutines 和 Flow 模式 — 結構化並發、Flow 運算子、StateFlow、錯誤處理及測試。
origin: ECC
---

# Kotlin Coroutines 與 Flows

Android 和 Kotlin Multiplatform 專案中結構化並發、Flow 型反應式串流及 coroutine 測試的模式。

## 啟用時機

- 使用 Kotlin coroutine 撰寫非同步程式碼
- 使用 Flow、StateFlow 或 SharedFlow 處理反應式資料
- 處理並發操作（平行載入、debounce、retry）
- 測試 coroutine 和 Flow
- 管理 coroutine scope 和取消

## 結構化並發

### Scope 階層

```
Application
  └── viewModelScope (ViewModel)
        └── coroutineScope { } (結構化子項)
              ├── async { } (並發任務)
              └── async { } (並發任務)
```

務必使用結構化並發 — 絕不使用 `GlobalScope`：

```kotlin
// BAD
GlobalScope.launch { fetchData() }

// GOOD — 受限於 ViewModel 生命週期
viewModelScope.launch { fetchData() }

// GOOD — 受限於 composable 生命週期
LaunchedEffect(key) { fetchData() }
```

### 平行分解

使用 `coroutineScope` + `async` 進行平行工作：

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val items = async { itemRepository.getRecent() }
    val stats = async { statsRepository.getToday() }
    val profile = async { userRepository.getCurrent() }
    Dashboard(
        items = items.await(),
        stats = stats.await(),
        profile = profile.await()
    )
}
```

### SupervisorScope

當子項失敗不應取消同級時使用 `supervisorScope`：

```kotlin
suspend fun syncAll() = supervisorScope {
    launch { syncItems() }       // 這裡失敗不會取消 syncStats
    launch { syncStats() }
    launch { syncSettings() }
}
```

## Flow 模式

### Cold Flow — 單次轉串流

```kotlin
fun observeItems(): Flow<List<Item>> = flow {
    // 每當資料庫變更時重新發送
    itemDao.observeAll()
        .map { entities -> entities.map { it.toDomain() } }
        .collect { emit(it) }
}
```

### StateFlow 用於 UI 狀態

```kotlin
class DashboardViewModel(
    observeProgress: ObserveUserProgressUseCase
) : ViewModel() {
    val progress: StateFlow<UserProgress> = observeProgress()
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),
            initialValue = UserProgress.EMPTY
        )
}
```

`WhileSubscribed(5_000)` 在最後一個訂閱者離開後保持上游活躍 5 秒 — 無需重啟即可存活設定變更。

### 組合多個 Flow

```kotlin
val uiState: StateFlow<HomeState> = combine(
    itemRepository.observeItems(),
    settingsRepository.observeTheme(),
    userRepository.observeProfile()
) { items, theme, profile ->
    HomeState(items = items, theme = theme, profile = profile)
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), HomeState())
```

### Flow 運算子

```kotlin
// Debounce 搜尋輸入
searchQuery
    .debounce(300)
    .distinctUntilChanged()
    .flatMapLatest { query -> repository.search(query) }
    .catch { emit(emptyList()) }
    .collect { results -> _state.update { it.copy(results = results) } }

// 指數退避 retry
fun fetchWithRetry(): Flow<Data> = flow { emit(api.fetch()) }
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) {
            delay(1000L * (1 shl attempt.toInt()))
            true
        } else {
            false
        }
    }
```

### SharedFlow 用於一次性事件

```kotlin
class ItemListViewModel : ViewModel() {
    private val _effects = MutableSharedFlow<Effect>()
    val effects: SharedFlow<Effect> = _effects.asSharedFlow()

    sealed interface Effect {
        data class ShowSnackbar(val message: String) : Effect
        data class NavigateTo(val route: String) : Effect
    }

    private fun deleteItem(id: String) {
        viewModelScope.launch {
            repository.delete(id)
            _effects.emit(Effect.ShowSnackbar("Item deleted"))
        }
    }
}

// 在 Composable 中收集
LaunchedEffect(Unit) {
    viewModel.effects.collect { effect ->
        when (effect) {
            is Effect.ShowSnackbar -> snackbarHostState.showSnackbar(effect.message)
            is Effect.NavigateTo -> navController.navigate(effect.route)
        }
    }
}
```

## Dispatcher

```kotlin
// CPU 密集工作
withContext(Dispatchers.Default) { parseJson(largePayload) }

// IO 密集工作
withContext(Dispatchers.IO) { database.query() }

// 主執行緒（UI）— viewModelScope 的預設
withContext(Dispatchers.Main) { updateUi() }
```

在 KMP 中，使用 `Dispatchers.Default` 和 `Dispatchers.Main`（所有平台都可用）。`Dispatchers.IO` 僅限 JVM/Android — 在其他平台使用 `Dispatchers.Default` 或透過 DI 提供。

## 取消

### 協作式取消

長時間執行的迴圈必須檢查取消：

```kotlin
suspend fun processItems(items: List<Item>) = coroutineScope {
    for (item in items) {
        ensureActive()  // 若已取消則拋出 CancellationException
        process(item)
    }
}
```

### 使用 try/finally 清理

```kotlin
viewModelScope.launch {
    try {
        _state.update { it.copy(isLoading = true) }
        val data = repository.fetch()
        _state.update { it.copy(data = data) }
    } finally {
        _state.update { it.copy(isLoading = false) }  // 即使取消也會執行
    }
}
```

## 測試

### 使用 Turbine 測試 StateFlow

```kotlin
@Test
fun `search updates item list`() = runTest {
    val fakeRepository = FakeItemRepository().apply { emit(testItems) }
    val viewModel = ItemListViewModel(GetItemsUseCase(fakeRepository))

    viewModel.state.test {
        assertEquals(ItemListState(), awaitItem())  // 初始

        viewModel.onSearch("query")
        val loading = awaitItem()
        assertTrue(loading.isLoading)

        val loaded = awaitItem()
        assertFalse(loaded.isLoading)
        assertEquals(1, loaded.items.size)
    }
}
```

### 使用 TestDispatcher 測試

```kotlin
@Test
fun `parallel load completes correctly`() = runTest {
    val viewModel = DashboardViewModel(
        itemRepo = FakeItemRepo(),
        statsRepo = FakeStatsRepo()
    )

    viewModel.load()
    advanceUntilIdle()

    val state = viewModel.state.value
    assertNotNull(state.items)
    assertNotNull(state.stats)
}
```

### 偽造 Flow

```kotlin
class FakeItemRepository : ItemRepository {
    private val _items = MutableStateFlow<List<Item>>(emptyList())

    override fun observeItems(): Flow<List<Item>> = _items

    fun emit(items: List<Item>) { _items.value = items }

    override suspend fun getItemsByCategory(category: String): Result<List<Item>> {
        return Result.success(_items.value.filter { it.category == category })
    }
}
```

## 應避免的反模式

- 使用 `GlobalScope` — 洩漏 coroutine，沒有結構化取消
- 在 `init {}` 中收集 Flow 而沒有 scope — 使用 `viewModelScope.launch`
- 使用帶有可變集合的 `MutableStateFlow` — 務必使用不可變副本：`_state.update { it.copy(list = it.list + newItem) }`
- 捕獲 `CancellationException` — 讓它傳播以正確取消
- 使用 `flowOn(Dispatchers.Main)` 收集 — 收集 dispatcher 是呼叫者的 dispatcher
- 在 `@Composable` 中建立 `Flow` 而沒有 `remember` — 每次重組都會重建 flow

## 參考

參見 skill：`compose-multiplatform-patterns` 了解 UI 消費 Flow。
參見 skill：`android-clean-architecture` 了解 coroutine 在各層的位置。

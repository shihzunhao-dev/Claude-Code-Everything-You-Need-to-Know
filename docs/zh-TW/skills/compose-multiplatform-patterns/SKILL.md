---
name: compose-multiplatform-patterns
description: KMP 專案的 Compose Multiplatform 和 Jetpack Compose 模式——狀態管理、導覽、主題設定、效能和平台特定 UI。
origin: ECC
---

# Compose Multiplatform 模式

使用 Compose Multiplatform 和 Jetpack Compose 在 Android、iOS、桌面和 Web 之間建構共享 UI 的模式。涵蓋狀態管理、導覽、主題設定和效能。

## 何時啟用

- 建構 Compose UI（Jetpack Compose 或 Compose Multiplatform）
- 使用 ViewModel 和 Compose 狀態管理 UI 狀態
- 在 KMP 或 Android 專案中實作導覽
- 設計可重用的 composable 和設計系統
- 最佳化重組和渲染效能

## 狀態管理

### ViewModel + 單一狀態物件

使用單一資料類別表示畫面狀態。以 `StateFlow` 暴露並在 Compose 中收集：

```kotlin
data class ItemListState(
    val items: List<Item> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null,
    val searchQuery: String = ""
)

class ItemListViewModel(
    private val getItems: GetItemsUseCase
) : ViewModel() {
    private val _state = MutableStateFlow(ItemListState())
    val state: StateFlow<ItemListState> = _state.asStateFlow()

    fun onSearch(query: String) {
        _state.update { it.copy(searchQuery = query) }
        loadItems(query)
    }

    private fun loadItems(query: String) {
        viewModelScope.launch {
            _state.update { it.copy(isLoading = true) }
            getItems(query).fold(
                onSuccess = { items -> _state.update { it.copy(items = items, isLoading = false) } },
                onFailure = { e -> _state.update { it.copy(error = e.message, isLoading = false) } }
            )
        }
    }
}
```

### 在 Compose 中收集狀態

```kotlin
@Composable
fun ItemListScreen(viewModel: ItemListViewModel = koinViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    ItemListContent(
        state = state,
        onSearch = viewModel::onSearch
    )
}

@Composable
private fun ItemListContent(
    state: ItemListState,
    onSearch: (String) -> Unit
) {
    // 無狀態 composable——易於預覽和測試
}
```

### Event Sink 模式

對於複雜畫面，使用密封介面表示事件，而非多個回呼 lambda：

```kotlin
sealed interface ItemListEvent {
    data class Search(val query: String) : ItemListEvent
    data class Delete(val itemId: String) : ItemListEvent
    data object Refresh : ItemListEvent
}

// 在 ViewModel 中
fun onEvent(event: ItemListEvent) {
    when (event) {
        is ItemListEvent.Search -> onSearch(event.query)
        is ItemListEvent.Delete -> deleteItem(event.itemId)
        is ItemListEvent.Refresh -> loadItems(_state.value.searchQuery)
    }
}

// 在 Composable 中——單一 lambda 取代多個
ItemListContent(
    state = state,
    onEvent = viewModel::onEvent
)
```

## 導覽

### 型別安全導覽（Compose Navigation 2.8+）

將路由定義為 `@Serializable` 物件：

```kotlin
@Serializable data object HomeRoute
@Serializable data class DetailRoute(val id: String)
@Serializable data object SettingsRoute

@Composable
fun AppNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController, startDestination = HomeRoute) {
        composable<HomeRoute> {
            HomeScreen(onNavigateToDetail = { id -> navController.navigate(DetailRoute(id)) })
        }
        composable<DetailRoute> { backStackEntry ->
            val route = backStackEntry.toRoute<DetailRoute>()
            DetailScreen(id = route.id)
        }
        composable<SettingsRoute> { SettingsScreen() }
    }
}
```

### Dialog 和 Bottom Sheet 導覽

使用 `dialog()` 和疊加層模式，而非命令式 show/hide：

```kotlin
NavHost(navController, startDestination = HomeRoute) {
    composable<HomeRoute> { /* ... */ }
    dialog<ConfirmDeleteRoute> { backStackEntry ->
        val route = backStackEntry.toRoute<ConfirmDeleteRoute>()
        ConfirmDeleteDialog(
            itemId = route.itemId,
            onConfirm = { navController.popBackStack() },
            onDismiss = { navController.popBackStack() }
        )
    }
}
```

## Composable 設計

### 插槽 API

使用插槽參數設計 composable 以提高彈性：

```kotlin
@Composable
fun AppCard(
    modifier: Modifier = Modifier,
    header: @Composable () -> Unit = {},
    content: @Composable ColumnScope.() -> Unit,
    actions: @Composable RowScope.() -> Unit = {}
) {
    Card(modifier = modifier) {
        Column {
            header()
            Column(content = content)
            Row(horizontalArrangement = Arrangement.End, content = actions)
        }
    }
}
```

### Modifier 順序

Modifier 順序很重要——依此序列套用：

```kotlin
Text(
    text = "Hello",
    modifier = Modifier
        .padding(16.dp)          // 1. 版面配置（padding、尺寸）
        .clip(RoundedCornerShape(8.dp))  // 2. 形狀
        .background(Color.White) // 3. 繪製（背景、邊框）
        .clickable { }           // 4. 互動
)
```

## KMP 平台特定 UI

### 平台 Composable 的 expect/actual

```kotlin
// commonMain
@Composable
expect fun PlatformStatusBar(darkIcons: Boolean)

// androidMain
@Composable
actual fun PlatformStatusBar(darkIcons: Boolean) {
    val systemUiController = rememberSystemUiController()
    SideEffect { systemUiController.setStatusBarColor(Color.Transparent, darkIcons) }
}

// iosMain
@Composable
actual fun PlatformStatusBar(darkIcons: Boolean) {
    // iOS 透過 UIKit interop 或 Info.plist 處理此問題
}
```

## 效能

### 可跳過重組的穩定型別

當所有屬性穩定時，將類別標記為 `@Stable` 或 `@Immutable`：

```kotlin
@Immutable
data class ItemUiModel(
    val id: String,
    val title: String,
    val description: String,
    val progress: Float
)
```

### 正確使用 `key()` 和 Lazy 列表

```kotlin
LazyColumn {
    items(
        items = items,
        key = { it.id }  // 穩定的 key 可啟用項目重用和動畫
    ) { item ->
        ItemRow(item = item)
    }
}
```

### 使用 `derivedStateOf` 延遲讀取

```kotlin
val listState = rememberLazyListState()
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 5 }
}
```

### 避免重組時的記憶體配置

```kotlin
// 糟糕——每次重組都建立新 lambda 和列表
items.filter { it.isActive }.forEach { ActiveItem(it, onClick = { handle(it) }) }

// 良好——為每個項目設定 key 使回呼與正確的列表列保持繫結
val activeItems = remember(items) { items.filter { it.isActive } }
activeItems.forEach { item ->
    key(item.id) {
        ActiveItem(item, onClick = { handle(item) })
    }
}
```

## 主題設定

### Material 3 動態主題

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            if (darkTheme) dynamicDarkColorScheme(LocalContext.current)
            else dynamicLightColorScheme(LocalContext.current)
        }
        darkTheme -> darkColorScheme()
        else -> lightColorScheme()
    }

    MaterialTheme(colorScheme = colorScheme, content = content)
}
```

## 應避免的反模式

- 在 ViewModel 中使用 `mutableStateOf`，而 `MutableStateFlow` 搭配 `collectAsStateWithLifecycle` 對生命週期更安全
- 將 `NavController` 深入傳遞到 composable——改傳遞 lambda 回呼
- 在 `@Composable` 函式內執行繁重計算——移到 ViewModel 或 `remember {}`
- 使用 `LaunchedEffect(Unit)` 作為 ViewModel init 的替代——在某些設定中，設定變更時它會重新執行
- 在 composable 參數中建立新物件實例——會導致不必要的重組

## 參考資料

參見 skill：`android-clean-architecture`，了解模組結構和分層。
參見 skill：`kotlin-coroutines-flows`，了解 coroutine 和 Flow 模式。

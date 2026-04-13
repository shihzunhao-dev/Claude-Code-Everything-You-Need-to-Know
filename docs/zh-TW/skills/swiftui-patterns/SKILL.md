---
name: swiftui-patterns
description: SwiftUI 架構模式、使用 @Observable 的狀態管理、view 組合、導覽、效能最佳化，以及現代 iOS/macOS UI 最佳實踐。
---

# SwiftUI 模式

在 Apple 平台上建立宣告式、高效能使用者介面的現代 SwiftUI 模式。涵蓋 Observation 框架、view 組合、型別安全導覽和效能最佳化。

## 啟動時機

- 建立 SwiftUI view 並管理狀態（`@State`、`@Observable`、`@Binding`）
- 使用 `NavigationStack` 設計導覽流程
- 建構 view model 和資料流
- 最佳化清單和複雜版面的渲染效能
- 在 SwiftUI 中使用 environment value 和依賴注入

## 狀態管理

### Property Wrapper 選擇

選擇最簡單的合適 wrapper：

| Wrapper | 使用情況 |
|---------|---------|
| `@State` | View 本地的值類型（開關、表單欄位、sheet 呈現） |
| `@Binding` | 對父層 `@State` 的雙向參照 |
| `@Observable` class + `@State` | 含多個屬性的自有 model |
| `@Observable` class（無 wrapper） | 從父層傳入的唯讀參照 |
| `@Bindable` | 對 `@Observable` 屬性的雙向 binding |
| `@Environment` | 透過 `.environment()` 注入的共享依賴 |

### @Observable ViewModel

使用 `@Observable`（非 `ObservableObject`）——它追蹤屬性層級的變更，SwiftUI 只重新渲染讀取到已變更屬性的 view：

```swift
@Observable
final class ItemListViewModel {
    private(set) var items: [Item] = []
    private(set) var isLoading = false
    var searchText = ""

    private let repository: any ItemRepository

    init(repository: any ItemRepository = DefaultItemRepository()) {
        self.repository = repository
    }

    func load() async {
        isLoading = true
        defer { isLoading = false }
        items = (try? await repository.fetchAll()) ?? []
    }
}
```

### 使用 ViewModel 的 View

```swift
struct ItemListView: View {
    @State private var viewModel: ItemListViewModel

    init(viewModel: ItemListViewModel = ItemListViewModel()) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {
        List(viewModel.items) { item in
            ItemRow(item: item)
        }
        .searchable(text: $viewModel.searchText)
        .overlay { if viewModel.isLoading { ProgressView() } }
        .task { await viewModel.load() }
    }
}
```

### Environment 注入

以 `@Environment` 取代 `@EnvironmentObject`：

```swift
// 注入
ContentView()
    .environment(authManager)

// 使用
struct ProfileView: View {
    @Environment(AuthManager.self) private var auth

    var body: some View {
        Text(auth.currentUser?.name ?? "Guest")
    }
}
```

## View 組合

### 萃取 Subview 以限制失效

將 view 分解為小型、集中的 struct。當狀態變更時，只有讀取到該狀態的 subview 才會重新渲染：

```swift
struct OrderView: View {
    @State private var viewModel = OrderViewModel()

    var body: some View {
        VStack {
            OrderHeader(title: viewModel.title)
            OrderItemList(items: viewModel.items)
            OrderTotal(total: viewModel.total)
        }
    }
}
```

## 導覽

### 型別安全的 NavigationStack

使用 `NavigationStack` 配合 `NavigationPath` 進行程式化、型別安全的路由：

```swift
@Observable
final class Router {
    var path = NavigationPath()

    func navigate(to destination: Destination) {
        path.append(destination)
    }

    func popToRoot() {
        path = NavigationPath()
    }
}

enum Destination: Hashable {
    case detail(Item.ID)
    case settings
    case profile(User.ID)
}
```

## 效能

### 對大型集合使用 Lazy 容器

`LazyVStack` 和 `LazyHStack` 只在可見時才建立 view：

```swift
ScrollView {
    LazyVStack(spacing: 8) {
        ForEach(items) { item in
            ItemRow(item: item)
        }
    }
}
```

### 穩定的識別碼

在 `ForEach` 中始終使用穩定、唯一的 ID——避免使用陣列索引：

```swift
ForEach(items, id: \.stableID) { item in
    ItemRow(item: item)
}
```

### 避免在 body 中執行昂貴工作

- 永不在 `body` 中執行 I/O、網路呼叫或大量計算
- 使用 `.task {}` 進行非同步工作——當 view 消失時自動取消
- 在捲動 view 中謹慎使用 `.shadow()`、`.blur()` 和 `.mask()`——它們觸發螢幕外渲染

## Preview

使用 `#Preview` macro 配合內聯 mock 資料進行快速迭代：

```swift
#Preview("Empty state") {
    ItemListView(viewModel: ItemListViewModel(repository: EmptyMockRepository()))
}

#Preview("Loaded") {
    ItemListView(viewModel: ItemListViewModel(repository: PopulatedMockRepository()))
}
```

## 避免的反模式

- 在新程式碼中使用 `ObservableObject` / `@Published` / `@StateObject` / `@EnvironmentObject`——遷移至 `@Observable`
- 直接在 `body` 或 `init` 中放置非同步工作——使用 `.task {}` 或明確的載入方法
- 在不擁有資料的子 view 中將 view model 建立為 `@State`——從父層傳入
- 使用 `AnyView` 型別消除——偏好 `@ViewBuilder` 或 `Group` 用於條件 view
- 在將資料傳遞至/從 actor 時忽略 `Sendable` 要求

## 參考資料

參見 skill：`swift-actor-persistence` 了解基於 actor 的持久化模式。
參見 skill：`swift-protocol-di-testing` 了解基於 protocol 的 DI 和使用 Swift Testing 的測試。

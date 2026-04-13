---
name: liquid-glass-design
description: iOS 26 Liquid Glass 設計系統 — 具有模糊、反射和互動形變的動態玻璃材質，適用於 SwiftUI、UIKit 和 WidgetKit。
---

# Liquid Glass 設計系統（iOS 26）

實作 Apple Liquid Glass 的模式 — 一種動態材質，模糊其後的內容、反射周圍內容的顏色和光線，並對觸控和指標互動做出反應。涵蓋 SwiftUI、UIKit 和 WidgetKit 整合。

## 啟用時機

- 使用新設計語言建立或更新 iOS 26+ 應用程式
- 實作玻璃風格的按鈕、卡片、工具列或容器
- 建立玻璃元素之間的形變轉場
- 將 Liquid Glass 效果應用到 widget
- 將現有的模糊/材質效果遷移到新的 Liquid Glass API

## 核心模式 — SwiftUI

### 基本玻璃效果

向任何 view 新增 Liquid Glass 的最簡單方式：

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect()  // 預設：常規變體，膠囊形狀
```

### 自訂形狀和色調

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect(.regular.tint(.orange).interactive(), in: .rect(cornerRadius: 16.0))
```

關鍵自訂選項：
- `.regular` — 標準玻璃效果
- `.tint(Color)` — 新增顏色色調以增加突顯度
- `.interactive()` — 對觸控和指標互動做出反應
- 形狀：`.capsule`（預設）、`.rect(cornerRadius:)`、`.circle`

### 玻璃按鈕樣式

```swift
Button("Click Me") { /* action */ }
    .buttonStyle(.glass)

Button("Important") { /* action */ }
    .buttonStyle(.glassProminent)
```

### GlassEffectContainer 用於多個元素

始終用容器包裝多個玻璃 view 以獲得效能和形變：

```swift
GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .frame(width: 80.0, height: 80.0)
            .font(.system(size: 36))
            .glassEffect()

        Image(systemName: "eraser.fill")
            .frame(width: 80.0, height: 80.0)
            .font(.system(size: 36))
            .glassEffect()
    }
}
```

`spacing` 參數控制合併距離 — 越近的元素越會融合其玻璃形狀。

### 聯合玻璃效果

使用 `glassEffectUnion` 將多個 view 組合為單一玻璃形狀：

```swift
@Namespace private var namespace

GlassEffectContainer(spacing: 20.0) {
    HStack(spacing: 20.0) {
        ForEach(symbolSet.indices, id: \.self) { item in
            Image(systemName: symbolSet[item])
                .frame(width: 80.0, height: 80.0)
                .glassEffect()
                .glassEffectUnion(id: item < 2 ? "group1" : "group2", namespace: namespace)
        }
    }
}
```

### 形變轉場

當玻璃元素出現/消失時建立流暢的形變：

```swift
@State private var isExpanded = false
@Namespace private var namespace

GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .frame(width: 80.0, height: 80.0)
            .glassEffect()
            .glassEffectID("pencil", in: namespace)

        if isExpanded {
            Image(systemName: "eraser.fill")
                .frame(width: 80.0, height: 80.0)
                .glassEffect()
                .glassEffectID("eraser", in: namespace)
        }
    }
}

Button("Toggle") {
    withAnimation { isExpanded.toggle() }
}
.buttonStyle(.glass)
```

### 在側邊欄下方延伸水平捲動

要允許水平捲動內容延伸到側邊欄或檢查器下方，確保 `ScrollView` 內容延伸到容器的前緣/後緣。當佈局延伸到邊緣時，系統會自動處理側邊欄下捲動行為 — 不需要額外的 modifier。

## 核心模式 — UIKit

### 基本 UIGlassEffect

```swift
let glassEffect = UIGlassEffect()
glassEffect.tintColor = UIColor.systemBlue.withAlphaComponent(0.3)
glassEffect.isInteractive = true

let visualEffectView = UIVisualEffectView(effect: glassEffect)
visualEffectView.translatesAutoresizingMaskIntoConstraints = false
visualEffectView.layer.cornerRadius = 20
visualEffectView.clipsToBounds = true

view.addSubview(visualEffectView)
NSLayoutConstraint.activate([
    visualEffectView.centerXAnchor.constraint(equalTo: view.centerXAnchor),
    visualEffectView.centerYAnchor.constraint(equalTo: view.centerYAnchor),
    visualEffectView.widthAnchor.constraint(equalToConstant: 200),
    visualEffectView.heightAnchor.constraint(equalToConstant: 120)
])

// 將內容新增到 contentView
let label = UILabel()
label.text = "Liquid Glass"
label.translatesAutoresizingMaskIntoConstraints = false
visualEffectView.contentView.addSubview(label)
NSLayoutConstraint.activate([
    label.centerXAnchor.constraint(equalTo: visualEffectView.contentView.centerXAnchor),
    label.centerYAnchor.constraint(equalTo: visualEffectView.contentView.centerYAnchor)
])
```

### UIGlassContainerEffect 用於多個元素

```swift
let containerEffect = UIGlassContainerEffect()
containerEffect.spacing = 40.0

let containerView = UIVisualEffectView(effect: containerEffect)

let firstGlass = UIVisualEffectView(effect: UIGlassEffect())
let secondGlass = UIVisualEffectView(effect: UIGlassEffect())

containerView.contentView.addSubview(firstGlass)
containerView.contentView.addSubview(secondGlass)
```

### 捲動邊緣效果

```swift
scrollView.topEdgeEffect.style = .automatic
scrollView.bottomEdgeEffect.style = .hard
scrollView.leftEdgeEffect.isHidden = true
```

### 工具列玻璃整合

```swift
let favoriteButton = UIBarButtonItem(image: UIImage(systemName: "heart"), style: .plain, target: self, action: #selector(favoriteAction))
favoriteButton.hidesSharedBackground = true  // 退出共享玻璃背景
```

## 核心模式 — WidgetKit

### 渲染模式偵測

```swift
struct MyWidgetView: View {
    @Environment(\.widgetRenderingMode) var renderingMode

    var body: some View {
        if renderingMode == .accented {
            // 著色模式：白色著色、主題玻璃背景
        } else {
            // 全彩模式：標準外觀
        }
    }
}
```

### 視覺層次的強調群組

```swift
HStack {
    VStack(alignment: .leading) {
        Text("Title")
            .widgetAccentable()  // 強調群組
        Text("Subtitle")
            // 主要群組（預設）
    }
    Image(systemName: "star.fill")
        .widgetAccentable()  // 強調群組
}
```

### 著色模式中的圖片渲染

```swift
Image("myImage")
    .widgetAccentedRenderingMode(.monochrome)
```

### 容器背景

```swift
VStack { /* 內容 */ }
    .containerBackground(for: .widget) {
        Color.blue.opacity(0.2)
    }
```

## 關鍵設計決策

| 決策 | 理由 |
|----------|-----------|
| GlassEffectContainer 包裝 | 效能最佳化，啟用玻璃元素之間的形變 |
| `spacing` 參數 | 控制合併距離 — 微調元素必須多近才能融合 |
| `@Namespace` + `glassEffectID` | 在 view 層次結構變化時啟用流暢的形變轉場 |
| `interactive()` modifier | 觸控/指標反應的明確選擇加入 — 並非所有玻璃都應該回應 |
| UIKit 中的 UIGlassContainerEffect | 與 SwiftUI 相同的容器模式以保持一致性 |
| widget 中的著色渲染模式 | 當使用者選擇著色主螢幕時，系統會應用著色玻璃 |

## 最佳實踐

- **務必使用 GlassEffectContainer**，在對多個同級 view 應用玻璃時 — 它啟用形變並改善渲染效能
- **在**其他外觀 modifier（frame、font、padding）**之後應用 `.glassEffect()`**
- **只在**對使用者互動回應的元素上使用 **`.interactive()`**（按鈕、可切換項目）
- **謹慎選擇容器中的 spacing**，以控制玻璃效果何時合併
- 在變更 view 層次結構時**使用 `withAnimation`** 以啟用流暢的形變轉場
- **跨外觀測試** — 淺色模式、深色模式和著色/色調模式
- **確保無障礙對比度** — 玻璃上的文字必須保持可讀性

## 應避免的反模式

- 使用多個獨立的 `.glassEffect()` view 而沒有 GlassEffectContainer
- 巢狀太多玻璃效果 — 降低效能和視覺清晰度
- 對每個 view 應用玻璃 — 保留給互動元素、工具列和卡片
- 在 UIKit 使用圓角半徑時忘記 `clipsToBounds = true`
- 忽略 widget 中的著色渲染模式 — 破壞著色主螢幕外觀
- 在玻璃後方使用不透明背景 — 使半透明效果失效

## 使用時機

- 具有新 iOS 26 設計的導覽列、工具列和標籤列
- 浮動操作按鈕和卡片風格容器
- 需要視覺深度和觸控反饋的互動控制項
- 應與系統 Liquid Glass 外觀整合的 widget
- 相關 UI 狀態之間的形變轉場

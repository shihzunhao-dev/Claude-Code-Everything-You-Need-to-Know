---
name: swift-concurrency-6-2
description: Swift 6.2 平易近人的並發——預設單執行緒，使用 @concurrent 進行明確的背景卸載，以及用於 main actor 類型的隔離 conformance。
---

# Swift 6.2 平易近人的並發

採用 Swift 6.2 並發模型的模式，程式碼預設在單執行緒執行，並以明確方式引入並發。消除常見的資料競爭錯誤，同時不犧牲效能。

## 啟動時機

- 將 Swift 5.x 或 6.0/6.1 專案遷移至 Swift 6.2
- 解決資料競爭安全的編譯器錯誤
- 設計以 MainActor 為中心的應用程式架構
- 將 CPU 密集工作卸載至背景執行緒
- 在 MainActor 隔離類型上實作 protocol conformance
- 在 Xcode 26 中啟用 Approachable Concurrency 建置設定

## 核心問題：隱式背景卸載

在 Swift 6.1 及更早版本中，非同步函式可能被隱式卸載至背景執行緒，即使在看似安全的程式碼中也會導致資料競爭錯誤：

```swift
// Swift 6.1: ERROR
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        // Error: Sending 'self.photoProcessor' risks causing data races
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

Swift 6.2 修復了這個問題：非同步函式預設留在呼叫 actor 上。

```swift
// Swift 6.2: OK — async 留在 MainActor，無資料競爭
@MainActor
final class StickerModel {
    let photoProcessor = PhotoProcessor()

    func extractSticker(_ item: PhotosPickerItem) async throws -> Sticker? {
        guard let data = try await item.loadTransferable(type: Data.self) else { return nil }
        return await photoProcessor.extractSticker(data: data, with: item.itemIdentifier)
    }
}
```

## 核心模式——隔離 Conformance

MainActor 類型現在可以安全地 conform 到非隔離的 protocol：

```swift
protocol Exportable {
    func export()
}

// Swift 6.2: 含隔離 conformance 的 OK
extension StickerModel: @MainActor Exportable {
    func export() {
        photoProcessor.exportAsPNG()
    }
}
```

## 核心模式——全域和靜態變數

使用 MainActor 保護全域/靜態狀態：

```swift
// Swift 6.1: ERROR
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // Error
}

// 修復：使用 @MainActor 標注
@MainActor
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // OK
}
```

### MainActor 預設推斷模式

Swift 6.2 引入了預設推斷 MainActor 的模式——不需要手動標注：

```swift
// 啟用 MainActor 預設推斷後：
final class StickerLibrary {
    static let shared: StickerLibrary = .init()  // 隱式 @MainActor
}
```

此模式是選擇加入的，建議用於應用程式、script 和其他可執行目標。

## 核心模式——@concurrent 用於背景工作

當你需要真正的並行時，使用 `@concurrent` 明確卸載：

```swift
nonisolated final class PhotoProcessor {
    private var cachedStickers: [String: Sticker] = [:]

    func extractSticker(data: Data, with id: String) async -> Sticker {
        if let sticker = cachedStickers[id] {
            return sticker
        }
        let sticker = await Self.extractSubject(from: data)
        cachedStickers[id] = sticker
        return sticker
    }

    // 將昂貴工作卸載至並發執行緒池
    @concurrent
    static func extractSubject(from data: Data) async -> Sticker { /* ... */ }
}
```

使用 `@concurrent` 的要求：
1. 將包含類型標記為 `nonisolated`
2. 將 `@concurrent` 加至函式
3. 若尚未非同步則加 `async`
4. 在呼叫點加 `await`

## 關鍵設計決策

| 決策 | 原因 |
|------|------|
| 預設單執行緒 | 最自然的程式碼是無資料競爭的；並發是選擇加入的 |
| Async 留在呼叫 actor | 消除導致資料競爭錯誤的隱式卸載 |
| 隔離 conformance | MainActor 類型可在沒有不安全變通方法的情況下 conform 到 protocol |
| `@concurrent` 明確選擇加入 | 背景執行是刻意的效能選擇，而非意外 |
| MainActor 預設推斷 | 減少應用程式目標的樣板 `@MainActor` 標注 |
| 選擇加入採用 | 非破壞性的遷移路徑——逐步啟用功能 |

## 遷移步驟

1. **在 Xcode 中啟用**：建置設定的 Swift Compiler > Concurrency 區段
2. **在 SPM 中啟用**：使用套件清單中的 `SwiftSettings` API
3. **使用遷移工具**：透過 swift.org/migration 自動程式碼變更
4. **從 MainActor 預設開始**：為應用程式目標啟用推斷模式
5. **在需要時加 `@concurrent`**：先分析，再卸載熱點路徑
6. **徹底測試**：資料競爭問題成為編譯時錯誤

## 最佳實踐

- **從 MainActor 開始**——先撰寫單執行緒程式碼，之後再最佳化
- **只對 CPU 密集工作使用 `@concurrent`**——影像處理、壓縮、複雜計算
- **為應用程式目標啟用 MainActor 推斷模式**
- **先分析再卸載**——使用 Instruments 找出真正的瓶頸
- **使用 MainActor 保護全域**——全域/靜態可變狀態需要 actor 隔離
- **使用隔離 conformance**而非 `nonisolated` 變通方法或 `@Sendable` 包裝器

## 避免的反模式

- 對每個非同步函式套用 `@concurrent`（大多數不需要背景執行）
- 使用 `nonisolated` 抑制編譯器錯誤而不理解隔離
- 在 actor 提供相同安全性時保留舊版 `DispatchQueue` 模式
- 假設所有 async 程式碼在背景執行（Swift 6.2 預設：留在呼叫 actor）

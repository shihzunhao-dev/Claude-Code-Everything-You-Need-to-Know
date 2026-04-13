---
name: swift-protocol-di-testing
description: 基於 protocol 的依賴注入，用於可測試的 Swift 程式碼——使用集中的 protocol 和 Swift Testing mock 檔案系統、網路和外部 API。
origin: ECC
---

# Swift 基於 Protocol 的依賴注入測試

透過在小型、集中的 protocol 後面抽象外部依賴（檔案系統、網路、iCloud），使 Swift 程式碼可測試的模式。實現無需 I/O 的確定性測試。

## 啟動時機

- 撰寫存取檔案系統、網路或外部 API 的 Swift 程式碼
- 需要在不觸發真實失敗的情況下測試錯誤處理路徑
- 建構跨環境（應用程式、測試、SwiftUI preview）工作的模組
- 使用 Swift 並發（actor、Sendable）設計可測試架構

## 核心模式

### 1. 定義小型、集中的 Protocol

每個 protocol 只處理一個外部關注點。

```swift
// 檔案系統存取
public protocol FileSystemProviding: Sendable {
    func containerURL(for purpose: Purpose) -> URL?
}

// 檔案讀取/寫入操作
public protocol FileAccessorProviding: Sendable {
    func read(from url: URL) throws -> Data
    func write(_ data: Data, to url: URL) throws
    func fileExists(at url: URL) -> Bool
}
```

### 2. 建立預設（生產）實作

```swift
public struct DefaultFileAccessor: FileAccessorProviding {
    public init() {}

    public func read(from url: URL) throws -> Data {
        try Data(contentsOf: url)
    }

    public func write(_ data: Data, to url: URL) throws {
        try data.write(to: url, options: .atomic)
    }

    public func fileExists(at url: URL) -> Bool {
        FileManager.default.fileExists(atPath: url.path)
    }
}
```

### 3. 建立 Mock 實作用於測試

```swift
public final class MockFileAccessor: FileAccessorProviding, @unchecked Sendable {
    public var files: [URL: Data] = [:]
    public var readError: Error?
    public var writeError: Error?

    public func read(from url: URL) throws -> Data {
        if let error = readError { throw error }
        guard let data = files[url] else {
            throw CocoaError(.fileReadNoSuchFile)
        }
        return data
    }

    public func write(_ data: Data, to url: URL) throws {
        if let error = writeError { throw error }
        files[url] = data
    }

    public func fileExists(at url: URL) -> Bool {
        files[url] != nil
    }
}
```

### 4. 使用預設參數注入依賴

生產程式碼使用預設值；測試注入 mock。

```swift
public actor SyncManager {
    private let fileSystem: FileSystemProviding
    private let fileAccessor: FileAccessorProviding

    public init(
        fileSystem: FileSystemProviding = DefaultFileSystemProvider(),
        fileAccessor: FileAccessorProviding = DefaultFileAccessor()
    ) {
        self.fileSystem = fileSystem
        self.fileAccessor = fileAccessor
    }

    public func sync() async throws {
        guard let containerURL = fileSystem.containerURL(for: .sync) else {
            throw SyncError.containerNotAvailable
        }
        let data = try fileAccessor.read(
            from: containerURL.appendingPathComponent("data.json")
        )
        // 處理資料...
    }
}
```

### 5. 使用 Swift Testing 撰寫測試

```swift
import Testing

@Test("Sync manager handles missing container")
func testMissingContainer() async {
    let mockFileSystem = MockFileSystemProvider(containerURL: nil)
    let manager = SyncManager(fileSystem: mockFileSystem)

    await #expect(throws: SyncError.containerNotAvailable) {
        try await manager.sync()
    }
}

@Test("Sync manager reads data correctly")
func testReadData() async throws {
    let mockFileAccessor = MockFileAccessor()
    mockFileAccessor.files[testURL] = testData

    let manager = SyncManager(fileAccessor: mockFileAccessor)
    let result = try await manager.loadData()

    #expect(result == expectedData)
}
```

## 最佳實踐

- **單一職責**：每個 protocol 應處理一個關注點——不要建立包含許多方法的「神 protocol」
- **Sendable conformance**：當 protocol 跨 actor 邊界使用時需要
- **預設參數**：讓生產程式碼預設使用真實實作；只有測試需要指定 mock
- **錯誤模擬**：設計具有可設定錯誤屬性的 mock 以測試失敗路徑
- **只 mock 邊界**：Mock 外部依賴（檔案系統、網路、API），而非內部類型

## 避免的反模式

- 建立涵蓋所有外部存取的單一大型 protocol
- Mock 沒有外部依賴的內部類型
- 使用 `#if DEBUG` 條件而非適當的依賴注入
- 在與 actor 一起使用時忘記 `Sendable` conformance
- 過度設計：若類型沒有外部依賴，不需要 protocol

## 使用時機

- 任何觸及檔案系統、網路或外部 API 的 Swift 程式碼
- 測試在真實環境中難以觸發的錯誤處理路徑
- 建構需要在應用程式、測試和 SwiftUI preview context 中工作的模組
- 使用 Swift 並發（actor、結構化並發）且需要可測試架構的應用程式

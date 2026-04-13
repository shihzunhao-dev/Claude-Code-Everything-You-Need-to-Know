---
name: swift-actor-persistence
description: 使用 actor 在 Swift 中實現執行緒安全的資料持久化——含檔案備援儲存的記憶體快取，透過設計消除資料競爭。
origin: ECC
---

# Swift Actor 執行緒安全持久化

使用 Swift actor 建立執行緒安全資料持久化層的模式。結合記憶體快取和檔案備援儲存，利用 actor 模型在編譯時消除資料競爭。

## 啟動時機

- 在 Swift 5.5+ 中建立資料持久化層
- 需要對共享可變狀態進行執行緒安全存取
- 想要消除手動同步（鎖、DispatchQueue）
- 建構含本地儲存的離線優先應用程式

## 核心模式

### 基於 Actor 的 Repository

Actor 模型保證序列化存取——無資料競爭，由編譯器強制執行。

```swift
public actor LocalRepository<T: Codable & Identifiable> where T.ID == String {
    private var cache: [String: T] = [:]
    private let fileURL: URL

    public init(directory: URL = .documentsDirectory, filename: String = "data.json") {
        self.fileURL = directory.appendingPathComponent(filename)
        self.cache = Self.loadSynchronously(from: fileURL)
    }

    public func save(_ item: T) throws {
        cache[item.id] = item
        try persistToFile()
    }

    public func delete(_ id: String) throws {
        cache[id] = nil
        try persistToFile()
    }

    public func find(by id: String) -> T? {
        cache[id]
    }

    public func loadAll() -> [T] {
        Array(cache.values)
    }

    private func persistToFile() throws {
        let data = try JSONEncoder().encode(Array(cache.values))
        try data.write(to: fileURL, options: .atomic)
    }

    private static func loadSynchronously(from url: URL) -> [String: T] {
        guard let data = try? Data(contentsOf: url),
              let items = try? JSONDecoder().decode([T].self, from: data) else {
            return [:]
        }
        return Dictionary(uniqueKeysWithValues: items.map { ($0.id, $0) })
    }
}
```

### 使用方式

所有呼叫因 actor 隔離而自動為非同步：

```swift
let repository = LocalRepository<Question>()

// 讀取——從記憶體快取快速 O(1) 查詢
let question = await repository.find(by: "q-001")
let allQuestions = await repository.loadAll()

// 寫入——更新快取並以原子方式持久化至檔案
try await repository.save(newQuestion)
try await repository.delete("q-001")
```

### 結合 @Observable ViewModel

```swift
@Observable
final class QuestionListViewModel {
    private(set) var questions: [Question] = []
    private let repository: LocalRepository<Question>

    init(repository: LocalRepository<Question> = LocalRepository()) {
        self.repository = repository
    }

    func load() async {
        questions = await repository.loadAll()
    }

    func add(_ question: Question) async throws {
        try await repository.save(question)
        questions = await repository.loadAll()
    }
}
```

## 關鍵設計決策

| 決策 | 原因 |
|------|------|
| Actor（非 class + lock） | 編譯器強制的執行緒安全，無手動同步 |
| 記憶體快取 + 檔案持久化 | 從快取快速讀取，持久寫入磁碟 |
| 同步 init 載入 | 避免非同步初始化的複雜性 |
| 以 ID 為鍵的 Dictionary | O(1) 識別碼查詢 |
| 泛型於 `Codable & Identifiable` | 可跨任何 model 類型重用 |
| 原子檔案寫入（`.atomic`） | 防止崩潰時的部分寫入 |

## 最佳實踐

- **使用 `Sendable` 類型**用於跨 actor 邊界的所有資料
- **保持 actor 的公開 API 最小**——只暴露領域操作，不暴露持久化細節
- **使用 `.atomic` 寫入**防止應用程式崩潰時資料損壞
- **在 `init` 中同步載入**——非同步初始化器對於本地檔案增加了最小受益的複雜性
- **結合 `@Observable`** ViewModel 以獲取響應式 UI 更新

## 避免的反模式

- 在新的 Swift 並發程式碼中使用 `DispatchQueue` 或 `NSLock` 而非 actor
- 向外部呼叫者暴露內部 cache Dictionary
- 不驗證就使檔案 URL 可設定
- 忘記所有 actor 方法呼叫都是 `await`——呼叫者必須處理非同步 context
- 使用 `nonisolated` 繞過 actor 隔離（違背目的）

## 使用時機

- iOS/macOS 應用程式中的本地資料儲存（使用者資料、設定、快取內容）
- 稍後同步至伺服器的離線優先架構
- 應用程式多個部分並發存取的任何共享可變狀態
- 以現代 Swift 並發取代舊版基於 `DispatchQueue` 的執行緒安全

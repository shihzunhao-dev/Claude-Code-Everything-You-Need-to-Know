---
name: foundation-models-on-device
description: 適用於 iOS 26 裝置端 LLM 的 Apple FoundationModels 框架。當用戶需要在 iPhone/iPad 上使用本地 AI 推論，而不依賴雲端服務時使用。
origin: ECC
---

# Foundation Models On-Device

## 何時使用

- 在 iOS/iPadOS 26 或以上版本實作裝置端 AI 功能
- 需要離線 AI 推論（無需網路連線）
- 處理隱私敏感資料，不應上傳至雲端
- 需要低延遲的 AI 回應（本地處理）
- 建立使用 Apple Intelligence 的應用程式

## 框架概述

Apple FoundationModels 框架（iOS 26+）提供：
- 裝置端 LLM 推論
- 結構化輸出生成
- 串流回應
- 自定義系統指令

## 基本設定

```swift
import FoundationModels

// 檢查可用性
guard LanguageModelSession.isAvailable else {
    // 處理不支援的裝置
    showUnsupportedMessage()
    return
}
```

## 基本文字生成

```swift
import FoundationModels

func generateText(prompt: String) async throws -> String {
    let session = LanguageModelSession()
    
    let response = try await session.respond(to: prompt)
    return response.content
}

// 使用範例
Task {
    do {
        let result = try await generateText(
            prompt: "用繁體中文解釋什麼是機器學習"
        )
        print(result)
    } catch {
        print("生成失敗：\(error)")
    }
}
```

## 串流回應

```swift
func streamResponse(prompt: String) async throws {
    let session = LanguageModelSession()
    let stream = session.streamResponse(to: prompt)
    
    for try await partialResponse in stream {
        // 即時更新 UI
        await MainActor.run {
            self.displayText += partialResponse.text
        }
    }
}

// 在 SwiftUI 中使用
struct ChatView: View {
    @State private var response = ""
    
    var body: some View {
        ScrollView {
            Text(response)
                .animation(.default, value: response)
        }
        .task {
            do {
                let session = LanguageModelSession()
                for try await chunk in session.streamResponse(to: "Hello!") {
                    response += chunk.text
                }
            } catch {
                response = "Error: \(error.localizedDescription)"
            }
        }
    }
}
```

## 結構化輸出

```swift
import FoundationModels

// 定義輸出結構
@Generable
struct ProductReview {
    @Guide("整體評分，1-5 分")
    var rating: Int
    
    @Guide("簡短的優點描述")
    var pros: [String]
    
    @Guide("簡短的缺點描述")
    var cons: [String]
    
    @Guide("一句話總結")
    var summary: String
}

// 生成結構化資料
func analyzeReview(text: String) async throws -> ProductReview {
    let session = LanguageModelSession()
    
    let review = try await session.respond(
        to: "分析這個評論並提取關鍵資訊：\(text)",
        generating: ProductReview.self
    )
    
    return review.content
}
```

## 自訂系統指令

```swift
func createExpertSession(domain: String) -> LanguageModelSession {
    let instructions = Instructions("""
    你是一個 \(domain) 領域的專家助理。
    - 以繁體中文回覆
    - 提供準確、詳細的專業建議
    - 當不確定時，明確說明限制
    - 避免猜測或提供未經驗證的資訊
    """)
    
    return LanguageModelSession(instructions: instructions)
}

// 使用自訂會話
let medicalSession = createExpertSession(domain: "醫療健康")
let response = try await medicalSession.respond(
    to: "什麼是第二型糖尿病的常見症狀？"
)
```

## 多輪對話

```swift
class ConversationManager: ObservableObject {
    private var session: LanguageModelSession
    @Published var messages: [Message] = []
    
    init() {
        self.session = LanguageModelSession(instructions: Instructions("""
        你是一個有幫助的助理，使用繁體中文對話。
        """))
    }
    
    func sendMessage(_ userMessage: String) async throws {
        // 新增使用者訊息
        await MainActor.run {
            messages.append(Message(role: .user, content: userMessage))
        }
        
        // 取得 AI 回應（session 自動維護對話歷史）
        let response = try await session.respond(to: userMessage)
        
        // 新增助理回應
        await MainActor.run {
            messages.append(Message(role: .assistant, content: response.content))
        }
    }
    
    func reset() {
        session = LanguageModelSession()
        messages = []
    }
}
```

## 錯誤處理

```swift
func safeGenerate(prompt: String) async -> String? {
    do {
        let session = LanguageModelSession()
        let response = try await session.respond(to: prompt)
        return response.content
    } catch LanguageModelError.unsupported {
        // 裝置不支援（非 Apple Silicon 或舊版 iOS）
        return nil
    } catch LanguageModelError.rateLimited {
        // 請求過於頻繁，稍後重試
        try? await Task.sleep(nanoseconds: 1_000_000_000)  // 等待 1 秒
        return await safeGenerate(prompt: prompt)
    } catch LanguageModelError.contentPolicy {
        // 內容被安全過濾器攔截
        return "此請求無法處理"
    } catch {
        print("未預期的錯誤：\(error)")
        return nil
    }
}
```

## 效能考量

```swift
// 重用 session 對象（避免重複初始化）
class AIService {
    private let session = LanguageModelSession()  // 重用
    
    func process(_ input: String) async throws -> String {
        let response = try await session.respond(to: input)
        return response.content
    }
}

// 長文本分批處理
func processLargeDocument(_ text: String) async throws -> [String] {
    let chunks = text.split(into: 2000)  // 分割為 2000 字的塊
    var results: [String] = []
    
    for chunk in chunks {
        let session = LanguageModelSession()
        let response = try await session.respond(
            to: "摘要以下文字：\(chunk)"
        )
        results.append(response.content)
    }
    
    return results
}
```

## 隱私最佳實踐

- 裝置端推論：資料不會離開裝置
- 不要在 prompt 中包含不必要的個人識別資訊
- 使用 @Generable 結構化輸出以限制模型的回應範圍
- 對敏感操作顯示明確的使用者同意提示

## 限制

- 僅支援 iOS 26+ 和 Apple Silicon Mac（macOS 16+）
- 模型能力受限於裝置端模型（不如雲端模型強大）
- 首次使用可能需要下載模型（需要 Wi-Fi）
- 不支援圖像或多模態輸入（純文字）

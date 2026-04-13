---
description: 修復 Android 與 KMP 專案的 Gradle 建置錯誤
---

# Gradle 建置修復

為 Android 與 Kotlin Multiplatform 專案漸進修復 Gradle 建置與編譯錯誤。

## 步驟 1：偵測建置設定

識別專案類型並執行適當的建置：

| 識別標誌 | 建置指令 |
|-----------|---------------|
| `build.gradle.kts` + `composeApp/`（KMP） | `./gradlew composeApp:compileKotlinMetadata 2>&1` |
| `build.gradle.kts` + `app/`（Android） | `./gradlew app:compileDebugKotlin 2>&1` |
| 有模組的 `settings.gradle.kts` | `./gradlew assemble 2>&1` |
| 已設定 Detekt | `./gradlew detekt 2>&1` |

同時檢查 `gradle.properties` 與 `local.properties` 的設定。

## 步驟 2：解析並分組錯誤

1. 執行建置指令並擷取輸出
2. 將 Kotlin 編譯錯誤與 Gradle 設定錯誤分開
3. 依模組與檔案路徑分組
4. 排序：設定錯誤優先，再依依賴順序排列編譯錯誤

## 步驟 3：修復循環

對每個錯誤：

1. **讀取檔案** — 取得錯誤行周圍的完整 context
2. **診斷** — 常見類別：
   - 缺少 import 或無法解析的參考
   - 型別不符或不相容的型別
   - `build.gradle.kts` 中缺少依賴
   - Expect/actual 不符（KMP）
   - Compose compiler 錯誤
3. **最小幅度修復** — 解決錯誤所需的最小變更
4. **重新執行建置** — 驗證修復並檢查新錯誤
5. **繼續** — 移至下一個錯誤

## 步驟 4：防護條件

在以下情況停止並詢問使用者：
- 修復引入的錯誤多於解決的錯誤
- 同一錯誤在 3 次嘗試後仍持續
- 錯誤需要新增依賴或變更模組結構
- Gradle sync 本身失敗（設定階段錯誤）
- 錯誤位於自動產生的程式碼中（Room、SQLDelight、KSP）

## 步驟 5：摘要

報告：
- 已修復的錯誤（模組、檔案、描述）
- 剩餘的錯誤
- 新引入的錯誤（應為零）
- 建議的後續步驟

## 常見 Gradle/KMP 修復

| 錯誤 | 修復方式 |
|-------|-----|
| `commonMain` 中有無法解析的參考 | 檢查依賴是否在 `commonMain.dependencies {}` 中 |
| 沒有 actual 的 expect 宣告 | 在每個平台 source set 中新增 `actual` 實作 |
| Compose compiler 版本不符 | 在 `libs.versions.toml` 中對齊 Kotlin 與 Compose compiler 版本 |
| 重複的類別 | 以 `./gradlew dependencies` 檢查衝突的依賴 |
| KSP 錯誤 | 執行 `./gradlew kspCommonMainKotlinMetadata` 重新產生 |
| 設定 cache 問題 | 檢查不可序列化的 task 輸入 |

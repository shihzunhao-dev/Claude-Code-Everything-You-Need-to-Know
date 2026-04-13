---
description: 針對慣用模式、null safety、coroutine safety 與安全性進行全面的 Kotlin 程式碼審查。呼叫 kotlin-reviewer agent。
---

# Kotlin 程式碼審查

此指令呼叫 **kotlin-reviewer** agent，進行全面的 Kotlin 專項程式碼審查。

## 指令功能說明

1. **識別 Kotlin 變更**：透過 `git diff` 找出已修改的 `.kt` 與 `.kts` 檔案
2. **執行建置與靜態分析**：執行 `./gradlew build`、`detekt`、`ktlintCheck`
3. **安全性掃描**：檢查 SQL injection、command injection、硬編碼密鑰
4. **Null Safety 審查**：分析 `!!` 的使用、platform type 處理、不安全的型別轉換
5. **Coroutine 審查**：檢查結構化並發、dispatcher 使用、取消機制
6. **產生報告**：依嚴重程度分類問題

## 使用時機

在以下情況使用 `/kotlin-review`：
- 撰寫或修改 Kotlin 程式碼後
- 提交 Kotlin 變更前
- 審查含有 Kotlin 程式碼的 pull request
- 加入新的 Kotlin 程式庫
- 學習慣用 Kotlin 模式

## 審查類別

### CRITICAL（必須修復）
- SQL/Command injection 漏洞
- 無正當理由的強制解包 `!!`
- Platform type null safety 違規
- 使用 GlobalScope（違反結構化並發）
- 硬編碼認證資訊
- 不安全的反序列化

### HIGH（應該修復）
- 可使用不可變型別時卻使用可變狀態
- 在 coroutine context 內呼叫阻塞操作
- 長循環中缺少取消檢查
- sealed type 上的非窮舉 `when`
- 大型函式（>50 行）
- 深層巢狀（>4 層）

### MEDIUM（建議考慮）
- 非慣用 Kotlin 寫法（Java 風格模式）
- 缺少尾部逗號
- Scope function 誤用或巢狀
- 大型集合鏈缺少 sequence
- 多餘的明確型別宣告

## 執行的自動化檢查

```bash
# 建置檢查
./gradlew build

# 靜態分析
./gradlew detekt

# 格式檢查
./gradlew ktlintCheck

# 測試
./gradlew test
```

## 使用範例

````text
User: /kotlin-review

Agent:
# Kotlin Code Review Report

## Files Reviewed
- src/main/kotlin/com/example/service/UserService.kt (modified)
- src/main/kotlin/com/example/routes/UserRoutes.kt (modified)

## Static Analysis Results
✓ Build: Successful
✓ detekt: No issues
WARNING: ktlint: 2 formatting warnings

## Issues Found

[CRITICAL] Force-Unwrap Null Safety
File: src/main/kotlin/com/example/service/UserService.kt:28
Issue: Using !! on nullable repository result
```kotlin
val user = repository.findById(id)!!  // NPE risk
```
Fix: Use safe call with error handling
```kotlin
val user = repository.findById(id)
    ?: throw UserNotFoundException("User $id not found")
```

[HIGH] GlobalScope Usage
File: src/main/kotlin/com/example/routes/UserRoutes.kt:45
Issue: Using GlobalScope breaks structured concurrency
```kotlin
GlobalScope.launch {
    notificationService.sendWelcome(user)
}
```
Fix: Use the call's coroutine scope
```kotlin
launch {
    notificationService.sendWelcome(user)
}
```

## Summary
- CRITICAL: 1
- HIGH: 1
- MEDIUM: 0

Recommendation: FAIL: Block merge until CRITICAL issue is fixed
````

## 核准標準

| 狀態 | 條件 |
|--------|-----------|
| PASS: 核准 | 無 CRITICAL 或 HIGH 問題 |
| WARNING: 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| FAIL: 封鎖 | 發現 CRITICAL 或 HIGH 問題 |

## 與其他指令整合

- 先使用 `/kotlin-test` 確保測試通過
- 若發生建置錯誤，使用 `/kotlin-build`
- 提交前使用 `/kotlin-review`
- 非 Kotlin 專項問題使用 `/code-review`

## 相關資源

- Agent：`agents/kotlin-reviewer.md`
- Skills：`skills/kotlin-patterns/`、`skills/kotlin-testing/`

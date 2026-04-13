---
description: 審查 Flutter/Dart 程式碼的慣用模式、widget 最佳實踐、狀態管理、效能、無障礙設計與安全性。呼叫 flutter-reviewer agent。
---

# Flutter 程式碼審查

此指令呼叫 **flutter-reviewer** agent，審查 Flutter/Dart 程式碼變更。

## 此指令的功能

1. **收集 Context**：審查 `git diff --staged` 與 `git diff`
2. **檢查專案**：檢查 `pubspec.yaml`、`analysis_options.yaml`、狀態管理解決方案
3. **安全性預掃描**：檢查硬編碼的 secret 與關鍵安全性問題
4. **完整審查**：套用完整的審查清單
5. **報告結果**：依嚴重程度分組輸出問題與修復指引

## 前置條件

執行 `/flutter-review` 前，請確保：
1. **建置通過** — 先執行 `/flutter-build`；在損壞的程式碼上進行審查是不完整的
2. **測試通過** — 執行 `/flutter-test` 確認無迴歸
3. **無合併衝突** — 解決所有衝突，使 diff 僅反映有意的變更
4. **`flutter analyze` 乾淨** — 審查前先修復 analyzer 警告

## 使用時機

在以下情況使用 `/flutter-review`：
- 提交包含 Flutter/Dart 變更的 PR 前（建置與測試通過後）
- 實作新功能後，提早發現問題
- 審查他人的 Flutter 程式碼時
- 稽核 widget、狀態管理元件或服務類別
- 正式版發布前

## 審查範圍

| 範圍 | 嚴重程度 |
|------|----------|
| 硬編碼的 secret、明文 HTTP | CRITICAL |
| 架構違規、狀態管理反模式 | CRITICAL |
| Widget 重建問題、資源洩漏 | HIGH |
| 缺少 `dispose()`、await 後使用 `BuildContext` | HIGH |
| Dart null safety、缺少錯誤/載入狀態 | HIGH |
| Const 傳播、widget 組合 | HIGH |
| 效能：在 `build()` 中執行昂貴操作 | HIGH |
| 無障礙設計、語義標籤 | MEDIUM |
| 狀態轉換缺少測試 | HIGH |
| 硬編碼字串（l10n） | MEDIUM |
| Pub 依賴衛生 | LOW |

## 範例 Session

````text
User: /flutter-review

Agent:
# Flutter Code Review

## Context

Changed files:
- lib/features/auth/presentation/login_page.dart
- lib/features/auth/data/auth_repository_impl.dart

State management: Riverpod (detected from pubspec.yaml)
Architecture: feature-first

## Security Pre-scan

✓ No hardcoded secrets detected
✓ No cleartext HTTP calls

## Review Findings

[HIGH] BuildContext used after async gap without mounted check
File: lib/features/auth/presentation/login_page.dart:67
Issue: `context.go('/home')` called after `await auth.login(...)` with no `mounted` check.
Fix: Add `if (!context.mounted) return;` before any navigation after awaits (Flutter 3.7+).

[HIGH] AsyncValue error state not handled
File: lib/features/auth/presentation/login_page.dart:42
Issue: `ref.watch(authProvider)` switches on loading/data but has no `error` branch.
Fix: Add error case to the switch expression or `when()` call to show a user-facing error message.

[MEDIUM] Hardcoded string not localized
File: lib/features/auth/presentation/login_page.dart:89
Issue: `Text('Login')` — user-visible string not using localization system.
Fix: Use the project's l10n accessor: `Text(context.l10n.loginButton)`.

## Review Summary

| Severity | Count | Status |
|----------|-------|--------|
| CRITICAL | 0     | pass   |
| HIGH     | 2     | block  |
| MEDIUM   | 1     | info   |
| LOW      | 0     | note   |

Verdict: BLOCK — HIGH issues must be fixed before merge.
````

## 核准標準

- **核准**：無 CRITICAL 或 HIGH 問題
- **阻擋**：任何 CRITICAL 或 HIGH 問題必須在合併前修復

## 相關指令

- `/flutter-build` — 先修復建置錯誤
- `/flutter-test` — 審查前先執行測試
- `/code-review` — 通用程式碼審查（與語言無關）

## 相關資源

- Agent：`agents/flutter-reviewer.md`
- Skill：`skills/flutter-dart-code-review/`
- Rules：`rules/dart/`

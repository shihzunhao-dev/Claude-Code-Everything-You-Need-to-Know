---
description: 執行 Flutter/Dart 測試、回報失敗並漸進修復測試問題。涵蓋單元、widget、golden 與整合測試。
---

# Flutter 測試

此指令執行 Flutter 測試套件並回報結果。發生失敗時，會診斷並漸進修復問題。

## 此指令的功能

1. **執行測試**：執行 `flutter test`（或範圍限縮至已變更的檔案）
2. **解析失敗**：依類型與原因識別失敗的測試
3. **漸進修復**：在可能的情況下一次修復一個失敗
4. **驗證**：每次修復後重新執行
5. **報告**：顯示覆蓋率摘要與剩餘失敗

## 使用時機

在以下情況使用 `/flutter-test`：
- 實作功能後確認沒有任何東西損壞
- 執行 `/flutter-build` 後確認測試通過
- 檢查新程式碼的測試覆蓋率
- 特定測試檔案失敗時
- 提交 PR 前

## 執行的指令

```bash
# 執行所有測試
flutter test 2>&1

# 帶覆蓋率執行
flutter test --coverage 2>&1

# 執行特定測試檔案
flutter test test/unit/domain/usecases/get_user_test.dart 2>&1

# 執行符合名稱模式的測試
flutter test --name "CartBloc" 2>&1

# 執行整合測試（需要裝置/模擬器）
flutter test integration_test/ 2>&1

# 有意的視覺變更後更新 golden 檔案
flutter test --update-goldens 2>&1
```

## 範例 Session

````text
User: /flutter-test

Agent:
# Flutter Test Run

## Test Execution

```
$ flutter test
00:05 +42 -2: Some tests failed.

FAILED: test/unit/data/user_repository_test.dart
  UserRepository getById
    returns null when user not found
    Expected: null
    Actual: User(id: 'test-id', name: 'Test User')

FAILED: test/widget/cart_page_test.dart
  CartPage
    shows empty state when cart is empty
    Expected: exactly one widget with text 'Your cart is empty'
    Found: no widget with text 'Your cart is empty'
```

## Fix 1: Repository Test

File: test/unit/data/user_repository_test.dart
Failure: `getById` returns a user when it should return null for missing ID

Root cause: Test setup adds a user with ID 'test-id' but queries with 'missing-id'.
Fix: Updated test to query with 'missing-id' — setup was correct, query was wrong.

```
$ flutter test test/unit/data/user_repository_test.dart
1 test passed.
```

## Fix 2: Widget Test

File: test/widget/cart_page_test.dart
Failure: Empty state text widget not found

Root cause: Empty state message was renamed from 'Your cart is empty' to 'Cart is empty' in the widget.
Fix: Updated test string to match current widget copy.

```
$ flutter test test/widget/cart_page_test.dart
1 test passed.
```

## Final Run

```
$ flutter test --coverage
All 44 tests passed.
Coverage: 84.2% (target: 80%)
```

## Summary

| Metric | Value |
|--------|-------|
| Total tests | 44 |
| Passed | 44 |
| Failed | 0 |
| Coverage | 84.2% |

Test Status: PASS ✓
````

## 常見測試失敗

| 失敗 | 典型修復方式 |
|---------|-------------|
| `Expected: <X> Actual: <Y>` | 更新斷言或修復實作 |
| `Widget not found` | 修正 finder selector 或在 widget 重命名後更新測試 |
| `Golden file not found` | 執行 `flutter test --update-goldens` 產生 |
| `Golden mismatch` | 檢查差異；若變更是有意的，執行 `--update-goldens` |
| `MissingPluginException` | 在測試設定中模擬 platform channel |
| `LateInitializationError` | 在 `setUp()` 中初始化 `late` 欄位 |
| `pumpAndSettle timed out` | 改用明確的 `pump(Duration)` 呼叫 |

## 相關指令

- `/flutter-build` — 執行測試前先修復建置錯誤
- `/flutter-review` — 測試通過後審查程式碼
- `/tdd` — 測試驅動開發工作流程

## 相關資源

- Agent：`agents/flutter-reviewer.md`
- Agent：`agents/dart-build-resolver.md`
- Skill：`skills/flutter-dart-code-review/`
- Rules：`rules/dart/testing.md`

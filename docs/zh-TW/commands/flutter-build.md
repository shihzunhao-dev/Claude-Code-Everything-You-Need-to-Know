---
description: 以漸進方式修復 Dart analyzer 錯誤與 Flutter 建置失敗。呼叫 dart-build-resolver agent 進行最小幅度的精確修復。
---

# Flutter 建置與修復

此指令呼叫 **dart-build-resolver** agent，以最小幅度的變更漸進式修復 Dart/Flutter 建置錯誤。

## 此指令的功能

1. **執行診斷**：執行 `flutter analyze`、`flutter pub get`
2. **解析錯誤**：依檔案分組並按嚴重程度排序
3. **漸進修復**：一次修復一個錯誤
4. **驗證每次修復**：每次變更後重新執行分析
5. **報告摘要**：顯示已修復的項目與剩餘問題

## 使用時機

在以下情況使用 `/flutter-build`：
- `flutter analyze` 回報錯誤
- `flutter build` 在任何平台建置失敗
- `dart pub get` / `flutter pub get` 因版本衝突失敗
- `build_runner` 無法產生程式碼
- 拉取變更後建置中斷

## 執行的診斷指令

```bash
# 分析
flutter analyze 2>&1

# 依賴
flutter pub get 2>&1

# 程式碼產生（若專案使用 build_runner）
dart run build_runner build --delete-conflicting-outputs 2>&1

# 平台建置
flutter build apk 2>&1
flutter build web 2>&1
```

## 範例 Session

````text
User: /flutter-build

Agent:
# Flutter Build Resolution

## Initial Diagnostics

```
$ flutter analyze
Analyzing project...

  error • lib/features/user/data/user_repository_impl.dart:34:16 •
    A value of type 'String?' can't be assigned to a variable of type 'String'. •
    invalid_assignment

  error • lib/features/cart/presentation/cart_page.dart:58:5 •
    The method 'add' isn't defined for the type 'List<Item>'.
    Try correcting the name to the name of an existing method, or defining a method named 'add'. •
    undefined_method

2 errors found.
```

## Fix 1: Null Safety

File: lib/features/user/data/user_repository_impl.dart:34
Error: A value of type 'String?' can't be assigned to type 'String'

Changed:
```dart
final id = response.id;
```
To:
```dart
final id = response.id ?? '';
```

```
$ flutter analyze
1 error found.
```

## Fix 2: Immutable List

File: lib/features/cart/presentation/cart_page.dart:58
Error: The method 'add' isn't defined for the type 'List<Item>'
Cause: State holds an unmodifiable list; mutation goes through Cubit

Changed:
```dart
state.items.add(item);
```
To:
```dart
context.read<CartCubit>().addItem(item);
// Note: Cubit exposes named methods (addItem, removeItem);
// .add(event) is the BLoC event API — don't mix them.
```

```
$ flutter analyze
No issues found!
```

## Final Verification

```
$ flutter test
All tests passed.
```

## Summary

| Metric | Count |
|--------|-------|
| Analysis errors fixed | 2 |
| Files modified | 2 |
| Remaining issues | 0 |

Build Status: PASS ✓
````

## 常見修復的錯誤

| 錯誤 | 典型修復方式 |
|-------|-------------|
| `A value of type 'X?' can't be assigned to 'X'` | 新增 `?? default` 或 null 防護 |
| `The name 'X' isn't defined` | 新增 import 或修正拼字錯誤 |
| `Non-nullable instance field must be initialized` | 新增初始化或使用 `late` |
| `Version solving failed` | 調整 pubspec.yaml 中的版本限制 |
| `Missing concrete implementation of 'X'` | 實作缺少的介面方法 |
| `build_runner: Part of X expected` | 刪除舊的 `.g.dart` 並重新建置 |

## 修復策略

1. **先修分析錯誤** — 程式碼必須無錯誤
2. **再修警告** — 修復可能導致執行階段 bug 的警告
3. **然後修 pub 衝突** — 修復依賴解析
4. **一次修一個** — 驗證每次變更
5. **最小幅度變更** — 不重構，只修復

## 停止條件

Agent 將在以下情況停止並報告：
- 同一錯誤在 3 次嘗試後仍持續
- 修復引入了更多錯誤
- 需要進行架構層面的變更
- package 升級衝突需要使用者決定

## 相關指令

- `/flutter-test` — 建置成功後執行測試
- `/flutter-review` — 審查程式碼品質
- `/verify` — 完整驗證循環

## 相關資源

- Agent：`agents/dart-build-resolver.md`
- Skill：`skills/flutter-dart-code-review/`

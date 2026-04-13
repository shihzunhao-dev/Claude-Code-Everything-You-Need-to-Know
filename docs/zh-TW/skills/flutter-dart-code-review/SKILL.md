---
name: flutter-dart-code-review
description: 全面的 Flutter/Dart 程式碼審查清單。當用戶需要對 Flutter 應用程式進行深入的程式碼品質、效能、安全性和最佳實踐審查時使用。
origin: ECC
---

# Flutter/Dart Code Review

## 何時使用

- 對 Flutter 應用程式進行系統性程式碼審查
- 在合併 PR 之前審查 Dart/Flutter 變更
- 評估 Flutter 專案的整體程式碼品質
- 識別效能問題、記憶體洩漏或安全漏洞

## 審查層次

### 層次 1：Dart 程式碼品質

#### Null Safety

```dart
// 危險：強制 unwrap（可能 null 時會崩潰）
final value = someNullable!;  // 除非有充分理由，否則避免

// 好：使用 null 感知運算子
final value = someNullable ?? defaultValue;
final length = someNullable?.length;

// 好：早期返回
if (someNullable == null) return;
// 以下程式碼中 someNullable 已被保證非 null
```

#### 非同步最佳實踐

```dart
// 危險：忽略 Future
someAsyncOperation();  // 忽略錯誤！

// 好：等待或處理
await someAsyncOperation();

// 好：在 initState 中使用 addPostFrameCallback
@override
void initState() {
  super.initState();
  WidgetsBinding.instance.addPostFrameCallback((_) {
    _initializeAsync();
  });
}

// 危險：在 dispose 後呼叫 setState
class _MyWidgetState extends State<MyWidget> {
  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
  
  Future<void> _loadData() async {
    final data = await fetchData();
    if (!mounted) return;  // 必須的！檢查 mounted
    setState(() { _data = data; });
  }
}
```

#### Dart 慣用法

```dart
// 使用 collection literals 而非建構子
final list = <String>[];  // 好
final list2 = List<String>();  // 已棄用

// 使用 spread 運算子
final combined = [...list1, ...list2, if (condition) extraItem];

// 使用 cascade notation
final paint = Paint()
  ..color = Colors.blue
  ..strokeWidth = 2.0
  ..style = PaintingStyle.stroke;

// 善用 extension methods
extension StringExtension on String {
  bool get isValidEmail => RegExp(r'^[\w-]+@[\w-]+\.\w+$').hasMatch(this);
}
```

### 層次 2：Flutter Widget 架構

#### Widget 重建最佳化

```dart
// 問題：無限制的重建
class BadParent extends StatefulWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ExpensiveWidget(),  // 每次父 Widget 重建都會重建
        Text(_counter.toString()),
      ],
    );
  }
}

// 好：const 阻止不必要的重建
class GoodParent extends StatelessWidget {
  const GoodParent({super.key});
  
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        const ExpensiveWidget(),  // const = 只建立一次
        Consumer<CounterModel>(
          builder: (_, counter, __) => Text(counter.value.toString()),
        ),
      ],
    );
  }
}

// 使用 Builder widget 縮小重建範圍
class OptimizedWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 只有這個 Builder 在狀態改變時重建
        Builder(
          builder: (context) {
            final value = context.watch<MyModel>().value;
            return Text(value);
          },
        ),
        // 這個不會重建
        const HeavyStaticContent(),
      ],
    );
  }
}
```

#### 記憶體洩漏防止

```dart
class ProperResourceManagement extends StatefulWidget {
  @override
  State<ProperResourceManagement> createState() => _ProperResourceManagementState();
}

class _ProperResourceManagementState extends State<ProperResourceManagement> {
  late StreamSubscription _subscription;
  late AnimationController _controller;
  final _textController = TextEditingController();
  
  @override
  void initState() {
    super.initState();
    _controller = AnimationController(vsync: this, duration: const Duration(seconds: 1));
    _subscription = someStream.listen(_onData);
  }
  
  @override
  void dispose() {
    _controller.dispose();  // 必須 dispose
    _subscription.cancel(); // 必須取消訂閱
    _textController.dispose(); // 必須 dispose
    super.dispose();
  }
}
```

#### ListView 效能

```dart
// 差：所有項目都渲染（小列表可接受）
ListView(children: items.map((item) => ItemWidget(item)).toList())

// 好：懶加載（大列表必用）
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ItemWidget(items[index]),
)

// 更好：固定高度的項目使用 itemExtent
ListView.builder(
  itemCount: items.length,
  itemExtent: 80.0,  // 固定高度，啟用 O(1) 滾動定位
  itemBuilder: (context, index) => ItemWidget(items[index]),
)

// 永遠不要在 Column 中使用 shrinkWrap: true 的 ListView
// 這會關閉懶加載！
```

### 層次 3：狀態管理審查

#### Riverpod 審查重點

```dart
// 檢查：Provider 是否應該是 autoDispose？
// 不需要長期保持的 provider 使用 autoDispose
final userProvider = FutureProvider.autoDispose<User>((ref) async {
  return ref.read(userRepositoryProvider).getCurrentUser();
});

// 檢查：是否正確處理 AsyncValue 的所有狀態？
widget = asyncValue.when(
  data: (data) => DataWidget(data),
  loading: () => const LoadingSpinner(),
  error: (error, stack) => ErrorWidget(error.toString()),
);
// 不要只處理 data 而忽略 loading 和 error！

// 檢查：ref.watch vs ref.read 使用正確嗎？
// ref.watch - 在 build 方法中，隨狀態改變重建
// ref.read - 在事件處理器和非同步函數中
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final value = ref.watch(myProvider);  // 正確：在 build 中
    return ElevatedButton(
      onPressed: () {
        ref.read(myProvider.notifier).update();  // 正確：在事件中
      },
      child: Text(value.toString()),
    );
  }
}
```

#### BLoC 審查重點

```dart
// 檢查：是否使用 BlocConsumer/BlocListener 還是 BlocBuilder？
// BlocBuilder - 只重建 UI
// BlocListener - 只處理副作用（導覽、Snackbar）
// BlocConsumer - 兩者都需要時

// 檢查：Event 是否是不可變的？
abstract class OrderEvent {}
class PlaceOrder extends OrderEvent {
  final String productId;
  final int quantity;
  
  const PlaceOrder({required this.productId, required this.quantity});
}

// 檢查：BLoC 中是否有 UI 邏輯？（不應該有）
class OrderBloc extends Bloc<OrderEvent, OrderState> {
  // 好：業務邏輯
  on<PlaceOrder>(_onPlaceOrder);
  
  Future<void> _onPlaceOrder(PlaceOrder event, Emitter<OrderState> emit) async {
    emit(OrderLoading());
    try {
      final order = await _repository.placeOrder(event.productId, event.quantity);
      emit(OrderSuccess(order));
    } catch (e) {
      emit(OrderError(e.toString()));
    }
    // 不應該在這裡呼叫 Navigator 或 showSnackBar！
  }
}
```

### 層次 4：效能稽核

```dart
// 使用 RepaintBoundary 隔離頻繁重繪的 Widget
RepaintBoundary(
  child: AnimatedWidget(),  // 動畫不會影響周圍的 Widget
)

// 避免在 build 方法中計算複雜邏輯
class BadWidget extends StatelessWidget {
  final List<Item> items;
  
  @override
  Widget build(BuildContext context) {
    // 危險：每次重建都執行（可能非常頻繁）
    final sorted = items.toList()..sort((a, b) => a.name.compareTo(b.name));
    return ListView(children: sorted.map((i) => ItemTile(i)).toList());
  }
}

// 好：在適當的地方計算一次
class GoodWidget extends StatelessWidget {
  final List<Item> sortedItems;  // 外部排序傳入
  
  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: sortedItems.length,
      itemBuilder: (_, i) => ItemTile(sortedItems[i]),
    );
  }
}
```

### 層次 5：安全性審查

```dart
// 敏感資料儲存
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class TokenStorage {
  static const _storage = FlutterSecureStorage();
  static const _tokenKey = 'auth_token';
  
  // 好：使用 Secure Storage 存儲 token
  static Future<void> saveToken(String token) async {
    await _storage.write(key: _tokenKey, value: token);
  }
  
  // 危險：不要使用 SharedPreferences 存儲敏感資料！
  // SharedPreferences.setString('token', token);  // 不安全！
}

// 網路安全
// 檢查：是否驗證 SSL 憑證？
final dio = Dio()
  ..options.baseUrl = 'https://api.example.com'
  // 檢查是否有不安全的 badCertificateCallback
  ;

// 日誌安全
// 確認：生產環境中沒有記錄敏感資料
if (kDebugMode) {
  print('Debug: $sensitiveData');  // 只在 debug 模式下記錄
}
```

## 審查報告格式

```
FLUTTER CODE REVIEW

審查日期：[日期]
審查的 PR/分支：[名稱]

CRITICAL（必須修復）：
□ [問題描述] — 文件：[路徑] 行：[行號]
   → 建議：[具體修復方式]

HIGH（應該修復）：
□ [問題描述]
   → 建議：[修復方式]

MEDIUM（考慮修復）：
□ [問題描述]

LOW（後續改善）：
□ [建議]

整體評估：[批准 / 需要修改 / 阻止]
主要優點：[值得讚揚的地方]
```

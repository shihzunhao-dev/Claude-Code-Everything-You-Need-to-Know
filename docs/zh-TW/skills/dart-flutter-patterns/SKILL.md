---
name: dart-flutter-patterns
description: Dart/Flutter 模式：null safety、BLoC、Riverpod、GoRouter、Dio。當用戶需要實作 Flutter 應用程式、選擇狀態管理解決方案、設定路由，或整合 HTTP 客戶端時使用。
origin: ECC
---

# Dart & Flutter Patterns

## 何時使用

- 設計 Flutter 應用程式架構
- 選擇並實作狀態管理（BLoC vs Riverpod）
- 設定應用程式導覽（GoRouter）
- 實作 HTTP 客戶端層（Dio）
- 應用 Dart null safety 最佳實踐
- 建立可維護的 Widget 架構

## Dart Null Safety

### 核心規則

```dart
// 可為 null 的類型使用 ?
String? nullableName;

// 非 null 斷言（謹慎使用）
String name = nullableName!;  // 若為 null 會拋出例外

// null 合併運算子
String display = nullableName ?? 'Unknown';

// null 感知存取
int? length = nullableName?.length;

// late 初始化（稍後必定會賦值）
late final Database db;
```

### Null Safety 最佳實踐

```dart
// 使用 required 標記必要的具名參數
class UserProfile {
  final String name;
  final String? bio;  // 選填

  const UserProfile({
    required this.name,
    this.bio,
  });
}

// 使用 if null 運算子而非 if 語句
// 好的做法：
final value = map['key'] ?? defaultValue;

// 避免（除非有複雜邏輯）：
final value = map['key'] != null ? map['key']! : defaultValue;
```

## 狀態管理

### BLoC 模式

適合複雜的業務邏輯與狀態機：

```dart
// 事件
abstract class AuthEvent {}
class LoginRequested extends AuthEvent {
  final String email;
  final String password;
  LoginRequested(this.email, this.password);
}
class LogoutRequested extends AuthEvent {}

// 狀態
abstract class AuthState {}
class AuthInitial extends AuthState {}
class AuthLoading extends AuthState {}
class AuthAuthenticated extends AuthState {
  final User user;
  AuthAuthenticated(this.user);
}
class AuthError extends AuthState {
  final String message;
  AuthError(this.message);
}

// BLoC
class AuthBloc extends Bloc<AuthEvent, AuthState> {
  final AuthRepository _repository;

  AuthBloc(this._repository) : super(AuthInitial()) {
    on<LoginRequested>(_onLoginRequested);
    on<LogoutRequested>(_onLogoutRequested);
  }

  Future<void> _onLoginRequested(
    LoginRequested event,
    Emitter<AuthState> emit,
  ) async {
    emit(AuthLoading());
    try {
      final user = await _repository.login(event.email, event.password);
      emit(AuthAuthenticated(user));
    } catch (e) {
      emit(AuthError(e.toString()));
    }
  }
}

// Widget 使用
BlocBuilder<AuthBloc, AuthState>(
  builder: (context, state) {
    if (state is AuthLoading) return LoadingSpinner();
    if (state is AuthAuthenticated) return HomeScreen(user: state.user);
    if (state is AuthError) return ErrorMessage(state.message);
    return LoginForm();
  },
)
```

### Riverpod 模式

適合更靈活的相依性注入與簡單狀態：

```dart
// Provider 定義（通常在獨立的 providers.dart 中）
final authRepositoryProvider = Provider<AuthRepository>((ref) {
  return AuthRepository(ref.read(httpClientProvider));
});

final userProvider = FutureProvider.autoDispose<User?>((ref) async {
  return ref.read(authRepositoryProvider).getCurrentUser();
});

// AsyncNotifier 用於複雜狀態
class AuthNotifier extends AsyncNotifier<User?> {
  @override
  Future<User?> build() async {
    return ref.read(authRepositoryProvider).getCurrentUser();
  }

  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();
    state = await AsyncValue.guard(
      () => ref.read(authRepositoryProvider).login(email, password),
    );
  }
}

final authNotifierProvider = AsyncNotifierProvider<AuthNotifier, User?>(
  AuthNotifier.new,
);

// Widget 使用
class ProfileScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userAsync = ref.watch(userProvider);
    return userAsync.when(
      data: (user) => user != null ? UserCard(user: user) : LoginPrompt(),
      loading: () => LoadingSpinner(),
      error: (err, _) => ErrorDisplay(err.toString()),
    );
  }
}
```

## GoRouter 路由

```dart
final router = GoRouter(
  initialLocation: '/',
  routes: [
    GoRoute(
      path: '/',
      builder: (context, state) => const HomeScreen(),
    ),
    GoRoute(
      path: '/profile/:userId',
      builder: (context, state) {
        final userId = state.pathParameters['userId']!;
        return ProfileScreen(userId: userId);
      },
    ),
    ShellRoute(
      builder: (context, state, child) => AppScaffold(child: child),
      routes: [
        GoRoute(
          path: '/feed',
          builder: (context, state) => const FeedScreen(),
        ),
        GoRoute(
          path: '/explore',
          builder: (context, state) => const ExploreScreen(),
        ),
      ],
    ),
  ],
  redirect: (context, state) {
    final isLoggedIn = ref.read(authProvider).isLoggedIn;
    if (!isLoggedIn && state.fullPath != '/login') {
      return '/login';
    }
    return null;
  },
);
```

## Dio HTTP 客戶端

```dart
class HttpClient {
  late final Dio _dio;

  HttpClient(String baseUrl, String? token) {
    _dio = Dio(BaseOptions(
      baseUrl: baseUrl,
      connectTimeout: const Duration(seconds: 10),
      receiveTimeout: const Duration(seconds: 30),
      headers: {
        'Content-Type': 'application/json',
        if (token != null) 'Authorization': 'Bearer $token',
      },
    ));

    _dio.interceptors.addAll([
      LogInterceptor(requestBody: true, responseBody: true),
      _ErrorInterceptor(),
      _RetryInterceptor(),
    ]);
  }

  Future<T> get<T>(
    String path, {
    Map<String, dynamic>? queryParameters,
    required T Function(dynamic) fromJson,
  }) async {
    final response = await _dio.get(path, queryParameters: queryParameters);
    return fromJson(response.data);
  }
}

class _ErrorInterceptor extends Interceptor {
  @override
  void onError(DioException err, ErrorInterceptorHandler handler) {
    final message = switch (err.type) {
      DioExceptionType.connectionTimeout => '連線逾時',
      DioExceptionType.receiveTimeout => '接收逾時',
      DioExceptionType.badResponse => _handleStatusCode(err.response?.statusCode),
      _ => '網路錯誤',
    };
    handler.reject(err.copyWith(message: message));
  }

  String _handleStatusCode(int? code) => switch (code) {
    401 => '未授權',
    403 => '禁止存取',
    404 => '找不到資源',
    500 => '伺服器錯誤',
    _ => '未知錯誤',
  };
}
```

## Widget 架構最佳實踐

### 拆分 Widget

```dart
// 不好：一個巨大的 Widget
class ProductPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        // 200 行的 build 方法
      ],
    );
  }
}

// 好：拆分為小型 Widget
class ProductPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ProductHeader(product: product),
        ProductImages(images: product.images),
        ProductDescription(description: product.description),
        ProductActions(productId: product.id),
      ],
    );
  }
}
```

### const 建構子

```dart
// 盡量使用 const 以避免不必要的重建
const Text('Static Label')
const SizedBox(height: 16)
const EdgeInsets.symmetric(horizontal: 16)
```

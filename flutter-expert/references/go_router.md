# GoRouter Navigation

> 参考资料: Flutter专家
> 何时加载: 跳转页面，路由，深度链接

## 依赖配置

```yaml
dependencies:
  go_router: ^17.0.0

dev_dependencies:
  build_runner: ^2.5.4
  go_router_builder: ^3.0.0
```

## 路由定义

### 基础路由（无参数）

```dart
import 'package:go_router/go_router.dart';

part 'router.g.dart';

@TypedGoRoute<SplashRoute>(path: '/splash')
class SplashRoute extends GoRouteData with _$SplashRoute {
  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return const NoTransitionPage(child: SplashPage());
  }
}

@TypedGoRoute<SettingsRoute>(path: '/settings')
class SettingsRoute extends GoRouteData with _$SettingsRoute {
  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return const CupertinoPage(child: SettingsPage());
  }
}
```

### 带路径参数的路由

```dart
@TypedGoRoute<UserDetailRoute>(path: '/user/:id')
class UserDetailRoute extends GoRouteData with _$UserDetailRoute {
  final String id;

  const UserDetailRoute({required this.id});

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return CupertinoPage(child: UserDetailPage(id: id));
  }
}

@TypedGoRoute<ChatRoute>(path: '/chat/:id')
class ChatRoute extends GoRouteData with _$ChatRoute {
  final String id;

  const ChatRoute({required this.id});

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return CupertinoPage(child: ChatPage(chatId: id));
  }
}
```

### 带查询参数的路由

```dart
@TypedGoRoute<LoginRoute>(path: '/login')
class LoginRoute extends GoRouteData with _$LoginRoute {
  final bool? tokenExpired;

  const LoginRoute({this.tokenExpired});

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return CupertinoPage(child: LoginPage(tokenExpired: tokenExpired));
  }
}
```

### 带枚举参数的路由

```dart
// 定义枚举
enum HomeTab { home, messages, discover, profile }

@TypedGoRoute<HomeRoute>(path: '/home')
class HomeRoute extends GoRouteData with _$HomeRoute {
  final HomeTab? tab;

  const HomeRoute({this.tab});

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return NoTransitionPage(child: HomePage(tab: tab));
  }
}
```

### 传递复杂对象（使用 extra）

```dart
@TypedGoRoute<EditCompletionRoute>(path: '/edit-completion')
class EditCompletionRoute extends GoRouteData with _$EditCompletionRoute {
  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return CupertinoPage(
      child: EditCompletionPage(data: state.extra as EditResponseModel),
    );
  }
}
```

### 自定义过渡动画

```dart
@TypedGoRoute<InvitationRoute>(path: '/invitation')
class InvitationRoute extends GoRouteData with _$InvitationRoute {
  const InvitationRoute();

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return _buildFadeTransitionPage(const InvitationPage());
  }
}

CustomTransitionPage<void> _buildFadeTransitionPage(Widget child) {
  return CustomTransitionPage(
    transitionDuration: const Duration(milliseconds: 500),
    reverseTransitionDuration: const Duration(milliseconds: 300),
    transitionsBuilder: (context, animation, secondaryAnimation, child) => Stack(
      children: [
        Positioned.fill(
          child: FadeTransition(
            opacity: CurvedAnimation(parent: animation, curve: Curves.easeIn),
            child: Container(color: Colors.black.withValues(alpha: 0.8)),
          ),
        ),
        DualTransitionBuilder(
          animation: animation,
          child: child,
          forwardBuilder: (context, animation, child) => FadeTransition(
            opacity: animation,
            child: ScaleTransition(scale: animation, child: child),
          ),
          reverseBuilder: (context, animation, child) => FadeTransition(
            opacity: ReverseAnimation(animation),
            child: child,
          ),
        ),
      ],
    ),
    opaque: false,
    fullscreenDialog: true,
    child: child,
  );
}
```

### 路由退出拦截

```dart
@TypedGoRoute<HomeRoute>(path: '/home')
class HomeRoute extends GoRouteData with _$HomeRoute {
  final HomeTab? tab;

  const HomeRoute({this.tab});

  @override
  Page<void> buildPage(BuildContext context, GoRouterState state) {
    return NoTransitionPage(child: HomePage(tab: tab));
  }

  // 双击退出应用
  static DateTime? _lastBackPressedTime;

  @override
  FutureOr<bool> onExit(BuildContext context, GoRouterState state) async {
    final currentPath = GoRouter.of(context).routeInformationProvider.value.uri.path;
    if (state.uri.path == '/home' && currentPath == '/home') {
      final now = DateTime.now();
      if (_lastBackPressedTime == null ||
          now.difference(_lastBackPressedTime!) > const Duration(seconds: 2)) {
        _lastBackPressedTime = now;
        // 提示用户再按一次退出（使用项目的 Toast 工具）
        showExitHint(context);
        return false;
      }
      return true;
    }
    return true;
  }
}
```

## GoRouter 配置

### 基础配置（使用 Riverpod）

```dart
@riverpod
GoRouter router(Ref ref) {
  final router = GoRouter(
    routes: $appRoutes,
    initialLocation: '/splash',
    observers: [routeObserver], // 可按需添加第三方 NavigatorObserver
    debugLogDiagnostics: true,
    onException: (context, state, router) {},
  );

  return router;
}
```

### 路由守卫（redirect）

```dart
@riverpod
GoRouter router(Ref ref) {
  // 监听登录状态，状态变化时刷新路由
  final user = ref.watch(currentUserProvider);

  return GoRouter(
    routes: $appRoutes,
    initialLocation: '/splash',
    redirect: (context, state) {
      final isLoggedIn = user != null;
      final isLoginPage = state.matchedLocation == '/login';
      final isSplashPage = state.matchedLocation == '/splash';

      // 未登录且不在登录页，跳转登录
      if (!isLoggedIn && !isLoginPage && !isSplashPage) {
        return const LoginRoute().location;
      }

      // 已登录且在登录页，跳转首页
      if (isLoggedIn && isLoginPage) {
        return const HomeRoute().location;
      }

      return null; // 不重定向
    },
  );
}
```

### 应用集成

```dart
class App extends ConsumerWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return CupertinoApp.router(
      routerConfig: ref.watch(routerProvider),
    );
  }
}
```

## 路由使用

### 基本导航

```dart
// go - 清空栈并导航
const HomeRoute().go(context);

// push - 压入栈
UserDetailRoute(id: userId).push(context);

// pushReplacement - 替换当前页
EditProfileRoute(id: id).pushReplacement(context);

// 使用 location 获取路径
context.push(UserDetailRoute(id: id).location);

// pop 返回
context.pop();
context.pop('result'); // 带返回值
```

### 常用跳转示例

```dart
// 导航到详情页（路径参数）
UserDetailRoute(id: '123').push(context);
// 生成: /user/123

// 带查询参数
ArticleDetailRoute(id: articleId, commentId: '456').push(context);
// 生成: /article/789?comment-id=456

// WebView
WebViewRoute(url: kPrivacyPolicyURL, title: '隐私政策').push(context);

// 带枚举参数
HomeRoute(tab: HomeTab.messages).go(context);

// 传递复杂对象
context.pushReplacement(
  EditCompletionRoute().location,
  extra: responseData
);
```

### 条件导航

```dart
void navigateToLogin({bool tokenExpired = false}) {
  LoginRoute(tokenExpired: tokenExpired).go(context);
}
```

### 自定义扩展（避免重复页面）

```dart
extension BuildContextExt on BuildContext {
  void pushSingle(WidgetRef ref, String location, {Object? extra}) {
    final routerStack = ref.read(routerStackProvider);
    final index = routerStack.findLocationIndex(location);

    if (index >= 0) {
      // 页面已在栈中，先返回再push
      final popCount = routerStack.stack.length - index;
      for (int i = 0; i < popCount; i++) {
        pop();
      }
    }
    push(location, extra: extra);
  }
}

// 使用
context.pushSingle(ref, UserDetailRoute(id: id).location);
```

## 代码生成

### 运行命令

```bash
# 一次性生成
dart run build_runner build --delete-conflicting-outputs

# 监听模式（开发推荐）
dart run build_runner watch --delete-conflicting-outputs
```

### 生成的代码示例

```dart
// router.g.dart
mixin _$UserDetailRoute on GoRouteData {
  static UserDetailRoute _fromState(GoRouterState state) => UserDetailRoute(
    id: state.pathParameters['id']!,
  );

  @override
  String get location => GoRouteData.$location(
    '/user/${Uri.encodeComponent(id)}',
  );

  @override
  void go(BuildContext context) => context.go(location);

  @override
  Future<T?> push<T>(BuildContext context) => context.push<T>(location);
}

// 路由列表
List<RouteBase> get $appRoutes => [
  $splashRoute,
  $homeRoute,
  $userDetailRoute,
  // ...
];
```

## 最佳实践

### 1. 路由命名规范

```dart
// ✅ 推荐
@TypedGoRoute<UserProfileRoute>(path: '/user-profile/:id')
class UserProfileRoute extends GoRouteData with _$UserProfileRoute { }

// ❌ 避免
@TypedGoRoute<Profile>(path: '/profile')
```

### 2. 参数传递

```dart
// ✅ URL 参数（可分享、书签）
UserDetailRoute(id: '123')

// ✅ extra（复杂对象、不需要 URL 保存）
context.push(route.location, extra: complexObject)

// ❌ 避免在 URL 中传递大对象
```

### 3. 页面过渡

```dart
// 无过渡（底部tab切换）
NoTransitionPage(child: widget)

// 系统过渡（详情页）
CupertinoPage(child: widget)

// 自定义过渡（特殊场景）
CustomTransitionPage(...)
```

### 4. 类型安全

```dart
// ✅ 类型安全
UserDetailRoute(id: '123').push(context);

// ❌ 字符串路径
context.push('/user/123');
```

## 常见问题

### 路由未生成
运行 `dart run build_runner build --delete-conflicting-outputs`

### 参数类型不匹配
检查路由定义中的参数类型，确保与生成的代码一致

### 页面重复打开
使用 `pushSingle` 扩展或检查路由栈状态

### extra 参数丢失
`extra` 不会保存在 URL 中，页面刷新会丢失，仅用于临时传递

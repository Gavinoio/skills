# Riverpod 状态管理

> 参考资料: Flutter专家
> 何时加载: 状态管理, providers, notifiers

## 核心规范（必须遵守）

### 1. 强制使用代码生成方式

**禁止**使用手动定义 Provider 的方式（如 `Provider()`, `StateNotifierProvider()` 等），**必须**使用 `@riverpod` 注解 + build_runner 代码生成。

```dart
// ❌ 错误 - 禁止手动定义
final counterProvider = StateNotifierProvider<Counter, int>((ref) {
  return Counter();
});

// ✅ 正确 - 使用代码生成
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;
  void increment() => state++;
}
```

**原因**：
- 类型安全，编译时检查
- 自动生成样板代码，减少错误
- 更好的 IDE 支持和重构能力
- 统一的代码风格

### 2. ref.watch 必须配合 select() 使用

**禁止**直接 watch 整个 Provider，**必须**使用 `select()` 精确订阅需要的字段，避免不必要的重建。

```dart
// ❌ 错误 - 直接 watch 整个对象
final user = ref.watch(currentUserProvider);
final name = user?.name ?? '';

// ✅ 正确 - 使用 select 精确订阅
final name = ref.watch(currentUserProvider.select((user) => user?.name ?? ''));
```

**例外情况**（仅以下场景可以不用 select）：
- Provider 返回的是基础类型（int, String, bool 等）
- 确实需要监听整个对象的所有字段变化
- AsyncValue 需要处理 loading/error 状态时

```dart
// ✅ 可以不用 select - 基础类型
final count = ref.watch(counterProvider);

// ✅ 可以不用 select - 需要处理异步状态
final userAsync = ref.watch(userProvider);
return switch (userAsync) {
  AsyncData(:final value) => Text(value.name),
  AsyncLoading() => CircularProgressIndicator(),
  AsyncError(:final error) => Text('Error: $error'),
};
```

## 依赖配置

```yaml
dependencies:
  hooks_riverpod: ^2.6.1
  riverpod_annotation: ^2.6.1
  flutter_hooks: ^0.21.3

dev_dependencies:
  build_runner: ^2.5.4
  riverpod_generator: ^2.6.5
  riverpod_lint: ^2.6.5
  custom_lint: ^0.7.6
```

## Provider 定义

### 简单 Provider（函数式）

```dart
import 'package:riverpod_annotation/riverpod_annotation.dart';

part 'api_service_provider.g.dart';

@Riverpod(keepAlive: true)
ApiService apiService(Ref ref) => ApiService(
  baseUrl: kBaseURL,
  interceptors: [AuthInterceptor(ref: ref)],
);
```

**特点**：
- `@Riverpod(keepAlive: true)` - 保持活跃，不自动销毁
- 函数式定义，返回值即状态
- 适合单例服务、配置等

### Notifier Provider（类式）

```dart
@Riverpod(keepAlive: true)
class CurrentUser extends _$CurrentUser {
  static const _cacheKey = 'current_user';

  @override
  UserModel? build() {
    // 监听自身状态变化，执行副作用
    listenSelf((previous, next) {
      if (previous == next) return;
      // 登录/登出时执行副作用（如埋点、清理缓存等）
      if (previous == null && next != null) {
        onUserLogin(next.id);
      } else if (previous != null && next == null) {
        onUserLogout();
      }
    });

    // 从本地存储加载初始数据
    final cacheData = Storage.instance.getString(_cacheKey);
    if (cacheData != null) {
      return UserModel.fromJson(jsonDecode(cacheData));
    }
    return null;
  }

  // 公开方法修改状态
  void save(UserModel? value) {
    if (value == null) {
      Storage.instance.remove(_cacheKey);
    } else {
      Storage.instance.setString(_cacheKey, jsonEncode(value.toJson()));
    }
    state = value;
  }

  void delete() => save(null);

  Future<void> refresh() async {
    if (state == null) return;
    try {
      final user = await ref.read(apiServiceProvider).getUser();
      save(user);
    } catch (e) {
      // 处理错误
    }
  }
}
```

**特点**：
- 继承 `_$CurrentUser`（代码生成）
- `build()` 返回初始状态
- 使用 `state` 访问和修改状态
- `listenSelf()` 监听自身变化

### FutureProvider（异步）

```dart
@riverpod
FutureOr<UpgradeModel?> appUpgrade(Ref ref) async {
  final currentVersion = ref.read(appInfoProvider).version;
  try {
    final info = await ref.read(apiServiceProvider).getUpgradeInfo();
    if (info.latestVersion.isEmpty) return null;
    if (currentVersion >= info.latestVersion) return null;
    return info;
  } catch (_) {
    return null;
  }
}
```

**使用**：
```dart
// 监听异步状态（使用 switch 表达式）
final upgradeAsync = ref.watch(appUpgradeProvider);
return switch (upgradeAsync) {
  AsyncData(:final value) when value != null => Text('有新版本'),
  AsyncData() => const SizedBox(),
  AsyncLoading() => const CircularProgressIndicator(),
  AsyncError(:final error) => Text('加载失败: $error'),
};

// 获取 Future
final info = await ref.read(appUpgradeProvider.future);

// 获取值或 null
final info = ref.read(appUpgradeProvider).valueOrNull;
```

### StreamProvider

```dart
@Riverpod(keepAlive: true)
Stream<List<Map>> remoteConfig(Ref ref) async* {
  // 监听网络状态变化
  final sub = ref.listen(networkStatusProvider, (previous, next) {
    if (next == NetworkStatus.connected) ref.invalidateSelf();
  });
  ref.onDispose(() => sub.close());

  // 先返回缓存数据
  final cached = await loadFromCache();
  if (cached != null) {
    yield cached;
  }

  // 再返回网络数据
  try {
    final data = await ref.read(apiServiceProvider).getConfig();
    await saveToCache(data);
    yield data;
  } catch (e) {
    // 处理错误
  }
}
```

### 带参数的 Provider

```dart
@riverpod
FutureOr<UserModel?> userDetail(
  Ref ref, {
  required String userId,
}) async {
  // 监听事件，数据更新时重新计算
  final sub = eventBus.on<UserUpdatedEvent>().listen((event) {
    if (event.userId == userId) ref.invalidateSelf();
  });
  ref.onDispose(() => sub.cancel());

  return ref.watch(userRepositoryProvider).getById(userId);
}

// 使用
final user = ref.watch(userDetailProvider(userId: '123'));
```

### Freezed 状态类

```dart
@freezed
class ProfileEditState with _$ProfileEditState {
  const factory ProfileEditState({
    @Default('') String name,
    @Default('') String bio,
    String? avatarUrl,
    @Default(AsyncState.idle()) AsyncState<void> saveState,
  }) = _ProfileEditState;
}

@riverpod
class ProfileEditNotifier extends _$ProfileEditNotifier {
  @override
  ProfileEditState build() {
    var initialState = const ProfileEditState();

    final profile = ref.read(currentProfileProvider);
    if (profile != null) {
      initialState = ProfileEditState(
        name: profile.name,
        bio: profile.bio ?? '',
        avatarUrl: profile.avatarUrl,
      );
    }

    return initialState;
  }

  void updateName(String value) {
    state = state.copyWith(name: value);
  }

  void updateBio(String value) {
    state = state.copyWith(bio: value);
  }

  Future<void> save() async {
    state = state.copyWith(saveState: const AsyncState.loading());
    try {
      await ref.read(apiServiceProvider).updateProfile(
        name: state.name,
        bio: state.bio,
      );
      state = state.copyWith(saveState: const AsyncState.success(null));
    } catch (e) {
      state = state.copyWith(saveState: AsyncState.error(e));
    }
  }
}
```

## Provider 使用

### ref.watch() - 必须配合 select() 使用

**核心规则**：除非是基础类型或需要处理 AsyncValue 状态，否则**必须**使用 `select()` 精确订阅。

```dart
class UserProfilePage extends HookConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ✅ 正确 - 使用 select 精确订阅
    final userName = ref.watch(currentUserProvider.select((user) => user?.name));
    final userAvatar = ref.watch(currentUserProvider.select((user) => user?.avatarUrl));
    final userBio = ref.watch(currentUserProvider.select((user) => user?.bio));
    
    // ✅ 正确 - 基础类型可以不用 select
    final count = ref.watch(counterProvider);
    
    // ❌ 错误 - 直接 watch 整个对象
    // final user = ref.watch(currentUserProvider);
    // final userName = user?.name;

    return Column(
      children: [
        Text(userName ?? 'Guest'),
        if (userAvatar != null) CircleAvatar(backgroundImage: NetworkImage(userAvatar)),
        Text(userBio ?? ''),
        Text('Count: $count'),
      ],
    );
  }
}
```

**为什么必须使用 select()**：
- 避免不必要的重建：只有订阅的字段变化时才重建
- 提升性能：减少 Widget 树的重建范围
- 更清晰的依赖关系：明确 Widget 依赖哪些数据

**例外情况**（可以不用 select）：
```dart
// ✅ 基础类型
final count = ref.watch(counterProvider);
final name = ref.watch(userNameProvider);

// ✅ 需要处理异步状态
final userAsync = ref.watch(userProvider);
return switch (userAsync) {
  AsyncData(:final value) => Text(value.name),
  AsyncLoading() => CircularProgressIndicator(),
  AsyncError(:final error) => Text('Error: $error'),
};

// ✅ 确实需要监听整个对象的所有字段
final messages = ref.watch(messageListProvider);
return ListView.builder(
  itemCount: messages.length,
  itemBuilder: (context, index) => MessageTile(data: messages[index]),
);
```

### ref.read() - 一次性读取

```dart
void _checkUpgrade() async {
  // 一次性读取，不监听变化
  final info = await ref.read(appUpgradeProvider.future);
  if (info != null && mounted) {
    showUpgradeDialog(context, info);
  }
}

void _logout() {
  // 调用 notifier 方法
  ref.read(currentUserProvider.notifier).delete();
}
```

### ref.listen() - 监听并执行副作用

```dart
@riverpod
class UserProfile extends _$UserProfile {
  @override
  UserProfileModel? build() {
    // 监听用户状态变化
    final sub = ref.listen(currentUserProvider, (previous, next) {
      if (next == null) delete();
      if (previous == null && next != null) refresh();
    });
    ref.onDispose(sub.close);

    return loadFromCache();
  }
}
```

### listenSelf() - 监听自身状态

```dart
@Riverpod(keepAlive: true)
class CurrentUser extends _$CurrentUser {
  @override
  UserModel? build() {
    // 监听自身状态变化，执行副作用
    listenSelf((previous, next) {
      if (previous == next) return;

      // 登录/登出事件
      if (previous == null && next != null) {
        onUserLogin(next.id);
      } else if (previous != null && next == null) {
        onUserLogout();
      }
    });

    return null;
  }
}
```

### ref.invalidateSelf() - 重新计算

```dart
@riverpod
FutureOr<int> unreadCount(Ref ref) async {
  final eventBus = getIt<EventBus>();

  // 收到事件时重新计算
  final sub = eventBus.on<MessageListUpdated>().listen((event) {
    ref.invalidateSelf();
  });

  ref.onDispose(() => sub.cancel());

  final items = await ref.watch(messageRepositoryProvider).getAll();
  return items.fold<int>(0, (sum, c) => sum + c.unreadCount);
}
```

### ref.onDispose() - 清理资源

```dart
@Riverpod(keepAlive: true)
SocketClient socketClient(Ref ref) {
  final client = SocketClient(
    token: ref.watch(currentUserProvider.select((v) => v?.token ?? '')),
  );
  client.connect();

  // provider 销毁时清理
  ref.onDispose(client.dispose);

  return client;
}
```

## Widget 类型

### ConsumerWidget

```dart
class MyApp extends ConsumerWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return CupertinoApp.router(
      routerConfig: ref.watch(routerProvider),
    );
  }
}
```

### HookConsumerWidget

```dart
class DataSyncScope extends HookConsumerWidget {
  const DataSyncScope({super.key, required this.child});

  final Widget child;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final userId = ref.watch(currentUserProvider.select((e) => e?.id ?? ''));

    void syncData() {
      if (userId.isEmpty) return;
      ref.read(dataSyncServiceProvider).syncAll();
    }

    // 使用 hooks
    useEffect(() {
      syncData();
      return null;
    }, [userId]);

    return child;
  }
}
```

### Consumer（局部监听）

```dart
ListView.builder(
  itemBuilder: (context, index) {
    return Consumer(
      builder: (context, ref, child) {
        final item = ref.watch(itemProvider(index));
        return ListTile(title: Text(item.name));
      },
    );
  },
)
```

## 状态管理模式

### 全局状态

```dart
// 用户状态
@Riverpod(keepAlive: true)
class CurrentUser extends _$CurrentUser {
  @override
  UserModel? build() {
    return loadFromCache();
  }

  void save(UserModel? value) {
    saveToCache(value);
    state = value;
  }
}

// 派生状态
@Riverpod(keepAlive: true)
bool isLoggedIn(Ref ref) {
  return ref.watch(currentUserProvider) != null;
}

@Riverpod(keepAlive: true)
bool isGuestUser(Ref ref) {
  return ref.watch(currentUserProvider.select((e) => e?.isGuest ?? true));
}
```

### 页面级状态

```dart
@riverpod
class ChatNotifier extends _$ChatNotifier {
  @override
  ChatState build(String chatId) {
    final messageRepo = ref.watch(messageRepositoryProvider);

    // 监听设置变化
    final settingsSub = ref.listen(
      chatSettingsProvider(chatId),
      (previous, next) {
        if (previous?.showTimestamp != next.showTimestamp) {
          refresh();
        }
      },
    );

    // 初始化
    Future.microtask(() async {
      _loadInitial(chatId);
    });

    ref.onDispose(() {
      settingsSub.close();
    });

    return const ChatState(messages: []);
  }

  void refresh() async {
    // 刷新逻辑
  }

  void _loadInitial(String chatId) async {
    // 加载数据
  }
}
```

### 异步数据处理

```dart
@riverpod
class UserFeedNotifier extends _$UserFeedNotifier {
  @override
  List<FeedItemModel> build(String userId, {int limit = 10}) {
    bool isDisposed = false;
    ref.onDispose(() => isDisposed = true);

    // 立即加载本地数据
    Future.microtask(() => _loadData());

    // 延迟同步网络数据
    Future.delayed(const Duration(seconds: 1), () async {
      if (isDisposed) return;
      final success = await ref.read(dataSyncServiceProvider).syncFeed(userId);
      if (isDisposed) return;
      if (success) _loadData();
    });

    return [];
  }

  void _loadData() async {
    final items = await ref
        .read(feedRepositoryProvider)
        .getByUserId(userId, limit: limit);
    state = items;
  }
}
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
// current_user_provider.g.dart
String _$currentUserHash() => r'c488a1be27299353e712226b6da2df3a726dba60';

@ProviderFor(CurrentUser)
final currentUserProvider = NotifierProvider<CurrentUser, UserModel?>.internal(
  CurrentUser.new,
  name: r'currentUserProvider',
  debugGetCreateSourceHash: _$currentUserHash,
  dependencies: null,
  allTransitiveDependencies: null,
);

typedef _$CurrentUser = Notifier<UserModel?>;
```

## 最佳实践

### 1. Provider 命名规范

```dart
// ✅ 推荐
@riverpod
class CurrentUser extends _$CurrentUser { }  // currentUserProvider

@riverpod
FutureOr<Config> appConfig(Ref ref) { }  // appConfigProvider

// ❌ 避免
@riverpod
class User extends _$User { }  // 太通用
```

### 2. keepAlive 使用

```dart
// ✅ 全局状态、单例服务
@Riverpod(keepAlive: true)
class CurrentUser extends _$CurrentUser { }

// ✅ 页面级状态、临时数据
@riverpod
class ChatNotifier extends _$ChatNotifier { }
```

### 3. ref.watch 必须配合 select()

```dart
// ✅ 精确订阅需要的字段
final name = ref.watch(currentUserProvider.select((u) => u?.name ?? ''));
final avatar = ref.watch(currentUserProvider.select((u) => u?.avatarUrl));
final isVip = ref.watch(currentUserProvider.select((u) => u?.isVip ?? false));

// ❌ 禁止直接 watch 整个对象（除非确实需要所有字段）
final user = ref.watch(currentUserProvider);
final name = user?.name ?? '';
```

### 4. 避免在 build 中使用 read()

```dart
// ❌ 错误 - 不会监听变化
Widget build(BuildContext context, WidgetRef ref) {
  final name = ref.read(currentUserProvider.select((u) => u?.name));
  return Text(name ?? '');
}

// ✅ 正确 - 使用 watch + select
Widget build(BuildContext context, WidgetRef ref) {
  final name = ref.watch(currentUserProvider.select((u) => u?.name));
  return Text(name ?? '');
}
```

### 5. 清理资源

```dart
@riverpod
SocketClient socketClient(Ref ref) {
  final client = SocketClient();
  client.connect();
  ref.onDispose(client.dispose);
  return client;
}
```

### 6. 处理异步状态

```dart
// ✅ 使用 switch 表达式（项目规范）
final userAsync = ref.watch(userProvider);
return switch (userAsync) {
  AsyncData(:final value) => Text(value.name),
  AsyncLoading() => const CircularProgressIndicator(),
  AsyncError(:final error) => Text('Error: $error'),
};

// ✅ 只需要值时用 valueOrNull
final info = ref.watch(appUpgradeProvider).valueOrNull;
if (info != null) return UpgradeButton(info);
```

## 常见问题

### Provider 未生成
运行 `dart run build_runner build --delete-conflicting-outputs`

### 状态未更新
检查是否使用 `ref.watch()` 而不是 `ref.read()`

### 内存泄漏
确保使用 `ref.onDispose()` 清理订阅和资源

### 过度重建
使用 `select()` 精确订阅需要的字段，避免整个对象变化都触发重建

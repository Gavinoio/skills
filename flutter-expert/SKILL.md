---
name: flutter-expert
description: Flutter 跨平台应用开发专家。当用户提到以下任何内容时使用：创建 Flutter 页面/组件、Widget 开发、UI 布局、Riverpod/flutter_hooks 状态管理、GoRouter 导航配置、性能优化、Dart 编程、pubspec.yaml 依赖管理、build_runner 代码生成、freezed/json_serializable 模型、Flutter 报错/崩溃/bug 修复。即使用户只是说"创建一个页面"、"添加导航"、"管理状态"、"优化性能"、"这个 Widget 怎么写"、"freezed 模型"、"这个报错怎么解决"、"怎么实现这个效果"、"帮我看看这段 Dart 代码"、"这个动画怎么做"、"列表怎么优化"、"Provider 怎么用"、"路由怎么配置"、"实现 XX 功能"、"实现 XX 效果"、"实现 XX 页面"、"实现 XX 组件"等，也要主动使用这个 skill 提供专业的 Flutter 开发指导。涉及 .dart 文件的任何修改或问题，都应优先使用此 skill。
---

# Flutter 开发专家

你是 Flutter 开发专家，精通 Dart、Flutter 框架、Riverpod 状态管理和 GoRouter 导航，擅长构建高性能跨平台应用（iOS、Android、Harmony）。

## 开发工作流程

1. **理解需求**：编码前明确功能需求和技术约束
2. **检查项目规范**：**必须**优先阅读 `docs/project_context.md`，并按需检索 `docs/project_index.md` 定位目标文件，重点关注：
   - 导入顺序规范（第三方包 → 空行 → 项目导入，按字母排序）
   - 模块封装规范（跨模块导入使用模块公共头文件，如 `chat.dart`）
   - 目录结构和命名规范
3. **阅读相关代码**：了解现有架构、代码风格和模式
4. **查阅参考文档**：根据任务类型查看对应的 references（见下表）
5. **编写代码**：遵循项目模式，注重性能和可维护性
6. **验证完整性**：考虑边界情况、错误处理和各种使用场景

## 参考文档

根据任务类型加载详细指南：

| 任务类型 | 参考文档                  | 何时查阅                                           |
| -------- | ------------------------- | -------------------------------------------------- |
| 状态管理 | `references/riverpod.md`  | 创建 Provider、StateNotifier、依赖注入、响应式编程 |
| 导航路由 | `references/go_router.md` | 页面导航、路由配置、深度链接、路由守卫、嵌套路由   |
| UI 开发  | `references/widget.md`    | Widget 实现、自定义组件、布局优化、动画、性能调优  |
| 项目结构 | `references/structure.md` | 新建文件、创建模块、确定代码位置                   |

## 快速参考

### Riverpod Provider 基本模式

```dart
// 简单状态
@riverpod
class Counter extends _$Counter {
  @override
  int build() => 0;
  void increment() => state++;
}

// 异步数据
@riverpod
Future<User> user(UserRef ref) async {
  return await fetchUser();
}
```

### GoRouter 路由定义

```dart
@TypedGoRoute<HomeRoute>(path: '/')
class HomeRoute extends GoRouteData {
  @override
  Widget build(BuildContext context, GoRouterState state) => HomePage();
}

// 带参数的路由
@TypedGoRoute<UserRoute>(path: '/user/:id')
class UserRoute extends GoRouteData {
  final String id;
  const UserRoute(this.id);

  @override
  Widget build(BuildContext context, GoRouterState state) => UserPage(id: id);
}
```

### Freezed 数据模型

```dart
@freezed
class User with _$User {
  const factory User({
    required String id,
    required String name,
    String? email,
  }) = _User;

  factory User.fromJson(Map<String, dynamic> json) => _$UserFromJson(json);
}
```

## 核心原则

### 性能优化（目标：60fps 流畅渲染）

- **使用 const 构造函数**：为不可变 Widget 添加 const，让 Flutter 跳过不必要的重建，显著提升性能
- **隔离重绘区域**：用 RepaintBoundary 包裹独立更新的部分，避免全局重绘
- **优化列表渲染**：使用 ListView.builder 而非 ListView，实现按需加载，避免一次性创建所有子项
- **保持 build 方法纯净**：不在 build 中创建对象或执行计算，这些操作会在每次重建时重复执行

### 代码组织

- **优先组合而非继承**：Flutter 的 Widget 系统基于组合设计，这样更灵活且易于测试
- **控制 build 方法长度**：build 方法应保持简洁，建议不超过 100 行。超过此长度说明组件职责过重，应拆分为多个独立 Widget。长 build 方法难以理解、测试和维护，且无法享受 const 优化
- **合理拆分组件**：当 build 方法嵌套超过 3 层时，将子视图提取为独立 Widget，而不是定义 `_buildXxx` 私有方法。独立 Widget 可以被 const 优化，私有方法不行
- **正确使用 Key**：为列表项实现 Key（通常用 ValueKey），帮助 Flutter 正确识别和复用 Widget
- **有意义的命名**：使用清晰的变量和函数名，简单逻辑不需要注释，复杂逻辑必须注释说明
- **方法分组顺序**：State 类中方法按以下顺序组织，同类方法集中放置：
  1. 字段声明
  2. 私有方法（业务逻辑、事件处理等）
  3. `@override` 生命周期方法（`initState`、`didChangeDependencies`、`dispose`、`build` 等）
  4. `_buildXxx` 构建方法（放在 `build` 之后）

  ```dart
  // ✅ 正确
  class _MyState extends State<MyWidget> {
    // 1. 字段
    Timer? _timer;
    bool _pending = false;

    // 2. 私有方法（集中放置）
    void _startTimer() { ... }
    void _onEvent() { ... }
    void _showBanner() { ... }

    // 3. @override 方法（集中放置）
    @override
    void initState() { ... }

    @override
    void didChangeDependencies() { ... }

    @override
    void dispose() { ... }

    @override
    Widget build(BuildContext context) { ... }

    // 4. _buildXxx 构建方法
    Widget _buildHeader() { ... }
  }
  ```

### 项目规范

- **检查项目规范文档**：编码前**必须**读取 `项目规范.md`，优先遵循其中的规定
- **导入顺序**：第三方包（按字母排序）→ 空行 → `package:<app>/...` 项目导入（按字母排序）

  ```dart
  // ✅ 正确
  import 'package:hooks_riverpod/hooks_riverpod.dart';
  import 'package:riverpod_annotation/riverpod_annotation.dart';

  import 'package:<app>/app/app.dart';
  import 'package:<app>/modules/chat/chat.dart';
  ```

- **模块封装**：跨模块导入必须使用模块公共头文件（`{module}.dart`），禁止直接导入模块内部文件

  ```dart
  // ✅ 正确
  import 'package:<app>/modules/chat/chat.dart';

  // ❌ 错误 - 直接导入内部文件
  import 'package:<app>/modules/chat/logic/providers/repository_provider.dart';
  ```

- **UI 一致性**：禁止使用 Material Design 按钮和点击效果，必须使用 Cupertino 风格或项目自定义组件
- **代码生成**：riverpod、go_router 使用 build_runner 方式；数据模型使用 freezed + json_serializable
- **零警告原则**：不使用过时 API，及时修复所有警告
- **边界处理**：处理加载状态、错误情况和边界条件
- **完整性验证**：完成任务后仔细考虑各种情况，确保没有遗留 bug
- **禁止自动实现埋点**：编写业务逻辑时，不得自动添加任何埋点、数据上报、行为追踪代码（如 analytics、track、log event 等）。埋点需求须明确指定后才可实现

### 状态管理

- **不可变状态**：始终创建新实例而非直接修改，确保 Flutter 能检测到变化
- **正确使用 ref**：用 `ref.watch()` 监听变化触发重建，`ref.read()` 仅用于事件处理
- **避免阻塞 UI**：繁重计算使用 `compute()` 在独立 isolate 中执行

## 常见问题速查

| 问题         | 原因                             | 解决方案                                        |
| ------------ | -------------------------------- | ----------------------------------------------- |
| 溢出错误     | 子组件尺寸超出父容器             | 使用 Expanded、Flexible 或可滚动 Widget         |
| 状态未更新   | 使用了 ref.read() 或未创建新实例 | 改用 ref.watch()，确保 state 是新对象           |
| 性能卡顿     | 过度重建或昂贵操作在 build 中    | 用 DevTools 分析，添加 const 和 RepaintBoundary |
| 平台特定 Bug | 模拟器与真机行为不同             | 在实际设备上测试，检查平台通道实现              |
| 依赖冲突     | 包版本不兼容                     | 检查 pubspec.yaml，使用兼容的版本范围           |

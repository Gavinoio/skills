# Lovin Flutter 项目 AI 上下文与架构规范

> **[🔴 AI 核心指令 - START]**
> 你是一个辅助开发 Flutter 项目的大型语言模型。当你在新会话中读取到本文件时，意味着你已成功命中**项目记忆缓存**。
> **为了最大化节省 Token 并提高效率，请你严格遵守以下操作 SOP (标准操作规范)**：
> 1. **先读规则，再读索引**：`project_rules.md` 是**生成代码必须严格遵守的规则文档**；`project_index.md` 是**项目结构和文件定位索引文档**。不要混用两者职责。
> 2. **拒绝盲目搜索**：不要在所有目录中来回遍历。请先读取 `project_index.md`，通过模块入口、页面对照表、关键 provider / model 索引定位目标文件。
> 3. **最少文件读取**：定位到文件路径后，只读取目标文件和高度相关文件。不要默认读取 `.g.dart`、`.freezed.dart` 等生成文件，除非排查生成代码问题。
> 4. **生成代码必须遵守本文件**：创建、修改、重构代码时，必须严格按照本文件里的架构、命名、状态管理、UI 组件、性能约束执行，不得自行发明另一套规范。
> **[🔴 AI 核心指令 - END]**

---

## 0. 文档职责边界

- `docs/project_rules.md`：项目级规则文档。用于约束 AI / 开发者如何写代码、拆结构、组织 provider、使用组件、控制刷新范围。
- `docs/project_index.md`：项目级索引文档。用于快速定位模块、页面、provider、model、常用组件，不承载规则定义。
- 新会话推荐读取顺序：
1. 先读 `project_rules.md`
2. 再读 `project_index.md`
3. 最后只打开必要文件

## 0.1 执行优先级

- 当 `project_rules.md` 与局部文件写法冲突时，优先遵守 `project_rules.md`
- 当 `project_index.md` 与实际代码不一致时，以实际代码为准，并在完成工作后同步更新索引
- 生成代码时，不允许为了省事绕开本文件中的规则约束

## 1. 技术栈与核心依赖 (Tech Stack & Dependencies)
本项目的核心技术选型如下：
- **Flutter SDK**: `^3.8.1`
- **状态管理**: [Riverpod](https://pub.dev/packages/hooks_riverpod) (`hooks_riverpod`, `riverpod_annotation`), 以及 `flutter_hooks`.
- **路由**: [GoRouter](https://pub.dev/packages/go_router) (`go_router`, `go_router_builder`).
- **网络请求**: [Dio](https://pub.dev/packages/dio) + [Retrofit](https://pub.dev/packages/retrofit).
- **本地存储**: `shared_preferences`, `hive_ce`, `sqflite`, `flutter_secure_storage`.
- **数据模型**: `freezed_annotation`, `json_annotation`.
- **UI & 动画**: `extended_image` (网络图片), `skeletonizer` (骨架屏), `flutter_animate` (动画).

## 2. 目录结构与模块规范 (Architecture & Structure)
项目采用 **Feature-First (按功能模块划分)** 架构，主战场在 `lib/` 下：

- **`lib/app/`**: 全局级初始化及配置。包含常量(`constants/`)、路由注册(`router.dart`)、事件总线(`events/`)、全局级 Providers 和**核心自定义颜色主题配置(`theme.dart`)**。
- **`lib/common/`**: 跨模块级通用基础能力。纯 UI 组件如 `custom_switch.dart`、弹窗等均在 `widgets/`，基础扩展法在 `extensions/` 下。
- **`lib/models/`**: 全能模型层，基于 `@freezed` 和 `@JsonSerializable()` 的不可变数据结构。
- **`lib/network/`**: `api_client.dart` 封装所有的 Retrofit 接口契约，`interceptors/` 为拦截器逻辑。
- **`lib/modules/`**: **核心业务逻辑聚集地**。例如 `login`, `home` 等。
  - **`logic/`**: Providers, 控制器 (Controllers), 和行为 (Actions)。UI 层需要的数据或点击事件必须从这里发散。
  - **`ui/`**: 原则上是 Dumb View (展示层)，通常是继承自 `HookConsumerWidget` 控制页面刷新。

## 3. 编码规范约定 (Coding Guidelines)

1. **状态提取机制**：禁止在 UI `build` 方法里塞满业务和网络请求。网络接口通过 `ref.read(apiClientProvider).xxx()` 放在 logic 层的 Provider 中，UI 层仅仅用 `ref.watch(xxxProvider)` 绑定状态。
2. **生码工作流**：任何路由、模型修改或带注解 Provider 的创建，都要运行 `build_runner` 生成结尾带有 `.g.dart` 或 `.freezed.dart` 的代码文件。
   - 所有 Riverpod Provider / Notifier 统一优先使用代码生成方式定义（如 `@riverpod`、`@Riverpod`），不要新增手写 `StateNotifierProvider` / `NotifierProvider` / `AsyncNotifierProvider` 作为常规写法。
   - 所有状态类统一优先使用 `freezed` 定义，不要继续手写可变状态模型和手写 `copyWith`。
3. **UI与主题 (AppColors)**：
   - 减少使用硬编码色彩（如 `Color(0xFF0000)`）。必须优先从当前上下文利用自定义扩展获取：`context.appColors.primary`, `context.appColors.text1`, `context.appColors.mainBackground` 等等。
   - 文字颜色、字号、字重必须优先复用 `lib/app/theme.dart` 及主题扩展中已有定义，不要在页面里随意新增一套文本样式。
   - 所有通用样式、内边距，必须优先复用 `lib/common/widgets/` 或 `lib/app/widgets/` 内的现有组件以保持 App 视觉一致性。
   - **字重写法统一**：由于项目自定义扩展对字重做了额外判断，UI 代码中不要直接写 `FontWeight.w500` / `FontWeight.w600`；统一改为使用 `FontWeightExt.medium` / `FontWeightExt.semiBold`。
   - 新建页面的顶部栏统一优先使用项目公共组件 `MAppBar`，不要直接新写原生 `AppBar`。
   - 页面底部主操作按钮统一优先使用项目规范组件 `BottomFlatingButton`，保持高度、留白和交互一致。
   - 可点击组件默认优先使用 `CupertinoButton` 提供统一点击态；只有明确不需要点击反馈时才使用 `GestureDetector`。
4. **模型命名规范**：
   - 所有模型类型命名统一使用 `xxxModel` 结尾，避免同一语义下同时出现非 `Model` 后缀与 `Model` 后缀的混用情况。
5. **模块边界与导入规范**：
   - 跨模块导入时，必须优先使用目标模块的公共头文件 `package:lovin/modules/{module}/{module}.dart`，禁止直接导入其他模块内部的 `logic/`、`ui/`、`services/`、`providers/` 文件。
   - 如果确实需要跨模块使用某个内部类型或 provider，应先将其导出到对应模块的 `{module}.dart` 头文件，再从头文件导入。
   - 同模块内部可以按需引用相对路径，但仍需保持依赖方向清晰，避免 UI 直接跨层读不该耦合的实现文件。
5. **页面结构与可维护性**：
   - `build` 方法过长时必须拆分，优先提取为独立 Widget，而不是在一个页面里堆很多布局代码。
   - 当布局嵌套层级明显过深、出现一层包一层难以阅读时，要继续拆分子 Widget，避免形成难维护的巨型 build。
   - Widget 内不要保留大量 `_buildXxx` 私有构建方法；优先使用职责清晰的独立 Widget 文件或局部私有 Widget。
   - Provider、状态类、控制器等命名应以资源语义或领域语义为中心，避免滥用 `pageXxx` 这类只绑定单一页面的命名；如果状态本质上是陪伴会话、列表、详情、选择器等公共资源，应直接以这些语义命名。
6. **Mock 数据约束**：
   - Mock 数据仅用于骨架屏、占位态或开发期演示，不得混入正式业务数据流。
   - 需要 Mock 数据时，统一放到对应的 provider / logic 文件中管理，不要直接散落在页面 Widget 里写临时假数据。
7. **规则执行要求**：
   - 本文件中的规则默认适用于整个项目，不是仅供参考。
   - 生成代码、重构代码、修复问题时，应主动对照本文件执行，而不是等用户逐条提醒。
   - 如果现有老代码与本规范不一致，新写代码必须优先向规范靠拢；涉及改动范围较大的兼容问题时，再单独说明取舍。

## 4. 性能与组件复用 (Performance & Caching)
- **长列表**：不使用无休止累加渲染的 ListView，改用 `infinite_scroll_pagination` 处理带分页状态的长列表。
- **等待刷新**：占位时利用 `skeletonizer` 包裹元素产生骨架加载动画，而不是让界面空白甚至闪烁。
- **骨架屏数据来源**：骨架屏所需的 Mock 数据同样由 provider 提供，UI 只负责消费状态和渲染，不直接拼装假数据。
- **按需刷新**：Riverpod 提取属性监听，请使用 `select` 语法（比如 `ref.watch(userProvider.select((user) => user.name))`），大幅压缩因不相关状态更新导致的重复渲染带来的性能掉帧。
- **缩小监听范围**：在 Widget 中使用 `ref.watch` 时，优先结合 `select` / `selectAsync` 监听真正需要的字段，避免直接监听整份 provider 状态后在 build 中二次取字段，尤其是列表项、叶子组件、颜色样式组件和高频重建区域。
- **缩小刷新范围**：当页面需要多个状态切片时，优先把不同字段拆到更小的子 Widget 中分别监听，不要把整页依赖堆在一个 `build` 里，导致任意字段变动都触发大范围刷新。
- **AsyncValue 渲染写法**：禁止继续使用 `xxxAsync.when(...)` 渲染 UI，统一改用 `switch (xxxAsync) { ... }` 的模式匹配写法；必要时补 `_ => ...` 兜底分支，避免出现非穷尽匹配。

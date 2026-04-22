# Widget 开发指南

> 参考资料: Flutter专家
> 何时加载: 实现ui，性能优化

## 1. 局部状态处理

### StatefulWidget 使用场景

适合需要复杂生命周期管理的场景：

```dart
class CustomSwitch extends StatefulWidget {
  const CustomSwitch({
    super.key,
    required this.value,
    required this.onChanged,
    this.activeColor,
    this.inactiveColor,
    this.width = 50,
    this.height = 30,
  });

  final bool value;
  final ValueChanged<bool> onChanged;
  final Color? activeColor;
  final Color? inactiveColor;
  final double width;
  final double height;

  @override
  State<CustomSwitch> createState() => _CustomSwitchState();
}

class _CustomSwitchState extends State<CustomSwitch>
    with SingleTickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _animation;

  @override
  void initState() {
    super.initState();
    // 初始化动画控制器
    _controller = AnimationController(
      duration: const Duration(milliseconds: 200),
      vsync: this,
    );
    _animation = CurvedAnimation(
      parent: _controller,
      curve: Curves.easeInOut,
    );
    // 根据初始状态设置动画值
    if (widget.value) {
      _controller.value = 1.0;
    }
  }

  @override
  void didUpdateWidget(CustomSwitch oldWidget) {
    super.didUpdateWidget(oldWidget);
    // 监听 props 变化，更新动画
    if (widget.value != oldWidget.value) {
      if (widget.value) {
        _controller.forward();
      } else {
        _controller.reverse();
      }
    }
  }

  @override
  void dispose() {
    // 清理资源
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final activeColor = widget.activeColor ?? Theme.of(context).colorScheme.primary;
    final inactiveColor = widget.inactiveColor ?? const Color(0xFFE5E5E5);
    final handleSize = widget.height - 4;

    return GestureDetector(
      onTap: () => widget.onChanged(!widget.value),
      child: AnimatedBuilder(
        animation: _animation,
        builder: (context, child) {
          final backgroundColor = Color.lerp(
            inactiveColor,
            activeColor,
            _animation.value,
          ) ?? inactiveColor;
          final handlePosition = _animation.value * (widget.width - handleSize - 4);

          return Container(
            width: widget.width,
            height: widget.height,
            decoration: BoxDecoration(
              color: backgroundColor,
              borderRadius: BorderRadius.circular(widget.height / 2),
            ),
            child: Stack(
              children: [
                Positioned(
                  left: 2 + handlePosition,
                  top: 2,
                  child: Container(
                    width: handleSize,
                    height: handleSize,
                    decoration: const BoxDecoration(
                      color: Colors.white,
                      shape: BoxShape.circle,
                    ),
                  ),
                ),
              ],
            ),
          );
        },
      ),
    );
  }
}
```

**使用场景**：
- 需要 `initState` 初始化资源（AnimationController、监听器等）
- 需要 `didUpdateWidget` 监听 props 变化并响应
- 需要 `dispose` 清理资源（Controller、订阅、监听器）
- 需要 `SingleTickerProviderStateMixin` 或 `TickerProviderStateMixin`

### HookWidget 使用（推荐）

更简洁的状态管理方式：

```dart
class AnimatedTranslate extends HookWidget {
  const AnimatedTranslate({
    super.key,
    required this.offset,
    required this.duration,
    required this.child,
  });

  final Offset offset;
  final Duration duration;
  final Widget child;

  @override
  Widget build(BuildContext context) {
    // 创建动画控制器
    final animationController = useAnimationController(duration: duration);

    // 创建状态变量
    final currentOffset = useState(offset);
    final previousOffset = useRef(offset);
    final previousDuration = useRef(duration);

    // 监听变化
    useEffect(() {
      if (offset != previousOffset.value || duration != previousDuration.value) {
        if (duration.inMilliseconds == 0) {
          currentOffset.value = offset;
        } else {
          final tween = Tween<Offset>(begin: currentOffset.value, end: offset);
          final animation = tween.animate(
            CurvedAnimation(parent: animationController, curve: Curves.decelerate),
          );

          animation.addListener(() {
            currentOffset.value = animation.value;
          });

          animationController.reset();
          animationController.forward();
        }
        previousOffset.value = offset;
        previousDuration.value = duration;
      }
      return null;
    }, [offset, duration]);

    return Transform.translate(offset: currentOffset.value, child: child);
  }
}
```

### HookConsumerWidget（Hooks + Riverpod）

```dart
class UserProfileView extends HookConsumerWidget {
  const UserProfileView({super.key, required this.data, required this.panelPosition});

  final UserModel data;
  final ValueNotifier<PanelPosition> panelPosition;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 监听 ValueNotifier
    useValueListenable(panelPosition);

    // 创建控制器
    final controller = useScrollController();
    final scrollPosition = useState(0.0);

    // 监听滚动
    useEffect(() {
      void listener() {
        scrollPosition.value = controller.position.pixels;
      }
      controller.addListener(listener);
      return () => controller.removeListener(listener);
    }, [controller]);

    return SingleChildScrollView(
      controller: controller,
      physics: ClampingScrollPhysics(
        parent: panelPosition.value == PanelPosition.min || scrollPosition.value != 0
            ? const AlwaysScrollableScrollPhysics()
            : const NeverScrollableScrollPhysics(),
      ),
      child: Column(children: [/* ... */]),
    );
  }
}
```

### 局部状态 vs 全局状态

**局部状态（HookWidget/StatefulWidget）**：
- UI 临时状态（输入框内容、动画状态、展开/收起）
- 不需要跨页面共享
- 快速响应的交互状态

**全局状态（Riverpod）**：
- 需要跨页面共享的数据
- 需要持久化的数据
- 需要复杂业务逻辑的数据

## 2. const 合理使用

### const 构造函数

```dart
class FeedListPage extends HookConsumerWidget {
  const FeedListPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Container(
      decoration: const BoxDecoration(color: Color(0xFFFAFAFA)),
      child: CustomScrollView(
        physics: const AlwaysScrollableScrollPhysics(
          parent: BouncingScrollPhysics()
        ),
        slivers: [
          const SliverToBoxAdapter(child: FeedHeaderWidget()),
          const SliverToBoxAdapter(child: NotifyWidget()),
          SliverList(
            delegate: SliverChildBuilderDelegate((context, index) {
              final item = state.items[index];
              return FeedItem(key: ValueKey(item.id), data: item);
            }, childCount: state.items.length),
          ),
          if (!state.hasMore && state.items.isNotEmpty)
            const SliverToBoxAdapter(child: NoMoreWidget()),
          if (state.isLoading && state.items.isNotEmpty)
            const SliverToBoxAdapter(
              child: SizedBox(
                height: 30,
                child: Center(child: CupertinoActivityIndicator()),
              ),
            ),
        ],
      ),
    );
  }
}
```

### const 使用规则

**✅ 使用 const**：
```dart
// 不变的 Widget
const SizedBox()
const Spacer()
const SizedBox(height: 30)
const Divider()

// 不变的装饰
const BoxDecoration(color: Color(0xFFFAFAFA))
const EdgeInsets.symmetric(vertical: 16, horizontal: 16)
const BorderRadius.all(Radius.circular(12))

// 不变的 Key
const Key('feed_list_page')

// 不变的 Physics
const AlwaysScrollableScrollPhysics(parent: BouncingScrollPhysics())

// 不变的 Duration
const Duration(milliseconds: 500)

// 不变的 TextStyle
const TextStyle(fontSize: 14, color: Color(0xFFA0A0A0))
```

**❌ 不使用 const**：
```dart
// 包含动态值
SizedBox(height: MediaQuery.paddingOf(context).bottom)

// 包含变量
BoxDecoration(color: context.appColors.text1)

// 包含计算结果
ValueKey(item.id)

// 包含动态参数
FeedItem(key: ValueKey(item.id), data: item)

// 包含函数调用
Text(user.name)
```

### const 优化示例

```dart
class FeedItem extends ConsumerStatefulWidget {
  const FeedItem({super.key, required this.data});  // ✅ const 构造函数

  final FeedItemModel data;

  @override
  ConsumerState<FeedItem> createState() => _FeedItemState();
}

class _FeedItemState extends ConsumerState<FeedItem> {
  @override
  Widget build(BuildContext context) {
    return Container(
      padding: const EdgeInsets.symmetric(vertical: 16, horizontal: 16),  // ✅
      margin: const EdgeInsets.fromLTRB(0, 0, 0, 8),  // ✅
      color: Colors.white,
      child: Row(
        crossAxisAlignment: CrossAxisAlignment.start,
        spacing: 12,
        children: [
          UserAvatar(id: widget.data.ownerId),
          Expanded(
            child: Column(
              children: [
                Row(
                  children: [
                    TimeLabel(timestamp: widget.data.createTimeTs),
                    const Spacer(),  // ✅
                    ActionButton(data: widget.data),
                  ],
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

class _InteractionView extends ConsumerWidget {
  const _InteractionView({super.key, required this.data});  // ✅

  final FeedItemModel data;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    if (data.likes.isEmpty && data.comments.isEmpty) {
      return const SizedBox();  // ✅
    }
    return Container(/* ... */);
  }
}
```

## 3. flutter_hooks

### 常用 Hooks

#### useState - 创建状态

```dart
class SmartInput extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final isInput = useState(false);
    final selectedIndex = useState(0);

    return GestureDetector(
      onTap: () {
        isInput.value = true;
        selectedIndex.value = 1;
      },
      child: Text('当前索引: ${selectedIndex.value}'),
    );
  }
}
```

#### useEffect - 处理副作用

```dart
class _Placeholder extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final currentIndex = useState(0);

    useEffect(() {
      // 定时器
      final timer = Timer.periodic(const Duration(seconds: 2), (timer) {
        currentIndex.value = (currentIndex.value + 1) % 2;
      });

      // 清理函数
      return () => timer.cancel();
    }, []);  // 空依赖数组，只在初始化时运行

    return Text('索引: ${currentIndex.value}');
  }
}
```

#### useRef - 不触发重建的引用

```dart
class AnimatedTranslate extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final previousOffset = useRef(Offset.zero);
    final previousDuration = useRef(Duration.zero);

    useEffect(() {
      if (offset != previousOffset.value) {
        // 执行动画
        previousOffset.value = offset;
      }
      return null;
    }, [offset]);

    return Container();
  }
}
```

#### useAnimationController - 动画控制器

```dart
class AnimatedWidget extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final controller = useAnimationController(
      duration: const Duration(milliseconds: 500),
    );

    useEffect(() {
      controller.forward();
      return null;
    }, []);

    return FadeTransition(
      opacity: controller,
      child: child,
    );
  }
}
```

#### useFocusNode - 焦点节点

```dart
class _InputView extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final focusNode = useFocusNode();

    useEffect(() {
      focusNode.requestFocus();
      return null;
    }, []);

    return TextField(focusNode: focusNode);
  }
}
```

#### useScrollController - 滚动控制器

```dart
class ContentView extends HookConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final controller = useScrollController();
    final scrollPosition = useState(0.0);

    useEffect(() {
      void listener() {
        scrollPosition.value = controller.position.pixels;
      }
      controller.addListener(listener);
      return () => controller.removeListener(listener);
    }, [controller]);

    return SingleChildScrollView(
      controller: controller,
      child: Column(children: [/* ... */]),
    );
  }
}
```

#### useValueListenable - 监听 ValueNotifier

```dart
class PanelContentView extends HookConsumerWidget {
  final ValueNotifier<PanelPosition> panelPosition;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 监听 ValueNotifier 变化
    useValueListenable(panelPosition);

    return Container(
      color: panelPosition.value == PanelPosition.min
          ? Colors.white
          : Colors.grey,
    );
  }
}
```

#### useMemoized - 缓存计算结果

```dart
class _InputView extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final previousIsInput = usePrevious(isInput.value);

    // 缓存计算结果，只在依赖变化时重新计算
    final allowAnimation = useMemoized(
      () => previousIsInput == true && isInput.value == true,
      [previousIsInput, isInput.value],
    );

    return AnimatedContainer(
      duration: allowAnimation ? const Duration(milliseconds: 250) : Duration.zero,
      child: child,
    );
  }
}
```

#### usePrevious - 获取前一个值

```dart
class _InputView extends HookWidget {
  @override
  Widget build(BuildContext context) {
    final previousIsInput = usePrevious(isInput.value);

    useEffect(() {
      if (previousIsInput == false && isInput.value == true) {
        // 从 false 变为 true
        print('打开输入框');
      }
      return null;
    }, [isInput.value]);

    return Container();
  }
}
```

### Hooks 最佳实践

#### 1. 依赖数组

```dart
// ✅ 正确：指定依赖
useEffect(() {
  fetchData(userId);
  return null;
}, [userId]);

// ❌ 错误：缺少依赖
useEffect(() {
  fetchData(userId);  // userId 变化时不会重新执行
  return null;
}, []);

// ✅ 正确：空依赖数组，只在初始化时运行
useEffect(() {
  initializeApp();
  return null;
}, []);
```

#### 2. 清理函数

```dart
// ✅ 正确：返回清理函数
useEffect(() {
  final timer = Timer.periodic(const Duration(seconds: 1), (timer) {
    // ...
  });
  return () => timer.cancel();
}, []);

// ✅ 正确：清理监听器
useEffect(() {
  void listener() { /* ... */ }
  controller.addListener(listener);
  return () => controller.removeListener(listener);
}, [controller]);

// ✅ 正确：取消订阅
useEffect(() {
  final sub = eventBus.on<Event>().listen((event) { /* ... */ });
  return () => sub.cancel();
}, []);
```

#### 3. 避免过度使用

```dart
// ❌ 错误：不需要 useState
final name = useState(widget.name);  // 直接用 widget.name

// ✅ 正确：只在需要修改时使用
final isExpanded = useState(false);
```

## 4. Widget 组合和拆分

### 合理拆分原则

1. **单一职责**：每个 Widget 只负责一个功能
2. **可复用性**：可以在多处使用的逻辑拆分为独立 Widget
3. **可读性**：build 方法不超过 100 行
4. **性能**：拆分可以减少不必要的重建

### 拆分示例

```dart
// 主 Widget
class SmartInput extends HookWidget {
  const SmartInput({super.key});

  @override
  Widget build(BuildContext context) {
    final isInput = useState(false);
    final selectedIndex = useState(0);

    return AnimatedContainer(
      duration: const Duration(milliseconds: 250),
      child: Stack(
        children: [
          // 拆分为子 Widget
          Opacity(
            opacity: isInput.value ? 0.0 : 1.0,
            child: _PlaceholderView(
              onTap: (index) {
                isInput.value = true;
                selectedIndex.value = index;
              },
            ),
          ),
          AnimatedVisibilityTransition(
            visible: isInput.value,
            child: _InputView(
              isInput: isInput,
              selectedIndex: selectedIndex,
            ),
          ),
        ],
      ),
    );
  }
}

// 占位符 Widget（私有）
class _PlaceholderView extends HookWidget {
  const _PlaceholderView({super.key, required this.onTap});
  final ValueChanged<int> onTap;

  @override
  Widget build(BuildContext context) {
    final currentIndex = useState(0);

    useEffect(() {
      final timer = Timer.periodic(const Duration(seconds: 2), (timer) {
        currentIndex.value = (currentIndex.value + 1) % 2;
      });
      return () => timer.cancel();
    }, []);

    return GestureDetector(
      onTap: () => onTap(currentIndex.value),
      child: Text('选项 ${currentIndex.value}'),
    );
  }
}

// 输入 Widget（私有）
class _InputView extends HookWidget {
  const _InputView({
    super.key,
    required this.isInput,
    required this.selectedIndex,
  });

  final ValueNotifier<bool> isInput;
  final ValueNotifier<int> selectedIndex;

  @override
  Widget build(BuildContext context) {
    final focusNode = useFocusNode();

    useEffect(() {
      if (isInput.value && selectedIndex.value == 0) {
        focusNode.requestFocus();
      }
      return null;
    }, [isInput.value, selectedIndex.value]);

    return Column(
      children: [
        _SegmentedControl(
          selectedIndex: selectedIndex.value,
          onChanged: (index) => selectedIndex.value = index,
        ),
        PageTransitionSwitcher(
          child: selectedIndex.value == 0
              ? _TextInput(focusNode: focusNode)
              : const _ImageInput(),
        ),
      ],
    );
  }
}
```

## 5. 性能优化

### Key 的使用

```dart
// ✅ 列表项使用 ValueKey
ListView.builder(
  itemBuilder: (context, index) {
    final item = items[index];
    return FeedItem(
      key: ValueKey(item.id),  // 使用唯一 ID
      data: item,
    );
  },
)

// ✅ 切换 Widget 使用 ValueKey
PageTransitionSwitcher(
  child: Text(
    textList[currentIndex.value],
    key: ValueKey(currentIndex.value),  // 确保动画正确
  ),
)

// ✅ 固定 Widget 使用 const Key
VisibilityDetector(
  key: const Key('feed_list_page'),
  child: child,
)
```

### 避免不必要的重建

```dart
// ✅ 使用 const 构造函数
const SliverToBoxAdapter(child: FeedHeaderWidget())

// ✅ 拆分独立 Widget
class _InteractionView extends ConsumerWidget {
  const _InteractionView({super.key, required this.data});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // 只有 data 变化时才重建
    return Container(/* ... */);
  }
}

// ✅ 使用 select 精确监听
final name = ref.watch(currentUserProvider.select((u) => u?.name ?? ''));
```

### RepaintBoundary（按需使用）

```dart
// 复杂动画或频繁重绘的 Widget
RepaintBoundary(
  child: ComplexAnimatedWidget(),
)
```

## 最佳实践总结

1. **优先使用 HookWidget**，除非需要复杂生命周期
2. **合理使用 const**，提升性能
3. **合理拆分 Widget**，保持代码清晰
4. **使用正确的 Key**，确保列表和动画正确
5. **避免过度优化**，先保证功能正确

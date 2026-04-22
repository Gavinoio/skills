# 项目目录结构

> 参考资料: Flutter专家
> 何时加载: 新建文件、创建模块、不确定代码放哪里

## 整体结构

```
lib/
├── app/                   # 应用级配置和工具
│   ├── constants/         # 常量定义
│   ├── extensions/        # 扩展方法
│   ├── generated/         # 自动生成的资源文件
│   ├── local_storage/     # 本地存储
│   ├── providers/         # 全局Provider
│   ├── utils/             # 工具类
│   ├── widgets/           # 通用组件
│   ├── app.dart           # 应用配置导出
│   ├── exception.dart     # 异常处理
│   ├── global.dart        # 全局变量
│   └── theme.dart         # 主题配置
├── models/                # 数据模型
├── modules/               # 功能模块（按业务划分）
├── network/               # 网络层
├── app.dart               # 应用初始化逻辑
├── main.dart              # 应用入口
└── router.dart            # 路由配置
```

## 模块结构规范

每个功能模块应包含以下结构：

```
modules/{module_name}/
├── logic/                      # 业务逻辑层
│   ├── actions/                # 业务操作
│   ├── models/                 # 模块内数据模型
│   ├── providers/              # 模块内 Provider
│   ├── services/               # 业务服务
│   ├── utils/                  # 模块内工具类
│   └── logic.dart              # 统一导出文件
├── ui/                         # UI 层
│   ├── {page_name}_page.dart   # 页面文件
│   └── widgets/                # 模块内组件
├── doc/                        # 模块文档（可选）
└── {module_name}.dart          # 模块统一导出文件
```

## 文件组织原则

- **按功能模块划分**：相关功能放在同一模块下
- **分层清晰**：UI、业务逻辑、数据模型分离
- **统一导出**：每个模块提供统一的导出文件
- **避免循环依赖**：模块间通过接口或事件通信

## 命名规范

### 文件命名

- **文件**: snake_case，示例: `home_page.dart`, `app_user_provider.dart`
- **页面文件**: 以 `_page.dart` 结尾，示例: `splash_page.dart`
- **组件文件**: 以组件名命名，示例: `tab_bar.dart`
- **Provider文件**: 以 `_provider.dart` 结尾，示例: `app_user_provider.dart`

### 类命名

- **类名**: PascalCase，示例: `HomePage`, `AppUserModel`
- **私有类**: 以下划线开头，示例: `_HomePageState`

### 变量和方法命名

- **变量/方法**: camelCase，示例: `selectedIndex`, `updateChildren()`
- **私有成员**: 以下划线开头，示例: `_selectedIndex`
- **常量**: `k` 开头 + PascalCase，示例: `kAppName`, `kHomeTabBarHeight`

### 禁止简写

除行业标准缩写外，禁止使用简写命名。命名必须完整表达含义。

**允许的行业标准缩写**：`id`, `url`, `api`, `http`, `json`, `ui`, `db`, `ios`, `sdk`

```dart
// ✅ 正确
String userId;
String imageUrl;
Widget profileImageView;
void updateUserProfile() {}
AnimationController animationController;
BuildContext context;

// ❌ 错误 - 禁止简写
String usrId;
String imgUrl;
Widget profImgView;
void updUsrProf() {}
AnimationController animCtrl;
BuildContext ctx;
```

### 枚举命名

- **枚举类型**: PascalCase，示例: `HomeTab`, `AppTheme`
- **枚举值**: camelCase，示例: `HomeTab.page1`

### 路由命名

- **路由类**: 以 `Route` 结尾，示例: `SplashRoute`, `HomeRoute`
- **路由路径**: 小写+连字符，以 `/` 开头，示例: `/splash`, `/home`

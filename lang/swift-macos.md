# Swift macOS 开发规范

## 环境要求

- Swift 5, macOS 14+, arm64 (Apple Silicon)
- Xcode 或 Makefile 构建均可

## 项目结构

```
project/
├── Makefile             # build / run / install / clean
├── CLAUDE.md
├── Sources/
│   └── AppName/
│       ├── App/         # @main, AppDelegate
│       ├── Views/       # SwiftUI Views
│       ├── Managers/    # 业务管理器（单例或环境注入）
│       ├── Services/    # 外部服务交互（API、系统API）
│       └── Resources/   # 资源文件
└── Package.swift        # SPM 依赖声明
```

## 命名规范

- 遵循 Swift API Design Guidelines
- 类型名 PascalCase：`AudioManager`
- 方法名/属性 camelCase：`startRecording()`
- 布尔属性用 is/has/should 前缀：`isRecording`
- 协议名用 -able/-ible/-ing：`Configurable`

## SwiftUI 最佳实践

- View 保持轻量，复杂逻辑提取到 ViewModel 或 Manager
- 使用 `@StateObject` 管理生命周期，`@ObservedObject` 传递引用
- 避免在 body 中做计算，用 computed property 或 .task {}

## 错误处理

- 用 Swift 原生 Error 协议，自定义枚举错误类型
- 可恢复错误用 do-try-catch
- UI 层统一错误展示（Alert 或 Toast）

## 系统权限

- 需要权限的功能（麦克风、辅助功能等）必须在 Info.plist 声明
- 运行时检查权限状态，引导用户授权
- 权限被拒时提供优雅降级

# Node.js ESM 开发规范

## 模块系统

- **只用 ESM**，不用 CommonJS
- 文件扩展名 `.mjs`，或在 package.json 中设置 `"type": "module"`
- import 路径必须包含扩展名：`import { foo } from './utils.mjs'`

## 项目结构

```
project/
├── package.json         # type: "module"
├── CLAUDE.md           # 项目级规范
├── src/                # 源码（大型项目）
│   ├── index.mjs       # 入口
│   ├── lib/            # 核心逻辑
│   └── utils/          # 工具函数
└── test/               # 测试
```

小型项目（如 claude-wechat-bridge）可以扁平化，不需要 src 目录。

## 异步处理

- 优先 async/await，避免 .then() 链
- 并行操作用 `Promise.all()`，注意错误处理
- 避免 unhandled rejection：顶层 async 函数必须 catch

```javascript
// ✅ 好
const [users, posts] = await Promise.all([getUsers(), getPosts()])

// ❌ 不好
getUsers().then(users => getPosts().then(posts => { ... }))
```

## 依赖管理

- 能不加依赖就不加（参考 claude-wechat-bridge 的零依赖实践）
- 必须加时优先选择：零依赖 > 小体积 > 流行度
- 锁定版本（package-lock.json 入库）

## 错误处理

- 自定义错误类继承 Error
- process 级别兜底：

```javascript
process.on('unhandledRejection', (reason) => {
  console.error('[FATAL] Unhandled rejection:', reason)
  process.exit(1)
})
```

## 环境变量

- 通过环境变量注入配置，不硬编码
- 启动时立即校验必须的环境变量
- 提供 `.env.example` 说明需要哪些变量（`.env` 本身不入库）

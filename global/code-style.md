# 代码风格规范

## 通用原则

1. **可读性优先**：代码是写给人看的，顺便让机器执行
2. **命名即文档**：变量名、函数名应自解释，避免缩写（除非是领域内公认缩写）
3. **函数单一职责**：一个函数只做一件事，不超过 40 行
4. **避免深层嵌套**：最多 3 层，超过则提取函数或使用 early return

## 命名约定

| 场景 | 风格 | 示例 |
|------|------|------|
| 变量/函数 | camelCase | `getUserName`, `isValid` |
| 常量 | UPPER_SNAKE | `MAX_RETRY_COUNT` |
| 类/类型 | PascalCase | `UserService`, `ApiResponse` |
| 文件名（JS/TS） | kebab-case | `user-service.mjs` |
| 文件名（Swift） | PascalCase | `UserService.swift` |
| 文件名（Python） | snake_case | `user_service.py` |

## 注释规范

- 不注释 "what"（代码本身说明），只注释 "why"（为什么这样做）
- TODO 格式：`// TODO(author): 描述 —— 原因`
- HACK 必须附带原因和预计修复时间
- 删除注释掉的代码，git 会记住历史

## 格式化

- 每个项目使用对应语言的标准格式化工具（prettier / swiftformat / black）
- 不手动格式化，交给工具
- 行宽上限：100 字符（Swift 可放宽到 120）

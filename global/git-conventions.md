# Git 规范

## Commit Message

采用 Conventional Commits 格式：

```
<type>(<scope>): <description>

[optional body]
```

### Type

| Type | 用途 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `refactor` | 重构（不改变行为） |
| `docs` | 文档变更 |
| `chore` | 构建/工具/依赖更新 |
| `test` | 测试相关 |
| `perf` | 性能优化 |

### 规则

- description 用中文或英文均可，但同一项目内保持一致
- 不超过 72 字符
- 用祈使句（"添加 X" 而非 "添加了 X"）
- body 解释 why，不解释 what

## 分支策略

- `main` 始终可部署
- 功能分支：`feat/简短描述`
- 修复分支：`fix/简短描述`
- 不直接在 main 上开发

## 其他

- `.gitignore` 必须包含：IDE 配置、构建产物、环境变量文件、node_modules
- 敏感信息（API Key、密码）绝不入库
- 每个 commit 保持原子性：一个 commit 做一件事

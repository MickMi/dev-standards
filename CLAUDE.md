# Dev Standards - 共享知识库

本仓库是跨项目共享的开发规范与最佳实践集合，作为 AI Agent 的"第零层记忆"。

## 目录结构

- `global/` - 通用规范（语言无关）
- `lang/` - 语言专项规范
- `patterns/` - 设计模式与架构决策
- `openclaw/` - OpenClaw Agent 专用规范

## 使用方式

本仓库通过 `~/.claude/CLAUDE.md` 引用，Claude Code 会话启动时自动加载。
开发时根据当前项目语言和上下文，参考对应的规范文件。

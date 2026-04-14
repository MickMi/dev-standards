# ADR-001: Node.js 项目统一使用 ESM

## 状态
已采纳 (2026-04)

## 背景
Node.js 同时支持 CommonJS 和 ESM 两种模块系统，混用会导致兼容性问题和心智负担。

## 决策
所有新 Node.js 项目统一使用 ESM：
- 文件扩展名 `.mjs` 或 `package.json` 设置 `"type": "module"`
- import 路径包含扩展名
- 不使用 `require()`

## 原因
1. ESM 是 JavaScript 标准，CJS 是 Node.js 特有
2. 顶层 await 支持
3. 静态分析友好（tree-shaking）
4. 浏览器和 Node.js 统一模块系统

## 后果
- 部分老旧 npm 包只提供 CJS → 用 dynamic import 兼容
- `__dirname`/`__filename` 不可用 → 用 `import.meta.url` 替代

# API 设计规范

## RESTful 原则

- 资源用名词复数：`/users`、`/messages`
- 动作用 HTTP 方法：GET 读、POST 创建、PUT 全量更新、PATCH 部分更新、DELETE 删除
- 嵌套不超过 2 层：`/users/:id/messages` ✅ `/users/:id/messages/:mid/replies` ❌

## 响应格式

```json
{
  "code": 0,
  "message": "ok",
  "data": { ... }
}
```

错误响应：
```json
{
  "code": 40001,
  "message": "用户不存在",
  "detail": "user_id=12345 在数据库中未找到"
}
```

## 错误码体系

| 范围 | 含义 |
|------|------|
| 0 | 成功 |
| 400xx | 客户端错误（参数校验、权限） |
| 500xx | 服务端错误（内部异常、依赖故障） |

## 版本管理

- URL 路径版本：`/v1/users`
- 大版本变更才升版本号，小改动保持向后兼容
- 废弃 API 先标记 deprecated，保留至少 2 个版本周期

## 安全

- 所有外部输入必须校验（类型、长度、范围）
- 敏感字段不出现在 URL query 中
- 速率限制：防止滥用

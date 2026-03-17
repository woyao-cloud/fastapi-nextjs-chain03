# API 接口规范

## 概述

本文档定义了用户管理系统的 RESTful API 接口规范。所有 API 遵循 OpenAPI 3.0 标准，提供清晰、一致、可预测的接口设计。

## 设计原则

### 1. RESTful 设计
- **资源导向**: 所有端点对应具体资源
- **HTTP 方法语义**: GET(查询), POST(创建), PUT(全量更新), PATCH(部分更新), DELETE(删除)
- **状态码正确使用**: 2xx(成功), 4xx(客户端错误), 5xx(服务器错误)

### 2. 一致性原则
- **URL 格式**: `/api/v{version}/{resource}/{id}/{sub-resource}`
- **命名规范**: 使用小写字母和连字符 (`kebab-case`)
- **版本管理**: 所有 API 包含版本号，支持向后兼容

### 3. 安全性原则
- **HTTPS 强制**: 所有请求必须使用 HTTPS
- **认证授权**: 所有非公开端点需要认证和授权
- **输入验证**: 所有输入必须验证，防止注入攻击

### 4. 可发现性原则
- **文档完整**: 提供完整的 OpenAPI/Swagger 文档
- **错误信息明确**: 错误响应包含足够调试信息
- **链接关系**: 使用 HATEOAS 原则提供资源链接

## 基础规范

### 1. 请求头
```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer {access_token}
X-Request-ID: {request_id}  # 用于请求追踪
```

### 2. 响应格式

**成功响应 (2xx)**:
```json
{
  "data": {
    // 资源数据
  },
  "meta": {
    "timestamp": "2024-01-01T00:00:00Z",
    "request_id": "req_123456",
    "page": 1,
    "per_page": 20,
    "total": 100
  },
  "links": {
    "self": "/api/v1/users/123",
    "related": {
      "roles": "/api/v1/users/123/roles"
    }
  }
}
```

**错误响应 (4xx/5xx)**:
```json
{
  "error": {
    "code": "validation_error",
    "message": "输入验证失败",
    "details": [
      {
        "field": "email",
        "message": "邮箱格式不正确"
      }
    ],
    "request_id": "req_123456",
    "timestamp": "2024-01-01T00:00:00Z"
  }
}
```

### 3. 分页和排序

### 4. 错误码定义

| 状态码 | 错误码 | 描述 |
|--------|--------|------|
| 400 | `validation_error` | 输入验证失败 |
| 401 | `unauthorized` | 未认证或令牌无效 |


## 认证 API

### 1. 用户登录

**POST** `/api/v1/auth/login`

**请求体**:
```json
{
  "username": "john_doe",
  "password": "SecurePassword123!",
  "remember_me": false
}
```
**错误响应**:
- `400`: 用户名或密码错误
- `423`: 账户被锁定
- `429`: 登录尝试次数过多

### 2. 令牌刷新

**POST** `/api/v1/auth/refresh`


### 3. 用户登出

**POST** `/api/v1/auth/logout`

**请求头**:
```http
Authorization: Bearer {access_token}
```

**成功响应 (204)**: 无内容

### 4. 获取当前用户

**GET** `/api/v1/auth/me`

**请求头**:
```http
Authorization: Bearer {access_token}
```


### 5. 用户注册

**POST** `/api/v1/auth/register`

**请求体**:
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "SecurePassword123!",
  "first_name": "John",
  "last_name": "Doe",
  "phone_number": "+8613800138000"
}
```
### 6. 邮箱验证

### 7. 密码重置请求


### 8. 密码重置确认


## 用户管理 API

### 1. 获取用户列表

**所需权限**: `users.list`

### 2. 创建用户

**POST** `/api/v1/users`

**请求体**:
```json
{
  "username": "jane_doe",
  "email": "jane@example.com",
  "password": "SecurePassword123!",
  "first_name": "Jane",
  "last_name": "Doe",
  "phone_number": "+8613800138001",
  "timezone": "Asia/Shanghai",
  "locale": "zh-CN",
  "is_active": true,
  "role_ids": ["660e8400-e29b-41d4-a716-446655440001"]
}
```


### 3. 获取单个用户

### 4. 更新用户

**PUT** `/api/v1/users/{user_id}`

**所需权限**: `users.update` 或更新自己的用户信息

### 5. 部分更新用户
### 6. 删除用户
### 7. 获取用户角色

### 8. 分配用户角色

### 9. 移除用户角色

### 10. 获取用户会话

### 11. 终止用户会话

## 角色管理 API

### 1. 获取角色列表

### 2. 创建角色

### 3. 获取单个角色

### 4. 更新角色

### 5. 删除角色

### 6. 获取角色权限

### 7. 分配角色权限

### 8. 移除角色权限

## 权限管理 API

### 1. 获取权限列表


### 2. 创建权限

### 3. 获取单个权限

### 4. 更新权限

### 5. 删除权限

## 审计日志 API

### 2. 获取单个审计日志

**GET** `/api/v1/audit-logs/{log_id}`

**所需权限**: `audit_logs.read`

## 系统健康 API

### 1. 健康检查

### 2. 就绪检查

### 3. 存活检查

## WebSocket API

### 1. 实时通知


## 文件上传 API

### 1. 上传用户头像

## OpenAPI 配置

### Swagger UI 访问
- **开发环境**: `http://localhost:8000/docs`
- **生产环境**: `/docs`（需要认证）

### ReDoc 访问
- **开发环境**: `http://localhost:8000/redoc`
- **生产环境**: `/redoc`（需要认证）

### OpenAPI 规范导出
- **JSON 格式**: `/openapi.json`
- **YAML 格式**: `/openapi.yaml`

## 版本管理策略

### 1. 版本号格式
- API 版本: `v1`, `v2`, `v3`
- URL 中包含版本: `/api/v1/resource`
- 默认版本: `v1`

### 2. 向后兼容性
- 不删除现有端点，只标记为废弃
- 不修改现有端点的响应结构
- 新功能添加新端点或新版本

### 3. 废弃策略
- 端点废弃后继续工作至少 6 个月
- 废弃端点返回 `Deprecation` 头
- 文档中明确标记废弃日期

## 速率限制

### 1. 限制规则
- 认证用户: 1000 请求/小时
- 未认证用户: 100 请求/小时
- 登录端点: 10 请求/小时（每 IP）
- 注册端点: 5 请求/小时（每 IP）

### 2. 响应头
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 995
X-RateLimit-Reset: 1704067200
Retry-After: 60  # 当超出限制时
```

## 数据格式标准

### 1. 日期时间
- 格式: ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`)
- 时区: UTC
- 示例: `2024-01-01T00:00:00Z`

### 2. UUID
- 格式: 标准 UUID v4
- 示例: `550e8400-e29b-41d4-a716-446655440000`

### 3. 枚举值
- 使用小写字母和连字符
- 示例: `active`, `inactive`, `pending`

### 4. 分页
- 页码从 1 开始
- 每页默认 20 条，最大 100 条
- 支持游标分页（用于无限滚动）

## 错误处理示例

### 1. 验证错误
```json
{
  "error": {
    "code": "validation_error",
    "message": "输入验证失败",
    "details": [
      {
        "field": "email",
        "message": "邮箱格式不正确",
        "code": "invalid_email"
      },
      {
        "field": "password",
        "message": "密码必须至少8个字符",
        "code": "password_too_short"
      }
    ]
  }
}
```

### 2. 权限错误
```json
{
  "error": {
    "code": "forbidden",
    "message": "权限不足",
    "details": "需要权限: users.create"
  }
}
```

### 3. 资源不存在
```json
{
  "error": {
    "code": "not_found",
    "message": "用户不存在",
    "details": "ID: 550e8400-e29b-41d4-a716-446655440000"
  }
}
```

### 4. 业务逻辑错误
```json
{
  "error": {
    "code": "unprocessable_entity",
    "message": "无法删除自己",
    "details": "管理员不能删除自己的账户"
  }
}
```

---
*本文档是 API 接口的权威参考，所有 API 实现必须遵循此规范。API 变更需要更新此文档并通知相关团队。*
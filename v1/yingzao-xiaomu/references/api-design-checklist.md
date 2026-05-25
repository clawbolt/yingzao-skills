# API 设计审查清单

## 接口命名
- [ ] 使用一致的命名约定（camelCase / snake_case，全项目统一）
- [ ] 资源名用复数形式（/users, /orders）
- [ ] 动作用动词，资源用名词（POST /users, GET /users/:id）
- [ ] 避免在 URL 中使用动词（/createUser → POST /users）

## 参数设计
- [ ] 必选参数最少化
- [ ] 可选参数有合理默认值
- [ ] 分页参数统一（limit + cursor 或 page + size）
- [ ] 筛选参数用 query string（?status=active&role=admin）

## 响应格式
- [ ] 成功响应包含完整资源对象（不只是 id）
- [ ] 列表响应包含分页元数据
- [ ] 错误响应包含：code、message、details（可选）
- [ ] 时间字段统一用 ISO 8601 格式
- [ ] 金额字段用字符串（避免浮点精度问题）

## 版本与兼容
- [ ] 新增字段是 non-breaking（向后兼容）
- [ ] 删除/重命名字段需要版本升级
- [ ] 废弃字段有 sunset 时间表
- [ ] 文档标注版本变更历史

## 安全
- [ ] 认证方式明确（Bearer token / API key）
- [ ] 敏感字段不在 URL 中传递
- [ ] 响应不泄露内部实现细节
- [ ] Rate limiting 已配置

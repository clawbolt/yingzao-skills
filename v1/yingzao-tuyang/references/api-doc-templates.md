# API 文档模板

## OpenAPI 3.0 最小模板

```yaml
openapi: "3.0.3"
info:
  title: Service Name
  version: "1.0.0"
  description: Brief service description

servers:
  - url: https://api.example.com/v1
    description: Production

paths:
  /resources:
    get:
      summary: List resources
      tags: [Resources]
      parameters:
        - name: limit
          in: query
          schema: { type: integer, default: 20, maximum: 100 }
        - name: cursor
          in: query
          schema: { type: string }
      responses:
        "200":
          description: Success
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ResourceList"
        "400": { $ref: "#/components/responses/BadRequest" }
        "401": { $ref: "#/components/responses/Unauthorized" }

components:
  schemas:
    Resource:
      type: object
      required: [id, name]
      properties:
        id: { type: string, format: uuid }
        name: { type: string }
        created_at: { type: string, format: date-time }
    
    ResourceList:
      type: object
      properties:
        data: { type: array, items: { $ref: "#/components/schemas/Resource" } }
        next_cursor: { type: string }

  responses:
    BadRequest:
      description: Invalid request
      content:
        application/json:
          schema: { $ref: "#/components/schemas/Error" }
    Unauthorized:
      description: Authentication required
    
    Error:
      type: object
      required: [code, message]
      properties:
        code: { type: string }
        message: { type: string }
```

## API 版本策略

| 策略 | 做法 | 适用 |
|------|------|------|
| URL 版本 | `/v1/resources` | 公开 API |
| Header 版本 | `Accept: application/vnd.api.v2+json` | 内部 API |
| 查询参数 | `?version=2` | 简单场景 |

## 变更分类

- **Patch**: 新增可选字段 → 无版本变更
- **Minor**: 新增端点/字段 → 可选升级
- **Major**: 删除/重命名字段 → 必须迁移

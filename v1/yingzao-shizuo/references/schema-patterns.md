# 数据库模式设计模式

## 实体设计模式

### 单表继承 (STI)
适用：类型少、字段差异小的实体
```
vehicles table:
  id | type   | make  | model  | doors | cargo_capacity
  1  | car    | Honda | Civic  | 4     | NULL
  2  | truck  | Ford  | F-150  | 2     | 2000
```

### 多态关联
适用：一个实体可属于多种父实体
```
comments table:
  id | commentable_type | commentable_id | body
  1  | Post             | 42             | "Great post"
  2  | Video            | 7              | "Nice edit"
```

### 闭包表 (Closure Table)
适用：深层嵌套的树形结构
```
categories: id, name
category_tree: ancestor_id, descendant_id, depth
-- 查询所有后代: SELECT descendant_id FROM category_tree WHERE ancestor_id = ?
```

### 软删除模式
适用：需要数据恢复的场景
```
columns: id, ..., deleted_at (nullable timestamp)
-- 查询时自动过滤: WHERE deleted_at IS NULL
```

## 索引策略

| 查询模式 | 索引类型 | 示例 |
|---------|---------|------|
| 精确查找 | B-tree | `WHERE user_id = ?` |
| 范围查询 | B-tree | `WHERE created_at > ?` |
| 全文搜索 | GIN/FTS | `WHERE body @@ to_tsquery(?)` |
| JSON 查询 | GIN | `WHERE meta @> '{"key":"val"}'` |
| 唯一约束 | Unique | `UNIQUE(email)` |
| 复合条件 | Composite | `(tenant_id, created_at)` |

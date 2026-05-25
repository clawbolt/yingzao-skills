---
name: yingzao-shizuo
description: "营造法式·石作制度 — 数据库设计与持久层工程规范。源自《营造法式》卷三「石作制度」中的造柱础、阶基、铺地、踏道之法，映射为软件工程的数据库设计、数据建模、持久层架构与数据迁移策略。Use when: (1) designing database schemas or data models, (2) planning data migration strategies, (3) creating ORM mappings and repository patterns, (4) designing caching layers, (5) optimizing data access patterns and query performance, (6) establishing data integrity constraints."
---

# 营造法式·石作制度 — 数据库与持久层设计

取义《营造法式》卷三「石作制度」：柱础承柱、阶基承殿、铺地承步——一切上层建筑赖石基以稳固。

## Core Principle: 石础定基，万载不移

石作是建筑最耐久的部分——对应软件系统中的**数据层**。数据模型的设计质量决定系统的长期生命力。

## Workflow

### 1. 定柱础 (Design Data Foundation)

柱础的尺寸和形状取决于上方的柱——**数据模型由业务域驱动**：

```
柱础四法 → 数据建模四层：

覆盆式（基础）— 实体定义
  ├── 主键选取（础石选型）
  ├── 字段定义（础面尺寸）
  └── 基本约束（础座稳固）

莲瓣式（精细）— 关系建模
  ├── 一对一 → 础与柱（单体）
  ├── 一对多 → 础与阶（层级）
  └── 多对多 → 础与铺地（交叉）

铺地式（广布）— 索引与分区
  ├── 索引策略 → 铺地纹路（快速定位）
  ├── 分区策略 → 铺地分块（水平扩展）
  └── 归档策略 → 铺地伸缩（冷热分离）

阶基式（层次）— 数据仓库
  ├── ODS → 原石开采
  ├── DWD → 粗加工
  ├── DWS → 精加工
  └── ADS → 成品陈列
```

### 2. 造阶基 (Build Access Layer)

阶基连接地面与殿身——对应**数据访问层**：

```
阶基三层：

踏道（入口）— Repository / DAO
  ├── 定义数据访问接口
  ├── 屏蔽存储引擎差异
  └── 提供领域语言查询

平坐（平台）— Service Layer
  ├── 业务逻辑封装
  ├── 事务边界管理
  └── 缓存策略

钩阑（护栏）— Validation & Integrity
  ├── 数据完整性校验
  ├── 并发控制（乐观/悲观锁）
  └── 审计日志
```

### 3. 雕镌 (Optimize Query)

石作的雕镌工艺对应**查询优化**：

| 雕镌技法 | 查询优化 |
|---------|---------|
| 剔地起突（深浮雕） | 深度查询优化（JOIN 重写、子查询扁平化） |
| 压地隐起（浅浮雕） | 浅层索引优化（覆盖索引、复合索引） |
| 减地平钑（线刻） | SQL 微调（查询提示、执行计划引导） |
| 素平（光面） | 查询缓存（直接命中，无需加工） |

### 4. 迁徙之制 (Data Migration)

```
数据迁移三法：

渐移法（Rolling Migration）
  ├── 新旧表并行运行
  ├── 双写过渡期
  └── 验证后切流

截移法（Cutover Migration）
  ├── 维护窗口执行
  ├── 全量迁移 + 校验
  └── 不可逆切换

附增法（Additive Migration）
  ├── 只增不减
  ├── 新逻辑读新表
  └── 旧数据按需迁移
```

## Key Metaphors

- **柱础覆盆** — 实体定义（上宽下窄，稳固支撑）
- **阶基叠涩** — 分层的数据访问架构
- **铺地纹样** — 索引与分区策略
- **雕镌四等** — 查询优化四个级别
- **踏道阶级** — 渐进式数据访问层

## References

- See `references/schema-patterns.md` for common schema design patterns
- See `references/migration-playbook.md` for data migration checklists

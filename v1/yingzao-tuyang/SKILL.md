---
name: yingzao-tuyang
description: "营造法式·图样 — API 文档、接口规范与可视化设计表达规范。源自《营造法式》卷二十九~三十四「图样」篇中的地盘图、侧样图、正样图等标准化图纸体系，映射为软件工程的 API 文档、接口规范、架构图、序列图与可视化设计表达。Use when: (1) designing or documenting APIs (REST, GraphQL, gRPC), (2) creating architecture diagrams or system design documents, (3) writing OpenAPI/Swagger specifications, (4) producing sequence diagrams or data flow diagrams, (5) creating onboarding documentation, (6) designing interface contracts between teams."
---

# 营造法式·图样 — API 文档与接口规范

取义《营造法式》卷二十九至三十四「图样」：以标准化图示传达设计意图——无需千言，一图自明。

## Core Principle: 图以传意，样以示范

图样是工匠之间的共同语言——对应**技术文档与接口规范**。它们消除歧义，确保设计与实现的一致。

## 图样四类 → 文档四层

```
总图（地盘图）— System Overview
  ├── 系统上下文图（C4 Model Level 1）
  ├── 部署拓扑图
  └── 网络与服务依赖总览

间图（平面图）— Service/Module Detail
  ├── 服务内部结构图（C4 Model Level 2-3）
  ├── 模块关系图
  └── 数据流图

侧图（剖面图）— Cross-section Detail
  ├── 序列图（时序剖面）
  ├── 类图（结构剖面）
  └── 状态机图（行为剖面）

详图（构件详图）— Interface Contract
  ├── OpenAPI / Swagger 规范
  ├── GraphQL Schema
  ├── Protocol Buffers / Thrift IDL
  └── TypeScript 类型定义
```

## Workflow

### 1. 绘总图 (System Context)

```
地盘图绘制法：

要素（必须标明）：
  ├── 外部系统（周边建筑）
  ├── 服务边界（院墙界限）
  ├── 数据流向（水流方向）
  └── 关键接口（门户位置）

工具选择：
  ├── Mermaid — 轻量文本图（推荐首选）
  ├── PlantUML — UML 标准图
  ├── Draw.io / Excalidraw — 自由绘制
  └── C4 Model — 结构化架构图
```

### 2. 绘间图 (Service Detail)

```
平面图绘制法：

每个服务/模块包含：
  ├── 模块边界（间之四至）
  ├── 内部组件（内柱分布）
  ├── 数据存储（库房位置）
  ├── 外部调用（出入通道）
  └── 配置依赖（水电气路）
```

### 3. 绘侧图 (Behavioral Detail)

```
剖面图绘制法：

序列图（纵向剖面）：
  Request → Controller → Service → Repository → DB
     │         │           │           │         │
     │    validate    process      query      store
     │         │           │           │         │
     │    ←───── response ←───────────┘

状态图（时间剖面）：
  [Draft] → submit → [Reviewing] → approve → [Approved]
                              │                    │
                         reject               deploy
                              │                    │
                              ▼                    ▼
                         [Rejected]          [Deployed]
```

### 4. 绘详图 (API Specification)

```
构件详图绘制法 → OpenAPI 规范结构：

详图六要：
  1. 路径（构件位置）
  2. 方法（操作类型）
  3. 参数（构件尺寸）
  4. 响应（构件成品）
  5. 错误码（缺陷标注）
  6. 示例（标准样式）

版本标注之制：
  ├── v1 — 初版（营造初样）
  ├── v2 — 增补（添建扩建）
  └── breaking change — 须标注迁移路径
```

### 5. 图样审查 (Documentation Review)

```
审图三法：

比例法（Scale Check）— 详细程度匹配受众
  ├── 总图 → 高层决策者（简略）
  ├── 详图 → 开发者（精确）
  └── 间图 → 架构师（适中）

标注法（Annotation Check）— 完整性
  ├── 所有接口已标注
  ├── 所有数据流已标明
  └── 所有约束已注明

对位法（Alignment Check）— 一致性
  ├── 文档与代码同步
  ├── 接口文档与实现一致
  └── 架构图与部署匹配
```

## Key Metaphors

- **地盘图** — 系统上下文总览
- **侧样图** — 时序/行为剖面
- **构件详图** — API 接口细节
- **标注之法** — 文档标注标准
- **对位审图** — 文档与实现的一致性审查

## References

- See `references/api-doc-templates.md` for OpenAPI and doc templates
- See `references/diagram-patterns.md` for Mermaid diagram pattern library

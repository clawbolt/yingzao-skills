---
name: yingzao-damu
description: "营造法式·大木作制度 — 系统架构设计与结构工程规范。源自《营造法式》卷四、五「大木作制度」中的材分制、铺作、梁柱体系，映射为软件工程的系统架构设计、模块划分、分层策略与结构模式。Use when: (1) designing system architecture or module structure, (2) planning microservice boundaries and communication patterns, (3) creating or reviewing architecture decision records (ADRs), (4) evaluating structural patterns (layered, hexagonal, event-driven), (5) designing API gateways and service mesh topology, (6) planning data flow and dependency graphs."
---

# 营造法式·大木作制度 — 系统架构设计

取义《营造法式》卷四、五「大木作制度」：柱、梁、枋、栱、昂——结构骨架决定建筑规模与稳固。

## Core Principle: 结构为先，装饰居后

大木作是建筑的承重骨架——对应软件系统中的**核心架构**。先立柱网、再架梁枋、后加铺作，如同先定模块边界、再设计通信机制、最后接入层。

## 材分制 — 模数化架构设计

《营造法式》的核心创新是「材分制」：以标准模数推衍一切构件尺寸。

### 架构模数体系

```
材（基本模数）= 模块的最小独立部署单元
  └── 分（1/15 材）= 模块内的最小功能粒度

材分制三原则：
1. 所有模块边界是「材」的整数倍（标准接口宽度）
2. 模块内部分度统一（一致的内部模式）
3. 材等随殿阁规模升降（架构精度匹配系统规模）
```

### 地盘分槽 — 模块布局

```
殿堂分槽（大型系统）：
┌─────────────────────────────────────┐
│              接入层 (Gateway)         │  → 铺作层
├──────────┬──────────┬───────────────┤
│  用户域   │  订单域   │   商品域       │  → 身内槽
│  User    │  Order   │   Product     │
├──────────┴──────────┴───────────────┤
│           共享内核 (Shared Kernel)     │  → 脊槫
├─────────────────────────────────────┤
│          基础设施层 (Infrastructure)   │  → 柱础
└─────────────────────────────────────┘

厅堂结构（中型系统）：
┌───────────────────────┐
│      Controller        │  → 檐柱
├───────────────────────┤
│      Service           │  → 内柱
├───────────────────────┤
│      Repository        │  → 柱础
└───────────────────────┘
```

## Workflow

### 1. 定柱网 (Define Module Boundaries)

用限界上下文（Bounded Context）确定柱网：

- 每根「柱」= 一个自治模块/服务
- 柱间跨度 = 模块间依赖距离（越小越好）
- 金柱/檐柱 = 核心域/支撑域

### 2. 架梁枋 (Design Communication)

梁枋连接柱子——对应模块间的**通信机制**：

| 构件 | 软件映射 | 适用场景 |
|------|---------|---------|
| 梁（水平承重） | 同步调用 (REST/gRPC) | 需要即时响应 |
| 枋（水平拉结） | 事件总线 (Event Bus) | 最终一致性 |
| 椽（屋顶传递） | 消息队列 (MQ) | 异步解耦 |
| 额枋（连系构件）| 服务网格 (Service Mesh) | 跨服务治理 |

### 3. 安铺作 (Add Integration Layer)

铺作是柱梁之间的过渡层——对应**接入层与适配器**：

- API Gateway → 柱头铺作（柱顶转角）
- BFF (Backend for Frontend) → 补间铺作（柱间填充）
- Adapter / Anti-Corruption Layer → 转角铺作（方向转换）

### 4. 审挠度 (Validate Structural Integrity)

```
架构审查清单：
□ 模块边界是否清晰（无循环依赖）
□ 通信方式是否匹配场景
□ 是否有单点故障（「独柱殿」之忌）
□ 扩展路径是否预留（能否加「副阶」）
□ 降级策略是否就位（「偷心造」简化路径）
```

## Key Metaphors

- **地盘分槽** — 模块布局与分层策略
- **铺作层叠** — 集成层的标准化
- **减柱造** — 按需简化架构（YAGNI）
- **移柱造** — 灵活调整架构重心
- **副阶周匝** — 多层防护与扩展空间
- **偷心造/计心造** — 简化路径 vs 完整路径

## References

- See `references/pattern-catalog.md` for architecture pattern ↔ 构件映射
- See `references/adr-template.md` for ADR templates in 营造法式 style

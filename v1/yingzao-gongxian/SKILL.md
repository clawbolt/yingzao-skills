---
name: yingzao-gongxian
description: "营造法式·功限 — 工时估算、性能预算与项目度量体系。源自《营造法式》卷十六~二十五「功限」篇中对各工种工料定额的精密计算体系，映射为软件工程的工时估算、性能预算、资源配额与项目度量管理。Use when: (1) estimating development effort and timelines, (2) setting performance budgets (load time, bundle size, memory), (3) planning resource allocation for sprints or milestones, (4) tracking and measuring project velocity, (5) conducting capacity planning for infrastructure, (6) benchmarking and profiling system performance."
---

# 营造法式·功限 — 工时估算与性能预算

取义《营造法式》卷十六至二十五「功限」：以功（工日）为度量，精确计算各工种的工料定额。这是世界上最早的工程定额管理体系的典范。

## Core Principle: 以功计工，以料定额

功限的核心思想是**量化管理**——一切工程消耗皆可计量、可比较、可预测。软件工程同样需要精密的度量体系。

## 功限三制 → 度量三层

```
功（人工量）— 开发工时
  ├── 一功 = 一个工匠一日的工作量
  └── 映射：Story Point / 人日 / 人时

料（材料量）— 资源消耗
  ├── 各工种的材料定额
  └── 映射：服务器资源 / 带宽 / 存储配额

限（质量界限）— 验收标准
  ├── 工程完成的质量要求
  └── 映射：性能基线 / SLA / SLO
```

## Workflow

### 1. 定功 — 工时估算

```
功限估算法 → 软件工时估算：

四季功法（季节调整）— 复杂度系数
  ├── 长功（夏季日长）— 熟悉领域，效率高 → ×0.8
  ├── 中功（春秋适中）— 正常估算 → ×1.0
  ├── 短功（冬季日短）— 陌生领域，效率低 → ×1.3
  └── 极短功（极端条件）— 高风险需求 → ×1.5

功分三等（任务分级）：
  ├── 难功（复杂）— 架构设计、核心算法 → 高工时
  ├── 中功（中等）— 常规功能开发 → 标准工时
  └── 易功（简单）— Bug修复、配置变更 → 低工时
```

### 2. 定料 — 性能预算

```
料例三等 → 性能预算三阶：

上等料（高性能）— 对标 SLA 99.99%
  ├── API 响应 < 50ms (P99)
  ├── 页面加载 < 1s (LCP)
  ├── 错误率 < 0.01%
  └── 可用性 > 99.99%

中等料（标准性能）— 对标 SLA 99.9%
  ├── API 响应 < 200ms (P99)
  ├── 页面加载 < 3s (LCP)
  ├── 错误率 < 0.1%
  └── 可用性 > 99.9%

下等料（基础性能）— 对标 SLA 99%
  ├── API 响应 < 500ms (P99)
  ├── 页面加载 < 5s (LCP)
  ├── 错误率 < 1%
  └── 可用性 > 99%
```

### 3. 计料例 — 资源配额

```
料例计法 → 资源配额：

计功法（按功能计）— Feature-based
  ├── 每个功能模块的预期资源消耗
  └── 例：用户模块 → 2 核 4G / 100 RPS

计料法（按流量计）— Load-based
  ├── 按请求量级预分配资源
  └── 例：1000 QPS → 4 核 8G × 3 实例

包工法（按项目计）— Project-based
  ├── 整体资源预算
  └── 例：项目总预算 100 核 / 200G / 10TB
```

### 4. 审功限 — 度量与校准

```
审功三法：

日成法（日站/日评）— Daily Tracking
  ├── 燃尽图
  ├── 每日工时 vs 预估
  └── 阻塞项识别

旬校法（迭代回顾）— Sprint Review
  ├── 速度趋势
  ├── 预估偏差分析
  └── 调整系数校准

岁计法（季度审计）— Quarterly Audit
  ├── 产能基线更新
  ├── 技术债利息计算
  └── 资源配额调整
```

## Key Metaphors

- **长功/短功** — 按复杂度调整工时系数
- **功分三等** — 任务分级估算
- **料例三等** — 性能预算三级标准
- **计功法** — 按功能维度的资源规划
- **审功三法** — 不同周期精度的度量校准

## References

- See `references/estimation-playbook.md` for estimation techniques and templates
- See `references/performance-budgets.md` for performance budget templates by system scale

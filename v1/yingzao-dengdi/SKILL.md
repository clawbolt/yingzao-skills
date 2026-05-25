---
name: yingzao-dengdi
description: "营造法式·诸作等第 — 代码审查、质量门禁与工程等级评估体系。源自《营造法式》中按殿阁等级选用材等、功限、料例的分级体系，映射为软件工程的代码审查标准、质量门禁（Quality Gates）、技术债管理与工程成熟度评估。Use when: (1) establishing code review standards and checklists, (2) setting up quality gates for CI/CD pipelines, (3) conducting technical debt assessment and prioritization, (4) defining engineering maturity levels for teams, (5) creating quality metrics dashboards, (6) performing architecture fitness evaluations."
---

# 营造法式·诸作等第 — 代码审查与质量门禁

取义《营造法式》中殿阁分等、材分八级的等级体系：不同等级的建筑对应不同的品质标准。软件工程亦需分级质量管理。

## Core Principle: 因等定质，按级设防

不同规模的建筑有不同的结构标准和装饰要求——不同关键度的代码也有不同的审查深度和质量门禁。

## 殿阁四等 → 系统四级

```
殿阁级（Tier 1）— 核心业务系统
  ├── 支付、认证、数据核心
  ├── 要求：最高安全审查 + 完整测试 + 性能验证
  ├── 审查：至少 2 名 Senior approve
  └── 门禁：100% 覆盖率 + 性能回归测试 + 安全扫描

厅堂级（Tier 2）— 重要业务系统
  ├── 订单、用户管理、CMS
  ├── 要求：完整测试 + 安全审查
  ├── 审查：至少 1 名 Senior approve
  └── 门禁：80%+ 覆盖率 + 安全扫描

余屋级（Tier 3）— 支撑系统
  ├── 内部工具、监控、日志
  ├── 要求：核心路径测试
  ├── 审查：至少 1 名 approve
  └── 门禁：关键路径覆盖 + 基本 lint

临时建筑级（Tier 4）— 实验性/一次性
  ├── PoC、脚本、数据迁移
  ├── 要求：可运行即可
  ├── 审查：自审 + peer 确认
  └── 门禁：基本 lint 通过
```

## Workflow

### 1. 定等级 (Classify Change Tier)

```
变更分级评估：

自动分级规则：
  ├── 修改 /payment/** → Tier 1
  ├── 修改 /auth/** → Tier 1
  ├── 修改 /api/** → Tier 2
  ├── 修改 /internal/** → Tier 3
  └── 修改 /scripts/** → Tier 4

手动升级条件（任一触发则提升一级）：
  ├── 涉及数据库 schema 变更
  ├── 涉及外部 API 变更
  ├── 涉及安全相关逻辑
  ├── 涉及超过 500 行变更
  └── 涉及核心依赖升级
```

### 2. 设门禁 (Set Quality Gates)

```
四级门禁矩阵：

                    Tier1    Tier2    Tier3    Tier4
  ─────────────────────────────────────────────────
  Lint Pass           ●        ●        ●        ●
  Type Check          ●        ●        ●        ○
  Unit Tests          ●        ●        ○        ○
  Integration Tests   ●        ○        ○        ○
  Security Scan       ●        ●        ○        -
  Performance Test    ●        ○        -        -
  Code Review (Sr)    ●        ●        ○        -
  Architecture Review ●        ○        -        -
  ● = 必须  ○ = 推荐  - = 不要求
```

### 3. 审功程 (Code Review)

```
审查之法（源自营造法式监工制度）：

一审（样式审查）— Lint & Format
  ├── 命名规范
  ├── 代码风格
  └── 文件组织

二审（结构审查）— Architecture & Design
  ├── 模块边界是否清晰
  ├── 依赖方向是否正确
  ├── 设计模式是否得当
  └── 接口设计是否合理

三审（精工审查）— Implementation Detail
  ├── 边界条件处理
  ├── 错误处理完备性
  ├── 并发安全性
  └── 性能考量

四审（验料审查）— Test & Coverage
  ├── 测试是否覆盖关键路径
  ├── 测试是否有意义（非凑数）
  ├── Mock 是否合理
  └── 测试命名是否描述意图
```

### 4. 估技术债 (Tech Debt Assessment)

```
技术债评估 — 以「修缮之制」度量：

小修（Minor）— 代码坏味道
  ├── 过长函数
  ├── 重复代码
  ├── 命名不当
  └── 修复工时：< 1 人日

中修（Moderate）— 设计缺陷
  ├── 循环依赖
  ├── 上帝类/函数
  ├── 硬编码配置
  └── 修复工时：1~5 人日

大修（Major）— 架构问题
  ├── 跨层耦合
  ├── 共享数据库反模式
  ├── 无扩展点设计
  └── 修复工时：5~20 人日

重建（Rebuild）— 技术淘汰
  ├── 框架/语言版本过期
  ├── 架构模式不再适用
  ├── 安全漏洞无法修补
  └── 修复工时：> 20 人日
```

## Key Metaphors

- **殿阁四等** — 系统四级质量标准
- **四级门禁矩阵** — 按等级设置的质量关卡
- **审查四审** — 从样式到实现的分层审查
- **修缮四等** — 技术债分级评估
- **监工制度** — 代码所有者与审查责任制

## References

- See `references/review-checklist.md` for review checklists per tier
- See `references/quality-metrics.md` for quality metrics definition and targets

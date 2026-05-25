---
name: yingzao-liaoli
description: "营造法式·料例 — 依赖管理、技术选型与供应链规范。源自《营造法式》卷二十六~二十八「诸作料例」中对各类建材的规格、用量、配比标准，映射为软件工程的依赖管理、第三方库选型、版本策略与技术供应链治理。Use when: (1) evaluating and selecting third-party libraries or frameworks, (2) managing dependency versions and updates, (3) auditing dependency security and license compliance, (4) creating technology selection criteria, (5) designing dependency injection and module resolution strategies, (6) establishing tech radar or approved technology lists."
---

# 营造法式·料例 — 依赖管理与技术选型

取义《营造法式》卷二十六至二十八「诸作料例」：木材选用、石材分级、瓦件规格——建材的品质决定建筑的寿命。

## Core Principle: 选材有道，用料有度

料例规定了每种建材的规格等级与适用场景——对应**技术选型的评估标准**和**依赖使用的约束规范**。选材不当，再好的工艺也难以补救。

## Workflow

### 1. 辨材之法 (Evaluate Technologies)

```
木材四等 → 技术选型四维评估：

杉木（通直耐久）— 可维护性
  ├── 代码质量（是否有测试、文档）
  ├── 社区活跃度（commit frequency、issue 响应）
  └── API 稳定性（breaking changes 频率）

松木（坚韧耐压）— 性能
  ├── Benchmark 数据
  ├── 内存/CPU 占用
  └── 延迟/吞吐量

楠木（纹理细密）— 开发体验
  ├── TypeScript 支持
  ├── 文档质量
  └── 调试友好度

榆木（韧性可塑）— 可扩展性
  ├── 插件体系
  ├── 配置灵活度
  └── 与其他库的兼容性
```

### 2. 配比之制 (Version & Compatibility)

```
用料配比 → 依赖版本策略：

大木作用大料 → 核心依赖（锁定主版本）
  ├── 框架（React/Vue/Angular）→ 锁定 major
  ├── 语言运行时 → 锁定 minor
  └── 数据库驱动 → 锁定 minor

小木作用小料 → 辅助依赖（允许更新）
  ├── 工具库 → 允许 minor 更新
  ├── 开发依赖 → 允许 major 更新（谨慎）
  └── 类型定义 → 跟随主依赖版本

胶泥用杂料 → 间接依赖（自动管理）
  ├── 使用 lockfile 锁定
  ├── 定期审计更新
  └── 关注安全公告
```

### 3. 验材之法 (Audit Dependencies)

```
验材三法：

敲击法（声测）— 静态分析
  ├── npm audit / pip audit / go vulncheck
  ├── 许可证合规检查
  └── 依赖数量与树深度

浸泡法（耐久）— 长期评估
  ├── 维护者数量与活跃度
  ├── 已知 CVE 数量与修复速度
  └── 是否有商业支持

试压法（承重）— 负载验证
  ├── Bundle size 影响
  ├── 运行时性能影响
  └── 内存占用评估
```

### 4. 库藏之法 (Dependency Governance)

```
库藏管理 → 依赖治理：

入藏（引入新依赖）— 引入审批
  ├── 必须通过选型评估四维度
  ├── 记录选型理由
  └── 确定负责人

保管（日常维护）— 持续管理
  ├── 定期更新（Dependabot/Renovate）
  ├── 安全告警响应
  └── 锁文件版本控制

出藏（移除依赖）— 清理淘汰
  ├── 不再维护的依赖及时替换
  ├── 未使用的依赖及时清理
  └── 许可证变更的依赖及时处理
```

## Key Metaphors

- **辨材四法** — 技术选型的四维评估框架
- **大木大料** — 核心依赖的版本锁定策略
- **验材三法** — 依赖审计的静态/长期/性能三重验证
- **库藏管理** — 依赖全生命周期治理
- **材等配用** — 按项目规模匹配技术复杂度

## References

- See `references/evaluation-scorecard.md` for technology evaluation scorecard
- See `references/dependency-policy.md` for dependency governance policy template

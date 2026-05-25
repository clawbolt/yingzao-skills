---
name: yingzao-haozhai
description: "营造法式·壕寨制度 — 项目脚手架与基础设施搭建规范。源自《营造法式》「壕寨制度」篇中城壁、壕沟、筑基之法，映射为软件工程的项目初始化、脚手架生成、CI/CD 管道与基础设施即代码。Use when: (1) scaffolding a new project or service, (2) setting up CI/CD pipelines, (3) configuring build systems and toolchains, (4) creating Dockerfile / docker-compose / IaC templates, (5) initializing monorepo or workspace structures, (6) establishing development environment standards."
---

# 营造法式·壕寨制度 — 项目脚手架与基础设施

取义《营造法式》卷三「壕寨制度」：筑基、掘壕、立寨，乃营造之始。

## Core Principle: 基坚则殿稳

壕寨是一切营造工程的起点——地基不牢，殿阁将倾。软件项目亦然：脚手架、构建管道、基础设施配置是整个系统的根基。

## Workflow

### 1. 取址相地 (Evaluate & Select Stack)

选择技术栈如同「相地」——因地制宜：

```
评估维度：
- 团队熟练度（人力）
- 生态成熟度（工具链）
- 性能需求（荷载）
- 运维复杂度（维护成本）
- 迁移路径（可扩展性）
```

### 2. 筑基立寨 (Scaffold Project)

按项目规模生成脚手架结构：

**单体应用（小殿三间）：**
```
src/
├── index.ts          # 入口
├── config/           # 配置
├── modules/          # 功能模块
├── shared/           # 共享
└── tests/            # 测试
```

**微服务（殿阁七间）：**
```
services/
├── gateway/          # 网关
├── user-service/     # 用户服务
├── order-service/    # 订单服务
├── shared-libs/      # 共享库
└── infra/            # 基础设施配置
```

**Monorepo（宫殿群）：**
```
packages/
├── apps/
├── libs/
├── tools/
├── configs/
└── infra/
```

### 3. 掘壕设防 (CI/CD Pipeline)

构筑 CI/CD 如同掘壕设防——分层防护：

```
壕沟三层：

第一层（护城河）— 代码提交门禁
├── lint & format check
├── type check
├── commit message convention
└── branch protection rules

第二层（城墙）— 构建与测试
├── unit tests
├── integration tests
├── build verification
└── security scan (SAST)

第三层（瓮城）— 部署验证
├── staging deployment
├── E2E tests
├── smoke tests
├── canary / blue-green
└── rollback mechanism
```

### 4. 立表开渠 (Infrastructure as Code)

基础设施即代码如同「立表开渠」——用声明式配置管理环境：

- 容器化：Dockerfile 多阶段构建（按「材等」分层）
- 编排：docker-compose / k8s manifests
- IaC：Terraform / Pulumi / CloudFormation
- 环境变量：`.env` + config layering（开发/测试/生产）

## Key Metaphors

- **取址相地** — 技术选型的因地制宜
- **筑基之法** — 项目脚手架的标准化
- **掘壕三层** — CI/CD 的分层防护
- **版筑之制** — 分层构建（多阶段 Docker build）

## References

- See `references/scaffold-templates.md` for project templates per scale
- See `references/ci-cd-patterns.md` for pipeline pattern library

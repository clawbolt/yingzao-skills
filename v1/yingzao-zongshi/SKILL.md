---
name: yingzao-zongshi
description: "营造法式·总释总例 — 软件工程的编码规范、术语标准与设计原则体系。源自北宋《营造法式》「总释总例」篇的模块化建筑智慧，映射为现代软件工程的统一语言与度量基准。Use when: (1) establishing project coding standards and conventions, (2) defining a shared terminology glossary for a team or codebase, (3) creating or reviewing style guides and lint rules, (4) setting up project-level design principles and architectural tenets, (5) onboarding new developers to project conventions, (6) auditing codebase consistency against declared standards."
---

# 营造法式·总释总例 — 编码规范与术语标准

取义《营造法式》卷一「总释」、卷二「总例」：统一度量衡，定名分，明法度。

## Core Principle: 以材为祖

《营造法式》以「材」为基本模数单位，所有构件尺寸由「材」推衍。软件工程以**类型系统**和**接口契约**为「材」——所有模块的尺寸、边界、职责由此推衍。

**模数八等 → 类型精度八级：**

| 材等 | 适用殿阁 | 软件映射 | 示例 |
|------|---------|---------|------|
| 一等材 | 11~13 间大型殿阁 | 分布式系统核心类型 | Protocol Buffers / Thrift IDL |
| 二等材 | 7~10 间殿身 | 微服务间接口 | OpenAPI / GraphQL Schema |
| 三等材 | 5~7 间殿 | 模块间接口 | TypeScript interface / Go interface |
| 四等材 | 3~5 间厅堂 | 组件间接口 | React Props / Vue Props |
| 五等材 | 小殿 | 函数签名 | 函数类型签名 |
| 六等材 | 亭榭 | 工具函数 | 辅助类型 / Utility types |
| 七等材 | 小亭 | 常量与配置 | const / enum |
| 八等材 | 铺作 | 代码风格细节 | ESLint / Prettier 规则 |

## Workflow

### 1. 定名分 (Establish Terminology)

为项目建立统一术语表。每个领域概念只对应一个代码标识符。

```
原则：
- 同一概念 → 同一命名（杜绝 alias）
- 命名反映职责而非实现（UserRepository 而非 UserDB）
- 命名遵循项目所在语言的最高惯例
- 缩写仅限行业通用（URL、HTTP、ID），团队缩写须在术语表中登记
```

### 2. 明法度 (Set Standards)

根据项目规模选择对应的「材等」，确定精度级别：

- 一至三等：强类型、接口文档、变更日志、向后兼容承诺
- 四至五等：类型签名、JSDoc/TSDoc、Props 类型
- 六至八等：常量枚举、lint 规则、格式化配置

### 3. 一度量 (Unify Measurement)

在项目根目录声明度量基准文件：

- `tsconfig.json` / `pyproject.toml` / `go.mod` — 语言版本与编译选项
- `.eslintrc` / `.golangci.yml` / `ruff.toml` — 规则集
- `CONVENTIONS.md` — 团队约定（命名、文件结构、错误处理模式）

### 4. 审合度 (Audit Compliance)

定期审计代码库与标准的一致性：

- Lint 通过率
- 类型覆盖率
- 命名一致性（通过 ast 解析或 grep 模式）
- 接口文档与实现的对齐度

## Key Metaphors

- **以材为祖** — 以类型/接口为根基，其余一切推导而出
- **材分制** — 模数化设计，所有构件尺寸是基准模数的整数倍
- **举折之制** — 曲线渐进而非一步到位，隐喻迭代式标准推行
- **侧脚之制** — 柱微倾以求稳定，隐喻代码审查中的容错设计

## References

- See `references/caili-system.md` for detailed材分制度 mapping to type system patterns
- See `references/naming-conventions.md` for domain-specific naming templates

---
name: yingzao-xiaomu
description: "营造法式·小木作制度 — 精细组件设计与接口工艺规范。源自《营造法式》卷六、七「小木作制度」中的门窗、隔截、栏杆、佛道帐等精细木作，映射为软件工程中的组件设计、API 接口工艺、SDK 设计与插件体系。Use when: (1) designing reusable components or libraries, (2) crafting public API interfaces and SDKs, (3) designing plugin/extension systems, (4) creating component libraries or design systems, (5) implementing adapter and facade patterns, (6) designing developer experience (DX) for internal tools."
---

# 营造法式·小木作制度 — 精细组件设计

取义《营造法式》卷六、七「小木作制度」：门、窗、隔截、栏杆——精密构件赋予建筑以功能与韵味。

## Core Principle: 构件精巧，接口分明

小木作是在大木作骨架上安装的功能性精细构件——对应软件系统中的**可复用组件与 API 接口**。它们直接面向使用者，工艺精度决定体验品质。

## Workflow

### 1. 定制度 (Define Component Specification)

每种小木作构件皆有定制——每种软件组件也需明确规格：

```
组件规格四要素（对应门窗四法）：

1. 尺度（Size）— 接口参数与返回值
   ├── 必选参数 → 门洞宽度（固定）
   ├── 可选参数 → 窗棂样式（可变）
   └── 默认值 → 标准尺寸

2. 枢机（Mechanism）— 组件状态与生命周期
   ├── 初始化 → 安装门框
   ├── 运行态 → 开合旋转
   ├── 错误态 → 限位保护
   └── 销毁 → 拆卸回收

3. 做法详度（Implementation Detail）— 内部实现复杂度
   ├── 简做法 → 直接口（透空不装心）
   └── 详做法 → 复杂接口（格子门、球纹格眼）

4. 安装方式（Mounting）— 集成方式
   ├── 即装式 → 插件注册
   ├── 预埋式 → 编译时注入
   └── 挂载式 → 运行时加载
```

### 2. 精造作 (Craft with Precision)

```
小木作五法 → 组件设计五原则：

格门之法 (Panel Method) — 参数化设计
  ├── 固定格式 + 可变填充
  └── 对应：固定接口 + 可配置行为

栏杆之法 (Railing Method) — 边界约束
  ├── 限制访问范围，保障安全
  └── 对应：输入验证、权限控制、rate limiting

隔截之法 (Partition Method) — 关注点分离
  ├── 功能分区，互不干扰
  └── 对应：模块隔离、namespace 分隔

佛道帐之法 (Shrine Method) — 层次封装
  ├── 外观统一，内部复杂结构隐藏
  └── 对应：Facade 模式、封装复杂子系统

藻井之法 (Ceiling Method) — 装饰层分离
  ├── 结构层与装饰层独立
  └── 对应：业务逻辑与表现层解耦
```

### 3. 立关锁 (Design Security & Validation)

门窗有锁扣插关——组件有校验防护：

```typescript
// 关锁之制 → Input Guard
interface ComponentProps {
  // 望柱之法 — 必填项守卫
  requiredField: string;

  // 寻杖之法 — 范围约束
  count: number; // @min 0 @max 100

  // 格眼之法 — 格式校验
  email: string; // @pattern email

  // 腰串之法 — 关联约束
  confirmPassword: string; // @mustMatch password
}
```

### 4. 试安合 (Integration Testing)

构件安装后须「试安合」——检验接口适配：

- 单元测试 → 构件单体检验
- 集成测试 → 构件与骨架配合
- 契约测试 → 构件间接口吻合度
- E2E 测试 → 整体功能通验

## Key Metaphors

- **格门四抹** — 参数化设计的固定格式+可变填充
- **栏杆寻杖** — 边界约束与输入验证
- **隔截障日** — 关注点分离与模块隔离
- **佛道帐** — 层次封装的 Facade 模式
- **门关锁扣** — 安全校验与防护

## References

- See `references/component-patterns.md` for detailed pattern mapping
- See `references/api-design-checklist.md` for API design review checklist

---
name: yingzao-caihua
description: "营造法式·彩画作制度 — 样式系统、主题设计与前端视觉规范。源自《营造法式》卷十四「彩画作制度」中的五彩遍装、青绿叠晕、刷饰之法，映射为软件工程的 CSS 架构、设计系统（Design System）、主题方案与视觉一致性管理。Use when: (1) designing or implementing a design system, (2) creating CSS architecture or theme systems, (3) establishing color palettes and typography scales, (4) building component style APIs, (5) ensuring visual consistency across an application, (6) implementing dark mode or multi-theme support."
---

# 营造法式·彩画作制度 — 样式系统与视觉设计

取义《营造法式》卷十四「彩画作制度」：丹粉刷饰、五彩遍装、青绿叠晕——色彩赋予木石以等级与美感。

## Core Principle: 装饰不逾制，华彩有法度

彩画作是大木作之上的装饰层——对应**表现层 / 视觉设计**。它必须依附结构（大木作）而存在，不可喧宾夺主，但能提升等级与辨识度。

## 彩画作六等 → 视觉系统六级

```
五彩遍装（最高等级）— Full Design System
  ├── 完整的设计令牌（Design Tokens）
  ├── 组件库 + 主题引擎
  ├── 响应式 + 无障碍
  └── 适用：企业级产品、SaaS 平台

青绿叠晕（高级）— Theme System
  ├── 颜色系统 + 间距系统
  ├── 亮/暗主题
  └── 适用：中型应用

碾玉装（中级）— Component Styles
  ├── 组件级样式 API
  ├── CSS Variables / CSS-in-JS
  └── 适用：组件库

丹粉刷饰（基础）— Utility-First CSS
  ├── Tailwind / Utility classes
  └── 适用：快速原型、小项目

黄土刷饰（简朴）— Minimal Styling
  ├── 最少自定义样式
  └── 适用：内部工具、API 文档

泥饰（最简）— Zero Design
  ├── 浏览器默认样式
  └── 适用：CLI 工具、纯后端
```

## Workflow

### 1. 设色之法 (Color System)

```
彩画作色谱 → Design Tokens：

五彩（主色系）
  ├── 朱 — 主色 / Primary（#C41E3A 范畴）
  ├── 青 — 辅色 / Secondary
  ├── 黄 — 点缀 / Accent
  ├── 绿 — 成功 / Success
  └── 白 — 背景 / Background

叠晕之法（色彩渐变）
  ├── 从深到浅定义色阶（50→950）
  └── 每色至少 5 个梯度的色阶

间装之法（配色方案）
  ├── 对比色 → 焦点元素（CTA）
  ├── 邻近色 → 和谐区域（Dashboard）
  └── 同色系 → 层次区分（层级导航）
```

### 2. 构图之法 (Layout & Composition)

```
彩画构图 → Layout System：

梁枋彩画（水平分段）
  ├── 方心（中心主题区）→ Hero / Main Content
  ├── 箍头（两端约束）→ Header / Footer
  ├── 盒子（装饰单元）→ Card / Module
  └── 找头（过渡连接）→ Spacing / Divider

藻井彩画（穹顶放射）
  ├── 中心圆 → Focus Point
  ├── 放射线 → Navigation
  └── 环带 → Breadcrumbs / Steps
```

### 3. 间色之法 (Spacing & Rhythm)

《营造法式》彩画作讲究「间色」——色彩交替形成节奏：

```
间色节奏 → Spacing Scale：

基准单位 = 4px（如「分」为材的 1/15）
  ├── 4px  → 微间距（文字内距）
  ├── 8px  → 小间距（组件内距）
  ├── 12px → 中间距（组件间距）
  ├── 16px → 标准间距（区块内距）
  ├── 24px → 大间距（区块间距）
  ├── 32px → 超大间距（分段间距）
  └── 48px → 巨间距（页面分段）
```

### 4. 验视之法 (Visual QA)

```
视觉审查三法：

远观法（Zoom Out）— 整体一致性
  ├── 色彩分布是否和谐
  ├── 间距节奏是否均匀
  └── 视觉层次是否清晰

近察法（Zoom In）— 细节精度
  ├── 对齐是否像素精确
  ├── 圆角/阴影是否统一
  └── 动效是否流畅

背光法（Contrast Check）— 可访问性
  ├── WCAG 对比度达标
  ├── 色盲友好
  └── 暗色模式兼容
```

## Key Metaphors

- **五彩遍装** — 完整设计系统
- **叠晕之法** — 色阶与渐变系统
- **间色之法** — 间距与视觉节奏
- **方心构图** — 布局的中心-边缘结构
- **刷饰三等** — 视觉复杂度的三级选择

## References

- See `references/design-tokens.md` for token structure templates
- See `references/theme-architecture.md` for multi-theme CSS architecture

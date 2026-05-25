# 设计令牌结构模板

## 令牌分类

### 颜色令牌 (Color Tokens)
```css
:root {
  /* 主色系 — 五彩 */
  --color-primary-50: ...;
  --color-primary-100: ...;
  /* ... */
  --color-primary-950: ...;
  
  /* 语义色 */
  --color-success: ...;
  --color-warning: ...;
  --color-error: ...;
  --color-info: ...;
}
```

### 间距令牌 (Spacing Tokens)
```css
:root {
  --space-1: 4px;   /* 微间距 */
  --space-2: 8px;   /* 小间距 */
  --space-3: 12px;  /* 中间距 */
  --space-4: 16px;  /* 标准间距 */
  --space-6: 24px;  /* 大间距 */
  --space-8: 32px;  /* 超大间距 */
  --space-12: 48px; /* 巨间距 */
}
```

### 字体令牌 (Typography Tokens)
```css
:root {
  --font-size-xs: 12px;
  --font-size-sm: 14px;
  --font-size-base: 16px;
  --font-size-lg: 18px;
  --font-size-xl: 20px;
  --font-size-2xl: 24px;
  --font-size-3xl: 30px;
  --font-size-4xl: 36px;
  
  --font-weight-normal: 400;
  --font-weight-medium: 500;
  --font-weight-semibold: 600;
  --font-weight-bold: 700;
  
  --line-height-tight: 1.25;
  --line-height-normal: 1.5;
  --line-height-relaxed: 1.75;
}
```

## 令牌文件组织

```
tokens/
├── color.json      # 颜色定义
├── spacing.json    # 间距定义
├── typography.json # 字体定义
├── shadow.json     # 阴影定义
├── motion.json     # 动效定义
└── breakpoints.json # 断点定义
```

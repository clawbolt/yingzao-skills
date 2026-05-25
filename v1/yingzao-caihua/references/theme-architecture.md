# 多主题 CSS 架构

## 三种主题方案

### 方案一：CSS Variables (推荐首选)
```css
/* themes/light.css */
:root[data-theme="light"] {
  --bg-primary: #ffffff;
  --text-primary: #1a1a1a;
}

/* themes/dark.css */
:root[data-theme="dark"] {
  --bg-primary: #1a1a1a;
  --text-primary: #ffffff;
}
```

### 方案二：CSS-in-JS 动态主题
```typescript
const lightTheme = { colors: { primary: '#...', bg: '#...' } };
const darkTheme = { colors: { primary: '#...', bg: '#...' } };

<ThemeProvider theme={isDark ? darkTheme : lightTheme}>
  <App />
</ThemeProvider>
```

### 方案三：Utility-First 覆盖
```css
/* 使用 Tailwind dark: 变体 */
<div class="bg-white dark:bg-gray-900 text-black dark:text-white">
```

## 主题切换检测
```css
/* 跟随系统偏好 */
@media (prefers-color-scheme: dark) {
  :root { --bg-primary: #1a1a1a; }
}

/* 手动切换 */
:root[data-theme="dark"] { --bg-primary: #1a1a1a; }
```

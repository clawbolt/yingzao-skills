# 依赖治理策略模板

## 引入审批流程

```
新依赖引入检查清单:
□ 通过四维评估（可维护性/性能/开发体验/可扩展性）
□ npm 周下载量 > 10万（或同类生态认可）
□ 最近 6 个月有 release
□ 无未修复的高危 CVE
□ 许可证兼容（MIT/Apache-2.0/BSD 优先）
□ Bundle size 增量 < 50KB gzip
□ 团队内至少一人有使用经验
□ 有替代方案时的对比分析
```

## 版本锁定策略

```json
// package.json — 生产依赖锁定 minor
{
  "dependencies": {
    "react": "^18.2.0",        // 锁定 minor
    "next": "^14.1.0"           // 锁定 minor
  },
  "devDependencies": {
    "eslint": "^8.56.0",        // 开发依赖可宽松
    "prettier": "^3.2.0"
  }
}
```

## 定期审计周期

| 频率 | 操作 | 工具 |
|------|------|------|
| 每次CI | 安全扫描 | npm audit / Snyk |
| 每周 | 依赖更新检查 | Dependabot / Renovate |
| 每月 | 许可证审查 | license-checker |
| 每季度 | 依赖健康度评估 | 手动 + 评分卡 |

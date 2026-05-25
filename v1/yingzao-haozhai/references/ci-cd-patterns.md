# CI/CD 管道模式库

## 模式一：三层壕沟（标准）

```yaml
# .github/workflows/ci.yml
name: Three-Layer-Moat

on: [push, pull_request]

jobs:
  # 第一层：护城河 — 提交门禁
  gate:
    runs-on: ubuntu-latest
    steps:
      - lint & format check
      - type check
      - commit message convention

  # 第二层：城墙 — 构建与测试
  build:
    needs: gate
    steps:
      - unit tests
      - integration tests
      - build verification
      - security scan (SAST)

  # 第三层：瓮城 — 部署验证
  deploy-check:
    needs: build
    steps:
      - staging deployment
      - smoke tests
      - e2e tests (critical paths)
```

## 模式二：快速壕沟（轻量）

```yaml
jobs:
  check:
    steps:
      - lint
      - test
      - build
```

## 模式三：殿阁级壕沟（高安全）

在标准三层基础上增加：
- 代码签名
- 依赖供应链验证
- DAST 扫描
- 人工审批门禁
- 蓝绿部署 + 自动回滚
- 生产冒烟测试

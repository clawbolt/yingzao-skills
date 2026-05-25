# 项目脚手架模板

## 单体应用 — 三间小殿

```
project/
├── src/
│   ├── index.ts              # 入口
│   ├── config/
│   │   ├── index.ts          # 配置加载
│   │   └── env.ts            # 环境变量
│   ├── modules/
│   │   ├── users/
│   │   │   ├── user.service.ts
│   │   │   ├── user.controller.ts
│   │   │   └── user.test.ts
│   │   └── shared/
│   │       ├── middleware.ts
│   │       └── utils.ts
│   └── types/
│       └── index.ts
├── tests/
│   ├── integration/
│   └── fixtures/
├── scripts/
│   ├── migrate.ts
│   └── seed.ts
├── package.json
├── tsconfig.json
├── .eslintrc.json
├── .env.example
└── Dockerfile
```

## 微服务 — 七间殿阁

```
services/
├── gateway/                  # API 网关（铺作层）
│   ├── routes/
│   ├── middleware/
│   └── proxy/
├── user-service/             # 用户域（身内槽一）
│   ├── src/
│   ├── tests/
│   └── Dockerfile
├── order-service/            # 订单域（身内槽二）
│   ├── src/
│   ├── tests/
│   └── Dockerfile
├── shared-libs/              # 共享库（脊槫）
│   ├── auth/
│   ├── logger/
│   └── types/
└── infra/                    # 基础设施配置（柱础）
    ├── docker-compose.yml
    ├── k8s/
    └── terraform/
```

## 前端应用

```
app/
├── src/
│   ├── main.tsx              # 入口
│   ├── App.tsx               # 根组件
│   ├── pages/                # 页面（间）
│   ├── components/           # 组件（小木作）
│   │   ├── ui/               # 基础 UI
│   │   └── business/         # 业务组件
│   ├── hooks/                # 自定义 hooks
│   ├── services/             # API 调用
│   ├── stores/               # 状态管理
│   ├── styles/               # 样式（彩画作）
│   │   ├── tokens.css        # 设计令牌
│   │   └── themes/           # 主题
│   └── utils/                # 工具函数
├── public/
├── tests/
├── package.json
├── vite.config.ts
├── tailwind.config.ts
└── tsconfig.json
```

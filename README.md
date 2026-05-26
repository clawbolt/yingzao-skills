# 营造法式 × 软件工程 — 技能库

> 以北宋李诫《营造法式》三十四卷之建筑智慧，映射现代软件研发的标准技能体系。

## 安装

```bash
# 符号链接到 Codex skills 目录
ln -s $(pwd)/v1/* ~/.codex/skills/
ln -s $(pwd)/v2/* ~/.codex/skills/
```

## 结构

```
yingzao/
├── v1/                      # v1: 静态参考（10个独立技能）
│   ├── yingzao-zongshi/     # 总释总例 — 编码规范
│   ├── yingzao-haozhai/     # 壕寨制度 — 脚手架
│   ├── yingzao-damu/        # 大木作 — 架构设计
│   ├── yingzao-xiaomu/      # 小木作 — 组件设计
│   ├── yingzao-shizuo/      # 石作 — 数据库
│   ├── yingzao-caihua/      # 彩画作 — 视觉设计
│   ├── yingzao-gongxian/    # 功限 — 工时估算
│   ├── yingzao-liaoli/      # 料例 — 依赖管理
│   ├── yingzao-tuyang/      # 图样 — API文档
│   └── yingzao-dengdi/      # 等第 — 质量门禁
├── v2/                      # v2: 工作流流水线（6个衔接技能）
│   ├── yz/                  # 总路由 — 自动选择 v2 技能
│   ├── yz:xiangdi/          # 相地 — 技术选型
│   ├── yz:digni/            # 定拟 — 需求定义
│   ├── yz:yingzao/          # 营造 — 执行实现
│   ├── yz:yanghu/           # 养护 — 代码审查
│   ├── yz:jiangzuo/         # 匠作 — 组件设计
│   └── yz:gongcheng/        # 功程 — 工时度量
├── GUIDE.md                 # 完整总纲
└── README.md
```

## v2 快速入口

如果不确定该用哪个 v2 技能，先用 `yz`。它会把请求路由到 `yz:xiangdi`、`yz:digni`、`yz:gongcheng`、`yz:yingzao`、`yz:yanghu` 或 `yz:jiangzuo`。

## 核心隐喻

| 建筑 | 软件 |
|------|------|
| 以材为祖 | 以类型/接口为根基 |
| 材分八等 | 实现精度八级 |
| 四审之法 | 四级代码审查 |
| 五作之法 | 五种组件设计模式 |
| 三校之法 | 三重估算校准 |
| 六作评估 | 技术选型六维度 |

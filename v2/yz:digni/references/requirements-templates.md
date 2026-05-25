# 需求文档模板

## Lightweight (轻量)

```markdown
---
date: YYYY-MM-DD
topic: <topic>
status: defined
---

# <Title>

## What
[1-2 句话描述要做什么]

## Why
[1 句话说明为什么需要]

## Done When
- [ ] [验收条件1]
- [ ] [验收条件2]

## Not Doing
- [明确不做的范围]
```

## Standard (标准)

```markdown
---
date: YYYY-MM-DD
topic: <topic>
status: defined
---

# <Title>

## Problem Frame
[谁受影响，什么在变化，为什么重要]

## Requirements
- R1. [具体用户可见行为]
- R2. [具体用户可见行为]
- R3. [具体用户可见行为]

## Success Criteria
- [如何知道解决了正确的问题]

## Scope Boundaries
- [明确的非目标]

## Key Decisions
- [决定]: [理由]

## Open Questions
### Resolve Before Building
- [阻塞实现的问题]

### Defer to Building
- [实现时再回答的问题]
```

## Deep (深度)

在 Standard 基础上增加：

```markdown
## Stakeholders
- [受影响的团队/角色]

## Dependencies
- [外部依赖和假设]

## Risk Assessment
- [风险]: [缓解措施]

## Migration Notes
- [数据迁移/用户迁移考虑]

## Rollout Plan
- [发布策略：灰度/全量/功能开关]
```

## 需求 ID 命名规范

- 使用 R1, R2, R3 前缀
- 每个 ID 只描述一个行为
- 后续阶段（yingzao, yanghu）通过 ID 引用
- 不得删除或重编号，废弃时标记 `[DEPRECATED]`

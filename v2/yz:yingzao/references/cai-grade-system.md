# 材等制 — Cai-Grade Implementation Guide

## Grade Classification

| Grade | Building Type | Software Mapping | Test Requirement |
|-------|-------------|-----------------|-----------------|
| 1 | 13-bay great hall | Distributed core (payments, auth) | Full suite + security |
| 2 | 7-10 bay hall | Microservice critical path | Full suite |
| 3 | 5-7 bay hall | Module interface | Unit + integration |
| 4 | 3-5 bay hall | Component interface | Unit + key paths |
| 5 | Small hall | Function signatures | Unit tests |
| 6 | Pavilion | Utility functions | Smoke tests |
| 7 | Small pavilion | Constants, config | Manual verification |
| 8 | Shed | Style tweaks | Visual check |

## Decision Rules

- When in doubt, grade UP (safer)
- Public APIs are always Grade 3 minimum
- Anything touching money or PII is Grade 1-2
- Internal admin tools can be Grade 5-6
- Experiments and prototypes Grade 7-8

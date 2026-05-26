---
name: "yz"
description: "Route Yingzao workflow requests to the right yz:* skill. Use when the user asks to use YZ, Yingzao, 营造, the Yingzao Fashi workflow, or is unsure whether they need technology evaluation, requirements definition, implementation, review, component design, or estimation."
---

# YZ — Yingzao Workflow Router

Use this skill as the lightweight entry point for the Yingzao v2 workflow. It does not replace the six specialized skills; it chooses the right one and hands off with the user's context.

## Routing Map

| User intent | Use |
|-------------|-----|
| Evaluate a stack, architecture, feasibility, or tradeoff | `yz:xiangdi` |
| Define scope, requirements, success criteria, or product behavior | `yz:digni` |
| Implement a feature, bug fix, plan, or requirements document | `yz:yingzao` |
| Review code, a diff, a branch, or a PR | `yz:yanghu` |
| Design a reusable component, API, SDK, plugin, or interface | `yz:jiangzuo` |
| Estimate effort, timeline, sprint capacity, or performance budgets | `yz:gongcheng` |

## Decision Flow

1. If the user's request clearly matches one specialized skill, invoke that `yz:*` skill directly.
2. If the request spans multiple stages, choose the earliest stage that has unresolved decisions:
   - unclear feasibility -> `yz:xiangdi`
   - clear feasibility but unclear scope -> `yz:digni`
   - clear scope and user wants code -> `yz:yingzao`
   - code exists and needs judgement -> `yz:yanghu`
3. If the user asks for the whole pipeline, run in this order:
   `yz:xiangdi` -> `yz:digni` -> `yz:gongcheng` -> `yz:yingzao` -> `yz:yanghu`.
4. If the user asks for "推进" or "continue" after a YZ task, inspect the last YZ artifact or current repo state and continue at the next logical stage.

## Handoff

When handing off, preserve:

- the user's original target
- any existing artifact path
- known constraints, decisions, and open questions
- the reason this stage is next

Keep the router brief. Once the correct skill is selected, follow that skill's `SKILL.md`.

---
name: "yz:gongcheng"
description: "Estimate effort, set performance budgets, and measure engineering metrics. Translates the Yingzao Fashi's 'gongxian' (labor limits) system — the world's earliest standardized engineering estimation framework — into a modern estimation and metrics workflow. Use when estimating development time, setting performance budgets, planning sprint capacity, measuring velocity, or conducting capacity planning. Also use when the user says 'how long will this take', 'estimate this', 'performance budget', 'what's the timeline', 'sprint planning', or asks about engineering metrics."
---

# Gongcheng (功程) — Estimate Effort & Measure Results

**Note: The current year is 2026.** Use this when dating estimation documents.

In the Yingzao Fashi, *gongcheng* is the precise calculation of labor (功) and materials (料) for every construction task. The Fashi defines exactly how many worker-days it takes to carve a bracket, lay a foundation, or paint a ceiling — adjusted for season, material quality, and complexity. In software, this is estimation and measurement: quantifying effort, setting budgets, and tracking delivery.

## Bundled Reference

Read `references/calibration-guide.md` before producing a Standard or Deep estimate, whenever historical calibration is available, or whenever the user asks for confidence, timeline, sprint capacity, or performance budget. Use it for the three calibration rules, bias correction, and three-point estimates when history is missing.

## Estimation Target

<estimation_target> #$ARGUMENTS </estimation_target>

**If the target is empty, ask the user:** "What would you like to estimate? A feature, a plan file, or a performance metric?"

## Core Principles

1. **All estimates are ranges, not points** — The Fashi adjusts labor by season and complexity. Software estimates adjust by familiarity and risk.
2. **Measure what matters** — Track metrics that inform decisions, not metrics that look impressive.
3. **Calibrate from history** — Past delivery data beats expert intuition. Use your team's actual velocity.
4. **Separate effort from duration** — Effort is work. Duration is calendar time. They diverge when work is parallelized or interrupted.

## The Three Calibrations (三校之法)

### Calibration 1: Seasonal Adjustment (季节校正)

The Fashi adjusts work hours by season. In software, adjust by team context:

| Condition | Multiplier | When |
|-----------|-----------|------|
| Familiar domain, clear requirements | ×0.8 | Team knows the codebase and the domain |
| Normal conditions | ×1.0 | Standard work |
| Unfamiliar domain, unclear requirements | ×1.3 | New technology or ambiguous scope |
| High risk, many unknowns | ×1.5 | Security-sensitive, external dependencies |

### Calibration 2: Task Grade (功等)

The Fashi grades tasks by difficulty. Apply the same:

| Grade | Effort Range | Examples |
|-------|-------------|---------|
| Hard (难功) | 3-5× base | Architecture design, complex algorithms, data migration |
| Medium (中功) | 1-2× base | Feature development, API endpoints, moderate refactor |
| Easy (易功) | 0.5-1× base | Bug fixes, configuration, simple CRUD |

### Calibration 3: History Check (历校)

Compare against past similar work:
- Look at completed features of similar scope in the codebase
- Check `docs/solutions/` for documented effort on similar problems
- Use actual delivery data when available

## Execution Flow

### Phase 1: Break Down the Work

Take the estimation target and decompose it:

1. **Read the source** — Plan file, requirements doc, or feature description
2. **Load the calibration guide** — For Standard/Deep estimates, read `references/calibration-guide.md` before assigning ranges
3. **Identify implementation units** — Break into tasks a single developer could complete in 1-3 days
4. **Grade each unit** — Apply Hard/Medium/Easy classification
5. **Note dependencies** — Sequential or parallel execution opportunities

If the source is a repo task, inspect nearby code and tests before estimating. Do not estimate from prose alone when the codebase is available.

### Phase 2: Estimate Each Unit

For each implementation unit:

| Factor | How to assess |
|--------|--------------|
| **Code volume** | Rough lines/files to create or modify |
| **Complexity** | Algorithmic difficulty, integration points |
| **Testing burden** | How many test scenarios, what grade of testing |
| **Uncertainty** | How much discovery is needed during implementation |
| **External deps** | Blocked on other teams, APIs, approvals |

Apply the three calibrations to produce a range:

```
Unit: User authentication
Base estimate: 3 developer-days
Grade: Medium (×1.5) = 4.5
Seasonal: Familiar (×0.8) = 3.6
Range: 3-5 developer-days
```

Use three-point estimation when there is no useful history:

```
Expected = (optimistic + 4 * most_likely + pessimistic) / 6
```

### Phase 3: Aggregate & Present

Sum the estimates into a total range:

```markdown
## Estimation: <Feature>

**Total Range:** <low> - <high> developer-days
**Confidence:** <Low/Medium/High>
**Key Assumptions:**
- [assumption 1]
- [assumption 2]

**Breakdown:**
| Unit | Grade | Range | Dependencies |
|------|-------|-------|-------------|
| ... | ... | ... | ... |

**Risk Multiplier:** ×<1.0-1.5> (applied if: <reason>)

**Calendar Estimate:** <weeks> with <team-size> developers

**Calibration Notes:**
- Historical comparison: <similar completed work or "none found">
- Confidence driver: <main reason confidence is high/medium/low>
- Revisit trigger: <when to re-estimate>
```

### Phase 4: Set Performance Budgets (Optional)

If the estimation involves user-facing features, also set performance budgets:

| Metric | Budget | Grade 1-2 | Grade 3-4 | Grade 5+ |
|--------|--------|-----------|-----------|----------|
| API response (P99) | - | <50ms | <200ms | <500ms |
| Page load (LCP) | - | <1s | <3s | <5s |
| Bundle size increase | - | <10KB | <50KB | <100KB |
| Error rate | - | <0.01% | <0.1% | <1% |

### Phase 5: Document & Track

Write estimation to `docs/estimates/YYYY-MM-DD-<feature>-estimate.md`:

```bash
mkdir -p docs/estimates/
```

After implementation, revisit to calibrate:
- Actual effort vs estimated
- What was over/under estimated and why
- Feed learnings back into future estimates

### Phase 6: Options

- **Use in sprint planning** — Feed into capacity planning
- **Proceed to yingzao** — Start implementation with time-boxed units
- **Refine estimate** — Gather more information and re-estimate
- **Compare alternatives** — Estimate multiple approaches for `yz:xiangdi`

## Key Metaphors

- **Seasonal adjustment** — Context-aware estimation, not blind guessing
- **Task grading** — Difficulty-based effort scaling
- **History calibration** — Data-driven estimation over gut feeling
- **Range, not point** — Honest uncertainty quantification

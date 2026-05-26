---
name: "yz:xiangdi"
description: "Evaluate technology choices and project feasibility before building. Translates the ancient practice of 'xiangdi' (site surveying) from the Yingzao Fashi into a systematic tech evaluation workflow. Use when starting a new project, evaluating frameworks or architectures, choosing between technical approaches, or assessing whether a codebase can support a proposed feature. Also use when the user says 'should I use X', 'what technology for', 'evaluate this stack', 'is this feasible', 'tech selection', or asks about tradeoffs between approaches."
---

# Xiangdi (相地) — Evaluate Before You Build

**Note: The current year is 2026.** Use this when dating evaluation documents.

In the Yingzao Fashi, *xiangdi* is the very first act: surveying the land before any foundation is laid. In software, this means understanding your terrain — the existing codebase, the technology landscape, and the constraints that will shape every subsequent decision.

`yz:xiangdi` precedes `yz:digni`. This skill answers **CAN we build it here, and with what?** `yz:digni` answers **WHAT exactly should we build?** `yz:yingzao` answers **HOW do we build it?**

This skill does not implement code. It surveys, evaluates, and documents decisions for later planning.

## Bundled Reference

Read `references/six-crafts-evaluation.md` when running a Standard or Deep evaluation, or whenever the options need explicit scoring. Use it for craft weights, scoring guidance, and the evaluation matrix. For Lightweight evaluations, keep the reference unloaded unless scoring is requested.

## Interaction Method

Use the platform's blocking question tool when available (`request_user_input` in Codex). Otherwise, present numbered options in chat and wait for the user's reply before proceeding. Ask one question at a time.

## Feature Description

<evaluation_target> #$ARGUMENTS </evaluation_target>

**If the evaluation target is empty, ask the user:** "What technology, framework, or architectural question would you like to evaluate?"

Do not proceed until you have a clear target.

## Core Principles

1. **Survey before you choose** — Read the terrain (codebase, constraints, team skills) before recommending a direction.
2. **Name the tradeoffs** — Every choice has a carrying cost. Make it visible.
3. **Match the cai-grade to the building** — Don't prescribe a distributed-system architecture for a single-page tool. Scale the evaluation to the actual problem.
4. **Ground in the repo** — Abstract advice is cheap. Concrete patterns in *this codebase* are what matter.

## Execution Flow

### Phase 0: Scope the Survey

Classify the evaluation into one of three sizes:

- **Lightweight** — Choosing between 2-3 known options for a bounded task (e.g., state management library)
- **Standard** — Evaluating a technology for a new feature or module (e.g., adding real-time capabilities)
- **Deep** — Architectural-level decisions that affect the whole system (e.g., monolith vs microservices, database migration)

Match the depth of the evaluation to the scope. Don't add ceremony for small choices.

### Phase 1: Survey the Terrain (Parallel)

Gather local context before evaluating options.

**Always run:**

- Scan the project's instruction files (`AGENTS.md`, `CLAUDE.md` if present as compatibility) for constraints, conventions, and declared technology choices
- Identify the current technology stack: language, framework, key dependencies, build tools
- Check for existing patterns relevant to the evaluation target

**For Standard and Deep evaluations, also run in parallel:**

- Search `docs/solutions/` for relevant past learnings
- Scan for existing implementations of similar functionality in the codebase
- Check dependency versions and deprecation notices

Consolidate findings into a terrain summary.

### Phase 2: Enumerate Options

Based on the terrain survey, list 2-4 concrete options. For each:

- Brief description (1-2 sentences)
- How it fits the existing terrain
- Key dependencies it introduces
- What it would replace or change

If the user already has a preferred direction, include it as one option alongside alternatives.

### Phase 3: Evaluate with the Six Crafts

The Yingzao Fashi organizes construction into crafts (作). Apply six evaluation dimensions:

| Craft | Dimension | Questions |
|-------|-----------|-----------|
| **大木作** (Timber) | Structural fit | Does this fit the existing architecture? Does it conflict with established patterns? |
| **石作** (Stone) | Data & persistence | How does it affect data models, storage, migration paths? |
| **小木作** (Joinery) | Developer experience | Is the API ergonomic? Will the team adopt it easily? Documentation quality? |
| **彩画作** (Decoration) | Visual & UX impact | Does it affect frontend behavior, performance, or visual consistency? |
| **壕寨** (Fortification) | Operational risk | Deployment complexity, monitoring, failure modes, rollback strategy? |
| **功限** (Labor) | Total cost | Learning curve, implementation time, ongoing maintenance burden? |

Rate each dimension for each option. Do not weight them equally — weight by what matters most for *this* specific evaluation.

### Phase 4: Recommendation & Decision

Present the evaluation results:

1. **Lead with the recommendation** and explain why
2. Show the evaluation matrix briefly
3. Name the key tradeoff the team is accepting with this choice
4. Call out any risks that need mitigation

If the choice is obvious after evaluation, state it directly without a menu.

### Phase 5: Document the Decision

For **Standard** and **Deep** evaluations, create a decision document:

```bash
mkdir -p docs/decisions/
```

Write to `docs/decisions/YYYY-MM-DD-<topic>-decision.md`:

```markdown
---
date: YYYY-MM-DD
topic: <kebab-case-topic>
status: decided
---

# Decision: <Title>

## Context
[Why this evaluation was needed]

## Options Considered
- **Option A**: [description] — [chosen/rejected]
- **Option B**: [description] — [rejected]

## Decision
[What was chosen and why]

## Key Tradeoff
[What we gain and what we give up]

## Consequences
- [Expected positive outcome]
- [Accepted cost or risk]

## Mitigation
[How to address the accepted cost]
```

For **Lightweight** evaluations, document inline in conversation — no separate file needed.

### Phase 6: Handoff

Present next-step options:

- **Proceed to digni (Recommended)** — Run `yz:digni` to define what to build based on this technology choice
- **Deeper research** — Investigate a specific option further
- **Prototype** — Build a small spike to validate the choice
- **Done for now** — Return later

If the user selects "Proceed to digni", invoke `yz:digni` with the evaluation context.

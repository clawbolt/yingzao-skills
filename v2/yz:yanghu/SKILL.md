---
name: "yz:yanghu"
description: "Review code quality through the lens of the Yingzao Fashi's craftsmanship standards. Translates the ancient inspection and quality verification practices into a structured code review workflow. Use when reviewing code, checking a PR, auditing quality, or evaluating a diff. Also use when the user says 'review this', 'check my code', 'is this good', 'code review', 'PR review', or when transitioning from yz:yingzao after implementation. Triggers proactively when code changes are ready for review."
---

# Yanghu (养护) — Review & Maintain Quality

**Note: The current year is 2026.** Use this when dating review artifacts.

In the Yingzao Fashi, *yanghu* is the practice of maintenance and quality verification — ensuring that every joint is tight, every surface is true, and every member carries its load. In software, this is code review: verifying correctness, quality, and structural integrity.

`yz:yingzao` builds the feature. `yz:yanghu` verifies it's built to standard.

## Bundled Reference

Read `references/inspection-checklists.md` before starting Phase 2. Use it as the concrete checklist for the four inspections. For Grade 1-4 changes, cover every inspection explicitly. For Grade 5-8 changes, use the checklist to spot-check the relevant risks.

## Review Target

<review_target> #$ARGUMENTS </review_target>

**If the review target is empty:**
- Check if there are uncommitted changes on the current branch
- If yes, review those changes
- If no, ask: "What would you like me to review? A PR number, branch name, or file path?"

## Core Principles

1. **Review by the cai-grade** — A Grade 8 tool gets a lighter review than a Grade 1 payment system. Adjust depth accordingly.
2. **Structure before style** — Check structural soundness (correctness, safety, data integrity) before cosmetic issues (naming, formatting).
3. **Four inspections, not one** — Follow the Fashi's four-level inspection system.
4. **Be specific** — Point to exact files and lines. Vague feedback is useless feedback.

## The Four Inspections (四审之法)

### First Inspection: Structural (结构审查)

Check the load-bearing members:

- [ ] **No single points of failure** — Is there a "single pillar hall" that collapses if one thing breaks?
- [ ] **Module boundaries are clean** — No circular dependencies, no cross-boundary reaching
- [ ] **Error propagation is sound** — Failures travel to the right layer, not swallowed or duplicated
- [ ] **State lifecycle is safe** — No partial writes, orphaned data, or inconsistent state on failure
- [ ] **Integration points are solid** — External calls have timeouts, retries, and fallbacks

### Second Inspection: Craftsmanship (精工审查)

Check the joinery quality:

- [ ] **Boundary conditions handled** — Empty collections, null inputs, max values
- [ ] **Concurrency safety** — Race conditions, deadlocks, atomic operations
- [ ] **Resource management** — Connections closed, files released, memory bounded
- [ ] **Error messages are useful** — Not just "error occurred" but what went wrong and where
- [ ] **No unnecessary complexity** — If there's a simpler way that works, prefer it

### Third Inspection: Materials (料例审查)

Check the dependencies and data:

- [ ] **No unnecessary new dependencies** — Every new import must justify itself
- [ ] **Existing patterns followed** — Did the implementation use what's already in the codebase?
- [ ] **Data transformations are correct** — Map, filter, reduce, serialize — check each step
- [ ] **Database queries are efficient** — No N+1, no missing indexes, no full table scans
- [ ] **Secrets and credentials** — No hardcoded keys, proper env var usage

### Fourth Inspection: Verification (验料审查)

Check the test coverage:

- [ ] **Core paths are tested** — Happy path + primary error paths
- [ ] **Tests are meaningful** — They verify behavior, not just that code runs
- [ ] **Edge cases covered** — The boundaries identified in the Second Inspection
- [ ] **Integration tests exist** — Not everything is mocked; real objects through real paths
- [ ] **Test naming describes intent** — "returns 404 when user not found" not "test1"

## Execution Flow

### Phase 1: Gather Context

Determine what to review:
- If PR number: `gh pr view <number> --json title,body,files`
- If branch: `git diff main...<branch>`
- If files: read them directly
- If 'latest': check the most recent branch or uncommitted changes

Always gather the actual diff before judging:
- Check `git status --short`
- Identify the base branch when reviewing a branch or PR
- Read changed files around the touched lines, not just the diff hunk
- Search for tests or callers affected by the change

Determine the cai-grade:
- Grade 1-2 (core): Run all four inspections thoroughly
- Grade 3-4 (standard): Run all four inspections, lighter on the fourth
- Grade 5-8 (utility): Run inspections one and two, spot-check three

### Phase 2: Run Inspections

Execute the four inspections in order. Record findings with:
- Severity: P1 (blocks merge), P2 (should fix), P3 (nice to have)
- Location: file path and line number
- Description: what's wrong and why it matters
- Suggestion: concrete fix or direction

Review stance:
- Lead with actionable defects, ordered by severity
- Do not list style preferences unless they affect correctness, maintainability, or project conventions
- If no issues are found, say so clearly and name any verification gap that remains
- Prefer exact local file references with line numbers

### Phase 3: Synthesize Findings

Consolidate findings into a review report:

```markdown
## Yanghu Review: <Title>

**Target:** [PR/branch/files]
**Cai-Grade:** [1-8]
**Verdict:** [APPROVE / REQUEST CHANGES / APPROVE WITH CONCERNS]

### P1 — Blocks Merge
- [finding]

### P2 — Should Fix
- [finding]

### P3 — Nice to Have
- [finding]

### Strengths
- [What's done well — always include this]
```

### Phase 4: Present & Iterate

Present findings. For P1 items:
- The change cannot ship until resolved
- Offer to help fix immediately

For P2 items:
- Recommend fixing before merge
- Offer to fix or suggest approach

For P3 items:
- List them for awareness
- Suggest addressing in follow-up

After fixes, re-run relevant inspections.

## Key Metaphors

- **Four Inspections** — Structure, Craftsmanship, Materials, Verification
- **Cai-grade review depth** — Match review rigor to system importance
- **Structural before cosmetic** — Never prioritize style over soundness
- **Single pillar warning** — Flag any single point of failure

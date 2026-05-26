---
name: "yz:yingzao"
description: "Execute implementation plans by building complete, tested features following project patterns. Translates the core act of 'yingzao' (construction) from the Yingzao Fashi into a disciplined implementation workflow. Use when implementing a feature, fixing a bug, or executing a plan. Also use when the user says 'build this', 'implement the plan', 'start coding', 'let's ship', or when transitioning from yz:digni with defined requirements. Triggers on any request to write production code."
---

# Yingzao (营造) — Build the Thing

**Note: The current year is 2026.** Use this when dating work artifacts.

In the Yingzao Fashi, *yingzao* is the act of construction itself — laying foundations, raising timber, installing joinery. This is where the plan meets the material. In software, this is implementation: writing code, tests, and shipping working features.

`yz:digni` defines **WHAT** to build. `yz:yingzao` builds it. `yz:yanghu` reviews it.

## Bundled Reference

Read `references/cai-grade-system.md` before changing code. Use it to classify the change, choose the minimum verification depth, and decide whether a follow-up `yz:yanghu` review is required. When the grade is uncertain, grade up.

## Input Document

<work_input> #$ARGUMENTS </work_input>

**If the input is empty, ask the user:** "What would you like to build? Describe the feature, provide a plan file path, or give a requirements document."

## Core Principles

1. **Start fast, execute faster** — Get clarification once, then build. Don't over-plan in an execution workflow.
2. **Follow the cai-grade** — Match implementation precision to system importance. Core systems get strong types and full tests. Internal tools get pragmatic coverage.
3. **Build like a timber frame** — Structural members first (data models, interfaces), then joinery (wiring, integration), then decoration (polish, styling).
4. **Ship complete features** — A finished feature that ships beats a perfect feature that doesn't.
5. **Test as you build** — Continuous testing prevents big surprises. Run tests after each meaningful change.

## The Cai-Grade System (材等制)

Before starting implementation, classify the change's importance:

| Cai-Grade | System Type | Requirements |
|-----------|-----------|-------------|
| Grade 1-2 | Core business (payments, auth) | Full test coverage, type safety, security review |
| Grade 3-4 | Important features (CRUD, APIs) | Core path tests, interface contracts, error handling |
| Grade 5-6 | Internal tools, scripts | Happy path tests, basic error handling |
| Grade 7-8 | Experiments, one-offs | Works on my machine is fine |

This classification determines test depth, review requirements, and commit standards.

## Execution Flow

### Phase 1: Understand the Work

1. **Read the input document** (plan, requirements, or description)
   - If from `yz:digni`: read the requirements doc thoroughly, carry forward all decisions
   - If from a plan file: read the implementation units, dependencies, and test scenarios
   - If raw description: ask clarifying questions until the scope is clear

2. **Classify the cai-grade**
   - Read `references/cai-grade-system.md`
   - State the chosen grade and why before editing
   - Use the grade to decide test depth and whether `yz:yanghu` is mandatory

3. **Scan the codebase** for:
   - Existing patterns to follow (the Fashi principle: reuse before invent)
   - Related code that will be affected
   - Project conventions from `AGENTS.md`

4. **Set up the branch:**
   ```bash
   current_branch=$(git branch --show-current)
   default_branch=$(git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's@^refs/remotes/origin/@@')
   # If on default branch, create a feature branch
   if [ "$current_branch" = "$default_branch" ] || [ "$current_branch" = "main" ] || [ "$current_branch" = "master" ]; then
     # Suggest creating a branch
   fi
   ```

5. **Create a task list** from the plan or requirements

Do not edit files until the target, cai-grade, affected area, and verification command are known.

### Phase 2: Build (Structural Order)

Follow the timber-frame construction order — structure before decoration:

#### Step 1: Foundation (Data & Types)
- Define data models, schemas, or type interfaces
- Set up database migrations if needed
- Establish the type contracts that other code will depend on

#### Step 2: Frame (Core Logic)
- Implement the core business logic
- Build services, handlers, or functions
- Connect data layer to logic layer

#### Step 3: Joinery (Integration)
- Wire up API endpoints or UI components
- Connect to external services
- Implement error handling and validation

#### Step 4: Decoration (Polish)
- Add styling, formatting, UX refinements
- Add logging, monitoring hooks
- Clean up, refactor for clarity

### Phase 3: Test Continuously

After each structural step:

- Run relevant tests
- Fix failures immediately
- Add new tests for new functionality
- Verify integration points

**Minimum test requirements by cai-grade:**
- Grade 1-2: Unit + integration + edge cases + security scenarios
- Grade 3-4: Unit + core path integration tests
- Grade 5-6: Happy path + basic error cases
- Grade 7-8: Smoke test only

If the repo has no obvious test command, inspect package scripts, build files, or project docs before deciding. If verification cannot be run, record exactly why and what manual checks were performed.

### Phase 4: Incremental Commits

After each logical unit:

```bash
# Verify tests pass
# Stage only related files (not git add .)
git add <files for this unit>
git commit -m "feat(scope): description of this unit"
```

Commit message convention:
- `feat(scope):` for new features
- `fix(scope):` for bug fixes
- `refactor(scope):` for restructuring

### Phase 5: Quality Gate

Before finalizing, run:

- [ ] All tests pass
- [ ] Lint/type checks pass
- [ ] Code follows existing patterns
- [ ] No console errors or warnings
- [ ] Requirements from `yz:digni` are satisfied (check each R1, R2...)
- [ ] Open questions were resolved during implementation
- [ ] `git diff` was reviewed for unrelated changes, accidental debug code, and generated noise

### Phase 6: Ship or Review

Present options:

- **Proceed to yanghu (Recommended)** — Run `yz:yanghu` for structured code review
- **Create PR directly** — For low cai-grade changes that don't need full review
- **Run tests again** — If anything feels uncertain
- **Simplify** — Review what was built and trim unnecessary complexity

If "Proceed to yanghu" is selected, invoke `yz:yanghu` with the current branch or changed files.

## Key Metaphors

- **Foundation → Frame → Joinery → Decoration** — Build in structural order, never skip ahead
- **Cai-grade system** — Match rigor to importance
- **Incremental raising** — Commit in logical units, not all at once
- **Timber before paint** — Never decorate a shaky structure

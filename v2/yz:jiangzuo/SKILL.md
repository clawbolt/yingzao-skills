---
name: "yz:jiangzuo"
description: "Design reusable components, libraries, and APIs with the precision of a master craftsman. Translates the Yingzao Fashi's thirteen crafts (十三作) into a systematic component design workflow. Use when designing a component library, crafting an SDK, designing a plugin system, creating reusable utilities, or architecting an API surface. Also use when the user says 'design a component', 'build a library', 'create an SDK', 'API design', 'reusable module', or asks about interface design patterns."
---

# Jiangzuo (匠作) — Craft Components with Precision

**Note: The current year is 2026.** Use this when dating design documents.

In the Yingzao Fashi, *jiangzuo* refers to the thirteen specialized crafts — each with standardized dimensions, materials, and methods. Every bracket, every door panel, every railing follows a precise specification so that it can be produced reliably and assembled seamlessly. In software, this is component design: creating reusable parts with clear interfaces, consistent behavior, and documented contracts.

This skill is about **designing** components. For **implementing** them, use `yz:yingzao`.

## Bundled Reference

Read `references/five-crafts-methods.md` when choosing or validating a component design method. Use it to map the target to Panel, Railing, Partition, Shrine, or Ceiling method and to apply the method-specific checks before finalizing the design.

## Design Target

<design_target> #$ARGUMENTS </design_target>

**If the design target is empty, ask the user:** "What component, library, or API would you like to design?"

## Core Principles

1. **Standard dimensions first** — Define the interface before the implementation. The Yingzao Fashi specifies every bracket's dimensions before a single piece of wood is cut.
2. **Mounting points matter** — How a component connects to the system is as important as what it does internally.
3. **Grade your precision** — A public SDK needs tighter contracts than an internal utility.
4. **Document the contract, not the internals** — Users need to know what it does and how to call it, not how it works inside.

## The Five Craft Methods (五作之法)

### Method 1: Panel Method (格门之法) — Parameterized Design

For components that accept configuration:

- Define the complete parameter surface (required + optional + defaults)
- Every parameter should have a clear purpose — no mystery flags
- Provide sensible defaults so the simplest call works

```typescript
// Good: The simplest call works, complex calls are possible
createWidget({ name: "my-widget" })                    // minimal
createWidget({ name: "my-widget", theme: "dark" })     // configured
createWidget({ name: "my-widget", theme: "dark", on: { click: handler } }) // full
```

### Method 2: Railing Method (栏杆之法) — Boundary Constraints

For components that guard access or enforce rules:

- Input validation at the boundary, not deep inside
- Clear error messages that tell users what to fix
- Type constraints that prevent misuse at compile time

### Method 3: Partition Method (隔截之法) — Separation of Concerns

For components that divide functionality:

- Each partition has a single responsibility
- Partitions communicate through defined channels, not shared state
- Adding a new partition doesn't require modifying existing ones

### Method 4: Shrine Method (佛道帐之法) — Layered Encapsulation

For components that wrap complex subsystems:

- Simple external interface, complex internal structure
- Hide implementation details behind a facade
- Allow escape hatches for power users, but don't expose them by default

### Method 5: Ceiling Method (藻井之法) — Decoration Layer

For components that add presentation or formatting:

- Business logic and presentation are separate layers
- The same data can have multiple presentations
- Decoration never changes underlying behavior

## Execution Flow

### Phase 1: Survey Existing Patterns

Before designing anything new:
- Search the codebase for similar components
- Check if an existing component can be extended instead of creating a new one
- Identify the conventions this component should follow

### Phase 2: Define the Contract

Write the component specification:

```markdown
## Component: <Name>

### Purpose
[One sentence: what it does and why it exists]

### Interface
[Type signature, API surface, or function signature]

### Parameters
| Param | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| ...   | ...  | ...      | ...     | ...         |

### Return Value
[What it returns and in what format]

### Errors
| Error | Trigger | Recovery |
|-------|---------|----------|
| ...   | ...     | ...      |

### Examples
[2-3 usage examples showing simple to complex]
```

### Phase 3: Validate the Design

Check against these criteria:

- [ ] **Completeness** — Does the interface cover the stated purpose?
- [ ] **Consistency** — Does it follow existing project conventions?
- [ ] **Minimal surface** — Is every parameter and method necessary?
- [ ] **Composability** — Can it be combined with other components?
- [ ] **Testability** — Can each behavior be tested in isolation?
- [ ] **Documentation** — Can a new developer use it from the spec alone?

### Phase 4: Document

Write the design to `docs/designs/YYYY-MM-DD-<component>-design.md`:

```bash
mkdir -p docs/designs/
```

Include:
- Contract specification from Phase 2
- Design decisions and rationale
- Alternative approaches considered
- Integration notes (how it connects to the system)

### Phase 5: Handoff

Present options:

- **Proceed to yingzao** — Run `yz:yingzao` to implement this design
- **Review the design** — Get feedback before implementing
- **Prototype** — Build a quick spike to validate the interface
- **Done for now** — Document is ready for later use

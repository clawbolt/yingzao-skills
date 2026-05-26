---
name: "yz:digni"
description: "Define requirements and scope through collaborative dialogue before implementation. Translates the ancient practice of 'digni' (crafting the plan specification) from the Yingzao Fashi into a requirements definition workflow. Use when defining a feature's behavior, scope, and success criteria. Also use when a user describes a feature idea, asks 'help me think through X', presents a problem with multiple solutions, or seems unsure about scope or direction. Triggers on phrases like 'I want to build', 'the feature should', 'requirements for', 'define the scope', or when transitioning from yz:xiangdi."
---

# Digni (定拟) — Define What to Build

**Note: The current year is 2026.** Use this when dating requirements documents.

In the Yingzao Fashi, *digni* is the act of defining and specifying — determining the exact dimensions, materials, and methods before any timber is cut. In software, this is requirements definition: what the feature does, what it does not do, and how we know it's done.

`yz:xiangdi` answers **CAN we build it here?** `yz:digni` answers **WHAT exactly should we build?** `yz:yingzao` answers **HOW do we build it?**

This skill does not implement code. It explores, clarifies, and documents decisions for later implementation.

## Bundled Reference

Read `references/requirements-templates.md` before writing any requirements document. Use it to choose the right template for Lightweight, Standard, or Deep work. Do not duplicate the whole reference in conversation; load only the template depth needed for the current feature.

## Interaction Method

Use the platform's blocking question tool when available (`request_user_input` in Codex). Otherwise, present numbered options in chat and wait for the user's reply before proceeding. Ask one question at a time. Prefer single-select multiple choice.

## Feature Description

<feature_description> #$ARGUMENTS </feature_description>

**If the feature description above is empty, ask the user:** "What would you like to define? Please describe the feature, problem, or improvement you're thinking about."

Do not proceed until you have a feature description.

## Core Principles

1. **Right-size the ceremony** — A small feature gets a brief alignment. A cross-cutting change gets a thorough spec. Match the document to the work.
2. **Be a thinking partner** — Suggest alternatives, challenge assumptions, explore what-ifs. Don't just extract requirements.
3. **Resolve product decisions here** — User-facing behavior, scope boundaries, and success criteria belong in this workflow. Technical implementation belongs in `yz:yingzao`.
4. **Keep implementation out** — Do not include libraries, schemas, endpoints, or file layouts unless the requirement is itself about a technical change.
5. **Apply YAGNI to ceremony** — If the feature is clear and small, confirm understanding and move on. Don't force a long dialogue.

## Execution Flow

### Phase 0: Resume & Assess

#### 0.1 Check for Existing Work

Look for:
- Recent `*-decision.md` files in `docs/decisions/` (from `yz:xiangdi`)
- Recent `*-requirements.md` files in `docs/requirements/`
- Related plans or specs in `docs/plans/`

If a relevant document exists, offer to resume from it.

#### 0.2 Assess Scope

Classify the work:
- **Lightweight** — Small, well-bounded, low ambiguity
- **Standard** — Normal feature with some decisions to make
- **Deep** — Cross-cutting, strategic, or highly ambiguous

#### 0.3 Quick Gate: Already Clear?

If requirements are already clear from the description:
- Confirm understanding briefly
- Skip to Phase 2 (capture) or go straight to `yz:yingzao` for implementation
- Only create a requirements document when it adds durable value

### Phase 1: Collaborative Dialogue

Ask questions one at a time. Start broad, then narrow.

**Explore these dimensions (adapt order to context):**

1. **Who is affected** — End users, internal teams, other systems
2. **What changes** — New behavior, modified behavior, removed behavior
3. **Why now** — What triggers this need
4. **Success criteria** — How do we know it works
5. **Scope boundaries** — What is explicitly NOT included
6. **Edge cases** — What happens when things go wrong

Bring your own ideas and challenges. Don't just interview — suggest alternatives and push back on ambiguous framing.

**Exit condition:** Continue until the feature is clear OR the user wants to proceed.

### Phase 2: Capture the Requirements

Write a requirements document when the conversation produced durable decisions.

**Structure (omit inapplicable sections):**

```markdown
---
date: YYYY-MM-DD
topic: <kebab-case-topic>
status: defined
decision_ref: docs/decisions/YYYY-MM-DD-<topic>-decision.md  # if from yz:xiangdi
---

# <Topic Title>

## Problem Frame
[Who is affected, what is changing, and why it matters]

## Requirements
- R1. [Concrete user-facing behavior]
- R2. [Concrete user-facing behavior]

## Success Criteria
- [How we know this solved the right problem]

## Scope Boundaries
- [Explicit non-goals]

## Key Decisions
- [Decision]: [Rationale]

## Open Questions
### Resolve Before Building
- [Questions that block implementation]

### Defer to Building
- [Questions that should be answered during implementation]
```

**For Lightweight work:** Skip the document. Align in conversation and proceed.

**For Standard/Deep:** Always create the document. Use stable IDs (`R1`, `R2`) so later stages can reference them.

Write to `docs/requirements/YYYY-MM-DD-<topic>-requirements.md`.

```bash
mkdir -p docs/requirements/
```

### Phase 3: Handoff

Present next-step options:

- **Proceed to yingzao (Recommended)** — Run `yz:yingzao` to implement based on these requirements
- **Ask more questions** — Continue refining the requirements
- **Review and refine** — Improve the document through self-review
- **Done for now** — Return later

If "Proceed to yingzao" is selected, invoke `yz:yingzao` with the requirements document path.

---
name: jstack-design
description: "Design before you build: settle open decisions, name the domain, and sketch the interface. Compare alternatives when there is a real trade-off. Use for new features, changes across module boundaries, architecture choices, or 'grill me'."
---

# Design

Settle open decisions and define the interface before you build. Use the request and the settled decisions to guide the sketch.

## 1. Ground

Trace every system the change touches, the way the `jstack-explain` skill does: entry points, data flow, owners, and the reasons behind the current shape. A reason you find becomes a constraint, not a guess. Read `CONTEXT.md` or `CONTEXT-MAP.md` and `docs/adr/` when they exist, and use their terms.

Done when you can draw how the affected flow works today, with `file:line` anchors.

## 2. Settle Open Decisions

- Look up facts the code, tools, or docs can answer. Choose routine implementation details that fit the settled scope.
- Ask about unresolved preferences, priorities, or product decisions that affect the result. Use one question per decision in your harness's question tool. In each round, group the decisions whose prerequisites are settled. For each genuine choice, give concrete options and put the recommended option first, marked `(Recommended)`.
- When an earlier answer conflicts with new evidence, say so and reopen that one decision.

If the scope is settled, proceed without asking for confirmation. State assumptions that affect the result. Wait for the person's decision when a product choice is open or explicit approval is required.

## 3. Name

Hold the domain language to one word per concept.

- When the person uses a term that conflicts with `CONTEXT.md`, or a vague word ("account" for both Customer and User), call it out and propose the precise term.
- Test relationships with concrete edge-case scenarios ("an order is half shipped and then cancelled: what happens?").
- When the code disagrees with what the person says, show the contradiction.
- Record each resolved term in `CONTEXT.md` the moment it settles, using [references/context-format.md](references/context-format.md). The file is a glossary only, free of implementation detail.
- Offer an ADR only when a decision is hard to reverse, surprising without context, and the result of a real trade-off, using [references/adr-format.md](references/adr-format.md).

## 4. Sketch the Interface

Write a caller example first, then derive the types and signatures from it. Use stubs or pseudocode as needed. One sketch is enough when the constraints point to one interface. If viable interfaces involve a real trade-off, sketch the structurally different options and compare their consequences.

Check each sketch against the red flags in [references/interfaces.md]: shallow module, information leakage, temporal decomposition, pass-through method. Assess **depth** (behavior hidden behind a small interface), **locality** (change concentrates in one place), and **seam** placement (where tests and adapters attach). Choose the interface that fits the constraints and state why.

Done when one sketch is chosen, its usage example compiles in your head, and its reasons are written down.

## 5. Build against the sketch

Load `jstack-craft`, then implement the sketch. The sketch is the contract. A deviation (a parameter the sketch did not foresee, a caller that must know internal rules) is a signal: decide whether the sketch, the requirement, or the implementation is wrong, and say which.

**Scrap** the sketch when the same workaround keeps appearing, unrelated edge cases each need a special branch, or types need escape hatches to compile. Re-ground on what you built, redesign as if the new constraints had been there from day one, make the new sketch smaller than the old one, and return to step 4.

---
name: architect
description: "Settle a one-way door before code locks it: persisted data or schema, a public write contract, a security boundary, an ownership model, or a seam an accepted ADR governs. Invoke as soon as work meets one; leave routine, local, and safely reversible choices to implementation."
---

# Architect

Own one costly-to-reverse design question from grounding through human agreement. Produce a technical shape the human can accept, not production implementation.

## Process

1. **Gate and bound.** State the question, why the answer is costly to reverse, the decision it blocks, accepted constraints, protected behavior, and a scope bound. If evidence already settles the answer or the choice is safely reversible, return `No-architecture-decision` with the evidence and next handoff, then stop. If a material observation cannot be obtained within the bound, return `Inconclusive`. Once the gate passes, announce the deliverable location under [deliverable.md](references/deliverable.md#location-and-identity).
2. **Ground.** Inspect the present behavior, relevant history and rationale, accepted decisions, project conventions, and validation paths for every system the proposed shape touches. Separate observation, accepted meaning, proposed meaning, inference, and unknowns. Gather missing empirical evidence through bounded observation or a disposable experiment.
3. **Require settled domain meaning.** Before arena, ensure every term, relationship, or invariant that could materially change the alternatives has accepted meaning. If a blocking ambiguity remains, return `Inconclusive` with the exact unresolved semantic decision.
4. **Choose depth internally.** For a narrow boundary, show the owner, its public interface, immediate callers, and affected neighboring obligations while leaving unrelated structure fixed. For a system shape, show enough owners and end-to-end journeys to prove the boundaries work together.
5. **Run the arena.** Read [arena.md](references/arena.md) and [design-quality.md](references/design-quality.md) and run the arena they define, through synthesis or `Inconclusive`.
6. **Synthesize.** Read [deliverable.md](references/deliverable.md) and build one proposed decision package with its required content. Keep reversible implementation choices unset. Run a `spike` on any platform behavior the package relies on only when getting it wrong would invalidate the one-way door.
7. **Agree.** Explain the package through a `walkthrough` page showing what callers do and what each boundary owns and hides. In the same message, state what lost, why, and what remains uncertain. Pause for explicit agreement.
8. **Materialize and stop.** After agreement, incorporate accepted feedback and write the brief under [deliverable.md](references/deliverable.md) with status `Accepted`. Return the exact location implementation must consume and any ADR candidate, then stop.

## Outcomes

- `No-architecture-decision`: evidence settles the question, or the remaining choice is reversible.
- `Agree-ready`: the proposed decision package is complete enough to accept.
- `Agreed`: the accepted design is written and its implementation-facing location is known.
- `Inconclusive`: name the reached bound, evidence gathered, missing observation, and safest next step.

## Completion criteria

The human can accept or reject one grounded shape from the caller's point of view; every material invariant has a single owner, alternatives received independent comparison, uncertainty stays explicit, and no implementation began.

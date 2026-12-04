---
name: strategic-programming
description: "Design and write code that stays easy to change. Fix each defect at its cause without stacking state, and build a piece only for a live case. Load it before you write, change, plan, or review code, and before you decide whether to add a piece such as a state, guard, option, table, or abstraction."
---

# Strategic programming

Leave the system easier to understand and modify. Satisfy the agreed behavior with the least custom machinery that preserves its design, safety, and operational properties.

## Ground the change

Read the agreed request or brief, the project's `AGENTS.md` (including its stakes and coding standards), and the gate configuration. Trace the real callers, state, data flow, and every existing codebase path that creates, changes, or ends the parent entity's authority before editing, rather than reasoning from a single file.

Identify the authoritative owner of each invariant, and keep callers free of its hard detail. Fix a defect at its root cause by changing the design so the bad state cannot occur. Inspect sibling callers before assuming the reported path is the whole problem.

Resolve reversible implementation choices locally. If the code shows that an agreed behavior, public contract, security boundary, or one-way door is wrong or has a much simpler form, surface that exact gap to the human instead of silently building around it.

## Minimize owned machinery

After reading the flow, stop at the first option that satisfies the agreed behavior:

1. Remove the cause through deletion, direct composition, or an existing capability.
2. Reuse or extend an implementation the repository already has.
3. Use the standard library or native platform capability.
4. Use an already-installed dependency.
5. Add the smallest custom implementation the behavior requires.

Get a [second opinion](references/second-opinion.md) when crossing a one-way door or choosing between distinct architectures. Skip it for local choices with one clear form.

Do not copy an existing repository pattern blindly. Ask why each piece exists: a recorded decision (such as an ADR or standard) or a behavior lost without it. A default nobody chose is a candidate for deletion.

Every **piece** (a state, column, guard, timer, flag, setting, abstraction, or test) earns its place. A case is **live** when its **probability** (in ordinary use at the product's current stage, or from an untrusted actor who can gain access or harm someone else) and real **impact** (on users, data, security, accessibility, or the codebase) justify the **cost** (complexity, rework, and regression risk) of handling it.

External calls fail, time out, or lose responses. Handle those failures with **recovery** (re-reading authoritative server state after an uncertain write and retrying safely), rather than leaving stale local state in place or building timers, locks, queues, or client state machines for every ordering. If the follow-up read also fails, report that the state is unconfirmed rather than falling back to stale pre-write data.

A case is **improbable** when it requires independent failures to coincide in the same window, can be triggered only by stripping security controls or faking impossible platform behavior, affects only a trusted user acting against themselves, belongs to a later issue, or costs more complexity than the project's stated stakes justify. An improbable case gets no code. Record it in one line in your report: the case, what happens if it occurs, and what handling it would cost.

Low stakes reduce edge-case machinery and backward compatibility, never the invariants the repository declares in `AGENTS.md` or ADRs. Never minimize away agreed behavior, repository invariants (such as user isolation, ownership, or ending access when authority ends), trust-boundary validation, data-loss protection, accessibility, or green gates. This is the **harm list**. A blocker raised against any item on the harm list or a repository invariant, whether in a pre-code design check or in `refine`, cannot be dismissed unilaterally: close it in the design or code, refute it with direct evidence, or stop for explicit human approval. An existing defect elsewhere in the codebase does not excuse introducing it in new code.

## No stacking state

When fixing a defect, replace the flawed representation and delete the old one so one source of truth remains.

If a fix requires adding a new timer, lock, queue, flag, or cross-operation coordinator, stop. Do not patch on top of the current structure. Take one of two moves instead:

1. Move the invariant to a single authoritative owner (such as a server transaction or a server re-read on reload) and delete the client coordination.
2. Drop the edge-case behavior and record it as one report line, or stop and ask the human when dropping it would weaken security or data integrity.

## Hide complexity

Give each policy one clear home behind small, honest interfaces. Use the deletion test: if removing a module spreads its complexity across callers, it has depth; if the complexity disappears, the module is dead weight.

Validate unknown external or persisted data at the boundary, then operate on safe application types. Check hard-coded external format or host rules against primary platform documentation instead of guessing from one example, and enforce ownership and authorization on every write path, including conflict and upsert paths. Keep reads read-only: loading or rendering a view never silently grants access or mutates persisted state. Keep authoritative facts instead of reconstructing them from incidental signals.

Enumerate state transitions only when a concrete bug or shared write boundary depends on ordering. Do not add machinery for interaction dimensions the change does not need.

## Prove and finish

Prove each agreed behavior on the running product at its narrowest faithful seam, using evidence that would look different if the behavior were broken. Before keeping a test, apply [test value](references/test-value.md).

After your final edit, inspect the diff for duplicated policy, leftover state, avoidable machinery, and broken callers, then run the focused tests and affected project gates. Do not claim completion with an unverified state or a known in-scope defect.

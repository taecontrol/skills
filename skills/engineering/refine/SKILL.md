---
name: refine
description: "Run one independent product review on a working change with another model (two parallel focused critics on full-stack changes), fix confirmed blockers directly in the author's context without stacking state, add targeted regression tests, and verify the fixes in one bounded re-check. Use after a change works and before shipping a pull request."
---

# Refine

The change works. Now get independent review on another model to break it on the running product, fix real blockers cleanly yourself, protect them with targeted tests, and confirm the fixes hold.

Your inputs are the worktree, the short agreement (or request), the project's stakes, the diff range from the base commit, and your proof from building.

## 1. Review once

Dispatch two fresh critics in parallel on a model different from the one that wrote the code (such as `astra xhigh` when Opus built, or the model the human named) using [reviewer.md](references/reviewer.md) in **Open review** mode:

- **Critic A (Boundaries and data):** schema and record lifecycle, ownership on every write path, ending access when authority ends, input validation against primary platform docs, and secret handling.
- **Critic B (Sessions and recovery):** realistic user sessions on the running product, reload and error recovery, hung or failed external calls, permissions, accessibility, and gates.

For a single-layer change (such as pure backend or pure styling), dispatch only the matching lens. Pass the agreement, stakes, diff range, and how to run the product. Finding zero blockers is a normal, expected outcome.

## 2. Fix and protect

Load `strategic-programming`, even when it is already in this conversation.

Triage the critics' reports yourself against the repository invariants, the agreement, the stakes, and the code:

- **Drop** any finding that lacks a reproduction under real product conditions or is directly refuted by code or a run.
- **Report line** for confirmed improbable UX, minor quality, or out-of-scope edge cases whose complexity outweighs their real risk at the project's stakes.
- **Fix** every confirmed live blocker directly in your own context. Apply `strategic-programming`'s harm-list rule: never dismiss any harm-list or repository-invariant blocker as a report line (close it in code, refute its reproduction with direct evidence, or stop for explicit human approval).
- Follow `strategic-programming`'s **No stacking state** rule: replace the flawed representation and delete the old one. If a fix needs a new timer, lock, queue, flag, or cross-operation coordinator, stop patching and move the invariant to a single authoritative owner (or stop and ask the human if security or data integrity is at stake).

Verify each fix on the running product and re-check affected examples.

Turn the critics' high-value reproductions into permanent regression tests that pass `strategic-programming`'s [test value](../strategic-programming/references/test-value.md) bar. Prove each new test goes red on the bug (using [mutations.md](references/mutations.md) when needed) and green on your final commit, then run the project's gates.

## 3. Bounded re-check

If both critics found zero blockers, you are done.

If Round 1 found any blocker, dispatch one bounded re-check critic on the same reviewer model using [reviewer.md](references/reviewer.md) in **Re-check** mode. Pass all Round-1 reports, the fix diff range, the final commit, and every decision, refutation, or report line you recorded.

The re-check does three things only: re-run the Round-1 blocker reproductions to confirm they pass, flag any regression or unnecessary new coordination state added by the fixes, and flag any Round-1 harm-list or repository-invariant blocker that was dismissed without refuting evidence or explicit human approval. It does not start a new open-ended hunt.

## Stop rule

Never run a third open review round and never ship a complex fix unreviewed. If the re-check finds that a fix broke the flow again, added tangled state, or left a harm-list blocker unresolved, **undo any bad fix** and either move the invariant to a simpler single owner or stop and escalate the tradeoff to the human.

## Done

Every confirmed live blocker from Round 1 is fixed and verified by the bounded re-check (or explicitly approved by the human), high-value regression tests went red on their bugs and green on the final commit, and the project's gates pass.

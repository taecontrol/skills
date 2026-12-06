---
name: garden
description: "Tend a codebase between features: prove drift in one area, group it by cause, and fix the live causes in draft pull requests. Use when asked to garden, clean up, improve architecture, find what slows the product, or stop a defect that keeps coming back."
---

# Garden

Agents copy whatever the codebase already does, good or bad, so drift compounds. Gardening runs alongside feature work to keep the codebase a place where the right change is the easy one.

Load `strategic-programming`. Scan first and fix later: a queue of proven findings shows the causes that fixing them one by one would hide. Run to the end on your own, and write the report in the user's active language with `writing-for-people`.

## Lenses

Pick the lens the user names, or the one with the strongest signal:

- **Architecture:** concepts owned in several places, shallow modules that only pass calls through, files that always change together, boundaries the code crosses against its design. Use the deletion test from `strategic-programming`.
- **Consistency:** deviations from the project's agent instructions, the same mechanism implemented several ways, the same defect fixed in more than one feature, dead code and leftovers.
- **Performance:** product budgets and the work behind them, such as round trips, queries, bundle size, and renders, measured before and after.
- **Tests:** run `prune`.

## Process

1. **Scope.** Take the area the user names, or the one with the strongest signal: churn hot spots in history, defects that came back, follow-ups listed in recent pull requests, slow paths. Prefer an area no recent gardening covered: every pull request gardening opens carries the `garden` label, created when the project lacks it. State the choice.
2. **Scan and prove.** Record each lead without editing yet. A static reading is a lead, not proof. Prove each lead before keeping it: cite live callers or a measurement for drift and performance; reproduce any suspected bug or contract gap **red** on the running product or its narrowest faithful boundary, check it against the ADRs and contract, and filter it through `strategic-programming`'s live-case bar. Drop every lead that stays green, matches the contract or an ADR, or is improbable, and note why in the report.
3. **Group by cause.** Many findings usually share one. For each cause choose the strongest structural fix in the order `strategic-programming` gives.
4. **Pick.** Rank the proven causes by impact and drop any not worth their cost. Split the rest into behavior-preserving causes and behavior changes, including contract or ADR changes.
5. **Fix behavior-preserving causes on one branch off the base, in one draft pull request,** each cause in its own commits. Behavior stays the same: when the affected code lacks tests that would catch a change, add characterization tests first. When the run also prunes, because the user asks or the tests lens leads, run `prune` in a fresh agent on its own worktree off the same base and bring its commits onto the branch. Then run `refine` and `ship-pr`. Any proven live pre-existing bug that `prune` or `refine` exposes goes to step 6.
6. **Fix proven behavior changes in a separate draft pull request.** Off the same base, fix every proven live behavior change, each in its own commits with a regression test proven red before the fix. Update any affected ADR or doc, and give the reproduction, live-case reasoning, and tradeoffs in the pull request description. Run `refine` and `ship-pr`, leaving the pull request as a draft for the human to merge or close. Open no issues.

## Report

End with the area and why, each draft pull request and its check state, each cause fixed with its proof, each dropped lead and why, and what was not run.

## Done

Every live behavior-preserving cause is fixed in a draft pull request with green checks and unchanged behavior. Every proven live behavior change is fixed in a separate draft pull request with green checks and red-then-green proof. Unproved or improbable leads are dropped in the report, no issues were opened, and the report is delivered.

# Find the causes behind a review

A reviewer reported findings on a working change. Before anyone fixes them, find what produces them. You are the second opinion: answer from your own reading of the code. You analyse only: change no code and commit nothing.

- **Worktree:** `<worktree>`. Read only there. The change is `<range>`.
- **Spec:** `<spec>`, or the request when there is none. Read it, including its scope and its state table, then the code the change adds, the code it calls, and the helpers it uses or could use.
- **Review:** `<review>`. Each finding has what breaks, probability and impact, its cause, and its class. When one lacks a part, such as a comment a person wrote, work that part out from the code first.
- **Earlier rounds' groupings:** `<earlier groupings>`.
- **Answer:** write it to `<answer>`, and end your turn with its path.
- Load `strategic-programming`, and use its live test and second-opinion reference for each option.

## Answer

1. **Check each finding** against the code and the configuration: **confirmed** when the scenario follows from them or from a run; **plausible** when the risk is real but the evidence cannot show it, naming the evidence that would; **refuted** when a guard elsewhere stops it or nothing reaches it, and you read or ran that guard or path. Drop the refuted.
2. **Group the findings by the earlier choice that produces them.** A choice can sit in the change's design, in how it reads or writes data, in the operations it calls, or in what the spec asked for. For each group, name the choice, its findings, and why it produces them. When a finding is in code an earlier fix added, the options include undoing that fix and removing the piece it guards.
3. **Sort each group by `strategic-programming`'s live test (probability, impact, and cost, weighting regression risk on later rounds):**
   - **Report line:** improbable by `strategic-programming`'s test, leaving it as-is wins, or out of scope (`Follow-up`). Give it one line with what happens and why it stays as-is.
   - **Fix (cause fix or local fix):** live, and closing it keeps agreed user-facing behavior without crossing a one-way door (includes internal refactors, test-harness fixes, and adjacent code edits). Describe the fix in a sentence or two; if a technical tradeoff is close, give the options with probability, impact, cost, and recommendation for the orchestrator to choose.
   - **Decision:** closing a live case requires changing agreed user-facing behavior or scope, reversing an explicit human decision, or crossing a one-way door (persisted schema, write contract, security boundary). Give the options, each one's impact on the product and cost, and your recommendation in plain words.
4. **Pieces from before the change that a fix can build on,** with `file:line` and why each exists.
5. **Blockers left:** keep only confirmed blockers whose case is live by the test in step 3; a confirmed but improbable one is a report line. A plausible finding is a fix that settles its evidence. List the blockers, with any earlier blocker still open.

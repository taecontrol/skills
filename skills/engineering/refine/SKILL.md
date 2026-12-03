---
name: refine
description: "Review a working change with fresh agents against its spec, group what they find by cause, fix at the causes without changing the behavior its examples define, in at most three rounds, then choose the few tests that protect it. Use after a change works and before it ships, or when asked to review or improve a branch."
---

# Refine

The change works; now **make it right, make it fast**. You **orchestrate** the rounds and make their decisions: fresh agents review the change, group findings by cause, and fix them, while you carry results between them and decide what the grouping leaves open. You fix nothing yourself. Each agent's brief is a template in `references/` with its `<placeholders>` filled in. That brief is all the agent knows, so pass it paths and the other agents' output as written, without your summary of it and without a remedy of your own.

Your inputs are the worktree, the spec or the request when there is none, the diff range, and the delivery's report with its evidence, when there is one. Each agent runs on the model and effort the human names in the conversation. When they have not named one, choose as `deliver`'s Start says, with the reviewers and the cause agent on a model other than the one that wrote the code.

## Round

1. **Review.** Start a fresh reviewer with [reviewer.md](references/reviewer.md). On a large change, start several, each with one or two of its lenses across the whole change. Done when every reviewer has written its findings.
2. **Causes.** Give all the round's findings, together, to one fresh agent with [causes.md](references/causes.md). It checks each finding against the code and groups what earns its cost into fixes, decisions, and report lines. Done when its grouping is written.
3. **Decide.** Make each decision and each close technical choice in the grouping as `deliver`'s Decisions section says, from the cause agent's options and recommendation, and record each for the report.
4. **Fix.** Start a fresh fixer with [fixer.md](references/fixer.md), the review, the grouping, and your decisions, without waiting on a stop; send the human's answer when it arrives. The grouping plus your decisions is the fixer's plan. When the fixer reports a finding back because its fix needs something the grouping did not name, give that report and the grouping to a fresh cause agent, and take its answer to step 3. Done when every finding is fixed, a report line, or a decision resolved or left open, and the gates pass.

## Next round

Only live blockers start another round, up to three in all. Its review covers the range of the previous round's fixes and the code they reach: a fix is new code no review has seen. Give its cause agent the earlier rounds' groupings too, so a blocker still waiting on a decision stays open until it is fixed or decided. When a review finds no blocker, have its fixes made, run the gates, and protect the change.

A sound spec and a sound delivery converge within three rounds. When the third review still finds a live blocker, decide each one as `deliver`'s Decisions section says: a stop when it meets that section's bar, otherwise a fix the fixer makes and proves on the running product without another review, or a report line. Then protect the change, and the skill that ran `refine` goes on. Report each of these blockers, as fixed after the last review or left as is, and what let it through, such as a guarantee never written, a link missing from its path, a missing example, a wrong decision, or a gap in the environment.

## Protect

Start a fresh agent with [protection.md](references/protection.md), on a model other than the one that wrote the code, with all the rounds' reviews, groupings, and fixer reports. Approve the tests that earn their cost yourself against `strategic-programming`'s test value bar, drop the rest, and give the approved list to a fresh fixer as its grouping. Done when every approved test went red on its regression and the gates pass on the final state.

## Report

Leave for the delivery's report, or for the human when nothing else will report: the rounds; each finding and how it ended, as a fix, a report line, or a decision with its reason or the human's answer; each protection test with what it protects and its red run, and each rejected candidate; and the follow-ups.

## Done

Every live blocker is fixed or decided and the last round's fixes are made, every approved protection test went red on its regression, the project's gates pass on the final state, and no stop is waiting on the human.

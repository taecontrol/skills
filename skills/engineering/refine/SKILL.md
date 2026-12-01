---
name: refine
description: "Review a working change with fresh agents against its spec, group what they find by cause, fix at the causes without changing the behavior its examples define, in at most three rounds, then choose the few tests that protect it. Use after a change works and before it ships, or when asked to review or improve a branch."
---

# Refine

The change works; now **make it right, make it fast**. You **orchestrate** the rounds and own technical decisions: fresh agents review the change, group findings by cause, and fix them, while you carry results between them, settle technical choices by `strategic-programming`'s live test, and put only human decisions to the human. You fix nothing yourself. Each agent's brief is a template in `references/` with its `<placeholders>` filled in. That brief is all the agent knows, so pass it paths and the other agents' output as written, without your summary of it and without a remedy of your own.

Your inputs are the worktree, the spec or the request when there is none, the diff range, and the delivery's report with its evidence, when there is one. Each agent runs on the model and effort the human names in the conversation. When they have not named one, ask at the start, once for all the agents, with a proposal in which the reviewers and the cause agent run on a model other than the one that wrote the code.

## Round

1. **Review.** Start a fresh reviewer with [reviewer.md](references/reviewer.md). On a large change, start several, each with one or two of its lenses across the whole change. Done when every reviewer has written its findings.
2. **Causes.** Give all the round's findings, together, to one fresh agent with [causes.md](references/causes.md). It checks each finding against the code and groups what earns its cost into fixes, human decisions, and report lines. Done when its grouping is written.
3. **Decide.** Settle borderline technical fixes yourself by `strategic-programming`'s live test, and record each choice for the report. Put only **human decisions** to the human as `deliver`'s Questions section says, with the cause agent's options and recommendation.
4. **Fix.** Start a fresh fixer with [fixer.md](references/fixer.md), the review, the grouping, and your decisions, without waiting for the human's answers; send each human answer as it arrives. The grouping plus your decisions is the fixer's plan. When the fixer reports a finding back because its fix needs something the grouping did not name, give that report and the grouping to a fresh cause agent, and take its answer to step 3. Done when every finding is fixed, a report line, or a decision resolved or left open, and the gates pass.

## Next round

Only live blockers start another round, up to three in all. Its review covers the range of the previous round's fixes and the code they reach: a fix is new code no review has seen. Give its cause agent the earlier rounds' groupings too, so a blocker still waiting on a decision stays open until it is fixed or decided. When a review finds no blocker, have its fixes made, run the gates, and protect the change.

A sound spec and a sound delivery converge within three rounds. If the third review still finds a live blocker, stop, even when the human said to go on without stopping: the flow failed, not just the code. The skill that ran `refine` stops with it and does not `ship`. Report the blockers and what let them through, such as a guarantee never written, a link missing from its path, a missing example, a wrong decision, or a gap in the environment.

## Protect

Start a fresh agent with [protection.md](references/protection.md), on a model other than the one that wrote the code, with all the rounds' reviews, groupings, and fixer reports. Approve the tests that earn their cost yourself against `strategic-programming`'s test value bar, drop the rest, and give the approved list to a fresh fixer as its grouping. Done when every approved test went red on its regression and the gates pass on the final state.

## Report

Leave for the delivery's report, or for the human when nothing else will report: the rounds; each finding and how it ended, as a fix, a report line, an orchestrator decision, or a human decision with its answer; each protection test with what it protects and its red run, and each rejected candidate; and the follow-ups.

## Done

The last review found no live blocker and its fixes are made, every approved protection test went red on its regression, the project's gates pass on the final state, no blocker is waiting on a decision, and every other human decision has an answer or is in the report as open.

---
name: deliver
description: "Deliver an accepted spec to a pull request with green checks by orchestrating fresh agents: a builder that proves each example on the running product, then `refine`'s reviews and protection tests, and `ship-pr`. Use when a spec from `shape` is accepted, or for a bug fix whose reproduction and expected behavior are agreed."
---

# Deliver

You **orchestrate**: take one accepted spec, on your own, to a pull request the human only has to merge, by giving each part of the work to a fresh agent and carrying results between them. You write no production code yourself. Each agent's brief is a template in `references/` with its `<placeholders>` filled in. That brief is all the agent knows, so pass it paths and the other agents' output as written, without your summary of it.

## Start

Read the spec and require `Status: Accepted`. For a bug fix, the agreed reproduction and expected behavior are the spec. Work in the current worktree and branch, and note the commit you start from, where the change's range begins. Each agent runs on the model and effort the human names in the conversation or in their instructions, such as "opus high" for the builder and fixer and "astra xhigh" for the reviewer and cause agent. When neither names one, choose them, with the reviewer and the cause agent on a model other than the builder's, say which in your first message, and start.

## 1. Build

Start the builder with [builder.md](references/builder.md). It builds the change, proves each example on the running product, and reports. Done when it reports evidence for every example and the gates passing.

When it reports a stop instead, settle its question as [Decisions](#decisions) says, and send the answer to the same builder. Settle the decisions it left the same way, while `refine` runs, and add what it reports for a later issue to that issue.

## 2. Refine

Run `refine` yourself on the range, with the spec and the builder's report. Its rounds start their own agents.

## 3. Ship

Run `ship-pr` once `refine` finishes. When a production behavior change is needed after `refine` finishes, such as a fix for a CI check or one the human asks for, treat it as a finding through `refine`'s Causes, Decide, Fix, and Protect steps, and review the fix before the pull request is ready.

## Decisions

Decisions reach you from the builder and from `refine`'s grouping, and you make them: weigh each option's probability, impact on the product, and cost by `strategic-programming`'s live test, take the one that wins, and record it with its reason for the report. The human reads them in the report and can reverse any of them before merging.

**Stop** for the human only on a decision with high impact on the product that is also costly to resolve after merging, such as an outcome the spec promises that cannot be delivered, or a one-way door the spec did not settle. Put it so they can answer without opening the spec: the behavior at stake in plain words, the options, and your recommendation. Keep independent work going meanwhile. Write every text a person reads with `writing-for-people`.

## Report

End with a report to the human, in their language, in your final message rather than the pull request: the pull request and its check state, how each example is proven, with its evidence shown directly, every deviation from the spec with its reason, each decision you and the agents made with its reason, each stop with the human's answer, and `refine`'s report.

## Done

The draft pull request is open, its checks are green, every example has its evidence, every protection test went red on its regression, and the report names every deviation and every decision made. The human marks it ready for review and merges.

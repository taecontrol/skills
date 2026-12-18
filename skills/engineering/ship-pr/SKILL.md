---
name: ship-pr
description: "Publish finished work as a draft pull request, drive its CI checks to green, answer review comments cleanly, and merge it when the project lets the agent. Use when work is ready for review, or when asked to open a PR, make its checks pass, or answer its review."
---

# Ship PR

A pull request is ready when whoever merges it can do so without asking anything. Green checks in CI, not only on this machine, are the bar.

## Prepare

Keep only durable work on the branch: specs, prototypes, throwaway scripts, and reports stay out of version control. Bring the branch up to date with its base, and rerun local gates if that changed anything.

## Open

Push the branch and open a draft pull request against its base with `pr-description`. It stays a draft until whoever [Merge](#merge) names marks it ready.

## Drive checks to green

Watch every CI check until it finishes. For each failure, find why it fails in CI when it passed locally, fix the cause, and push again. A check that passes only on retry is flaky, not green: diagnose it with `diagnosing-bugs`. Never weaken a test or disable a check to pass. If a failure exists on base too, prove it, note it in the pull request and your report, and link any existing issue. Update the description with `pr-description` when a fix changes behavior.

A review bot on the pull request counts as a check. Fix each blocking finding on the head, or answer it on the pull request with refuting evidence or its one-line improbable note. If the bot runs only once the pull request is marked ready, say so in your report.

Stop and ask the human when a failure needs something you cannot obtain, such as a secret, infrastructure access, or a product decision.

## Answer a review

Load `strategic-programming`. Change only what closes blocking items raised by a person or review bot. Fix each live blocker directly at its cause in your own context without stacking state, and answer improbable items with a one-line note. Leave non-blocking notes out unless the human asks for them, and list what you left out. Verify your fixes on the running product, drive CI checks back to green, and update the description if behavior changed.

## Merge

Find who merges this pull request, and so who marks it ready:

1. When the repository has a `RISK.md`, it decides.
2. Otherwise, the project's other rules decide, such as its `AGENTS.md`.
3. When the rule that decides does not let you merge this change, or no rule covers merging, the human merges.

When the rule lets you merge this change, first meet what it requires, such as an independent review or the owner's approval. While anything is missing, the pull request stays a draft and your report names what the merge waits on. Once all of it is met, mark the pull request ready, drive the checks and bots that start on ready to green, and merge it. When the human merges, leave it a draft for them.

## Done

Every CI check is green, blocking bot findings on the head are fixed or answered (or noted as pending ready-for-review on a draft), the description matches the final commit, and the pull request is merged, or waits only on what [Merge](#merge) names.

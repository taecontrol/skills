---
name: ship-pr
description: "Publish finished work as a draft pull request, drive its CI checks to green, and answer review comments cleanly. Use when work is ready for review, or when asked to open a PR, make its checks pass, or answer its review."
---

# Ship PR

A pull request is ready when the human can merge it without asking anything. Green checks in CI, not only on this machine, are the bar.

## Prepare

Keep only durable work on the branch: specs, prototypes, throwaway scripts, and reports stay out of version control. Bring the branch up to date with its base, and rerun local gates if that changed anything.

## Open

Push the branch and open a draft pull request against its base with `pr-description`. Leave it as a draft so the human marks it ready once they look at it.

## Drive checks to green

Watch every CI check until it finishes. For each failure, find why it fails in CI when it passed locally, fix the cause, and push again. A check that passes only on retry is flaky, not green: diagnose it with `diagnosing-bugs`. Never weaken a test or disable a check to pass. If a failure exists on base too, prove it, note it in the pull request and your report, and link any existing issue. Update the description with `pr-description` when a fix changes behavior.

A review bot on the pull request counts as a check. Fix each blocking finding on the head, or answer it on the pull request with refuting evidence or its one-line improbable note. If the bot runs only once the pull request is marked ready, say so in your report.

Stop and ask the human when a failure needs something you cannot obtain, such as a secret, infrastructure access, or a product decision.

## Answer a review

Load `strategic-programming`. Change only what closes blocking items raised by a person or review bot. Fix each live blocker directly at its cause in your own context without stacking state, and answer improbable items with a one-line note. Leave non-blocking notes out unless the human asks for them, and list what you left out. Verify your fixes on the running product, drive CI checks back to green, and update the description if behavior changed.

## Done

Every CI check is green, blocking bot findings on the head are fixed or answered (or noted as pending ready-for-review), the description matches the final commit, and the draft pull request is ready for the human to review and merge.

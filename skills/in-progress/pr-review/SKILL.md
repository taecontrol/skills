---
name: pr-review
description: "Review a pull request before its human reviewer does, with fresh agents that use the product and read the whole flow it touches, and give the human a short report of the real problems only, each in plain words with proof they can see. Use when asked to review a PR, yours or someone else's, or to check one again after fixes."
---

# PR review

Find the real problems a pull request brings before its human reviewer does, and give the human who asked a report they can decide from on the first read. For each problem it says what is wrong in plain words and how bad it is, and shows **proof** they can see without running anything, such as a video, a screenshot, or a before and after. The report holds only problems with that proof. You **orchestrate**: fresh agents review and confirm, and you carry their output between them as written, without your summary and without a remedy of your own. Each agent's brief is a template in `references/` with its `<placeholders>` filled in. That brief is all the agent knows.

**Trust the author's decisions, and verify the behavior.** The author knows why a choice was made and what the owner decided, so every agent reads the record of those decisions before it judges a choice. What to change is for the author.

Each agent runs on the model and effort the human names in the conversation. When they have not named one, choose a model other than the one that wrote the change, say which in your first message, and start.

## Inputs

- **The pull request:** a URL, number, or branch; otherwise the open pull request for the current branch.
- **Focus notes**, optional: what the user knows about the change or wants looked at. They add to the scope.

## 1. Pin the target

Resolve the pull request and its base, and pin the head SHA. Review in the current worktree when it is at the head with no uncommitted changes; otherwise in a disposable detached checkout of the head under the system temporary directory. Note the pull requests this one is stacked on or under, and whether merge order matters.

Done when the head SHA, the base, the checkout, and the stack are recorded.

## 2. Context

Write the context every agent starts from to one file in a scratch directory:

- **Decisions:** each choice the change records, and where: the pull request description, the linked issues with their comments, the spec, the ADRs it touches, commit messages, and review threads with the author's replies.
- **Stage:** whether the product is in production, and the platforms, versions, and clients it supports, from its documentation, agent instructions, or the human. A case only a production rollout or an unsupported platform produces is out of the review.
- **Guarantees:** what a person or system that depends on the change can rely on, each with its path from where its data is produced to where someone acts on it. Take them from the spec and the description, or write them from the change's outcome.
- **Map:** what the change does, its entry points, the state it owns, who controls each input, how to run the product, and the project's gates with their result on the head. Fold in the focus notes.

Done when the file holds every decision with its source, the stage, every guarantee with its path, and the map.

## 3. Review

Start two fresh reviewers in parallel with [reviewer.md](references/reviewer.md), one per area of the [lenses](references/lenses.md): **use**, which drives the running product, and **behind the screen**, which attacks failures, concurrency, trust, and consumers. Skip an area only when nothing in the change reaches it, such as use for a change with no screen and no client.

Done when every reviewer has written its report.

## 4. Confirm

Give all the reviewers' reports together to one fresh agent with [confirm.md](references/confirm.md). It reproduces each suspect on the head, keeps only the problems it proves, and writes the summary for the human and the notes for whoever fixes them.

Done when the summary and the notes are written.

## 5. Deliver

Show the human the summary as the confirming agent wrote it, with its images and videos shown directly, and give the path of the notes. Remove the disposable checkout.

## Re-review

When this skill reviewed the pull request before, pin the new head, update the context, and review what changed since: the fix commits and the code they reach, with a fresh reviewer for each area the fixes touch. Give the confirming agent the earlier summary and notes too.

When a human review arrives after this one and raises a real problem this one missed, name the step that let it through, such as a decision missing from the context, a flow nobody used, or a suspect dropped on a reason nobody checked, and take it to `retro`.

## Boundaries

- The review is read-only: the reviewed branch and its pull request stay as they are.
- Post comments only when the user asks, in the project's language, with the problems the user picks. Write them for a teammate who will investigate with their own agent: the observable problem and its proof, with its media uploaded as `pr-description` describes, and with no code details, opinions, or fixes. Approval and change requests belong to a person.

## Done

The context holds the decisions, stage, guarantees, and map; every area the change reaches was reviewed, or on a re-review what changed since; the human has the summary with its proof shown and the path of the notes; and the checkout is removed.

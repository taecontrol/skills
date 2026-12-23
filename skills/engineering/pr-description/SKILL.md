---
name: pr-description
description: "Write or rewrite a pull request's title and description, then have a fresh agent verify every claim and what it reveals before publishing. Use when opening a pull request, or when asked to write, review, or improve a PR description."
---

# PR description

The reader is the **decider**, the teammate who decides whether the change merges. They know the product and the architecture, not the code, and took no part in the work. They read the description to check that the change solves the right problem and that it works; the diff carries the code. They skim, so the description is short: about 200 words outside its screenshots and collapsed blocks, and every sentence is one they would miss without it. Every claim in it is one they could check. Before you publish it, a fresh agent that saw none of the work verifies it.

## 1. Gather

Work from the final diff against the base, the issue it closes, the spec or design it follows, and evidence from the final state. Read the whole diff. Note each claim's source: a diff line, a run on the final state with its output, a person's words (attributed by role, such as "the maintainer"), or a document. A claim from an earlier run, an agent's report, or an earlier description is a **lead** until the diff or a new run backs it: when the change moved after a description was written, gather again and rewrite it whole.

Keep PR screenshots and videos out of Git on every branch, including the working branch. Use only [GitHub attachments on the PR page in the browser](references/upload-media.md). If blocked, stop and notify the user in chat.

## 2. Write

Title: imperative, specific, and readable on its own, in the project's convention.

The body has four short parts, under these headings or inside the project's template:

1. **Problem.** One or two sentences: what was wrong or missing, for whom, and the issue it closes.
2. **What we did.** Three to five bullets on what changes for users, operators, or the rest of the system, in the product's terms. Add what someone must do before or on merge, such as a setting or a migration. Link the spec or ADR that holds the reasoning; when the decider would expect another approach, one sentence on why not.
3. **Evidence.** For each outcome, the one **distinguishing** observation from the final state, one that would look different had it not happened: a screenshot for a screen, the decisive lines of a run for behavior behind it, before and after for a fix, one video with the time each example appears for motion or a sequence of screens. Then one line for the passing checks, and one line for each material gap in the evidence. Logs and further media go in one collapsed `<details>` block.
4. **Left out.** Only what the decider would expect this change to cover, and any known risk merging carries, each with its reason and follow-up issue.

Name things the way the product names them. A function, file, or type name enters only when the decider needs it to decide. A detail the diff shows stays in the diff, and how the change came to be, such as review rounds and the fixes they produced, goes in your report to whoever asked for the work.

Write with `writing-for-people`, in the language the project's team reads, and within the repository's [Visibility](#visibility).

Done when every part fits its size and every claim has its source.

## 3. Verify

Give a fresh agent only the title, the description, the diff, each claim's source, the visibility of the repository and of each source, and this skill's first paragraph. It returns:

1. **Each claim, traced** by opening its source, or rerunning the check when that is cheap: **supported**, **attributed** to the person who said it, **inference** stated as one, or **unsupported** (its source does not show it, the diff contradicts it, or it rests on a lead).
2. **Exposure.** Every name, link, path, or detail that reveals more than the repository's visibility allows.
3. **Cold read.** In one sentence each, the problem and what the change does, then each term the decider could not resolve from the pull request alone.
4. **Cut.** Every sentence the decider could lose without deciding or trusting differently, and the word count outside screenshots and collapsed blocks.

Remove, attribute, or back with a new run each unsupported claim, remove each exposure, and judge the cold read and the cut as `writing-for-people` says. When the harness offers no fresh context, verify it yourself and say so in your report, not in the pull request.

## 4. Publish

Create the pull request with the verified description, or replace the description of an existing one, from a file, such as `gh pr create --body-file`, so the formatting survives. Add an AI attribution line only when the project or the harness asks for one. A published description keeps its earlier versions in the platform's edit history, so an exposure caught after publishing needs that revision deleted, not only the text edited.

Done when the pull request shows the verified description.

## Visibility

The description is exactly as visible as its repository. Check the visibility of the repository and of each source, such as with `gh repo view --json visibility`. When the repository reaches more people than a source does, as a public repository citing a private one, describe what came from that source in general terms: a private project, an internal system, a customer, a colleague, a host, an address, or data, with no names, links, or details that identify it.

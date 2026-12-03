---
name: issue
description: "Write an issue or ticket that leaves the solution to whoever picks it up, then have a fresh agent check that it decides nothing nobody decided before publishing. Use when filing, writing, or rewriting an issue or ticket, including a plan's slices and work found and left for later."
---

# Issue

The reader is the **implementer**, the person or agent who picks the issue up later, and the teammates who follow the work. They know the product, not the conversation that produced the issue, and they investigate and choose the solution themselves. They skim, so the issue gives them the problem and the outcome in as few words as it takes, and links everything else. Whatever it states, they take as settled, so beyond the problem and the outcome it states only what a person decided.

## 1. Write

Title: the outcome or the symptom, readable on its own.

The body answers three questions and reads in about thirty seconds, in about 150 words:

1. **What we want and why.** The problem, who has it, and what it costs them, in two or three sentences.
2. **What we expect once it is done.** A short list of what the person with the problem can do, or no longer suffers, in their terms. The behavior that produces it is the implementer's to design.
3. **Out of scope.** Only what the implementer would otherwise build, each with its issue when one exists.

A decision a person made that limits the outcome enters as a clause of the outcome, with a link to where it was made, such as "from the app installed on the iPhone Home Screen (#6)". The rest of what you know, such as the fix you would try, the cause you suspect, research, history, and code locations, the implementer finds in the live code and the linked sources. When the issue comes from a spec or a plan, take from it only the problem, the outcome, and the human's decisions, and link it.

Name things the way the product names them: screens, actions, commands, tools, and visible messages. Work still in flight, such as a pull request, appears by its link, without its current state.

When the project has an issue template or written conventions, answer these questions inside them. Write in the language the team reads, with `writing-for-people`, and within the repository's visibility, as `pr-description` describes it.

Done when the issue answers each question within its length, and every statement beyond the problem and the outcome is a person's decision with its link.

## 2. Verify

Give a fresh agent only the title, the issue, the source of each decision, and this skill's first paragraph. It returns:

1. **What it understood.** In one sentence each, what we want and what we expect once it is done.
2. **Decisions nobody made.** Every sentence that settles something no person decided: a solution, a rule, a limit, a number, a behavior, a design.
3. **Cut.** Every sentence the implementer could lose without building something else, and the word count.

Cut what it lists under 2 and 3, and fix the issue where its understanding differs from yours. When the harness offers no fresh context, do the review yourself and say so in your report.

## 3. Publish

Show the human the draft, then create the issue from a file, such as `gh issue create --body-file`, with the project's labels. Upload any image or video in it as `pr-description` describes.

Done when the issue shows the verified text.

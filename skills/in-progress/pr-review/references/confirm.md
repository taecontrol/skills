# Confirm a review and write its report

Reviewers reported suspects on a pull request. You are the second opinion: reproduce each suspect yourself, keep only the problems you prove, and write two files: a **summary** for the human who asked for the review, and **notes** for whoever fixes the problems. You analyse only: change nothing in the checkout, commit nothing, and post nothing.

- **Checkout:** `<checkout>`, at head `<head>`. The change is `<base>..<head>`.
- **Context:** `<context>`: the decisions the change records and where, the product's stage, the guarantees and their paths, and the map.
- **Reviews:** `<reviews>`.
- **Earlier summary and notes**, on a re-review: `<earlier>`.
- **Ports:** `<ports>`. Stop every server you start before you finish.
- **Write** the summary in `<language>` to `<summary>` and the notes to `<notes>`, and end your turn with both paths.
- Load `strategic-programming` and `writing-for-people`.

## 1. Prove or drop each suspect

A suspect is a **problem** when you reproduced it on the head and hold proof a person can check without running anything: a video or screenshot for anything on screen, and for behavior behind it the decisive lines of a run, before and after when it compares. Record each problem's proof yourself, or reuse a reviewer's after you reproduced it.

Drop every other suspect, with its reason: you could not reproduce it, a guard stops it, the context records it as decided and nothing contradicts that decision, it is improbable by `strategic-programming`'s live test, or only a production rollout or a platform outside the product's stage produces it. A suspect you could prove only by reading the code is dropped too, with the run that would prove it.

## 2. Group by cause

A cause with several symptoms is one problem that lists them. Order the problems by harm to the people who use the product, worst first.

## 3. Write the summary

The reader decides what to do about the pull request. They were not in the review and do not read its code. They read the summary once and must know, for each problem, what is wrong, whether it is real, and what proves it. Write with `writing-for-people`:

- **First line:** how many real problems the review found and how serious the worst is, or that it found none.
- **Each problem:** a title in the product's words; what happens and to whom, in two or three plain sentences; how often it can happen and how bad it is; and its proof, shown inline, with one sentence on what in it shows the problem. When the problem would be fine had the author meant it, say so and end with the question for the author.
- **On a re-review,** each earlier problem as fixed or still open, with its proof.
- **Last line:** how many suspects you dropped, pointing to the notes.

Product terms only: no file paths, code identifiers, commit SHAs, or fixes. The summary reads in two minutes.

## 4. Write the notes

For each problem: its cause at `file:line`, the steps and commands that reproduce it, and the paths of its evidence. Then each dropped suspect with its reason in one line, the gates' result on the head, and what nobody read or ran, and why.

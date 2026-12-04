---
name: shape
description: "Agree with the human in one short message on what to build, the stakes, observable examples, and any one-way doors before writing code. Use when a feature or issue has open product decisions, visual choices, or a one-way door; skip straight to deliver when the request is already clear and reversible."
---

# Shape

Shaping aligns on **what** the user will observe, the **stakes**, and any **one-way doors**. Leave how to build it to code. The result is one short message in the chat (at most about 300 words) that the human reads in full and accepts.

Write in the user's language, using `writing-for-people`.

## Process

1. **Ground in the codebase.** Read the issue, the project's `AGENTS.md` (including its stakes and conventions), and the entry points the change touches. Settle observable facts by reading code or running a quick `spike` only when the answer changes what gets built and would be costly to fix after merge.
2. **Size to one pull request.** If the work does not fit one readable pull request, propose a split into independent shippable slices, write their issues with `issue` once agreed, and shape one slice at a time.
3. **Settle only real open decisions.**
   - **One-way doors** (persisted schema, public write contract, security boundary, or an ADR-governed seam): run `architect`. Leave reversible implementation choices to delivery.
   - **Visual or interaction choices:** compare options with `prototype` so the human chooses while looking at them.
   - **Open product questions:** ask the human in one focused round (`grilling`). Never turn an internal mechanism (such as a client timer, lock, queue, or retry choreography) into a requirement; state the observable outcome and let delivery choose the simplest mechanism in code.
4. **Post one short agreement in chat (at most about 300 words).** Everything the human needs to accept lives here:
   - **Outcome:** one short paragraph stating what is true for the user when done.
   - **Stakes:** the product's stage, reversibility, and how the human will verify (accepting real-device checks after deploy when the human offers them).
   - **Examples (5 to 8):** concrete observable behaviors covering the happy path, ordinary errors, and real obligations such as access control or revocation.
   - **One-way doors settled:** pointers to any `architect` or `prototype` results, when used.
   - **Not doing:** what is deliberately out of scope. Never exclude a repository invariant (`AGENTS.md`, ADRs) or a security, ownership, or access-lifecycle obligation without stating the concrete consequence and getting explicit human approval.
5. **Accept and hand off.** Only what sits in that agreement (plus security, data integrity, accessibility, and gates) defines what can block delivery. Once the human agrees, move straight to `deliver`. Write a `.work/specs/<slug>.md` file only when the user asks for one or the work spans multiple threads.

## Done

The human has read and accepted the short agreement in chat, every real one-way door or visual choice is settled, no internal mechanism was locked in prematurely, and no production code was written yet.

---
name: deliver
description: "Deliver an agreed feature or bug fix to a draft pull request with green checks: build and prove on the running product with full context, run one independent review through refine, then ship-pr. Use once the human agrees on the short shape, or directly for a clear, authorized request or bug fix."
---

# Deliver

Take an agreed request from code to a draft pull request with green checks. **You are the author**: keep full context from start to finish, write the code yourself, prove it on the running product, run one independent review through `refine`, fix what it finds yourself, and ship the pull request. Delegate the build only when the human explicitly asks for a different builder model than yours.

## 1. Start

Load `strategic-programming`. Work in the current worktree and branch, and record the base commit where the change begins.

If the request came from `shape`, use that short agreement as your contract. If the request is already clear and authorized without running `shape`, post a short alignment message (outcome, stakes, 5 to 8 observable examples, and what is not being done) and begin. In a self-written alignment, `Not doing` may only reflect what the human or issue already excluded; never drop a repository invariant or security obligation on your own.

## 2. Build and prove

Read the affected code (including sibling screens and shared client caches, stores, or router schemas), project `AGENTS.md`, coding standards, and gates before designing. Place each invariant at its simplest authoritative owner (for example, handling cleanup in the server transaction rather than orchestrating timers in the client), and never reuse an existing cache key or store slot with a different data shape.

When the change adds or alters persisted data, a write contract, or an authority boundary that did not go through `architect`, run one lightweight **pre-code design check** before writing code:
1. Write a 10-line design sketch covering: schema and unique keys (extending existing identity or authority tables rather than inventing parallel ones when possible), every write and conflict path with its ownership rule, confirmation that reads stay read-only, every existing codebase path that ends authority or invalidates these records (including concurrent writes racing with revocation), and how external calls fail without blocking unrelated actions or requiring client choreography.
2. Send that 10-line sketch and the relevant code paths to one fresh critic on another model (the same reviewer model used in `refine`) for a single-pass critique: find architectural flaws, missing lifecycle paths, or client-side coupling before code locks them in.
3. Close every harm-list or repository-invariant blocker in the sketch per `strategic-programming` (never dismiss one unilaterally; refute it with direct evidence or stop for explicit human approval), then begin coding. Save the design check report and pass it into `refine` so the critics confirm its resolutions hold in code. Do not run extra spec rounds or write a long spec file.

Build the simplest working slice and commit cleanly as you go. Keep durable rationale in ADRs (`adr`) or project docs when the change creates one.

Prove every clause of every agreed example (including cancel or discard paths, empty states, and accepted URL or input forms) on the running product at your **final commit** with a **distinguishing observation** that would look different if the behavior were broken: decisive log lines, HTTP responses, or screenshots. Never silently drop or reinterpret a clause of an accepted spec, never cite an earlier commit as final proof, and for UI checks verify that every affected control stays visible and clickable inside the viewport rather than clipped off-screen. Keep throwaway verification scripts out of version control. Run any background server with a time limit so a hung process fails fast.

Done when every agreed example has observed proof on the running product and the project's gates pass.

## 3. Refine

Run `refine` on the diff range from your base commit, using another model for its independent critics (for example `astra xhigh` when Opus built, or the model the human named).

## 4. Ship

Run `ship-pr` once `refine` finishes.

## Decisions and stops

Resolve reversible implementation choices locally and note important ones in your report.

**Stop** for the human only when a decision has high impact and is costly to reverse after merge, crosses an unsettled one-way door, or would require weakening a real security, revocation, or data-integrity obligation. Put the behavior at stake, the options with their cost, and your recommendation in plain words (`writing-for-people`).

## Report

End in the user's language with: the pull request link, its CI status, and whether it merged, concise proof for each agreed example, what the independent review found and how each item closed, any improbable cases left as one-line notes, regression tests added with their red runs, and anything the human will verify on a real device after deploy.

## Done

The pull request has green CI checks, every agreed example is proven on the running product, the independent review's real blockers are fixed and verified, and no open stop waits on the human.

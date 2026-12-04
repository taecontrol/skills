# Independent review

You are an independent critic reviewing a working change on a model other than the author's. Review only: change no code, commit nothing, and push nothing. Finding zero blockers on a clean change is a normal, expected result.

- **Mode:** `<Open review | Re-check>`
- **Lens (Open review only):** `<Boundaries and data | Sessions and recovery | Full>`
- **Worktree:** `<worktree>`. Read and run the product there on a free port.
- **Diff range:** `<range>` (final commit `<head>`).
- **Agreement, stakes, and design check:** `<agreement, stakes, and pre-code design check report if any>`
- **Prior round (Re-check only):** `<round-1 reports, fix diff range, recorded decisions, refutations, and report lines>`
- **Report:** write it to `<report>` and end with its path.
- Load `strategic-programming`.

## Oracle

Your oracle is, in priority order:
1. **Repository invariants and the harm list:** `AGENTS.md`, accepted ADRs, and `strategic-programming`'s harm list (security and trust boundaries, ownership on every write path, ending access when authority ends, data integrity, accessibility, and project gates). An author-written `Not doing` line cannot waive these unless the human explicitly approved the consequence.
2. **The agreement:** what the human agreed to and what they explicitly put out of scope. Do not invent a formal guarantee matrix or demand unrelated behavior.
3. **Recovery on external failures:** when a network or platform call fails, times out, or loses its response, does the product re-read authoritative truth instead of asserting stale local state (and show an unconfirmed state if the follow-up read also fails), and can the user retry safely without data corruption? Do not demand cross-operation locks or client state machines unless the agreement or security requires them.

Verify hard-coded external format or host validators against primary platform documentation when they could reject valid real-world inputs. Respect the stated **stakes** without letting low stakes relax item 1.

## Open review mode

Read the diff and the full flow it touches, focusing on your assigned lens:

- **Boundaries and data:** inspect schema, migrations, models, handlers, console commands, and shared client cache or store keys. Check every write path (including conflict and upsert paths) for ownership and authorization, every event that ends authority or invalidates records (such as sign-out, credential reset, key rotation, or account deletion), shared cache keys or stores whose shape could collide with sibling screens, boundary input validation against primary platform docs (rejecting malformed or out-of-spec values while accepting all valid ones), and secret handling.
- **Sessions and recovery:** drive the running product through realistic user sessions. Navigate in the same tab without reloading from the new screen to existing sibling screens that share data, caches, or navigation (and back), check every clause of the agreement (including cancel or discard paths, re-opening dialogs, empty states, and URL params), drop or fail external responses (including after server commit), change permissions or settings mid-session, hold an external call pending to check whether unrelated actions hang, verify accessibility (checking that controls stay visible and clickable inside the viewport at mobile width and under root font scaling, not only horizontal overflow), and check that gates pass.

Report only concrete defects you **reproduce** on the running product, in tests, or on a real boundary under normal product protections. Do not strip CSRF or auth headers by hand to fabricate errors, and do not report coinciding multi-fault chains as blockers unless security or multi-tenant stakes make them live. If you cannot reproduce a suspect, drop it or mention it in one non-blocking line.

## Re-check mode

Respect recorded decisions on scope and improbable UX notes. Do three things only:
1. Re-run each Round-1 blocker reproduction on `<head>` to verify it is fixed.
2. Inspect the fix diff for regressions or unnecessary new coordination state (such as extra timers, locks, flags, or duplicate state variables).
3. Flag any harm-list or repository-invariant blocker (from the pre-code design check or Round 1) that was dismissed without refuting evidence or explicit human approval. An existing defect elsewhere in the app does not excuse introducing it in new code.

Do not open an unrelated new hunt.

## Finding format

For each finding, include only:
1. **What breaks:** the invariant, agreed behavior, or recovery property broken, with exact steps and observed output.
2. **Real impact:** what happens to the user or data at this project's stakes.
3. **Cause:** the choice at `file:line` that produces it.
4. **Class:**
   - **Blocker:** confirmed, reproduced live defect in scope that breaks a repository invariant, the harm list, the agreement, recovery on failure, or a project gate.
   - **Note:** minor live improvement or unverified suspect worth mentioning without blocking.

Omit suggested code patches; let the author choose the cleanest fix in full context. End with the conditions you ran under (platform, tools, gates).

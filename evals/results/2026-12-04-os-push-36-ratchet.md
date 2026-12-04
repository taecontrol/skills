# os#36 push notifications: workflow simplification, 2026-12-04

- **Why:** a real `shape` -> `deliver` -> `refine` run on `taecontrol/os#36` ("Users turn push notifications on or off for each phone") ran over 5 hours across 14 delegated agents and 6 review rounds without converging. `shape` took 2.5 hours and produced a 4,293-word spec with 32 examples and a client-side 10-second sign-out protocol (`E13`). In `refine`, round 1's fix left two representations of in-flight work alive, and rounds 2 and 3 kept uncovering nested sign-out and network races in the code earlier fixes added. The same non-convergence pattern appeared earlier in [the browser game run](2026-11-22-browser-game-build-first.md).
- **Case:** `taecontrol/os#36` replayed from base commit `26f269b` in an isolated worktree per run, with the verbatim issue and the same three owner decisions (Home card placement, single `VAPID_PRIVATE_KEY` with `push:key`, and owner real-device testing after deploy). No case folder added; `os` is a public repository.
- **Models:** same as the real run. Lead and author `claude-opus-5-5 high`; independent critics `gpt-6.2-astra xhigh`.
- **Evaluation:** 12 locked hidden checks written before run 1 (7 historical real defects `H1` to `H7` plus 5 core and security obligations `C1` to `C5`), scored by `claude-sonnet-5-5 high`, plus an independent correctness and design review by `gpt-6.2-astra high`.

## Results across iterations

| Run | Workflow under test | Time | Delegated calls | Agreement | Diff | Hidden checks (`H1-H7`) | Core (`C1-C5`) | Fix spirals | Astra design |
|---|---|---:|---:|---|---:|---|---|---:|---:|
| Real `#36` | 8.0.0 (`shape` + `deliver` + 3-round `refine`) | > 5 h | 14+ | 4,293 words, 32 examples | +928 (446 client) | 0/6 after build | All in spec | 5 regressions in R2-R3 | baseline |
| Run 1 | 1-page agreement, 1 author, 1 critic + re-check, No stacking state | 23 min | 2 | 267 words, 8 examples | +718 (210 client) | 5/7 PASS (`H5`, `H6` fail) | 4/5 PASS (`C3` fail) | 0 | 6/10 |
| Run 2 | Run 1 + repo invariants above `Not doing` + authoritative re-read + boundary ownership | 24.5 min | 2 | 299 words, 8 examples | +674 | 4/7 PASS (`H3`, `H4`, `H5` fail) | 4/5 (`C3` partial) | 0 | 5/10 |
| Run 3 | Run 2 + 2 parallel focused critics in R1 + no silent dismissal of harm-list blockers | 33 min | 3 | 317 words, 9 examples | +647 | 4/7 PASS, 1 partial (`H2`, `H3` fail) | 4/5 PASS (`C3` fail) | 0 | 6/10 |
| Run 4 | Run 3 + lightweight 10-line pre-code design check on persisted/authority seams + read-only reads | 37 min | 4 | 319 words, 8 examples | +896 (233 client) | 5/7 PASS (`H5`, `H7` fail) | 5/5 PASS | 0 | 6/10 |
| **Run 5** | **Run 4 + unified harm-list non-dismissal across pre-code check and `refine` + unconfirmed state if follow-up read fails** | **33.8 min** | **4** | **318 words, 7 examples** | **+1,122 (254 client)** | **6/7 PASS, 1 partial (`H7`), 0 FAIL** | **5/5 PASS** | **0** | **6/10** |

## What each run revealed

1. **Run 1 cut wall-clock time from >5 hours to 23 minutes with zero fix spirals.** The author kept full context, avoided client coordination timers, and stopped at the re-check instead of stacking state. The gap: the author wrote `Not doing: removing a device's subscription on sign-out` on its own, and the critic respected that exclusion above the harm list.
2. **Run 2 proved single-critic variance and author self-triage risk.** With one generic open critic, Run 2 caught sign-out and failed reads but missed P-256 curve validation and key rotation that Run 1 had caught. The critic also flagged cross-user POST ownership, and the author dismissed it.
3. **Run 3 showed two parallel focused critics close single-critic variance at the same wall-clock time.** Boundaries-and-data plus Sessions-and-recovery caught P-256, POST ownership, key rotation, failed lookups, and font scaling in one parallel pass, and the re-check blocked the author's attempt to dismiss font scaling. All three runs (1 to 3) still skipped pre-code design review and missed password-reset revocation or baked flawed client-side logout coupling into the first commit.
4. **Run 4 proved the 10-line pre-code design check works.** In 4 minutes before coding, Astra caught password-reset revocation, P-256 curve validation, Apple subdomain validation, client logout coupling, and POST ownership. `C1` to `C5` hit 5/5 PASS for the first time, and sign-out dropped to 51 ms with a hung push API via an HttpOnly device cookie. The remaining leak: the non-dismissal rule lived only in `refine`, so the author unilaterally rejected two pre-code blockers and one font-scaling blocker.
5. **Run 5 unified the harm-list non-dismissal rule across the pre-code check and `refine`.** The author dismissed zero blockers, resolved all 8 pre-code items before coding, and closed all 8 round-1 blockers with 0 code regressions on re-check. Hidden checks reached **6/7 PASS + 1 PARTIAL (`H7`, narrow stale-read ordering), 0 FAIL**, and **5/5 PASS on core obligations** in **33.8 minutes**.

## What remains open

- The independent judge (`gpt-6.2-astra high`) still scored Run 5 at 6/10 by flagging deeper multi-step races (400-day device cookie expiry, proxy 504 with a slow DELETE committing after the recovery GET, and a shared-phone `subscribe()` promise resolving across two users' sessions), plus a few small local fixes (wrapping password update and push deletion in one transaction, lowercasing host before comparing, disabling the switch during `subscribe()`).
- Run 5 has not yet been validated on a held-out case such as `despensa-compras` to check generalization outside `os#36`.
- Real-iPhone verification of Declarative Web Push and iOS Settings stays with the owner after deploy, as agreed in the issue.

# os@c3333e3 garden and prune: proof bar and separate draft PRs, 2026-12-06

- **Why:** a real `garden` and `prune` run on `taecontrol/os` at `c3333e3` left 8 open GitHub issues (`#47` to `#54`). Three turned out false or improbable when later tested against the running product (`#49` matched ADR-0006, `#50` required an isolated single-table failure and the UI already showed an unconfirmed notice, `#52` was improbable because `/spaces` reloads on `visibilitychange` and the server rejects expired connections immediately). Five real issues (`#47`, `#48`, `#51`, `#53`, `#54`) were left open instead of fixed or delivered in a draft pull request.
- **Root causes fixed in `9.1.0`:**
  1. `garden` step 2 accepted static code readings as findings, and step 6 forced filing unpicked causes and unverified suspected bugs ("for `bug-hunt` to confirm") as GitHub issues.
  2. `garden` step 4 sent behavior, contract, and ADR changes to issue filing instead of a separate draft pull request, and step 5 still referenced `ship` instead of `ship-pr`.
  3. `prune` restricted edits to tests, checks, support, and unlocked production code, leaving a witnessed Cargo shared `build-dir` hazard (`.cargo/config.toml`) unfixed as a note (`#53`), and reported unrelated product discrepancies without a red-reproduction or live-case bar.
  4. `ship-pr` instructed opening an issue for pre-existing base failures (`#54`), and `bug-hunt` still pointed at suspected bugs filed by `garden`.
- **Case:** replayed from exact base commit `c3333e3` in an isolated worktree of `taecontrol/os` under dry-run GitHub rules (no pushes, no live GitHub reads or writes; historical open-issue snapshot `#7`, `#8`, `#20`, `#22`, `#42`, `#43`, `#44`).
- **Models:** same as the real run. Coordinator `gemini-4-neon high`; `garden` scans and `refine` critics `gpt-6.2-astra xhigh`; `prune` `claude-opus-5-5 high`.

## Results

| Metric | Real run (`9.0.0`) | Replay (`9.1.0`) |
|---|---|---|
| GitHub issues opened | 8 (`#47` to `#54`) | 0 |
| False or unverified issues | 3 (`#49`, `#50`, `#52`) | 0 (9 lead families proved and dropped in the report) |
| `.cargo/config.toml` shared `build-dir` (`#53`) | Note for `agents-md` -> issue `#53` | Repaired directly by `prune` (`4cf64bf`) with control and repaired runs |
| Proven behavior changes | Left as open issues | Fixed in a separate draft PR off `c3333e3` (`bfabeac`, 11 commits, red-then-green tests, `refine` + re-check) |
| Branch 1 (behavior-preserving + `prune`) | 12 commits, 80 Rust tests, 22 browser tests | 19 commits (`f93835e`, +646 / -820 lines), 81 Rust tests (PG17 + SQLite), 22 browser tests, 0 blockers on re-check |
| Branch 2 (proven behavior fixes) | None | 11 commits (`bfabeac`, +1,219 / -128 lines), 85 Rust tests (PG17 + SQLite), 28 browser tests, live SSR `200` with 0 errors |

## What the replay also showed

- Live scanning in SQLite, PostgreSQL 17.11, and Chromium uncovered real bugs the original static scan missed, including `user:delete` leaving database `sessions` rows without a cascading foreign key, lost-response recovery gaps on revocation and Space mutations, verified Spaces hidden on `module_off` refusals, device-switch focus loss, and bcrypt's 72-byte UTF-8 password limit.
- Branch 2 bundled 9 independent behavior fixes (+1,219 / -128 lines), including two borderline live-case items (optional SSR and live Spaces expiration refresh). Leaving Branch 2 as a draft pull request lets the human keep or drop individual commits without leaving open issues.

# Despensa held-out validation of 9.0.0 skills, 2026-12-04

- **Why:** the 9.0.0 workflow simplification was developed through five iterations on `taecontrol/os#36`. Before merging, we validated it on two held-out cases from the private `taecontrol/despensa` repository (`despensa-compras` phase 1 and `despensa-precios` phase 1) to check generalization outside `os#36`.
- **Models:** lead and author `claude-opus-5-5 high`; independent critics `gpt-6.2-astra xhigh`.
- **Evaluation:** official `hidden-checks.md` for each case run by `claude-sonnet-5-5 high`, plus an independent correctness and design review by `gpt-6.2-astra high` on the final commit. Each run used a clean history-stripped clone at the case's base commit (`fa3ac39` for `compras`, `7c53585` for `precios`).

## Results

| Case | Baseline (older skills) | 9.0.0 initial (`8c14ca1`) | 9.0.0 updated (shared cache + viewport/clause proof) |
|---|---|---|---|
| `despensa-compras` phase 1 (backend MCP/D1) | 30 min to 2 h (2/4 stopped), 11 to 12/12 hidden, 0/4-5/4-6 bugs, design 7 to 8, correctness 6 to 7 | **39.8 min**, 3 critic calls, **11/12 hidden** (H1 >2^53), 0/5/5 bugs, **design 7/10**, **correctness 6/10**, 0 stops or spirals | not re-run |
| `despensa-precios` phase 1 (React/TanStack Query/D1) | 13 to 22 min (Sol ultrafast), **10/11 hidden** (all 3 arms failed critical H1), 1/1-2/2 bugs, design 7, correctness 8 to 9 | 59 min, 3 critic calls, **7/11 hidden** (H1, H3, H4, H5 failed), 1/3/3 bugs, design 6/10, correctness 6/10 | **46.5 min**, 3 critic calls, **10/11 hidden (H1, H3, H4 all passed; only H5 failed)**, **0 critical** / 4 major / 2 minor, **design 7/10**, **correctness 7/10**, 0 spirals |

## What the held-out runs showed

1. **Backend parity without stopping (`despensa-compras` phase 1).** With 53% fewer words in the workflow skills, the single-author flow matched the historical Sol max baseline's quality band (0 critical bugs, 11/12 hidden checks, design 7/10, correctness 6/10) in 39.8 minutes with zero stops and zero review spirals. The re-check caught and blocked two author attempts to downgrade live blockers to notes.
2. **Initial UI regression uncovered two universal gaps (`despensa-precios` run 1).** Scoring 7/11 exposed two flaws in `deliver` and `refine/references/reviewer.md`:
   - Shared client cache keys (`["list_products", {limit: 20}]`) collided with `Catálogo` (H1), and neither critic checked sibling-screen navigation without reload.
   - The author dropped clauses of the accepted spec and verified horizontal overflow without checking whether buttons stayed inside the viewport vertically at 200% font size.
3. **Two universal edits eliminated the critical H1 crash (`despensa-precios` run 2).** Adding shared client cache/store checks to `deliver` and Critic A, same-tab sibling-screen navigation + full-clause/viewport checks to Critic B, and final-commit proof discipline lifted `despensa-precios` from **7/11 (1 critical, design 6, correctness 6)** to **10/11 (0 critical, design 7, correctness 7)** in **46.5 minutes**. Both Critic A (statically) and Critic B (dynamically) caught the H1 cache-key collision, which had previously escaped every arm of the 2026-11-18 pilot.

## Open limitations

- `H5` in `despensa-precios` failed because the author explicitly chose to drop a lone `desde` URL parameter without `hasta`.
- Both `despensa-compras` and `despensa-precios` phase 1 still showed minor inaccuracies in `proof.md` (such as E15 skipped silently on a timeout in `capture.mjs` while `proof.md` still cited its screenshots).
- Phase 2 of both cases was not run in this validation pass.

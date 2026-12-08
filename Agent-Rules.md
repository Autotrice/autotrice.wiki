# Agent Rules & Engineering Guardrails

Standing rules for all agents and sessions working on `DanFLewis/cockatrice-commander` (server) and `DanFLewis/webatrice` (client). Extracted from [[Plan]] and updated for Pipeline v2.

---

## 1. Repositories & Source of Truth
- **Server:** `DanFLewis/cockatrice-commander` (PRs target `commander-rules`; main clone `C:\Users\Dan\projects\cockatrice`, never edit main directly).
- **Client:** `DanFLewis/webatrice` (PRs target `main`; main clone `C:\Users\Dan\projects\webatrice`).
- **PRs & Issues:** GitHub PRs and Issues are the single source of truth — do not manually mirror PR status tables in [[Plan]].

## 2. File Ownership, Claims & Worktree Isolation
- **Pre-flight ownership check:** Check `bash C:/Users/Dan/projects/cockatrice-plans/owned.sh --blocking <files...>` (or run `pack-slice.py --prepare-worktree`) before starting. If 1+ blocking owners exist, **park/pick another slice** — do not stack PRs unless explicitly instructed (`--stacked`).
- **Worktrees:** Slice workers use `recycle-worktree.sh <slug>`, which holds `<wt>/.slice-active` and `C:\Users\Dan\projects\cockatrice-plans\claims\<slug>.json`.
- **Protected worktrees (NEVER touch or recycle):** `pr-fix-1`, `pr-fix-2`, `pr-fix-web-1` (Antigravity drainer), `cockatrice-cov-regen` (`regen-coverage.sh`), `*cockatrice-replacements*`, `*e2e-server*`, `*-live*`.
- **Protocol numbers:** Reserve any new proto number in [[proto-numbers]] + `docs/proto-registry.md` before using it, and verify with `check_proto_numbers.cmake`.

## 3. Rules Design, Manual Parity & State Lifecycle
- **Generic Forge shapes only:** Never add card-name-specific branches (`getName() == "..."`); follow `docs/rules-design-approach.md` and report genuine design ambiguities under `## Decisions` / [[Plan]].
- **Manual play must always work:** Rules automation assists play and never blocks manual actions or creates unnecessary blocking stops/offers; automation-off = nothing automated.
- **Keep `server_card_effects.cpp` minimal:** Put new mechanics in `effects/*_handler.cpp` or `libcockatrice_rules/*`. Only **1 open PR** may edit `server_card_effects.cpp` at a time.
- **Centralized state mutators:** Route core transitions (`setCardTapped`, `moveCard`, `modifyCounters`, `dealDamage`, `changeLife`) through authoritative helpers that emit triggers, run replacements, and record undo.
- **State lifecycle checklist:** Any PR adding fields to `Server_Card` or `Server_Game` must document in the PR body: **(1)** cleared on zone change, **(2)** synced in `fillRulesGameState` / reconnect, and **(3)** reverted on undo.
- **Record manual leftovers:** Log any partial/manual remainder via `bash C:/Users/Dan/projects/cockatrice-plans/manual-gap.sh` ([[Still-Manual]]) and include a `## Still manual` section in every server PR body.

## 4. Build, Test, Formatting & Pre-PR Gates
- **Resource slots:** All C++ configures/builds go through `quiet-build.sh` (`build-slot.sh`: 6 half-slots + commit-charge guard, `ccache`, `debug-0`). All Webatrice `vitest`/`vite build`/`tsc`/`playwright` runs go through `web-slot.sh` (`--maxWorkers=3` or `2`).
- **Targeted tests & mega-test freeze:** Use `quiet-test.sh`. **Never append new tests to `tests/movecard_tests/card_effects_test.cpp` (316 KB) or `tests/rules/card_script_test.cpp` (132 KB)** — create focused `tests/movecard_tests/<topic>_test.cpp` (sorted in `test-list.cmake`) or `tests/rules/*_test.cpp`.
- **Single post-edit coverage check:** Run `forge_coverage_test` once after edits and diff against `docs/forge-coverage.md`; never commit `docs/forge-coverage.md` outside `COV-REGEN` PRs.
- **Pre-PR gate (`pre-pr.sh`):** Before pushing or opening a PR, commit clean tracked changes (plain commits: no `Co-Authored-By`, `Generated with`, force-push, or bare `git stash`) and run `bash C:/Users/Dan/projects/cockatrice-plans/pre-pr.sh <wt> <test_targets...>`. It merges `commander/commander-rules`, incrementally retests if base moved, runs `clang-format 18`, and hard-fails on CR bytes, attribution lines, `docs/forge-coverage.md` diffs, or proto mismatches.

## 5. CI Baseline & PR Drain Split
- **Green baselines are P0:** Never normalize red tests on `commander-rules` or `webatrice/main`. `HEAD_CI: RED` (with `P0_GATE=0`) halts new feature launches until a P0 fix opens (`HEAD_CI: PENDING` after a P0 merge = wait).
- **Decoupled quotas:** Claude Sonnet runs C++ slices (`slice-worker`, pre-packed via `pack-slice.py`); Antigravity `flash` drains settled PRs via `pr-preflight.sh` + `pr-audit-diff.py` + `pr-triage-lite`; `regen-coverage.sh` runs coverage updates with 0 LLM tokens.

## 6. Token & Context Hygiene (Do NOT Read Whole)
- Never read [[remaining-blockers-full]] (388 KB), [[Still-Manual]] (58 KB), `Plan-Log-Archive-*.md`, or large `.cpp`/raw build logs whole.
- Use `.slice-pack.md` + `seam-map.md` + ranged reads; query [[Plan]] via `plan.sh` (`toc`, `section`, `issues`, `log`, `claims`); log batch results via `finish-slice.sh --log "<note>" <wt> <pr>` (`plan-log.sh`).

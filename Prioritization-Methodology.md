# Prioritization Methodology

How we decide what work comes next so every PR maximizes real-game Commander coverage cleanly and safely across `DanFLewis/autotrice` (`commander-rules`) and `DanFLewis/webatrice` / `tasogare-digitalily/webatrice` (`main`).

---

## 1. Cross-Lane Priority Hierarchy

Across global coverage (Lane A), `Still-Manual` gaps, and priority-deck audit blockers (Lane B), work ranks in this order:

1. **P0 — CI green baselines:** Keep `commander-rules` (`Server Tests`) and `webatrice/main` (`Web Tests`) green ahead of all feature work.
2. **Submitted-deck commanders** (and any [[Still-Manual]] gap on a submitted commander's core ability): **strictly outrank** global Forge coverage unblocks and general [[Still-Manual]] rows *(currently `24 / 24` submitted commanders are full)*.
3. **Seed-deck commanders** (`65 / 65` currently full in [[deck-audit]]) & **submitted-deck 99 staples:** heavily weighted against Lane A, beating routine [[Still-Manual]] rows (`0.5x`). Focus now is lifting the remaining **`11.1%`** weighted deck-slots across the 73 priority decks and covering any newly submitted decks.
4. **Global Forge coverage unblocks** (`1.0x` per face + multi-blocker clusters) & **seed 99 staples**.
5. **General [[Still-Manual]] leftovers** (`0.5x` per face) — unless the leftover affects a priority-deck commander or flagship staple, in which case it promotes to tier 2 or 3.

---

## 2. Pillar-First Bucketing & Root-Cause Attribution

Auditing all **`6,013` real Commander-eligible blocked faces** at `95cb3d6bb` (`#1677`) shows that cross-cutting engine pillars **01–08** touch **`5,267` (`87.6%`)** of real blocked faces and **completely clear `4,363` (`72.6%`)** without adding niche `api:*` mechanics, whereas distinct unimplemented `api:*` mechanics account for only **`215` sole faces (`3.6%`)**. To avoid per-API busywork and diagnostic noise:

1. **Pillar-First rule:** When a commander or priority staple blocker sits inside one of the cross-cutting pillars (e.g., `ValidSelector`, `ChangeZone` origins/choosers, `ReplaceWith$` bodies, `CountExpr`, `Effect` statics, `Continuous` grants), implement the generic pillar capability rather than a card-name point-fix.
2. **Root-cause attribution (no diagnostic masking):** Gate and expression checks (`script_support.cpp`, `link_condition.h`) must emit the failing `CountExpr`, `ValidSelector`, or `DefinedSpec` root cause rather than blaming the enclosing API (`param:<API>.ConditionCheckSVar`, `param:<API>.ConditionPresent`, `expr:<API>.*`). Never slice per-API `expr:` handlers when the underlying `CountExpr` or selector form is shared.
3. **Separate shelved formats:** Keep strictly non-Commander/Alchemy/Planechase/Archenemy/Un-set/Ante/Bookkeeping faces (**`791` faces at `95cb3d6bb`**: `ChaosEnsues`, `Perpetual`, `SetInMotion`, `MakeCard.DefinedName`, `Draft`, `Bookkeeping`, `CrankContraption`, `Specializes`, `Sticker`, `Attraction`) out of priority rankings.

---

## 3. Structural & Performance Guardrails

- **Architectural conventions already established:**
  - Blocker attribution & non-Commander shelving live in `script_support.cpp` / `link_condition.h`.
  - Universal activation timing middleware (`PlayerTurn$` + `ActivationPhases$`), `Continuous` layer facets + `EffectStatic` hosting, unified `Server_Card` persistent object memory (`Remembered` / `ExiledWith` / `Imprint` / `ChosenCard`), and `ReplaceWith$` `RunChain` execution have already landed.
  - **1-Human Test (No Proactive File Splitting):** Keep `server_card_effects.cpp`, `zone_handler.cpp`, `valid_selector.cpp`, and `replacement_spec.cpp` cohesive rather than splitting files arbitrarily. Do **not** add new `*_arm.cpp` files hanging off `PlanArmContext`, and do **not** migrate cross-link-coupled v1 effects (`Token`, `Draw`, `Destroy`, `PutCounter`) to `EffectHandler` (only self-contained leaf effects may move when a feature PR already rewrites them).
  - **`#1340` Large-board perf & cache safety:** Any new multi-permanent scan or generic `ReplaceWith$` hook must scope with `serverrules::BoardEvalScope`, pre-filter via `printedFaceOf()` / `BoardEvalCache` indexes (`cardsWithReplacements`, `replacementEventsMask`), use `rules::cached*` parsers, invalidate/reset cache before mutations, and add cached-vs-uncached parity (`setEvalCacheEnabledForTest(true/false)`) + large-board latency tests in `tests/movecard_tests/rules_recompute_perf_test.cpp`.
- **Do NOT rewrite (trap refactors):**
  - **Keep Plan-Then-Execute:** Plan-then-execute guarantees atomic undo and zero-mutation refusals. Safe post-link gating/prompt cases were solved within plan-then-execute (`P1a`–`P1c`) rather than rewriting execution around imperative side effects.
  - **Keep `EffectRegistry`:** Parser specs register uniformly via `checkLinkParams()`; avoid building a parallel monolithic DSL.

---

## 4. Two Complementary Ranking Lanes

### Lane A — Architectural Pillars & Global Card-Face Impact (`docs/forge-coverage.md` + [[remaining-blockers-full]])
1. **Priority-deck & runtime quality unblocks** (especially silent runtime bugs in `Train T` and Webatrice parity gaps in `Train U`).
2. **Cross-cutting pillar & middleware clusters ([[remaining-blockers-full]] §2):** Remaining `ChangeZone` sweeps (`Q2a`–`Q2d`), `ReplaceWith$` `Moved`/`DamageDone`/`Counter` replacements (`S2a`–`S2c`), `Play`/`Effect` continuations (`R3b2-rest`, `R4a-rest`), `DealDamage.ExcessSVar` & Fight keywords (`S4c1`), and residual `CountExpr` / `ValidSelector` gaps (`P2b-rest`, `Q1b-rest`).
3. **Sole blockers (`docs/forge-coverage.md`):** Fixes that immediately flip faces to **Full**.
4. **[[Still-Manual]] leftovers (`0.5x` weight).**

### Lane B — Commander Staple Quick-Wins ([[deck-audit]])
Ranked **lexicographically** across deduplicated priority decks: `(submitted_commander_votes, submitted_deck_votes, seed_commander_votes, seed_deck_votes)`, with sole-blocker weight breaking ties.

---

## 5. Slice Sizing & PR-Combining Policy

Size every slice into a small, reviewable collaborator PR:
- **Keep each PR focused (`<= 4`–`6` non-test files / 1 cohesive subsystem)** and implement every in-scope form end-to-end across parser (`libcockatrice_rules`), server resolve (`libcockatrice_network`), and symmetric `undoResolve`.
- **Combine 2–3 related forms into one PR** when they share the same subsystem files and test harness.
- **Keep separate** when a change modifies a **high-blast-radius lifecycle path** (`enterPermanentSpell`, `offerZoneBatches`), adds **isolated `.proto` fields** (reserve numbers in [[proto-numbers]] + `docs/proto-registry.md`), or touches **disjoint train lanes** that collaborators can run in parallel.
- **Never ship parser-only stubs, pin-only PRs, or `*StaysManual` assertions** for unimplemented Magic mechanics (negative refusal tests must assert genuine invariants such as malformed syntax, unknown tokens, or safety/hidden-zone guards).

---

## 6. Coverage Refresh & Maintenance Loop

1. **Pick a slice** from [[Remaining-Slices]] or [[Roadmap]] (inspect live `commander-rules` first; skip forms already landed).
2. **Verify locally & open a focused PR:** add unit/resolve tests in focused `tests/rules/*_spec_test.cpp` or `tests/movecard_tests/*_test.cpp` files (never append to frozen `card_effects_test.cpp` or `card_script_test.cpp`), run targeted test targets + `gap_guard_test` (or Webatrice `vitest` + `typecheck` + `eslint --max-warnings 0` + `i18n:check`), and record any remaining partial behavior in [[Still-Manual]].
3. **Periodically refresh coverage (zero LLM):** every ~25–30 merged PRs run `regen-coverage.sh` + `deck_audit_driver`, regenerate [[remaining-blockers-full]] and [[coverage-blockers]], prune newly landed [[Still-Manual]] rows, update [[Coverage-Overview]], and fold standalone tests into `grouped-tests.cmake` (`rules_suite` / `movecard_suite`) to keep CI link time fast.
4. **Trim [[Plan]]:** move older resolved/archived entries into `archive/` as needed.

---

## 7. Parallel Disjoint Lanes (`Trains P–U`) & Cutoff Policy

1. **6 Disjoint Lanes (see [[Remaining-Slices]]):** Parallel work splits cleanly across **Train P** (`Conditions`, `Triggers`, `Count$`/`Defined$`), **Train Q** (`Selectors`, `ChangeZone`, `Choices`, `Copy`), **Train R** (`Durations`, `Continuous`, `Effect`, `Play`), **Train S** (`Targeting`, `Replacements`, `Costs`, `Damage`), **Train T** (`Silent Runtime Quality & Standalone Mechanics`), and **Train U** (`Webatrice Client`).
2. **Shared hub files:** `R/script_support.cpp`, `G/server_card_effects.cpp`, `G/server_rules_support.cpp`, `G/server_player.*`, `G/server_abstract_player.*`, `G/server_abstract_participant.*`, and `G/server_game.*` may be touched across lanes and rebase cleanly when PRs stay small.
3. **Re-check before re-running old quarantined items:** Several older slices (`N2-rest`, `H4b`, `J2b`, `E6-rest`, `I2-rest`, `F3-8`, `DR2j-rest`, `P3b`) were blocked on missing prerequisites or premise mismatches — probe `commander-rules` (`95cb3d6bb`+) before writing code.
4. **Explicit `>= 10` face floor & Long-Tail Cutoff:** Per-API parameter leftovers and niche single-set mechanics below the `>= 10` real-face floor (e.g., `Mutates`, `Solved`, `TwoPiles`, `Airbend`, `VillainousChoice`, `Cloak`, `ControlPlayer`) and the `791` shelved non-Commander faces stay in the long tail rather than blocking main-lane progress.

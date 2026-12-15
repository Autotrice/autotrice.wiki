# Prioritization Methodology

How we decide what work comes next so every engineering slice maximizes real-game Commander coverage per token spent.

---

## 1. Cross-Lane Priority Hierarchy

Across global coverage (Lane A), `Still-Manual` gaps, and priority-deck audit blockers (Lane B), work ranks in this order:

1. **P0 — CI green baselines:** Keep `commander-rules` and `webatrice/main` green ahead of all feature work.
2. **Submitted-deck commanders** (and any `[[Still-Manual]]` gap on a submitted commander's core ability): **strictly outrank** global Forge coverage unblocks and general `Still-Manual` rows.
3. **Seed-deck commanders** (especially 1–2 blocker unblocks in `[[deck-audit]]` `## b. Blocked commanders`) & **submitted-deck 99 staples:** heavily weighted against Lane A (**~100 effective global Forge faces** per blocked commander, or dedicated commander-unblock slots in every wave), beating routine `Still-Manual` rows (`0.5x`).
4. **Global Forge coverage unblocks** (`1.0x` per face + multi-blocker clusters) & **seed 99 staples**.
5. **General `[[Still-Manual]]` leftovers** (`0.5x` per face) — unless the leftover affects a priority-deck commander, in which case it promotes to tier 2 or 3.

---

## 2. Pillar-First Bucketing & Root-Cause Attribution

Auditing all `11,126` real Commander-eligible blocked faces at `09f9de5fc` shows that **92.4% (`10,277`)** touch **8 cross-cutting engine pillars** and **73.5% (`8,176`)** flip completely to Full from those 8 pillars alone, whereas distinct unimplemented `api:*` mechanics account for only **2.5% (`273`)** sole faces. To avoid per-API busywork and diagnostic noise:

1. **Pillar-First rule:** When a commander or priority staple blocker sits inside one of the 8 cross-cutting pillars (e.g., *Strefan*'s `PlayerCountPlayers$HasProperty*`, *Lorehold*'s `AffectedZone.Hand`, *Mendicant Core*'s `Continuous.AddTrigger`+`Condition`, *Ojer Axonil*'s `ChangeZone.Transformed`/`TriggeredCard`), implement the generic pillar capability rather than a one-card point-fix.
2. **Root-cause attribution (no diagnostic masking):** Gate and expression checks (`script_support.cpp`, `link_condition.h`) must emit the failing `CountExpr`, `ValidSelector`, or `DefinedSpec` root cause rather than blaming the enclosing API (`param:<API>.ConditionCheckSVar`, `param:<API>.ConditionPresent`, `expr:<API>.*`). Never schedule per-API `expr:` slices when the underlying `CountExpr` form is shared.
3. **Separate shelved formats:** Keep strictly non-Commander/Alchemy/Planechase/Archenemy/Un-set/Ante/Bookkeeping faces (`~828` faces at `09f9de5fc`: `ChaosEnsues`, `Perpetual`, `Conjure`, `SetInMotion`, `Sticker`, `Attraction`, `Contraption`, `Ante`, `Seek`, `Bookkeeping`) in a separate section outside Top-25 priority rankings.

---

## 3. Structural Refactor vs. Trap-Rewrite Guardrails

- **Do refactor / unify:**
  - Blocker attribution & non-Commander shelving in `script_support.cpp` / `link_condition.h`.
  - Universal activation timing middleware (`PlayerTurn$` + `ActivationPhases$`).
  - Composable `statics/continuous.cpp` layer facets + `EffectStatic` hosting (`static:count`).
  - One Principle-3-compliant `Server_Card` persistent object-memory store (`Remembered` / `ExiledWith` / `Imprint` / `ChosenCard`).
  - **1-Human Test (No Proactive File Splitting):** Keep `server_card_effects.cpp`, `zone_handler.cpp`, `valid_selector.cpp`, and `replacement_spec.cpp` intact rather than chopping up code for parallel lanes. Do **not** add new `*_arm.cpp` files hanging off `PlanArmContext`, and do **not** migrate cross-link-coupled v1 effects (`Token`, `Draw`, `Destroy`, `PutCounter`) to `EffectHandler` (only self-contained leaf effects like `Counter` or `Mill`/`Life` may optionally move if a feature PR is already rewriting them). All Trains A–F run **all-Sonnet**, with upfront design docs required before Sonnet builds `C1` (`ReplaceWith$` `RunChain`) and `F3` (unified object memory) in small PRs.
  - **`#1340` Large-board perf & cache safety:** Any new multi-permanent scan or generic `ReplaceWith$` hook must scope with `serverrules::BoardEvalScope`, pre-filter via `printedFaceOf()` / `BoardEvalCache` indexes (`cardsWithReplacements`, `replacementEventsMask`), use `rules::cached*` parsers, invalidate/reset cache before mutations, and add cached-vs-uncached parity (`setEvalCacheEnabledForTest(true/false)`) + large-board latency tests in `tests/movecard_tests/rules_recompute_perf_test.cpp`.
- **Do NOT rewrite (trap refactors):**
  - **Keep Plan-Then-Execute:** Only `347` faces (`3.1%`) hit `*:after-*` (`condition:after-*` 191, `prompt:after-*` 129, `branch:after-*` 36). Plan-then-execute guarantees atomic undo and zero-mutation refusals.
  - **Keep `EffectRegistry`:** `52 / 60` parser specs already use `checkLinkParams()`; migrate the 8 outliers instead of building a monolithic DSL.

---

## 4. Two Complementary Ranking Lanes

### Lane A — Architectural Pillars & Global Card-Face Impact (`docs/forge-coverage.md` + `[[remaining-blockers-full]]`)
1. **Commander unblocks pulled forward (Pillar-First):** Pull blockers on submitted commanders and low-blocker seed commanders (`[[deck-audit]]` `## b.`).
2. **Cross-cutting pillar & middleware clusters (`[[remaining-blockers-full]]` `## 2` & `## 4`):** Shared `CountExpr`, `LinkGate`, `Continuous`/`EffectStatic`, `Server_Card` object memory, `ChangeZone`, `PlayerSpec`/`TargetSpec`, and universal timing gates.
3. **Sole blockers (`docs/forge-coverage.md`):** Fixes that immediately flip faces to **Full**.
4. **Unmodeled `K:` keywords & `[[Still-Manual]]` (`0.5x` weight).**

### Lane B — Commander Staple Quick-Wins (`[[deck-audit]]`)
Ranked **lexicographically** across deduplicated priority decks: `(submitted_commander_votes, submitted_deck_votes, seed_commander_votes, seed_deck_votes)`, with sole-blocker weight breaking ties.

---

## 5. Slice Sizing & PR-Combining Policy

Size every slice to fit comfortably in **20–30 Sonnet requests** (hard stop scope at 40, `pre-pr.sh` + PR by 50):
- **Combine 2–3 items into one PR** when they share the **exact same `<= 4` non-test files / 1 subsystem**.
- **Keep separate** when a change modifies a **high-blast-radius lifecycle path** (`enterPermanentSpell`, `offerZoneBatches`), adds **isolated `.proto` fields**, or touches **disjoint files** that can run in parallel.
- **Forbid grab-bags** and **cap `server_card_effects.cpp` / `server_game.cpp` slices** at 1 open PR per hot file.

---

## 6. Wave Boundary Loop

1. **Drain the wave** via parallel disjoint slices (`pack-slice.py` + `pre-pr.sh`) and Antigravity `flash` PR drains (`pr-triage-lite`).
2. **Regenerate baselines with zero LLM tokens** (`regen-coverage.sh` + `gen-remaining-blockers.py` + `deck_audit_driver`).
3. **Rank the next wave** from `docs/forge-coverage.md`, `[[remaining-blockers-full]]` `## 2` (Architectural Pillars), `[[deck-audit]]`, and open `[[Still-Manual]]` rows.
4. **Trim `Plan.md`** by archiving older `## Log` entries into dated `Plan-Log-Archive-*.md` pages.

---

## 7. 6-Train Parallel Execution & No-Fallback Policy

1. **6 Disjoint Pillar Trains (1 active worker per train):** Run at most **6** parallel engine slices (all-Sonnet, with upfront design docs on `C1` and `F3`) across the 6 disjoint file lanes in `pillar-trains-plan.md` (**A:** Targets & Core Effects, **B:** `ChangeZone`, **C:** Generic `ReplaceWith$`, **D:** Continuous & Grants, **E:** `ValidSelector`, **F:** Object Memory & Trigger Gates). Work inside each train runs serially.
2. **No Fallback to Tail / Keywords / Pins:** If a train's lane is busy (`BLOCKED_OWNERSHIP`), queue behind it or leave the slot idle rather than filling slots with unlisted `K:` keywords, P4–P5 tail slices, or already-supported pin PRs.
3. **Anti-Pin & Invariant-Test Gates:** `worker-rules.md` Step 0 + `pre-pr.sh --allow-test-only` reject 0-prod-change PRs unless explicitly flagged for CI fixes. Negative refusal tests assert genuine invariants only (malformed syntax, unknown tokens, safety/hidden-info guards) — never `*StaysManual` assertions for real unimplemented MTG features.
4. **25-PR Regen & Test-Grouping Cadence:** Run zero-LLM `regen-coverage.sh` + `deck_audit_driver` every ~25–30 merged PRs so workers never pick already-shipped seams, and periodically sweep standalone tests into `grouped-tests.cmake` (`rules_suite` / `movecard_suite`) to keep CI link time fast.

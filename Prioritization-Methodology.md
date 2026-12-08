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

## 2. Two Complementary Ranking Lanes

### Lane A — Global Card-Face & Bundle Impact (`docs/forge-coverage.md` + [[remaining-blockers-full]])
Because **>50% of unautomated faces carry 2+ blockers**, ranking solely by single-blocker counts misses high-value engine primitives. New server waves rank candidates by:
1. **Commander unblocks pulled forward:** Pull blockers on submitted commanders (and low-blocker seed commanders from `[[deck-audit]]` `## b.`) ahead of general 99-card work.
2. **Sole blockers (`docs/forge-coverage.md`):** Fixes that immediately move card faces to **Full**.
3. **Co-occurrence bundles (`FORGE_COVERAGE_DUMP` in [[remaining-blockers-full]]):** Shared engine primitives (`ConditionPresent`, `RememberObjects`, `LKI`, `ChangeZone` params, `Count$` expressions) whose combinations clear the largest exact-2 / exact-3 / exact-4 clusters.
4. **Unmodeled `K:` keywords:** High-frequency `K:` keyword lines that currently pass `checkKeywords` as informational-only.
5. **Silent manual gaps ([[Still-Manual]]) at `0.5x` weight:** Cards already counted as enabled by `forge_coverage_test` whose secondary mechanics are still manual — weighted at **half** a sole coverage blocker since the primary card already works by hand (unless they affect a priority-deck commander).
6. **Exclusions:** ~946 shelved non-Commander/Alchemy/Planechase/Archenemy/Un-set/Ante faces (`ChaosEnsues`, `Perpetual`, `Conjure`, stickers, schemes, contraptions) are excluded from priority rankings.

### Lane B — Commander Staple Quick-Wins ([[deck-audit]])
A parallel fast-lane prioritizes cards actually played in **54 priority Commander decks** (`3` submitted decks + `51` seed decks):
- Ranked **lexicographically**: `(submitted_commander_votes, submitted_deck_votes, seed_commander_votes, seed_deck_votes)`, with sole-blocker weight breaking reason ties — implementations that unblock players' commanders take top priority over 99-card staples within each tier, and any blocker appearing in a real submitted deck strictly outranks seed-only blockers.
- Dedicated **`## b. Blocked commanders`** queue in `[[deck-audit]]` lists every blocked commander (submitted first, then seed, sorted by fewest blockers) for immediate targeting.
- Live-play bug reports (`[[Plan#issues-bugs-and-fixes-one-line-each-oldest-first]]` and Webatrice GitHub issues) act as tie-breakers alongside submitted staples.

---

## 3. Slice Sizing & PR-Combining Policy

Size every slice to fit comfortably in **20–30 Sonnet requests** (hard stop scope at 40, `pre-pr.sh` + PR by 50):
- **Combine 2–3 items into one PR** when they share the **exact same `<= 4` non-test files / 1 subsystem** (e.g. `server_mana.cpp` + `cost_payment.cpp`, or `copy_spec.*` + `copy_permanent*`). This amortizes C++ compile and `forge_coverage_test` overhead.
- **Keep separate** when a change modifies a **high-blast-radius lifecycle path** (`enterPermanentSpell` for Auras, `offerZoneBatches` for ETBs), adds **isolated `.proto` fields**, or touches **disjoint files** that can run in parallel.
- **Forbid grab-bags** (no 5-subsystem `API-SMALL` bundles mixing unrelated files) and **cap `server_card_effects.cpp` / `server_game.cpp` slices at 1–2 items** with at most 1 open PR touching `server_card_effects.cpp` at a time.

---

## 4. Wave Boundary Loop

1. **Drain the wave** via parallel disjoint Claude Sonnet slices (`pack-slice.py` + `pre-pr.sh`) and pull-based Antigravity `flash` PR drains (`pr-triage-lite`).
2. **Regenerate baselines with zero LLM tokens** (`regen-coverage.sh` + `deck_audit_driver`).
3. **Rank the next wave** from the updated `docs/forge-coverage.md`, `remaining-blockers-full.md`, `deck-audit.md`, and open [[Still-Manual]] rows.
4. **Trim `Plan.md`** by archiving older `## Log` entries into dated `Plan-Log-Archive-*.md` pages.

# Wave 8 plan (2026-12-06 — Green Baselines, Merge Gate & High-Yield Face Unlocks)

> **Status (2026-12-07):** **Retiring into [wave9-plan.md](wave9-plan).** Most of Wave 8B (`COV-KW-FIX`/`#394`, `COUNT-EXPR`, `CONT-ADDTRIGGER`, `PUMP-HIDDEN-KW`, `ANIMATE-POLISH`, `VALID-SELECTOR-EXT`, `ETB-CLONE-MODS`, `Devoid`, `Prowess`, `Crew`, `Convoke`, `Station`, `Class`, `Cumulative upkeep`, `Evoke`, `Cascade`, `Storm`, `Foretell`, `Protection`) has landed; finish draining the remaining open PRs (`#436`, `#424`, `#432`, `#434`+`KW-SUSPEND2`, `#435`, `KW-MORPH`) and pick all new slices from `wave9-plan.md`.

Replaces the completed `wave7-plan.md` (Wave 7A/7B + `SIM-S0..S3` + `PRIORITY-DECKS` + `SUBMIT-DB` + `GAP-LOG` all landed).

**Policy (Dan 2026-12-06):**
- **No feature freeze**—parallel non-colliding slices continue—**but** restoring green CI baselines (**P0 #1**) and enforcing the `pr-watch` merge gate (**P0 #2**) are the highest priority and merge ahead of feature PRs.
- **Server feature ranking (Rule 12):** Prioritize server slices by **quantity of newly enabled card faces** in `docs/forge-coverage.md` (`Sole blockers` + shared-plumbing face counts, excluding shelved non-Commander modes `SetInMotion`, `CrankContraption`, `ChaosEnsues`, `Specializes`), plus live-play bugs. `deck-audit.md` is a secondary Commander tie-breaker.

---

## P0 — Highest Priority (Merge First)

| Slice | Repo | Scope / Exact Failures | Lane | Notes |
|---|---|---|---|---|
| **`CI-BASELINE-SERVER`** | server | Fix compile error (`card_effects_test.cpp:6508`), 4 SQLite segfaults (`47723557647`), 3 regressions (`EffectStaticTest.PreventEffectStopsSpellDamageToMyCreaturesUntilUndone`, `DiscoverTest.NothingToFindExilesTheWholeLibraryAndPutsItBack`, `ImmediateTriggerPlayTest.ReflexiveTriggerFullChainAndUndo`), and 7 stale negative assertions | test | Active PR `#367` (verified 30/30 locally); merges ahead of feature PRs |
| **`CI-BASELINE-WEB`** | webatrice | Fix failing `integration` specs on `main` (`rooms.spec.ts`, `custom-zones.spec.tsx`, `hand-reorder.spec.tsx`, plus any failures in run `47722823758`) | web-test | Active PR `#227` (WIP); merges ahead of feature PRs |
| **`PR-WATCH-GATE`** | plans | Hard merge gate in `pr-watch-brief.md` & `pr-watch-queue.md`: check HEAD CI first, never normalize red HEAD compile/regressions as pre-existing, run full fast suite (`ctest -LE bench` / `test:integration`) locally when touching core resolver, undo, static/replacement, or board/ws layers | docs | Updated 2026-12-06 |

---

## P1 — Open Queue Cleanup & Wave-Boundary Hygiene

| Task | Repo | Scope / Action | Waits on |
|---|---|---|---|
| **Land `#362` (`LOCK-TOKEN-SCRIPT`)** | server | Rebase onto `commander-rules`, verify tests, undraft, merge | `CI-BASELINE-SERVER` (`#367`) |
| **Land `#226` (submodule bump)** | webatrice | Merge (or refresh to latest `commander-rules` after `#367`) | `CI-BASELINE-WEB` (`#227`) |
| **Cleanly rebase & land `#220` (`web-submissions`)** | webatrice | Rebase onto `main` after `#226`, dropping already-merged `#212`–`#215` commits and `packages/sockatrice/proto-overlay/*`; run `typecheck`, `lint`, `test:integration`, merge | `#226`, `CI-BASELINE-WEB` |
| **Regenerate `docs/forge-coverage.md` (`COV-REGEN9`)** | server | Priority coverage refresh after `CI-BASELINE-SERVER` + `#362` so Wave 8B enabled-face counts reflect `#342`–`#367` | `#367`, `#362` |
| **`COV-KW-FIX` (`tests/rules/forge_coverage_test.cpp`)** | server | Fix `### Top 25 keyword names without a spec parser` (currently printing `replacementTally` events like `Moved`/`DamageDone`/`Untap` instead of unparsed `K:` keywords) and track unmodelled `K:` keywords cleanly so `K:`-only faces are visible in coverage | `#367` |
| **Remove `pull_submissions.py`** | server | Remove obsolete `scripts/pull_submissions.py` + `tests/scripts/test_pull_submissions.py` (merged in `#334`, replaced by `#349` `SUBMIT-DB`) | `#367` |
| **Prune stale worktrees & build dirs** | local | Run `clean-builds.sh` + prune merged git worktrees (currently 280 cockatrice + 92 webatrice) into a small recycled pool to stop `LNK1235` / `C1060` OOM | Dan ok / idle workers |
| **Fix malformed seed deck headers & regen `deck-audit.md`** | server | Fix the 13 seed files in `docs/priority-decks/` with whole-deck `# commander:` headers and refresh `deck-audit.md` | `#367` |
| **Gate CI with `sim_runner --tier=a`** | server | Ensure `sim_runner --tier=a` runs in `ctest` (unlabelled `bench`) so `server-tests.yml` exercises 4P simulation on every push | `#367` |

---

## P2 — Wave 8B: High-Yield Enabled-Face Slices (Server) & Live-Play Bugs (Webatrice)

Server slices below are ranked by **newly enabled card faces** from `docs/forge-coverage.md` (`090babf8a` baseline; exact counts will be re-ranked once `COV-REGEN9` runs). Shelved non-Commander modes (`SetInMotion` 82, `CrankContraption` 45, `ChaosEnsues` 158, `Specializes` 35) are excluded.

### Active / In-Flight Server Slices
- `COUNT-EXPR` (`#363` — 545 `(expr)` sole faces; `ReduceCost` 62→43, `DealDamage.NumDmg` 85, `TokenAmount` 84, `Draw.NumCards` 55, `GainLife` 49)
- `TRIG-DAMAGE-ONCE` (`DamageDealtOnce` 40–41 sole faces)
- `CONT-ADDTRIGGER` (`#365` — `Continuous.AddTrigger` sole 76→33)
- `LOCK-TOKEN-SCRIPT` (`#362`), plus `OPT-ATTACK-COST` (`OptionalAttackCost` 23 sole), `CANT-TARGET` (`CantTarget` 19 sole), `ALTCOST-SVAR`, `PANHARMONICON` (`Panharmonicon` 21 sole)

### Ranked Wave 8B Queue: High-Yield Keyword (`K:`) Slices

Because `checkKeywords()` is currently informational-only, missing/partial `K:` keywords don't show up in `Sole blockers`, even though several unlock **100–280+ faces** each. Top yield-per-effort picks first (`Devoid`, `Prowess`, `Affinity`, `etbCounter`, `Crew`, `ETBReplacement`):

| Rank | Keyword Slice (`K:`) | Lines / Faces | Notes / Yield-per-Effort |
|--:|---|--:|---|
| 1 | **`ETBReplacement` gaps** | 286 *(of 430)* | Complete unparsed `ETBReplacement` lines (clones, ETB choices, etc.) |
| 2 | **`Protection` (all variants)** | ~240+ | `Protection` (67) + `from black` (48) + `from red` (44) + other colors/types (targeting/damage/attach enforcement) |
| 3 | **`Morph` + `Disguise`** | 200 *(153 + 47)* | Face-down cast (`{3}`) + turn-face-up cost |
| 4 | **`Crew`** (Vehicles) | 193 | Activated tap-creatures-to-animate ability |
| 5 | **`Devoid`** | 132 | **Highest yield/effort:** trivial colorlessness CDA in `factsOf()` / color checks |
| 6 | **`Prowess`** | 107 | **Very high yield/effort:** single synthetic noncreature `SpellCast` → `Pump +1/+1 EOT` trigger |
| 7 | **`Convoke`** | 106 | Currently vetoed in `server_mana.cpp` `kCostKeywords` |
| 8 | **`etbCounter` gaps** | 83 *(41 cond + 41 count)* | Completes remaining 83 of 479 `etbCounter` lines |
| 9 | **`Cumulative upkeep`** | 80 | Upkeep age counter + pay-or-sac prompt |
| 10 | **`Affinity`** | 79 | **High yield/effort:** reuses existing `CostModifier` engine (`server_mana.cpp`) |
| 11 | **`Class`** | 76 | Level-up abilities + level-gated statics/triggers |
| 12 | **`Suspend`** | 72 | Also fixes open bug `webatrice#217` (*Resurgent Belief*): exile w/ time counters, upkeep remove, free cast at 0 |
| 13 | **`Station`** | 69 | Tap-creature-for-charge-counters (pairs with `#360` *Evendo*) |
| 14 | **Iconic Commander alt-cast/cast keywords** | 36–62 each *(~320 total)* | `Madness` (62), `Foretell` (55), `Ninjutsu` (45), `Bestow` (43), `Cascade` (42), `Storm` (37), `Evoke` (36) |

### Ranked Wave 8B Queue: `A:` / `T:` & Static Slices (by Sole-Blocker Faces)

| Rank | Slice | Est. Sole Faces | Group / Multi-Blocker Context | Scope / Lane |
|--:|---|--:|---|---|
| 1 | **`TRIGGER-PARAMS`** | ~186 | `(trigger-param)` 576 / `(trigger-zone)` 44 | `SpellCast.TargetsValid` (62), `Drawn.Number` (54), `TriggerZones.Graveyard/Command` (40), `Attacks.NoResolvingCheck` (30) |
| 2 | **`PUMP-HIDDEN-KW`** | ~147 | `(pump-param)` 296 | `KW.HIDDEN CARDNAME can't block.` (72), `doesn't untap during your next untap step` (52), `P/T switched` (23) |
| 3 | **`VALID-SELECTOR-EXT`** | ~135 | `(valid)` 673 (`valid:Player` 261 total) | `valid:Player` (54), `valid:cmcLEX` (31), `valid:wasDealtDamageThisTurn` (25), `equipped`/`Attached` (25) |
| 4 | **`CONTINUOUS-ADD-TRIGGER`** | ~124 | `(static-param)` 364 | Remainder of `Continuous.AddTrigger` (76), `AddAbility.Pump` (26), `AddAbility.DealDamage` (22) |
| 5 | **`CHANGEZONE-DURATION`** | ~112 | `ChangeZone` 344 | `ChangeZone.Duration` exile-until-leaves (62), `DefinedPlayer` (26), `WithCountersType` (24) |
| 6 | **`DICE-AND-COINS`** | ~98 | `RollDice` 50 / `FlipCoin` 48 | `api:RollDice` (50) and `api:FlipCoin` (48) + outcomes |
| 7 | **`ANIMATE-POLISH`** | ~95 | `(animate)` 109 | `animate:remove-types` (48 / 168 total) and `animate:colors` (47 / 164 total) |
| 8 | **`DRAW-AND-UNLESS`** | ~90 | `Draw` 102 / `(unless)` 178 | `Draw.ValidTgts` (37), `unless:cost:X` (20), `unless:cost:Y` (16), `unless:cost:Discard<1/Card>` (17) |
| 9 | **`REPLACEMENT-DAMAGE`** | ~82 | `(replacement)` 321 | `DamageDone.DmgTwice` (22), `DamageDone.Prevent` (21), `Moved.ETBTapped` (21), `DamageDone.DBReplace` (18) |
| 10 | **`PUTCOUNTER-PLAYER`** | ~74 | `(defined)` 498 (`172` total) | `defined:PutCounter.You` (74 — energy, experience, poison, rad, ticket counters on players) |
| 11 | **`TRIG-ONCE-EXT`** | ~74 | `(trigger)` 686 | `DamageDealtOnce` (41, active) + `CounterAddedOnce` (33) |
| 12 | **`GENERIC-CHOICE`** | ~62 | `GenericChoice` 62 | `api:GenericChoice` (spells 17 + abilities/triggers 45) |
| 13 | **`TOKEN-ATEOT`** | ~42 | `(token-param)` 105 | `token-param:AtEOT` (25) + `token-param:RememberTokens` (17) |

### Webatrice / Live-Play Bug Triage (`DanFLewis/webatrice` open issues)
Triage, verify (close if already fixed on `main`), or fix the 12 open live-play bugs:
- **Sagas:** `#200` (lore counter Roman numeral overlay), `#195` (main phase lore counter when at 0), `#157` (Saga chapter resolution / any-order UX), `#129` (*Binding the Old Gods* prompt/resolve).
- **Gameplay / Cards:** `#133` (*Summon: Bahamut* not treated as creature for combat), `#110` (MDFC lands entering tapped), `#108` (Triome mana color selection persisting between taps), `#217` (*Resurgent Belief* / Suspend), `#120` (*Aerid Konstrari* ability — verify if fixed by `#359` + `#361`).
- **UI / Reporting:** `#222` (sick marker — verify `#223` fixed and close), `#107` (in-UI issue filing — verify `#214`/`#215` fixed and close), `#94` (lands tapping based on `#` of opponents — verify if fixed on server/client and close).

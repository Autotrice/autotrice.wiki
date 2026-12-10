# Wave 15 Plan (2026-12-09 — Pillar-First Engine Roadmap from `09f9de5fc`)

> **Live Baseline (`09f9de5fc`, 2026-12-09):** `23,517 / 35,471` full (**`66.3%`**), `23,680` anything automated (**`66.8%`**), `11,954` blocked (`11,126` real Commander-eligible + `828` shelved non-Commander).
> **Priority Deck Audit (`68` deduplicated decks: `17` submitted + `51` seed):** **`49 / 60`** unique commanders automated (`16 / 19` submitted), **`78.1%`** weighted deck-slots full (`4,893 / 6,265`).
> **In-flight at plan creation (keep out of their file lanes until merged):** `#673` (P0 CI-fix), `#674` (`deal-damage-self`), `#675` (`expr-card-trigger-counts`), `cmd-bumi-extra-combat`, `repeat-choosecard-choices`, `static-addtrigger-grant`.
> **Execution Status (2026-12-10):** Core Wave 15 slices landed across PRs `#673`–`#712` and continued into Wave 16 (`#713`–`#717`), Wave 17 (`#723`–`#724`), and Wave 18 (`#731`–`#734`) follow-up batches, plus `KW-OVERLOAD` (`#718`), `EXTRA-PHASE-TRIGGERS` (`#733`), and `PRERELEASE-POOL`/`SWISS` (`#726`, `#735`). See `[[Current-Priorities]]` and `[[Plan]]` for the live queue.

---

## Why Pillar-First? (Structural Audit of Remaining Work)

Auditing all `11,126` real blocked faces in `remaining-blockers-full.md` shows:
- **92.4% (`10,277 / 11,126`)** touch **8 cross-cutting engine pillars**, and **73.5% (`8,176 / 11,126`)** flip completely to **Full** from those 8 pillars alone — without adding any exotic `api:*`.
- Distinct unimplemented APIs (`ChooseSource`, `NameCard`, `ChooseNumber`, `Empower`, `Airbend`, etc.) account for only **`273` sole faces (`2.5%`)**.
- **Diagnostic masking:** `script_support.cpp` and `link_condition.h` already handle `ConditionCheckSVar$` (`282` faces / `61` APIs), `ConditionPresent$` (`243` faces / `36` APIs), `ConditionDefined$` (`131` faces / `26` APIs), and `expr:<API>.*` generically, yet emit per-API `param:<API>.*` / `expr:<API>.*` tags instead of the failing `CountExpr` or `ValidSelector` root cause.

## Sizing, Pillar-First Policy & Rewrite Guardrails

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave15-plan.md --row <N> --slug <slug>`
- **Pillar-First rule:** When a priority commander (`Strefan`, `Lorehold`, `Mendicant Core`, `Ojer Axonil`, `Magus Lucea Kane`, `Yurlok`) or deck staple sits inside one of the 8 cross-cutting pillars, implement the generic pillar capability rather than a one-card point-fix.
- **File ownership:** Every slice owns **`<= 4` non-test files**. Serialize hot files (`script_support.cpp`, `count_expr.cpp`, `server_trigger_offers.cpp`, `server_effect_statics.cpp`, `server_card.h`, `server_game.cpp`, `replacement_spec.cpp`, `effects/zone.cpp`, `server_card_effects.cpp`).
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp`.
- **Do NOT rewrite (verified trap refactors):**
  - **Keep Plan-Then-Execute:** Only `347` faces (`3.1%`) hit `*:after-*` (`condition:after-*` 191, `prompt:after-*` 129, `branch:after-*` 36). Keeping plan-then-execute preserves atomic undo and zero-mutation refusals.
  - **Keep `EffectRegistry`:** `52 / 60` specs already use `checkLinkParams()`; migrate the 8 outliers instead of building a monolithic DSL.

---

## Wave 15 PR Backlog (15 Slices across 6 Tracks)

### Track 0 — Blocker Attribution & Non-Commander Shelving (1 PR)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W15-BLOCKER-ATTRIBUTION-SHELVING`** | **Infra / Parser** | Emit root-cause `count:<form>` / `valid:<prop>` / `defined:<form>` reasons in `script_support.cpp` (`ConditionCheckSVar`, `amountIsComputable`) and `link_condition.h` (`LinkGate`) instead of `param:<API>.Condition*` / `expr:<API>.*`; split `828` shelved non-Commander faces into a separate section in `forge-coverage.md` & `coverage-blockers.md`. | `script_support.cpp`, `link_condition.h`, `count_expr.cpp` | **Immediate** (`script_support.cpp` lane) |

---

### Track A — `CountExpr`, `TriggerEventRecord` & Activation Timing (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **2. `W15-ACTIVATION-TIMING-GATES`** | **Pillar 01 (Middleware)** | Universal `PlayerTurn$` (`114` faces / `27` APIs) + `ActivationPhases$` (`131` faces / `24` APIs) gate (`208` touched, `82` sole). | `script_support.cpp`, `server_abilities.cpp`, `server_abilities.h` | Wait for Row 1 (`script_support.cpp`) |
| **3. `W15-COUNTEXPR-SIGNED-AND-EVENTS`** | **Pillar 05 + 02** | Signed `+X`/`-X` (`101`), `PlayerCountPlayers$HasProperty*` (**unblocks Strefan**), `TriggerCount$DamageAmount` (`66`), `TriggerCount$Amount` (`16`), `Count$ResolvedThisTurn` (`45`), `Count$RememberedNumber` (`29`), `TriggeredCard$CastTotalManaSpent` (`13`). | `count_expr.cpp`, `count_expr.h`, `server_trigger_offers.cpp`, `effect_support.cpp` | Wait for `#675` (`count_expr.cpp`) |
| **4. `W15-TRIGGER-PHASE-AND-ALWAYS`** | **Pillar 07 + 01** | `trigger-param:Phase.ValidPlayer` (`86`), `trigger-param:Phase.Phase` (`59` — *Mana Drain*, *Carpet of Flowers*), `trigger-param:Phase.IsPresent`/`CheckSVar` (`140`), `trigger:Always` (`64`) (`414` touched, `186` sole). | `trigger_spec.cpp`, `trigger_mode.cpp`, `server_trigger_offers.cpp`, `server_game.cpp` | Wait for Row 3 (`server_trigger_offers.cpp`) |

---

### Track B — `Continuous` Combinator, `EffectStatic` Host & Durations (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **5. `W15-EFFECTSTATIC-MULTI-AND-REPL`** | **Pillar 03 (Refactor)** | Extend `DB$ Effect` (`effect_static`) to host replacement-only (`~343` links) and multi-static (`~60` links) effects, clearing `static:count` (`302` faces, #2 overall, w=22 in priority decks — *Inkshield*, *Intrepid Paleontologist*). | `effects/effect_static.h`, `effects/effect_static.cpp`, `effects/effect_static_handler.cpp`, `server_effect_statics.cpp` | **Immediate** (disjoint!) |
| **6. `W15-CONTINUOUS-COMBINATOR`** | **Pillar 03 (Refactor)** | Refactor `statics/continuous.cpp` into composable independent layer facets (`Pt`, `Keywords`, `Types`, `Abilities/Triggers`, `BlockCount`, `Control`) sharing one `Affected` + `StaticCondition` gate; add `zone:Continuous.AffectedZone.Hand` (**unblocks Lorehold**), `Continuous.Condition` + `AddTrigger` composition (**unblocks Mendicant Core** after `static-addtrigger-grant`), `Continuous.EffectZone` (`115`), `Continuous.RemoveCardTypes`/`RemoveCreatureTypes`. | `statics/continuous.cpp`, `ability_grant.cpp`, `server_keyword_statics.cpp`, `server_effect_statics.cpp` | Wait for `static-addtrigger-grant` & Row 5 (`server_effect_statics.cpp`) |
| **7. `W15-DURATIONS-AND-PUMP-ZONE`** | **Pillar 03** | Non-EOT durations (`UntilTheEndOfYourNextUntap`, `UntilUntaps`, `UntilHostLeavesPlayOrEOT`, `AsLongAsControl`) for `Pump`/`PumpAll` (`param:Pump.Duration` `107`), `PumpZone$` (`103`), and `AtEOT$` tail. | `effects/pump_arm.cpp`, `effects/debuff.cpp`, `server_card.h`, `server_game.cpp` | Wait for Rows 4 & 8 (`server_game.cpp`, `server_card.h`) |

---

### Track C — Unified Persistent Object Memory (`Remembered` / `ExiledWith` / `LKI`) (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **8. `W15-CARD-OBJECT-MEMORY-STORE`** | **Pillar 02 (Refactor)** | Unify `Server_Card`'s `imprintedCards` / `chosenCards` / `exiledWith` / `rememberedObjects` into one Principle-3-compliant object-link store (zone-reset + undo snapshot) and wire `DefinedResolver` + `Play` (`defined:Remembered` `59`, `ForgetOtherRemembered` w=19, `Play.nothing-remembered` `56`, `Play.Valid`). | `server_card.h`, `server_card.cpp`, `defined_resolver.cpp`, `effects/play_handler.cpp` | **Immediate** (`server_card.h` lane) |
| **9. `W15-REPL-AND-TRIGGER-REMEMBERED`** | **Pillar 02 + 07** | Wire `replacement:remembered` (`199`, #3 overall), `trigger:remembered` (`119`), and `delayed:RememberObjects.*` (`87` — *The Beamtown Bullies*, *Mana Drain* `RememberNumber`) onto the unified object-memory store. | `replacement_spec.cpp`, `trigger_spec.cpp`, `server_trigger_offers.cpp`, `effect_support.cpp` | Wait for Rows 4 & 8 |
| **10. `W15-REPL-UNTAP-PREVENT-MOVED`** | **Pillar 07** | Non-remembered replacement cluster: `replacement:Untap` (`51`), `replacement:prevent:ValidSource` (`52`), `replacement:Moved.Exile` / `ETBTapped` (`729` touched, `274` sole). | `replacement_spec.cpp`, `statics/untap_other.cpp`, `effects/tap_untap_handler.cpp`, `server_combat.cpp` | Wait for Row 9 (`replacement_spec.cpp`) |

---

### Track D — `ChangeZone` Unified Pipeline & Ojer Axonil (2 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **11. `W15-CHANGEZONE-SELF-AND-TRANSFORM`** | **Pillar 06 + 04** | Implicit `Defined$ Self` on non-targeted `ChangeZone` (largest share of `targets:none`, `390` faces, **#1 priority-deck blocker w=49**), plus `defined:ChangeZone.TriggeredCard` + `param:ChangeZone.Transformed` (**unblocks Ojer Axonil**) + `WithCounters` / `Origin.Battlefield`. | `effects/zone.cpp`, `effects/zone_handler.cpp`, `zone_move_spec.cpp`, `server_etb_counters.cpp` | Wait for parked Magar claim release (`effects/zone.cpp`) |
| **12. `W15-CHANGEZONE-HIDDEN-SEARCH-CONTROL`** | **Pillar 06** | Unified hidden-zone & control-move modifiers on `ChangeZone` / `ChangeZoneAll`: `ChangeType` (`173`, w=32), `Hidden` (`136`, w=21), `GainControl` (`109`, w=19 — *Breach the Multiverse*, *The Beamtown Bullies*), `DefinedPlayer` (`90`), `Mandatory` (`74`), `Origin.Exile` (`72`). | `effects/zone.cpp`, `effects/zone_handler.cpp`, `effects/zone_all.cpp`, `effects/zone_all_handler.cpp` | Wait for Row 11 (`effects/zone.cpp`) |

---

### Track E — Registry Hygiene, `PlayerSpec`/`TargetSpec`, Remaining 1-Blocker Commanders & De-Monolithing (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`09f9de5fc`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **13. `W15-TARGETS-PLAYERSPEC-REGISTRY-HYGIENE`** | **Pillar 04 (Hygiene)** | Expand `valid:Player` (`126`), `TgtZone$` (`100`), `targets:many` (`91`), and begin migrating the 8 non-`checkLinkParams` outlier specs onto `checkLinkParams` + `LinkGate` + `PlayerSpec`. | `target_spec.cpp`, `player_spec.cpp`, `valid_selector.cpp`, `effects/gain_control.cpp` | **Immediate** (disjoint!) |
| **14. `W15-STATICS-MANABURN-SUBABILITY-OPTCOST`** | **Pillar 08 + Cmdr** | Clear remaining 1-blocker seed commanders + statics: `static:ManaBurn` (**unblocks Yurlok**), `param:SubAbility` (**unblocks Magus Lucea Kane**), `static:OptionalCost` (`40`), `static:combat` (`40`). | `statics/alt_cost.cpp`, `statics/combat.cpp`, `effects/mana.cpp`, `server_mana.cpp` | **Immediate** (disjoint!) |
| **15. `W15-EXTRACT-BUILTIN-STEPS`** | **De-monolith (Optional)** | Behavior-neutral opportunistic extraction of inline `Step::Draw` / `Step::Mill` / `Step::Life` out of `server_card_effects.cpp` (`6,099` lines) into `game/effects/*_handler.cpp` to remove the single-PR serialization bottleneck. | `server_card_effects.cpp`, `effects/life_end_handler.cpp`, `effect_handler.cpp` | **Immediate** (when no other PR touches `server_card_effects.cpp`) |

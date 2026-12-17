# Wave 11 Plan (2026-12-08 — Post-`COV-REGEN11` High-Yield Expressions, Triggers, Continuous & `Still-Manual` Closures)

> **Status: Retired / Historical** — superseded by `[[wave15-plan]]` (pillar-first roadmap) and `[[Current-Priorities]]`.

Generated from `COV-REGEN11` (`PR #557`, `commander-rules` `f97208904`), `build/coverage-dump.tsv`, `deck-audit.md`, and `Still-Manual.md`.

**Updated Baseline (`COV-REGEN11`, `f97208904` vs `COV-REGEN10` `95d89260a`):**
- **Fully automated:** **22,529 / 35,471 (63.5%)** — **`+1,164` full faces** (`+3.3 pts` from `60.2%`)
- **Partly automated:** **2,715 (7.7%)** *(down from `2,970` / `8.4%`)*
- **Manual:** **10,227 (28.8%)** *(down from `11,136` / `31.4%`)*
- **Faces with anything automated:** **22,813 (64.3%)** (`+909` from `21,904`)
- **Abilities supported:** **23,950 / 36,850 (65.0%)** (`+1,179`) | **`SP$` spells:** **4,827 / 7,774 (62.1%)**
- **Sole-blocker vs multi-blocker:** `6,050` faces have 1 blocker; `6,892` have 2+ blockers.

---

## Wave 11 Sizing & Parallel Policy
- Every row below owns **`<= 4` non-test files** and 1 subsystem so 3–4 slices run in parallel with **0 collisions** (`pack-slice.py --prepare-worktree --row <N>`).
- **Serialize `count_expr.cpp` (`1`, `2`, `3`)**, **`statics/continuous.cpp` (`12`, `13`)**, and **`server_card_effects.cpp` (`2`, `10`)** — never launch two slices touching the same hot file concurrently.
- **Freeze mega-tests:** add tests only to focused `tests/movecard_tests/<topic>_test.cpp` or `tests/rules/*_test.cpp` (never `card_effects_test.cpp` or `card_script_test.cpp`).

---

## Wave 11 PR Backlog (17 Slices across 4 Tracks)

### Track 1 — Top Dynamic Expressions & Token/Pump Bundles (4 PRs)

| PR Slice | Combined? | Scope & Exact Blockers (`COV-REGEN11`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W11-EXPR-DEAL-DAMAGE`** | **Combined (3)** | `expr:DealDamage.NumDmg` (`66` sole / `166` all), `expr:DealDamage.DividedAsYouChoose` (`6` sole), `defined:DealDamage.TriggeredPlayer` + `NumDmg` (`14` exact-2) | `effects/deal_damage_arm.cpp`, `effects/each_damage.cpp`, `effects/each_damage_handler.cpp`, `count_expr.cpp` | **Immediate** (`count_expr.cpp` lane) |
| **2. `W11-EXPR-DRAW-AND-LIFE`** | **Combined (3)** | `expr:Draw.NumCards` (`39` sole / `105` all), `expr:GainLife.LifeAmount` (`32` sole), `expr:LoseLife.LifeAmount` (`20` sole) — **91 sole faces** | `effects/life_end.cpp`, `effects/life_end_handler.cpp`, `count_expr.cpp`, `server_card_effects.cpp` | Wait for Row 1 (`count_expr.cpp`) |
| **3. `W11-TOKEN-EXPR-AND-PUMP`** | **Combined (2)** | `expr:Token.TokenAmount` (`55` sole / `110` all), `token-param:PumpDuration` + `token-param:PumpKeywords` (`14` exact-2) | `token_effect.cpp`, `effects/fixed_tokens.cpp`, `effects/fixed_tokens_handler.cpp`, `count_expr.cpp` | Wait for Row 1/2 (`count_expr.cpp`) |
| **4. `W11-PUMP-DURATION-AND-HAND`** | **Combined (2)** | `param:Pump.Duration` (`26` sole / `121` all; `~95` Still-Manual faces), `choosecard:zone.Hand` + `Pump.Duration` + `PumpZone` (`11` exact-3) | `effects/debuff.cpp`, `effects/pump_arm.cpp`, `effects/debuff_handler.cpp` | **Immediate** (disjoint!) |

---

### Track 2 — Targeting, Untap & Trigger Engine Gaps (5 PRs)

| PR Slice | Combined? | Scope & Exact Blockers (`COV-REGEN11`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **5. `W11-TARGETS-MANY-AND-NONE`** | **Combined (3)** | `targets:many` (`36` sole), `targets:none` (`35` sole / `387` all), `param:AllValid` + `shape:noSubject` + `targets:none` (`14` exact-3) | `target_spec.cpp`, `valid_selector.cpp`, `effects/target_only.cpp`, `effects/target_only_handler.cpp` | **Immediate** (disjoint!) |
| **6. `W11-UNTAP-PARAMS-AND-CANTPREVENT`** | **Combined (2)** | `param:Untap.Amount` + `UntapType` + `UntapUpTo` (`12` exact-3), `static:mode.CantPreventDamage` (`7` sole) | `effects/tap_untap.cpp`, `effects/tap_untap_handler.cpp`, `effects/prevent_damage.cpp`, `statics/combat.cpp` | **Immediate** (disjoint!) |
| **7. `W11-TRIGGER-ABILITYCAST-EXPLOITED`** | **Combined (3)** | `trigger:AbilityCast` (`28` sole), `trigger:Exploited` (`23` sole), `trigger-param:Phase.CheckSVar` (`35` sole) — **86 sole faces** | `trigger_mode.cpp`, `triggers/phase.cpp`, `server_trigger_offers.cpp` | **Immediate** (disjoint!) |
| **8. `W11-TRIGGER-PHASE-ISPRESENT`** | **Combined (2)** | `trigger-param:Phase.IsPresent` + `PresentCompare` + `PresentZone`/`PresentPlayer` (`16` exact-3 / `127` all), `trigger:Always` (`42` sole) | `triggers/phase.cpp`, `triggers/event_params.h`, `server_turn_hooks.h`, `server_game.cpp` | Wait for Row 7 (`triggers/phase.cpp`) |
| **9. `W11-TRIGGER-COMMITCRIME-DAYTIME`** | **Combined (3)** | `trigger:CommitCrime` + `ActivationLimit` (`12` exact-2), `replacement:Moved.DoDay` + `trigger:DayTimeChanges` (`9` exact-2), `Emblem.YouCtrl` + `Card.YouCtrl` (`9` exact-2) | `trigger_spec.cpp`, `replacement_spec.cpp`, `server_game.cpp`, `server_sba.cpp` | Wait for Row 8 (`server_game.cpp`) |

---

### Track 3 — Continuous Statics, Zone Moves & APIs (5 PRs)

| PR Slice | Combined? | Scope & Exact Blockers (`COV-REGEN11`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **10. `W11-CHANGEZONE-MILL-PICK`** | **Separate** *(carries over Wave 10 row 14)* | `param:ChangeZone.ChangeType` + `Hidden` + `SelectPrompt` + `targets:none` + `Origin.Graveyard,Exile` (`19` exact-5 — *Barrowgoyf*, *Ainok Wayfarer*) | `zone_move_spec.cpp`, `effects/zone.cpp`, `effects/zone_handler.cpp`, `effect_support.cpp` | Wait for `#555` (`zone_handler.cpp`) |
| **11. `W11-CHANGEZONE-SHUFFLE-STACK`** | **Combined (3)** | `param:ChangeZoneAll.Shuffle` + `Destination.Library` (`13` exact-2), `defined:ChangeZone.Parent` + `Origin.Stack` (`13` exact-2 + `9` exact-3), `zone:ChangeZone.Origin.Stack` (`7` sole) | `effects/zone_all.cpp`, `effects/zone_all_handler.cpp`, `defined_resolver.cpp` | Wait for `#555` (`zone_all_handler.cpp`) |
| **12. `W11-CONT-UNTIL-HOST-LEAVES-COMBAT`** | **Combined (2)** | `duration:UntilHostLeavesPlayOrEOT` + `static:combat` (`15` exact-2) + `AssignNoCombatDamage` (`11` exact-2), `static-param:Continuous.CanBlockAmount` (`20` sole) | `statics/continuous.cpp`, `statics/combat.cpp`, `server_combat_restrictions.cpp`, `server_effect_statics.cpp` | Wait for Row 6 (`statics/combat.cpp`) |
| **13. `W11-CONT-REMOVE-TYPE-AND-SVAR`** | **Combined (2)** | `static-param:Continuous.CheckSVar` + `RemoveType` + `SVarCompare` (`15` exact-3), `static-param:Continuous.AddKeyword` + `AddAbility` (`12` exact-2) | `statics/continuous.cpp`, `static_condition.cpp`, `server_keyword_statics.cpp`, `server_granted_abilities.cpp` | Wait for Row 12 (`statics/continuous.cpp`) |
| **14. `W11-API-PERMANENT-CREATURE-EMPOWER`** | **Combined (3)** | `api:PermanentCreature` (`20` sole), `api:Empower` (`10` sole), `api:Earthbend` (`25` sole) — **55 sole faces** | `card_script.cpp`, `effect_handler.cpp`, `effects/animate.cpp`, `effects/animate_handler.cpp` | **Immediate** (disjoint!) |

---

### Track 4 — High-Impact `Still-Manual` Closures & Webatrice Parity (3 PRs)

| PR Slice | Combined? | Scope & Items Covered | Files Owned | Parallel Lane |
|---|---|---|---|---|
| **15. `W11-STILL-MANUAL-REVEAL-DIG`** | **Combined (3)** | `param:PeekAndReveal.RevealOptional` + `RevealValid` (`12` exact-2), `api:DigMultiple` (`6` sole), `Mode$ RevealYouChoose` private hand reveal parity (`~82` Still-Manual faces) | `effects/peek_reveal.cpp`, `effects/peek_reveal_handler.cpp`, `effects/dig_until_handler.cpp`, `effects/library_look_handler.cpp` | **Immediate** (disjoint!) |
| **16. `W11-STILL-MANUAL-MANA-RESTRICTED`** | **Combined (2)** | `AB$ Mana` `RestrictValid$` (`mana.restricted`, `~177` Still-Manual faces), `trigger-mana:effect` (*Kinnan*, `8` decks) | `mana_ability.cpp`, `server_mana.cpp`, `server_player.cpp` | **Immediate** (disjoint!) |
| **17. `W11-WEB-PARITY-AND-ISSUE-TRIAGE`** | **Webatrice** | Sync `vendor/cockatrice` after `#546`–`#557`, triage `webatrice#217`, `#133`, `#157`, UI polish | `apps/web/src/` (`DanFLewis/webatrice`) | **Immediate** (Antigravity / Webatrice lane) |

---

## Immediate Parallel Launch Lanes (Zero Collisions Right Now)
Up to **6 completely disjoint slices** can be launched immediately (`Rows 1, 4, 5, 6, 7, 14, 15, 16`):
- Lane A (`count_expr`): **Row 1 `W11-EXPR-DEAL-DAMAGE`** $\rightarrow$ Row 2 $\rightarrow$ Row 3
- Lane B (`pump`/`debuff`): **Row 4 `W11-PUMP-DURATION-AND-HAND`**
- Lane C (`targets`): **Row 5 `W11-TARGETS-MANY-AND-NONE`**
- Lane D (`tap_untap`/`combat`): **Row 6 `W11-UNTAP-PARAMS-AND-CANTPREVENT`** $\rightarrow$ Row 12 $\rightarrow$ Row 13
- Lane E (`triggers`): **Row 7 `W11-TRIGGER-ABILITYCAST-EXPLOITED`** $\rightarrow$ Row 8 $\rightarrow$ Row 9
- Lane F (`animate`/`reveal`/`mana`): **Row 14 `W11-API-PERMANENT-CREATURE-EMPOWER`**, **Row 15 `W11-STILL-MANUAL-REVEAL-DIG`**, **Row 16 `W11-STILL-MANUAL-MANA-RESTRICTED`**
- Lane G (after `#555` merges): **Row 10 `W11-CHANGEZONE-MILL-PICK`**, **Row 11 `W11-CHANGEZONE-SHUFFLE-STACK`**

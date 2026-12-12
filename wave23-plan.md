# Wave 23 Plan (Cast/Combat/Mana Staples, Counters, Remaining APIs, `Still-Manual` Closure & Web UX)

> **Projected Starting Baseline (Simulated post-Wave 22 from `4a120c029`):** `~28,313 / 35,471` faces full (**`~79.8%` MTG**), submitted decks **`90.0%`**, all 73 priority decks **`87.6%`**, `~6,304` real Commander-eligible blocked faces remaining.
> **Projected Wave 23 Yield (13 slices: 10 coverage + 2 `Still-Manual` + 1 Webatrice):** **`+383`** faces full $\rightarrow$ **`~28,696 / 35,471` (`80.9%` MTG)**, submitted decks **`91.7%`**, all 73 priority decks **`89.4%`**, `~5,921` real blocked remaining (`+4,051` net faces across Waves 19–23).
> **Refresh Gate:** Run `bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr` before launching Wave 23 to verify exact post-Wave-22 counts and open `Still-Manual.md` rows.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave23-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `server_mana.cpp`: **Row 1 $\rightarrow$ Row 3** (if Row 1 touches cost statics only, Row 3 owns `server_mana.cpp`)
  - `server_combat.cpp`: **Row 2 $\rightarrow$ Row 10**
  - `effects/counter_defined_handler.cpp`: **Row 4 $\rightarrow$ Row 8**
  - `effects/discard_unless_handler.cpp`: **Row 6 $\rightarrow$ Row 11**
  - `triggers/spell_cast.cpp`: **Row 7 $\rightarrow$ Row 11**
  - `valid_selector.cpp`: **Row 9 $\rightarrow$ Row 10**
  - Rows 1, 2, 3, 4, 5, 6, 7, 12 can start **in parallel** cleanly along disjoint lanes!
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp`.

---

## Wave 23 PR Backlog (13 Slices across 4 Tracks)

### Track 1 — Cast, Combat, Mana/Land & Counter Staples (5 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W23-STATICS-CAST-REDUCE-TAKENUMA-LOYALTY`** | **Priority Deck + Pillar 08** | Support `static:mode.CantBeCast` (`30`), `static:mode.ReduceCost`, `static:ReduceCost:amount:X`, `static:ReduceCost:cond:Relative`, `param:ReduceCost` (*Takenuma, Abandoned Mire*), `static:mode.CantRegenerate`, `static:mode.CantBeActivated`, `static:NumLoyaltyAct` (*Oath of Teferi*), `static:Activations` (*Birgi*), `static:flash` (*Winding Canyons*) (**`+77` full / `136` touched**). | `statics/cast_restrict.cpp`, `statics/cost_mod.cpp`, `cost_modifier.cpp`, `server_cast_restrictions.cpp` | **Immediate** (disjoint!) |
| **2. `W23-STATICS-COMBAT-ATTACKRESTRICT-TAPPOWER`** | **Priority Deck + Pillar 08** | Support `static:combat` (`39`), `static:CantAttack`, `static:AttackRestrict` (*Crawlspace*, *Silent Arbiter*), `static:IgnoreLandWalk` (`10` sole), `static:TapPowerValue` (`10` sole), `trigger-param:Attacks.Attacked` (**`+46` full / `96` touched**). | `statics/combat.cpp`, `server_combat_restrictions.cpp`, `server_combat.cpp`, `optional_attack_cost.cpp` | **Immediate** (`server_combat.cpp` lane) |
| **3. `W23-MANA-CONVERT-NYKTHOS-WARROOM-EXERT`** | **Priority Deck + Pillar 05/08** | Support `static:ManaConvert` (*Agatha's Soul Cauldron*, *Chromatic Orrery*), `param:Mana.ValidTgts` (*Jeska's Will*), `expr:Mana.Amount`, `mana-produced:Chosen` (*Nykthos, Shrine to Nyx*), `param:Draw.ActivationGameTypes` (*War Room*), `mana-cost:Exert<1/CARDNAME/this land>` (*Arena of Glory*), `mana-x:1 B` (**`+31` full / `40` touched**). | `mana_ability.cpp`, `effects/mana.cpp`, `effects/mana_handler.cpp`, `server_mana.cpp` | **Immediate** (disjoint!) |
| **4. `W23-COUNTERS-OZOLITH-MOVE-MULTIPLY-ADDORREM`** | **Priority Deck + Pillar 08/09** | Support `targets:MoveCounter`, `counter:MoveCounter.type`, `expr:MoveCounter.CounterNum` (*The Ozolith*, *Resourceful Defense*, *Nesting Grounds*), `defined:MultiplyCounter.Valid Creature.YouCtrl` (*Kalonian Hydra*, *Bristly Bill*), `api:AddOrRemoveCounter`, `trigger-param:CounterAddedOnce.ValidSource`, `param:ChangeZone.WithCountersType`, `param:ChangeZone.WithCountersAmount` (**`+36` full / `53` touched**). | `effects/multiply_counter_handler.cpp`, `effects/counter_defined_handler.cpp`, `triggers/counter_added_once.cpp`, `server_etb_counters.cpp` | **Immediate** (`effects/counter_defined_handler.cpp` lane) |
| **5. `W23-TAP-ANYNUMBER-EXPLORE-PAWPRINT`** | **Priority Deck + Pillar 04/08** | Support `param:Tap.AnyNumber`, `param:Tap.CardChoices`, `param:Tap.ChoiceAmount`, `param:Explore.ValidTgts`, `targets:Explore`, `param:Charm.Pawprint` (*Season of Loss*), `param:ChangeZone.TargetsWithDifferentCMC` (*Agadeem's Awakening*) (**`+20` full / `25` touched**). | `effects/tap_untap.cpp`, `effects/tap_untap_handler.cpp`, `effects/explore_handler.cpp`, `effects/charm_memory_handler.cpp` | **Immediate** (disjoint!) |

---

### Track 2 — Defined Cleanup, GenericChoice/ExtraTurn, Remaining APIs & Tribes (5 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **6. `W23-DEFINED-REM-DISCARD-PREVENT-DESTROY`** | **Pillar 02 + 04** | Support `defined:Draw.Remembered` (*Arcane Denial*), `defined:Discard.Targeted` (*Archon of Cruelty*), `defined:PreventDamage`, `defined:SacrificeAll.Remembered`, `param:Destroy.RememberDestroyed`, `param:Discard.RememberDiscardingPlayers` (*Professor Onyx*) (**`+28` full / `59` touched**). | `defined_spec.cpp`, `defined_resolver.cpp`, `effects/prevent_damage_handler.cpp`, `effects/discard_unless_handler.cpp` | **Immediate** (`effects/discard_unless_handler.cpp` lane) |
| **7. `W23-GENERICCHOICE-FALLBACK-TURN-PHASE-SINGLE`** | **Pillar 07 + 08** | Support `param:GenericChoice.FallbackAbility`, `param:GenericChoice.TempRemember`, `unless:payer:Remembered`, `param:AddTurn.ExtraTurnDelayedTrigger`, `param:AddTurn.ExtraTurnDelayedTriggerExecute`, `param:AddPhase.ConditionPhases`, `valid:attackedThisTurn`, `trigger-param:SpellCast.IsSingleTarget` (**`+29` full / `70` touched**). | `effects/choose_handler.cpp`, `effects/extra_turn_handler.cpp`, `effects/add_phase_handler.cpp`, `triggers/spell_cast.cpp` | **Immediate** (`triggers/spell_cast.cpp` lane) |
| **8. `W23-API-STORESVAR-BOOKKEEPING-RADIATION-SKIP`** | **Pillar 09** | Support `api:StoreSVar` (`38`), `api:Bookkeeping` (`48`), `api:Nothing` (`18`), `api:Radiation` (`16`), `api:RemoveCounterAll` (`16`), `api:SkipPhase` (`16`), `api:VillainousChoice` (`11`) (**`+65` full / `155` touched**). | `effect_registry.cpp`, `script_support.cpp`, `effects/counter_defined_handler.cpp`, `server_card_effects.cpp` | Wait for Row 4 (`effects/counter_defined_handler.cpp`) |
| **9. `W23-COUNTS-TEAMWORK-TRIGCOUNT-NOTCHOSENTYPE`** | **Pillar 04 + 05** | Support `count:Teamwork` (`7` sole), `count:TriggerCount` (`5` sole), `count:TriggerRememberAmount`, `valid:IsNotChosenType` (*Raise the Palisade*) (**`+17` full / `32` touched**). | `count_expr.cpp`, `valid_selector.cpp`, `server_rules_support.cpp` | **Immediate** (`valid_selector.cpp` lane) |
| **10. `W23-VALID-TRIBES-REBEL-MERCENARY-BANDING`** | **Pillar 04 + 08** | Support `valid:Mercenary` (`11` sole), `valid:Rebel` (`10` sole), `pump-param:KW.Banding`, `keyword:Bands with other` (**`+34` full / `39` touched**). | `valid_selector.cpp`, `keyword_grant.cpp`, `server_combat.cpp` | Wait for Rows 2 & 9 (`server_combat.cpp`, `valid_selector.cpp`) |

---

### Track 3 — `Still-Manual` Gameplay Closure (2 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **11. `W23-STILLMANUAL-MADNESS-AND-EXILE-CAST-TRIGGERS`** | **`Still-Manual` Closure** | Close longstanding `Still-Manual.md` gameplay gaps: Madness discard-as-cost / cycling / multiple madness cards in one discard + firing `SpellCast` triggers when casting from exile (Cascade, Discover, Adventure, Madness). | `effects/discard_unless_handler.cpp`, `triggers/spell_cast.cpp`, `server_trigger_offers.cpp`, `server_player.cpp` | Wait for Rows 6 & 7 (`effects/discard_unless_handler.cpp`, `triggers/spell_cast.cpp`) |
| **12. `W23-STILLMANUAL-FORETELL-AND-COPY-ETB`** | **`Still-Manual` Closure** | Close `Still-Manual.md` Foretell (`Foretold` / `ForetellAnyTurn` / `Mode$ Foretell` / `MayPlay Foretold`) + Enters-as-a-copy `ChoiceZone` / graveyard copies / `NonLegendary` / `NewName` exceptions. | `server_enter_copy.cpp`, `copy_spec.cpp`, `server_play_permissions.cpp`, `trigger_mode.cpp` | **Immediate** (disjoint!) |

---

### Track 4 — Multi-Wave Webatrice UX & Protocol Parity (1 PR, Sibling Repo `webatrice`)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **13. `W23-WEB-MULTI-WAVE-UX-AND-CREW-CONVOKE`** | **Webatrice UI + `Still-Manual`** | Webatrice UX/protocol parity for Wave 20–23 interactive prompts (`DividedAsYouChoose` damage allocator, `ChooseSource`, `ChooseNumber`, `VillainousChoice`, `MoveCounter` two-target picker, `Pawprint` modal cost) + `Still-Manual` Crew X / face-down Convoke UI. | `webatrice` (`ChoiceDialogs`, `DamageDivideDialog`, `TargetPicker`, proto sync) | Wait for Wave 20–22 server proto merges (Webatrice repo) |

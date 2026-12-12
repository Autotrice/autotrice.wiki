# Wave 21 Plan (Generic `Continuous` Grants, `targets:none` Cleanup, `ChangeZone` Sweep & Cross-Trigger Middleware)

> **Projected Starting Baseline (Simulated post-Wave 20 from `4a120c029`):** `~26,426 / 35,471` faces full (**`~74.5%` MTG**), submitted decks **`85.6%`**, all 73 priority decks **`84.2%`**, `~8,191` real Commander-eligible blocked faces remaining, **`65 / 65` priority commanders full**.
> **Projected Wave 21 Yield (16 slices):** **`+1,056`** faces full $\rightarrow$ **`~27,482 / 35,471` (`77.5%` MTG)**, submitted decks **`87.8%`**, all 73 priority decks **`86.1%`**, `~7,135` real blocked remaining.
> **Refresh Gate:** Run `bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr` before launching Wave 21 to verify exact post-Wave-20 counts.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave21-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `statics/continuous.cpp`: **Row 1 $\rightarrow$ Row 2 $\rightarrow$ Row 3 $\rightarrow$ Row 4 $\rightarrow$ Row 5 $\rightarrow$ Row 6**
  - `server_effect_statics.cpp`: **Row 1 $\rightarrow$ Row 2 $\rightarrow$ Row 5**
  - `server_pt_statics.cpp`: **Row 2 $\rightarrow$ Row 3**
  - `server_keyword_statics.cpp`: **Row 4 $\rightarrow$ Row 6**
  - `script_support.cpp`: **Row 7 $\rightarrow$ Row 8 $\rightarrow$ Row 15**
  - `target_spec.cpp`: **Row 7 $\rightarrow$ Row 8 $\rightarrow$ Row 16**
  - `effects/zone.cpp` / `effects/zone_handler.cpp`: **Row 9 $\rightarrow$ Row 10 $\rightarrow$ Row 11**
  - `server_combat.cpp`: **Row 10 $\rightarrow$ Row 14**
  - `keyword_grant.cpp`: **Row 6 $\rightarrow$ Row 14**
  - `trigger_spec.cpp` / `server_trigger_offers.cpp`: **Row 12 $\rightarrow$ Row 13**
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp`.

---

## Wave 21 PR Backlog (16 Slices across 4 Tracks)

### Track 1 — Generic `Continuous` Statics, Type-Changing & Keyword Grants (6 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W21-CONT-ADDABILITY-GENERIC`** | **Collapsed Giant + Pillar 03** | Route `static-param:Continuous.AddAbility.DealDamage` / `Continuous.AddAbility.Pump` / `Continuous.AddAbility.Draw` generically via `checkSupport` (`31` APIs collapsed / `104` faces) + `static-param:Continuous.GainsAbilitiesOf` + `static-param:Continuous.GainsAbilitiesOfZones` + `static-param:Continuous.Goad` (**`+84` full / `143` touched**). | `statics/continuous.cpp`, `ability_grant.cpp`, `server_granted_abilities.cpp`, `server_effect_statics.cpp` | **Immediate** (`statics/continuous.cpp` lane) |
| **2. `W21-CONT-CHECKSVAR-REMOVETYPES`** | **Pillar 01 + 03** | Support `static-param:Continuous.CheckSVar` (`61`) + `static-param:Continuous.SVarCompare` (`54`) + `static-param:Continuous.IsPresent` (`56`) + `static-param:Continuous.RemoveType` + `static-param:Continuous.RemoveCreatureTypes` + `static-param:Continuous.RemoveCardTypes` (*Theros Gods*, *Amphibian Downpour*, *Darksteel Mutation*; **`+35` full / `159` touched**). | `statics/continuous.cpp`, `static_condition.cpp`, `server_pt_statics.cpp`, `server_effect_statics.cpp` | Wait for Row 1 (`statics/continuous.cpp`) |
| **3. `W21-CONT-SETPOWER-TOUGH-COLOR`** | **Pillar 03** | Support `static-param:Continuous.SetPower` (`61`) + `static-param:Continuous.SetToughness` (`61`) + `static-param:Continuous.SetColor` (`55`) + `static-param:Continuous.CharacteristicDefining` (`6` exact-2) (**`+35` full / `112` touched**). | `statics/continuous.cpp`, `pt_static.cpp`, `server_pt_statics.cpp`, `server_rules_support.cpp` | Wait for Row 2 (`statics/continuous.cpp`) |
| **4. `W21-CONT-EFFZONE-AFFDEF-REMOVEALL`** | **Pillar 03** | Support `static-param:Continuous.EffectZone` (`47`) + `param:EffectZone` + `static-param:Continuous.AffectedDefined` (`50`) + `static-param:Continuous.AddHiddenKeyword` (`10` sole) + `static-param:Continuous.RemoveAllAbilities` + `param:RemoveAllAbilities` + `static-param:Continuous.CantHaveKeyword` + `static-param:Continuous.RemoveKeyword` (**`+110` full / `207` touched**). | `statics/continuous.cpp`, `effects/animate_handler.cpp`, `server_granted_abilities.cpp`, `server_keyword_statics.cpp` | Wait for Row 3 (`statics/continuous.cpp`) |
| **5. `W21-CONT-MODE-FORGET-GRANTS`** | **Pillar 03** | Support non-standard `static:mode.Continuous` (`22` sole / `104` total) + `param:Effect.ForgetOnCast` + `param:Effect.ForgetCounter` + `grants:staticAbilities` (`13` sole / `68` total) (**`+52` full / `158` touched**). | `statics/continuous.cpp`, `effects/effect_static.cpp`, `effects/effect_static_handler.cpp`, `server_effect_statics.cpp` | Wait for Row 4 (`statics/continuous.cpp`) |
| **6. `W21-CONT-ADDKW-PROT-PARAMKW`** | **Collapsed Giant + Pillar 03/08** | Support `static-param:Continuous.AddKeyword` (`148`) paired with generic `keyword:Protection:Card.ChosenColor` / `keyword:Protection` (*Akroma's Memorial*, *Serra's Emissary*), `keyword:Afterlife:1`, `keyword:Annihilator:2`, `keyword:Ward:PayLife`, `keyword:Landwalk:Swamp`, `keyword:Flanking`, `pump-param:KW.Afterlife:1`, `pump-param:KW.Firebending:4`, `pump-param:KW.Protection:Creature` (**`+101` full / `183` touched**). | `statics/continuous.cpp`, `keyword_grant.cpp`, `protection_spec.cpp`, `server_keyword_statics.cpp` | Wait for Row 5 (`statics/continuous.cpp`) |

---

### Track 2 — `targets:none` Cleanup (2 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **7. `W21-TARGETS-NONE-CTR-ALLVALID`** | **Pillar 04** | Clear `param:Counter.Defined` + `targets:Counter.TargetType.` + `targets:Counter.TargetType.Activated` + `targets:Counter.TargetType.Spell` (`19` exact-3 + `8` sole) + `param:AllValid` + `shape:noSubject` + `shape:playerTargetWithoutCard` (`+8` immediate / `118` touched, prereq for Row 8). | `script_support.cpp`, `target_spec.cpp`, `effects/counter_pick.cpp`, `effects/counter_pick_handler.cpp` | **Immediate** (`script_support.cpp` lane) |
| **8. `W21-TARGETS-NONE-MOVES-PUMP`** | **Pillar 04** | Clear remaining `targets:none` across untargeted `Defined$`/self/implicit-subject `Pump`, `ChangeZone`, `Destroy`, `DealDamage`, `PutCounter` (**`+97` full / `317` touched**). | `script_support.cpp`, `target_spec.cpp`, `defined_resolver.cpp`, `server_card_effects.cpp` | Wait for Row 7 (`script_support.cpp`, `target_spec.cpp`) |

---

### Track 3 — `ChangeZone` / `ChangeZoneAll` Full Sweep (3 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **9. `W21-CZ-CHOOSER-HIDDEN-TYPE`** | **Pillar 06** | Support `param:ChangeZone.Chooser` (`79`) + `param:ChangeZone.DefinedPlayer` (`58`) + `param:ChangeZone.Hidden` (`83`) + `param:ChangeZone.ChangeType` (`119`) + `param:ChangeZone.Mandatory` + `param:ChangeZone.GainControl` + `defined:ChangeZone.TopOfLibrary` (*Command Beacon*, *Nicol Bolas*, *Aminatou's Augury*; **`+30` immediate / `252` touched**). | `zone_move_spec.cpp`, `effects/zone.cpp`, `effects/zone_handler.cpp`, `effects/library_search_handler.cpp` | **Immediate** (`effects/zone.cpp` lane) |
| **10. `W21-CZ-ATK-SHUFFLE-REM-ATTACH`** | **Pillar 06** | Support `param:ChangeZone.Attacking` (`11` sole) + cross-API `param:ChangeZone.Shuffle` / `param:ChangeZoneAll.Shuffle` / `param:Manifest.Shuffle` + `param:ChangeZone.RememberChanged` + `param:ChangeZone.ForgetChanged` + `param:ChangeZone.AttachedTo` (**`+59` full / `130` touched**). | `effects/zone.cpp`, `effects/zone_handler.cpp`, `server_combat.cpp`, `effects/attach_handler.cpp` | Wait for Row 9 (`effects/zone.cpp`) |
| **11. `W21-CZ-ALL-ORIGINS-AND-CZALL`** | **Pillar 06** | Support `zone:ChangeZone.Origin.Library` / `Origin.Exile` / `Origin.Command` / `Origin.Hand` / `Origin.Graveyard` + `zone:ChangeZone.Destination.Battlefield` + `zone:ChangeZone.ChangeNum` + `zone:ChangeZoneAll.Origin.Library` + `zone:ChangeZoneAll.Destination.Library` + `param:ChangeZoneAll.LibraryPosition` (*Kastral*, *Endless Detour*; **`+80` full / `345` touched**). | `effects/zone.cpp`, `effects/zone_handler.cpp`, `effects/zone_all.cpp`, `effects/zone_all_handler.cpp` | Wait for Row 10 (`effects/zone.cpp`) |

---

### Track 4 — Cross-Trigger Middleware, `Panharmonicon`, Combat Pump & Counts (5 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **12. `W21-TRIG-XTRIG-CHECKSVAR-ISPRESENT`** | **Collapsed Giant + Pillar 01/07** | Universal trigger condition middleware across all modes: `trigger-param:Phase.CheckSVar`, `trigger-param:ChangesZone.CheckSVar`, `trigger-param:Phase.IsPresent`, `trigger-param:Phase.ValidPlayer`, `trigger-param:Phase.Phase`, `trigger-param:Phase.PresentCompare`, `trigger-param:Phase.PresentZone` (**`+103` full / `226` touched**). | `triggers/phase.cpp`, `triggers/changes_zone.cpp`, `trigger_spec.cpp`, `server_trigger_offers.cpp` | **Immediate** (`trigger_spec.cpp` lane) |
| **13. `W21-PANHARM-MUTATES-ATTACHED-CTR`** | **Pillar 07** | Support `static:Panharmonicon` (*Gandalf the White*, *Echoes of Eternity*, *Felix Five-Boots*), `trigger:Mutates` (`32` sole), `trigger:Attached` (`10` sole), `trigger:CounterRemoved` (`9` sole), `trigger:DamageAll` (`9` sole), `trigger:TurnBegin` (**`+72` full / `87` touched**). | `panharmonicon_static.cpp`, `trigger_mode.cpp`, `trigger_spec.cpp`, `server_trigger_offers.cpp` | Wait for Row 12 (`trigger_spec.cpp`, `server_trigger_offers.cpp`) |
| **14. `W21-PUMP-HIDDEN-COMBAT-AND-LANDWALK`** | **Pillar 08** | Support `pump-param:KW.HIDDEN` must-be-blocked (`12`), lure-all (`11`), can't-attack-or-block (`7`), prevent-all-damage (`6`) + `pump-param:KW.Landwalk:Forest` (`25+` sole) (**`+64` full / `76` touched**). | `keyword_grant.cpp`, `effects/pump_arm.cpp`, `server_combat_restrictions.cpp`, `server_combat.cpp` | Wait for Rows 6 & 10 (`keyword_grant.cpp`, `server_combat.cpp`) |
| **15. `W21-EXPR-COUNTS-PHASES-PEEK`** | **Priority Deck + Pillar 05** | Support `expr:Scry.ScryNum`, `expr:Amass.Num`, `expr:Dig.DigNum`, `expr:CopyPermanent.NumCopies`, `expr:Mill.NumCards`, `expr:Phases.TargetMax` (*Clever Concealment*, *Galadriel's Dismissal*), `expr:PeekAndReveal.PeekAmount`, `count:TriggeredCard$CastTotalManaSpent`, `count:Exiled`, `count:TriggeredTarget`, `count:ManaPool:All` (**`+89` full / `125` touched**). | `count_expr.cpp`, `script_support.cpp`, `effects/phases_handler.cpp`, `effects/copy_permanent_handler.cpp` | Wait for Row 8 (`script_support.cpp`) |
| **16. `W21-VALID-PLAYER-EMBLEM-KICKED`** | **Pillar 04** | Support `valid:Player` (`119`), `valid:Emblem` (`63`), `trigger-valid:Card.Self+kicked 1`, `trigger-valid:Card.Self+kicked 2` (**`+37` full / `185` touched**). | `valid_selector.cpp`, `target_spec.cpp`, `card_script.cpp`, `server_rules_support.cpp` | Wait for Row 8 (`target_spec.cpp`) |

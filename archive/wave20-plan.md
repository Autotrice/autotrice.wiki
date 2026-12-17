# Wave 20 Plan (Commander 100% Closure, `Prepared`, Hidden Selector/Middleware Giants & Quick-Win Pillars)

> **Projected Starting Baseline (Simulated post-Wave 19 from `4a120c029`):** `~25,284 / 35,471` faces full (**`~71.3%`**), submitted decks **`83.2%`**, all 73 priority decks **`81.9%`**, `~9,333` real Commander-eligible blocked faces remaining, `61 / 65` priority commanders full.
> **Projected Wave 20 Yield (16 slices):** **`+1,142`** faces full $\rightarrow$ **`~26,426 / 35,471` (`74.5%` MTG)**, submitted decks **`85.6%`**, all 73 priority decks **`84.2%`**, **`65 / 65` (100%) priority commanders full!**
> **Refresh Gate:** Run `bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr` before launching Wave 20 to verify exact post-Wave-19 counts and commander status.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave20-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `script_support.cpp`: **Row 1 $\rightarrow$ Row 6 $\rightarrow$ Row 10 $\rightarrow$ Row 11 $\rightarrow$ Row 12 $\rightarrow$ Row 13**
  - `statics/continuous.cpp` & `server_keyword_statics.cpp`: **Row 2 $\rightarrow$ Row 3**
  - `valid_selector.cpp`: **Row 5 $\rightarrow$ Row 6 $\rightarrow$ Row 7 $\rightarrow$ Row 8**
  - `server_rules_support.cpp`: **Row 6 $\rightarrow$ Row 7 $\rightarrow$ Row 8**
  - `server_abilities.cpp`: **Row 1 $\rightarrow$ Row 13**
  - `server_mana.cpp`: **Row 4 $\rightarrow$ Row 14**
  - `server_card_effects.cpp`: **Row 9 $\rightarrow$ Row 10 $\rightarrow$ Row 11**
  - `effects/zone_handler.cpp`: **Row 5 $\rightarrow$ Row 12 $\rightarrow$ Row 13**
  - `flow_spec.cpp`: **Row 10 $\rightarrow$ Row 12**
  - `effects/effect_static_handler.cpp` / `effects/choose_handler.cpp`: **Row 13 $\rightarrow$ Row 15** (note Row 9 owns `effects/effect_static.cpp`)
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp` (only update existing broken expectations in `card_script_test.cpp` when automating a previously-manual form).
- **Still-Manual closures:** Check `manual-gap.sh --find` and close resolved open rows via `manual-gap.sh --done` or `finish-slice.sh --close-gap`.

---

## Wave 20 PR Backlog (16 Slices across 4 Tracks)

### Track 1 — Commander 100% Closure & Prepared Player Report (5 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W20-PREPARED-MECHANIC-RULES`** | **Player Report (`#639`, `#638`) + Pillar 09** | Support `attribute:Prepared` (`25` sole / `39` total) + `trigger-valid:Card.prepared` (**`+26` full / `39` touched** — Prepared card attribute, prepared-state tracking on `Server_Card`, cast-prepared activation, undo & zone-change reset). | `card_script.cpp`, `script_support.cpp`, `server_card.h`, `server_abilities.cpp` | **Immediate** (`script_support.cpp` lane) |
| **2. `W20-CMDR-LOREHOLD-CONT-AFFECTEDZONE`** | **Cmdr Unblock + Pillar 03** | Support `zone:Continuous.AffectedZone.Hand` (`12` sole) + `zone:Continuous.AffectedZone.Graveyard` (`13` sole / `33` total) + `zone:Continuous.AffectedZone.All` (`8` sole) — **unblocks *Lorehold, the Historian*** (**`+33` full / `67` touched**). | `statics/continuous.cpp`, `server_effect_statics.cpp`, `server_play_permissions.cpp`, `server_keyword_statics.cpp` | **Immediate** (`statics/continuous.cpp` lane) |
| **3. `W20-CMDR-MENDICANT-CONT-CONDITION`** | **Cmdr Unblock + Pillar 01/03** | Support `static-param:Continuous.Condition` (`17` sole / `80` total) + `param:Condition` (`8` exact-2) — **unblocks *Mendicant Core, Guidelight*** after W19 Row 12 (**`+28` full / `81` touched**). | `statics/continuous.cpp`, `static_condition.cpp`, `server_pt_statics.cpp`, `server_keyword_statics.cpp` | Wait for Row 2 (`statics/continuous.cpp`) |
| **4. `W20-CMDR-YURLOK-MANABURN-OPTCOST`** | **Cmdr Unblock + Pillar 08** | Implement `static:ManaBurn` (**unblocks *Yurlok of Scorch Thrash***) + `static:OptionalCost` (`7` sole / `40` total) + `count:OptionalGenericCostPaid` (**`+13` full / `41` touched**; closes `Still-Manual` optional pay-life cost). | `cost_modifier.cpp`, `cost_payment.cpp`, `server_mana.cpp`, `server_game.cpp` | **Immediate** (disjoint!) |
| **5. `W20-CMDR-YARUS-FACEDOWN-TURNUP`** | **Cmdr Unblock + Pillar 04/06/07** | Support `mode:TurnFaceUp` + `trigger-valid:Creature.faceDown+YouCtrl` + `valid:Permanent` (`11` sole / `22` total) + `param:ChangeZone.ConditionDefined` — **unblocks *Yarus, Roar of the Old Gods* $\rightarrow$ `65 / 65` (100%) priority commanders full!** (**`+16` full / `72` touched**). | `triggers/turn_face_up.cpp`, `valid_selector.cpp`, `server_morph.cpp`, `effects/zone_handler.cpp` | **Immediate** (`valid_selector.cpp` lane) |

---

### Track 2 — Collapsed `valid_selector.cpp` & `defined_resolver.cpp` Giants (4 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **6. `W20-VALID-NAMED-AND-NEGATION`** | **Collapsed Giant + Pillar 04** | Collapse `valid:named` (`119` raw tags / `113` faces / `86` sole!), generic `valid:!` negation wrapper (`47` raw tags / `104` faces), `valid:Spacecraft`, `valid:hasKeywordFlash` (*Waterlogged Teachings*), and `valid:Outlaw` (**`+157` full / `231` touched**). | `valid_selector.cpp`, `server_rules_support.cpp`, `script_support.cpp` | Wait for Rows 1 & 5 (`script_support.cpp`, `valid_selector.cpp`) |
| **7. `W20-VALID-STATCMP-SHARES-CTRL`** | **Collapsed Giant + Pillar 04** | Generic stat comparisons `valid:cmcEQX` / `valid:cmcLEX` / `powerEQChosen` / `toughnessEQChosen` (*Talion*, *Pollywog Prodigy*), `valid:sharesNameWith` / `sharesCreatureTypeWith` / `doesNotShareNameWith` (*Guardian Project*), `valid:ControlledBy` expressions, `valid:ChosenModeDragons` / `ChosenModeKhans` (*Windcrag Siege*), `valid:wasCastFromGraveyard`, `valid:sameName`, `valid:NotDefinedTargeted`, `valid:Targeted` (**`+201` full / `412` touched**!). | `valid_selector.cpp`, `trigger_spec.cpp`, `server_rules_support.cpp` | Wait for Row 6 (`valid_selector.cpp`, `server_rules_support.cpp`) |
| **8. `W20-VALID-SOULBOND-BLOCKING`** | **Pillar 04** | Support `valid:Paired` + `valid:PairedWith` (`19` exact-2) + `valid:blockingTriggeredAttacker` (`12` sole) + `valid:blockingSource` (`11` sole / `25` total) + `valid:blockedBySource` + `valid:blocked` (**`+60` full / `76` touched**). | `valid_selector.cpp`, `server_rules_support.cpp`, `server_combat.cpp`, `server_card.h` | Wait for Rows 1 & 7 (`valid_selector.cpp`, `server_card.h`) |
| **9. `W20-DEFINED-LKI-PARENT-REM-SRC`** | **Collapsed Giant + Pillar 02** | Cross-API `defined:Pump.TriggeredBlockerLKICopy` / `Destroy.TriggeredBlockerLKICopy` (`42` faces), `defined:Sacrifice.TriggeredSourceController`, `defined:PutCounter.TriggeredSources`, `defined:Draw.Targeted`, `defined:ParentTarget` (`15` sole), `defined:Sacrificed` (`10` sole), `param:Effect.RememberObjects.ParentTarget`, `defined:Discard.NonRememberedController` (*Plaguecrafter*), `defined:LoseLife.Opponent.!IsRemembered` (*Professor Onyx*), `defined:MoveCounter.Source.ParentTarget` (**`+70` full / `172` touched**). | `defined_spec.cpp`, `defined_resolver.cpp`, `effects/effect_static.cpp`, `server_card_effects.cpp` | **Immediate** (`server_card_effects.cpp` lane) |

---

### Track 3 — Chain Middleware, Universal Cross-API Params, Triggers & Empower (6 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **10. `W20-CHAIN-COND-AFTER-EFFECT`** | **Pillar 01/02 (Middleware)** | Defer `ConditionCheckSVar$` / `SetState` / `Branch` condition evaluation in `checkChain` until runtime step execution (`condition:after-changezone`, `condition:after-putcounter`, `condition:after-dealdamage`, `branch:after-putcounter`; **`+111` full / `220` touched**). | `script_support.cpp`, `flow_spec.cpp`, `server_card_effects.cpp`, `effect_support.cpp` | Wait for Rows 6 & 9 (`script_support.cpp`, `server_card_effects.cpp`) |
| **11. `W20-CHAIN-PROMPT-AFTER-EFFECT`** | **Pillar 04/06 (Middleware)** | Defer hand/board pick prompts (`Discard` / `Sacrifice`) to post-step runtime state (`prompt:after-changezone`, `prompt:after-sacrifice`, `prompt:after-discard`, `prompt:after-token`, `prompt:after-dealdamage`, `prompt:after-destroy`; **`+77` full / `123` touched**). | `script_support.cpp`, `server_card_effects.cpp`, `effects/discard_unless_handler.cpp`, `effects/discard_sacrifice_arm.cpp` | Wait for Row 10 (`script_support.cpp`, `server_card_effects.cpp`) |
| **12. `W20-XAPI-COND-CHECKSVAR-MIDDLEWARE`** | **Collapsed Giant + Pillar 01** | Universal cross-API condition middleware across 42 APIs: `param:ChangeZone.ConditionCheckSVar`, `param:ChangeZone.ConditionCompare`, `param:ChangeZone.ConditionPresent`, `param:ChangeZone.CheckSVar`, `param:ChangeZone.SVarCompare`, `param:ConditionCheckSVar` (*Gemstone Caverns*), `param:ConditionSVarCompare`, `param:Branch.BranchConditionSVar` (**`+150` full / `364` touched**). | `script_support.cpp`, `flow_spec.cpp`, `count_expr.cpp`, `effects/zone_handler.cpp` | Wait for Rows 5, 10 & 11 (`script_support.cpp`, `flow_spec.cpp`, `effects/zone_handler.cpp`) |
| **13. `W20-XAPI-ACTIVATOR-ATRANDOM-TFP`** | **Collapsed Giant + Pillar 04/08** | Universal cross-API `param:Pump.Activator` / `Activator` (`16` APIs), shared `param:ChangeZone.AtRandom` (`3` APIs), `param:ChangeZone.TargetsForEachPlayer` (`9` APIs — *Grasp of Fate*, *Bronzebeak Foragers*), `param:ChangeZone.TargetsWithDefinedController` (**`+87` full / `188` touched**). | `script_support.cpp`, `server_abilities.cpp`, `effects/zone_handler.cpp`, `effects/choose_handler.cpp` | Wait for Row 12 (`script_support.cpp`, `effects/zone_handler.cpp`) |
| **14. `W20-TRIGGERS-CRIME-EXPEND-UNLOCK-TOKEN`** | **Priority Deck + Pillar 07** | Implement `trigger:CommitCrime` (`19` sole), `trigger:ManaExpend` (`12` sole), `trigger:FullyUnlock` (`12` sole), `trigger:TokenCreated` (*Mirkwood Bats*), `trigger:TokenCreatedOnce` (*Staff of the Storyteller*), `trigger-valid:ValidSource.Spell` (*Goldspan Dragon*) (**`+57` full / `69` touched**). | `trigger_mode.cpp`, `triggers/unlock_door.cpp`, `server_trigger_offers.cpp`, `server_mana.cpp` | Wait for Row 4 (`server_mana.cpp`) |
| **15. `W20-API-EMPOWER-AND-DIVIDED-DMG`** | **Priority Deck + Pillar 04/05/09** | Implement `api:Empower` (*Fatehold Charm*, *Plan for All Outcomes*), `expr:DealDamage.DividedAsYouChoose` (*Fight with Fire*, *Fire Covenant*), `param:PumpAll.ValidTgts`, `param:TapAll.ValidTgts`, `targets:TapAll`, `param:PutCounterAll.ValidTgts` (*Shadrix*, *Collective Effort*) (**`+56` full / `97` touched**). | `target_spec.cpp`, `effects/deal_damage_arm.cpp`, `effects/pump_arm.cpp`, `effects/effect_static_handler.cpp` | **Immediate** (disjoint!) |

---

### Track 4 — Webatrice Prepared Marker & Revealed-Library Play (1 PR, Sibling Repo `webatrice`)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **16. `W20-WEB-PREPARED-AND-TOP-LIBRARY-PLAY`** | **Webatrice UI (`commander#638`, `webatrice#260`)** | Render Prepared creature marker/badge and cast-prepared action menu (`commander#638`, after Row 1) + enable playing revealed top cards of library (`webatrice#260`, *Eladamri*, *Future Sight*, *Bolas's Citadel*). | `webatrice` (`CardItem`, `CardMenu`, `LibraryTopOverlay`, proto sync) | Wait for Row 1 (Webatrice repo) |

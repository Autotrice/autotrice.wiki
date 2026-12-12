# Wave 22 Plan (Generic `ReplaceWith$` Engine, Remembered Triggers, Imprint, `Play`/`MayPlay` & Clones)

> **Projected Starting Baseline (Simulated post-Wave 21 from `4a120c029`):** `~27,482 / 35,471` faces full (**`~77.5%` MTG**), submitted decks **`87.8%`**, all 73 priority decks **`86.1%`**, `~7,135` real Commander-eligible blocked faces remaining.
> **Projected Wave 22 Yield (15 slices):** **`+831`** faces full $\rightarrow$ **`~28,313 / 35,471` (`79.8%` MTG)**, submitted decks **`90.0%`**, all 73 priority decks **`87.6%`**, `~6,304` real blocked remaining.
> **Refresh Gate:** Run `bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr` before launching Wave 22 to verify exact post-Wave-21 counts.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave22-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `replacement_spec.cpp`: **Row 1 $\rightarrow$ Row 2 $\rightarrow$ Row 3 $\rightarrow$ Row 4**
  - `effect_support.cpp` & `server_game.cpp`: **Row 1 $\rightarrow$ Row 2 $\rightarrow$ Row 4**
  - `server_player.cpp`: **Row 1 $\rightarrow$ Row 9**
  - `server_card_effects.cpp`: **Row 1 $\rightarrow$ Row 10 $\rightarrow$ Row 14**
  - `effects/choose_handler.cpp`: **Row 3 $\rightarrow$ Row 9**
  - `trigger_spec.cpp` / `server_trigger_offers.cpp`: **Row 5 $\rightarrow$ Row 6**
  - `effects/delayed_trigger_handler.cpp` & `count_expr.cpp`: **Row 6 $\rightarrow$ Row 7**
  - `valid_selector.cpp`: **Row 8 $\rightarrow$ Row 9**
  - `server_play_permissions.cpp`: **Row 10 $\rightarrow$ Row 11**
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp`.

---

## Wave 22 PR Backlog (15 Slices across 3 Tracks)

### Track 1 — Generic `ReplaceWith$ <DB$ chain>` Replacement Engine (4 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W22-REPL-GENERIC-DRAW`** | **Collapsed Giant + Pillar 07** | Execute generic `R:Event$ Draw \| ReplaceWith$ <DB$ chain>` (`replacement:Draw.DrawTwo` / `replacement:Draw.ChekovChoice` / `replacement:Draw.Dig` / `replacement:Draw.Prevent` / `replacement:Draw.Win` — unlocks ***Abundance*, *Pavel Chekov*, *Jace, Wielder of Mysteries***; **`+33` full / `48` touched**). | `replacement_spec.cpp`, `effect_support.cpp`, `server_player.cpp`, `server_card_effects.cpp` | **Immediate** (`replacement_spec.cpp` lane) |
| **2. `W22-REPL-GENERIC-MOVED-DAYNIGHT`** | **Collapsed Giant + Pillar 07** | Execute generic `R:Event$ Moved \| ReplaceWith$ <DB$ chain>` (`replacement:Moved.Exile`, `replacement:Moved.DBExile`, `replacement:Moved.ETBTapped`, `replacement:Moved.DoDay`) + `trigger:DayTimeChanges` (**`+116` full / `172` touched**). | `replacement_spec.cpp`, `effect_support.cpp`, `trigger_mode.cpp`, `server_game.cpp` | Wait for Row 1 (`replacement_spec.cpp`) |
| **3. `W22-REPL-GENERIC-DAMAGEDONE`** | **Collapsed Giant + Pillar 07/09** | Execute generic `R:Event$ DamageDone \| ReplaceWith$ <DB$ chain>` (`replacement:DamageDone.ExileEffect`, `replacement:DamageDone.Counters`, `replacement:DamageDone.DBRemoveCounters`, `replacement:DamageDone.DmgTwice`, `replacement:DamageDone.DmgPlus` [*Fated Firepower*], `replacement:DamageDone.SelflessDmg`, `replacement:DamageDone.Mill` [*The Mindskinner*], `replacement:DamageDone.DBReplace`) + `api:ChooseSource` + `static:CantPreventDamage` (**`+154` full / `244` touched**). | `replacement_spec.cpp`, `effects/choose_handler.cpp`, `effects/deal_damage_arm.cpp`, `effects/prevent_damage_handler.cpp` | Wait for Row 2 (`replacement_spec.cpp`) |
| **4. `W22-REPL-REMEMBERED-UNTAP-DURATIONS`** | **Pillar 02 + 03 + 07** | Support `replacement:remembered` (`115`) + `replacement:Untap` (`43`) + `duration:UntilTheEndOfYourNextUntap` + `duration:UntilUntaps` (`14` sole) + `duration:AsLongAsControl` (`11` sole) (*Dungeon Geists*, *Amber Prison*, *Entrancing Lyre*; **`+90` full / `140` touched**). | `replacement_spec.cpp`, `untap_other_static.cpp`, `server_game.cpp`, `server_effect_statics.cpp` | Wait for Rows 2 & 3 (`replacement_spec.cpp`, `server_game.cpp`) |

---

### Track 2 — Remembered Triggers, Delayed (`Mana Drain` + `Arcane Denial`), Imprint & `Choose` (5 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **5. `W22-TRIG-REMEMBERED-AND-STATIC`** | **Collapsed Giant + Pillar 02/07** | Support `trigger:remembered` (`103`) + universal `trigger-param:ChangesZone.Static` / `trigger-param:SpellCast.Static` / `trigger-param:Phase.Static` (**`+38` full / `212` touched**). | `trigger_spec.cpp`, `triggers/changes_zone.cpp`, `triggers/spell_cast.cpp`, `server_trigger_offers.cpp` | **Immediate** (`trigger_spec.cpp` lane) |
| **6. `W22-DELAYED-SPELLCAST-ABILITYLINE-LKI`** | **Pillar 02 + 07** | Support `delayed:RememberObjects.TriggeredNewCardLKICopy` (`12` sole) + `delayed:mode.SpellCast` + `param:DelayedTrigger.ValidActivatingPlayer` + `delayed:ability-line` + `param:DelayedTrigger.Cost` (**`+42` full / `74` touched**). | `trigger_spec.cpp`, `effects/delayed_trigger_handler.cpp`, `server_trigger_offers.cpp`, `defined_resolver.cpp` | Wait for Row 5 (`trigger_spec.cpp`, `server_trigger_offers.cpp`) |
| **7. `W22-DELAYED-MANADRAIN-ARCANEDENIAL`** | **Priority Deck + Pillar 02/05/07** | *Mana Drain* + *Arcane Denial* chains: `param:Counter.RememberCounteredCMC`, `param:Counter.RememberCountered`, `param:Counter.RememberTargets`, `delayed:RememberObjects.RememberedController`, `param:Draw.Upto`, `param:Draw.OptionalDecider` (*Selvala*, *Tataru Taru*), `param:DelayedTrigger.RememberNumber`, `trigger-param:Phase.RememberNumber`, `count:RememberedNumber`, `count:TriggerRemembered`, `param:ImmediateTrigger.RememberObjects`, `param:ImmediateTrigger.TriggerAmount`, `param:PutCounter.RememberAmount` (**`+41` full / `113` touched**). | `effects/counter_pick_handler.cpp`, `effects/delayed_trigger_handler.cpp`, `effects/immediate_trigger_handler.cpp`, `count_expr.cpp` | Wait for Row 6 (`effects/delayed_trigger_handler.cpp`) |
| **8. `W22-EFFECT-IMPRINT-OWNER-VALID`** | **Pillar 02 + 04** | Support `param:Effect.ImprintCards` (`42`), `valid:IsImprinted` (`31`), `count:Imprinted`, `param:Effect.ValidTgts` (`38`), `param:Effect.TgtZone`, `param:Effect.EffectOwner`, `param:Effect.RememberObjects.ChosenCard`, `trigger-valid:Card.IsImprinted` (**`+34` full / `162` touched**). | `effects/effect_static.cpp`, `effects/effect_static_handler.cpp`, `valid_selector.cpp`, `server_card.h` | **Immediate** (`valid_selector.cpp` lane) |
| **9. `W22-CHOOSE-NUM-COLOR-HAND-SYLVAN`** | **Priority Deck + Pillar 04/09** | Support `api:ChooseNumber` (`40`), `count:ChosenNumber`, `param:Effect.SetChosenNumber`, `choose:color-shape`, `colors:ChosenColor`, `choosecard:defined` (`58`), `valid:nonChosenCard`, `valid:ChosenCard`, `choosecard:zone.Hand`, `expr:ChooseCard.Amount`, plus per-turn hand draw tracking `valid:DrawnThisTurn` (*Sylvan Library* + *Miracle* draw state; **`+53` full / `178` touched**). | `effects/choose.cpp`, `effects/choose_handler.cpp`, `server_player.cpp`, `valid_selector.cpp` | Wait for Rows 1, 3 & 8 (`effects/choose_handler.cpp`, `server_player.cpp`, `valid_selector.cpp`) |

---

### Track 3 — `Play`/`MayPlay`, `Copy`/`Clone`, `DigUntil`, `RepeatEach` & Cross-API `TgtZone`/`ModeCost` (6 PRs)

| PR Slice | Pillar / Kind | Simulated Scope & Exact Blockers (`4a120c029`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **10. `W22-PLAY-EXILE-SOURCE-VALID-COPYNAME`** | **Pillar 02 + 06** | Support `param:Play.nothing-remembered` (`55`), `param:Play.source` (`43`), `param:Play.ValidTgts` (`31`), `param:Play.TgtZone`, `param:Play.Valid`, `param:Play.CopyFromChosenName`, `param:Play.RememberPlayed`, `param:Play.ValidSA` (**`+57` full / `101` touched**). | `effects/play.cpp`, `effects/play_handler.cpp`, `server_play_permissions.cpp`, `server_card_effects.cpp` | Wait for Row 1 (`server_card_effects.cpp`) |
| **11. `W22-MAYPLAY-TOPLIB-AND-FLASHBACK`** | **Priority Deck + Pillar 03/06** | Support `static:MayPlay:not-remembered` (`36`), `static:MayPlay:mayplay:look-at-private` + `static:MayPlay:mayplay:top-library-mixed` (*One with the Multiverse*), `static:MayPlay:valid:Permanent` (*Wrenn and Realmbreaker*), `trigger-valid:Card.CastSa Spell.MayPlaySource`, `param:Pump.PumpZone`, `param:Pump.TgtZone`, `pump-param:KW.Flashback` (**`+27` full / `89` touched**). | `statics/may_play.cpp`, `play_permission_static.cpp`, `server_play_permissions.cpp`, `effects/pump_arm.cpp` | Wait for Row 10 (`server_play_permissions.cpp`) |
| **12. `W22-COPYPERM-CLONE-GAINABILITY-NEWNAME`** | **Priority Deck + Pillar 03/06** | Support `duration:Clone` (`48`), `param:Clone.GainThisAbility`, `param:Clone.NewName` (*Thespian's Stage*, *Sarkhan*, *Gogo*), `param:CopyPermanent.RememberTokens`, `param:CopyPermanent.Controller`, `param:CopyPermanent.DefinedName`, `defined:CopyPermanent.`, `source:CopyPermanent` (**`+29` full / `109` touched**). | `copy_spec.cpp`, `effects/copy_permanent.cpp`, `effects/copy_permanent_handler.cpp`, `server_enter_copy.cpp` | **Immediate** (disjoint!) |
| **13. `W22-DIG-MAYLOOK-DIGUNTIL-DIGMULTIPLE`** | **Pillar 06 + 09** | Support `param:Dig.WithMayLook` (`10` sole), `defined:DigUntil.TargetedController`, `dig:player` (*Polymorph*, *Proteus Staff*, *Tibalt's Trickery*), `dig:amount`, `expr:DigUntil.Amount`, `param:Dig.Attacking`, `api:DigMultiple` (**`+42` full / `80` touched**). | `effects/library_look.cpp`, `effects/library_look_handler.cpp`, `effects/dig_until.cpp`, `effects/dig_until_handler.cpp` | **Immediate** (disjoint!) |
| **14. `W22-REPEAT-MAXREPEAT-LOSE-DMG-TOKEN`** | **Priority Deck + Pillar 05** | Support `param:Repeat.MaxRepeat:missing` (*Grist*, *Lim-Dûl's Vault*), `repeat:LoseLife.LifeAmount.expr`, `repeat:DealDamage.NumDmg.expr`, `repeat:Draw.ConditionCheckSVar.expr` / `repeat:Sacrifice.SacValid` (*Braids, Arisen Nightmare*), `param:RepeatEach.DefinedCards:DirectRemembered`, `param:RepeatEach.UseImprinted`, `repeat:Token.TokenOwner` (*Tombstone Stairwell*), `repeat:Token.RememberTokens`, `repeat:Token.TokenAmount.expr`, `token-param:TokenPower`, `token-param:TokenToughness` (**`+43` full / `135` touched**). | `repeat_each.cpp`, `effects/repeat_expand.cpp`, `token_effect.cpp`, `server_card_effects.cpp` | Wait for Row 10 (`server_card_effects.cpp`) |
| **15. `W22-XAPI-TGTZONE-DEFINEDCARDS-MODECOST`** | **Collapsed Giant + Pillar 04/06/08** | Cross-API `param:Effect.TgtZone` / `param:Pump.TgtZone` (`100` faces), cross-API `param:Discard.DefinedCards` / `param:ChooseCard.DefinedCards` (`80` faces), Spree `param:Draw.ModeCost` (*Three Steps Ahead*, *Insatiable Avarice*), `param:TgtZone`, `param:Manifest.DefinedPlayer` (*Reality Shift*; **`+35` full / `119` touched**). | `script_support.cpp`, `cost_payment.cpp`, `target_spec.cpp`, `effects/manifest_handler.cpp` | **Immediate** (`script_support.cpp` lane) |

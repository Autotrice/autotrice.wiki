# Complete Remaining Blocking Rules (`commander-rules` `5c822b3a6`)

Generated from `coverage-dump.tsv` (`forge_coverage_test.exe` against `forge-cards`, `35,471` total faces: `31,038` fully automated / `87.5%`, `1,175` partly automated / `3.3%`, `3,258` manual / `9.2%`).

## 1. Overview & Blocker-Count Distribution

- **Total blocked faces:** **`4,433`** (`3,695` real Commander-eligible + `738` shelved non-Commander/Alchemy/Planechase/Archenemy/Un/Ante)
- **Real Commander-eligible blocked faces:** **`3,695`** (`2,396` sole-blocker + `1,299` multi-blocker across **`2,730`** distinct blocking rules)
- **Open `Still-Manual` items (`Still-Manual.md`):** **`376`** rows across **`180`** areas

| Blockers on real face | Faces | % of real blocked |
|---|---:|---:|
| 1 | 2396 | 64.8% |
| 2 | 795 | 21.5% |
| 3 | 283 | 7.7% |
| 4 | 107 | 2.9% |
| 5 | 61 | 1.7% |
| 6 | 29 | 0.8% |
| 7 | 13 | 0.4% |
| 8+ (max 16) | 11 | 0.3% |

### Concentration across Top N real rules

| Top N rules | Unique real faces touched | % of real blocked | Faces completely cleared |
|---:|---:|---:|---:|
| Top 10 | 236 | 6.4% | 77 (2.1%) |
| Top 25 | 448 | 12.1% | 207 (5.6%) |
| Top 50 | 691 | 18.7% | 327 (8.8%) |
| Top 100 | 1033 | 28.0% | 526 (14.2%) |
| Top 250 | 1631 | 44.1% | 1037 (28.1%) |
| Top 500 | 2213 | 59.9% | 1618 (43.8%) |
| Top 2730 | 3695 | 100.0% | 3695 (100.0%) |

## 2. Rollup by Architectural Pillar (Real Commander-Eligible Faces)

Cross-cutting engine pillars **01–08** touch **`3,154 / 3,695` (`85.4%`)** of real blocked faces and **completely clear `2,728 / 3,695` (`73.8%`)** without adding any new niche `api:*`. Distinct unimplemented APIs (`09`) are only **`141`** sole faces (`3.8%`).

| Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Top 4 Tags |
|---|---:|---:|---:|---|
| **01. Condition & Activation Timing Gates** | 301 | 136 | 168 | `condition:Remembered` (21), `condition:after-changezone` (17), `trigger-param:Phase.Static` (13), `trigger-param:ChangesZone.Static` (10) |
| **02. Context: Remembered / LKI / Triggered** | 483 | 231 | 340 | `trigger:remembered` (40), `param:Draw.RememberDrawn` (16), `static:remembered` (13), `replacement:remembered` (12) |
| **03. Continuous, Layers, Durations & Grants** | 299 | 152 | 128 | `static-param:Continuous.AddTrigger` (23), `static:mode.Continuous` (16), `zone:Continuous.AffectedZone.Graveyard` (15), `static-param:Continuous.GainsAbilitiesOf` (13) |
| **04. Subjects, Selectors & Targets** | 876 | 529 | 510 | `valid:Player` (36), `param:ChangeZone.DefinedPlayer` (31), `targets:none` (29), `param:ChangeZone.Chooser` (17) |
| **05. Expressions, Counts & Amounts** | 249 | 171 | 128 | `count:ValidHand` (19), `expr:StoreSVar.CountSVar` (12), `expr:StoreSVar.Calculate` (9), `expr:Dig.DigNum` (8) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 453 | 277 | 185 | `zone:ChangeZone.Origin.Exile` (27), `param:ChangeZone.ChangeType` (25), `zone:ChangeZone.Origin.Graveyard` (23), `param:ChangeZone.GainControl` (20) |
| **07. Triggers, Replacements & Delayed** | 562 | 425 | 311 | `trigger:Mutates` (32), `replacement:prevent:ValidTarget` (13), `replacement:DamageDone.SelflessDmg` (11), `trigger:endsEffect.mayPlay` (11) |
| **08. Costs, Mana, Flow & Other Statics** | 556 | 385 | 357 | `repeat:until.spliced-pass` (20), `static:ReduceCost:cond:Relative` (15), `param:Mana.SubAbility` (12), `static:CantAttack` (9) |
| **09. Distinct Unimplemented APIs & Mechanics** | 242 | 141 | 126 | `choose:spell-reader` (19), `attribute:Solved` (15), `counter:PutCounter.type` (9), `api:ControlPlayer` (8) |
| **10. Other Per-API Parameters** | 634 | 340 | 371 | `param:Branch.BranchConditionSVar` (15), `param:Effect.EffectOwner` (14), `param:Clone.CloneTarget` (13), `param:TwoPiles.DefinedCards` (13) |
| **11. Unclassified** | 140 | 42 | 106 | `choosenumber:defined` (15), `choosenumber:unused` (13), `value:Clone.ChoiceZone` (5), `trigger-cost:Forage` (5) |

## 3. Rollup by Reason Family (`prefix:`) — Real Faces

| Rank | Family | Unique Faces Blocked | Faces Exclusively in Family | Distinct Rules | Top Sub-Reasons |
|--:|---|--:|--:|--:|---|
| 1 | `param:` | 1324 | 833 | 761 | `param:ChangeZone.DefinedPlayer` (31), `param:ChangeZone.ChangeType` (25), `param:ChangeZone.GainControl` (20), `param:ChangeZone.AttachedTo` (18) |
| 2 | `valid:` | 399 | 245 | 235 | `valid:Player` (36), `valid:You` (10), `valid:(none)` (10), `valid:cmcEQX` (10) |
| 3 | `static:` | 370 | 268 | 242 | `static:mode.Continuous` (16), `static:ReduceCost:cond:Relative` (15), `static:remembered` (13), `static:CantAttack` (9) |
| 4 | `replacement:` | 302 | 237 | 176 | `replacement:prevent:ValidTarget` (13), `replacement:remembered` (12), `replacement:DamageDone.SelflessDmg` (11), `replacement:DamageDone.Counters` (9) |
| 5 | `defined:` | 257 | 124 | 195 | `defined:Enchanted` (8), `defined:PutCounter.with-ValidTgts` (7), `defined:ChosenCard` (7), `defined:DealDamage.TriggeredActivator` (6) |
| 6 | `trigger-param:` | 231 | 143 | 135 | `trigger-param:Phase.Static` (13), `trigger-param:ChangesZone.Static` (10), `trigger-param:SpellCast.ValidSA` (9), `trigger-param:SpellCast.Static` (9) |
| 7 | `zone:` | 197 | 74 | 44 | `zone:ChangeZone.Origin.Exile` (27), `zone:ChangeZone.Origin.Graveyard` (23), `zone:ChangeZoneAll.Origin.Graveyard` (20), `zone:ChangeZone.Destination.Library` (19) |
| 8 | `count:` | 154 | 121 | 89 | `count:ValidHand` (19), `count:PlayerCountPropertyYou` (6), `count:AffectedX` (5), `count:CastSA` (5) |
| 9 | `repeat:` | 152 | 101 | 106 | `repeat:until.spliced-pass` (20), `repeat:LoseLife.LifeAmount.expr` (9), `repeat:ChooseCard.Choices` (8), `repeat:DealDamage.NumDmg.expr` (6) |
| 10 | `static-param:` | 147 | 52 | 67 | `static-param:Continuous.AddTrigger` (23), `static-param:Continuous.GainsAbilitiesOf` (13), `static-param:Continuous.EffectZone` (13), `static-param:Continuous.GainsAbilitiesOfZones` (12) |
| 11 | `trigger:` | 135 | 93 | 32 | `trigger:remembered` (40), `trigger:Mutates` (32), `trigger:endsEffect.mayPlay` (11), `trigger:NewGame` (5) |
| 12 | `condition:` | 117 | 47 | 42 | `condition:Remembered` (21), `condition:after-changezone` (17), `condition:Optional` (8), `condition:after-putcounter` (8) |
| 13 | `expr:` | 79 | 41 | 38 | `expr:StoreSVar.CountSVar` (12), `expr:StoreSVar.Calculate` (9), `expr:Dig.DigNum` (8), `expr:DealDamage.NumDmg` (5) |
| 14 | `keyword:` | 77 | 56 | 64 | `keyword:Protection` (5), `keyword:Equip:2` (3), `keyword:Equip:1` (3), `keyword:Protection:Player.Opponent:each of your opponents` (2) |
| 15 | `trigger-valid:` | 70 | 42 | 57 | `trigger-valid:ValidSource.Spell.Aura` (5), `trigger-valid:Player.EnchantedBy` (3), `trigger-valid:ValidCard.Card.OwnedBy Player.EnchantedBy` (2), `trigger-valid:Player.TriggeredDefendingPlayer` (2) |
| 16 | `unless:` | 69 | 53 | 47 | `unless:payer:TargetedController` (9), `unless:per-counter` (6), `unless:payer:Targeted` (6), `unless:payer:TriggeredTargetController` (3) |
| 17 | `targets:` | 67 | 20 | 14 | `targets:none` (29), `targets:many` (12), `targets:ChangeZoneAll` (9), `targets:MoveCounter` (3) |
| 18 | `api:` | 55 | 34 | 23 | `api:ControlPlayer` (8), `api:ControlSpell` (6), `api:Intensify` (5), `api:AssignGroup` (5) |
| 19 | `granted:` | 50 | 0 | 63 | `granted:unless:cost:DefinedCost_Self` (3), `granted:grant:Mana.rider` (2), `granted:param:Mana.SubAbility` (2), `granted:static:Panharmonicon` (2) |
| 20 | `choose:` | 37 | 22 | 10 | `choose:spell-reader` (19), `choose:defined` (6), `choose:type-shape` (4), `choose:type-Land` (3) |
| 21 | `choosecard:` | 37 | 10 | 21 | `choosecard:zone.Graveyard` (7), `choosecard:defined` (7), `choosecard:zone.Hand` (5), `choosecard:validtgts` (4) |
| 22 | `grants:` | 34 | 18 | 11 | `grants:Replacements` (11), `grants:staticAbilities` (9), `grants:Triggers.zone:Exile` (4), `grants:staticAbilities.CantSacrifice` (2) |
| 23 | `prompt:` | 33 | 20 | 10 | `prompt:after-changezone` (12), `prompt:after-token` (5), `prompt:after-discard` (5), `prompt:after-sacrifice` (4) |
| 24 | `token-param:` | 32 | 25 | 15 | `token-param:Token.ValidTgts` (8), `token-param:Token.TokenToughness` (7), `token-param:Token.RememberTokens` (5), `token-param:Token.TokenPower` (5) |
| 25 | `trigger-cost:` | 32 | 28 | 25 | `trigger-cost:Forage` (5), `trigger-cost:CollectEvidence<4>` (3), `trigger-cost:X R` (3), `trigger-cost:X W U U` (1) |
| 26 | `selector:` | 31 | 9 | 15 | `selector:!IsSolved` (15), `selector:IsSolved` (7), `selector:DirectlyAbove` (2), `selector:dealtDamageToOppThisTurn` (2) |
| 27 | `(bare)` | 27 | 1 | 28 | `CantBlock` (4), `Sorcery` (3), `You` (2), `CantBeActivated` (2) |
| 28 | `attribute:` | 26 | 6 | 5 | `attribute:Solved` (15), `attribute:Plotted` (4), `attribute:Saddled` (3), `attribute:Commander` (2) |
| 29 | `choosenumber:` | 20 | 5 | 3 | `choosenumber:defined` (15), `choosenumber:unused` (13), `choosenumber:bounds` (3) |
| 30 | `duration:` | 19 | 8 | 14 | `duration:Clone` (8), `duration:UntilUnattached` (5), `duration:UntilHostLeavesPlay` (3), `duration:UntilTargetedUntaps` (2) |
| 31 | `branch:` | 18 | 8 | 12 | `branch:after-changezone` (3), `branch:after-draw` (2), `branch:after-genericchoice` (2), `branch:after-revealhand` (2) |
| 32 | `trigger-mana:` | 16 | 14 | 13 | `trigger-mana:unread` (4), `trigger-mana:param:ManaReflected.SubAbility` (2), `trigger-mana:param:TapsForMana.IsPresent` (2), `trigger-mana:produced:Combo Any` (2) |
| 33 | `newController:` | 13 | 5 | 11 | `newController:Remembered` (2), `newController:Targeted` (2), `newController:RememberedController` (1), `newController:Opponent` (1) |
| 34 | `mana-cost:` | 12 | 12 | 12 | `mana-cost:untapYType<1/Land.OppCtrl/land>` (1), `mana-cost:CollectEvidence<3>` (1), `mana-cost:Exile<1/Creature>` (1), `mana-cost:tapXType<X/Card.token/token>` (1) |
| 35 | `delayed:` | 11 | 9 | 9 | `delayed:ability-line` (5), `delayed:RememberObjects.Execute.Bookkeeping` (1), `delayed:RememberObjects.Execute.DestroyAll` (1), `delayed:RememberObjects.TriggeredFighterLKICopy` (1) |
| 36 | `counter:` | 10 | 0 | 2 | `counter:PutCounter.type` (9), `counter:MoveCounter.type` (1) |
| 37 | `attach:` | 8 | 6 | 4 | `attach:choices` (3), `attach:targets` (2), `attach:chooser` (2), `attach:choices-parent-target` (1) |
| 38 | `amount:` | 7 | 6 | 3 | `amount:X` (3), `amount:UrzaAmount` (3), `amount:PreventDamage.target` (1) |
| 39 | `produced:` | 7 | 4 | 6 | `produced:Special LastNotedType` (2), `produced:Special EachColoredManaSymbol_Milled` (1), `produced:Combo ColorID` (1), `produced:Combo Chosen` (1) |
| 40 | `source:` | 7 | 0 | 3 | `source:Clone` (3), `source:CopyPermanent` (3), `source:CopySpellAbility` (1) |
| 41 | `target:` | 7 | 7 | 3 | `target:player` (6), `target:unexpected` (6), `target:ambiguous` (1) |
| 42 | `targettype:` | 7 | 4 | 9 | `targettype:Instant.singleTarget` (1), `targettype:Sorcery.singleTarget` (1), `targettype:SpellAbility.numTargets EQ1` (1), `targettype:Spell.numTargets EQ1` (1) |
| 43 | `token-owner:` | 6 | 4 | 5 | `token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy` (2), `token-owner:TargetedOrController` (1), `token-owner:NonTargeted` (1), `token-owner:Player.controlsEnchantment` (1) |
| 44 | `value:` | 6 | 3 | 2 | `value:Clone.ChoiceZone` (5), `value:CopyPermanent.TokenAttacking` (1) |
| 45 | `loseControl:` | 5 | 0 | 4 | `loseControl:StaticCommandCheck` (2), `loseControl:UntilSourceUnattached` (1), `loseControl:EndOfCombat` (1), `loseControl:LoseControl` (1) |
| 46 | `unattach:` | 5 | 4 | 1 | `unattach:defined` (5) |
| 47 | `animate:` | 4 | 1 | 1 | `animate:target-count` (4) |
| 48 | `clonetarget:` | 4 | 0 | 4 | `clonetarget:TriggeredTarget` (1), `clonetarget:Equipped` (1), `clonetarget:ChosenCard` (1), `clonetarget:ThisTargetedCard` (1) |
| 49 | `dig:` | 4 | 3 | 1 | `dig:destination` (4) |
| 50 | `reflect-valid:` | 4 | 4 | 4 | `reflect-valid:Defined.ValidGraveyard Card.YouOwn` (1), `reflect-valid:Defined.ExiledWith` (1), `reflect-valid:Defined.Sacrificed` (1), `reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn` (1) |
| 51 | `shape:` | 4 | 0 | 3 | `shape:noTarget` (2), `shape:targetAndDefined` (1), `shape:exchangeTargetCount` (1) |
| 52 | `svar-missing:` | 4 | 4 | 4 | `svar-missing:+X` (1), `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` (1), `svar-missing:Count$CardNumAttacksThisGame/Twice` (1), `svar-missing:Count$YourSpeed` (1) |
| 53 | `trigger-zone:` | 4 | 1 | 5 | `trigger-zone:TriggerZones.Stack` (4), `trigger-zone:TriggerZones.Graveyard` (1), `trigger-zone:TriggerZones.Library` (1), `trigger-zone:TriggerZones.Hand` (1) |
| 54 | `type:` | 4 | 3 | 2 | `type:AllNonBasicLandType` (3), `type:ChosenType2` (1) |
| 55 | `choosedirection:` | 3 | 0 | 1 | `choosedirection:unused` (3) |
| 56 | `copy:` | 3 | 1 | 1 | `copy:exceptions` (3) |
| 57 | `mana-x:` | 3 | 3 | 2 | `mana-x:X Any` (2), `mana-x:Y C` (1) |
| 58 | `colors:` | 2 | 2 | 1 | `colors:All` (2) |
| 59 | `hand-size:` | 2 | 1 | 2 | `hand-size:amount.X` (1), `hand-size:amount.Y` (1) |
| 60 | `mana-produced:` | 2 | 1 | 2 | `mana-produced:Special EnchantedManaCost` (1), `mana-produced:Combo AnyDifferent` (1) |
| 61 | `zone-keyword:` | 2 | 1 | 1 | `zone-keyword:Foretell` (2) |
| 62 | `Emblem.cmcChosenEvenOdd:` | 1 | 0 | 1 | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` (1) |
| 63 | `Emblem:` | 1 | 0 | 1 | `Emblem:each mana value other than ChosenNumber` (1) |
| 64 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:` | 1 | 0 | 1 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` (1) |
| 65 | `affected:` | 1 | 1 | 1 | `affected:Player.Chosen` (1) |
| 66 | `cda:` | 1 | 1 | 1 | `cda:param.ExcludeZone` (1) |
| 67 | `choosesource:` | 1 | 1 | 1 | `choosesource:choices` (1) |
| 68 | `cost:` | 1 | 1 | 1 | `cost:unknown` (1) |
| 69 | `discover:` | 1 | 1 | 1 | `discover:player` (1) |
| 70 | `gift:` | 1 | 1 | 1 | `gift:condition` (1) |
| 71 | `mode:` | 1 | 0 | 1 | `mode:missing` (1) |

## 4. Cross-API Shared Parameter Rollup (`param:<API>.<Param>`)

Several top rows here are **diagnostic masking** (`script_support.cpp` / `link_condition.h` already handle the parameter generically and blame `param:<API>.*` instead of the failing `CountExpr` or `ValidSelector`), while others are **missing universal middleware** (`ActivationPhases$`, `PlayerTurn$`).

| Rank | Parameter | Real Faces | APIs | Classification | Sample APIs |
|--:|---|--:|--:|---|---|
| 1 | `ValidTgts` | 46 | 14 | Shared `TargetSpec` / multi-API targeting gap | ChooseNumber, ChoosePlayer, ChooseType, Effect, FlipCoin (+9) |
| 2 | `DefinedPlayer` | 37 | 6 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, ChangeZone, ChangeZoneAll, Cloak, Manifest (+1) |
| 3 | `Chooser` | 30 | 5 | Per-API / Zone / Memory modifier | ChangeTargets, ChangeZone, Charm, GainControl, PutCounter |
| 4 | `ChangeType` | 26 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 5 | `Choices` | 26 | 7 | Per-API / Zone / Memory modifier | Cloak, GainControl, Manifest, RemoveCounter, SetState (+2) |
| 6 | `AttachedTo` | 25 | 4 | Per-API / Zone / Memory modifier | ChangeZone, CopyPermanent, DigUntil, MakeCard |
| 7 | `Defined` | 23 | 12 | Per-API / Zone / Memory modifier | Amass, Assimilate, Branch, ChangeZoneAll, Cloak (+7) |
| 8 | `AtEOT` | 22 | 4 | Per-API / Zone / Memory modifier | Animate, ChangeZone, CopyPermanent, Effect |
| 9 | `GainControl` | 21 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 10 | `CheckSVar` | 20 | 10 | Masked `CountExpr` / `StaticCondition` gap | ChangeZone, DamageAll, DealDamage, Destroy, Draw (+5) |
| 11 | `Condition` | 20 | 13 | Per-API / Zone / Memory modifier | Animate, ChangeZone, ChangeZoneAll, Continuous, DealDamage (+8) |
| 12 | `DamageSource` | 20 | 2 | Per-API / Zone / Memory modifier | DamageAll, DealDamage |
| 13 | `DefinedCards` | 20 | 3 | Per-API / Zone / Memory modifier | ChooseCard, Seek, TwoPiles |
| 14 | `StaticEffect` | 18 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, Dig |
| 15 | `AtRandom` | 17 | 2 | Per-API / Zone / Memory modifier | ChangeZone, GenericChoice |
| 16 | `Controller` | 17 | 4 | Per-API / Zone / Memory modifier | CopyPermanent, CopySpellAbility, Play, SacrificeAll |
| 17 | `ImprintCards` | 17 | 3 | Per-API / Zone / Memory modifier | Animate, Bookkeeping, TargetOnly |
| 18 | `ExileFaceDown` | 16 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 19 | `RememberDrawn` | 16 | 1 | Per-API / Zone / Memory modifier | Draw |
| 20 | `Shuffle` | 16 | 4 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, Cloak, Manifest |
| 21 | `BranchConditionSVar` | 15 | 1 | Per-API / Zone / Memory modifier | Branch |
| 22 | `RememberObjects` | 15 | 5 | Per-API / Zone / Memory modifier | Animate, ImmediateTrigger, Play, Regenerate, TargetOnly |
| 23 | `TgtZone` | 15 | 4 | Shared non-battlefield `TgtZone$` routing gap | Animate, BidLife, ChooseCard, Vote |
| 24 | `WithCountersType` | 15 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, CopyPermanent |
| 25 | `ConditionCheckSVar` | 14 | 9 | Masked `CountExpr` / `TriggerEvent` gap (`script_support.cpp`) | Animate, ChangeZone, ExchangeLife, GainControl, GainLife (+4) |
| 26 | `EffectOwner` | 14 | 1 | Per-API / Zone / Memory modifier | Effect |
| 27 | `Optional` | 14 | 5 | Per-API / Zone / Memory modifier | Animate, ExchangeControl, GainControl, RepeatEach, Scry |
| 28 | `Announce` | 13 | 8 | Per-API / Zone / Memory modifier | ChangeZone, DealDamage, Destroy, Dig, GainLife (+3) |
| 29 | `CloneTarget` | 13 | 1 | Per-API / Zone / Memory modifier | Clone |
| 30 | `CounterType2` | 13 | 1 | Per-API / Zone / Memory modifier | PutCounterAll |
| 31 | `Zone` | 13 | 3 | Per-API / Zone / Memory modifier | AnimateAll, TwoPiles, Vote |
| 32 | `NoteCards` | 12 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 33 | `NoteCardsFor` | 12 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 34 | `SubAbility` | 12 | 1 | Per-API / Zone / Memory modifier | Mana |
| 35 | `WithTotalCMC` | 12 | 3 | Per-API / Zone / Memory modifier | ChangeZone, Dig, Play |
| 36 | `Abilities` | 11 | 1 | Per-API / Zone / Memory modifier | Effect |
| 37 | `ConditionDefined` | 11 | 2 | Masked `DefinedSpec` / `RememberedLKI` gap (`link_condition.h`) | Effect, ImmediateTrigger |
| 38 | `FaceDown` | 11 | 3 | Per-API / Zone / Memory modifier | ChangeZone, Dig, TwoPiles |
| 39 | `ClearNotedCardsFor` | 10 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 40 | `CopyForEachCanTarget` | 10 | 1 | Per-API / Zone / Memory modifier | CopySpellAbility |

## 4b. Structural Pattern Collapse ("Hidden Giants")

Raw token counts hide structural seams when `script_support.cpp` emits literal SVar names (`replacement:Moved.*`), card names (`valid:named*`), comparison operators (`valid:cmcEQX`), or per-API names (`Continuous.AddAbility.*`). Collapsing those families exposes single-seam wins:

| Rank | Collapsed Family | Real Faces | Sole-Family | Raw Tags | Max Single Raw | Top Raw Examples |
|--:|---|--:|--:|--:|--:|---|
| 1 | `condition:after-*` | 84 | 38 | 32 | 17 | `condition:after-changezone` (17), `condition:after-putcounter` (8), `condition:after-destroy` (7) |
| 2 | `replacement:DamageDone.<SVar>` | 82 | 60 | 46 | 11 | `replacement:DamageDone.SelflessDmg` (11), `replacement:DamageDone.Counters` (9), `replacement:DamageDone.DmgTwice` (6) |
| 3 | `replacement:Moved.<SVar>` | 79 | 58 | 38 | 8 | `replacement:Moved.Exile` (8), `replacement:Moved.PayBeforeETB` (8), `replacement:Moved.DBExile` (6) |
| 4 | `cross-trigger-param:*.Static` | 54 | 11 | 17 | 13 | `trigger-param:Phase.Static` (13), `trigger-param:ChangesZone.Static` (10), `trigger-param:SpellCast.Static` (9) |
| 5 | `valid:<stat><cmp><val>` | 53 | 39 | 20 | 10 | `valid:cmcEQX` (10), `valid:cmcLEX` (7), `valid:cmcLEY` (6) |
| 6 | `cross-api-param:*.RememberObjects` | 49 | 9 | 29 | 6 | `param:Effect.RememberObjects.TargetedSource` (6), `param:ImmediateTrigger.RememberObjects` (6), `param:TargetOnly.RememberObjects` (5) |
| 7 | `cross-api-param:*.ValidTgts` | 46 | 15 | 14 | 17 | `param:Effect.ValidTgts` (17), `param:RepeatEach.ValidTgts` (9), `param:ChoosePlayer.ValidTgts` (3) |
| 8 | `prompt:after-*` | 33 | 20 | 10 | 12 | `prompt:after-changezone` (12), `prompt:after-discard` (5), `prompt:after-token` (5) |
| 9 | `Continuous.AddAbility.<API>` | 33 | 13 | 17 | 7 | `static-param:Continuous.AddAbility.DealDamage` (7), `static-param:Continuous.AddAbility.Draw` (6), `static-param:Continuous.AddAbility.Mana` (3) |
| 10 | `cross-api-param:*.RepeatPlayers` | 32 | 5 | 23 | 9 | `param:RepeatEach.RepeatPlayers:missing` (9), `param:RepeatEach.RepeatPlayers:Targeted` (3), `param:RepeatEach.RepeatPlayers:ImprintedOwner` (2) |
| 11 | `cross-api-param:*.Choices` | 30 | 5 | 8 | 8 | `param:RemoveCounter.Choices` (8), `param:SetState.Choices` (5), `param:Vote.Choices` (5) |
| 12 | `cross-api-param:*.Chooser` | 30 | 5 | 5 | 17 | `param:ChangeZone.Chooser` (17), `param:PutCounter.Chooser` (5), `param:Charm.Chooser` (3) |
| 13 | `cross-api-param:*.DefinedCards` | 28 | 11 | 8 | 13 | `param:TwoPiles.DefinedCards` (13), `param:ChooseCard.DefinedCards` (5), `param:RepeatEach.DefinedCards:ChosenCard` (4) |
| 14 | `replacement:Draw.<SVar>` | 26 | 18 | 24 | 2 | `replacement:Draw.DiscardOne` (2), `replacement:Draw.RevealedDraw` (2), `replacement:Draw.ABDraw` (1) |
| 15 | `cross-trigger-param:*.ValidPlayer` | 26 | 15 | 9 | 8 | `trigger-param:Phase.ValidPlayer` (8), `trigger-param:CounterAddedOnce.ValidPlayer` (4), `trigger-param:LosesGame.ValidPlayer` (4) |
| 16 | `cross-api-param:*.ImprintCards` | 26 | 3 | 11 | 8 | `param:Bookkeeping.ImprintCards` (8), `param:TargetOnly.ImprintCards` (8), `param:Effect.ImprintCards.remembers` (3) |
| 17 | `cross-api-param:*.AttachedTo` | 25 | 16 | 4 | 18 | `param:ChangeZone.AttachedTo` (18), `param:CopyPermanent.AttachedTo` (5), `param:DigUntil.AttachedTo` (1) |

## 5. Still-Manual Partial Leftovers (`Still-Manual.md`)

- **Open Still-Manual items:** **376** across **180** areas (`~4,837` estimated faces on numeric rows + `198` `?` rows)

| Area | Open Rows | Summed Est. Faces |
|---|---:|---:|
| ChangeZone | 21 | 93 |
| Triggers | 17 | 176 |
| Combat | 12 | 189 |
| Attach | 11 | 119 |
| Replacements | 11 | 81 |
| Damage | 10 | 155 |
| Mana | 9 | 26 |
| Amount expressions | 9 | 160 |
| Play | 7 | 1 |
| Pump | 6 | 175 |
| Trigger gates | 5 | 30 |
| ChangeZoneAll | 4 | 17 |
| Dig | 4 | 35 |
| MayPlay statics | 4 | 192 |
| Valid selectors | 4 | 15 |
| GainControl | 4 | 28 |
| Statics | 4 | 158 |
| Turn structure | 4 | ? |
| Foretell | 3 | 13 |
| Enters as a copy | 3 | 29 |

## 6. Keyword (`K:`) Parser Gaps & Unmodelled Keywords

## Keyword lines (`K:`)

18627 `K:` lines on 14633 faces; 6319 have a spec parser, 6161 of those parse completely. Informational: these never veto a face or count toward the automated totals.

| Lines | Parsed | Keyword | Parser reasons |
|---:|---:|---|---|
| 1269 | 1269 | `Enchant` |  |
| 656 | 655 | `Equip` | `keyword:Equip.selector` 1 |
| 479 | 462 | `etbCounter` | `keyword:etbCounter.count` 15, `keyword:etbCounter.condition` 1, `keyword:etbCounter.type` 1 |
| 430 | 234 | `ETBReplacement` | `keyword:ETBReplacement.variant` 33, `keyword:ETBReplacement.counter` 9, `keyword:ETBReplacement.etbcopy:param:AddTriggers` 8, `keyword:ETBReplacement.etbcopy:param:SubAbility` 7 |
| 306 | 306 | `Cycling` |  |
| 241 | 239 | `Kicker` | `keyword:Kicker.cost:unknown:Forage` 1, `keyword:Kicker.cost:unknown:XMin1` 1 |
| 225 | 225 | `Ward` |  |
| 222 | 219 | `Protection` | `keyword:Protection.selector` 3 |
| 218 | 212 | `Flashback` | `keyword:Flashback.field:extra` 6, `keyword:Flashback.cost:unknown:XMin1` 1 |
| 193 | 193 | `Crew` |  |
| 153 | 153 | `Morph` |  |
| 133 | 133 | `Landwalk` |  |
| 132 | 132 | `Devoid` |  |
| 107 | 107 | `Prowess` |  |
| 106 | 106 | `Convoke` |  |
| 106 | 106 | `TypeCycling` |  |
| 80 | 80 | `Cumulative upkeep` |  |
| 79 | 79 | `Affinity` |  |
| 76 | 56 | `Class` | `keyword:Class.gated` 10, `keyword:Class.replacement` 6, `keyword:Class.svar-missing` 4 |
| 72 | 72 | `Suspend` |  |
| 69 | 69 | `Station` |  |
| 62 | 62 | `Madness` |  |
| 58 | 58 | `Unearth` |  |
| 55 | 55 | `Foretell` |  |
| 52 | 52 | `Partner with` |  |
| 47 | 47 | `Disguise` |  |
| 46 | 46 | `Start your engines` |  |
| 45 | 45 | `Ninjutsu` |  |
| 42 | 42 | `Cascade` |  |
| 40 | 40 | `Buyback` |  |
| 37 | 37 | `Storm` |  |
| 36 | 36 | `Evoke` |  |
| 35 | 35 | `Rebound` |  |
| 33 | 32 | `Escape` | `keyword:Escape.escape:exileAmount` 1 |
| 32 | 32 | `Saddle` |  |
| 31 | 31 | `Megamorph` |  |
| 30 | 30 | `Ascend` |  |
| 28 | 15 | `Backup` | `keyword:Backup.grant` 11, `keyword:Backup.grants:staticAbilities.CombatDamageToughness` 1, `keyword:Backup.repeat:CopyPermanent.Defined` 1, `keyword:Backup.trigger:remembered` 1 |
| 28 | 18 | `Overload` | `keyword:Overload.api:Animate` 4, `keyword:Overload.api:CopyPermanent` 1, `keyword:Overload.api:Counter` 1, `keyword:Overload.api:Discard` 1 |
| 27 | 27 | `Sneak` |  |
| 25 | 25 | `Exploit` |  |
| 25 | 25 | `Soulbond` |  |
| 24 | 21 | `Craft` | `keyword:Craft.material:none` 1, `keyword:Craft.selector:Permanent.Other+nonLand+hasAbility Activated` 1, `keyword:Craft.selector:Permanent.Other+withSharedCardType` 1 |
| 24 | 23 | `Devour` | `keyword:Devour.count` 1 |
| 22 | 22 | `Bargain` |  |
| 21 | 20 | `Reconfigure` | `keyword:Reconfigure.cost` 1 |
| 21 | 21 | `Spree` |  |
| 19 | 19 | `Multikicker` |  |
| 17 | 17 | `Miracle` |  |
| 16 | 16 | `Fabricate` |  |
| 16 | 15 | `Mayhem` | `keyword:Mayhem.field:cost` 1 |
| 15 | 15 | `Awaken` |  |
| 15 | 15 | `Mobilize` |  |
| 14 | 14 | `Dredge` |  |
| 12 | 12 | `Harmonize` |  |
| 12 | 12 | `Outlast` |  |
| 10 | 10 | `Prowl` |  |
| 7 | 7 | `Tiered` |  |
| 5 | 5 | `Undaunted` |  |

12191 further `K:` lines (187 keyword names) have no spec parser yet.

### Top 25 keyword names without a spec parser

| Lines | Keyword |
|---:|---|
| 3351 | `Flying` |
| 1056 | `Trample` |
| 770 | `Vigilance` |
| 696 | `Haste` |
| 645 | `Flash` |
| 451 | `Reach` |
| 431 | `Menace` |
| 396 | `First Strike` |
| 393 | `Lifelink` |
| 359 | `Deathtouch` |
| 313 | `Defender` |
| 248 | `Chapter` |
| 133 | `Double Strike` |
| 114 | `Indestructible` |
| 110 | `Hexproof` |
| 79 | `Partner` |
| 63 | `Changeling` |
| 52 | `Echo` |
| 48 | `StickerSheet` |
| 46 | `You may choose not to untap CARDNAME during your untap step.` |
| 45 | `Infect` |
| 44 | `AlternateAdditionalCost` |
| 44 | `Toxic` |
| 43 | `Bestow` |
| 40 | `Fear` |

## 7. Shelved / Non-Commander Breakdown (Excluded from Priority Rankings)

Total shelved faces: **`738`** (Alchemy, Planechase, Archenemy, Un-sets, Ante, Bookkeeping).

| Faces | Shelved Reason |
|---:|---|
| 158 | `trigger:ChaosEnsues` |
| 125 | `duration:Perpetual` |
| 84 | `trigger:SetInMotion` |
| 68 | `makecard:name` |
| 58 | `trigger:PlaneswalkedTo` |
| 45 | `trigger:CrankContraption` |
| 42 | `trigger:Specializes` |
| 40 | `api:Draft` |
| 34 | `api:PutSticker` |
| 21 | `api:OpenAttraction` |
| 19 | `api:AssembleContraption` |
| 19 | `param:MakeCard.Spellbook` |
| 18 | `api:Abandon` |
| 17 | `makecard:not-conjure` |
| 15 | `count:Intensity` |
| 9 | `api:Planeswalk` |
| 9 | `trigger:PlaneswalkedFrom` |
| 8 | `api:Heist` |
| 8 | `defined:DealDamage.TriggeredDefender.Opponent & Valid Planeswalker.TriggeredDefender` |
| 7 | `makecard:player` |
| 7 | `trigger:StickerPlaced` |
| 7 | `api:ChaosEnsues` |
| 5 | `trigger-zone:Destination.Ante` |
| 5 | `selector:stickered` |
| 5 | `mode:Unspecialize` |
| 4 | `count:CardStickers` |
| 4 | `param:MakeCard.SpellbookName` |
| 3 | `seek:player` |
| 3 | `param:RollDice.ToVisitYourAttractions` |
| 3 | `trigger:ConjureAll` |
| 3 | `api:Subgame` |
| 2 | `valid:stickeredWith Name` |
| 2 | `zone:ChangeZone.Destination.Ante` |
| 2 | `trigger-param:RolledDie.RolledToVisitAttractions` |
| 2 | `trigger:VisitAttraction` |
| 2 | `api:LosePerpetual` |
| 2 | `valid:stickeredWith Art` |
| 2 | `param:MakeCard.SpellbookAmount` |
| 1 | `valid:$StickerPower` |
| 1 | `valid:$StickerToughness` |

## 8. All Remaining Real Blocking Rules >= 5 Faces (262 of 2730 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 40 | 8 | 02. Context: Remembered / LKI / Triggered | `trigger:remembered` |
| 36 | 9 | 04. Subjects, Selectors & Targets | `valid:Player` |
| 32 | 32 | 07. Triggers, Replacements & Delayed | `trigger:Mutates` |
| 31 | 8 | 04. Subjects, Selectors & Targets | `param:ChangeZone.DefinedPlayer` |
| 29 | 3 | 04. Subjects, Selectors & Targets | `targets:none` |
| 27 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Exile` |
| 25 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChangeType` |
| 23 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Graveyard` |
| 23 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddTrigger` |
| 21 | 2 | 01. Condition & Activation Timing Gates | `condition:Remembered` |
| 20 | 8 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.GainControl` |
| 20 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Graveyard` |
| 20 | 9 | 08. Costs, Mana, Flow & Other Statics | `repeat:until.spliced-pass` |
| 19 | 15 | 05. Expressions, Counts & Amounts | `count:ValidHand` |
| 19 | 15 | 09. Distinct Unimplemented APIs & Mechanics | `choose:spell-reader` |
| 19 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Library` |
| 19 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Sideboard` |
| 18 | 14 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedTo` |
| 17 | 9 | 01. Condition & Activation Timing Gates | `condition:after-changezone` |
| 17 | 2 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Chooser` |
| 17 | 5 | 04. Subjects, Selectors & Targets | `param:Effect.ValidTgts` |
| 16 | 8 | 02. Context: Remembered / LKI / Triggered | `param:Draw.RememberDrawn` |
| 16 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AtRandom` |
| 16 | 8 | 03. Continuous, Layers, Durations & Grants | `static:mode.Continuous` |
| 15 | 0 | 11. Unclassified | `choosenumber:defined` |
| 15 | 6 | 10. Other Per-API Parameters | `param:Branch.BranchConditionSVar` |
| 15 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:Relative` |
| 15 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Solved` |
| 15 | 0 | 04. Subjects, Selectors & Targets | `selector:!IsSolved` |
| 15 | 1 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Graveyard` |
| 14 | 11 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Shuffle` |
| 14 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.NoShuffle` |
| 14 | 5 | 10. Other Per-API Parameters | `param:Effect.EffectOwner` |
| 13 | 4 | 10. Other Per-API Parameters | `param:Clone.CloneTarget` |
| 13 | 4 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedCards` |
| 13 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOf` |
| 13 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterType2` |
| 13 | 2 | 11. Unclassified | `choosenumber:unused` |
| 13 | 10 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.StaticEffect` |
| 13 | 8 | 10. Other Per-API Parameters | `param:DealDamage.DamageSource` |
| 13 | 9 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidTarget` |
| 13 | 0 | 02. Context: Remembered / LKI / Triggered | `static:remembered` |
| 13 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.EffectZone` |
| 13 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.Static` |
| 12 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfZones` |
| 12 | 3 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.CountSVar` |
| 12 | 4 | 04. Subjects, Selectors & Targets | `targets:many` |
| 12 | 0 | 02. Context: Remembered / LKI / Triggered | `replacement:remembered` |
| 12 | 10 | 08. Costs, Mana, Flow & Other Statics | `param:Mana.SubAbility` |
| 12 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteCards` |
| 12 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteCardsFor` |
| 12 | 8 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.ExileFaceDown` |
| 12 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Hand` |
| 12 | 10 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezone` |
| 11 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Zone` |
| 11 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SelflessDmg` |
| 11 | 11 | 04. Subjects, Selectors & Targets | `param:Animate.TgtZone` |
| 11 | 8 | 03. Continuous, Layers, Durations & Grants | `grants:Replacements` |
| 11 | 0 | 10. Other Per-API Parameters | `param:Effect.Abilities` |
| 11 | 11 | 07. Triggers, Replacements & Delayed | `trigger:endsEffect.mayPlay` |
| 10 | 8 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.RememberTokens` |
| 10 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.CopyForEachCanTarget` |
| 10 | 2 | 04. Subjects, Selectors & Targets | `valid:You` |
| 10 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Static` |
| 10 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetToughness` |
| 10 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetPower` |
| 10 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddStaticAbility` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `valid:(none)` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.ClearNotedCardsFor` |
| 10 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersType` |
| 10 | 7 | 04. Subjects, Selectors & Targets | `valid:cmcEQX` |
| 10 | 7 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber.reader` |
| 9 | 1 | 10. Other Per-API Parameters | `param:PutCounter.Placer` |
| 9 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack` |
| 9 | 2 | 04. Subjects, Selectors & Targets | `valid:blockingSource` |
| 9 | 6 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidSA` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Battlefield` |
| 9 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.Static` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `static:count` |
| 9 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounter.type` |
| 9 | 3 | 04. Subjects, Selectors & Targets | `param:Play.Valid` |
| 9 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:missing` |
| 9 | 6 | 04. Subjects, Selectors & Targets | `param:CopySpellAbility.Controller` |
| 9 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.expr` |
| 9 | 7 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Counters` |
| 9 | 1 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Calculate` |
| 9 | 3 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities` |
| 9 | 7 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:TargetedController` |
| 9 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCounters` |
| 9 | 7 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.AtEOT` |
| 9 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Bookkeeping.RememberAll` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Command` |
| 9 | 7 | 04. Subjects, Selectors & Targets | `targets:ChangeZoneAll` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.ValidTgts` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Stack` |
| 8 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Bookkeeping.ImprintCards` |
| 8 | 2 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionDefined` |
| 8 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.Choices` |
| 8 | 7 | 03. Continuous, Layers, Durations & Grants | `param:Pump.PumpZone` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Hand` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:Clone` |
| 8 | 8 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayBeforeETB` |
| 8 | 0 | 07. Triggers, Replacements & Delayed | `static:Panharmonicon` |
| 8 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.ValidSA` |
| 8 | 2 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidPlayer` |
| 8 | 3 | 04. Subjects, Selectors & Targets | `token-param:Token.ValidTgts` |
| 8 | 3 | 01. Condition & Activation Timing Gates | `condition:Optional` |
| 8 | 4 | 01. Condition & Activation Timing Gates | `condition:after-putcounter` |
| 8 | 5 | 10. Other Per-API Parameters | `param:Animate.RemoveAllAbilities+grants` |
| 8 | 6 | 05. Expressions, Counts & Amounts | `expr:Dig.DigNum` |
| 8 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlPlayer` |
| 8 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Exile` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.ImprintCards` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone` |
| 8 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword` |
| 8 | 8 | 04. Subjects, Selectors & Targets | `defined:Enchanted` |
| 8 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Hand` |
| 8 | 5 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Choices` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `valid:EffectSource` |
| 7 | 4 | 04. Subjects, Selectors & Targets | `valid:cmcLEX` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost` |
| 7 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptional` |
| 7 | 7 | 04. Subjects, Selectors & Targets | `valid:bargained` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidCards2` |
| 7 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedBySource` |
| 7 | 3 | 03. Continuous, Layers, Durations & Grants | `param:CopyPermanent.AtEOT` |
| 7 | 6 | 10. Other Per-API Parameters | `param:DamageAll.DamageSource` |
| 7 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DealDamage` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `condition:Bargain` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChooseFromDefined` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:TwoPiles.FaceDown` |
| 7 | 5 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSA` |
| 7 | 3 | 01. Condition & Activation Timing Gates | `condition:after-destroy` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.with-ValidTgts` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Exile` |
| 7 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.HasXManaCost` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Shuffle` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternativeDecider` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `selector:IsSolved` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:Continuous.IsPresent2` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.IsPresent` |
| 7 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:CantPlayLand` |
| 7 | 4 | 04. Subjects, Selectors & Targets | `defined:ChosenCard` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPosition` |
| 7 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenToughness` |
| 7 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Graveyard` |
| 7 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:defined` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.Condition` |
| 7 | 1 | 10. Other Per-API Parameters | `param:GenericChoice.FallbackAbility` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMin` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMax` |
| 7 | 3 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatOptionalForEachPlayer` |
| 6 | 6 | 08. Costs, Mana, Flow & Other Statics | `unless:per-counter` |
| 6 | 3 | 10. Other Per-API Parameters | `param:AlterAttribute.Activate` |
| 6 | 6 | 10. Other Per-API Parameters | `param:Pump.CanBlockAmount` |
| 6 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlSpell` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTriggerExecute` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTrigger` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `valid:kicked 1` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `valid:kicked 2` |
| 6 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OptionalDecider` |
| 6 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeCast` |
| 6 | 2 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidSource` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredActivator` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `valid:cmcLEY` |
| 6 | 5 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.expr` |
| 6 | 5 | 04. Subjects, Selectors & Targets | `valid:Teamwork` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddReplacementEffect` |
| 6 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTwice` |
| 6 | 6 | 05. Expressions, Counts & Amounts | `count:PlayerCountPropertyYou` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `trigger-param:ChangesZone.CheckOnTriggeredCard` |
| 6 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestAltSVar` |
| 6 | 4 | 10. Other Per-API Parameters | `param:CopyPermanent.AtEOTTrig` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberNewCard` |
| 6 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPlayLand` |
| 6 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:defined` |
| 6 | 4 | 10. Other Per-API Parameters | `param:Animate.Optional` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRemembered` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:player` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:unexpected` |
| 6 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Play.nothing-remembered` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveAllAbilities` |
| 6 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterNum2` |
| 6 | 5 | 10. Other Per-API Parameters | `param:CopySpellAbility.NonLegendary` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedSource` |
| 6 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Library` |
| 6 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCardTypes` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `param:Continuous.Condition` |
| 6 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Targeted` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `defined:Sacrificed` |
| 6 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Draw` |
| 6 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeType` |
| 6 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberObjects` |
| 6 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBExile` |
| 6 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.TgtPrompt` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Repeat.MaxRepeat:missing` |
| 5 | 4 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionCheckSVar` |
| 5 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.Imprint` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.Controller` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Graveyard` |
| 5 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachedTo` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `valid:Opponent` |
| 5 | 3 | 11. Unclassified | `value:Clone.ChoiceZone` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilUnattached` |
| 5 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.DefinedCards` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `condition:EnduringStory` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.FirstCombat` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveExile` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell.Aura` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:valid-sa` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.All` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.RememberObjects` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `count:AffectedX` |
| 5 | 5 | 01. Condition & Activation Timing Gates | `condition:after-dealdamage` |
| 5 | 4 | 11. Unclassified | `trigger-cost:Forage` |
| 5 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Library` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersAmount` |
| 5 | 2 | 10. Other Per-API Parameters | `param:ChangeTargets.DefinedMagnet` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `token-param:Token.RememberTokens` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `expr:DealDamage.NumDmg` |
| 5 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceOptional` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.(none)` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Vote.Choices` |
| 5 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Shuffle` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:Intensify` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenPower` |
| 5 | 3 | 01. Condition & Activation Timing Gates | `condition:after-dig` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `defined:Pump.AttachedBy Sacrificed & Valid Creature.sharesCreatureTypeWith AttachedBy Sacrificed` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCreatureTypes` |
| 5 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.ValidCards` |
| 5 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-token` |
| 5 | 0 | 05. Expressions, Counts & Amounts | `zone:ChangeZone.ChangeNum` |
| 5 | 5 | 05. Expressions, Counts & Amounts | `param:Sacrifice.ChangeNum` |
| 5 | 4 | 11. Unclassified | `unattach:defined` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SurpriseETB` |
| 5 | 4 | 04. Subjects, Selectors & Targets | `valid:withoutSuspend` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:combat` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Hand` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:CastSa Spell.MayPlaySource` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `trigger:NewGame` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `delayed:ability-line` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:zone-set` |
| 5 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Secretly` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `param:PutCounter.Chooser` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Draw.Reveal` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `param:Amass.RememberAmass` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.TriggerController` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintOnHost` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:dealtDamageToYouThisTurn` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:Spell` |
| 5 | 4 | 01. Condition & Activation Timing Gates | `trigger-param:Drawn.Static` |
| 5 | 5 | 05. Expressions, Counts & Amounts | `count:CastSA` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeNum.expr` |
| 5 | 2 | 10. Other Per-API Parameters | `param:SetState.Choices` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:ExiledWithEffectSource` |
| 5 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:AssignGroup` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCMC` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnyNumber` |
| 5 | 1 | 01. Condition & Activation Timing Gates | `condition:after-peekandreveal` |
| 5 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-discard` |

## 9. Long Tail: Real Blocking Rules Affecting 1–4 Faces (2468 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseOpp` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OneOff` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:PreventDamage.PreventionSubAbility` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.ShieldEffectTarget` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `trigger-param:CounterAddedOnce.ValidPlayer` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `grants:Triggers.zone:Exile` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:destination` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:NoCleanupDamage` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddColor` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:GameWin` |
| 4 | 3 | 03. Continuous, Layers, Durations & Grants | `param:Animate.AtEOT` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SearchedLibrary` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:MakeCard.Tapped` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBTapped` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:cmcChosenEvenOdd` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `param:Assimilate.Defined` |
| 4 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-shape` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTypesFrom` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Choices-with-subject` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Plotted` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:LookAt` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `count:ValidLibrary` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.Static` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:IsGoaded` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLTY` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:PayCumulativeUpkeep` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:!ChosenCard` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Discarded.TriggerController` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:TurnBegin.Static` |
| 4 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ValidCards` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Graveyard` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenPlayer` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedKeywordsZone` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedRestrictions` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Untap` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `repeat:LoseLife.ConditionCheckSVar.expr` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:CantBeCast.Caster` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `condition:after-draw` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GainOwnership` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.OptionalDecider` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-mana:unread` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Destination` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Origin` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-sacrifice` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:ValidAll` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:CopyPermanent.Choices` |
| 4 | 1 | 10. Other Per-API Parameters | `param:DealDamage.Announce` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestinationAlternative` |
| 4 | 3 | 10. Other Per-API Parameters | `param:DealDamage.ReplaceDyingDefined` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:imprinted` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ThisDefinedAndTgts` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Surveil.Amount` |
| 4 | 4 | 01. Condition & Activation Timing Gates | `param:ChangeZone.CheckSVar` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:X` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-cost-only` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Attacking` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:validtgts` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:PutCounter.CounterNum` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Bookkeeping.ForgetObjects` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `trigger-param:LosesGame.ValidPlayer` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Hand` |
| 4 | 4 | 10. Other Per-API Parameters | `param:RollDice.Modifier` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.ChangeNum` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OptionalDecider` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Regenerate.RegenerationAbility` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.ValidCause` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Explore.Num` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Stack` |
| 4 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddHiddenKeyword` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `count:Presence_Dragon` |
| 4 | 4 | 10. Other Per-API Parameters | `param:RepeatEach.DefinedCards:ChosenCard` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdjustLandPlays` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ActivateAbilityAsIfHaste` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:prowled` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentNames` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TriggerController` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetName` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ExileWithCounters` |
| 4 | 3 | 10. Other Per-API Parameters | `param:GainControl.AddKWs` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLEY` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ExileFaceDown` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Library` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Fight.ReplaceDyingDefined` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceExile` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Protection.Gains` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `defined:AlterAttribute` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Sideboard` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:grant` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn` |
| 4 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.TokenAttacking` |
| 4 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:UnlockDoor` |
| 4 | 2 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.StaticEffect` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GameLoss` |
| 4 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZoneAll.ChangeType` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `animate:target-count` |
| 4 | 0 | 11. Unclassified | `CantBlock` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Stack` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `trigger-param:Taps.ValidPlayer` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Pump.Radiance` |
| 4 | 0 | 10. Other Per-API Parameters | `param:GainControl.Choices` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithTotalCMC` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTargeted` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Seek.ImprintFound` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.CheckSVar` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.SVarCompare` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:ThisTurnActivated_Activated` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.after-iteration` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `param:TapAll.Defined` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:Devoured` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ValidSupportedCopy` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomNum` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomCopied` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnPhasedIn` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Phases.PhaseInOrOut` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Bookkeeping.RememberZone` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidMode` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidSpellAbility` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedPiles` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Separator` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedToPlayer` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.GameActivationLimit` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamage` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `targets:MoveCounter` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:MoveCounter.ValidSource` |
| 3 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.nested` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:LastStateGraveyardWithFallback` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `branch:after-changezone` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.RandomKeyword` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Saddled` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:flash-cost-only` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `expr:Draw.NumCards` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Collected` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Continuous.AddColor` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantPayLife` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Imprinted` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithTotalCMC` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.TriggeredCounterMap` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidActivatingPlayer` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Exile` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:2` |
| 3 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.AddColors` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `param:Destroy.CheckSVar` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Animate.Name` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OptionalPrompt` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalOptionalVote` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-Land` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:MostProminentCreatureType` |
| 3 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.ChooseOnlyOne` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Enlisted` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.Separator` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Self & Targeted-without-target` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Mana` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:ChoosePlayer.ValidTgts` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.IsSingleTarget` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:Activations` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:attacking Opponent` |
| 3 | 3 | 10. Other Per-API Parameters | `param:Pump.CanBlockAny` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Announce` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveArtifactTypes` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `param:Shuffle.ValidTgts` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantCrew` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:reveal` |
| 3 | 3 | 10. Other Per-API Parameters | `param:DealDamage.Radiance` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Prevent` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.AddCounters` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.Destroy` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Exactly` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.Secretly` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Bargained` |
| 3 | 3 | 10. Other Per-API Parameters | `param:PutCounter.CounterNumPerDefined` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `condition:after-removecounter` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AllowRepeats` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLifeYou` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackIfHaste` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCopied` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:MostCardName` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.AmountFromVotes` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SameNameAsEach` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRegeneration` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.DefinedKW` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.TargetedPlayerCtrl` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ExiledWithSource` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustTarget` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Destroyed` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.PlayerChoices` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.CardChoices` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Continuous.TopCardOfLibraryIs` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChooseSource.RememberChosen` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteCard` |
| 3 | 3 | 03. Continuous, Layers, Durations & Grants | `param:ChangeText.Duration` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Phase` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:UntapAll.Defined` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.EnchantedBy` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLEX` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberEach` |
| 3 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Continuous` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredTargetController` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:Effect.CheckSVar` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Battlefield` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Phases.AllValid` |
| 3 | 0 | 11. Unclassified | `granted:unless:cost:DefinedCost_Self` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetToughness` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetPower` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.AddTypes` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:TwoPiles.ValidTgts` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MinTotalCMC` |
| 3 | 3 | 10. Other Per-API Parameters | `param:Scry.Optional` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Library` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `param:Mana.ActivationZone` |
| 3 | 1 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetValidTargeting` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Vote` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.DBCopy` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<X>` |
| 3 | 3 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.RemoveConditionSVar` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Battlefield` |
| 3 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<4>` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:amount` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Command` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Exile` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Charm.Chooser` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionDefined` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `static:Panharmonicon:param:Panharmonicon.ValidTarget` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `targets:DestroyAll` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Effect.OpponentTurn` |
| 3 | 3 | 11. Unclassified | `trigger-cost:X R` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Defined` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.remembers` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:zone:Hand` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Battlefield` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.expr` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.StaticAbilities.expr` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:blockedThisTurn` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `condition:Remembered-without-producer` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreHexproof` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Incubate.Times` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredTarget` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.Mode` |
| 3 | 1 | 11. Unclassified | `choosenumber:bounds` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlay` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.TriggeredObjectLKICopy` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlockBy` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.NumCards.expr` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Bargain` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `repeat:CopyPermanent.Defined` |
| 3 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `copy:exceptions` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ManaRestriction` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumAtt` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumDef` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ChangeSingleTarget` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Remembered-without-producer` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Tapped` |
| 3 | 1 | 10. Other Per-API Parameters | `param:GainControl.Optional` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:GainControl.Chooser` |
| 3 | 0 | 10. Other Per-API Parameters | `param:GainControlVariant.ChangeController` |
| 3 | 0 | 10. Other Per-API Parameters | `param:GainControlVariant.AllValid` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Highest` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:flash` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.expr` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:sneaked` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:Clone` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:PreventDamage` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:escaped` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.ChangeNum` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:types` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:CopyPermanent.WithCountersType` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Library` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SeekAll` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedRestrictions` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedKeywordsZone` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounter.EachExistingCounter` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeCombatants.Attacking` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted.ExiledWithSource` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayLife` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.TargetValidTargeting` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopyPermanent` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:hasManaAbility` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Battlefield` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.Remembered-without-producer` |
| 3 | 0 | 11. Unclassified | `choosedirection:unused` |
| 3 | 3 | 03. Continuous, Layers, Durations & Grants | `type:AllNonBasicLandType` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Phases.WontPhaseInNormal` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEnchanted` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Targeted` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:You` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.RLoseLife` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:toughnessLTX` |
| 3 | 2 | 10. Other Per-API Parameters | `param:ReduceCost` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithSameCreatureType` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `amount:X` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgSelf` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDown` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantSacrifice:cause:SpellAbility.OppCtrl` |
| 3 | 0 | 11. Unclassified | `Sorcery` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:Drawn.ValidPlayer` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `amount:UrzaAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.TriggeredOwnAbility` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidDestination` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.Opponent:each of your opponents` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:MostProminentCreatureTypeInLibrary` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedOwner` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.nested-condition` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveCounterAll.ValidZone` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.SetChosenPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.Controller` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberChanged` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesPlotted` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:Discover.Num` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlayPlayer` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature.inZoneGraveyard:creature card in a graveyard` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Branch.TargetType` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceType` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attach:targets` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:ChangeText.ChangeTypeWord` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PlayerTurn` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith Remembered.ExiledWithSource` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:BorderColorSilver` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.with-ValidTgts` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.Targeted` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.IsRemembered` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Mana.CombatMana` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.NextTurnForEachPlayer` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `param:LoseLife.NumCards` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ImmediateTrigger.Secondary` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Origin` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `targets:TargetOnly.Origin` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.Condition` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Pump.ThisDefinedAndTgts` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.remembers-player` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:exile-alone` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:ManaReflected.SubAbility` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-mana:param:TapsForMana.IsPresent` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBReplace` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CanTargetOtherCondition` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attacking ChosenPlayer` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Cloak.Shuffle` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Remembered-without-producer` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-surveil` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ChosenPile.expr` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChoosePlayer.Choices` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.UnchosenPile.expr` |
| 2 | 0 | 11. Unclassified | `granted:grant:Mana.rider` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `granted:param:Mana.SubAbility` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyardValid` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyard` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.TargetsValid` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTargetedPlayer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.expr` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Pump` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Support` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Continuous.RemoveArtifactTypes` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:Spawner>Sacrificed` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealedDraw` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Discard.Player.NotedForDiscard` |
| 2 | 2 | 10. Other Per-API Parameters | `param:PutCounter.RemovePhase` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTargetedUntaps` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `repeat:Draw.ConditionCheckSVar.expr` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCardOwner` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:DealDamage.TargetsWithDefinedController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedLKI` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:1` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenBlocking` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `param:ChangeZone.Amount` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChoiceZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.ExcludeChosen` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Scry.ValidTgts` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-genericchoice` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Charm.ChoiceRestriction` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.LibraryPosition` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Effect.PlayerTurn` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Command` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCardLKICopy` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.ThisTargetedPlayer` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:YouFaceDilemmaThisTurn` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:2` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:Remembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Clash.RememberClasher` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:condition` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Activation` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionCheckSVar` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GameDrawn` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.AttachedTo` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FromBottom` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:cmcEQY` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DiscardOne` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Commander` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Command` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Effect.UnlessAI` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ShowCardToActivator` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:FlipOntoBattlefield` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberCopies` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTarget` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.ValidCause` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:RemoveAnyCounter<1/Any/Permanent>` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Token.TokenAmount` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VotePlayer` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MustAttack` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Exploit` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:NumLoyaltyAct:selector:EffectSource` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.NumLoyaltyAct` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber.amount` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidZone` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TargetMin` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TgtZone` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:targets` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountOpponents` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:PumpAll.Defined` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `branch:after-draw` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Remembered` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Foretelling` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Vote.VoteSubAbility` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteMessage` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Token.Condition` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.OptionalDecider` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Player.EnchantedBy` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownSetType` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownToughness` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownPower` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbilityTargets` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttackUnless` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:Pump.ValidLibrary Creature.TopLibrary_Creature+YouCtrl` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:Effect.AtEOT` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Combo Any` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `selector:DirectlyAbove` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Sacrifice.ValidCard` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.WithTotalPower` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedController` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Unimprint` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.ChooseOrder:targeted` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDamage` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Umbra armor` |
| 2 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.AddStaticAbilities` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-genericchoice` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Library` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Dig.RememberRevealed` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ParentTargetedController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.Secondary` |
| 2 | 2 | 10. Other Per-API Parameters | `param:EndOfTurn.ConditionActivationLimit` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-storesvar` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Targeted` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ActivateAbility` |
| 2 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.EachExistingCounter` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsValidAbilities` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ManaConversion` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.isCastFaceDown` |
| 2 | 1 | 11. Unclassified | `zone-keyword:Foretell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:zone:Stack` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:source:Spell` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:powerGTX` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.StartingWith` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `selector:dealtDamageToOppThisTurn` |
| 2 | 0 | 11. Unclassified | `granted:static:Panharmonicon` |
| 2 | 0 | 11. Unclassified | `granted:static:Panharmonicon:param:Panharmonicon.ValidZone` |
| 2 | 1 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidZone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsIsland` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:param:Panharmonicon.ValidZone` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-token` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.TriggeredDefendingPlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.EachVote` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:effect-zone.Command` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.SVarCompare` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.CheckSVar` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcLTX` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:powerGTY` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.You` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseOut` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:GainLife.LifeAmount` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Foretold` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ExiledByYou` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:CollectEvidence` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:Evolve` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.(none)` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Continuous.RemoveCreatureTypes` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ImprintCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedRandomly` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Random` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ChoosingPlayer` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:damage-in-same-resolve` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:DamageDoneOnce` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:DamageDone` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:IncreaseCost` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:cond:Relative` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.YouCtrl` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.AttachedTo` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.expr` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Activated.Equip` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-choosecard` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:ReorderZone` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.after-effect` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.TriggerController` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.CheckSVar` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.DefinedPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Chooser` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LeaveBattlefield` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Effect.RememberObjects` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:TopOfLibrary` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:Creature+YouCtrl` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-sacrifice` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:3` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `targets:Goad.defined` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Manifest.Shuffle` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMoreLifeThanEachOther` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DelayedTrigger.RememberObjects` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.WithCountersType` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.StrictAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberNumber` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayReduceCost` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceReveal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DefinedExiler` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.IsRemembered` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Counter.DestroyPermanent` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.RandomOrder` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberLKI` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.nothing-remembered` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:set-shape` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Seek.DefinedCards` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `token-param:Token.RememberSource` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTZ` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Command` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Attacking` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SplitDamage` |
| 2 | 2 | 11. Unclassified | `mana-x:X Any` |
| 2 | 0 | 11. Unclassified | `granted:defined:OriginalHost` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:grant:static-param:Continuous.AddTrigger` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberObjects` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedPlayer` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.EffectSource` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Prevent all combat damage that would be dealt by CARDNAME.` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Special LastNotedType` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberCostMana` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsTriggerAbsOf` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQX` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Remembered.stale` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.IsRemembered-without-producer` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DamageAll.ValidCards` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.WithCountersAmount` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `token-param:Token.WithCountersType` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ForgetObjects` |
| 2 | 0 | 11. Unclassified | `You` |
| 2 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.DefinedTarget` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.source` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomCopied` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AnySupportedCard` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantSacrifice` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-copypermanent` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBTap` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Graveyard` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBTrigger` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `shape:noTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Remembered` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberPlayed` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:SpellAbilityCast.ValidCard` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ManaReflected` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:reflect-valid:Defined.Self` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonVehicle` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:PeekAndReveal.Defined` |
| 2 | 2 | 10. Other Per-API Parameters | `param:TargetOnly.ValidAfterStack` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DestZone2Optional` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:X` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy DelayTriggerRemembered` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:$CardTypesPermanent` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.ParentTarget` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.NumCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.Choices` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.ChoiceZone` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:chooser` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:LeftBattlefieldThisTurn` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveLibrary` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.UpcomingTurn` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:DrawFromBottom` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.Remembered-without-producer` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:LoseLife.ForgetOtherTargets` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.cost` |
| 2 | 1 | 10. Other Per-API Parameters | `param:GenericChoice.Guess` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Draw` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:pt` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Pump.ValidCard` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.PresentZone` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CombatDamageNegatePower` |
| 2 | 0 | 11. Unclassified | `CantBeActivated` |
| 2 | 0 | 11. Unclassified | `CantAttack` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:GainLife.LifeAmount.expr` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Battlefield` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Graveyard` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Library` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Exile` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Hand` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:ThisTurnCast_Card` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesLimitPerTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShuffleChangedPile` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.TokenAttacking` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeBeamedUp` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRememberedBeforeLoop` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DealDamage.OptionalDecider` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetsSingleTarget` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.ValidTgts` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.OneOff` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Attached.Static` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CountersRemain` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:EACH Creature & Land` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredCrew` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Tap.ConditionPlayerDefined` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceAny` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingYouOrYourPW` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.Static` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Mana.Activation` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountPlayers` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveKeyword` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ExcludedOrigins` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBImmediateTrigger` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-revealhand` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.DefinedCards` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.Defined` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQChosen` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.WithCountersAmount` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.StaticCommandSVarCompare` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.StaticCommandCheckSVar` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:StaticCommandCheck` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `choose:color-shape` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Manifest.Defined` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbility` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredSpellAbilityTargets` |
| 2 | 2 | 10. Other Per-API Parameters | `param:GenericChoice.DamageMap` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberAffected` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:effect` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.wasDealtExcessDamageThisTurn` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Remembered-without-producer` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.HeadsSubAbility.expr` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.Flipper` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.AllCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacEachValid` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Clone.CloneZone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:NameCard.ValidTgts` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.ValidCards` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Exile` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:operand` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.Condition` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:Foretold` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TapAll.TapperController` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.CheckDefinedPlayer` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidSA` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-putcounter` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberSearcher` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ExiledWithSourceLKI` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.ExiledWithSourceLKI` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeTargets.Chooser` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Shuffled.ShuffleFromEffect` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsGoaded` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachAfter` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ManaConversion` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.restricted` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:spectacle` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Animate.RememberObjects` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:UntapAll.CheckSVar` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:AddTurn.NumTurns` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:hasNonManaActivatedAbility` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Hand` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:surged` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `newController:Targeted` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:SpellTargeted` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedController` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Evolved` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<1/Player.Activator>` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:GainLife:Player.Other` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Attacker` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenTypes` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenColors` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:NumDamageThisTurn` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Mana.Amount` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:ManaRestriction` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.ConditionZone` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfDefined` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `repeat:ChangeZone.ConditionCheckSVar.expr` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Phases` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `colors:All` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantGainLife` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:DamagedBy Equipped` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:PlayerMustAttack` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPutP1P1` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredCardLKICopy` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:LandPlayed.Static` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.All` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Clone.GainThisAbility` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.WithDifferentPowers` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Instant` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardPower` |
| 2 | 0 | 11. Unclassified | `Creature` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:effect-zone.Command` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:ValidKeyword` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Player.NotedForStargate` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.NotedForStargate` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:TapPowerValue:ValidSA$ Activated.Station` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:!copiedSpell` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.DefinedPlayer` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackDefender` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.TriggerController` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Effect` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseIn` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Draw.Upto` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownSetType` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/M1M1/Creature.YouCtrl/a creature you control>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `selector:harnessed` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Harnessed` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.CheckDefinedPlayer` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:blockedBySourceLKI` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:PumpAll.CheckSVar` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetChanged` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Convoked` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredPlayer>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:Player.EnchantedBy` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Dalek` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:TargetedOrController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `newController:RememberedController` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Emerged` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBy Creature.Pirate GE3` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Crewed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Mentored` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Blocking` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageReplace` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameAetherSearcher` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Hand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Teamwork` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.numTargets EQ1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeSuspected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.RandomKWNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AladdinDraw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidExile Card.Creature+YouOwn+counters_GE1_MEMORY` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:Devotion` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-explore` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.attackedBySourceThisTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:CantBeCast.cmcGT` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantChangeDayTime` |
| 1 | 0 | 11. Unclassified | `granted:valid:NotDefinedOriginalHost` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Untap.ConditionZone` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.FromDraftNotes` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.FromDraftNotes` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer$DamageToOppsThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setHML` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredCardOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:YouCtrl$CardTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.MorphChoice` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:enlistedThisCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterMapValues` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Dig.StaticEffect` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AnimateAll.CantHaveKeyword` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsSpellAbilityTargets` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsMoreLand` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForWar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForPeace` |
| 1 | 0 | 11. Unclassified | `granted:count:OriginalHost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:SacrificeAll.Controller` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<X/Permanent>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:SearchedLibrary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Tutor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Pump.Condition` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:GW` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.ParentTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Attach.Valid Dwarf.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ExchangeControl.Optional` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeText.ForbiddenNewTypes` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:Pump.CounterNum` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PresentZone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.PresentCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.IsPresent` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Spells and abilities you control can't cause you to search your library.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:PayLife.ExileTop` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseType.ValidTgts` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-CreatureInTargetedDeck` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `target:ambiguous` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.RelativeTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.CardController` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices-parent-target` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Assembly-Worker` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreShroud` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ElementalBend` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:DealDamage.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.OnlyNewKind` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.Opponent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Cascade.DBLand` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromGame` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Amass.Defined` |
| 1 | 0 | 11. Unclassified | `trigger-cost:X W U U` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.YourTeam` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.ChosenType-without-target` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:ImprintedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ChoosePlayer.Choices.Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Bookkeeping.TriggeredSourceLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.RememberedLKI.ControlledBy ChosenPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-discard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CrewedBySourceThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.PlusRoll` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Creature.NotedType` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedByTarget` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseCT` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Read ahead` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.UnlessAI` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TapsForMana.PresentDefined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy NextOpponentToYourLeft` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Protection.Radiance` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attacking` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:ReduceCost` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Cloak.Tapped` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ImmediateTrigger.ValidTgts` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Collected` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithDifferentNames` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `expr:StoreSVar.Triggered` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ChosenColor:chosenColor:Aura.ControlledBy Player.PlayerUID_HostCardControllerUID` |
| 1 | 0 | 11. Unclassified | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:untapYType<1/Land.OppCtrl/land>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RollDice.IgnoreLower` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Play.Condition` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Untap.RepRemoveCounter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:Panharmonicon:condition:param:Panharmonicon.Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:Panharmonicon:condition:condition:EnduringStory` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CanAdapt` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RevealHand.Spawner>TriggeredTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Count$CountersRemovedThisTurn ENERGY You` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TotalDamageThisTurn` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:3` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 R\NumTimes>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgYou` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-mill` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveNonManaAbilities` |
| 1 | 0 | 11. Unclassified | `granted:svar-missing:ConvertedManaCost` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:X:::XAlternative$ Number$ConvertedManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithCounters` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Hero` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterPlayerAddedAll.ValidObjectToSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.ValidStack SpellAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsPermanent.namedBonder's Ornament` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:ChangeZoneAll.ChangeNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileFromLibInstead` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantRegenerate` |
| 1 | 0 | 11. Unclassified | `granted:static:CantRegenerate:card:DamagedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.NamedCard+OwnedBy Player.Chosen` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mill.UnlessAI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorSilver` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorWhite` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorBlack` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlock` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantTransform` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Token.IsPresent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ImpactCounters` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVote` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.SacValid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddMana<1/R>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMax` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Animate.Condition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:canProduceManaColor Colorless` |
| 1 | 0 | 11. Unclassified | `granted:param:DelayedTrigger.OptionalDecider` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.Spawner>TriggeredSpellAbility` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopySpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredSpellAbility` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclaredOneTarget.AttackedTarget` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.AltChoiceForEach` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:PermanentNoncreature` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `selector:OwnerDoesntControl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.ChoiceOptional` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillTwice` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Animate.ConditionCheckSVar` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:CounterRemovedOnce.Static` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt to CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManaAdded` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChangeZoneAll.LibraryPosition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Revealed` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedPlayer & RememberedCard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.ForColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.ControlAndNot` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-destroyall` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DeclareBlocker.DBCamouflage` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:param:ChangeZone.Amount` |
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.ChoiceZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseP` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.TriggeredObjectLKICopy` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ManeuverDmg` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ThisTargetedCard & ThisTargetedPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.XAnnounceTitle` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidSideboard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CaromDmg` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.withMoreLandsThanYou` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:CaseSolved` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Activation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:EachDamage.defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsSolved` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:MayLookAt:maylookat:param.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.DBReplace` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.Activation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Creature.YouOwn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Flashback` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell.Flashback` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NoRegenValid` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Blocks.Static` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dig` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Fabricate:1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.NoteDoubles` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.SubsForEach` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseCard.EachDifferentPower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:AffectedX` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSameStoredRolls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.StoreResults` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.RerollResults` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DistinctUnlockedDoors` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.AddStaticAbilities` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQY` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:+X` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageSourceInstead` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RollDice.RememberHighestPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RollDice.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.Opponent+IsRemembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredCardLKIController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Special EachColoredManaSymbol_Milled` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTargetRestriction` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:FacesDilemma.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Notify` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseNumber.ValidTgts` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ChangeType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Token.CheckSVar` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.Vampire+sharesNameWith Remembered.ExiledWithSource` |
| 1 | 1 | 11. Unclassified | `unparsed` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.DifferentResults` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:setARN` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:setARN` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:setARN` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:PutCounter.Monstrosity` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Sacrificed` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.Duration` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.Adamant` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:AdvanceCrank` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidBattlefield` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidCommand` |
| 1 | 0 | 11. Unclassified | `granted:replacement:GameWin` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.AddReplacementEffect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Triggered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesPermanentTypeWith` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ConditionYouCastThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEnchanted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberChanged` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:MakeCard.Amount` |
| 1 | 0 | 11. Unclassified | `granted:selector:Communicator` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:OptionalAttackCost:param:OptionalAttackCost.IsPresent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:NumLoyaltyAct:param:NumLoyaltyAct.OnlySourceAbs` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageCreature` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from NotCommanderColorID` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.LibraryPosition` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CastSinceBeginningOfYourLastTurn_Card` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ExchangeControl.TargetsWithSharedCardType` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Self & Spawner>TriggeredAttackerLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnEachOther` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.ChangeValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Forage` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Destroy.ConditionCheckSVar` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:RemoveCounterAll.CounterNum` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.Bookkeeping` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.DestroyAll` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Card.YouOwn` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Count` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.Duration` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<Y/Card>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:AttackerUnblockedOnce` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.CracklingEgress` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.ETBYourCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy RememberedController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberAmount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CastSA>Collected` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith TopOfLibrary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.!CardOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `shape:targetAndDefined` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTurnEntered_Graveyard_from_Library_Card` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileTop` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Surge` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:CollectEvidence<3>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWithAll Tapped` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo ColorID` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UniqueType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:lowestCMC` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeControlVariant` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CardBasePower` |
| 1 | 1 | 10. Other Per-API Parameters | `param:TargetOnly.Choices` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `affected:Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attacking EnchantedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Attach` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NameNotEnchantingEnchantedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCopy.ValidActivatingPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:activator:Player.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.!EnchantedBy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:GainLife.Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Vote.Zone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.GainControl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownSetType` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownToughness` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.UnlessColor` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:SharesColorWith TriggeredProduced` |
| 1 | 0 | 11. Unclassified | `CantPlayLand` |
| 1 | 0 | 11. Unclassified | `CantBeCast` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.DirectRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.YouOwn+Dragon` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `selector:counters_GEX_CHARGE` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.NumRandomChoices` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-makecard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.Opponent.LostLifeThisTurn GE3` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.ChosenCardController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberObjects` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OwnedBy EnchantedController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:NonTargeted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:ChangeZone.TriggeredNewCardLKICopy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChangeZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.OptionPrompt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Clone.CloneTarget` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Optional` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainLife.Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Revolt` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:PayLife<1>:Pay 1 life.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.CombatDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForDiversion` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Animate.Cost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.RemoveAllAbilities` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.InvertValidCause` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You assign combat damage of each creature attacking you.` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageControllerInstead` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter.ReduceLoss` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Tap.OpponentTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:definedcards-shape` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesAllCardTypesWithOther Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mill.ShowMilledCards` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.ShowSacrificedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLE0` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Clone.ImprintRememberedNoCleanup` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Card.TriggeredSources>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Valid Creature.YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:yardGreatestPower` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.Battlefield` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo Chosen` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Spawner>TriggeredCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.TappedLandForManaThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:Remembered.Plains` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:YouScryThisTurn` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-charm` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreHexproof` |
| 1 | 0 | 11. Unclassified | `granted:trigger-cost:Sac<1/Artifact.NotDefinedOriginalHost/another artifact>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPhaseIn` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextEndStep` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-reader` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.OriginalHost.inZoneBattlefield` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Opponent.wasDealtDamageThisGameBy Self` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Disguise:CardManaCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.controlsCreature.White_GE1` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.BecomeDino` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Plotting` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Branch.nested` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.DigNum.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:UntapAdjust:Permanent:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:Player.Opponent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Phase.CheckDefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:condition:Ferocious` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:param:CastWithFlash.Condition` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfReach` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPump` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Sac` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlaySnowIgnoreColor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Foretell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Counter.TargetsWithControllerProperty` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithControllerProperty` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRemoveCounter` |
| 1 | 0 | 11. Unclassified | `granted:static:Panharmonicon:mode:RoomEntered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ImprintLast` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.AddKeyword` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMax` |
| 1 | 1 | 10. Other Per-API Parameters | `param:UntapAll.ControllerUntaps` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from cardColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.IsPresent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Valid Card.EnchantedBy` |
| 1 | 0 | 11. Unclassified | `value:CopyPermanent.TokenAttacking` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:attacking TriggeredAttackedTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinMod` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory ExileFromGrave<2/Card>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.NoRepetition` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Living Weapon` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionPresent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Special EnchantedManaCost` |
| 1 | 1 | 11. Unclassified | `trigger-cost:X W U B` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Scry.Draw` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OneOff` |
| 1 | 0 | 11. Unclassified | `granted:static:CantAttack` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantAttack` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TypeList` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Behold<1/Elf>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:G` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:PreventDamage.target` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.GameActivationLimit` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigPrepare` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:cmcEQChosen` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from colorsYouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ImprintedController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `granted:param:ChangeZone.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.Transform` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.EnduringRevealTop` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:ChosenPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SurveilNum` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Counter` |
| 1 | 0 | 11. Unclassified | `granted:param:Counter.ConditionWouldDestroy` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attached.TargetRelativeToSource` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:UntilSourceUnattached` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersPlacer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.UseOriginalHost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ExileTwo` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:ProtectionColor` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ForetoldCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Cloak.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CanBeSacrificedBy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:WitherDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Convoked` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcGTY` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.DefinedLandwalk` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeTextBox` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Incubate.Defined` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Static.MorphUp` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.SpecifyCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canReceiveCounters P1P1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canBeTurnedFaceUp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.UnmatchedAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.MatchedAbility` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-mana:defined:TriggeredCardController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:surveilledThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:Play.Defined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.Spawner>TriggeredTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:Fight.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsEnchantment` |
| 1 | 0 | 11. Unclassified | `controlsArtifact` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.IncludeSpellsOnStack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainLife.ChosenCardController` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChooseCard.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.ChosenCard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRememberedController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:DamagedBy` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerCountMax` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.NotFirstLand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase.DBGainLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:greatestCMC_Creature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PlotZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:inZoneLibrary` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:CanBeTargetedByTriggeredSpellAbility` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CopyCost:count:ChosenSize` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Protection` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targets:TapAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `static:Panharmonicon:param:Panharmonicon.ValidSource` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:param:Panharmonicon.CombatDamage` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:DamageDealtOnce` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:DamageAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Opponent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CorrectedSelf` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.WinSubAbility.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TwoPiles.TriggeredPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:param:CastWithFlash.Phases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:param:CastWithFlash.PlayerTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DivideEvenly` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.Spell` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedObjects` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ToHand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OneOff` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.OneOff` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.attackedWithCreaturesThisTurn` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Firebending:2` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.hadToAttackThisCombat` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainLife.ConditionCheckSVar` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:svar-depth` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Prevent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedOrController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordCARDNAME count as Flame Burst.` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedCost_Remembered_Minus2` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Permanent.YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Bookkeeping.Enchanted` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.TokenReplace` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Animate.RememberTargets` |
| 1 | 0 | 11. Unclassified | `Card.baseLoyaltyEQX` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.powerEQX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQX` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ReduceAmount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredFighterLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:several-picks` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayLife` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Exile<1/Creature>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `replacement:Draw.CheckLoseCondition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDmg` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExiledMoveToGrave<1/Card.ExiledWithSource/card exiled with CARDNAME>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.SetColor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.TargetedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.WhileKeyword` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredSourceController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExileCreature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AlterAttribute.RememberAltered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredCards` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.FlipCoin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Untap.RepRemoveCounter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Shuffle.ConditionCheckSVar.expr` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Warp` |
| 1 | 0 | 11. Unclassified | `Equipment` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Aura` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bushido:X` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:gotBlockedThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptionalDecider` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DraftNotesHighest` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:StoreSVar.ConditionCheckSVar.expr` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-excludechosen` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBYourCtrl` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1:Creature.Pirate+YouCtrl:Pirate` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GeneralDmg` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SwitchBlock.RemoveFromCombat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockingTargeted` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:MaxDistinctOnStack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Opponent.IsCorrupted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DelayedTrigger.ValidCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!FullyUnlocked` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ColorlessDamageSource` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to and dealt by CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.DBAttach` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.ControlledByPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ExchangeControl.CantFizzle` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `shape:exchangeTargetCount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Incubator.token+YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Exile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ChosenPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChoosePlayer.RememberChosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ChoosePlayer.Choices.Player.!IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockedByValidThisTurn ParentTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Player.Active` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Activated.Creature+Other+namedGoblin Artisans` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.FlippedTails` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.Flipper` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberResult` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RollDamage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.ImmediateTrigger` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChooseNumber.ChooseNumberSubAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Lowest` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingSelf` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.TargetsAtRandom` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-condition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:TargetOnly.TargetsWithDefinedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredAttackers` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredBlockers` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.CantCopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Attach.Defined` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Choices` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setATQ` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ChosenCard$TotalValue Toxic` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.HasCardsInCommand_Effect.namedDamaged by Gollum; Obsessed Stalker_GE1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Unique` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcChosenEvenOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-rearrangetopoflibrary` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsCreature_EQX` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseNumber.Max.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.after-effect` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.DestAltSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DigMultiple.ImprintRest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChangeLater` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Valid Creature.Horror+YouCtrl` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:controlledby` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.BottomOfLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainLife:player:Player.EnchantedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Counter.ValidStack Spell.sharesNameWith ExiledWithSource` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.SorcerySpeed` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:SpellAbilityCopy` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `cda:param.ExcludeZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidGraveyard Creature.YouOwn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.CounterPutCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainControl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttach:param:CantAttach.ValidCardToTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DigUntil.Defined` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter.DBRemove` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Fight.ReplaceDyingExiledWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Graveyard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Library` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Stack` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Hand` |
| 1 | 0 | 11. Unclassified | `Emblem:each mana value other than ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcNEChosenNumber` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredCard` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextUpkeep` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceChosen` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:RoomEntered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.AllSuffixKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.Keywords` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:expr:DealDamage.NumDmg` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Fight.Remembered-without-producer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.HarmoniousEgress` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AnimateAll.Zone` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.ReduceCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.HarvestProduce` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$AttachedTo Aura` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.RevealFirst` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.ValidNewFace` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1\NumTimes>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HazduhrDmg` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<X/Card.token/token>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.IsTargeting Valid Creature` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Destroy` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.TapCreaturesForMana` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.RemoveCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Caster & Valid Permanent.OppCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:grant:granted:trigger-valid:Player.OriginalHostRemembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:HasDevoured` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Artifact.ControlledBy TriggeredTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Object` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-repeat` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-repeat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Equipped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredExploited` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Blitz` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainControl<1/Land.YouDontCtrl/land you don't control>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Stackable.False.remembers` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.wasDealtDamageThisTurnBySource GE10` |
| 1 | 0 | 11. Unclassified | `granted:static:AlternativeCost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:X` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.DestinationChoice` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Cleanup.ConditionPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Remembered-without-producer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Cleanup.ForgetDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesLandTypeWith Valid Land.YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.TokenRemembered` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.SacrificeAll` |
| 1 | 0 | 11. Unclassified | `granted:defined:Draw.OriginalHostController` |
| 1 | 0 | 11. Unclassified | `granted:defined:SacrificeAll.OriginalHost` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:SacrificeAll.Controller` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attacking Player` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:MakeCard.AdditionalActivationZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DealDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Draw<X/You>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredActivator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TwoPiles.KeepRemembered` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessGTZ` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant.singleTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery.singleTarget` |
| 1 | 0 | 11. Unclassified | `granted:count:YourExtraTurns` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:!OwnedBy ActivePlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedSACost_TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:NonTriggeredCardController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollPlanarDice.PlusRoll` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.Condition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CastFaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceIlluMask` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveLandTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `type:ChosenType2` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.OpponentTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RemoveFromCombat.RememberRemovedFromCombat` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberDiscarded` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTransform` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChangeZone` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:lose-abilities` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:lose-abilities:static-param:Continuous.RemoveAllAbilities` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToCause` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.ValidCause` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:SingleMaxDamageThisTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.Allies` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForDiscard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.UnblockCreaturesBlockedOnlyBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Counter.TriggeredSpellAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Self & ValidLibrary Creature.YouOwn+TopLibrary_Creature.withoutFlying` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.TriggeredAttacker` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.DoesntHaveThisAbility` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<X>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Discard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTargetedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Effect.AddSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.CounterType` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.CounterNum` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:NumCombatDamageThisTurn` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Mobilize:X` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:B PayLife<1>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice..Chosen` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:NumDamageThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredAttackerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredAttacker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredBlockerLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Unlock` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:GenericChoice.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:GenericChoice.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw..Chosen` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 W\NumTimes>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.ParentTargetedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQX` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.OppCtrl+!SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.CounterTypePerDefined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Self.nonCreature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.attackedBySourceThisCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.UseHighestRoll` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.SanctuaryEffect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.Player.NotedForHighest` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith ExiledWith` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackedYouThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.SetLoyalty` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.cmcEQX` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `delayed:ChangesZone.Origin` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Saddle:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBecomeMonarch` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.JayaMoveExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExtraCounter` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith MovedToGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ExiledCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.ExiledCards.withoutSuspend` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ChoiceNum` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.GenericChoice` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AttackVigilance` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:GiveGift` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Stack` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromSameGrave<2/-1/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Card.StrictlySelf` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OppProtect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.Remembered-without-producer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithP1P1` |
| 1 | 1 | 10. Other Per-API Parameters | `param:LoseLife.ReduceAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ValidCards` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-makecard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.FirstCombat` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddType` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RestartGame` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:FlipCoin<1>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedRestrictions` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywordsZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+turnedFaceUpThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedAndYou` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantVenture` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$CardTypes` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ValidAfterStack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Scry.ScryP1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validSA:Spell.Samurai` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:XAlternative` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Card.Legendary+YouOwn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChoosePlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesController.TriggerController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$DifferentCardManaCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:countersReceivedThisTurn_GE1_P1P1_You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `clonetarget:TriggeredTarget` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-validcards` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.CopyFromChosenName` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.LoseLifeMap` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:ChooseCard.Amount` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CultistDestroy` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToBattlefield` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.AttachedBy Sacrificed` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `gift:condition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomeMonarch.BeginTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Soulshift:N` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.CalcKeywordN` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CalcKeywordN` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.CheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:SacrificedPermanentsTypes` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Manifest.DefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Manifest` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinDoubler` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.AttachedBy Returned` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Goad.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredObjectLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:PayLifeInsteadOf:B` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Player.targetedBy` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<4/Player.targetedBy>` |
| 1 | 1 | 11. Unclassified | `mana-x:Y C` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `selector:attackedThisCombat GE3` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:blockingTriggeredAttacker` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnValid` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnAbility` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExileAnyGrave<1/Card.TriggeredNewCard> CollectEvidence<4>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToPlay` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:Reveal` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.DividedUpTo` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.DefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-addorremovecounter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcChosenEvenOdd` |
| 1 | 0 | 11. Unclassified | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.NoRedirection` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.Remembered.Creature` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:countersReceivedThisTurn_GE1_Any_You` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Connive.DBDraw` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Radiance` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Library` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.IgnoreEffectCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.IgnoreEffectCost` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Tap` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Connive.Convoked` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ImmediateTrigger.XAnnounceTitle` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `repeat:Pump.ConditionCheckSVar.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionPlayerDefined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-namecard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LoseLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonCreature+nonVehicle` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Phase.NotPlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.SourceFirstSpell` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:doesNotShareNameWith Aura.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Max` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceType` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.PresentCompare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEQX` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Exile` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcLEX` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcLEX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredTarget$LifeLostThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromMatch` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-mill` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.RaiseCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.Player.withLowestLife` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCard` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:RollDice.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.MaxRollsResults` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:WinsGame.ConditionCheckSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `cost:unknown` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Copy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:Animate.Defined` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:XGrave` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteNumber` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:selector:!blockedThisTurn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CrewSize` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.Panharmonicon` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-effect` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.Player.Opponent+!EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ChosenCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.None` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:NameCard.ValidCards` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealToAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedForMaelstromArchangelAvatar` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ZoneRegardless` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-bidlife` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:BidLife.TgtZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Counter.ConditionPlayerDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.hasTapCost` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$Converge` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamageAll` |
| 1 | 1 | 11. Unclassified | `trigger-cost:SubCounter<X/REPR>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayersTargets` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredManaCostDevotion` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.ActivationPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mana.Activator` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:SharesColorWith LastCastThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canProduceSameManaTypeWith` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.RememberedFirst` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepMangarasTome` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.BoonAmount` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantDraw:zone:Command` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-Nonbasic Land` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Announce` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.Announce` |
| 1 | 0 | 11. Unclassified | `granted:param:RemoveCounter.ChoiceZone` |
| 1 | 0 | 11. Unclassified | `granted:param:RemoveCounter.Choices` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Exiled.WhileKeyword` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AlternativeCost` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEventDmg` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.TransferActivator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:RememberedController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgMe` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:BlockTapped` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Connive.ConniveNum` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Animate.ImprintCards` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Moved.ExtraCounter` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFriends` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForMoney` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForSecrets` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlayOrEndOfCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DividerOnResolution` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:grant:granted:zone:ChangeZone.Origin.Command` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDealtOnce.AtLeastOneInstance` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.ConditionPlayerContains` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards.Other` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Instant` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.OnlyOnePoison` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Choser` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Buyback` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredDefendingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CollectEvidence<9>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPlayerDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberHighest` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith ValidLibrary Creature.YouOwn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:DefenderCtrlForRemembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.BoonAmount` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.Activator` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!hasManaAbility` |
| 1 | 1 | 11. Unclassified | `hand-size:amount.X` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.sVars` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardController$OpponentsAttackedThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChangeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:inRealZone Graveyard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberSplicedOntoCounteredSpell` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.You.CardsInHandAtBeginningOfTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.You.!CardsInHandAtBeginningOfTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Random` |
| 1 | 0 | 11. Unclassified | `granted:param:CopyPermanent.RemoveKeywords` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `granted:param:CopyPermanent.AtEOT` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTCount$CardPower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `selector:ControlledBy TriggeredAttackingPlayer` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:CopyPermanent.NumCopies` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.TokenBlocking` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Backup` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Ward:Sac<1/Permanent>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.(none)` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredLastStateBattlefieldLKICopy.Creature+ControlledBy TriggeredPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckDefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.counters_EQ0_Contract` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Artifact+ControlledBy TriggeredPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Championed` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.AdditionalActivationZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcGTX` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcGTX` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:You` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-exchangecontrol` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetingPlayer` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Stack` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-iteration` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DealDamage.Defined` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigFlip` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:nonLemur` |
| 1 | 0 | 11. Unclassified | `granted:static:RaiseCost:validTarget:You` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Toxic:9` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.Human` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:condition:Night` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:param:ReduceCost.Condition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalPower` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Discarded` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseBasic` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<1>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Equipment` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordCARDNAME count as Muscle Burst.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutAt the beginning of your upkeep` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:destroy this creature unless you pay {1} for each music counter on it` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ForEachPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Targeted-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.with-ValidTgts` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShareLandType` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Island` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterAsCopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$ChromaSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+ManaCostPartialBlue` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.Stackable` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Draw.PlayerTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:TotalTurns` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Any.wasDealtDamageThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileCards` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `expr:ChangeZone.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBReveal` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.ValidResult` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `selector:Above` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ImmediateTrigger.RememberObjects` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ImmediateTrigger.Execute.expr` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilNextEndStep` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-peekandreveal` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$DifferentColorPair` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForEachColorPair` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameNobleBanneret` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:NotedNameNobleBanneret` |
| 1 | 0 | 11. Unclassified | `granted:param:Pump.DefinedKW` |
| 1 | 0 | 11. Unclassified | `granted:defined:Pump.You` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:repeat:ChooseCard.Defined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredAttackingPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:TargetOnly.staticAbilities` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast.IsRemembered` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:BloodthirstAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:CostReduction` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:(none)` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:DisableTriggers` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:param:DisableTriggers.ValidTrigger` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Investigate.Player.withMostTypeCreature` |
| 1 | 1 | 11. Unclassified | `trigger-cost:X X` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreCreaturesThanTriggeredPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasFewerCreaturesInYardThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreLandsThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreLifeThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreCardsInHandThanTriggeredPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:TurnFaceUp.Static` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Prevent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLostAll.ValidAmountEach` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:AbilityYouCtrl` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:CopyPermanent` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextTurn` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayRaiseCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQCount$ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ManaReflected` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:YouCastThisGame` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:top-library-mixed` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from red` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Protection.Duration` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Combo AnyDifferent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mana.Each` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.RepExile` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ControlOpponentsSearchingLibrary` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomNumTargets` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TargetsAtRandom` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RandomChange` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.ExiledWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mana.Amount.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:NonOpponent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Valid Permanent.YouCtrl~Other` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenCardController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Phases.Tapped` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Reanimate` |
| 1 | 1 | 11. Unclassified | `trigger-cost:RemoveAnyCounter<3/QUEST/Permanent/permanents>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.CounterNum.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.!ManaAbility+!Loyalty` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:param:CantBeActivated.Activator` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:PeekAndReveal.Defined` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.Attacked` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.attackedYouTheirLastTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:BecomeMonarch.ValidPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:BecomeMonarch.Static` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You & Targeted` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:Equipped` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseCard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo NotedColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Add one mana of any color chosen as you drafted cards named CARDNAME.` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.Condition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedTypes` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:param:Panharmonicon.ValidTurned` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBPutCounter` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Opponent.LostLifeThisTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.AttachedBy TriggeredCardLKICopy` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepParallelThoughts` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManifestDread` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEquipped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-diguntil` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith Valid Creature.YouCtrl` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:ThisTurnAndNextTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:leastToughnessControlledByOpponent` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:MakeCard.none` |
| 1 | 0 | 10. Other Per-API Parameters | `param:MakeCard.AttachedTo` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Creature.nonArtifact` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Activator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.ValidExile Card.ExiledWithSource` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBCounters` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:InfectDamage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ExiledWith` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ABDraw` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentDefined` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentCompare` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentDefined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Surveil.IsPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Scry.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentCompare` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Play.Remembered.!ChosenCard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:FlipCoin.ValidTgts` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ColorsYouCtrl:colorsYouCtrl:Card.CardUID_HostCardUID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<Y>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+cmcLTX` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TimesMutated` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeCombatants.TargetsWithDefinedController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer$NumPowerSurgeLands` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME> 2 G G` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnteredSinceYourLastTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.Activator` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 G\NumTimes>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.Secretly` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.AbilityCount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Activated` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.Choices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:SacrificeAll.ValidCards` |
| 1 | 1 | 11. Unclassified | `choosesource:choices` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CostsHybridMana` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Branch.TrueSubAbility.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeTargets.TriggeredSourceSA` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Branch.BranchConditionSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.SetName` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseName` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCauseController` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ExchangeLife.ConditionCheckSVar` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Moved.PulmonicRep` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.ValidCause` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:leastToughness` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DrainMana.DefendingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.RemoveDamage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ValidExile Card.ExiledWithSource` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:no-affected` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CharacteristicDefining` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CheckThirdSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Teamwork` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Exile` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.OneOff` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:UntapOtherPlayer:param:UntapOtherPlayer.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Valid Creature.YouCtrl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Transformed` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:SpellAbility.numTargets EQ1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Spell.numTargets EQ1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CostsPhyrexianMana` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Right` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.LeftRightPile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Left` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:TriggeredAttackedTarget` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Amount.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.ChoiceAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.CardChoices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.Tapper` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.ConditionSVarCompare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaFromTreasure` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Discard.Mode` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Untap.Radiance` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:SkipTurn.NumTurns` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ProtectedBy TriggeredTarget` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:UnlockedDoors` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$CardNumAttacksThisGame/Twice` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.MaxTotalTargetCMC` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:type:Foretell` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.wasDealtCombatDamageThisTurnBySourceTimes EQ1` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoShuffle` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:startedTheTurnUntapped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MaxCounter` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<X1+/DREAM/NICKNAME>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RaziaDmg` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.with-ValidTgts` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.AttachedBy TriggeredCardLKICopy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.KeywordDefined` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from EachCMCAmongDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.KeywordDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DrawFour` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.singleTarget+IsTargeting You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedOwner` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-mana:param:TapsForMana.CheckDefinedPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedColor` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesOwnerWith TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Creature.TargetedPlayerCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:ParentTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Creature>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:UntapAll.OpponentTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.Number` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Learn.Return` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.MaxTotalTargetPower` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DamageThisTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith RememberedLKI` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseColor.InstantSpeed` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:StoreSVar.ValidTgts` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CreateTokensInstead` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$NumTimesChoseMode` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.Legendary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.TutorSideboard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<3>` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithDifferentPowers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Animate.RememberAnimated` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Fight.TargetsWithoutSameCreatureType` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-iteration` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.LostLifeThisTurn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilAnimatedFaceup` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ReplaceDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:Player.Chosen` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.AttachedTo` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validCard:Creature.Zombie` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:ChooseCard.ConditionDefined` |
| 1 | 0 | 11. Unclassified | `Creature.withDoctor's companion` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Doctor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.Condition` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$SharesCardTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.GameActivationLimit` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredActivator$SpellsCastThisTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-gaincontrol` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$TimesKicked` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:ChosenName` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validCard:Card.Rune` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantRegenerate:card:DamagedBy Remembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!dealtCombatDamagetoAny` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Sacrifice.Amount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:LoseLife.LifeAmount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Discard.NumCards` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-addturn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Max` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.AnnounceType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:MayPlay:mayplay:param.ActivationZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.PresentZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCause` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.ValidCause` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:LifeLost.LifeAmount` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ChosenCard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.KeepName` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.Exhaust` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<3>` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$YourSpeed` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-diguntil` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseColor` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!CastSa Spell.Mayhem` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Mayhem` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.GameActivationLimit` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Revolt` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Behold<1/Dragon>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.ConditionChosenColor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaSpent EQ0` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.AtEOTCondition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Charm.PlayerTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Trains` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Permanent.Other+NotDefinedTriggeredAttacker/permanent other than the triggered attacker or CARDNAME>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.RememberedLKI` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Dragon+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredTarget` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.AddExtraCounter` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.OptionalDecider` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Draw.DBDig` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ReplaceDyingCondition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DamageAll.CheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Self.YouOwn` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Col` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentCMC` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.ParentTargetedController` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Regenerate.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SecondSpellCastThisTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.TargetsWithSameCreatureType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:AddTurn.PlayerTurn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Dig.ChangeNum` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:GainControl.Choices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFame` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFortune` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SekkiCounters` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChooseAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChosenZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:DamagePreventedOnce` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer$LifeStartedThisTurnWith` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.CounterNumShared` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bushido:1` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.FirstUpkeepThisGame` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Hand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.DBEffect` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Stack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Goad.NoLonger` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.CheckDefinedPlayer` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-effect` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:Player` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaFromArtifact` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounterAll.Placer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayEcho` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.ValidActivatingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DBChooseOpp` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsCreature.powerGE4_GE1` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetValidTargeting` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:DamagedBySpider.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SacBeforeETB` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsLand_LE3` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedPlayer & ThisTargetedCard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Prevent all damage that would be dealt by CARDNAME.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Valid Permanent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Player` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonTriggeredDefender` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Untap.Amount` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidCause` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:exploited` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.XCostLE3` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:SpellAbility.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:MakeCard.DefinedName` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Untap` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TapsForMana.TriggerZones` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingCreatureYouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.YouCtrl+Other` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.NewState` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `mode:missing` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Land+namedLabyrinth of Skophos+YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonRememberedController` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:LoseLife.LifeAmount` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilStateBasedActionChecked` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:TargetedPlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Continuous.AddKeyword` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.RemoveKeyword` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Eldrazi` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:TurnFaceUp.GameActivationLimit` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `expr:DealDamage.TargetMax` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:MoveCounter.type` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Devoid` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TargetType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ExiledWithSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedNameSmugglerCaptain` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TapsForMana.OptionalDecider` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.OptionalDecider` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Mana.RestrictValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Mana.SubAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostCardsInHand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMostCardsInHand` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Regenerate.RememberObjects` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Regenerate.defined` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageGuerrillasCreature` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.OptionalNoDestination` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Player.IsRemembered-without-producer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceHand` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AffectedDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.SharedRestrictions` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddKeyword` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.AttackingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:xColorPaid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:CanEnchantRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Chosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Player.IsRemembered-without-producer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDoneOnce.ActiveZones` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.Chosen` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseSector` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenSector` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-choosecard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Any.NotDefinedParentTarget` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 U\NumTimes>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted+!sharesNameWith TriggeredCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Attach.ChoiceZone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedSphinx's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:webSlinged` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Instant` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Triggered` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeSpeed` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:FromTopGrave` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:RegeneratedThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedGuessPhantasm` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Draw.Amount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredCards.Artifact` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:DealDamage.ConditionCheckSVar.expr` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Counter.Targeted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Token` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Goat>` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddNames` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEQChosen` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.Sacrificed` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-choosenumber` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.Cycling` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast.shape` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredObjectLKICopy` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:expr:ChangeZone.ChangeNum` |
| 1 | 0 | 11. Unclassified | `granted:valid:AttachedByValid Communicator` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Pump.Defined` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Foretold` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DestroyAll.Hidden` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Command` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachAfter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:OnlyUntapChosen:Artifact` |
| 1 | 0 | 11. Unclassified | `Land` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `granted:param:MakeCard.Tapped` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:condition:after-makecard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Destroy.TargetsWithDefinedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:param:ValidBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSpellAbilityController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DefendingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Reveal.RevealDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:lowestRememberedCMC` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:GainLifeRadiation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Land` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-counter` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEffectYou` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:HasPropertycontrols` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Remembered.Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:ImprintedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidSA$ Activated.Station+Spacecraft` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:Value$ X` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Stack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Graveyard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Library` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Hand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Exile` |
| 1 | 0 | 11. Unclassified | `granted:zone:ChangeZone.Origin.Hand` |
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.Attacking` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Countered.Static` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `produced:Special EachColorAmong_ExiledWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPutCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantPutCounter:valid:Player.IsRemembered` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:SetState.Mandatory` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:unreadable` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckDefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withStart your engines` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSpeed` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.ExileOnLost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.EffectOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Tapped` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBDraw` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:5` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Continuous.RemoveCardTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ChangeColorWordsTo` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.SacrificedCards-without-producer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.Equipped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberPut-with-form` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery+YouCtrl` |
| 1 | 0 | 11. Unclassified | `Card.Self` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.Instant+YouCtrl` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0:Creature.YouCtrl+Knight:Knight` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:HasNumChosenColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.AnyChosenColor` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RearrangeTopOfLibrary.RearrangePlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:EndOfCombat` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 B\NumTimes>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:both` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromHand<1/0/Card>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Bookkeeping.ChosenCard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.HasCardsInHand_Card_LTX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQChosen` |
| 1 | 0 | 11. Unclassified | `Card.powerEQChosen` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantDiscard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.powerLTtoughness+YouCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DefinedCost_ChosenCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SacrificedOnce.BoonAmount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetOtherRemembered` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.Announce` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Opponent.!Active` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Remembered & ExiledCards` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:zone:Command` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithNotedCounters` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.NoteCounterDefined` |
| 1 | 0 | 11. Unclassified | `granted:selector:hasAbility Activated.otherAbility` |
| 1 | 0 | 11. Unclassified | `granted:grant:Mana.condition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.ValidSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.withMostTypeLand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesControllerWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Protection from everything` |
| 1 | 0 | 11. Unclassified | `granted:static:flash` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberValids` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.UntapOtherPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Proliferate.ProlifTwice` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-library` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Shuffled.Static` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:LifeTotalHalfUp` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt by CARDNAME.` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRememberedOwner` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounterAll.ValidCards` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:CopySpellAbility.Amount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:inRealZoneGraveyard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ChoosePlayer.Choices.Player.Opponent+!IsRemembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.Static` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChoosePlayer.CantChooseSubAbility` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChoosePlayer.ChooseSubAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.RevealedCards.!Self` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Exile<X/Creature.IsRemembered/Tetravite>` |
| 1 | 0 | 11. Unclassified | `trigger-cost:SubCounter<X/P1P1>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.ValidActivatingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact+Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Targeted.!Creature` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownToughness` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ThisTargetedCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.ParentTarget` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenPlayer & Targeted` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.AddTriggersFrom` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:NumPiledGuessedSA` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TwoPiles.TriggeredDefendingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Tapped` |
| 1 | 0 | 11. Unclassified | `granted:api:ControlPlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ControlPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.TriggeredCardLKICopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Clone.Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.Opponent+wasDealtDamageThisGameBy Self` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:wasDealtDamageByThisGame` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonCopiedSpell` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Player.!TriggeredActivator` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredCardLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantSacrifice:cause:Triggered.YouCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantExile` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.RedSource+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredTarget` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-destroy` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouRollThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.ToBottom` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:TimeTravel.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.RemoveChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Guesser` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessCorrect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessWrong` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberChosen` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVillainousChoice` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillPlus4` |
| 1 | 0 | 11. Unclassified | `LeavesPlay` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:LoseControl` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You may pay 0 rather than pay the echo cost for permanents you control.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockingAlone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attackingAlone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `selector:!dealtCombatDamageThisTurn Creature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<0/LOYALTY>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+controlsElf_EQ0` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Forage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeWizardOnly` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MaxRevealed` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-diguntil` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromTop<1/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.SharesCMCWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Card.SharesColorWith Imprinted.ExiledWithSource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Spawner>Sacrificed` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ManaRestriction` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.Condition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:BlockersDeclared` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Card.IsCommander` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.ImprintedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:AddTurn.ImprintedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ShowMessage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Time Lord` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Zombie` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Zombie` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn.DBUntap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.Player.IsRemembered-without-producer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:Token.TokenRemembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+HasCardsInHand_Card_EQ0` |
| 1 | 0 | 11. Unclassified | `Activated.!ManaAbility` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.AlternativeDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.Explore1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PhaseReversed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TurnReversed` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Bargain` |
| 1 | 0 | 11. Unclassified | `granted:replacement:DamageDone.DBReplace` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:param:Effect.ImprintCards.OriginalHost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:DamagedBy RememberedLKI` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.MinAmount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:SetState.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.RemoveNonManaAbilities` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Targeted` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.nonBasic:Nonbasic land` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEquipped` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<G\NumTimes>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Tap.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:PutCounter.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Vote.RememberVotedObjects` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Bookkeeping.TriggeredAttacker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Bookkeeping.TriggeredBlocker` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.IsPresent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<3/Creature> PayLife<3> Draw<3/Player.targetedBy>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockingRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:isBlockedByRemembered` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SetCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.lifeEQ13` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DigUntil.ShuffleCondition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundDestination` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoMoveFound` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundLibraryPosition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.controlsLand.counters\_GE1\_CONTESTED` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Sideboard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CopySpell.AddOneMore` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:2` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.DBScry` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CanBlockAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:count:TriggeredCard$AmountManaProduced` |
| 1 | 0 | 11. Unclassified | `granted:trigger-param:AbilityResolves.ValidSpellAbility` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<0/LOYALTY>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Annihilator:X` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-damageall` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ChromaInGrave` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChangeX.Value` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Command` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredAttackedTargetAndYou` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Cloak.DefinedPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:ManifestDread.DefinedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DBDig` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Dig` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.MayPlaySource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:GenericChoice.AtRandom` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-dealdamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.Self & Targeted-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.with-ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:LoseLife.Defined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedLKI` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:LifeLost.ValidPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:BecomesTargetOnce` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:BecomesTarget` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:End of Turn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Clone.Choices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:param.GameStage` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Cloak.Choices` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithEqualToughness` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.Artifact:artifact land` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.SwapRoll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.TopOfLibrary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.DBCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Branch.Defined` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:SpellCopy` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mill.Mode` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Kicked` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Goad.Duration` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Mana.PlayerTurn` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Draw.DrawTwo` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AbilityCast.Static` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedForVolatileChimera` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith Valid Creature.YouCtrl+!sharesCreatureTypeWith ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CardNumNotedTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextOf` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextAbilities` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility>TargetedObjects` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Equipped` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Poison.ConditionCheckSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.after-iteration` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OpponentTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.PresentCompare2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:sharesBlockingAssignmentWith` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:param:CantTarget.SourceCanOnlyTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainLife<1/Player.Opponent>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Dash` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Enchanted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackedBattleThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 2` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:CounterRemoved.ValidPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Waterbend<2>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtCombatDamageThisTurn Player` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.Player.IsRemembered-without-producer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:DirectRemembered.Land` |
| 1 | 0 | 11. Unclassified | `granted:delayed:ability-line` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DelayedTrigger` |
| 1 | 0 | 11. Unclassified | `granted:grant:Mana.cost` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ShuffleCreature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ControlledBy Player.Active` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:toughnessLEY` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.NotLowest` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.NotedForExileDraw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.Player.NotedForExileDraw` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.CardChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.PlayerChoices` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:MultiplePiles` |
| 1 | 0 | 11. Unclassified | `granted:static:CantAttackUnless` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantAttackUnless` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantBlockUnless` |
| 1 | 0 | 11. Unclassified | `granted:static:CantBlockUnless` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:CantPreventDamage.Affected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatSpellAbilities` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Counter.UnlessPayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Affected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.AffectedZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtDamageThisTurnBySource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Shuffled.ShuffleBySelfControlled` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedOrBeenBlockedSinceYourLastUpkeep` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeCreatureOnly` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:totalPT_EQX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredTarget>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:ReduceCost:activator:Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Opponent.!IsRemembered-without-producer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Investigate.RememberInvestigatingPlayers` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Play.PlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeCombatants.Valid Creature.attacking` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DelayedTrigger.Execute.expr` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCardTypes` |
| 1 | 0 | 11. Unclassified | `hand-size:amount.Y` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:leastPowerControlledByTriggeredDefendingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtCombatDamageThisTurn You` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DamageAll.ActivationLimit` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:X` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Sideboard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Sideboard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.Radiance` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Healing` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Returned` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:hasANonBasicLandType` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WarDamage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WasteCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WildToken` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.BounceAll` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WordLife` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ControlledByPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeActivated` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.nonLand` |
| 1 | 0 | 11. Unclassified | `Activated.ManaAbilityCantPaidFor` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.stack` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.BeforeFirstPostCombatMainEnd` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacValid-missing` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Card.Self` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:zone-keyword` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Player.TriggeredTarget` |
| 1 | 1 | 10. Other Per-API Parameters | `param:TargetOnly.TargetType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.CardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredDefendingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.IncludeAllComponentCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Creature.Legendary` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.AfterPhase` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:FinishedEndOfTurnsThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredSpellAbility>ManaSpender.Other` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:FlipCoin.Amount` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.AddOneMoreCounter` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Transform.DBChoose` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.LethalDamageByPower` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:IsPrime` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:after-pass` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `discover:player` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Tapped` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealTop` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredAttackedTarget & You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackedTarget & You` |

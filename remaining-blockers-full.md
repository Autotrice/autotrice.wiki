# Complete Remaining Blocking Rules (`commander-rules` `0dd8a7ebe`)

Generated from `coverage-dump.tsv` (`forge_coverage_test.exe` against `forge-cards`, `35,471` total faces: `26,787` fully automated / `75.5%`, `1,917` partly automated / `5.4%`, `6,767` manual / `19.1%`).

## 1. Overview & Blocker-Count Distribution

- **Total blocked faces:** **`8,684`** (`7,881` real Commander-eligible + `803` shelved non-Commander/Alchemy/Planechase/Archenemy/Un/Ante)
- **Real Commander-eligible blocked faces:** **`7,881`** (`4,026` sole-blocker + `3,855` multi-blocker across **`4,612`** distinct blocking rules)
- **Open `Still-Manual` items (`Still-Manual.md`):** **`409`** rows across **`191`** areas

| Blockers on real face | Faces | % of real blocked |
|---|---:|---:|
| 1 | 4026 | 51.1% |
| 2 | 1832 | 23.2% |
| 3 | 918 | 11.6% |
| 4 | 511 | 6.5% |
| 5 | 261 | 3.3% |
| 6 | 142 | 1.8% |
| 7 | 96 | 1.2% |
| 8+ (max 24) | 95 | 1.2% |

### Concentration across Top N real rules

| Top N rules | Unique real faces touched | % of real blocked | Faces completely cleared |
|---:|---:|---:|---:|
| Top 10 | 892 | 11.3% | 192 (2.4%) |
| Top 25 | 1480 | 18.8% | 331 (4.2%) |
| Top 50 | 1976 | 25.1% | 489 (6.2%) |
| Top 100 | 2679 | 34.0% | 920 (11.7%) |
| Top 250 | 3800 | 48.2% | 1840 (23.3%) |
| Top 500 | 4836 | 61.4% | 2892 (36.7%) |
| Top 4612 | 7881 | 100.0% | 7881 (100.0%) |

## 2. Rollup by Architectural Pillar (Real Commander-Eligible Faces)

Cross-cutting engine pillars **01–08** touch **`7,177 / 7,881` (`91.1%`)** of real blocked faces and **completely clear `5,774 / 7,881` (`73.3%`)** without adding any new niche `api:*`. Distinct unimplemented APIs (`09`) are only **`188`** sole faces (`2.4%`).

| Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Top 4 Tags |
|---|---:|---:|---:|---|
| **01. Condition & Activation Timing Gates** | 973 | 295 | 331 | `static-param:Continuous.Condition` (56), `trigger-param:SpellCast.Static` (50), `trigger-param:Phase.IsPresent` (50), `static-param:Continuous.IsPresent` (48) |
| **02. Context: Remembered / LKI / Triggered** | 1588 | 534 | 678 | `replacement:remembered` (119), `trigger:remembered` (103), `param:Effect.ImprintCards` (40), `param:ImmediateTrigger.RememberObjects` (38) |
| **03. Continuous, Layers, Durations & Grants** | 1103 | 457 | 229 | `static-param:Continuous.AddKeyword` (89), `static:mode.Continuous` (88), `static-param:Continuous.AddTrigger` (76), `zone:Continuous.AffectedZone.Stack` (65) |
| **04. Subjects, Selectors & Targets** | 2447 | 988 | 1035 | `targets:none` (294), `valid:Player` (121), `param:ChangeZone.Chooser` (76), `param:ChangeZone.DefinedPlayer` (55) |
| **05. Expressions, Counts & Amounts** | 563 | 257 | 186 | `expr:Token.TokenAmount` (50), `expr:ChangeZone.ChangeNum` (40), `zone:ChangeZone.ChangeNum` (26), `expr:ChooseCard.Amount` (19) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 1014 | 303 | 248 | `param:ChangeZone.ChangeType` (121), `param:ChangeZone.Hidden` (82), `zone:ChangeZone.Origin.Library` (73), `zone:ChangeZone.Origin.Command` (70) |
| **07. Triggers, Replacements & Delayed** | 1370 | 804 | 505 | `replacement:Counter` (117), `replacement:Untap` (43), `trigger-param:SpellCast.ValidSA` (38), `replacement:DamageDone.ExileEffect` (36) |
| **08. Costs, Mana, Flow & Other Statics** | 1070 | 576 | 484 | `static:OptionalCost` (40), `static:combat` (40), `static:mode.CantBeCast` (30), `static:mode.ReduceCost` (28) |
| **09. Distinct Unimplemented APIs & Mechanics** | 651 | 188 | 209 | `api:ChooseSource` (66), `api:NameCard` (53), `source:Clone` (26), `source:CopySpellAbility` (18) |
| **10. Other Per-API Parameters** | 1377 | 454 | 610 | `param:RemoveAllAbilities` (39), `param:Repeat.MaxRepeat:missing` (35), `param:Branch.BranchConditionSVar` (33), `param:Clone.CloneTarget` (31) |
| **11. Unclassified** | 249 | 15 | 97 | `Graveyard` (44), `Exile` (37), `choosenumber:bounds` (31), `Hand` (13) |

## 3. Rollup by Reason Family (`prefix:`) — Real Faces

| Rank | Family | Unique Faces Blocked | Faces Exclusively in Family | Distinct Rules | Top Sub-Reasons |
|--:|---|--:|--:|--:|---|
| 1 | `param:` | 3059 | 1236 | 1306 | `param:ChangeZone.ChangeType` (121), `param:ChangeZone.Hidden` (82), `param:ChangeZone.Chooser` (76), `param:ChangeZone.DefinedPlayer` (55) |
| 2 | `valid:` | 1149 | 484 | 442 | `valid:Player` (121), `valid:NamedCard` (43), `valid:You` (34), `valid:Targeted` (28) |
| 3 | `defined:` | 941 | 308 | 509 | `defined:ChangeZone.Parent` (35), `defined:ChangeZone.TopOfLibrary` (22), `defined:Pump.TriggeredCard` (16), `defined:TriggeredCardLKICopy` (15) |
| 4 | `static:` | 780 | 382 | 277 | `static:mode.Continuous` (88), `static:OptionalCost` (40), `static:combat` (40), `static:MayPlay:not-remembered` (36) |
| 5 | `replacement:` | 716 | 427 | 255 | `replacement:remembered` (119), `replacement:Counter` (117), `replacement:Untap` (43), `replacement:DamageDone.ExileEffect` (36) |
| 6 | `trigger-param:` | 597 | 249 | 225 | `trigger-param:SpellCast.Static` (50), `trigger-param:Phase.IsPresent` (50), `trigger-param:SpellCast.ValidSA` (38), `trigger-param:Phase.CheckSVar` (35) |
| 7 | `static-param:` | 547 | 225 | 90 | `static-param:Continuous.AddKeyword` (89), `static-param:Continuous.AddTrigger` (76), `static-param:Continuous.Condition` (56), `static-param:Continuous.IsPresent` (48) |
| 8 | `zone:` | 543 | 81 | 46 | `zone:ChangeZone.Origin.Library` (73), `zone:ChangeZone.Origin.Command` (70), `zone:Continuous.AffectedZone.Stack` (65), `zone:ChangeZone.Origin.Exile` (64) |
| 9 | `targets:` | 399 | 73 | 24 | `targets:none` (294), `targets:many` (51), `targets:Counter.TargetType.` (44), `targets:TargetOnly.TgtZone` (10) |
| 10 | `count:` | 366 | 185 | 138 | `count:TriggerRemembered` (23), `count:RememberedNumber` (18), `count:TriggeredTarget` (17), `count:TriggerRememberAmount` (11) |
| 11 | `trigger:` | 362 | 213 | 80 | `trigger:remembered` (103), `trigger:Mutates` (32), `trigger:Attached` (11), `trigger:DamageAll` (10) |
| 12 | `api:` | 304 | 119 | 51 | `api:ChooseSource` (66), `api:NameCard` (53), `api:Airbend` (12), `api:ChangeText` (12) |
| 13 | `trigger-valid:` | 301 | 126 | 205 | `trigger-valid:ValidSource.Spell` (15), `trigger-valid:Card.EffectSource` (9), `trigger-valid:Card.CastSa Spell.MayPlaySource` (7), `trigger-valid:ValidTarget.You` (7) |
| 14 | `expr:` | 283 | 96 | 61 | `expr:Token.TokenAmount` (50), `expr:ChangeZone.ChangeNum` (40), `expr:ChooseCard.Amount` (19), `expr:Dig.DigNum` (15) |
| 15 | `unless:` | 197 | 126 | 113 | `unless:payer:Remembered` (10), `unless:cost:PayEnergy<X>` (9), `unless:per-counter` (8), `unless:payer:TriggeredSourceSAController` (7) |
| 16 | `repeat:` | 186 | 92 | 145 | `repeat:ChangeZone.DefinedPlayer` (13), `repeat:LoseLife.LifeAmount.expr` (12), `repeat:Draw.NumCards.expr` (9), `repeat:ChooseCard.Choices` (8) |
| 17 | `(bare)` | 182 | 0 | 79 | `Graveyard` (44), `Exile` (37), `Hand` (13), `Library` (13) |
| 18 | `keyword:` | 155 | 12 | 102 | `keyword:Enchant:Creature` (16), `keyword:Bands with other:Creature.Legendary:legendary creatures` (5), `keyword:Protection` (5), `keyword:Protection:Card.ChosenColor:chosenColor:Card.CardUID_HostCardUID` (5) |
| 19 | `pump-param:` | 144 | 72 | 74 | `pump-param:KW.Suspend` (14), `pump-param:KW.Banding` (12), `pump-param:KW.Prevent all damage that would be dealt to CARDNAME.` (9), `pump-param:KW.Protection from red` (6) |
| 20 | `condition:` | 127 | 37 | 32 | `condition:after-changezone` (22), `condition:Remembered` (17), `condition:after-putcounter` (16), `condition:Remembered-without-producer` (15) |
| 21 | `choosecard:` | 121 | 3 | 10 | `choosecard:defined` (59), `choosecard:no-choices` (24), `choosecard:amount` (19), `choosecard:zone.Graveyard` (19) |
| 22 | `token-param:` | 119 | 61 | 39 | `token-param:RememberTokens` (23), `token-param:ValidTgts` (18), `token-param:TokenToughness` (12), `token-param:CheckSVar` (11) |
| 23 | `duration:` | 100 | 15 | 22 | `duration:UntilUntaps` (18), `duration:UntilTheEndOfYourNextUntap` (12), `duration:AsLongAsInPlay` (11), `duration:AsLongAsControl` (10) |
| 24 | `grants:` | 76 | 40 | 8 | `grants:staticAbilities` (31), `grants:Triggers.targeted` (14), `grants:Replacements` (11), `grants:Abilities.mana` (8) |
| 25 | `mana-cost:` | 67 | 55 | 39 | `mana-cost:AddCounter<1/LOYALTY>` (13), `mana-cost:Mill<1>` (5), `mana-cost:PayEnergy<1>` (3), `mana-cost:AddCounter<2/LOYALTY>` (3) |
| 26 | `prompt:` | 59 | 30 | 14 | `prompt:after-changezone` (17), `prompt:after-discard` (12), `prompt:after-sacrifice` (9), `prompt:after-token` (7) |
| 27 | `source:` | 53 | 5 | 3 | `source:Clone` (26), `source:CopySpellAbility` (18), `source:CopyPermanent` (9) |
| 28 | `delayed:` | 52 | 15 | 29 | `delayed:Condition` (9), `delayed:ChangesZone.ValidCard` (6), `delayed:ability-line` (5), `delayed:RememberObjects.TriggeredCardLKICopy` (4) |
| 29 | `choosenumber:` | 35 | 4 | 3 | `choosenumber:bounds` (31), `choosenumber:defined` (8), `choosenumber:unused` (6) |
| 30 | `branch:` | 30 | 11 | 15 | `branch:after-putcounter` (9), `branch:after-changezone` (5), `branch:after-draw` (3), `branch:after-revealhand` (2) |
| 31 | `token-owner:` | 29 | 5 | 15 | `token-owner:ThisTargetedPlayer` (7), `token-owner:TargetedAndYou` (3), `token-owner:Targeted` (3), `token-owner:.Chosen` (2) |
| 32 | `choose:` | 27 | 11 | 7 | `choose:spell-reader` (18), `choose:type-shape` (3), `choose:type-Land` (3), `choose:defined` (2) |
| 33 | `trigger-mana:` | 27 | 20 | 16 | `trigger-mana:produced:Any` (6), `trigger-mana:unread` (4), `trigger-mana:param:SubAbility` (3), `trigger-mana:produced:Combo Any` (3) |
| 34 | `attribute:` | 26 | 6 | 5 | `attribute:Solved` (15), `attribute:Plotted` (4), `attribute:Saddled` (3), `attribute:Commander` (2) |
| 35 | `dig:` | 25 | 11 | 7 | `dig:optional-confirm` (10), `dig:destination` (4), `dig:player` (4), `dig:library-position` (3) |
| 36 | `shape:` | 21 | 1 | 5 | `shape:playerTargetWithoutCard` (7), `shape:noSubject` (7), `shape:targetAndDefined` (4), `shape:noTarget` (2) |
| 37 | `clonetarget:` | 19 | 0 | 6 | `clonetarget:Valid` (13), `clonetarget:Targeted` (2), `clonetarget:TriggeredTargetLKICopy` (1), `clonetarget:ChosenCard` (1) |
| 38 | `mode:` | 19 | 0 | 2 | `mode:TurnFaceUp` (18), `mode:missing` (1) |
| 39 | `newController:` | 18 | 3 | 14 | `newController:NextPlayerToYourRight` (2), `newController:TriggeredAttackingPlayer` (2), `newController:Player.withMostLife` (2), `newController:Targeted` (2) |
| 40 | `selector:` | 18 | 0 | 18 | `selector:AttachedTo Creature.YouCtrl` (2), `selector:Yanling` (2), `selector:Angrath` (1), `selector:AttachedTo Creature.EquippedBy` (1) |
| 41 | `affected:` | 17 | 6 | 2 | `affected:AttachedBy Self` (11), `affected:missing` (6) |
| 42 | `trigger-zone:` | 12 | 1 | 5 | `trigger-zone:TriggerZones.Exile` (5), `trigger-zone:TriggerZones.Battlefield` (3), `trigger-zone:TriggerZones.Stack` (3), `trigger-zone:Destination.(none)` (1) |
| 43 | `counter:` | 11 | 0 | 3 | `counter:PutCounter.type` (9), `counter:MoveCounter.type` (1), `counter:RemoveCounter.type` (1) |
| 44 | `zone-keyword:` | 11 | 0 | 6 | `zone-keyword:Miracle` (3), `zone-keyword:Foretell` (2), `zone-keyword:Ninjutsu` (2), `zone-keyword:Warp` (2) |
| 45 | `attach:` | 10 | 7 | 6 | `attach:choices` (3), `attach:targets` (2), `attach:chooser` (2), `attach:player` (1) |
| 46 | `phase:` | 10 | 6 | 4 | `phase:SkipPhase.Untap` (5), `phase:AddPhase.ExtraPhase` (4), `phase:SkipPhase.Main` (1), `phase:AddPhase.AfterPhase` (1) |
| 47 | `amount:` | 8 | 7 | 3 | `amount:X` (4), `amount:UrzaAmount` (3), `amount:PreventDamage.target` (1) |
| 48 | `target:` | 7 | 3 | 3 | `target:unexpected` (6), `target:player` (6), `target:ambiguous` (1) |
| 49 | `targettype:` | 7 | 3 | 9 | `targettype:Instant.singleTarget` (1), `targettype:Sorcery.singleTarget` (1), `targettype:SpellAbility.numTargets EQ1` (1), `targettype:Spell.numTargets EQ1` (1) |
| 50 | `produced:` | 6 | 1 | 5 | `produced:Special LastNotedType` (2), `produced:Combo ColorID` (1), `produced:Combo Chosen` (1), `produced:Combo NotedColors` (1) |
| 51 | `value:` | 6 | 2 | 3 | `value:Clone.ChoiceZone` (4), `value:CopyPermanent.TokenAttacking` (1), `value:CopyPermanent.AddKeywords` (1) |
| 52 | `reflect-valid:` | 5 | 5 | 5 | `reflect-valid:Defined.Imprinted` (1), `reflect-valid:Defined.ValidGraveyard Card.YouOwn` (1), `reflect-valid:Defined.ExiledWith` (1), `reflect-valid:Defined.Sacrificed` (1) |
| 53 | `animate:` | 4 | 1 | 1 | `animate:target-count` (4) |
| 54 | `cda:` | 4 | 1 | 3 | `cda:duplicate` (2), `cda:param.IsPresent` (1), `cda:param.ExcludeZone` (1) |
| 55 | `copy:` | 4 | 1 | 1 | `copy:exceptions` (4) |
| 56 | `loseControl:` | 4 | 0 | 3 | `loseControl:StaticCommandCheck` (2), `loseControl:EndOfCombat` (1), `loseControl:LoseControl` (1) |
| 57 | `svar-missing:` | 4 | 3 | 4 | `svar-missing:+X` (1), `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` (1), `svar-missing:Count$CardNumAttacksThisGame/Twice` (1), `svar-missing:Count$YourSpeed` (1) |
| 58 | `type:` | 4 | 0 | 2 | `type:AllNonBasicLandType` (3), `type:ChosenType2` (1) |
| 59 | `choosedirection:` | 3 | 0 | 1 | `choosedirection:unused` (3) |
| 60 | `mana-x:` | 3 | 3 | 2 | `mana-x:X Any` (2), `mana-x:Y C` (1) |
| 61 | `colors:` | 2 | 2 | 1 | `colors:All` (2) |
| 62 | `mana-produced:` | 2 | 1 | 2 | `mana-produced:Special EnchantedManaCost` (1), `mana-produced:Combo AnyDifferent` (1) |
| 63 | `Emblem.cmcChosenEvenOdd:` | 1 | 0 | 1 | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` (1) |
| 64 | `Emblem:` | 1 | 0 | 1 | `Emblem:each mana value other than ChosenNumber` (1) |
| 65 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:` | 1 | 0 | 1 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` (1) |
| 66 | `Spell.Sorcery:` | 1 | 0 | 1 | `Spell.Sorcery:instant spells and from sorcery spells` (1) |
| 67 | `cost:` | 1 | 1 | 1 | `cost:unknown` (1) |
| 68 | `discover:` | 1 | 0 | 1 | `discover:player` (1) |
| 69 | `gift:` | 1 | 1 | 1 | `gift:condition` (1) |

## 4. Cross-API Shared Parameter Rollup (`param:<API>.<Param>`)

Several top rows here are **diagnostic masking** (`script_support.cpp` / `link_condition.h` already handle the parameter generically and blame `param:<API>.*` instead of the failing `CountExpr` or `ValidSelector`), while others are **missing universal middleware** (`ActivationPhases$`, `PlayerTurn$`).

| Rank | Parameter | Real Faces | APIs | Classification | Sample APIs |
|--:|---|--:|--:|---|---|
| 1 | `ValidTgts` | 171 | 24 | Shared `TargetSpec` / multi-API targeting gap | BecomeMonarch, Blight, ChooseCard, ChooseNumber, ChoosePlayer (+19) |
| 2 | `ChangeType` | 122 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 3 | `Defined` | 105 | 16 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, Amass, Attach, Branch, ChangeZone (+11) |
| 4 | `ConditionCheckSVar` | 95 | 35 | Masked `CountExpr` / `TriggerEvent` gap (`script_support.cpp`) | AlterAttribute, Amass, Attach, ChangeZone, ChangeZoneAll (+30) |
| 5 | `Hidden` | 85 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, DestroyAll |
| 6 | `Chooser` | 83 | 3 | Per-API / Zone / Memory modifier | ChangeZone, Charm, PutCounter |
| 7 | `ConditionDefined` | 80 | 13 | Masked `DefinedSpec` / `RememberedLKI` gap (`link_condition.h`) | ChangeZone, Counter, DealDamage, Draw, Effect (+8) |
| 8 | `DefinedPlayer` | 60 | 5 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, ChangeZone, ChangeZoneAll, Manifest, ManifestDread |
| 9 | `ConditionPresent` | 58 | 9 | Masked `ValidSelector` gap (`link_condition.h`) | ChangeZone, ChoosePlayer, DealDamage, Dig, ImmediateTrigger (+4) |
| 10 | `ActivationPhases` | 54 | 19 | Missing universal timing middleware (`script_support.cpp` + `server_abilities`) | BecomesBlocked, ChangeZone, Charm, DamageAll, Destroy (+14) |
| 11 | `CheckSVar` | 54 | 19 | Masked `CountExpr` / `StaticCondition` gap | ChangeZone, ChangeZoneAll, ChooseColor, CopySpellAbility, DamageAll (+14) |
| 12 | `TgtZone` | 54 | 16 | Shared non-battlefield `TgtZone$` routing gap | AddOrRemoveCounter, Branch, ChooseCard, Clone, CopyPermanent (+11) |
| 13 | `PumpZone` | 51 | 2 | Per-API / Zone / Memory modifier | Pump, PumpAll |
| 14 | `WithCounters` | 51 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 15 | `AtRandom` | 50 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChooseCard, GenericChoice |
| 16 | `Activator` | 46 | 17 | Per-API / Zone / Memory modifier | ChangeZone, Counter, DamageAll, DealDamage, Debuff (+12) |
| 17 | `ImprintCards` | 46 | 2 | Per-API / Zone / Memory modifier | Effect, TargetOnly |
| 18 | `RememberObjects` | 45 | 4 | Per-API / Zone / Memory modifier | ImmediateTrigger, Play, Regenerate, TargetOnly |
| 19 | `DefinedCards` | 44 | 4 | Per-API / Zone / Memory modifier | ChooseCard, Discard, Seek, TwoPiles |
| 20 | `GainControl` | 39 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 21 | `UseImprinted` | 38 | 1 | Per-API / Zone / Memory modifier | RepeatEach |
| 22 | `ConditionCompare` | 37 | 4 | Masked `ConditionCompare` gap (`link_condition.h`) | ChangeZone, DelayedTrigger, Tap, Untap |
| 23 | `ConditionZone` | 37 | 25 | Per-API / Zone / Memory modifier | AlterAttribute, ChangeZone, Clone, CopySpellAbility, DealDamage (+20) |
| 24 | `MaxRepeat:missing` | 35 | 1 | Per-API / Zone / Memory modifier | Repeat |
| 25 | `AttachedTo` | 34 | 3 | Per-API / Zone / Memory modifier | ChangeZone, CopyPermanent, MakeCard |
| 26 | `Mode` | 34 | 3 | Per-API / Zone / Memory modifier | Discard, Mill, Sacrifice |
| 27 | `BranchConditionSVar` | 33 | 1 | Per-API / Zone / Memory modifier | Branch |
| 28 | `ExileFaceDown` | 33 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 29 | `Shuffle` | 32 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, Manifest |
| 30 | `CloneTarget` | 31 | 1 | Per-API / Zone / Memory modifier | Clone |
| 31 | `Choices` | 30 | 6 | Per-API / Zone / Memory modifier | CopyPermanent, Manifest, RemoveCounter, SetState, TargetOnly (+1) |
| 32 | `Condition` | 30 | 17 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, DealDamage, Destroy, Dig (+12) |
| 33 | `Controller` | 30 | 4 | Per-API / Zone / Memory modifier | CopyPermanent, CopySpellAbility, Play, SacrificeAll |
| 34 | `IsPresent` | 30 | 16 | Per-API / Zone / Memory modifier | AddTurn, ChangeZone, ChangeZoneAll, CopySpellAbility, DealDamage (+11) |
| 35 | `ForgetChanged` | 29 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 36 | `ForgetOnCast` | 29 | 1 | Per-API / Zone / Memory modifier | Effect |
| 37 | `SVarCompare` | 29 | 13 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, ChooseColor, CopySpellAbility, Dig (+8) |
| 38 | `Announce` | 27 | 11 | Per-API / Zone / Memory modifier | ChangeZone, Charm, DamageAll, DealDamage, Destroy (+6) |
| 39 | `nothing-remembered` | 27 | 1 | Per-API / Zone / Memory modifier | Play |
| 40 | `EffectOwner` | 26 | 1 | Per-API / Zone / Memory modifier | Effect |

## 4b. Structural Pattern Collapse ("Hidden Giants")

Raw token counts hide structural seams when `script_support.cpp` emits literal SVar names (`replacement:Moved.*`), card names (`valid:named*`), comparison operators (`valid:cmcEQX`), or per-API names (`Continuous.AddAbility.*`). Collapsing those families exposes single-seam wins:

| Rank | Collapsed Family | Real Faces | Sole-Family | Raw Tags | Max Single Raw | Top Raw Examples |
|--:|---|--:|--:|--:|--:|---|
| 1 | `replacement:DamageDone.<SVar>` | 185 | 69 | 73 | 36 | `replacement:DamageDone.ExileEffect` (36), `replacement:DamageDone.SelflessDmg` (15), `replacement:DamageDone.Counters` (11) |
| 2 | `cross-api-param:*.ValidTgts` | 171 | 17 | 24 | 38 | `param:Effect.ValidTgts` (38), `param:ChooseCard.ValidTgts` (24), `param:GenericChoice.ValidTgts` (20) |
| 3 | `replacement:Moved.<SVar>` | 168 | 99 | 65 | 20 | `replacement:Moved.Exile` (20), `replacement:Moved.ETBTapped` (15), `replacement:Moved.DBExile` (11) |
| 4 | `cross-api-param:*.RememberObjects` | 167 | 18 | 55 | 38 | `param:ImmediateTrigger.RememberObjects` (38), `param:Effect.RememberObjects.ParentTarget` (16), `param:Effect.RememberObjects.Targeted & Self` (16) |
| 5 | `cross-trigger-param:*.Static` | 108 | 3 | 10 | 50 | `trigger-param:SpellCast.Static` (50), `trigger-param:ChangesZone.Static` (23), `trigger-param:Phase.Static` (23) |
| 6 | `cross-api-param:*.Defined` | 105 | 3 | 16 | 44 | `param:Counter.Defined` (44), `param:ChangeZoneAll.Defined` (26), `param:Manifest.Defined` (6) |
| 7 | `cross-api-param:*.ConditionCheckSVar` | 95 | 21 | 35 | 16 | `param:Effect.ConditionCheckSVar` (16), `param:ImmediateTrigger.ConditionCheckSVar` (16), `param:ChangeZoneAll.ConditionCheckSVar` (9) |
| 8 | `condition:after-*` | 92 | 29 | 27 | 22 | `condition:after-changezone` (22), `condition:after-putcounter` (16), `condition:after-destroy` (7) |
| 9 | `Continuous.AddAbility.<API>` | 91 | 33 | 27 | 20 | `static-param:Continuous.AddAbility.Mana` (20), `static-param:Continuous.AddAbility.DealDamage` (13), `static-param:Continuous.AddAbility.Draw` (9) |
| 10 | `valid:<stat><cmp><val>` | 82 | 40 | 25 | 24 | `valid:cmcEQX` (24), `valid:cmcLEX` (12), `valid:cmcLEY` (6) |
| 11 | `cross-trigger-param:*.IsPresent` | 81 | 17 | 11 | 50 | `trigger-param:Phase.IsPresent` (50), `trigger-param:Attacks.IsPresent` (11), `trigger-param:SpellCast.IsPresent` (7) |
| 12 | `cross-api-defined:*.Targeted` | 80 | 26 | 25 | 14 | `defined:Draw.Targeted` (14), `defined:CopyPermanent.Targeted` (11), `defined:RevealHand.Targeted` (11) |
| 13 | `cross-api-param:*.ConditionDefined` | 80 | 7 | 13 | 31 | `param:ChangeZone.ConditionDefined` (31), `param:ImmediateTrigger.ConditionDefined` (18), `param:Untap.ConditionDefined` (10) |
| 14 | `cross-api-param:*.DefinedCards` | 77 | 5 | 12 | 17 | `param:Discard.DefinedCards` (17), `param:TwoPiles.DefinedCards` (13), `param:ChooseCard.DefinedCards` (12) |
| 15 | `cross-trigger-param:*.CheckSVar` | 69 | 29 | 10 | 35 | `trigger-param:Phase.CheckSVar` (35), `trigger-param:ChangesZone.CheckSVar` (14), `trigger-param:AttackersDeclared.CheckSVar` (6) |
| 16 | `cross-trigger-param:*.ValidSA` | 64 | 27 | 3 | 38 | `trigger-param:SpellCast.ValidSA` (38), `trigger-param:AbilityCast.ValidSA` (26), `trigger-param:LandPlayed.ValidSA` (4) |
| 17 | `valid:(not)shares<Attr>` | 60 | 23 | 32 | 15 | `valid:sharesNameWith Targeted` (15), `valid:sharesNameWith TriggeredCard` (6), `valid:sharesCardTypeWith Targeted` (3) |
| 18 | `prompt:after-*` | 59 | 30 | 14 | 17 | `prompt:after-changezone` (17), `prompt:after-discard` (12), `prompt:after-sacrifice` (9) |
| 19 | `cross-api-param:*.ConditionPresent` | 58 | 1 | 9 | 34 | `param:ChangeZone.ConditionPresent` (34), `param:Untap.ConditionPresent` (9), `param:Tap.ConditionPresent` (6) |
| 20 | `cross-api-param:*.ActivationPhases` | 54 | 8 | 19 | 11 | `param:Effect.ActivationPhases` (11), `param:ChangeZone.ActivationPhases` (6), `param:Pump.ActivationPhases` (6) |
| 21 | `cross-api-param:*.CheckSVar` | 54 | 8 | 19 | 25 | `param:ChangeZone.CheckSVar` (25), `param:Effect.CheckSVar` (5), `param:Destroy.CheckSVar` (3) |
| 22 | `cross-api-param:*.TgtZone` | 54 | 6 | 16 | 8 | `param:Effect.TgtZone` (8), `param:Pump.TgtZone` (8), `param:PutCounter.TgtZone` (8) |
| 23 | `valid:ControlledBy <expr>` | 52 | 24 | 22 | 12 | `valid:ControlledBy TargetedOrController` (12), `valid:ControlledBy TargetedController` (9), `valid:ControlledBy Spawner>TriggeredTarget` (5) |
| 24 | `valid:!<negated>` | 51 | 25 | 25 | 7 | `valid:!ChosenCard` (7), `valid:!firstTurnControlled` (7), `valid:!CastSaSource` (5) |
| 25 | `cross-api-param:*.AtRandom` | 50 | 9 | 3 | 26 | `param:ChooseCard.AtRandom` (26), `param:ChangeZone.AtRandom` (20), `param:GenericChoice.AtRandom` (6) |
| 26 | `cross-api-param:*.Activator` | 46 | 32 | 17 | 7 | `param:Pump.Activator` (7), `param:Debuff.Activator` (5), `param:Destroy.Activator` (4) |
| 27 | `cross-trigger-param:*.ValidPlayer` | 40 | 9 | 7 | 27 | `trigger-param:Phase.ValidPlayer` (27), `trigger-param:CounterAddedOnce.ValidPlayer` (4), `trigger-param:Taps.ValidPlayer` (4) |
| 28 | `replacement:Draw.<SVar>` | 39 | 28 | 30 | 4 | `replacement:Draw.Dig` (4), `replacement:Draw.Prevent` (3), `replacement:Draw.DiscardOne` (2) |
| 29 | `cross-api-defined:*.Targeted-without-target` | 38 | 6 | 9 | 14 | `defined:ChangeZone.Targeted-without-target` (14), `defined:Pump.Targeted-without-target` (11), `defined:Animate.Targeted-without-target` (6) |
| 30 | `cross-api-param:*.ConditionZone` | 37 | 17 | 25 | 4 | `param:Play.ConditionZone` (4), `param:SetState.ConditionZone` (4), `param:Draw.ConditionZone` (3) |
| 31 | `cross-api-param:*.ConditionCompare` | 37 | 0 | 4 | 26 | `param:ChangeZone.ConditionCompare` (26), `param:Untap.ConditionCompare` (5), `param:Tap.ConditionCompare` (4) |
| 32 | `cross-api-param:*.ExileOnMoved` | 36 | 4 | 5 | 19 | `param:Effect.ExileOnMoved.Stack` (19), `param:Effect.ExileOnMoved.nothing-remembered` (10), `param:Effect.ExileOnMoved.Graveyard` (5) |
| 33 | `cross-api-defined:*.ParentTarget` | 35 | 14 | 14 | 8 | `defined:LoseLife.ParentTarget` (8), `defined:DealDamage.ParentTarget` (6), `defined:Discard.ParentTarget` (5) |
| 34 | `cross-api-param:*.Choices` | 35 | 2 | 7 | 9 | `param:CopyPermanent.Choices` (9), `param:RemoveCounter.Choices` (8), `param:PutCounter.Choices-with-subject` (5) |
| 35 | `cross-api-defined:*.Remembered-without-producer` | 35 | 0 | 9 | 8 | `defined:DealDamage.Remembered-without-producer` (8), `defined:Destroy.Remembered-without-producer` (5), `defined:Draw.Remembered-without-producer` (4) |
| 36 | `trigger-valid:ValidSource.<spec>` | 32 | 11 | 10 | 15 | `trigger-valid:ValidSource.Spell` (15), `trigger-valid:ValidSource.Spell.Aura` (5), `trigger-valid:ValidSource.Spell.OppCtrl` (3) |
| 37 | `cross-api-defined:*.TriggeredCard` | 32 | 9 | 6 | 16 | `defined:Pump.TriggeredCard` (16), `defined:ChangeZone.TriggeredCard` (11), `defined:Animate.TriggeredCard` (2) |
| 38 | `trigger-valid:ValidTarget.<spec>` | 32 | 5 | 17 | 7 | `trigger-valid:ValidTarget.Creature.YouCtrl+inZoneBattlefield` (7), `trigger-valid:ValidTarget.You` (7), `trigger-valid:ValidTarget.Creature.OppCtrl+inZoneBattlefield` (2) |
| 39 | `cross-api-param:*.Shuffle` | 32 | 1 | 3 | 24 | `param:ChangeZone.Shuffle` (24), `param:ChangeZoneAll.Shuffle` (6), `param:Manifest.Shuffle` (2) |
| 40 | `cross-api-param:*.Condition` | 30 | 15 | 17 | 4 | `param:ChangeZone.Condition` (4), `param:DealDamage.Condition` (3), `param:Destroy.Condition` (3) |

## 5. Still-Manual Partial Leftovers (`Still-Manual.md`)

- **Open Still-Manual items:** **409** across **191** areas (`~5,808` estimated faces on numeric rows + `199` `?` rows)

| Area | Open Rows | Summed Est. Faces |
|---|---:|---:|
| Triggers | 22 | 283 |
| ChangeZone | 19 | 114 |
| Combat | 19 | 290 |
| Attach | 11 | 119 |
| Replacements | 11 | 81 |
| Mana | 11 | 26 |
| Damage | 10 | 155 |
| Pump | 6 | 175 |
| Copy | 6 | 138 |
| Delayed triggers | 5 | 47 |
| Trigger gates | 5 | 30 |
| Casting | 5 | ? |
| Unless costs | 4 | 70 |
| Suspend | 4 | 6 |
| ChangeZoneAll | 4 | 25 |
| Dig | 4 | 35 |
| MayPlay statics | 4 | 192 |
| Counters | 4 | 97 |
| Continuous | 4 | 140 |
| GainControl | 4 | 28 |

## 6. Keyword (`K:`) Parser Gaps & Unmodelled Keywords

## Keyword lines (`K:`)

18627 `K:` lines on 14633 faces; 5501 have a spec parser, 5273 of those parse completely. Informational: these never veto a face or count toward the automated totals.

| Lines | Parsed | Keyword | Parser reasons |
|---:|---:|---|---|
| 1269 | 1265 | `Enchant` | `keyword:Enchant.selector` 4 |
| 656 | 627 | `Equip` | `keyword:Equip.selector` 13, `keyword:Equip.cost` 9, `keyword:Equip.reducecost` 7 |
| 479 | 457 | `etbCounter` | `keyword:etbCounter.count` 18, `keyword:etbCounter.condition` 3, `keyword:etbCounter.type` 1 |
| 430 | 216 | `ETBReplacement` | `keyword:ETBReplacement.variant` 33, `keyword:ETBReplacement.etbcopy:param:AddSVars` 11, `keyword:ETBReplacement.etbcopy:param:Clone.AddSVars` 11, `keyword:ETBReplacement.counter` 9 |
| 306 | 306 | `Cycling` |  |
| 241 | 239 | `Kicker` | `keyword:Kicker.cost:unknown:Forage` 1, `keyword:Kicker.cost:unknown:XMin1` 1 |
| 222 | 218 | `Protection` | `keyword:Protection.selector` 4 |
| 218 | 212 | `Flashback` | `keyword:Flashback.field:extra` 6, `keyword:Flashback.cost:unknown:XMin1` 1 |
| 193 | 193 | `Crew` |  |
| 153 | 141 | `Morph` | `keyword:Morph.morph:cost:Reveal` 5, `keyword:Morph.morph:cost:Discard` 2, `keyword:Morph.morph:cost:Return` 2, `keyword:Morph.morph:cost:Sac` 2 |
| 132 | 132 | `Devoid` |  |
| 107 | 107 | `Prowess` |  |
| 106 | 106 | `Convoke` |  |
| 106 | 106 | `TypeCycling` |  |
| 80 | 80 | `Cumulative upkeep` |  |
| 79 | 79 | `Affinity` |  |
| 76 | 30 | `Class` | `keyword:Class.level-trigger` 26, `keyword:Class.gated` 10, `keyword:Class.replacement` 6, `keyword:Class.svar-missing` 4 |
| 72 | 67 | `Suspend` | `keyword:Suspend.shape` 5 |
| 69 | 69 | `Station` |  |
| 62 | 62 | `Madness` |  |
| 58 | 58 | `Unearth` |  |
| 55 | 55 | `Foretell` |  |
| 47 | 46 | `Disguise` | `keyword:Disguise.field:extra` 1 |
| 45 | 45 | `Ninjutsu` |  |
| 42 | 42 | `Cascade` |  |
| 40 | 40 | `Buyback` |  |
| 37 | 37 | `Storm` |  |
| 36 | 36 | `Evoke` |  |
| 33 | 32 | `Escape` | `keyword:Escape.escape:exileAmount` 1 |
| 32 | 32 | `Saddle` |  |
| 30 | 30 | `Ascend` |  |
| 28 | 13 | `Overload` | `keyword:Overload.api:Animate` 4, `keyword:Overload.param:PumpAll.RememberPumped` 2, `keyword:Overload.param:PutCounterAll.RememberPut` 2, `keyword:Overload.api:CopyPermanent` 1 |
| 25 | 25 | `Exploit` |  |
| 24 | 23 | `Devour` | `keyword:Devour.count` 1 |
| 21 | 21 | `Spree` |  |
| 19 | 19 | `Multikicker` |  |
| 7 | 7 | `Tiered` |  |

12992 further `K:` lines (209 keyword names) have no spec parser yet.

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
| 225 | `Ward` |
| 133 | `Double Strike` |
| 133 | `Landwalk` |
| 114 | `Indestructible` |
| 110 | `Hexproof` |
| 79 | `Partner` |
| 63 | `Changeling` |
| 52 | `Echo` |
| 52 | `Partner with` |
| 48 | `StickerSheet` |
| 46 | `Start your engines` |
| 46 | `You may choose not to untap CARDNAME during your untap step.` |
| 45 | `Infect` |

## 7. Shelved / Non-Commander Breakdown (Excluded from Priority Rankings)

Total shelved faces: **`803`** (Alchemy, Planechase, Archenemy, Un-sets, Ante, Bookkeeping).

| Faces | Shelved Reason |
|---:|---|
| 158 | `trigger:ChaosEnsues` |
| 125 | `duration:Perpetual` |
| 88 | `makecard:name` |
| 84 | `trigger:SetInMotion` |
| 58 | `api:Bookkeeping` |
| 58 | `trigger:PlaneswalkedTo` |
| 45 | `trigger:CrankContraption` |
| 42 | `trigger:Specializes` |
| 39 | `api:Draft` |
| 34 | `api:PutSticker` |
| 21 | `api:OpenAttraction` |
| 19 | `api:AssembleContraption` |
| 18 | `param:MakeCard.Spellbook` |
| 17 | `makecard:not-conjure` |
| 17 | `api:Abandon` |
| 15 | `count:Intensity` |
| 9 | `api:Planeswalk` |
| 9 | `trigger:PlaneswalkedFrom` |
| 8 | `api:Heist` |
| 8 | `defined:DealDamage.TriggeredDefender.Opponent & Valid Planeswalker.TriggeredDefender` |
| 7 | `makecard:player` |
| 7 | `trigger:StickerPlaced` |
| 6 | `api:ChaosEnsues` |
| 5 | `trigger-zone:Destination.Ante` |
| 5 | `selector:stickered` |
| 5 | `seek:player` |
| 5 | `mode:Unspecialize` |
| 4 | `count:CardStickers` |
| 4 | `param:MakeCard.SpellbookName` |
| 3 | `param:RollDice.ToVisitYourAttractions` |
| 3 | `trigger:ConjureAll` |
| 3 | `api:Subgame` |
| 2 | `valid:stickeredWith Name` |
| 2 | `trigger-valid:Planeswalker.Bolas` |
| 2 | `trigger-param:RolledDie.RolledToVisitAttractions` |
| 2 | `trigger:VisitAttraction` |
| 2 | `api:LosePerpetual` |
| 2 | `valid:stickeredWith Art` |
| 2 | `param:MakeCard.SpellbookAmount` |
| 1 | `valid:$StickerToughness` |

## 8. All Remaining Real Blocking Rules >= 5 Faces (753 of 4612 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 294 | 48 | 04. Subjects, Selectors & Targets | `targets:none` |
| 121 | 4 | 04. Subjects, Selectors & Targets | `valid:Player` |
| 121 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChangeType` |
| 119 | 0 | 02. Context: Remembered / LKI / Triggered | `replacement:remembered` |
| 117 | 85 | 07. Triggers, Replacements & Delayed | `replacement:Counter` |
| 103 | 14 | 02. Context: Remembered / LKI / Triggered | `trigger:remembered` |
| 89 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddKeyword` |
| 88 | 12 | 03. Continuous, Layers, Durations & Grants | `static:mode.Continuous` |
| 82 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Hidden` |
| 76 | 18 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddTrigger` |
| 76 | 6 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Chooser` |
| 73 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Library` |
| 70 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Command` |
| 66 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseSource` |
| 65 | 36 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Stack` |
| 64 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Exile` |
| 59 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:defined` |
| 56 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.Condition` |
| 55 | 3 | 04. Subjects, Selectors & Targets | `param:ChangeZone.DefinedPlayer` |
| 53 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:NameCard` |
| 51 | 15 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCounters` |
| 51 | 22 | 04. Subjects, Selectors & Targets | `targets:many` |
| 50 | 19 | 05. Expressions, Counts & Amounts | `expr:Token.TokenAmount` |
| 50 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.Static` |
| 50 | 7 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.IsPresent` |
| 48 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.IsPresent` |
| 47 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Battlefield` |
| 45 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Stack` |
| 44 | 0 | 11. Unclassified | `Graveyard` |
| 44 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.` |
| 44 | 0 | 04. Subjects, Selectors & Targets | `param:Counter.Defined` |
| 43 | 1 | 04. Subjects, Selectors & Targets | `valid:NamedCard` |
| 43 | 6 | 07. Triggers, Replacements & Delayed | `replacement:Untap` |
| 41 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Pump.PumpZone` |
| 41 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetPower` |
| 41 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetToughness` |
| 41 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.CheckSVar` |
| 40 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:OptionalCost` |
| 40 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.EffectZone` |
| 40 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddSVar` |
| 40 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:combat` |
| 40 | 5 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.ChangeNum` |
| 40 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards` |
| 39 | 19 | 10. Other Per-API Parameters | `param:RemoveAllAbilities` |
| 38 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.GainControl` |
| 38 | 15 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidSA` |
| 38 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberObjects` |
| 38 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.ValidTgts` |
| 38 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.UseImprinted` |
| 37 | 0 | 11. Unclassified | `Exile` |
| 36 | 4 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:not-remembered` |
| 36 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileEffect` |
| 35 | 0 | 10. Other Per-API Parameters | `param:Repeat.MaxRepeat:missing` |
| 35 | 16 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.CheckSVar` |
| 35 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Parent` |
| 34 | 13 | 04. Subjects, Selectors & Targets | `valid:You` |
| 34 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionPresent` |
| 34 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.SVarCompare` |
| 33 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AffectedDefined` |
| 33 | 15 | 10. Other Per-API Parameters | `param:Branch.BranchConditionSVar` |
| 32 | 32 | 07. Triggers, Replacements & Delayed | `trigger:Mutates` |
| 31 | 1 | 10. Other Per-API Parameters | `param:Clone.CloneTarget` |
| 31 | 10 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddStaticAbility` |
| 31 | 3 | 11. Unclassified | `choosenumber:bounds` |
| 31 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionDefined` |
| 31 | 14 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities` |
| 30 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeCast` |
| 30 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveAllAbilities` |
| 30 | 4 | 10. Other Per-API Parameters | `param:Discard.Mode` |
| 30 | 15 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Graveyard` |
| 29 | 11 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedTo` |
| 29 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast` |
| 28 | 16 | 04. Subjects, Selectors & Targets | `valid:Targeted` |
| 28 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:mode.ReduceCost` |
| 27 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Hand` |
| 27 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidPlayer` |
| 27 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Play.nothing-remembered` |
| 26 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `source:Clone` |
| 26 | 12 | 04. Subjects, Selectors & Targets | `valid:blockingSource` |
| 26 | 0 | 10. Other Per-API Parameters | `param:Effect.EffectOwner` |
| 26 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionCompare` |
| 26 | 0 | 05. Expressions, Counts & Amounts | `zone:ChangeZone.ChangeNum` |
| 26 | 11 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSA` |
| 26 | 7 | 04. Subjects, Selectors & Targets | `valid:NotDefinedTargeted` |
| 26 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.Defined` |
| 26 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChooseCard.AtRandom` |
| 26 | 0 | 01. Condition & Activation Timing Gates | `param:Repeat.RepeatSVarCompare` |
| 25 | 6 | 01. Condition & Activation Timing Gates | `param:ChangeZone.CheckSVar` |
| 25 | 0 | 04. Subjects, Selectors & Targets | `valid:PairedWith` |
| 24 | 7 | 04. Subjects, Selectors & Targets | `param:Play.Valid` |
| 24 | 8 | 04. Subjects, Selectors & Targets | `valid:cmcEQX` |
| 24 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:no-choices` |
| 24 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Shuffle` |
| 24 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Phase` |
| 24 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.ValidTgts` |
| 24 | 0 | 04. Subjects, Selectors & Targets | `valid:Paired` |
| 24 | 0 | 01. Condition & Activation Timing Gates | `param:Repeat.RepeatCheckSVar` |
| 23 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenCard` |
| 23 | 2 | 10. Other Per-API Parameters | `param:Clone.GainThisAbility` |
| 23 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggerRemembered` |
| 23 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Secondary` |
| 23 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Static` |
| 23 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.Static` |
| 23 | 3 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberTokens` |
| 22 | 4 | 04. Subjects, Selectors & Targets | `valid:nonChosenCard` |
| 22 | 2 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber` |
| 22 | 6 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetChanged` |
| 22 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCreatureTypes` |
| 22 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ExcessSVar` |
| 22 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.TopOfLibrary` |
| 22 | 7 | 01. Condition & Activation Timing Gates | `condition:after-changezone` |
| 21 | 8 | 02. Context: Remembered / LKI / Triggered | `param:Draw.RememberDrawn` |
| 21 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ExileFaceDown` |
| 20 | 9 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Exile` |
| 20 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Mana` |
| 20 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCardTypes` |
| 20 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Graveyard` |
| 20 | 5 | 10. Other Per-API Parameters | `param:Effect.Boon` |
| 20 | 2 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberDamaged` |
| 20 | 1 | 04. Subjects, Selectors & Targets | `param:GenericChoice.ValidTgts` |
| 20 | 12 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithMayLook` |
| 20 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AtRandom` |
| 19 | 7 | 04. Subjects, Selectors & Targets | `valid:ChosenCtrl` |
| 19 | 0 | 05. Expressions, Counts & Amounts | `expr:ChooseCard.Amount` |
| 19 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:amount` |
| 19 | 1 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Stack` |
| 19 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Graveyard` |
| 19 | 13 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase` |
| 18 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopySpellAbility` |
| 18 | 2 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionDefined` |
| 18 | 11 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberChanged` |
| 18 | 2 | 03. Continuous, Layers, Durations & Grants | `duration:UntilUntaps` |
| 18 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ValidTgts` |
| 18 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CharacteristicDefining` |
| 18 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:Relative` |
| 18 | 1 | 02. Context: Remembered / LKI / Triggered | `count:RememberedNumber` |
| 18 | 0 | 07. Triggers, Replacements & Delayed | `mode:TurnFaceUp` |
| 18 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Sideboard` |
| 18 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantRegenerate` |
| 18 | 10 | 09. Distinct Unimplemented APIs & Mechanics | `choose:spell-reader` |
| 17 | 12 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredTarget` |
| 17 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetCounter` |
| 17 | 0 | 10. Other Per-API Parameters | `param:Discard.DefinedCards` |
| 17 | 4 | 01. Condition & Activation Timing Gates | `condition:Remembered` |
| 17 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Library` |
| 17 | 8 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezone` |
| 16 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeActivated` |
| 16 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.TriggerAmount` |
| 16 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlayPlayer` |
| 16 | 3 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionCheckSVar` |
| 16 | 10 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.All` |
| 16 | 8 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveKeyword` |
| 16 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ParentTarget` |
| 16 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:Remembered` |
| 16 | 3 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberPlayed` |
| 16 | 1 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionCheckSVar` |
| 16 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.(none)` |
| 16 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Reveal` |
| 16 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature` |
| 16 | 4 | 01. Condition & Activation Timing Gates | `condition:after-putcounter` |
| 16 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard` |
| 16 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & Self` |
| 15 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedBySource` |
| 15 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SelflessDmg` |
| 15 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.PresentZone` |
| 15 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Hand` |
| 15 | 7 | 05. Expressions, Counts & Amounts | `expr:Dig.DigNum` |
| 15 | 7 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBTapped` |
| 15 | 1 | 01. Condition & Activation Timing Gates | `condition:Remembered-without-producer` |
| 15 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith Targeted` |
| 15 | 5 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell` |
| 15 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredCardLKICopy` |
| 15 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Solved` |
| 15 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:look-at` |
| 15 | 6 | 10. Other Per-API Parameters | `param:Draw.OptionalDecider` |
| 14 | 2 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Targeted-without-target` |
| 14 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberCounteredCMC` |
| 14 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOf` |
| 14 | 3 | 10. Other Per-API Parameters | `param:ChoosePlayer.Random` |
| 14 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberSVarAmount` |
| 14 | 9 | 03. Continuous, Layers, Durations & Grants | `grants:Triggers.targeted` |
| 14 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Graveyard` |
| 14 | 6 | 04. Subjects, Selectors & Targets | `defined:Draw.Targeted` |
| 14 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.SVarCompare` |
| 14 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.source` |
| 14 | 12 | 08. Costs, Mana, Flow & Other Statics | `param:SubAbility` |
| 14 | 7 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.CheckSVar` |
| 14 | 4 | 04. Subjects, Selectors & Targets | `valid:faceDown` |
| 14 | 6 | 04. Subjects, Selectors & Targets | `valid:Spell` |
| 14 | 0 | 10. Other Per-API Parameters | `param:RemoveEnchantmentTypes` |
| 14 | 1 | 10. Other Per-API Parameters | `param:RemoveThisAbility` |
| 14 | 13 | 08. Costs, Mana, Flow & Other Statics | `static:AssignCombatDamageAsUnblocked` |
| 14 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Suspend` |
| 13 | 4 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.Duration` |
| 13 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:Valid` |
| 13 | 3 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedCards` |
| 13 | 0 | 04. Subjects, Selectors & Targets | `param:Play.Controller` |
| 13 | 5 | 04. Subjects, Selectors & Targets | `valid:nonColorless` |
| 13 | 6 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddType` |
| 13 | 0 | 11. Unclassified | `Hand` |
| 13 | 0 | 11. Unclassified | `Library` |
| 13 | 7 | 10. Other Per-API Parameters | `param:AtEOT` |
| 13 | 7 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DealDamage` |
| 13 | 8 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.StaticEffect` |
| 13 | 3 | 10. Other Per-API Parameters | `param:DealDamage.DamageSource` |
| 13 | 7 | 04. Subjects, Selectors & Targets | `valid:Any` |
| 13 | 1 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidSource` |
| 13 | 0 | 04. Subjects, Selectors & Targets | `valid:inZoneBattlefield` |
| 13 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Shuffle` |
| 13 | 0 | 10. Other Per-API Parameters | `param:RevertCost` |
| 13 | 0 | 10. Other Per-API Parameters | `param:Vote.StoreVoteNum` |
| 13 | 5 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<1/LOYALTY>` |
| 13 | 1 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.DefinedPlayer` |
| 12 | 9 | 09. Distinct Unimplemented APIs & Mechanics | `api:Airbend` |
| 12 | 6 | 04. Subjects, Selectors & Targets | `valid:cmcLEX` |
| 12 | 7 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.RememberTokens` |
| 12 | 4 | 04. Subjects, Selectors & Targets | `valid:targetedBy` |
| 12 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfZones` |
| 12 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterType2` |
| 12 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack` |
| 12 | 7 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeText` |
| 12 | 8 | 04. Subjects, Selectors & Targets | `valid:ControlledBy TargetedOrController` |
| 12 | 5 | 10. Other Per-API Parameters | `param:RemoveKeywords` |
| 12 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextUntap` |
| 12 | 7 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.expr` |
| 12 | 2 | 02. Context: Remembered / LKI / Triggered | `param:RememberControlled` |
| 12 | 4 | 05. Expressions, Counts & Amounts | `expr:PutCounter.CounterNum` |
| 12 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.DefinedCards` |
| 12 | 8 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Banding` |
| 12 | 10 | 07. Triggers, Replacements & Delayed | `static:Panharmonicon` |
| 12 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredCardLKICopy` |
| 12 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.ExileFaceDown` |
| 12 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenToughness` |
| 12 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:DirectRemembered` |
| 12 | 5 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.Attacked` |
| 12 | 5 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberCountered` |
| 12 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-discard` |
| 12 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.Static` |
| 12 | 0 | 11. Unclassified | `Stack` |
| 12 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.FallbackAbility` |
| 11 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Zone` |
| 11 | 11 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredBlockerLKICopy` |
| 11 | 2 | 01. Condition & Activation Timing Gates | `param:ConditionCheckSVar` |
| 11 | 6 | 03. Continuous, Layers, Durations & Grants | `affected:AttachedBy Self` |
| 11 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.PresentCompare` |
| 11 | 5 | 04. Subjects, Selectors & Targets | `param:DamageAll.ValidTgts` |
| 11 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:CantPlayLand` |
| 11 | 2 | 04. Subjects, Selectors & Targets | `defined:RevealHand.Targeted` |
| 11 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredAttackerLKICopy` |
| 11 | 6 | 07. Triggers, Replacements & Delayed | `trigger-param:Discarded.ValidCause` |
| 11 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted-without-target` |
| 11 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantSacrifice` |
| 11 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggerRememberAmount` |
| 11 | 6 | 01. Condition & Activation Timing Gates | `token-param:CheckSVar` |
| 11 | 9 | 07. Triggers, Replacements & Delayed | `trigger:Attached` |
| 11 | 6 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.IsPresent` |
| 11 | 4 | 03. Continuous, Layers, Durations & Grants | `duration:AsLongAsInPlay` |
| 11 | 6 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredCard` |
| 11 | 6 | 04. Subjects, Selectors & Targets | `valid:attackingYou` |
| 11 | 10 | 10. Other Per-API Parameters | `param:TgtZone` |
| 11 | 7 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Counters` |
| 11 | 7 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Targeted` |
| 11 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLegendRule` |
| 11 | 1 | 01. Condition & Activation Timing Gates | `param:Effect.ActivationPhases` |
| 11 | 7 | 03. Continuous, Layers, Durations & Grants | `grants:Replacements` |
| 11 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.NoShuffle` |
| 11 | 9 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:X` |
| 11 | 0 | 10. Other Per-API Parameters | `param:Effect.Abilities` |
| 11 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SelectPrompt` |
| 11 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.TargetedController` |
| 11 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatPresent` |
| 11 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.Imprint` |
| 11 | 10 | 09. Distinct Unimplemented APIs & Mechanics | `api:VillainousChoice` |
| 11 | 0 | 10. Other Per-API Parameters | `param:EffectZone` |
| 11 | 3 | 02. Context: Remembered / LKI / Triggered | `count:Imprinted` |
| 11 | 7 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddHiddenKeyword` |
| 11 | 1 | 04. Subjects, Selectors & Targets | `expr:TargetOnly.TargetMax` |
| 11 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:LandPlayed.Static` |
| 11 | 8 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBExile` |
| 11 | 0 | 02. Context: Remembered / LKI / Triggered | `param:GenericChoice.TempRemember` |
| 11 | 2 | 05. Expressions, Counts & Amounts | `expr:Mana.Amount` |
| 10 | 3 | 05. Expressions, Counts & Amounts | `expr:Draw.NumCards` |
| 10 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.CopyForEachCanTarget` |
| 10 | 5 | 04. Subjects, Selectors & Targets | `param:DestroyAll.ValidTgts` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `param:FlipCoin.ValidTgts` |
| 10 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedLKI` |
| 10 | 5 | 03. Continuous, Layers, Durations & Grants | `param:PumpAll.PumpZone` |
| 10 | 2 | 10. Other Per-API Parameters | `param:Optional` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Clone.AddSVars` |
| 10 | 0 | 10. Other Per-API Parameters | `param:AllValid` |
| 10 | 5 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.TriggeredSourceLKICopy` |
| 10 | 1 | 01. Condition & Activation Timing Gates | `param:Untap.ConditionDefined` |
| 10 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChooseFromDefined` |
| 10 | 0 | 10. Other Per-API Parameters | `param:SetColor` |
| 10 | 1 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.IsPresent` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Pump.DefinedKW` |
| 10 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:Cloak` |
| 10 | 7 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:optional-confirm` |
| 10 | 1 | 10. Other Per-API Parameters | `param:TargetMax` |
| 10 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTwice` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `targets:TargetOnly.TgtZone` |
| 10 | 9 | 07. Triggers, Replacements & Delayed | `trigger:DamageAll` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DoDay` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `trigger:DayTimeChanges` |
| 10 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenPower` |
| 10 | 3 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ExileOnMoved.nothing-remembered` |
| 10 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RemoveCounter.RememberAmount` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatDefined` |
| 10 | 3 | 05. Expressions, Counts & Amounts | `expr:GainLife.LifeAmount` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.AttackedTarget` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `targets:Repeat` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `param:Repeat.ValidTgts` |
| 10 | 2 | 03. Continuous, Layers, Durations & Grants | `duration:AsLongAsControl` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZoneAll` |
| 10 | 1 | 02. Context: Remembered / LKI / Triggered | `token-param:ImprintTokens` |
| 10 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:Remembered` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:Clone` |
| 9 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidActivatingPlayer` |
| 9 | 2 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.ConditionCheckSVar` |
| 9 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Placer` |
| 9 | 4 | 04. Subjects, Selectors & Targets | `valid:ControlledBy TargetedController` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.PromptToSkipOptionalAbility` |
| 9 | 3 | 05. Expressions, Counts & Amounts | `count:AffectedX` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `static:count` |
| 9 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounter.type` |
| 9 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestinationAlternative` |
| 9 | 0 | 01. Condition & Activation Timing Gates | `param:Untap.ConditionPresent` |
| 9 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:missing` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Draw` |
| 9 | 4 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBReplace` |
| 9 | 7 | 08. Costs, Mana, Flow & Other Statics | `branch:after-putcounter` |
| 9 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.DefinedCards:Targeted` |
| 9 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<X>` |
| 9 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.Choices` |
| 9 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopyPermanent` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.` |
| 9 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceRevealToController` |
| 9 | 2 | 02. Context: Remembered / LKI / Triggered | `param:DigUntil.ImprintFound` |
| 9 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ChoiceAmount` |
| 9 | 5 | 01. Condition & Activation Timing Gates | `token-param:IsPresent` |
| 9 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.RememberLKI` |
| 9 | 7 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-sacrifice` |
| 9 | 1 | 04. Subjects, Selectors & Targets | `valid:ChangeZoneAll.nothing-valid` |
| 9 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.ForgetOtherRemembered` |
| 9 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.TriggerController` |
| 9 | 1 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Calculate` |
| 9 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.SVarCompare` |
| 9 | 6 | 05. Expressions, Counts & Amounts | `expr:DealDamage.NumDmg` |
| 9 | 6 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredAttackers` |
| 9 | 2 | 04. Subjects, Selectors & Targets | `valid:StrictlySelf` |
| 9 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Attacking` |
| 9 | 1 | 04. Subjects, Selectors & Targets | `valid:suspended` |
| 9 | 0 | 10. Other Per-API Parameters | `param:CharacteristicDefining` |
| 9 | 7 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.AtEOT` |
| 9 | 9 | 05. Expressions, Counts & Amounts | `count:Exiled` |
| 9 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.NumCards.expr` |
| 9 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.RaiseCost` |
| 9 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.DelayedTriggerDefinedPlayer` |
| 9 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.DelayedTriggerDefinedPlayer` |
| 9 | 7 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all damage that would be dealt to CARDNAME.` |
| 9 | 4 | 01. Condition & Activation Timing Gates | `delayed:Condition` |
| 9 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.EffectSource` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.ValidTgts` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextTurn` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberOriginalTokens` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.ReduceLoss` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SharedRestrictions` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SharedKeywordsZone` |
| 8 | 0 | 10. Other Per-API Parameters | `param:SharedKeywordsZone` |
| 8 | 0 | 10. Other Per-API Parameters | `param:SharedRestrictions` |
| 8 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAllCreatureTypes` |
| 8 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.Choices` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Battlefield` |
| 8 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlreadyRevealed` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `param:Pump.TgtZone` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.Controller` |
| 8 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidSA` |
| 8 | 7 | 05. Expressions, Counts & Amounts | `count:TriggerCount` |
| 8 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.TriggeredTarget` |
| 8 | 7 | 05. Expressions, Counts & Amounts | `count:Teamwork` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberAmount` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `valid:YouDontOwn` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.with-ValidTgts` |
| 8 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredSourceController` |
| 8 | 8 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayBeforeETB` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.PresentZone` |
| 8 | 4 | 07. Triggers, Replacements & Delayed | `trigger:RolledDieOnce` |
| 8 | 0 | 10. Other Per-API Parameters | `param:Secondary` |
| 8 | 2 | 04. Subjects, Selectors & Targets | `param:CopySpellAbility.Controller` |
| 8 | 4 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddReplacementEffect` |
| 8 | 6 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Transformed` |
| 8 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:CantPutCounter` |
| 8 | 4 | 07. Triggers, Replacements & Delayed | `trigger:LosesGame` |
| 8 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetType` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Prevent` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `valid:TargetedPlayerOwn` |
| 8 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeCombatants` |
| 8 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoReveal` |
| 8 | 6 | 07. Triggers, Replacements & Delayed | `trigger:FacesDilemma` |
| 8 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.ParentTarget` |
| 8 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithoutManaCost` |
| 8 | 1 | 01. Condition & Activation Timing Gates | `condition:Optional` |
| 8 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredAttackerLKICopy` |
| 8 | 0 | 11. Unclassified | `Command` |
| 8 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPutP1P1` |
| 8 | 4 | 02. Context: Remembered / LKI / Triggered | `param:ManifestDread.RememberManifested` |
| 8 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlPlayer` |
| 8 | 6 | 09. Distinct Unimplemented APIs & Mechanics | `api:EndTurn` |
| 8 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Dig.RememberRevealed` |
| 8 | 5 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.mana` |
| 8 | 2 | 04. Subjects, Selectors & Targets | `defined:Enchanted` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.TgtZone` |
| 8 | 7 | 08. Costs, Mana, Flow & Other Statics | `unless:per-counter` |
| 8 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Hand` |
| 8 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Choices` |
| 8 | 0 | 11. Unclassified | `choosenumber:defined` |
| 8 | 8 | 05. Expressions, Counts & Amounts | `count:LastStateBattlefieldWithFallback` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.PresentZone` |
| 8 | 3 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidTarget` |
| 8 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.ValidAfterStack` |
| 8 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.ForgetChanged` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.Remembered-without-producer` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `param:PutCounter.TgtZone` |
| 7 | 1 | 04. Subjects, Selectors & Targets | `defined:AlterAttribute` |
| 7 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextTurn` |
| 7 | 7 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.TokenReplace` |
| 7 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:PreventDamage.PreventionSubAbility` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.ShieldEffectTarget` |
| 7 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.IsPresent` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CastSa Spell.MayPlaySource` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost` |
| 7 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptional` |
| 7 | 4 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone` |
| 7 | 2 | 04. Subjects, Selectors & Targets | `valid:withFirst Strike` |
| 7 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:NamedCard` |
| 7 | 3 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.Duration` |
| 7 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:TimeTravel` |
| 7 | 1 | 03. Continuous, Layers, Durations & Grants | `param:CopyPermanent.AtEOT` |
| 7 | 4 | 02. Context: Remembered / LKI / Triggered | `count:ExiledWith` |
| 7 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Pump` |
| 7 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayCost` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.You` |
| 7 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSourceSAController` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 1` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 2` |
| 7 | 5 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidSAonCard` |
| 7 | 2 | 07. Triggers, Replacements & Delayed | `replacement:GameLoss` |
| 7 | 1 | 10. Other Per-API Parameters | `param:Draw.Upto` |
| 7 | 3 | 10. Other Per-API Parameters | `param:DamageAll.DamageSource` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ExcessSVarCondition` |
| 7 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredPlayer` |
| 7 | 2 | 04. Subjects, Selectors & Targets | `valid:!firstTurnControlled` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `valid:Opponent` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `shape:playerTargetWithoutCard` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `token-owner:ThisTargetedPlayer` |
| 7 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:Assimilate` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:TwoPiles.FaceDown` |
| 7 | 6 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.FirstTime` |
| 7 | 3 | 01. Condition & Activation Timing Gates | `condition:after-destroy` |
| 7 | 4 | 05. Expressions, Counts & Amounts | `count:PlayerCountPlayers` |
| 7 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.expr` |
| 7 | 4 | 01. Condition & Activation Timing Gates | `param:Scry.ConditionCheckSVar` |
| 7 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:not-top` |
| 7 | 0 | 10. Other Per-API Parameters | `param:TargetsForEachPlayer` |
| 7 | 4 | 07. Triggers, Replacements & Delayed | `trigger:SpellAbilityCast` |
| 7 | 5 | 05. Expressions, Counts & Amounts | `count:PlayerCountPropertyYou` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PutCounter.MinChoiceAmount` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedAsYouChoose` |
| 7 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.Announce` |
| 7 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:EndOfTurn` |
| 7 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.PresentCompare` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:GenericChoice.ConditionCheckSVar` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:GenericChoice.ConditionSVarCompare` |
| 7 | 2 | 10. Other Per-API Parameters | `param:Clone.ChoiceTitle` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:ConditionSVarCompare` |
| 7 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Crewed` |
| 7 | 7 | 10. Other Per-API Parameters | `param:Pump.Activator` |
| 7 | 3 | 05. Expressions, Counts & Amounts | `expr:Surveil.Amount` |
| 7 | 3 | 07. Triggers, Replacements & Delayed | `trigger:FlippedCoin` |
| 7 | 0 | 11. Unclassified | `Battlefield` |
| 7 | 3 | 02. Context: Remembered / LKI / Triggered | `param:Manifest.RememberManifested` |
| 7 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ChangesController` |
| 7 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPlayLand` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `valid:!ChosenCard` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `shape:noSubject` |
| 7 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.ImprintCards` |
| 7 | 2 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextUpkeep` |
| 7 | 3 | 10. Other Per-API Parameters | `param:RollDice.Modifier` |
| 7 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-token` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Library` |
| 7 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Token` |
| 7 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:keyword` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:EnchantedController` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CopyFromChosenName` |
| 7 | 4 | 10. Other Per-API Parameters | `param:ReduceCost` |
| 7 | 7 | 09. Distinct Unimplemented APIs & Mechanics | `api:Meld` |
| 7 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredTarget` |
| 7 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlockBy` |
| 7 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DigUntil.ImprintRevealed` |
| 7 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Stack` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMax` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMin` |
| 7 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CantDraw` |
| 7 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.YouCtrl+inZoneBattlefield` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoMoveRevealed` |
| 7 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatOptionalForEachPlayer` |
| 7 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatOptionalMessage` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.Activate` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.EffectSource` |
| 6 | 5 | 10. Other Per-API Parameters | `param:Pump.CanBlockAmount` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+bargained` |
| 6 | 4 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ParentTarget` |
| 6 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidCards2` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `param:Tap.ConditionPresent` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `param:Tap.ConditionDefined` |
| 6 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:Unattach` |
| 6 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection from red` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTriggerExecute` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTrigger` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Choser` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `defined:ThisTargetedCard` |
| 6 | 1 | 04. Subjects, Selectors & Targets | `delayed:ChangesZone.ValidCard` |
| 6 | 2 | 05. Expressions, Counts & Amounts | `count:PlayerCountOpponents` |
| 6 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OptionalDecider` |
| 6 | 4 | 10. Other Per-API Parameters | `param:RemoveTypes` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `valid:ActivePlayerCtrl` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `targets:SacrificeAll` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `param:SacrificeAll.ValidTgts` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.with-ValidTgts` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.Targeted-without-target` |
| 6 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardController` |
| 6 | 2 | 04. Subjects, Selectors & Targets | `defined:Animate.Targeted-without-target` |
| 6 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredActivator` |
| 6 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith TriggeredCard` |
| 6 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.expr` |
| 6 | 4 | 04. Subjects, Selectors & Targets | `valid:cmcLEY` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `valid:Teamwork` |
| 6 | 1 | 07. Triggers, Replacements & Delayed | `trigger:TurnBegin` |
| 6 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ActivationPhases` |
| 6 | 6 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Any` |
| 6 | 6 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBShuffle` |
| 6 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:Triggered` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `param:Condition` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `trigger-param:ChangesZone.CheckOnTriggeredCard` |
| 6 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:GenericChoice.AtRandom` |
| 6 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:MakeCard.Library` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersType` |
| 6 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LandTapped` |
| 6 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestAltSVar` |
| 6 | 6 | 05. Expressions, Counts & Amounts | `count:IfCastInOwnMainPhase` |
| 6 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ChosenCard` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.IsPresent2` |
| 6 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShuffleNonMandatory` |
| 6 | 1 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ActivationPhases` |
| 6 | 4 | 10. Other Per-API Parameters | `param:CopyPermanent.AtEOTTrig` |
| 6 | 2 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberNewCard` |
| 6 | 2 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenCard` |
| 6 | 0 | 05. Expressions, Counts & Amounts | `count:OptionalGenericCostPaid` |
| 6 | 2 | 04. Subjects, Selectors & Targets | `defined:ChosenCard` |
| 6 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Shuffle` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `affected:missing` |
| 6 | 2 | 05. Expressions, Counts & Amounts | `count:TargetedPlayer` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.TopCardOfLibraryIs` |
| 6 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Proliferate` |
| 6 | 5 | 05. Expressions, Counts & Amounts | `count:TopOfLibraryCMC` |
| 6 | 3 | 10. Other Per-API Parameters | `param:HiddenKeywords` |
| 6 | 1 | 05. Expressions, Counts & Amounts | `count:ChosenCard` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:unexpected` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:player` |
| 6 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SpellCopy` |
| 6 | 0 | 10. Other Per-API Parameters | `param:RemoveCreatureTypes` |
| 6 | 2 | 01. Condition & Activation Timing Gates | `condition:after-sacrifice` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberLKI` |
| 6 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPosition` |
| 6 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckSVar` |
| 6 | 1 | 05. Expressions, Counts & Amounts | `expr:TargetMax` |
| 6 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:selector:NamedCard` |
| 6 | 0 | 11. Unclassified | `CantBlock` |
| 6 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterNum2` |
| 6 | 5 | 10. Other Per-API Parameters | `param:CopySpellAbility.NonLegendary` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedSource` |
| 6 | 5 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgSelf` |
| 6 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.ChooseAnyNumber` |
| 6 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Secretly` |
| 6 | 1 | 11. Unclassified | `choosenumber:unused` |
| 6 | 1 | 04. Subjects, Selectors & Targets | `valid:faceUp` |
| 6 | 4 | 10. Other Per-API Parameters | `param:DealDamage.ExcessDamage` |
| 6 | 5 | 04. Subjects, Selectors & Targets | `defined:Sacrificed` |
| 6 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:selector` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DelayTriggerRemembered` |
| 6 | 5 | 04. Subjects, Selectors & Targets | `valid:CrewedThisTurn` |
| 6 | 1 | 04. Subjects, Selectors & Targets | `param:Manifest.Defined` |
| 6 | 4 | 04. Subjects, Selectors & Targets | `valid:blockedThisTurn` |
| 6 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-condition` |
| 6 | 0 | 05. Expressions, Counts & Amounts | `param:FlipCoin.Amount` |
| 6 | 0 | 10. Other Per-API Parameters | `param:Charm.Pawprint` |
| 6 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredCardLKICopy` |
| 6 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.EnKorDmg` |
| 6 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:PlayerCountOpponents` |
| 6 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetingPlayer` |
| 6 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.TgtPrompt` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberLKI` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `valid:CanEnchantSource` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedToPlayer` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bands with other:Creature.Legendary:legendary creatures` |
| 5 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlSpell` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-changezone` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.RememberTargets` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `valid:IsSuspected` |
| 5 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddSVars` |
| 5 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddTriggers` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection from black` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `repeat:StoreSVar.UnlessPayer` |
| 5 | 2 | 05. Expressions, Counts & Amounts | `expr:Discover.Num` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection` |
| 5 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlayWithFlash` |
| 5 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:Caster` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTarget.FirstTime` |
| 5 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:DayTime` |
| 5 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.DividedAsYouChoose` |
| 5 | 5 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Persist` |
| 5 | 0 | 10. Other Per-API Parameters | `param:RollDice.ChosenSVar` |
| 5 | 0 | 10. Other Per-API Parameters | `param:RollDice.OtherSVar` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CantHaveKeyword` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Graveyard` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `param:Untap.ConditionCompare` |
| 5 | 0 | 05. Expressions, Counts & Amounts | `param:RollDice.Amount` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.inZoneBattlefield` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantTarget` |
| 5 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Choices-with-subject` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:pt` |
| 5 | 3 | 11. Unclassified | `phase:SkipPhase.Untap` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Discard.RememberDiscarded` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:StackDescription` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.ParentTarget` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.FirstCombat` |
| 5 | 4 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<4>` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.ChosenCard` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Exerted` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Remembered-without-producer` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `valid:inZoneHand` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredTargetController` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `count:CastTotalManaSpent` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.ImprintPlayed` |
| 5 | 2 | 01. Condition & Activation Timing Gates | `param:PlayerTurn` |
| 5 | 4 | 04. Subjects, Selectors & Targets | `valid:cmcEQY` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:cmcEQX` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:Announce` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Announce` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `expr:Incubate.Amount` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:TopGraveyardCreature` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveExile` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell.Aura` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:valid-sa` |
| 5 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Always.IsPresent` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.RememberObjects` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.All` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:!CastSaSource` |
| 5 | 2 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.CountSVar` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Library` |
| 5 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumAtt` |
| 5 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.DefinedMagnet` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredBlockerController` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.PrimaryPrompt` |
| 5 | 2 | 01. Condition & Activation Timing Gates | `condition:after-removecounter` |
| 5 | 3 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all damage that would be dealt by CARDNAME.` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Adventure` |
| 5 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceOptional` |
| 5 | 3 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.HIDDEN CARDNAME can't attack.` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `count:Revealed` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Mill<1>` |
| 5 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:BecomesBlocked` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ChosenColor:chosenColor:Card.CardUID_HostCardUID` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Vote.Choices` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Vote.Secretly` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeDragons` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeKhans` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Optional` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `param:Play.ValidTgts` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:Intensify` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:YourTeamCtrl` |
| 5 | 1 | 10. Other Per-API Parameters | `param:TargetsWithSharedCardType` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `Triggered` |
| 5 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Exile` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger:Shuffled` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ManaNotSpent` |
| 5 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.FlipUntilYouLose` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Return<1/Land.nonLair/non-Lair land>` |
| 5 | 4 | 04. Subjects, Selectors & Targets | `defined:Pump.AttachedBy Sacrificed & Valid Creature.sharesCreatureTypeWith AttachedBy Sacrificed` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.faceDown+YouCtrl` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomeMonarch` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLEX` |
| 5 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:cond:Relative` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.TgtZone` |
| 5 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.ValidCards` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.CheckSVar` |
| 5 | 3 | 01. Condition & Activation Timing Gates | `token-param:PlayerTurn` |
| 5 | 1 | 01. Condition & Activation Timing Gates | `condition:after-counter` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy TriggeredTarget` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatCompare` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `param:BecomeMonarch.ValidTgts` |
| 5 | 3 | 05. Expressions, Counts & Amounts | `param:Sacrifice.ChangeNum` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseCard.ForgetChosen` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SurpriseETB` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy Spawner>TriggeredTarget` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.Remembered.withoutSuspend` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:IsTriggerRemembered` |
| 5 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:DrainMana` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:RememberedPlayerOwn` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredCards` |
| 5 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.IsPresent` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger:NewGame` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:GenericChoice.TriggeredPlayer` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternativeDecider` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Enchanted` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `delayed:ability-line` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.OptionalAbilityPrompt` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredCard` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Token.RememberTokens` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Draw.Reveal` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Amass.RememberAmass` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.RememberedLKI` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintOnHost` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:greatestPower` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:BecomesCrewed` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.EffectSource` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoLooking` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:dealtDamageToYouThisTurn` |
| 5 | 3 | 10. Other Per-API Parameters | `param:Debuff.Activator` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Targeted` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlay` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Drawn.Static` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealDefined` |
| 5 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.ForReveal` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Prevent` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Chooser` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeNum.expr` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeType` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `replacement:LoseMana.ConvertMana` |
| 5 | 0 | 10. Other Per-API Parameters | `param:SetState.Choices` |
| 5 | 0 | 10. Other Per-API Parameters | `param:SetState.ChoiceTitle` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:ExiledWithEffectSource` |
| 5 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:AssignGroup` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.YouDontOwn` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `param:Clone.TgtZone` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.FirstCardInDrawStep` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnyNumber` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCMC` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Explores` |
| 5 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.UnlessPayer` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRemembered` |

## 9. Long Tail: Real Blocking Rules Affecting 1–4 Faces (3859 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseOpp` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OneOff` |
| 4 | 3 | 01. Condition & Activation Timing Gates | `param:Dig.ConditionCheckSVar` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfShadow` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.Targeted` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory PayEnergy<X>` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `trigger-param:CounterAddedOnce.ValidPlayer` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Destroy.Activator` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Flanking` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:Tap.ConditionCompare` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `valid:withDouble Strike` |
| 4 | 0 | 11. Unclassified | `Sorcery` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `grants:Triggers.zone:Exile` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredDefendingPlayer` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveLandTypes` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:destination` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgMe` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:NoCleanupDamage` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddColor` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GameWin` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:NamedCard` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.Remembered-without-producer` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Defined` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `count:TargetedController` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Remembered-without-producer` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `count:Random` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SearchedLibrary` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:MakeCard.Tapped` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Land>` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.AddExtraCounter` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachedTo` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `token-param:SVarCompare` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:cmcLTY` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RememberExchanged` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcChosenEvenOdd` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.AttachedTo` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Counter.UnlessResolveSubs` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTypesFrom` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.EnchantedBy` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.FirstAttack` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.OptionalFoundMove` |
| 4 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.PutCounter` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `valid:dealtDamageThisTurn` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Plotted` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLifeInstead` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Amass.Num` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Fight.Remembered-without-producer` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `param:ChangeZone.Condition` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Exiled` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLTY` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:Balance` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Object` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:PayCumulativeUpkeep` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.PlusRoll` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Banding` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Countered` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseCard.TargetedController` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith MostProminentColor` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.Parent` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Discarded.TriggerController` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredBlockerLKICopy` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:StoreSVar.ConditionCheckSVar` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:AdventureCard` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ValidCards` |
| 4 | 0 | 11. Unclassified | `You` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ChoiceTitle` |
| 4 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredAttacker` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenPlayer` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredTarget` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Destroy.TargetingPlayer` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Mill.Imprint` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:DefendingPlayerCtrl` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedRestrictions` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedKeywordsZone` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Pump.ReplaceDyingDefined` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `param:SetState.IsPresent` |
| 4 | 4 | 10. Other Per-API Parameters | `param:SetState.ConditionZone` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveArtifactTypes` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:Destroy.Defined` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlock` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `repeat:LoseLife.ConditionCheckSVar.expr` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.CorrectedSelf` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GainOwnership` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.OptionalDecider` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-mana:unread` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.Defined` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Origin` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Destination` |
| 4 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Indestructible` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `condition:after-dealdamage` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:cmcLTX` |
| 4 | 2 | 10. Other Per-API Parameters | `param:PutCounter.Activator` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger:Unattached` |
| 4 | 1 | 10. Other Per-API Parameters | `param:DealDamage.Announce` |
| 4 | 0 | 10. Other Per-API Parameters | `param:DealDamage.ReplaceDyingDefined` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ThisDefinedAndTgts` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredBlocker` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:SVarCompare` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:CheckSVar` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ConditionZone` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Targeted` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:TargetedController` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Play.Amount` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-cost-only` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesTargetOnce` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:BecomesBlocked.ActivationPhases` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Player.Opponent` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Effect.Activator` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy ParentTarget` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.MaxFromEffect` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UpTo` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredTargetLKICopy` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:inZoneGraveyard` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.ParentTarget` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:player` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Charm.Announce` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceB` |
| 4 | 4 | 01. Condition & Activation Timing Gates | `token-param:Condition` |
| 4 | 4 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Myriad` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `shape:targetAndDefined` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Charm.Random` |
| 4 | 1 | 10. Other Per-API Parameters | `param:DealDamage.TargetingPlayer` |
| 4 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.UnlessPayer` |
| 4 | 3 | 11. Unclassified | `phase:AddPhase.ExtraPhase` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:ChosenCardStrict` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OptionalDecider` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Regenerate.RegenerationAbility` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `expr:MultiplyCounter.TargetMax` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.ValidCause` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Explore.Num` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Play.ForgetRemembered` |
| 4 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `copy:exceptions` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsValidAbilities` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:Untap.Defined` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Untap.UnlessPayer` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Untap.ShowCurrentCard` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.DefinedCards:ChosenCard` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:DungeonCompleted` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ActivateAbilityAsIfHaste` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentNames` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:AttackRequirement` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TriggerController` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CheckSVar` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetName` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredCardLKICopy` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ExileWithCounters` |
| 4 | 0 | 10. Other Per-API Parameters | `param:GainControl.AddKWs` |
| 4 | 2 | 10. Other Per-API Parameters | `param:Draw.Activator` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:host-leaves-play` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:NoAbilities` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredAttacker` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Fight.ReplaceDyingDefined` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceExile` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionDefined` |
| 4 | 3 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all combat damage that would be dealt by CARDNAME.` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `condition:EnduringStory` |
| 4 | 2 | 10. Other Per-API Parameters | `param:Protection.Gains` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<1/You>` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:PutCounter.Chooser` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Sideboard` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:RemoveCounter.TgtZone` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn` |
| 4 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:UnlockDoor` |
| 4 | 2 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.StaticEffect` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Targeted` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `expr:PeekAndReveal.PeekAmount` |
| 4 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.TgtPrompt` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberTargets` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `param:PumpAll.ActivationPhases` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `expr:Repeat.MaxRepeat` |
| 4 | 1 | 10. Other Per-API Parameters | `param:LeaveBattlefield` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Exile` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZoneAll.ChangeType` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.Defined` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `targets:AddOrRemoveCounter` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-library` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `animate:target-count` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ExcludedDestinations` |
| 4 | 1 | 10. Other Per-API Parameters | `param:ChooseNumber.Random` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.(none)` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.ResolvingCheck` |
| 4 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumDef` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `trigger-param:Taps.ValidPlayer` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.ImprintedLKI` |
| 4 | 2 | 10. Other Per-API Parameters | `param:Pump.Radiance` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:DoubleFaced` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithTotalCMC` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.Targeted` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilEndOfCombat` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTargeted` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsGoaded` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Seek.ImprintFound` |
| 4 | 1 | 11. Unclassified | `value:Clone.ChoiceZone` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:sVars` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger:PhaseIn` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.after-iteration` |
| 4 | 0 | 11. Unclassified | `Permanent.YouCtrl+inZoneBattlefield` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Opponent` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.ChangesController` |
| 4 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidOriginalController` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DelayedTrigger.RememberNumber` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:Phase.RememberNumber` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:TapAll.Defined` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:Devoured` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZoneAll.RememberChanged` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomNum` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ValidSupportedCopy` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomCopied` |
| 4 | 0 | 05. Expressions, Counts & Amounts | `count:CommittedCrimeThisTurn` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Phases.Remembered-without-producer` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Phases.PhaseInOrOut` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnPhasedIn` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.LibraryPosition` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Dig` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `amount:X` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.ValidSA` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:CopySpellAbility.Amount` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:Remembered` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<1/Card>` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidSpellAbility` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidMode` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Separator` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedPiles` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.ManaConvert` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Battlefield` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy Spawner>TriggeredDefendingPlayer` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.RememberedController` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.GameActivationLimit` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamage` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:MoveCounter.ValidSource` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `targets:MoveCounter` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `count:LastStateGraveyardWithFallback` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:PayEnergy<1>` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Counter.TgtZone` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionCheckSVar` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredBlockerLKICopy` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DamageAll.RememberDamaged` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.Placer` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.RandomKeyword` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Saddled` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NonBasicSpell` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LockInText` |
| 3 | 0 | 11. Unclassified | `zone-keyword:Miracle` |
| 3 | 0 | 10. Other Per-API Parameters | `param:AddColor` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:Token.ActivationPhases` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPayLife` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `keyword:Enchant:Creature.IsRemembered:creature put onto the battlefield with CARDNAME` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Branch.TgtZone` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Imprinted` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithTotalCMC` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.TriggeredCounterMap` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPositionAlternative` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSourceController` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclaredOneTarget.AttackedTarget` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Graveyard` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<2/LOYALTY>` |
| 3 | 3 | 10. Other Per-API Parameters | `param:RemoveCounter.Activator` |
| 3 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:2` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Pump.ConditionPhases` |
| 3 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.AddColors` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `repeat:DealDamage.Defined` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:Destroy.CheckSVar` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:Destroy.ActivationPhases` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-shape` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RollDice.EvenOddResults` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:LookAt` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Name` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterAddedOnce.FirstTime` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.EffectOwner` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OptionalPrompt` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:Block` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:DealDamage.Condition` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalOptionalVote` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-Land` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:SubAbility` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredBlockerController` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `count:ValidGraveyard` |
| 3 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.ChooseOnlyOne` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.NoLooking` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.UnlessPayer` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:StoreSVar.ConditionSVarCompare` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Enlisted` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.Separator` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.ActivationFirstCombat` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:basePowerEQ1` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Self & Targeted-without-target` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ConditionCheckSVar` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:ChoosePlayer.ValidTgts` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:CounterAddedAll` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:Activations` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Exile<1/CARDNAME>` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `count:EachSpentToCast` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:attacking Opponent` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Pump.CanBlockAny` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:Draw.CheckSVar` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `token-owner:TargetedAndYou` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `param:Shuffle.ValidTgts` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Discard<1/Card>` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<6>` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantCrew` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Seek.Types` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Creature>` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:IsPresent` |
| 3 | 3 | 10. Other Per-API Parameters | `param:DealDamage.Radiance` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.RememberedController` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredTargetLKICopy` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:Spell` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.AddCounters` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:Effect.Targeted` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.Destroy` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Exactly` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `defined:Debuff` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseCard.ConditionCheckSVar` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.Secretly` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.RevealTitle` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Bargained` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterNumPerDefined` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersAmount` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Exiled` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TargetUnique` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:condition` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.IsPresent` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Draw.TargetedPlayer` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AttachedTo` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSource` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:TargetedOrController` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AllowRepeats` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLifeYou` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackIfHaste` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceColorless` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCopied` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.AmountFromVotes` |
| 3 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Destroy` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SameNameAsEach` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRegeneration` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Phasing` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.TargetedPlayerCtrl` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ExiledWithSource` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustTarget` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Destroyed` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustAttack` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `expr:MakeCard.Amount` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.CardChoices` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.NumLoyaltyAct` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.PlayerChoices` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidZone` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TargetingPlayer` |
| 3 | 1 | 10. Other Per-API Parameters | `param:TargetsWithDefinedController` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-draw` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteCard` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection from green` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection from blue` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `condition:after-dig` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.Targeted` |
| 3 | 1 | 10. Other Per-API Parameters | `param:GainLife.ConditionZone` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetMaxHandSize` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:UntapAll.Defined` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedPlayerCtrl` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.EnchantedBy` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberEach` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Continuous` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RemoveCardTypes` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:!targetedBy` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEventDmg` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Combo Any` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChangeZone` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredTargetController` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Mill.Targeted` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.PresentZone` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:PresentCompare` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Stack` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:Effect.Condition` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Sacrificed` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Phases.AllValid` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredSourceLKICopy` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionZone` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:EnchantedControllerCtrl` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:ActivationPhases` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.TriggerZones` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:TargetMin` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetToughness` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.AddTypes` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetPower` |
| 3 | 3 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all damage that would be dealt to and dealt by CARDNAME.` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:TwoPiles.ValidTgts` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `count:Presence_Dragon` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedPlayer` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RevealHand.RememberTargets` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MinTotalCMC` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:leastPower` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidTgts` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.PresentCompare` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Scry.Optional` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:attacking TriggeredAttackedTarget` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.AdventureCard` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:TopLibrary` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Hand` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetValidTargeting` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredCardOwner` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Activator` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.TargetMin` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Vote` |
| 3 | 1 | 10. Other Per-API Parameters | `param:PutCounter.TargetingPlayer` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:inZoneExile` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberForCounter` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validTarget:inZoneBattlefield` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.DBCopy` |
| 3 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.RemoveConditionSVar` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeLifeVariant` |
| 3 | 1 | 10. Other Per-API Parameters | `param:DealDamage.TargetsAtRandom` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseEvenOdd` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:PutCounter.ConditionPresent` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceW` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Charm.Chooser` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Effect.OpponentTurn` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Clone.TargetUnique` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.expr` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:zone:Hand` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Produced` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBReveal` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:SaddledThisTurn` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZoneAll.CheckSVar` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.expr` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:IsRingbearer` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.RememberChanged` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.StaticAbilities.expr` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `defined:Play.TopOfLibrary` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Chosen` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.TokenAttacking` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreHexproof` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Player.IsRemembered` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Incubate.Times` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `count:ManaPool:All` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.EachBasicType` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Connives` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredTarget` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.Mode` |
| 3 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all combat damage that would be dealt to and dealt by CARDNAME.` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:TargetOnly.TargetsWithDefinedController` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.FirstTime` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:LoseLife.LifeAmount` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:powerLEY` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ManaSpent` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredSourceLKICopy` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:look-at-private` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredCard` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetType` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.YouCtrl` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Bargain` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Library` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredSources` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ManaRestriction` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `repeat:Pump.Defined` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.TargetedCard` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredNewCardLKICopy` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:Destroy.Condition` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy TargetedPlayer` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ChangeSingleTarget` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:Scry.Condition` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Hand` |
| 3 | 3 | 10. Other Per-API Parameters | `param:DamageAll.Activator` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:BidLife` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Tapped` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopyPermanent.Controller` |
| 3 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.CARDNAME can't block.` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Choices` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Chooser` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeController` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Highest` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:flash` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted-without-target` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidActivatingPlayer` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidSA` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Effect.Forecast` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.MirrorStrikeDmg` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfDefined` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:PreventDamage` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredSpellAbility` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.ConditionNotPresent` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.TopOfLibrary` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<2>` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredSourceController` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.ChangeNum` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Double team` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:CopyPermanent.WithCountersType` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Prevent` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `count:StartingPlayer` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsAttackers` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:SeekAll` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedKeywordsZone` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedRestrictions` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Connive.ConniveNum` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:library-position` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounter.EachExistingCounter` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.TargetRestriction` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted.ExiledWithSource` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayLife` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:MilledAll` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.TargetValidTargeting` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredTarget` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.(none)` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `token-owner:Targeted` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.RememberedCard` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<1/Card>` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.PresentCompare` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:ChosenColor` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.ForgetChanged` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:hasManaAbility` |
| 3 | 0 | 11. Unclassified | `choosedirection:unused` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:ThisTargetedController` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rebound` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `type:AllNonBasicLandType` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DigUntil.ForgetOtherRemembered` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:found-destination` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$ChromaSource` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:Always.LifeAmount` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.LifeTotal` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Phases.WontPhaseInNormal` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:PutCounter.ConditionDefined` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:PeekAndReveal.RememberRevealed` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEnchanted` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Targeted` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.RLoseLife` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.CheckDefinedPlayer` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:toughnessLTX` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:Clash.ValidTgts` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithSameCreatureType` |
| 3 | 3 | 10. Other Per-API Parameters | `param:AddPhase.ConditionFirstCombat` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith Targeted` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell.OppCtrl` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.PresentZone` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.Remembered-without-producer` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Draw.Pawprint` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.ConditionZone` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:RememberedPlayerOwn` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:Investigate.Num` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetOtherRemembered` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDown` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:ExileFromGrave` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Permanent.nonLand/nonland permanent>` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Drawn.ValidPlayer` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `amount:UrzaAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.TriggeredOwnAbility` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidDestination` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.Opponent:each of your opponents` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Pump.OptionQuestion` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.UnlessPayer` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:MostProminentCreatureTypeInLibrary` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.NamedCard+YouCtrl` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.!wasCastFromTheirHand` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageReplace` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<5>` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.nested-condition` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.ForgetOtherTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.TriggeredSourceSA` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveCounterAll.ValidZone` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.TriggerZones` |
| 2 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ActivationAfterBlockers` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:FlipCoin.ActivationPhases` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.SetChosenPlayer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesPlotted` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:foretold` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith TriggeredCard` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsCards` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:Scry.ScryNum` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `cda:duplicate` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.TargetType` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceType` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezoneall` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MorphChoice` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:MultiplyCounter.TriggeredSourceLKICopy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OrderDuplicates` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.CheckSVar` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:Pump.Condition` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:EnchantedBy Aura.YouCtrl` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.TargetingPlayerControls` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.TargetingPlayer` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attach:targets` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PlayerTurn` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PresentZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.IsPresent` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith Remembered.ExiledWithSource` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredCardLKICopy` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ExileTop` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:BorderColorSilver` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<3>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.Targeted` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Draw.ConditionDefined` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.IsRemembered` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.AddTriggers` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedPlayer` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `count:Madness` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Mana.CombatMana` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.NextTurnForEachPlayer` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.ChosenCardStrict` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `param:LoseLife.NumCards` |
| 2 | 1 | 10. Other Per-API Parameters | `param:ImmediateTrigger.Secondary` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Origin` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `targets:TargetOnly.Origin` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.Remembered-without-producer` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Pump.ThisDefinedAndTgts` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:source:Spell.Self` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static:CantPreventDamage:param:CheckSVar` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static:CantPreventDamage:param:SVarCompare` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:EffectZone` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Exile` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-mana:param:IsPresent` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeMardu` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeAbzan` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/Card.TopGraveyardCreature>` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:MostProminentCreatureType` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Permanent.YouCtrl+inZoneBattlefield` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CanTargetOtherCondition` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attacking ChosenPlayer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChoosePlayer.Choices` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.UnchosenPile.expr` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ChosenPile.expr` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `token-owner:.Chosen` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `expr:CopyPermanent.SetToughness` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `expr:CopyPermanent.SetPower` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:baseToughnessEQ1` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-draw` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ConditionSVarCompare` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyardValid` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyard` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Pump.RememberTargets` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredCard` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTargetedPlayer` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:SetLife.LifeAmount.expr` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:$CardPower` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:Curse` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberPut-with-Optional` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<8>` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetMin` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<5>` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.expr` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Support` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.PresentCompare` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveArtifactTypes` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:Spawner>Sacrificed` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealedDraw` |
| 2 | 2 | 10. Other Per-API Parameters | `param:PutCounter.RemovePhase` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:NamedCard` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTargetedUntaps` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `repeat:Draw.ConditionCheckSVar.expr` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Sacrifice.RememberSacrificed` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCardOwner` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMax` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:DealDamage.TargetsWithDefinedController` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:1` |
| 2 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.AddAbilities` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `selector:AttachedTo Creature.YouCtrl` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenBlocking` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:Damaged` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.TargetedOwner` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChoiceZone` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `param:ChangeZone.Amount` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.ExcludeChosen` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `newController:NextPlayerToYourRight` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.AlternateCost` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:Scry.ValidTgts` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Charm.ChoiceRestriction` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:ValidAll` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredDefendingPlayer & You` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:greatestRememberedCMC` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.LibraryPosition` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantSacrifice` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckSVar` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:SacrificedOnce` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.PlayerTurn` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Command` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith ChosenCard` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Saddled` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Discard.NumCards` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Sacrifice.Amount` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:PutCounter.IsPresent` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.ThisTargetedPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.ChosenCard` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:2` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Clash.RememberClasher` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Poison.Targeted` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Activation` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.AttachedTo TriggeredCardLKICopy.Equipment` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionCheckSVar` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GameDrawn` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `selector:Yanling` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Shuffle.ConditionCheckSVar` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FromBottom` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.ConditionDefined` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DiscardOne` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Commander` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Command` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Effect.UnlessAI` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Surveil.RememberMoved` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ShowCardToActivator` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Phases.AnyNumber` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:FlipOntoBattlefield` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.nested` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberCopies` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Pump.RememberPumped` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:RemoveAnyCounter<1/Any/Permanent>` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VotePlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.TgtZone` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.ExiledWithSource` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:RevealedCards` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.ValidStack Spell.IsRemembered` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TgtZone` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Exploit` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<X>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TgtZone` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TargetMin` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Discard.Targeted` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:PumpAll.Defined` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith TriggeredAttacker` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:greatestPowerControlledByTargeted` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.XColor` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredAttackingPlayer` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:YourTurns` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ForetellAnyTurn` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Foretelling` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteMessage` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Vote.VoteSubAbility` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.SourceController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberTargets` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attackingAlone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.faceDown+YouCtrl` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternateCost` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:GenericChoice.TgtZone` |
| 2 | 2 | 10. Other Per-API Parameters | `param:GenericChoice.Secretly` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Discover` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.OptionalDecider` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Player.EnchantedBy` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `token-owner:TriggeredAttackingPlayer` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.NamedCard` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Player.EnchantedBy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE5` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Defined` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Afflict:3` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownToughness` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownSetType` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownPower` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ThisTurnCast` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.UnlessResolveSubs` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainControl.TriggeredSpellAbilityTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbilityTargets` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttackUnless` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.ValidLibrary Creature.TopLibrary_Creature+YouCtrl` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:UntapAdjust:Artifact:1` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:Effect.AtEOT` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredTarget` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-makecard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.OptionQuestion` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Collected` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.TriggerZones` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:OwnedBy EnchantedController` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:GainLife.Condition` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:TapAll` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceU` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:wasCastFromExile` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Tap.UnlessResolveSubs` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:RevealHand.TargetedController` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Sacrifice.ValidCard` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.ThisTargetedPlayer` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.Imprinted` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcOdd` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.WithTotalPower` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Discard<0/Hand>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetMin` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Dig.RememberMovedToZone` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextEndStep` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Untap.ActivationPhases` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedController` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Unimprint` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDamage` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Connive.Targeted` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddStaticAbilities` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection from white` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RevealOptional` |
| 2 | 0 | 11. Unclassified | `Sorcery.NamedCard` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.NamedCard` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.Phase` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.ParentTarget` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.Condition` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ParentTargetedController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.Secondary` |
| 2 | 0 | 10. Other Per-API Parameters | `param:StoreSVar.XColor` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:StoreSVar.ValidTgts` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Targeted` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ActivateAbility` |
| 2 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.EachExistingCounter` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ManaConversion` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredDefendingPlayer` |
| 2 | 0 | 11. Unclassified | `Creature.blockingSource` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RevealHand.ImprintRevealed` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Pump.LeaveBattlefield` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.isCastFaceDown` |
| 2 | 0 | 11. Unclassified | `zone-keyword:Foretell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:source:Spell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:zone:Stack` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:EACH Creature` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.StartingWith` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.DoubleCounters` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ParentTarget & Targeted` |
| 2 | 1 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:TargetOnly.ActivationPhases` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsIsland` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.Static` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:Dig.ChangeNum` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+prowled` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.CopySpellAbility` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouDontOwn+YouCtrl` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-token` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.SVarCompare` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredSourceController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:IsRemembered & Land.YouOwn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RedirectDmg` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:Debuff.Permanent` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Annihilator:2` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<1>` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.TriggeredDefendingPlayer` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionPresent` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.EachVote` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredBlockerLKICopy` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromHand<1/CARDNAME>` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckDefinedPlayer` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredAttackingPlayer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:LifeLostAll` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:effect-zone.Command` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-pump` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.SVarCompare` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Undying` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:ChosenPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:powerGTY` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+YouCtrl+powerGTY` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.You` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:SacrificeAll.ConditionCheckSVar` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Investigated` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:PhaseOut` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseOut` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.Remembered` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<X>` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Foretold` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetingPlayerControls` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ExiledByYou` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.attackingYou` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:CollectEvidence` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Condition` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSourceLKICopy` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceTitle` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.(none)` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `repeat:PutCounter.Chooser` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ConditionZone` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ImprintCards` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.TargetedPlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedRandomly` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Random` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionNotPresent` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:RemoveFromCombat.ActivationPhases` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.OppNonRememberedController` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Melee` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ChoosingPlayer` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `count:EnchantedControllerCreatures` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:damage-in-same-resolve` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-destroy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockingRemembered` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:IncreaseCost` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackingPlayer` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.AttackingPlayer` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Firebending:2` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Remembered.Creature` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Prevent` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.YouCtrl` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredTargetController` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prevent all combat damage that would be dealt to CARDNAME.` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Activated.Equip` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredSourceController` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ReorderZone` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Battlefield` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainControl.TriggeredTargetLKICopy` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.after-effect` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.TriggerController` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LeaveBattlefield` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeJeskai` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeTemur` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Effect.RememberObjects` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Untap` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:TopOfLibrary` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.CardOwner` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith TriggeredCardLKICopy` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.inZoneBattlefield+YouCtrl` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetsWithSharedTypes` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:3` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:SwitchBlock` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `targets:Goad.defined` |
| 2 | 0 | 11. Unclassified | `Creature.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Artifact.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Manifest.Shuffle` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostLife` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMoreLifeThanEachOther` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DelayedTrigger.RememberObjects` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:DiscardedThisTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.WithCountersType` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Decayed` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.StrictAmount` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:ChosenType` |
| 2 | 2 | 10. Other Per-API Parameters | `param:PumpAll.ConditionZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-exchangecontrol` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:MakeCard.SVarCompare` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:MakeCard.CheckSVar` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeSultai` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.Imprint` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Prevent all damage that would be dealt to CARDNAME.` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Milled` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBCounter` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.ParentTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockedByValidThisTurn ParentTarget` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Destroy.Targeted-without-target` |
| 2 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.Flipper` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:IsRenowned` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberNumber` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.PumpAll` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayReduceCost` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.EquippedBy` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:defined` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Card.Self` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `Creature.blockedBySourceLKI` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceReveal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DefinedExiler` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutDouble Strike` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutFirst Strike` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Archer.YouCtrl+inZoneBattlefield` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.IsRemembered` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Counter.DestroyPermanent` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.RandomOrder` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.nothing-remembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberLKI` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Seek.DefinedCards` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberSource` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTZ` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredCard` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.HalfCounters` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Endure.TriggeredCardLKICopy` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Attacking` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SplitDamage` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberAll` |
| 2 | 2 | 11. Unclassified | `mana-x:X Any` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith Remembered` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Goad.RememberGoaded` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.AnnounceMax` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgPlusX` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredCardOpponent` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:Attach.Defined` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberObjects` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:AttackerBlockedOnce` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:Adventure` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Reveal.Targeted` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:CanEnchantEquippedBy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.IsRemembered` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.TriggeredTargetLKICopy` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Exile` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChooseCard.ForgetChosen` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:attackersBandedWith` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Special LastNotedType` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberCostMana` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsTriggerAbsOf` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell.YouCtrl` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQX` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedController` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:Dig.Condition` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DamageAll.ValidCards` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:DamageAll.ValidPlayers` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:WithCountersType` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:WithCountersAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ForgetObjects` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:CanBeEnchantedBy` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.ConditionCompare` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `trigger-param:DamageDoneOnce.DamageAmount` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Draw.NonBasicSpell` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.TargetedPlayer` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:Transformed` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:numColorsEQ2` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:FlipCoin.TgtZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.TargetType` |
| 2 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.DefinedTarget` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Win` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredCard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithMayLook` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:AllColors` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.SpellAbilityCast` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:Mana.Opponent` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AnySupportedCard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomCopied` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredAttackers` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredAttackers` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-copypermanent` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Graveyard` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBTap` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBTrigger` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `shape:noTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Remembered` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:sneaked` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:!dealtDamagetoAny` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ManaReflected` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonVehicle` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:Clone.Choices` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:PeekAndReveal.Defined` |
| 2 | 2 | 10. Other Per-API Parameters | `param:TargetOnly.ValidAfterStack` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DestZone2Optional` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CanBlockAmount` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:X` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DestroyAll.Zone` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy DelayTriggerRemembered` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy Player.TriggeredTarget` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:$CardTypesPermanent` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Creature>` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `param:ChangeZone.NumCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.Choices` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.ChoiceZone` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:chooser` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:LeftBattlefieldThisTurn` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+powerGTbasePower` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.RememberedController` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveLibrary` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Hidden` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.UpcomingTurn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.UpcomingTurn` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.Activator` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.NonBasicSpell` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:DrawFromBottom` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:LoseLife.ForgetOtherTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.Remembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:LoseLife.RememberTargets` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.cost` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Poison.Num` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Tap` |
| 2 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.Guess` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Draw` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:Pump.ValidCard` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Self & Targeted` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredSpellAbilityTargets` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CombatDamageNegatePower` |
| 2 | 0 | 11. Unclassified | `CantAttack` |
| 2 | 0 | 11. Unclassified | `CantBeActivated` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Activated` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:MilledOnce` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:GainLife.LifeAmount.expr` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:Equipped$CardCounters` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo You` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:ThisTurnCast_Card` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.PresentZone` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesLimitPerTurn` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:TwoPiles.RememberChosen` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Activator` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:EndCombatPhase` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.TokenAttacking` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeBeamedUp` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Battle cry` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GenericChoice.TriggeredTarget` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DealDamage.OptionalDecider` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.equalPT+YouCtrl` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Effect.ActivationFirstCombat` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetingPlayer` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:MostCardName` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetsSingleTarget` |
| 2 | 0 | 11. Unclassified | `Spell.Sorcery` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.OneOff` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CountersRemain` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:EACH Creature & Land` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTarget` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:BottomLibrary` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DealDamage.UnlessResolveSubs` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPlayerDefined` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPlayerContains` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceAny` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ActivationPhases` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingYouOrYourPW` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:CopyPermanent.RememberTokens` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredAttackerLKICopy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:GainLife.TargetedOwner` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.Static` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:YourSpeed` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.ActivationZone` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.stack` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:prowled` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterAddedOnce.TriggerZones` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Activation` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Creature` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredDefendingPlayer` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:UntapAdjust:Land:1` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.ThisTurnEntered` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZoneAll.Static` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceR` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceG` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ExcludedOrigins` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Annihilator:1` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Enchanted` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBImmediateTrigger` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-revealhand` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQChosen` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceThrice` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Card.token+YouCtrl+ThisTurnEntered` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.WithCountersAmount` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:DefendingPlayer` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:PutCounter.ConditionPresent2` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:StaticCommandSVarCompare` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:StaticCommandCheck` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:StaticCommandCheckSVar` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:Night` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Battlefield` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:color-shape` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredSpellAbilityTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbility` |
| 2 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.DamageMap` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberAffected` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:effect` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.wasDealtExcessDamageThisTurn` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.Placer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Protection.Choser` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.Flipper` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.AllCards` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.HeadsSubAbility.expr` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.FoundLibraryPosition` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ActivationZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacEachValid` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.CloneZone` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.ValidCards` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Exile` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Tap.Forecast` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Targeted & SacrificedCards` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PeekAndReveal.ImprintRevealed` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.wasCastFromTheirHand` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TapAll.TapperController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:TargetsAtRandom` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberSearcher` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Opponent.!IsRemembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.ExiledWithSourceLKI` |
| 2 | 2 | 10. Other Per-API Parameters | `param:TargetsWithRelatedProperty` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionLifeTotal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionLifeAmount` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.AtEOT` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:CounterTypeAddedAll` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachAfter` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Draw.UnlessResolveSubs` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ManaConversion` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.restricted` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RememberObjects` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:UntapAll.CheckSVar` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `expr:AddTurn.NumTurns` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<Y>` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:hasNonManaActivatedAbility` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.with-ValidTgts` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+surged` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Dig.Imprint` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:Targeted` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `newController:Targeted` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomeRenowned` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Permanent.YouCtrl` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedController` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Evolved` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<1/Player.Activator>` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:GainLife:Player.Other` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Fight.ExcessSVar` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Fight.ExcessSVarCondition` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Attacker` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.FirstTime` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenColors` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenTypes` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.IsPresent` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Battlefield` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionOptionalPaid` |
| 2 | 0 | 11. Unclassified | `zone-keyword:Ninjutsu` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:ManaRestriction` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.ConditionZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-diguntil` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidTgts` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Destroy.TargetsWithDefinedController` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `repeat:ChangeZone.ConditionCheckSVar.expr` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Phases` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `colors:All` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+PromisedGift` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantGainLife` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.DamagedBy Equipped` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Pawprint` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.ParentTarget` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:PlayerMustAttack` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `token-owner:RememberedOwner` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:EnteredUnder You` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.YouCtrl+inZoneBattlefield` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.OppCtrl+inZoneBattlefield` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Bands with other` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Battlefield` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.WithDifferentPowers` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Instant` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Draw.Forecast` |
| 2 | 0 | 11. Unclassified | `zone-keyword:Warp` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:UntapAdjust:Creature:1` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Nothing.Defined` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Pump.Forecast` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.ChosenCard` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:effect-zone.Command` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:ValidKeyword` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:TapPowerValue:ValidSA$ Activated.Station` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.DefinedPlayer` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Creature.OppCtrl` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackDefender` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:milledThisTurn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.TriggerController` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Effect` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseIn` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Targeted` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.Targeted` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownSetType` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/M1M1/Creature.YouCtrl/a creature you control>` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+lifeEQX` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Mill` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Harnessed` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.CheckDefinedPlayer` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdjustLandPlays` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.TargetedController` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:blockedBySourceLKI` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `expr:TargetOnly.TargetMin` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:PumpAll.CheckSVar` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `static:remembered` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Convoked` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/M1M1>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AbundantChoice` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredPlayer>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:Player` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Dalek` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:TargetedOrController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:RememberedController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBy Creature.Pirate GE3` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.ConditionSVarCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Mentored` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ReverseTurnOrder` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:MultiplyCounter.You` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Blocking` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameAetherSearcher` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Hand` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory PayEnergy<N>` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Afterlife:1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredBlockerLKICopy` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Teamwork` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounterAll.RememberPut` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.numTargets EQ1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Branch.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Branch.TargetMax` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeSuspected` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.ConditionPresent` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ConditionNotPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.ConditionSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo Creature.IsRemembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.RandomKWNum` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AladdinDraw` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ActivatorThisTurnCastEach` |
| 1 | 0 | 11. Unclassified | `Otter.!CastSaSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.Destination` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddTurn.NonBasicSpell` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.AttackersDeclared` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.AttackingPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.TriggerZones` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DrawCards.DrawEach` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidExile Card.Creature+YouOwn+counters_GE1_MEMORY` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:Devotion` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-explore` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Targeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceZone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.MaxTotalTargetCMC` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonColorless` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:baseToughnessEQ3` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:basePowerEQ4` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:basePowerLE1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:baseToughnessLE1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.attackedBySourceThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.You & TriggeredTarget` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:cmcGT` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantChangeDayTime` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DoubleMill` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Party` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Party` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:Angrath` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DestroyAll.RememberAllObjects` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!sharesCardTypeWith Remembered` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Untap.ConditionZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FromDraftNotes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.FromDraftNotes` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromGrave<1/-1/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setHML` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredCardOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:YouCtrl$CardTypes` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.MorphChoice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddAllCreatureTypes` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+enlistedThisCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterMapValues` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Renown:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsRenowned+YouCtrl` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Encore:CardManaCost` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Dig.StaticEffect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberTargets` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.RememberedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CantHaveKeyword` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsSpellAbilityTargets` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Land.OppCtrl+ControllerControlsMoreLand` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForWar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForPeace` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBUntapped` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:SacrificeAll.Controller` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<X/Permanent>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:SearchedLibrary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Tutor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.TriggeredAttackingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced` |
| 1 | 0 | 10. Other Per-API Parameters | `param:UnlessResolveSubs` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:counters_LT1_P1P1` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:GW` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:player` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.AddsKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.OrString` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flash` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonShark` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Attach.Valid Dwarf.YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Valid Permanent.!token+AttachedTo TriggeredAttackerLKICopy` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ConditionPhases` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EquippedByEnchanted` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:Pump.CounterNum` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredSourceSAController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.PresentCompare` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Spells and abilities you control can't cause you to search your library.` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:PayLife.ExileTop` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Evoke` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseType.ValidTgts` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-CreatureInTargetedDeck` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `target:ambiguous` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Charm.XColor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$DifferentCardManaCost` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OriginAlternative` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:LoseLife.ConditionDefined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.inRealZoneBattlefield` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredCardLKICopy.Spider` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.CardController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.RelativeTarget` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices-parent-target` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Assembly-Worker` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreShroud` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSAonCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ElementalBend` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:DealDamage.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.OnlyNewKind` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ProtectionAll.Condition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Cascade.DBLand` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidLibrary` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromGame` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.IsPresent` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Annihilator:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Amass.Defined` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.ConditionManaNotSpent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.UnlessPayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.YourTeam` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Targeted.Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.ChosenType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.ChosenType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.XMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.attacking+IsGoaded` |
| 1 | 0 | 11. Unclassified | `Creature.blocking+IsGoaded` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Cumulative upkeep:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Vehicle.CrewedBySourceThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.blockingSource` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Creature.NotedType` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:TargetedByTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessLEY` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:ConditionPresent2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:BottomLibrary_Creature` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseCT` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Read ahead` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:ChosenType.Snow:Snow ChosenType` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Flanking` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:PresentDefined` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.AnnounceType` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Connive.TriggeredCardLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Targeted.!ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy NextOpponentToYourLeft` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.SacrificeAll` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-owner:DelayTriggerRememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.Token` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Protection.Radiance` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.ParentTarget.attacking` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:ReduceCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedNonTriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeNCR` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeLegion` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Permanent.token/token>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:PutCounter.Condition` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionZone` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Collected` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithDifferentNames` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Mill.TriggeredSourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `expr:StoreSVar.Triggered` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:AdventureCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Cycled.TriggerZones` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ChosenColor:chosenColor:Aura.ControlledBy Player.PlayerUID_HostCardControllerUID` |
| 1 | 0 | 11. Unclassified | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:untapYType<1/Land.OppCtrl/land>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RollDice.ActivationPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.IgnoreLower` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Play.Condition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Creature.basePowerEQ1+baseToughnessEQ1+Other+YouCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.ActivationLimit` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Adapt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CanAdapt` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Elf>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Z` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RevealHand.Spawner>TriggeredTarget` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredSourceSAController` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.Black:black:Card.CardUID_HostCardUID` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Modular:1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Count$CountersRemovedThisTurn ENERGY You` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TotalDamageThisTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.XMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.ActivePlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Blinkmoth` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Card` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.LoseTwice` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:3` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:curse` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgYou` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.TriggerZones` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-mill` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveNonManaAbilities` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:X:::XAlternative$ Number$ConvertedManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithCounters` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.Blue:blue:Card.CardUID_HostCardUID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Hero` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidObject.` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterPlayerAddedAll.ValidObjectToSource` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Amass.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.ValidStack SpellAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:RemoveCounter.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsPermanent.namedBonder's Ornament` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:ChangeZoneAll.ChangeNum` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileFromLibInstead` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.NamedCard+OwnedBy Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorWhite` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorSilver` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorBlack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.SnowSpentForCardsColor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+withMoreLandsThanYou` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:TopGraveyard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Permanent.Other+YouCtrl+inZoneBattlefield` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantTransform` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.OpponentOf TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.Player.OpponentOf TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:SharesCMCWith TriggeredCard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ImpactCounters` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVote` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.SacValid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddMana<1/R>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:AttachedTo Creature.EquippedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMin` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dealdamage` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilEndOfCombatYourNextTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:canProduceManaColor Colorless` |
| 1 | 0 | 11. Unclassified | `Card.Self+wasCastFromGraveyardByYou` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+Other+wasCastFromGraveyardByYou` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.Spawner>TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredAttackedTarget` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.AltChoiceForEach` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:PermanentNoncreature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Attach.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Mill.TargetedController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.TargetedOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.TargetedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-owner:TriggeredSourceController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.ChoiceOptional` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillTwice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredCardController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.Player.Chosen` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:CounterRemovedOnce.Static` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:CounterAddedOnce.Static` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromHand<1/Card>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt to CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManaAdded` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredDefendingPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Scry.ConditionZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredDefender` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChangeZoneAll.LibraryPosition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Revealed` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!CastSaSource$CardManaCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedPlayer & RememberedCard` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TargetMax` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.ForColor` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:SecondMostProminentColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.ControlAndNot` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-destroyall` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DeclareBlocker.DBCamouflage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.AttackDifferentPlayers` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseP` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.!ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Valid Creature.YouCtrl+Other` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:TargetOnly.Mandatory` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Card.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ThisTargetedCard & ThisTargetedPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ManeuverDmg` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.XAnnounceTitle` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.FirstTime` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:DrawnThisTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:DrawnThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredObject` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidObject.Creature.Other+nonKree` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CardManaCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:Remembered` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidSideboard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CaromDmg` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/Card>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<3/Card>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.withMoreLandsThanYou` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:CaseSolved` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Hellbent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Activation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:EachDamage.defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:IsSolved` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsSolved` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:MayLookAt:maylookat:param.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.DBReplace` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.Activation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Creature.YouOwn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell.Flashback` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Flashback` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NoRegenValid` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:IsSaddled` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dig` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlockedByCreature.ValidBlocked` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Fabricate:1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.SubsForEach` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.NoteDoubles` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:WinsGame.Player.lifeEQX` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:conversion.White->AnyColor nonWhite<-C` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.EachDifferentPower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.TriggeredSourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredSourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.YouOwn+sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:AffectedX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.RerollResults` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSameStoredRolls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.StoreResults` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DistinctUnlockedDoors` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.AddStaticAbilities` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:X:valid:sharesNameWith TriggeredCard` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Protection from black` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQY` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:+X` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Blight` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Blight` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Blight.ValidTgts` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<1/LOYALTY>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageSourceInstead` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RollDice.RememberHighestPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.Opponent+IsRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RollDice.Defined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredCardLKIController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:tapXType<1/Card.TriggeredCard/that card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeTargets.Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTargetRestriction` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTarget` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.ValidSides` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.YouCtrl+token` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:FlippedCoinOnce` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Notify` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.ParentTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseNumber.ValidTgts` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy TriggeredDefendingPlayer` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ChangeType` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.Imprinted` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.Vampire+sharesNameWith Remembered.ExiledWithSource` |
| 1 | 0 | 11. Unclassified | `unparsed` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.DifferentResults` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:setARN` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:setARN` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsSuspected+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.TargetedOwner` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:PutCounter.Monstrosity` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Destroy.StackDescription` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Sacrificed` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Player.OpponentOf PlayerUID_ChosenPlayerUID:all opponents of ChosenPlayerName` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterAddedAll.ActivationLimit` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.Adamant` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:AdvanceCrank` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidBattlefield` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddReplacementEffect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesPermanentTypeWith` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Permanent.YouCtrl+Other+inZoneBattlefield` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ConditionYouCastThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPhases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Tap.ConditionPlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.prepared` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEnchanted` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredNewCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.RememberedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberChanged` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:OptionalAttackCost:param:OptionalAttackCost.IsPresent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageCreature` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from NotCommanderColorID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Permanent>` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.LibraryPosition` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CastSinceBeginningOfYourLastTurn_Card` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:PumpAll.Condition` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:CardManaCost ExileFromGrave<3/Card.Other/other>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredCardController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredAttacker` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Spell.Colorless` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Unearth:5` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Proliferate.ActivationLimit` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Self & Spawner>TriggeredAttackerLKICopy` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Discover.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:TargetedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnEachOther` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.ChangeValid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:PayEnergy<3>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Forage` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:XMin` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ConditionZone` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AnnounceTitle` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:RemoveCounterAll.CounterNum` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Destroy.ConditionCheckSVar` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Card.YouOwn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.Transformed+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Permanent.YouCtrl+inZoneBattlefield` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Count` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.Duration` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Offspring:1` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.TriggerZones` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Counter.ConditionDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ValidExile Card.ExiledWithSource+nonLand` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Clone.ConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Clone.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Mill.SourceController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:AttackerUnblockedOnce` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Card.Creature+inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Targeted` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.CracklingEgress` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.ETBYourCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy RememberedController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.FirstTime` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CastSA>Collected` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.TriggerZones` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Token.ConditionZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith TopOfLibrary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!CardOwner` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTurnEntered_Graveyard_from_Library_Card` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileTop` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Creature.OppCtrl:creatures your opponents control` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:CollectEvidence<3>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWithAll Tapped` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo ColorID` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DamageAll.XColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UniqueType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.!token+ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:lowestCMC` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeControlVariant` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.YouCtrl+nonHuman+inZoneBattlefield` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredAttackingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Discover.ActivationLimit` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CardBasePower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.Exiled` |
| 1 | 1 | 10. Other Per-API Parameters | `param:TargetOnly.Choices` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Embalm:CardManaCost` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Chosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredAttackingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.EnchantedPlayerCtr+!token` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attacking EnchantedPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TapOrUntap.Tapper` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TapOrUntap.TargetingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Attach` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NameNotEnchantingEnchantedPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:activator:Player.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.!EnchantedBy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Land.EnchantedPlayerCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainLife.Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Vote.Zone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:activated` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ShowCurrentCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownSetType` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.GainControl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownToughness` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.UnlessColor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:SharesColorWith TriggeredProduced` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.FortifiedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChoosePlayer.RememberChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:GainControl.Defined` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Afflict:1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.DelayTriggerRememberedLKI` |
| 1 | 0 | 11. Unclassified | `CantBeCast` |
| 1 | 0 | 11. Unclassified | `CantPlayLand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceC` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.DirectRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.YouOwn+Dragon` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouSurveilThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:FortifiedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.FortifiedBy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Regenerate.ConditionZone` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.ConditionZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Cleric.Creature+YouCtrl+inZoneBattlefield` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredAttackingPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.NumRandomChoices` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredAttackingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEQV` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.ChosenCardController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.EnchantedBy Aura.YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberObjects` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.ConditionNoDifferentColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:NonTargeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.TargetingPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.OptionPrompt` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Clone.Defined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Optional` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Investigate.RememberedController` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:PayLife<1>:Pay 1 life.` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Warrior.Other+YourTeamCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.CombatDamage` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CreaturesAttackedThisTurn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Animate.Cost` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.InvertValidCause` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mill<2>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:activator:Player.!Active` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You assign combat damage of each creature attacking you.` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Pump.CheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedBySourceThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageControllerInstead` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter.ReduceLoss` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.EffectSource` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.OpponentTurn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.NameCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Mill.ParentTarget` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.ShowSacrificedCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesAllCardTypesWithOther Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mill.ShowMilledCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsCreature.MultiColor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Destroy.Targeted.powerLE0` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Clone.ImprintRememberedNoCleanup` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Valid Creature.YouCtrl` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:CardManaCost ExileFromGrave<2/Card.Other/other>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Adamant` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:yardGreatestPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.Battlefield` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo Chosen` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Spawner>TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.TappedLandForManaThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:Remembered.Plains` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:YouScryThisTurn` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreHexproof` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Spell.Instant` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery:instant spells and from sorcery spells` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DevourCreatsAndWalkers` |
| 1 | 0 | 11. Unclassified | `enchantment` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Card.token;Artifact;Enchantment/artifact` |
| 1 | 0 | 11. Unclassified | `or token>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.Sliver+YouCtrl+inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetsForEachPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPhaseIn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesCMCWith Discarded` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Opponent.wasDealtDamageThisGameBy Self` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.controlsCreature.White_GE1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X:count:OptionalGenericCostPaid` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.BecomeDino` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.inZoneBattlefield` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.ConditionZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith TriggeredCards` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Dmg3` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ExchangeControl.ActivationPhases` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Plotting` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+!Toy` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-genericchoice` |
| 1 | 0 | 11. Unclassified | `Creature.PairedWith` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.YouDontOwn+nonCreature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.DigNum.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:powerLTtoughness` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:InOwnMainPhase` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:SkipPhase.TargetedPlayer` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.ConditionOptionalPaid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:param:Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:condition:Ferocious` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfReach` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardManaCost` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPump` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Sac` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:!wasCastFromTheirHand` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlaySnowIgnoreColor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.PresentZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.IsPresent` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Discard.NonBasicSpell` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Creature.blockedBySource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.RememberedCard` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Cumulative upkeep:2` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Foretell` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:SharesColorWith` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.powerGTX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredActivator` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Counter.TargetsWithControllerProperty` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithControllerProperty` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:YouOwn & Land.YouOwn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `token-owner:TriggeredTargetController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonDoctor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.TargetMin` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRemoveCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:bargained` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ImprintLast` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.AddKeyword` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:baseToughnessEQ2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:basePowerEQ2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+basePowerEQ2+baseToughnessEQ2` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.GatherDust` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<2>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.ActivationFirstCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMax` |
| 1 | 1 | 10. Other Per-API Parameters | `param:UntapAll.ControllerUntaps` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from cardColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.IsPresent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Valid Card.EnchantedBy` |
| 1 | 0 | 11. Unclassified | `value:CopyPermanent.TokenAttacking` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.TargetsValid` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.TargetingPlayerControls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.TargetingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:counters_LT4_LEVEL` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinMod` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory ExileFromGrave<2/Card>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.NoRepetition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:EACH Saga` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Living Weapon` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredDefendingPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Special EnchantedManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Scry.Draw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Card.Self & ValidGraveyard Card.YouOwn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OneOff` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.TargetsForEachPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.YouCtrl+counters_GE1_P1P1+inZoneBattlefield` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:RememberedPlayerCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TypeList` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Behold<1/Elf>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:G` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:PreventDamage.target` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:inZoneGraveyard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy TriggeredAttackingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonBrushwagg` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Targeted$AllTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.GameActivationLimit` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionPhases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AlterAttribute.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AlterAttribute.ConditionSVarCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigPrepare` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:cmcEQChosen` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:PutCounterAll.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionPlayerDefined` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from colorsYouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:AddTurn.Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ImprintedController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.TargetMax` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.Transform` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.EnduringRevealTop` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Land.YouCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SurveilNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Artifact.nonColorless` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTwo` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Counter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Artifact.YouCtrl` |
| 1 | 0 | 11. Unclassified | `Permanent.Artificer+YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.UseOriginalHost` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersPlacer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.TargetsValid` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ExileTwo` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:ProtectionColor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.TriggeredSourceController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Sliver.inZoneBattlefield` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountRegisteredOpponents` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ForetoldCost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.SetState` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredDefendingPlayer & You` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CanBeSacrificedBy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:WitherDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Convoked` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:counters_GT2_OIL` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:numColorsEQX` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.DefinedLandwalk` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeTextBox` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Incubate.Defined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith Imprinted` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:faceDown` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Static.MorphUp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SpecifyCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredTargetController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.PresentDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PresentDefined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseNumber.TargetedAndYou` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.UnmatchedAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.MatchedAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.sharesNameWith Imprinted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-mana:defined:TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-mana:valid:sharesNameWith Imprinted` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:surveilledThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.ConditionZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.Spawner>TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Fight.Defined` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:Land` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:TaporUntapAll` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedBy Aura.Other` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsEnchantment` |
| 1 | 0 | 11. Unclassified | `controlsArtifact` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LockInText` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.IncludeSpellsOnStack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.ChosenCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-genericchoice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.LockInText` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainLife.ChosenCardController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Permanent.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ProtectionAll.ConditionCheckSVar` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.EffectZone.All` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:DamagedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.ChosenPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.NotFirstLand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase.DBGainLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.ChoosingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgPlus` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Investigate.TargetedController` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Mill.NumCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SkipPhase.TriggeredPlayer` |
| 1 | 0 | 11. Unclassified | `phase:SkipPhase.Main` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.OppCtrl+NotedType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:greatestCMC_Creature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PlotZone` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Library` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:wasCastFromYourLibrary` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Destroy.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.PresentCompare` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Protection` |
| 1 | 0 | 11. Unclassified | `Creature.Other+powerLTtoughness+YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.IsCorrupted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TapAll.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:TapAll` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredBlockerLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionLifeTotal` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionLifeAmount` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ConditionOpponentTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CorrectedSelf` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.CorrectedSelf` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Opponent` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.NonBasicSpell` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo ParentTarget` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Sacrificed$ChromaSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.WinSubAbility.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TwoPiles.TriggeredPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:counters_LTX_P1P1` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Jump-start` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Opponent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:param:Phases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:param:PlayerTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.ChoiceOptional` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DivideEvenly` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.Spell` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:TargetedObjects` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ToHand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.OneOff` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OneOff` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.attackedWithCreaturesThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Firebending:2` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Firebending:4` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.hadToAttackThisCombat` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainLife.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.LockInText` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:svar-depth` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.LockInText` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedOrController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordCARDNAME count as Flame Burst.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseCard.TargetedOrController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedCost_Remembered_Minus2` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ActivationAfterBlockers` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Permanent.YouCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Targeted` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:ExileAnyGrave<1/Card.TriggeredNewCard>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-changezoneall` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RememberTargets` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQX` |
| 1 | 0 | 11. Unclassified | `Card.baseLoyaltyEQX` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.powerEQX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ReduceAmount` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Fight` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:several-picks` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayLife` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Exile<1/Creature>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `replacement:Draw.CheckLoseCondition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDmg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Dmg2` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.SetColor` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TotalManaSpent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.TargetedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.WhileKeyword` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredSourceController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExileCreature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AlterAttribute.RememberAltered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UnlessResolveSubs` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedPlayerOwn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.FlipCoin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Untap.RepRemoveCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.(none)` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Untap.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Reveal.TargetedController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:EachDamage.Targeted.YouCtrl` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Shuffle.ConditionCheckSVar.expr` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Warp` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Attach.AttachedTo Targeted.Aura` |
| 1 | 0 | 11. Unclassified | `Equipment` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Aura` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.AttachedTo Targeted.Aura` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bushido:X` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+gotBlockedThisTurn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rampage:3` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:PutCounter.Mandatory` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetMax` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Doctor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptionalDecider` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DraftNotesHighest` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.YouOwn+ThisTurnEntered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:StoreSVar.ConditionCheckSVar.expr` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBYourCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo Card.IsRemembered` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.Produced` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.ActivationZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonOoze` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Defender` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1:Creature.Pirate+YouCtrl:Pirate` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to CARDNAME.` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GeneralDmg` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:MaxDistinctOnStack` |
| 1 | 0 | 11. Unclassified | `Land.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 11. Unclassified | `Enchantment.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Mill.TargetedOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DelayedTrigger.ValidCard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ColorlessDamageSource` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to and dealt by CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgHalfDown` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Destroy.UnlessPayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Effect.Self` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RemoveCounter.RememberedLKI` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GideonSac` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.DBAttach` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.ControlledByPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CantFizzle` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-exchangecontrol` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `shape:exchangeTargetCount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!equalPT` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.YouCtrl+ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberCounteredSA` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Incubator.token+YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Exile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.SourceController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ChosenPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChoosePlayer.RememberChosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ChoosePlayer.Player.!IsRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ChosenPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Player.Active` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.FlippedTails` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberResult` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RollDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidBlocker.Card.EffectSource` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChooseNumber.ChooseNumberSubAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Lowest` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingSelf` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.TargetsAtRandom` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.XColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.AnnounceTitle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.Announce` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageYou` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Self & Targeted` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.CantCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor black` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Choices` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Attach.RememberAttached` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setATQ` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Unique` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.HasCardsInCommand_Effect.namedDamaged by Gollum; Obsessed Stalker_GE1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcChosenEvenOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-rearrangetopoflibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:YouDontOwn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsCreature_EQX` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseColor.Forecast` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `cda:param.IsPresent` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:AltCost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.after-effect` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseNumber.Max.expr` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AlterAttribute.ConditionZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+madness` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Warp:0` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RemoveCounter.PresentZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RemoveCounter.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.ConditionPhases` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory PayEnergy<2>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DigMultiple.ImprintRest` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.DestAltSVarCompare` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChangeLater` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.Green:green:Card.CardUID_HostCardUID` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:controlledby` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.BottomOfLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainLife:player:Player.EnchantedBy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:EachDamage.ToEachOther` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:EachDamage.damagers` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:counters_GE_M1M1` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Return<1/CARDNAME>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/All>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:SpellAbilityCopy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `cda:param.ExcludeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.IsPresent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.CounterPutCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainControl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttach:param:ValidCardToTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DigUntil.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DigUntil.RememberRevealed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Play.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Play.Controller` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Fight.ConditionCheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter.DBRemove` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AddOrRemoveCounter.RememberRemovedCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounterAll.RememberAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromGrave<2/-1/Card>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Blight<2>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Fight.ReplaceDyingExiledWith` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:cmcM20` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Graveyard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Card.Self` |
| 1 | 0 | 11. Unclassified | `Emblem:each mana value other than ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcNEChosenNumber` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor red` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredCard` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextUpkeep` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:Destination.(none)` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreLegendRule` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseColor.TriggeredPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceChosen` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.HalveToken` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.Keywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.AllSuffixKeywords` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.LifeTotal` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonArchon` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.HarmoniousEgress` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Play.Targeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Zone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HarshDmg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.HarvestProduce` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredCard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$AttachedTo Aura` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PresentCompare` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-choosetype` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.RevealFirst` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.ValidNewFace` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HazduhrDmg` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<X/Card.token/token>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.IsTargeting Valid Creature` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GraceDmg` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.AlternateCost` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByThisTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith TriggeredCardLKICopy` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.TapCreaturesForMana` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DestroyAll.Pawprint` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.RemoveCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Caster & Valid Permanent.OppCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:HasDevoured` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Artifact.ControlledBy TriggeredTarget` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-repeat` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-repeat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Equipped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Blitz` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainControl<1/Land.YouDontCtrl/land you don't control>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDoneOnce.FirstTime` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<3/Elf>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:selector:attackingYou` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:counters_LT8_LEVEL` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Stackable.False.remembers` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.wasDealtDamageThisTurnBySource GE10` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Unearth:CardManaCost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:X` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.DestinationChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Cleanup.ForgetDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Remembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Cleanup.ConditionPresent` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Discover.RememberDiscovered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesLandTypeWith Valid Land.YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.TokenRemembered` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.SacrificeAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attacking Player` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith Exiled` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:MakeCard.AdditionalActivationZone` |
| 1 | 0 | 11. Unclassified | `zone-keyword:TypeCycling` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DealDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredActivator` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.inZoneBattlefield` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TwoPiles.KeepRemembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HostilityTokens` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsGoaded` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonBolas` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:AdventureCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.ConditionCheckSVar` |
| 1 | 0 | 11. Unclassified | `Creature.Other+YouCtrl+toughnessGTZ` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessGTZ` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.ConditionOptionalPaid` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepTreasure` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Creature` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Provoke` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant.singleTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery.singleTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Command` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Scry.ConditionOptionalPaid` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:!OwnedBy ActivePlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredBlockers` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedSACost_TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:NonTriggeredCardController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollPlanarDice.PlusRoll` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.RememberedLKI` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.Condition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CastFaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceIlluMask` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `type:ChosenType2` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.OpponentTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RemoveFromCombat.RememberRemovedFromCombat` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberDiscarded` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTransform` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardLKI` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChangeZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.ValidCause` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToCause` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:SingleMaxDamageThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.Allies` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredSourceLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RemoveFromCombat.TriggeredBlockerLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.UnlessResolveSubs` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.UnblockCreaturesBlockedOnlyBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredBlockerLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Self & ValidLibrary Creature.YouOwn+TopLibrary_Creature.withoutFlying` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attached.ActivationLimit` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DamageAll.NumDmg.expr` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Afterlife:1` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Discard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DigUntil.RememberFound` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTargetedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddHiddenKeyword` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Storm` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.CounterType` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.CounterNum` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Effect.AddSVar` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Mobilize:X` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:B PayLife<1>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice..Chosen` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:.Chosen` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-reveal` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:NumDamageThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredAttacker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredBlockerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredAttackerLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Unlock` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Station` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw..Chosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.ParentTargetedController` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Discard.ConditionCheckSVar` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Land.sharesNameWith Imprinted+OppCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith TriggeredAttackerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredAttacker` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!numColorsEQ2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.numColorsEQ2` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.DeclaresBlockers` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.Artificer+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.OppCtrl+!SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.CounterTypePerDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!AllColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonLesson` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Self.nonCreature` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.UseHighestRoll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.attackedBySourceThisCombat` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.SanctuaryEffect` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.SVarCompare` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCardController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.NotedForHighest` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith ExiledWith` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.Opponent.IsCorrupted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flanking` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.ActivationPhases` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attackedYouThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.SetLoyalty` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.SVarCompare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!BottomLibrary` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.CheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.cmcEQX` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<1/CARDNAME>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `delayed:ChangesZone.Origin` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Saddle:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBecomeMonarch` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Zombie.YouCtrl+powerNOTbasePower` |
| 1 | 0 | 11. Unclassified | `Mutant.YouCtrl+powerNOTbasePower` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.JayaMoveExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExtraCounter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Token.ConditionDefined` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTriple` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith MovedToGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.ExiledCards.withoutSuspend` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ExiledCards` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomNum` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ChoiceNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:ChosenCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.PresentCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.GenericChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredAttackers` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AttackVigilance` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.CARDNAME can't attack.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:GiveGift` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromSameGrave<2/-1/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Card.StrictlySelf` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OppProtect` |
| 1 | 0 | 11. Unclassified | `Sorcery.Red` |
| 1 | 0 | 11. Unclassified | `Creature.Red+inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.Red` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.ParentTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEQZ` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEQW` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:faceDown` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validTarget:Spell` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithP1P1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Reveal.RememberRevealed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerLTX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.ReduceAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackingPlayer & You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredAttackingPlayer & You` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ValidCards` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.ConditionZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ConditionZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-makecard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.FirstCombat` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RestartGame` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:FlipCoin<1>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Snake` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+EquippedByValid Equipment.Legendary` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CastSA` |
| 1 | 0 | 10. Other Per-API Parameters | `param:XMin` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Permanent.YouCtrl+inRealZoneBattlefield` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywordsZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedRestrictions` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywords` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+turnedFaceUpThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:PlayerCountOther` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredAttackerController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PeekAndReveal.TargetedAndYou` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedAndYou` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantVenture` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$CardTypes` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ValidAfterStack` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedOwner` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Equip:1` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Scry.ScryP1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:XAlternative` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validSA:Spell.Samurai` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Card.Legendary+YouOwn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.nonLegendary+YouCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChoosePlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:selector:powerOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:selector:powerEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$DifferentCardManaCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:countersReceivedThisTurn_GE1_P1P1_You` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Bookkeeping.UnlessPayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.LoseLifeMap` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:ChooseCard.Amount` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CultistDestroy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Artifact.Other` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.ChosenType+YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Phases.TriggeredTargetLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Card.Self` |
| 1 | 0 | 11. Unclassified | `Spirit.YouCtrl+Other+inZoneBattlefield` |
| 1 | 1 | 11. Unclassified | `value:CopyPermanent.AddKeywords` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToBattlefield` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingSame` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `gift:condition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.IsPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:PreventDamage.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:PreventDamage.CheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.RememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:SacrificeAll.ImprintSacrificed` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CalcKeywordN` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Soulshift:N` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CalcKeywordN` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.NotThisAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.DiscardedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Equipped` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.CheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:SacrificedPermanentsTypes` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<2/LOYALTY>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Manifest.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Manifest` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Manifest.DefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Manifest.ValidTgts` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinDoubler` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.AttachedBy Returned` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Devoured` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Goad.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredObjectLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:PayLifeInsteadOf:B` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<4/Player.targetedBy>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Player.targetedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredTargetController` |
| 1 | 1 | 11. Unclassified | `mana-x:Y C` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTurnActivated_Activated` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:blockingTriggeredAttacker` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnAbility` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnValid` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Blocks.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Blocks.PresentCompare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ExiledCards` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToPlay` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:Reveal` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.TargetedController` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.DividedUpTo` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.DefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-addorremovecounter` |
| 1 | 0 | 11. Unclassified | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcChosenEvenOdd` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.NoRedirection` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.Remembered.Creature` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Afflict:2` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Command` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Connive.DBDraw` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Radiance` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.ParentTarget` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Library` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+sneaked` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.IgnoreEffectCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:IgnoreEffectCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Connive.Convoked` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.XColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.XAnnounceTitle` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Pump.ConditionCheckSVar.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RevealHand.RememberRevealedPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RevealHand.Optional` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionPlayerDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionPlayerContains` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DiscardToLibrary` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:LosesGame.ConditionCheckSVar` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LoseLife` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:wasCastFromCommand` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:wasCastFromCommand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonCreature+nonVehicle` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredAttackers` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.SourceFirstSpell` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:doesNotShareNameWith Aura.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionZone` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChangeZoneAll` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredBlockerLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Max` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Min` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Library` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RollDice.ActivationZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBAddExtraCounter` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChoosePlayer.ConditionNotPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChoosePlayer.ConditionPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TargetedOwner & ChosenPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Untap.TriggeredSpellAbilityTargets` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Untap.ConditionPlayerTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.YouCtrl` |
| 1 | 0 | 11. Unclassified | `Permanent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Player` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcLEX` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcLEX` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDoneOnce.CheckSVar` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromMatch` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.IsRingbearer:Ring-bearers` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Scry.UnlessResolveSubs` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-mill` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.RaiseCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.YouDontCtrl` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RemoveFromCombat.ConditionCheckSVar` |
| 1 | 0 | 11. Unclassified | `Spell.nonCreature` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.withLowestLife` |
| 1 | 0 | 11. Unclassified | `Dragon` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCard` |
| 1 | 0 | 11. Unclassified | `Sorcery.Adventure` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.Adventure` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:WinsGame.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.MaxRollsResults` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Opponent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `cost:unknown` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Copy` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:PlayerCountDefinedRegistered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcGEX` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:EachDamage.Opponent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:XGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:selector:!blockedThisTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:MustBlock.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:MustBlock.CheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.Panharmonicon` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:Animate.Defined` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Absorb:1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Attach.PlayerChoices` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-effect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+!EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Attach.ChosenPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Creature.ActivePlayerCtrl+nonWall` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Valid Creature.ActivePlayerCtrl+nonWall` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Mana.Targeted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Vanishing` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.hasTapCost` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$Converge` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamageAll` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.Remembered-without-producer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.IsUnearthed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+IsUnearthed` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredManaCostDevotion` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:SharesColorWith LastCastThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceTwice` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canProduceSameManaTypeWith` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.ChosenColor+inZoneBattlefield` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCards` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.BoonAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:(none)` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-Nonbasic Land` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.AnnounceTitle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Announce` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceTitle` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Announce` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:limit` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.AnnounceTitle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.AnnounceTitle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.Announce` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AlternativeCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TransferActivator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredCardOpponent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:BlockTapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Connive.TriggeredSourceLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImprintCards` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlayOrEndOfCombat` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.TriggeredDefender` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.ValidDefender` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DividerOnResolution` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Thopter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Servo` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDealtOnce.AtLeastOneInstance` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-putcounterall` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.ConditionPlayerDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards.Other` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:numColorsEQ3` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberRedirectedExcess` |
| 1 | 0 | 11. Unclassified | `Sorcery.wasCastFromYourLibrary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.wasCastFromYourLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Instant` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.OnlyOnePoison` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Buyback` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredDefendingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CollectEvidence<9>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberHighest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPlayerDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith ValidLibrary Creature.YouOwn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordLandwalk:Island` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.BoonAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.RememberedLKI` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Branch.PlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!hasManaAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy ThisTargetedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ThisTargetedPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.sVars` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChangeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:inRealZone Graveyard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberSplicedOntoCounteredSpell` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidStack` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.You.!CardsInHandAtBeginningOfTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.You.CardsInHandAtBeginningOfTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Sacrificed` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveType` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealAllValid` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:MilledAll.ActivationLimit` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTCount$CardPower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredAttackingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.PresentCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:AttackRestrict:param:IsPresent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.BlockRestrict` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.LockInText` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModePhyrexian` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeMirran` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DigUntil.CardOwner` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:CopyPermanent.NumCopies` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Backup` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChoosingPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.NewName` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Ward:Sac<1/Permanent>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.counters_EQ0_Contract` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckDefinedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Championed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EffDBChangeZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.AdditionalActivationZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ExchangeLife.RememberOwnLoss` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcGTX` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcGTX` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:You` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:YouDescendedThisTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Stack` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigFlip` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.OppNonRememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:nonLemur` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.Other+YouCtrl+inZoneBattlefield` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Stationed` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Toxic:9` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Locus` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Sphere` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.Human` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:param:Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:condition:Night` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalPower` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.shape` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Discarded` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:XMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:inRealZoneBattlefield` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-scry` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChoosePlayer.OrOtherConditionSVarCompare` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.YouCtrl+!token` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseBasic` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<1>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Equipment` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.AttachedTo Targeted.Equipment` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordCARDNAME count as Muscle Burst.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:destroy this creature unless you pay {1} for each music counter on it` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutAt the beginning of your upkeep` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ForEachPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.with-ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Targeted-without-target` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Permanent.YouCtrl+HasCounters` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPutCounter` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShareLandType` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterAsCopy` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionManaSpent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ConditionManaNotSpent` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.ConditionManaNotSpent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.ConditionManaNotSpent` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:attacking TriggeredDefender` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+ManaCostPartialBlue` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.Stackable` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.Stackable` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:YouDontOwn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.ActivationPhases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.PlayerTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.inZoneGraveyard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseCard.TargetedAndYou` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredTargetLKICopy` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `expr:ChangeZone.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.ValidResult` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` |
| 1 | 0 | 10. Other Per-API Parameters | `param:OpponentTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredTarget` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:FightOnce` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredAttackerOwner` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ImmediateTrigger.Execute.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ImmediateTrigger.RememberObjects` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.ChoiceTitleAppend` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilNextEndStep` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Triggered.YouDontCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Activated.YouDontCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-peekandreveal` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.AddCounters` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$DifferentColorPair` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForEachColorPair` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ManaSpent EQ0` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameNobleBanneret` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:NotedNameNobleBanneret` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredAttackingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Phyrexian.YouCtrl+inZoneBattlefield` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.staticAbilities` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepYouDraw` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:CostReduction` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:DisableTriggers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredBlockerController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.DefinedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Investigate.Player.withMostTypeCreature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.TargetedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreCreaturesThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasFewerCreaturesInYardThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreLandsThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreLifeThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreCardsInHandThanTriggeredPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.TargetedOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:counters_LT1_FATE` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.EnchantedController` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:CopyPermanent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.NonTriggeredCardOwner` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayRaiseCost` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:DigMultiple.DigNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Permanent.Other+YouCtrl+nonLand` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.ConditionZone` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Manifest.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.Other+inZoneBattlefield+Colorless` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQCount$ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ManaReflected` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ManaPool:green` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:YouCastThisGame` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:top-library-mixed` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from red` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Protection.ConditionDefined` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Protection.Duration` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Combo AnyDifferent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mana.Each` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.XMax` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ControlOpponentsSearchingLibrary` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.RepExile` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.DamageDone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.CombatDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidSource` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.CheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomNumTargets` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TargetsAtRandom` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RandomChange` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mana.Amount.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:NonOpponent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AddCounters` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Valid Permanent.YouCtrl~Other` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.TriggeredCard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.ConditionOptionalPaid` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Phases.Tapped` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.!MaxSpeed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Reanimate` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:EnchantedPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Y:valid:EnchantedPlayerCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.CounterNum.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.!ManaAbility+!Loyalty` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:param:Activator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:PumpAll.NumAtt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PeekAndReveal.PeekAmount.expr` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:PeekAndReveal.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.attackedYouTheirLastTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You & Targeted` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Add one mana of any color chosen as you drafted cards named CARDNAME.` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo NotedColors` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBPutCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Investigate.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Investigate` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Opponent.LostLifeThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.FirstUpkeep` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.AttachedBy TriggeredCardLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopyPermanent.Defined` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManifestDread` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEquipped` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PeekAndReveal.TriggeredPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-diguntil` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NonBasicSpell` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith Valid Creature.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ChekovChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredTarget` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:ThisTurnAndNextTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.AlternateCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+powerGTX+Other` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:leastToughnessControlledByOpponent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:AddTurn.Promised` |
| 1 | 0 | 10. Other Per-API Parameters | `param:MakeCard.AttachedTo` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:MakeCard.none` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Creature.nonArtifact` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Sacrifice.Mandatory` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `clonetarget:TriggeredTargetLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<1/Hand>` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Permanent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ToExile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredCardOwner` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<3/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.ValidExile Card.ExiledWithSource` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBCounters` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeDoubt` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeBelieve` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.GainDouble` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+IsCorrupted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:BottomGraveyard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:InfectDamage` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredNewCardLKICopy & TriggeredCardOwner` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DamageYou<3>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Surveil.ConditionOptionalPaid` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Surveil.Condition` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Q` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Poison.TargetedController` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.AbilityCast` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ExiledWith` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ABDraw` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTtoughness` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.NonRememberedController` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Surveil.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentCompare` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentDefined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Scry.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentCompare` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.Remembered.!ChosenCard` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ColorsYouCtrl:colorsYouCtrl:Card.CardUID_HostCardUID` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<Y>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+cmcLTX` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Clone.CloneTarget` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Extort` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TimesMutated` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.TriggeredCardController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PounceAdvantage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBCounters` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.ParentTarget-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.Targeted-without-target` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsAtRandom` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Branch.ActivationLimit` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetsAtRandom` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Scry.ConditionPhases` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME> 2 G G` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnteredSinceYourLastTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.TriggeredCardLKICopy` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.Activator` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Forecast` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Reveal<1/Creature.Dinosaur>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoldChoice` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PlasmaChoice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.AnnounceTitle` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:counters_GT9_P1P1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+basePowerEQ0` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Destroy.ThisTargetedCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Destroy.with-ValidTgts` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.BarricadePumped` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Forecast` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.AbilityCount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ExchangeLife.RememberDifference` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.ActivationLimit` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:activator:You.Active` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:inZoneBattlefield` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.Choices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:SacrificeAll.ValidCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:PutCounter.RememberCards` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CostsHybridMana` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.Remembered.Creature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<2/Creature>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Card.ExiledWithSourceLKI` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseName` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetName` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCauseController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.ConditionZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PeekAndReveal.Targeted` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Artifact;Land/artifact or land>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.ValidCause` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:leastToughness` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLife` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Counter` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.RemoveDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ValidExile Card.ExiledWithSource` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CheckThirdSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CharacteristicDefining` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:no-affected` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Teamwork` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DrawCards.DrawPlusOne` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.QuarumProduce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.OneOff` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:UntapOtherPlayer:param:IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.ThisTurnEnteredYourHand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:nonQuintorius` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Valid Creature.YouCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:SpellAbility.numTargets EQ1` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Cycled.CheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Spell.numTargets EQ1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+spectacle` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CostsPhyrexianMana` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+hasManaAbility` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW."Left" pile` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.LeftRightPile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Right` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW."Right" pile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:TriggeredAttackedTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Left` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RevealHand.PlayerTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.Tapper` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Tap.RememberTapped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Amount.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.CardChoices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.ChoiceAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaFromTreasure` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<2/Permanent.nonLand+!token/nonland nontoken permanents>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonImp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Untap.Radiance` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:UntapAll.ActivationPhases` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:SkipTurn.NumTurns` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:SkipTurn.Targeted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Exalted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingSource` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ProtectedBy TriggeredTarget` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:UnlockedDoors` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$CardNumAttacksThisGame/Twice` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.MaxTotalTargetCMC` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:PlayerCountHasLost` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ExcessDamageCondition` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:type:Foretell` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.wasDealtCombatDamageThisTurnBySourceTimes EQ1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+YouCtrl+basePowerEQ1` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rampage:2` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Play.ConditionCheckSVar` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoShuffle` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MaxCounter` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<X1+/DREAM/NICKNAME>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:dealtDamagetoAny` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:milledThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RaziaDmg` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.AttachedBy TriggeredCardLKICopy` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredSourceController` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from EachCMCAmongDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:KeywordDefined` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.KeywordDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.RememberedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedCard` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:DamageAll.NumDmg` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.token+YouCtrl+ThisTurnEntered` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.Red:red:Card.CardUID_HostCardUID` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DrawFour` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.singleTarget+IsTargeting You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedOwner` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-mana:param:CheckDefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:TapsForMana.CheckDefinedPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedColor` |
| 1 | 0 | 11. Unclassified | `Permanent.YouCtrl+Other+inZoneBattlefield` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesOwnerWith TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Creature.TargetedPlayerCtrl` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Proliferate.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.attacking` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.numTypesGE2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.numTypesGE2+YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Permanent.token+YouCtrl+ChosenType+ThisTurnEntered` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<2/Creature;Treasure/creatures and/or Treasures>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.TgtZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:UntapAll.OpponentTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.Number` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith Remembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Aura.YouOwn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Learn.Return` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.MaxTotalTargetPower` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DamageThisTurn` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:SetLife.LifeAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetLife.ChoicePrompt` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetLife.ChoiceAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetLife.PlayerChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetLife.Redistribute` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:each` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.RememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.AttachedTo TriggeredAttackerLKICopy.Equipment` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseColor.InstantSpeed` |
| 1 | 1 | 10. Other Per-API Parameters | `param:LoseLife.UnlessResolveSubs` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.token+YouCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CreateTokensInstead` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:blockedByRemembered` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredObjectLKICopy` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Ward:1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.Legendary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RingTemptsYou.TriggerZones` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.TutorSideboard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Proliferate.RememberPut` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<3>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithDifferentPowers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RememberAnimated` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:counters_EQ0_Indestructible` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+counters_EQ0_Indestructible` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Fight.TargetsWithoutSameCreatureType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.wasCastFromTheirHand` |
| 1 | 0 | 11. Unclassified | `Sorcery.wasCastFromTheirHand` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Blitz:CardManaCost:Spell.Creature` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.LostLifeThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:spectacle` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ReplaceDamage` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.UnlessResolveSubs` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TapAll.UnlessResolveSubs` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.Chosen` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:OppGreatestLifeTotal` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validCard:Creature.Zombie` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:selector:hasKeywordEnchant:Creature` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:ChooseCard.ConditionDefined` |
| 1 | 0 | 11. Unclassified | `Creature.withDoctor's companion` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Doctor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseNumber.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:Rowan` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$SharesCardTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.GameActivationLimit` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredActivator` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor white` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-gaincontrol` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Mana.TriggeredCardController` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:ChosenName` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validCard:Card.Rune` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.RuneswordExile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!dealtCombatDamagetoAny` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Max` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.AnnounceType` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.ConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:MayPlay:mayplay:param.ActivationZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.PresentZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.Remembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCause` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:GainLife.IsPresent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Artifact.YouCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.ValidCause` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:LifeLost.LifeAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.KeepName` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.Exhaust` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChooseSource` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.Activator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `svar-missing:Count$YourSpeed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Count$YourSpeed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseColor` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/Stun/Card.targetedBy/stun counter on targeted creature>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Mayhem` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!CastSa Spell.Mayhem` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.GameActivationLimit` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Activator` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionPlayerDefined` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Revolt` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionChosenColor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.faceDown` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Manifest.Activator` |
| 1 | 0 | 11. Unclassified | `Creature.YouCtrl+!token+CastSa Spell.ManaSpent EQ0` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Creature.YouCtrl+!token+!wasCast` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.AtEOTCondition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Charm.PlayerTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Charm.ActivationPhases` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SavingGraceDmg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Trains` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AddTurn.SkipUntap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.RememberedLKI` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Fight.TargetsAtRandom` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_GE9` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE4` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_GE5` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE8` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Dragon.inZoneBattlefield+YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Discard.Activator` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Landwalk:Forest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.OptionalDecider` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:selector:ChosenCard` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.PlayerTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Tap.Targeted-without-target` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ReplaceDyingCondition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DamageAll.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DamageAll.ActivationPhases` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Self.YouOwn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Battlefield` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Col` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesNameWith Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.YouCtrl+sharesNameWith Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy ParentTargetedController` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Creature` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentCMC` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Pawprint` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Pawprint` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Pawprint` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.ParentTargetedController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Pawprint` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.Pawprint` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Regenerate.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SecondSpellCastThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Permanent.token+YouCtrl` |
| 1 | 0 | 11. Unclassified | `Enchantment.ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 11. Unclassified | `Creature.ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Artifact.ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 11. Unclassified | `Land.ThisTurnEnteredFrom_Battlefield` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:Enchanted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.NamedCard+YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetsWithSameCreatureType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:AddTurn.PlayerTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlocked.ValidBlockerAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.attacking Opponent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SekkiCounters` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChosenZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChooseAmount` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:DamagePreventedOnce` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:amount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:ReduceCost:valid:sharesCardTypeWith Imprinted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DelayTriggerRememberedLKI` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.CounterNumShared` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bushido:1` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.FirstUpkeepThisGame` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.EffectZone` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsCurrentCastSpells` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.TriggerZones` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Hand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.DBEffect` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.DefendingPlayerPoisoned` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.DelayedTrigger` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.StrictlySelf` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangePower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.RememberedOwner` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Goad.NoLonger` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.CheckDefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-effect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Targeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.ConditionZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaFromArtifact` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayEcho` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.CheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.PrecostDesc` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.SVarCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.ValidActivatingPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.XMax` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DBChooseOpp` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredCardController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsCreature.powerGE4_GE1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredTargetLKICopy` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetValidTargeting` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+DamagedBySpider.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SacBeforeETB` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/P1P1/Creature.OppCtrl/creature an opponent controls>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsLand_LE3` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedPlayer & ThisTargetedCard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Player` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Valid Permanent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigSac` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonTriggeredDefender` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Untap.Amount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$DifferentCardNames` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Seek.Condition` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidCause` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:exploited` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionDefined` |
| 1 | 0 | 11. Unclassified | `Werewolf.YouCtrl+inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Wolf.YouCtrl+inZoneBattlefield` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.XCostLE3` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBTapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:SpellAbility.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:MakeCard.DefinedName` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TriggerZones` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.TriggerZones` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingCreatureYouCtrl` |
| 1 | 0 | 11. Unclassified | `Activated` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Spell.Instant` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.YouCtrl+Other` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardPower` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.NewState` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `mode:missing` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Fight.Self & TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Land+namedLabyrinth of Skophos+YouCtrl` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:LoseLife.LifeAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonRememberedController` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Secondary` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilStateBasedActionChecked` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveKeyword` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Eldrazi` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TurnFaceUp.GameActivationLimit` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:DealDamage.TargetMax` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:MoveCounter.type` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:ActivationZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TargetType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ExiledWithSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedNameSmugglerCaptain` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Poisonous:3` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DamageAll.Opponent.IsRemembered` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:OptionalDecider` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.OptionalDecider` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:RestrictValid` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostCardsInHand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMostCardsInHand` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<1/Creature.Black;Creature.Artifact/black or artifact creature>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:TopGraveyard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Regenerate.RememberObjects` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Regenerate.defined` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-seek` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageGuerrillasCreature` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.OptionalNoDestination` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Harmonize` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Graveyard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ValidExile Card.ExiledWithSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceHand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.AttackingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:xColorPaid` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:counters_GT0_ECHO` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DamageAll.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DamageAll.XMax` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SacrificeAll.Activator` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.TriggerZones` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcOdd` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEven` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Recruit.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Valid Creature.YouCtrl+powerGTbasePower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Chosen` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDoneOnce.ActiveZones` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.Chosen` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Firebending:5` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenSector` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseSector` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-choosecard` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Creature.nonHuman:non-Human creatures.` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedParentTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Other.YouOwn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.nonColorless:each color:Aura` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Casualty:2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Shuffle.TargetedController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted+!sharesNameWith TriggeredCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesNameWith Imprinted+!token` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Play.Enchanted` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Attach.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Attach.ChoiceZone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.BottomOfLibrary` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.Remembered.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedSphinx's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.ConditionPhases` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.TriggeredTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+wasCast+webSlinged` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredAttacker$CardCounters` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Instant` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeSpeed` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard & Remembered` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Draw.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+NotedGuessPhantasm` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:DealDamage.ConditionCheckSVar.expr` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardOwner` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.UnlessResolveSubs` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.TgtZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Vote.TargetType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.ValidTgts` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.UnlessResolveSubs` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Goat>` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddNames` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.powerEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessEQChosen` |
| 1 | 0 | 11. Unclassified | `Creature.toughnessEQChosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredAttackers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.Sacrificed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Exile` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:effect-zone.Exile` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.Cycling` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChoosePlayer.Secretly` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Equipment.Attached` |
| 1 | 0 | 11. Unclassified | `Aura.Attached` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:TargetedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Pump.RememberPumped` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Drawn.CheckDefinedPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Surveil.RememberKept` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Permanent.nonLand+targetedBy/targeted nonland permanent>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:UntapAdjust:Permanent:2` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DestroyAll.Hidden` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.SVarCompare` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Mill` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionZone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Command` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Goblin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Orc` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Creature.EquippedBy` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.!token+!copiedSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachAfter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:OnlyUntapChosen:Artifact` |
| 1 | 0 | 11. Unclassified | `Creature` |
| 1 | 0 | 11. Unclassified | `Land` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Discarded$CardMulticolor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith Imprinted` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:param:ValidBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSpellAbilityController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.(none)` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DefendingPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:GainLifeRadiation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Land` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeBrotherhood` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeEnclave` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:BecomesSaddled` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEffectYou` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:HasPropertycontrols` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.GainLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor green` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidSA$ Activated.Station+Spacecraft` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:Value$ X` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Stack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Hand` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:!sharesNameWith TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.NamedCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ShowCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `produced:Special EachColorAmong_ExiledWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPutCounter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:RemoveCounter.type` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Adamant_7` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:SetState.Mandatory` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseColor.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseColor.CheckSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<7/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.TriggeredBlockerLKICopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.OppOwn+ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Creature>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSpeed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withStart your engines` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnLost` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ActiveZones` |
| 1 | 0 | 11. Unclassified | `Spell.Creature+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.ParentTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Tapped` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBDraw` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prowess` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:5` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ChangeColorWordsTo` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Connive.TriggeredAttackerLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:EnteredUnder You` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.SacrificedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.Equipped` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.ParentTarget.Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:DrawnThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.Instant+YouCtrl` |
| 1 | 0 | 11. Unclassified | `Card.Self` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery+YouCtrl` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0:Creature.YouCtrl+Knight:Knight` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Battle Cry` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.Spacecraft` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CountersAndMill` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:HasNumChosenColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.AnyChosenColor` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RearrangeTopOfLibrary.RearrangePlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:EndOfCombat` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:DamageDone.DamageAmount` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromHand<1/0/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredCardController` |
| 1 | 0 | 11. Unclassified | `Spell.Legendary` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.HasCardsInHand_Card_LTX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQChosen` |
| 1 | 0 | 11. Unclassified | `Card.powerEQChosen` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordEnchant:Creature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantDiscard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredSources` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDoneOnce.CheckDefinedPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Mana.TriggeredActivator` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.Tapper` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.powerLTtoughness+YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.Announce` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Opponent.!Active` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Remembered & ExiledCards` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Enchantment:enchantments:Card.CardUID_HostCardUID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:zone:Command` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithNotedCounters` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid Aura.AttachedTo Targeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.NoteCounterDefined` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Compare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.ValidSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.withMostTypeLand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesControllerWith` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Exile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DelayTriggerRememberedLKI & Self` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PutP1P1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberValids` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.UntapOtherPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Untap.Targeted.YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Tap.Targeted.YouDontCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Proliferate.ProlifTwice` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ActivatedThisGame` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.PresentZone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:LifeTotalHalfUp` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt by CARDNAME.` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounterAll.ValidCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopySpellAbility.Controller` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:CopySpellAbility.RememberCopies` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.ParentTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredPlayer & You` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenOwner` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Token.ConditionDefined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.RevealedCards.!Self` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Unleash` |
| 1 | 0 | 11. Unclassified | `Artifact.Other+DoubleFaced+YouCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.ValidActivatingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Targeted.!Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.Artifact+Creature` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownToughness` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Attach.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Attach.TargetMax` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<10/LOYALTY>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ThisTargetedCard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenPlayer & Targeted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.withMostLife` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AddTriggersFrom` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Food>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:NumPiledGuessedSA` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TwoPiles.TriggeredDefendingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Tapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Remembered.Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.RememberedOwner` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ControlPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TargetedOwner & RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.TriggeredCardLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.Opponent+wasDealtDamageThisGameBy Self` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:wasDealtDamageByThisGame` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flashback:2 R G` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.RememberedOwner` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:Draw.NumCards` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:3 B ExileFromGrave<4/Card.Other/other>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.SacrificedCards` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.Mandatory` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.OppOwn+!token+nonCopiedSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:OptionQuestion` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.UnspentMana` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Player.!TriggeredActivator` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Land.YouCtrl+YouDontOwn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.YouCtrl+YouDontOwn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeScience` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenModeCosplay` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<3/Creature>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:UntapAll` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Sacrifice.ConditionPresent` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-destroyall` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.Self+ActivePlayerCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.Phase` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.RedSource+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GenericChoice.TriggeredDefendingPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-choosecard` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouRollThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.ToBottom` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberChosen` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Guesser` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.RemoveChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessCorrect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessWrong` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Player.You` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVillainousChoice` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:PhaseOutAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.Other+!token+!copiedSpell` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.OpponentTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillPlus4` |
| 1 | 0 | 11. Unclassified | `LeavesPlay` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:LoseControl` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You may pay 0 rather than pay the echo cost for permanents you control.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+attackingAlone` |
| 1 | 0 | 11. Unclassified | `Creature.Other+blockingAlone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<0/LOYALTY>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+controlsElf_EQ0` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Forage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeWizardOnly` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MaxRevealed` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-diguntil` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromTop<1/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Card.SharesColorWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.SharesCMCWith Imprinted.ExiledWithSource` |
| 1 | 0 | 11. Unclassified | `Warrior.Other+YourTeamCtrl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:numColorsEQ3` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.AttachedTo` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Creature.ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ManaRestriction` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.TargetType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Dragon.YouCtrl+inZoneBattlefield` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Pegasus` |
| 1 | 0 | 11. Unclassified | `Creature.Unicorn` |
| 1 | 0 | 11. Unclassified | `Creature.Horse` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:doesNotShareNameWith Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.OrString` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.Activator` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.ShowCurrentCard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.UnlessPayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:BlockersDeclared` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ConditionPresent` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `trigger-param:Attacks.Mandatory` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:AtEOTCondition` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Discard.ConditionZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.ConditionLifeAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.ConditionLifeTotal` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Card.IsCommander` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Time Lord` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Zombie` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Zombie` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn.DBUntap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:TokenRemembered` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:YouDontOwn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+HasCardsInHand_Card_EQ0` |
| 1 | 0 | 11. Unclassified | `Activated.!ManaAbility` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Banding` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.AlternativeDecider` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredAttackingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EntersTapped` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.Explore1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PhaseReversed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TurnReversed` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Bargain` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Investigate.ConditionCheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Sac<1/Permanent.!IsRemembered+nonLand/another nonland permanent>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Creature.DamagedBy RememberedLKI` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.MinAmount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:SetState.Amount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveNonManaAbilities` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseNumber.Targeted` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.nonBasic:Nonbasic land` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEquipped` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Mandatory` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.UnlessResolveSubs` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Trap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Vote.RememberVotedObjects` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:revealed-destination` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-scry` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainControl.TriggeredCardLKICopy` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.EnchantedPlayerCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<3/Creature> PayLife<3> Draw<3/Player.targetedBy>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberTargets` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:isBlockedByRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.!ChosenCard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SetCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.lifeEQ13` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MinMaxBlocker` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundLibraryPosition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoMoveFound` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DigUntil.ShuffleCondition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundDestination` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.controlsLand.counters\_GE1\_CONTESTED` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:TapOrUntapAll` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.TurnTheTables` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Library` |
| 1 | 0 | 11. Unclassified | `Sideboard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AddTurn.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddTurn.PresentCompare` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidGraveyard Card.YouOwn+ThisTurnEnteredFrom_Battlefield` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CopySpell.AddOneMore` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:2` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.DBScry` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Charm.RandomCompareSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Charm.RandomCompare` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<7>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<0/LOYALTY>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.ValidStack Spell.YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.ValidStack Ability.YouCtrl+otherAbility` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Annihilator:X` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ChromaInGrave` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.HasXManaCost` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PumpAll.ConditionPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.ConditionPhases` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcLEZ` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Fog.ConditionOptionalPaid` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Fog.Condition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedSource` |
| 1 | 0 | 11. Unclassified | `Card.Sphinx+Other+YouCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:NamedCard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:ManifestDread.DefinedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DBDig` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CastTotalManaSpent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.remembers-player` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Landwalk:Swamp` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-dealdamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.Self & Targeted-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.with-ValidTgts` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Exile<1/CARDNAME/this artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:AlterAttribute.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:LoseLife.Defined` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.CheckDefinedPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeLost.ValidPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerGEX` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:End of Turn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Cycled.FirstTime` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TopCardOfLibraryIs` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:param.GameStage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedCard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithEqualToughness` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<2>` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.Artifact:artifact land` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.Targeted` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.SwapRoll` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:Black` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:Blue` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:withLevel up` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.controlsPermanent.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.controlsPermanent.EnchantedBy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/Artifact;Creature/artifact or creature>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TgtZone` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Secondary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.TopOfLibrary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.DBCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Branch.Defined` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mill.Mode` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionManaNotSpent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Kicked` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Empower.ConditionCheckSVar` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Empower.Num` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith Sacrificed` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Poisonous:1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Shuffle.Targeted` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:Robot` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Goad.Duration` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Dig` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.NoColoredMana` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedForVolatileChimera` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayEnergy<N>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith Valid Creature.YouCtrl+!sharesCreatureTypeWith ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CardNumNotedTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextOf` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextAbilities` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.ExiledWithSourceLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility>TargetedObjects` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCardLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Equipped` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+withDeathtouch+inZoneBattlefield` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OpponentTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackerBlocked.IsPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackerBlocked.IsPresent2` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlocked.PresentCompare2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.Pump` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.PresentZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Creature.blockedBySource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<1/M0M1>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:param:SourceCanOnlyTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainLife<1/Player.Opponent>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Nothing.Activator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Dash` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.WardDmg` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackedBattleThisTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ActivationGameTypes` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.NonBasicSpell` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:CounterRemoved.ValidPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Waterbend<2>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+dealtCombatDamageThisTurn Player` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:DirectRemembered.Land` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.RememberSearcher` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.Player.IsRemembered` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Mobilize:1` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DelayedTrigger` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Vampire` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ShuffleCreature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ControlledBy Player.Active` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X:count:Teamwork` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.NotLowest` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `replacement:Moved.Reveal` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionPresent2` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.PlayerChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.CardChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.Random` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:LockInText` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:MultiplePiles` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$TotalDamageReceivedThisTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:Affected` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.HIDDEN Damage that would be dealt to CARDNAME can't be redirected.` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatSpellAbilities` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Counter.StackDescription` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Counter.UnlessPayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionPlayerTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.FirstTime` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.White:white:Card.CardUID_HostCardUID` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Affected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.AffectedZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtDamageThisTurnBySource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.wasCastFromYourLibrary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonArmy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedOrBeenBlockedSinceYourLastUpkeep` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Reveal.TriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.ValidHand Land.IsRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeCreatureOnly` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:totalPT_EQX` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredTarget>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Investigate.Opponent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Investigate.RememberInvestigatingPlayers` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Play.PlayerTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Equipped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DelayedTrigger.Execute.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.IsCurse` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.XMax` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:DelayedTrigger.ConditionDefined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Tap.RememberTargets` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCardTypes` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:UntapAdjust:Land.nonBasic:1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Protection.Activator` |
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
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:RemoveCounter.TriggeredBlockerLKICopy` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WarDamage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WasteCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WildToken` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.BounceAll` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.WordLife` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ControlledByPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.ValidHand Card.nonChosenCard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.BeforeFirstPostCombatMainEnd` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Remembered.ExiledWithSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Card.Self` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacValid-missing` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Player.TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.CardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredDefendingPlayer` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Hexproof` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Reveal<2/Card.Black>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PutLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:faceUp` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.IncludeAllComponentCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AlterAttribute.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Creature.Legendary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Creature.Legendary` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:FinishedEndOfTurnsThisTurn` |
| 1 | 0 | 11. Unclassified | `phase:AddPhase.AfterPhase` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredSpellAbility>ManaSpender.Other` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaBurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.AddOneMoreCounter` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor blue` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredTargetController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.FirstCombat` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ZealousDmg` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.NonTriggeredCardController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!ChosenCardStrict` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Transform.DBChoose` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ZhalfirinDmg` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.LethalDamageByPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerOdd` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Discover.TargetedOwner` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `discover:player` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Tapped` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:counters_LT3_LEVEL` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealTop` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackedTarget & You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredAttackedTarget & You` |

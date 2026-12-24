# Complete Remaining Blocking Rules (`commander-rules` `7b6f71d20`)

Generated from `coverage-dump.tsv` (`forge_coverage_test.exe` against `forge-cards`, `35,471` total faces: `33,029` fully automated / `93.1%`, `684` partly automated / `1.9%`, `1,758` manual / `5.0%`).

## 1. Overview & Blocker-Count Distribution

- **Total blocked faces:** **`2,442`** (`1,739` real Commander-eligible + `703` shelved non-Commander/Alchemy/Planechase/Archenemy/Un/Ante)
- **Real Commander-eligible blocked faces:** **`1,739`** (`1,121` sole-blocker + `618` multi-blocker across **`1,416`** distinct blocking rules)
- **Open `Still-Manual` items (`Still-Manual.md`):** **`516`** rows across **`215`** areas

| Blockers on real face | Faces | % of real blocked |
|---|---:|---:|
| 1 | 1121 | 64.5% |
| 2 | 398 | 22.9% |
| 3 | 124 | 7.1% |
| 4 | 42 | 2.4% |
| 5 | 35 | 2.0% |
| 6 | 12 | 0.7% |
| 7 | 4 | 0.2% |
| 8+ (max 12) | 3 | 0.2% |

### Concentration across Top N real rules

| Top N rules | Unique real faces touched | % of real blocked | Faces completely cleared |
|---:|---:|---:|---:|
| Top 10 | 219 | 12.6% | 105 (6.0%) |
| Top 25 | 363 | 20.9% | 160 (9.2%) |
| Top 50 | 505 | 29.0% | 239 (13.7%) |
| Top 100 | 688 | 39.6% | 406 (23.3%) |
| Top 250 | 996 | 57.3% | 701 (40.3%) |
| Top 500 | 1259 | 72.4% | 1010 (58.1%) |
| Top 1416 | 1739 | 100.0% | 1739 (100.0%) |

## 2. Rollup by Architectural Pillar (Real Commander-Eligible Faces)

Cross-cutting engine pillars **01–08** touch **`1,477 / 1,739` (`84.9%`)** of real blocked faces and **completely clear `1,271 / 1,739` (`73.1%`)** without adding any new niche `api:*`. Distinct unimplemented APIs (`09`) are only **`42`** sole faces (`2.4%`).

| Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Top 4 Tags |
|---|---:|---:|---:|---|
| **01. Condition & Activation Timing Gates** | 114 | 38 | 70 | `condition:Remembered` (15), `trigger-param:Phase.Static` (12), `trigger-param:ChangesZone.Static` (8), `trigger-param:SpellCast.Static` (5) |
| **02. Context: Remembered / LKI / Triggered** | 239 | 107 | 155 | `trigger:remembered` (38), `replacement:remembered` (12), `param:Draft.RememberDrafted` (9), `param:CopyPermanent.RememberTokens` (7) |
| **03. Continuous, Layers, Durations & Grants** | 145 | 76 | 83 | `static-param:Continuous.AddTrigger` (15), `zone:Continuous.AffectedZone.Graveyard` (13), `static-param:Continuous.EffectZone` (10), `duration:Clone` (8) |
| **04. Subjects, Selectors & Targets** | 351 | 203 | 228 | `valid:Player` (31), `param:ChangeZone.DefinedPlayer` (23), `param:ChangeZone.Chooser` (11), `param:Effect.ValidTgts` (11) |
| **05. Expressions, Counts & Amounts** | 119 | 81 | 78 | `expr:DealDamage.NumDmg` (5), `amount:after-dig` (5), `count:ValidHand` (4), `count:Devoured` (4) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 232 | 155 | 127 | `zone:ChangeZone.Origin.Graveyard` (19), `zone:ChangeZoneAll.Origin.Graveyard` (19), `zone:ChangeZone.Origin.Exile` (19), `param:ChangeZone.AttachedTo` (11) |
| **07. Triggers, Replacements & Delayed** | 291 | 219 | 150 | `replacement:Moved.ChangeZone` (31), `replacement:DamageDone.body:ReplaceEffect` (20), `trigger-param:SpellCast.ValidSA` (7), `replacement:Moved.PutCounter` (7) |
| **08. Costs, Mana, Flow & Other Statics** | 275 | 192 | 179 | `repeat:until.spliced-pass` (20), `static:ReduceCost:cond:Relative` (15), `static:keyword` (8), `static:AlternativeCost:other-spells` (8) |
| **09. Distinct Unimplemented APIs & Mechanics** | 93 | 42 | 59 | `api:ControlPlayer` (8), `counter:PutCounter.type` (7), `api:Intensify` (5), `api:GainOwnership` (4) |
| **10. Other Per-API Parameters** | 324 | 180 | 229 | `param:RepeatEach.RepeatCards:memory` (16), `param:DealDamage.DamageSource` (13), `param:Branch.BranchConditionSVar` (12), `param:Bookkeeping.NoteCards` (12) |
| **11. Unclassified** | 74 | 26 | 58 | `choosenumber:defined` (6), `choosenumber:unused` (6), `value:Clone.ChoiceZone` (5), `trigger-cost:Forage` (5) |

## 3. Rollup by Reason Family (`prefix:`) — Real Faces

| Rank | Family | Unique Faces Blocked | Faces Exclusively in Family | Distinct Rules | Top Sub-Reasons |
|--:|---|--:|--:|--:|---|
| 1 | `param:` | 616 | 394 | 437 | `param:ChangeZone.DefinedPlayer` (23), `param:RepeatEach.RepeatCards:memory` (16), `param:DealDamage.DamageSource` (13), `param:Branch.BranchConditionSVar` (12) |
| 2 | `replacement:` | 205 | 167 | 94 | `replacement:Moved.ChangeZone` (31), `replacement:DamageDone.body:ReplaceEffect` (20), `replacement:remembered` (12), `replacement:Moved.PutCounter` (7) |
| 3 | `static:` | 185 | 139 | 121 | `static:ReduceCost:cond:Relative` (15), `static:keyword` (8), `static:AlternativeCost:other-spells` (8), `static:AlternativeCost` (7) |
| 4 | `valid:` | 166 | 94 | 107 | `valid:Player` (31), `valid:You` (10), `valid:(none)` (10), `valid:cmcLEX` (4) |
| 5 | `zone:` | 117 | 50 | 40 | `zone:ChangeZone.Origin.Graveyard` (19), `zone:ChangeZoneAll.Origin.Graveyard` (19), `zone:ChangeZone.Origin.Exile` (19), `zone:Continuous.AffectedZone.Graveyard` (13) |
| 6 | `trigger-param:` | 96 | 45 | 61 | `trigger-param:Phase.Static` (12), `trigger-param:ChangesZone.Static` (8), `trigger-param:SpellCast.ValidSA` (7), `trigger-param:Phase.ValidPlayer` (6) |
| 7 | `defined:` | 91 | 46 | 79 | `defined:DealDamage.ChosenPlayer` (4), `defined:Collected` (3), `defined:ExiledWithSource` (3), `defined:LoseLife.Remembered-without-producer` (3) |
| 8 | `static-param:` | 79 | 21 | 49 | `static-param:Continuous.AddTrigger` (15), `static-param:Continuous.EffectZone` (10), `static-param:Continuous.AddStaticAbility` (8), `static-param:Continuous.RemoveAllAbilities` (5) |
| 9 | `repeat:` | 70 | 45 | 40 | `repeat:until.spliced-pass` (20), `repeat:RepeatEach.types` (4), `repeat:TwoPiles.ValidCards` (4), `repeat:check:zone-set` (3) |
| 10 | `trigger:` | 69 | 38 | 18 | `trigger:remembered` (38), `trigger:NewGame` (5), `trigger:ExcessDamage` (3), `trigger:Enlisted` (3) |
| 11 | `count:` | 68 | 51 | 53 | `count:ValidHand` (4), `count:Devoured` (4), `count:Tapped` (3), `count:PlayerCountPropertyYou` (2) |
| 12 | `condition:` | 42 | 16 | 21 | `condition:Remembered` (15), `condition:after-changezone` (5), `condition:after-destroy` (3), `condition:after-removecounter` (3) |
| 13 | `expr:` | 39 | 23 | 26 | `expr:DealDamage.NumDmg` (5), `expr:PutCounter.CounterNum` (3), `expr:Dig.DigNum` (3), `expr:ChangeZone.ChangeNum` (2) |
| 14 | `api:` | 36 | 15 | 18 | `api:ControlPlayer` (8), `api:Intensify` (5), `api:GainOwnership` (4), `api:BidLife` (3) |
| 15 | `granted:` | 30 | 0 | 35 | `granted:grant:Mana.cost` (2), `granted:valid:NotDefinedOriginalHost` (1), `granted:replacement:Untap.RemoveCounter` (1), `granted:svar-missing:ConvertedManaCost` (1) |
| 16 | `prompt:` | 26 | 22 | 10 | `prompt:after-changezone` (9), `prompt:after-token` (4), `prompt:after-sacrifice` (3), `prompt:after-discard` (3) |
| 17 | `trigger-valid:` | 26 | 16 | 25 | `trigger-valid:Card.cmcEQChosen` (2), `trigger-valid:ValidTarget.wasDealtExcessDamageThisTurn` (2), `trigger-valid:ValidSource.IsGoaded` (2), `trigger-valid:ValidSource.Ability.numTargets EQ1` (1) |
| 18 | `keyword:` | 25 | 16 | 21 | `keyword:Protection:Player.Opponent:each of your opponents` (2), `keyword:Enchant:Creature.inZoneGraveyard:creature card in a graveyard` (2), `keyword:Cumulative upkeep:1` (2), `keyword:Landwalk` (2) |
| 19 | `targets:` | 25 | 9 | 6 | `targets:none` (11), `targets:many` (5), `targets:ChangeZoneAll` (5), `targets:MoveCounter` (2) |
| 20 | `trigger-cost:` | 25 | 24 | 19 | `trigger-cost:Forage` (5), `trigger-cost:CollectEvidence<4>` (3), `trigger-cost:Mana<2 R\NumTimes>` (1), `trigger-cost:Sac<1/Card.TriggeredSources>` (1) |
| 21 | `branch:` | 17 | 8 | 12 | `branch:after-changezone` (3), `branch:after-genericchoice` (2), `branch:after-revealhand` (2), `branch:after-putcounter` (2) |
| 22 | `amount:` | 16 | 13 | 9 | `amount:after-dig` (5), `amount:UrzaAmount` (3), `amount:after-repeat` (2), `amount:after-surveil` (1) |
| 23 | `grants:` | 16 | 13 | 5 | `grants:staticAbilities` (8), `grants:Replacements` (4), `grants:staticAbilities.CantSacrifice` (2), `grants:staticAbilities.CantAttack` (1) |
| 24 | `unless:` | 16 | 11 | 16 | `unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self>` (1), `unless:payer:ChosenPlayer` (1), `unless:cost:CopyCost:count:ChosenSize` (1), `unless:cost:DefinedCost_Remembered_Minus2` (1) |
| 25 | `duration:` | 15 | 9 | 11 | `duration:Clone` (8), `duration:UntilUnattached` (5), `duration:UntilTargetedUntaps` (2), `duration:UntilYourNextEndStep` (1) |
| 26 | `token-param:` | 13 | 9 | 10 | `token-param:Token.ValidTgts` (4), `token-param:Token.AttachedTo` (2), `token-param:Token.RememberTokens` (2), `token-param:Token.TokenColors` (2) |
| 27 | `counter:` | 10 | 2 | 4 | `counter:PutCounter.type` (7), `counter:PutCounterAll.hone` (1), `counter:MoveCounter.type` (1), `counter:PutCounter.hone` (1) |
| 28 | `trigger-mana:` | 10 | 8 | 6 | `trigger-mana:unread` (5), `trigger-mana:param:ManaReflected.SubAbility` (2), `trigger-mana:effect` (2), `trigger-mana:param:Mana.RestrictValid` (1) |
| 29 | `choose:` | 9 | 0 | 5 | `choose:defined` (4), `choose:type-shape` (2), `choose:type-CreatureInTargetedDeck` (1), `choose:name-validcards` (1) |
| 30 | `choosenumber:` | 9 | 2 | 2 | `choosenumber:defined` (6), `choosenumber:unused` (6) |
| 31 | `selector:` | 9 | 5 | 7 | `selector:DirectlyAbove` (2), `selector:dealtDamageToOppThisTurn` (2), `selector:setARN` (1), `selector:ControlledBy TriggeredAttackingPlayer` (1) |
| 32 | `(bare)` | 8 | 1 | 10 | `unparsed` (1), `Card.baseLoyaltyEQX` (1), `Card.toughnessEQX` (1), `You` (1) |
| 33 | `attach:` | 5 | 3 | 3 | `attach:targets` (2), `attach:choices` (2), `attach:choices-parent-target` (1) |
| 34 | `produced:` | 5 | 2 | 4 | `produced:Special LastNotedType` (2), `produced:Special EachColoredManaSymbol_Milled` (1), `produced:Combo NotedColors` (1), `produced:Special EachColorAmong_ExiledWith` (1) |
| 35 | `value:` | 5 | 3 | 1 | `value:Clone.ChoiceZone` (5) |
| 36 | `choosecard:` | 4 | 0 | 3 | `choosecard:amount` (2), `choosecard:definedcards.RememberedLKI.ControlledBy ChosenPlayer` (1), `choosecard:zone.None` (1) |
| 37 | `dig:` | 4 | 3 | 1 | `dig:destination` (4) |
| 38 | `loseControl:` | 4 | 0 | 3 | `loseControl:StaticCommandCheck` (2), `loseControl:UntilSourceUnattached` (1), `loseControl:EndOfCombat` (1) |
| 39 | `mana-cost:` | 4 | 4 | 4 | `mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact>` (1), `mana-cost:Sac<X/Artifact>` (1), `mana-cost:Forage` (1), `mana-cost:X` (1) |
| 40 | `newController:` | 4 | 2 | 3 | `newController:Targeted` (2), `newController:Opponent` (1), `newController:Remembered` (1) |
| 41 | `choosedirection:` | 3 | 0 | 1 | `choosedirection:unused` (3) |
| 42 | `shape:` | 3 | 2 | 2 | `shape:noTarget` (2), `shape:exchangeTargetCount` (1) |
| 43 | `attribute:` | 2 | 0 | 1 | `attribute:Commander` (2) |
| 44 | `mana-produced:` | 2 | 1 | 2 | `mana-produced:Special EnchantedManaCost` (1), `mana-produced:Combo AnyDifferent` (1) |
| 45 | `CantBlock:` | 1 | 0 | 1 | `CantBlock:count:PlayerCountPropertyYou` (1) |
| 46 | `Emblem.cmcChosenEvenOdd:` | 1 | 0 | 1 | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` (1) |
| 47 | `Emblem:` | 1 | 0 | 1 | `Emblem:each mana value other than ChosenNumber` (1) |
| 48 | `cda:` | 1 | 1 | 1 | `cda:param.ExcludeZone` (1) |
| 49 | `choosesource:` | 1 | 1 | 1 | `choosesource:choices` (1) |
| 50 | `delayed:` | 1 | 1 | 1 | `delayed:RememberObjects.Remembered & ExiledCards` (1) |
| 51 | `gift:` | 1 | 1 | 1 | `gift:condition` (1) |
| 52 | `hand-size:` | 1 | 0 | 1 | `hand-size:amount.Y` (1) |
| 53 | `mode:` | 1 | 0 | 1 | `mode:missing` (1) |
| 54 | `source:` | 1 | 0 | 1 | `source:Clone` (1) |
| 55 | `type:` | 1 | 0 | 1 | `type:ChosenType2` (1) |

## 4. Cross-API Shared Parameter Rollup (`param:<API>.<Param>`)

Several top rows here are **diagnostic masking** (`script_support.cpp` / `link_condition.h` already handle the parameter generically and blame `param:<API>.*` instead of the failing `CountExpr` or `ValidSelector`), while others are **missing universal middleware** (`ActivationPhases$`, `PlayerTurn$`).

| Rank | Parameter | Real Faces | APIs | Classification | Sample APIs |
|--:|---|--:|--:|---|---|
| 1 | `ValidTgts` | 28 | 10 | Shared `TargetSpec` / multi-API targeting gap | ChooseNumber, ChoosePlayer, ChooseType, Effect, FlipCoin (+5) |
| 2 | `DefinedPlayer` | 26 | 4 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, ChangeZone, ChangeZoneAll, ManifestDread |
| 3 | `Chooser` | 20 | 5 | Per-API / Zone / Memory modifier | ChangeTargets, ChangeZone, Charm, CopyPermanent, GainControl |
| 4 | `DamageSource` | 20 | 2 | Per-API / Zone / Memory modifier | DamageAll, DealDamage |
| 5 | `AttachedTo` | 18 | 4 | Per-API / Zone / Memory modifier | ChangeZone, CopyPermanent, DigUntil, MakeCard |
| 6 | `RepeatCards:memory` | 16 | 1 | Per-API / Zone / Memory modifier | RepeatEach |
| 7 | `Choices` | 13 | 6 | Per-API / Zone / Memory modifier | Cloak, GainControl, Manifest, RemoveCounter, SetState (+1) |
| 8 | `BranchConditionSVar` | 12 | 1 | Per-API / Zone / Memory modifier | Branch |
| 9 | `NoteCards` | 12 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 10 | `NoteCardsFor` | 12 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 11 | `WithTotalCMC` | 12 | 3 | Per-API / Zone / Memory modifier | ChangeZone, Dig, Play |
| 12 | `Announce` | 11 | 8 | Per-API / Zone / Memory modifier | ChangeZone, DealDamage, Destroy, Dig, GainLife (+3) |
| 13 | `ClearNotedCardsFor` | 10 | 1 | Per-API / Zone / Memory modifier | Bookkeeping |
| 14 | `GainControl` | 10 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 15 | `Radiance` | 10 | 6 | Per-API / Zone / Memory modifier | DealDamage, Destroy, PreventDamage, Protection, Pump (+1) |
| 16 | `Defined` | 9 | 5 | Per-API / Zone / Memory modifier | Assimilate, ChangeZoneAll, Draft, ImmediateTrigger, RollDice |
| 17 | `RememberDrafted` | 9 | 1 | Per-API / Zone / Memory modifier | Draft |
| 18 | `Abilities` | 8 | 1 | Per-API / Zone / Memory modifier | Effect |
| 19 | `ChangeType` | 8 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 20 | `EffectOwner` | 8 | 1 | Per-API / Zone / Memory modifier | Effect |
| 21 | `StaticEffect` | 8 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 22 | `Attacking` | 7 | 3 | Per-API / Zone / Memory modifier | ChangeCombatants, ChangeZone, Dig |
| 23 | `LibraryPosition` | 7 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 24 | `RememberTokens` | 7 | 1 | Per-API / Zone / Memory modifier | CopyPermanent |
| 25 | `Shuffle` | 7 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 26 | `Activate` | 6 | 1 | Per-API / Zone / Memory modifier | AlterAttribute |
| 27 | `ChoiceZone` | 6 | 4 | Per-API / Zone / Memory modifier | Attach, ChangeZone, Manifest, RemoveCounter |
| 28 | `CopyForEachCanTarget` | 6 | 1 | Per-API / Zone / Memory modifier | CopySpellAbility |
| 29 | `DefinedCards` | 6 | 2 | Per-API / Zone / Memory modifier | ChooseCard, TwoPiles |
| 30 | `Secretly` | 6 | 2 | Per-API / Zone / Memory modifier | ChooseNumber, GenericChoice |
| 31 | `SubAbility` | 6 | 1 | Per-API / Zone / Memory modifier | Mana |
| 32 | `Valid` | 6 | 1 | Per-API / Zone / Memory modifier | Play |
| 33 | `AnyNumber` | 5 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 34 | `ChooseFromDefined` | 5 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 35 | `ClearRemembered` | 5 | 1 | Per-API / Zone / Memory modifier | RepeatEach |
| 36 | `CloneTarget` | 5 | 1 | Per-API / Zone / Memory modifier | Clone |
| 37 | `ConditionCheckSVar` | 5 | 5 | Masked `CountExpr` / `TriggerEvent` gap (`script_support.cpp`) | Animate, ChangeZone, GainLife, Mana, Pump |
| 38 | `ExileFaceDown` | 5 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 39 | `ImprintOnHost` | 5 | 1 | Per-API / Zone / Memory modifier | Effect |
| 40 | `Placer` | 5 | 1 | Per-API / Zone / Memory modifier | PutCounter |

## 4b. Structural Pattern Collapse ("Hidden Giants")

Raw token counts hide structural seams when `script_support.cpp` emits literal SVar names (`replacement:Moved.*`), card names (`valid:named*`), comparison operators (`valid:cmcEQX`), or per-API names (`Continuous.AddAbility.*`). Collapsing those families exposes single-seam wins:

| Rank | Collapsed Family | Real Faces | Sole-Family | Raw Tags | Max Single Raw | Top Raw Examples |
|--:|---|--:|--:|--:|--:|---|
| 1 | `replacement:Moved.<SVar>` | 59 | 47 | 15 | 31 | `replacement:Moved.ChangeZone` (31), `replacement:Moved.PutCounter` (7), `replacement:Moved.ChoosePlayer` (4) |
| 2 | `replacement:DamageDone.<SVar>` | 49 | 37 | 16 | 20 | `replacement:DamageDone.body:ReplaceEffect` (20), `replacement:DamageDone.body:ReplaceSplitDamage` (7), `replacement:DamageDone.body:ReplaceDamage` (6) |
| 3 | `cross-trigger-param:*.Static` | 34 | 4 | 11 | 12 | `trigger-param:Phase.Static` (12), `trigger-param:ChangesZone.Static` (8), `trigger-param:SpellCast.Static` (5) |
| 4 | `condition:after-*` | 33 | 12 | 18 | 5 | `condition:after-changezone` (5), `condition:after-destroy` (3), `condition:after-peekandreveal` (3) |
| 5 | `cross-api-param:*.ValidTgts` | 28 | 15 | 10 | 11 | `param:Effect.ValidTgts` (11), `param:RepeatEach.ValidTgts` (5), `param:ChoosePlayer.ValidTgts` (3) |
| 6 | `cross-api-param:*.RepeatPlayers` | 27 | 10 | 23 | 4 | `param:RepeatEach.RepeatPlayers:missing` (4), `param:RepeatEach.RepeatPlayers:Targeted` (3), `param:RepeatEach.RepeatPlayers:ImprintedOwner` (2) |
| 7 | `prompt:after-*` | 26 | 22 | 10 | 9 | `prompt:after-changezone` (9), `prompt:after-token` (4), `prompt:after-discard` (3) |

## 5. Still-Manual Partial Leftovers (`Still-Manual.md`)

- **Open Still-Manual items:** **516** across **215** areas (`~5,871` estimated faces on numeric rows + `285` `?` rows)

| Area | Open Rows | Summed Est. Faces |
|---|---:|---:|
| ChangeZone | 25 | 243 |
| Triggers | 24 | 194 |
| Replacements | 20 | 237 |
| Combat | 15 | 208 |
| Amount expressions | 13 | 160 |
| Attach | 12 | 131 |
| Selectors | 11 | 30 |
| Damage | 10 | 155 |
| Link conditions | 9 | 412 |
| Mana | 9 | 26 |
| Remembered | 9 | 73 |
| Trigger gates | 8 | 30 |
| Play | 7 | 1 |
| Targets | 7 | 222 |
| Pump | 6 | 175 |
| Continuous | 6 | 145 |
| Defined$ | 6 | 21 |
| Dig | 5 | 35 |
| MayPlay statics | 5 | 192 |
| Turn structure | 5 | 17 |

## 6. Keyword (`K:`) Parser Gaps & Unmodelled Keywords

## Keyword lines (`K:`)

18751 `K:` lines on 14633 faces; 7626 have a spec parser, 7371 of those parse completely. Informational: these never veto a face or count toward the automated totals.

| Lines | Parsed | Keyword | Parser reasons |
|---:|---:|---|---|
| 1269 | 1269 | `Enchant` |  |
| 656 | 655 | `Equip` | `keyword:Equip.selector` 1 |
| 603 | 590 | `etbCounter` | `keyword:etbCounter.count` 12, `keyword:etbCounter.type` 1 |
| 430 | 250 | `ETBReplacement` | `keyword:ETBReplacement.variant` 33, `keyword:ETBReplacement.etbchoose:player-param` 11, `keyword:ETBReplacement.counter` 9, `keyword:ETBReplacement.etbcopy:param:AddTriggers` 8 |
| 306 | 306 | `Cycling` |  |
| 241 | 239 | `Kicker` | `keyword:Kicker.cost:unknown:Forage` 1, `keyword:Kicker.cost:unknown:XMin1` 1 |
| 225 | 225 | `Ward` |  |
| 222 | 221 | `Protection` | `keyword:Protection.selector` 1 |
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
| 52 | 52 | `Echo` |  |
| 52 | 52 | `Partner with` |  |
| 47 | 47 | `Disguise` |  |
| 46 | 46 | `Start your engines` |  |
| 46 | 0 | `You may choose not to untap CARDNAME during your untap step.` | `keyword:You may choose not to untap CARDNAME during your untap step..manual` 46 |
| 45 | 45 | `Ninjutsu` |  |
| 44 | 44 | `Toxic` |  |
| 42 | 42 | `Cascade` |  |
| 40 | 40 | `Buyback` |  |
| 37 | 37 | `Bushido` |  |
| 37 | 37 | `Storm` |  |
| 36 | 36 | `Evoke` |  |
| 35 | 35 | `Exalted` |  |
| 35 | 35 | `Rebound` |  |
| 33 | 32 | `Escape` | `keyword:Escape.escape:exileAmount` 1 |
| 33 | 33 | `Plot` |  |
| 32 | 32 | `Saddle` |  |
| 31 | 31 | `Megamorph` |  |
| 30 | 30 | `Ascend` |  |
| 30 | 30 | `Flanking` |  |
| 30 | 25 | `Splice` | `keyword:Splice.splice:cost:ExileFromGrave` 1, `keyword:Splice.splice:cost:GainLife` 1, `keyword:Splice.splice:cost:Return` 1, `keyword:Splice.splice:cost:Sac` 1 |
| 28 | 15 | `Backup` | `keyword:Backup.grant` 11, `keyword:Backup.grants:staticAbilities.CombatDamageToughness` 1, `keyword:Backup.trigger:remembered` 1 |
| 28 | 20 | `Overload` | `keyword:Overload.api:Animate` 4, `keyword:Overload.api:CopyPermanent` 1, `keyword:Overload.api:Counter` 1, `keyword:Overload.api:Discard` 1 |
| 27 | 27 | `Aftermath` |  |
| 27 | 27 | `Sneak` |  |
| 27 | 27 | `Soulshift` |  |
| 26 | 26 | `Firebending` |  |
| 26 | 26 | `Level up` |  |
| 25 | 25 | `Exploit` |  |
| 25 | 25 | `Soulbond` |  |
| 24 | 22 | `Craft` | `keyword:Craft.material:none` 1, `keyword:Craft.selector:Permanent.Other+withSharedCardType` 1 |
| 24 | 23 | `Devour` | `keyword:Devour.count` 1 |
| 24 | 24 | `Modular` |  |
| 24 | 24 | `Myriad` |  |
| 24 | 24 | `Persist` |  |
| 23 | 23 | `Bloodthirst` |  |
| 23 | 23 | `Evolve` |  |
| 22 | 22 | `Bargain` |  |
| 22 | 22 | `Split second` |  |
| 22 | 22 | `Undying` |  |
| 21 | 20 | `Reconfigure` | `keyword:Reconfigure.cost` 1 |
| 21 | 21 | `Spree` |  |
| 21 | 21 | `Vanishing` |  |
| 19 | 0 | `Extort` | `keyword:Extort.aflifelost` 19 |
| 19 | 19 | `Job select` |  |
| 19 | 19 | `Living Weapon` |  |
| 19 | 19 | `Mentor` |  |
| 19 | 19 | `Multikicker` |  |
| 18 | 18 | `Fading` |  |
| 18 | 18 | `Retrace` |  |
| 17 | 17 | `Miracle` |  |
| 17 | 17 | `Teamwork` |  |
| 16 | 0 | `Assist` | `keyword:Assist.payment` 16 |
| 16 | 16 | `CARDNAME must be blocked if able.` |  |
| 16 | 16 | `Fabricate` |  |
| 16 | 16 | `Hideaway` |  |
| 16 | 15 | `Mayhem` | `keyword:Mayhem.field:cost` 1 |
| 15 | 15 | `Awaken` |  |
| 15 | 15 | `Enlist` |  |
| 15 | 15 | `For Mirrodin` |  |
| 15 | 15 | `Mobilize` |  |
| 15 | 15 | `Rampage` |  |
| 15 | 15 | `Sunburst` |  |
| 15 | 15 | `Umbra armor` |  |
| 14 | 14 | `Annihilator` |  |
| 14 | 14 | `Battle cry` |  |
| 14 | 14 | `Dredge` |  |
| 14 | 14 | `Transmute` |  |
| 14 | 14 | `Unleash` |  |
| 13 | 13 | `Graft` |  |
| 13 | 13 | `Jump-start` |  |
| 13 | 13 | `Melee` |  |
| 13 | 13 | `Riot` |  |
| 12 | 12 | `Champion` |  |
| 12 | 12 | `Harmonize` |  |
| 12 | 12 | `Outlast` |  |
| 12 | 12 | `Ravenous` |  |
| 12 | 12 | `Training` |  |
| 11 | 11 | `Afterlife` |  |
| 11 | 11 | `All creatures able to block CARDNAME do so.` |  |
| 11 | 11 | `Reinforce` |  |
| 11 | 11 | `Surge` |  |
| 11 | 11 | `Tribute` |  |
| 10 | 10 | `Afflict` |  |
| 10 | 0 | `Companion` | `keyword:Companion.specialaction` 10 |
| 10 | 10 | `Increment` |  |
| 10 | 10 | `Prowl` |  |
| 9 | 9 | `Amplify` |  |
| 9 | 9 | `Dethrone` |  |
| 9 | 9 | `Ingest` |  |
| 8 | 8 | `Provoke` |  |
| 7 | 6 | `Recover` | `keyword:Recover.cost` 1 |
| 7 | 7 | `Tiered` |  |
| 6 | 6 | `CARDNAME can't attack alone.` |  |
| 6 | 6 | `CARDNAME can't attack or block alone.` |  |
| 5 | 5 | `Prevent all damage that would be dealt to CARDNAME.` |  |
| 5 | 5 | `Undaunted` |  |
| 3 | 3 | `Gravestorm` |  |
| 3 | 3 | `Prevent all combat damage that would be dealt to CARDNAME.` |  |
| 2 | 2 | `CARDNAME can't attack or block.` |  |
| 2 | 2 | `Fortify` |  |
| 2 | 2 | `MustBeBlockedByAll` |  |
| 1 | 1 | `CARDNAME can only attack alone.` |  |
| 1 | 1 | `CARDNAME can't attack unless a black or green creature also attacks.` |  |
| 1 | 1 | `CARDNAME can't attack unless a creature with greater power also attacks.` |  |
| 1 | 1 | `CARDNAME can't attack unless at least two other creatures attack.` |  |
| 1 | 1 | `CARDNAME can't block alone.` |  |
| 1 | 1 | `CARDNAME can't block unless a creature with greater power also blocks.` |  |
| 1 | 1 | `CARDNAME can't block unless at least two other creatures block.` |  |
| 1 | 1 | `Decayed` |  |
| 1 | 1 | `Prevent all combat damage that would be dealt to and dealt by CARDNAME.` |  |
| 1 | 1 | `Transfigure` |  |

11033 further `K:` lines (110 keyword names) have no spec parser yet.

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
| 48 | `StickerSheet` |
| 45 | `Infect` |
| 44 | `AlternateAdditionalCost` |
| 43 | `Bestow` |
| 40 | `Fear` |
| 39 | `Shadow` |
| 37 | `Shroud` |
| 37 | `Warp` |

## 7. Shelved / Non-Commander Breakdown (Excluded from Priority Rankings)

Total shelved faces: **`703`** (Alchemy, Planechase, Archenemy, Un-sets, Ante, Bookkeeping).

| Faces | Shelved Reason |
|---:|---|
| 158 | `trigger:ChaosEnsues` |
| 126 | `duration:Perpetual` |
| 84 | `trigger:SetInMotion` |
| 69 | `makecard:name` |
| 58 | `trigger:PlaneswalkedTo` |
| 45 | `trigger:CrankContraption` |
| 42 | `trigger:Specializes` |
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
| 2 | `valid:ValidTgts.stickeredWith Name` |
| 2 | `zone:ChangeZone.Destination.Ante` |
| 2 | `trigger-param:RolledDie.RolledToVisitAttractions` |
| 2 | `trigger:VisitAttraction` |
| 2 | `api:LosePerpetual` |
| 2 | `param:MakeCard.SpellbookAmount` |
| 1 | `valid:$StickerPower` |
| 1 | `valid:$StickerToughness` |
| 1 | `trigger:Abandoned` |
| 1 | `static-param:Continuous.GainsStickerAbilitiesOf` |

## 8. All Remaining Real Blocking Rules >= 5 Faces (103 of 1416 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 38 | 10 | 02. Context: Remembered / LKI / Triggered | `trigger:remembered` |
| 31 | 12 | 04. Subjects, Selectors & Targets | `valid:Player` |
| 31 | 24 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChangeZone` |
| 23 | 6 | 04. Subjects, Selectors & Targets | `param:ChangeZone.DefinedPlayer` |
| 20 | 15 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:ReplaceEffect` |
| 20 | 14 | 08. Costs, Mana, Flow & Other Statics | `repeat:until.spliced-pass` |
| 19 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Graveyard` |
| 19 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Graveyard` |
| 19 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Exile` |
| 16 | 10 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatCards:memory` |
| 15 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddTrigger` |
| 15 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:Relative` |
| 15 | 2 | 01. Condition & Activation Timing Gates | `condition:Remembered` |
| 13 | 11 | 10. Other Per-API Parameters | `param:DealDamage.DamageSource` |
| 13 | 1 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Graveyard` |
| 12 | 6 | 10. Other Per-API Parameters | `param:Branch.BranchConditionSVar` |
| 12 | 2 | 02. Context: Remembered / LKI / Triggered | `replacement:remembered` |
| 12 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteCards` |
| 12 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteCardsFor` |
| 12 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.Static` |
| 11 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Chooser` |
| 11 | 7 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedTo` |
| 11 | 7 | 04. Subjects, Selectors & Targets | `param:Effect.ValidTgts` |
| 11 | 1 | 04. Subjects, Selectors & Targets | `targets:none` |
| 10 | 3 | 04. Subjects, Selectors & Targets | `valid:You` |
| 10 | 0 | 04. Subjects, Selectors & Targets | `valid:(none)` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.ClearNotedCardsFor` |
| 10 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Library` |
| 10 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.EffectZone` |
| 9 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Draft.RememberDrafted` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Battlefield` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Hand` |
| 9 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.GainControl` |
| 9 | 8 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezone` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Hand` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:Clone` |
| 8 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Static` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddStaticAbility` |
| 8 | 6 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities` |
| 8 | 4 | 10. Other Per-API Parameters | `param:Effect.EffectOwner` |
| 8 | 3 | 10. Other Per-API Parameters | `param:Effect.Abilities` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChangeType` |
| 8 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlPlayer` |
| 8 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword` |
| 8 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:other-spells` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Command` |
| 7 | 5 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.RememberTokens` |
| 7 | 6 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost` |
| 7 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidSA` |
| 7 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounter.type` |
| 7 | 7 | 10. Other Per-API Parameters | `param:DamageAll.DamageSource` |
| 7 | 5 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.StaticEffect` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Exile` |
| 7 | 5 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PutCounter` |
| 7 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:ReplaceSplitDamage` |
| 7 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone` |
| 7 | 4 | 03. Continuous, Layers, Durations & Grants | `static:mode.Continuous` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Stack` |
| 6 | 4 | 10. Other Per-API Parameters | `param:AlterAttribute.Activate` |
| 6 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.CopyForEachCanTarget` |
| 6 | 1 | 04. Subjects, Selectors & Targets | `param:Play.Valid` |
| 6 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:ReplaceDamage` |
| 6 | 5 | 08. Costs, Mana, Flow & Other Statics | `param:Mana.SubAbility` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidPlayer` |
| 6 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Shuffle` |
| 6 | 6 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.ReplaceToken` |
| 6 | 2 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidTarget` |
| 6 | 0 | 11. Unclassified | `choosenumber:defined` |
| 6 | 2 | 11. Unclassified | `choosenumber:unused` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `static:remembered` |
| 5 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.Static` |
| 5 | 2 | 10. Other Per-API Parameters | `param:PutCounter.Placer` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `targets:many` |
| 5 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachedTo` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilUnattached` |
| 5 | 3 | 11. Unclassified | `value:Clone.ChoiceZone` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Draw.RememberDrawn` |
| 5 | 5 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedCards` |
| 5 | 4 | 01. Condition & Activation Timing Gates | `condition:after-changezone` |
| 5 | 1 | 10. Other Per-API Parameters | `param:Clone.CloneTarget` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `trigger-mana:unread` |
| 5 | 4 | 11. Unclassified | `trigger-cost:Forage` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `expr:DealDamage.NumDmg` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ExileFaceDown` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.(none)` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCounters` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPosition` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:Intensify` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRemembered` |
| 5 | 5 | 05. Expressions, Counts & Amounts | `amount:after-dig` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSA` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Library` |
| 5 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:MayPlaySource` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger:NewGame` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveAllAbilities` |
| 5 | 4 | 04. Subjects, Selectors & Targets | `targets:ChangeZoneAll` |
| 5 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Secretly` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintOnHost` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Draw` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `param:RepeatEach.ValidTgts` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnyNumber` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCMC` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChooseFromDefined` |

## 9. Long Tail: Real Blocking Rules Affecting 1–4 Faces (1313 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:cmcLEX` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChoosePlayer` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:PreventDamage.PreventionSubAbility` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.ShieldEffectTarget` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:destination` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:Opponent` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `param:Assimilate.Defined` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:RepeatEach.types` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Choices-with-subject` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ValidCards` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddReplacementEffect` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenPlayer` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GainOwnership` |
| 4 | 4 | 02. Context: Remembered / LKI / Triggered | `trigger-param:ChangesZone.CheckOnTriggeredCard` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:imprinted` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-cost-only` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Sideboard` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:defined` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Hand` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.nothing-remembered` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OptionalDecider` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ActivateAbilityAsIfHaste` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `count:ValidHand` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCardTypes` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetName` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Library` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `token-param:Token.ValidTgts` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Sideboard` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:grant` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.dealtDamageToYouThisTurn` |
| 4 | 4 | 03. Continuous, Layers, Durations & Grants | `grants:Replacements` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ReplaceMana` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetPower` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetToughness` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Pump.Radiance` |
| 4 | 0 | 10. Other Per-API Parameters | `param:GainControl.Choices` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithTotalCMC` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-token` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:missing` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Seek.ImprintFound` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:Devoured` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:CopyPermanent.Choices` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Battlefield` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Phases.PhaseInOrOut` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnPhasedIn` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidMode` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidSpellAbility` |
| 3 | 1 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedPiles` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamage` |
| 3 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.nested` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `branch:after-changezone` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.RandomKeyword` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:flash-cost-only` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Collected` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithTotalCMC` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static:count` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.TriggeredCounterMap` |
| 3 | 2 | 03. Continuous, Layers, Durations & Grants | `param:Pump.PumpZone` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `condition:after-destroy` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OptionalPrompt` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:IsGoaded` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalOptionalVote` |
| 3 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.ChooseOnlyOne` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Enlisted` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Mana` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:ChoosePlayer.ValidTgts` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:Activations` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Announce` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Untap` |
| 3 | 3 | 10. Other Per-API Parameters | `param:DealDamage.Radiance` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:valid-sa` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Prevent` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.All` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Exactly` |
| 3 | 3 | 10. Other Per-API Parameters | `param:PutCounter.CounterNumPerDefined` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `condition:after-removecounter` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Discard` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:X` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackIfHaste` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCopied` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantPlayLand` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SameNameAsEach` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ExiledWithSource` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustTarget` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.CardChoices` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.PlayerChoices` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `expr:PutCounter.CounterNum` |
| 3 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility` |
| 3 | 3 | 10. Other Per-API Parameters | `param:RollDice.Modifier` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `zone:ChangeZone.ChangeNum` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `param:TwoPiles.ValidTgts` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentNames` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `param:Mana.ActivationZone` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestAltSVar` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidSource` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Vote` |
| 3 | 3 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.RemoveConditionSVar` |
| 3 | 3 | 11. Unclassified | `trigger-cost:CollectEvidence<4>` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Exile` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Command` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Charm.Chooser` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionDefined` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.remembers` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:zone-set` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.ValidCause` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCreatureTypes` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:BidLife` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Remembered-without-producer` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Tapped` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `repeat:Remembered.stale` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:GainControl.Chooser` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-sacrifice` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Highest` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `expr:Dig.DigNum` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMax` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMin` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTargeted` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeCombatants.Remembered` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.expr` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `param:ChangeZone.ChangeNum` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.Controller` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SeekAll` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeCombatants.Attacking` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.StoreSVar` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.Remembered-without-producer` |
| 3 | 0 | 11. Unclassified | `choosedirection:unused` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GameLoss` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `condition:after-peekandreveal` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Phases.WontPhaseInNormal` |
| 3 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Targeted` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:You` |
| 3 | 3 | 10. Other Per-API Parameters | `param:TapAll.TapperController` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-discard` |
| 3 | 3 | 10. Other Per-API Parameters | `param:ReduceCost` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.Condition` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDown` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `amount:UrzaAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidDestination` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.TriggeredOwnAbility` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.Opponent:each of your opponents` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:MostProminentCreatureTypeInLibrary` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `targets:MoveCounter` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedOwner` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.nested-condition` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.SetChosenPlayer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesPlotted` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.Choices` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature.inZoneGraveyard:creature card in a graveyard` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceType` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidActivatingPlayer` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attach:targets` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.Targeted` |
| 2 | 2 | 10. Other Per-API Parameters | `param:RepeatEach.NextTurnForEachPlayer` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-shape` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `param:LoseLife.NumCards` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.ReplaceEffect` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.remembers-player` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseType` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:ManaReflected.SubAbility` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CanTargetOtherCondition` |
| 2 | 0 | 11. Unclassified | `granted:grant:Mana.cost` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:PlayerCountPropertyYou` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.after-effect` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveArtifactTypes` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `replacement:Draw.Reveal` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Discard.Player.NotedForDiscard` |
| 2 | 2 | 10. Other Per-API Parameters | `param:PutCounter.RemovePhase` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTargetedUntaps` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Draft.Defined` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedLKI` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:1` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-draw` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChoiceZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.ExcludeChosen` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:AffectedX` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.LibraryPosition` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Library` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Command` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.ThisTargetedPlayer` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:YouFaceDilemmaThisTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ThisDefinedAndTgts` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GameDrawn` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.AttachedTo` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Commander` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `condition:after-dealdamage` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:FlipOntoBattlefield` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.ValidCause` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.AmountFromVotes` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VotePlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.Choices` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddKeyword` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Destroyed.ValidCauser` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidZone` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-putcounter` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.Sacrifice` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:Effect.AtEOT` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.ChangeNum` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `selector:DirectlyAbove` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Clone.CloneTarget` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.WithTotalPower` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedController` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Clone` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Unimprint` |
| 2 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.AddStaticAbilities` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-genericchoice` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Library` |
| 2 | 2 | 10. Other Per-API Parameters | `param:EndOfTurn.ConditionActivationLimit` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Targeted` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-storesvar` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ActivateAbility` |
| 2 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.EachExistingCounter` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ManaConversion` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.isCastFaceDown` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `selector:dealtDamageToOppThisTurn` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.PeekAndReveal` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:Pump.You` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Effect` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:GainLife.LifeAmount` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Foretold` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ExiledByYou` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Announce` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.(none)` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ImprintCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedRandomly` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:amount` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Random` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:optional-pass:FlipCoin` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:IncreaseCost` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:cond:Relative` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.LosesGame` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-choosecard` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:Token.RememberTokens` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Effect.RememberObjects` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:TopOfLibrary` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `count:ValidLibrary` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:DelayedTrigger.RememberObjects` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.StrictAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberNumber` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.Static` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceReveal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DefinedExiler` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Counter.DestroyPermanent` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.RandomOrder` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberLKI` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:set-shape` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Attacking` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:grant:static-param:Continuous.AddTrigger` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `amount:after-repeat` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberObjects` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedPlayer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeCast` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Prevent all combat damage that would be dealt by CARDNAME.` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Special LastNotedType` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberCostMana` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.IsRemembered-without-producer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Discard` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ForgetObjects` |
| 2 | 0 | 10. Other Per-API Parameters | `param:GainControlVariant.ChangeController` |
| 2 | 0 | 10. Other Per-API Parameters | `param:GainControlVariant.AllValid` |
| 2 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.DefinedTarget` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEQX` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AnySupportedCard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomCopied` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.source` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantSacrifice` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBTrigger` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `shape:noTarget` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.expr` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-draft` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:ValidTgts.ControlledBy DelayTriggerRemembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.ParentTarget` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.NumCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.Choices` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.ChoiceZone` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.UpcomingTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Battlefield` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Draw` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CombatDamageNegatePower` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Library` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesLimitPerTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShuffleChangedPile` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRememberedBeforeLoop` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.ReplaceCounter` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Attached.Static` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CountersRemain` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:EACH Creature & Land` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredCrew` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.Static` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.IsPresent` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Pump.SharedKeywordsZone` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Draw.NumCards` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack:param:CantAttack.DefenderNotNearestToYouInChosenDirection` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-revealhand` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQChosen` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:CopyPermanent.WithCountersAmount` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.StaticCommandCheckSVar` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.StaticCommandSVarCompare` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:StaticCommandCheck` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:effect` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.wasDealtExcessDamageThisTurn` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.AllCards` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.Flipper` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Clone.CloneZone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:NameCard.ValidTgts` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Exile` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidSA` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-putcounter` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeTargets.Chooser` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Shuffled.ShuffleFromEffect` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.IsGoaded` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Animate.RememberObjects` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:AddTurn.NumTurns` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:LosesGame.ValidPlayer` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `newController:Targeted` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:SpellTargeted` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Draft.DraftNum` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Evolved` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenColors` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenTypes` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Mana.Amount` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:ManaRestriction` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Phases` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantGainLife` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:PlayerMustAttack` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `static:MayLookAt:maylookat:selector.Card.RememberedPlayerOwn` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.WithDifferentPowers` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ValidSupportedCopy` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.TgtPrompt` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:combat` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:CastSA` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.NotedForStargate` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Player.NotedForStargate` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.Choices` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Draw.Upto` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownSetType` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Attacking` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumAtt` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumDef` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Convoked` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Dalek` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ImmediateTrigger.Defined` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Emerged` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Crewed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Mentored` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:MultiplyCounter.You` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameAetherSearcher` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Hand` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTurnEntered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Teamwork` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.numTargets EQ1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeSuspected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.RandomKWNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AladdinDraw` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack:defender:Player.CardOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.Controller` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceZone` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantChangeDayTime` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:CantBeCast.cmcGT` |
| 1 | 0 | 11. Unclassified | `granted:valid:NotDefinedOriginalHost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.FromDraftNotes` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.FromDraftNotes` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setHML` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:enlistedThisCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterMapValues` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Dig.StaticEffect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantAttack:defender:Player.!IsRemembered` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AnimateAll.CantHaveKeyword` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForWar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForPeace` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ExchangeControl.Optional` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChangeText.ForbiddenNewTypes` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Spells and abilities you control can't cause you to search your library.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:PayLife.ChangeZoneAll` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Tap` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.BorderColorSilver` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-CreatureInTargetedDeck` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseType.ValidTgts` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.RelativeTarget` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices-parent-target` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ElementalBend` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.OnlyNewKind` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.Opponent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Cascade.ChangeZone` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromGame` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.YourTeam` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.ChosenType-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.with-ValidTgts` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:ImprintedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.RememberedLKI.ControlledBy ChosenPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.DefinedCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerLTY` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPayingMana` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CrewedBySourceThisTurn` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Creature.NotedType` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedByTarget` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Read ahead` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.ControlledBy NextOpponentToYourLeft` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Protection.Radiance` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:ReduceCost` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Collected` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `amount:after-surveil` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `expr:StoreSVar.Triggered` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Untap.RemoveCounter` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CanAdapt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.after-effect` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Counters` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 R\NumTimes>` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveNonManaAbilities` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.RemoveArtifactTypes` |
| 1 | 0 | 11. Unclassified | `granted:svar-missing:ConvertedManaCost` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterPlayerAddedAll.ValidObjectToSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.ValidStack SpellAbility` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:ChangeZoneAll.ChangeNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileFromLibInstead` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.NamedCard+OwnedBy Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorBlack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorSilver` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorWhite` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Token.IsPresent` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVote` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.SacValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclaredOneTarget.AttackedTarget` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.AltChoiceForEach` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.ChoiceOptional` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-genericchoice` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.CountSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Animate.ConditionCheckSVar` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:CounterRemovedOnce.Static` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ManaAdded.ValidSA` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChangeZoneAll.LibraryPosition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Revealed` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.ForColor` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseCard.ControlAndNot` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DeclareBlocker.Camouflage` |
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.ChoiceZone` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidSideboard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:CaseSolved` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NoRegenValid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dig` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseCard.EachDifferentPower` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:AffectedX` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSameStoredRolls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.RerollResults` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.StoreResults` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DistinctUnlockedDoors` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.AddStaticAbilities` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Command` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageSourceInstead` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RollDice.RememberHighestPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RollDice.Defined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Special EachColoredManaSymbol_Milled` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:FacesDilemma.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Notify` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseNumber.ValidTgts` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Token.CheckSVar` |
| 1 | 1 | 11. Unclassified | `unparsed` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionCheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:setARN` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:setARN` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:setARN` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:PutCounter.Monstrosity` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:AdvanceCrank` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.AddReplacementEffect` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Destroyed.Static` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `static:MustAttack:param:MustAttack.ValidPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:MakeCard.Amount` |
| 1 | 0 | 11. Unclassified | `granted:selector:Communicator` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageCreature` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from NotCommanderColorID` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnEachOther` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.ChangeValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Forage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy RememberedController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberAmount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CastSA>Collected` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWithAll Tapped` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UniqueType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomType` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeControlVariant` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CardBasePower` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Attach` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NameNotEnchantingEnchantedPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:activator:Player.EnchantedBy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.powerLEX` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.GainControl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownToughness` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownSetType` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownPower` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.UnlessColor` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OptionalDecider` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:optional-no-pause` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.YouOwn+Dragon` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeZone` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-makecard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.ChosenCardController` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberObjects` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChangeZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:ChangeZone.TriggeredNewCardLKICopy` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Investigate.RememberedController` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:PayLife<1>:Pay 1 life.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.CombatDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForDiversion` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:PlayerCountOpponents` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Animate.Cost` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You assign combat damage of each creature attacking you.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageControllerInstead` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter.ReplaceEffect` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:optional-pass:RollDice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mill.ShowMilledCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesAllCardTypesWithOther Remembered` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Card.TriggeredSources>` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.Battlefield` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckSVar` |
| 1 | 0 | 11. Unclassified | `granted:trigger-cost:Sac<1/Artifact.NotDefinedOriginalHost/another artifact>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Phases.AllValid` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.OriginalHost.inZoneBattlefield` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextEndStep` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.Opponent.wasDealtDamageThisGameBy Self` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Plotting` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.AddsKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Branch.nested` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:UntapAdjust:Permanent:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:Player.Opponent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Phase.CheckDefinedPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfReach` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DrainMana.DrainMana` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Animate` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlaySnowIgnoreColor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockingSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedBySource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.RemoveCounter` |
| 1 | 0 | 11. Unclassified | `granted:static:Panharmonicon` |
| 1 | 0 | 11. Unclassified | `granted:static:Panharmonicon:mode:RoomEntered` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.AddKeyword` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounterAll.hone` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMax` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from cardColors` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinMod` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.NoRepetition` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Special EnchantedManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Scry.Draw` |
| 1 | 0 | 11. Unclassified | `granted:static:CantAttack:defender:Player.CardOwner` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantAttack` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TypeList` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:PreventDamage.target` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.AlterAttribute` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from colorsYouCtrl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `granted:param:ChangeZone.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.SetState` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:selector.Card.YouOwn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:ChosenPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SurveilNum` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:cmcLTX` |
| 1 | 0 | 11. Unclassified | `granted:param:Counter.ConditionWouldDestroy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Counter` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:UntilSourceUnattached` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attached.TargetRelativeToSource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersPlacer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.UseOriginalHost` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ForetoldCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CanBeSacrificedBy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:WitherDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Convoked` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.DefinedLandwalk` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeTextBox` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.SpecifyCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canReceiveCounters P1P1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canBeTurnedFaceUp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.UnmatchedAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.MatchedAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:!ControlledBy TriggeredSpellAbilityTargetsOrController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:surveilledThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `repeat:Fight.Defined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.IncludeSpellsOnStack` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:ChooseCard.Amount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRememberedController` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.EffectZone.All` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerCountMax` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase.GainLife` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.ControlledBy ChoosingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedType` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PlotZone` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CopyCost:count:ChosenSize` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:CanBeTargetedByTriggeredSpellAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targets:TapAll` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:Opponent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Opponent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DivideEvenly` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.Spell` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedObjects` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.hadToAttackThisCombat` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:GainLife.ConditionCheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedOrController` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Prevent` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedCost_Remembered_Minus2` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.TokenBlocking` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.AttachedTo` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.powerEQX` |
| 1 | 0 | 11. Unclassified | `Card.baseLoyaltyEQX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQX` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:several-picks` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:optional-pass:GenericChoice` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExiledMoveToGrave<1/Card.ExiledWithSource/card exiled with CARDNAME>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.TargetedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.WhileKeyword` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseCard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Untap.RemoveCounter` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MustAttack:defender:Opponent.lifeEQX` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:optional-pass:StoreSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptionalDecider` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DraftNotesHighest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SwitchBlock.RemoveFromCombat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockingTargeted` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:MaxDistinctOnStack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DelayedTrigger.ValidCard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ColorlessDamageSource` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ExchangeControl.CantFizzle` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `shape:exchangeTargetCount` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Shuffle` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Incubator.token+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ChosenPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Activated.Creature+Other+namedGoblin Artisans` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberResult` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.FlippedTails` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.Flipper` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:RollDice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Lowest` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChooseNumber.ChooseNumberSubAbility` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.TargetsAtRandom` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-condition` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Token.TokenAmount` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.CantCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setATQ` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ChosenCard$TotalValue Toxic` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.HasCardsInCommand_Effect.namedDamaged by Gollum; Obsessed Stalker_GE1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Unique` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-rearrangetopoflibrary` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChangeLater` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DigMultiple.ImprintRest` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.DestAltSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.nothing-remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Valid Creature.Horror+YouCtrl` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `cda:param.ExcludeZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.CounterPutCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttach:param:CantAttach.ValidCardToTarget` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter.ChangeZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Fight.ReplaceDyingExiledWith` |
| 1 | 0 | 11. Unclassified | `Emblem:each mana value other than ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcNEChosenNumber` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextUpkeep` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Panharmonicon:mode:RoomEntered` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `static:Panharmonicon` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:expr:DealDamage.NumDmg` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AnimateAll.Zone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$AttachedTo Aura` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.ValidNewFace` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.RevealFirst` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1\NumTimes>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack` |
| 1 | 0 | 11. Unclassified | `CantBlock:count:PlayerCountPropertyYou` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.TapCreaturesForMana` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:grant:granted:trigger-valid:ValidTarget.Player.OriginalHostRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Caster & Valid Permanent.OppCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:HasDevoured` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Artifact.ControlledBy TriggeredTarget` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-repeat` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainControl<1/Land.YouDontCtrl/land you don't control>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Player.wasDealtDamageThisTurnBySource GE10` |
| 1 | 0 | 11. Unclassified | `granted:static:AlternativeCost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:X` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.DestinationChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Cleanup.ForgetDefined` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.TokenRemembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attacking Player` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:MakeCard.AdditionalActivationZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DealDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Draw<X/You>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TwoPiles.KeepRemembered` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:toughnessGTZ` |
| 1 | 0 | 11. Unclassified | `granted:count:YourExtraTurns` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedSACost_TriggeredSpellAbility` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollPlanarDice.ReplaceEffect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:Remembered` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternativeDecider` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestinationAlternative` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CastFaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceIlluMask` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveLandTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `type:ChosenType2` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTransform` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.ValidCause` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToCause` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.Allies` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.NumCards.after-iteration` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForDiscard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.TriggeredAttacker` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.DoesntHaveThisAbility` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<X>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTargetedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.CounterType` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Effect.AddSVar` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:.Chosen` |
| 1 | 0 | 11. Unclassified | `You` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Unlock` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 W\NumTimes>` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:after-twopiles` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQX` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.CounterTypePerDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.attackedBySourceThisCombat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.Player.NotedForHighest` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.SetLoyalty` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBecomeMonarch` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith MovedToGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Exiled` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.ExiledCards.withoutSuspend` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomNum` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ChoiceNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.GenericChoice` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OppProtect` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-makecard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Destroy.TargetsWithDefinedController` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RestartGame` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:FlipCoin<1>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywordsZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedRestrictions` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.turnedFaceUpThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedAndYou` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantVenture` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.ValidAfterStack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Scry.ReplaceEffect` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:XAlternative` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Card.Legendary+YouOwn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:ChoosePlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.CopyFromChosenName` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-validcards` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:Clone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.LoseLifeMap` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.AttachedBy Sacrificed` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `gift:condition` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.CalcKeywordN` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CalcKeywordN` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:SacrificedPermanentsTypes` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinDoubler` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.AttachedBy Returned` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnValid` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ReturnAbility` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExileAnyGrave<1/Card.TriggeredNewCard> CollectEvidence<4>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.DividedUpTo` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.DefinedPlayer` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcChosenEvenOdd` |
| 1 | 0 | 11. Unclassified | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.NoRedirection` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Connive.Draw` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Radiance` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.IgnoreEffectCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.IgnoreEffectCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Connive.Convoked` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-namecard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LoseLife` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.cost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.SourceFirstSpell` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:doesNotShareNameWith Aura.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Max` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcLEX` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcLEX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredTarget$LifeLostThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromMatch` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:spell-reader` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.PumpKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draft.TriggerZones` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.PumpDuration` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-mill` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.RaiseCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Choices.Player.withLowestLife` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Clone` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:XGrave` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Bookkeeping.NoteNumber` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CrewSize` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-effect` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealToAll` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ZoneRegardless` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedForMaelstromArchangelAvatar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ChosenCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.None` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-bidlife` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamageAll` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayersTargets` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.Activator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.RememberedFirst` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantDraw:zone:Command` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Announce` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.Announce` |
| 1 | 0 | 11. Unclassified | `granted:param:RemoveCounter.ChoiceZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Exiled.WhileKeyword` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AlternativeCost` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.TransferActivator` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:BlockTapped` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Animate.ImprintCards` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Moved.PutCounter` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForMoney` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForSecrets` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFriends` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlayOrEndOfCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DividerOnResolution` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.OptionalDecider` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:grant:granted:zone:ChangeZone.Origin.Command` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards.Other` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Remembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CantAttack:condition:ExtraTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CantAttack:param:CantAttack.Condition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Choser` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CollectEvidence<9>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.ValidTgts` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ValidTgts.OwnedBy Spawner>TriggeredDefendingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith ValidLibrary Creature.YouOwn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:DefenderCtrlForRemembered` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.sVars` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardController$OpponentsAttackedThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:inRealZone Graveyard` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberSplicedOntoCounteredSpell` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.You.CardsInHandAtBeginningOfTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.You.!CardsInHandAtBeginningOfTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Sacrificed` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `selector:ControlledBy TriggeredAttackingPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredActivator` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:CopyPermanent.NumCopies` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingYouOrYourPW` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Backup` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ChoosingPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredLastStateBattlefieldLKICopy.Creature+ControlledBy TriggeredPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.(none)` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Artifact+ControlledBy TriggeredPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckDefinedPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredTarget` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Championed` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.AdditionalActivationZone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:You` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.PresentZone` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Stack` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-iteration` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.FlipCoin` |
| 1 | 0 | 11. Unclassified | `granted:static:RaiseCost:validTarget:You` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.Human` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:destroy this creature unless you pay {1} for each music counter on it` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutAt the beginning of your upkeep` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ForEachPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.with-ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Targeted-without-target` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShareLandType` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:PlayerCountPlayers` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber.reader` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$ChromaSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:TotalTurns` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:LosesGame` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `expr:ChangeZone.CheckSVar` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `replacement:Moved.Reveal` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlockBy:param:CantBlockBy.ValidDefender` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberObjects` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilNextEndStep` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-peekandreveal` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForEachColorPair` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameNobleBanneret` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:NotedNameNobleBanneret` |
| 1 | 0 | 11. Unclassified | `granted:defined:Pump.You` |
| 1 | 0 | 11. Unclassified | `granted:param:Pump.DefinedKW` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast.IsRemembered` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:BloodthirstAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:CostReduction` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Investigate.Player.withMostTypeCreature` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLostAll.ValidAmountEach` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:AbilityYouCtrl` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezoneall` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQCount$ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ManaReflected` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Combo AnyDifferent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mana.Each` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ControlOpponentsSearchingLibrary` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TargetsAtRandom` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomNumTargets` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RandomChange` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:NonOpponent` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenCardController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Phases.Tapped` |
| 1 | 1 | 11. Unclassified | `trigger-cost:RemoveAnyCounter<3/QUEST/Permanent/permanents>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.Attacked` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Remembered-without-producer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:BecomeMonarch.Static` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:BecomeMonarch.ValidPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseCard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo NotedColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Add one mana of any color chosen as you drafted cards named CARDNAME.` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedTypes` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Opponent.LostLifeThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepParallelThoughts` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-diguntil` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:ThisTurnAndNextTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:MakeCard.AttachedTo` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:MakeCard.none` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Activator` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:RememberAll.TopGraveyard2` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:InfectDamage` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ABDraw` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:operand` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:Remembered-without-producer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:FlipCoin.ValidTgts` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ColorsYouCtrl:colorsYouCtrl:Card.CardUID_HostCardUID` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CastSA>xPaid` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeCombatants.TargetsWithDefinedController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:ChangeCombatants.TargetMax` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `amount:after-repeateach` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer$NumPowerSurgeLands` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.after-iteration` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.EnteredSinceYourLastTurn` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 G\NumTimes>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.Secretly` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.AbilityCount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Activated` |
| 1 | 1 | 11. Unclassified | `choosesource:choices` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Branch.TrueSubAbility.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.SetName` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Continuous.RemoveCreatureTypes` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.NameCard` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Moved.ChangeZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DrainMana.RememberDrainedMana` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DrainMana.DefendingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.HealDamage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ValidExile Card.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Teamwork` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.OneOff` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Right` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.LeftRightPile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:TriggeredAttackedTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Left` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Tap.Tapper` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.ConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Mana.ConditionCheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.LoseLife` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Untap.Radiance` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:SkipTurn.NumTurns` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ValidTgts.ProtectedBy TriggeredTarget` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CardNumAttacksThisGame` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Player.wasDealtCombatDamageThisTurnBySourceTimes EQ1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:startedTheTurnUntapped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MaxCounter` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.hasNonManaActivatedAbility` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from EachCMCAmongDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.KeywordDefined` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.KeywordDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DrawFour` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.NotedColor` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesOwnerWith TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Creature.TargetedPlayerCtrl` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:UntapAll.CheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtDamageToYouThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Learn.ChangeZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith RememberedLKI` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:StoreSVar.ValidTgts` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$NumTimesChoseMode` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.TutorSideboard` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithDifferentPowers` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-iteration` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilAnimatedFaceup` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.AttachedTo` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-copypermanent` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoShuffle` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredActivator$SpellsCastThisTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$TimesKicked` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:ChosenName` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Max` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:damage-in-same-resolve` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.IsPresent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCause` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.ValidCause` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.KeepName` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.Exhaust` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<3>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-diguntil` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseColor` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:X` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.AtEOTCondition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Trains` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Permanent.Other+NotDefinedTriggeredAttacker/permanent other than the triggered attacker or CARDNAME>` |
| 1 | 0 | 11. Unclassified | `granted:replacement:Draw.DBDig` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.ReplaceDyingCondition` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Col` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentCMC` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:RememberAll.couldAttackButNotAttacking` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlay` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFame` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.NotedForFortune` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChooseAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChosenZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:DamagePreventedOnce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.CounterNumShared` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Hand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Effect` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Stack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Goad.NoLonger` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLifeYou` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.GainThisAbility` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:valid:Player` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayEcho` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ChoosePlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlayPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SacrificeAll` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Prevent all damage that would be dealt by CARDNAME.` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonTriggeredDefender` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidCause` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:exploited` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Untap` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.YouCtrl+Other` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `mode:missing` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.NewState` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Land+namedLabyrinth of Skophos+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonRememberedController` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilStateBasedActionChecked` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RevealHand.RevealType` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:MoveCounter.type` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ExiledWithSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedNameSmugglerCaptain` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Mana.RestrictValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Mana.SubAbility` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TapsForMana.OptionalDecider` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Regenerate.RememberObjects` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.OptionalNoDestination` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Player.IsRemembered-without-producer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AffectedDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.SharedRestrictions` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.AttackingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:xColorPaid` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-sacrifice` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:CanEnchantRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Player.IsRemembered-without-producer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChosenSector` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseSector` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-choosecard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:BorderColorSilver` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ValidTgts.Any.NotDefinedParentTarget` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 U\NumTimes>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Attach.ChoiceZone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedSphinx's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:webSlinged` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeSpeed` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:FromTopGrave` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedGuessPhantasm` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Token` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddNames` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.Cycling` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DestroyAll.Hidden` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-token` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounter.hone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachAfter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:condition:after-makecard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:ChangeCombatants.Remembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.DefinedPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSpellAbilityController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Reveal.RevealDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:lowestRememberedCMC` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:GainLifeRadiation` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.body:DamageResolve` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.ImprintCards` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:Value$ X` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Stack` |
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.Attacking` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `produced:Special EachColorAmong_ExiledWith` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:SetState.Mandatory` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Effect.ExileOnLost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.StaticAbilities.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.EffectOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Tapped` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ChangeColorWordsTo` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.SacrificedCards-without-producer` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:after-charm` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.AnyChosenColor` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:HasNumChosenColors` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:EndOfCombat` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 B\NumTimes>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:both` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.HasCardsInHand_Card_LTX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQChosen` |
| 1 | 0 | 11. Unclassified | `Card.powerEQChosen` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantDiscard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.powerLTtoughness+YouCtrl` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AtRandom` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:DefinedCost_ChosenCard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.Announce` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Remembered & ExiledCards` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.NoteCounterDefined` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithNotedCounters` |
| 1 | 0 | 11. Unclassified | `granted:grant:Mana.condition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:hasNonManaActivatedAbility` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ManaReflected` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.ValidSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesControllerWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:keyword:keyword:Protection from everything` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Proliferate.ReplaceEffect` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-library` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Shuffled.Static` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRememberedOwner` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChoosePlayer.ChooseSubAbility` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:ChoosePlayer.CantChooseSubAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.RevealedCards.!Self` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Exile<X/Creature.IsRemembered/Tetravite>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.ValidActivatingPlayer` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownToughness` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToSource` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Token.AddTriggersFrom` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:NumPiledGuessedSA` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Tapped` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ControlPlayer` |
| 1 | 0 | 11. Unclassified | `granted:api:ControlPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.GainsAbilitiesOfDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.TriggeredCardLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.Opponent+wasDealtDamageThisGameBy Self` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:wasDealtDamageByThisGame` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:nonCopiedSpell` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersType` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantExile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantSacrifice:cause:Triggered.YouCtrl` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.All` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseIn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPhaseIn:condition` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ValidTgts.OwnedBy Spawner>TriggeredTarget` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-destroy` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.SVarCompare` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouRollThisTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.CheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.ToBottom` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.RemoveChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessWrong` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Guesser` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessCorrect` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.TriggersWhenSpent` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVillainousChoice` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You may pay 0 rather than pay the echo cost for permanents you control.` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Forage` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromTop<1/Card>` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Spawner>Sacrificed` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ManaRestriction` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:Token.AtEOTCondition` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.ImprintedController-without-producer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-dig` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn.Untap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:Token.TokenRemembered` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell` |
| 1 | 0 | 11. Unclassified | `Activated.!ManaAbility` |
| 1 | 1 | 11. Unclassified | `trigger-cost:X R` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.Explore` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TurnReversed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PhaseReversed` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Bargain` |
| 1 | 0 | 11. Unclassified | `granted:replacement:DamageDone.body:ReplaceDamage` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:param:Effect.ImprintCards.OriginalHost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Effect` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:SetState.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.MinAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CanTransform` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Animate.RemoveNonManaAbilities` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Targeted` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<G\NumTimes>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<3/Creature> PayLife<3> Draw<3/Player.targetedBy>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:isBlockedByRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockingRemembered` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Player.controlsLand.counters\_GE1\_CONTESTED` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Sideboard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetChanged` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CopySpell.ReplaceEffect` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.Scry` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionCheckSVar` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CanBlockAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:count:TriggeredCard$AmountManaProduced` |
| 1 | 0 | 11. Unclassified | `granted:trigger-param:AbilityResolves.ValidSpellAbility` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Pump` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Command` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedSource` |
| 1 | 0 | 11. Unclassified | `granted:grant:Mana.rider` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `granted:param:Mana.SubAbility` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-draw` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:RememberAll.EquippedByTargeted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:ManifestDread.DefinedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Play` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:CantBeCast.Caster` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Dig` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:GenericChoice.AtRandom` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-dealdamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Clone.Choices` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Cloak.Choices` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.ValidSA` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Clone.TopOfLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:types` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Goad.Duration` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AbilityCast.Static` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedForVolatileChimera` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith Valid Creature.YouCtrl+!sharesCreatureTypeWith ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CardNumNotedTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextAbilities` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextOf` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility>TargetedObjects` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:sharesBlockingAssignmentWith` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Continuous.PresentCompare2` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Continuous.IsPresent2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Enchanted` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Waterbend<2>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtCombatDamageThisTurn Player` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:DirectRemembered.Land` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.Player.IsRemembered-without-producer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackDefender:param:CanAttackDefender.ValidAttacked` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.NotLowest` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.Player.NotedForExileDraw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.NotedForExileDraw` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.PlayerChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.CardChoices` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:MultiplePiles` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:CantPreventDamage.Affected` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatSpellAbilities` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.AffectedZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Affected` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ValidTgts.Player.wasDealtDamageThisTurnBySource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Shuffled.ShuffleBySelfControlled` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Investigate.Opponent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Opponent.!IsRemembered-without-producer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeCombatants.Valid Creature.attacking` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCardTypes` |
| 1 | 0 | 11. Unclassified | `hand-size:amount.Y` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtCombatDamageThisTurn You` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:X` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Sideboard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.Radiance` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DealDamage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.BounceAll` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.nonLand` |
| 1 | 0 | 11. Unclassified | `Activated.ManaAbilityCantPaidFor` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ControlledByPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeActivated` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.stack` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.BeforeFirstPostCombatMainEnd` |
| 1 | 1 | 10. Other Per-API Parameters | `param:TargetOnly.TargetType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:MayLookAt:maylookat:selector.ControlledBy Remembered` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-effect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.IncludeAllComponentCards` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.AfterPhase` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:FinishedEndOfTurnsThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredSpellAbility>ManaSpender.Other` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Transform.ChoosePlayer` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.LethalDamageByPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.Chooser` |

# Complete Remaining Blocking Rules (`commander-rules` `95cb3d6bb`)

Generated from `coverage-dump.tsv` (`forge_coverage_test.exe` against `forge-cards`, `35,471` total faces: `28,667` fully automated / `80.8%`, `1,684` partly automated / `4.7%`, `5,120` manual / `14.4%`).

## 1. Overview & Blocker-Count Distribution

- **Total blocked faces:** **`6,804`** (`6,013` real Commander-eligible + `791` shelved non-Commander/Alchemy/Planechase/Archenemy/Un/Ante)
- **Real Commander-eligible blocked faces:** **`6,013`** (`3,513` sole-blocker + `2,500` multi-blocker across **`4,145`** distinct blocking rules)
- **Open `Still-Manual` items (`Still-Manual.md`):** **`372`** rows across **`183`** areas

| Blockers on real face | Faces | % of real blocked |
|---|---:|---:|
| 1 | 3513 | 58.4% |
| 2 | 1333 | 22.2% |
| 3 | 587 | 9.8% |
| 4 | 293 | 4.9% |
| 5 | 142 | 2.4% |
| 6 | 66 | 1.1% |
| 7 | 39 | 0.6% |
| 8+ (max 20) | 40 | 0.7% |

### Concentration across Top N real rules

| Top N rules | Unique real faces touched | % of real blocked | Faces completely cleared |
|---:|---:|---:|---:|
| Top 10 | 377 | 6.3% | 61 (1.0%) |
| Top 25 | 742 | 12.3% | 174 (2.9%) |
| Top 50 | 1108 | 18.4% | 324 (5.4%) |
| Top 100 | 1539 | 25.6% | 571 (9.5%) |
| Top 250 | 2428 | 40.4% | 1217 (20.2%) |
| Top 500 | 3274 | 54.4% | 2037 (33.9%) |
| Top 4145 | 6013 | 100.0% | 6013 (100.0%) |

## 2. Rollup by Architectural Pillar (Real Commander-Eligible Faces)

Cross-cutting engine pillars **01–08** touch **`5,267 / 6,013` (`87.6%`)** of real blocked faces and **completely clear `4,363 / 6,013` (`72.6%`)** without adding any new niche `api:*`. Distinct unimplemented APIs (`09`) are only **`215`** sole faces (`3.6%`).

| Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Top 4 Tags |
|---|---:|---:|---:|---|
| **01. Condition & Activation Timing Gates** | 639 | 234 | 282 | `trigger-param:Phase.IsPresent` (40), `static-param:Continuous.IsPresent` (35), `trigger-param:Phase.CheckSVar` (32), `trigger-param:SpellCast.Static` (31) |
| **02. Context: Remembered / LKI / Triggered** | 1184 | 474 | 632 | `replacement:remembered` (83), `trigger:remembered` (38), `param:Play.nothing-remembered` (25), `param:ChangeZone.RememberChanged` (24) |
| **03. Continuous, Layers, Durations & Grants** | 614 | 262 | 201 | `static:mode.Continuous` (53), `static-param:Continuous.AddTrigger` (43), `static-param:Continuous.EffectZone` (39), `param:Pump.PumpZone` (25) |
| **04. Subjects, Selectors & Targets** | 1439 | 719 | 835 | `param:ChangeZone.DefinedPlayer` (52), `targets:none` (52), `valid:Player` (42), `param:ChangeZoneAll.Defined` (26) |
| **05. Expressions, Counts & Amounts** | 411 | 228 | 175 | `expr:Token.TokenAmount` (26), `expr:ChangeZone.ChangeNum` (15), `zone:ChangeZone.ChangeNum` (13), `count:AffectedX` (9) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 747 | 310 | 233 | `param:ChangeZone.ChangeType` (48), `param:ChangeZone.Hidden` (39), `zone:ChangeZone.Origin.Command` (39), `param:ChangeZone.GainControl` (31) |
| **07. Triggers, Replacements & Delayed** | 1035 | 683 | 480 | `trigger:Mutates` (32), `replacement:prevent:ValidTarget` (21), `replacement:Moved.Exile` (20), `replacement:Counter` (16) |
| **08. Costs, Mana, Flow & Other Statics** | 826 | 509 | 431 | `static:combat` (22), `repeat:until.spliced-pass` (20), `static:ReduceCost:cond:Relative` (18), `static:mode.CantRegenerate` (18) |
| **09. Distinct Unimplemented APIs & Mechanics** | 406 | 215 | 171 | `choose:spell-reader` (21), `source:CopySpellAbility` (18), `keyword:Enchant:Creature` (16), `attribute:Solved` (15) |
| **10. Other Per-API Parameters** | 1044 | 434 | 531 | `param:DealDamage.ExcessSVar` (22), `param:Branch.BranchConditionSVar` (20), `param:Effect.Boon` (20), `param:Effect.ExileOnMoved.Stack` (19) |
| **11. Unclassified** | 313 | 68 | 174 | `Graveyard` (41), `Exile` (37), `Library` (13), `Hand` (13) |

## 3. Rollup by Reason Family (`prefix:`) — Real Faces

| Rank | Family | Unique Faces Blocked | Faces Exclusively in Family | Distinct Rules | Top Sub-Reasons |
|--:|---|--:|--:|--:|---|
| 1 | `param:` | 2210 | 1136 | 1136 | `param:ChangeZone.DefinedPlayer` (52), `param:ChangeZone.ChangeType` (48), `param:ChangeZone.Hidden` (39), `param:ChangeZone.GainControl` (31) |
| 2 | `defined:` | 659 | 270 | 424 | `defined:Pump.TriggeredCard` (16), `defined:Animate.TriggeredCardLKICopy` (12), `defined:TriggeredAttackerLKICopy` (11), `defined:ChangeZoneAll.TargetedController` (11) |
| 3 | `valid:` | 646 | 345 | 353 | `valid:Player` (42), `valid:Remembered` (16), `valid:cmcEQX` (16), `valid:You` (12) |
| 4 | `static:` | 579 | 379 | 257 | `static:mode.Continuous` (53), `static:combat` (22), `static:remembered` (19), `static:ReduceCost:cond:Relative` (18) |
| 5 | `replacement:` | 494 | 355 | 242 | `replacement:remembered` (83), `replacement:prevent:ValidTarget` (21), `replacement:Moved.Exile` (20), `replacement:Counter` (16) |
| 6 | `trigger-param:` | 470 | 227 | 216 | `trigger-param:Phase.IsPresent` (40), `trigger-param:Phase.CheckSVar` (32), `trigger-param:SpellCast.Static` (31), `trigger-param:Phase.PresentZone` (15) |
| 7 | `zone:` | 327 | 43 | 45 | `zone:ChangeZone.Origin.Command` (39), `zone:ChangeZone.Origin.Exile` (25), `zone:ChangeZone.Origin.Hand` (24), `zone:ChangeZone.Origin.Library` (23) |
| 8 | `static-param:` | 315 | 103 | 77 | `static-param:Continuous.AddTrigger` (43), `static-param:Continuous.EffectZone` (39), `static-param:Continuous.IsPresent` (35), `static-param:Continuous.CheckSVar` (29) |
| 9 | `trigger:` | 278 | 196 | 77 | `trigger:remembered` (38), `trigger:Mutates` (32), `trigger:Attached` (11), `trigger:DamageAll` (10) |
| 10 | `count:` | 262 | 157 | 126 | `count:Imprinted` (12), `count:AffectedX` (9), `count:Exiled` (9), `count:Teamwork` (8) |
| 11 | `repeat:` | 212 | 124 | 159 | `repeat:until.spliced-pass` (20), `repeat:check:unreadable` (14), `repeat:LoseLife.LifeAmount.expr` (9), `repeat:Draw.NumCards.expr` (9) |
| 12 | `trigger-valid:` | 188 | 104 | 142 | `trigger-valid:Card.EffectSource` (9), `trigger-valid:Card.Self+kicked 1` (7), `trigger-valid:Card.Self+kicked 2` (7), `trigger-valid:Card.Self+bargained` (6) |
| 13 | `expr:` | 181 | 85 | 60 | `expr:Token.TokenAmount` (26), `expr:ChangeZone.ChangeNum` (15), `expr:Dig.DigNum` (9), `expr:StoreSVar.Calculate` (9) |
| 14 | `(bare)` | 152 | 0 | 53 | `Graveyard` (41), `Exile` (37), `Library` (13), `Hand` (13) |
| 15 | `api:` | 142 | 99 | 43 | `api:Airbend` (12), `api:VillainousChoice` (12), `api:Cloak` (11), `api:ControlPlayer` (8) |
| 16 | `targets:` | 119 | 19 | 20 | `targets:none` (52), `targets:many` (20), `targets:ChangeZoneAll` (9), `targets:SacrificeAll` (6) |
| 17 | `condition:` | 111 | 41 | 34 | `condition:after-changezone` (23), `condition:Remembered` (12), `condition:after-putcounter` (12), `condition:Optional` (10) |
| 18 | `unless:` | 106 | 82 | 75 | `unless:payer:TargetedController` (8), `unless:payer:TriggeredSourceSAController` (7), `unless:payer:Targeted` (6), `unless:cost:Discard<1/Card>` (5) |
| 19 | `keyword:` | 105 | 58 | 73 | `keyword:Enchant:Creature` (16), `keyword:Protection` (5), `keyword:Debuff.Indestructible` (4), `keyword:Enchant:Creature.IsRemembered:creature put onto the battlefield with CARDNAME` (3) |
| 20 | `token-param:` | 102 | 65 | 36 | `token-param:RememberTokens` (22), `token-param:CheckSVar` (11), `token-param:ImprintTokens` (10), `token-param:IsPresent` (9) |
| 21 | `pump-param:` | 89 | 39 | 59 | `pump-param:KW.Suspend` (14), `pump-param:KW.HIDDEN CARDNAME can't attack.` (5), `pump-param:KW.Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` (3), `pump-param:KW.CARDNAME can't block.` (3) |
| 22 | `trigger-cost:` | 67 | 59 | 49 | `trigger-cost:Forage` (5), `trigger-cost:ExileFromGrave<1/CARDNAME>` (3), `trigger-cost:CollectEvidence<4>` (3), `trigger-cost:X R` (3) |
| 23 | `granted:` | 57 | 0 | 75 | `granted:trigger-param:Attacks.SVarCompare` (5), `granted:trigger-param:Attacks.CheckSVar` (5), `granted:unless:cost:DefinedCost_Self` (3), `granted:defined:PutCounter.OriginalHost` (3) |
| 24 | `grants:` | 46 | 22 | 13 | `grants:Replacements` (11), `grants:staticAbilities` (9), `grants:Abilities.mana` (8), `grants:Triggers.zone:Exile` (4) |
| 25 | `choosecard:` | 45 | 8 | 20 | `choosecard:no-choices` (17), `choosecard:validtgts` (8), `choosecard:defined` (7), `choosecard:zone.Graveyard` (6) |
| 26 | `prompt:` | 45 | 20 | 11 | `prompt:after-changezone` (16), `prompt:after-discard` (7), `prompt:after-sacrifice` (6), `prompt:after-token` (6) |
| 27 | `delayed:` | 41 | 11 | 28 | `delayed:ability-line` (5), `delayed:RememberObjects.TriggeredCardLKICopy` (4), `delayed:RememberObjects.ImprintedLKI` (4), `delayed:mode.ChangesController` (4) |
| 28 | `choose:` | 39 | 13 | 10 | `choose:spell-reader` (21), `choose:name-reader` (8), `choose:defined` (4), `choose:type-shape` (3) |
| 29 | `source:` | 35 | 2 | 3 | `source:CopySpellAbility` (18), `source:CopyPermanent` (9), `source:Clone` (8) |
| 30 | `mana-cost:` | 34 | 34 | 28 | `mana-cost:Discard<1/Card>` (3), `mana-cost:ExileFromGrave<1/Card>` (3), `mana-cost:Discard<0/Hand>` (2), `mana-cost:ExileFromHand<1/CARDNAME>` (2) |
| 31 | `attribute:` | 26 | 6 | 5 | `attribute:Solved` (15), `attribute:Plotted` (4), `attribute:Saddled` (3), `attribute:Commander` (2) |
| 32 | `dig:` | 25 | 12 | 6 | `dig:optional-confirm` (10), `dig:destination` (4), `dig:player` (4), `dig:library-position` (3) |
| 33 | `zone-keyword:` | 23 | 0 | 19 | `zone-keyword:Improvise` (3), `zone-keyword:Foretell` (2), `zone-keyword:Ninjutsu` (2), `zone-keyword:Miracle` (1) |
| 34 | `branch:` | 21 | 4 | 14 | `branch:after-changezone` (5), `branch:after-draw` (2), `branch:after-revealhand` (2), `branch:after-putcounter` (2) |
| 35 | `trigger-mana:` | 21 | 16 | 14 | `trigger-mana:unread` (4), `trigger-mana:param:SubAbility` (3), `trigger-mana:param:Produced` (3), `trigger-mana:produced:Chosen` (3) |
| 36 | `newController:` | 19 | 5 | 15 | `newController:NextPlayerToYourRight` (2), `newController:TriggeredAttackingPlayer` (2), `newController:Player.withMostLife` (2), `newController:Targeted` (2) |
| 37 | `affected:` | 17 | 10 | 2 | `affected:AttachedBy Self` (11), `affected:missing` (6) |
| 38 | `duration:` | 17 | 2 | 15 | `duration:UntilHostLeavesPlay` (3), `duration:Clone` (3), `duration:UntilTargetedUntaps` (2), `duration:Debuff.Permanent` (2) |
| 39 | `selector:` | 14 | 0 | 14 | `selector:AttachedTo Creature.YouCtrl` (2), `selector:Yanling` (2), `selector:Angrath` (1), `selector:AttachedTo Creature.EquippedBy` (1) |
| 40 | `choosenumber:` | 13 | 2 | 3 | `choosenumber:defined` (8), `choosenumber:unused` (6), `choosenumber:bounds` (3) |
| 41 | `token-owner:` | 12 | 6 | 9 | `token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy` (2), `token-owner:TriggeredAttackingPlayer` (2), `token-owner:RememberedOwner` (2), `token-owner:TargetedOrController` (1) |
| 42 | `trigger-zone:` | 12 | 1 | 5 | `trigger-zone:TriggerZones.Exile` (5), `trigger-zone:TriggerZones.Battlefield` (3), `trigger-zone:TriggerZones.Stack` (3), `trigger-zone:Destination.(none)` (1) |
| 43 | `counter:` | 11 | 0 | 3 | `counter:PutCounter.type` (9), `counter:MoveCounter.type` (1), `counter:RemoveCounter.type` (1) |
| 44 | `attach:` | 10 | 7 | 6 | `attach:choices` (3), `attach:targets` (2), `attach:chooser` (2), `attach:player` (1) |
| 45 | `phase:` | 10 | 8 | 4 | `phase:SkipPhase.Untap` (5), `phase:AddPhase.ExtraPhase` (4), `phase:SkipPhase.Main` (1), `phase:AddPhase.AfterPhase` (1) |
| 46 | `amount:` | 7 | 6 | 3 | `amount:X` (3), `amount:UrzaAmount` (3), `amount:PreventDamage.target` (1) |
| 47 | `produced:` | 7 | 2 | 6 | `produced:Special LastNotedType` (2), `produced:Special EachColoredManaSymbol_Milled` (1), `produced:Combo ColorID` (1), `produced:Combo Chosen` (1) |
| 48 | `shape:` | 7 | 1 | 3 | `shape:targetAndDefined` (4), `shape:noTarget` (2), `shape:exchangeTargetCount` (1) |
| 49 | `target:` | 7 | 6 | 3 | `target:unexpected` (6), `target:player` (6), `target:ambiguous` (1) |
| 50 | `targettype:` | 7 | 3 | 9 | `targettype:Sorcery.singleTarget` (1), `targettype:Instant.singleTarget` (1), `targettype:SpellAbility.numTargets EQ1` (1), `targettype:Spell.numTargets EQ1` (1) |
| 51 | `unattach:` | 6 | 4 | 2 | `unattach:defined` (6), `unattach:not-an-ability` (6) |
| 52 | `value:` | 6 | 2 | 3 | `value:Clone.ChoiceZone` (4), `value:CopyPermanent.TokenAttacking` (1), `value:CopyPermanent.AddKeywords` (1) |
| 53 | `reflect-valid:` | 5 | 5 | 5 | `reflect-valid:Defined.Imprinted` (1), `reflect-valid:Defined.ValidGraveyard Card.YouOwn` (1), `reflect-valid:Defined.ExiledWith` (1), `reflect-valid:Defined.Sacrificed` (1) |
| 54 | `animate:` | 4 | 1 | 1 | `animate:target-count` (4) |
| 55 | `cda:` | 4 | 3 | 3 | `cda:duplicate` (2), `cda:param.IsPresent` (1), `cda:param.ExcludeZone` (1) |
| 56 | `clonetarget:` | 4 | 0 | 4 | `clonetarget:TriggeredTargetLKICopy` (1), `clonetarget:ChosenCard` (1), `clonetarget:Enchanted` (1), `clonetarget:ThisTargetedCard` (1) |
| 57 | `copy:` | 4 | 1 | 1 | `copy:exceptions` (4) |
| 58 | `loseControl:` | 4 | 0 | 3 | `loseControl:StaticCommandCheck` (2), `loseControl:EndOfCombat` (1), `loseControl:LoseControl` (1) |
| 59 | `svar-missing:` | 4 | 4 | 4 | `svar-missing:+X` (1), `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` (1), `svar-missing:Count$CardNumAttacksThisGame/Twice` (1), `svar-missing:Count$YourSpeed` (1) |
| 60 | `type:` | 4 | 0 | 2 | `type:AllNonBasicLandType` (3), `type:ChosenType2` (1) |
| 61 | `choosedirection:` | 3 | 0 | 1 | `choosedirection:unused` (3) |
| 62 | `mana-x:` | 3 | 3 | 2 | `mana-x:X Any` (2), `mana-x:Y C` (1) |
| 63 | `choosesource:` | 2 | 1 | 1 | `choosesource:choices` (2) |
| 64 | `colors:` | 2 | 2 | 1 | `colors:All` (2) |
| 65 | `mana-produced:` | 2 | 1 | 2 | `mana-produced:Special EnchantedManaCost` (1), `mana-produced:Combo AnyDifferent` (1) |
| 66 | `Emblem.cmcChosenEvenOdd:` | 1 | 0 | 1 | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` (1) |
| 67 | `Emblem:` | 1 | 0 | 1 | `Emblem:each mana value other than ChosenNumber` (1) |
| 68 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:` | 1 | 0 | 1 | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` (1) |
| 69 | `Spell.Sorcery:` | 1 | 0 | 1 | `Spell.Sorcery:instant spells and from sorcery spells` (1) |
| 70 | `cost:` | 1 | 1 | 1 | `cost:unknown` (1) |
| 71 | `discover:` | 1 | 0 | 1 | `discover:player` (1) |
| 72 | `gift:` | 1 | 1 | 1 | `gift:condition` (1) |
| 73 | `mode:` | 1 | 0 | 1 | `mode:missing` (1) |

## 4. Cross-API Shared Parameter Rollup (`param:<API>.<Param>`)

Several top rows here are **diagnostic masking** (`script_support.cpp` / `link_condition.h` already handle the parameter generically and blame `param:<API>.*` instead of the failing `CountExpr` or `ValidSelector`), while others are **missing universal middleware** (`ActivationPhases$`, `PlayerTurn$`).

| Rank | Parameter | Real Faces | APIs | Classification | Sample APIs |
|--:|---|--:|--:|---|---|
| 1 | `Defined` | 71 | 17 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, Amass, Assimilate, Branch, ChangeText (+12) |
| 2 | `ValidTgts` | 66 | 20 | Shared `TargetSpec` / multi-API targeting gap | Blight, ChooseNumber, ChoosePlayer, ChooseType, Clash (+15) |
| 3 | `DefinedPlayer` | 57 | 5 | Per-API / Zone / Memory modifier | AddOrRemoveCounter, ChangeZone, ChangeZoneAll, Manifest, ManifestDread |
| 4 | `ChangeType` | 49 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 5 | `TgtZone` | 44 | 13 | Shared non-battlefield `TgtZone$` routing gap | Assimilate, Branch, ChooseCard, Clone, CopyPermanent (+8) |
| 6 | `Hidden` | 42 | 3 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, DestroyAll |
| 7 | `ConditionCheckSVar` | 38 | 30 | Masked `CountExpr` / `TriggerEvent` gap (`script_support.cpp`) | AlterAttribute, Amass, Attach, ChangeZone, ChooseNumber (+25) |
| 8 | `DefinedCards` | 37 | 4 | Per-API / Zone / Memory modifier | ChooseCard, Discard, Seek, TwoPiles |
| 9 | `CheckSVar` | 32 | 18 | Masked `CountExpr` / `StaticCondition` gap | ChangeZone, ChangeZoneAll, ChooseColor, CopySpellAbility, DamageAll (+13) |
| 10 | `GainControl` | 32 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 11 | `AttachedTo` | 31 | 3 | Per-API / Zone / Memory modifier | ChangeZone, CopyPermanent, MakeCard |
| 12 | `Choices` | 30 | 6 | Per-API / Zone / Memory modifier | CopyPermanent, Manifest, RemoveCounter, SetState, TargetOnly (+1) |
| 13 | `Chooser` | 28 | 3 | Per-API / Zone / Memory modifier | ChangeZone, Charm, PutCounter |
| 14 | `ExileFaceDown` | 28 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 15 | `IsPresent` | 28 | 16 | Per-API / Zone / Memory modifier | AddTurn, ChangeZone, ChangeZoneAll, CopySpellAbility, DealDamage (+11) |
| 16 | `WithCounters` | 28 | 1 | Per-API / Zone / Memory modifier | ChangeZone |
| 17 | `Controller` | 27 | 4 | Per-API / Zone / Memory modifier | CopyPermanent, CopySpellAbility, Play, SacrificeAll |
| 18 | `PumpZone` | 27 | 2 | Per-API / Zone / Memory modifier | Pump, PumpAll |
| 19 | `AtRandom` | 26 | 2 | Per-API / Zone / Memory modifier | ChangeZone, GenericChoice |
| 20 | `ForgetChanged` | 25 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 21 | `Random` | 25 | 7 | Per-API / Zone / Memory modifier | ChangeZoneAll, Charm, ChooseNumber, ChoosePlayer, DealDamage (+2) |
| 22 | `RememberChanged` | 25 | 2 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll |
| 23 | `nothing-remembered` | 25 | 1 | Per-API / Zone / Memory modifier | Play |
| 24 | `ExcessSVar` | 24 | 2 | Per-API / Zone / Memory modifier | DealDamage, Fight |
| 25 | `Condition` | 23 | 15 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, DealDamage, Destroy, Dig (+10) |
| 26 | `RememberObjects` | 23 | 4 | Per-API / Zone / Memory modifier | ImmediateTrigger, Play, Regenerate, TargetOnly |
| 27 | `Mode` | 22 | 3 | Per-API / Zone / Memory modifier | Discard, Mill, Sacrifice |
| 28 | `RememberLKI` | 22 | 4 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, Destroy, Effect |
| 29 | `WithMayLook` | 22 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Dig |
| 30 | `Imprint` | 21 | 4 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, Dig, Mill |
| 31 | `RememberTargets` | 21 | 11 | Per-API / Zone / Memory modifier | AlterAttribute, ChangeZoneAll, Counter, DealDamage, Destroy (+6) |
| 32 | `Announce` | 20 | 10 | Per-API / Zone / Memory modifier | ChangeZone, Charm, DamageAll, DealDamage, Destroy (+5) |
| 33 | `AtEOT` | 20 | 4 | Per-API / Zone / Memory modifier | ChangeZone, ChangeZoneAll, CopyPermanent, Effect |
| 34 | `Boon` | 20 | 1 | Per-API / Zone / Memory modifier | Effect |
| 35 | `BranchConditionSVar` | 20 | 1 | Per-API / Zone / Memory modifier | Branch |
| 36 | `DamageSource` | 20 | 2 | Per-API / Zone / Memory modifier | DamageAll, DealDamage |
| 37 | `RememberAmount` | 20 | 4 | Per-API / Zone / Memory modifier | DealDamage, PutCounter, PutCounterAll, RemoveCounter |
| 38 | `Reveal` | 20 | 2 | Per-API / Zone / Memory modifier | ChangeZone, Draw |
| 39 | `Valid` | 20 | 1 | Per-API / Zone / Memory modifier | Play |
| 40 | `ExileOnMoved.Stack` | 19 | 1 | Per-API / Zone / Memory modifier | Effect |

## 4b. Structural Pattern Collapse ("Hidden Giants")

Raw token counts hide structural seams when `script_support.cpp` emits literal SVar names (`replacement:Moved.*`), card names (`valid:named*`), comparison operators (`valid:cmcEQX`), or per-API names (`Continuous.AddAbility.*`). Collapsing those families exposes single-seam wins:

| Rank | Collapsed Family | Real Faces | Sole-Family | Raw Tags | Max Single Raw | Top Raw Examples |
|--:|---|--:|--:|--:|--:|---|
| 1 | `replacement:Moved.<SVar>` | 161 | 102 | 63 | 20 | `replacement:Moved.Exile` (20), `replacement:Moved.DBExile` (11), `replacement:Moved.DoDay` (10) |
| 2 | `replacement:DamageDone.<SVar>` | 123 | 59 | 66 | 12 | `replacement:DamageDone.SelflessDmg` (12), `replacement:DamageDone.DmgTwice` (10), `replacement:DamageDone.Counters` (9) |
| 3 | `cross-api-param:*.RememberObjects` | 102 | 14 | 47 | 16 | `param:ImmediateTrigger.RememberObjects` (16), `param:Effect.RememberObjects.TriggeredTarget` (7), `param:Effect.RememberObjects.DelayTriggerRemembered` (6) |
| 4 | `condition:after-*` | 91 | 33 | 28 | 23 | `condition:after-changezone` (23), `condition:after-putcounter` (12), `condition:after-destroy` (6) |
| 5 | `cross-trigger-param:*.Static` | 72 | 3 | 9 | 31 | `trigger-param:SpellCast.Static` (31), `trigger-param:ChangesZone.Static` (15), `trigger-param:Phase.Static` (15) |
| 6 | `cross-api-param:*.Defined` | 71 | 5 | 17 | 26 | `param:ChangeZoneAll.Defined` (26), `param:Manifest.Defined` (6), `param:ChangeText.Defined` (5) |
| 7 | `cross-api-param:*.ValidTgts` | 66 | 8 | 20 | 17 | `param:Effect.ValidTgts` (17), `param:RepeatEach.ValidTgts` (9), `param:SacrificeAll.ValidTgts` (6) |
| 8 | `cross-trigger-param:*.IsPresent` | 61 | 11 | 10 | 40 | `trigger-param:Phase.IsPresent` (40), `trigger-param:Attacks.IsPresent` (6), `trigger-param:SpellCast.IsPresent` (6) |
| 9 | `cross-trigger-param:*.CheckSVar` | 59 | 32 | 10 | 32 | `trigger-param:Phase.CheckSVar` (32), `trigger-param:ChangesZone.CheckSVar` (10), `trigger-param:AttackersDeclared.CheckSVar` (5) |
| 10 | `valid:<stat><cmp><val>` | 56 | 35 | 16 | 16 | `valid:cmcEQX` (16), `valid:cmcLEX` (8), `valid:cmcLEY` (6) |
| 11 | `Continuous.AddAbility.<API>` | 50 | 15 | 18 | 10 | `static-param:Continuous.AddAbility.Mana` (10), `static-param:Continuous.AddAbility.DealDamage` (9), `static-param:Continuous.AddAbility.Draw` (7) |
| 12 | `prompt:after-*` | 45 | 20 | 11 | 16 | `prompt:after-changezone` (16), `prompt:after-discard` (7), `prompt:after-sacrifice` (6) |
| 13 | `cross-api-param:*.DefinedCards` | 45 | 6 | 9 | 17 | `param:Discard.DefinedCards` (17), `param:TwoPiles.DefinedCards` (13), `param:ChooseCard.DefinedCards` (5) |
| 14 | `cross-api-defined:*.Targeted` | 44 | 8 | 16 | 10 | `defined:RevealHand.Targeted` (10), `defined:Counter.Targeted` (9), `defined:ChangeTargets.Targeted` (4) |
| 15 | `cross-api-param:*.TgtZone` | 44 | 6 | 13 | 8 | `param:Effect.TgtZone` (8), `param:Pump.TgtZone` (8), `param:Clone.TgtZone` (5) |
| 16 | `cross-api-param:*.ConditionCheckSVar` | 38 | 8 | 30 | 3 | `param:ChangeZone.ConditionCheckSVar` (3), `param:Effect.ConditionCheckSVar` (2), `param:ImmediateTrigger.ConditionCheckSVar` (2) |
| 17 | `cross-api-param:*.ExileOnMoved` | 37 | 10 | 5 | 19 | `param:Effect.ExileOnMoved.Stack` (19), `param:Effect.ExileOnMoved.nothing-remembered` (10), `param:Effect.ExileOnMoved.Graveyard` (5) |
| 18 | `repeat:*.Defined` | 35 | 4 | 19 | 4 | `repeat:ChangeZone.Defined` (4), `repeat:CopyPermanent.Defined` (4), `repeat:Destroy.Defined` (4) |
| 19 | `cross-api-param:*.Choices` | 35 | 2 | 7 | 9 | `param:CopyPermanent.Choices` (9), `param:RemoveCounter.Choices` (8), `param:PutCounter.Choices-with-subject` (5) |
| 20 | `replacement:Draw.<SVar>` | 32 | 22 | 27 | 3 | `replacement:Draw.Prevent` (3), `replacement:Draw.DiscardOne` (2), `replacement:Draw.ExileTop` (2) |
| 21 | `cross-api-param:*.CheckSVar` | 32 | 16 | 18 | 5 | `param:Effect.CheckSVar` (5), `param:ChangeZone.CheckSVar` (4), `param:Destroy.CheckSVar` (3) |
| 22 | `valid:!<negated>` | 31 | 22 | 19 | 5 | `valid:!CastSaSource` (5), `valid:!TriggeredCard` (5), `valid:!TriggeredAttacker` (4) |
| 23 | `cross-trigger-param:*.ValidPlayer` | 28 | 9 | 7 | 15 | `trigger-param:Phase.ValidPlayer` (15), `trigger-param:CounterAddedOnce.ValidPlayer` (4), `trigger-param:Taps.ValidPlayer` (4) |
| 24 | `cross-api-param:*.IsPresent` | 28 | 6 | 16 | 10 | `param:DelayedTrigger.IsPresent` (10), `param:SetState.IsPresent` (4), `param:ChangeZone.IsPresent` (2) |
| 25 | `cross-api-param:*.Chooser` | 28 | 3 | 3 | 21 | `param:ChangeZone.Chooser` (21), `param:PutCounter.Chooser` (4), `param:Charm.Chooser` (3) |
| 26 | `cross-api-param:*.RepeatPlayers` | 28 | 3 | 17 | 9 | `param:RepeatEach.RepeatPlayers:missing` (9), `param:RepeatEach.RepeatPlayers:Targeted` (3), `param:RepeatEach.RepeatPlayers:TargetedController` (2) |
| 27 | `cross-api-param:*.Controller` | 27 | 10 | 4 | 10 | `param:Play.Controller` (10), `param:CopyPermanent.Controller` (8), `param:CopySpellAbility.Controller` (8) |
| 28 | `valid:(not)shares<Attr>` | 26 | 14 | 23 | 2 | `valid:sharesCreatureTypeWith Sacrificed` (2), `valid:sharesCreatureTypeWith TriggeredAttacker` (2), `valid:sharesNameWith Remembered` (2) |
| 29 | `cross-api-param:*.Random` | 25 | 10 | 7 | 14 | `param:ChoosePlayer.Random` (14), `param:Charm.Random` (4), `param:ChooseNumber.Random` (4) |

## 5. Still-Manual Partial Leftovers (`Still-Manual.md`)

- **Open Still-Manual items:** **372** across **183** areas (`~4,956` estimated faces on numeric rows + `191` `?` rows)

| Area | Open Rows | Summed Est. Faces |
|---|---:|---:|
| ChangeZone | 19 | 87 |
| Triggers | 17 | 176 |
| Combat | 16 | 202 |
| Attach | 11 | 119 |
| Replacements | 11 | 81 |
| Damage | 10 | 155 |
| Mana | 10 | 26 |
| Pump | 6 | 175 |
| Trigger gates | 5 | 30 |
| ChangeZoneAll | 4 | 17 |
| Dig | 4 | 35 |
| MayPlay statics | 4 | 192 |
| GainControl | 4 | 28 |
| Statics | 4 | 158 |
| Turn structure | 4 | ? |
| Foretell | 3 | 13 |
| Madness | 3 | ? |
| Enters as a copy | 3 | 29 |
| Mana abilities | 3 | 7 |
| Morph/Disguise | 3 | 40 |

## 6. Keyword (`K:`) Parser Gaps & Unmodelled Keywords

## Keyword lines (`K:`)

18642 `K:` lines on 14633 faces; 5990 have a spec parser, 5811 of those parse completely. Informational: these never veto a face or count toward the automated totals.

| Lines | Parsed | Keyword | Parser reasons |
|---:|---:|---|---|
| 1269 | 1268 | `Enchant` | `keyword:Enchant.selector` 1 |
| 656 | 639 | `Equip` | `keyword:Equip.cost` 9, `keyword:Equip.reducecost` 7, `keyword:Equip.selector` 1 |
| 479 | 460 | `etbCounter` | `keyword:etbCounter.count` 16, `keyword:etbCounter.condition` 2, `keyword:etbCounter.type` 1 |
| 430 | 233 | `ETBReplacement` | `keyword:ETBReplacement.variant` 33, `keyword:ETBReplacement.counter` 9, `keyword:ETBReplacement.etbcopy:param:AddTriggers` 8, `keyword:ETBReplacement.etbcopy:param:Clone.AddTriggers` 8 |
| 306 | 306 | `Cycling` |  |
| 256 | 254 | `Kicker` | `keyword:Kicker.cost:unknown:Forage` 1, `keyword:Kicker.cost:unknown:XMin1` 1 |
| 222 | 218 | `Protection` | `keyword:Protection.selector` 4 |
| 218 | 212 | `Flashback` | `keyword:Flashback.field:extra` 6, `keyword:Flashback.cost:unknown:XMin1` 1 |
| 193 | 193 | `Crew` |  |
| 153 | 142 | `Morph` | `keyword:Morph.morph:cost:Reveal` 5, `keyword:Morph.morph:cost:Discard` 2, `keyword:Morph.morph:cost:Return` 2, `keyword:Morph.morph:cost:Sac` 2 |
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
| 47 | 46 | `Disguise` | `keyword:Disguise.field:extra` 1 |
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
| 28 | 14 | `Overload` | `keyword:Overload.api:Animate` 4, `keyword:Overload.param:PumpAll.RememberPumped` 2, `keyword:Overload.param:PutCounterAll.RememberPut` 2, `keyword:Overload.api:CopyPermanent` 1 |
| 25 | 25 | `Exploit` |  |
| 25 | 25 | `Soulbond` |  |
| 24 | 23 | `Devour` | `keyword:Devour.count` 1 |
| 22 | 22 | `Bargain` |  |
| 21 | 20 | `Reconfigure` | `keyword:Reconfigure.cost` 1 |
| 21 | 21 | `Spree` |  |
| 19 | 19 | `Multikicker` |  |
| 17 | 17 | `Miracle` |  |
| 16 | 16 | `Fabricate` |  |
| 15 | 15 | `Awaken` |  |
| 15 | 14 | `Mobilize` | `keyword:Mobilize.amount` 1 |
| 14 | 14 | `Dredge` |  |
| 10 | 10 | `Prowl` |  |
| 7 | 7 | `Tiered` |  |
| 5 | 5 | `Undaunted` |  |

12535 further `K:` lines (194 keyword names) have no spec parser yet.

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

## 7. Shelved / Non-Commander Breakdown (Excluded from Priority Rankings)

Total shelved faces: **`791`** (Alchemy, Planechase, Archenemy, Un-sets, Ante, Bookkeeping).

| Faces | Shelved Reason |
|---:|---|
| 158 | `trigger:ChaosEnsues` |
| 124 | `duration:Perpetual` |
| 84 | `trigger:SetInMotion` |
| 67 | `makecard:name` |
| 58 | `api:Bookkeeping` |
| 58 | `trigger:PlaneswalkedTo` |
| 45 | `trigger:CrankContraption` |
| 42 | `trigger:Specializes` |
| 39 | `api:Draft` |
| 34 | `api:PutSticker` |
| 21 | `api:OpenAttraction` |
| 19 | `api:AssembleContraption` |
| 18 | `api:Abandon` |
| 18 | `param:MakeCard.Spellbook` |
| 17 | `makecard:not-conjure` |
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
| 1 | `valid:$StickerToughness` |

## 8. All Remaining Real Blocking Rules >= 5 Faces (535 of 4145 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 83 | 0 | 02. Context: Remembered / LKI / Triggered | `replacement:remembered` |
| 53 | 34 | 03. Continuous, Layers, Durations & Grants | `static:mode.Continuous` |
| 52 | 8 | 04. Subjects, Selectors & Targets | `param:ChangeZone.DefinedPlayer` |
| 52 | 4 | 04. Subjects, Selectors & Targets | `targets:none` |
| 48 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChangeType` |
| 43 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddTrigger` |
| 42 | 5 | 04. Subjects, Selectors & Targets | `valid:Player` |
| 41 | 0 | 11. Unclassified | `Graveyard` |
| 40 | 6 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.IsPresent` |
| 39 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Hidden` |
| 39 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.EffectZone` |
| 39 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Command` |
| 38 | 6 | 02. Context: Remembered / LKI / Triggered | `trigger:remembered` |
| 37 | 0 | 11. Unclassified | `Exile` |
| 35 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.IsPresent` |
| 32 | 32 | 07. Triggers, Replacements & Delayed | `trigger:Mutates` |
| 32 | 16 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.CheckSVar` |
| 31 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.GainControl` |
| 31 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.Static` |
| 29 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.CheckSVar` |
| 28 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCounters` |
| 26 | 10 | 05. Expressions, Counts & Amounts | `expr:Token.TokenAmount` |
| 26 | 12 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedTo` |
| 26 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.Defined` |
| 25 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.Condition` |
| 25 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Pump.PumpZone` |
| 25 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Exile` |
| 25 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Play.nothing-remembered` |
| 24 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Hand` |
| 24 | 14 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberChanged` |
| 23 | 6 | 01. Condition & Activation Timing Gates | `condition:after-changezone` |
| 23 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Library` |
| 22 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ExcessSVar` |
| 22 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:combat` |
| 22 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.SVarCompare` |
| 22 | 4 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberTokens` |
| 21 | 1 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Chooser` |
| 21 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetPower` |
| 21 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetToughness` |
| 21 | 10 | 09. Distinct Unimplemented APIs & Mechanics | `choose:spell-reader` |
| 21 | 12 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidTarget` |
| 20 | 12 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Exile` |
| 20 | 9 | 04. Subjects, Selectors & Targets | `param:Play.Valid` |
| 20 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Graveyard` |
| 20 | 8 | 10. Other Per-API Parameters | `param:Branch.BranchConditionSVar` |
| 20 | 7 | 10. Other Per-API Parameters | `param:Effect.Boon` |
| 20 | 8 | 04. Subjects, Selectors & Targets | `targets:many` |
| 20 | 13 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithMayLook` |
| 20 | 7 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AtRandom` |
| 20 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:until.spliced-pass` |
| 19 | 1 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Stack` |
| 19 | 0 | 02. Context: Remembered / LKI / Triggered | `static:remembered` |
| 19 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Battlefield` |
| 19 | 5 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Stack` |
| 18 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopySpellAbility` |
| 18 | 0 | 10. Other Per-API Parameters | `param:Discard.Mode` |
| 18 | 6 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetChanged` |
| 18 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CharacteristicDefining` |
| 18 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:Relative` |
| 18 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Sideboard` |
| 18 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantRegenerate` |
| 17 | 0 | 10. Other Per-API Parameters | `param:Discard.DefinedCards` |
| 17 | 13 | 08. Costs, Mana, Flow & Other Statics | `param:SubAbility` |
| 17 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.ValidTgts` |
| 17 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:no-choices` |
| 16 | 8 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeActivated` |
| 16 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.TriggerAmount` |
| 16 | 4 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber.reader` |
| 16 | 12 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.All` |
| 16 | 5 | 02. Context: Remembered / LKI / Triggered | `valid:Remembered` |
| 16 | 6 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberObjects` |
| 16 | 6 | 07. Triggers, Replacements & Delayed | `replacement:Counter` |
| 16 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ExileFaceDown` |
| 16 | 10 | 04. Subjects, Selectors & Targets | `valid:cmcEQX` |
| 16 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.(none)` |
| 16 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Enchant:Creature` |
| 16 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard` |
| 16 | 8 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-changezone` |
| 15 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.PresentZone` |
| 15 | 2 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Graveyard` |
| 15 | 7 | 02. Context: Remembered / LKI / Triggered | `param:Draw.RememberDrawn` |
| 15 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Static` |
| 15 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidPlayer` |
| 15 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.Static` |
| 15 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Reveal` |
| 15 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Solved` |
| 15 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:look-at` |
| 15 | 7 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.ChangeNum` |
| 14 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOf` |
| 14 | 5 | 10. Other Per-API Parameters | `param:ChoosePlayer.Random` |
| 14 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Graveyard` |
| 14 | 9 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.StaticEffect` |
| 14 | 7 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddStaticAbility` |
| 14 | 1 | 10. Other Per-API Parameters | `param:RemoveThisAbility` |
| 14 | 0 | 10. Other Per-API Parameters | `param:RemoveEnchantmentTypes` |
| 14 | 4 | 10. Other Per-API Parameters | `param:Effect.EffectOwner` |
| 14 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Suspend` |
| 14 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:unreadable` |
| 13 | 3 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedCards` |
| 13 | 0 | 11. Unclassified | `Library` |
| 13 | 0 | 05. Expressions, Counts & Amounts | `zone:ChangeZone.ChangeNum` |
| 13 | 0 | 11. Unclassified | `Hand` |
| 13 | 8 | 10. Other Per-API Parameters | `param:AtEOT` |
| 13 | 4 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.Imprint` |
| 13 | 3 | 10. Other Per-API Parameters | `param:DealDamage.DamageSource` |
| 13 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Shuffle` |
| 13 | 0 | 10. Other Per-API Parameters | `param:RevertCost` |
| 12 | 12 | 09. Distinct Unimplemented APIs & Mechanics | `api:Airbend` |
| 12 | 2 | 04. Subjects, Selectors & Targets | `valid:You` |
| 12 | 1 | 10. Other Per-API Parameters | `param:Clone.CloneTarget` |
| 12 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfZones` |
| 12 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterType2` |
| 12 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveKeyword` |
| 12 | 2 | 02. Context: Remembered / LKI / Triggered | `param:RememberControlled` |
| 12 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SelflessDmg` |
| 12 | 11 | 07. Triggers, Replacements & Delayed | `static:Panharmonicon` |
| 12 | 7 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredCardLKICopy` |
| 12 | 6 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.ExileFaceDown` |
| 12 | 0 | 01. Condition & Activation Timing Gates | `condition:Remembered` |
| 12 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.NoShuffle` |
| 12 | 5 | 01. Condition & Activation Timing Gates | `condition:after-putcounter` |
| 12 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Phase` |
| 12 | 7 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.Attacked` |
| 12 | 10 | 09. Distinct Unimplemented APIs & Mechanics | `api:VillainousChoice` |
| 12 | 3 | 02. Context: Remembered / LKI / Triggered | `count:Imprinted` |
| 12 | 5 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberCountered` |
| 12 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.Static` |
| 12 | 0 | 11. Unclassified | `Stack` |
| 11 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Zone` |
| 11 | 2 | 01. Condition & Activation Timing Gates | `param:ConditionCheckSVar` |
| 11 | 10 | 03. Continuous, Layers, Durations & Grants | `affected:AttachedBy Self` |
| 11 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredAttackerLKICopy` |
| 11 | 7 | 07. Triggers, Replacements & Delayed | `trigger-param:Discarded.ValidCause` |
| 11 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantSacrifice` |
| 11 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttack` |
| 11 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Hand` |
| 11 | 6 | 01. Condition & Activation Timing Gates | `token-param:CheckSVar` |
| 11 | 9 | 07. Triggers, Replacements & Delayed | `trigger:Attached` |
| 11 | 7 | 09. Distinct Unimplemented APIs & Mechanics | `api:Cloak` |
| 11 | 10 | 10. Other Per-API Parameters | `param:TgtZone` |
| 11 | 9 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLegendRule` |
| 11 | 7 | 03. Continuous, Layers, Durations & Grants | `grants:Replacements` |
| 11 | 0 | 10. Other Per-API Parameters | `param:Effect.Abilities` |
| 11 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.TargetedController` |
| 11 | 0 | 10. Other Per-API Parameters | `param:EffectZone` |
| 11 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCardTypes` |
| 11 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.source` |
| 11 | 8 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBExile` |
| 10 | 7 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.RememberTokens` |
| 10 | 3 | 04. Subjects, Selectors & Targets | `defined:RevealHand.Targeted` |
| 10 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.CopyForEachCanTarget` |
| 10 | 2 | 04. Subjects, Selectors & Targets | `param:Play.Controller` |
| 10 | 6 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidSA` |
| 10 | 2 | 10. Other Per-API Parameters | `param:Optional` |
| 10 | 5 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBTapped` |
| 10 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ChooseFromDefined` |
| 10 | 1 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.IsPresent` |
| 10 | 0 | 10. Other Per-API Parameters | `param:Pump.DefinedKW` |
| 10 | 7 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:optional-confirm` |
| 10 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Mana` |
| 10 | 1 | 10. Other Per-API Parameters | `param:TargetMax` |
| 10 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTwice` |
| 10 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ChoiceAmount` |
| 10 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Stack` |
| 10 | 9 | 07. Triggers, Replacements & Delayed | `trigger:DamageAll` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DoDay` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `trigger:DayTimeChanges` |
| 10 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersType` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `replacement:imprinted` |
| 10 | 5 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ExileOnMoved.nothing-remembered` |
| 10 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RemoveCounter.RememberAmount` |
| 10 | 9 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.CheckSVar` |
| 10 | 4 | 01. Condition & Activation Timing Gates | `condition:Optional` |
| 10 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.AttackedTarget` |
| 10 | 2 | 02. Context: Remembered / LKI / Triggered | `token-param:ImprintTokens` |
| 9 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ValidActivatingPlayer` |
| 9 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.PresentCompare` |
| 9 | 1 | 10. Other Per-API Parameters | `param:PutCounter.Placer` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveAllAbilities` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.PromptToSkipOptionalAbility` |
| 9 | 3 | 05. Expressions, Counts & Amounts | `count:AffectedX` |
| 9 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlreadyRevealed` |
| 9 | 0 | 03. Continuous, Layers, Durations & Grants | `static:count` |
| 9 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:PutCounter.type` |
| 9 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestinationAlternative` |
| 9 | 5 | 05. Expressions, Counts & Amounts | `expr:Dig.DigNum` |
| 9 | 5 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DealDamage` |
| 9 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:missing` |
| 9 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.expr` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.` |
| 9 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `source:CopyPermanent` |
| 9 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.Choices` |
| 9 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceRevealToController` |
| 9 | 6 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Counters` |
| 9 | 5 | 01. Condition & Activation Timing Gates | `token-param:IsPresent` |
| 9 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.RememberLKI` |
| 9 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Shuffle` |
| 9 | 1 | 04. Subjects, Selectors & Targets | `valid:ChangeZoneAll.nothing-valid` |
| 9 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.ForgetOtherRemembered` |
| 9 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.TriggerController` |
| 9 | 1 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Calculate` |
| 9 | 3 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities` |
| 9 | 6 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredAttackers` |
| 9 | 8 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:X` |
| 9 | 2 | 04. Subjects, Selectors & Targets | `valid:StrictlySelf` |
| 9 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Attacking` |
| 9 | 7 | 04. Subjects, Selectors & Targets | `valid:suspended` |
| 9 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Library` |
| 9 | 0 | 10. Other Per-API Parameters | `param:CharacteristicDefining` |
| 9 | 7 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.AtEOT` |
| 9 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenToughness` |
| 9 | 9 | 05. Expressions, Counts & Amounts | `count:Exiled` |
| 9 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.NumCards.expr` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `defined:Counter.Targeted` |
| 9 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.DelayedTriggerDefinedPlayer` |
| 9 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.DelayedTriggerDefinedPlayer` |
| 9 | 4 | 04. Subjects, Selectors & Targets | `targets:ChangeZoneAll` |
| 9 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.EffectSource` |
| 9 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.ValidTgts` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `valid:cmcLEX` |
| 8 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `source:Clone` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionDefined` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberOriginalTokens` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.ReduceLoss` |
| 8 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingSource` |
| 8 | 0 | 10. Other Per-API Parameters | `param:SharedKeywordsZone` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SharedKeywordsZone` |
| 8 | 0 | 10. Other Per-API Parameters | `param:SharedRestrictions` |
| 8 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SharedRestrictions` |
| 8 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAllCreatureTypes` |
| 8 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.Choices` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.Battlefield` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `param:Pump.TgtZone` |
| 8 | 5 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.Controller` |
| 8 | 7 | 05. Expressions, Counts & Amounts | `count:Teamwork` |
| 8 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberAmount` |
| 8 | 4 | 04. Subjects, Selectors & Targets | `valid:YouDontOwn` |
| 8 | 2 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidSource` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.with-ValidTgts` |
| 8 | 8 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayBeforeETB` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.PresentZone` |
| 8 | 2 | 04. Subjects, Selectors & Targets | `param:CopySpellAbility.Controller` |
| 8 | 4 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddReplacementEffect` |
| 8 | 6 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Transformed` |
| 8 | 0 | 10. Other Per-API Parameters | `param:PutCounter.MinChoiceAmount` |
| 8 | 8 | 08. Costs, Mana, Flow & Other Statics | `static:CantPutCounter` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `replacement:Untap` |
| 8 | 4 | 07. Triggers, Replacements & Delayed | `trigger:LosesGame` |
| 8 | 3 | 10. Other Per-API Parameters | `param:TargetOnly.TargetType` |
| 8 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ValidTgts` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.SVarCompare` |
| 8 | 5 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:TargetedController` |
| 8 | 7 | 07. Triggers, Replacements & Delayed | `trigger:FacesDilemma` |
| 8 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithoutManaCost` |
| 8 | 7 | 08. Costs, Mana, Flow & Other Statics | `static:CantPlayLand` |
| 8 | 0 | 11. Unclassified | `Command` |
| 8 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:validtgts` |
| 8 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPutP1P1` |
| 8 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlPlayer` |
| 8 | 4 | 02. Context: Remembered / LKI / Triggered | `param:Dig.RememberRevealed` |
| 8 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-reader` |
| 8 | 6 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.mana` |
| 8 | 2 | 04. Subjects, Selectors & Targets | `defined:Enchanted` |
| 8 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.TgtZone` |
| 8 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Hand` |
| 8 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Choices` |
| 8 | 0 | 11. Unclassified | `choosenumber:defined` |
| 8 | 0 | 01. Condition & Activation Timing Gates | `static-param:Continuous.PresentZone` |
| 8 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.ForgetChanged` |
| 7 | 2 | 04. Subjects, Selectors & Targets | `defined:AlterAttribute` |
| 7 | 7 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.TokenReplace` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.ShieldEffectTarget` |
| 7 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:PreventDamage.PreventionSubAbility` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost` |
| 7 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptional` |
| 7 | 4 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedBySource` |
| 7 | 1 | 03. Continuous, Layers, Durations & Grants | `param:CopyPermanent.AtEOT` |
| 7 | 4 | 02. Context: Remembered / LKI / Triggered | `count:ExiledWith` |
| 7 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayCost` |
| 7 | 6 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSourceSAController` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 1` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+kicked 2` |
| 7 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GameLoss` |
| 7 | 6 | 10. Other Per-API Parameters | `param:DamageAll.DamageSource` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ExcessSVarCondition` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `valid:Opponent` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:TwoPiles.FaceDown` |
| 7 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSA` |
| 7 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Draw` |
| 7 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:not-top` |
| 7 | 0 | 10. Other Per-API Parameters | `param:TargetsForEachPlayer` |
| 7 | 1 | 04. Subjects, Selectors & Targets | `valid:faceUp` |
| 7 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedAsYouChoose` |
| 7 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:EndOfTurn` |
| 7 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.PresentCompare` |
| 7 | 2 | 10. Other Per-API Parameters | `param:Clone.ChoiceTitle` |
| 7 | 0 | 01. Condition & Activation Timing Gates | `param:ConditionSVarCompare` |
| 7 | 3 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.CountSVar` |
| 7 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Crewed` |
| 7 | 4 | 05. Expressions, Counts & Amounts | `expr:Surveil.Amount` |
| 7 | 0 | 11. Unclassified | `Battlefield` |
| 7 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ChangesController` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPosition` |
| 7 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveCreatureTypes` |
| 7 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenPower` |
| 7 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.ImprintCards` |
| 7 | 4 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddHiddenKeyword` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:keyword` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:defined` |
| 7 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CopyFromChosenName` |
| 7 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-discard` |
| 7 | 4 | 10. Other Per-API Parameters | `param:ReduceCost` |
| 7 | 7 | 09. Distinct Unimplemented APIs & Mechanics | `api:Meld` |
| 7 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredTarget` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlockBy` |
| 7 | 1 | 10. Other Per-API Parameters | `param:GenericChoice.FallbackAbility` |
| 7 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Stack` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMin` |
| 7 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TargetMax` |
| 7 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:CantDraw` |
| 7 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatOptionalMessage` |
| 7 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatOptionalForEachPlayer` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.Activate` |
| 6 | 3 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.EffectSource` |
| 6 | 5 | 10. Other Per-API Parameters | `param:Pump.CanBlockAmount` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+bargained` |
| 6 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidCards2` |
| 6 | 0 | 11. Unclassified | `unattach:defined` |
| 6 | 0 | 11. Unclassified | `unattach:not-an-ability` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTrigger` |
| 6 | 0 | 10. Other Per-API Parameters | `param:AddTurn.ExtraTurnDelayedTriggerExecute` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Choser` |
| 6 | 6 | 04. Subjects, Selectors & Targets | `defined:ThisTargetedCard` |
| 6 | 4 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberSVarAmount` |
| 6 | 2 | 05. Expressions, Counts & Amounts | `count:PlayerCountOpponents` |
| 6 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OptionalDecider` |
| 6 | 5 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidSA` |
| 6 | 1 | 10. Other Per-API Parameters | `param:CantHaveKeyword` |
| 6 | 4 | 10. Other Per-API Parameters | `param:RemoveTypes` |
| 6 | 2 | 04. Subjects, Selectors & Targets | `valid:ActivePlayerCtrl` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.with-ValidTgts` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.Targeted-without-target` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `targets:SacrificeAll` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `param:SacrificeAll.ValidTgts` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardController` |
| 6 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBeCast` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredActivator` |
| 6 | 4 | 04. Subjects, Selectors & Targets | `valid:cmcLEY` |
| 6 | 2 | 01. Condition & Activation Timing Gates | `condition:after-destroy` |
| 6 | 4 | 05. Expressions, Counts & Amounts | `count:PlayerCountPlayers` |
| 6 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.expr` |
| 6 | 4 | 04. Subjects, Selectors & Targets | `valid:Teamwork` |
| 6 | 1 | 07. Triggers, Replacements & Delayed | `trigger:TurnBegin` |
| 6 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.ValidSA` |
| 6 | 6 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBShuffle` |
| 6 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:Triggered` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `param:Condition` |
| 6 | 5 | 02. Context: Remembered / LKI / Triggered | `trigger-param:ChangesZone.CheckOnTriggeredCard` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-sacrifice` |
| 6 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:GenericChoice.AtRandom` |
| 6 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DestAltSVar` |
| 6 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.IsPresent2` |
| 6 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.IsPresent` |
| 6 | 5 | 05. Expressions, Counts & Amounts | `expr:DealDamage.NumDmg` |
| 6 | 4 | 10. Other Per-API Parameters | `param:CopyPermanent.AtEOTTrig` |
| 6 | 3 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberNewCard` |
| 6 | 3 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenCard` |
| 6 | 3 | 04. Subjects, Selectors & Targets | `defined:ChosenCard` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Shuffle` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `affected:missing` |
| 6 | 3 | 05. Expressions, Counts & Amounts | `count:TargetedPlayer` |
| 6 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPlayLand` |
| 6 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.TopCardOfLibraryIs` |
| 6 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.IsPresent` |
| 6 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Proliferate` |
| 6 | 5 | 05. Expressions, Counts & Amounts | `count:TopOfLibraryCMC` |
| 6 | 6 | 10. Other Per-API Parameters | `param:HiddenKeywords` |
| 6 | 1 | 05. Expressions, Counts & Amounts | `count:ChosenCard` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:unexpected` |
| 6 | 0 | 04. Subjects, Selectors & Targets | `target:player` |
| 6 | 4 | 07. Triggers, Replacements & Delayed | `trigger:SpellCopy` |
| 6 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Graveyard` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberLKI` |
| 6 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-token` |
| 6 | 1 | 05. Expressions, Counts & Amounts | `expr:TargetMax` |
| 6 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.CounterNum2` |
| 6 | 5 | 10. Other Per-API Parameters | `param:CopySpellAbility.NonLegendary` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedSource` |
| 6 | 1 | 11. Unclassified | `choosenumber:unused` |
| 6 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Secretly` |
| 6 | 4 | 10. Other Per-API Parameters | `param:DealDamage.ExcessDamage` |
| 6 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:Targeted` |
| 6 | 5 | 04. Subjects, Selectors & Targets | `defined:Sacrificed` |
| 6 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:selector` |
| 6 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DelayTriggerRemembered` |
| 6 | 5 | 04. Subjects, Selectors & Targets | `valid:CrewedThisTurn` |
| 6 | 2 | 04. Subjects, Selectors & Targets | `param:Manifest.Defined` |
| 6 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-condition` |
| 6 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeType` |
| 6 | 4 | 04. Subjects, Selectors & Targets | `valid:withTypeCycling` |
| 6 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.EnKorDmg` |
| 6 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:PlayerCountOpponents` |
| 6 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.TgtPrompt` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberLKI` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:CanEnchantSource` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Repeat.MaxRepeat:missing` |
| 5 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ControlSpell` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-changezone` |
| 5 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.RememberTargets` |
| 5 | 1 | 04. Subjects, Selectors & Targets | `valid:IsSuspected` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Attacks.SVarCompare` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Attacks.CheckSVar` |
| 5 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddSVars` |
| 5 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddTriggers` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `repeat:StoreSVar.UnlessPayer` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection` |
| 5 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:DayTime` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZone.Defined` |
| 5 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CantHaveKeyword` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Graveyard` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantTarget` |
| 5 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Choices-with-subject` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:pt` |
| 5 | 4 | 11. Unclassified | `phase:SkipPhase.Untap` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Discard.RememberDiscarded` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Object` |
| 5 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:StackDescription` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.FirstCombat` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `defined:SacrificeAll.ChosenCard` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Exerted` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredTargetController` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:AdventureCard` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.ImprintPlayed` |
| 5 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.HasXManaCost` |
| 5 | 2 | 01. Condition & Activation Timing Gates | `param:PlayerTurn` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:Announce` |
| 5 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:cmcEQX` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Announce` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `expr:Incubate.Amount` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:TopGraveyardCreature` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveExile` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Spell.Aura` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:valid-sa` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TargetOnly.RememberObjects` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Origin.All` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:!CastSaSource` |
| 5 | 4 | 11. Unclassified | `trigger-cost:Forage` |
| 5 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Library` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersAmount` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LandTapped` |
| 5 | 1 | 10. Other Per-API Parameters | `param:ChangeTargets.DefinedMagnet` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredBlockerController` |
| 5 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.PrimaryPrompt` |
| 5 | 4 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShuffleNonMandatory` |
| 5 | 3 | 01. Condition & Activation Timing Gates | `condition:after-removecounter` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<1/Card>` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Adventure` |
| 5 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceOptional` |
| 5 | 3 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.HIDDEN CARDNAME can't attack.` |
| 5 | 4 | 05. Expressions, Counts & Amounts | `count:Revealed` |
| 5 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:BecomesBlocked` |
| 5 | 3 | 10. Other Per-API Parameters | `param:RemoveAllAbilities+grants` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Vote.Secretly` |
| 5 | 0 | 10. Other Per-API Parameters | `param:Vote.Choices` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Optional` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `param:Play.ValidTgts` |
| 5 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:Intensify` |
| 5 | 0 | 10. Other Per-API Parameters | `param:AddPower` |
| 5 | 1 | 10. Other Per-API Parameters | `param:TargetsWithSharedCardType` |
| 5 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Exile` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger:Shuffled` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ManaNotSpent` |
| 5 | 1 | 05. Expressions, Counts & Amounts | `expr:GainLife.LifeAmount` |
| 5 | 5 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Return<1/Land.nonLair/non-Lair land>` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `defined:Pump.AttachedBy Sacrificed & Valid Creature.sharesCreatureTypeWith AttachedBy Sacrificed` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeText` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeText.Defined` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomeMonarch` |
| 5 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:cond:Relative` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.TgtZone` |
| 5 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.ValidCards` |
| 5 | 2 | 01. Condition & Activation Timing Gates | `param:Effect.CheckSVar` |
| 5 | 3 | 01. Condition & Activation Timing Gates | `token-param:PlayerTurn` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy TriggeredTarget` |
| 5 | 3 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckSVar` |
| 5 | 5 | 05. Expressions, Counts & Amounts | `param:Sacrifice.ChangeNum` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseCard.ForgetChosen` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.SurpriseETB` |
| 5 | 0 | 11. Unclassified | `CantBlock` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.Remembered.withoutSuspend` |
| 5 | 5 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast.shape` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:IsTriggerRemembered` |
| 5 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:DrainMana` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:RememberedPlayerOwn` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredCards` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:valid:CastSa Spell.MayPlaySource` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `trigger:NewGame` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternativeDecider` |
| 5 | 3 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Enchanted` |
| 5 | 3 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `delayed:ability-line` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.OptionalAbilityPrompt` |
| 5 | 4 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredCard` |
| 5 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Token.RememberTokens` |
| 5 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Draw.Reveal` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `param:Amass.RememberAmass` |
| 5 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.DefinedCards` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.RememberedLKI` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintOnHost` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `valid:greatestPower` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:BecomesCrewed` |
| 5 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.EffectSource` |
| 5 | 5 | 04. Subjects, Selectors & Targets | `valid:dealtDamageToYouThisTurn` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealDefined` |
| 5 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Drawn.Static` |
| 5 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.ForReveal` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Prevent` |
| 5 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.ChangeNum.expr` |
| 5 | 2 | 07. Triggers, Replacements & Delayed | `replacement:LoseMana.ConvertMana` |
| 5 | 0 | 10. Other Per-API Parameters | `param:SetState.ChoiceTitle` |
| 5 | 0 | 10. Other Per-API Parameters | `param:SetState.Choices` |
| 5 | 3 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:ExiledWithEffectSource` |
| 5 | 5 | 09. Distinct Unimplemented APIs & Mechanics | `api:AssignGroup` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.YouDontOwn` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredCardLKICopy` |
| 5 | 2 | 04. Subjects, Selectors & Targets | `param:Clone.TgtZone` |
| 5 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.FirstCardInDrawStep` |
| 5 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCMC` |
| 5 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnyNumber` |
| 5 | 5 | 07. Triggers, Replacements & Delayed | `trigger:Explores` |
| 5 | 0 | 05. Expressions, Counts & Amounts | `expr:Mana.Amount` |
| 5 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetingPlayer` |
| 5 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.UnlessPayer` |
| 5 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.ClearRemembered` |

## 9. Long Tail: Real Blocking Rules Affecting 1–4 Faces (3610 rules)

| Faces | Sole | Pillar | Blocking Reason |
|---:|---:|---|---|
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseOpp` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachedToPlayer` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OneOff` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfShadow` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.Targeted` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `trigger-param:CounterAddedOnce.ValidPlayer` |
| 4 | 0 | 11. Unclassified | `Sorcery` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `grants:Triggers.zone:Exile` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Discover.Num` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredDefendingPlayer` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveLandTypes` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `expr:Draw.NumCards` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:destination` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:NoCleanupDamage` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddColor` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GameWin` |
| 4 | 1 | 10. Other Per-API Parameters | `param:RemoveKeywords` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Targeted-without-target` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Remembered-without-producer` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:Random` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:SearchedLibrary` |
| 4 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:MakeCard.Tapped` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `replacement:Moved.AddExtraCounter` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachedTo` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `token-param:SVarCompare` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RememberExchanged` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcChosenEvenOdd` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.AttachedTo` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:Assimilate.Defined` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `targets:Assimilate` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:Assimilate.TgtZone` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTypesFrom` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.EnchantedBy` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.FirstAttack` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `valid:dealtDamageThisTurn` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Plotted` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:LookAt` |
| 4 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.expr` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Amass.Num` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.EffectOwner` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `param:ChangeZone.Condition` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Exiled` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:powerLTY` |
| 4 | 4 | 09. Distinct Unimplemented APIs & Mechanics | `api:Balance` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:PayCumulativeUpkeep` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger:Countered` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBReplace` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith MostProminentColor` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.Parent` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Discarded.TriggerController` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredBlockerLKICopy` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ValidCards` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ChoiceTitle` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Graveyard` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChosenPlayer` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredTarget` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Mill.Imprint` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:DefendingPlayerCtrl` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedRestrictions` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PumpAll.SharedKeywordsZone` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Pump.ReplaceDyingDefined` |
| 4 | 2 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Pump` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `param:SetState.IsPresent` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveArtifactTypes` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:Destroy.Defined` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `static:CantBlock` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `repeat:LoseLife.ConditionCheckSVar.expr` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:Caster` |
| 4 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Always.IsPresent` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Prevent` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `condition:splice-reads-event` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `condition:after-genericchoice` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GainOwnership` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.CorrectedSelf` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.OptionalDecider` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-mana:unread` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:Effect.Defined` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Origin` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.Destination` |
| 4 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Indestructible` |
| 4 | 3 | 01. Condition & Activation Timing Gates | `condition:after-dealdamage` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger:Unattached` |
| 4 | 1 | 10. Other Per-API Parameters | `param:DealDamage.Announce` |
| 4 | 0 | 10. Other Per-API Parameters | `param:DealDamage.ReplaceDyingDefined` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ThisDefinedAndTgts` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredBlocker` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:CheckSVar` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `param:SVarCompare` |
| 4 | 4 | 01. Condition & Activation Timing Gates | `param:ChangeZone.CheckSVar` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:Play.Amount` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-cost-only` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesTargetOnce` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UpTo` |
| 4 | 0 | 10. Other Per-API Parameters | `param:PutCounter.MaxFromEffect` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:player` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ParentTarget` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Effect.SetChosenNumber.amount` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Charm.Announce` |
| 4 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceB` |
| 4 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:defined` |
| 4 | 4 | 01. Condition & Activation Timing Gates | `token-param:Condition` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `condition:after-dig` |
| 4 | 2 | 05. Expressions, Counts & Amounts | `expr:PutCounter.CounterNum` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `shape:targetAndDefined` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Charm.Random` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `valid:powerLEX` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Defined` |
| 4 | 3 | 11. Unclassified | `phase:AddPhase.ExtraPhase` |
| 4 | 3 | 10. Other Per-API Parameters | `param:RollDice.Modifier` |
| 4 | 2 | 04. Subjects, Selectors & Targets | `valid:ChosenCardStrict` |
| 4 | 2 | 01. Condition & Activation Timing Gates | `condition:after-sacrifice` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.OptionalDecider` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Regenerate.RegenerationAbility` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `expr:MultiplyCounter.TargetMax` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.ValidCause` |
| 4 | 4 | 10. Other Per-API Parameters | `param:Explore.Num` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `condition:after-counter` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Play.ForgetRemembered` |
| 4 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `copy:exceptions` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsValidAbilities` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Untap.ShowCurrentCard` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.DefinedCards:ChosenCard` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:Untap.Defined` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdjustLandPlays` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:DungeonCompleted` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ActivateAbilityAsIfHaste` |
| 4 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentNames` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:AttackRequirement` |
| 4 | 4 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TriggerController` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetName` |
| 4 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:amount` |
| 4 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredCardLKICopy` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:zone-set` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ExileWithCounters` |
| 4 | 0 | 10. Other Per-API Parameters | `param:GainControl.AddKWs` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:NoAbilities` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredAttacker` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Fight.ReplaceDyingDefined` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceExile` |
| 4 | 0 | 01. Condition & Activation Timing Gates | `condition:EnduringStory` |
| 4 | 3 | 10. Other Per-API Parameters | `param:Protection.Gains` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `param:PutCounter.Chooser` |
| 4 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Sideboard` |
| 4 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:grant` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `replacement:BeginTurn` |
| 4 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.TokenAttacking` |
| 4 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:UnlockDoor` |
| 4 | 2 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.StaticEffect` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Targeted` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `expr:PeekAndReveal.PeekAmount` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & Self` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberTargets` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `expr:Repeat.MaxRepeat` |
| 4 | 1 | 10. Other Per-API Parameters | `param:LeaveBattlefield` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Exile` |
| 4 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZoneAll.ChangeType` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.Defined` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `targets:AddOrRemoveCounter` |
| 4 | 1 | 03. Continuous, Layers, Durations & Grants | `animate:target-count` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ExcludedDestinations` |
| 4 | 2 | 10. Other Per-API Parameters | `param:ChooseNumber.Random` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopyPermanent.Defined` |
| 4 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:operand` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.(none)` |
| 4 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.ResolvingCheck` |
| 4 | 1 | 04. Subjects, Selectors & Targets | `repeat:Pump.Defined` |
| 4 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumDef` |
| 4 | 0 | 05. Expressions, Counts & Amounts | `expr:Pump.NumAtt` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `trigger-param:Taps.ValidPlayer` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.ImprintedLKI` |
| 4 | 2 | 10. Other Per-API Parameters | `param:Pump.Radiance` |
| 4 | 3 | 04. Subjects, Selectors & Targets | `valid:DoubleFaced` |
| 4 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.WithTotalCMC` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.Targeted` |
| 4 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatTargeted` |
| 4 | 4 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsGoaded` |
| 4 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Seek.ImprintFound` |
| 4 | 1 | 11. Unclassified | `value:Clone.ChoiceZone` |
| 4 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:sVars` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `trigger:PhaseIn` |
| 4 | 3 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgSelf` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.after-iteration` |
| 4 | 3 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredTarget` |
| 4 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.ChangesController` |
| 4 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidOriginalController` |
| 4 | 0 | 04. Subjects, Selectors & Targets | `param:TapAll.Defined` |
| 4 | 4 | 05. Expressions, Counts & Amounts | `count:Devoured` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZoneAll.RememberChanged` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ValidSupportedCopy` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomCopied` |
| 4 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.RandomNum` |
| 4 | 1 | 05. Expressions, Counts & Amounts | `count:CommittedCrimeThisTurn` |
| 4 | 0 | 10. Other Per-API Parameters | `param:Phases.PhaseInOrOut` |
| 4 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnPhasedIn` |
| 4 | 4 | 08. Costs, Mana, Flow & Other Statics | `unless:per-counter` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:ChangeZone.LibraryPosition` |
| 4 | 3 | 05. Expressions, Counts & Amounts | `expr:CopySpellAbility.Amount` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidSpellAbility` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidMode` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.Separator` |
| 3 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.DefinedPiles` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Battlefield` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.RememberedController` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.GameActivationLimit` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamage` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `targets:MoveCounter` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:MoveCounter.ValidSource` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `count:LastStateGraveyardWithFallback` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:ChangeZone.ConditionCheckSVar` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredBlockerLKICopy` |
| 3 | 1 | 10. Other Per-API Parameters | `param:PutCounterAll.Placer` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Pump.RandomKeyword` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Saddled` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NonBasicSpell` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LockInText` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:flash-cost-only` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Collected` |
| 3 | 0 | 10. Other Per-API Parameters | `param:AddColor` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantPayLife` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `keyword:Enchant:Creature.IsRemembered:creature put onto the battlefield with CARDNAME` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `count:TargetedController` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Branch.TgtZone` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Imprinted` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithTotalCMC` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.TriggeredCounterMap` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LibraryPositionAlternative` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSourceController` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclaredOneTarget.AttackedTarget` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Graveyard` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:2` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Pump.ConditionPhases` |
| 3 | 2 | 10. Other Per-API Parameters | `param:CopyPermanent.AddColors` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `repeat:DealDamage.Defined` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `param:Destroy.CheckSVar` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-shape` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Name` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterAddedOnce.FirstTime` |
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
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Enlisted` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.Separator` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Self & Targeted-without-target` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:ChoosePlayer.ValidTgts` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.IsSingleTarget` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:CounterAddedAll` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:Activations` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `count:PlayerCountPropertyYou` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:YourTurns` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:attacking Opponent` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Pump.CanBlockAny` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `param:Draw.CheckSVar` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `param:Shuffle.ValidTgts` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Discard<1/Card>` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantCrew` |
| 3 | 2 | 01. Condition & Activation Timing Gates | `param:IsPresent` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:reveal` |
| 3 | 3 | 10. Other Per-API Parameters | `param:DealDamage.Radiance` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.RememberedController` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountRemembered` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredTargetLKICopy` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:Spell` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.AddCounters` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:Effect.Targeted` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.Destroy` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Exactly` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `defined:Debuff` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:cmcLTX` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.RevealTitle` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.Secretly` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Bargained` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterNumPerDefined` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Exiled` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:condition` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.IsPresent` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:Draw.TargetedPlayer` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AttachedTo` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSource` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AllowRepeats` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GainLifeYou` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackIfHaste` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceColorless` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCopied` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.AmountFromVotes` |
| 3 | 3 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Destroy` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SameNameAsEach` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRegeneration` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Valid Creature.TargetedPlayerCtrl` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ExiledWithSource` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:RevealedCards` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustTarget` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Destroyed` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:MustAttack` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `expr:MakeCard.Amount` |
| 3 | 0 | 10. Other Per-API Parameters | `param:AddToughness` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.PlayerChoices` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DealDamage.CardChoices` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ValidZone` |
| 3 | 1 | 10. Other Per-API Parameters | `param:TargetsWithDefinedController` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ChooseSource.RememberChosen` |
| 3 | 2 | 11. Unclassified | `trigger-cost:ExileFromGrave<1/CARDNAME>` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteCard` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.Targeted` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:ChangeText.Duration` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.SetMaxHandSize` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:UntapAll.Defined` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedPlayerCtrl` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.EnchantedBy` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberEach` |
| 3 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:Continuous` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEventDmg` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredTargetController` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.PresentZone` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:PresentCompare` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Stack` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.ParentTarget` |
| 3 | 1 | 10. Other Per-API Parameters | `param:Phases.AllValid` |
| 3 | 0 | 11. Unclassified | `granted:unless:cost:DefinedCost_Self` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredSourceLKICopy` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:EnchantedControllerCtrl` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:ActivationPhases` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.TriggerZones` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `expr:TargetMin` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetPower` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.AddTypes` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `param:CopySpellAbility.SetToughness` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:TwoPiles.ValidTgts` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `count:Presence_Dragon` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedPlayer` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:StoreSVar.ValidTgts` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Valid` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MinTotalCMC` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `valid:leastPower` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidTgts` |
| 3 | 3 | 10. Other Per-API Parameters | `param:Scry.Optional` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:attacking TriggeredAttackedTarget` |
| 3 | 3 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.AdventureCard` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:TopLibrary` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Hand` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:RememberedPlayerCtrl` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetValidTargeting` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredCardOwner` |
| 3 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:IsRenowned` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Vote` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberForCounter` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.DBCopy` |
| 3 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.RemoveConditionSVar` |
| 3 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<4>` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeLifeVariant` |
| 3 | 1 | 10. Other Per-API Parameters | `param:DealDamage.TargetsAtRandom` |
| 3 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChooseEvenOdd` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.SelectPrompt` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RemoveCreatureTypes` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceW` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `param:Charm.Chooser` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionDefined` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `targets:DestroyAll` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Effect.OpponentTurn` |
| 3 | 3 | 01. Condition & Activation Timing Gates | `condition:after-changezoneall` |
| 3 | 0 | 11. Unclassified | `granted:defined:PutCounter.OriginalHost` |
| 3 | 3 | 11. Unclassified | `trigger-cost:X R` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.expr` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:cond:zone:Hand` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:Produced` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBReveal` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:SaddledThisTurn` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZoneAll.CheckSVar` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.Amount.expr` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.RememberChanged` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Effect.StaticAbilities.expr` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `defined:Play.TopOfLibrary` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Chosen` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:blockedThisTurn` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `condition:Remembered-without-producer` |
| 3 | 3 | 11. Unclassified | `trigger-cost:tapXType<1/Card.Self/CARDNAME>` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreHexproof` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Player.IsRemembered` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Incubate.Times` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `count:ManaPool:All` |
| 3 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.EachBasicType` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `trigger:Connives` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredTarget` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.Mode` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:Counter.TriggeredSourceSA` |
| 3 | 1 | 11. Unclassified | `choosenumber:bounds` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlay` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:TargetOnly.TargetsWithDefinedController` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `repeat:Attach.Defined` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.FirstTime` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:powerLEY` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredSourceLKICopy` |
| 3 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:look-at-private` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetType` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.YouCtrl` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Bargain` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Library` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredSources` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.IsPresent` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:ManaRestriction` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.TargetedCard` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredNewCardLKICopy` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ChangeSingleTarget` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Hand` |
| 3 | 3 | 09. Distinct Unimplemented APIs & Mechanics | `api:BidLife` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:Tapped` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopyPermanent.Controller` |
| 3 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.CARDNAME can't block.` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Chooser` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Choices` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `delayed:Condition` |
| 3 | 0 | 10. Other Per-API Parameters | `param:AllValid` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeController` |
| 3 | 0 | 11. Unclassified | `zone-keyword:Improvise` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Highest` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:flash` |
| 3 | 3 | 11. Unclassified | `trigger-cost:Discard<0/Hand>` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidActivatingPlayer` |
| 3 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ValidSA` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Library` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Effect.Forecast` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.MirrorStrikeDmg` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesOfDefined` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `defined:PreventDamage` |
| 3 | 2 | 11. Unclassified | `trigger-cost:tapXType<2/Creature>` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredSpellAbility` |
| 3 | 2 | 10. Other Per-API Parameters | `param:Sacrifice.ConditionNotPresent` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.TopOfLibrary` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.ChangeNum` |
| 3 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Double team` |
| 3 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:types` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:CopyPermanent.WithCountersType` |
| 3 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Prevent` |
| 3 | 1 | 05. Expressions, Counts & Amounts | `count:StartingPlayer` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsAttackers` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:SeekAll` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedKeywordsZone` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Pump.SharedRestrictions` |
| 3 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:library-position` |
| 3 | 0 | 10. Other Per-API Parameters | `param:PutCounter.EachExistingCounter` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `valid:Spell` |
| 3 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.TargetRestriction` |
| 3 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted.ExiledWithSource` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PayLife` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `trigger:MilledAll` |
| 3 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.TargetValidTargeting` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.(none)` |
| 3 | 3 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.RememberedCard` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<1/Card>` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:ChosenColor` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.ForgetChanged` |
| 3 | 1 | 04. Subjects, Selectors & Targets | `valid:hasManaAbility` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.Remembered-without-producer` |
| 3 | 0 | 11. Unclassified | `choosedirection:unused` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rebound` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `type:AllNonBasicLandType` |
| 3 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:Clone` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoLooking` |
| 3 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:found-destination` |
| 3 | 1 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$ChromaSource` |
| 3 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Always.LifeTotal` |
| 3 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:Always.LifeAmount` |
| 3 | 0 | 10. Other Per-API Parameters | `param:Phases.WontPhaseInNormal` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:PeekAndReveal.RememberRevealed` |
| 3 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEnchanted` |
| 3 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Targeted` |
| 3 | 3 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.RLoseLife` |
| 3 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.CheckDefinedPlayer` |
| 3 | 2 | 04. Subjects, Selectors & Targets | `valid:toughnessLTX` |
| 3 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.UnlessPayer` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `param:Clash.ValidTgts` |
| 3 | 3 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithSameCreatureType` |
| 3 | 3 | 10. Other Per-API Parameters | `param:AddPhase.ConditionFirstCombat` |
| 3 | 0 | 11. Unclassified | `granted:defined:ChangeZone.OriginalHost` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.PresentZone` |
| 3 | 2 | 05. Expressions, Counts & Amounts | `amount:X` |
| 3 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:LandPlayed.Static` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:RememberedPlayerOwn` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ForgetOtherRemembered` |
| 3 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDown` |
| 3 | 3 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:ExileFromGrave` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `expr:ChangeZoneAll.TargetMax` |
| 3 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Drawn.ValidPlayer` |
| 3 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You` |
| 3 | 3 | 05. Expressions, Counts & Amounts | `amount:UrzaAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.ValidDestination` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-param:AbilityTriggered.TriggeredOwnAbility` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.Opponent:each of your opponents` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Pump.OptionQuestion` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.UnlessPayer` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:MostProminentCreatureTypeInLibrary` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountOther` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageReplace` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<5>` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.nested-condition` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Destroy.ForgetOtherTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.TriggeredSourceSA` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveCounterAll.ValidZone` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.TriggerZones` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:FlipCoin.ActivationPhases` |
| 2 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ActivationAfterBlockers` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.SetChosenPlayer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomesPlotted` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:foretold` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlayPlayer` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsCards` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `cda:duplicate` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredPlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Branch.TargetType` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceType` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MorphChoice` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:MultiplyCounter.TriggeredSourceLKICopy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.Imprinted` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.CheckSVar` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:Pump.Condition` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:EnchantedBy Aura.YouCtrl` |
| 2 | 2 | 11. Unclassified | `trigger-cost:PutCardToLibFromGrave<1/-1/Sorcery;Instant>` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attach:targets` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeText.ChangeTypeWord` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PlayerTurn` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.PresentZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.IsPresent` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith Remembered.ExiledWithSource` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ExileTop` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:BorderColorSilver` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<3>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.Targeted` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.IsRemembered` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Clone.AddTriggers` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:Madness` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Mana.CombatMana` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.NextTurnForEachPlayer` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.ChosenCardStrict` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `param:LoseLife.NumCards` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ImmediateTrigger.Secondary` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `targets:TargetOnly.Origin` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Origin` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Pump.ThisDefinedAndTgts` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.remembers-player` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static:CantPreventDamage:param:CheckSVar` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:EffectZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `static:CantPreventDamage:param:SVarCompare` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:source:Spell.Self` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Exile` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-mana:param:IsPresent` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Targeted.!ChosenCard` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/Card.TopGraveyardCreature>` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:MostProminentCreatureType` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CanTargetOtherCondition` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attacking ChosenPlayer` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Remembered-without-producer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.UnchosenPile.expr` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChoosePlayer.Choices` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:TwoPiles.ChosenPile.expr` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `expr:CopyPermanent.SetPower` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `expr:CopyPermanent.SetToughness` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredAttacker` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceGraveyardValid` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Pump.RememberTargets` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellAbilityCast.TargetsValid` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredCard` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTargetedPlayer` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:SetLife.LifeAmount.expr` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:Curse` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberPut-with-Optional` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetMin` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.expr` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.Support` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.PresentCompare` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveArtifactTypes` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:Spawner>Sacrificed` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealedDraw` |
| 2 | 2 | 10. Other Per-API Parameters | `param:PutCounter.RemovePhase` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTargetedUntaps` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `repeat:Draw.ConditionCheckSVar.expr` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Sacrifice.RememberSacrificed` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCardOwner` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:DealDamage.TargetsWithDefinedController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedLKI` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:1` |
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
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:greatestRememberedCMC` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredDefendingPlayer & You` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.LibraryPosition` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantSacrifice` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckSVar` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:SacrificedOnce` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.PlayerTurn` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Command` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Saddled` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.ThisTargetedPlayer` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:2` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Clash.RememberClasher` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ParentTarget` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Activation` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.AttachedTo TriggeredCardLKICopy.Equipment` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionCheckSVar` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:GameDrawn` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `selector:Yanling` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Shuffle.ConditionCheckSVar` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FromBottom` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:cmcEQY` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DiscardOne` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Commander` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Command` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Effect.UnlessAI` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Surveil.RememberMoved` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ShowCardToActivator` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Phases.AnyNumber` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:FlipOntoBattlefield` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.nested` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:CopySpellAbility.RememberCopies` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTarget` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:Pump.RememberPumped` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:RemoveAnyCounter<1/Any/Permanent>` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VotePlayer` |
| 2 | 2 | 11. Unclassified | `trigger-cost:tapXType<1/Citizen.Other>` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.ExiledWithSource` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TgtZone` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.ValidStack Spell.IsRemembered` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Exploit` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.NumLoyaltyAct` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TgtZone` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseCard.TargetMin` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:targets` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `param:PumpAll.Defined` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith TriggeredAttacker` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:greatestPowerControlledByTargeted` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.XColor` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredAttackingPlayer` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-draw` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ForetellAnyTurn` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Foretelling` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.VoteMessage` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Vote.VoteSubAbility` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.SourceController` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberTargets` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attackingAlone` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AlternateCost` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:GenericChoice.TgtZone` |
| 2 | 2 | 10. Other Per-API Parameters | `param:GenericChoice.Secretly` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Discover` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.OptionalDecider` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Player.EnchantedBy` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `token-owner:TriggeredAttackingPlayer` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Player.EnchantedBy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE5` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownToughness` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownSetType` |
| 2 | 0 | 10. Other Per-API Parameters | `param:SetState.FaceDownPower` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:ThisTurnCast` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbilityTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainControl.TriggeredSpellAbilityTargets` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttackUnless` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.ValidLibrary Creature.TopLibrary_Creature+YouCtrl` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:Effect.AtEOT` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-makecard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.OptionQuestion` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:Combo Any` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.TriggerZones` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:OwnedBy EnchantedController` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Clone.CloneTarget` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:TapAll` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceU` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Sacrifice.ValidCard` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.ThisTargetedPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcOdd` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.WithTotalPower` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Discard<0/Hand>` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetMin` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Dig.RememberMovedToZone` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedController` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Unimprint` |
| 2 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.ChooseOrder:targeted` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDamage` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:Connive.Targeted` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AddStaticAbilities` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RevealOptional` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.Phase` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.ParentTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ParentTargetedController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.Secondary` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-storesvar` |
| 2 | 0 | 10. Other Per-API Parameters | `param:StoreSVar.XColor` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Targeted` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ActivateAbility` |
| 2 | 2 | 10. Other Per-API Parameters | `param:AddOrRemoveCounter.EachExistingCounter` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ManaConversion` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RevealHand.ImprintRevealed` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Pump.LeaveBattlefield` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.isCastFaceDown` |
| 2 | 0 | 11. Unclassified | `zone-keyword:Foretell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:source:Spell` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:zone:Stack` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:EACH Creature` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.StartingWith` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.DoubleCounters` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ParentTarget & Targeted` |
| 2 | 1 | 10. Other Per-API Parameters | `param:PutCounterAll.ValidZone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:ControllerControlsIsland` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:Dig.ChangeNum` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+prowled` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouDontOwn+YouCtrl` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `condition:after-token` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.SVarCompare` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:IsRemembered & Land.YouOwn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RedirectDmg` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:Debuff.Permanent` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.TriggeredDefendingPlayer` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Vote.EachVote` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredBlockerLKICopy` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromHand<1/CARDNAME>` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredAttackingPlayer` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:AttackersDeclared.CheckDefinedPlayer` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:LifeLostAll` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:effect-zone.Command` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Sacrificed` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.SVarCompare` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:powerGTY` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+YouCtrl+powerGTY` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.You` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:SacrificeAll.ConditionCheckSVar` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Investigated` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:PhaseOut` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseOut` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.Remembered` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<X>` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Foretold` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ExiledByYou` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:CollectEvidence` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.Condition` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSourceLKICopy` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceTitle` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.(none)` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `repeat:PutCounter.Chooser` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ImprintCards` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.TargetedPlayer` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:ChooseCard.Amount` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Random` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.DividedRandomly` |
| 2 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionNotPresent` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.OppNonRememberedController` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Melee` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy ChoosingPlayer` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `count:EnchantedControllerCreatures` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardLKI` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:damage-in-same-resolve` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-destroy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockingRemembered` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:IncreaseCost` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackingPlayer` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.AttackingPlayer` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Firebending:2` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.PutCounter` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Remembered.Creature` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Prevent` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.YouCtrl` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredTargetController` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Card.TriggeredSource/that creature>` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Activated.Equip` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:ReorderZone` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Battlefield` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.NumCards.after-effect` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.TriggerController` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.DefinedPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:ChangeZone.Chooser` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.LeaveBattlefield` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Effect.RememberObjects` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:TopOfLibrary` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.CardOwner` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature+YouCtrl` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TargetsWithSharedTypes` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:3` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:SwitchBlock` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `targets:Goad.defined` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Manifest.Shuffle` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostLife` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMoreLifeThanEachOther` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DelayedTrigger.RememberObjects` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:DiscardedThisTurn` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.WithCountersType` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Decayed` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.StrictAmount` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:ChosenType` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-exchangecontrol` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:MakeCard.CheckSVar` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:MakeCard.SVarCompare` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeX` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `Triggered.OppCtrl` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.Imprint` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Prevent all damage that would be dealt to CARDNAME.` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Milled` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBCounter` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.ParentTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:blockedByValidThisTurn ParentTarget` |
| 2 | 1 | 10. Other Per-API Parameters | `param:FlipCoin.Flipper` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:FlipCoin.RememberNumber` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayReduceCost` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.EquippedBy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `Creature.blockedBySourceLKI` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Card.Self` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForceReveal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DefinedExiler` |
| 2 | 0 | 10. Other Per-API Parameters | `param:RemoveCardTypes` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Player.IsRemembered` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Counter.DestroyPermanent` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.RandomOrder` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberLKI` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.nothing-remembered` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:set-shape` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Seek.DefinedCards` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `token-param:RememberSource` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTZ` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredCard` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.HalfCounters` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Attacking` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SplitDamage` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberAll` |
| 2 | 2 | 11. Unclassified | `mana-x:X Any` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesNameWith Remembered` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Goad.RememberGoaded` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgPlusX` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredCardOpponent` |
| 2 | 0 | 11. Unclassified | `granted:defined:OriginalHost` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:grant:static-param:Continuous.AddTrigger` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCardController` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgMe` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberObjects` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger:AttackerBlockedOnce` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:Adventure` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:CanEnchantEquippedBy` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.IsRemembered` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Exile` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChooseCard.ForgetChosen` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:attackersBandedWith` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Special LastNotedType` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounter.RememberCostMana` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsTriggerAbsOf` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQX` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:OwnedBy TargetedController` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:Dig.Condition` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `repeat:DamageAll.ValidPlayers` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DamageAll.ValidCards` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:WithCountersType` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:WithCountersAmount` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.ForgetObjects` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:CanBeEnchantedBy` |
| 2 | 0 | 11. Unclassified | `You` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `trigger-param:DamageDoneOnce.DamageAmount` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Draw.NonBasicSpell` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.TargetedPlayer` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:Transformed` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:FlipCoin.TgtZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.TargetType` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `param:RollDice.Amount` |
| 2 | 2 | 10. Other Per-API Parameters | `param:CopySpellAbility.DefinedTarget` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredCard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithMayLook` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AllColors` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.SpellAbilityCast` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.AnySupportedCard` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomCopied` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredAttackers` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredAttackers` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantSacrifice` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-copypermanent` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBTap` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnMoved.Graveyard` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBTrigger` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Remembered` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `shape:noTarget` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberPlayed` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:SpellAbilityCast.ValidCard` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:sneaked` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:!dealtDamagetoAny` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeCombatants.Remembered` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith` |
| 2 | 0 | 11. Unclassified | `granted:api:ManaReflected` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ManaReflected` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonVehicle` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:Clone.Choices` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:PeekAndReveal.Defined` |
| 2 | 2 | 10. Other Per-API Parameters | `param:TargetOnly.ValidAfterStack` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.DestZone2Optional` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CanBlockAmount` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:X` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy DelayTriggerRemembered` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy Player.TriggeredTarget` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:$CardTypesPermanent` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.ParentTarget` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Creature>` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `param:ChangeZone.NumCards` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.ChoiceZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Manifest.Choices` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `attach:chooser` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:LeftBattlefieldThisTurn` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+powerGTbasePower` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveLibrary` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Hidden` |
| 2 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.UpcomingTurn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.UpcomingTurn` |
| 2 | 2 | 10. Other Per-API Parameters | `param:DealDamage.NonBasicSpell` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:DrawFromBottom` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:LoseLife.RememberTargets` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.Remembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:LoseLife.ForgetOtherTargets` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.cost` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Poison.Num` |
| 2 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Tap` |
| 2 | 1 | 10. Other Per-API Parameters | `param:GenericChoice.Guess` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.Draw` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:Pump.ValidCard` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Self & Targeted` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredSpellAbilityTargets` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CombatDamageNegatePower` |
| 2 | 0 | 11. Unclassified | `CantBeActivated` |
| 2 | 0 | 11. Unclassified | `CantAttack` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:MilledOnce` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `repeat:Animate.Defined` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `repeat:GainLife.LifeAmount.expr` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:Equipped$CardCounters` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo You` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:ThisTurnCast_Card` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.PresentZone` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainsAbilitiesLimitPerTurn` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:TwoPiles.RememberChosen` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Activator` |
| 2 | 2 | 09. Distinct Unimplemented APIs & Mechanics | `api:EndCombatPhase` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.TokenAttacking` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeBeamedUp` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Battle cry` |
| 2 | 1 | 10. Other Per-API Parameters | `param:DealDamage.OptionalDecider` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.equalPT+YouCtrl` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetingPlayer` |
| 2 | 1 | 05. Expressions, Counts & Amounts | `count:MostCardName` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionTargetsSingleTarget` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionCheckSVar` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.OneOff` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CountersRemain` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:EACH Creature & Land` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTarget` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `valid:BottomLibrary` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPlayerContains` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPlayerDefined` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceAny` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:CopyPermanent.RememberTokens` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ActivationPhases` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingYouOrYourPW` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredAttackerLKICopy` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:GainLife.TargetedOwner` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.Static` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.NumDmg.after-effect` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.ActivationZone` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.stack` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:prowled` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterAddedOnce.TriggerZones` |
| 2 | 1 | 11. Unclassified | `choosesource:choices` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Activation` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Creature` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.OrOtherConditionSVarCompare` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZoneAll.Static` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceR` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceG` |
| 2 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ExcludedOrigins` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:LoseLife.LifeAmount` |
| 2 | 0 | 11. Unclassified | `granted:defined:Attach.OriginalHost` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Enchanted` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:PumpAll.PumpZone` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBImmediateTrigger` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-revealhand` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.DefinedCards` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQChosen` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceThrice` |
| 2 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.WithCountersAmount` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:PutCounter.ConditionPresent2` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:StaticCommandCheckSVar` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:StaticCommandCheck` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:StaticCommandSVarCompare` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `count:Night` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Battlefield` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:color-shape` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TriggeredSpellAbility` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredSpellAbilityTargets` |
| 2 | 2 | 10. Other Per-API Parameters | `param:GenericChoice.DamageMap` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberAffected` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-mana:effect` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.wasDealtExcessDamageThisTurn` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.Placer` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Protection.Choser` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.Flipper` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.AllCards` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:FlipCoin.HeadsSubAbility.expr` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.FoundLibraryPosition` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:RepeatEach.ActivationZone` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacEachValid` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Clone.CloneZone` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `param:NameCard.ValidTgts` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.ValidCards` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Exile` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Tap.Forecast` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Targeted & SacrificedCards` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.CheckSVar` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:Scry.Condition` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ChangeCombatants.Attacking` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PeekAndReveal.ImprintRevealed` |
| 2 | 0 | 10. Other Per-API Parameters | `param:TapAll.TapperController` |
| 2 | 1 | 10. Other Per-API Parameters | `param:TargetsAtRandom` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-putcounter` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.RememberSearcher` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.Opponent.!IsRemembered` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.ExiledWithSourceLKI` |
| 2 | 2 | 10. Other Per-API Parameters | `param:TargetsWithRelatedProperty` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionLifeTotal` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionLifeAmount` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZoneAll.AtEOT` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:CounterTypeAddedAll` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AttachAfter` |
| 2 | 2 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ManaConversion` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `grants:Abilities.restricted` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RememberObjects` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `param:UntapAll.CheckSVar` |
| 2 | 2 | 05. Expressions, Counts & Amounts | `expr:AddTurn.NumTurns` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:hasNonManaActivatedAbility` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.with-ValidTgts` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attacks.PresentCompare` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+surged` |
| 2 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Dig.Imprint` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `newController:Targeted` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:BecomeRenowned` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Permanent.YouCtrl` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TargetedController` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger:Evolved` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Draw<1/Player.Activator>` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:GainLife:Player.Other` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `defined:Counter.ValidStack Spell.Other` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionCheckSVar` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Fight.ExcessSVar` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:Fight.ExcessSVarCondition` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Attacker` |
| 2 | 2 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.FirstTime` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenTypes` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:TokenColors` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `param:NameCard.ConditionCheckSVar` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Battlefield` |
| 2 | 0 | 11. Unclassified | `zone-keyword:Ninjutsu` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:ManaRestriction` |
| 2 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.ConditionZone` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `condition:after-diguntil` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.ValidTgts` |
| 2 | 1 | 01. Condition & Activation Timing Gates | `repeat:ChangeZone.ConditionCheckSVar.expr` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Phases` |
| 2 | 2 | 03. Continuous, Layers, Durations & Grants | `colors:All` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+PromisedGift` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantGainLife` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.DamagedBy Equipped` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.ParentTarget` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:PlayerMustAttack` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Draw.OptionalDecider` |
| 2 | 0 | 05. Expressions, Counts & Amounts | `expr:Investigate.Num` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `token-owner:RememberedOwner` |
| 2 | 1 | 10. Other Per-API Parameters | `param:Clone.GainThisAbility` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:EnteredUnder You` |
| 2 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Bands with other` |
| 2 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Battlefield` |
| 2 | 2 | 10. Other Per-API Parameters | `param:ChooseCard.WithDifferentPowers` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Instant` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted-without-target` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Draw.Forecast` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.remembers` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:Nothing.Defined` |
| 2 | 0 | 02. Context: Remembered / LKI / Triggered | `Triggered` |
| 2 | 2 | 10. Other Per-API Parameters | `param:Pump.Forecast` |
| 2 | 0 | 11. Unclassified | `Creature` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:effect-zone.Command` |
| 2 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:ValidKeyword` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static:TapPowerValue:ValidSA$ Activated.Station` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeZoneAll.DefinedPlayer` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `static:CanAttackDefender` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `valid:milledThisTurn` |
| 2 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.TriggerController` |
| 2 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Effect` |
| 2 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPhaseIn` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.Targeted` |
| 2 | 0 | 10. Other Per-API Parameters | `param:Draw.Upto` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self` |
| 2 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownSetType` |
| 2 | 2 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/M1M1/Creature.YouCtrl/a creature you control>` |
| 2 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+lifeEQX` |
| 2 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `attribute:Harnessed` |
| 2 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Phase.CheckDefinedPlayer` |
| 2 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.TargetedController` |
| 2 | 2 | 02. Context: Remembered / LKI / Triggered | `valid:blockedBySourceLKI` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:Destroy.Condition` |
| 2 | 2 | 01. Condition & Activation Timing Gates | `param:PumpAll.CheckSVar` |
| 2 | 2 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Convoked` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:withTypeCycling` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/M1M1>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredPlayer>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validTarget:Player` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Dalek` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:TargetedOrController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:RememberedController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBy Creature.Pirate GE3` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Attacks.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Mentored` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ReverseTurnOrder` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:MultiplyCounter.You` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Return<1/CARDNAME>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Hand` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameAetherSearcher` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Afterlife:1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Animate.TriggeredBlockerLKICopy` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.Teamwork` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:PutCounterAll.RememberPut` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.numTargets EQ1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Branch.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Branch.TargetMin` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeSuspected` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ConditionNotPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo Creature.IsRemembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.RandomKWNum` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AladdinDraw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.ActivatorThisTurnCastEach` |
| 1 | 0 | 11. Unclassified | `Otter.!CastSaSource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.Destination` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddTurn.NonBasicSpell` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.AttackersDeclared` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.TriggerZones` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.AttackingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidExile Card.Creature+YouOwn+counters_GE1_MEMORY` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:Devotion` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-explore` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Miracle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceZone` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Scry.ScryNum` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.You & TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.attackedBySourceThisTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantChangeDayTime` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:param:cmcGT` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Party` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Party` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:Angrath` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DestroyAll.RememberAllObjects` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!sharesCardTypeWith Remembered` |
| 1 | 0 | 11. Unclassified | `granted:valid:NotDefinedOriginalHost` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Untap.ConditionZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FromDraftNotes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.FromDraftNotes` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromGrave<1/-1/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setHML` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredCardOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:YouCtrl$CardTypes` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.MorphChoice` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddAllCreatureTypes` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+enlistedThisCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.CounterMapValues` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.IsRenowned+YouCtrl` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Encore:CardManaCost` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Dig.StaticEffect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.RememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberTargets` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerObjectsSpellAbilityTargets` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Land.OppCtrl+ControllerControlsMoreLand` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForPeace` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.NotedForWar` |
| 1 | 0 | 11. Unclassified | `granted:count:OriginalHost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:SacrificeAll.Controller` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<X/Permanent>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:SearchedLibrary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Tutor` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.TriggeredAttackingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:GW` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:player` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mana.AddsKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.OrString` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flash` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonShark` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Attach.Valid Dwarf.YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo TriggeredAttackerLKICopy` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ConditionPhases` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EquippedByEnchanted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeText.ForbiddenNewTypes` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:Pump.CounterNum` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mill<4>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredSourceSAController` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.PresentCompare` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Spells and abilities you control can't cause you to search your library.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:PayLife.ExileTop` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Evoke` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Assimilate.TargetsForEachPlayer` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:1` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-CreatureInTargetedDeck` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChooseType.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `target:ambiguous` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Animate.Targeted-without-target` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Charm.XColor` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$DifferentCardManaCost` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredCardLKICopy.Spider` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.CardController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.RelativeTarget` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:choices-parent-target` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Assembly-Worker` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreShroud` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.ValidSAonCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ElementalBend` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `param:DealDamage.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.OnlyNewKind` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnDefined` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ProtectionAll.Condition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Cascade.DBLand` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidLibrary` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromGame` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<3/Creature>` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Annihilator:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Amass.Defined` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.ConditionManaNotSpent` |
| 1 | 0 | 11. Unclassified | `trigger-cost:X W U U` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.YourTeam` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Draw.UnlessPayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.ChosenType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.ChosenType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.XMax` |
| 1 | 0 | 11. Unclassified | `Creature.blocking+IsGoaded` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.attacking+IsGoaded` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Cumulative upkeep:1` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Vehicle.CrewedBySourceThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.PlusRoll` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.blockingSource` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Creature.NotedType` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedByTarget` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:ConditionPresent2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:BottomLibrary_Creature` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseCT` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Read ahead` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.UnlessAI` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:ChosenType.Snow:Snow ChosenType` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Flanking` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:PresentDefined` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.AnnounceType` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy NextOpponentToYourLeft` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `token-owner:DelayTriggerRememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.SacrificeAll` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.Token` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Protection.Radiance` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.ParentTarget.attacking` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:ReduceCost` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedNonTriggeredTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Permanent.token/token>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:PutCounter.Condition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ImmediateTrigger.ValidTgts` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Collected` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsWithDifferentNames` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `expr:StoreSVar.Triggered` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:AdventureCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Cycled.TriggerZones` |
| 1 | 0 | 11. Unclassified | `Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ChosenColor:chosenColor:Aura.ControlledBy Player.PlayerUID_HostCardControllerUID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:untapYType<1/Land.OppCtrl/land>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.IgnoreLower` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RollDice.ActivationPhases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Play.Condition` |
| 1 | 0 | 11. Unclassified | `granted:static:mode.Continuous` |
| 1 | 0 | 11. Unclassified | `granted:valid:Mana.Player` |
| 1 | 0 | 11. Unclassified | `granted:defined:Mana.Targeted` |
| 1 | 0 | 11. Unclassified | `granted:param:Effect.EffectOwner` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Adapt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CanAdapt` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Elf>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RevealHand.Spawner>TriggeredTarget` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredSourceSAController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Count$CountersRemovedThisTurn ENERGY You` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TotalDamageThisTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.XMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.ActivePlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Blinkmoth` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Card` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.LoseTwice` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:3` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 R\NumTimes>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `attach:curse` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgYou` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.TriggerZones` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-mill` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveNonManaAbilities` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:X:::XAlternative$ Number$ConvertedManaCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithCounters` |
| 1 | 0 | 11. Unclassified | `granted:param:Play.WithoutManaCost` |
| 1 | 0 | 11. Unclassified | `granted:param:Play.PlayCost` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Hero` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredCard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:CounterPlayerAddedAll.ValidObjectToSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidObject.` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Amass.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.ValidStack SpellAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:RemoveCounter.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsPermanent.namedBonder's Ornament` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:ChangeZoneAll.ChangeNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileFromLibInstead` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantRegenerate` |
| 1 | 0 | 11. Unclassified | `granted:static:CantRegenerate:card:DamagedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.NamedCard+OwnedBy Player.Chosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.Chosen` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Mill.UnlessAI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorBlack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorSilver` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.BorderColorWhite` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.SnowSpentForCardsColor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+withMoreLandsThanYou` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:TopGraveyard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantTransform` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.Player.OpponentOf TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.Player.OpponentOf TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:SharesCMCWith TriggeredCard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ImpactCounters` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVote` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Sacrifice.SacValid` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddMana<1/R>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:AttachedTo Creature.EquippedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Animate.TargetMin` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dealdamage` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `duration:UntilEndOfCombatYourNextTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:canProduceManaColor Colorless` |
| 1 | 0 | 11. Unclassified | `granted:param:DelayedTrigger.OptionalDecider` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopySpellAbility.Spawner>TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredAttackedTarget` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.AltChoiceForEach` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:PermanentNoncreature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.TargetedOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LosesGame.TargetedOwner` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.ChoiceOptional` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillTwice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredCardController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GenericChoice.Player.Chosen` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GenericChoice.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:CounterRemovedOnce.Static` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromHand<1/Card>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt to CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManaAdded` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredDefendingPlayer` |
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
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.ChoiceZone` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:param:ChangeZone.Amount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ChooseP` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.!ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Valid Creature.YouCtrl+Other` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<2/Artifact;Creature/artifacts and/or creatures>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:TargetOnly.Mandatory` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ManeuverDmg` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ThisTargetedCard & ThisTargetedPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.XAnnounceTitle` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.FirstTime` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidObject.Creature.Other+nonKree` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredObject` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CardManaCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:Remembered` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ValidSideboard` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CaromDmg` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/Card>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<3/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.withMoreLandsThanYou` |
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
| 1 | 0 | 11. Unclassified | `zone-keyword:Rebound` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Spell.Flashback` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Flashback` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NoRegenValid` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:IsSaddled` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-dig` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlockedByCreature.ValidBlocked` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Fabricate:1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.SubsForEach` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.NoteDoubles` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:conversion.White->AnyColor nonWhite<-C` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseCard.EachDifferentPower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.TriggeredSourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredSourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith ValidExile Card.ExiledWithSource` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:MayPlay:valid:sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.YouOwn+sharesCardTypeWith Imprinted.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:AffectedX` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSameStoredRolls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.RerollResults` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.StoreResults` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DistinctUnlockedDoors` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Clone.AddStaticAbilities` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Protection from black` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Targeted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQY` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:+X` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Blight` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Blight.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Blight` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageSourceInstead` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RollDice.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Player.Opponent+IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RollDice.RememberHighestPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.ConditionSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredCardLKIController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:tapXType<1/Card.TriggeredCard/that card>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Special EachColoredManaSymbol_Milled` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeTargets.Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.RandomTargetRestriction` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.Random` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:FlippedCoinOnce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Notify` |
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
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:ChangeZone.Duration` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.Adamant` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:AdvanceCrank` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ValidBattlefield` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddReplacementEffect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesPermanentTypeWith` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ConditionYouCastThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.ConditionPhases` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.prepared` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEnchanted` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:!TriggeredNewCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberChanged` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.RememberedOwner` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Attacks.IsPresent` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `static:OptionalAttackCost:param:OptionalAttackCost.IsPresent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageCreature` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from NotCommanderColorID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Permanent>` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.LibraryPosition` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CastSinceBeginningOfYourLastTurn_Card` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:PumpAll.Condition` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:CardManaCost ExileFromGrave<3/Card.Other/other>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy TriggeredCardController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetingPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredAttacker` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExileFromGrave<1/Card.TriggeredCards>` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Unearth:5` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Proliferate.ActivationLimit` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Self & Spawner>TriggeredAttackerLKICopy` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Discover.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PutOnEachOther` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.ChangeValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Forage` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:XMin` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ConditionZone` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AnnounceTitle` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:RemoveCounterAll.CounterNum` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Destroy.ConditionCheckSVar` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Card.YouOwn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.Transformed+YouCtrl` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:StoreSVar.Count` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.Duration` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Offspring:1` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.TriggerZones` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ValidExile Card.ExiledWithSource+nonLand` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Clone.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Clone.ConditionSVarCompare` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Mill.SourceController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:AttackerUnblockedOnce` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.CracklingEgress` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.ETBYourCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy RememberedController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.FirstTime` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberAmount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExileAnyGrave<1/Card.TriggeredCard>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:CastSA>Collected` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith TopOfLibrary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!CardOwner` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ThisTurnEntered_Graveyard_from_Library_Card` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileTop` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Creature.OppCtrl:creatures your opponents control` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:CollectEvidence<3>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWithAll Tapped` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo ColorID` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DamageAll.XColor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.UniqueType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:lowestCMC` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeControlVariant` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredAttackingPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Discover.ActivationLimit` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CardBasePower` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.AddSVars` |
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
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownSetType` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownToughness` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.FaceDownPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.GainControl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Sacrifice.UnlessColor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.FortifiedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:SharesColorWith TriggeredProduced` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChoosePlayer.RememberChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:GainControl.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.DelayTriggerRememberedLKI` |
| 1 | 0 | 11. Unclassified | `CantBeCast` |
| 1 | 0 | 11. Unclassified | `CantPlayLand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceC` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.DirectRemembered` |
| 1 | 0 | 11. Unclassified | `granted:trigger:CounterTypeAddedAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.YouOwn+Dragon` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouSurveilThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.FortifiedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:FortifiedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredAttackingPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredAttackingPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.NumRandomChoices` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.ChosenCardController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.EnchantedBy Aura.YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Play.RememberObjects` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.ConditionNoDifferentColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:NonTargeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.TargetingPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:ChangeZone.TriggeredNewCardLKICopy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ChangeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Clone.Defined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Optional` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.OptionPrompt` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Investigate.RememberedController` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:GainLife.Condition` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Cumulative upkeep:PayLife<1>:Pay 1 life.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.CombatDamage` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:CreaturesAttackedThisTurn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Animate.Cost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveAllAbilities` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.InvertValidCause` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mill<2>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:activator:Player.!Active` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You assign combat damage of each creature attacking you.` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.CheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedBySourceThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageControllerInstead` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter.ReduceLoss` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.EffectSource` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Tap.OpponentTurn` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:definedcards-shape` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mill.ShowMilledCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesAllCardTypesWithOther Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.ShowSacrificedCards` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Effect.Condition` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.Player.controlsCreature.MultiColor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Destroy.Targeted.powerLE0` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Clone.ImprintRememberedNoCleanup` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Card.TriggeredSources>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCreatureTypeWith Valid Creature.YouCtrl` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:CardManaCost ExileFromGrave<2/Card.Other/other>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Adamant` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:cmcEven` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:yardGreatestPower` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.Battlefield` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo Chosen` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Spawner>TriggeredCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:Remembered.Plains` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.TappedLandForManaThisTurn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:YouScryThisTurn` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreHexproof` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Spell.Instant` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery:instant spells and from sorcery spells` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DevourCreatsAndWalkers` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-validcards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetsForEachPlayer` |
| 1 | 0 | 11. Unclassified | `granted:trigger-cost:Sac<1/Artifact.NotDefinedOriginalHost/another artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Unattach.ValidTgts` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPhaseIn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesCMCWith Discarded` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.OriginalHost.inZoneBattlefield` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextEndStep` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Opponent.wasDealtDamageThisGameBy Self` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.controlsCreature.White_GE1` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.BecomeDino` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.ConditionZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith TriggeredCards` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Dmg3` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ExchangeControl.ActivationPhases` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Plotting` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Umbra armor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+!Toy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Branch.nested` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-genericchoice` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.YouDontOwn+nonCreature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Dig.DigNum.expr` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:InOwnMainPhase` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:SkipPhase.TargetedPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Phase.CheckDefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:param:Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:CastWithFlash:condition:Ferocious` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CanBlockIfReach` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardManaCost` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPump` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Sac` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.MayPlaySnowIgnoreColor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.IsPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Effect.PresentZone` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Discard.NonBasicSpell` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.RememberedCard` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Cumulative upkeep:2` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:Foretell` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:valid:SharesColorWith` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.powerGTX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredActivator` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithControllerProperty` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Counter.TargetsWithControllerProperty` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:YouOwn & Land.YouOwn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `token-owner:TriggeredTargetController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonDoctor` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:ChangesZone.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TargetMax` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.DBRemoveCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:bargained` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZone.ImprintLast` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static:MayPlay:mayplay:param.AddKeyword` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.GatherDust` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveCounter.ChoiceNum` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:Untap.TargetMax` |
| 1 | 1 | 10. Other Per-API Parameters | `param:UntapAll.ControllerUntaps` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from cardColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.IsPresent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Valid Card.EnchantedBy` |
| 1 | 0 | 11. Unclassified | `value:CopyPermanent.TokenAttacking` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.TargetingPlayerControls` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.TargetingPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinMod` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Mandatory ExileFromGrave<2/Card>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.NoRepetition` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:EACH Saga` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Living Weapon` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredDefendingPlayer` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.ConditionPresent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Special EnchantedManaCost` |
| 1 | 1 | 11. Unclassified | `trigger-cost:X W U B` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Scry.Draw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Card.Self & ValidGraveyard Card.YouOwn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.OneOff` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:CopyPermanent.TargetsForEachPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.Remembered` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantAttack` |
| 1 | 0 | 11. Unclassified | `granted:static:CantAttack` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TypeList` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Behold<1/Elf>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-mana:produced:G` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `amount:PreventDamage.target` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy TriggeredAttackingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Targeted$AllTypes` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonBrushwagg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.GameActivationLimit` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ConditionPhases` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AlterAttribute.ConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AlterAttribute.ConditionCheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigPrepare` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:cmcEQChosen` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChangeTargets.ConditionPlayerDefined` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from colorsYouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:AddTurn.Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.ImprintedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:delayed:RememberObjects.TargetedPlayer & Self` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `granted:param:ChangeZone.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:LifeReduced.Transform` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.EnduringRevealTop` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Outlast:2` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:payer:ChosenPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SurveilNum` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:LoseLife.OppNonRememberedController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTwo` |
| 1 | 0 | 11. Unclassified | `granted:param:Counter.ConditionWouldDestroy` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Counter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Artifact.YouCtrl` |
| 1 | 0 | 11. Unclassified | `Permanent.Artificer+YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopySpellAbility.UseOriginalHost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberSpell` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithCountersPlacer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AbilityCast.TargetsValid` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ExileTwo` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:ProtectionColor` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountRegisteredOpponents` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ForetoldCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredDefendingPlayer & You` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CanBeSacrificedBy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:WitherDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesCreatureTypeWith Convoked` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.DefinedLandwalk` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangeTextBox` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Incubate.Defined` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validSpell:Static.MorphUp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SpecifyCounter` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Dig.TriggeredTargetController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.PresentDefined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:PutCounter.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.PresentDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.UnmatchedAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseNumber.TargetedAndYou` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.MatchedAbility` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-mana:defined:TriggeredCardController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:surveilledThisTurn` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-surveil` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.Spawner>TriggeredTarget` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Freerunning` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Fight.Defined` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Landwalk:Land` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:TaporUntapAll` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedBy Aura.Other` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsEnchantment` |
| 1 | 0 | 11. Unclassified | `controlsArtifact` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.LockInText` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.ChosenCard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LockInText` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseCard.IncludeSpellsOnStack` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainLife.ChosenCardController` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ProtectionAll.ConditionCheckSVar` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.EffectZone.All` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:DamagedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.ChosenPlayer` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TriggerCountMax` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:LandPlayed.NotFirstLand` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:BeginPhase.DBGainLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.ChoosingPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgPlus` |
| 1 | 1 | 11. Unclassified | `phase:SkipPhase.Main` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.OppCtrl+NotedType` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:greatestCMC_Creature` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `zone:Continuous.AffectedZone.Library` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PlotZone` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainControl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RemoveCounter` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Destroy.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.PresentCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:CanBeTargetedByTriggeredSpellAbility` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CopyCost:count:ChosenSize` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Protection` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.IsCorrupted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TapAll.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:TapAll` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.TriggeredBlockerLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionLifeTotal` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionLifeAmount` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ConditionOpponentTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CorrectedSelf` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Opponent` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.CorrectedSelf` |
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
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeGained.Spell` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidSource` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TargetedObjects` |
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
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.powerEQX` |
| 1 | 0 | 11. Unclassified | `Card.baseLoyaltyEQX` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ReduceAmount` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Fight` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:several-picks` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:PayLife` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Exile<1/Creature>` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `replacement:Draw.CheckLoseCondition` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.PreventDmg` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExiledMoveToGrave<1/Card.ExiledWithSource/card exiled with CARDNAME>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Dmg2` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.SetColor` |
| 1 | 1 | 11. Unclassified | `trigger-cost:ExileFromHand<1/Card>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:TwoPiles.TargetedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Sacrificed.WhileKeyword` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `newController:TriggeredSourceController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExileCreature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AlterAttribute.RememberAltered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnchantedPlayerOwn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.FlipCoin` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Untap.RepRemoveCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.(none)` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Untap.RememberTargets` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:EachDamage.Targeted.YouCtrl` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Shuffle.ConditionCheckSVar.expr` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Warp` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Aura` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Attach.AttachedTo Targeted.Aura` |
| 1 | 0 | 11. Unclassified | `Equipment` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.AttachedTo Targeted.Aura` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bushido:X` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+gotBlockedThisTurn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rampage:3` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:PutCounter.Mandatory` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Play.TargetMax` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Doctor` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Repeat.RepeatOptionalDecider` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DraftNotesHighest` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:StoreSVar.ConditionCheckSVar.expr` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:name-excludechosen` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBYourCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:AttachedTo Card.IsRemembered` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.Produced` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.ActivationZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonOoze` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Defender` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:1:Creature.Pirate+YouCtrl:Pirate` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to CARDNAME.` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GeneralDmg` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:MaxDistinctOnStack` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Mill.TargetedOwner` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DelayedTrigger.ValidCard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ColorlessDamageSource` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all combat damage that would be dealt to and dealt by CARDNAME.` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgHalfDown` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Effect.Self` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RemoveCounter.RememberedLKI` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GideonSac` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:TurnFaceUp.DBAttach` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.ControlledByPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CantFizzle` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `shape:exchangeTargetCount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!equalPT` |
| 1 | 0 | 11. Unclassified | `Activated.OppCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Counter.RememberCounteredSA` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Counter.ValidStack Spell.OppCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Incubator.token+YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Exile` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LosesGame.SourceController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChoosePlayer.RememberChosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:ChoosePlayer.Player.!IsRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ChosenPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:TargetOnly.ActivationPhases` |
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
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Self & Targeted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredBlockers` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredAttackers` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopySpellAbility.CantCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor black` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Attach.Choices` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Attach.RememberAttached` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:setATQ` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.Static` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Opponent.HasCardsInCommand_Effect.namedDamaged by Gollum; Obsessed Stalker_GE1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Unique` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcChosenEvenOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-rearrangetopoflibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:YouDontOwn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Regenerate.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `token-owner:Player.controlsCreature_EQX` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseColor.Forecast` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `cda:param.IsPresent` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<1/Creature.Other>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseNumber.Max.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:LoseLife.LifeAmount.after-effect` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+madness` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Warp:0` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RemoveCounter.IsPresent` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:RemoveCounter.PresentZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddPhase.ConditionPhases` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DigMultiple.ImprintRest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChangeLater` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.DestAltSVarCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Valid Creature.Horror+YouCtrl` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:controlledby` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.BottomOfLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainLife:player:Player.EnchantedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Counter.ValidStack Spell.sharesNameWith ExiledWithSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:counters_GE_M1M1` |
| 1 | 1 | 10. Other Per-API Parameters | `param:SorcerySpeed` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<1/All>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:SpellAbilityCopy` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `cda:param.ExcludeZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.IsPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:Fight.TriggeredAttackerLKICopy & OriginalHost` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.CounterPutCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantAttach:param:ValidCardToTarget` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantGainControl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith ChosenCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:DigUntil.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Play.Controller` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DigUntil.RememberRevealed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Play.Defined` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Fight.ConditionCheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Counter.DBRemove` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AddOrRemoveCounter.RememberRemovedCards` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:PutCounterAll.RememberAmount` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromGrave<2/-1/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Fight.ReplaceDyingExiledWith` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:cmcM20` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Graveyard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Card.Self` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcNEChosenNumber` |
| 1 | 0 | 11. Unclassified | `Emblem:each mana value other than ChosenNumber` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor red` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Spawner>TriggeredCard` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilTheEndOfYourNextUpkeep` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:Destination.(none)` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.IgnoreLegendRule` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseColor.TriggeredPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceChosen` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.HalveToken` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.AllSuffixKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Debuff.Keywords` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:expr:DealDamage.NumDmg` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Fight.Remembered-without-producer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.LifeTotal` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonArchon` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.HarmoniousEgress` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Play.Targeted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Zone` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.ReduceCost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HarshDmg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.HarvestProduce` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$AttachedTo Aura` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PresentCompare` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-choosetype` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.ValidNewFace` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.RevealFirst` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1\NumTimes>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HazduhrDmg` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<X/Card.token/token>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.IsTargeting Valid Creature` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.GraceDmg` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Pump.AlternateCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedByThisTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.TapCreaturesForMana` |
| 1 | 0 | 11. Unclassified | `granted:defined:Destroy.OriginalHost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.RemoveCounter` |
| 1 | 0 | 11. Unclassified | `granted:defined:RemoveCounter.OriginalHost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Caster & Valid Permanent.OppCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:grant:granted:trigger-valid:Player.OriginalHostRemembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:HasDevoured` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Artifact.ControlledBy TriggeredTarget` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-repeat` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-repeat` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopyPermanent.Equipped` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Blitz` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Blitz` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainControl<1/Land.YouDontCtrl/land you don't control>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDoneOnce.FirstTime` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Emerge` |
| 1 | 0 | 11. Unclassified | `trigger-cost:ExileFromHand<1/All>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<3/Elf>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Bookkeeping.ShowCurrentCard` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Stackable.False.remembers` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.wasDealtDamageThisTurnBySource GE10` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Unearth:CardManaCost` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:amount:X` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.DestinationChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Remembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Cleanup.ConditionPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Cleanup.ForgetDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!sharesLandTypeWith Valid Land.YouCtrl` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:CopyPermanent.TokenRemembered` |
| 1 | 0 | 11. Unclassified | `granted:defined:Draw.OriginalHostController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:SacrificeAll.Controller` |
| 1 | 0 | 11. Unclassified | `granted:defined:SacrificeAll.OriginalHost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.SacrificeAll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attacking Player` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith Exiled` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:MakeCard.AdditionalActivationZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DealDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredActivator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:TwoPiles.KeepRemembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.HostilityTokens` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsGoaded` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:AdventureCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DelayedTrigger.ConditionCheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:SpellCast.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessGTZ` |
| 1 | 0 | 11. Unclassified | `Creature.Other+YouCtrl+toughnessGTZ` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RepTreasure` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery.singleTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant.singleTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:zone:Command` |
| 1 | 0 | 11. Unclassified | `granted:count:YourExtraTurns` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:!OwnedBy ActivePlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredBlockers` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:cost:DefinedSACost_TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:NonTriggeredCardController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollPlanarDice.PlusRoll` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.Condition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.CastFaceDown` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ReplaceIlluMask` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `type:ChosenType2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RemoveFromCombat.RememberRemovedFromCombat` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.OpponentTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ImmediateTrigger.RememberDiscarded` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTransform` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChangeZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.ValidCause` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToCause` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:SingleMaxDamageThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.Allies` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredSourceLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Counter.TriggeredSpellAbility` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredBlockerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:RemoveFromCombat.TriggeredBlockerLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveFromCombat.UnblockCreaturesBlockedOnlyBy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Self & ValidLibrary Creature.YouOwn+TopLibrary_Creature.withoutFlying` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.TriggeredAttacker` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Attached.ActivationLimit` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<X>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DamageAll.NumDmg.expr` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.Discard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:DigUntil.RememberFound` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.ParentTargetedController` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddHiddenKeyword` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Storm` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `param:Effect.AddSVar` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.CounterNum` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.CounterType` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Mobilize:X` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:B PayLife<1>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice..Chosen` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:.Chosen` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:NumDamageThisTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredBlockerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.Spawner>TriggeredAttackerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Spawner>TriggeredAttacker` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Static.Unlock` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:GenericChoice.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:param:GenericChoice.TargetMax` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.Station` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw..Chosen` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 W\NumTimes>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.ParentTargetedController` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Discard.ConditionCheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith TriggeredAttackerLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredAttacker` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.DeclaresBlockers` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQX` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Permanent.Artificer+YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.OppCtrl+!SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.CounterTypePerDefined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!AllColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonLesson` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Flashback` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Self.nonCreature` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.UseHighestRoll` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.attackedBySourceThisCombat` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.SanctuaryEffect` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.CheckSVar` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCardController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.NotedForHighest` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith ExiledWith` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Dig.Opponent.IsCorrupted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flanking` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:GainControl.ActivationPhases` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:attackedYouThisTurn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.SetLoyalty` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!BottomLibrary` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.SVarCompare` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-draw` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.cmcEQX` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<1/CARDNAME>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `delayed:ChangesZone.Origin` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Saddle:2` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted-without-target` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantBecomeMonarch` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Zombie.YouCtrl+powerNOTbasePower` |
| 1 | 0 | 11. Unclassified | `Mutant.YouCtrl+powerNOTbasePower` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.JayaMoveExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ExtraCounter` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgTriple` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith MovedToGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.ExiledCards.withoutSuspend` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.ExiledCards` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ChoiceNum` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.RandomNum` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken.GenericChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredAttackers` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.CARDNAME can't attack.` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AttackVigilance` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:GiveGift` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromSameGrave<2/-1/Card>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Card.StrictlySelf` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:OppProtect` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.Remembered-without-producer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.ParentTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Counter.ValidStack Activated.OppCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:RaiseCost:validTarget:Spell` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Return<1/Card.TriggeredSources>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterWithP1P1` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Reveal.RememberRevealed` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.ReduceAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackingPlayer & You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredAttackingPlayer & You` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ValidCards` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.ConditionZone` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.ConditionZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-makecard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.FirstCombat` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:RestartGame` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:FlipCoin<1>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Snake` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+EquippedByValid Equipment.Legendary` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:CastSA` |
| 1 | 0 | 10. Other Per-API Parameters | `param:XMin` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedRestrictions` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywords` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.SharedKeywordsZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+turnedFaceUpThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CreateToken` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:TargetedAndYou` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PeekAndReveal.TargetedAndYou` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantVenture` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$CardTypes` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.ValidAfterStack` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ValidAfterStack` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:ImprintedOwner` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Equip:1` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Scry.ScryP1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:validSA:Spell.Samurai` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:param:XAlternative` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidGraveyard Card.Legendary+YouOwn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ChoosePlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:selector:powerOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:selector:powerEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$DifferentCardManaCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:countersReceivedThisTurn_GE1_P1P1_You` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Bookkeeping.UnlessPayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:ChooseCard.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.LoseLifeMap` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CultistDestroy` |
| 1 | 1 | 11. Unclassified | `value:CopyPermanent.AddKeywords` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:Counter.TriggeredSourceSA` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToBattlefield` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackingSame` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.AttachedBy Sacrificed` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `gift:condition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.IsPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.RememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:SacrificeAll.ImprintSacrificed` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Soulshift:N` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CalcKeywordN` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.CalcKeywordN` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.NotThisAbility` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.DiscardedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Equipped` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DealDamage.CheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:SacrificedPermanentsTypes` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Manifest` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Manifest.DefinedPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:FlipCoinDoubler` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.AttachedBy Returned` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Devoured` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredObjectLKICopy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Goad.TriggeredObjectLKICopy` |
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
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:ExileAnyGrave<1/Card.TriggeredNewCard> CollectEvidence<4>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoveToPlay` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:cost:Reveal` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PutCounter.DividedUpTo` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-addorremovecounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:AddOrRemoveCounter.DefinedPlayer` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.cmcChosenEvenOdd` |
| 1 | 0 | 11. Unclassified | `Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd.` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DealDamage.NoRedirection` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.Remembered.Creature` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Destination.Command` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Connive.DBDraw` |
| 1 | 1 | 11. Unclassified | `trigger-cost:RemoveAnyCounter<1/Any/NICKNAME>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.Radiance` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:zone.Library` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+sneaked` |
| 1 | 0 | 10. Other Per-API Parameters | `param:IgnoreEffectCost` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.IgnoreEffectCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Connive.Convoked` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.XAnnounceTitle` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ImmediateTrigger.XColor` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Pump.ConditionCheckSVar.expr` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionPlayerDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.ConditionPlayerContains` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChangeZone.AttachedTo` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DiscardToLibrary` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:LosesGame.ConditionCheckSVar` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.LoseLife` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Targeted.nonCreature+nonVehicle` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:trigger-param:Phase.NotPlayerTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredAttackers` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeTargets.SourceFirstSpell` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:doesNotShareNameWith Aura.YouCtrl` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredBlockerLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Max` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.Min` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Library` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RollDice.ActivationZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerEQX` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBAddExtraCounter` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChoosePlayer.ConditionNotPresent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TargetedOwner & ChosenPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Untap.TriggeredSpellAbilityTargets` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcLEX` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcLEX` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDoneOnce.CheckSVar` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:RemoveFromMatch` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `branch:after-mill` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.RaiseCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.YouDontCtrl` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RemoveFromCombat.ConditionCheckSVar` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.withLowestLife` |
| 1 | 0 | 11. Unclassified | `Dragon` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Any.!IsCommander` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.Adventure` |
| 1 | 0 | 11. Unclassified | `Sorcery.Adventure` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:WinsGame.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RollDice.MaxRollsResults` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:OwnedBy Opponent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `cost:unknown` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Transform.Copy` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:PlayerCountDefinedRegistered` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:XGrave` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:selector:!blockedThisTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:MustBlock.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:MustBlock.SVarCompare` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.Panharmonicon` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Attach.PlayerChoices` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mill.NumCards.after-effect` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Attach.ChosenPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.Opponent+!EnchantedBy` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Valid Creature.ActivePlayerCtrl+nonWall` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Mana.Targeted` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Vanishing` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.hasTapCost` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredCard$Converge` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ExcessDamageAll` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.PresentCompare` |
| 1 | 1 | 11. Unclassified | `trigger-cost:SubCounter<X/REPR>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.Remembered-without-producer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+IsUnearthed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.IsUnearthed` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredManaCostDevotion` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:SharesColorWith LastCastThisTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:ProduceMana.ProduceTwice` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:canProduceSameManaTypeWith` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:(none)` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.BoonAmount` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `choose:type-Nonbasic Land` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.AnnounceTitle` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.AnnounceTitle` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:limit` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.AnnounceTitle` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Phases.AnnounceTitle` |
| 1 | 0 | 11. Unclassified | `granted:param:RemoveCounter.Choices` |
| 1 | 0 | 11. Unclassified | `granted:param:RemoveCounter.ChoiceZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:mode.AlternativeCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TransferActivator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Effect.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:sharesCardTypeWith` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredCardOpponent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:BlockTapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Connive.TriggeredSourceLKICopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Connive.ConniveNum` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ImprintCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.TriggeredDefender` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilHostLeavesPlayOrEndOfCombat` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerUnblocked.ValidDefender` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DealDamage.DividerOnResolution` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Thopter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Servo` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:grant:granted:zone:ChangeZone.Origin.Command` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:grant:granted:defined:ChangeZone.OriginalHost` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDealtOnce.AtLeastOneInstance` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.ConditionPlayerContains` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.ConditionPlayerDefined` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<1/Merfolk.Other>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards.Other` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:DealDamage.RememberRedirectedExcess` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Instant` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:AddCounter.OnlyOnePoison` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Buyback` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredDefendingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:CollectEvidence<9>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberHighest` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPlayerDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.ConditionPlayerContains` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith ValidLibrary Creature.YouOwn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordLandwalk:Island` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.BoonAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.RememberedLKI` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RemoveCounter.Activator` |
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
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Sacrificed` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.RemoveType` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Reveal.RevealAllValid` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.Random` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `granted:param:CopyPermanent.AtEOT` |
| 1 | 0 | 11. Unclassified | `granted:param:CopyPermanent.RemoveKeywords` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:MilledAll.ActivationLimit` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:powerLTCount$CardPower` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackersDeclared.PresentCompare` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredAttackingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.BlockRestrict` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:AttackRestrict:param:IsPresent` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.LockInText` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DigUntil.CardOwner` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:CopyPermanent.NumCopies` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.TokenBlocking` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Backup` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DealDamage.ChoosingPlayer` |
| 1 | 1 | 10. Other Per-API Parameters | `param:CopyPermanent.NewName` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Ward:Sac<1/Permanent>` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.CheckDefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.counters_EQ0_Contract` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Championed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EffDBChangeZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZone.AdditionalActivationZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ExchangeLife.RememberOwnLoss` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Instant.cmcGTX` |
| 1 | 0 | 11. Unclassified | `Sorcery.cmcGTX` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:You` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Stack` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.TrigFlip` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.OppNonRememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:valid:nonLemur` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Token.ActivationPhases` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Stationed` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Toxic:9` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Sphere` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Locus` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.Human` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:param:Condition` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:ReduceCost:cond:condition:Night` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalPower` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:AddPhase.ExtraPhaseDelayedTrigger.shape` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Discarded` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:XMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:inRealZoneBattlefield` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChoosePlayer.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Scry.OrOtherConditionSVarCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBChooseBasic` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<1>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:AttachedTo Targeted.Equipment` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:GainControl.AttachedTo Targeted.Equipment` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordCARDNAME count as Muscle Burst.` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:destroy this creature unless you pay {1} for each music counter on it` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withoutAt the beginning of your upkeep` |
| 1 | 0 | 10. Other Per-API Parameters | `param:FlipCoin.ForEachPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.Targeted-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:RemoveCounter.with-ValidTgts` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBPutCounter` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.ShareLandType` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Island` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.EnterAsCopy` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.ConditionManaNotSpent` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.ConditionManaNotSpent` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseCard.ConditionManaNotSpent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:attacking TriggeredDefender` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+ManaCostPartialBlue` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.Stackable` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.Stackable` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ManaConvert:valid:YouDontOwn` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Draw.PlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Any.wasDealtDamageThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ExileCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseCard.TargetedAndYou` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredTargetLKICopy` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `expr:ChangeZone.CheckSVar` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.ValidResult` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes` |
| 1 | 0 | 10. Other Per-API Parameters | `param:OpponentTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChooseCard.TriggeredTarget` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:FightOnce` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.ChoiceTitleAppend` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ImmediateTrigger.Execute.expr` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ImmediateTrigger.RememberObjects` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredAttackerOwner` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilNextEndStep` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-peekandreveal` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$DifferentColorPair` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.ForEachColorPair` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ManaSpent EQ0` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:NotedNameNobleBanneret` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:NotedNameNobleBanneret` |
| 1 | 0 | 11. Unclassified | `granted:defined:Pump.You` |
| 1 | 0 | 11. Unclassified | `granted:pump-param:KW.Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 1 | 0 | 11. Unclassified | `granted:param:Pump.DefinedKW` |
| 1 | 0 | 11. Unclassified | `granted:param:PutCounterAll.Placer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `granted:repeat:ChooseCard.Defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredAttackingPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.staticAbilities` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ForgetOnCast.IsRemembered` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:CostReduction` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetingPlayer` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:DisableTriggers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredBlockerController` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Investigate.Player.withMostTypeCreature` |
| 1 | 1 | 11. Unclassified | `trigger-cost:X X` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChangeZoneAll.TargetedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreCreaturesThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasFewerCreaturesInYardThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+withMoreLandsThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreLifeThanTriggeredPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:Player.OpponentOf TriggeredPlayer+hasMoreCardsInHandThanTriggeredPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:EndTurn.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Draw.TargetedOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.EnchantedController` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:CopyPermanent` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilYourNextTurn` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.NonTriggeredCardOwner` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.PlayRaiseCost` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggerRemembered$CardManaCostLKI` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Card.TriggeredSource>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:DigMultiple.DigNum` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:Manifest.Amount` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEQCount$ChosenNumber` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:ManaReflected` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ManaPool:green` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:AlternativeCost:count:YouCastThisGame` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:top-library-mixed` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from red` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `param:Protection.Duration` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Mana.Each` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `mana-produced:Combo AnyDifferent` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.XMax` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ControlOpponentsSearchingLibrary` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.RepExile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidTarget` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DelayedTrigger.CombatDamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.ValidSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.DamageDone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Dig.CheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.RandomNumTargets` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.TargetsAtRandom` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.RandomChange` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.ExiledWith` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:NonOpponent` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Mana.Amount.expr` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.AddCounters` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:IsTargeting Valid Permanent.YouCtrl~Other` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.TriggeredCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Phases.Tapped` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:DealDamage.Player.!MaxSpeed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Reanimate` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Y:valid:EnchantedPlayerCtrl` |
| 1 | 1 | 11. Unclassified | `trigger-cost:RemoveAnyCounter<3/QUEST/Permanent/permanents>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.CounterNum.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.!ManaAbility+!Loyalty` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:param:Activator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:PumpAll.NumAtt` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PeekAndReveal.PeekAmount.expr` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:PeekAndReveal.Defined` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.attackedYouTheirLastTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.You & Targeted` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseCard` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `produced:Combo NotedColors` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:Add one mana of any color chosen as you drafted cards named CARDNAME.` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedTypes` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBPutCounter` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Investigate.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Investigate` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Opponent.LostLifeThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.FirstUpkeep` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Destroy.AttachedBy TriggeredCardLKICopy` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:ManifestDread` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.OptionalDecider` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DmgEquipped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-diguntil` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DestroyAll.NonBasicSpell` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Bookkeeping.RememberZone` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesNameWith Valid Creature.YouCtrl` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ChekovChoice` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:NotDefinedTriggeredTarget` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:ThisTurnAndNextTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.AlternateCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.YouCtrl+powerGTX+Other` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:leastToughnessControlledByOpponent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:AddTurn.Promised` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:MakeCard.none` |
| 1 | 0 | 10. Other Per-API Parameters | `param:MakeCard.AttachedTo` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Creature.nonArtifact` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Sacrifice.Mandatory` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `clonetarget:TriggeredTargetLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<1/Hand>` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DifferentCounterKinds_Permanent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ToExile` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Activator` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:PlayerCountDefinedTriggeredCardOwner` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Deathtouch` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Web-slinging` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Discard<3/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.ValidExile Card.ExiledWithSource` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ETBCounters` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:param:ChangeZone.RememberChanged` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:GainLife.GainDouble` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+IsCorrupted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:BottomGraveyard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:InfectDamage` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TriggeredNewCardLKICopy & TriggeredCardOwner` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Q` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `delayed:mode.AbilityCast` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ExiledWith` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.ABDraw` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.NonRememberedController` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentDefined` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentDefined` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Surveil.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.PresentCompare` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.PresentCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Scry.IsPresent` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Play.Remembered.!ChosenCard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:FlipCoin.ValidTgts` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.ColorsYouCtrl:colorsYouCtrl:Card.CardUID_HostCardUID` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<Y>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.nonCreature+cmcLTX` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:TimesMutated` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:ChangeCombatants.TargetsWithDefinedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.TriggeredCardController` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PounceAdvantage` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBCounters` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredBlockerLKICopy` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.TargetsAtRandom` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Branch.ActivationLimit` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TargetOnly.TargetsAtRandom` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Scry.ConditionPhases` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME> 2 G G` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:EnteredSinceYourLastTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.Activator` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Forecast` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Reveal<1/Creature.Dinosaur>` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 G\NumTimes>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.MoldChoice` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PlasmaChoice` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Repeat.remembered-from:Dig.ForgetOtherRemembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.Announce` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Destroy.AnnounceTitle` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ExiledCards` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-peekandreveal` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Destroy.with-ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Destroy.ThisTargetedCard` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Storm` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.BarricadePumped` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Forecast` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZoneAll.AbilityCount` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:ExchangeLife.RememberDifference` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:BecomesTargetOnce.ActivationLimit` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:activator:You.Active` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:SacrificeAll.ValidCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:PutCounter.RememberCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounter.Choices` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBCopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.CostsHybridMana` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.Remembered.Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Card.ExiledWithSourceLKI` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetName` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseName` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LoseLife.TriggeredCauseController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Artifact;Land/artifact or land>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Discard.Targeted` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:DiscardedAll.ValidCause` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.TriggeredCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:leastToughness` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Counter` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Destroy.RemoveDamage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:ValidExile Card.ExiledWithSource` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CharacteristicDefining` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:param.CheckThirdSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:no-affected` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.Teamwork` |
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
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:TriggeredAttackedTarget` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TwoPiles.LeftRightPile` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW."Left" pile` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW."Right" pile` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Right` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ValidCommand Effect.namedRaging River Left` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:RevealHand.PlayerTurn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Tap.RememberTapped` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.ChoiceAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.Tapper` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:ChooseCard.Amount.expr` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Tap.CardChoices` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.ManaFromTreasure` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:nonImp` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Untap.Radiance` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `expr:SkipTurn.NumTurns` |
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
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Rampage:2` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.NoShuffle` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Play.ConditionCheckSVar` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MaxCounter` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<X1+/DREAM/NICKNAME>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:dealtDamagetoAny` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:milledThisTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.RaziaDmg` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:SacrificeAll.AttachedBy TriggeredCardLKICopy` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.TriggeredSourceController` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.KeywordDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:KeywordDefined` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection from EachCMCAmongDefined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:SetLife.RememberedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedCard` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<1/Creature.nonHuman/non-Human creature>` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DrawFour` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.singleTarget+IsTargeting You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TargetedOwner` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `static:CantBeCast:selector:sharesNameWith RememberedLKI` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:TapsForMana.CheckDefinedPlayer` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-mana:param:CheckDefinedPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedColor` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesOwnerWith TriggeredCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Creature.TargetedPlayerCtrl` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Proliferate.ConditionCheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:ParentTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GenericChoice.ParentTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Creature.attacking` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.numTypesGE2+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.numTypesGE2` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<2/Creature;Treasure/creatures and/or Treasures>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:DelayedTrigger.TgtZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Phase.TgtZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:UntapAll.OpponentTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RolledDie.Number` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCreatureTypeWith Remembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Learn.Return` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Instant` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:Sorcery` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.MaxTotalTargetPower` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:DamageThisTurn` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:each` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:DigUntil.RememberedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:sharesCardTypeWith RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.AttachedTo TriggeredAttackerLKICopy.Equipment` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChooseColor.InstantSpeed` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CreateTokensInstead` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredObjectLKICopy` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Ward:1` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SharesColorWith Valid Creature.Legendary` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:RingTemptsYou.TriggerZones` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.TutorSideboard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Proliferate.RememberPut` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:1 PayLife<3>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Dig.WithDifferentPowers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RememberAnimated` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Fight.TargetsWithoutSameCreatureType` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Blitz:CardManaCost:Spell.Creature` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.LostLifeThisTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:spectacle` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilAnimatedFaceup` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-namecard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ReplaceDamage` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:Player.Chosen` |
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
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:!dealtCombatDamagetoAny` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Sacrifice.Amount` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `expr:Discard.NumCards` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:AssignCombatDamageAsUnblocked` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Draw.ConditionCheckSVar` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Min` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.AnnounceType` |
| 1 | 0 | 10. Other Per-API Parameters | `param:LoseLife.Max` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `static:MayPlay:mayplay:param.ActivationZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.Remembered` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ImmediateTrigger.PresentZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Poison.Remembered` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZone.ValidCause` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:GainLife.IsPresent` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:tapXType<1/Artifact>` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:LifeLost.LifeAmount` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:LifeLost.ValidCause` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Clone.KeepName` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ChosenCard` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasAbility Activated.Exhaust` |
| 1 | 1 | 11. Unclassified | `trigger-cost:CollectEvidence<3>` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `svar-missing:Count$YourSpeed` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Attached.ChooseColor` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:AddCounter<1/Stun/Card.targetedBy/stun counter on targeted creature>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:CastSa Spell.Mayhem` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:!CastSa Spell.Mayhem` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.GameActivationLimit` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:Activator` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionPlayerDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ConditionPlayerContains` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.Revolt` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Behold<1/Dragon>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:ConditionChosenColor` |
| 1 | 0 | 11. Unclassified | `Creature.YouCtrl+!token+CastSa Spell.ManaSpent EQ0` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Creature.YouCtrl+!token+!wasCast` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopyPermanent.AtEOTCondition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Charm.PlayerTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SavingGraceDmg` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:Trains` |
| 1 | 1 | 10. Other Per-API Parameters | `param:AddTurn.SkipUntap` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Sac<1/Permanent.Other+NotDefinedTriggeredAttacker/permanent other than the triggered attacker or CARDNAME>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.RememberedLKI` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Fight.TargetsAtRandom` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_GE5` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_GE9` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE8` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:totalPT_LE4` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Dragon+YouCtrl` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Landwalk:Forest` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DelayedTrigger.OptionalDecider` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.PlayerTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.ReplaceDyingCondition` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:DamageAll.CheckSVar` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Beam me up` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Self.YouOwn` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.Zone:Battlefield` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:amount:Col` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.sharesNameWith Remembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.YouCtrl+sharesNameWith Remembered` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:ControlledBy ParentTargetedController` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Protection:Creature` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentCMC` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.ParentTargetedController` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Regenerate.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:SecondSpellCastThisTurn` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:Enchanted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.TargetsWithSameCreatureType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:AddTurn.PlayerTurn` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlocked.ValidBlockerAmount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Creature.attacking Opponent` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.SekkiCounters` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChooseAmount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DigMultiple.ChosenZone` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:DamagePreventedOnce` |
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
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ExchangePower` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.RememberedOwner` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Goad.NoLonger` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDone.CheckDefinedPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Targeted` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-effect` |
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
| 1 | 0 | 11. Unclassified | `granted:defined:GainControl.OriginalHost` |
| 1 | 0 | 11. Unclassified | `granted:newController:TargetedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:Remembered$DifferentCardNames` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Seek.Condition` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ValidCause` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:exploited` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:valid_sa:Spell.XCostLE3` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.DBTapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Targeted & TriggeredTarget` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targettype:SpellAbility.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:MakeCard.DefinedName` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Untap` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Discard.StackDescription` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.TriggerZones` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:TriggerZones` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingCreatureYouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Valid Creature.YouCtrl+Other` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:$GreatestCardPower` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `mode:missing` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.NewState` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.Ability.Land+namedLabyrinth of Skophos+YouCtrl` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:LoseLife.LifeAmount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.RepeatPlayers:OppNonRememberedController` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Secondary` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:UntilStateBasedActionChecked` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:TargetedPlayer` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveKeyword` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddKeyword` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature.Eldrazi` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TurnFaceUp.GameActivationLimit` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `expr:DealDamage.TargetMax` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:MoveCounter.type` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Devoid` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `token-param:ActivationZone` |
| 1 | 1 | 11. Unclassified | `trigger-cost:RemoveAnyCounter<1/Any/CARDNAME/this creature>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TargetType` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ExiledWithSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedNameSmugglerCaptain` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DamageAll.Opponent.IsRemembered` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:RestrictValid` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:TapsForMana.OptionalDecider` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-mana:param:OptionalDecider` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostCardsInHand` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Phase.APlayerHasMostCardsInHand` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<1/Creature.Black;Creature.Artifact/black or artifact creature>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:TopGraveyard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Regenerate.defined` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Regenerate.RememberObjects` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-seek` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageGuerrillasCreature` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.OptionalNoDestination` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Harmonize` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ValidExile Card.ExiledWithSource` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.ReplaceHand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.AttackingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:xColorPaid` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DamageAll.XMax` |
| 1 | 0 | 10. Other Per-API Parameters | `param:DamageAll.Announce` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:ChangesZoneAll.TriggerZones` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.cmcOdd` |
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
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Any.NotDefinedParentTarget` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<1 U\NumTimes>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Other.YouOwn` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Card.nonColorless:each color:Aura` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Casualty:2` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Sacrifice.TriggeredCardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted+!sharesNameWith TriggeredCard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.ValidExile Card.IsImprinted` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Attach.ChoiceZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Attach.ConditionCheckSVar` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Play.Enchanted` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:Counter.Destination.BottomOfLibrary` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Play.Remembered.ExiledWithSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromGrave<4/Card.namedSphinx's Approach> ExileFromStack<1/Card.Self>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.ConditionPhases` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:NameCard.TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.TriggeredTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+wasCast+webSlinged` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredAttacker$CardCounters` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:Counter.TargetType.Instant` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:ChangeSpeed` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Pump.TriggeredCard & Remembered` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:Draw.Amount` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+NotedGuessPhantasm` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `choosecard:definedcards.TriggeredCards.Artifact` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:DealDamage.ConditionCheckSVar.expr` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:DealDamage.TriggeredCardOwner` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Vote.TargetType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Vote.TgtZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounter.AnnounceType` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.Token` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Sac<X/Goat>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:$LeastCardPower` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddNames` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:toughnessEQChosen` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.powerEQChosen` |
| 1 | 0 | 11. Unclassified | `Creature.toughnessEQChosen` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:TriggeredAttackers` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.Sacrificed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:zone.Exile` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:mayplay:effect-zone.Exile` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeActivated:valid_sa:Activated.Cycling` |
| 1 | 1 | 10. Other Per-API Parameters | `param:ChoosePlayer.Secretly` |
| 1 | 0 | 11. Unclassified | `granted:valid:AttachedByValid Communicator` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `granted:expr:ChangeZone.ChangeNum` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `newController:TargetedController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:Pump.RememberPumped` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:Drawn.CheckDefinedPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Surveil.RememberKept` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DestroyAll.Hidden` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ControlledBy Player.wasDealtCombatDamageThisTurnBySource` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.SVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:CopySpellAbility.CheckSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:DealDamage.ShowCurrentCard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Command` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Goblin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Orc` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:blockingValid Creature.EquippedBy` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.!token+!copiedSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:CopyPermanent.AttachAfter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:OnlyUntapChosen:Artifact` |
| 1 | 0 | 11. Unclassified | `Land` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `granted:condition:after-makecard` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:ChangeCombatants.Remembered` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `granted:param:MakeCard.Tapped` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Discarded$CardMulticolor` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:Destroy.TargetsWithDefinedController` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:missing` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:IgnoreLandWalk:param:ValidBlocker` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:TriggeredSpellAbilityController` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidSource.(none)` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DefendingPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:GainLifeRadiation` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:Artifact & Land` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:BecomesSaddled` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DamageEffectYou` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:HasPropertycontrols` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:MostProminentColor green` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:Value$ X` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidSA$ Activated.Station+Spacecraft` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Counter.ValidStack Activated` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Stack` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-zone:TriggerZones.Hand` |
| 1 | 0 | 11. Unclassified | `granted:zone:ChangeZone.Origin.Hand` |
| 1 | 0 | 11. Unclassified | `granted:param:ChangeZone.Attacking` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.ShowCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `produced:Special EachColorAmong_ExiledWith` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.CantPutCounter` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `counter:RemoveCounter.type` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Adamant_7` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:SetState.Mandatory` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseColor.CheckSVar` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChooseColor.SVarCompare` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:ExileFromGrave<7/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Attach.TriggeredBlockerLKICopy` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Creature>` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:withStart your engines` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:MaxSpeed` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:prevent:ActiveZones` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnLost` |
| 1 | 0 | 11. Unclassified | `Spell.Creature+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidTarget.Creature.YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.ParentTarget` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Tapped` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.DBDraw` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Prowess` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Crew:5` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.ChangeColorWordsTo` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Connive.TriggeredAttackerLKICopy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `selector:EnteredUnder You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:param:Effect.RememberObjects.TriggeredAttacker` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.SacrificedCards` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.Equipped` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:PutCounter.ParentTarget.Creature` |
| 1 | 0 | 11. Unclassified | `Spell.Sorcery+YouCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Spell.Instant+YouCtrl` |
| 1 | 0 | 11. Unclassified | `Card.Self` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Equip:0:Creature.YouCtrl+Knight:Knight` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.Spacecraft` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.CountersAndMill` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:HasNumChosenColors` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.AnyChosenColor` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RearrangeTopOfLibrary.RearrangePlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:EndOfCombat` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `trigger-param:DamageDone.DamageAmount` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<2 B\NumTimes>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:both` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PutCardToLibFromHand<1/0/Card>` |
| 1 | 1 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatPlayers:Player.HasCardsInHand_Card_LTX` |
| 1 | 0 | 11. Unclassified | `granted:trigger-param:Taps.FirstTime` |
| 1 | 0 | 11. Unclassified | `Card.toughnessEQChosen` |
| 1 | 0 | 11. Unclassified | `Card.powerEQChosen` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:hasKeywordEnchant:Creature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantDiscard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:DamageDoneOnce.CheckDefinedPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Tap.TriggeredSources` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:Mana.TriggeredActivator` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Tap.Tapper` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Warp` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TapPowerValue:ValidCard$ Creature.powerLTtoughness+YouCtrl` |
| 1 | 1 | 10. Other Per-API Parameters | `param:GainLife.Announce` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.OwnedBy Opponent.!Active` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Remembered & ExiledCards` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CastWithFlash:zone:Command` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.NoteCounterDefined` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithNotedCounters` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Compare` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.ValidSource` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.withMostTypeLand` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:sharesControllerWith` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZoneAll.TriggeredPlayer` |
| 1 | 0 | 11. Unclassified | `granted:static:flash` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.DelayTriggerRememberedLKI & Self` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PutP1P1` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.ExileOnMoved.Exile` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Phases.RememberValids` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Tap.Targeted.YouDontCtrl` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Untap.Targeted.YouCtrl` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.UntapOtherPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Proliferate.ProlifTwice` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:ActivatedThisGame` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:effect-library` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:Always.PresentZone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:LifeTotalHalfUp` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Prevent all damage that would be dealt by CARDNAME.` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PutCounterAll.ValidCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:CopySpellAbility.Controller` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:CopySpellAbility.RememberCopies` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:RepeatEach.TgtZone` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.ParentTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredPlayer & You` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:Token.ConditionDefined` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenOwner` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.RevealedCards.!Self` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-cost:Exile<X/Creature.IsRemembered/Tetravite>` |
| 1 | 0 | 11. Unclassified | `trigger-cost:SubCounter<X/P1P1>` |
| 1 | 0 | 11. Unclassified | `Artifact.Other+DoubleFaced+YouCtrl` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Delve` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Taps.ValidActivatingPlayer` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:PutCounter.Targeted.Artifact+Creature` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Targeted.!Creature` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownToughness` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.FaceDownPower` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Attach.TargetMax` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `param:Attach.TargetMin` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `clonetarget:ThisTargetedCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:DamageDone.TargetRelativeToSource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:ChoosePlayer.Player.withMostLife` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.ChosenPlayer & Targeted` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:AddTriggersFrom` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<2/Food>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:TwoPiles.TriggeredDefendingPlayer` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:NumPiledGuessedSA` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Tapped` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.Remembered.Creature` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:LosesGame.RememberedOwner` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.ControlPlayer` |
| 1 | 0 | 11. Unclassified | `granted:api:ControlPlayer` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.TargetedOwner & RememberedLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Clone.TriggeredCardLKICopy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Clone.Sacrificed` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:wasDealtDamageByThisGame` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:DamageAll.Player.Opponent+wasDealtDamageThisGameBy Self` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Flashback:2 R G` |
| 1 | 0 | 11. Unclassified | `trigger-cost:Sac<1/Creature.SaddledThisTurn/creature that saddled it this turn>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.RememberedOwner` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `repeat:Draw.NumCards` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn` |
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Escape:3 B ExileFromGrave<4/Card.Other/other>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.SacrificedCards` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:Play.Mandatory` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.OppOwn+!token+nonCopiedSpell` |
| 1 | 0 | 10. Other Per-API Parameters | `param:OptionQuestion` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:mode.UnspentMana` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:Player.!TriggeredActivator` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Land.YouCtrl+YouDontOwn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredCards` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Land.YouCtrl+YouDontOwn` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:CopyPermanent.TriggeredCardLKICopy` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:MustBeBlockedBy Creature` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:tapXType<3/Creature>` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantExile` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:UntapAll` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Dredge` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCard.Card.Self+ActivePlayerCtrl` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Untaps.Phase` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.RedSource+YouCtrl` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Spawner>TriggeredTarget` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:YouRollThisTurn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:Attacks.TargetMax` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:Scry.ToBottom` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:TimeTravel.Amount` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChooseNumber.RememberChosen` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessWrong` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.GuessCorrect` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.RemoveChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.Guesser` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:AttachedTo Player.You` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AdditionalVillainousChoice` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:ValidCards.Card.Other+!token+!copiedSpell` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger:PhaseOutAll` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Drawn.OpponentTurn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Mill.MillPlus4` |
| 1 | 0 | 11. Unclassified | `LeavesPlay` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `loseControl:LoseControl` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:You may pay 0 rather than pay the echo cost for permanents you control.` |
| 1 | 0 | 11. Unclassified | `Creature.Other+blockingAlone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Other+attackingAlone` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:SubCounter<0/LOYALTY>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.Opponent+controlsElf_EQ0` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:Forage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeWizardOnly` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-diguntil` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.MaxRevealed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:ExileFromTop<1/Card>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `Card.SharesColorWith Imprinted.ExiledWithSource` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Card.SharesCMCWith Imprinted.ExiledWithSource` |
| 1 | 1 | 11. Unclassified | `trigger-cost:tapXType<5/Artifact;Creature/artifact or creature>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.DifferentPower` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:CopyPermanent.AttachedTo` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ManaRestriction` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GenericChoice.TargetType` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.Condition` |
| 1 | 0 | 11. Unclassified | `Creature.Unicorn` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.Pegasus` |
| 1 | 0 | 11. Unclassified | `Creature.Horse` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:doesNotShareNameWith Remembered` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Draw.OrString` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:PumpAll.ShowCurrentCard` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger:BlockersDeclared` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `trigger-param:Attacks.Mandatory` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.ConditionLifeTotal` |
| 1 | 0 | 10. Other Per-API Parameters | `param:GainLife.ConditionLifeAmount` |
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
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:TargetOnly.TargetMin` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:TargetOnly.TargetMax` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.Explore1` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:PhaseReversed` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:TurnReversed` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `targettype:Spell.numTargets EQ1+IsTargeting Self` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:Bargain` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Investigate.ConditionCheckSVar` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:param:Effect.ImprintCards.OriginalHost` |
| 1 | 0 | 11. Unclassified | `granted:replacement:imprinted` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:replacement:remembered` |
| 1 | 0 | 11. Unclassified | `granted:replacement:DamageDone.DBReplace` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:Creature.DamagedBy RememberedLKI` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:SetState.Amount` |
| 1 | 0 | 10. Other Per-API Parameters | `param:SetState.MinAmount` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<1/CARDNAME>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RemoveNonManaAbilities` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:ChooseNumber.Targeted` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Draw.Targeted` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.nonBasic:Nonbasic land` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockingEquipped` |
| 1 | 1 | 11. Unclassified | `trigger-cost:Mana<G\NumTimes>` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Mandatory` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Trap` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Vote.RememberVotedObjects` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:PutCounter.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:Tap.Defined` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `dig:revealed-destination` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:ChangeZoneAll.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Creature.EnchantedPlayerCtrl` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Sac<3/Creature> PayLife<3> Draw<3/Player.targetedBy>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:isBlockedByRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:ChangeZoneAll.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.!ChosenCard` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:SetCost` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:LosesGame.Player.lifeEQ13` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:MinMaxBlocker` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DigUntil.ShuffleCondition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundDestination` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoneFoundLibraryPosition` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:DigUntil.NoMoveFound` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-valid:Player.controlsLand.counters\_GE1\_CONTESTED` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `api:TapOrUntapAll` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.TurnTheTables` |
| 1 | 0 | 11. Unclassified | `Sideboard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZoneAll.Origin.Library` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `expr:ChangeZone.TargetMax` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:AddTurn.IsPresent` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AddTurn.PresentCompare` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:CopySpell.AddOneMore` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Bloodthirst:2` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Explore.DBScry` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Charm.RandomCompare` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Charm.RandomCompareSVar` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<7>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.Random` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:count:TriggeredSpellAbility` |
| 1 | 0 | 11. Unclassified | `granted:trigger-param:AbilityResolves.ValidSpellAbility` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<0/LOYALTY>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.ValidStack Ability.YouCtrl+otherAbility` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:CopySpellAbility.ValidStack Spell.YouCtrl` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Annihilator:X` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `condition:after-damageall` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:ChromaInGrave` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.HasXManaCost` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PumpAll.ConditionPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PutCounterAll.ConditionPhases` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Pump.ConditionZone` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedSource` |
| 1 | 0 | 11. Unclassified | `Card.Sphinx+Other+YouCtrl` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `param:ManifestDread.DefinedPlayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:Draw.DBDig` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `granted:defined:DealDamage.TriggeredDefender` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CastTotalManaSpent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.Dig` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Landwalk:Swamp` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.MayPlaySource` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `prompt:after-dealdamage` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.with-ValidTgts` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Phases.Self & Targeted-without-target` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:AlterAttribute.Defined` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `repeat:LoseLife.Defined` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `trigger-param:ChangesZone.CheckDefinedPlayer` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:RememberedLKI` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeLost.ValidPlayer` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `duration:End of Turn` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Cycled.FirstTime` |
| 1 | 0 | 10. Other Per-API Parameters | `param:TopCardOfLibraryIs` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayLookAt:maylookat:param.GameStage` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `defined:RememberedCard` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `condition:after-gainlife` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Seek.OrOtherConditionSVarCompare` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:Sacrifice.OrOtherConditionSVarCompare` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Destroy.TargetsWithEqualToughness` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:PayLife<2>` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Landwalk:Land.Artifact:artifact land` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:TapOrUntap.Targeted` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:RollDice.SwapRoll` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:Black` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Hexproof:Blue` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.Player.controlsPermanent.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Player.controlsPermanent.EnchantedBy` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `targets:ChangeZone.TgtZone` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:DigUntil.ImprintFound` |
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
| 1 | 1 | 03. Continuous, Layers, Durations & Grants | `param:Goad.Duration` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:SpellCast.NoColoredMana` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantBeCast:selector:cmcEven` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:NotedForVolatileChimera` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Creature+!sharesCreatureTypeWith Valid Creature.YouCtrl+!sharesCreatureTypeWith ValidGraveyard Creature.YouOwn` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$CardNumNotedTypes` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextOf` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.GainTextAbilities` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `trigger-valid:ValidCard.Land.ExiledWithSourceLKI` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredSpellAbility>TargetedObjects` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Equipped` |
| 1 | 0 | 11. Unclassified | `Creature.blockingSource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `repeat:Token.TokenAmount.after-iteration` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.OpponentTurn` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackerBlocked.IsPresent` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `trigger-param:AttackerBlocked.PresentCompare2` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `trigger-param:AttackerBlocked.IsPresent2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `delayed:RememberObjects.Execute.Pump` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.PresentZone` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `param:DealDamage.IsPresent` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeZone.Valid Creature.blockedBySource` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:AddCounter<1/M0M1>` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:CantTarget:param:SourceCanOnlyTarget` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:GainLife<1/Player.Opponent>` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.ParentTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `unless:payer:RememberedController` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `static:ReduceCost:validSpell:Spell.Dash` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.WardDmg` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.ImprintCards.Enchanted` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:attackedBattleThisTurn` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Draw.ActivationGameTypes` |
| 1 | 1 | 10. Other Per-API Parameters | `param:Counter.NonBasicSpell` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `expr:ChangeZoneAll.TargetMin` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-param:CounterRemoved.ValidPlayer` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Waterbend<2>` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `trigger-valid:Card.Self+dealtCombatDamageThisTurn Player` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `repeat:ChangeZone.RememberSearcher` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Shuffle.Player.IsRemembered` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:RepeatEach.DefinedCards:DirectRemembered.Land` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.Mobilize:1` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `static-param:Continuous.AddAbility.DelayedTrigger` |
| 1 | 0 | 11. Unclassified | `granted:delayed:ability-line` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.Targeted.Vampire` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `trigger-param:LifeGained.ValidPlayer` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.ShuffleCreature` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:ControlledBy Player.Active` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:X:count:Teamwork` |
| 1 | 0 | 10. Other Per-API Parameters | `param:ChooseNumber.NotLowest` |
| 1 | 1 | 06. Zone-Move, Hidden Search & Play-Exile | `replacement:Moved.Reveal` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Pump.ConditionPresent2` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:GainLife.RememberedController-without-producer` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `token-param:LockInText` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.CardChoices` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.Random` |
| 1 | 0 | 10. Other Per-API Parameters | `param:PreventDamage.PlayerChoices` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `api:MultiplePiles` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantBlockUnless` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `grants:staticAbilities.CantAttackUnless` |
| 1 | 0 | 11. Unclassified | `granted:static:CantBlockUnless` |
| 1 | 0 | 11. Unclassified | `granted:static:CantAttackUnless` |
| 1 | 1 | 05. Expressions, Counts & Amounts | `count:Targeted$TotalDamageReceivedThisTurn` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:CantPreventDamage:param:Affected` |
| 1 | 0 | 03. Continuous, Layers, Durations & Grants | `pump-param:KW.HIDDEN Damage that would be dealt to CARDNAME can't be redirected.` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Counter.StackDescription` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.RepeatSpellAbilities` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:Counter.UnlessPayer` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `trigger-param:Surveil.FirstTime` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.AffectedZone` |
| 1 | 0 | 10. Other Per-API Parameters | `param:Effect.Affected` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:Player.wasDealtDamageThisTurnBySource` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:nonArmy` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:blockedOrBeenBlockedSinceYourLastUpkeep` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:ChangeZone.ValidHand Land.IsRemembered` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `newController:Player.withMostTypeCreatureOnly` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:totalPT_EQX` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `unless:cost:Draw<1/Player.TriggeredTarget>` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `static:ReduceCost:activator:Player.IsRemembered` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:Pump.TargetedCard` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Investigate.Opponent` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Investigate.RememberInvestigatingPlayers` |
| 1 | 1 | 01. Condition & Activation Timing Gates | `param:Play.PlayerTurn` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `defined:ChangeCombatants.Valid Creature.attacking` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.Equipped` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.XMax` |
| 1 | 0 | 01. Condition & Activation Timing Gates | `repeat:DelayedTrigger.ConditionDefined` |
| 1 | 0 | 10. Other Per-API Parameters | `param:RepeatEach.IsCurse` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:DelayedTrigger.Execute.expr` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `param:Tap.RememberTargets` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.WithTotalCardTypes` |
| 1 | 1 | 02. Context: Remembered / LKI / Triggered | `valid:leastPowerControlledByTriggeredDefendingPlayer` |
| 1 | 1 | 04. Subjects, Selectors & Targets | `valid:dealtCombatDamageThisTurn You` |
| 1 | 1 | 10. Other Per-API Parameters | `param:DamageAll.ActivationLimit` |
| 1 | 1 | 08. Costs, Mana, Flow & Other Statics | `mana-cost:X` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `zone:ChangeZone.Destination.Sideboard` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `choosecard:zone.Sideboard` |
| 1 | 1 | 10. Other Per-API Parameters | `param:PreventDamage.Radiance` |
| 1 | 1 | 07. Triggers, Replacements & Delayed | `replacement:DamageDone.Healing` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:hasANonBasicLandType` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Returned` |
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
| 1 | 0 | 10. Other Per-API Parameters | `param:Sacrifice.SacValid-missing` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Sacrifice.Card.Self` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `valid:OwnedBy Player.TriggeredTarget` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `count:TriggeredAttacker$Valid Card` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:LoseLife.CardController` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:Effect.RememberObjects.TriggeredDefendingPlayer` |
| 1 | 1 | 09. Distinct Unimplemented APIs & Mechanics | `keyword:Debuff.Hexproof` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `unless:cost:Reveal<2/Card.Black>` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Moved.PutLibrary` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `static:MayPlay:valid:faceUp` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `branch:after-effect` |
| 1 | 1 | 11. Unclassified | `trigger-cost:ExileFromGrave<2/card>` |
| 1 | 0 | 10. Other Per-API Parameters | `param:AlterAttribute.IncludeAllComponentCards` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `param:AlterAttribute.RememberTargets` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedValidThisTurn Creature.Legendary` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:blockedByValidThisTurn Creature.Legendary` |
| 1 | 0 | 11. Unclassified | `phase:AddPhase.AfterPhase` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `count:FinishedEndOfTurnsThisTurn` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Assist` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.You & TriggeredSpellAbility>ManaSpender.Other` |
| 1 | 0 | 05. Expressions, Counts & Amounts | `param:FlipCoin.Amount` |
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
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerEven` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `valid:powerOdd` |
| 1 | 0 | 08. Costs, Mana, Flow & Other Statics | `repeat:check:after-pass` |
| 1 | 0 | 11. Unclassified | `zone-keyword:Offspring` |
| 1 | 0 | 04. Subjects, Selectors & Targets | `defined:Discover.TargetedOwner` |
| 1 | 0 | 09. Distinct Unimplemented APIs & Mechanics | `discover:player` |
| 1 | 0 | 06. Zone-Move, Hidden Search & Play-Exile | `param:ChangeZone.Tapped` |
| 1 | 0 | 07. Triggers, Replacements & Delayed | `replacement:Draw.RevealTop` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Discard.TriggeredAttackedTarget & You` |
| 1 | 0 | 02. Context: Remembered / LKI / Triggered | `defined:Draw.TriggeredAttackedTarget & You` |

# Complete Remaining Blocking Rules (commander-rules 95d89260a / ddaa5a06e)

Generated from FORGE_COVERAGE_DUMP (`forge_coverage_test.exe` against `forge-cards`, 35,471 total faces: 21,365 fully automated / 60.2%, 2,970 partly automated / 8.4%, 11,136 manual / 31.4%).

## 1. Overview & Blocker-Count Distribution

- **Total blocked faces:** **14106** (6721 sole-blocker + 7385 multi-blocker)
- **Total distinct blocking rules:** **5633**

This report covers all three layers of remaining automation work:
1. **Script-blocked faces (`14,106` = `2,970` partly automated + `11,136` manual):** broken down across all `5,633` blocking rules in Sections 2, 3, 6, and 7.
2. **Partially implemented mechanics (`Still-Manual.md`):** open manual leftovers on faces already counted inside the `21,365` automated bucket (Section 4; ranked at half weight under Plan rule 15).
3. **Keyword (`K:`) lines:** informational in `forge_coverage_test` (never veto a face), with partial spec-parser gaps and unmodelled non-evergreen keywords broken out in Section 5.

### Contents
- [1. Overview & Blocker-Count Distribution](#1-overview--blocker-count-distribution)
- [2. Rollup by Reason Family (prefix:)](#2-rollup-by-reason-family-prefix)
- [3. Cross-API Shared Parameter Rollup (param:<API>.<Param>)](#3-cross-api-shared-parameter-rollup-paramapiparam)
- [4. Still-Manual Partial Leftovers (`Still-Manual.md`)](#4-still-manual-partial-leftovers-still-manualmd)
- [5. Keyword (`K:`) Parser Gaps & Unmodelled Keywords](#5-keyword-k-parser-gaps--unmodelled-keywords)
- [6. All Remaining Blocking Rules >= 5 Faces (1299 of 5633 rules)](#6-all-remaining-blocking-rules--5-faces-1299-of-5633-rules)
- [7. Long Tail: Blocking Rules Affecting 1-4 Faces (4334 rules)](#7-long-tail-blocking-rules-affecting-1-4-faces-4334-rules)

| Blockers on face | Faces | % of blocked |
|---:|---:|---:|
| 1 | 6721 | 47.6% |
| 2 | 3166 | 22.4% |
| 3 | 1703 | 12.1% |
| 4 | 959 | 6.8% |
| 5 | 610 | 4.3% |
| 6 | 388 | 2.8% |
| 7 | 236 | 1.7% |
| 8+ (max 45) | 323 | 2.3% |

### Concentration across Top N rules

| Top N rules | Unique blocked faces touched | % of all 14,106 blocked faces | Faces cleared if all N solved |
|---:|---:|---:|---:|
| Top 10 | 1368 | 9.7% | 149 (1.1%) |
| Top 25 | 2831 | 20.1% | 460 (3.3%) |
| Top 50 | 4103 | 29.1% | 855 (6.1%) |
| Top 100 | 5405 | 38.3% | 1560 (11.1%) |
| Top 250 | 7745 | 54.9% | 3538 (25.1%) |
| Top 500 | 9871 | 70.0% | 5768 (40.9%) |
| Top 5633 | 14106 | 100.0% | 14106 (100.0%) |

## 2. Rollup by Reason Family (prefix:)

| Rank | Family | Unique Faces Blocked | Faces Exclusively in Family | Distinct Rules | Top Sub-Reasons |
|--:|---|--:|--:|--:|---|
| 1 | param: | 5763 | 2060 | 1659 | param:ChangeZone.ChangeType (246), param:ChangeZone.DefinedPlayer (211), param:ChangeZone.Chooser (178), param:ChangeZone.Hidden (172) |
| 2 | valid: | 1806 | 660 | 669 | valid:Player (198), valid:ExiledWithSource (57), valid:sameName (43), valid:ControlledBy TriggeredDefendingPlayer (38) |
| 3 | defined: | 1705 | 400 | 572 | defined:Remembered (115), defined:DealDamage.TriggeredPlayer (56), defined:CopyPermanent.TriggeredCardLKICopy (38), defined:ChangeZone.TriggeredCard (37) |
| 4 | static: | 1509 | 560 | 316 | static:count (308), static:mode.Continuous (119), static:combat (86), static:MayPlay:mayplay:limit (59) |
| 5 | trigger-param: | 1312 | 512 | 304 | trigger-param:Phase.IsPresent (134), trigger-param:Phase.CheckSVar (97), trigger-param:ChangesZone.Static (94), trigger-param:Phase.ValidPlayer (88) |
| 6 | expr: | 1258 | 564 | 67 | expr:DealDamage.NumDmg (172), expr:Token.TokenAmount (121), expr:Draw.NumCards (119), expr:PutCounter.CounterNum (93) |
| 7 | static-param: | 1148 | 451 | 104 | static-param:Continuous.AddKeyword (179), static-param:Continuous.EffectZone (157), static-param:Continuous.AddTrigger (133), static-param:Continuous.Condition (108) |
| 8 | trigger: | 1117 | 689 | 108 | trigger:ChaosEnsues (158), trigger:remembered (132), trigger:SetInMotion (84), trigger:Always (65) |
| 9 | zone: | 1085 | 78 | 77 | zone:ChangeZone.Origin.Exile (98), zone:ChangeZone.Origin.Hand (83), zone:ChangeZone.Destination.Exile (80), zone:ChangeZoneAll.Origin.Exile (75) |
| 10 | api: | 1074 | 422 | 88 | api:Bookkeeping (85), api:NameCard (74), api:ChooseSource (65), api:AddPhase (53) |
| 11 | replacement: | 790 | 307 | 256 | replacement:remembered (205), replacement:prevent:ValidSource (54), replacement:Untap (52), replacement:Moved.ETBTapped (37) |
| 12 | trigger-valid: | 643 | 255 | 320 | trigger-valid:Card.Self+IsSaddled (27), trigger-valid:Card.Self+wasCastByYou (27), trigger-valid:Creature.DamagedBy (21), trigger-valid:Card.YouCtrl,Emblem.YouCtrl (19) |
| 13 | targets: | 617 | 78 | 29 | targets:none (389), targets:many (92), targets:Counter.TargetType. (45), targets:ChangeZoneAll (24) |
| 14 | duration: | 408 | 35 | 26 | duration:Perpetual (125), duration:UntilHostLeavesPlayOrEOT (65), duration:Clone (50), duration:GainControl (32) |
| 15 | token-param: | 332 | 182 | 51 | token-param:ValidTgts (75), token-param:RememberTokens (60), token-param:ConditionCheckSVar (47), token-param:AttachedTo (41) |
| 16 | pump-param: | 279 | 149 | 92 | pump-param:KW.Fear (21), pump-param:KW.Suspend (16), pump-param:KW.HIDDEN CARDNAME must be blocked if able. (14), pump-param:KW.HIDDEN All creatures able to block CARDNAME do so. (12) |
| 17 | unless: | 240 | 142 | 127 | unless:payer:Player (23), unless:payer:Targeted (15), unless:payer:Remembered (10), unless:cost:PayEnergy<X> (9) |
| 18 | repeat: | 238 | 85 | 149 | repeat:ChooseCard.Choices (41), repeat:ChooseCard.RememberChosen (32), repeat:LoseLife.LifeAmount.expr (18), repeat:DealDamage.NumDmg.expr (15) |
| 19 | keyword: | 237 | 7 | 148 | keyword:Enchant:Creature (16), keyword:Protection from black (11), keyword:Protection from red (10), keyword:Protection from white (8) |
| 20 | condition: | 226 | 73 | 45 | condition:after-changezone (31), condition:after-putcounter (25), condition:CheckSVar (25), condition:SetState (25) |
| 21 | choosecard: | 223 | 1 | 14 | choosecard:defined (61), choosecard:zone.Hand (59), choosecard:zone.Exile (30), choosecard:no-choices (28) |
| 22 | grants: | 192 | 52 | 9 | grants:staticAbilities (68), grants:Abilities (51), grants:Triggers.leaves (36), grants:Replacements (17) |
| 23 | mana-cost: | 174 | 129 | 80 | mana-cost:SubCounter<X/STORAGE> (17), mana-cost:SubCounter<1/CHARGE> (16), mana-cost:AddCounter<1/LOYALTY> (13), mana-cost:tapXType<1/Creature> (8) |
| 24 | delayed: | 143 | 32 | 32 | delayed:ability-line (43), delayed:mode.SpellCast (31), delayed:RememberObjects.TriggeredNewCardLKICopy (21), delayed:RememberObjects.TriggeredAttackerLKICopy (18) |
| 25 | count: | 128 | 47 | 44 | count:PlayerCountOpponents (26), count:AffectedX (15), count:ValidExile (9), count:DungeonsCompleted (6) |
| 26 | prompt: | 126 | 50 | 18 | prompt:after-changezone (40), prompt:after-discard (19), prompt:after-sacrifice (18), prompt:after-token (11) |
| 27 | copy: | 110 | 2 | 1 | copy:exceptions (110) |
| 28 | makecard: | 93 | 0 | 3 | makecard:name (85), makecard:not-conjure (17), makecard:player (7) |
| 29 | trigger-zone: | 79 | 22 | 11 | trigger-zone:TriggerZones.Command (34), trigger-zone:TriggerZones.Graveyard (25), trigger-zone:Destination.Ante (5), trigger-zone:TriggerZones.Exile (5) |
| 30 | source: | 69 | 0 | 3 | source:Clone (27), source:CopyPermanent (24), source:CopySpellAbility (18) |
| 31 | token-owner: | 66 | 7 | 20 | token-owner:Targeted (22), token-owner:TargetedPlayer (8), token-owner:ThisTargetedPlayer (7), token-owner:TriggeredPlayer (6) |
| 32 | attribute: | 65 | 24 | 6 | attribute:Prepared (39), attribute:Solved (15), attribute:Plotted (4), attribute:Saddled (3) |
| 33 | dig: | 58 | 6 | 7 | dig:player (32), dig:amount (20), dig:destination (4), dig:found-destination (3) |
| 34 | newController: | 56 | 13 | 20 | newController:ParentTarget (11), newController:Player.Chosen (7), newController:TriggeredPlayer (6), newController:TargetedPlayer (4) |
| 35 | counter: | 51 | 0 | 3 | counter:PutCounter.type (36), counter:RemoveCounter.type (12), counter:MoveCounter.type (4) |
| 36 | shape: | 41 | 0 | 5 | shape:noSubject (28), shape:playerTargetWithoutCard (7), shape:targetAndDefined (4), shape:noTarget (2) |
| 37 | produced: | 40 | 30 | 12 | produced:Chosen (22), produced:Combo AnyDifferent (3), produced:Combo B Chosen (2), produced:Combo G Chosen (2) |
| 38 | branch: | 36 | 2 | 17 | branch:after-putcounter (11), branch:after-changezone (5), branch:after-draw (4), branch:after-genericchoice (2) |
| 39 | selector: | 34 | 6 | 25 | selector:ThisTurnEntered (9), selector:stickered (5), selector:AttachedTo Creature.YouCtrl (2), selector:Yanling (2) |
| 40 | mode: | 32 | 6 | 4 | mode:TurnFaceUp (18), mode:TurnFaceDown (8), mode:Unspecialize (5), mode:missing (1) |
| 41 | trigger-mana: | 30 | 16 | 16 | trigger-mana:produced:Any (6), trigger-mana:unread (5), trigger-mana:produced:Combo Any (3), trigger-mana:param:Produced (3) |
| 42 | animate: | 29 | 15 | 2 | animate:half-pt (19), animate:target-count (12) |
| 43 | types: | 29 | 14 | 1 | types:ChosenType (29) |
| 44 | amount: | 28 | 17 | 4 | amount:PreventDamage (14), amount:X (10), amount:UrzaAmount (3), amount:Y (1) |
| 45 | colors: | 27 | 9 | 2 | colors:ChosenColor (25), colors:All (2) |
| 46 | affected: | 25 | 6 | 3 | affected:AttachedBy Self (11), affected:Self (8), affected:missing (6) |
| 47 | mana-produced: | 22 | 2 | 8 | mana-produced:Combo Any (8), mana-produced:Combo R G (6), mana-produced:Chosen (3), mana-produced:Special EnchantedManaCost (1) |
| 48 | clonetarget: | 21 | 0 | 6 | clonetarget:Valid (14), clonetarget:Enchanted (2), clonetarget:Targeted (2), clonetarget:ChosenCard (1) |
| 49 | choose: | 19 | 0 | 7 | choose:color-shape (10), choose:type-Land (3), choose:type-shape (3), choose:defined (2) |
| 50 | type: | 18 | 9 | 3 | type:ChosenType (14), type:AllNonBasicLandType (3), type:ChosenType2 (1) |
| 51 | attach: | 9 | 3 | 5 | attach:choices (3), attach:chooser (2), attach:targets (2), attach:player (1) |
| 52 | targettype: | 9 | 1 | 9 | targettype:Spell.numTargets EQ1 (3), targettype:Spell.numTargets EQ1+IsTargeting Self (1), targettype:Instant (1), targettype:Instant.singleTarget (1) |
| 53 | target: | 8 | 2 | 3 | target:unexpected (7), target:player (6), target:ambiguous (1) |
| 54 | loseControl: | 6 | 1 | 2 | loseControl:UntilTheEndOfYourNextTurn (5), loseControl:EndOfCombat (1) |
| 55 | seek: | 5 | 1 | 1 | seek:player (5) |
| 56 | mana-amount: | 5 | 0 | 2 | mana-amount:4 (3), mana-amount:2 (2) |
| 57 | reflect-valid: | 4 | 3 | 4 | reflect-valid:Defined.ExiledWith (1), reflect-valid:Defined.ValidGraveyard Card.YouOwn (1), reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn (1), reflect-valid:Defined.Imprinted (1) |
| 58 | svar-missing: | 4 | 2 | 4 | svar-missing:+X (1), svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes (1), svar-missing:Count$YourSpeed (1), svar-missing:X (1) |
| 59 | cda: | 4 | 1 | 4 | cda:param.IsPresent (2), cda:param.Condition (1), cda:param.ExcludeZone (1), cda:param.RemoveCardTypes (1) |
| 60 | count-math: | 2 | 1 | 1 | count-math:DivideEvenlyDown (2) |
| 61 | cost: | 1 | 1 | 1 | cost:unknown (1) |
| 62 | discover: | 1 | 0 | 1 | discover:player (1) |
| 63 | gift: | 1 | 0 | 1 | gift:condition (1) |
| 64 | pt: | 1 | 0 | 1 | pt:Power=Targeted$CardToughness (1) |
| 65 | unparsed: | 1 | 0 | 1 | unparsed (1) |

## 3. Cross-API Shared Parameter Rollup (param:<API>.<Param>)

Top 40 parameter blockers summed across all APIs (unique faces blocked):

| Rank | Parameter | Unique Faces Blocked | APIs Affected |
|--:|---|--:|---|
| 1 | ValidTgts | 330 | BecomeMonarch, Branch, ChooseCard, ChoosePlayer, ChooseType, Clash (+25) |
| 2 | ConditionPresent | 322 | AddTurn, AlterAttribute, Animate, AnimateAll, ChangeZone, ChoosePlayer (+30) |
| 3 | ConditionCheckSVar | 306 | AlterAttribute, Amass, Attach, ChangeZone, ChangeZoneAll, ChooseCard (+53) |
| 4 | ChangeType | 247 | ChangeZone, Dig |
| 5 | ConditionDefined | 222 | AddPhase, AlterAttribute, Amass, Animate, ChangeZone, Cleanup (+23) |
| 6 | DefinedPlayer | 219 | ChangeZone, ChangeZoneAll, Manifest, ManifestDread |
| 7 | Chooser | 187 | ChangeTargets, ChangeZone, Charm, MustBlock, PutCounter |
| 8 | Shuffle | 181 | ChangeZone, ChangeZoneAll, DigUntil, Manifest |
| 9 | Hidden | 175 | ChangeZone, ChangeZoneAll, DestroyAll |
| 10 | Duration | 170 | ChangeZone, ChangeZoneAll, Goad, Protection, Pump, PumpAll |
| 11 | Defined | 136 | Amass, Attach, Branch, ChangeZone, ChangeZoneAll, Clash (+10) |
| 12 | PumpZone | 130 | Pump, PumpAll |
| 13 | ActivationPhases | 129 | ChangeZone, Charm, DamageAll, DealDamage, Debuff, Destroy (+17) |
| 14 | Mandatory | 122 | ChangeZone, Dig, Play, PutCounter, Sacrifice, SetState (+1) |
| 15 | GainControl | 119 | ChangeZone, Dig, DigUntil |
| 16 | RememberChanged | 118 | ChangeZone, ChangeZoneAll |
| 17 | PlayerTurn | 113 | AddTurn, Branch, ChangeZone, ChangeZoneAll, Charm, ChooseCard (+20) |
| 18 | TgtZone | 107 | Branch, ChooseCard, Clone, CopyPermanent, Counter, DelayedTrigger (+10) |
| 19 | AtRandom | 98 | ChangeZone, ChooseCard, GenericChoice, MakeCard |
| 20 | AtEOT | 97 | ChangeZone, ChangeZoneAll, CopyPermanent, Effect, Pump, PumpAll |
| 21 | CheckSVar | 93 | Amass, ChangeZone, ChangeZoneAll, ChooseColor, CopySpellAbility, DamageAll (+23) |
| 22 | ConditionCompare | 87 | ChangeZone, DealDamage, DelayedTrigger, Effect, Tap, Untap |
| 23 | nothing-remembered | 86 | Play |
| 24 | Tapped | 82 | ChangeZone, ChangeZoneAll, DigUntil, MakeCard, Phases |
| 25 | RevealValid | 79 | PeekAndReveal, Reveal |
| 26 | RememberObjects | 75 | ImmediateTrigger, Play, Regenerate, TargetOnly |
| 27 | LibraryPosition | 70 | ChangeZone, ChangeZoneAll, MakeCard |
| 28 | TargetsWithDefinedController | 64 | ChangeZone, DealDamage, Destroy, Goad, PutCounter, Tap (+1) |
| 29 | WithCounters | 63 | ChangeZone, Dig |
| 30 | OriginAlternative | 61 | ChangeZone |
| 31 | ForgetOtherRemembered | 60 | ChangeZone, ChangeZoneAll, ChooseCard, DigUntil |
| 32 | Controller | 59 | CopyPermanent, CopySpellAbility, Play, SacrificeAll |
| 33 | DefinedName | 55 | CopyPermanent, MakeCard |
| 34 | SelectPrompt | 54 | ChangeZone |
| 35 | StaticEffect | 53 | ChangeZone, ChangeZoneAll, Dig |
| 36 | Reveal | 52 | ChangeZone, ChooseCard, Draw, MakeCard |
| 37 | SVarCompare | 50 | ChangeZone, ChangeZoneAll, ChooseColor, CopySpellAbility, DealDamage, Destroy (+16) |
| 38 | Amount | 50 | ChangeZone, Draw, FlipCoin, Proliferate, RollDice, SetState (+1) |
| 39 | DamageSource | 50 | DamageAll, DealDamage |
| 40 | ImprintCards | 49 | Effect, TargetOnly |

## 4. Still-Manual Partial Leftovers (`Still-Manual.md`)

These items are **not** included in the `14,106` script-blocked count above: `forge_coverage_test` already counts their cards inside the `21,365` automated bucket, while edge cases or secondary steps stay manual (`cockatrice-commander.wiki/Still-Manual.md`, ranked at half weight under Plan rule 15).

- **Open Still-Manual items:** **243** across **130** areas
- **Rows with numeric face estimates:** **125** rows totaling **~4,956** faces (overlap is possible between rows in the same area, e.g. `Morph/Disguise`, `Foretell`, or `Link conditions`)
- **Rows without numeric face count (`?` / `few`):** **118** rows

### 4a. Rollup by Area

| Area | Open items | Known ~faces | Sources |
|---|--:|--:|---|
| Aura | 4 | ~1274+ | AURA-ATTACH, PR #459 |
| Link conditions | 3 | ~406 | CONDITION-GATE |
| MayPlay statics | 4 | ~309 | MAYPLAY-STATICS-2 |
| ValidSelector | 1 | ~185 | PR #37 |
| Mana abilities | 2 | ~177+ | PR #152, PR #39, #141, #152 |
| Unless costs | 5 | ~155+ | unless-costs, PR #134 |
| Morph/Disguise | 4 | ~155+ | KW-MORPH |
| Damage | 5 | ~137+ | DAMAGE-PARAMS, DAMAGE-PARAMS-2, LOSELIFE-TARGETED, PR #219, #332, #346 |
| Attach | 12 | ~126+ | ATTACH-NONSPELL, CANTATTACH, ATTACH-PARAMS, ATTACH-CHOICES, PR #493 / #499 |
| Combat | 7 | ~116 | COMBAT-REQS, PR #479, PR #45, PR #45, #97 |
| Triggered LKI | 4 | ~111+ | LKI-TRIGGERED |
| Granted abilities | 2 | ~96+ | PR #301 |
| Pump | 4 | ~95+ | #441, PUMP-PARAMS |
| Counters | 3 | ~94+ | CHANGEZONE-V2, PR #455, PR #121, #231 |
| Designations | 1 | ~83 | PR #22 |
| Discard | 1 | ~82 | PR #267 |
| GainControl | 1 | ~73 | PR #102 |
| Venture | 3 | ~63 | PR #484 |
| PayCost | 1 | ~60 | PR #36, #61, #79 |
| Partner with | 1 | ~52 | REPLACE-QW-2 |
| Repeat | 2 | ~48 | ALTER-REPEAT |
| Delayed triggers | 5 | ~47+ | DELAYED-TRIGGER |
| ChooseType / ChooseColor | 1 | ~47 | PR #113 |
| Triggers | 5 | ~45+ | TRIGGER-GATES-2, DISCARD-TRIGGERED, PR #498, PR #472, PR #104, #194 |
| Dig | 5 | ~43+ | DIG-PARAMS, DIG-PARAMS -> EXPR-AMOUNTS, DIG-PARAMS -> MAYLOOKAT-TOPLIB |
| Saga DFC | 1 | ~42 | PR #117, #140 |
| Tokens | 1 | ~41 | ATTACH-PARAMS |
| Replacement | 1 | ~37 | PR #405 |
| triggers | 3 | ~36 | TRIGGER-MODES-3 coverage dump |
| Effects | 3 | ~35+ | API-SMALL-1 |
| Divided counters | 1 | ~35 | FIGHT-DIVIDED |
| AlterAttribute | 3 | ~34 | ALTER-ATTRIBUTE |
| Reveal/Look | 3 | ~34 | REVEAL-LOOK |
| ETBReplacement | 1 | ~34 | K-TAIL |
| Reveal | 2 | ~33 | REVEAL-FROM-HAND |
| Escape | 1 | ~32 | PR #131 |
| Replacements | 4 | ~30+ | #500 REPLACE-MOVED, PR #98 |
| Enters as a copy | 3 | ~29+ | PR #416 |
| ReduceCost amount X | 1 | ~28 | REDUCECOST-X |
| Vote | 3 | ~27 | MINIGAMES |
| ChangeZoneAll | 2 | ~25 | STAPLES-1 |
| Fight / Damage | 1 | ~25 | PR #15, #95, #219, #332, #346 |
| Earthbend | 1 | ~23 | MANIFEST-FAMILY |
| Class | 1 | ~22 | K-TAIL |
| CantBlockBy | 1 | ~21 | #490 |
| Triggered target | 2 | ~20 | TRIGGERED-TARGET-2 |
| Continuous | 1 | ~20 | CONT-GRANTS-3 |
| etbCounter | 1 | ~20 | K-TAIL |
| TwoPiles | 1 | ~20 | MINIGAMES-2 |
| Granted keywords | 1 | ~17 | PR #142, #339 |
| ChangeTargets | 1 | ~15 | PR #253 |
| SacrificeAll | 1 | ~15 | SACRIFICE-PARAMS |
| Station | 1 | ~15 | SET-PT-STATION |
| MayLookAt top of library | 2 | ~14+ | MAYLOOKAT-TOPLIB |
| Foretell | 4 | ~13+ | KW-FORETELL, #458 |
| Player protection | 1 | ~12 | STAPLES-2 |
| AddPhase | 1 | ~11 | EXTRA-TURNS |
| Destroy | 1 | ~11 | DESTROY-REMEMBER |
| SkipPhase | 1 | ~11 | EXTRA-TURNS |
| Crew | 2 | ~7+ | PR #411, PR #427 |
| Equip | 1 | ~7 | K-TAIL |
| Suspend | 4 | ~6+ | #444 |
| ChangeZone | 5 | ~5+ | CHANGEZONE-V3, PR #455, PR #94, #100, #109, #204, PR #299 |
| Ring | 3 | ~5+ | RING-TEMPTS |
| Clash | 1 | ~4 | MINIGAMES-2 |
| Copy/Populate | 3 | ~2+ | POPULATE |
| Play | 2 | ~2+ | REMEMBERED-PLAY |
| Bolster | 2 | ~1+ | BOLSTER |
| Enters tapped | 1 | ~1 | REPLACE-QW |
| Madness | 4 | ? | KW-MADNESS |
| Ninjutsu | 3 | ? | KW-NINJUTSU |
| Alternative cost | 2 | ? | PR #208, PR #220 |
| Copy spell | 2 | ? | PR #236 |
| Cumulative upkeep | 2 | ? | PR #422 |
| Dice and coins | 2 | ? | PR #398 |
| Fight | 2 | ? | FIGHT-DIVIDED, PR #107, #124 |
| Mana | 2 | ? | MANA-QW, PR #39 |
| Manifest | 2 | ? | MANIFEST-FAMILY |
| Modal spells | 2 | ? | #383 (PR-WATCH), PR #383 |
| Pump Double | 2 | ? | #441 |
| SetPower | 2 | ? | SET-PT-STATION, PR #450 |
| SpellCast triggers | 2 | ? | PR #209, #319, #421, PR #93 |
| Adventure | 1 | ? | PR #209 |
| Amass | 1 | ? | PR #252, #313 |
| Auto-pass steps | 1 | ? | PR #213, #226 |
| Convoke | 1 | ? | PR #415 |
| CopyPermanent / Clone | 1 | ? | PR #122, #135 |
| Counter replacements | 1 | ? | PR #237, REPLACE-QW-2 |
| Devour | 1 | ? | PR #305 |
| ETB prompts | 1 | ? | PR #135, #145, #162, #229 |
| ETB triggers | 1 | ? | PR #9, #110, #224 |
| ExchangeControl | 1 | ? | #490 |
| Extra-turn queue UI | 1 | ~0 | EXTRA-TURNS |
| ExtraTurnDelayedTrigger$ | 1 | ? | EXTRA-TURNS |
| Fuse | 1 | ? | PR #209 |
| Generic choice | 1 | ? | PR #395 |
| Gift | 1 | ? | PR #347 |
| Impulse play | 1 | ? | PR #288 |
| Incubate | 1 | ? | MANIFEST-FAMILY |
| Kicker | 1 | ? | PR #150 |
| Land plays | 1 | ? | PR #312 |
| LibraryLook | 1 | ? | PR #91 |
| Loyalty cost | 1 | ? | PR #385 |
| MakeCard | 1 | ? | SEEK-MAKECARD |
| Mana spent at cast | 1 | ? | PR #146, #150, #202, #212, K-TAIL |
| Manual-move triggers | 1 | ? | PR #127, #194 |
| Monstrous | 1 | ? | PR #228 |
| Optional attack cost | 1 | ? | PR #368 |
| Optional cost | 1 | ? | PR #379 |
| Panharmonicon | 1 | ? | PR #372 |
| Phasing | 1 | ? | PR #298 |
| Planeswalker | 1 | ? | PR #15, #45, #204 |
| Player counters | 1 | ? | PR #378 |
| Protection | 1 | ? | PR #414 |
| Reduce cost | 1 | ? | PR #344 |
| Replacement damage | 1 | ? | PR #405 |
| SBA | 1 | ? | PR #58, #83, #103, #198 |
| Scale / History caps | 1 | ? | PR #73, #128, #133, #137, #160 |
| Scry | 1 | ? | DESTROY-REMEMBER |
| Seek | 1 | ? | SEEK-MAKECARD |
| SetState | 1 | ? | PR #92 |
| SkipUntap$ | 1 | ? | EXTRA-TURNS |
| Targeting | 1 | ? | REMEMBERED-PLAY |
| TgtZone | 1 | ? | I-009 |
| Token ETB | 1 | ? | PR #224 |
| Type-changing statics | 1 | ? | PR #173 |
| Undo | 1 | ? | PR #125, #182, #207 |
| Unearth | 1 | ? | PR #131 |
| Valid targets query | 1 | ? | PR #158 |
| Ward | 1 | ? | PR #149 |

### 4b. All Open Still-Manual Items

| # | Area | What stays manual | Faces | Source | Added |
|--:|---|---|--:|---|---|
| 1 | Aura | Aura spells with only K:Enchant: resolve onto the battlefield unattached and are attached by hand (CantAttach does not run on resolve) | ~1268 | PR #459 | 2026-12-07 |
| 2 | Link conditions | Effect/ChangeZone/Draw gates with unsupported selectors | ~200 | CONDITION-GATE | 2026-12-07 |
| 3 | ValidSelector | .blocking in ValidTgts$/ValidCards$ evaluates to Unknown outside combat-trigger events and refuses at resolve | ~185 | PR #37 | 2026-12-07 |
| 4 | Mana abilities | AB$ Mana abilities with RestrictValid$ (mana.restricted) add unrestricted pool mana with an advisory flag only | ~177 | PR #39, #141, #152 | 2026-12-07 |
| 5 | Link conditions | ConditionDefined RememberedLKI/Sacrificed/TriggeredCardLKICopy and ConditionZone off-battlefield | ~150 | CONDITION-GATE | 2026-12-07 |
| 6 | MayPlay statics | MayPlay price words are read but the cost itself (free cast, alt cost, any-type mana) is paid by hand | ~110 | MAYPLAY-STATICS-2 | 2026-12-07 |
| 7 | Granted abilities | Command_PayCost auto-payer skips mana abilities granted by AddAbility$ statics (tap via Command_TapForMana or by hand) | ~96 | PR #301 | 2026-12-07 |
| 8 | Pump | Duration$ Perpetual, UntilEndOfCombat, UntilHostLeavesPlayOrEOT, UntilUntaps, AsLongAsControl/InPlay, UntilYourNextUpkeep: apply and end the pump by hand | ~95 | PUMP-PARAMS | 2026-12-07 |
| 9 | Counters | keyword counters (Flying, Lifelink, Deathtouch, Indestructible, ...) do not grant keywords (and WithCounters keyword counters on graveyard returns are refused) | ~94 | PR #455 | 2026-12-07 |
| 10 | Morph/Disguise | Disguise ward {2} on the face-down permanent is not offered (a Ward offer would name the hidden card) | ~90 | KW-MORPH | 2026-12-07 |
| 11 | Designations | BecomeMonarch and TakeInitiative refuse when commander_rules is off | ~83 | PR #22 | 2026-12-07 |
| 12 | Discard | Mode$ RevealYouChoose shows the target's hand only to the caster privately without revealing or logging it to the table | ~82 | PR #267 | 2026-12-07 |
| 13 | Attach | tokens created attached (AttachedTo on Token/ChangeZone) | ~80 | ATTACH-NONSPELL | 2026-12-07 |
| 14 | MayPlay statics | Effect-hosted MayPlay with ExiledWithSource / IsImprinted / ChosenCard / remembered selectors and MayLookAt on private tops | ~80 | MAYPLAY-STATICS-2 | 2026-12-07 |
| 15 | GainControl | GainControl refuses stealing an attached permanent (e.g. an attached Equipment or Aura) | ~73 | PR #102 | 2026-12-07 |
| 16 | Damage | Defined$ Targeted on Draw, Discard, Sacrifice, Mill (the same earlier-target form, not read there); LoseLife/DealDamage Targeted that names a card for a life effect, ParentTarget, TargetedOwner/TargetedPlayer forms | ~70 | LOSELIFE-TARGETED | 2026-12-07 |
| 17 | MayPlay statics | AffectedZone Hand, ValidSA (Blitz/Warp/Sneak/Mutate/Bestow), EffectZone Command, MayPlayDontGrantZonePermissions, MayPlayPlayer, ValidAfterStack | ~60 | MAYPLAY-STATICS-2 | 2026-12-07 |
| 18 | PayCost | Command_PayCost returns Unsupported for Phyrexian, snow, and twobrid mana shards (and ReduceCost leaves non-generic/colored shards unchanged) | ~60 | PR #36, #61, #79 | 2026-12-07 |
| 19 | Unless costs | PayEnergy, Return, ExileFromGrave, AddCounter/SubCounter unless costs | ~60 | unless-costs | 2026-12-07 |
| 20 | MayPlay statics | MayPlayLimit (once per turn) permissions; need per-turn use state | ~59 | MAYPLAY-STATICS-2 | 2026-12-07 |
| 21 | Link conditions | gates behind an earlier board change (apply-time evaluation) | ~56 | CONDITION-GATE | 2026-12-07 |
| 22 | Triggered LKI | ValidTgts ControlledBy TriggeredDefendingPlayer selector (ControlledBy TriggeredTarget done in #498) | ~56 | LKI-TRIGGERED | 2026-12-07 |
| 23 | Triggered LKI | Defined$ TriggeredPlayer for Discard and DealDamage (TriggeredTarget on DamageDone done in #492/#498) | ~55 | LKI-TRIGGERED | 2026-12-07 |
| 24 | Partner with | Partner with ETB tutor (target player may search for the named partner) is not automated and coverage gives no blocker for it: Pir, Imaginative Rascal and other Partner-with pairs | ~52 | REPLACE-QW-2 | 2026-12-07 |
| 25 | Combat | combat damage with Toxic or a commander with Infect is refused (deal by hand) | ~48 | PR #45 | 2026-12-07 |
| 26 | ChooseType / ChooseColor | SP$ ChooseType and SP$ ChooseColor on instants and sorceries refuse at resolve (require permanent source) | ~47 | PR #113 | 2026-12-07 |
| 27 | Triggers | TriggerCount$DamageAmount on DamageDoneOnce triggers (total batched damage is not recorded) | ~45 | PR #472 | 2026-12-07 |
| 28 | Venture | targeted dungeon rooms (Mad Mage, Phandelver, Undercity target lists) and Undercity/Initiative-only dungeons are resolved/entered by hand | ~45 | PR #484 | 2026-12-07 |
| 29 | Saga DFC | double-faced Saga final-chapter exile-and-return transformed stays manual on Saga triggers, and effect Transformed$ True refuses stolen Sagas (owner != caster), copies/face-down cards, or back faces needing counters/hosts | ~42 | PR #117, #140 | 2026-12-07 |
| 30 | Tokens | A token created attached (token AttachedTo$ Targeted/Remembered/Self); blocked: needs server_card_effects.cpp CreateTokens hunks owned by #483/#488 | ~41 (8 sole) | ATTACH-PARAMS | 2026-12-07 |
| 31 | Damage | ReplaceDyingDefined other Defined forms; DamageDone.Prevent leftovers; DamageSource non-Self forms; manual (non-automated) moves ignore the exile-instead-of-dying mark | ~40 | DAMAGE-PARAMS | 2026-12-07 |
| 32 | Repeat | conditional repeats (RepeatCheckSVar/RepeatPresent/RepeatOptional/RepeatDefined) re-measure the board after each pass | ~40 | ALTER-REPEAT | 2026-12-07 |
| 33 | Unless costs | non-mana unless cost asked of a targeted/countered player (unless:cost under Targeted/TargetedController payer) | ~40 | unless-costs | 2026-12-07 |
| 34 | Combat | combat damage to Battles (defense counter loss) stays manual (adjust by hand) | ~37 | PR #45, #97 | 2026-12-07 |
| 35 | Replacement | Command-zone damage replacement lines, Hellbent/Chosen/Remembered conditions, and ReplaceToken \| Type$ AddToken lines (Academy Manufactor, Chatterfang) stay manual | ~37 | PR #405 | 2026-12-07 |
| 36 | Divided counters | PutCounter divided via Choices$/ChoiceAmount (no targets), RemovePhase$, and X-sized DividedAsYouChoose on other APIs (PreventDamage, DealDamage expr) | ~35 | FIGHT-DIVIDED | 2026-12-07 |
| 37 | Effects | Connive (draw, discard, +1/+1 counter if nonland discarded) | 35 | API-SMALL-1 | 2026-12-07 |
| 38 | Morph/Disguise | Megamorph +1/+1 counter and Cloak stay manual (Manifest landed in #477) | ~35 | KW-MORPH | 2026-12-07 |
| 39 | ETBReplacement | etbcopy params (copy_spec owned by #445) | 34 | K-TAIL | 2026-12-07 |
| 40 | Escape | Escape casts via Command_PayCost charge only the mana cost; exiling the other graveyard cards stays manual | ~32 | PR #131 | 2026-12-07 |
| 41 | Delayed triggers | DelayedTrigger on an A: line (AB$/SP$ DelayedTrigger, e.g. Graceful Reprieve, Adarkar Valkyrie): delayed:ability-line | ~30 | DELAYED-TRIGGER | 2026-12-07 |
| 42 | Morph/Disguise | Morph costs that are not mana (Reveal, PayLife, Discard...) are paid and turned up by hand | ~30 | KW-MORPH | 2026-12-07 |
| 43 | Reveal | Reveal Random$ (random hand card), RevealDefined$ (reveal Remembered/Self/Chosen cards), RevealAllValid$ (target player's matching cards, look + choose follow-up) | ~30 | REVEAL-FROM-HAND | 2026-12-07 |
| 44 | Unless costs | X/ChosenNumber life, discard or sacrifice amounts and mixed mana+part unless costs | ~30 | unless-costs | 2026-12-07 |
| 45 | Dig | DigNum count shapes count_expr can't read (ThisTurnEntered, Bargained, CardTypes, TargetedPlayer$CardsInLibrary/HalfUp, ...) | ~28 (12 sole) | DIG-PARAMS -> EXPR-AMOUNTS | 2026-12-07 |
| 46 | ReduceCost amount X | Devotion, multi-zone (Exile/Hand/Library) counts, StartingPlayer, CommanderCastFromCommandZone, DifferentCardNames, CreatureType, modified, canProduceManaColor counts in cost amounts | ~28 | REDUCECOST-X | 2026-12-07 |
| 47 | Fight / Damage | Fight, DealDamage, DamageAll, and RepeatCards (DamageSource$) refuse when a fighter or source has printed Lifelink, Infect, Wither, or Deathtouch | ~25+ | PR #15, #95, #219, #332, #346 | 2026-12-07 |
| 48 | Unless costs | Ward with a non-mana cost (life, discard, sacrifice) | ~25 | unless-costs | 2026-12-07 |
| 49 | Earthbend | Earthbend keyword (implicit target land + return-on-death state) | ~23 | MANIFEST-FAMILY | 2026-12-07 |
| 50 | Reveal/Look | Reveal (cards from hand: RevealValid/RevealDefined/AnyNumber/Random) is not automated | 23 | REVEAL-LOOK | 2026-12-07 |
| 51 | Class | level-up triggers need a server_trigger_offers trigger | 22 | K-TAIL | 2026-12-07 |
| 52 | CantBlockBy | CheckSVar this-turn counts (spells cast, cards drawn), Threshold/Blessing, tapped/damage/counter selfs, Land.Snow and +Land DefenderCtrl shapes | ~21 | #490 | 2026-12-07 |
| 53 | Combat | CantBlockBy residual shapes (CheckSVar conditions, EnchantedBy/noName/cmcEven selectors) stay unchecked (DefenderCtrl done in #490) | ~21 | COMBAT-REQS | 2026-12-07 |
| 54 | AlterAttribute | Prepared attribute (copy-cast stays manual) | ~20 | ALTER-ATTRIBUTE | 2026-12-07 |
| 55 | Continuous | Continuous.CanBlockAmount (can block an additional N creatures) stays manual; server_combat_restrictions.cpp held by #490 | ~20 | CONT-GRANTS-3 | 2026-12-07 |
| 56 | etbCounter | Convoked$Amount, Count$Compare, ExactManaCostGraveyard, ValidExile ExiledWithSource, PlayerCount*, ThisTurnCast, CheckSVar Mod/OtherRedCast counts and conditions | ~20 | K-TAIL | 2026-12-07 |
| 57 | TwoPiles | TwoPiles with FaceDown, Zone$ (non-library piles), DefinedCards$ Targeted, RememberChosen (the piles stay by hand) | ~20 | MINIGAMES-2 | 2026-12-07 |
| 58 | Enters as a copy | SetColor, IntoPlayTapped, Duration, SubAbility, RememberCloneOrigin, computed SetPower (X), Defined/CloneTarget stay manual, and added keywords are not seen by targeting/SBA | ~19 | PR #416 | 2026-12-07 |
| 59 | Granted keywords | Mode$ Continuous \| AddKeyword$ (and Effect \| AddKeyword$) grants of Riot, Myriad, Undying, Persist, Dethrone, Evolve, Training, Mentor, Battle cry, Cascade, Exalted, Prowess, Melee, Hexproof, Shroud, Ward:N, Flash, and Convoke are display-only | ~17+ | PR #142, #339 | 2026-12-07 |
| 60 | Venture | 704.5t dungeon completion SBA and "completed a dungeon" conditions (DungeonCompleted) stay manual | ~17 | PR #484 | 2026-12-07 |
| 61 | Attach | DB$ Attach naming a host by Defined$ while also targeting (Defined + ValidTgts), several hosts, player hosts/curses, Move$ | ~15 | ATTACH-NONSPELL | 2026-12-07 |
| 62 | ChangeTargets | redirecting an activated/triggered ability on the stack (TargetType$ Activated/Triggered/SpellAbility), a multi-target spell, or a face-down spell refuses at resolve time | ~15 | PR #253 | 2026-12-07 |
| 63 | ChangeZoneAll | optional player target (TargetMin 0) or library destination (Endurance); card targets | ~15 | STAPLES-1 | 2026-12-07 |
| 64 | SacrificeAll | Defined$ Targeted/Remembered/Triggered/ChosenCard forms and Controller$ TriggeredPlayer/OriginalHostController stay manual | ~15 | SACRIFICE-PARAMS | 2026-12-07 |
| 65 | Station | Station-gated AddTrigger/AddAbility/AddStaticAbility grants are applied by hand | ~15 | SET-PT-STATION | 2026-12-07 |
| 66 | triggers | LandPlayed Static$ (land-play statics) and ValidSA$ | 15 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| 67 | Damage | DamageDone.Prevent shapes needing combat relations (blockingSource, blockedBySource, attackersBandedWith), enchanted source, withFirst Strike, ValidCause/IsPresent, CheckSVar count | ~14 | DAMAGE-PARAMS-2 | 2026-12-07 |
| 68 | MayLookAt top of library | Look-only (MayLookAt You) cards: casting/playing from the top stays by hand unless reveal is turned on; server_play_permissions needs a public top card | ~14 | MAYLOOKAT-TOPLIB | 2026-12-07 |
| 69 | Damage | param:DealDamage.DamageSource non-Self: Targeted on the same link (target deals damage to itself), TriggeredAttacker(LKICopy), Enchanted, Imprinted, ChosenCard; needs server_card_effects.cpp arm changes | ~13 | DAMAGE-PARAMS-2 | 2026-12-07 |
| 70 | Replacements | Global 'others enter tapped' (Kismet, Authority of the Consuls, Blind Obedience, Archon of Emeria): needs a Server_Game::applyEnterReplacements hook, parked while server_game.cpp has 5 open PRs | ~13 | #500 REPLACE-MOVED | 2026-12-07 |
| 71 | triggers | CounterAddedOnce ValidSource$ (what put the counters) | 13 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| 72 | Player protection | A player with protection from everything can't be enchanted, and the Pump isn't blocked by it for other actors; targeting a protected player by an opponent's spell isn't refused (only damage is prevented) | ~12 | STAPLES-2 | 2026-12-07 |
| 73 | AddPhase | extra combat/main phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| 74 | Destroy | targeted Destroy RememberDestroyed (remember the destroyed card for later links) | 11 | DESTROY-REMEMBER | 2026-12-07 |
| 75 | SkipPhase | skipped phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| 76 | AlterAttribute | Saddled, Harnessed, Plotted, Solved, Commander attributes (per-card state not built) | ~10 | ALTER-ATTRIBUTE | 2026-12-07 |
| 77 | Attach | RememberAttached$ and Object$ forms other than Self/Targeted/ParentTarget | ~10 | ATTACH-PARAMS | 2026-12-07 |
| 78 | ChangeZoneAll | targeted player with a battlefield origin (River's Rebuke, Hurkyl's Recall) | ~10 | STAPLES-1 | 2026-12-07 |
| 79 | Enters as a copy | ChoiceZone and graveyard copies are chosen and applied by hand | ~10 | PR #416 | 2026-12-07 |
| 80 | Foretell | Foretold/ForetellAnyTurn/Mode$ Foretell trigger and MayPlay Foretold shapes | ~10 | KW-FORETELL | 2026-12-07 |
| 81 | Reveal/Look | RevealHand with Optional, ImprintRevealed, RememberRevealedPlayer, RememberTargets, UnlessCost | ~10 | REVEAL-LOOK | 2026-12-07 |
| 82 | Triggered target | ControlledBy TriggeredTarget in handlers with their own fact building (ChangeZone/GainControl pickers); OwnedBy TriggeredTarget | ~10 | TRIGGERED-TARGET-2 | 2026-12-07 |
| 83 | Triggered target | TriggeredTarget on triggers other than DamageDone (BecomesTarget, ChangesZone, Attached) | ~10 | TRIGGERED-TARGET-2 | 2026-12-07 |
| 84 | Delayed triggers | Delayed ChangesZone with ValidCard Card.Self / StrictlySelf / EnchantedBy (Animate Dead family): delayed:ChangesZone.ValidCard | ~9 | DELAYED-TRIGGER | 2026-12-07 |
| 85 | Replacements | Conditional 'doesn't untap' (IsPresent, CheckSVar, attackedLastTurn, ChosenType, monarch): needs effect_support.cpp, held by #488/#494/#498 | ~9 | #500 REPLACE-MOVED | 2026-12-07 |
| 86 | Vote | Secretly$ / VoteCard / player votes | ~9 | MINIGAMES | 2026-12-07 |
| 87 | Vote | StoreVoteNum$ (vote counts) | ~9 | MINIGAMES | 2026-12-07 |
| 88 | Vote | Vote Defined$ other than Player; extra-vote statics (Tivadar-style) | ~9 | MINIGAMES | 2026-12-07 |
| 89 | Dig | Choser$ Targeted: the target player chooses instead of the caster | ~8 | DIG-PARAMS | 2026-12-07 |
| 90 | Repeat | a Repeat link with its own targets, or a count from trigger values (TriggerCount) | ~8 | ALTER-REPEAT | 2026-12-07 |
| 91 | Replacements | Moved-to-exile redirects with a SubAbility (Ravenous Slime, Kalitas, Head of the Hunt, Nemata) or an Other selector (Void Maw) | ~8 | #500 REPLACE-MOVED | 2026-12-07 |
| 92 | triggers | Scry/Surveil limits and gates (ActivationLimit, FirstTime, ToBottom) | 8 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| 93 | Attach | RememberAttached$ True (the attached card is not remembered for later links) | 7 | ATTACH-CHOICES | 2026-12-07 |
| 94 | Crew | Mode$ Crewed triggers ("whenever this crews a Vehicle") do not fire (only Taps fires) and unknown-power (*) creatures cannot crew | ~7 | PR #427 | 2026-12-07 |
| 95 | Dig | Attacking$: Dig puts the creature onto the battlefield attacking | ~7 | DIG-PARAMS | 2026-12-07 |
| 96 | Equip | Equip:N:Flavor Name lines read as a selector | 7 | K-TAIL | 2026-12-07 |
| 97 | Aura | Aura swap / moving an Aura (Attach Move, Aura Graft shapes) stays manual | 6 | AURA-ATTACH | 2026-12-07 |
| 98 | Attach | Choices$ / Move$ whose ValidTgts or Choices use AttachedTo or Targeted-relative selectors (move an Aura, same controller as the target) | 5 | ATTACH-CHOICES | 2026-12-07 |
| 99 | ChangeZone | WithCounters on Defined$/Remembered returns, comma type lists (Perennation), and X amounts stay manual | ~5 | PR #455 | 2026-12-07 |
| 100 | Combat | MustBlock with Choices$/Chooser$ (an opponent picks the creature that must block): the players pick it by hand | ~5 | COMBAT-REQS | 2026-12-07 |
| 101 | Delayed triggers | Delayed ChangesZone chains that read TriggeredCard to move the dead card (Cryptek, Melira): defined:ChangeZone.TriggeredCard | ~5 | DELAYED-TRIGGER | 2026-12-07 |
| 102 | Ring | Whenever the Ring tempts you triggers when you control no creature (no bearer, so no event); tempting a player other than you | ~5 | RING-TEMPTS | 2026-12-07 |
| 103 | Suspend | K:Suspend:X (not expanded) | ~5 | #444 | 2026-12-07 |
| 104 | AlterAttribute | Suspected: un-suspecting (Activate$ False) and Defined$ Valid ...IsSuspected selectors | ~4 | ALTER-ATTRIBUTE | 2026-12-07 |
| 105 | Attach | Player hosts (Choices$ Player / Opponent, PlayerChoices$, Curses) | 4 | ATTACH-CHOICES | 2026-12-07 |
| 106 | Clash | trigger:Clashed (Mode$ Clashed triggers after a clash) and Clash with RememberClasher or more than one WinSubAbility shape | ~4 | MINIGAMES-2 | 2026-12-07 |
| 107 | Combat | MustBlock ValidTgts$ with Creature.DefenderCtrl (e.g. Avalanche Tusker attack triggers) stays manual | ~3 | PR #479 | 2026-12-07 |
| 108 | Delayed triggers | RememberObjects forms the delayed spec cannot read (Targeted.YouDontCtrl, TriggeredNewCardLKICopy) | ~3 | DELAYED-TRIGGER | 2026-12-07 |
| 109 | Foretell | {2} foretell payment while a foretelling cost changer is out (Ranar, Cosmos Charger, Niko Defies Destiny; pay by hand) | ~3 | #458 | 2026-12-07 |
| 110 | Reveal | Reveal Optional with OptionalDecider, RevealToAll/RevealTitle/PlayerTurn/BecomeStartingPlayer (pregame reveals) | ~3 | REVEAL-FROM-HAND | 2026-12-07 |
| 111 | Attach | Choices$ with another chooser (Chooser$ TriggeredCardController): the controller of the triggering card picks | 2 | ATTACH-CHOICES | 2026-12-07 |
| 112 | Attach | DB$ Attach with multiple/computed TargetMax$ (e.g. Armory Automaton) and Object$ + Defined$ together on Choices$ stay manual | ~2 | PR #493 / #499 | 2026-12-07 |
| 113 | Combat | MustBlock with several attackers and no BlockAllDefined$ True (block one of them): the players pick which | ~2 | COMBAT-REQS | 2026-12-07 |
| 114 | Play | ValidSA$ cmcLEY/cmcLEZ selectors (Glamdring, Press the Enemy) | 2 | REMEMBERED-PLAY | 2026-12-07 |
| 115 | Attach | CantAttach ValidCardToTarget$ (Auras cast at a permanent, e.g. Guardian Beast) stays manual when its Target$ matches | 1 | CANTATTACH | 2026-12-07 |
| 116 | Bolster | Bolster$ with RememberCards$ or with a subject param (Defined$/ValidTgts$/Choices$) | ~1 | BOLSTER | 2026-12-07 |
| 117 | Copy/Populate | populate whose copy gains keywords and is sacrificed at end of turn (PumpKeywords$/AtEOT$) | 1 | POPULATE | 2026-12-07 |
| 118 | Copy/Populate | populate whose token copy attacks (TokenAttacking$) | 1 | POPULATE | 2026-12-07 |
| 119 | Enters tapped | Behold unless-cost (enters tapped unless you behold a card): Theorist's Sanctum | ~1 | REPLACE-QW | 2026-12-07 |
| 120 | Reveal/Look | RearrangeTopOfLibrary with RearrangePlayer (another player rearranges) | 1 | REVEAL-LOOK | 2026-12-07 |
| 121 | Suspend | Greater Gargadon suspended gate (no suspended property, no PresentZone Exile) | ~1 | #444 | 2026-12-07 |
| 122 | Venture | CantVenture and Venture for other players (Defined$ other than You) stay manual | ~1 | PR #484 | 2026-12-07 |
| 123 | Combat | MustBlock requirement checks flying/reach only; other evasion (menace, shadow, landwalk, protection) is left to the players | ~0 | COMBAT-REQS | 2026-12-07 |
| 124 | Dig | Targeted Dig putting another player's cards into a hand or onto the battlefield (refused at resolve) | ~0 | DIG-PARAMS | 2026-12-07 |
| 125 | Extra-turn queue UI | no client event or notice for the queue | 0 | EXTRA-TURNS | 2026-12-07 |
| 126 | Adventure | casting the permanent half of an Adventure card from exile (On an adventure) stays manual | ? | PR #209 | 2026-12-07 |
| 127 | Alternative cost | S:Mode$ AlternativeCost cannot be paid for casts from a graveyard | ? | PR #220 | 2026-12-07 |
| 128 | Alternative cost | tapXType and ManaRestriction alternative costs are paid by hand | ? | PR #208 | 2026-12-07 |
| 129 | Amass | Amass refuses at resolve when a token doubler/tripler creates >1 Army, an Army token was planned earlier in the resolve, or a type-changing static is out | ? | PR #252, #313 | 2026-12-07 |
| 130 | Attach | a Defined$ host (e.g. TriggeredCardLKICopy) that left the battlefield before the attach resolves: refused | ? | ATTACH-NONSPELL | 2026-12-07 |
| 131 | Attach | an Aura or other attacher whose host legality the server can't read (non-Equipment, non-Fortification, unparsed Enchant) | ? | ATTACH-NONSPELL | 2026-12-07 |
| 132 | Attach | CantAttach statics whose selector answers Unknown (type tests while a type-changing static is out) leave the attach to the player | ? | CANTATTACH | 2026-12-07 |
| 133 | Aura | Auras put onto the battlefield without being cast (choose host on ETB) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| 134 | Aura | Enchant-player Curses (attach:player / attach:curse) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| 135 | Auto-pass steps | a draw step held back by a trigger never auto-advances to Main 1 after resolving; defender leaving mid-combat, no-attacker combat, and effect draws stay manual | ? | PR #213, #226 | 2026-12-07 |
| 136 | Bolster | bolster when a candidate creature's P/T has a static the server can't work out, an unreadable toughness, or an unknown creature match (refused, bolster by hand) | ? | BOLSTER | 2026-12-07 |
| 137 | ChangeZone | LibraryPosition 1 (second from top) for spells on the stack | ? | CHANGEZONE-V3 | 2026-12-07 |
| 138 | ChangeZone | Origin$ Stack refuses graveyard casts (Flashback/Escape), commanders to non-exile, and face-down spells; CounterSpell undo does not redraw targeting arrows | ? | PR #299 | 2026-12-07 |
| 139 | ChangeZone | putting Planeswalkers, Battles, face-down/copy cards, or unscripted cards onto the battlefield via effects refuses (resolve by hand) | ? | PR #94, #100, #109, #204 | 2026-12-07 |
| 140 | ChangeZone | WithCounters on graveyard ChangeType picks (LeaveRememberedEffect) and library searches | ? | CHANGEZONE-V3 | 2026-12-07 |
| 141 | Convoke | face-down or unscripted creatures are tapped for convoke by hand | ? | PR #415 | 2026-12-07 |
| 142 | Copy spell | choosing new targets for a copy: redraw its arrows by hand | ? | PR #236 | 2026-12-07 |
| 143 | Copy spell | copies of permanent spells on the stack resolve onto the battlefield by hand, and copying a face-down spell on the stack is refused | ? | PR #236 | 2026-12-07 |
| 144 | Copy/Populate | populate when a creature token you control is scriptless, face down, in another face or a copy with exceptions (whole populate stays manual) | ? | POPULATE | 2026-12-07 |
| 145 | CopyPermanent / Clone | CopyPermanent, Clone, and ETB-copy (offerEnterCopies) refuse to copy tokens, copies, face-down permanents, or alternate-face permanents | ? | PR #122, #135 | 2026-12-07 |
| 146 | Counter replacements | One-more/double counter lines are not applied to proliferate, -1/-1 and poison counters from infect/wither damage, PW loyalty-cost (+N) counters, or Saga lore counters (only PutCounter, ETB counters, starting PW loyalty, devour, explore, multiply) | ? | PR #237, REPLACE-QW-2 | 2026-12-07 |
| 147 | Counters | counters planned by CounterDefinedHandler (Adapt, Monstrosity, Choices$, comma lists) are unseen by same-resolve Count$CardCounters, and CounterPick ignores unnamed plain counters | ? | PR #121, #231 | 2026-12-07 |
| 148 | Counters | finality counter: a creature with one that would die is not exiled instead (returned-with-finality cards place the counter only) | ? | CHANGEZONE-V2 | 2026-12-07 |
| 149 | Crew | Crew X (variable crew power) is crewed by hand | ? | PR #411 | 2026-12-07 |
| 150 | Cumulative upkeep | non-mana upkeep costs (PayLife, Discard) are paid by hand | ? | PR #422 | 2026-12-07 |
| 151 | Cumulative upkeep | upkeep costs with variables or other payers are paid by hand | ? | PR #422 | 2026-12-07 |
| 152 | Damage | DamageSource$ TriggeredCard refuses if the entering permanent left the battlefield, Targeted/ParentTarget refuse if earlier link had >1 target, and RepeatCards Remembered skips ValidSource$ prevention | ? | PR #219, #332, #346 | 2026-12-07 |
| 153 | Delayed triggers | Delayed ChangesZone from a zone other than the battlefield (Origin Graveyard/Exile/Any, e.g. Jailbreak): delayed:ChangesZone.Origin | ? | DELAYED-TRIGGER | 2026-12-07 |
| 154 | Devour | Devour X and Devoured-count cards are counted by hand | ? | PR #305 | 2026-12-07 |
| 155 | Dice and coins | FlipCoin with FlipUntilYouLose, Amount or per-player flips by hand | ? | PR #398 | 2026-12-07 |
| 156 | Dice and coins | RollDice with modifiers, result SVars or several dice is rolled by hand | ? | PR #398 | 2026-12-07 |
| 157 | Dig | WithMayLook: looking at the face-down exiled cards after the Dig resolves (shown once at exile; later via manual peek / MayLookAt static) | ? | DIG-PARAMS -> MAYLOOKAT-TOPLIB | 2026-12-07 |
| 158 | Effects | Debuff of keywords read through facts.keywords selectors (not combatKeywordsOf), Indestructible/Hexproof | ? | API-SMALL-1 | 2026-12-07 |
| 159 | Effects | Fog and Goad state is not shown to a reconnecting client (fillRulesGameState in server_game.cpp) | ? | API-SMALL-1 | 2026-12-07 |
| 160 | Enters as a copy | copy exceptions AddTriggers/AddAbilities/AddSVars/NewName/NonLegendary by hand | ? | PR #416 | 2026-12-07 |
| 161 | ETB prompts | a second ETB-copy, ETB-choose, ETB-devour, shockland, or reveal-land entering in one command (or while a prompt is open) refuses and stays manual | ? | PR #135, #145, #162, #229 | 2026-12-07 |
| 162 | ETB triggers | non-token cards put onto the battlefield by an effect (ChangeZone, ChangeZoneAll, Dig, DigUntil, library search) offer no ChangesZone ETB triggers (exilelinks::returnOrphaned excepted) | ? | PR #9, #110, #224 | 2026-12-07 |
| 163 | ExchangeControl | player targets, RememberExchanged, ExchangeControlVariant | ? | #490 | 2026-12-07 |
| 164 | ExtraTurnDelayedTrigger$ | delayed extra-turn triggers stay manual | few | EXTRA-TURNS | 2026-12-07 |
| 165 | Fight | Defined$ ParentTarget with no earlier targeted link is not detected by the audit (the resolve refuses it at play time); TriggeredTarget forms unchanged | ? | FIGHT-DIVIDED | 2026-12-07 |
| 166 | Fight | Fight damage does not fire Mode$ DamageDone / DamageDoneOnce triggers, and FightHandler refuses when either fighter has a damage prevention shield | ? | PR #107, #124 | 2026-12-07 |
| 167 | Foretell | SpellCast triggers do not fire for casts from exile | ? | KW-FORETELL | 2026-12-07 |
| 168 | Foretell | {2} foretell payment when the pool can pay it more than one way (pay by hand; advisory notice) | ? | #458 | 2026-12-07 |
| 169 | Fuse | split cards with K:Fuse resolve only one chosen face (active_face); fusing both halves is manual | ? | PR #209 | 2026-12-07 |
| 170 | Generic choice | AtRandom choices are rolled and applied by hand | ? | PR #395 | 2026-12-07 |
| 171 | Gift | GiftAbility chains with targets are resolved by hand | ? | PR #347 | 2026-12-07 |
| 172 | Granted abilities | granted mana abilities with SubAbility or conditions are run by hand | ? | PR #301 | 2026-12-07 |
| 173 | Impulse play | MayPlay library-zone effect grants (effect-library) are tracked by hand (without-mana-cost/alt-cost parsed by #497; price paid by hand) | ? | PR #288 | 2026-12-07 |
| 174 | Incubate | Times and computed Amount on Incubate | ? | MANIFEST-FAMILY | 2026-12-07 |
| 175 | Kicker | two-cost Kicker lines (Kicker:1:G) are paid and tracked by hand; Buyback on spell copies or redirected spells stays manual | ? | PR #150 | 2026-12-07 |
| 176 | Land plays | AdjustLandPlays with dynamic amounts or conditions is tracked by hand | ? | PR #312 | 2026-12-07 |
| 177 | LibraryLook | Scry, Surveil, and Dig after Draw or Mill in the same chain skip at execute time when library order changed | ? | PR #91 | 2026-12-07 |
| 178 | Loyalty cost | X loyalty costs (SubCounter X) are paid by hand | ? | PR #385 | 2026-12-07 |
| 179 | Madness | a second madness card in one discard goes to the graveyard (one question at a time) | ? | KW-MADNESS | 2026-12-07 |
| 180 | Madness | discard as a cost or by cycling is not exiled for madness | ? | KW-MADNESS | 2026-12-07 |
| 181 | Madness | dragging a card to the graveyard by hand is not exiled for madness | ? | KW-MADNESS | 2026-12-07 |
| 182 | Madness | madness cast from exile does not fire whenever-you-cast triggers | ? | KW-MADNESS | 2026-12-07 |
| 183 | MakeCard | DefinedName$ / Name$ ChosenName, Spellbook$, Booster$, RememberMade$, TokenCard$, ImprintFound$, Zone Battlefield/Library | ? | SEEK-MAKECARD | 2026-12-07 |
| 184 | Mana | TapForMana refuses whenever a Blood Moon-style land-type-overwriting or ManaConvert static is on the battlefield (tap lands by hand) | ? | PR #39 | 2026-12-07 |
| 185 | Mana | TapsForMana reflected bonus when the tap produced 2+ kinds of mana (player picks) | ? | MANA-QW | 2026-12-07 |
| 186 | Mana abilities | mana abilities with tapXType, discard, or NeedsChoice mana costs are paid by hand | ? | PR #152 | 2026-12-07 |
| 187 | Mana spent at cast | Converge/Adamant/CastTotalManaSpent, Count$xPaid, and Kicked/Multikicker counts on casts moved to stack without Command_PayCost (spend/kicks unknown) | ? | PR #146, #150, #202, #212, K-TAIL | 2026-12-07 |
| 188 | Manifest | flip a manifested non-morph creature for its mana cost | ? | MANIFEST-FAMILY | 2026-12-07 |
| 189 | Manifest | RememberManifested / Defined / DefinedPlayer / ValidTgts shapes of Manifest | ? | MANIFEST-FAMILY | 2026-12-07 |
| 190 | Manual-move triggers | hand-to-graveyard drags, hand-size cleanup, manual tap changes, and turning permanents face down fire no Discarded, Sacrificed, TapsForMana, or flip triggers | ? | PR #127, #194 | 2026-12-07 |
| 191 | MayLookAt top of library | Desktop client has no look-at-top zone property; it shows a private look-at as reveal (player_event_handler) | ? | MAYLOOKAT-TOPLIB | 2026-12-07 |
| 192 | Modal spells | Modes chosen at cast: support still checked on every mode, so one unsupported mode makes the spell manual | ? | #383 (PR-WATCH) | 2026-12-07 |
| 193 | Modal spells | SpellCast triggers fire before cast-time Charm mode prompt completes, and modes-at-cast only probes single-SP Charm spells | ? | PR #383 | 2026-12-07 |
| 194 | Monstrous | Adapt and BecomeRenowned trigger modes are offered by hand | ? | PR #228 | 2026-12-07 |
| 195 | Morph/Disguise | Cost changes (reducers/taxes) are not applied to a face-down spell's {3} | ? | KW-MORPH | 2026-12-07 |
| 196 | Ninjutsu | Activating with no unblocked attacker is not refused up front; payment fails at the pick | ? | KW-NINJUTSU | 2026-12-07 |
| 197 | Ninjutsu | Commander ninjutsu (K:Commander ninjutsu, activated from the command zone) stays manual | ? | KW-NINJUTSU | 2026-12-07 |
| 198 | Ninjutsu | Declare-blockers-step timing is not enforced; the unblocked-attacker pick only needs blockers confirmed | ? | KW-NINJUTSU | 2026-12-07 |
| 199 | Optional attack cost | IsPresent-gated costs and Exerted trigger are handled by hand | ? | PR #368 | 2026-12-07 |
| 200 | Optional cost | optional pay-life casting cost (OptionalCost) is paid by hand | ? | PR #379 | 2026-12-07 |
| 201 | Panharmonicon | extra triggers for LifeGained/SpellCast/BecomesTarget/damage modes are by hand | ? | PR #372 | 2026-12-07 |
| 202 | Phasing | PhaseIn/Phasing keyword activation, effect-created phase statics, and clearing/filtering targeting arrows and stored pointers (Imprinted/ChosenCard/Remembered) to phased-out permanents by hand | ? | PR #298 | 2026-12-07 |
| 203 | Planeswalker | combat damage to planeswalkers and 0-loyalty graveyard SBA stay manual (DealDamage/DamageAll removes loyalty/defense only with 1 counter kind) | ? | PR #15, #45, #204 | 2026-12-07 |
| 204 | Play | Play from a library or exile pool (Valid$ without IsRemembered, ValidZone$ Library/Exile) | ? | REMEMBERED-PLAY | 2026-12-07 |
| 205 | Player counters | rad counters and targeted-player PutCounter are added by hand | ? | PR #378 | 2026-12-07 |
| 206 | Protection | protection with undecidable selector or source colours is not enforced | ? | PR #414 | 2026-12-07 |
| 207 | Pump | KWChoice$ offering a keyword the server can't grant (Fear, landwalk, protection...): choose and apply by hand | ? | PUMP-PARAMS | 2026-12-07 |
| 208 | Pump | PumpAll NumAtt$/NumDef$ Double (double each creature's power) applied by hand | ? | #441 | 2026-12-07 |
| 209 | Pump | Shroud or Hexproof granted to a player (Defined$ You or the player part of a combined Defined): the player's keyword is a manual note | ? | PUMP-PARAMS | 2026-12-07 |
| 210 | Pump Double | Double on a face-down subject (falls back to manual) | ? | #441 | 2026-12-07 |
| 211 | Pump Double | NumDef$ Double ignores toughness changes planned earlier in the same resolve (NumAtt$ counts them) | ? | #441 | 2026-12-07 |
| 212 | Reduce cost | Discard-as-cost for cost reductions is not auto-paid | ? | PR #344 | 2026-12-07 |
| 213 | Replacement damage | prevent-half, all-but-1 and X-amount damage shields are applied by hand | ? | PR #405 | 2026-12-07 |
| 214 | Replacements | GraveyardRedirect (Rest in Peace, Leyline of the Void) is bypassed by Mill, Counter, and manual moves | ? | PR #98 | 2026-12-07 |
| 215 | Ring | Ring level 2-4 abilities (bearer attacks: loot; becomes blocked: blocker sacrificed; combat damage to a player: opponents lose 3) need a trigger granted to the bearer by level | ? | RING-TEMPTS | 2026-12-07 |
| 216 | Ring | Ring-bearer is legendary and can't be blocked by creatures with greater power (type add + combat restriction keyed to the bearer flag) | ? | RING-TEMPTS | 2026-12-07 |
| 217 | SBA | +1/+1 and -1/-1 counter annihilation (CR 704.5q) is skipped; Legend rule, unattached Auras, and finished Sagas emit advisory notices only (never auto-moved) | ? | PR #58, #83, #103, #198 | 2026-12-07 |
| 218 | Scale / History caps | DigUntil (60 cards), Token/CopyPermanent (100 tokens), AnimateAll/TapAll/UntapAll (200 permanents), and TurnHistory (200 entries) refuse or turn Unknown above their per-resolve/turn cap | ? | PR #73, #128, #133, #137, #160 | 2026-12-07 |
| 219 | Scry | ScryNum from a trigger/target-dependent or unsupported Count expression | ? | DESTROY-REMEMBER | 2026-12-07 |
| 220 | Seek | Zone Battlefield/Library MakeCard, Seek from another player's library, Seek count expressions beyond X, multi-selector Types$ | ? | SEEK-MAKECARD | 2026-12-07 |
| 221 | SetPower | Set P/T statics combined with SetColor, RemoveAllAbilities or AffectedX amounts, and Effect-created Set statics, are applied by hand | ? | SET-PT-STATION | 2026-12-07 |
| 222 | SetPower | two SetPower/SetToughness statics setting the same side to different numbers make P/T uncertain/manual (no timestamp order) | ? | PR #450 | 2026-12-07 |
| 223 | SetState | SetState (Transform / Flip) refuses token copies and face-down permanents at resolve | ? | PR #92 | 2026-12-07 |
| 224 | SkipUntap$ | skip-untap stays manual | few | EXTRA-TURNS | 2026-12-07 |
| 225 | SpellCast triggers | a spell cast from exile (cascade, discover, or Adventure exile) does not offer its own cast trigger | ? | PR #209, #319, #421 | 2026-12-07 |
| 226 | SpellCast triggers | SpellCast triggers do not fire for casts from graveyard or library, spell copies, or face-down casts | ? | PR #93 | 2026-12-07 |
| 227 | Suspend | Last time counter removed outside the upkeep trigger casts nothing (needs CounterRemoved trigger mode) | ? | #444 | 2026-12-07 |
| 228 | Suspend | Suspend as a special action without the stack (CR 116.2f) | ? | #444 | 2026-12-07 |
| 229 | Targeting | Spell with TargetMin$ 0 and no arrow refuses to resolve (Baral's Expertise with no bounce target) | ? | REMEMBERED-PLAY | 2026-12-07 |
| 230 | TgtZone | Play.TgtZone, Clone.TgtZone and Effect.TgtZone shapes are moved by hand | ? | I-009 | 2026-12-07 |
| 231 | Token ETB | tokens created by an effect (Token, Investigate, CopyPermanent) do not run applyEnterReplacements (no etbCounter or enters-tapped replacements beyond TokenTapped$) | ? | PR #224 | 2026-12-07 |
| 232 | Triggered LKI | ConditionDefined TriggeredNewCard / TriggeredAttacker | ? | LKI-TRIGGERED | 2026-12-07 |
| 233 | Triggered LKI | TriggeredNewCard from Sacrificed triggers and exile-origin returns | ? | LKI-TRIGGERED | 2026-12-07 |
| 234 | Triggers | DamageDoneOnce card-valued TriggeredTarget and ControlledBy Spawner>TriggeredTarget stay manual | ? | PR #498 | 2026-12-07 |
| 235 | Triggers | Defined$ TriggeredTarget outside DamageDone (e.g. spell-target and BecomesTarget triggers); damage to a permanent names no player (card-valued DamageDone TriggeredTarget done in #498) | ? | DISCARD-TRIGGERED | 2026-12-07 |
| 236 | Triggers | GainLife / lifelink, Tap / TapAll, and SacrificeAll effects do not fire LifeGained, Taps, or Sacrificed triggers | ? | PR #104, #194 | 2026-12-07 |
| 237 | Triggers | Werewolf last-turn spell count ignores spells cast from graveyard/exile | ? | TRIGGER-GATES-2 | 2026-12-07 |
| 238 | Type-changing statics | card-type-granting continuous statics (AddType$ Creature / Land ...) force board-wide type tests (SBA, mana, triggers, search) to return Unknown and are not sent to clients | ? | PR #173 | 2026-12-07 |
| 239 | Undo | Command_UndoResolve always refuses undoing a resolve containing a library search or DB$ Shuffle, and TurnHistory undo only works on the same turn | ? | PR #125, #182, #207 | 2026-12-07 |
| 240 | Unearth | Unearth activation has no undo (Command_UndoMana fails off stack and no ResolveRecord is pushed) | ? | PR #131 | 2026-12-07 |
| 241 | Unless costs | mana UnlessCost$ prompts needing a colour choice or with a short pool deduct nothing and leave payment by hand | ? | PR #134 | 2026-12-07 |
| 242 | Valid targets query | QueryValidTargets refuses multi-link targeted spells even when resolving them is automated | ? | PR #158 | 2026-12-07 |
| 243 | Ward | Ward with a non-mana cost, and Ward against abilities, is paid by hand | ? | PR #149 | 2026-12-07 |

## 5. Keyword (`K:`) Parser Gaps & Unmodelled Keywords

From `forge_coverage_test`: 18627 `K:` lines on 14633 faces; 5288 have a spec parser, 5014 of those parse completely. Informational: these never veto a face or count toward the automated totals.

### 5a. Keywords with Partial Spec-Parser Gaps (14 keywords, 478 unparsed lines)

| Keyword | Total Lines | Parsed | Gap | Parser Reasons |
|---|--:|--:|--:|---|
| `ETBReplacement` | 430 | 166 | 264 | `keyword:ETBReplacement.etbcopy:param:AddSVars` 11, `keyword:ETBReplacement.etbcopy:param:Clone.AddSVars` 11, `keyword:ETBReplacement.etbcopy:param:ChoiceZone` 10, `keyword:ETBReplacement.etbcopy:param:Clone.ChoiceZone` 10 |
| `Station` | 69 | 0 | 69 | `keyword:Station-threshold` 69 |
| `Class` | 76 | 30 | 46 | `keyword:Class.level-trigger` 26, `keyword:Class.gated` 10, `keyword:Class.replacement` 6, `keyword:Class.svar-missing` 4 |
| `Equip` | 656 | 625 | 31 | `keyword:Equip.selector` 14, `keyword:Equip.cost` 10, `keyword:Equip.reducecost` 7 |
| `etbCounter` | 479 | 452 | 27 | `keyword:etbCounter.count` 22, `keyword:etbCounter.condition` 4, `keyword:etbCounter.type` 1 |
| `Morph` | 153 | 141 | 12 | `keyword:Morph.morph:cost:Reveal` 5, `keyword:Morph.morph:cost:Discard` 2, `keyword:Morph.morph:cost:Return` 2, `keyword:Morph.morph:cost:Sac` 2 |
| `Protection` | 222 | 215 | 7 | `keyword:Protection.selector` 7 |
| `Enchant` | 1269 | 1263 | 6 | `keyword:Enchant.selector` 6 |
| `Flashback` | 218 | 212 | 6 | `keyword:Flashback.field:extra` 6, `keyword:Flashback.cost:unknown:XMin1` 1 |
| `Suspend` | 72 | 67 | 5 | `keyword:Suspend.shape` 5 |
| `Kicker` | 241 | 239 | 2 | `keyword:Kicker.cost:unknown:Forage` 1, `keyword:Kicker.cost:unknown:XMin1` 1 |
| `Disguise` | 47 | 46 | 1 | `keyword:Disguise.field:extra` 1 |
| `Escape` | 33 | 32 | 1 | `keyword:Escape.escape:exileAmount` 1 |
| `Devour` | 24 | 23 | 1 | `keyword:Devour.count` 1 |

*The other 17 spec-parser keywords parse at 100% in `forge_coverage_test`:* `Cycling`, `Crew`, `Devoid`, `Prowess`, `Convoke`, `TypeCycling`, `Cumulative upkeep`, `Affinity`, `Madness`, `Unearth`, `Foretell`, `Ninjutsu`, `Cascade`, `Buyback`, `Storm`, `Evoke`, `Multikicker` (note: some secondary runtime edge cases still appear in Section 4 / `Still-Manual.md`).

### 5b. Top 25 Keyword Names Without a Spec Parser

13135 further `K:` lines (215 keyword names) have no spec parser yet. Most top-frequency entries are evergreen combat, timing, targeting, or commander keywords handled outside the `K:` spec parser; the major unmodelled ones in the top 25 are `Echo`, `StickerSheet`, `Start your engines`, and `Infect`.

| Rank | Keyword | Lines | Notes |
|--:|---|--:|---|
| 1 | `Flying` | 3351 | Handled in combat evasion/blocking rules |
| 2 | `Trample` | 1056 | Handled in combat damage assignment |
| 3 | `Vigilance` | 770 | Handled in attack tap rules |
| 4 | `Haste` | 696 | Handled in summoning-sickness / attack / tap-cost rules |
| 5 | `Flash` | 645 | Handled in cast timing rules |
| 6 | `Reach` | 451 | Handled in combat blocking rules (blocks Flying) |
| 7 | `Menace` | 431 | Handled in combat blocking rules (2+ blockers) |
| 8 | `First Strike` | 396 | Handled in combat damage steps |
| 9 | `Lifelink` | 393 | Handled in damage/lifegain rules |
| 10 | `Deathtouch` | 359 | Handled in combat/lethal damage rules |
| 11 | `Defender` | 313 | Handled in attack restriction rules |
| 12 | `Chapter` | 248 | Saga chapter marker (Sagas modelled separately) |
| 13 | `Ward` | 225 | Handled in targeting-cost rules (non-mana/ability Ward in Still-Manual.md) |
| 14 | `Double Strike` | 133 | Handled in combat damage steps |
| 15 | `Landwalk` | 133 | Handled in combat evasion rules (basic/named landwalk) |
| 16 | `Indestructible` | 114 | Handled in destruction/lethal-damage rules |
| 17 | `Hexproof` | 110 | Handled in targeting restriction rules |
| 18 | `Partner` | 79 | Deck/commander pairing keyword (deck-building / Command zone) |
| 19 | `Changeling` | 63 | Characteristic-defining subtype rule (all creature types) |
| 20 | `Echo` | 52 | Unmodelled upkeep sacrifice/pay trigger keyword |
| 21 | `Partner with` | 52 | Deck/commander pairing + ETB tutor partner (see Still-Manual.md) |
| 22 | `StickerSheet` | 48 | Unmodelled Unfinity sticker sheet marker |
| 23 | `Start your engines` | 46 | Unmodelled Speed / Start your engines! keyword |
| 24 | `You may choose not to untap CARDNAME during your untap step.` | 46 | Handled by R:Event$ Untap self doesn't untap replacements |
| 25 | `Infect` | 45 | Unmodelled -1/-1 combat damage / poison counter keyword |

## 6. All Remaining Blocking Rules >= 5 Faces (1299 of 5633 rules)

| Rank | Reason | Total Faces | Sole Faces | Multi Faces | % of Blocked |
|--:|---|--:|--:|--:|--:|
| 1 | targets:none | 389 | 34 | 355 | 2.76% |
| 2 | static:count | 308 | 0 | 308 | 2.18% |
| 3 | param:ChangeZone.ChangeType | 246 | 0 | 246 | 1.74% |
| 4 | param:ChangeZone.DefinedPlayer | 211 | 30 | 181 | 1.50% |
| 5 | replacement:remembered | 205 | 0 | 205 | 1.45% |
| 6 | valid:Player | 198 | 8 | 190 | 1.40% |
| 7 | static-param:Continuous.AddKeyword | 179 | 0 | 179 | 1.27% |
| 8 | param:ChangeZone.Chooser | 178 | 1 | 177 | 1.26% |
| 9 | expr:DealDamage.NumDmg | 172 | 70 | 102 | 1.22% |
| 10 | param:ChangeZone.Hidden | 172 | 0 | 172 | 1.22% |
| 11 | trigger:ChaosEnsues | 158 | 19 | 139 | 1.12% |
| 12 | static-param:Continuous.EffectZone | 157 | 11 | 146 | 1.11% |
| 13 | trigger-param:Phase.IsPresent | 134 | 13 | 121 | 0.95% |
| 14 | static-param:Continuous.AddTrigger | 133 | 26 | 107 | 0.94% |
| 15 | trigger:remembered | 132 | 6 | 126 | 0.94% |
| 16 | duration:Perpetual | 125 | 0 | 125 | 0.89% |
| 17 | expr:Token.TokenAmount | 121 | 64 | 57 | 0.86% |
| 18 | param:Pump.Duration | 120 | 24 | 96 | 0.85% |
| 19 | expr:Draw.NumCards | 119 | 41 | 78 | 0.84% |
| 20 | static:mode.Continuous | 119 | 20 | 99 | 0.84% |
| 21 | param:ChangeZone.Mandatory | 116 | 13 | 103 | 0.82% |
| 22 | defined:Remembered | 115 | 4 | 111 | 0.82% |
| 23 | copy:exceptions | 110 | 2 | 108 | 0.78% |
| 24 | param:ChangeZone.GainControl | 109 | 16 | 93 | 0.77% |
| 25 | static-param:Continuous.Condition | 108 | 13 | 95 | 0.77% |
| 26 | static-param:Continuous.CheckSVar | 104 | 0 | 104 | 0.74% |
| 27 | param:ChangeZone.Shuffle | 103 | 23 | 80 | 0.73% |
| 28 | param:Pump.PumpZone | 102 | 0 | 102 | 0.72% |
| 29 | zone:ChangeZone.Origin.Exile | 98 | 3 | 95 | 0.69% |
| 30 | param:Effect.ConditionPresent | 98 | 0 | 98 | 0.69% |
| 31 | trigger-param:Phase.CheckSVar | 97 | 42 | 55 | 0.69% |
| 32 | static-param:Continuous.SetPower | 97 | 0 | 97 | 0.69% |
| 33 | static-param:Continuous.SetToughness | 96 | 0 | 96 | 0.68% |
| 34 | trigger-param:ChangesZone.Static | 94 | 5 | 89 | 0.67% |
| 35 | expr:PutCounter.CounterNum | 93 | 38 | 55 | 0.66% |
| 36 | targets:many | 92 | 32 | 60 | 0.65% |
| 37 | param:Effect.ConditionDefined | 92 | 0 | 92 | 0.65% |
| 38 | static-param:Continuous.IsPresent | 89 | 6 | 83 | 0.63% |
| 39 | expr:GainLife.LifeAmount | 88 | 40 | 48 | 0.62% |
| 40 | trigger-param:Phase.ValidPlayer | 88 | 10 | 78 | 0.62% |
| 41 | static:combat | 86 | 11 | 75 | 0.61% |
| 42 | param:Play.nothing-remembered | 86 | 0 | 86 | 0.61% |
| 43 | api:Bookkeeping | 85 | 1 | 84 | 0.60% |
| 44 | makecard:name | 85 | 0 | 85 | 0.60% |
| 45 | static-param:Continuous.SVarCompare | 85 | 0 | 85 | 0.60% |
| 46 | trigger:SetInMotion | 84 | 82 | 2 | 0.60% |
| 47 | expr:Pump.NumAtt | 84 | 18 | 66 | 0.60% |
| 48 | zone:ChangeZone.Origin.Hand | 83 | 8 | 75 | 0.59% |
| 49 | param:ChangeZoneAll.RememberChanged | 82 | 14 | 68 | 0.58% |
| 50 | zone:ChangeZone.Destination.Exile | 80 | 1 | 79 | 0.57% |
| 51 | zone:ChangeZoneAll.Origin.Exile | 75 | 2 | 73 | 0.53% |
| 52 | token-param:ValidTgts | 75 | 0 | 75 | 0.53% |
| 53 | api:NameCard | 74 | 0 | 74 | 0.52% |
| 54 | zone:ChangeZone.Origin.Command | 74 | 0 | 74 | 0.52% |
| 55 | zone:Continuous.AffectedZone.Stack | 72 | 6 | 66 | 0.51% |
| 56 | expr:ChangeZone.ChangeNum | 70 | 13 | 57 | 0.50% |
| 57 | trigger-param:Phase.Phase | 69 | 4 | 65 | 0.49% |
| 58 | grants:staticAbilities | 68 | 12 | 56 | 0.48% |
| 59 | expr:LoseLife.LifeAmount | 67 | 21 | 46 | 0.47% |
| 60 | zone:ChangeZone.Origin.Library | 67 | 0 | 67 | 0.47% |
| 61 | trigger:Always | 65 | 41 | 24 | 0.46% |
| 62 | api:ChooseSource | 65 | 0 | 65 | 0.46% |
| 63 | duration:UntilHostLeavesPlayOrEOT | 65 | 0 | 65 | 0.46% |
| 64 | param:ChangeZoneAll.Shuffle | 64 | 0 | 64 | 0.45% |
| 65 | zone:ChangeZone.Origin.Graveyard,Exile | 64 | 0 | 64 | 0.45% |
| 66 | zone:ChangeZone.Origin.Stack | 62 | 7 | 55 | 0.44% |
| 67 | zone:ChangeZoneAll.Origin.Library | 62 | 1 | 61 | 0.44% |
| 68 | zone:ChangeZone.Destination.Battlefield | 62 | 0 | 62 | 0.44% |
| 69 | param:ChangeZone.WithCounters | 61 | 14 | 47 | 0.43% |
| 70 | param:ChangeZone.OriginAlternative | 61 | 4 | 57 | 0.43% |
| 71 | choosecard:defined | 61 | 0 | 61 | 0.43% |
| 72 | token-param:RememberTokens | 60 | 32 | 28 | 0.43% |
| 73 | param:Effect.ValidTgts | 60 | 0 | 60 | 0.43% |
| 74 | static:MayPlay:mayplay:limit | 59 | 7 | 52 | 0.42% |
| 75 | static-param:Continuous.AddSVar | 59 | 1 | 58 | 0.42% |
| 76 | choosecard:zone.Hand | 59 | 0 | 59 | 0.42% |
| 77 | trigger:PlaneswalkedTo | 58 | 14 | 44 | 0.41% |
| 78 | param:ChangeZone.ConditionPresent | 58 | 8 | 50 | 0.41% |
| 79 | param:CopyPermanent.AtEOT | 58 | 2 | 56 | 0.41% |
| 80 | valid:ExiledWithSource | 57 | 0 | 57 | 0.40% |
| 81 | static-param:Continuous.AddStaticAbility | 56 | 13 | 43 | 0.40% |
| 82 | static-param:Continuous.SetColor | 56 | 9 | 47 | 0.40% |
| 83 | defined:DealDamage.TriggeredPlayer | 56 | 3 | 53 | 0.40% |
| 84 | param:ChangeZoneAll.LibraryPosition | 56 | 0 | 56 | 0.40% |
| 85 | zone:MakeCard.Battlefield | 55 | 9 | 46 | 0.39% |
| 86 | expr:Pump.NumDef | 55 | 1 | 54 | 0.39% |
| 87 | static-param:Continuous.AffectedDefined | 54 | 2 | 52 | 0.38% |
| 88 | param:ChangeZone.SelectPrompt | 54 | 0 | 54 | 0.38% |
| 89 | replacement:prevent:ValidSource | 54 | 0 | 54 | 0.38% |
| 90 | api:AddPhase | 53 | 13 | 40 | 0.38% |
| 91 | param:ImmediateTrigger.RememberObjects | 53 | 6 | 47 | 0.38% |
| 92 | param:ChangeZone.ConditionCheckSVar | 52 | 14 | 38 | 0.37% |
| 93 | replacement:Untap | 52 | 10 | 42 | 0.37% |
| 94 | trigger-param:SpellCast.Static | 52 | 0 | 52 | 0.37% |
| 95 | grants:Abilities | 51 | 28 | 23 | 0.36% |
| 96 | param:ChangeZone.Tapped | 51 | 20 | 31 | 0.36% |
| 97 | duration:Clone | 50 | 1 | 49 | 0.35% |
| 98 | api:Connive | 49 | 37 | 12 | 0.35% |
| 99 | param:Play.Valid | 49 | 9 | 40 | 0.35% |
| 100 | static-param:Continuous.RemoveAllAbilities | 49 | 6 | 43 | 0.35% |
| 101 | param:Branch.BranchConditionSVar | 48 | 26 | 22 | 0.34% |
| 102 | param:ChangeZone.StaticEffect | 48 | 16 | 32 | 0.34% |
| 103 | param:Effect.ConditionCompare | 48 | 0 | 48 | 0.34% |
| 104 | zone:ChangeZone.ChangeNum | 48 | 0 | 48 | 0.34% |
| 105 | trigger:AbilityCast | 47 | 28 | 19 | 0.33% |
| 106 | param:ChangeZone.AtRandom | 47 | 12 | 35 | 0.33% |
| 107 | token-param:ConditionCheckSVar | 47 | 4 | 43 | 0.33% |
| 108 | api:StoreSVar | 47 | 2 | 45 | 0.33% |
| 109 | trigger:CrankContraption | 45 | 45 | 0 | 0.32% |
| 110 | param:ChangeZone.ForgetOtherRemembered | 45 | 8 | 37 | 0.32% |
| 111 | param:Counter.Defined | 45 | 0 | 45 | 0.32% |
| 112 | targets:Counter.TargetType. | 45 | 0 | 45 | 0.32% |
| 113 | param:Effect.Stackable | 44 | 2 | 42 | 0.31% |
| 114 | expr:RemoveCounter.CounterNum | 44 | 1 | 43 | 0.31% |
| 115 | param:Play.source | 44 | 0 | 44 | 0.31% |
| 116 | trigger-param:Phase.PresentZone | 44 | 0 | 44 | 0.31% |
| 117 | param:RemoveAllAbilities | 43 | 16 | 27 | 0.30% |
| 118 | valid:sameName | 43 | 1 | 42 | 0.30% |
| 119 | delayed:ability-line | 43 | 0 | 43 | 0.30% |
| 120 | trigger:Specializes | 42 | 35 | 7 | 0.30% |
| 121 | static-param:Continuous.GainControl | 42 | 30 | 12 | 0.30% |
| 122 | param:DealDamage.DamageSource | 42 | 13 | 29 | 0.30% |
| 123 | api:ChooseNumber | 42 | 3 | 39 | 0.30% |
| 124 | param:Reveal.RevealValid | 42 | 1 | 41 | 0.30% |
| 125 | param:ChangeZoneAll.RandomOrder | 42 | 0 | 42 | 0.30% |
| 126 | param:Effect.ImprintCards | 42 | 0 | 42 | 0.30% |
| 127 | token-param:AttachedTo | 41 | 8 | 33 | 0.29% |
| 128 | param:Effect.EffectOwner | 41 | 3 | 38 | 0.29% |
| 129 | param:ChangeZoneAll.Defined | 41 | 2 | 39 | 0.29% |
| 130 | param:RepeatEach.UseImprinted | 41 | 1 | 40 | 0.29% |
| 131 | repeat:ChooseCard.Choices | 41 | 0 | 41 | 0.29% |
| 132 | prompt:after-changezone | 40 | 14 | 26 | 0.28% |
| 133 | param:ChangeZone.AttachedTo | 40 | 12 | 28 | 0.28% |
| 134 | static-param:Continuous.AddAbility.Mana | 40 | 8 | 32 | 0.28% |
| 135 | trigger-param:SpellCast.ValidSA | 40 | 8 | 32 | 0.28% |
| 136 | static:OptionalCost | 40 | 7 | 33 | 0.28% |
| 137 | trigger-param:ChangesZone.OptionalDecider | 39 | 29 | 10 | 0.28% |
| 138 | trigger-param:ChangesZoneAll.ActivationLimit | 39 | 25 | 14 | 0.28% |
| 139 | attribute:Prepared | 39 | 21 | 18 | 0.28% |
| 140 | api:Draft | 39 | 13 | 26 | 0.28% |
| 141 | param:Draw.ConditionCheckSVar | 39 | 8 | 31 | 0.28% |
| 142 | zone:ChangeZone.Origin.Battlefield | 39 | 3 | 36 | 0.28% |
| 143 | param:ChooseCard.ControlledByPlayer | 39 | 0 | 39 | 0.28% |
| 144 | param:MakeCard.DefinedName | 39 | 0 | 39 | 0.28% |
| 145 | param:RollDice.ResultSVar | 39 | 0 | 39 | 0.28% |
| 146 | valid:ControlledBy TriggeredDefendingPlayer | 38 | 27 | 11 | 0.27% |
| 147 | param:ChangeZone.TargetsWithDefinedController | 38 | 24 | 14 | 0.27% |
| 148 | valid:cmcEQX | 38 | 16 | 22 | 0.27% |
| 149 | defined:CopyPermanent.TriggeredCardLKICopy | 38 | 6 | 32 | 0.27% |
| 150 | param:ChangeZone.ConditionDefined | 38 | 1 | 37 | 0.27% |
| 151 | param:AddTrigger | 38 | 0 | 38 | 0.27% |
| 152 | param:ChooseCard.AtRandom | 38 | 0 | 38 | 0.27% |
| 153 | token-param:ConditionSVarCompare | 38 | 0 | 38 | 0.27% |
| 154 | zone:ChangeZoneAll.Destination.Library | 38 | 0 | 38 | 0.27% |
| 155 | replacement:Moved.ETBTapped | 37 | 22 | 15 | 0.26% |
| 156 | zone:Continuous.AffectedZone.Graveyard | 37 | 10 | 27 | 0.26% |
| 157 | param:ChangeZone.RememberChanged | 37 | 8 | 29 | 0.26% |
| 158 | param:PeekAndReveal.RevealOptional | 37 | 4 | 33 | 0.26% |
| 159 | defined:ChangeZone.TriggeredCard | 37 | 3 | 34 | 0.26% |
| 160 | param:Play.WithoutManaCost | 37 | 3 | 34 | 0.26% |
| 161 | param:PeekAndReveal.RevealValid | 37 | 0 | 37 | 0.26% |
| 162 | param:Repeat.MaxRepeat:missing | 37 | 0 | 37 | 0.26% |
| 163 | grants:Triggers.leaves | 36 | 3 | 33 | 0.26% |
| 164 | counter:PutCounter.type | 36 | 0 | 36 | 0.26% |
| 165 | replacement:DamageDone.ExileEffect | 36 | 0 | 36 | 0.26% |
| 166 | trigger:Transformed | 35 | 33 | 2 | 0.25% |
| 167 | api:Empower | 35 | 18 | 17 | 0.25% |
| 168 | zone:ChangeZoneAll.Origin.Hand | 35 | 2 | 33 | 0.25% |
| 169 | defined:ChangeZone.Parent | 35 | 0 | 35 | 0.25% |
| 170 | static:MayPlay:not-remembered | 35 | 0 | 35 | 0.25% |
| 171 | api:Earthbend | 34 | 24 | 10 | 0.24% |
| 172 | static:ReduceCost:amount:X | 34 | 24 | 10 | 0.24% |
| 173 | api:PutSticker | 34 | 12 | 22 | 0.24% |
| 174 | valid:You | 34 | 12 | 22 | 0.24% |
| 175 | trigger-zone:TriggerZones.Command | 34 | 3 | 31 | 0.24% |
| 176 | param:DelayedTrigger.ValidActivatingPlayer | 34 | 0 | 34 | 0.24% |
| 177 | param:Effect.RememberObjects.TriggeredCard | 34 | 0 | 34 | 0.24% |
| 178 | static-param:Continuous.Station | 34 | 0 | 34 | 0.24% |
| 179 | trigger-param:Phase.Static | 34 | 0 | 34 | 0.24% |
| 180 | trigger:AttackersDeclaredOneTarget | 33 | 22 | 11 | 0.23% |
| 181 | param:Play.ReplaceGraveyard | 33 | 2 | 31 | 0.23% |
| 182 | valid:NamedCard | 33 | 1 | 32 | 0.23% |
| 183 | param:Clone.CloneTarget | 33 | 0 | 33 | 0.23% |
| 184 | trigger:Mutates | 32 | 32 | 0 | 0.23% |
| 185 | param:SubAbility | 32 | 24 | 8 | 0.23% |
| 186 | duration:GainControl | 32 | 16 | 16 | 0.23% |
| 187 | param:ChangeZone.PlayerTurn | 32 | 7 | 25 | 0.23% |
| 188 | param:AtEOT | 32 | 4 | 28 | 0.23% |
| 189 | dig:player | 32 | 3 | 29 | 0.23% |
| 190 | param:ChangeZoneAll.UseAllOriginZones | 32 | 3 | 29 | 0.23% |
| 191 | param:Play.ValidTgts | 32 | 0 | 32 | 0.23% |
| 192 | repeat:ChooseCard.RememberChosen | 32 | 0 | 32 | 0.23% |
| 193 | condition:after-changezone | 31 | 14 | 17 | 0.22% |
| 194 | defined:Goad | 31 | 9 | 22 | 0.22% |
| 195 | param:ChangeZone.Attacking | 31 | 8 | 23 | 0.22% |
| 196 | static:mode.CantBeCast | 31 | 5 | 26 | 0.22% |
| 197 | defined:ChosenCard | 31 | 0 | 31 | 0.22% |
| 198 | defined:CopyPermanent.Remembered | 31 | 0 | 31 | 0.22% |
| 199 | delayed:mode.SpellCast | 31 | 0 | 31 | 0.22% |
| 200 | trigger-param:Phase.PhaseCount | 31 | 0 | 31 | 0.22% |
| 201 | trigger-param:Phase.PresentDefined | 31 | 0 | 31 | 0.22% |
| 202 | trigger:UnlockDoor | 30 | 30 | 0 | 0.21% |
| 203 | param:PutCounter.PowerUp | 30 | 19 | 11 | 0.21% |
| 204 | trigger-param:AttackersDeclared.ValidAttackersAmount | 30 | 14 | 16 | 0.21% |
| 205 | param:RemoveLandTypes | 30 | 8 | 22 | 0.21% |
| 206 | param:Discard.Mode | 30 | 4 | 26 | 0.21% |
| 207 | choosecard:zone.Exile | 30 | 0 | 30 | 0.21% |
| 208 | param:AllValid | 30 | 0 | 30 | 0.21% |
| 209 | param:Play.TgtZone | 30 | 0 | 30 | 0.21% |
| 210 | types:ChosenType | 29 | 14 | 15 | 0.21% |
| 211 | param:ChangeZone.WithCountersType | 29 | 9 | 20 | 0.21% |
| 212 | trigger-param:ChangesZone.IsPresent | 29 | 3 | 26 | 0.21% |
| 213 | duration:UntilEndOfCombat | 29 | 2 | 27 | 0.21% |
| 214 | param:ChooseCard.Reveal | 29 | 0 | 29 | 0.21% |
| 215 | param:Effect.ForgetOnCast | 29 | 0 | 29 | 0.21% |
| 216 | trigger-param:Phase.PresentCompare | 29 | 0 | 29 | 0.21% |
| 217 | param:Charm.ChoiceRestriction | 28 | 17 | 11 | 0.20% |
| 218 | valid:cmcLEX | 28 | 17 | 11 | 0.20% |
| 219 | expr:ChangeZone.LibraryPosition | 28 | 13 | 15 | 0.20% |
| 220 | expr:Dig.DigNum | 28 | 11 | 17 | 0.20% |
| 221 | param:Dig.WithMayLook | 28 | 7 | 21 | 0.20% |
| 222 | defined:Dig.TriggeredTarget | 28 | 6 | 22 | 0.20% |
| 223 | param:Draw.RememberDrawn | 28 | 6 | 22 | 0.20% |
| 224 | static-param:Continuous.RemoveType | 28 | 2 | 26 | 0.20% |
| 225 | static:mode.ReduceCost | 28 | 2 | 26 | 0.20% |
| 226 | static-param:Continuous.RemoveCreatureTypes | 28 | 1 | 27 | 0.20% |
| 227 | choosecard:no-choices | 28 | 0 | 28 | 0.20% |
| 228 | param:ChangeZone.ActivationPhases | 28 | 0 | 28 | 0.20% |
| 229 | param:EffectZone | 28 | 0 | 28 | 0.20% |
| 230 | param:PumpAll.PumpZone | 28 | 0 | 28 | 0.20% |
| 231 | param:Repeat.RepeatSVarCompare | 28 | 0 | 28 | 0.20% |
| 232 | replacement:prevent:ValidTarget | 28 | 0 | 28 | 0.20% |
| 233 | shape:noSubject | 28 | 0 | 28 | 0.20% |
| 234 | valid:wasCast | 28 | 0 | 28 | 0.20% |
| 235 | token-param:ActivationZone | 27 | 22 | 5 | 0.19% |
| 236 | api:PermanentCreature | 27 | 20 | 7 | 0.19% |
| 237 | trigger-valid:Card.Self+IsSaddled | 27 | 20 | 7 | 0.19% |
| 238 | valid:ThisTurnEntered | 27 | 20 | 7 | 0.19% |
| 239 | static:CantAttack | 27 | 13 | 14 | 0.19% |
| 240 | trigger-valid:Card.Self+wasCastByYou | 27 | 13 | 14 | 0.19% |
| 241 | valid:HasCounters | 27 | 12 | 15 | 0.19% |
| 242 | expr:DealDamage.DividedAsYouChoose | 27 | 9 | 18 | 0.19% |
| 243 | expr:Mill.NumCards | 27 | 9 | 18 | 0.19% |
| 244 | defined:Discard.Targeted | 27 | 7 | 20 | 0.19% |
| 245 | param:Draw.ConditionPresent | 27 | 6 | 21 | 0.19% |
| 246 | defined:ChangeZone.ExiledWith | 27 | 0 | 27 | 0.19% |
| 247 | param:ChangeZone.ConditionCompare | 27 | 0 | 27 | 0.19% |
| 248 | source:Clone | 27 | 0 | 27 | 0.19% |
| 249 | valid:Emblem | 27 | 0 | 27 | 0.19% |
| 250 | api:RemoveFromCombat | 26 | 14 | 12 | 0.18% |
| 251 | param:ChangeZone.CheckSVar | 26 | 5 | 21 | 0.18% |
| 252 | count:PlayerCountOpponents | 26 | 4 | 22 | 0.18% |
| 253 | param:CopySpellAbility.Controller | 26 | 4 | 22 | 0.18% |
| 254 | static-param:Continuous.CharacteristicDefining | 26 | 3 | 23 | 0.18% |
| 255 | expr:Mana.Amount | 26 | 2 | 24 | 0.18% |
| 256 | param:Repeat.RepeatCheckSVar | 26 | 0 | 26 | 0.18% |
| 257 | trigger:Exploited | 25 | 23 | 2 | 0.18% |
| 258 | static-param:Continuous.CanBlockAmount | 25 | 20 | 5 | 0.18% |
| 259 | trigger-zone:TriggerZones.Graveyard | 25 | 15 | 10 | 0.18% |
| 260 | api:EachDamage | 25 | 14 | 11 | 0.18% |
| 261 | valid:blockingSource | 25 | 11 | 14 | 0.18% |
| 262 | colors:ChosenColor | 25 | 8 | 17 | 0.18% |
| 263 | condition:after-putcounter | 25 | 6 | 19 | 0.18% |
| 264 | static-param:Continuous.Secondary | 25 | 2 | 23 | 0.18% |
| 265 | condition:CheckSVar | 25 | 0 | 25 | 0.18% |
| 266 | condition:SetState | 25 | 0 | 25 | 0.18% |
| 267 | param:AddSVar | 25 | 0 | 25 | 0.18% |
| 268 | param:ChooseCard.ValidTgts | 25 | 0 | 25 | 0.18% |
| 269 | param:DelayedTrigger.Cost | 25 | 0 | 25 | 0.18% |
| 270 | static-param:Continuous.GainsAbilitiesOf | 25 | 0 | 25 | 0.18% |
| 271 | valid:PairedWith | 25 | 0 | 25 | 0.18% |
| 272 | param:Pump.AtEOT | 24 | 18 | 6 | 0.17% |
| 273 | trigger-param:ChangesZone.CheckSVar | 24 | 15 | 9 | 0.17% |
| 274 | valid:enchanted | 24 | 12 | 12 | 0.17% |
| 275 | trigger:DiscardedAll | 24 | 11 | 13 | 0.17% |
| 276 | defined:ParentTarget | 24 | 7 | 17 | 0.17% |
| 277 | valid:NotDefinedTargeted | 24 | 5 | 19 | 0.17% |
| 278 | trigger-param:ChangesZone.TriggerController | 24 | 3 | 21 | 0.17% |
| 279 | expr:Tap.TargetMax | 24 | 2 | 22 | 0.17% |
| 280 | param:PumpAll.Duration | 24 | 2 | 22 | 0.17% |
| 281 | choosecard:zone.Graveyard | 24 | 1 | 23 | 0.17% |
| 282 | targets:ChangeZoneAll | 24 | 1 | 23 | 0.17% |
| 283 | defined:CopyPermanent. | 24 | 0 | 24 | 0.17% |
| 284 | defined:LoseLife.TriggeredPlayer | 24 | 0 | 24 | 0.17% |
| 285 | param:AddAbility | 24 | 0 | 24 | 0.17% |
| 286 | param:ChangeZone.ExileFaceDown | 24 | 0 | 24 | 0.17% |
| 287 | param:CopyPermanent.AddKeywords | 24 | 0 | 24 | 0.17% |
| 288 | source:CopyPermanent | 24 | 0 | 24 | 0.17% |
| 289 | static:mode.AssignNoCombatDamage | 24 | 0 | 24 | 0.17% |
| 290 | token-param:PumpKeywords | 24 | 0 | 24 | 0.17% |
| 291 | valid:Paired | 24 | 0 | 24 | 0.17% |
| 292 | api:Learn | 23 | 20 | 3 | 0.16% |
| 293 | unless:payer:Player | 23 | 17 | 6 | 0.16% |
| 294 | trigger-param:ChangesZone.ActivationLimit | 23 | 14 | 9 | 0.16% |
| 295 | param:RemoveKeywords | 23 | 10 | 13 | 0.16% |
| 296 | param:Charm.CanRepeatModes | 23 | 8 | 15 | 0.16% |
| 297 | valid:Targeted | 23 | 7 | 16 | 0.16% |
| 298 | static:MayPlay:valid:ExiledWithSource | 23 | 4 | 19 | 0.16% |
| 299 | param:CopyPermanent.NonLegendary | 23 | 3 | 20 | 0.16% |
| 300 | static-param:Continuous.RemoveCardTypes | 23 | 2 | 21 | 0.16% |
| 301 | param:Clone.GainThisAbility | 23 | 1 | 22 | 0.16% |
| 302 | choosecard:zone.Library | 23 | 0 | 23 | 0.16% |
| 303 | produced:Chosen | 22 | 15 | 7 | 0.16% |
| 304 | static:CantBlockBy | 22 | 13 | 9 | 0.16% |
| 305 | defined:Sacrifice.TriggeredPlayer | 22 | 10 | 12 | 0.16% |
| 306 | param:PutCounter.EachFromSource | 22 | 10 | 12 | 0.16% |
| 307 | expr:ChangeZone.TargetMax | 22 | 7 | 15 | 0.16% |
| 308 | defined:Draw.TriggeredPlayer | 22 | 6 | 16 | 0.16% |
| 309 | valid:nonChosenCard | 22 | 4 | 18 | 0.16% |
| 310 | param:ChangeZone.ForgetChanged | 22 | 2 | 20 | 0.16% |
| 311 | defined:ChangeZone.TopOfLibrary | 22 | 0 | 22 | 0.16% |
| 312 | param:Effect.SetChosenNumber | 22 | 0 | 22 | 0.16% |
| 313 | param:GenericChoice.TempRemember | 22 | 0 | 22 | 0.16% |
| 314 | token-owner:Targeted | 22 | 0 | 22 | 0.16% |
| 315 | token-param:PumpDuration | 22 | 0 | 22 | 0.16% |
| 316 | valid:IsImprinted | 22 | 0 | 22 | 0.16% |
| 317 | pump-param:KW.Fear | 21 | 17 | 4 | 0.15% |
| 318 | param:Counter.TargetValidTargeting | 21 | 16 | 5 | 0.15% |
| 319 | valid:modified | 21 | 16 | 5 | 0.15% |
| 320 | trigger-valid:Creature.DamagedBy | 21 | 14 | 7 | 0.15% |
| 321 | static-param:Continuous.RemoveLandTypes | 21 | 12 | 9 | 0.15% |
| 322 | param:PeekAndReveal.Defined | 21 | 11 | 10 | 0.15% |
| 323 | api:OpenAttraction | 21 | 10 | 11 | 0.15% |
| 324 | param:Mana.PersistentMana | 21 | 10 | 11 | 0.15% |
| 325 | delayed:RememberObjects.TriggeredNewCardLKICopy | 21 | 9 | 12 | 0.15% |
| 326 | replacement:Moved.Exile | 21 | 8 | 13 | 0.15% |
| 327 | param:ChangeZone.DifferentNames | 21 | 7 | 14 | 0.15% |
| 328 | trigger:CommitCrime | 21 | 7 | 14 | 0.15% |
| 329 | param:Effect.Boon | 21 | 2 | 19 | 0.15% |
| 330 | param:ChangeZone.NoShuffle | 21 | 1 | 20 | 0.15% |
| 331 | param:DealDamage.RememberDamaged | 21 | 1 | 20 | 0.15% |
| 332 | param:DealDamage.ExcessSVar | 21 | 0 | 21 | 0.15% |
| 333 | static:CombatDamageToughness | 20 | 16 | 4 | 0.14% |
| 334 | defined:PutCounter.TriggeredSourceLKICopy | 20 | 13 | 7 | 0.14% |
| 335 | expr:DamageAll.NumDmg | 20 | 11 | 9 | 0.14% |
| 336 | trigger:RolledDie | 20 | 11 | 9 | 0.14% |
| 337 | param:ChangeZone.TargetsForEachPlayer | 20 | 6 | 14 | 0.14% |
| 338 | param:Effect.TgtZone | 20 | 5 | 15 | 0.14% |
| 339 | param:RemoveCounter.RememberRemoved | 20 | 5 | 15 | 0.14% |
| 340 | static:CantGainLife | 20 | 5 | 15 | 0.14% |
| 341 | expr:PumpAll.NumAtt | 20 | 4 | 16 | 0.14% |
| 342 | param:PutCounter.ChoiceTitle | 20 | 2 | 18 | 0.14% |
| 343 | dig:amount | 20 | 1 | 19 | 0.14% |
| 344 | param:GenericChoice.ValidTgts | 20 | 1 | 19 | 0.14% |
| 345 | param:Play.ForgetPlayed | 20 | 1 | 19 | 0.14% |
| 346 | api:Intensify | 20 | 0 | 20 | 0.14% |
| 347 | choosecard:amount | 20 | 0 | 20 | 0.14% |
| 348 | expr:ChooseCard.Amount | 20 | 0 | 20 | 0.14% |
| 349 | param:Reveal.Random | 20 | 0 | 20 | 0.14% |
| 350 | param:TargetOnly.RememberObjects | 20 | 0 | 20 | 0.14% |
| 351 | param:Zone | 20 | 0 | 20 | 0.14% |
| 352 | valid:ChosenCard | 20 | 0 | 20 | 0.14% |
| 353 | api:AssembleContraption | 19 | 18 | 1 | 0.13% |
| 354 | trigger:CounterAdded | 19 | 11 | 8 | 0.13% |
| 355 | replacement:DamageDone.Counters | 19 | 10 | 9 | 0.13% |
| 356 | animate:half-pt | 19 | 9 | 10 | 0.13% |
| 357 | static-param:Continuous.AddHiddenKeyword | 19 | 9 | 10 | 0.13% |
| 358 | trigger-param:Attacks.IsPresent | 19 | 9 | 10 | 0.13% |
| 359 | trigger-valid:Card.YouCtrl,Emblem.YouCtrl | 19 | 7 | 12 | 0.13% |
| 360 | param:Destroy.RememberDestroyed | 19 | 6 | 13 | 0.13% |
| 361 | prompt:after-discard | 19 | 6 | 13 | 0.13% |
| 362 | defined:ChangeZone.TriggeredCardLKICopy | 19 | 3 | 16 | 0.13% |
| 363 | param:CopyPermanent.TokenAttacking | 19 | 3 | 16 | 0.13% |
| 364 | param:DigUntil.ValidTgts | 19 | 3 | 16 | 0.13% |
| 365 | param:GainLife.ConditionCheckSVar | 19 | 3 | 16 | 0.13% |
| 366 | param:PutCounter.ConditionPresent | 19 | 3 | 16 | 0.13% |
| 367 | static:ReduceCost:cond:Relative | 19 | 1 | 18 | 0.13% |
| 368 | param:Condition | 19 | 0 | 19 | 0.13% |
| 369 | param:Effect.ExileOnMoved.Stack | 19 | 0 | 19 | 0.13% |
| 370 | param:PutCounter.Support | 19 | 0 | 19 | 0.13% |
| 371 | static:MayPlay:mayplay:param.MayPlayDontGrantZonePermissions | 19 | 0 | 19 | 0.13% |
| 372 | zone:ChangeZone.Origin.Hand,Graveyard | 19 | 0 | 19 | 0.13% |
| 373 | replacement:DamageDone.DBReplace | 18 | 11 | 7 | 0.13% |
| 374 | prompt:after-sacrifice | 18 | 9 | 9 | 0.13% |
| 375 | repeat:LoseLife.LifeAmount.expr | 18 | 8 | 10 | 0.13% |
| 376 | trigger-valid:Card.!wasCastFromYourHand | 18 | 8 | 10 | 0.13% |
| 377 | static:CantBeCast:param:Caster | 18 | 6 | 12 | 0.13% |
| 378 | param:ChangeZone.Transformed | 18 | 5 | 13 | 0.13% |
| 379 | static:mode.CantBeActivated | 18 | 4 | 14 | 0.13% |
| 380 | static:mode.CantRegenerate | 18 | 4 | 14 | 0.13% |
| 381 | api:Nothing | 18 | 3 | 15 | 0.13% |
| 382 | duration:UntilUntaps | 18 | 2 | 16 | 0.13% |
| 383 | param:ImmediateTrigger.ConditionDefined | 18 | 2 | 16 | 0.13% |
| 384 | defined:SacrificeAll.Remembered | 18 | 1 | 17 | 0.13% |
| 385 | delayed:RememberObjects.TriggeredAttackerLKICopy | 18 | 1 | 17 | 0.13% |
| 386 | static:MayPlay:mayplay:param.Secondary | 18 | 1 | 17 | 0.13% |
| 387 | valid:Remembered | 18 | 1 | 17 | 0.13% |
| 388 | zone:ChangeZoneAll.Origin.Hand,Graveyard | 18 | 1 | 17 | 0.13% |
| 389 | mode:TurnFaceUp | 18 | 0 | 18 | 0.13% |
| 390 | param:Effect.ForgetCounter | 18 | 0 | 18 | 0.13% |
| 391 | source:CopySpellAbility | 18 | 0 | 18 | 0.13% |
| 392 | static-param:Continuous.GainsAbilitiesOfZones | 18 | 0 | 18 | 0.13% |
| 393 | targets:MoveCounter | 18 | 0 | 18 | 0.13% |
| 394 | static-param:Continuous.AddType | 17 | 15 | 2 | 0.12% |
| 395 | trigger-param:Phase.Revolt | 17 | 13 | 4 | 0.12% |
| 396 | mana-cost:SubCounter<X/STORAGE> | 17 | 12 | 5 | 0.12% |
| 397 | trigger:FullyUnlock | 17 | 12 | 5 | 0.12% |
| 398 | param:PutCounter.Exhaust | 17 | 11 | 6 | 0.12% |
| 399 | param:PumpAll.ValidTgts | 17 | 10 | 7 | 0.12% |
| 400 | expr:Investigate.Num | 17 | 9 | 8 | 0.12% |
| 401 | expr:Discard.NumCards | 17 | 8 | 9 | 0.12% |
| 402 | static-param:Continuous.AddAbility.DealDamage | 17 | 8 | 9 | 0.12% |
| 403 | trigger-param:SpellCast.ActivationLimit | 17 | 8 | 9 | 0.12% |
| 404 | param:Discard.AnyNumber | 17 | 7 | 10 | 0.12% |
| 405 | param:Mana.RestrictValid | 17 | 6 | 11 | 0.12% |
| 406 | zone:Continuous.AffectedZone.Hand | 17 | 5 | 12 | 0.12% |
| 407 | grants:Replacements | 17 | 4 | 13 | 0.12% |
| 408 | replacement:Moved.LandTapped | 17 | 3 | 14 | 0.12% |
| 409 | param:DigUntil.Shuffle | 17 | 2 | 15 | 0.12% |
| 410 | param:Effect.RememberObjects.ParentTarget | 17 | 2 | 15 | 0.12% |
| 411 | param:ImmediateTrigger.ConditionCheckSVar | 17 | 2 | 15 | 0.12% |
| 412 | param:Pump.ActivationPhases | 17 | 2 | 15 | 0.12% |
| 413 | api:Abandon | 17 | 1 | 16 | 0.12% |
| 414 | param:CopyPermanent.Controller | 17 | 1 | 16 | 0.12% |
| 415 | param:Play.RememberPlayed | 17 | 1 | 16 | 0.12% |
| 416 | condition:Remembered-without-producer | 17 | 0 | 17 | 0.12% |
| 417 | defined:Play.ExiledWith | 17 | 0 | 17 | 0.12% |
| 418 | makecard:not-conjure | 17 | 0 | 17 | 0.12% |
| 419 | param:CopyPermanent.RememberTokens | 17 | 0 | 17 | 0.12% |
| 420 | param:Discard.DefinedCards | 17 | 0 | 17 | 0.12% |
| 421 | param:Effect.RememberObjects.ChosenCard | 17 | 0 | 17 | 0.12% |
| 422 | param:MakeCard.Spellbook | 17 | 0 | 17 | 0.12% |
| 423 | param:Pump.TgtZone | 17 | 0 | 17 | 0.12% |
| 424 | param:Untap.Amount | 17 | 0 | 17 | 0.12% |
| 425 | param:Untap.UntapType | 17 | 0 | 17 | 0.12% |
| 426 | static:MayPlay:mayplay:param.MayPlayPlayer | 17 | 0 | 17 | 0.12% |
| 427 | api:SkipPhase | 16 | 11 | 5 | 0.11% |
| 428 | param:ReduceCost | 16 | 11 | 5 | 0.11% |
| 429 | defined:DealDamage.Self | 16 | 10 | 6 | 0.11% |
| 430 | replacement:DamageDone.Prevent | 16 | 10 | 6 | 0.11% |
| 431 | param:ChangeZone.Reorder | 16 | 8 | 8 | 0.11% |
| 432 | param:Pump.ConditionCheckSVar | 16 | 8 | 8 | 0.11% |
| 433 | zone:Continuous.AffectedZone.All | 16 | 8 | 8 | 0.11% |
| 434 | defined:Debuff | 16 | 7 | 9 | 0.11% |
| 435 | mana-cost:SubCounter<1/CHARGE> | 16 | 7 | 9 | 0.11% |
| 436 | replacement:DamageDone.DmgTwice | 16 | 7 | 9 | 0.11% |
| 437 | static-param:Continuous.RemoveKeyword | 16 | 7 | 9 | 0.11% |
| 438 | param:Draw.OptionalDecider | 16 | 5 | 11 | 0.11% |
| 439 | static:mode.CastWithFlash | 16 | 5 | 11 | 0.11% |
| 440 | api:Radiation | 16 | 4 | 12 | 0.11% |
| 441 | param:Effect.ConditionCheckSVar | 16 | 3 | 13 | 0.11% |
| 442 | delayed:RememberObjects.TriggeredBlockerLKICopy | 16 | 1 | 15 | 0.11% |
| 443 | zone:MakeCard.Library | 16 | 1 | 15 | 0.11% |
| 444 | keyword:Enchant:Creature | 16 | 0 | 16 | 0.11% |
| 445 | param:ChangeZone.Reveal | 16 | 0 | 16 | 0.11% |
| 446 | param:CopyPermanent.DefinedName | 16 | 0 | 16 | 0.11% |
| 447 | param:Effect.RememberObjects.Targeted & Self | 16 | 0 | 16 | 0.11% |
| 448 | param:ImmediateTrigger.TriggerAmount | 16 | 0 | 16 | 0.11% |
| 449 | param:RollDice.Amount | 16 | 0 | 16 | 0.11% |
| 450 | param:Untap.UntapUpTo | 16 | 0 | 16 | 0.11% |
| 451 | pump-param:KW.Suspend | 16 | 0 | 16 | 0.11% |
| 452 | zone:ChangeZone.Origin.(none) | 16 | 0 | 16 | 0.11% |
| 453 | zone:ChangeZone.Origin.Sideboard | 16 | 0 | 16 | 0.11% |
| 454 | param:ActivationLimit | 15 | 15 | 0 | 0.11% |
| 455 | param:Discard.UnlessType | 15 | 12 | 3 | 0.11% |
| 456 | defined:Mana | 15 | 10 | 5 | 0.11% |
| 457 | count:AffectedX | 15 | 9 | 6 | 0.11% |
| 458 | trigger-param:Phase.CheckDefinedPlayer | 15 | 9 | 6 | 0.11% |
| 459 | expr:Scry.ScryNum | 15 | 8 | 7 | 0.11% |
| 460 | param:Draw.CheckSVar | 15 | 8 | 7 | 0.11% |
| 461 | api:RemoveCounterAll | 15 | 7 | 8 | 0.11% |
| 462 | param:TgtZone | 15 | 7 | 8 | 0.11% |
| 463 | repeat:DealDamage.NumDmg.expr | 15 | 7 | 8 | 0.11% |
| 464 | static-param:Continuous.Goad | 15 | 7 | 8 | 0.11% |
| 465 | unless:payer:Targeted | 15 | 7 | 8 | 0.11% |
| 466 | valid:Permanent | 15 | 7 | 8 | 0.11% |
| 467 | param:Pump.ConditionPresent | 15 | 6 | 9 | 0.11% |
| 468 | trigger-param:Attacks.Attacked | 15 | 6 | 9 | 0.11% |
| 469 | trigger-valid:ValidSource.Spell | 15 | 5 | 10 | 0.11% |
| 470 | trigger-param:SpellCast.ValidActivatingPlayer | 15 | 4 | 11 | 0.11% |
| 471 | duration:AsLongAsControl | 15 | 3 | 12 | 0.11% |
| 472 | grants:Triggers.targeted | 15 | 3 | 12 | 0.11% |
| 473 | static:MayPlay:mayplay:look-at | 15 | 3 | 12 | 0.11% |
| 474 | defined:TriggeredCardLKICopy | 15 | 1 | 14 | 0.11% |
| 475 | param:ChoosePlayer.Random | 15 | 1 | 14 | 0.11% |
| 476 | param:ConditionCheckSVar | 15 | 1 | 14 | 0.11% |
| 477 | param:Dig.Imprint | 15 | 1 | 14 | 0.11% |
| 478 | attribute:Solved | 15 | 0 | 15 | 0.11% |
| 479 | defined:Pump.TriggeredCard | 15 | 0 | 15 | 0.11% |
| 480 | expr:Tap.TargetMin | 15 | 0 | 15 | 0.11% |
| 481 | param:ChangeZone.SVarCompare | 15 | 0 | 15 | 0.11% |
| 482 | param:ChooseCard.DefinedCards | 15 | 0 | 15 | 0.11% |
| 483 | param:Play.Controller | 15 | 0 | 15 | 0.11% |
| 484 | replacement:DamageDone.SelflessDmg | 15 | 0 | 15 | 0.11% |
| 485 | valid:blockedBySource | 15 | 0 | 15 | 0.11% |
| 486 | static:AssignCombatDamageAsUnblocked | 14 | 13 | 1 | 0.10% |
| 487 | param:AddAllCreatureTypes | 14 | 12 | 2 | 0.10% |
| 488 | static:CantAttack,CantBlock | 14 | 11 | 3 | 0.10% |
| 489 | pump-param:KW.HIDDEN CARDNAME must be blocked if able. | 14 | 10 | 4 | 0.10% |
| 490 | type:ChosenType | 14 | 9 | 5 | 0.10% |
| 491 | trigger-valid:Creature.YouCtrl+HasCounters | 14 | 8 | 6 | 0.10% |
| 492 | param:ChangeZoneAll.Tapped | 14 | 7 | 7 | 0.10% |
| 493 | amount:PreventDamage | 14 | 6 | 8 | 0.10% |
| 494 | static:ManaConvert | 14 | 6 | 8 | 0.10% |
| 495 | defined:DealDamage.TriggeredAttackerLKICopy | 14 | 5 | 9 | 0.10% |
| 496 | param:ChangeZone.ThisDefinedAndTgts | 14 | 5 | 9 | 0.10% |
| 497 | valid:faceDown | 14 | 4 | 10 | 0.10% |
| 498 | param:Draw.ConditionDefined | 14 | 3 | 11 | 0.10% |
| 499 | defined:ChangeZone.Targeted-without-target | 14 | 2 | 12 | 0.10% |
| 500 | token-param:TokenToughness | 14 | 2 | 12 | 0.10% |
| 501 | param:DealDamage.ConditionPresent | 14 | 1 | 13 | 0.10% |
| 502 | param:Effect.ActivationPhases | 14 | 1 | 13 | 0.10% |
| 503 | repeat:ChangeZone.DefinedPlayer | 14 | 1 | 13 | 0.10% |
| 504 | trigger-param:SpellCast.IsSingleTarget | 14 | 1 | 13 | 0.10% |
| 505 | clonetarget:Valid | 14 | 0 | 14 | 0.10% |
| 506 | expr:PumpAll.NumDef | 14 | 0 | 14 | 0.10% |
| 507 | param:AddStaticAbility | 14 | 0 | 14 | 0.10% |
| 508 | param:CopyPermanent.SetColor | 14 | 0 | 14 | 0.10% |
| 509 | param:Counter.RememberCounteredCMC | 14 | 0 | 14 | 0.10% |
| 510 | param:DelayedTrigger.ValidTgts | 14 | 0 | 14 | 0.10% |
| 511 | param:Effect.RememberObjects.ThisTargetedCard | 14 | 0 | 14 | 0.10% |
| 512 | param:ImmediateTrigger.RememberSVarAmount | 14 | 0 | 14 | 0.10% |
| 513 | param:PutCounter.CounterTypes | 14 | 0 | 14 | 0.10% |
| 514 | param:RemoveEnchantmentTypes | 14 | 0 | 14 | 0.10% |
| 515 | param:RemoveThisAbility | 14 | 0 | 14 | 0.10% |
| 516 | repeat:Token.TokenOwner | 14 | 0 | 14 | 0.10% |
| 517 | trigger-valid:Card.IsImprinted | 14 | 0 | 14 | 0.10% |
| 518 | static:Panharmonicon | 13 | 9 | 4 | 0.09% |
| 519 | trigger:CounterRemoved | 13 | 9 | 4 | 0.09% |
| 520 | api:Airbend | 13 | 8 | 5 | 0.09% |
| 521 | defined:PreventDamage | 13 | 8 | 5 | 0.09% |
| 522 | static:mode.CantPreventDamage | 13 | 6 | 7 | 0.09% |
| 523 | duration:UntilYourNextEndStep | 13 | 5 | 8 | 0.09% |
| 524 | expr:Charm.CharmNum | 13 | 5 | 8 | 0.09% |
| 525 | param:DealDamage.ConditionCheckSVar | 13 | 5 | 8 | 0.09% |
| 526 | trigger-param:CounterAddedOnce.ValidSource | 13 | 4 | 9 | 0.09% |
| 527 | expr:CopyPermanent.NumCopies | 13 | 3 | 10 | 0.09% |
| 528 | expr:Sacrifice.Amount | 13 | 3 | 10 | 0.09% |
| 529 | mana-cost:AddCounter<1/LOYALTY> | 13 | 3 | 10 | 0.09% |
| 530 | param:TwoPiles.DefinedCards | 13 | 3 | 10 | 0.09% |
| 531 | static-param:Continuous.AddAbility.Pump | 13 | 2 | 11 | 0.09% |
| 532 | param:ChangeZone.Duration | 13 | 1 | 12 | 0.09% |
| 533 | valid:ControlledBy TriggeredPlayer | 13 | 1 | 12 | 0.09% |
| 534 | param:PeekAndReveal.ValidTgts | 13 | 0 | 13 | 0.09% |
| 535 | param:PutCounter.ActivationPhases | 13 | 0 | 13 | 0.09% |
| 536 | param:RevertCost | 13 | 0 | 13 | 0.09% |
| 537 | param:Vote.StoreVoteNum | 13 | 0 | 13 | 0.09% |
| 538 | replacement:Moved.DBPutP1P1 | 13 | 0 | 13 | 0.09% |
| 539 | static-param:Continuous.AddAbility.Draw | 13 | 0 | 13 | 0.09% |
| 540 | targets:PeekAndReveal | 13 | 0 | 13 | 0.09% |
| 541 | trigger-param:CommitCrime.ActivationLimit | 13 | 0 | 13 | 0.09% |
| 542 | valid:ChoosePlayer.Opponent | 13 | 0 | 13 | 0.09% |
| 543 | valid:sharesNameWith Targeted | 13 | 0 | 13 | 0.09% |
| 544 | zone:ChangeZone.Shuffle | 13 | 0 | 13 | 0.09% |
| 545 | api:Detain | 12 | 11 | 1 | 0.09% |
| 546 | pump-param:KW.HIDDEN All creatures able to block CARDNAME do so. | 12 | 11 | 1 | 0.09% |
| 547 | trigger:ManaExpend | 12 | 11 | 1 | 0.09% |
| 548 | api:Endure | 12 | 10 | 2 | 0.09% |
| 549 | api:DigMultiple | 12 | 9 | 3 | 0.09% |
| 550 | expr:Amass.Num | 12 | 9 | 3 | 0.09% |
| 551 | expr:CopySpellAbility.Amount | 12 | 9 | 3 | 0.09% |
| 552 | condition:after-pump | 12 | 8 | 4 | 0.09% |
| 553 | pump-param:KW.Landwalk:Forest | 12 | 8 | 4 | 0.09% |
| 554 | api:ChangeText | 12 | 7 | 5 | 0.09% |
| 555 | condition:after-dealdamage | 12 | 7 | 5 | 0.09% |
| 556 | pump-param:KW.Banding | 12 | 7 | 5 | 0.09% |
| 557 | defined:Pump.TriggeredBlockerLKICopy | 12 | 6 | 6 | 0.09% |
| 558 | trigger-valid:Card.wasCastFromExile | 12 | 6 | 6 | 0.09% |
| 559 | valid:ChosenCtrl | 12 | 6 | 6 | 0.09% |
| 560 | animate:target-count | 12 | 5 | 7 | 0.09% |
| 561 | defined:Draw.Targeted | 12 | 5 | 7 | 0.09% |
| 562 | valid:!attacking | 12 | 5 | 7 | 0.09% |
| 563 | valid:powerLEX | 12 | 5 | 7 | 0.09% |
| 564 | condition:after-removecounter | 12 | 4 | 8 | 0.09% |
| 565 | param:Branch.ValidTgts | 12 | 4 | 8 | 0.09% |
| 566 | valid:nonColorless | 12 | 4 | 8 | 0.09% |
| 567 | param:DamageAll.ValidTgts | 12 | 3 | 9 | 0.09% |
| 568 | param:PutCounter.ConditionCheckSVar | 12 | 3 | 9 | 0.09% |
| 569 | param:PutCounter.PlayerTurn | 12 | 3 | 9 | 0.09% |
| 570 | param:Counter.RememberCountered | 12 | 2 | 10 | 0.09% |
| 571 | defined:DealDamage.Remembered | 12 | 1 | 11 | 0.09% |
| 572 | param:Token.ConditionPresent | 12 | 1 | 11 | 0.09% |
| 573 | trigger-param:ChangesZone.Phase | 12 | 1 | 11 | 0.09% |
| 574 | counter:RemoveCounter.type | 12 | 0 | 12 | 0.09% |
| 575 | defined:Animate.TriggeredCardLKICopy | 12 | 0 | 12 | 0.09% |
| 576 | duration:UntilTheEndOfYourNextUntap | 12 | 0 | 12 | 0.09% |
| 577 | expr:DigUntil.Amount | 12 | 0 | 12 | 0.09% |
| 578 | expr:TargetOnly.TargetMax | 12 | 0 | 12 | 0.09% |
| 579 | param:ChangeZone.AlreadyRevealed | 12 | 0 | 12 | 0.09% |
| 580 | param:ChangeZoneAll.ExileFaceDown | 12 | 0 | 12 | 0.09% |
| 581 | param:DelayedTrigger.Static | 12 | 0 | 12 | 0.09% |
| 582 | param:GenericChoice.FallbackAbility | 12 | 0 | 12 | 0.09% |
| 583 | param:RememberControlled | 12 | 0 | 12 | 0.09% |
| 584 | param:RepeatEach.DefinedCards:DirectRemembered | 12 | 0 | 12 | 0.09% |
| 585 | param:Tap.AnyNumber | 12 | 0 | 12 | 0.09% |
| 586 | param:Tap.CardChoices | 12 | 0 | 12 | 0.09% |
| 587 | param:Tap.ChoiceAmount | 12 | 0 | 12 | 0.09% |
| 588 | param:Tap.RememberTapped | 12 | 0 | 12 | 0.09% |
| 589 | pump-param:KW.Flashback | 12 | 0 | 12 | 0.09% |
| 590 | targets:Counter.TargetType.Activated,Triggered | 12 | 0 | 12 | 0.09% |
| 591 | token-param:TokenPower | 12 | 0 | 12 | 0.09% |
| 592 | trigger-param:ChangesZone.PresentZone | 12 | 0 | 12 | 0.09% |
| 593 | valid:Mercenary | 11 | 11 | 0 | 0.08% |
| 594 | api:ProtectionAll | 11 | 10 | 1 | 0.08% |
| 595 | param:Discard.RevealNumber | 11 | 10 | 1 | 0.08% |
| 596 | valid:Rebel | 11 | 10 | 1 | 0.08% |
| 597 | replacement:CreateToken.DBReplace | 11 | 9 | 2 | 0.08% |
| 598 | trigger-param:BecomesTarget.Valiant | 11 | 9 | 2 | 0.08% |
| 599 | trigger:Attached | 11 | 9 | 2 | 0.08% |
| 600 | api:AddOrRemoveCounter | 11 | 8 | 3 | 0.08% |
| 601 | defined:Destroy.TriggeredBlockerLKICopy | 11 | 8 | 3 | 0.08% |
| 602 | replacement:Moved.DBExile | 11 | 8 | 3 | 0.08% |
| 603 | targets:Counter.TargetType.Activated | 11 | 8 | 3 | 0.08% |
| 604 | api:VillainousChoice | 11 | 7 | 4 | 0.08% |
| 605 | static:TapPowerValue | 11 | 7 | 4 | 0.08% |
| 606 | param:ChangeZone.ForgetOtherTargets | 11 | 6 | 5 | 0.08% |
| 607 | static:CantPreventDamage | 11 | 6 | 5 | 0.08% |
| 608 | token-param:CheckSVar | 11 | 6 | 5 | 0.08% |
| 609 | trigger-param:Discarded.ValidCause | 11 | 6 | 5 | 0.08% |
| 610 | valid:ThisTurnEnteredFrom_Battlefield | 11 | 6 | 5 | 0.08% |
| 611 | expr:Discover.Num | 11 | 5 | 6 | 0.08% |
| 612 | static:CantPlayLand | 11 | 5 | 6 | 0.08% |
| 613 | trigger-valid:Card.wasCastByYou+Self | 11 | 5 | 6 | 0.08% |
| 614 | affected:AttachedBy Self | 11 | 4 | 7 | 0.08% |
| 615 | api:Cloak | 11 | 4 | 7 | 0.08% |
| 616 | condition:after-destroy | 11 | 4 | 7 | 0.08% |
| 617 | condition:after-token | 11 | 4 | 7 | 0.08% |
| 618 | newController:ParentTarget | 11 | 4 | 7 | 0.08% |
| 619 | param:Play.ValidSA | 11 | 4 | 7 | 0.08% |
| 620 | defined:CopyPermanent.Targeted | 11 | 3 | 8 | 0.08% |
| 621 | defined:DealDamage.TriggeredBlockerLKICopy | 11 | 3 | 8 | 0.08% |
| 622 | duration:AsLongAsInPlay | 11 | 3 | 8 | 0.08% |
| 623 | param:PutCounter.ConditionDefined | 11 | 3 | 8 | 0.08% |
| 624 | param:WinsGame.ConditionCheckSVar | 11 | 3 | 8 | 0.08% |
| 625 | prompt:after-token | 11 | 3 | 8 | 0.08% |
| 626 | static:CantSacrifice | 11 | 3 | 8 | 0.08% |
| 627 | static:IgnoreLegendRule | 11 | 3 | 8 | 0.08% |
| 628 | expr:PeekAndReveal.PeekAmount | 11 | 2 | 9 | 0.08% |
| 629 | param:PutCounter.RememberCards | 11 | 2 | 9 | 0.08% |
| 630 | param:SacrificeAll.RememberSacrificed | 11 | 2 | 9 | 0.08% |
| 631 | valid:targetedBy | 11 | 2 | 9 | 0.08% |
| 632 | defined:Pump.Targeted-without-target | 11 | 1 | 10 | 0.08% |
| 633 | defined:RevealHand.Targeted | 11 | 1 | 10 | 0.08% |
| 634 | static:MayPlay:mayplay:zone.Hand | 11 | 1 | 10 | 0.08% |
| 635 | trigger-param:SpellCast.IsPresent | 11 | 1 | 10 | 0.08% |
| 636 | valid:attackedThisTurn | 11 | 1 | 10 | 0.08% |
| 637 | branch:after-putcounter | 11 | 0 | 11 | 0.08% |
| 638 | expr:DealDamage.TargetMax | 11 | 0 | 11 | 0.08% |
| 639 | keyword:Protection from black | 11 | 0 | 11 | 0.08% |
| 640 | param:ChangeZone.Imprint | 11 | 0 | 11 | 0.08% |
| 641 | param:ChangeZone.WithCountersAmount | 11 | 0 | 11 | 0.08% |
| 642 | param:Clone.NewName | 11 | 0 | 11 | 0.08% |
| 643 | param:ConditionSVarCompare | 11 | 0 | 11 | 0.08% |
| 644 | param:CopyPermanent.ConditionCheckSVar | 11 | 0 | 11 | 0.08% |
| 645 | param:CopySpellAbility.CopyForEachCanTarget | 11 | 0 | 11 | 0.08% |
| 646 | param:Effect.Abilities | 11 | 0 | 11 | 0.08% |
| 647 | param:Effect.RememberObjects.Imprinted | 11 | 0 | 11 | 0.08% |
| 648 | param:FlipCoin.ValidTgts | 11 | 0 | 11 | 0.08% |
| 649 | param:PutCounterAll.CounterType2 | 11 | 0 | 11 | 0.08% |
| 650 | param:Repeat.RepeatPresent | 11 | 0 | 11 | 0.08% |
| 651 | param:RepeatEach.StartingWith | 11 | 0 | 11 | 0.08% |
| 652 | param:Reveal.RevealAllValid | 11 | 0 | 11 | 0.08% |
| 653 | param:SetColor | 11 | 0 | 11 | 0.08% |
| 654 | param:TwoPiles.Zone | 11 | 0 | 11 | 0.08% |
| 655 | static-param:Continuous.PresentCompare | 11 | 0 | 11 | 0.08% |
| 656 | static:MayPlay:valid:IsImprinted | 11 | 0 | 11 | 0.08% |
| 657 | targets:TargetOnly.TgtZone | 11 | 0 | 11 | 0.08% |
| 658 | trigger-param:LandPlayed.Static | 11 | 0 | 11 | 0.08% |
| 659 | trigger-param:Phase.IsPresent2 | 11 | 0 | 11 | 0.08% |
| 660 | trigger-param:Phase.PresentPlayer | 11 | 0 | 11 | 0.08% |
| 661 | trigger-valid:Card.IsImprinted+IsRemembered+wasCastFromExile | 11 | 0 | 11 | 0.08% |
| 662 | trigger-valid:Card.IsRemembered+ExiledWithSource | 11 | 0 | 11 | 0.08% |
| 663 | replacement:DamageDone.DBRemoveCounters | 10 | 10 | 0 | 0.07% |
| 664 | static:IgnoreLandWalk | 10 | 10 | 0 | 0.07% |
| 665 | trigger:DamageAll | 10 | 8 | 2 | 0.07% |
| 666 | amount:X | 10 | 7 | 3 | 0.07% |
| 667 | defined:Draw.TargetedAndYou | 10 | 7 | 3 | 0.07% |
| 668 | pump-param:KW.Shadow | 10 | 7 | 3 | 0.07% |
| 669 | valid:ControlledBy TargetedOrController | 10 | 7 | 3 | 0.07% |
| 670 | defined:Destroy.TriggeredSourceLKICopy | 10 | 5 | 5 | 0.07% |
| 671 | param:ChangeZone.MaxTotalTargetCMC | 10 | 4 | 6 | 0.07% |
| 672 | param:DestroyAll.ValidTgts | 10 | 4 | 6 | 0.07% |
| 673 | trigger-param:ChangesZone.PlayerTurn | 10 | 4 | 6 | 0.07% |
| 674 | param:ChangeZone.AtEOT | 10 | 3 | 7 | 0.07% |
| 675 | param:DigUntil.Tapped | 10 | 3 | 7 | 0.07% |
| 676 | trigger-param:Phase.Delirium | 10 | 3 | 7 | 0.07% |
| 677 | param:ChangeZone.ChooseFromDefined | 10 | 2 | 8 | 0.07% |
| 678 | param:ChangeZoneAll.ConditionCheckSVar | 10 | 2 | 8 | 0.07% |
| 679 | param:PutCounter.RememberPut | 10 | 2 | 8 | 0.07% |
| 680 | static:MayPlay:effect-condition | 10 | 2 | 8 | 0.07% |
| 681 | keyword:Protection from red | 10 | 1 | 9 | 0.07% |
| 682 | param:DelayedTrigger.IsPresent | 10 | 1 | 9 | 0.07% |
| 683 | param:Optional | 10 | 1 | 9 | 0.07% |
| 684 | param:TargetMax | 10 | 1 | 9 | 0.07% |
| 685 | param:Untap.ConditionDefined | 10 | 1 | 9 | 0.07% |
| 686 | repeat:Draw.NumCards.expr | 10 | 1 | 9 | 0.07% |
| 687 | token-param:ImprintTokens | 10 | 1 | 9 | 0.07% |
| 688 | valid:AttachedTo Targeted | 10 | 1 | 9 | 0.07% |
| 689 | choose:color-shape | 10 | 0 | 10 | 0.07% |
| 690 | defined:DigUntil.TargetedController | 10 | 0 | 10 | 0.07% |
| 691 | defined:Draw.Remembered | 10 | 0 | 10 | 0.07% |
| 692 | param:ChangeZoneAll.ForgetOtherRemembered | 10 | 0 | 10 | 0.07% |
| 693 | param:Clone.AddSVars | 10 | 0 | 10 | 0.07% |
| 694 | param:CopyPermanent.SetCreatureTypes | 10 | 0 | 10 | 0.07% |
| 695 | param:Effect.ExileOnMoved.nothing-remembered | 10 | 0 | 10 | 0.07% |
| 696 | param:Pump.DefinedKW | 10 | 0 | 10 | 0.07% |
| 697 | param:RemoveCounter.RememberAmount | 10 | 0 | 10 | 0.07% |
| 698 | param:Repeat.RepeatDefined | 10 | 0 | 10 | 0.07% |
| 699 | param:Repeat.ValidTgts | 10 | 0 | 10 | 0.07% |
| 700 | param:TapAll.ValidTgts | 10 | 0 | 10 | 0.07% |
| 701 | replacement:Moved.DoDay | 10 | 0 | 10 | 0.07% |
| 702 | replacement:Moved.ETBAddExtraCounter | 10 | 0 | 10 | 0.07% |
| 703 | targets:Counter.TargetType.Spell,Activated,Triggered | 10 | 0 | 10 | 0.07% |
| 704 | targets:Repeat | 10 | 0 | 10 | 0.07% |
| 705 | targets:TapAll | 10 | 0 | 10 | 0.07% |
| 706 | token-param:TargetMax | 10 | 0 | 10 | 0.07% |
| 707 | token-param:TargetMin | 10 | 0 | 10 | 0.07% |
| 708 | trigger-param:AttackersDeclared.AttackedTarget | 10 | 0 | 10 | 0.07% |
| 709 | trigger-param:Phase.SVarCompare | 10 | 0 | 10 | 0.07% |
| 710 | trigger-valid:Card.IsImprinted+ExiledWithSource | 10 | 0 | 10 | 0.07% |
| 711 | trigger:DayTimeChanges | 10 | 0 | 10 | 0.07% |
| 712 | unless:payer:Remembered | 10 | 0 | 10 | 0.07% |
| 713 | valid:ChangeZoneAll.nothing-valid | 10 | 0 | 10 | 0.07% |
| 714 | valid:wasCastByYou | 10 | 0 | 10 | 0.07% |
| 715 | api:Recruit | 9 | 8 | 1 | 0.06% |
| 716 | defined:LoseLife.TriggeredCardController | 9 | 7 | 2 | 0.06% |
| 717 | replacement:DamageDone.DmgPlus1 | 9 | 7 | 2 | 0.06% |
| 718 | static:CantBlockUnless | 9 | 7 | 2 | 0.06% |
| 719 | expr:Surveil.Amount | 9 | 6 | 3 | 0.06% |
| 720 | param:Counter.ConditionPresent | 9 | 6 | 3 | 0.06% |
| 721 | pump-param:KW.Prevent all damage that would be dealt to CARDNAME. | 9 | 6 | 3 | 0.06% |
| 722 | selector:ThisTurnEntered | 9 | 6 | 3 | 0.06% |
| 723 | trigger-valid:Card.hasXCost | 9 | 6 | 3 | 0.06% |
| 724 | valid:AttachedTo Creature | 9 | 6 | 3 | 0.06% |
| 725 | valid:blocked | 9 | 6 | 3 | 0.06% |
| 726 | api:GainControlVariant | 9 | 5 | 4 | 0.06% |
| 727 | count:ValidExile | 9 | 5 | 4 | 0.06% |
| 728 | defined:DamageAll.OppNonTriggeredTarget | 9 | 5 | 4 | 0.06% |
| 729 | prompt:after-rolldice | 9 | 5 | 4 | 0.06% |
| 730 | pump-param:KW.HIDDEN CARDNAME can't attack or block. | 9 | 5 | 4 | 0.06% |
| 731 | expr:PutCounter.DividedAsYouChoose | 9 | 4 | 5 | 0.06% |
| 732 | param:PutCounterAll.ValidTgts | 9 | 4 | 5 | 0.06% |
| 733 | token-param:IsPresent | 9 | 4 | 5 | 0.06% |
| 734 | defined:Discard.TriggeredPlayer | 9 | 3 | 6 | 0.06% |
| 735 | static:keyword | 9 | 3 | 6 | 0.06% |
| 736 | param:ChangeZone.DestinationAlternative | 9 | 2 | 7 | 0.06% |
| 737 | param:DigUntil.GainControl | 9 | 2 | 7 | 0.06% |
| 738 | param:Sacrifice.ConditionCheckSVar | 9 | 2 | 7 | 0.06% |
| 739 | trigger-param:ChangesZone.ResolvedLimit | 9 | 2 | 7 | 0.06% |
| 740 | delayed:Condition | 9 | 1 | 8 | 0.06% |
| 741 | param:Destroy.RememberLKI | 9 | 1 | 8 | 0.06% |
| 742 | param:Dig.ForceRevealToController | 9 | 1 | 8 | 0.06% |
| 743 | static-param:Continuous.AddAbility.Token | 9 | 1 | 8 | 0.06% |
| 744 | trigger-valid:Card.EffectSource | 9 | 1 | 8 | 0.06% |
| 745 | unless:cost:PayEnergy<X> | 9 | 1 | 8 | 0.06% |
| 746 | valid:Opponent | 9 | 1 | 8 | 0.06% |
| 747 | condition:Blessing | 9 | 0 | 9 | 0.06% |
| 748 | defined:Play.ChosenCard | 9 | 0 | 9 | 0.06% |
| 749 | defined:Play.Imprinted | 9 | 0 | 9 | 0.06% |
| 750 | duration:CopyPermanent | 9 | 0 | 9 | 0.06% |
| 751 | param:ChangeZone.FaceDown | 9 | 0 | 9 | 0.06% |
| 752 | param:CharacteristicDefining | 9 | 0 | 9 | 0.06% |
| 753 | param:CopyPermanent.Choices | 9 | 0 | 9 | 0.06% |
| 754 | param:DamageAll.DamageSource | 9 | 0 | 9 | 0.06% |
| 755 | param:DelayedTrigger.DelayedTriggerDefinedPlayer | 9 | 0 | 9 | 0.06% |
| 756 | param:Dig.PromptToSkipOptionalAbility | 9 | 0 | 9 | 0.06% |
| 757 | param:DigUntil.ImprintFound | 9 | 0 | 9 | 0.06% |
| 758 | param:MakeCard.AtRandom | 9 | 0 | 9 | 0.06% |
| 759 | param:MakeCard.ValidTgts | 9 | 0 | 9 | 0.06% |
| 760 | param:PutCounter.ChoiceAmount | 9 | 0 | 9 | 0.06% |
| 761 | param:PutCounter.TgtZone | 9 | 0 | 9 | 0.06% |
| 762 | param:RepeatEach.DefinedCards:Targeted | 9 | 0 | 9 | 0.06% |
| 763 | param:RepeatEach.RepeatPlayers:missing | 9 | 0 | 9 | 0.06% |
| 764 | param:RepeatEach.ValidTgts | 9 | 0 | 9 | 0.06% |
| 765 | param:TargetOnly.TargetType | 9 | 0 | 9 | 0.06% |
| 766 | param:Untap.ConditionPresent | 9 | 0 | 9 | 0.06% |
| 767 | static:mode.RaiseCost | 9 | 0 | 9 | 0.06% |
| 768 | targets:MakeCard | 9 | 0 | 9 | 0.06% |
| 769 | trigger-param:Phase.DelayedTriggerDefinedPlayer | 9 | 0 | 9 | 0.06% |
| 770 | trigger-valid:Card.IsImprinted+ExiledWithSourceLKI | 9 | 0 | 9 | 0.06% |
| 771 | trigger:PlaneswalkedFrom | 9 | 0 | 9 | 0.06% |
| 772 | trigger:TurnBegin | 9 | 0 | 9 | 0.06% |
| 773 | zone:MakeCard.None | 9 | 0 | 9 | 0.06% |
| 774 | mana-cost:tapXType<1/Creature> | 8 | 8 | 0 | 0.06% |
| 775 | trigger-param:ChangesZone.Revolt | 8 | 8 | 0 | 0.06% |
| 776 | defined:DealDamage.TriggeredDefender.Opponent & Valid Planeswalker.TriggeredDefender | 8 | 7 | 1 | 0.06% |
| 777 | pump-param:KW.Intimidate | 8 | 7 | 1 | 0.06% |
| 778 | replacement:Moved.PayBeforeETB | 8 | 7 | 1 | 0.06% |
| 779 | static:DisableTriggers | 8 | 7 | 1 | 0.06% |
| 780 | token-param:AtEOT | 8 | 7 | 1 | 0.06% |
| 781 | api:EndTurn | 8 | 6 | 2 | 0.06% |
| 782 | mana-cost:Sac<1/Creature> | 8 | 6 | 2 | 0.06% |
| 783 | static-param:Continuous.CanBlockAny | 8 | 6 | 2 | 0.06% |
| 784 | static:AlternativeCost:cost:tapXType | 8 | 6 | 2 | 0.06% |
| 785 | static:CanAttackDefender | 8 | 6 | 2 | 0.06% |
| 786 | static:CantPutCounter | 8 | 6 | 2 | 0.06% |
| 787 | trigger:CounterPlayerAddedAll | 8 | 6 | 2 | 0.06% |
| 788 | unless:per-counter | 8 | 6 | 2 | 0.06% |
| 789 | valid:IsMonstrous | 8 | 6 | 2 | 0.06% |
| 790 | api:ExchangeLife | 8 | 5 | 3 | 0.06% |
| 791 | expr:Incubate.Amount | 8 | 5 | 3 | 0.06% |
| 792 | mode:TurnFaceDown | 8 | 5 | 3 | 0.06% |
| 793 | param:Discard.PlayerTurn | 8 | 5 | 3 | 0.06% |
| 794 | replacement:LifeReduced.ReduceLoss | 8 | 5 | 3 | 0.06% |
| 795 | trigger:FacesDilemma | 8 | 5 | 3 | 0.06% |
| 796 | expr:SetLife.LifeAmount | 8 | 4 | 4 | 0.06% |
| 797 | param:Tap.ConditionCheckSVar | 8 | 4 | 4 | 0.06% |
| 798 | prompt:after-flipcoin | 8 | 4 | 4 | 0.06% |
| 799 | static-param:Continuous.AddReplacementEffect | 8 | 4 | 4 | 0.06% |
| 800 | trigger:LosesGame | 8 | 4 | 4 | 0.06% |
| 801 | trigger:RolledDieOnce | 8 | 4 | 4 | 0.06% |
| 802 | valid:Outlaw | 8 | 4 | 4 | 0.06% |
| 803 | api:Heist | 8 | 3 | 5 | 0.06% |
| 804 | param:ChangeZone.NoReveal | 8 | 3 | 5 | 0.06% |
| 805 | param:Dig.Choser | 8 | 3 | 5 | 0.06% |
| 806 | static-param:Continuous.AddAllCreatureTypes | 8 | 3 | 5 | 0.06% |
| 807 | static:MayPlay:mayplay:param.ValidAfterStack | 8 | 3 | 5 | 0.06% |
| 808 | trigger-param:SpellCast.ResolvedLimit | 8 | 3 | 5 | 0.06% |
| 809 | valid:MonoColor | 8 | 3 | 5 | 0.06% |
| 810 | valid:attackingYou | 8 | 3 | 5 | 0.06% |
| 811 | affected:Self | 8 | 2 | 6 | 0.06% |
| 812 | defined:DealDamage.TriggeredSourceController | 8 | 2 | 6 | 0.06% |
| 813 | defined:LoseLife.ParentTarget | 8 | 2 | 6 | 0.06% |
| 814 | expr:PutCounter.TargetMax | 8 | 2 | 6 | 0.06% |
| 815 | param:Destroy.ConditionPresent | 8 | 2 | 6 | 0.06% |
| 816 | param:Dig.RememberRevealed | 8 | 2 | 6 | 0.06% |
| 817 | static-param:Continuous.AddAbility.Destroy | 8 | 2 | 6 | 0.06% |
| 818 | static:AttackRestrict | 8 | 2 | 6 | 0.06% |
| 819 | api:Planeswalk | 8 | 1 | 7 | 0.06% |
| 820 | defined:LosesGame.TriggeredTarget | 8 | 1 | 7 | 0.06% |
| 821 | param:Animate.ConditionPresent | 8 | 1 | 7 | 0.06% |
| 822 | param:DealDamage.ActivationPhases | 8 | 1 | 7 | 0.06% |
| 823 | param:Pump.PlayerTurn | 8 | 1 | 7 | 0.06% |
| 824 | replacement:Moved.ETBCounter | 8 | 1 | 7 | 0.06% |
| 825 | trigger-param:SpellCast.OneOff | 8 | 1 | 7 | 0.06% |
| 826 | trigger-valid:Card.YouDontOwn | 8 | 1 | 7 | 0.06% |
| 827 | api:ChangeCombatants | 8 | 0 | 8 | 0.06% |
| 828 | defined:AlterAttribute | 8 | 0 | 8 | 0.06% |
| 829 | defined:Dig.Targeted | 8 | 0 | 8 | 0.06% |
| 830 | defined:Enchanted | 8 | 0 | 8 | 0.06% |
| 831 | defined:PutCounter.with-ValidTgts | 8 | 0 | 8 | 0.06% |
| 832 | defined:TriggeredCard | 8 | 0 | 8 | 0.06% |
| 833 | delayed:ChangesZone.ValidCard | 8 | 0 | 8 | 0.06% |
| 834 | keyword:Protection from white | 8 | 0 | 8 | 0.06% |
| 835 | mana-produced:Combo Any | 8 | 0 | 8 | 0.06% |
| 836 | param:AlterAttribute.Activate | 8 | 0 | 8 | 0.06% |
| 837 | param:ChangeZone.ModeCost | 8 | 0 | 8 | 0.06% |
| 838 | param:ChangeZoneAll.ForgetChanged | 8 | 0 | 8 | 0.06% |
| 839 | param:ChooseCard.ChooseEach | 8 | 0 | 8 | 0.06% |
| 840 | param:DelayedTrigger.PresentZone | 8 | 0 | 8 | 0.06% |
| 841 | param:Destroy.ActivationPhases | 8 | 0 | 8 | 0.06% |
| 842 | param:Effect.RememberObjects.TriggeredAttackerLKICopy | 8 | 0 | 8 | 0.06% |
| 843 | param:Explore.ValidTgts | 8 | 0 | 8 | 0.06% |
| 844 | param:MakeCard.LibraryPosition | 8 | 0 | 8 | 0.06% |
| 845 | param:PutCounter.RememberAmount | 8 | 0 | 8 | 0.06% |
| 846 | param:RemoveCounter.Choices | 8 | 0 | 8 | 0.06% |
| 847 | param:Secondary | 8 | 0 | 8 | 0.06% |
| 848 | param:SharedKeywordsZone | 8 | 0 | 8 | 0.06% |
| 849 | param:SharedRestrictions | 8 | 0 | 8 | 0.06% |
| 850 | param:TargetOnly.ImprintCards | 8 | 0 | 8 | 0.06% |
| 851 | param:TargetsForEachPlayer | 8 | 0 | 8 | 0.06% |
| 852 | static-param:Continuous.PresentZone | 8 | 0 | 8 | 0.06% |
| 853 | static-param:Continuous.SharedKeywordsZone | 8 | 0 | 8 | 0.06% |
| 854 | static-param:Continuous.SharedRestrictions | 8 | 0 | 8 | 0.06% |
| 855 | static:MayLookAt:maylookat:zone.Hand | 8 | 0 | 8 | 0.06% |
| 856 | targets:Explore | 8 | 0 | 8 | 0.06% |
| 857 | token-owner:TargetedPlayer | 8 | 0 | 8 | 0.06% |
| 858 | token-param:RememberOriginalTokens | 8 | 0 | 8 | 0.06% |
| 859 | trigger-param:Phase.LifeAmount | 8 | 0 | 8 | 0.06% |
| 860 | trigger-param:Phase.LifeTotal | 8 | 0 | 8 | 0.06% |
| 861 | trigger-param:Phase.OneOff | 8 | 0 | 8 | 0.06% |
| 862 | trigger-param:Phase.ValidTgts | 8 | 0 | 8 | 0.06% |
| 863 | valid:!IsImprinted | 8 | 0 | 8 | 0.06% |
| 864 | param:Pump.Activator | 7 | 7 | 0 | 0.05% |
| 865 | replacement:CreateToken.TokenReplace | 7 | 7 | 0 | 0.05% |
| 866 | defined:LoseLife.TriggeredBlockerController | 7 | 6 | 1 | 0.05% |
| 867 | defined:Poison.TriggeredTarget | 7 | 6 | 1 | 0.05% |
| 868 | param:Draw.Activation | 7 | 6 | 1 | 0.05% |
| 869 | param:Pump.Activation | 7 | 6 | 1 | 0.05% |
| 870 | replacement:DamageDone.DmgPlus2 | 7 | 6 | 1 | 0.05% |
| 871 | trigger-param:Sacrificed.ActivationLimit | 7 | 6 | 1 | 0.05% |
| 872 | pump-param:KW.Landwalk:Island | 7 | 5 | 2 | 0.05% |
| 873 | replacement:Draw.DrawTwo | 7 | 5 | 2 | 0.05% |
| 874 | replacement:GainLife.GainLife | 7 | 5 | 2 | 0.05% |
| 875 | static:AlternativeCost | 7 | 5 | 2 | 0.05% |
| 876 | trigger-param:Attacks.Delirium | 7 | 5 | 2 | 0.05% |
| 877 | trigger-param:SpellCast.ValidSAonCard | 7 | 5 | 2 | 0.05% |
| 878 | trigger:Crewed | 7 | 5 | 2 | 0.05% |
| 879 | valid:Gate | 7 | 5 | 2 | 0.05% |
| 880 | param:Proliferate.Amount | 7 | 4 | 3 | 0.05% |
| 881 | param:RemoveCounter.UpTo | 7 | 4 | 3 | 0.05% |
| 882 | pump-param:KW.Landwalk:Swamp | 7 | 4 | 3 | 0.05% |
| 883 | replacement:GainLife.GainDouble | 7 | 4 | 3 | 0.05% |
| 884 | trigger:StickerPlaced | 7 | 4 | 3 | 0.05% |
| 885 | api:Assimilate | 7 | 3 | 4 | 0.05% |
| 886 | api:ControlPlayer | 7 | 3 | 4 | 0.05% |
| 887 | api:EndOfTurn | 7 | 3 | 4 | 0.05% |
| 888 | api:TimeTravel | 7 | 3 | 4 | 0.05% |
| 889 | param:ChangeZoneAll.Duration | 7 | 3 | 4 | 0.05% |
| 890 | param:Dig.Attacking | 7 | 3 | 4 | 0.05% |
| 891 | param:Mana.ConditionCheckSVar | 7 | 3 | 4 | 0.05% |
| 892 | param:Manifest.RememberManifested | 7 | 3 | 4 | 0.05% |
| 893 | param:Scry.ConditionCheckSVar | 7 | 3 | 4 | 0.05% |
| 894 | repeat:Sacrifice.Amount.expr | 7 | 3 | 4 | 0.05% |
| 895 | trigger-param:LifeGained.FirstTime | 7 | 3 | 4 | 0.05% |
| 896 | trigger:FlippedCoin | 7 | 3 | 4 | 0.05% |
| 897 | trigger:SpellAbilityCast | 7 | 3 | 4 | 0.05% |
| 898 | api:Meld | 7 | 2 | 5 | 0.05% |
| 899 | condition:after-sacrifice | 7 | 2 | 5 | 0.05% |
| 900 | newController:Player.Chosen | 7 | 2 | 5 | 0.05% |
| 901 | param:ChangeZone.Activation | 7 | 2 | 5 | 0.05% |
| 902 | param:Discard.ConditionCheckSVar | 7 | 2 | 5 | 0.05% |
| 903 | param:RollDice.Modifier | 7 | 2 | 5 | 0.05% |
| 904 | replacement:Moved.ETBUntapped | 7 | 2 | 5 | 0.05% |
| 905 | static:CantBeCast:selector:NamedCard | 7 | 2 | 5 | 0.05% |
| 906 | static:CantDraw | 7 | 2 | 5 | 0.05% |
| 907 | static:mode.CantGainLife | 7 | 2 | 5 | 0.05% |
| 908 | static:pt | 7 | 2 | 5 | 0.05% |
| 909 | trigger-param:AttackersDeclared.CheckSVar | 7 | 2 | 5 | 0.05% |
| 910 | trigger-param:ChangesZoneAll.PlayerTurn | 7 | 2 | 5 | 0.05% |
| 911 | trigger-valid:Card.OppCtrl,Emblem.OppCtrl | 7 | 2 | 5 | 0.05% |
| 912 | zone:ChangeZoneAll.Origin.Graveyard,Exile | 7 | 2 | 5 | 0.05% |
| 913 | duration:UntilYourNextUpkeep | 7 | 1 | 6 | 0.05% |
| 914 | param:Destroy.PlayerTurn | 7 | 1 | 6 | 0.05% |
| 915 | static:MayPlay:mayplay:effect-zone.Command | 7 | 1 | 6 | 0.05% |
| 916 | trigger:ChangesController | 7 | 1 | 6 | 0.05% |
| 917 | unless:payer:TriggeredSourceSAController | 7 | 1 | 6 | 0.05% |
| 918 | valid:YouDontOwn | 7 | 1 | 6 | 0.05% |
| 919 | zone:ChangeZone.Destination.Library | 7 | 1 | 6 | 0.05% |
| 920 | defined:ChooseCard.TriggeredPlayer | 7 | 0 | 7 | 0.05% |
| 921 | defined:SacrificeAll.Targeted | 7 | 0 | 7 | 0.05% |
| 922 | duration:UntilTheEndOfYourNextTurn | 7 | 0 | 7 | 0.05% |
| 923 | duration:UntilYourNextTurn | 7 | 0 | 7 | 0.05% |
| 924 | makecard:player | 7 | 0 | 7 | 0.05% |
| 925 | param:Clone.ChoiceTitle | 7 | 0 | 7 | 0.05% |
| 926 | param:CopyPermanent.ConditionSVarCompare | 7 | 0 | 7 | 0.05% |
| 927 | param:DealDamage.ExcessSVarCondition | 7 | 0 | 7 | 0.05% |
| 928 | param:DigUntil.ImprintRevealed | 7 | 0 | 7 | 0.05% |
| 929 | param:DigUntil.NoMoveRevealed | 7 | 0 | 7 | 0.05% |
| 930 | param:Discard.RememberDiscardingPlayers | 7 | 0 | 7 | 0.05% |
| 931 | param:Draw.SVarCompare | 7 | 0 | 7 | 0.05% |
| 932 | param:Draw.Upto | 7 | 0 | 7 | 0.05% |
| 933 | param:Effect.RememberObjects.TriggeredTarget | 7 | 0 | 7 | 0.05% |
| 934 | param:Goad.Duration | 7 | 0 | 7 | 0.05% |
| 935 | param:ImmediateTrigger.Announce | 7 | 0 | 7 | 0.05% |
| 936 | param:PeekAndReveal.ImprintRevealed | 7 | 0 | 7 | 0.05% |
| 937 | param:Phases.AllValid | 7 | 0 | 7 | 0.05% |
| 938 | param:Play.CopyFromChosenName | 7 | 0 | 7 | 0.05% |
| 939 | param:Play.PlayCost | 7 | 0 | 7 | 0.05% |
| 940 | param:PreventDamage.PreventionSubAbility | 7 | 0 | 7 | 0.05% |
| 941 | param:PreventDamage.ShieldEffectTarget | 7 | 0 | 7 | 0.05% |
| 942 | param:Pump.ActivationFirstCombat | 7 | 0 | 7 | 0.05% |
| 943 | param:PutCounter.DividedAsYouChoose | 7 | 0 | 7 | 0.05% |
| 944 | param:PutCounter.MinChoiceAmount | 7 | 0 | 7 | 0.05% |
| 945 | param:Repeat.RepeatOptional | 7 | 0 | 7 | 0.05% |
| 946 | param:RepeatEach.RepeatOptionalForEachPlayer | 7 | 0 | 7 | 0.05% |
| 947 | param:RepeatEach.RepeatOptionalMessage | 7 | 0 | 7 | 0.05% |
| 948 | param:RepeatEach.TargetMax | 7 | 0 | 7 | 0.05% |
| 949 | param:RepeatEach.TargetMin | 7 | 0 | 7 | 0.05% |
| 950 | param:Reveal.RevealDefined | 7 | 0 | 7 | 0.05% |
| 951 | param:TwoPiles.FaceDown | 7 | 0 | 7 | 0.05% |
| 952 | replacement:GameLoss | 7 | 0 | 7 | 0.05% |
| 953 | replacement:ProduceMana | 7 | 0 | 7 | 0.05% |
| 954 | shape:playerTargetWithoutCard | 7 | 0 | 7 | 0.05% |
| 955 | static:MayLookAt:maylookat:not-top | 7 | 0 | 7 | 0.05% |
| 956 | static:mode.CantPlayLand | 7 | 0 | 7 | 0.05% |
| 957 | target:unexpected | 7 | 0 | 7 | 0.05% |
| 958 | token-owner:ThisTargetedPlayer | 7 | 0 | 7 | 0.05% |
| 959 | trigger-param:AttackersDeclared.IsPresent | 7 | 0 | 7 | 0.05% |
| 960 | trigger-param:ChangesZone.PresentCompare | 7 | 0 | 7 | 0.05% |
| 961 | trigger-param:DiscardedAll.ActivationLimit | 7 | 0 | 7 | 0.05% |
| 962 | trigger-valid:Card.CastSa Spell.MayPlaySource | 7 | 0 | 7 | 0.05% |
| 963 | trigger-valid:Card.Self+kicked 1 | 7 | 0 | 7 | 0.05% |
| 964 | trigger-valid:Card.Self+kicked 2 | 7 | 0 | 7 | 0.05% |
| 965 | unless:payer:EnchantedController | 7 | 0 | 7 | 0.05% |
| 966 | valid:!ChosenCard | 7 | 0 | 7 | 0.05% |
| 967 | valid:Triggered | 7 | 0 | 7 | 0.05% |
| 968 | mana-cost:SubCounter<X/CHARGE> | 6 | 6 | 0 | 0.04% |
| 969 | param:Protection.Choices | 6 | 6 | 0 | 0.04% |
| 970 | static:AlternativeCost:cost:Discard | 6 | 6 | 0 | 0.04% |
| 971 | static:MustAttack | 6 | 6 | 0 | 0.04% |
| 972 | delayed:RememberObjects.TriggeredTargetLKICopy | 6 | 5 | 1 | 0.04% |
| 973 | mana-cost:Sac<1/Artifact> | 6 | 5 | 1 | 0.04% |
| 974 | param:Pump.CanBlockAmount | 6 | 5 | 1 | 0.04% |
| 975 | param:Scry.ConditionPlayerTurn | 6 | 5 | 1 | 0.04% |
| 976 | param:Tap.TargetsWithDefinedController | 6 | 5 | 1 | 0.04% |
| 977 | replacement:Moved.DBShuffle | 6 | 5 | 1 | 0.04% |
| 978 | static:AlternativeCost:count:PlayerCountOpponents | 6 | 5 | 1 | 0.04% |
| 979 | trigger-mana:produced:Any | 6 | 5 | 1 | 0.04% |
| 980 | trigger-param:ChangesZone.CheckOnTriggeredCard | 6 | 5 | 1 | 0.04% |
| 981 | api:Blight | 6 | 4 | 2 | 0.04% |
| 982 | defined:Discard.TargetedPlayer | 6 | 4 | 2 | 0.04% |
| 983 | param:DealDamage.ExcessDamage | 6 | 4 | 2 | 0.04% |
| 984 | param:DealDamage.TargetsWithDefinedController | 6 | 4 | 2 | 0.04% |
| 985 | param:RemoveTypes | 6 | 4 | 2 | 0.04% |
| 986 | replacement:DamageDone.DmgSelf | 6 | 4 | 2 | 0.04% |
| 987 | trigger-valid:Card.Self+bargained | 6 | 4 | 2 | 0.04% |
| 988 | trigger:Proliferate | 6 | 4 | 2 | 0.04% |
| 989 | valid:YourTeamCtrl | 6 | 4 | 2 | 0.04% |
| 990 | defined:DealDamage.ParentTarget | 6 | 3 | 3 | 0.04% |
| 991 | defined:Pump.You | 6 | 3 | 3 | 0.04% |
| 992 | expr:Phases.TargetMax | 6 | 3 | 3 | 0.04% |
| 993 | param:HiddenKeywords | 6 | 3 | 3 | 0.04% |
| 994 | static:CantBeActivated:selector:NamedCard | 6 | 3 | 3 | 0.04% |
| 995 | static:ReduceCost:valid:wasCastFromYourGraveyard | 6 | 3 | 3 | 0.04% |
| 996 | trigger-param:SpellCast.CheckSVar | 6 | 3 | 3 | 0.04% |
| 997 | valid:Ally | 6 | 3 | 3 | 0.04% |
| 998 | api:Unattach | 6 | 2 | 4 | 0.04% |
| 999 | condition:after-draw | 6 | 2 | 4 | 0.04% |
| 1000 | count:DungeonsCompleted | 6 | 2 | 4 | 0.04% |
| 1001 | param:CopySpellAbility.NonLegendary | 6 | 2 | 4 | 0.04% |
| 1002 | param:DigUntil.ConditionCheckSVar | 6 | 2 | 4 | 0.04% |
| 1003 | param:Discard.ConditionPresent | 6 | 2 | 4 | 0.04% |
| 1004 | param:GenericChoice.AtRandom | 6 | 2 | 4 | 0.04% |
| 1005 | param:LoseLife.ConditionCheckSVar | 6 | 2 | 4 | 0.04% |
| 1006 | param:Untap.PlayerTurn | 6 | 2 | 4 | 0.04% |
| 1007 | static:MayPlay:mayplay:condition | 6 | 2 | 4 | 0.04% |
| 1008 | static:UnspentMana | 6 | 2 | 4 | 0.04% |
| 1009 | token-owner:TriggeredPlayer | 6 | 2 | 4 | 0.04% |
| 1010 | trigger-param:BecomesTarget.FirstTime | 6 | 2 | 4 | 0.04% |
| 1011 | trigger-valid:Creature.modified+YouCtrl | 6 | 2 | 4 | 0.04% |
| 1012 | trigger-valid:ValidTarget.Creature.YouCtrl+inZoneBattlefield | 6 | 2 | 4 | 0.04% |
| 1013 | trigger:SpellCopy | 6 | 2 | 4 | 0.04% |
| 1014 | valid:cmcLTX | 6 | 2 | 4 | 0.04% |
| 1015 | api:ControlSpell | 6 | 1 | 5 | 0.04% |
| 1016 | defined:DealDamage.ChosenCard | 6 | 1 | 5 | 0.04% |
| 1017 | defined:RevealHand.TriggeredTarget | 6 | 1 | 5 | 0.04% |
| 1018 | mana-produced:Combo R G | 6 | 1 | 5 | 0.04% |
| 1019 | newController:TriggeredPlayer | 6 | 1 | 5 | 0.04% |
| 1020 | param:ChangeZone.ConditionSVarCompare | 6 | 1 | 5 | 0.04% |
| 1021 | param:ChangeZone.LibraryPosition | 6 | 1 | 5 | 0.04% |
| 1022 | param:ChangeZone.RememberLKI | 6 | 1 | 5 | 0.04% |
| 1023 | param:Destroy.TargetsWithDefinedController | 6 | 1 | 5 | 0.04% |
| 1024 | param:MakeCard.ConditionCheckSVar | 6 | 1 | 5 | 0.04% |
| 1025 | param:Manifest.Defined | 6 | 1 | 5 | 0.04% |
| 1026 | trigger-param:DamageDone.DamageAmount | 6 | 1 | 5 | 0.04% |
| 1027 | valid:Any | 6 | 1 | 5 | 0.04% |
| 1028 | valid:OwnedBy TriggeredTarget | 6 | 1 | 5 | 0.04% |
| 1029 | affected:missing | 6 | 0 | 6 | 0.04% |
| 1030 | api:ChaosEnsues | 6 | 0 | 6 | 0.04% |
| 1031 | defined:Animate.Targeted-without-target | 6 | 0 | 6 | 0.04% |
| 1032 | defined:Animate.TriggeredCard | 6 | 0 | 6 | 0.04% |
| 1033 | defined:Imprinted | 6 | 0 | 6 | 0.04% |
| 1034 | defined:Sacrifice.Targeted | 6 | 0 | 6 | 0.04% |
| 1035 | defined:SacrificeAll.EffectSource | 6 | 0 | 6 | 0.04% |
| 1036 | defined:SacrificeAll.Targeted-without-target | 6 | 0 | 6 | 0.04% |
| 1037 | defined:SacrificeAll.with-ValidTgts | 6 | 0 | 6 | 0.04% |
| 1038 | expr:TargetMax | 6 | 0 | 6 | 0.04% |
| 1039 | expr:Untap.TargetMax | 6 | 0 | 6 | 0.04% |
| 1040 | keyword:Protection from blue | 6 | 0 | 6 | 0.04% |
| 1041 | keyword:Protection from green | 6 | 0 | 6 | 0.04% |
| 1042 | keyword:Protection:Card.ChosenColor:chosenColor | 6 | 0 | 6 | 0.04% |
| 1043 | param:AddTurn.ExtraTurnDelayedTrigger | 6 | 0 | 6 | 0.04% |
| 1044 | param:AddTurn.ExtraTurnDelayedTriggerExecute | 6 | 0 | 6 | 0.04% |
| 1045 | param:Attach.RememberAttached | 6 | 0 | 6 | 0.04% |
| 1046 | param:Branch.TgtPrompt | 6 | 0 | 6 | 0.04% |
| 1047 | param:ChangeZone.ActivationFirstCombat | 6 | 0 | 6 | 0.04% |
| 1048 | param:ChangeZone.DestAltSVar | 6 | 0 | 6 | 0.04% |
| 1049 | param:ChangeZone.NoLooking | 6 | 0 | 6 | 0.04% |
| 1050 | param:ChangeZone.ShuffleNonMandatory | 6 | 0 | 6 | 0.04% |
| 1051 | param:ChangeZoneAll.RememberLKI | 6 | 0 | 6 | 0.04% |
| 1052 | param:Charm.Pawprint | 6 | 0 | 6 | 0.04% |
| 1053 | param:ChooseCard.ForgetChosen | 6 | 0 | 6 | 0.04% |
| 1054 | param:CopyPermanent.AtEOTTrig | 6 | 0 | 6 | 0.04% |
| 1055 | param:CopyPermanent.RemoveCardTypes | 6 | 0 | 6 | 0.04% |
| 1056 | param:CopySpellAbility.RememberNewCard | 6 | 0 | 6 | 0.04% |
| 1057 | param:DealDamage.PlayerTurn | 6 | 0 | 6 | 0.04% |
| 1058 | param:Effect.RememberObjects.DelayTriggerRemembered | 6 | 0 | 6 | 0.04% |
| 1059 | param:Effect.RememberObjects.TargetedSource | 6 | 0 | 6 | 0.04% |
| 1060 | param:FlipCoin.Amount | 6 | 0 | 6 | 0.04% |
| 1061 | param:GenericChoice.ConditionCheckSVar | 6 | 0 | 6 | 0.04% |
| 1062 | param:GenericChoice.ConditionSVarCompare | 6 | 0 | 6 | 0.04% |
| 1063 | param:Incorporate | 6 | 0 | 6 | 0.04% |
| 1064 | param:MakeCard.Tapped | 6 | 0 | 6 | 0.04% |
| 1065 | param:MultiplyCounter.ConditionCheckSVar | 6 | 0 | 6 | 0.04% |
| 1066 | param:Play.ConditionPresent | 6 | 0 | 6 | 0.04% |
| 1067 | param:PutCounter.Placer | 6 | 0 | 6 | 0.04% |
| 1068 | param:PutCounterAll.ValidCards2 | 6 | 0 | 6 | 0.04% |
| 1069 | param:RemoveCreatureTypes | 6 | 0 | 6 | 0.04% |
| 1070 | param:RepeatEach.ClearRemembered | 6 | 0 | 6 | 0.04% |
| 1071 | param:RepeatEach.TgtPrompt | 6 | 0 | 6 | 0.04% |
| 1072 | param:RepeatEach.Zone:Exile | 6 | 0 | 6 | 0.04% |
| 1073 | param:Sacrifice.ConditionDefined | 6 | 0 | 6 | 0.04% |
| 1074 | param:SacrificeAll.ValidTgts | 6 | 0 | 6 | 0.04% |
| 1075 | param:Tap.ConditionDefined | 6 | 0 | 6 | 0.04% |
| 1076 | param:Tap.ConditionPresent | 6 | 0 | 6 | 0.04% |
| 1077 | param:TargetOnly.TargetingPlayer | 6 | 0 | 6 | 0.04% |
| 1078 | param:Untap.ActivationPhases | 6 | 0 | 6 | 0.04% |
| 1079 | param:Untap.ConditionCheckSVar | 6 | 0 | 6 | 0.04% |
| 1080 | pump-param:KW.Protection from red | 6 | 0 | 6 | 0.04% |
| 1081 | repeat:Token.TokenAmount.expr | 6 | 0 | 6 | 0.04% |
| 1082 | replacement:DamageDone.EnKorDmg | 6 | 0 | 6 | 0.04% |
| 1083 | static-param:Continuous.TopCardOfLibraryIs | 6 | 0 | 6 | 0.04% |
| 1084 | static:MayLookAt:maylookat:selector | 6 | 0 | 6 | 0.04% |
| 1085 | static:MayPlay:valid:ChosenCard | 6 | 0 | 6 | 0.04% |
| 1086 | static:MayPlay:valid:cmcLEX | 6 | 0 | 6 | 0.04% |
| 1087 | target:player | 6 | 0 | 6 | 0.04% |
| 1088 | targets:SacrificeAll | 6 | 0 | 6 | 0.04% |
| 1089 | trigger-param:ChangesZone.ValidTgts | 6 | 0 | 6 | 0.04% |
| 1090 | trigger-param:DamageDone.Static | 6 | 0 | 6 | 0.04% |
| 1091 | trigger-param:Phase.OptionalDecider | 6 | 0 | 6 | 0.04% |
| 1092 | valid:!firstTurnControlled | 6 | 0 | 6 | 0.04% |
| 1093 | valid:ActivePlayerCtrl | 6 | 0 | 6 | 0.04% |
| 1094 | valid:ControlledBy TargetedController | 6 | 0 | 6 | 0.04% |
| 1095 | valid:StrictlySelf | 6 | 0 | 6 | 0.04% |
| 1096 | valid:faceUp | 6 | 0 | 6 | 0.04% |
| 1097 | valid:inZoneBattlefield | 6 | 0 | 6 | 0.04% |
| 1098 | valid:suspended | 6 | 0 | 6 | 0.04% |
| 1099 | zone:ChangeZoneAll.Origin.Graveyard,Hand | 6 | 0 | 6 | 0.04% |
| 1100 | api:AssignGroup | 5 | 5 | 0 | 0.04% |
| 1101 | api:BecomesBlocked | 5 | 5 | 0 | 0.04% |
| 1102 | param:Seek.GameActivationLimit | 5 | 5 | 0 | 0.04% |
| 1103 | static:MayPlay:mayplay:valid-sa | 5 | 5 | 0 | 0.04% |
| 1104 | trigger:BecomesCrewed | 5 | 5 | 0 | 0.04% |
| 1105 | trigger:Exerted | 5 | 5 | 0 | 0.04% |
| 1106 | trigger:Explores | 5 | 5 | 0 | 0.04% |
| 1107 | unless:cost:Return<1/Land.nonLair/non-Lair land> | 5 | 5 | 0 | 0.04% |
| 1108 | valid:Assembly-Worker | 5 | 5 | 0 | 0.04% |
| 1109 | count:Devotion | 5 | 4 | 1 | 0.04% |
| 1110 | defined:Pump.AttachedBy Sacrificed & Valid Creature.sharesCreatureTypeWith AttachedBy Sacrificed | 5 | 4 | 1 | 0.04% |
| 1111 | mana-cost:Mill<1> | 5 | 4 | 1 | 0.04% |
| 1112 | param:Exhaust | 5 | 4 | 1 | 0.04% |
| 1113 | param:ManifestDread.RememberManifested | 5 | 4 | 1 | 0.04% |
| 1114 | param:PumpAll.ConditionCheckSVar | 5 | 4 | 1 | 0.04% |
| 1115 | pump-param:KW.Persist | 5 | 4 | 1 | 0.04% |
| 1116 | replacement:Moved.Prevent | 5 | 4 | 1 | 0.04% |
| 1117 | replacement:Moved.SurpriseETB | 5 | 4 | 1 | 0.04% |
| 1118 | trigger-param:ChangesZone.ManaNotSpent | 5 | 4 | 1 | 0.04% |
| 1119 | trigger-valid:Card.wasCastFromYourGraveyard | 5 | 4 | 1 | 0.04% |
| 1120 | trigger-zone:Destination.Ante | 5 | 4 | 1 | 0.04% |
| 1121 | trigger:Shuffled | 5 | 4 | 1 | 0.04% |
| 1122 | valid:ControlledBy Spawner>TriggeredTarget | 5 | 4 | 1 | 0.04% |
| 1123 | valid:Hero | 5 | 4 | 1 | 0.04% |
| 1124 | valid:Samurai | 5 | 4 | 1 | 0.04% |
| 1125 | valid:dealtDamageToYouThisTurn | 5 | 4 | 1 | 0.04% |
| 1126 | defined:DealDamage.TriggeredCardController | 5 | 3 | 2 | 0.04% |
| 1127 | param:Debuff.Activator | 5 | 3 | 2 | 0.04% |
| 1128 | param:Destroy.TargetsForEachPlayer | 5 | 3 | 2 | 0.04% |
| 1129 | param:Sacrifice.ChangeNum | 5 | 3 | 2 | 0.04% |
| 1130 | pump-param:KW.HIDDEN CARDNAME can't attack. | 5 | 3 | 2 | 0.04% |
| 1131 | pump-param:KW.Prevent all damage that would be dealt by CARDNAME. | 5 | 3 | 2 | 0.04% |
| 1132 | repeat:Sacrifice.UnlessPayer | 5 | 3 | 2 | 0.04% |
| 1133 | static-param:Continuous.AddAbility.Effect | 5 | 3 | 2 | 0.04% |
| 1134 | token-param:PlayerTurn | 5 | 3 | 2 | 0.04% |
| 1135 | trigger-mana:unread | 5 | 3 | 2 | 0.04% |
| 1136 | trigger-param:Drawn.FirstCardInDrawStep | 5 | 3 | 2 | 0.04% |
| 1137 | trigger-param:LifeGained.PlayerTurn | 5 | 3 | 2 | 0.04% |
| 1138 | trigger-valid:ValidSource.Spell.Aura | 5 | 3 | 2 | 0.04% |
| 1139 | unless:cost:ExileFromGrave<1/Card> | 5 | 3 | 2 | 0.04% |
| 1140 | valid:Kithkin | 5 | 3 | 2 | 0.04% |
| 1141 | valid:cmcEQY | 5 | 3 | 2 | 0.04% |
| 1142 | valid:cmcLEY | 5 | 3 | 2 | 0.04% |
| 1143 | count:ExiledWith | 5 | 2 | 3 | 0.04% |
| 1144 | param:Amass.RememberAmass | 5 | 2 | 3 | 0.04% |
| 1145 | param:BecomeMonarch.ValidTgts | 5 | 2 | 3 | 0.04% |
| 1146 | param:ChangeZone.Announce | 5 | 2 | 3 | 0.04% |
| 1147 | param:ChangeZone.ConditionManaSpent | 5 | 2 | 3 | 0.04% |
| 1148 | param:Dig.PrimaryPrompt | 5 | 2 | 3 | 0.04% |
| 1149 | pump-param:KW.Wither | 5 | 2 | 3 | 0.04% |
| 1150 | replacement:Moved.MoveExile | 5 | 2 | 3 | 0.04% |
| 1151 | static-param:Continuous.AddAbility | 5 | 2 | 3 | 0.04% |
| 1152 | static:CantAttackUnless | 5 | 2 | 3 | 0.04% |
| 1153 | static:CantBeCast:param:Phases | 5 | 2 | 3 | 0.04% |
| 1154 | static:mode.CantTarget | 5 | 2 | 3 | 0.04% |
| 1155 | trigger-param:Discarded.TriggerController | 5 | 2 | 3 | 0.04% |
| 1156 | trigger-valid:Creature.faceDown+YouCtrl | 5 | 2 | 3 | 0.04% |
| 1157 | trigger:BecomeMonarch | 5 | 2 | 3 | 0.04% |
| 1158 | trigger:NewGame | 5 | 2 | 3 | 0.04% |
| 1159 | valid:IsNotChosenType | 5 | 2 | 3 | 0.04% |
| 1160 | valid:blockedThisTurn | 5 | 2 | 3 | 0.04% |
| 1161 | api:DayTime | 5 | 1 | 4 | 0.04% |
| 1162 | defined:CopyPermanent.Enchanted | 5 | 1 | 4 | 0.04% |
| 1163 | defined:DealDamage.Targeted | 5 | 1 | 4 | 0.04% |
| 1164 | defined:DealDamage.TriggeredTargetController | 5 | 1 | 4 | 0.04% |
| 1165 | defined:Discard.ParentTarget | 5 | 1 | 4 | 0.04% |
| 1166 | defined:Draw.Player.Other | 5 | 1 | 4 | 0.04% |
| 1167 | expr:Pump.TargetMax | 5 | 1 | 4 | 0.04% |
| 1168 | expr:Repeat.MaxRepeat | 5 | 1 | 4 | 0.04% |
| 1169 | loseControl:UntilTheEndOfYourNextTurn | 5 | 1 | 4 | 0.04% |
| 1170 | mode:Unspecialize | 5 | 1 | 4 | 0.04% |
| 1171 | param:ActivationPhases | 5 | 1 | 4 | 0.04% |
| 1172 | param:ChangeZone.AlternativeDecider | 5 | 1 | 4 | 0.04% |
| 1173 | param:CopyPermanent.TgtZone | 5 | 1 | 4 | 0.04% |
| 1174 | param:DealDamage.TargetingPlayer | 5 | 1 | 4 | 0.04% |
| 1175 | param:Destroy.RememberTargets | 5 | 1 | 4 | 0.04% |
| 1176 | param:ModeCost | 5 | 1 | 4 | 0.04% |
| 1177 | param:Pump.ConditionPlayerTurn | 5 | 1 | 4 | 0.04% |
| 1178 | param:SetState.CheckSVar | 5 | 1 | 4 | 0.04% |
| 1179 | param:TapAll.RememberTapped | 5 | 1 | 4 | 0.04% |
| 1180 | param:TargetsWithSharedCardType | 5 | 1 | 4 | 0.04% |
| 1181 | param:Token.ConditionDefined | 5 | 1 | 4 | 0.04% |
| 1182 | prompt:after-dealdamage | 5 | 1 | 4 | 0.04% |
| 1183 | repeat:Discard.RememberDiscarded | 5 | 1 | 4 | 0.04% |
| 1184 | replacement:Moved.AddExtraCounter | 5 | 1 | 4 | 0.04% |
| 1185 | seek:player | 5 | 1 | 4 | 0.04% |
| 1186 | static-param:Continuous.AddAbility.PutCounter | 5 | 1 | 4 | 0.04% |
| 1187 | static-param:Continuous.AddColor | 5 | 1 | 4 | 0.04% |
| 1188 | static:AlternativeCost:param:StackDescription | 5 | 1 | 4 | 0.04% |
| 1189 | static:MayPlay:mayplay:param.MayPlayWithFlash | 5 | 1 | 4 | 0.04% |
| 1190 | static:RaiseCost:activator:Player | 5 | 1 | 4 | 0.04% |
| 1191 | valid:TopGraveyardCreature | 5 | 1 | 4 | 0.04% |
| 1192 | zone:ChangeZone.Origin.Battlefield,Graveyard | 5 | 1 | 4 | 0.04% |
| 1193 | api:BlankLine | 5 | 0 | 5 | 0.04% |
| 1194 | api:DrainMana | 5 | 0 | 5 | 0.04% |
| 1195 | branch:after-changezone | 5 | 0 | 5 | 0.04% |
| 1196 | defined:ChangeTargets.Targeted | 5 | 0 | 5 | 0.04% |
| 1197 | defined:Clone.Remembered | 5 | 0 | 5 | 0.04% |
| 1198 | defined:Destroy.Remembered-without-producer | 5 | 0 | 5 | 0.04% |
| 1199 | defined:Dig.TriggeredPlayer | 5 | 0 | 5 | 0.04% |
| 1200 | defined:DigUntil.TriggeredTarget | 5 | 0 | 5 | 0.04% |
| 1201 | defined:GenericChoice.TriggeredPlayer | 5 | 0 | 5 | 0.04% |
| 1202 | defined:Pump.Remembered.withoutSuspend | 5 | 0 | 5 | 0.04% |
| 1203 | defined:SacrificeAll.ChosenCard | 5 | 0 | 5 | 0.04% |
| 1204 | delayed:RememberObjects.ImprintedLKI | 5 | 0 | 5 | 0.04% |
| 1205 | delayed:mode.ChangesController | 5 | 0 | 5 | 0.04% |
| 1206 | duration:UntilHostLeavesPlay | 5 | 0 | 5 | 0.04% |
| 1207 | expr:MakeCard.Amount | 5 | 0 | 5 | 0.04% |
| 1208 | expr:MoveCounter.CounterNum | 5 | 0 | 5 | 0.04% |
| 1209 | expr:Untap.TargetMin | 5 | 0 | 5 | 0.04% |
| 1210 | grants:Triggers.zone:Exile | 5 | 0 | 5 | 0.04% |
| 1211 | keyword:Bands with other:Creature.Legendary:legendary creatures | 5 | 0 | 5 | 0.04% |
| 1212 | keyword:Landwalk:Forest | 5 | 0 | 5 | 0.04% |
| 1213 | keyword:Protection | 5 | 0 | 5 | 0.04% |
| 1214 | keyword:Protection:Card.ChosenColor:chosenColor:Card.CardUID_HostCardUID | 5 | 0 | 5 | 0.04% |
| 1215 | mana-cost:SubCounter<1/DEPLETION> | 5 | 0 | 5 | 0.04% |
| 1216 | param:ChangeTargets.DefinedMagnet | 5 | 0 | 5 | 0.04% |
| 1217 | param:ChangeTargets.TargetRestriction | 5 | 0 | 5 | 0.04% |
| 1218 | param:ChangeZone.AnyNumber | 5 | 0 | 5 | 0.04% |
| 1219 | param:ChangeZone.AttachedToPlayer | 5 | 0 | 5 | 0.04% |
| 1220 | param:ChangeZone.FaceDownSetType | 5 | 0 | 5 | 0.04% |
| 1221 | param:ChangeZone.Optional | 5 | 0 | 5 | 0.04% |
| 1222 | param:ChangeZone.WithTotalCMC | 5 | 0 | 5 | 0.04% |
| 1223 | param:Clone.NonLegendary | 5 | 0 | 5 | 0.04% |
| 1224 | param:Clone.TgtZone | 5 | 0 | 5 | 0.04% |
| 1225 | param:CopyPermanent.AddSVars | 5 | 0 | 5 | 0.04% |
| 1226 | param:CopyPermanent.AddTriggers | 5 | 0 | 5 | 0.04% |
| 1227 | param:DamageAll.ConditionCheckSVar | 5 | 0 | 5 | 0.04% |
| 1228 | param:DealDamage.ActivationFirstCombat | 5 | 0 | 5 | 0.04% |
| 1229 | param:DelayedTrigger.ValidOriginalController | 5 | 0 | 5 | 0.04% |
| 1230 | param:Destroy.ModeCost | 5 | 0 | 5 | 0.04% |
| 1231 | param:Dig.OptionalAbilityPrompt | 5 | 0 | 5 | 0.04% |
| 1232 | param:Draw.PlayerTurn | 5 | 0 | 5 | 0.04% |
| 1233 | param:Draw.Reveal | 5 | 0 | 5 | 0.04% |
| 1234 | param:Effect.ActivationFirstCombat | 5 | 0 | 5 | 0.04% |
| 1235 | param:Effect.CheckSVar | 5 | 0 | 5 | 0.04% |
| 1236 | param:Effect.ForgetOnPhasedIn | 5 | 0 | 5 | 0.04% |
| 1237 | param:Effect.ImprintOnHost | 5 | 0 | 5 | 0.04% |
| 1238 | param:Effect.RememberObjects.RememberedLKI | 5 | 0 | 5 | 0.04% |
| 1239 | param:FlipCoin.FlipUntilYouLose | 5 | 0 | 5 | 0.04% |
| 1240 | param:FlipCoin.TgtPrompt | 5 | 0 | 5 | 0.04% |
| 1241 | param:GainLife.ActivationPhases | 5 | 0 | 5 | 0.04% |
| 1242 | param:GainLife.PlayerTurn | 5 | 0 | 5 | 0.04% |
| 1243 | param:MakeCard.Names | 5 | 0 | 5 | 0.04% |
| 1244 | param:MakeCard.TgtZone | 5 | 0 | 5 | 0.04% |
| 1245 | param:Phases.PhaseInOrOut | 5 | 0 | 5 | 0.04% |
| 1246 | param:Play.ImprintPlayed | 5 | 0 | 5 | 0.04% |
| 1247 | param:PreventDamage.DividedAsYouChoose | 5 | 0 | 5 | 0.04% |
| 1248 | param:PutCounter.Choices-with-subject | 5 | 0 | 5 | 0.04% |
| 1249 | param:PutCounterAll.CounterNum2 | 5 | 0 | 5 | 0.04% |
| 1250 | param:RemoveCounter.ChoiceOptional | 5 | 0 | 5 | 0.04% |
| 1251 | param:Repeat.RepeatCompare | 5 | 0 | 5 | 0.04% |
| 1252 | param:RepeatEach.DefinedCards:Remembered | 5 | 0 | 5 | 0.04% |
| 1253 | param:RepeatEach.Planeswalker | 5 | 0 | 5 | 0.04% |
| 1254 | param:RollDice.ChosenSVar | 5 | 0 | 5 | 0.04% |
| 1255 | param:RollDice.OtherSVar | 5 | 0 | 5 | 0.04% |
| 1256 | param:Seek.ImprintFound | 5 | 0 | 5 | 0.04% |
| 1257 | param:SetState.ChoiceTitle | 5 | 0 | 5 | 0.04% |
| 1258 | param:SetState.Choices | 5 | 0 | 5 | 0.04% |
| 1259 | param:Tap.TargetsForEachPlayer | 5 | 0 | 5 | 0.04% |
| 1260 | param:TwoPiles.ValidCards | 5 | 0 | 5 | 0.04% |
| 1261 | param:Untap.ConditionCompare | 5 | 0 | 5 | 0.04% |
| 1262 | param:Vote.Choices | 5 | 0 | 5 | 0.04% |
| 1263 | param:Vote.Secretly | 5 | 0 | 5 | 0.04% |
| 1264 | pump-param:KW.Protection from black | 5 | 0 | 5 | 0.04% |
| 1265 | repeat:ChangeZone.ChangeNum.expr | 5 | 0 | 5 | 0.04% |
| 1266 | repeat:ChangeZone.ChangeType | 5 | 0 | 5 | 0.04% |
| 1267 | repeat:ChangeZone.Chooser | 5 | 0 | 5 | 0.04% |
| 1268 | repeat:StoreSVar.UnlessPayer | 5 | 0 | 5 | 0.04% |
| 1269 | repeat:Token.RememberTokens | 5 | 0 | 5 | 0.04% |
| 1270 | replacement:Counter | 5 | 0 | 5 | 0.04% |
| 1271 | selector:stickered | 5 | 0 | 5 | 0.04% |
| 1272 | static-param:Continuous.AdjustLandPlays | 5 | 0 | 5 | 0.04% |
| 1273 | static-param:Continuous.CantHaveKeyword | 5 | 0 | 5 | 0.04% |
| 1274 | static-param:Continuous.GainsValidAbilities | 5 | 0 | 5 | 0.04% |
| 1275 | static-param:Continuous.SetName | 5 | 0 | 5 | 0.04% |
| 1276 | static:AlternativeCost:param:Announce | 5 | 0 | 5 | 0.04% |
| 1277 | static:AlternativeCost:valid:cmcEQX | 5 | 0 | 5 | 0.04% |
| 1278 | static:MayPlay:mayplay:zone.Hand,Graveyard,Library,Exile,Command | 5 | 0 | 5 | 0.04% |
| 1279 | static:MayPlay:valid:ExiledWithEffectSource | 5 | 0 | 5 | 0.04% |
| 1280 | static:RaiseCost:cond:Relative | 5 | 0 | 5 | 0.04% |
| 1281 | trigger-param:Attacks.FirstCombat | 5 | 0 | 5 | 0.04% |
| 1282 | trigger-param:Attacks.PresentCompare | 5 | 0 | 5 | 0.04% |
| 1283 | trigger-param:Attacks.PresentZone | 5 | 0 | 5 | 0.04% |
| 1284 | trigger-param:ChangesZone.PresentPlayer | 5 | 0 | 5 | 0.04% |
| 1285 | trigger-param:DamageDone.IsPresent | 5 | 0 | 5 | 0.04% |
| 1286 | trigger-param:DamageDone.OptionalDecider | 5 | 0 | 5 | 0.04% |
| 1287 | trigger-param:Drawn.ForReveal | 5 | 0 | 5 | 0.04% |
| 1288 | trigger-param:Drawn.Static | 5 | 0 | 5 | 0.04% |
| 1289 | trigger-valid:Creature.inZoneBattlefield | 5 | 0 | 5 | 0.04% |
| 1290 | trigger-valid:ValidCard.Card.EffectSource | 5 | 0 | 5 | 0.04% |
| 1291 | trigger-zone:TriggerZones.Exile | 5 | 0 | 5 | 0.04% |
| 1292 | trigger:PlanarDice | 5 | 0 | 5 | 0.04% |
| 1293 | unless:cost:Mandatory PayEnergy<X> | 5 | 0 | 5 | 0.04% |
| 1294 | valid:!attackedThisTurn | 5 | 0 | 5 | 0.04% |
| 1295 | valid:CanEnchantSource | 5 | 0 | 5 | 0.04% |
| 1296 | valid:ChosenModeDragons | 5 | 0 | 5 | 0.04% |
| 1297 | valid:ChosenModeKhans | 5 | 0 | 5 | 0.04% |
| 1298 | valid:blockedByRemembered | 5 | 0 | 5 | 0.04% |
| 1299 | zone:ChangeZone.Origin.All | 5 | 0 | 5 | 0.04% |

## 7. Long Tail: Blocking Rules Affecting 1-4 Faces (4334 rules)

| Rank | Reason | Total Faces | Sole Faces | Multi Faces |
|--:|---|--:|--:|--:|
| 1300 | api:Balance | 4 | 4 | 0 |
| 1301 | defined:Sacrifice.Player.Other | 4 | 4 | 0 |
| 1302 | pump-param:KW.Infect | 4 | 4 | 0 |
| 1303 | pump-param:KW.Landwalk:Mountain | 4 | 4 | 0 |
| 1304 | pump-param:KW.Myriad | 4 | 4 | 0 |
| 1305 | static:CanBlockIfShadow | 4 | 4 | 0 |
| 1306 | static:CantBlock | 4 | 4 | 0 |
| 1307 | trigger-param:DamageDone.TriggerController | 4 | 4 | 0 |
| 1308 | trigger:Unattached | 4 | 4 | 0 |
| 1309 | unless:payer:Opponent | 4 | 4 | 0 |
| 1310 | valid:$DifferentCardNames | 4 | 4 | 0 |
| 1311 | valid:Chimera | 4 | 4 | 0 |
| 1312 | valid:Myr | 4 | 4 | 0 |
| 1313 | valid:dealtDamageThisTurn | 4 | 4 | 0 |
| 1314 | api:UnlockDoor | 4 | 3 | 1 |
| 1315 | defined:DealDamage.TriggeredBlockerController | 4 | 3 | 1 |
| 1316 | defined:Dig.TriggeredDefendingPlayer | 4 | 3 | 1 |
| 1317 | defined:Draw.You & TriggeredTarget | 4 | 3 | 1 |
| 1318 | expr:MultiplyCounter.TargetMax | 4 | 3 | 1 |
| 1319 | param:Charm.Random | 4 | 3 | 1 |
| 1320 | param:Counter.UnlessResolveSubs | 4 | 3 | 1 |
| 1321 | param:Destroy.Activator | 4 | 3 | 1 |
| 1322 | param:Dig.ConditionCheckSVar | 4 | 3 | 1 |
| 1323 | param:Draw.Exhaust | 4 | 3 | 1 |
| 1324 | param:Effect.RememberObjects.TriggeredAttacker | 4 | 3 | 1 |
| 1325 | param:Pump.ReplaceDyingDefined | 4 | 3 | 1 |
| 1326 | param:Regenerate.RegenerationAbility | 4 | 3 | 1 |
| 1327 | param:SetState.ConditionZone | 4 | 3 | 1 |
| 1328 | pump-param:KW.Prevent all combat damage that would be dealt by CARDNAME. | 4 | 3 | 1 |
| 1329 | replacement:Draw.Dig | 4 | 3 | 1 |
| 1330 | static-param:Continuous.AddAbility.CopyPermanent | 4 | 3 | 1 |
| 1331 | static:ActivateAbilityAsIfHaste | 4 | 3 | 1 |
| 1332 | static:AttackRequirement | 4 | 3 | 1 |
| 1333 | token-param:Condition | 4 | 3 | 1 |
| 1334 | trigger-param:Attacks.CheckSVar | 4 | 3 | 1 |
| 1335 | trigger-param:Taps.ValidPlayer | 4 | 3 | 1 |
| 1336 | trigger-valid:Card.Adventure | 4 | 3 | 1 |
| 1337 | trigger:Clashed | 4 | 3 | 1 |
| 1338 | trigger:Countered | 4 | 3 | 1 |
| 1339 | trigger:PayCumulativeUpkeep | 4 | 3 | 1 |
| 1340 | trigger:SearchedLibrary | 4 | 3 | 1 |
| 1341 | valid:!enchanted | 4 | 3 | 1 |
| 1342 | valid:Fungus | 4 | 3 | 1 |
| 1343 | count:PlayerCountPlayers | 4 | 2 | 2 |
| 1344 | defined:CopyPermanent.Exiled | 4 | 2 | 2 |
| 1345 | defined:Draw.ParentTarget | 4 | 2 | 2 |
| 1346 | defined:MultiplyCounter.Valid Creature.YouCtrl | 4 | 2 | 2 |
| 1347 | newController:TargetedPlayer | 4 | 2 | 2 |
| 1348 | newController:TriggeredSourceController | 4 | 2 | 2 |
| 1349 | param:Activation | 4 | 2 | 2 |
| 1350 | param:ChangeZoneAll.StaticEffect | 4 | 2 | 2 |
| 1351 | param:Explore.Num | 4 | 2 | 2 |
| 1352 | param:Fight.ReplaceDyingDefined | 4 | 2 | 2 |
| 1353 | param:Protection.Gains | 4 | 2 | 2 |
| 1354 | param:Pump.ConditionDefined | 4 | 2 | 2 |
| 1355 | param:Pump.Radiance | 4 | 2 | 2 |
| 1356 | param:PumpAll.ConditionManaSpent | 4 | 2 | 2 |
| 1357 | param:PutCounter.CheckSVar | 4 | 2 | 2 |
| 1358 | pump-param:KW.Toxic:1 | 4 | 2 | 2 |
| 1359 | repeat:Attach.Object | 4 | 2 | 2 |
| 1360 | repeat:Token.AttachedTo | 4 | 2 | 2 |
| 1361 | replacement:DamageDone.DmgMe | 4 | 2 | 2 |
| 1362 | static:NoCleanupDamage | 4 | 2 | 2 |
| 1363 | static:RaiseCost:valid:NamedCard | 4 | 2 | 2 |
| 1364 | static:mode.CantChangeLife | 4 | 2 | 2 |
| 1365 | static:mode.CombatDamageToughness | 4 | 2 | 2 |
| 1366 | trigger-param:CounterAddedOnce.ValidPlayer | 4 | 2 | 2 |
| 1367 | trigger-param:Drawn.TriggerZones | 4 | 2 | 2 |
| 1368 | trigger-param:LifeGained.ActivationLimit | 4 | 2 | 2 |
| 1369 | trigger-param:Scry.ActivationLimit | 4 | 2 | 2 |
| 1370 | trigger:BecomesTargetOnce | 4 | 2 | 2 |
| 1371 | trigger:PhaseIn | 4 | 2 | 2 |
| 1372 | unless:cost:Draw<1/You> | 4 | 2 | 2 |
| 1373 | unless:payer:TargetedController | 4 | 2 | 2 |
| 1374 | valid:!IsCommander | 4 | 2 | 2 |
| 1375 | valid:ChosenCardStrict | 4 | 2 | 2 |
| 1376 | valid:CrewedThisTurn | 4 | 2 | 2 |
| 1377 | valid:Ninja | 4 | 2 | 2 |
| 1378 | valid:NoAbilities | 4 | 2 | 2 |
| 1379 | valid:attacking Opponent | 4 | 2 | 2 |
| 1380 | valid:cmcLTY | 4 | 2 | 2 |
| 1381 | valid:powerLTX | 4 | 2 | 2 |
| 1382 | attribute:Plotted | 4 | 1 | 3 |
| 1383 | branch:after-draw | 4 | 1 | 3 |
| 1384 | condition:after-charm | 4 | 1 | 3 |
| 1385 | defined:ChangeZone.TriggeredTargetLKICopy | 4 | 1 | 3 |
| 1386 | defined:DealDamage.EnchantedController | 4 | 1 | 3 |
| 1387 | defined:Mill.TriggeredPlayer | 4 | 1 | 3 |
| 1388 | dig:destination | 4 | 1 | 3 |
| 1389 | expr:Play.Amount | 4 | 1 | 3 |
| 1390 | param:ChangeZone.Condition | 4 | 1 | 3 |
| 1391 | param:Charm.Announce | 4 | 1 | 3 |
| 1392 | param:CopyPermanent.WithCountersType | 4 | 1 | 3 |
| 1393 | param:Counter.ConditionCheckSVar | 4 | 1 | 3 |
| 1394 | param:DealDamage.ConditionDefined | 4 | 1 | 3 |
| 1395 | param:Destroy.TargetingPlayer | 4 | 1 | 3 |
| 1396 | param:Dig.ExileWithCounters | 4 | 1 | 3 |
| 1397 | param:Dig.NoLooking | 4 | 1 | 3 |
| 1398 | param:Draw.Activator | 4 | 1 | 3 |
| 1399 | param:Draw.ConditionSVarCompare | 4 | 1 | 3 |
| 1400 | param:IsPresent | 4 | 1 | 3 |
| 1401 | param:PumpAll.ActivationPhases | 4 | 1 | 3 |
| 1402 | param:PumpAll.Exhaust | 4 | 1 | 3 |
| 1403 | param:PutCounter.Activator | 4 | 1 | 3 |
| 1404 | param:PutCounter.TargetingPlayer | 4 | 1 | 3 |
| 1405 | param:Surveil.ConditionCheckSVar | 4 | 1 | 3 |
| 1406 | repeat:ChangeZone.UnlessPayer | 4 | 1 | 3 |
| 1407 | repeat:LoseLife.ConditionCheckSVar.expr | 4 | 1 | 3 |
| 1408 | replacement:Moved.DBChooseOpp | 4 | 1 | 3 |
| 1409 | replacement:RollDice.PlusRoll | 4 | 1 | 3 |
| 1410 | static:CantBeCast:zone:Command | 4 | 1 | 3 |
| 1411 | static:ReduceCost:valid:!wasCastFromYourHand | 4 | 1 | 3 |
| 1412 | trigger-valid:Creature.IsGoaded | 4 | 1 | 3 |
| 1413 | trigger:DungeonCompleted | 4 | 1 | 3 |
| 1414 | unless:payer:Player.Opponent | 4 | 1 | 3 |
| 1415 | api:ChooseDirection | 4 | 0 | 4 |
| 1416 | api:GainOwnership | 4 | 0 | 4 |
| 1417 | condition:EnduringStory | 4 | 0 | 4 |
| 1418 | count:Intensity | 4 | 0 | 4 |
| 1419 | counter:MoveCounter.type | 4 | 0 | 4 |
| 1420 | defined:Animate.Remembered-without-producer | 4 | 0 | 4 |
| 1421 | defined:ChangeZone.CorrectedSelf | 4 | 0 | 4 |
| 1422 | defined:ChooseCard.TargetedController | 4 | 0 | 4 |
| 1423 | defined:CopySpellAbility.Parent | 4 | 0 | 4 |
| 1424 | defined:DamageAll.Targeted | 4 | 0 | 4 |
| 1425 | defined:DealDamage.ChosenPlayer | 4 | 0 | 4 |
| 1426 | defined:Fight.Remembered-without-producer | 4 | 0 | 4 |
| 1427 | defined:Phases.Remembered-without-producer | 4 | 0 | 4 |
| 1428 | defined:Pump.TriggeredAttackers | 4 | 0 | 4 |
| 1429 | defined:PutCounter.Remembered-without-producer | 4 | 0 | 4 |
| 1430 | defined:PutCounter.Targeted-without-target | 4 | 0 | 4 |
| 1431 | defined:SetState.TriggeredCard | 4 | 0 | 4 |
| 1432 | defined:TriggeredAttackerLKICopy | 4 | 0 | 4 |
| 1433 | duration:host-leaves-play | 4 | 0 | 4 |
| 1434 | grants:sVars | 4 | 0 | 4 |
| 1435 | keyword:Banding | 4 | 0 | 4 |
| 1436 | keyword:Debuff.Indestructible | 4 | 0 | 4 |
| 1437 | keyword:Enchant:Creature.IsRemembered:creature put onto the battlefield with CARDNAME | 4 | 0 | 4 |
| 1438 | keyword:Flanking | 4 | 0 | 4 |
| 1439 | keyword:Landwalk:Island | 4 | 0 | 4 |
| 1440 | keyword:Landwalk:Mountain | 4 | 0 | 4 |
| 1441 | newController:ChosenPlayer | 4 | 0 | 4 |
| 1442 | param:ChangeZone.Defined | 4 | 0 | 4 |
| 1443 | param:ChangeZone.FaceDownPower | 4 | 0 | 4 |
| 1444 | param:ChangeZone.FaceDownToughness | 4 | 0 | 4 |
| 1445 | param:CheckSVar | 4 | 0 | 4 |
| 1446 | param:ChooseCard.Secretly | 4 | 0 | 4 |
| 1447 | param:Clone.ChoiceZone | 4 | 0 | 4 |
| 1448 | param:Clone.TargetUnique | 4 | 0 | 4 |
| 1449 | param:CopyPermanent.AttachedTo | 4 | 0 | 4 |
| 1450 | param:CopyPermanent.ChoiceTitle | 4 | 0 | 4 |
| 1451 | param:CopyPermanent.RandomCopied | 4 | 0 | 4 |
| 1452 | param:CopyPermanent.RandomNum | 4 | 0 | 4 |
| 1453 | param:CopyPermanent.RemoveSubTypes | 4 | 0 | 4 |
| 1454 | param:CopyPermanent.ValidSupportedCopy | 4 | 0 | 4 |
| 1455 | param:Counter.RememberForCounter | 4 | 0 | 4 |
| 1456 | param:DamageAll.RememberDamaged | 4 | 0 | 4 |
| 1457 | param:DealDamage.Announce | 4 | 0 | 4 |
| 1458 | param:DealDamage.ReplaceDyingDefined | 4 | 0 | 4 |
| 1459 | param:DelayedTrigger.RememberNumber | 4 | 0 | 4 |
| 1460 | param:Destroy.ActivationFirstCombat | 4 | 0 | 4 |
| 1461 | param:Destroy.CheckSVar | 4 | 0 | 4 |
| 1462 | param:DigUntil.OptionalFoundMove | 4 | 0 | 4 |
| 1463 | param:Draw.ActivationPhases | 4 | 0 | 4 |
| 1464 | param:Effect.Activator | 4 | 0 | 4 |
| 1465 | param:Effect.Defined | 4 | 0 | 4 |
| 1466 | param:Effect.OpponentTurn | 4 | 0 | 4 |
| 1467 | param:GainControl.AddKWs | 4 | 0 | 4 |
| 1468 | param:GainLife.ConditionPresent | 4 | 0 | 4 |
| 1469 | param:LeaveBattlefield | 4 | 0 | 4 |
| 1470 | param:MakeCard.ImprintMade | 4 | 0 | 4 |
| 1471 | param:Mill.Imprint | 4 | 0 | 4 |
| 1472 | param:Phases.WontPhaseInNormal | 4 | 0 | 4 |
| 1473 | param:Play.ConditionCheckSVar | 4 | 0 | 4 |
| 1474 | param:Play.ConditionZone | 4 | 0 | 4 |
| 1475 | param:Play.ForgetRemembered | 4 | 0 | 4 |
| 1476 | param:Play.ValidZone | 4 | 0 | 4 |
| 1477 | param:Play.WithTotalCMC | 4 | 0 | 4 |
| 1478 | param:Pump.CheckSVar | 4 | 0 | 4 |
| 1479 | param:Pump.ModeCost | 4 | 0 | 4 |
| 1480 | param:PumpAll.SharedKeywordsZone | 4 | 0 | 4 |
| 1481 | param:PumpAll.SharedRestrictions | 4 | 0 | 4 |
| 1482 | param:PutCounter.Chooser | 4 | 0 | 4 |
| 1483 | param:PutCounter.MaxFromEffect | 4 | 0 | 4 |
| 1484 | param:PutCounter.RememberTargets | 4 | 0 | 4 |
| 1485 | param:PutCounter.TargetsForEachPlayer | 4 | 0 | 4 |
| 1486 | param:PutCounter.UpTo | 4 | 0 | 4 |
| 1487 | param:RememberExchanged | 4 | 0 | 4 |
| 1488 | param:RemoveCardTypes | 4 | 0 | 4 |
| 1489 | param:RemoveCounter.TgtZone | 4 | 0 | 4 |
| 1490 | param:RepeatEach.ClearRememberedBeforeLoop | 4 | 0 | 4 |
| 1491 | param:RepeatEach.DefinedCards:ChosenCard | 4 | 0 | 4 |
| 1492 | param:RepeatEach.RepeatTargeted | 4 | 0 | 4 |
| 1493 | param:RepeatEach.RepeatTypesFrom | 4 | 0 | 4 |
| 1494 | param:SVarCompare | 4 | 0 | 4 |
| 1495 | param:Sacrifice.SacEachValid | 4 | 0 | 4 |
| 1496 | param:SetState.IsPresent | 4 | 0 | 4 |
| 1497 | param:SetState.SVarCompare | 4 | 0 | 4 |
| 1498 | param:Tap.ConditionCompare | 4 | 0 | 4 |
| 1499 | param:TapAll.Defined | 4 | 0 | 4 |
| 1500 | param:TargetOnly.TargetsForEachPlayer | 4 | 0 | 4 |
| 1501 | pump-param:KW.Double team | 4 | 0 | 4 |
| 1502 | repeat:ChangeZoneAll.ChangeType | 4 | 0 | 4 |
| 1503 | repeat:ChangeZoneAll.RememberChanged | 4 | 0 | 4 |
| 1504 | repeat:ChooseCard.ControlledByPlayer | 4 | 0 | 4 |
| 1505 | repeat:TwoPiles.ValidCards | 4 | 0 | 4 |
| 1506 | repeat:Untap.Defined | 4 | 0 | 4 |
| 1507 | repeat:Untap.ShowCurrentCard | 4 | 0 | 4 |
| 1508 | repeat:Untap.UnlessPayer | 4 | 0 | 4 |
| 1509 | replacement:DamageDone.GainLifeInstead | 4 | 0 | 4 |
| 1510 | replacement:GameWin | 4 | 0 | 4 |
| 1511 | replacement:Moved.ReplaceExile | 4 | 0 | 4 |
| 1512 | shape:targetAndDefined | 4 | 0 | 4 |
| 1513 | static-param:Continuous.RemoveArtifactTypes | 4 | 0 | 4 |
| 1514 | static:BlockRestrict | 4 | 0 | 4 |
| 1515 | static:MayLookAt:maylookat:effect-zone.Command | 4 | 0 | 4 |
| 1516 | static:MayPlay:effect-library | 4 | 0 | 4 |
| 1517 | static:MayPlay:mayplay:zone.Hand,Graveyard,Exile,Library,Command | 4 | 0 | 4 |
| 1518 | token-param:SVarCompare | 4 | 0 | 4 |
| 1519 | trigger-param:AbilityCast.ActivationLimit | 4 | 0 | 4 |
| 1520 | trigger-param:Attacks.FirstAttack | 4 | 0 | 4 |
| 1521 | trigger-param:BecomesTarget.ActivationLimit | 4 | 0 | 4 |
| 1522 | trigger-param:ChangesZone.ExcludedDestinations | 4 | 0 | 4 |
| 1523 | trigger-param:ChangesZone.OneOff | 4 | 0 | 4 |
| 1524 | trigger-param:ChangesZoneAll.ValidCause | 4 | 0 | 4 |
| 1525 | trigger-param:CounterAdded.ActivationLimit | 4 | 0 | 4 |
| 1526 | trigger-param:LandPlayed.ValidSA | 4 | 0 | 4 |
| 1527 | trigger-param:Phase.RememberNumber | 4 | 0 | 4 |
| 1528 | trigger-param:Sacrificed.Destination | 4 | 0 | 4 |
| 1529 | trigger-param:Sacrificed.Origin | 4 | 0 | 4 |
| 1530 | trigger-param:SpellCast.PresentZone | 4 | 0 | 4 |
| 1531 | trigger-param:TapsForMana.TriggerZones | 4 | 0 | 4 |
| 1532 | trigger-valid:Card.IsImprinted,Card.IsRemembered | 4 | 0 | 4 |
| 1533 | trigger-valid:Card.Self+wasCast | 4 | 0 | 4 |
| 1534 | trigger-valid:ValidCards.(none) | 4 | 0 | 4 |
| 1535 | trigger-valid:ValidTarget.You,Permanent.YouCtrl+inZoneBattlefield | 4 | 0 | 4 |
| 1536 | valid:!blocking | 4 | 0 | 4 |
| 1537 | valid:$DifferentCardManaCost | 4 | 0 | 4 |
| 1538 | valid:Clone.Choices | 4 | 0 | 4 |
| 1539 | valid:ControlledBy ParentTarget | 4 | 0 | 4 |
| 1540 | valid:IsTriggerRemembered | 4 | 0 | 4 |
| 1541 | valid:cmcChosenEvenOdd | 4 | 0 | 4 |
| 1542 | valid:wasCastFromExile | 4 | 0 | 4 |
| 1543 | zone:ChangeZone.Origin.Library,Graveyard | 4 | 0 | 4 |
| 1544 | amount:UrzaAmount | 3 | 3 | 0 |
| 1545 | api:BidLife | 3 | 3 | 0 |
| 1546 | api:ExchangeLifeVariant | 3 | 3 | 0 |
| 1547 | api:LookAt | 3 | 3 | 0 |
| 1548 | defined:Poison.TriggeredDefendingPlayer | 3 | 3 | 0 |
| 1549 | mana-cost:Discard<1/Card> | 3 | 3 | 0 |
| 1550 | mana-cost:Exile<1/CARDNAME> | 3 | 3 | 0 |
| 1551 | mana-cost:PayEnergy<1> | 3 | 3 | 0 |
| 1552 | mana-cost:SubCounter<1/P1P1> | 3 | 3 | 0 |
| 1553 | param:ChangeZone.Activator | 3 | 3 | 0 |
| 1554 | param:DamageAll.Activator | 3 | 3 | 0 |
| 1555 | param:DealDamage.Activation | 3 | 3 | 0 |
| 1556 | param:ManifestDread.DefinedPlayer | 3 | 3 | 0 |
| 1557 | param:Shuffle.ValidTgts | 3 | 3 | 0 |
| 1558 | produced:Combo AnyDifferent | 3 | 3 | 0 |
| 1559 | prompt:after-destroy | 3 | 3 | 0 |
| 1560 | replacement:CreateToken.DBCopy | 3 | 3 | 0 |
| 1561 | replacement:DamageDone.DmgEnchanted | 3 | 3 | 0 |
| 1562 | replacement:DamageDone.DmgMinus1 | 3 | 3 | 0 |
| 1563 | replacement:GainLife.RLoseLife | 3 | 3 | 0 |
| 1564 | replacement:Moved.PayLife | 3 | 3 | 0 |
| 1565 | replacement:TurnFaceUp.AddCounters | 3 | 3 | 0 |
| 1566 | static:AlternativeCost:cost:ExileFromGrave | 3 | 3 | 0 |
| 1567 | static:ManaRestriction | 3 | 3 | 0 |
| 1568 | static:RaiseCost:validTarget:inZoneBattlefield | 3 | 3 | 0 |
| 1569 | static:ReduceCost:amount:AffectedX | 3 | 3 | 0 |
| 1570 | static:ReduceCost:validSpell:Spell.Bargain | 3 | 3 | 0 |
| 1571 | static:ReduceCost:validTarget:Spell | 3 | 3 | 0 |
| 1572 | static:mode.CantCrew | 3 | 3 | 0 |
| 1573 | token-param:Boast | 3 | 3 | 0 |
| 1574 | trigger-param:ChangesZone.ManaSpent | 3 | 3 | 0 |
| 1575 | trigger-param:ChangesZone.Metalcraft | 3 | 3 | 0 |
| 1576 | trigger-valid:Creature.AdventureCard | 3 | 3 | 0 |
| 1577 | trigger:Enlisted | 3 | 3 | 0 |
| 1578 | trigger:ExcessDamage | 3 | 3 | 0 |
| 1579 | trigger:Exiled | 3 | 3 | 0 |
| 1580 | trigger:TokenCreated | 3 | 3 | 0 |
| 1581 | trigger:Vote | 3 | 3 | 0 |
| 1582 | unless:cost:PayEnergy<2> | 3 | 3 | 0 |
| 1583 | unless:payer:TargetedOrController | 3 | 3 | 0 |
| 1584 | unless:payer:TriggeredTargetController | 3 | 3 | 0 |
| 1585 | valid:sharesCreatureTypeWith Sacrificed | 3 | 3 | 0 |
| 1586 | attribute:Saddled | 3 | 2 | 1 |
| 1587 | count:TotalOppPoisonCounters | 3 | 2 | 1 |
| 1588 | count:YourCountersExperience | 3 | 2 | 1 |
| 1589 | defined:ChangeZone.ValidGraveyard Creature.YouOwn+ThisTurnEnteredFrom_Battlefield | 3 | 2 | 1 |
| 1590 | defined:DealDamage.Enchanted | 3 | 2 | 1 |
| 1591 | defined:DealDamage.TriggeredCardLKICopy | 3 | 2 | 1 |
| 1592 | defined:Mill.Targeted | 3 | 2 | 1 |
| 1593 | defined:Poison.TriggeredCardController | 3 | 2 | 1 |
| 1594 | defined:PutCounter.TriggeredSources | 3 | 2 | 1 |
| 1595 | mana-cost:ExileFromGrave<1/Card> | 3 | 2 | 1 |
| 1596 | param:ChangeZone.Boast | 3 | 2 | 1 |
| 1597 | param:ChangeZone.GameActivationLimit | 3 | 2 | 1 |
| 1598 | param:ChangeZone.LockInText | 3 | 2 | 1 |
| 1599 | param:ChangeZone.NonBasicSpell | 3 | 2 | 1 |
| 1600 | param:ChangeZone.SameNameAsEach | 3 | 2 | 1 |
| 1601 | param:DealDamage.Condition | 3 | 2 | 1 |
| 1602 | param:DealDamage.Radiance | 3 | 2 | 1 |
| 1603 | param:DealDamage.TargetsForEachPlayer | 3 | 2 | 1 |
| 1604 | param:Destroy.Condition | 3 | 2 | 1 |
| 1605 | param:Destroy.ConditionCheckSVar | 3 | 2 | 1 |
| 1606 | param:Dig.WithTotalCMC | 3 | 2 | 1 |
| 1607 | param:GenericChoice.Secretly | 3 | 2 | 1 |
| 1608 | param:Pump.CanBlockAny | 3 | 2 | 1 |
| 1609 | param:PutCounter.GameActivationLimit | 3 | 2 | 1 |
| 1610 | param:Sacrifice.ConditionNotPresent | 3 | 2 | 1 |
| 1611 | param:Sacrifice.Destroy | 3 | 2 | 1 |
| 1612 | pump-param:KW.CARDNAME can't block. | 3 | 2 | 1 |
| 1613 | pump-param:KW.Prevent all damage that would be dealt to and dealt by CARDNAME. | 3 | 2 | 1 |
| 1614 | repeat:LoseLife.UnlessPayer | 3 | 2 | 1 |
| 1615 | replacement:DamageDone.DamageReplace | 3 | 2 | 1 |
| 1616 | replacement:Moved.DBReveal | 3 | 2 | 1 |
| 1617 | static:CantBeCast:param:NumLimitEachTurn | 3 | 2 | 1 |
| 1618 | static:IgnoreHexproof | 3 | 2 | 1 |
| 1619 | static:MustTarget | 3 | 2 | 1 |
| 1620 | trigger-mana:produced:Combo Any | 3 | 2 | 1 |
| 1621 | trigger-param:Attacks.Threshold | 3 | 2 | 1 |
| 1622 | trigger-param:CounterAddedOnce.ActivationLimit | 3 | 2 | 1 |
| 1623 | trigger-param:CounterAddedOnce.FirstTime | 3 | 2 | 1 |
| 1624 | trigger-valid:Creature.YouCtrl+ThisTurnEntered | 3 | 2 | 1 |
| 1625 | trigger:ConjureAll | 3 | 2 | 1 |
| 1626 | trigger:CounterAddedAll | 3 | 2 | 1 |
| 1627 | trigger:CounterRemovedOnce | 3 | 2 | 1 |
| 1628 | trigger:Destroyed | 3 | 2 | 1 |
| 1629 | trigger:SeekAll | 3 | 2 | 1 |
| 1630 | unless:cost:Return<1/Land> | 3 | 2 | 1 |
| 1631 | unless:payer:ThisTargetedController | 3 | 2 | 1 |
| 1632 | valid:!HasCounters | 3 | 2 | 1 |
| 1633 | valid:!dealtDamagetoAny | 3 | 2 | 1 |
| 1634 | valid:EnchantedControllerCtrl | 3 | 2 | 1 |
| 1635 | valid:hasXCost | 3 | 2 | 1 |
| 1636 | zone:ChangeZone.Origin.Exile,Command | 3 | 2 | 1 |
| 1637 | zone:Counter.Destination.TopOfLibrary | 3 | 2 | 1 |
| 1638 | condition:after-gaincontrol | 3 | 1 | 2 |
| 1639 | count:Equipped | 3 | 1 | 2 |
| 1640 | defined:ChangeZone.TriggeredSourceLKICopy | 3 | 1 | 2 |
| 1641 | defined:DealDamage.TriggeredSourceLKICopy | 3 | 1 | 2 |
| 1642 | defined:Discard.TargetedOrController | 3 | 1 | 2 |
| 1643 | defined:Draw.TargetedPlayer | 3 | 1 | 2 |
| 1644 | defined:LoseLife.TriggeredCardOwner | 3 | 1 | 2 |
| 1645 | defined:PutCounter.TargetedCard | 3 | 1 | 2 |
| 1646 | defined:Sacrifice.TriggeredSourceController | 3 | 1 | 2 |
| 1647 | keyword:Equip:2 | 3 | 1 | 2 |
| 1648 | mana-cost:AddCounter<2/LOYALTY> | 3 | 1 | 2 |
| 1649 | param:Charm.Chooser | 3 | 1 | 2 |
| 1650 | param:CopySpellAbility.AddTypes | 3 | 1 | 2 |
| 1651 | param:CopySpellAbility.TargetValidTargeting | 3 | 1 | 2 |
| 1652 | param:DealDamage.CheckSVar | 3 | 1 | 2 |
| 1653 | param:DealDamage.TargetsAtRandom | 3 | 1 | 2 |
| 1654 | param:Dig.ConditionPresent | 3 | 1 | 2 |
| 1655 | param:DigUntil.MinTotalCMC | 3 | 1 | 2 |
| 1656 | param:Effect.Condition | 3 | 1 | 2 |
| 1657 | param:Incubate.Times | 3 | 1 | 2 |
| 1658 | param:Investigate.ConditionCheckSVar | 3 | 1 | 2 |
| 1659 | param:Manifest.DefinedPlayer | 3 | 1 | 2 |
| 1660 | param:Name | 3 | 1 | 2 |
| 1661 | param:Pump.ConditionZone | 3 | 1 | 2 |
| 1662 | param:Pump.RandomKeyword | 3 | 1 | 2 |
| 1663 | param:PumpAll.ConditionPresent | 3 | 1 | 2 |
| 1664 | param:PutCounter.IsPresent | 3 | 1 | 2 |
| 1665 | param:PutCounter.TargetsWithDefinedController | 3 | 1 | 2 |
| 1666 | param:PutCounterAll.ConditionPresent | 3 | 1 | 2 |
| 1667 | param:RepeatEach.nested | 3 | 1 | 2 |
| 1668 | param:Scry.Condition | 3 | 1 | 2 |
| 1669 | param:Scry.ConditionPresent | 3 | 1 | 2 |
| 1670 | param:Seek.Exhaust | 3 | 1 | 2 |
| 1671 | param:Seek.Types | 3 | 1 | 2 |
| 1672 | param:UntapAll.ConditionCheckSVar | 3 | 1 | 2 |
| 1673 | prompt:after-changezoneall | 3 | 1 | 2 |
| 1674 | pump-param:KW.Prevent all combat damage that would be dealt to and dealt by CARDNAME. | 3 | 1 | 2 |
| 1675 | pump-param:KW.Skulk | 3 | 1 | 2 |
| 1676 | repeat:CopyPermanent.TokenAttacking | 3 | 1 | 2 |
| 1677 | repeat:DealDamage.Defined | 3 | 1 | 2 |
| 1678 | repeat:Mill.NumCards.expr | 3 | 1 | 2 |
| 1679 | repeat:Pump.Defined | 3 | 1 | 2 |
| 1680 | replacement:DamageDone.DBImmediateTrigger | 3 | 1 | 2 |
| 1681 | replacement:Destroy.DBRegeneration | 3 | 1 | 2 |
| 1682 | replacement:Draw.Prevent | 3 | 1 | 2 |
| 1683 | replacement:Draw.RevealedDraw | 3 | 1 | 2 |
| 1684 | static:CanAttackIfHaste | 3 | 1 | 2 |
| 1685 | static:ReduceCost:cond:zone:Hand | 3 | 1 | 2 |
| 1686 | static:mode.AssignCombatDamageAsUnblocked | 3 | 1 | 2 |
| 1687 | static:mode.ManaConvert | 3 | 1 | 2 |
| 1688 | static:mode.NumLoyaltyAct | 3 | 1 | 2 |
| 1689 | token-param:TokenBlocking | 3 | 1 | 2 |
| 1690 | trigger-mana:param:Produced | 3 | 1 | 2 |
| 1691 | trigger-mana:param:SubAbility | 3 | 1 | 2 |
| 1692 | trigger-mana:produced:Chosen | 3 | 1 | 2 |
| 1693 | trigger-param:ChangesZone.Delirium | 3 | 1 | 2 |
| 1694 | trigger-param:LifeGained.TriggerZones | 3 | 1 | 2 |
| 1695 | trigger-param:LifeLost.FirstTime | 3 | 1 | 2 |
| 1696 | trigger-param:Taps.ActivationLimit | 3 | 1 | 2 |
| 1697 | trigger-valid:Card.wasCastFromExile+!token | 3 | 1 | 2 |
| 1698 | trigger-valid:ValidSource.Spell.OppCtrl | 3 | 1 | 2 |
| 1699 | trigger:AttackerBlockedOnce | 3 | 1 | 2 |
| 1700 | trigger:Connives | 3 | 1 | 2 |
| 1701 | unless:payer:TriggeredTarget | 3 | 1 | 2 |
| 1702 | valid:AttachedTo Land | 3 | 1 | 2 |
| 1703 | valid:ControlledBy Spawner>TriggeredDefendingPlayer | 3 | 1 | 2 |
| 1704 | valid:EnchantedPlayerCtrl | 3 | 1 | 2 |
| 1705 | valid:ThisTurnEnteredFrom_Library | 3 | 1 | 2 |
| 1706 | valid:hasManaAbility | 3 | 1 | 2 |
| 1707 | valid:powerLTY | 3 | 1 | 2 |
| 1708 | valid:sharesCardTypeWith Targeted | 3 | 1 | 2 |
| 1709 | valid:withFirst Strike | 3 | 1 | 2 |
| 1710 | api:Block | 3 | 0 | 3 |
| 1711 | api:ChooseEvenOdd | 3 | 0 | 3 |
| 1712 | api:Subgame | 3 | 0 | 3 |
| 1713 | attach:choices | 3 | 0 | 3 |
| 1714 | choose:type-Land | 3 | 0 | 3 |
| 1715 | choose:type-shape | 3 | 0 | 3 |
| 1716 | condition:FatefulHour | 3 | 0 | 3 |
| 1717 | count:CommittedCrimeThisTurn | 3 | 0 | 3 |
| 1718 | count:CountersAddedThisTurn | 3 | 0 | 3 |
| 1719 | count:Imprinted | 3 | 0 | 3 |
| 1720 | defined:Attach.DelayTriggerRememberedLKI | 3 | 0 | 3 |
| 1721 | defined:ChangeZone.TriggeredSpellAbility | 3 | 0 | 3 |
| 1722 | defined:CopyPermanent.Imprinted.ExiledWithSource | 3 | 0 | 3 |
| 1723 | defined:CopyPermanent.Valid Creature.TargetedPlayerCtrl | 3 | 0 | 3 |
| 1724 | defined:Discard.TargetedOwner | 3 | 0 | 3 |
| 1725 | defined:Draw.RememberedController | 3 | 0 | 3 |
| 1726 | defined:Draw.TriggeredSourceController | 3 | 0 | 3 |
| 1727 | defined:Effect.Targeted | 3 | 0 | 3 |
| 1728 | defined:ExiledWithSource | 3 | 0 | 3 |
| 1729 | defined:GenericChoice.TargetedController | 3 | 0 | 3 |
| 1730 | defined:LoseLife.Player.IsRemembered | 3 | 0 | 3 |
| 1731 | defined:MoveCounter.Source.ParentTarget | 3 | 0 | 3 |
| 1732 | defined:Play.TopOfLibrary | 3 | 0 | 3 |
| 1733 | defined:Pump.Remembered-without-producer | 3 | 0 | 3 |
| 1734 | defined:PutCounter.Self & Targeted-without-target | 3 | 0 | 3 |
| 1735 | defined:Reveal.Targeted | 3 | 0 | 3 |
| 1736 | defined:TriggeredBlockerLKICopy | 3 | 0 | 3 |
| 1737 | defined:TriggeredTargetLKICopy | 3 | 0 | 3 |
| 1738 | delayed:RememberObjects.TriggeredCardLKICopy | 3 | 0 | 3 |
| 1739 | dig:found-destination | 3 | 0 | 3 |
| 1740 | dig:library-position | 3 | 0 | 3 |
| 1741 | expr:TargetMin | 3 | 0 | 3 |
| 1742 | keyword:Crew:2 | 3 | 0 | 3 |
| 1743 | keyword:Equip:1 | 3 | 0 | 3 |
| 1744 | keyword:Landwalk:Swamp | 3 | 0 | 3 |
| 1745 | keyword:Phasing | 3 | 0 | 3 |
| 1746 | keyword:Protection from each color | 3 | 0 | 3 |
| 1747 | keyword:Protection:Creature | 3 | 0 | 3 |
| 1748 | keyword:Ward:PayLife<2> | 3 | 0 | 3 |
| 1749 | mana-amount:4 | 3 | 0 | 3 |
| 1750 | mana-produced:Chosen | 3 | 0 | 3 |
| 1751 | newController:TriggeredTarget | 3 | 0 | 3 |
| 1752 | param:AddColor | 3 | 0 | 3 |
| 1753 | param:Branch.TgtZone | 3 | 0 | 3 |
| 1754 | param:ChangeTargets.ChangeSingleTarget | 3 | 0 | 3 |
| 1755 | param:ChangeTargets.ConditionTargetValidTargeting | 3 | 0 | 3 |
| 1756 | param:ChangeZone.ChangeNum | 3 | 0 | 3 |
| 1757 | param:ChangeZone.Exactly | 3 | 0 | 3 |
| 1758 | param:ChangeZone.LibraryPositionAlternative | 3 | 0 | 3 |
| 1759 | param:ChangeZone.OptionalPrompt | 3 | 0 | 3 |
| 1760 | param:ChangeZone.TargetsWithSameCreatureType | 3 | 0 | 3 |
| 1761 | param:ChangeZoneAll.TargetMin | 3 | 0 | 3 |
| 1762 | param:Choices | 3 | 0 | 3 |
| 1763 | param:ChooseCard.ConditionCheckSVar | 3 | 0 | 3 |
| 1764 | param:ChooseCard.EachBasicType | 3 | 0 | 3 |
| 1765 | param:ChooseCard.RevealTitle | 3 | 0 | 3 |
| 1766 | param:ChoosePlayer.ValidTgts | 3 | 0 | 3 |
| 1767 | param:Chooser | 3 | 0 | 3 |
| 1768 | param:Clash.ValidTgts | 3 | 0 | 3 |
| 1769 | param:CopyPermanent.AddColors | 3 | 0 | 3 |
| 1770 | param:CopyPermanent.ConditionPresent | 3 | 0 | 3 |
| 1771 | param:CopySpellAbility.ChooseOnlyOne | 3 | 0 | 3 |
| 1772 | param:CopySpellAbility.ConditionPresent | 3 | 0 | 3 |
| 1773 | param:CopySpellAbility.SetPower | 3 | 0 | 3 |
| 1774 | param:CopySpellAbility.SetToughness | 3 | 0 | 3 |
| 1775 | param:DealDamage.CardChoices | 3 | 0 | 3 |
| 1776 | param:DealDamage.PlayerChoices | 3 | 0 | 3 |
| 1777 | param:DelayedTrigger.ValidSA | 3 | 0 | 3 |
| 1778 | param:DigUntil.ForgetOtherRemembered | 3 | 0 | 3 |
| 1779 | param:Discard.ActivationPhases | 3 | 0 | 3 |
| 1780 | param:Draw.ConditionZone | 3 | 0 | 3 |
| 1781 | param:Draw.IsPresent | 3 | 0 | 3 |
| 1782 | param:Draw.ModeCost | 3 | 0 | 3 |
| 1783 | param:Draw.Pawprint | 3 | 0 | 3 |
| 1784 | param:Draw.PresentCompare | 3 | 0 | 3 |
| 1785 | param:Draw.PresentZone | 3 | 0 | 3 |
| 1786 | param:Effect.ExileOnMoved.Graveyard,Stack | 3 | 0 | 3 |
| 1787 | param:Effect.Forecast | 3 | 0 | 3 |
| 1788 | param:Effect.PlayerTurn | 3 | 0 | 3 |
| 1789 | param:Effect.RememberObjects.Player.IsRemembered | 3 | 0 | 3 |
| 1790 | param:Effect.RememberObjects.TriggeredPlayer | 3 | 0 | 3 |
| 1791 | param:Effect.RememberObjects.You | 3 | 0 | 3 |
| 1792 | param:Effect.TargetType | 3 | 0 | 3 |
| 1793 | param:FlipCoin.Flipper | 3 | 0 | 3 |
| 1794 | param:FlipCoin.TargetType | 3 | 0 | 3 |
| 1795 | param:FlipCoin.TgtZone | 3 | 0 | 3 |
| 1796 | param:GainLife.ConditionZone | 3 | 0 | 3 |
| 1797 | param:Goad | 3 | 0 | 3 |
| 1798 | param:Goad.TargetsForEachPlayer | 3 | 0 | 3 |
| 1799 | param:ImmediateTrigger.RememberEach | 3 | 0 | 3 |
| 1800 | param:LosesGame.ConditionCheckSVar | 3 | 0 | 3 |
| 1801 | param:MakeCard.SpellbookName | 3 | 0 | 3 |
| 1802 | param:MoveCounter.ValidSource | 3 | 0 | 3 |
| 1803 | param:Phases.RememberAffected | 3 | 0 | 3 |
| 1804 | param:Play.AllowRepeats | 3 | 0 | 3 |
| 1805 | param:PlayerTurn | 3 | 0 | 3 |
| 1806 | param:Pump.ConditionPhases | 3 | 0 | 3 |
| 1807 | param:Pump.GameActivationLimit | 3 | 0 | 3 |
| 1808 | param:Pump.SVarCompare | 3 | 0 | 3 |
| 1809 | param:Pump.SharedKeywordsZone | 3 | 0 | 3 |
| 1810 | param:Pump.SharedRestrictions | 3 | 0 | 3 |
| 1811 | param:PumpAll.CheckSVar | 3 | 0 | 3 |
| 1812 | param:PumpAll.ModeCost | 3 | 0 | 3 |
| 1813 | param:PutCounter.Activation | 3 | 0 | 3 |
| 1814 | param:PutCounter.CounterNumPerDefined | 3 | 0 | 3 |
| 1815 | param:PutCounter.EachExistingCounter | 3 | 0 | 3 |
| 1816 | param:PutCounterAll.Placer | 3 | 0 | 3 |
| 1817 | param:RememberObjects | 3 | 0 | 3 |
| 1818 | param:RemoveCounter.ActivationPhases | 3 | 0 | 3 |
| 1819 | param:RemoveCounter.Activator | 3 | 0 | 3 |
| 1820 | param:RepeatEach.AmountFromVotes | 3 | 0 | 3 |
| 1821 | param:RepeatEach.ConditionCheckSVar | 3 | 0 | 3 |
| 1822 | param:RepeatEach.RepeatPlayers:Targeted | 3 | 0 | 3 |
| 1823 | param:RepeatEach.Zone:Library | 3 | 0 | 3 |
| 1824 | param:RevealHand.RememberTargets | 3 | 0 | 3 |
| 1825 | param:RollDice.EvenOddResults | 3 | 0 | 3 |
| 1826 | param:Sacrifice.Mode | 3 | 0 | 3 |
| 1827 | param:SetState.ConditionPresent | 3 | 0 | 3 |
| 1828 | param:TargetOnly.ActivationPhases | 3 | 0 | 3 |
| 1829 | param:TargetOnly.TargetsWithDefinedController | 3 | 0 | 3 |
| 1830 | param:TargetingPlayer | 3 | 0 | 3 |
| 1831 | param:TwoPiles.DefinedPiles | 3 | 0 | 3 |
| 1832 | param:TwoPiles.Separator | 3 | 0 | 3 |
| 1833 | param:TwoPiles.ValidTgts | 3 | 0 | 3 |
| 1834 | param:UntapAll.Defined | 3 | 0 | 3 |
| 1835 | param:UntapAll.ValidTgts | 3 | 0 | 3 |
| 1836 | param:Vote.VoteCard | 3 | 0 | 3 |
| 1837 | prompt:after-makecard | 3 | 0 | 3 |
| 1838 | pump-param:KW.Hexproof:ChosenColor | 3 | 0 | 3 |
| 1839 | pump-param:KW.Protection from blue | 3 | 0 | 3 |
| 1840 | pump-param:KW.Protection from green | 3 | 0 | 3 |
| 1841 | pump-param:KW.Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName | 3 | 0 | 3 |
| 1842 | repeat:Bookkeeping.RememberObjects | 3 | 0 | 3 |
| 1843 | repeat:ChangeZone.ForgetChanged | 3 | 0 | 3 |
| 1844 | repeat:ChangeZone.RememberChanged | 3 | 0 | 3 |
| 1845 | repeat:CopyPermanent.Controller | 3 | 0 | 3 |
| 1846 | repeat:Destroy.Defined | 3 | 0 | 3 |
| 1847 | repeat:Effect.EffectOwner | 3 | 0 | 3 |
| 1848 | repeat:Effect.StaticAbilities.expr | 3 | 0 | 3 |
| 1849 | repeat:PeekAndReveal.RememberRevealed | 3 | 0 | 3 |
| 1850 | repeat:TwoPiles.Separator | 3 | 0 | 3 |
| 1851 | replacement:AddCounter.DoubleCounters | 3 | 0 | 3 |
| 1852 | replacement:DamageDone | 3 | 0 | 3 |
| 1853 | replacement:DamageDone.GainLifeYou | 3 | 0 | 3 |
| 1854 | replacement:DamageDone.MirrorStrikeDmg | 3 | 0 | 3 |
| 1855 | replacement:DamageDone.PreventDmg | 3 | 0 | 3 |
| 1856 | static-param:Continuous.AddAbility.ChangeZone | 3 | 0 | 3 |
| 1857 | static-param:Continuous.AdditionalOptionalVote | 3 | 0 | 3 |
| 1858 | static-param:Continuous.GainsAbilitiesOfDefined | 3 | 0 | 3 |
| 1859 | static-param:Continuous.SetMaxHandSize | 3 | 0 | 3 |
| 1860 | static:Activations | 3 | 0 | 3 |
| 1861 | static:CantBeCast:param:OnlySorcerySpeed | 3 | 0 | 3 |
| 1862 | static:CantBeCopied | 3 | 0 | 3 |
| 1863 | static:CantPayLife | 3 | 0 | 3 |
| 1864 | static:MayPlay:mayplay:look-at-private | 3 | 0 | 3 |
| 1865 | static:MayPlay:mayplay:param.MayPlayText | 3 | 0 | 3 |
| 1866 | static:MayPlay:mayplay:zone.Exile,Stack | 3 | 0 | 3 |
| 1867 | static:MayPlay:mayplay:zone.Graveyard,Exile | 3 | 0 | 3 |
| 1868 | static:MayPlay:mayplay:zone.Sideboard | 3 | 0 | 3 |
| 1869 | static:MayPlay:valid:Permanent | 3 | 0 | 3 |
| 1870 | static:MayPlay:valid:RememberedPlayerOwn | 3 | 0 | 3 |
| 1871 | static:MayPlay:valid:ThisTurnEntered | 3 | 0 | 3 |
| 1872 | static:NumLoyaltyAct | 3 | 0 | 3 |
| 1873 | targets:UntapAll | 3 | 0 | 3 |
| 1874 | targettype:Spell.numTargets EQ1 | 3 | 0 | 3 |
| 1875 | token-owner:TargetedAndYou | 3 | 0 | 3 |
| 1876 | token-param:ActivationPhases | 3 | 0 | 3 |
| 1877 | token-param:ModeCost | 3 | 0 | 3 |
| 1878 | token-param:PresentCompare | 3 | 0 | 3 |
| 1879 | token-param:TargetUnique | 3 | 0 | 3 |
| 1880 | trigger-mana:param:TriggerZones | 3 | 0 | 3 |
| 1881 | trigger-param:AbilityTriggered.ValidMode | 3 | 0 | 3 |
| 1882 | trigger-param:AbilityTriggered.ValidSpellAbility | 3 | 0 | 3 |
| 1883 | trigger-param:Attacks.CheckDefinedPlayer | 3 | 0 | 3 |
| 1884 | trigger-param:ChangesZone.IsPresent2 | 3 | 0 | 3 |
| 1885 | trigger-param:ChangesZoneAll.CheckSVar | 3 | 0 | 3 |
| 1886 | trigger-param:ChangesZoneAll.ResolvedLimit | 3 | 0 | 3 |
| 1887 | trigger-param:CounterAddedOnce.ResolvedLimit | 3 | 0 | 3 |
| 1888 | trigger-param:DamageDone.CheckSVar | 3 | 0 | 3 |
| 1889 | trigger-param:DamageDoneOnce.IsPresent | 3 | 0 | 3 |
| 1890 | trigger-param:DamageDoneOnce.PresentZone | 3 | 0 | 3 |
| 1891 | trigger-param:Drawn.ValidPlayer | 3 | 0 | 3 |
| 1892 | trigger-param:Phase.GameActivationLimit | 3 | 0 | 3 |
| 1893 | trigger-valid:Card.ExiledWithSourceLKI | 3 | 0 | 3 |
| 1894 | trigger-valid:Card.Self+HasCounters | 3 | 0 | 3 |
| 1895 | trigger-valid:Card.wasCastFromTheirHand | 3 | 0 | 3 |
| 1896 | trigger-valid:Player.EnchantedBy | 3 | 0 | 3 |
| 1897 | trigger-zone:TriggerZones.Battlefield,Exile | 3 | 0 | 3 |
| 1898 | trigger-zone:TriggerZones.Stack | 3 | 0 | 3 |
| 1899 | trigger:MilledAll | 3 | 0 | 3 |
| 1900 | type:AllNonBasicLandType | 3 | 0 | 3 |
| 1901 | unless:cost:X:count:ChosenNumber | 3 | 0 | 3 |
| 1902 | unless:cost:Y:count:ChosenNumber | 3 | 0 | 3 |
| 1903 | unless:payer:TriggeredSourceController | 3 | 0 | 3 |
| 1904 | valid:!targetedBy | 3 | 0 | 3 |
| 1905 | valid:AdventureCard | 3 | 0 | 3 |
| 1906 | valid:ChoosePlayer.Player.Other | 3 | 0 | 3 |
| 1907 | valid:ControlledBy TargetedPlayer | 3 | 0 | 3 |
| 1908 | valid:DefendingPlayerCtrl | 3 | 0 | 3 |
| 1909 | valid:SaddledThisTurn | 3 | 0 | 3 |
| 1910 | valid:TargetedPlayerOwn | 3 | 0 | 3 |
| 1911 | valid:TopLibrary | 3 | 0 | 3 |
| 1912 | valid:TriggeredCards | 3 | 0 | 3 |
| 1913 | valid:basePowerEQ1 | 3 | 0 | 3 |
| 1914 | valid:inZoneGraveyard | 3 | 0 | 3 |
| 1915 | valid:inZoneHand | 3 | 0 | 3 |
| 1916 | valid:sharesNameWith Remembered | 3 | 0 | 3 |
| 1917 | api:SwitchBlock | 2 | 2 | 0 |
| 1918 | attach:chooser | 2 | 2 | 0 |
| 1919 | count:TotalCommanderCastFromCommandZone | 2 | 2 | 0 |
| 1920 | count:ValidAll | 2 | 2 | 0 |
| 1921 | defined:Explore.TriggeredCardLKICopy | 2 | 2 | 0 |
| 1922 | defined:GainLife.TargetedOwner | 2 | 2 | 0 |
| 1923 | defined:LoseLife.OppNonRememberedController | 2 | 2 | 0 |
| 1924 | defined:LoseLife.Player.Other | 2 | 2 | 0 |
| 1925 | defined:PutCounter.Convoked | 2 | 2 | 0 |
| 1926 | defined:PutCounter.TriggeredBlockerLKICopy | 2 | 2 | 0 |
| 1927 | expr:Destroy.TargetMax | 2 | 2 | 0 |
| 1928 | expr:Dig.ChangeNum | 2 | 2 | 0 |
| 1929 | mana-cost:Discard<0/Hand> | 2 | 2 | 0 |
| 1930 | mana-cost:ExileFromHand<1/CARDNAME> | 2 | 2 | 0 |
| 1931 | mana-cost:Sac<1/Creature.Other> | 2 | 2 | 0 |
| 1932 | mana-cost:Sac<1/Forest> | 2 | 2 | 0 |
| 1933 | mana-cost:SubCounter<1/BOOK> | 2 | 2 | 0 |
| 1934 | mana-cost:SubCounter<1/M1M1> | 2 | 2 | 0 |
| 1935 | param:ChangeZone.AlternateCost | 2 | 2 | 0 |
| 1936 | param:ChangeZone.AnnounceType | 2 | 2 | 0 |
| 1937 | param:ChangeZone.AttachAfter | 2 | 2 | 0 |
| 1938 | param:ChangeZone.Exhaust | 2 | 2 | 0 |
| 1939 | param:ChangeZone.LeaveBattlefield | 2 | 2 | 0 |
| 1940 | param:ChangeZone.TargetsWithDifferentCMC | 2 | 2 | 0 |
| 1941 | param:ChangeZoneAll.AtEOT | 2 | 2 | 0 |
| 1942 | param:DealDamage.AlternateCost | 2 | 2 | 0 |
| 1943 | param:DealDamage.Boast | 2 | 2 | 0 |
| 1944 | param:DealDamage.NonBasicSpell | 2 | 2 | 0 |
| 1945 | param:DealDamage.XColor | 2 | 2 | 0 |
| 1946 | param:DestroyAll.ConditionPresent | 2 | 2 | 0 |
| 1947 | param:Dig.Condition | 2 | 2 | 0 |
| 1948 | param:Discard.PowerUp | 2 | 2 | 0 |
| 1949 | param:Draw.Forecast | 2 | 2 | 0 |
| 1950 | param:Draw.UnlessResolveSubs | 2 | 2 | 0 |
| 1951 | param:GainLife.Activation | 2 | 2 | 0 |
| 1952 | param:GainLife.ConditionDefined | 2 | 2 | 0 |
| 1953 | param:Pump.Condition | 2 | 2 | 0 |
| 1954 | param:Pump.RememberPumped | 2 | 2 | 0 |
| 1955 | param:Pump.ValidCard | 2 | 2 | 0 |
| 1956 | param:PumpAll.PlayerTurn | 2 | 2 | 0 |
| 1957 | param:PutCounter.RemovePhase | 2 | 2 | 0 |
| 1958 | param:Tap.Activation | 2 | 2 | 0 |
| 1959 | param:Tap.Forecast | 2 | 2 | 0 |
| 1960 | param:TargetOnly.ValidAfterStack | 2 | 2 | 0 |
| 1961 | param:TargetsWithRelatedProperty | 2 | 2 | 0 |
| 1962 | produced:Combo B Chosen | 2 | 2 | 0 |
| 1963 | produced:Combo G Chosen | 2 | 2 | 0 |
| 1964 | produced:Combo R Chosen | 2 | 2 | 0 |
| 1965 | produced:Combo U Chosen | 2 | 2 | 0 |
| 1966 | produced:Combo W Chosen | 2 | 2 | 0 |
| 1967 | pump-param:KW.Horsemanship | 2 | 2 | 0 |
| 1968 | pump-param:KW.Prevent all combat damage that would be dealt to CARDNAME. | 2 | 2 | 0 |
| 1969 | pump-param:KW.Protection from each color | 2 | 2 | 0 |
| 1970 | pump-param:KW.Undying | 2 | 2 | 0 |
| 1971 | replacement:DamageDone.Dmg3 | 2 | 2 | 0 |
| 1972 | replacement:Draw.DiscardOne | 2 | 2 | 0 |
| 1973 | replacement:Moved.EntersTapped | 2 | 2 | 0 |
| 1974 | static-param:Continuous.AddAbility.Tap | 2 | 2 | 0 |
| 1975 | static:AlternativeCost:cost:GainLife:Player.Other | 2 | 2 | 0 |
| 1976 | static:AlternativeCost:param:ManaRestriction | 2 | 2 | 0 |
| 1977 | static:Continuous,CantAttack,CantBlock,CantBeActivated | 2 | 2 | 0 |
| 1978 | static:CountersRemain | 2 | 2 | 0 |
| 1979 | static:ForetellAnyTurn | 2 | 2 | 0 |
| 1980 | static:MayPlay:valid:Adventure | 2 | 2 | 0 |
| 1981 | static:PlayerMustAttack | 2 | 2 | 0 |
| 1982 | static:ReduceCost:activator:Player | 2 | 2 | 0 |
| 1983 | trigger-mana:effect | 2 | 2 | 0 |
| 1984 | trigger-param:ChangesZone.Condition | 2 | 2 | 0 |
| 1985 | trigger-param:SpellCast.Phase | 2 | 2 | 0 |
| 1986 | trigger-param:Taps.Attacker | 2 | 2 | 0 |
| 1987 | trigger-valid:Card,Emblem | 2 | 2 | 0 |
| 1988 | trigger-valid:Card.Outlaw+YouCtrl | 2 | 2 | 0 |
| 1989 | trigger-valid:Card.Self+!blocking | 2 | 2 | 0 |
| 1990 | trigger-valid:Card.Self+surged | 2 | 2 | 0 |
| 1991 | trigger-valid:Card.wasCastFromYourGraveyardByYou | 2 | 2 | 0 |
| 1992 | trigger-valid:Creature.Ninja+YouCtrl,Creature.Rogue+YouCtrl | 2 | 2 | 0 |
| 1993 | trigger-valid:Creature.YouCtrl+modified | 2 | 2 | 0 |
| 1994 | trigger-valid:Creature.enchanted+YouCtrl,Creature.YouCtrl+equipped | 2 | 2 | 0 |
| 1995 | trigger-valid:Creature.equalPT+YouCtrl | 2 | 2 | 0 |
| 1996 | trigger-valid:Permanent.faceDown+YouCtrl | 2 | 2 | 0 |
| 1997 | trigger-valid:Player.TriggeredDefendingPlayer | 2 | 2 | 0 |
| 1998 | trigger-valid:Spell.YouCtrl | 2 | 2 | 0 |
| 1999 | trigger-valid:ValidCard.Card.OwnedBy Player.EnchantedBy | 2 | 2 | 0 |
| 2000 | trigger-valid:ValidTarget.Permanent.YouCtrl+inZoneBattlefield | 2 | 2 | 0 |
| 2001 | trigger:BecomeRenowned | 2 | 2 | 0 |
| 2002 | trigger:BecomesPlotted | 2 | 2 | 0 |
| 2003 | trigger:CounterTypeAddedAll | 2 | 2 | 0 |
| 2004 | trigger:Evolved | 2 | 2 | 0 |
| 2005 | trigger:MilledOnce | 2 | 2 | 0 |
| 2006 | trigger:TokenCreatedOnce | 2 | 2 | 0 |
| 2007 | unless:cost:AddCounter<1/M1M1/Creature.YouCtrl/a creature you control> | 2 | 2 | 0 |
| 2008 | unless:cost:PayEnergy<1> | 2 | 2 | 0 |
| 2009 | unless:cost:RemoveAnyCounter<1/Any/Permanent> | 2 | 2 | 0 |
| 2010 | unless:cost:Return<1/Creature.Other/other creature> | 2 | 2 | 0 |
| 2011 | unless:cost:SubCounter<1/P1P1> | 2 | 2 | 0 |
| 2012 | unless:payer:TriggeredDefendingPlayer | 2 | 2 | 0 |
| 2013 | valid:$GreatestCardManaCost | 2 | 2 | 0 |
| 2014 | valid:Arcane | 2 | 2 | 0 |
| 2015 | valid:BorderColorSilver | 2 | 2 | 0 |
| 2016 | valid:Citizen | 2 | 2 | 0 |
| 2017 | valid:DoubleFaced | 2 | 2 | 0 |
| 2018 | valid:EACH Creature & Land | 2 | 2 | 0 |
| 2019 | valid:Kavu | 2 | 2 | 0 |
| 2020 | valid:MostProminentCreatureTypeInLibrary | 2 | 2 | 0 |
| 2021 | valid:Transformed | 2 | 2 | 0 |
| 2022 | valid:attacking ChosenPlayer | 2 | 2 | 0 |
| 2023 | valid:attackingAlone | 2 | 2 | 0 |
| 2024 | valid:blockedBySourceLKI | 2 | 2 | 0 |
| 2025 | valid:greatestPowerControlledByTargeted | 2 | 2 | 0 |
| 2026 | valid:hasKeywordFlash | 2 | 2 | 0 |
| 2027 | valid:nonGorgon | 2 | 2 | 0 |
| 2028 | valid:toughnessLTX | 2 | 2 | 0 |
| 2029 | api:EndCombatPhase | 2 | 1 | 1 |
| 2030 | api:ExchangePower | 2 | 1 | 1 |
| 2031 | api:FlipOntoBattlefield | 2 | 1 | 1 |
| 2032 | colors:All | 2 | 1 | 1 |
| 2033 | condition:after-animate | 2 | 1 | 1 |
| 2034 | condition:after-destroyall | 2 | 1 | 1 |
| 2035 | condition:after-loselife | 2 | 1 | 1 |
| 2036 | count-math:DivideEvenlyDown | 2 | 1 | 1 |
| 2037 | count:ManaPool:All | 2 | 1 | 1 |
| 2038 | defined:ChangeZone.TriggeredBlockerLKICopy | 2 | 1 | 1 |
| 2039 | defined:DealDamage.TriggeredAttackingPlayer | 2 | 1 | 1 |
| 2040 | defined:Destroy.TriggeredTargetLKICopy | 2 | 1 | 1 |
| 2041 | defined:Dig.TriggeredCardController | 2 | 1 | 1 |
| 2042 | defined:Dig.TriggeredCardOwner | 2 | 1 | 1 |
| 2043 | defined:Draw.TriggeredCardOpponent | 2 | 1 | 1 |
| 2044 | defined:LoseLife.TargetedOwner | 2 | 1 | 1 |
| 2045 | defined:LoseLife.TargetedPlayer | 2 | 1 | 1 |
| 2046 | defined:LoseLife.TriggeredSourceController | 2 | 1 | 1 |
| 2047 | defined:LoseLife.TriggeredTargetController | 2 | 1 | 1 |
| 2048 | defined:Poison.Targeted | 2 | 1 | 1 |
| 2049 | defined:Pump.Targeted.Creature | 2 | 1 | 1 |
| 2050 | defined:Pump.TriggeredSpellAbilityTargets | 2 | 1 | 1 |
| 2051 | defined:PutCounter.TriggeredCard | 2 | 1 | 1 |
| 2052 | defined:RevealHand.TargetedController | 2 | 1 | 1 |
| 2053 | defined:Targeted.nonVehicle | 2 | 1 | 1 |
| 2054 | delayed:RememberObjects.TriggeredCard | 2 | 1 | 1 |
| 2055 | duration:Debuff.Permanent | 2 | 1 | 1 |
| 2056 | expr:AddTurn.NumTurns | 2 | 1 | 1 |
| 2057 | expr:PutCounterAll.CounterNum | 2 | 1 | 1 |
| 2058 | keyword:Debuff.Bands with other | 2 | 1 | 1 |
| 2059 | keyword:Protection:Player.Opponent:each of your opponents | 2 | 1 | 1 |
| 2060 | mana-cost:Sac<1/Land> | 2 | 1 | 1 |
| 2061 | param:Amass.ConditionDefined | 2 | 1 | 1 |
| 2062 | param:ChangeZone.NumCards | 2 | 1 | 1 |
| 2063 | param:ChangeZone.TargetingPlayer | 2 | 1 | 1 |
| 2064 | param:ChangeZone.TargetsWithDifferentNames | 2 | 1 | 1 |
| 2065 | param:ConditionManaSpent | 2 | 1 | 1 |
| 2066 | param:CopySpellAbility.ConditionCheckSVar | 2 | 1 | 1 |
| 2067 | param:Counter.TgtZone | 2 | 1 | 1 |
| 2068 | param:DamageAll.ModeCost | 2 | 1 | 1 |
| 2069 | param:DealDamage.Activator | 2 | 1 | 1 |
| 2070 | param:DealDamage.ConditionManaSpent | 2 | 1 | 1 |
| 2071 | param:DealDamage.IsPresent | 2 | 1 | 1 |
| 2072 | param:DealDamage.ModeCost | 2 | 1 | 1 |
| 2073 | param:Dig.DestZone2Optional | 2 | 1 | 1 |
| 2074 | param:Dig.FromBottom | 2 | 1 | 1 |
| 2075 | param:Dig.PlayerTurn | 2 | 1 | 1 |
| 2076 | param:Dig.RandomChange | 2 | 1 | 1 |
| 2077 | param:Draw.NonBasicSpell | 2 | 1 | 1 |
| 2078 | param:Effect.RememberObjects.Valid Creature.OppCtrl | 2 | 1 | 1 |
| 2079 | param:GainLife.CheckSVar | 2 | 1 | 1 |
| 2080 | param:GainLife.Condition | 2 | 1 | 1 |
| 2081 | param:Goad.TargetsWithDefinedController | 2 | 1 | 1 |
| 2082 | param:ImmediateTrigger.Secondary | 2 | 1 | 1 |
| 2083 | param:MakeCard.Exhaust | 2 | 1 | 1 |
| 2084 | param:Mana.CombatMana | 2 | 1 | 1 |
| 2085 | param:Mana.ValidTgts | 2 | 1 | 1 |
| 2086 | param:Protection.Choser | 2 | 1 | 1 |
| 2087 | param:Pump.Forecast | 2 | 1 | 1 |
| 2088 | param:Pump.IsPresent | 2 | 1 | 1 |
| 2089 | param:Pump.RememberTargets | 2 | 1 | 1 |
| 2090 | param:Pump.ThisDefinedAndTgts | 2 | 1 | 1 |
| 2091 | param:PumpAll.ConditionZone | 2 | 1 | 1 |
| 2092 | param:PutCounter.ConditionPlayerTurn | 2 | 1 | 1 |
| 2093 | param:PutCounter.CounterTypePerDefined | 2 | 1 | 1 |
| 2094 | param:PutCounterAll.ValidZone | 2 | 1 | 1 |
| 2095 | param:RollDice.ToVisitYourAttractions | 2 | 1 | 1 |
| 2096 | param:Seek.DefinedCards | 2 | 1 | 1 |
| 2097 | param:Surveil.RememberMoved | 2 | 1 | 1 |
| 2098 | param:Tap.CheckSVar | 2 | 1 | 1 |
| 2099 | param:Tap.UnlessResolveSubs | 2 | 1 | 1 |
| 2100 | param:UntapAll.RememberUntapped | 2 | 1 | 1 |
| 2101 | prompt:after-copypermanent | 2 | 1 | 1 |
| 2102 | prompt:after-repeat | 2 | 1 | 1 |
| 2103 | pump-param:KW.Battle cry | 2 | 1 | 1 |
| 2104 | pump-param:KW.Firebending:2 | 2 | 1 | 1 |
| 2105 | pump-param:KW.Melee | 2 | 1 | 1 |
| 2106 | repeat:Bookkeeping.RememberAll | 2 | 1 | 1 |
| 2107 | repeat:GainLife.LifeAmount.expr | 2 | 1 | 1 |
| 2108 | repeat:PumpAll.ValidCards | 2 | 1 | 1 |
| 2109 | repeat:PutCounter.Chooser | 2 | 1 | 1 |
| 2110 | repeat:SetLife.LifeAmount.expr | 2 | 1 | 1 |
| 2111 | replacement:DamageDone.DmgPlus | 2 | 1 | 1 |
| 2112 | replacement:DamageDone.DmgPlusX | 2 | 1 | 1 |
| 2113 | replacement:DamageDone.DmgTriple | 2 | 1 | 1 |
| 2114 | replacement:DamageDone.Mill | 2 | 1 | 1 |
| 2115 | replacement:Draw.Win | 2 | 1 | 1 |
| 2116 | replacement:Moved.MorphChoice | 2 | 1 | 1 |
| 2117 | static-param:Continuous.AddAbility.ManaReflected | 2 | 1 | 1 |
| 2118 | static-param:Continuous.AddAbility.Untap | 2 | 1 | 1 |
| 2119 | static:CantBeBeamedUp | 2 | 1 | 1 |
| 2120 | static:CantBeCast:selector:sharesNameWith Remembered.ExiledWithSource | 2 | 1 | 1 |
| 2121 | static:CastWithFlash:valid_sa:Activated.Equip | 2 | 1 | 1 |
| 2122 | static:CastWithFlash:zone:Command | 2 | 1 | 1 |
| 2123 | static:DrawFromBottom | 2 | 1 | 1 |
| 2124 | static:MinMaxBlocker | 2 | 1 | 1 |
| 2125 | static:ReduceCost:valid:NamedCard | 2 | 1 | 1 |
| 2126 | targets:Goad.defined | 2 | 1 | 1 |
| 2127 | token-owner:.Chosen,You | 2 | 1 | 1 |
| 2128 | token-param:ConditionManaSpent | 2 | 1 | 1 |
| 2129 | token-param:RememberSource | 2 | 1 | 1 |
| 2130 | trigger-param:DamageDone.Hellbent | 2 | 1 | 1 |
| 2131 | trigger-param:DamageDoneOnce.DamageAmount | 2 | 1 | 1 |
| 2132 | trigger-param:Drawn.PlayerTurn | 2 | 1 | 1 |
| 2133 | trigger-param:Sacrificed.PlayerTurn | 2 | 1 | 1 |
| 2134 | trigger-param:Sacrificed.TriggerZones | 2 | 1 | 1 |
| 2135 | trigger-param:TurnFaceUp.ValidCause | 2 | 1 | 1 |
| 2136 | trigger-valid:Archer.YouCtrl+inZoneBattlefield | 2 | 1 | 1 |
| 2137 | trigger-valid:Card.!wasCastFromTheirHand | 2 | 1 | 1 |
| 2138 | trigger-valid:Card.ChosenCardStrict | 2 | 1 | 1 |
| 2139 | trigger-valid:Card.NamedCard | 2 | 1 | 1 |
| 2140 | trigger-valid:Card.Other+YouCtrl,Emblem.YouCtrl | 2 | 1 | 1 |
| 2141 | trigger-valid:Card.Outlaw | 2 | 1 | 1 |
| 2142 | trigger-valid:Card.Self+PromisedGift | 2 | 1 | 1 |
| 2143 | trigger-valid:Card.Self+prowled | 2 | 1 | 1 |
| 2144 | trigger-valid:Card.Self+wasCastFromYourGraveyardByYou | 2 | 1 | 1 |
| 2145 | trigger-valid:Card.cmcEQX | 2 | 1 | 1 |
| 2146 | trigger-valid:Card.wasCastFromGraveyard | 2 | 1 | 1 |
| 2147 | trigger-valid:Creature.DamagedBy Equipped | 2 | 1 | 1 |
| 2148 | trigger-valid:Creature.EnchantedBy Aura.YouCtrl | 2 | 1 | 1 |
| 2149 | trigger-valid:Creature.NamedCard+YouCtrl | 2 | 1 | 1 |
| 2150 | trigger-valid:Creature.Other+YouCtrl+HasCounters | 2 | 1 | 1 |
| 2151 | trigger-valid:Creature.YouCtrl+powerGTbasePower | 2 | 1 | 1 |
| 2152 | trigger-valid:Creature.enchanted | 2 | 1 | 1 |
| 2153 | trigger-valid:Permanent.YouCtrl+Other+HasCounters | 2 | 1 | 1 |
| 2154 | trigger-valid:Planeswalker.Bolas | 2 | 1 | 1 |
| 2155 | trigger-valid:ValidSource.Spell.YouCtrl | 2 | 1 | 1 |
| 2156 | trigger:Investigated | 2 | 1 | 1 |
| 2157 | trigger:LifeLostAll | 2 | 1 | 1 |
| 2158 | trigger:SacrificedOnce | 2 | 1 | 1 |
| 2159 | trigger:TapAll | 2 | 1 | 1 |
| 2160 | trigger:VisitAttraction | 2 | 1 | 1 |
| 2161 | unless:cost:DamageYou<4> | 2 | 1 | 1 |
| 2162 | unless:cost:DamageYou<X> | 2 | 1 | 1 |
| 2163 | unless:cost:ExileFromGrave<1/Card.TopGraveyardCreature> | 2 | 1 | 1 |
| 2164 | unless:cost:PayLife<X> | 2 | 1 | 1 |
| 2165 | unless:cost:S | 2 | 1 | 1 |
| 2166 | unless:cost:Sac<1/Land> | 2 | 1 | 1 |
| 2167 | unless:cost:tapXType<1/Creature> | 2 | 1 | 1 |
| 2168 | unless:payer:DefendingPlayer | 2 | 1 | 1 |
| 2169 | valid:!Outlaw | 2 | 1 | 1 |
| 2170 | valid:!ThisTurnEntered | 2 | 1 | 1 |
| 2171 | valid:$GreatestCardPower | 2 | 1 | 1 |
| 2172 | valid:AttachedTo Creature.YouCtrl | 2 | 1 | 1 |
| 2173 | valid:AttachedTo Permanent | 2 | 1 | 1 |
| 2174 | valid:AttachedTo Permanent.YouCtrl | 2 | 1 | 1 |
| 2175 | valid:Barbarian | 2 | 1 | 1 |
| 2176 | valid:Cave | 2 | 1 | 1 |
| 2177 | valid:ChoosePlayer.Player.Opponent+lifeEQX | 2 | 1 | 1 |
| 2178 | valid:Damaged | 2 | 1 | 1 |
| 2179 | valid:Detective | 2 | 1 | 1 |
| 2180 | valid:DiscardedThisTurn | 2 | 1 | 1 |
| 2181 | valid:IsRenowned | 2 | 1 | 1 |
| 2182 | valid:Nightmare | 2 | 1 | 1 |
| 2183 | valid:NotDefinedTriggeredCard | 2 | 1 | 1 |
| 2184 | valid:OwnedBy EnchantedController | 2 | 1 | 1 |
| 2185 | valid:Spacecraft | 2 | 1 | 1 |
| 2186 | valid:Wraith | 2 | 1 | 1 |
| 2187 | valid:attackersBandedWith | 2 | 1 | 1 |
| 2188 | valid:attackingYouOrYourPW | 2 | 1 | 1 |
| 2189 | valid:hasNonManaActivatedAbility | 2 | 1 | 1 |
| 2190 | valid:sharesNameWith ChosenCard | 2 | 1 | 1 |
| 2191 | valid:totalPT_LE5 | 2 | 1 | 1 |
| 2192 | valid:wasCastFromGraveyard | 2 | 1 | 1 |
| 2193 | api:ActivateAbility | 2 | 0 | 2 |
| 2194 | api:GameDrawn | 2 | 0 | 2 |
| 2195 | api:LosePerpetual | 2 | 0 | 2 |
| 2196 | api:ReorderZone | 2 | 0 | 2 |
| 2197 | attach:targets | 2 | 0 | 2 |
| 2198 | attribute:Commander | 2 | 0 | 2 |
| 2199 | attribute:Harnessed | 2 | 0 | 2 |
| 2200 | branch:after-genericchoice | 2 | 0 | 2 |
| 2201 | branch:after-revealhand | 2 | 0 | 2 |
| 2202 | cda:param.IsPresent | 2 | 0 | 2 |
| 2203 | choose:defined | 2 | 0 | 2 |
| 2204 | choosecard:zone.Hand,Battlefield | 2 | 0 | 2 |
| 2205 | choosecard:zone.Hand,Graveyard | 2 | 0 | 2 |
| 2206 | choosecard:zone.Sideboard | 2 | 0 | 2 |
| 2207 | clonetarget:Enchanted | 2 | 0 | 2 |
| 2208 | clonetarget:Targeted | 2 | 0 | 2 |
| 2209 | condition:after-changezoneall | 2 | 0 | 2 |
| 2210 | condition:after-dig | 2 | 0 | 2 |
| 2211 | condition:after-exchangecontrol | 2 | 0 | 2 |
| 2212 | condition:after-peekandreveal | 2 | 0 | 2 |
| 2213 | count:CardStickers | 2 | 0 | 2 |
| 2214 | count:ChosenNumber | 2 | 0 | 2 |
| 2215 | count:EnchantedControllerCreatures | 2 | 0 | 2 |
| 2216 | count:PlayerCountPropertyYou | 2 | 0 | 2 |
| 2217 | defined:Attach.AttachedTo TriggeredCardLKICopy.Equipment | 2 | 0 | 2 |
| 2218 | defined:ChangeZone.ExiledWithSource | 2 | 0 | 2 |
| 2219 | defined:ChangeZone.ValidGraveyard Creature.ThisTurnEntered | 2 | 0 | 2 |
| 2220 | defined:ChooseCard.TriggeredDefendingPlayer | 2 | 0 | 2 |
| 2221 | defined:Clone.ChosenCard | 2 | 0 | 2 |
| 2222 | defined:Clone.Imprinted | 2 | 0 | 2 |
| 2223 | defined:Clone.ParentTarget | 2 | 0 | 2 |
| 2224 | defined:CopyPermanent.Imprinted | 2 | 0 | 2 |
| 2225 | defined:CopyPermanent.TriggeredAttackerLKICopy | 2 | 0 | 2 |
| 2226 | defined:CopyPermanent.TriggeredCard | 2 | 0 | 2 |
| 2227 | defined:CopyPermanent.TriggeredSpellAbilityTargets | 2 | 0 | 2 |
| 2228 | defined:CopyPermanent.Valid Card.token+YouCtrl+ThisTurnEntered | 2 | 0 | 2 |
| 2229 | defined:CopySpellAbility.Remembered | 2 | 0 | 2 |
| 2230 | defined:CopySpellAbility.TriggeredSourceSA | 2 | 0 | 2 |
| 2231 | defined:CopySpellAbility.ValidStack Spell.IsRemembered | 2 | 0 | 2 |
| 2232 | defined:DealDamage.CardController | 2 | 0 | 2 |
| 2233 | defined:DealDamage.ParentTargetedController | 2 | 0 | 2 |
| 2234 | defined:DealDamage.RememberedController | 2 | 0 | 2 |
| 2235 | defined:DealDamage.TargetedPlayer | 2 | 0 | 2 |
| 2236 | defined:Destroy.Targeted-without-target | 2 | 0 | 2 |
| 2237 | defined:Dig.TargetedOwner | 2 | 0 | 2 |
| 2238 | defined:Discard.OppNonRememberedController | 2 | 0 | 2 |
| 2239 | defined:Discard.Player.NotedForDiscard | 2 | 0 | 2 |
| 2240 | defined:Discard.TriggeredDefendingPlayer & You | 2 | 0 | 2 |
| 2241 | defined:Draw.CardOwner | 2 | 0 | 2 |
| 2242 | defined:Draw.OppNonRememberedOwner | 2 | 0 | 2 |
| 2243 | defined:Draw.Player.IsRemembered | 2 | 0 | 2 |
| 2244 | defined:Draw.Player.NotedForStargate | 2 | 0 | 2 |
| 2245 | defined:Draw.SourceController | 2 | 0 | 2 |
| 2246 | defined:Draw.ThisTargetedPlayer | 2 | 0 | 2 |
| 2247 | defined:Draw.TriggeredAttackingPlayer | 2 | 0 | 2 |
| 2248 | defined:GainControl.TriggeredSpellAbilityTargets | 2 | 0 | 2 |
| 2249 | defined:GainControl.TriggeredTargetLKICopy | 2 | 0 | 2 |
| 2250 | defined:GainLife.Remembered | 2 | 0 | 2 |
| 2251 | defined:GainLife.RememberedController | 2 | 0 | 2 |
| 2252 | defined:GainLife.TriggeredPlayer | 2 | 0 | 2 |
| 2253 | defined:GenericChoice.Targeted | 2 | 0 | 2 |
| 2254 | defined:GenericChoice.TriggeredTarget | 2 | 0 | 2 |
| 2255 | defined:LoseLife.Opponent.!IsRemembered | 2 | 0 | 2 |
| 2256 | defined:LoseLife.Targeted | 2 | 0 | 2 |
| 2257 | defined:MakeCard.TargetedPlayer | 2 | 0 | 2 |
| 2258 | defined:Mill.Player.EnchantedBy | 2 | 0 | 2 |
| 2259 | defined:MoveCounter.TriggeredCardLKICopy | 2 | 0 | 2 |
| 2260 | defined:MultiplyCounter.TriggeredSourceLKICopy | 2 | 0 | 2 |
| 2261 | defined:Pump.TriggeredTarget | 2 | 0 | 2 |
| 2262 | defined:Pump.ValidLibrary Creature.TopLibrary_Creature+YouCtrl | 2 | 0 | 2 |
| 2263 | defined:Pump.with-ValidTgts | 2 | 0 | 2 |
| 2264 | defined:Sacrifice.TargetedOrController | 2 | 0 | 2 |
| 2265 | defined:Shuffle.ParentTarget | 2 | 0 | 2 |
| 2266 | defined:TriggeredSpellAbilityTargets | 2 | 0 | 2 |
| 2267 | defined:TwoPiles.Targeted | 2 | 0 | 2 |
| 2268 | defined:Untap.TriggeredPlayer | 2 | 0 | 2 |
| 2269 | delayed:RememberObjects.Targeted & SacrificedCards | 2 | 0 | 2 |
| 2270 | delayed:mode.SpellAbilityCast | 2 | 0 | 2 |
| 2271 | duration:UntilTargetedUntaps | 2 | 0 | 2 |
| 2272 | expr:ChangeZone.TargetMin | 2 | 0 | 2 |
| 2273 | expr:CopyPermanent.SetPower | 2 | 0 | 2 |
| 2274 | expr:CopyPermanent.SetToughness | 2 | 0 | 2 |
| 2275 | expr:Poison.Num | 2 | 0 | 2 |
| 2276 | expr:TargetOnly.TargetMin | 2 | 0 | 2 |
| 2277 | grants:Triggers.zone:Graveyard | 2 | 0 | 2 |
| 2278 | keyword:Afflict:3 | 2 | 0 | 2 |
| 2279 | keyword:Annihilator:1 | 2 | 0 | 2 |
| 2280 | keyword:Annihilator:2 | 2 | 0 | 2 |
| 2281 | keyword:Crew:1 | 2 | 0 | 2 |
| 2282 | keyword:Cumulative upkeep:1 | 2 | 0 | 2 |
| 2283 | keyword:Debuff.Prevent all damage that would be dealt to CARDNAME. | 2 | 0 | 2 |
| 2284 | keyword:Equip:3 | 2 | 0 | 2 |
| 2285 | keyword:Exploit | 2 | 0 | 2 |
| 2286 | keyword:Landwalk:ChosenType | 2 | 0 | 2 |
| 2287 | keyword:Protection from everything | 2 | 0 | 2 |
| 2288 | keyword:Protection:Artifact | 2 | 0 | 2 |
| 2289 | keyword:Protection:Instant | 2 | 0 | 2 |
| 2290 | keyword:Protection:Sorcery | 2 | 0 | 2 |
| 2291 | keyword:Toxic:1 | 2 | 0 | 2 |
| 2292 | keyword:UntapAdjust:Artifact:1 | 2 | 0 | 2 |
| 2293 | keyword:UntapAdjust:Creature:1 | 2 | 0 | 2 |
| 2294 | keyword:UntapAdjust:Land:1 | 2 | 0 | 2 |
| 2295 | mana-amount:2 | 2 | 0 | 2 |
| 2296 | newController:NextPlayerToYourRight | 2 | 0 | 2 |
| 2297 | newController:Player.withMostLife | 2 | 0 | 2 |
| 2298 | newController:Targeted | 2 | 0 | 2 |
| 2299 | newController:TriggeredAttackingPlayer | 2 | 0 | 2 |
| 2300 | param:ActivationFirstCombat | 2 | 0 | 2 |
| 2301 | param:AlterAttribute.ConditionPresent | 2 | 0 | 2 |
| 2302 | param:Branch.TargetType | 2 | 0 | 2 |
| 2303 | param:Branch.nested-condition | 2 | 0 | 2 |
| 2304 | param:CanBlockAmount | 2 | 0 | 2 |
| 2305 | param:ChangeTargets.ConditionTargetsSingleTarget | 2 | 0 | 2 |
| 2306 | param:ChangeTargets.TargetValidTargeting | 2 | 0 | 2 |
| 2307 | param:ChangeZone.Amount | 2 | 0 | 2 |
| 2308 | param:ChangeZone.ChoiceZone | 2 | 0 | 2 |
| 2309 | param:ChangeZone.ConditionLifeAmount | 2 | 0 | 2 |
| 2310 | param:ChangeZone.ConditionLifeTotal | 2 | 0 | 2 |
| 2311 | param:ChangeZone.ConditionPlayerTurn | 2 | 0 | 2 |
| 2312 | param:ChangeZone.Foretold | 2 | 0 | 2 |
| 2313 | param:ChangeZone.IsPresent | 2 | 0 | 2 |
| 2314 | param:ChangeZone.OrOtherConditionSVarCompare | 2 | 0 | 2 |
| 2315 | param:ChangeZone.PresentZone | 2 | 0 | 2 |
| 2316 | param:ChangeZone.RandomOrder | 2 | 0 | 2 |
| 2317 | param:ChangeZone.RememberSearcher | 2 | 0 | 2 |
| 2318 | param:ChangeZone.ShuffleChangedPile | 2 | 0 | 2 |
| 2319 | param:ChangeZone.Unimprint | 2 | 0 | 2 |
| 2320 | param:ChangeZone.WithMayLook | 2 | 0 | 2 |
| 2321 | param:ChangeZoneAll.Condition | 2 | 0 | 2 |
| 2322 | param:ChangeZoneAll.DefinedPlayer | 2 | 0 | 2 |
| 2323 | param:ChangeZoneAll.Hidden | 2 | 0 | 2 |
| 2324 | param:ChangeZoneAll.Imprint | 2 | 0 | 2 |
| 2325 | param:ChangeZoneAll.OptionQuestion | 2 | 0 | 2 |
| 2326 | param:ChangeZoneAll.PlayerTurn | 2 | 0 | 2 |
| 2327 | param:ChangeZoneAll.WithCountersType | 2 | 0 | 2 |
| 2328 | param:CheckSecondSVar | 2 | 0 | 2 |
| 2329 | param:ChooseCard.AllCards | 2 | 0 | 2 |
| 2330 | param:ChooseCard.ForgetOtherRemembered | 2 | 0 | 2 |
| 2331 | param:ChooseCard.PlayerTurn | 2 | 0 | 2 |
| 2332 | param:ChooseCard.StartingWith | 2 | 0 | 2 |
| 2333 | param:ChooseCard.TargetMin | 2 | 0 | 2 |
| 2334 | param:ChooseCard.TgtZone | 2 | 0 | 2 |
| 2335 | param:ChooseCard.WithDifferentPowers | 2 | 0 | 2 |
| 2336 | param:ChooseCard.WithTotalPower | 2 | 0 | 2 |
| 2337 | param:Clash.RememberClasher | 2 | 0 | 2 |
| 2338 | param:Clone.AddTriggers | 2 | 0 | 2 |
| 2339 | param:Clone.CloneZone | 2 | 0 | 2 |
| 2340 | param:Clone.ExcludeChosen | 2 | 0 | 2 |
| 2341 | param:CopyPermanent.ActivationZone | 2 | 0 | 2 |
| 2342 | param:CopyPermanent.AddAbilities | 2 | 0 | 2 |
| 2343 | param:CopyPermanent.AddStaticAbilities | 2 | 0 | 2 |
| 2344 | param:CopyPermanent.Condition | 2 | 0 | 2 |
| 2345 | param:CopyPermanent.WithCountersAmount | 2 | 0 | 2 |
| 2346 | param:CopySpellAbility.DefinedTarget | 2 | 0 | 2 |
| 2347 | param:CopySpellAbility.RememberCopies | 2 | 0 | 2 |
| 2348 | param:Counter.DestroyPermanent | 2 | 0 | 2 |
| 2349 | param:Counter.ModeCost | 2 | 0 | 2 |
| 2350 | param:DealDamage.AnnounceTitle | 2 | 0 | 2 |
| 2351 | param:DealDamage.ConditionZone | 2 | 0 | 2 |
| 2352 | param:DealDamage.Exhaust | 2 | 0 | 2 |
| 2353 | param:DealDamage.OptionalDecider | 2 | 0 | 2 |
| 2354 | param:DealDamage.Random | 2 | 0 | 2 |
| 2355 | param:DealDamage.RememberTargets | 2 | 0 | 2 |
| 2356 | param:DealDamage.UnlessResolveSubs | 2 | 0 | 2 |
| 2357 | param:DelayedTrigger.ConditionCompare | 2 | 0 | 2 |
| 2358 | param:DelayedTrigger.Secondary | 2 | 0 | 2 |
| 2359 | param:DelayedTrigger.TargetMax | 2 | 0 | 2 |
| 2360 | param:DelayedTrigger.TargetMin | 2 | 0 | 2 |
| 2361 | param:DelayedTrigger.UpcomingTurn | 2 | 0 | 2 |
| 2362 | param:DestroyAll.ModeCost | 2 | 0 | 2 |
| 2363 | param:DestroyAll.PlayerTurn | 2 | 0 | 2 |
| 2364 | param:DestroyAll.Zone | 2 | 0 | 2 |
| 2365 | param:Dig.DefinedExiler | 2 | 0 | 2 |
| 2366 | param:Dig.ForceReveal | 2 | 0 | 2 |
| 2367 | param:Dig.RememberMovedToZone | 2 | 0 | 2 |
| 2368 | param:Dig.RevealOptional | 2 | 0 | 2 |
| 2369 | param:Dig.SetChosenPlayer | 2 | 0 | 2 |
| 2370 | param:Dig.WithCounters | 2 | 0 | 2 |
| 2371 | param:DigUntil.Attacking | 2 | 0 | 2 |
| 2372 | param:DigUntil.FoundLibraryPosition | 2 | 0 | 2 |
| 2373 | param:Discard.ActivationFirstCombat | 2 | 0 | 2 |
| 2374 | param:Draw.ActivationFirstCombat | 2 | 0 | 2 |
| 2375 | param:Draw.Condition | 2 | 0 | 2 |
| 2376 | param:Effect.AtEOT | 2 | 0 | 2 |
| 2377 | param:Effect.ConditionManaSpent | 2 | 0 | 2 |
| 2378 | param:Effect.ConditionOptionalPaid | 2 | 0 | 2 |
| 2379 | param:Effect.ExileOnMoved.Graveyard,Exile | 2 | 0 | 2 |
| 2380 | param:Effect.ForgetOnMoved.Stack | 2 | 0 | 2 |
| 2381 | param:Effect.ForgetOnMoved.nothing-remembered | 2 | 0 | 2 |
| 2382 | param:Effect.OneOff | 2 | 0 | 2 |
| 2383 | param:Effect.RememberLKI | 2 | 0 | 2 |
| 2384 | param:Effect.RememberObjects.Enchanted | 2 | 0 | 2 |
| 2385 | param:Effect.RememberObjects.ParentTarget & Targeted | 2 | 0 | 2 |
| 2386 | param:Effect.RememberObjects.Remembered.Creature | 2 | 0 | 2 |
| 2387 | param:Effect.RememberObjects.Self & Targeted | 2 | 0 | 2 |
| 2388 | param:Effect.RememberObjects.TargetedController | 2 | 0 | 2 |
| 2389 | param:Effect.RememberObjects.TargetedPlayer | 2 | 0 | 2 |
| 2390 | param:Effect.SVarCompare | 2 | 0 | 2 |
| 2391 | param:Fight.ExcessSVar | 2 | 0 | 2 |
| 2392 | param:Fight.ExcessSVarCondition | 2 | 0 | 2 |
| 2393 | param:FlipCoin.ActivationAfterBlockers | 2 | 0 | 2 |
| 2394 | param:FlipCoin.ActivationPhases | 2 | 0 | 2 |
| 2395 | param:FlipCoin.RememberNumber | 2 | 0 | 2 |
| 2396 | param:GainLife.ActivationFirstCombat | 2 | 0 | 2 |
| 2397 | param:GenericChoice.DamageMap | 2 | 0 | 2 |
| 2398 | param:GenericChoice.Guess | 2 | 0 | 2 |
| 2399 | param:GenericChoice.TgtZone | 2 | 0 | 2 |
| 2400 | param:Goad.RememberGoaded | 2 | 0 | 2 |
| 2401 | param:ImmediateTrigger.AnnounceMax | 2 | 0 | 2 |
| 2402 | param:ImmediateTrigger.ConditionPresent | 2 | 0 | 2 |
| 2403 | param:ImmediateTrigger.ConditionZone | 2 | 0 | 2 |
| 2404 | param:LockInText | 2 | 0 | 2 |
| 2405 | param:LoseLife.ConditionDefined | 2 | 0 | 2 |
| 2406 | param:LoseLife.ForgetOtherTargets | 2 | 0 | 2 |
| 2407 | param:LoseLife.NumCards | 2 | 0 | 2 |
| 2408 | param:LoseLife.RememberTargets | 2 | 0 | 2 |
| 2409 | param:MakeCard.CheckSVar | 2 | 0 | 2 |
| 2410 | param:MakeCard.Choices | 2 | 0 | 2 |
| 2411 | param:MakeCard.Reveal | 2 | 0 | 2 |
| 2412 | param:MakeCard.SVarCompare | 2 | 0 | 2 |
| 2413 | param:MakeCard.TokenCard | 2 | 0 | 2 |
| 2414 | param:MakeCard.WithCounter | 2 | 0 | 2 |
| 2415 | param:MakeCard.WithCounterNum | 2 | 0 | 2 |
| 2416 | param:Manifest.ChoiceZone | 2 | 0 | 2 |
| 2417 | param:Manifest.Choices | 2 | 0 | 2 |
| 2418 | param:Manifest.Shuffle | 2 | 0 | 2 |
| 2419 | param:MoveCounter.TargetsWithSameController | 2 | 0 | 2 |
| 2420 | param:PeekAndReveal.ConditionCheckSVar | 2 | 0 | 2 |
| 2421 | param:Phases.AnyNumber | 2 | 0 | 2 |
| 2422 | param:Play.AnySupportedCard | 2 | 0 | 2 |
| 2423 | param:Play.ConditionDefined | 2 | 0 | 2 |
| 2424 | param:Play.ManaConversion | 2 | 0 | 2 |
| 2425 | param:Play.RandomCopied | 2 | 0 | 2 |
| 2426 | param:Play.ReplaceGraveyardValid | 2 | 0 | 2 |
| 2427 | param:Play.ShowCardToActivator | 2 | 0 | 2 |
| 2428 | param:Play.TargetMin | 2 | 0 | 2 |
| 2429 | param:Pump.LeaveBattlefield | 2 | 0 | 2 |
| 2430 | param:Pump.OptionQuestion | 2 | 0 | 2 |
| 2431 | param:PumpAll.Defined | 2 | 0 | 2 |
| 2432 | param:PutCounter.ConditionNotPresent | 2 | 0 | 2 |
| 2433 | param:PutCounter.ConditionPresent2 | 2 | 0 | 2 |
| 2434 | param:PutCounter.DividedRandomly | 2 | 0 | 2 |
| 2435 | param:PutCounter.ModeCost | 2 | 0 | 2 |
| 2436 | param:PutCounter.RememberCostMana | 2 | 0 | 2 |
| 2437 | param:PutCounter.SVarCompare | 2 | 0 | 2 |
| 2438 | param:PutCounterAll.ConditionCheckSVar | 2 | 0 | 2 |
| 2439 | param:RemoveArtifactTypes | 2 | 0 | 2 |
| 2440 | param:Repeat.ConditionCheckSVar | 2 | 0 | 2 |
| 2441 | param:RepeatEach.ActivationPhases | 2 | 0 | 2 |
| 2442 | param:RepeatEach.ActivationZone | 2 | 0 | 2 |
| 2443 | param:RepeatEach.ConditionSVarCompare | 2 | 0 | 2 |
| 2444 | param:RepeatEach.NextTurnForEachPlayer | 2 | 0 | 2 |
| 2445 | param:RepeatEach.RepeatPlayers:ImprintedOwner | 2 | 0 | 2 |
| 2446 | param:RepeatEach.RepeatPlayers:OppNonTriggeredDefender | 2 | 0 | 2 |
| 2447 | param:RepeatEach.RepeatPlayers:Remembered | 2 | 0 | 2 |
| 2448 | param:RepeatEach.RepeatPlayers:TargetedController | 2 | 0 | 2 |
| 2449 | param:RepeatEach.Zone:Battlefield,Graveyard,Exile,Library,Hand | 2 | 0 | 2 |
| 2450 | param:RevealHand.ImprintRevealed | 2 | 0 | 2 |
| 2451 | param:Sacrifice.ConditionPresent | 2 | 0 | 2 |
| 2452 | param:Sacrifice.OrString | 2 | 0 | 2 |
| 2453 | param:Sacrifice.StrictAmount | 2 | 0 | 2 |
| 2454 | param:Sacrifice.UnlessResolveSubs | 2 | 0 | 2 |
| 2455 | param:Sacrifice.ValidCard | 2 | 0 | 2 |
| 2456 | param:Scry.ValidTgts | 2 | 0 | 2 |
| 2457 | param:Seek.Condition | 2 | 0 | 2 |
| 2458 | param:SetName | 2 | 0 | 2 |
| 2459 | param:SetState.FaceDownPower | 2 | 0 | 2 |
| 2460 | param:SetState.FaceDownSetType | 2 | 0 | 2 |
| 2461 | param:SetState.FaceDownToughness | 2 | 0 | 2 |
| 2462 | param:SetState.PresentCompare | 2 | 0 | 2 |
| 2463 | param:Shuffle.ConditionCheckSVar | 2 | 0 | 2 |
| 2464 | param:StaticCommandCheckSVar | 2 | 0 | 2 |
| 2465 | param:StaticCommandSVarCompare | 2 | 0 | 2 |
| 2466 | param:Tap.ConditionPlayerContains | 2 | 0 | 2 |
| 2467 | param:Tap.ConditionPlayerDefined | 2 | 0 | 2 |
| 2468 | param:Tap.TargetingPlayer | 2 | 0 | 2 |
| 2469 | param:Tap.TargetingPlayerControls | 2 | 0 | 2 |
| 2470 | param:TapAll.TapperController | 2 | 0 | 2 |
| 2471 | param:TargetMin | 2 | 0 | 2 |
| 2472 | param:TargetOnly.ActivationFirstCombat | 2 | 0 | 2 |
| 2473 | param:TargetOnly.Origin | 2 | 0 | 2 |
| 2474 | param:TargetingPlayerControls | 2 | 0 | 2 |
| 2475 | param:TargetsAtRandom | 2 | 0 | 2 |
| 2476 | param:TargetsWithDefinedController | 2 | 0 | 2 |
| 2477 | param:TargetsWithSharedTypes | 2 | 0 | 2 |
| 2478 | param:UntapAll.ActivationPhases | 2 | 0 | 2 |
| 2479 | param:UntapAll.CheckSVar | 2 | 0 | 2 |
| 2480 | param:UntapAll.ModeCost | 2 | 0 | 2 |
| 2481 | param:Vote.EachVote | 2 | 0 | 2 |
| 2482 | param:Vote.VoteMessage | 2 | 0 | 2 |
| 2483 | param:Vote.VotePlayer | 2 | 0 | 2 |
| 2484 | param:Vote.VoteSubAbility | 2 | 0 | 2 |
| 2485 | pump-param:KW.Decayed | 2 | 0 | 2 |
| 2486 | pump-param:KW.Flash | 2 | 0 | 2 |
| 2487 | pump-param:KW.Landwalk:ChosenType | 2 | 0 | 2 |
| 2488 | pump-param:KW.Protection | 2 | 0 | 2 |
| 2489 | pump-param:KW.Protection from white | 2 | 0 | 2 |
| 2490 | pump-param:KW.Rebound | 2 | 0 | 2 |
| 2491 | repeat:Attach.Defined | 2 | 0 | 2 |
| 2492 | repeat:Bookkeeping.ForgetObjects | 2 | 0 | 2 |
| 2493 | repeat:Bookkeeping.ImprintCards | 2 | 0 | 2 |
| 2494 | repeat:ChangeZone.ConditionCheckSVar.expr | 2 | 0 | 2 |
| 2495 | repeat:ChangeZone.Defined | 2 | 0 | 2 |
| 2496 | repeat:ChooseCard.Amount.expr | 2 | 0 | 2 |
| 2497 | repeat:ChooseCard.ForgetChosen | 2 | 0 | 2 |
| 2498 | repeat:ChoosePlayer.Choices | 2 | 0 | 2 |
| 2499 | repeat:CopyPermanent.RememberTokens | 2 | 0 | 2 |
| 2500 | repeat:DamageAll.ValidCards | 2 | 0 | 2 |
| 2501 | repeat:DamageAll.ValidPlayers | 2 | 0 | 2 |
| 2502 | repeat:DelayedTrigger.RememberObjects | 2 | 0 | 2 |
| 2503 | repeat:Discard.NumCards.after-effect | 2 | 0 | 2 |
| 2504 | repeat:Discard.NumCards.expr | 2 | 0 | 2 |
| 2505 | repeat:Draw.ConditionCheckSVar.expr | 2 | 0 | 2 |
| 2506 | repeat:Effect.RememberObjects | 2 | 0 | 2 |
| 2507 | repeat:FlipCoin.Flipper | 2 | 0 | 2 |
| 2508 | repeat:FlipCoin.HeadsSubAbility.expr | 2 | 0 | 2 |
| 2509 | repeat:PutCounter.Placer | 2 | 0 | 2 |
| 2510 | repeat:Sacrifice.RememberSacrificed | 2 | 0 | 2 |
| 2511 | repeat:Token.UnlessPayer | 2 | 0 | 2 |
| 2512 | repeat:TwoPiles.ChosenPile.expr | 2 | 0 | 2 |
| 2513 | repeat:TwoPiles.RememberChosen | 2 | 0 | 2 |
| 2514 | repeat:TwoPiles.UnchosenPile.expr | 2 | 0 | 2 |
| 2515 | replacement:AddCounter | 2 | 0 | 2 |
| 2516 | replacement:AddCounter.HalfCounters | 2 | 0 | 2 |
| 2517 | replacement:DamageDone.DBTrigger | 2 | 0 | 2 |
| 2518 | replacement:DamageDone.DamageEventDmg | 2 | 0 | 2 |
| 2519 | replacement:DamageDone.PreventDamage | 2 | 0 | 2 |
| 2520 | replacement:DamageDone.RedirectDmg | 2 | 0 | 2 |
| 2521 | replacement:DamageDone.SplitDamage | 2 | 0 | 2 |
| 2522 | replacement:Draw.ExileTop | 2 | 0 | 2 |
| 2523 | replacement:GainLife.Draw | 2 | 0 | 2 |
| 2524 | replacement:GainLife.Prevent | 2 | 0 | 2 |
| 2525 | replacement:Moved.DBTap | 2 | 0 | 2 |
| 2526 | replacement:Moved.MoveLibrary | 2 | 0 | 2 |
| 2527 | replacement:TurnFaceUp | 2 | 0 | 2 |
| 2528 | selector:AttachedTo Creature.YouCtrl | 2 | 0 | 2 |
| 2529 | selector:Yanling | 2 | 0 | 2 |
| 2530 | shape:noTarget | 2 | 0 | 2 |
| 2531 | static-param:Continuous.AddAbility.CopySpellAbility | 2 | 0 | 2 |
| 2532 | static-param:Continuous.AddAbility.GainLife | 2 | 0 | 2 |
| 2533 | static-param:Continuous.AddAbility.PumpAll | 2 | 0 | 2 |
| 2534 | static-param:Continuous.CheckSecondSVar | 2 | 0 | 2 |
| 2535 | static-param:Continuous.GainsAbilitiesLimitPerTurn | 2 | 0 | 2 |
| 2536 | static-param:Continuous.GainsTriggerAbsOf | 2 | 0 | 2 |
| 2537 | static-param:Continuous.ManaConversion | 2 | 0 | 2 |
| 2538 | static-param:Continuous.Phases | 2 | 0 | 2 |
| 2539 | static:CantBeActivated:param:Activator | 2 | 0 | 2 |
| 2540 | static:CantBeActivated:param:Phases | 2 | 0 | 2 |
| 2541 | static:CantBeCast:param:cmcGT | 2 | 0 | 2 |
| 2542 | static:CantTarget:source:Spell | 2 | 0 | 2 |
| 2543 | static:CantTarget:zone:Stack | 2 | 0 | 2 |
| 2544 | static:CombatDamageNegatePower | 2 | 0 | 2 |
| 2545 | static:MayLookAt:maylookat:zone.Battlefield | 2 | 0 | 2 |
| 2546 | static:MayLookAt:maylookat:zone.Exile | 2 | 0 | 2 |
| 2547 | static:MayPlay:mayplay:param.ReplaceGraveyard | 2 | 0 | 2 |
| 2548 | static:MayPlay:mayplay:zone.Hand,Graveyard,Exile,Command,Library | 2 | 0 | 2 |
| 2549 | static:MayPlay:valid:ExiledByYou | 2 | 0 | 2 |
| 2550 | static:MayPlay:valid:ThisTurnEnteredFrom_Library | 2 | 0 | 2 |
| 2551 | static:MayPlay:valid:YouDontOwn | 2 | 0 | 2 |
| 2552 | static:RaiseCost:amount:IncreaseCost | 2 | 0 | 2 |
| 2553 | static:ReduceCost:amount:Y | 2 | 0 | 2 |
| 2554 | static:UntapOtherPlayer:zone:Command | 2 | 0 | 2 |
| 2555 | static:mode.CantLoseLife | 2 | 0 | 2 |
| 2556 | static:mode.CantPhaseIn | 2 | 0 | 2 |
| 2557 | static:mode.CantPhaseOut | 2 | 0 | 2 |
| 2558 | static:mode.CantSacrifice | 2 | 0 | 2 |
| 2559 | targets:TargetOnly.Origin | 2 | 0 | 2 |
| 2560 | token-owner:ParentTarget | 2 | 0 | 2 |
| 2561 | token-owner:Player.Opponent+controlsCreature.attacking Player.EnchantedBy | 2 | 0 | 2 |
| 2562 | token-owner:RememberedOwner | 2 | 0 | 2 |
| 2563 | token-owner:TriggeredAttackingPlayer | 2 | 0 | 2 |
| 2564 | token-param:Pawprint | 2 | 0 | 2 |
| 2565 | token-param:TokenColors | 2 | 0 | 2 |
| 2566 | token-param:TokenTypes | 2 | 0 | 2 |
| 2567 | token-param:WithCountersAmount | 2 | 0 | 2 |
| 2568 | token-param:WithCountersType | 2 | 0 | 2 |
| 2569 | trigger-mana:param:IsPresent | 2 | 0 | 2 |
| 2570 | trigger-param:AbilityTriggered.TriggeredOwnAbility | 2 | 0 | 2 |
| 2571 | trigger-param:AbilityTriggered.ValidDestination | 2 | 0 | 2 |
| 2572 | trigger-param:AttackerUnblocked.TriggerZones | 2 | 0 | 2 |
| 2573 | trigger-param:AttackerUnblocked.ValidDefender | 2 | 0 | 2 |
| 2574 | trigger-param:AttackersDeclared.AttackingPlayer | 2 | 0 | 2 |
| 2575 | trigger-param:AttackersDeclared.CheckDefinedPlayer | 2 | 0 | 2 |
| 2576 | trigger-param:AttackersDeclared.OptionalDecider | 2 | 0 | 2 |
| 2577 | trigger-param:AttackersDeclared.PresentDefined | 2 | 0 | 2 |
| 2578 | trigger-param:AttackersDeclared.PresentZone | 2 | 0 | 2 |
| 2579 | trigger-param:ChangesZone.ExcludedOrigins | 2 | 0 | 2 |
| 2580 | trigger-param:ChangesZoneAll.Static | 2 | 0 | 2 |
| 2581 | trigger-param:CounterAddedOnce.IsPresent | 2 | 0 | 2 |
| 2582 | trigger-param:CounterAddedOnce.PresentZone | 2 | 0 | 2 |
| 2583 | trigger-param:CounterAddedOnce.TriggerZones | 2 | 0 | 2 |
| 2584 | trigger-param:DamageDone.ActivationLimit | 2 | 0 | 2 |
| 2585 | trigger-param:DamageDoneOnce.CheckSVar | 2 | 0 | 2 |
| 2586 | trigger-param:DamageDoneOnce.ResolvedLimit | 2 | 0 | 2 |
| 2587 | trigger-param:Phase.APlayerHasMoreLifeThanEachOther | 2 | 0 | 2 |
| 2588 | trigger-param:Phase.EffectZone | 2 | 0 | 2 |
| 2589 | trigger-param:Phase.FirstUpkeepThisGame | 2 | 0 | 2 |
| 2590 | trigger-param:Phase.Hellbent | 2 | 0 | 2 |
| 2591 | trigger-param:Phase.TriggerController | 2 | 0 | 2 |
| 2592 | trigger-param:Phase.UpcomingTurn | 2 | 0 | 2 |
| 2593 | trigger-param:Scry.IsPresent | 2 | 0 | 2 |
| 2594 | trigger-param:Scry.PresentDefined | 2 | 0 | 2 |
| 2595 | trigger-param:SpellCast.CanTargetOtherCondition | 2 | 0 | 2 |
| 2596 | trigger-param:SpellCast.OptionalDecider | 2 | 0 | 2 |
| 2597 | trigger-param:SpellCast.OrderDuplicates | 2 | 0 | 2 |
| 2598 | trigger-param:SpellCast.TargetsValid | 2 | 0 | 2 |
| 2599 | trigger-param:Surveil.ActivationLimit | 2 | 0 | 2 |
| 2600 | trigger-param:Surveil.IsPresent | 2 | 0 | 2 |
| 2601 | trigger-param:Taps.PlayerTurn | 2 | 0 | 2 |
| 2602 | trigger-param:TurnFaceUp.TriggerZones | 2 | 0 | 2 |
| 2603 | trigger-param:Untaps.OneOff | 2 | 0 | 2 |
| 2604 | trigger-param:Untaps.TriggerController | 2 | 0 | 2 |
| 2605 | trigger-valid:Card.Self+HasCounters,Creature.Other+YouCtrl+HasCounters | 2 | 0 | 2 |
| 2606 | trigger-valid:Card.StrictlySelf | 2 | 0 | 2 |
| 2607 | trigger-valid:Card.wasCast+Self | 2 | 0 | 2 |
| 2608 | trigger-valid:Creature.YouDontOwn+YouCtrl | 2 | 0 | 2 |
| 2609 | trigger-valid:Creature.attackingYou | 2 | 0 | 2 |
| 2610 | trigger-valid:Creature.wasDealtExcessDamageThisTurn | 2 | 0 | 2 |
| 2611 | trigger-valid:Instant.NamedCard,Sorcery.NamedCard | 2 | 0 | 2 |
| 2612 | trigger-valid:Player.IsRemembered | 2 | 0 | 2 |
| 2613 | trigger-valid:ValidCard.Card.ExiledWithSourceLKI | 2 | 0 | 2 |
| 2614 | trigger-valid:ValidCard.Creature.YouCtrl+inZoneBattlefield | 2 | 0 | 2 |
| 2615 | trigger-valid:ValidCard.Land.YouCtrl+YouDontOwn | 2 | 0 | 2 |
| 2616 | trigger-valid:ValidCards.Creature.Other+YouCtrl+wasCastFromGraveyard,Creature.Other+YouCtrl+ThisTurnEnteredFrom_Graveyard | 2 | 0 | 2 |
| 2617 | trigger-valid:ValidSource.Instant,Sorcery | 2 | 0 | 2 |
| 2618 | trigger-valid:ValidTarget.Creature.OppCtrl+inZoneBattlefield | 2 | 0 | 2 |
| 2619 | trigger-valid:ValidTarget.Creature.inZoneBattlefield+YouCtrl | 2 | 0 | 2 |
| 2620 | trigger-valid:ValidTarget.You | 2 | 0 | 2 |
| 2621 | trigger:CollectEvidence | 2 | 0 | 2 |
| 2622 | trigger:Discover | 2 | 0 | 2 |
| 2623 | trigger:Milled | 2 | 0 | 2 |
| 2624 | trigger:PhaseOut | 2 | 0 | 2 |
| 2625 | trigger:Saddled | 2 | 0 | 2 |
| 2626 | unless:cost:Draw<1/Player.Activator> | 2 | 0 | 2 |
| 2627 | unless:cost:PayEnergy<8> | 2 | 0 | 2 |
| 2628 | unless:cost:PayEnergy<Y> | 2 | 0 | 2 |
| 2629 | unless:payer:ChosenPlayer | 2 | 0 | 2 |
| 2630 | valid:!TriggeredAttacker | 2 | 0 | 2 |
| 2631 | valid:!TriggeredCard | 2 | 0 | 2 |
| 2632 | valid:AttachedTo Card.IsRemembered | 2 | 0 | 2 |
| 2633 | valid:AttachedTo Card.Self | 2 | 0 | 2 |
| 2634 | valid:AttachedTo Creature.IsRemembered | 2 | 0 | 2 |
| 2635 | valid:AttachedTo You | 2 | 0 | 2 |
| 2636 | valid:BottomLibrary | 2 | 0 | 2 |
| 2637 | valid:CanBeEnchantedBy | 2 | 0 | 2 |
| 2638 | valid:CanEnchantEquippedBy | 2 | 0 | 2 |
| 2639 | valid:ChoosePlayer.ThisTargetedPlayer | 2 | 0 | 2 |
| 2640 | valid:ChosenModeAbzan | 2 | 0 | 2 |
| 2641 | valid:ChosenModeJeskai | 2 | 0 | 2 |
| 2642 | valid:ChosenModeMardu | 2 | 0 | 2 |
| 2643 | valid:ChosenModeSultai | 2 | 0 | 2 |
| 2644 | valid:ChosenModeTemur | 2 | 0 | 2 |
| 2645 | valid:ControlledBy ChoosingPlayer | 2 | 0 | 2 |
| 2646 | valid:ControlledBy DelayTriggerRemembered | 2 | 0 | 2 |
| 2647 | valid:ControllerControlsIsland | 2 | 0 | 2 |
| 2648 | valid:Curse | 2 | 0 | 2 |
| 2649 | valid:EACH Card | 2 | 0 | 2 |
| 2650 | valid:EACH Creature | 2 | 0 | 2 |
| 2651 | valid:EnteredUnder You | 2 | 0 | 2 |
| 2652 | valid:IsRingbearer | 2 | 0 | 2 |
| 2653 | valid:Kraken | 2 | 0 | 2 |
| 2654 | valid:Leviathan | 2 | 0 | 2 |
| 2655 | valid:Octopus | 2 | 0 | 2 |
| 2656 | valid:OwnedBy Player.NotedForStargate | 2 | 0 | 2 |
| 2657 | valid:OwnedBy TriggeredDefendingPlayer | 2 | 0 | 2 |
| 2658 | valid:RememberedPlayerCtrl | 2 | 0 | 2 |
| 2659 | valid:RememberedPlayerOwn | 2 | 0 | 2 |
| 2660 | valid:Serpent | 2 | 0 | 2 |
| 2661 | valid:SharesColorWith | 2 | 0 | 2 |
| 2662 | valid:SharesColorWith MostProminentColor | 2 | 0 | 2 |
| 2663 | valid:Spell | 2 | 0 | 2 |
| 2664 | valid:baseToughnessEQ1 | 2 | 0 | 2 |
| 2665 | valid:blockedByValidThisTurn ParentTarget | 2 | 0 | 2 |
| 2666 | valid:blockedRemembered | 2 | 0 | 2 |
| 2667 | valid:blockingRemembered | 2 | 0 | 2 |
| 2668 | valid:leastPower | 2 | 0 | 2 |
| 2669 | valid:milledThisTurn | 2 | 0 | 2 |
| 2670 | valid:namedHelm of Kaldra | 2 | 0 | 2 |
| 2671 | valid:namedShield of Kaldra | 2 | 0 | 2 |
| 2672 | valid:namedSword of Kaldra | 2 | 0 | 2 |
| 2673 | valid:nonKraken | 2 | 0 | 2 |
| 2674 | valid:nonLeviathan | 2 | 0 | 2 |
| 2675 | valid:nonOctopus | 2 | 0 | 2 |
| 2676 | valid:nonSerpent | 2 | 0 | 2 |
| 2677 | valid:numColorsEQ2 | 2 | 0 | 2 |
| 2678 | valid:powerGEX | 2 | 0 | 2 |
| 2679 | valid:powerGTX | 2 | 0 | 2 |
| 2680 | valid:powerLTZ | 2 | 0 | 2 |
| 2681 | valid:sharesCardTypeWith Remembered | 2 | 0 | 2 |
| 2682 | valid:sharesNameWith TriggeredCard | 2 | 0 | 2 |
| 2683 | valid:stickeredWith Art | 2 | 0 | 2 |
| 2684 | valid:stickeredWith Name | 2 | 0 | 2 |
| 2685 | valid:withoutDouble Strike | 2 | 0 | 2 |
| 2686 | valid:withoutFirst Strike | 2 | 0 | 2 |
| 2687 | zone:Battlefield,Graveyard | 2 | 0 | 2 |
| 2688 | zone:ChangeZone.Destination.(none) | 2 | 0 | 2 |
| 2689 | zone:ChangeZone.Destination.Command | 2 | 0 | 2 |
| 2690 | zone:ChangeZone.Origin.Battlefield,Hand | 2 | 0 | 2 |
| 2691 | zone:ChangeZone.Origin.Graveyard,Hand,Library | 2 | 0 | 2 |
| 2692 | zone:ChangeZone.Origin.Graveyard,Library | 2 | 0 | 2 |
| 2693 | zone:ChangeZone.Origin.Sideboard,Exile | 2 | 0 | 2 |
| 2694 | zone:ChangeZoneAll.Origin.Battlefield,Graveyard | 2 | 0 | 2 |
| 2695 | zone:Continuous.AffectedZone.Hand,Graveyard,Exile,Library,Command,Stack | 2 | 0 | 2 |
| 2696 | zone:Exile | 2 | 0 | 2 |
| 2697 | amount:Y | 1 | 1 | 0 |
| 2698 | api:AdvanceCrank | 1 | 1 | 0 |
| 2699 | api:ChangeSpeed | 1 | 1 | 0 |
| 2700 | api:ExchangeControlVariant | 1 | 1 | 0 |
| 2701 | api:ExchangeTextBox | 1 | 1 | 0 |
| 2702 | api:MultiplePiles | 1 | 1 | 0 |
| 2703 | api:RemoveFromGame | 1 | 1 | 0 |
| 2704 | api:ReverseTurnOrder | 1 | 1 | 0 |
| 2705 | api:RollPlanarDice | 1 | 1 | 0 |
| 2706 | api:TapOrUntapAll | 1 | 1 | 0 |
| 2707 | api:TaporUntapAll | 1 | 1 | 0 |
| 2708 | attach:player | 1 | 1 | 0 |
| 2709 | branch:after-mill | 1 | 1 | 0 |
| 2710 | cda:param.Condition | 1 | 1 | 0 |
| 2711 | condition:after-copyspellability | 1 | 1 | 0 |
| 2712 | condition:after-explore | 1 | 1 | 0 |
| 2713 | condition:after-gainlife | 1 | 1 | 0 |
| 2714 | condition:after-mill | 1 | 1 | 0 |
| 2715 | condition:after-movecounter | 1 | 1 | 0 |
| 2716 | condition:after-putcounterall | 1 | 1 | 0 |
| 2717 | cost:unknown | 1 | 1 | 0 |
| 2718 | count:Chroma | 1 | 1 | 0 |
| 2719 | count:ChromaInGrave | 1 | 1 | 0 |
| 2720 | count:MaxDistinctOnStack | 1 | 1 | 0 |
| 2721 | count:MostCardName | 1 | 1 | 0 |
| 2722 | count:ValidExile,Graveyard | 1 | 1 | 0 |
| 2723 | count:ValidLibrary | 1 | 1 | 0 |
| 2724 | count:ValidSideboard | 1 | 1 | 0 |
| 2725 | count:YourTurns | 1 | 1 | 0 |
| 2726 | defined:Attach.ParentTarget.attacking | 1 | 1 | 0 |
| 2727 | defined:Attach.Valid Dwarf.YouCtrl | 1 | 1 | 0 |
| 2728 | defined:ChangeTargets.ValidStack SpellAbility | 1 | 1 | 0 |
| 2729 | defined:ChangeZone.SacrificedCards | 1 | 1 | 0 |
| 2730 | defined:ChangeZone.Self & Spawner>TriggeredAttackerLKICopy | 1 | 1 | 0 |
| 2731 | defined:ChangeZone.Self.YouOwn | 1 | 1 | 0 |
| 2732 | defined:ChangeZone.Valid Creature.blockedBySource | 1 | 1 | 0 |
| 2733 | defined:ChangeZone.ValidGraveyard Artifact.ThisTurnEnteredFrom_Battlefield,Creature.ThisTurnEnteredFrom_Battlefield,Enchantment.ThisTurnEnteredFrom_Battlefield,Land.ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2734 | defined:ChangeZone.ValidGraveyard Artifact.YouOwn+ThisTurnEnteredFrom_Battlefield,Creature.YouOwn+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2735 | defined:ChangeZone.ValidGraveyard Artifact.YouOwn+ThisTurnEnteredFrom_Battlefield,Creature.YouOwn+ThisTurnEnteredFrom_Battlefield,Land.YouOwn+ThisTurnEnteredFrom_Battlefield,Enchantment.YouOwn+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2736 | defined:ChangeZone.ValidGraveyard Card.YouOwn+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2737 | defined:ChangeZone.ValidGraveyard Creature.!token+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2738 | defined:ChangeZone.ValidGraveyard Creature.YouCtrl+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2739 | defined:ChangeZone.ValidGraveyard Creature.YouOwn+ThisTurnEntered | 1 | 1 | 0 |
| 2740 | defined:ChangeZone.ValidGraveyard Permanent.YouOwn+ThisTurnEnteredFrom_Battlefield | 1 | 1 | 0 |
| 2741 | defined:CopyPermanent.Revealed | 1 | 1 | 0 |
| 2742 | defined:CopyPermanent.Sacrificed | 1 | 1 | 0 |
| 2743 | defined:CopyPermanent.Valid Creature.token+YouCtrl | 1 | 1 | 0 |
| 2744 | defined:CopyPermanent.Valid Permanent.token+YouCtrl | 1 | 1 | 0 |
| 2745 | defined:CopyPermanent.Valid Permanent.token+YouCtrl+ChosenType+ThisTurnEntered | 1 | 1 | 0 |
| 2746 | defined:DamageAll.Player.controlsCreature.White_GE1 | 1 | 1 | 0 |
| 2747 | defined:DealDamage.Player.!MaxSpeed | 1 | 1 | 0 |
| 2748 | defined:DealDamage.TargetedController | 1 | 1 | 0 |
| 2749 | defined:DealDamage.TriggeredAttackers | 1 | 1 | 0 |
| 2750 | defined:Destroy.AttachedBy TriggeredCardLKICopy | 1 | 1 | 0 |
| 2751 | defined:Destroy.Targeted.powerLE0 | 1 | 1 | 0 |
| 2752 | defined:Dig.TriggeredAttackingPlayer | 1 | 1 | 0 |
| 2753 | defined:Discard.NonRememberedController | 1 | 1 | 0 |
| 2754 | defined:Discard.Player.Other | 1 | 1 | 0 |
| 2755 | defined:Draw.NonTriggeredCardController | 1 | 1 | 0 |
| 2756 | defined:Draw.Player.controlsCreature.MultiColor | 1 | 1 | 0 |
| 2757 | defined:Draw.Player.controlsCreature.powerGE4_GE1 | 1 | 1 | 0 |
| 2758 | defined:Draw.Player.controlsPermanent.namedBonder's Ornament | 1 | 1 | 0 |
| 2759 | defined:Draw.TriggeredBlockerController | 1 | 1 | 0 |
| 2760 | defined:Explore.Valid Creature.Merfolk+YouCtrl | 1 | 1 | 0 |
| 2761 | defined:Investigate.Player.withMostTypeCreature | 1 | 1 | 0 |
| 2762 | defined:Investigate.TargetedController | 1 | 1 | 0 |
| 2763 | defined:LoseLife.Opponent.IsCorrupted | 1 | 1 | 0 |
| 2764 | defined:LoseLife.Player.Opponent+IsCorrupted | 1 | 1 | 0 |
| 2765 | defined:LoseLife.Player.Opponent+controlsElf_EQ0 | 1 | 1 | 0 |
| 2766 | defined:LoseLife.TriggeredDefender | 1 | 1 | 0 |
| 2767 | defined:LoseLife.TriggeredSourceSAController | 1 | 1 | 0 |
| 2768 | defined:LosesGame.Player.lifeEQ13 | 1 | 1 | 0 |
| 2769 | defined:Mill.TargetedController | 1 | 1 | 0 |
| 2770 | defined:Mill.TriggeredSourceController | 1 | 1 | 0 |
| 2771 | defined:MultiplyCounter.Valid Creature.Gamma+YouCtrl | 1 | 1 | 0 |
| 2772 | defined:MultiplyCounter.Valid Spider.YouCtrl,Creature.Legendary+YouCtrl | 1 | 1 | 0 |
| 2773 | defined:MultiplyCounter.You | 1 | 1 | 0 |
| 2774 | defined:Phases.TriggeredBlockerLKICopy | 1 | 1 | 0 |
| 2775 | defined:Poison.TargetedController | 1 | 1 | 0 |
| 2776 | defined:Poison.TriggeredBlockerController | 1 | 1 | 0 |
| 2777 | defined:Poison.TriggeredSourceController | 1 | 1 | 0 |
| 2778 | defined:Protection | 1 | 1 | 0 |
| 2779 | defined:Pump.Targeted.Snake | 1 | 1 | 0 |
| 2780 | defined:Pump.Targeted.Vampire | 1 | 1 | 0 |
| 2781 | defined:Pump.TriggeredCardLKICopy | 1 | 1 | 0 |
| 2782 | defined:PutCounter.AttachedBy Returned | 1 | 1 | 0 |
| 2783 | defined:PutCounter.Tapped | 1 | 1 | 0 |
| 2784 | defined:PutCounter.Targeted.Creature | 1 | 1 | 0 |
| 2785 | defined:PutCounter.TriggeredAttackers | 1 | 1 | 0 |
| 2786 | defined:PutCounter.TriggeredCardLKICopy.Spider | 1 | 1 | 0 |
| 2787 | defined:RemoveCounter.TriggeredBlockerLKICopy | 1 | 1 | 0 |
| 2788 | defined:RevealHand.TriggeredDefendingPlayer | 1 | 1 | 0 |
| 2789 | defined:Sacrifice.Player.withMostTypeLand | 1 | 1 | 0 |
| 2790 | defined:Sacrifice.TriggeredCardController | 1 | 1 | 0 |
| 2791 | defined:SacrificeAll.AttachedBy TriggeredCardLKICopy | 1 | 1 | 0 |
| 2792 | defined:TapOrUntap.Equipped | 1 | 1 | 0 |
| 2793 | defined:TapOrUntap.Targeted | 1 | 1 | 0 |
| 2794 | defined:Targeted.nonCreature+nonVehicle | 1 | 1 | 0 |
| 2795 | defined:Valid Creature.Human | 1 | 1 | 0 |
| 2796 | delayed:ChangesZone.Origin | 1 | 1 | 0 |
| 2797 | delayed:RememberObjects.Self & Targeted | 1 | 1 | 0 |
| 2798 | delayed:RememberObjects.Targeted.YouDontCtrl | 1 | 1 | 0 |
| 2799 | dig:revealed-destination | 1 | 1 | 0 |
| 2800 | duration:UntilEndOfCombatYourNextTurn | 1 | 1 | 0 |
| 2801 | expr:PutCounter.Bolster | 1 | 1 | 0 |
| 2802 | expr:PutCounter.Monstrosity | 1 | 1 | 0 |
| 2803 | keyword:Bushido:1 | 1 | 1 | 0 |
| 2804 | keyword:Debuff.Hexproof | 1 | 1 | 0 |
| 2805 | keyword:Debuff.Protection from black | 1 | 1 | 0 |
| 2806 | mana-cost:AddCounter<1/M0M1> | 1 | 1 | 0 |
| 2807 | mana-cost:CollectEvidence<3> | 1 | 1 | 0 |
| 2808 | mana-cost:Exert<1/CARDNAME/this land> | 1 | 1 | 0 |
| 2809 | mana-cost:Exert<1/CARDNAME> | 1 | 1 | 0 |
| 2810 | mana-cost:Exile<1/CARDNAME/this artifact> | 1 | 1 | 0 |
| 2811 | mana-cost:Exile<1/Creature> | 1 | 1 | 0 |
| 2812 | mana-cost:ExileFromGrave<1/CARDNAME> | 1 | 1 | 0 |
| 2813 | mana-cost:ExileFromGrave<7/Card> | 1 | 1 | 0 |
| 2814 | mana-cost:ExileFromHand<1/Card> | 1 | 1 | 0 |
| 2815 | mana-cost:Forage | 1 | 1 | 0 |
| 2816 | mana-cost:PayEnergy<3> | 1 | 1 | 0 |
| 2817 | mana-cost:Q | 1 | 1 | 0 |
| 2818 | mana-cost:RemoveAnyCounter<X1+/P1P1/Artifact> | 1 | 1 | 0 |
| 2819 | mana-cost:Return<1/CARDNAME> | 1 | 1 | 0 |
| 2820 | mana-cost:Sac<1/Creature.Black;Creature.Artifact/black or artifact creature> | 1 | 1 | 0 |
| 2821 | mana-cost:Sac<1/Food> | 1 | 1 | 0 |
| 2822 | mana-cost:Sac<1/Goblin.Other/another Goblin> | 1 | 1 | 0 |
| 2823 | mana-cost:Sac<1/Goblin> | 1 | 1 | 0 |
| 2824 | mana-cost:Sac<1/Permanent.token+namedWood/token named Wood> | 1 | 1 | 0 |
| 2825 | mana-cost:Sac<1/Prism.token/Prism token> | 1 | 1 | 0 |
| 2826 | mana-cost:Sac<1/Saproling> | 1 | 1 | 0 |
| 2827 | mana-cost:Sac<1/Spirit> | 1 | 1 | 0 |
| 2828 | mana-cost:Sac<X/Artifact> | 1 | 1 | 0 |
| 2829 | mana-cost:Sac<X/Goat> | 1 | 1 | 0 |
| 2830 | mana-cost:SubCounter<1/COMPONENT> | 1 | 1 | 0 |
| 2831 | mana-cost:SubCounter<1/ICE> | 1 | 1 | 0 |
| 2832 | mana-cost:SubCounter<1/LOYALTY> | 1 | 1 | 0 |
| 2833 | mana-cost:SubCounter<1/MINING> | 1 | 1 | 0 |
| 2834 | mana-cost:SubCounter<2/CHARGE> | 1 | 1 | 0 |
| 2835 | mana-cost:SubCounter<3/P1P1> | 1 | 1 | 0 |
| 2836 | mana-cost:SubCounter<5/P1P1/NICKNAME> | 1 | 1 | 0 |
| 2837 | mana-cost:SubCounter<X/KI> | 1 | 1 | 0 |
| 2838 | mana-cost:SubCounter<X/P1P1> | 1 | 1 | 0 |
| 2839 | mana-cost:SubCounter<X1+/DREAM/NICKNAME> | 1 | 1 | 0 |
| 2840 | mana-cost:X | 1 | 1 | 0 |
| 2841 | mana-cost:tapXType<1/Artifact.!token/nontoken artifact> | 1 | 1 | 0 |
| 2842 | mana-cost:tapXType<1/Artifact;Creature/artifact or creature> | 1 | 1 | 0 |
| 2843 | mana-cost:tapXType<1/Artifact> | 1 | 1 | 0 |
| 2844 | mana-cost:tapXType<1/Creature.Blue> | 1 | 1 | 0 |
| 2845 | mana-cost:tapXType<1/Creature.Legendary/untapped legendary creature> | 1 | 1 | 0 |
| 2846 | mana-cost:tapXType<1/Creature;Artifact/artifact or creature> | 1 | 1 | 0 |
| 2847 | mana-cost:tapXType<1/Druid> | 1 | 1 | 0 |
| 2848 | mana-cost:tapXType<1/Permanent> | 1 | 1 | 0 |
| 2849 | mana-cost:tapXType<2/Creature> | 1 | 1 | 0 |
| 2850 | mana-cost:tapXType<2/Elf> | 1 | 1 | 0 |
| 2851 | mana-cost:tapXType<2/Food> | 1 | 1 | 0 |
| 2852 | mana-cost:tapXType<2/Permanent.token/token> | 1 | 1 | 0 |
| 2853 | mana-cost:tapXType<3/Creature> | 1 | 1 | 0 |
| 2854 | mana-cost:tapXType<3/Elf> | 1 | 1 | 0 |
| 2855 | mana-cost:untapYType<1/Land.OppCtrl/land> | 1 | 1 | 0 |
| 2856 | mana-produced:Special EnchantedManaCost | 1 | 1 | 0 |
| 2857 | newController:TargetedController | 1 | 1 | 0 |
| 2858 | newController:TriggeredActivator | 1 | 1 | 0 |
| 2859 | param:AddTurn.Activation | 1 | 1 | 0 |
| 2860 | param:AddTurn.Exhaust | 1 | 1 | 0 |
| 2861 | param:AddTurn.PlayerTurn | 1 | 1 | 0 |
| 2862 | param:AddTurn.SkipUntap | 1 | 1 | 0 |
| 2863 | param:Branch.ActivationLimit | 1 | 1 | 0 |
| 2864 | param:Branch.Defined | 1 | 1 | 0 |
| 2865 | param:ChangeZone.Blocking | 1 | 1 | 0 |
| 2866 | param:ChangeZone.Forecast | 1 | 1 | 0 |
| 2867 | param:ChangeZone.MaxTotalTargetPower | 1 | 1 | 0 |
| 2868 | param:ChangeZone.PowerUp | 1 | 1 | 0 |
| 2869 | param:ChangeZone.Secondary | 1 | 1 | 0 |
| 2870 | param:ChangeZone.ShareLandType | 1 | 1 | 0 |
| 2871 | param:CopySpellAbility.ActivationZone | 1 | 1 | 0 |
| 2872 | param:CopySpellAbility.CantCopy | 1 | 1 | 0 |
| 2873 | param:CopySpellAbility.GameActivationLimit | 1 | 1 | 0 |
| 2874 | param:CopySpellAbility.IsPresent | 1 | 1 | 0 |
| 2875 | param:CopySpellAbility.PlayerTurn | 1 | 1 | 0 |
| 2876 | param:CopySpellAbility.SetColor | 1 | 1 | 0 |
| 2877 | param:Counter.Activator | 1 | 1 | 0 |
| 2878 | param:Counter.ConditionSVarCompare | 1 | 1 | 0 |
| 2879 | param:Counter.DestinationChoice | 1 | 1 | 0 |
| 2880 | param:DamageAll.Activation | 1 | 1 | 0 |
| 2881 | param:DamageAll.ActivationLimit | 1 | 1 | 0 |
| 2882 | param:DamageAll.ConditionManaSpent | 1 | 1 | 0 |
| 2883 | param:DamageAll.XColor | 1 | 1 | 0 |
| 2884 | param:DealDamage.CounterNum | 1 | 1 | 0 |
| 2885 | param:DealDamage.GameActivationLimit | 1 | 1 | 0 |
| 2886 | param:DealDamage.NoRedirection | 1 | 1 | 0 |
| 2887 | param:DealDamage.PowerUp | 1 | 1 | 0 |
| 2888 | param:DealDamage.ValidAfterStack | 1 | 1 | 0 |
| 2889 | param:Destroy.ConditionNoDifferentColors | 1 | 1 | 0 |
| 2890 | param:Destroy.ConditionSVarCompare | 1 | 1 | 0 |
| 2891 | param:Destroy.MaxTotalTargetCMC | 1 | 1 | 0 |
| 2892 | param:Destroy.NonBasicSpell | 1 | 1 | 0 |
| 2893 | param:Destroy.PowerUp | 1 | 1 | 0 |
| 2894 | param:Destroy.Radiance | 1 | 1 | 0 |
| 2895 | param:Destroy.TargetsWithEqualToughness | 1 | 1 | 0 |
| 2896 | param:DestroyAll.NoRegenValid | 1 | 1 | 0 |
| 2897 | param:DestroyAll.NonBasicSpell | 1 | 1 | 0 |
| 2898 | param:Dig.Boast | 1 | 1 | 0 |
| 2899 | param:Dig.ChangeType | 1 | 1 | 0 |
| 2900 | param:Dig.ConditionZone | 1 | 1 | 0 |
| 2901 | param:Dig.ForEachColorPair | 1 | 1 | 0 |
| 2902 | param:Discard.Activation | 1 | 1 | 0 |
| 2903 | param:Discard.Activator | 1 | 1 | 0 |
| 2904 | param:Discard.Exhaust | 1 | 1 | 0 |
| 2905 | param:Discard.NonBasicSpell | 1 | 1 | 0 |
| 2906 | param:Discover.RememberDiscovered | 1 | 1 | 0 |
| 2907 | param:Draw.ActivationGameTypes | 1 | 1 | 0 |
| 2908 | param:Draw.AnnounceType | 1 | 1 | 0 |
| 2909 | param:Draw.ConditionManaSpent | 1 | 1 | 0 |
| 2910 | param:Draw.RaiseCost | 1 | 1 | 0 |
| 2911 | param:Draw.TapCreaturesForMana | 1 | 1 | 0 |
| 2912 | param:Draw.ValidAfterStack | 1 | 1 | 0 |
| 2913 | param:Draw.XMax | 1 | 1 | 0 |
| 2914 | param:Effect.RememberObjects.ExiledCards | 1 | 1 | 0 |
| 2915 | param:Fight.TargetsAtRandom | 1 | 1 | 0 |
| 2916 | param:Fight.TargetsWithoutSameCreatureType | 1 | 1 | 0 |
| 2917 | param:GainLife.Announce | 1 | 1 | 0 |
| 2918 | param:GainLife.IsPresent | 1 | 1 | 0 |
| 2919 | param:GameActivationLimit | 1 | 1 | 0 |
| 2920 | param:LoseLife.Boast | 1 | 1 | 0 |
| 2921 | param:LoseLife.CheckSVar | 1 | 1 | 0 |
| 2922 | param:LoseLife.ConditionPresent | 1 | 1 | 0 |
| 2923 | param:MakeCard.AdditionalActivationZone | 1 | 1 | 0 |
| 2924 | param:Mill.Mode | 1 | 1 | 0 |
| 2925 | param:PreventDamage.Activation | 1 | 1 | 0 |
| 2926 | param:PreventDamage.Activator | 1 | 1 | 0 |
| 2927 | param:PreventDamage.AlternateCost | 1 | 1 | 0 |
| 2928 | param:PreventDamage.Radiance | 1 | 1 | 0 |
| 2929 | param:Proliferate.ConditionCheckSVar | 1 | 1 | 0 |
| 2930 | param:Protection.Radiance | 1 | 1 | 0 |
| 2931 | param:Pump.AlternateCost | 1 | 1 | 0 |
| 2932 | param:Pump.Boast | 1 | 1 | 0 |
| 2933 | param:Pump.ConditionPresent2 | 1 | 1 | 0 |
| 2934 | param:Pump.DefinedLandwalk | 1 | 1 | 0 |
| 2935 | param:PumpAll.Boast | 1 | 1 | 0 |
| 2936 | param:PutCounter.ChoiceOptional | 1 | 1 | 0 |
| 2937 | param:PutCounter.Condition | 1 | 1 | 0 |
| 2938 | param:PutCounterAll.PlayerTurn | 1 | 1 | 0 |
| 2939 | param:RearrangeTopOfLibrary.RearrangePlayer | 1 | 1 | 0 |
| 2940 | param:Regenerate.Activation | 1 | 1 | 0 |
| 2941 | param:Regenerate.IsPresent | 1 | 1 | 0 |
| 2942 | param:RememberAnimated | 1 | 1 | 0 |
| 2943 | param:RepeatEach.RepeatPlayers:Player.HasCardsInHand_Card_LTX | 1 | 1 | 0 |
| 2944 | param:RingTemptsYou.ConditionCheckSVar | 1 | 1 | 0 |
| 2945 | param:RingTemptsYou.ConditionPresent | 1 | 1 | 0 |
| 2946 | param:RollDice.ActivationZone | 1 | 1 | 0 |
| 2947 | param:Sacrifice.Boast | 1 | 1 | 0 |
| 2948 | param:Sacrifice.ConditionManaNotSpent | 1 | 1 | 0 |
| 2949 | param:Scry.ConditionZone | 1 | 1 | 0 |
| 2950 | param:Scry.UnlessResolveSubs | 1 | 1 | 0 |
| 2951 | param:SetState.Activation | 1 | 1 | 0 |
| 2952 | param:Surveil.CheckSVar | 1 | 1 | 0 |
| 2953 | param:Surveil.RememberKept | 1 | 1 | 0 |
| 2954 | param:Tap.Boast | 1 | 1 | 0 |
| 2955 | param:TapAll.ConditionCheckSVar | 1 | 1 | 0 |
| 2956 | param:TargetUnique | 1 | 1 | 0 |
| 2957 | param:Untap.Activation | 1 | 1 | 0 |
| 2958 | param:Untap.Boast | 1 | 1 | 0 |
| 2959 | param:Untap.ConditionZone | 1 | 1 | 0 |
| 2960 | param:UntapAll.ConditionManaSpent | 1 | 1 | 0 |
| 2961 | param:UntapAll.ConditionPlayerTurn | 1 | 1 | 0 |
| 2962 | param:WinsGame.ConditionDefined | 1 | 1 | 0 |
| 2963 | produced:Combo ColorID | 1 | 1 | 0 |
| 2964 | produced:Special DoubleManaInPool | 1 | 1 | 0 |
| 2965 | prompt:after-gaincontrol | 1 | 1 | 0 |
| 2966 | prompt:after-seek | 1 | 1 | 0 |
| 2967 | pump-param:KW.Afterlife:1 | 1 | 1 | 0 |
| 2968 | pump-param:KW.Defender | 1 | 1 | 0 |
| 2969 | pump-param:KW.Exalted | 1 | 1 | 0 |
| 2970 | pump-param:KW.Firebending:4 | 1 | 1 | 0 |
| 2971 | pump-param:KW.Firebending:5 | 1 | 1 | 0 |
| 2972 | pump-param:KW.Flanking | 1 | 1 | 0 |
| 2973 | pump-param:KW.Landwalk:Land | 1 | 1 | 0 |
| 2974 | pump-param:KW.Protection:Creature.OppCtrl:creatures your opponents control | 1 | 1 | 0 |
| 2975 | pump-param:KW.Protection:Creature.nonHuman:non-Human creatures. | 1 | 1 | 0 |
| 2976 | pump-param:KW.Protection:Spell.Instant,Spell.Sorcery:instant spells and from sorcery spells | 1 | 1 | 0 |
| 2977 | pump-param:KW.Vanishing | 1 | 1 | 0 |
| 2978 | reflect-valid:Defined.ExiledWith | 1 | 1 | 0 |
| 2979 | reflect-valid:Defined.ValidGraveyard Card.YouOwn | 1 | 1 | 0 |
| 2980 | reflect-valid:Defined.ValidGraveyard Creature.Legendary+YouOwn | 1 | 1 | 0 |
| 2981 | repeat:Animate.Defined | 1 | 1 | 0 |
| 2982 | repeat:Discard.DefinedCards | 1 | 1 | 0 |
| 2983 | repeat:FlipCoin.WinSubAbility.expr | 1 | 1 | 0 |
| 2984 | repeat:Mill.NumCards.after-effect | 1 | 1 | 0 |
| 2985 | replacement:AddCounter.AddOneMoreCounter | 1 | 1 | 0 |
| 2986 | replacement:Cascade.DBLand | 1 | 1 | 0 |
| 2987 | replacement:CopySpell.AddOneMore | 1 | 1 | 0 |
| 2988 | replacement:CreateToken.GenericChoice | 1 | 1 | 0 |
| 2989 | replacement:DamageDone.CountersAndMill | 1 | 1 | 0 |
| 2990 | replacement:DamageDone.DBDraw | 1 | 1 | 0 |
| 2991 | replacement:DamageDone.DBPutCounter | 1 | 1 | 0 |
| 2992 | replacement:DamageDone.Dmg2 | 1 | 1 | 0 |
| 2993 | replacement:DamageDone.DmgEquipped | 1 | 1 | 0 |
| 2994 | replacement:DamageDone.DmgHalfDown | 1 | 1 | 0 |
| 2995 | replacement:DamageDone.DoubleMill | 1 | 1 | 0 |
| 2996 | replacement:DamageDone.Exile | 1 | 1 | 0 |
| 2997 | replacement:DamageDone.ExileTop | 1 | 1 | 0 |
| 2998 | replacement:DamageDone.HarshDmg | 1 | 1 | 0 |
| 2999 | replacement:DamageDone.Healing | 1 | 1 | 0 |
| 3000 | replacement:DamageDone.RollDamage | 1 | 1 | 0 |
| 3001 | replacement:DamageDone.SekkiCounters | 1 | 1 | 0 |
| 3002 | replacement:Destroy.DBRemoveCounter | 1 | 1 | 0 |
| 3003 | replacement:Draw.AbundantChoice | 1 | 1 | 0 |
| 3004 | replacement:Draw.AddCounters | 1 | 1 | 0 |
| 3005 | replacement:Draw.CheckLoseCondition | 1 | 1 | 0 |
| 3006 | replacement:Draw.ChekovChoice | 1 | 1 | 0 |
| 3007 | replacement:Draw.Counter | 1 | 1 | 0 |
| 3008 | replacement:Draw.DBDig | 1 | 1 | 0 |
| 3009 | replacement:Draw.DrawFour | 1 | 1 | 0 |
| 3010 | replacement:Draw.ExileTwo | 1 | 1 | 0 |
| 3011 | replacement:Draw.Reanimate | 1 | 1 | 0 |
| 3012 | replacement:Draw.RepTreasure | 1 | 1 | 0 |
| 3013 | replacement:Draw.RepYouDraw | 1 | 1 | 0 |
| 3014 | replacement:Draw.SanctuaryEffect | 1 | 1 | 0 |
| 3015 | replacement:Draw.Tutor | 1 | 1 | 0 |
| 3016 | replacement:DrawCards.DrawEach | 1 | 1 | 0 |
| 3017 | replacement:DrawCards.DrawPlusOne | 1 | 1 | 0 |
| 3018 | replacement:Explore.Explore1 | 1 | 1 | 0 |
| 3019 | replacement:GainLife.ReplaceGainLife | 1 | 1 | 0 |
| 3020 | replacement:LifeReduced | 1 | 1 | 0 |
| 3021 | replacement:LifeReduced.LoseTwice | 1 | 1 | 0 |
| 3022 | replacement:Mill.MillPlus4 | 1 | 1 | 0 |
| 3023 | replacement:Mill.MillTwice | 1 | 1 | 0 |
| 3024 | replacement:Moved.BarricadePumped | 1 | 1 | 0 |
| 3025 | replacement:Moved.BecomeDino | 1 | 1 | 0 |
| 3026 | replacement:Moved.CamelTapped | 1 | 1 | 0 |
| 3027 | replacement:Moved.ChooseCT | 1 | 1 | 0 |
| 3028 | replacement:Moved.ChooseP | 1 | 1 | 0 |
| 3029 | replacement:Moved.DBCopy | 1 | 1 | 0 |
| 3030 | replacement:Moved.DBCounters | 1 | 1 | 0 |
| 3031 | replacement:Moved.DBPump | 1 | 1 | 0 |
| 3032 | replacement:Moved.DevourCreatsAndWalkers | 1 | 1 | 0 |
| 3033 | replacement:Moved.Discard | 1 | 1 | 0 |
| 3034 | replacement:Moved.DiscardToLibrary | 1 | 1 | 0 |
| 3035 | replacement:Moved.ETBCounters | 1 | 1 | 0 |
| 3036 | replacement:Moved.EnterWithCounters | 1 | 1 | 0 |
| 3037 | replacement:Moved.EnterWithP1P1 | 1 | 1 | 0 |
| 3038 | replacement:Moved.ExileCreature | 1 | 1 | 0 |
| 3039 | replacement:Moved.ExtraCounter | 1 | 1 | 0 |
| 3040 | replacement:Moved.GatherDust | 1 | 1 | 0 |
| 3041 | replacement:Moved.MoldChoice | 1 | 1 | 0 |
| 3042 | replacement:Moved.MoveToBattlefield | 1 | 1 | 0 |
| 3043 | replacement:Moved.MoveToPlay | 1 | 1 | 0 |
| 3044 | replacement:Moved.PlasmaChoice | 1 | 1 | 0 |
| 3045 | replacement:Moved.PounceAdvantage | 1 | 1 | 0 |
| 3046 | replacement:Moved.Reveal | 1 | 1 | 0 |
| 3047 | replacement:Moved.SacBeforeETB | 1 | 1 | 0 |
| 3048 | replacement:Moved.ToExile | 1 | 1 | 0 |
| 3049 | replacement:Moved.ToHand | 1 | 1 | 0 |
| 3050 | replacement:Moved.TrigFlip | 1 | 1 | 0 |
| 3051 | replacement:Moved.TrigSac | 1 | 1 | 0 |
| 3052 | replacement:Planeswalk.DBPlanarScry | 1 | 1 | 0 |
| 3053 | replacement:Proliferate.ProlifTwice | 1 | 1 | 0 |
| 3054 | replacement:RemoveCounter.ReduceLoss | 1 | 1 | 0 |
| 3055 | replacement:RollDice.SwapRoll | 1 | 1 | 0 |
| 3056 | replacement:RollPlanarDice.PlusRoll | 1 | 1 | 0 |
| 3057 | replacement:Scry.Draw | 1 | 1 | 0 |
| 3058 | replacement:Transform.Copy | 1 | 1 | 0 |
| 3059 | replacement:Transform.DBEffect | 1 | 1 | 0 |
| 3060 | replacement:TurnFaceUp.DBAttach | 1 | 1 | 0 |
| 3061 | replacement:TurnFaceUp.DBCopy | 1 | 1 | 0 |
| 3062 | static-param:Continuous.AddAbility.ChooseType | 1 | 1 | 0 |
| 3063 | static-param:Continuous.AddAbility.Counter | 1 | 1 | 0 |
| 3064 | static-param:Continuous.AddAbility.Dig | 1 | 1 | 0 |
| 3065 | static-param:Continuous.AddAbility.FlipCoin | 1 | 1 | 0 |
| 3066 | static-param:Continuous.AddAbility.NameCard | 1 | 1 | 0 |
| 3067 | static-param:Continuous.AddAbility.PreventDamage | 1 | 1 | 0 |
| 3068 | static-param:Continuous.AddNames | 1 | 1 | 0 |
| 3069 | static-param:Continuous.LethalDamageByPower | 1 | 1 | 0 |
| 3070 | static-param:Continuous.RemoveNonManaAbilities | 1 | 1 | 0 |
| 3071 | static:AlternativeCost:cost:Reveal | 1 | 1 | 0 |
| 3072 | static:AlternativeCost:count:NumDamageThisTurn | 1 | 1 | 0 |
| 3073 | static:AlternativeCost:count:SearchedLibrary | 1 | 1 | 0 |
| 3074 | static:AlternativeCost:count:YouCastThisGame | 1 | 1 | 0 |
| 3075 | static:AlternativeCost:valid:Spawn | 1 | 1 | 0 |
| 3076 | static:AlternativeCost:validCard:Creature.Zombie | 1 | 1 | 0 |
| 3077 | static:BlockTapped | 1 | 1 | 0 |
| 3078 | static:CanBlockIfReach | 1 | 1 | 0 |
| 3079 | static:CantBeActivated:valid_sa:Activated.Cycling | 1 | 1 | 0 |
| 3080 | static:CantBeCast:selector:!wasCastFromTheirHand | 1 | 1 | 0 |
| 3081 | static:CantBeCast:selector:AttachedTo Creature | 1 | 1 | 0 |
| 3082 | static:CantBeCast:selector:SharesColorWith LastCastThisTurn | 1 | 1 | 0 |
| 3083 | static:CantBeCast:selector:cmcEQChosen | 1 | 1 | 0 |
| 3084 | static:CantBeCast:selector:hasXCost | 1 | 1 | 0 |
| 3085 | static:CantBeCast:selector:sharesNameWith ExiledWith | 1 | 1 | 0 |
| 3086 | static:CantBeCast:selector:sharesNameWith ValidExile Card.ExiledWithSource | 1 | 1 | 0 |
| 3087 | static:CantChangeLife | 1 | 1 | 0 |
| 3088 | static:CantTransform | 1 | 1 | 0 |
| 3089 | static:CastWithFlash:selector:ThisTurnEntered | 1 | 1 | 0 |
| 3090 | static:CastWithFlash:selector:hasKeywordEnchant:Creature | 1 | 1 | 0 |
| 3091 | static:CastWithFlash:valid_sa:Spell.Hero | 1 | 1 | 0 |
| 3092 | static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Card.IsCommander | 1 | 1 | 0 |
| 3093 | static:CastWithFlash:valid_sa:Spell.IsTargeting Valid Permanent.YouCtrl | 1 | 1 | 0 |
| 3094 | static:CastWithFlash:valid_sa:Spell.XCostLE3 | 1 | 1 | 0 |
| 3095 | static:ColorlessDamageSource | 1 | 1 | 0 |
| 3096 | static:Continuous,CantPlayLand,CantBeCast | 1 | 1 | 0 |
| 3097 | static:Devotion | 1 | 1 | 0 |
| 3098 | static:FlipCoinDoubler | 1 | 1 | 0 |
| 3099 | static:FlipCoinMod | 1 | 1 | 0 |
| 3100 | static:InfectDamage | 1 | 1 | 0 |
| 3101 | static:ManaBurn | 1 | 1 | 0 |
| 3102 | static:MayPlay:valid:hasKeywordFlash | 1 | 1 | 0 |
| 3103 | static:MayPlay:valid:surveilledThisTurn | 1 | 1 | 0 |
| 3104 | static:OptionalAttackCost:param:OptionalAttackCost.IsPresent | 1 | 1 | 0 |
| 3105 | static:RaiseCost:activator:Player.!Active | 1 | 1 | 0 |
| 3106 | static:RaiseCost:valid:faceDown | 1 | 1 | 0 |
| 3107 | static:ReduceCost:valid:AdventureCard | 1 | 1 | 0 |
| 3108 | static:ReduceCost:valid:hasKeywordFlash | 1 | 1 | 0 |
| 3109 | static:ReduceCost:valid:inZoneGraveyard | 1 | 1 | 0 |
| 3110 | static:ReduceCost:valid:nonLemur | 1 | 1 | 0 |
| 3111 | static:ReduceCost:validSpell:Spell.Instant,Spell.Sorcery | 1 | 1 | 0 |
| 3112 | static:ReduceCost:validSpell:Spell.Kicked | 1 | 1 | 0 |
| 3113 | static:SetCost | 1 | 1 | 0 |
| 3114 | static:UntapOtherPlayer:param:IsPresent | 1 | 1 | 0 |
| 3115 | static:mode.CantTransform | 1 | 1 | 0 |
| 3116 | static:mode.IgnoreHexproof | 1 | 1 | 0 |
| 3117 | svar-missing:+X | 1 | 1 | 0 |
| 3118 | svar-missing:Count$ValidGraveyard Card.YouOwn$CardTypes | 1 | 1 | 0 |
| 3119 | targettype:Spell.numTargets EQ1+IsTargeting Self | 1 | 1 | 0 |
| 3120 | token-owner:Player.Other | 1 | 1 | 0 |
| 3121 | token-owner:Player.controlsEnchantment,controlsArtifact | 1 | 1 | 0 |
| 3122 | token-owner:TargetedController | 1 | 1 | 0 |
| 3123 | token-owner:TargetedOrController | 1 | 1 | 0 |
| 3124 | token-param:Activator | 1 | 1 | 0 |
| 3125 | token-param:AnnounceTitle | 1 | 1 | 0 |
| 3126 | token-param:AtEOTCondition | 1 | 1 | 0 |
| 3127 | token-param:ConditionChosenColor | 1 | 1 | 0 |
| 3128 | token-param:ConditionPlayerTurn | 1 | 1 | 0 |
| 3129 | token-param:Forecast | 1 | 1 | 0 |
| 3130 | token-param:Secondary | 1 | 1 | 0 |
| 3131 | token-param:XMax | 1 | 1 | 0 |
| 3132 | trigger-mana:produced:G | 1 | 1 | 0 |
| 3133 | trigger-param:AttackerBlockedByCreature.ValidBlocked | 1 | 1 | 0 |
| 3134 | trigger-param:Attacks.Blessing | 1 | 1 | 0 |
| 3135 | trigger-param:Attacks.DefendingPlayerPoisoned | 1 | 1 | 0 |
| 3136 | trigger-param:ChangesZone.Adamant | 1 | 1 | 0 |
| 3137 | trigger-param:ChangesZone.Blessing | 1 | 1 | 0 |
| 3138 | trigger-param:ChangesZone.CheckDefinedPlayer | 1 | 1 | 0 |
| 3139 | trigger-param:ChangesZone.ConditionYouCastThisTurn | 1 | 1 | 0 |
| 3140 | trigger-param:ChangesZone.Hellbent | 1 | 1 | 0 |
| 3141 | trigger-param:ChangesZone.NotThisAbility | 1 | 1 | 0 |
| 3142 | trigger-param:ChangesZone.Threshold | 1 | 1 | 0 |
| 3143 | trigger-param:ChangesZone.ValidCause | 1 | 1 | 0 |
| 3144 | trigger-param:ChangesZoneAll.FirstTime | 1 | 1 | 0 |
| 3145 | trigger-param:Cycled.FirstTime | 1 | 1 | 0 |
| 3146 | trigger-param:DamageDealtOnce.Delirium | 1 | 1 | 0 |
| 3147 | trigger-param:DamageDone.Blessing | 1 | 1 | 0 |
| 3148 | trigger-param:DamageDone.CheckDefinedPlayer | 1 | 1 | 0 |
| 3149 | trigger-param:DamageDone.Metalcraft | 1 | 1 | 0 |
| 3150 | trigger-param:Drawn.CheckDefinedPlayer | 1 | 1 | 0 |
| 3151 | trigger-param:Drawn.GameActivationLimit | 1 | 1 | 0 |
| 3152 | trigger-param:LandPlayed.NotFirstLand | 1 | 1 | 0 |
| 3153 | trigger-param:LandPlayed.ValidActivatingPlayer | 1 | 1 | 0 |
| 3154 | trigger-param:LifeGained.ResolvedLimit | 1 | 1 | 0 |
| 3155 | trigger-param:LifeLost.ResolvedLimit | 1 | 1 | 0 |
| 3156 | trigger-param:Phase.Blessing | 1 | 1 | 0 |
| 3157 | trigger-param:RingTemptsYou.TriggerZones | 1 | 1 | 0 |
| 3158 | trigger-param:Sacrificed.WhileKeyword | 1 | 1 | 0 |
| 3159 | trigger-param:Scry.TriggerZones | 1 | 1 | 0 |
| 3160 | trigger-param:Surveil.FirstTime | 1 | 1 | 0 |
| 3161 | trigger-param:Taps.IsPresent | 1 | 1 | 0 |
| 3162 | trigger-param:Taps.Teamwork | 1 | 1 | 0 |
| 3163 | trigger-param:TurnFaceUp.ActivationLimit | 1 | 1 | 0 |
| 3164 | trigger-param:TurnFaceUp.PlayerTurn | 1 | 1 | 0 |
| 3165 | trigger-valid:Artifact.YouCtrl,Permanent.Artificer+YouCtrl | 1 | 1 | 0 |
| 3166 | trigger-valid:Card.CostsHybridMana | 1 | 1 | 0 |
| 3167 | trigger-valid:Card.CostsPhyrexianMana | 1 | 1 | 0 |
| 3168 | trigger-valid:Card.Creature+!sharesCreatureTypeWith Valid Creature.YouCtrl+!sharesCreatureTypeWith ValidGraveyard Creature.YouOwn | 1 | 1 | 0 |
| 3169 | trigger-valid:Card.Creature+!sharesCreatureTypeWith ValidLibrary Creature.YouOwn | 1 | 1 | 0 |
| 3170 | trigger-valid:Card.RedSource+YouCtrl | 1 | 1 | 0 |
| 3171 | trigger-valid:Card.Self+dealtCombatDamageThisTurn Player | 1 | 1 | 0 |
| 3172 | trigger-valid:Card.Self+enchanted | 1 | 1 | 0 |
| 3173 | trigger-valid:Card.Self+gotBlockedThisTurn | 1 | 1 | 0 |
| 3174 | trigger-valid:Card.Self+madness | 1 | 1 | 0 |
| 3175 | trigger-valid:Card.Self+sneaked | 1 | 1 | 0 |
| 3176 | trigger-valid:Card.Self+spectacle | 1 | 1 | 0 |
| 3177 | trigger-valid:Card.Self+wasCast+webSlinged | 1 | 1 | 0 |
| 3178 | trigger-valid:Card.Self+wasCastByYou+!wasCastFromYourHand,Creature.YouCtrl+wasCastByYou+!wasCastFromYourHand | 1 | 1 | 0 |
| 3179 | trigger-valid:Card.Self+wasCastFromYourGraveyard | 1 | 1 | 0 |
| 3180 | trigger-valid:Card.Self,Card.Sphinx+Other+YouCtrl | 1 | 1 | 0 |
| 3181 | trigger-valid:Card.Self,Creature.Lhurgoyf+YouCtrl | 1 | 1 | 0 |
| 3182 | trigger-valid:Card.Self,Creature.Other+Ally+YouCtrl | 1 | 1 | 0 |
| 3183 | trigger-valid:Card.Self,Creature.Other+powerLTtoughness+YouCtrl | 1 | 1 | 0 |
| 3184 | trigger-valid:Card.Self,Warrior.Other+YourTeamCtrl | 1 | 1 | 0 |
| 3185 | trigger-valid:Card.Spirit,Card.Arcane | 1 | 1 | 0 |
| 3186 | trigger-valid:Card.ThisTurnEnteredYourHand | 1 | 1 | 0 |
| 3187 | trigger-valid:Card.cmcEQChosen | 1 | 1 | 0 |
| 3188 | trigger-valid:Card.cmcEQChosen,Card.powerEQChosen,Card.toughnessEQChosen | 1 | 1 | 0 |
| 3189 | trigger-valid:Card.cmcEQCount$ChosenNumber | 1 | 1 | 0 |
| 3190 | trigger-valid:Card.hasKeywordConvoke+Other | 1 | 1 | 0 |
| 3191 | trigger-valid:Card.hasKeywordFlash+Other | 1 | 1 | 0 |
| 3192 | trigger-valid:Card.nonCreature+cmcLTX | 1 | 1 | 0 |
| 3193 | trigger-valid:Creature.EnchantedBy,Creature.YouCtrl+modified+!EnchantedBy | 1 | 1 | 0 |
| 3194 | trigger-valid:Creature.EnchantedPlayerCtrl | 1 | 1 | 0 |
| 3195 | trigger-valid:Creature.IsSuspected+YouCtrl | 1 | 1 | 0 |
| 3196 | trigger-valid:Creature.Kithkin+YouOwn+attacking,Creature.Elf+YouOwn+attacking | 1 | 1 | 0 |
| 3197 | trigger-valid:Creature.Legendary+HasCounters | 1 | 1 | 0 |
| 3198 | trigger-valid:Creature.OppCtrl+DamagedBy | 1 | 1 | 0 |
| 3199 | trigger-valid:Creature.OppCtrl+HasCounters | 1 | 1 | 0 |
| 3200 | trigger-valid:Creature.OppCtrl+NotedType | 1 | 1 | 0 |
| 3201 | trigger-valid:Creature.Other+attackingAlone,Creature.Other+blockingAlone | 1 | 1 | 0 |
| 3202 | trigger-valid:Creature.Other+modified+YouCtrl | 1 | 1 | 0 |
| 3203 | trigger-valid:Creature.Pegasus,Creature.Unicorn,Creature.Horse | 1 | 1 | 0 |
| 3204 | trigger-valid:Creature.YouCtrl+!token+HasCounters | 1 | 1 | 0 |
| 3205 | trigger-valid:Creature.YouCtrl+Other+namedGladewalker Ritualist | 1 | 1 | 0 |
| 3206 | trigger-valid:Creature.YouCtrl+Other+wasCastFromGraveyardByYou,Card.Self+wasCastFromGraveyardByYou | 1 | 1 | 0 |
| 3207 | trigger-valid:Creature.YouCtrl+modified+!token | 1 | 1 | 0 |
| 3208 | trigger-valid:Creature.YouCtrl+powerGTX+Other | 1 | 1 | 0 |
| 3209 | trigger-valid:Creature.YouOwn+YouCtrl+Other+wasCastFromGraveyard | 1 | 1 | 0 |
| 3210 | trigger-valid:Creature.enchanted+YouCtrl,Creature.Enchantment+YouCtrl | 1 | 1 | 0 |
| 3211 | trigger-valid:Creature.powerGTX | 1 | 1 | 0 |
| 3212 | trigger-valid:Creature.wasCastByYou+YouCtrl | 1 | 1 | 0 |
| 3213 | trigger-valid:Creature.withFlying+DamagedBy | 1 | 1 | 0 |
| 3214 | trigger-valid:Doctor,Creature.withDoctor's companion | 1 | 1 | 0 |
| 3215 | trigger-valid:Instant.Adventure,Sorcery.Adventure | 1 | 1 | 0 |
| 3216 | trigger-valid:Instant.YouCtrl+wasCastFromYourGraveyard,Sorcery.YouCtrl+wasCastFromYourGraveyard | 1 | 1 | 0 |
| 3217 | trigger-valid:Instant.wasCastFromYourLibrary,Sorcery.wasCastFromYourLibrary | 1 | 1 | 0 |
| 3218 | trigger-valid:Land.EnchantedPlayerCtrl | 1 | 1 | 0 |
| 3219 | trigger-valid:Land.OppCtrl+ControllerControlsMoreLand | 1 | 1 | 0 |
| 3220 | trigger-valid:Permanent.Artificer+YouCtrl | 1 | 1 | 0 |
| 3221 | trigger-valid:Permanent.Outlaw+YouCtrl+Other | 1 | 1 | 0 |
| 3222 | trigger-valid:Player.attackedYouTheirLastTurn | 1 | 1 | 0 |
| 3223 | trigger-valid:Spell.Instant+YouCtrl+Red,Spell.Sorcery+YouCtrl+Red,Planeswalker.YouCtrl+Red | 1 | 1 | 0 |
| 3224 | trigger-valid:Spell.Instant+YouCtrl,Spell.Sorcery+YouCtrl,Card.Self | 1 | 1 | 0 |
| 3225 | trigger-valid:ValidCard.Permanent.YouCtrl+inRealZoneBattlefield | 1 | 1 | 0 |
| 3226 | trigger-valid:ValidCards.Creature.YouCtrl+!token+!wasCast,Creature.YouCtrl+!token+CastSa Spell.ManaSpent EQ0 | 1 | 1 | 0 |
| 3227 | trigger-valid:ValidTarget.Creature.YouCtrl+inZoneBattlefield,Planeswalker.YouCtrl+inZoneBattlefield | 1 | 1 | 0 |
| 3228 | trigger-valid:ValidTarget.Creature.YouCtrl+inZoneBattlefield,Spell.Creature+YouCtrl | 1 | 1 | 0 |
| 3229 | trigger-valid:Warrior.Other+YourTeamCtrl | 1 | 1 | 0 |
| 3230 | trigger-valid:Zombie.YouCtrl+powerNOTbasePower,Mutant.YouCtrl+powerNOTbasePower | 1 | 1 | 0 |
| 3231 | trigger:AttackerUnblockedOnce | 1 | 1 | 0 |
| 3232 | trigger:BecomesSaddled | 1 | 1 | 0 |
| 3233 | trigger:BlockersDeclared | 1 | 1 | 0 |
| 3234 | trigger:Championed | 1 | 1 | 0 |
| 3235 | trigger:DamagePreventedOnce | 1 | 1 | 0 |
| 3236 | trigger:Devoured | 1 | 1 | 0 |
| 3237 | trigger:ElementalBend | 1 | 1 | 0 |
| 3238 | trigger:ExcessDamageAll | 1 | 1 | 0 |
| 3239 | trigger:Fight | 1 | 1 | 0 |
| 3240 | trigger:GiveGift | 1 | 1 | 0 |
| 3241 | trigger:ManaAdded | 1 | 1 | 0 |
| 3242 | trigger:ManifestDread | 1 | 1 | 0 |
| 3243 | trigger:Mentored | 1 | 1 | 0 |
| 3244 | trigger:PayEcho | 1 | 1 | 0 |
| 3245 | trigger:PayLife | 1 | 1 | 0 |
| 3246 | trigger:Stationed | 1 | 1 | 0 |
| 3247 | unless:cost:1 PayLife<1> | 1 | 1 | 0 |
| 3248 | unless:cost:1 PayLife<3> | 1 | 1 | 0 |
| 3249 | unless:cost:AddCounter<1/M1M1> | 1 | 1 | 0 |
| 3250 | unless:cost:AddCounter<1/P1P1/CARDNAME> | 1 | 1 | 0 |
| 3251 | unless:cost:AddCounter<1/P1P1/Creature.OppCtrl/creature an opponent controls> | 1 | 1 | 0 |
| 3252 | unless:cost:AddCounter<1/Stun/Card.targetedBy/stun counter on targeted creature> | 1 | 1 | 0 |
| 3253 | unless:cost:AddMana<1/R> | 1 | 1 | 0 |
| 3254 | unless:cost:B PayLife<1> | 1 | 1 | 0 |
| 3255 | unless:cost:Behold<1/Elf> | 1 | 1 | 0 |
| 3256 | unless:cost:Blight<2> | 1 | 1 | 0 |
| 3257 | unless:cost:DamageYou<2> | 1 | 1 | 0 |
| 3258 | unless:cost:DamageYou<5> | 1 | 1 | 0 |
| 3259 | unless:cost:DamageYou<6> | 1 | 1 | 0 |
| 3260 | unless:cost:DefinedCost_Remembered_Minus2 | 1 | 1 | 0 |
| 3261 | unless:cost:Discard<1/Hand> | 1 | 1 | 0 |
| 3262 | unless:cost:Draw<1/Player.TriggeredPlayer> | 1 | 1 | 0 |
| 3263 | unless:cost:ExileAnyGrave<1/Card.TriggeredNewCard> | 1 | 1 | 0 |
| 3264 | unless:cost:ExileFromGrave<1/All> | 1 | 1 | 0 |
| 3265 | unless:cost:ExileFromGrave<1/Card.Historic> | 1 | 1 | 0 |
| 3266 | unless:cost:ExileFromGrave<4/Card.namedDragon's Approach> ExileFromStack<1/Card.Self> | 1 | 1 | 0 |
| 3267 | unless:cost:ExileFromGrave<4/Card.namedSphinx's Approach> ExileFromStack<1/Card.Self> | 1 | 1 | 0 |
| 3268 | unless:cost:GainLife<1/Player.Opponent> | 1 | 1 | 0 |
| 3269 | unless:cost:Mandatory ExileFromGrave<2/Card> | 1 | 1 | 0 |
| 3270 | unless:cost:Mandatory PayEnergy<2> | 1 | 1 | 0 |
| 3271 | unless:cost:PayLife<2> | 1 | 1 | 0 |
| 3272 | unless:cost:PutCardToLibFromGrave<1/-1/Card> | 1 | 1 | 0 |
| 3273 | unless:cost:PutCardToLibFromSameGrave<2/-1/Card> | 1 | 1 | 0 |
| 3274 | unless:cost:Return<1/Artifact> | 1 | 1 | 0 |
| 3275 | unless:cost:Return<1/Forest.untapped/untapped Forest> | 1 | 1 | 0 |
| 3276 | unless:cost:Return<1/Island.untapped+YouCtrl/untapped Island you control> | 1 | 1 | 0 |
| 3277 | unless:cost:Return<1/Island.untapped/untapped Island> | 1 | 1 | 0 |
| 3278 | unless:cost:Return<1/Mountain.untapped/untapped Mountain> | 1 | 1 | 0 |
| 3279 | unless:cost:Return<1/Plains.untapped/untapped Plains> | 1 | 1 | 0 |
| 3280 | unless:cost:Return<1/Swamp.untapped/untapped Swamp> | 1 | 1 | 0 |
| 3281 | unless:cost:Return<2/Forest> | 1 | 1 | 0 |
| 3282 | unless:cost:Return<3/Land.Basic> | 1 | 1 | 0 |
| 3283 | unless:cost:Reveal<1/Creature.Dinosaur> | 1 | 1 | 0 |
| 3284 | unless:cost:Sac<1/Artifact;Creature/artifact or creature> | 1 | 1 | 0 |
| 3285 | unless:cost:Sac<1/CARDNAME> 2 G G | 1 | 1 | 0 |
| 3286 | unless:cost:Sac<1/Card.token;Artifact;Enchantment/artifact, enchantment, or token> | 1 | 1 | 0 |
| 3287 | unless:cost:Sac<1/Permanent.nonLand+targetedBy/targeted nonland permanent> | 1 | 1 | 0 |
| 3288 | unless:cost:Sac<3/Creature> PayLife<3> Draw<3/Player.targetedBy> | 1 | 1 | 0 |
| 3289 | unless:cost:SubCounter<2/OIL> | 1 | 1 | 0 |
| 3290 | unless:cost:Waterbend<2> | 1 | 1 | 0 |
| 3291 | unless:cost:X:count:Devotion | 1 | 1 | 0 |
| 3292 | unless:cost:X:count:Teamwork | 1 | 1 | 0 |
| 3293 | unless:cost:X:valid:sharesNameWith TriggeredCard | 1 | 1 | 0 |
| 3294 | unless:cost:Z:valid:namedRune Snag | 1 | 1 | 0 |
| 3295 | unless:cost:tapXType<1/Artifact;Land/artifact or land> | 1 | 1 | 0 |
| 3296 | unless:cost:tapXType<1/Permanent> | 1 | 1 | 0 |
| 3297 | unless:cost:tapXType<2/Creature;Treasure/creatures and/or Treasures> | 1 | 1 | 0 |
| 3298 | valid:!AllColors | 1 | 1 | 0 |
| 3299 | valid:!Historic | 1 | 1 | 0 |
| 3300 | valid:!Legendary | 1 | 1 | 0 |
| 3301 | valid:!TriggeredNewCard | 1 | 1 | 0 |
| 3302 | valid:!dealtCombatDamagetoAny | 1 | 1 | 0 |
| 3303 | valid:!equalPT | 1 | 1 | 0 |
| 3304 | valid:!hasManaAbility | 1 | 1 | 0 |
| 3305 | valid:!namedClever Conjurer | 1 | 1 | 0 |
| 3306 | valid:!namedDutiful Replicator | 1 | 1 | 0 |
| 3307 | valid:!numColorsEQ2 | 1 | 1 | 0 |
| 3308 | valid:!sharesCardTypeWith Remembered | 1 | 1 | 0 |
| 3309 | valid:!sharesCreatureTypeWith Convoked | 1 | 1 | 0 |
| 3310 | valid:!sharesCreatureTypeWith Valid Creature.YouCtrl | 1 | 1 | 0 |
| 3311 | valid:!sharesLandTypeWith Valid Land.YouCtrl | 1 | 1 | 0 |
| 3312 | valid:!wasCast | 1 | 1 | 0 |
| 3313 | valid:AttachedTo Card.EnchantedBy | 1 | 1 | 0 |
| 3314 | valid:AttachedTo ParentTarget | 1 | 1 | 0 |
| 3315 | valid:Aurochs | 1 | 1 | 0 |
| 3316 | valid:Blinkmoth | 1 | 1 | 0 |
| 3317 | valid:BottomGraveyard | 1 | 1 | 0 |
| 3318 | valid:Centaur | 1 | 1 | 0 |
| 3319 | valid:ControlledBy Player.wasDealtCombatDamageThisTurnBy Creature.Pirate GE3 | 1 | 1 | 0 |
| 3320 | valid:ControlledBy TriggeredSourceSAController | 1 | 1 | 0 |
| 3321 | valid:ControllerControlsLand_LE3 | 1 | 1 | 0 |
| 3322 | valid:EACH Aura & Equipment | 1 | 1 | 0 |
| 3323 | valid:EACH Forest & Plains | 1 | 1 | 0 |
| 3324 | valid:EACH Instant & Sorcery | 1 | 1 | 0 |
| 3325 | valid:EACH Island & Swamp & Mountain | 1 | 1 | 0 |
| 3326 | valid:EACH Plains & Island & Swamp & Mountain | 1 | 1 | 0 |
| 3327 | valid:EACH Zombie & Swamp | 1 | 1 | 0 |
| 3328 | valid:Elder | 1 | 1 | 0 |
| 3329 | valid:EnchantedBy Aura.Other | 1 | 1 | 0 |
| 3330 | valid:EnteredSinceYourLastTurn | 1 | 1 | 0 |
| 3331 | valid:Halfling | 1 | 1 | 0 |
| 3332 | valid:HasDevoured | 1 | 1 | 0 |
| 3333 | valid:Klingon | 1 | 1 | 0 |
| 3334 | valid:Kor | 1 | 1 | 0 |
| 3335 | valid:Lhurgoyf | 1 | 1 | 0 |
| 3336 | valid:Minion | 1 | 1 | 0 |
| 3337 | valid:MostProminentColor black | 1 | 1 | 0 |
| 3338 | valid:MostProminentColor blue | 1 | 1 | 0 |
| 3339 | valid:MostProminentColor green | 1 | 1 | 0 |
| 3340 | valid:MostProminentColor red | 1 | 1 | 0 |
| 3341 | valid:MostProminentColor white | 1 | 1 | 0 |
| 3342 | valid:Mount | 1 | 1 | 0 |
| 3343 | valid:Mouse | 1 | 1 | 0 |
| 3344 | valid:Nightstalker | 1 | 1 | 0 |
| 3345 | valid:NotedColor | 1 | 1 | 0 |
| 3346 | valid:NotedNameSmugglerCaptain | 1 | 1 | 0 |
| 3347 | valid:NotedTypes | 1 | 1 | 0 |
| 3348 | valid:OppProtect | 1 | 1 | 0 |
| 3349 | valid:Opponent.wasDealtDamageThisGameBy Self | 1 | 1 | 0 |
| 3350 | valid:Other.YouOwn | 1 | 1 | 0 |
| 3351 | valid:Pegasus | 1 | 1 | 0 |
| 3352 | valid:Player.LostLifeThisTurn | 1 | 1 | 0 |
| 3353 | valid:Player.attackedWithCreaturesThisTurn | 1 | 1 | 0 |
| 3354 | valid:Player.wasDealtDamageThisTurnBySource | 1 | 1 | 0 |
| 3355 | valid:ProtectedBy TriggeredTarget | 1 | 1 | 0 |
| 3356 | valid:Rabbit | 1 | 1 | 0 |
| 3357 | valid:Scarecrow | 1 | 1 | 0 |
| 3358 | valid:SecondSpellCastThisTurn | 1 | 1 | 0 |
| 3359 | valid:SharesCMCWith Discarded | 1 | 1 | 0 |
| 3360 | valid:SharesColorWith Valid Creature.Legendary | 1 | 1 | 0 |
| 3361 | valid:Spawn | 1 | 1 | 0 |
| 3362 | valid:TopGraveyard | 1 | 1 | 0 |
| 3363 | valid:Villain | 1 | 1 | 0 |
| 3364 | valid:activated | 1 | 1 | 0 |
| 3365 | valid:attackedBattleThisTurn | 1 | 1 | 0 |
| 3366 | valid:attackingSame | 1 | 1 | 0 |
| 3367 | valid:blockedValidThisTurn Card.StrictlySelf | 1 | 1 | 0 |
| 3368 | valid:blockingEnchanted | 1 | 1 | 0 |
| 3369 | valid:blockingSelf | 1 | 1 | 0 |
| 3370 | valid:blockingTriggeredAttacker | 1 | 1 | 0 |
| 3371 | valid:canProduceManaColor Colorless | 1 | 1 | 0 |
| 3372 | valid:countersReceivedThisTurn_GE1_P1P1_You | 1 | 1 | 0 |
| 3373 | valid:counters_GT9_P1P1 | 1 | 1 | 0 |
| 3374 | valid:counters_LTX_P1P1 | 1 | 1 | 0 |
| 3375 | valid:dealtCombatDamageThisTurn You | 1 | 1 | 0 |
| 3376 | valid:greatestPower | 1 | 1 | 0 |
| 3377 | valid:hasAbility Activated.hasTapCost | 1 | 1 | 0 |
| 3378 | valid:hasKeywordEnchant:Creature | 1 | 1 | 0 |
| 3379 | valid:hasKeywordLandwalk:Island | 1 | 1 | 0 |
| 3380 | valid:leastPowerControlledByTriggeredDefendingPlayer | 1 | 1 | 0 |
| 3381 | valid:lowestCMC | 1 | 1 | 0 |
| 3382 | valid:namedAvarax | 1 | 1 | 0 |
| 3383 | valid:namedBaloth Packhunter | 1 | 1 | 0 |
| 3384 | valid:namedCharmed Stray | 1 | 1 | 0 |
| 3385 | valid:namedDaru Cavalier | 1 | 1 | 0 |
| 3386 | valid:namedElvish Clancaller | 1 | 1 | 0 |
| 3387 | valid:namedEmbermage Goblin | 1 | 1 | 0 |
| 3388 | valid:namedEmpyrial Archangel | 1 | 1 | 0 |
| 3389 | valid:namedGary Clone | 1 | 1 | 0 |
| 3390 | valid:namedGenasi Enforcers | 1 | 1 | 0 |
| 3391 | valid:namedGenasi Rabble-Rouser | 1 | 1 | 0 |
| 3392 | valid:namedGigantiform | 1 | 1 | 0 |
| 3393 | valid:namedGoblin Tutor | 1 | 1 | 0 |
| 3394 | valid:namedGodsire | 1 | 1 | 0 |
| 3395 | valid:namedGroffskithur | 1 | 1 | 0 |
| 3396 | valid:namedGrowth-Chamber Guardian | 1 | 1 | 0 |
| 3397 | valid:namedHellkite Overlord | 1 | 1 | 0 |
| 3398 | valid:namedHowling Wolf | 1 | 1 | 0 |
| 3399 | valid:namedInfectious Bloodlust | 1 | 1 | 0 |
| 3400 | valid:namedLlanowar Sentinel | 1 | 1 | 0 |
| 3401 | valid:namedMagitek Infantry | 1 | 1 | 0 |
| 3402 | valid:namedMyr Servitor | 1 | 1 | 0 |
| 3403 | valid:namedNesting Wurm | 1 | 1 | 0 |
| 3404 | valid:namedPack Mastiff | 1 | 1 | 0 |
| 3405 | valid:namedPlague Rats | 1 | 1 | 0 |
| 3406 | valid:namedPrince of Thralls | 1 | 1 | 0 |
| 3407 | valid:namedRelentless Rats | 1 | 1 | 0 |
| 3408 | valid:namedScreaming Seahawk | 1 | 1 | 0 |
| 3409 | valid:namedSeven Dwarves | 1 | 1 | 0 |
| 3410 | valid:namedSkyshroud Sentinel | 1 | 1 | 0 |
| 3411 | valid:namedSphinx Sovereign | 1 | 1 | 0 |
| 3412 | valid:namedSquadron Hawk | 1 | 1 | 0 |
| 3413 | valid:namedTempest Hawk | 1 | 1 | 0 |
| 3414 | valid:namedTimberpack Wolf | 1 | 1 | 0 |
| 3415 | valid:namedTrustworthy Scout | 1 | 1 | 0 |
| 3416 | valid:namedVecna | 1 | 1 | 0 |
| 3417 | valid:namedViashivan Dragon | 1 | 1 | 0 |
| 3418 | valid:namedWastes | 1 | 1 | 0 |
| 3419 | valid:namedWelkin Hawk | 1 | 1 | 0 |
| 3420 | valid:namedWhisper Squad | 1 | 1 | 0 |
| 3421 | valid:namedWirefly | 1 | 1 | 0 |
| 3422 | valid:namedWretched Throng | 1 | 1 | 0 |
| 3423 | valid:nonAvatar | 1 | 1 | 0 |
| 3424 | valid:nonFox | 1 | 1 | 0 |
| 3425 | valid:nonGod | 1 | 1 | 0 |
| 3426 | valid:nonMount | 1 | 1 | 0 |
| 3427 | valid:nonPilot | 1 | 1 | 0 |
| 3428 | valid:nonSalamander | 1 | 1 | 0 |
| 3429 | valid:nonSpider | 1 | 1 | 0 |
| 3430 | valid:powerLTCount$CardPower | 1 | 1 | 0 |
| 3431 | valid:setATQ | 1 | 1 | 0 |
| 3432 | valid:setHML | 1 | 1 | 0 |
| 3433 | valid:sharesCardTypeWith Sacrificed | 1 | 1 | 0 |
| 3434 | valid:sharesCardTypeWith TriggeredCard | 1 | 1 | 0 |
| 3435 | valid:sharesControllerWith | 1 | 1 | 0 |
| 3436 | valid:sharesCreatureTypeWith Enchanted | 1 | 1 | 0 |
| 3437 | valid:sharesCreatureTypeWith TriggeredAttacker | 1 | 1 | 0 |
| 3438 | valid:sharesCreatureTypeWith TriggeredCardLKICopy | 1 | 1 | 0 |
| 3439 | valid:sharesCreatureTypeWithAll Tapped | 1 | 1 | 0 |
| 3440 | valid:sharesNameWith Battlefield | 1 | 1 | 0 |
| 3441 | valid:sharesNameWith Sacrificed | 1 | 1 | 0 |
| 3442 | valid:sharesNameWith Valid Creature.YouCtrl | 1 | 1 | 0 |
| 3443 | valid:sharesNameWith ValidExile Card.ExiledWithSource | 1 | 1 | 0 |
| 3444 | valid:sharesNameWith YourGraveyard | 1 | 1 | 0 |
| 3445 | valid:totalPT_EQX | 1 | 1 | 0 |
| 3446 | valid:withLevel up | 1 | 1 | 0 |
| 3447 | zone:Continuous.AffectedZone.Battlefield,Library | 1 | 1 | 0 |
| 3448 | zone:Continuous.AffectedZone.Battlefield,Stack | 1 | 1 | 0 |
| 3449 | zone:Continuous.AffectedZone.Hand,Library,Graveyard,Exile,Command,Stack | 1 | 1 | 0 |
| 3450 | api:ChangeX | 1 | 0 | 1 |
| 3451 | api:ChooseSector | 1 | 0 | 1 |
| 3452 | api:ExchangeZone | 1 | 0 | 1 |
| 3453 | api:ManaReflected | 1 | 0 | 1 |
| 3454 | api:PermanentNoncreature | 1 | 0 | 1 |
| 3455 | api:RemoveFromMatch | 1 | 0 | 1 |
| 3456 | api:RestartGame | 1 | 0 | 1 |
| 3457 | attach:curse | 1 | 0 | 1 |
| 3458 | branch:after-choosecard | 1 | 0 | 1 |
| 3459 | branch:after-choosetype | 1 | 0 | 1 |
| 3460 | branch:after-dealdamage | 1 | 0 | 1 |
| 3461 | branch:after-dig | 1 | 0 | 1 |
| 3462 | branch:after-diguntil | 1 | 0 | 1 |
| 3463 | branch:after-effect | 1 | 0 | 1 |
| 3464 | branch:after-peekandreveal | 1 | 0 | 1 |
| 3465 | branch:after-rearrangetopoflibrary | 1 | 0 | 1 |
| 3466 | branch:after-sacrifice | 1 | 0 | 1 |
| 3467 | branch:after-scry | 1 | 0 | 1 |
| 3468 | branch:after-seek | 1 | 0 | 1 |
| 3469 | cda:param.ExcludeZone | 1 | 0 | 1 |
| 3470 | cda:param.RemoveCardTypes | 1 | 0 | 1 |
| 3471 | choose:type-CreatureInTargetedDeck | 1 | 0 | 1 |
| 3472 | choose:type-Nonbasic Land | 1 | 0 | 1 |
| 3473 | choose:type-Planeswalker | 1 | 0 | 1 |
| 3474 | choosecard:zone.Command,Battlefield | 1 | 0 | 1 |
| 3475 | choosecard:zone.Graveyard,Exile | 1 | 0 | 1 |
| 3476 | choosecard:zone.Hand,Library | 1 | 0 | 1 |
| 3477 | choosecard:zone.None | 1 | 0 | 1 |
| 3478 | clonetarget:ChosenCard | 1 | 0 | 1 |
| 3479 | clonetarget:ThisTargetedCard | 1 | 0 | 1 |
| 3480 | clonetarget:TriggeredTargetLKICopy | 1 | 0 | 1 |
| 3481 | condition:Add one mana of any color chosen as you drafted cards named CARDNAME. | 1 | 0 | 1 |
| 3482 | condition:Monarch | 1 | 0 | 1 |
| 3483 | condition:after-addorremovecounter | 1 | 0 | 1 |
| 3484 | condition:after-alterattribute | 1 | 0 | 1 |
| 3485 | condition:after-animateall | 1 | 0 | 1 |
| 3486 | condition:after-clone | 1 | 0 | 1 |
| 3487 | condition:after-connive | 1 | 0 | 1 |
| 3488 | condition:after-counter | 1 | 0 | 1 |
| 3489 | condition:after-diguntil | 1 | 0 | 1 |
| 3490 | condition:after-effect | 1 | 0 | 1 |
| 3491 | condition:after-makecard | 1 | 0 | 1 |
| 3492 | condition:after-play | 1 | 0 | 1 |
| 3493 | condition:after-regenerate | 1 | 0 | 1 |
| 3494 | condition:after-rolldice | 1 | 0 | 1 |
| 3495 | condition:after-tap | 1 | 0 | 1 |
| 3496 | count:Collected | 1 | 0 | 1 |
| 3497 | count:CreaturesAttackedThisTurn | 1 | 0 | 1 |
| 3498 | count:DifferentCounterKinds_Creature | 1 | 0 | 1 |
| 3499 | count:Enchanted | 1 | 0 | 1 |
| 3500 | count:ManaPool:green | 1 | 0 | 1 |
| 3501 | count:MaxSameStoredRolls | 1 | 0 | 1 |
| 3502 | count:OppGreatestLifeTotal | 1 | 0 | 1 |
| 3503 | count:PlayerCountHasLost | 1 | 0 | 1 |
| 3504 | count:PlayerCountRemembered | 1 | 0 | 1 |
| 3505 | count:SecondMostProminentColor | 1 | 0 | 1 |
| 3506 | count:TriggeredAttacker | 1 | 0 | 1 |
| 3507 | count:TriggeredBlocker | 1 | 0 | 1 |
| 3508 | count:UnlockedDoors | 1 | 0 | 1 |
| 3509 | count:YouRollThisTurn | 1 | 0 | 1 |
| 3510 | count:YouSurveilThisTurn | 1 | 0 | 1 |
| 3511 | defined:AddTurn.ImprintedController | 1 | 0 | 1 |
| 3512 | defined:AddTurn.Promised | 1 | 0 | 1 |
| 3513 | defined:AddTurn.Remembered | 1 | 0 | 1 |
| 3514 | defined:Attach.AttachedTo Targeted.Aura,Equipment | 1 | 0 | 1 |
| 3515 | defined:Attach.AttachedTo TriggeredAttackerLKICopy.Equipment | 1 | 0 | 1 |
| 3516 | defined:Attach.ChosenPlayer | 1 | 0 | 1 |
| 3517 | defined:Attach.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3518 | defined:Attach.TriggeredBlockerLKICopy | 1 | 0 | 1 |
| 3519 | defined:AttachedTo Targeted.Aura,Equipment | 1 | 0 | 1 |
| 3520 | defined:AttachedTo Targeted.Equipment | 1 | 0 | 1 |
| 3521 | defined:ChangeTargets.Remembered | 1 | 0 | 1 |
| 3522 | defined:ChangeTargets.SourceFirstSpell | 1 | 0 | 1 |
| 3523 | defined:ChangeZone.BottomOfLibrary | 1 | 0 | 1 |
| 3524 | defined:ChangeZone.DiscardedCards | 1 | 0 | 1 |
| 3525 | defined:ChangeZone.ExiledCards | 1 | 0 | 1 |
| 3526 | defined:ChangeZone.ParentTarget-without-target | 1 | 0 | 1 |
| 3527 | defined:ChangeZone.Remembered.Creature | 1 | 0 | 1 |
| 3528 | defined:ChangeZone.Remembered.ExiledWithSource | 1 | 0 | 1 |
| 3529 | defined:ChangeZone.RememberedCard | 1 | 0 | 1 |
| 3530 | defined:ChangeZone.RememberedLKI | 1 | 0 | 1 |
| 3531 | defined:ChangeZone.Spawner>TriggeredCard | 1 | 0 | 1 |
| 3532 | defined:ChangeZone.Targeted.!ChosenCard | 1 | 0 | 1 |
| 3533 | defined:ChangeZone.Valid Card.Self & ValidGraveyard Card.YouOwn | 1 | 0 | 1 |
| 3534 | defined:ChangeZone.Valid Card.Self,Creature.blockedBySourceLKI | 1 | 0 | 1 |
| 3535 | defined:ChangeZone.Valid Card.Self,Creature.blockingSource,Creature.blockedBySourceLKI | 1 | 0 | 1 |
| 3536 | defined:ChangeZone.ValidGraveyard Aura.YouOwn | 1 | 0 | 1 |
| 3537 | defined:ChangeZone.ValidGraveyard Creature | 1 | 0 | 1 |
| 3538 | defined:ChangeZone.ValidGraveyard Creature.OppOwn+ThisTurnEnteredFrom_Battlefield | 1 | 0 | 1 |
| 3539 | defined:ChangeZone.ValidGraveyard Creature.ThisTurnEnteredFrom_Battlefield | 1 | 0 | 1 |
| 3540 | defined:ChangeZone.ValidHand Card.nonChosenCard | 1 | 0 | 1 |
| 3541 | defined:ChangeZone.ValidHand Land.IsRemembered | 1 | 0 | 1 |
| 3542 | defined:ChooseCard.ParentTarget | 1 | 0 | 1 |
| 3543 | defined:ChooseCard.Remembered | 1 | 0 | 1 |
| 3544 | defined:ChooseCard.TargetedAndYou | 1 | 0 | 1 |
| 3545 | defined:ChooseCard.TargetedOrController | 1 | 0 | 1 |
| 3546 | defined:ChooseCard.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3547 | defined:ChooseCard.TriggeredCardController | 1 | 0 | 1 |
| 3548 | defined:ChooseCard.TriggeredDefendingPlayer & You | 1 | 0 | 1 |
| 3549 | defined:ChooseCard.TriggeredTarget | 1 | 0 | 1 |
| 3550 | defined:ChooseColor.TriggeredPlayer | 1 | 0 | 1 |
| 3551 | defined:ChoosePlayer.TriggeredCardOwner | 1 | 0 | 1 |
| 3552 | defined:Clone.Exiled | 1 | 0 | 1 |
| 3553 | defined:Clone.ExiledWith | 1 | 0 | 1 |
| 3554 | defined:Clone.RememberedLKI | 1 | 0 | 1 |
| 3555 | defined:Clone.Sacrificed | 1 | 0 | 1 |
| 3556 | defined:Clone.TopOfLibrary | 1 | 0 | 1 |
| 3557 | defined:Clone.TriggeredCardLKICopy | 1 | 0 | 1 |
| 3558 | defined:CopyPermanent.ChosenCard | 1 | 0 | 1 |
| 3559 | defined:CopyPermanent.CounterPutCards | 1 | 0 | 1 |
| 3560 | defined:CopyPermanent.Equipped | 1 | 0 | 1 |
| 3561 | defined:CopyPermanent.ParentTarget | 1 | 0 | 1 |
| 3562 | defined:CopyPermanent.RememberedLKI | 1 | 0 | 1 |
| 3563 | defined:CopyPermanent.Self | 1 | 0 | 1 |
| 3564 | defined:CopyPermanent.TriggeredCards | 1 | 0 | 1 |
| 3565 | defined:CopyPermanent.TriggeredSourceLKICopy | 1 | 0 | 1 |
| 3566 | defined:CopyPermanent.Valid Artifact.YouCtrl | 1 | 0 | 1 |
| 3567 | defined:CopyPermanent.Valid Creature.ChosenType+YouCtrl | 1 | 0 | 1 |
| 3568 | defined:CopyPermanent.Valid Creature.YouCtrl+!token | 1 | 0 | 1 |
| 3569 | defined:CopyPermanent.Valid Creature.YouCtrl+token | 1 | 0 | 1 |
| 3570 | defined:CopyPermanent.Valid Creature.nonLegendary+YouCtrl | 1 | 0 | 1 |
| 3571 | defined:CopyPermanent.Valid Creature.token+YouCtrl+ThisTurnEntered | 1 | 0 | 1 |
| 3572 | defined:CopyPermanent.Valid Equipment.Attached,Aura.Attached | 1 | 0 | 1 |
| 3573 | defined:CopyPermanent.Valid Permanent.!token+AttachedTo TriggeredAttackerLKICopy | 1 | 0 | 1 |
| 3574 | defined:CopyPermanent.Valid Permanent.Other+YouCtrl+nonLand | 1 | 0 | 1 |
| 3575 | defined:CopyPermanent.ValidExile Card.Creature+YouOwn+counters_GE1_MEMORY | 1 | 0 | 1 |
| 3576 | defined:CopyPermanent.ValidExile Card.ExiledWithSource | 1 | 0 | 1 |
| 3577 | defined:CopyPermanent.ValidGraveyard Creature.YouOwn | 1 | 0 | 1 |
| 3578 | defined:CopySpellAbility.Spawner>TriggeredSpellAbility | 1 | 0 | 1 |
| 3579 | defined:CopySpellAbility.ValidStack Ability.YouCtrl+otherAbility | 1 | 0 | 1 |
| 3580 | defined:CopySpellAbility.ValidStack Spell.YouCtrl | 1 | 0 | 1 |
| 3581 | defined:CorrectedSelf | 1 | 0 | 1 |
| 3582 | defined:DamageAll.Opponent.IsRemembered | 1 | 0 | 1 |
| 3583 | defined:DamageAll.Player.Opponent+wasDealtDamageThisGameBy Self | 1 | 0 | 1 |
| 3584 | defined:DealDamage.ChoosingPlayer | 1 | 0 | 1 |
| 3585 | defined:DealDamage.EnchantedOwner | 1 | 0 | 1 |
| 3586 | defined:DealDamage.EnchantedPlayer | 1 | 0 | 1 |
| 3587 | defined:DealDamage.ImprintedController | 1 | 0 | 1 |
| 3588 | defined:DealDamage.Player.Chosen | 1 | 0 | 1 |
| 3589 | defined:DealDamage.Player.EnchantedBy | 1 | 0 | 1 |
| 3590 | defined:DealDamage.Player.Other | 1 | 0 | 1 |
| 3591 | defined:DealDamage.Player.attackedBySourceThisCombat | 1 | 0 | 1 |
| 3592 | defined:DealDamage.TargetedOwner | 1 | 0 | 1 |
| 3593 | defined:DealDamage.TriggeredBlockers | 1 | 0 | 1 |
| 3594 | defined:DealDamage.TriggeredCardOwner | 1 | 0 | 1 |
| 3595 | defined:DealDamage.TriggeredTarget | 1 | 0 | 1 |
| 3596 | defined:DealDamage.Valid Card.EnchantedBy | 1 | 0 | 1 |
| 3597 | defined:DealDamage.You.CardsInHandAtBeginningOfTurn | 1 | 0 | 1 |
| 3598 | defined:Destroy.RememberedLKI | 1 | 0 | 1 |
| 3599 | defined:Destroy.Spawner>TriggeredAttackerLKICopy | 1 | 0 | 1 |
| 3600 | defined:Destroy.Spawner>TriggeredBlockerLKICopy | 1 | 0 | 1 |
| 3601 | defined:Destroy.ThisTargetedCard | 1 | 0 | 1 |
| 3602 | defined:Destroy.TriggeredCardLKICopy | 1 | 0 | 1 |
| 3603 | defined:Destroy.with-ValidTgts | 1 | 0 | 1 |
| 3604 | defined:Dig.ActivePlayer | 1 | 0 | 1 |
| 3605 | defined:Dig.Opponent.IsCorrupted | 1 | 0 | 1 |
| 3606 | defined:Dig.Player.IsRemembered | 1 | 0 | 1 |
| 3607 | defined:Dig.TargetedPlayer | 1 | 0 | 1 |
| 3608 | defined:Dig.TriggeredActivator | 1 | 0 | 1 |
| 3609 | defined:Dig.TriggeredTargetController | 1 | 0 | 1 |
| 3610 | defined:DigUntil.CardOwner | 1 | 0 | 1 |
| 3611 | defined:DigUntil.Player.EnchantedBy | 1 | 0 | 1 |
| 3612 | defined:DigUntil.RememberedController | 1 | 0 | 1 |
| 3613 | defined:DigUntil.RememberedOwner | 1 | 0 | 1 |
| 3614 | defined:DigUntil.TriggeredCardController | 1 | 0 | 1 |
| 3615 | defined:DigUntil.TriggeredDefendingPlayer | 1 | 0 | 1 |
| 3616 | defined:DigUntil.TriggeredPlayer | 1 | 0 | 1 |
| 3617 | defined:Discard.ParentTargetedController | 1 | 0 | 1 |
| 3618 | defined:Discard.Player.IsRemembered | 1 | 0 | 1 |
| 3619 | defined:Discard.Remembered | 1 | 0 | 1 |
| 3620 | defined:Discard.RememberedOwner | 1 | 0 | 1 |
| 3621 | defined:Discard.TriggeredAttackedTarget & You | 1 | 0 | 1 |
| 3622 | defined:Discard.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3623 | defined:Discover.TargetedOwner | 1 | 0 | 1 |
| 3624 | defined:Draw..Chosen,You | 1 | 0 | 1 |
| 3625 | defined:Draw.ChoosingPlayer | 1 | 0 | 1 |
| 3626 | defined:Draw.ParentTargetedController | 1 | 0 | 1 |
| 3627 | defined:Draw.Player.NotedForExileDraw | 1 | 0 | 1 |
| 3628 | defined:Draw.Player.Opponent+controlsCreature.attacking Player.EnchantedBy | 1 | 0 | 1 |
| 3629 | defined:Draw.Player.OpponentOf TriggeredCardController | 1 | 0 | 1 |
| 3630 | defined:Draw.RememberedOwner | 1 | 0 | 1 |
| 3631 | defined:Draw.TargetedOwner | 1 | 0 | 1 |
| 3632 | defined:Draw.TriggeredAttackedTarget & You | 1 | 0 | 1 |
| 3633 | defined:Draw.TriggeredCardOwner | 1 | 0 | 1 |
| 3634 | defined:Draw.TriggeredPlayer & You | 1 | 0 | 1 |
| 3635 | defined:Draw.You & TriggeredDefendingPlayer | 1 | 0 | 1 |
| 3636 | defined:Draw.You & TriggeredSpellAbility>ManaSpender.Other | 1 | 0 | 1 |
| 3637 | defined:Draw.You.!CardsInHandAtBeginningOfTurn | 1 | 0 | 1 |
| 3638 | defined:Effect.Self | 1 | 0 | 1 |
| 3639 | defined:Equipped | 1 | 0 | 1 |
| 3640 | defined:Explore.Remembered | 1 | 0 | 1 |
| 3641 | defined:Explore.Targeted | 1 | 0 | 1 |
| 3642 | defined:Fight.Self & TriggeredTarget | 1 | 0 | 1 |
| 3643 | defined:GainControl.AttachedTo Targeted.Aura,Equipment | 1 | 0 | 1 |
| 3644 | defined:GainControl.AttachedTo Targeted.Equipment | 1 | 0 | 1 |
| 3645 | defined:GainControl.CorrectedSelf | 1 | 0 | 1 |
| 3646 | defined:GainControl.Remembered.Creature | 1 | 0 | 1 |
| 3647 | defined:GainControl.Targeted-without-target | 1 | 0 | 1 |
| 3648 | defined:GainControl.TriggeredCardLKICopy | 1 | 0 | 1 |
| 3649 | defined:GainLife.ChosenCardController | 1 | 0 | 1 |
| 3650 | defined:GainLife.ParentTarget | 1 | 0 | 1 |
| 3651 | defined:GainLife.Player.Opponent+controlsCreature.attacking Player.EnchantedBy | 1 | 0 | 1 |
| 3652 | defined:GainLife.Player.OpponentOf TriggeredCardController | 1 | 0 | 1 |
| 3653 | defined:GainLife.TriggeredCardController | 1 | 0 | 1 |
| 3654 | defined:GainLife.TriggeredSourceController | 1 | 0 | 1 |
| 3655 | defined:GainLife.You & TriggeredTarget | 1 | 0 | 1 |
| 3656 | defined:GenericChoice.Player.Chosen | 1 | 0 | 1 |
| 3657 | defined:GenericChoice.TargetedOwner | 1 | 0 | 1 |
| 3658 | defined:GenericChoice.TriggeredDefendingPlayer | 1 | 0 | 1 |
| 3659 | defined:Investigate.Opponent | 1 | 0 | 1 |
| 3660 | defined:Investigate.RememberedController | 1 | 0 | 1 |
| 3661 | defined:LoseLife.AttackingPlayer | 1 | 0 | 1 |
| 3662 | defined:LoseLife.CardController | 1 | 0 | 1 |
| 3663 | defined:LoseLife.NonTriggeredCardOwner | 1 | 0 | 1 |
| 3664 | defined:LoseLife.Opponent.HasCardsInCommand_Effect.namedDamaged by Gollum; Obsessed Stalker_GE1 | 1 | 0 | 1 |
| 3665 | defined:LoseLife.Player.Chosen | 1 | 0 | 1 |
| 3666 | defined:LoseLife.Player.Opponent+HasCardsInHand_Card_EQ0 | 1 | 0 | 1 |
| 3667 | defined:LoseLife.Player.controlsPermanent.EnchantedBy | 1 | 0 | 1 |
| 3668 | defined:LoseLife.TriggeredAttackerOwner | 1 | 0 | 1 |
| 3669 | defined:LoseLife.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3670 | defined:LoseLife.TriggeredCauseController | 1 | 0 | 1 |
| 3671 | defined:LosesGame.EnchantedPlayer | 1 | 0 | 1 |
| 3672 | defined:LosesGame.Player.Opponent+controlsLegendary.Creature_EQ0+controlsPlaneswalker_LE0 | 1 | 0 | 1 |
| 3673 | defined:LosesGame.Player.attackedBySourceThisTurn | 1 | 0 | 1 |
| 3674 | defined:LosesGame.RememberedOwner | 1 | 0 | 1 |
| 3675 | defined:LosesGame.SourceController | 1 | 0 | 1 |
| 3676 | defined:LosesGame.Spawner>TriggeredTarget | 1 | 0 | 1 |
| 3677 | defined:LosesGame.Targeted | 1 | 0 | 1 |
| 3678 | defined:LosesGame.TargetedOwner | 1 | 0 | 1 |
| 3679 | defined:MakeCard.Promised | 1 | 0 | 1 |
| 3680 | defined:MakeCard.TriggeredCardController | 1 | 0 | 1 |
| 3681 | defined:Mill.ParentTarget | 1 | 0 | 1 |
| 3682 | defined:Mill.SourceController | 1 | 0 | 1 |
| 3683 | defined:Mill.TargetedOwner | 1 | 0 | 1 |
| 3684 | defined:MoveCounter.Targeted | 1 | 0 | 1 |
| 3685 | defined:PeekAndReveal.Targeted | 1 | 0 | 1 |
| 3686 | defined:PeekAndReveal.TargetedAndYou | 1 | 0 | 1 |
| 3687 | defined:PeekAndReveal.TriggeredPlayer | 1 | 0 | 1 |
| 3688 | defined:Phases.Self & Targeted-without-target | 1 | 0 | 1 |
| 3689 | defined:Phases.TriggeredTargetLKICopy | 1 | 0 | 1 |
| 3690 | defined:Phases.with-ValidTgts | 1 | 0 | 1 |
| 3691 | defined:Play.Enchanted | 1 | 0 | 1 |
| 3692 | defined:Play.ExiledCards | 1 | 0 | 1 |
| 3693 | defined:Play.ExiledWithSource | 1 | 0 | 1 |
| 3694 | defined:Play.Remembered.!ChosenCard | 1 | 0 | 1 |
| 3695 | defined:Play.Remembered.ExiledWithSource | 1 | 0 | 1 |
| 3696 | defined:Play.Targeted | 1 | 0 | 1 |
| 3697 | defined:Play.TriggeredCard | 1 | 0 | 1 |
| 3698 | defined:Play.ValidExile Card.IsImprinted | 1 | 0 | 1 |
| 3699 | defined:Play.ValidExile Card.IsImprinted+!sharesNameWith TriggeredCard | 1 | 0 | 1 |
| 3700 | defined:Poison.ParentTarget | 1 | 0 | 1 |
| 3701 | defined:Poison.Remembered | 1 | 0 | 1 |
| 3702 | defined:Poison.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3703 | defined:Pump.ExiledCards.withoutSuspend | 1 | 0 | 1 |
| 3704 | defined:Pump.Player | 1 | 0 | 1 |
| 3705 | defined:Pump.Remembered.Creature | 1 | 0 | 1 |
| 3706 | defined:Pump.RememberedLKI | 1 | 0 | 1 |
| 3707 | defined:Pump.RevealedCards.!Self | 1 | 0 | 1 |
| 3708 | defined:Pump.Self & ValidLibrary Creature.YouOwn+TopLibrary_Creature.withoutFlying | 1 | 0 | 1 |
| 3709 | defined:Pump.Targeted.!ChosenCard | 1 | 0 | 1 |
| 3710 | defined:Pump.Targeted.ChosenType | 1 | 0 | 1 |
| 3711 | defined:Pump.TargetedCard | 1 | 0 | 1 |
| 3712 | defined:Pump.TargetedSource | 1 | 0 | 1 |
| 3713 | defined:Pump.TriggeredCard & Remembered | 1 | 0 | 1 |
| 3714 | defined:PutCounter.ChosenPlayer | 1 | 0 | 1 |
| 3715 | defined:PutCounter.EffectSource | 1 | 0 | 1 |
| 3716 | defined:PutCounter.ExiledCards | 1 | 0 | 1 |
| 3717 | defined:PutCounter.ParentTarget.Creature | 1 | 0 | 1 |
| 3718 | defined:PutCounter.RememberedCard | 1 | 0 | 1 |
| 3719 | defined:PutCounter.RememberedLKI | 1 | 0 | 1 |
| 3720 | defined:PutCounter.Targeted.!ChosenCard | 1 | 0 | 1 |
| 3721 | defined:PutCounter.Targeted.Artifact+Creature | 1 | 0 | 1 |
| 3722 | defined:PutCounter.Targeted.ChosenType | 1 | 0 | 1 |
| 3723 | defined:PutCounter.Targeted.Spacecraft | 1 | 0 | 1 |
| 3724 | defined:PutCounter.Targeted.YouDontCtrl | 1 | 0 | 1 |
| 3725 | defined:PutCounter.TriggeredCardLKICopy | 1 | 0 | 1 |
| 3726 | defined:PutCounter.TriggeredTarget | 1 | 0 | 1 |
| 3727 | defined:PutCounter.TriggeredTargetLKICopy | 1 | 0 | 1 |
| 3728 | defined:PutCounter.Valid Creature.YouCtrl+Other | 1 | 0 | 1 |
| 3729 | defined:PutCounter.Valid Creature.YouCtrl+powerGTbasePower | 1 | 0 | 1 |
| 3730 | defined:PutCounter.You | 1 | 0 | 1 |
| 3731 | defined:Remembered.Creature | 1 | 0 | 1 |
| 3732 | defined:RemoveCounter.Opponent | 1 | 0 | 1 |
| 3733 | defined:RemoveCounter.RememberedLKI | 1 | 0 | 1 |
| 3734 | defined:RemoveCounter.Targeted-without-target | 1 | 0 | 1 |
| 3735 | defined:RemoveCounter.with-ValidTgts | 1 | 0 | 1 |
| 3736 | defined:Reveal.TargetedController | 1 | 0 | 1 |
| 3737 | defined:Reveal.TriggeredPlayer | 1 | 0 | 1 |
| 3738 | defined:Reveal.TriggeredTarget | 1 | 0 | 1 |
| 3739 | defined:RevealHand.Spawner>TriggeredTarget | 1 | 0 | 1 |
| 3740 | defined:RevealedCards.!Self | 1 | 0 | 1 |
| 3741 | defined:Sacrifice..Chosen,You | 1 | 0 | 1 |
| 3742 | defined:Sacrifice.Card.Self | 1 | 0 | 1 |
| 3743 | defined:Sacrifice.FlippedTails | 1 | 0 | 1 |
| 3744 | defined:Sacrifice.ParentTarget | 1 | 0 | 1 |
| 3745 | defined:Sacrifice.Player.TappedLandForManaThisTurn | 1 | 0 | 1 |
| 3746 | defined:Sacrifice.Player.controlsPermanent.EnchantedBy | 1 | 0 | 1 |
| 3747 | defined:Sacrifice.TriggeredAttackingPlayer | 1 | 0 | 1 |
| 3748 | defined:Sacrifice.TriggeredCardOpponent | 1 | 0 | 1 |
| 3749 | defined:Sacrifice.TriggeredTargetController | 1 | 0 | 1 |
| 3750 | defined:SacrificeAll.DirectRemembered | 1 | 0 | 1 |
| 3751 | defined:SacrificeAll.Imprinted | 1 | 0 | 1 |
| 3752 | defined:SacrificeAll.Remembered-without-producer | 1 | 0 | 1 |
| 3753 | defined:SacrificeAll.RememberedLKI | 1 | 0 | 1 |
| 3754 | defined:SacrificeAll.TriggeredCardLKICopy | 1 | 0 | 1 |
| 3755 | defined:Scry.TriggeredCardController | 1 | 0 | 1 |
| 3756 | defined:Seek.ImprintedController | 1 | 0 | 1 |
| 3757 | defined:Seek.ParentTarget | 1 | 0 | 1 |
| 3758 | defined:Seek.RememberedOwner | 1 | 0 | 1 |
| 3759 | defined:Seek.TargetedController | 1 | 0 | 1 |
| 3760 | defined:Self.nonCreature | 1 | 0 | 1 |
| 3761 | defined:SetLife.RememberedOwner | 1 | 0 | 1 |
| 3762 | defined:SetLife.TriggeredDefender | 1 | 0 | 1 |
| 3763 | defined:SetLife.TriggeredSourceController | 1 | 0 | 1 |
| 3764 | defined:Shuffle.ParentTargetedController | 1 | 0 | 1 |
| 3765 | defined:Shuffle.Player.IsRemembered | 1 | 0 | 1 |
| 3766 | defined:Shuffle.RememberedController | 1 | 0 | 1 |
| 3767 | defined:Shuffle.RememberedOwner | 1 | 0 | 1 |
| 3768 | defined:Shuffle.Targeted | 1 | 0 | 1 |
| 3769 | defined:Shuffle.TargetedController | 1 | 0 | 1 |
| 3770 | defined:Shuffle.TriggeredTarget | 1 | 0 | 1 |
| 3771 | defined:SkipTurn.Targeted | 1 | 0 | 1 |
| 3772 | defined:Tap.Targeted-without-target | 1 | 0 | 1 |
| 3773 | defined:Tap.Targeted.YouDontCtrl | 1 | 0 | 1 |
| 3774 | defined:Tap.TriggeredBlockerLKICopy | 1 | 0 | 1 |
| 3775 | defined:Tap.TriggeredSources | 1 | 0 | 1 |
| 3776 | defined:TapOrUntap.ChosenCard | 1 | 0 | 1 |
| 3777 | defined:Targeted.!Creature | 1 | 0 | 1 |
| 3778 | defined:Targeted.Creature | 1 | 0 | 1 |
| 3779 | defined:TargetedController | 1 | 0 | 1 |
| 3780 | defined:TriggeredSourceLKICopy | 1 | 0 | 1 |
| 3781 | defined:TwoPiles.TargetedPlayer | 1 | 0 | 1 |
| 3782 | defined:TwoPiles.TriggeredDefendingPlayer | 1 | 0 | 1 |
| 3783 | defined:TwoPiles.TriggeredPlayer | 1 | 0 | 1 |
| 3784 | defined:Untap.Targeted-without-target | 1 | 0 | 1 |
| 3785 | defined:Untap.Targeted.YouCtrl | 1 | 0 | 1 |
| 3786 | defined:Untap.TriggeredSpellAbilityTargets | 1 | 0 | 1 |
| 3787 | defined:Untap.You | 1 | 0 | 1 |
| 3788 | defined:Valid Creature.YouCtrl+Other | 1 | 0 | 1 |
| 3789 | defined:Valid Incubator.token+YouCtrl | 1 | 0 | 1 |
| 3790 | defined:ValidCommand Effect.namedRaging River Left | 1 | 0 | 1 |
| 3791 | defined:ValidCommand Effect.namedRaging River Right | 1 | 0 | 1 |
| 3792 | defined:ValidExile Card.ExiledWithSource | 1 | 0 | 1 |
| 3793 | defined:ValidGraveyard Card.Legendary+YouOwn | 1 | 0 | 1 |
| 3794 | defined:ValidGraveyard Creature.YouOwn | 1 | 0 | 1 |
| 3795 | defined:ValidLibrary Land.TopLibrary_Land+YouCtrl | 1 | 0 | 1 |
| 3796 | defined:WinsGame.Player.lifeEQX | 1 | 0 | 1 |
| 3797 | delayed:RememberObjects.ChosenPlayer | 1 | 0 | 1 |
| 3798 | delayed:RememberObjects.Remembered & ExiledCards | 1 | 0 | 1 |
| 3799 | delayed:RememberObjects.RememberedController | 1 | 0 | 1 |
| 3800 | delayed:RememberObjects.SacrificedCards | 1 | 0 | 1 |
| 3801 | delayed:RememberObjects.Spawner>TriggeredAttacker | 1 | 0 | 1 |
| 3802 | delayed:RememberObjects.Spawner>TriggeredBlocker | 1 | 0 | 1 |
| 3803 | delayed:RememberObjects.Targeted.Creature | 1 | 0 | 1 |
| 3804 | delayed:RememberObjects.TargetedOwner & ChosenPlayer | 1 | 0 | 1 |
| 3805 | delayed:RememberObjects.TargetedOwner & RememberedLKI | 1 | 0 | 1 |
| 3806 | delayed:RememberObjects.TriggeredAttacker | 1 | 0 | 1 |
| 3807 | delayed:RememberObjects.TriggeredNewCardLKICopy & TriggeredCardOwner | 1 | 0 | 1 |
| 3808 | delayed:RememberObjects.Valid Creature.ActivePlayerCtrl+nonWall | 1 | 0 | 1 |
| 3809 | delayed:mode.AbilityCast | 1 | 0 | 1 |
| 3810 | delayed:mode.AttackersDeclared | 1 | 0 | 1 |
| 3811 | delayed:mode.DamageDone | 1 | 0 | 1 |
| 3812 | dig:targeted-destination | 1 | 0 | 1 |
| 3813 | discover:player | 1 | 0 | 1 |
| 3814 | duration:End of Turn | 1 | 0 | 1 |
| 3815 | duration:ThisTurnAndNextTurn | 1 | 0 | 1 |
| 3816 | duration:UntilAnimatedFaceup | 1 | 0 | 1 |
| 3817 | duration:UntilHostLeavesPlayOrEndOfCombat | 1 | 0 | 1 |
| 3818 | duration:UntilNextEndStep | 1 | 0 | 1 |
| 3819 | duration:UntilStateBasedActionChecked | 1 | 0 | 1 |
| 3820 | duration:UntilTheEndOfYourNextUpkeep | 1 | 0 | 1 |
| 3821 | expr:Manifest.Amount | 1 | 0 | 1 |
| 3822 | expr:ManifestDread.Amount | 1 | 0 | 1 |
| 3823 | expr:Phases.TargetMin | 1 | 0 | 1 |
| 3824 | expr:RearrangeTopOfLibrary.NumCards | 1 | 0 | 1 |
| 3825 | expr:SkipTurn.NumTurns | 1 | 0 | 1 |
| 3826 | gift:condition | 1 | 0 | 1 |
| 3827 | grants:Triggers.depth | 1 | 0 | 1 |
| 3828 | keyword:Absorb:1 | 1 | 0 | 1 |
| 3829 | keyword:Afflict:1 | 1 | 0 | 1 |
| 3830 | keyword:Afflict:2 | 1 | 0 | 1 |
| 3831 | keyword:Afterlife:1 | 1 | 0 | 1 |
| 3832 | keyword:Annihilator:X | 1 | 0 | 1 |
| 3833 | keyword:Bloodthirst:2 | 1 | 0 | 1 |
| 3834 | keyword:Bloodthirst:3 | 1 | 0 | 1 |
| 3835 | keyword:Bushido:X | 1 | 0 | 1 |
| 3836 | keyword:Crew:5 | 1 | 0 | 1 |
| 3837 | keyword:Cumulative upkeep:PayLife<1>:Pay 1 life. | 1 | 0 | 1 |
| 3838 | keyword:Debuff.Banding | 1 | 0 | 1 |
| 3839 | keyword:Debuff.Flanking | 1 | 0 | 1 |
| 3840 | keyword:Debuff.Landwalk:Forest | 1 | 0 | 1 |
| 3841 | keyword:Debuff.Landwalk:Swamp | 1 | 0 | 1 |
| 3842 | keyword:Devour:5 | 1 | 0 | 1 |
| 3843 | keyword:Equip:0 | 1 | 0 | 1 |
| 3844 | keyword:Equip:0:Creature.YouCtrl+Knight:Knight | 1 | 0 | 1 |
| 3845 | keyword:Equip:1:Creature.Pirate+YouCtrl:Pirate | 1 | 0 | 1 |
| 3846 | keyword:Equip:X:::XAlternative$ Number$ConvertedManaCost | 1 | 0 | 1 |
| 3847 | keyword:Extort | 1 | 0 | 1 |
| 3848 | keyword:Fabricate:1 | 1 | 0 | 1 |
| 3849 | keyword:Firebending:2 | 1 | 0 | 1 |
| 3850 | keyword:Hexproof:Card.MonoColor:monocolored | 1 | 0 | 1 |
| 3851 | keyword:Hexproof:CardColors | 1 | 0 | 1 |
| 3852 | keyword:Landwalk:Land.Artifact:artifact land | 1 | 0 | 1 |
| 3853 | keyword:Landwalk:Land.nonBasic:Nonbasic land | 1 | 0 | 1 |
| 3854 | keyword:Landwalk:Plains | 1 | 0 | 1 |
| 3855 | keyword:Landwalk:YourBasic | 1 | 0 | 1 |
| 3856 | keyword:Living Weapon | 1 | 0 | 1 |
| 3857 | keyword:Mobilize:X | 1 | 0 | 1 |
| 3858 | keyword:Modular:1 | 1 | 0 | 1 |
| 3859 | keyword:MustBeBlockedBy Creature | 1 | 0 | 1 |
| 3860 | keyword:MustBeBlockedBy Creature.Dalek | 1 | 0 | 1 |
| 3861 | keyword:MustBeBlockedBy Creature.Eldrazi | 1 | 0 | 1 |
| 3862 | keyword:OnlyUntapChosen:Artifact,Creature,Land | 1 | 0 | 1 |
| 3863 | keyword:Outlast:2 | 1 | 0 | 1 |
| 3864 | keyword:Outlast:GW | 1 | 0 | 1 |
| 3865 | keyword:PayLifeInsteadOf:B | 1 | 0 | 1 |
| 3866 | keyword:Poisonous:1 | 1 | 0 | 1 |
| 3867 | keyword:Poisonous:3 | 1 | 0 | 1 |
| 3868 | keyword:Prevent all combat damage that would be dealt to CARDNAME. | 1 | 0 | 1 |
| 3869 | keyword:Prevent all combat damage that would be dealt to and dealt by CARDNAME. | 1 | 0 | 1 |
| 3870 | keyword:Prevent all damage that would be dealt by CARDNAME. | 1 | 0 | 1 |
| 3871 | keyword:Prevent all damage that would be dealt to CARDNAME. | 1 | 0 | 1 |
| 3872 | keyword:Protection from EachCMCAmongDefined | 1 | 0 | 1 |
| 3873 | keyword:Protection from NotCommanderColorID | 1 | 0 | 1 |
| 3874 | keyword:Protection from cardColors | 1 | 0 | 1 |
| 3875 | keyword:Protection from colorsYouCtrl | 1 | 0 | 1 |
| 3876 | keyword:Protection:Assassin | 1 | 0 | 1 |
| 3877 | keyword:Protection:Battle | 1 | 0 | 1 |
| 3878 | keyword:Protection:Card.Black:black:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3879 | keyword:Protection:Card.Blue:blue:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3880 | keyword:Protection:Card.ChosenColor:chosenColor:Aura.ControlledBy Player.PlayerUID_HostCardControllerUID,Equipment.ControlledBy Player.PlayerUID_HostCardControllerUID:SBA | 1 | 0 | 1 |
| 3881 | keyword:Protection:Card.ColorsYouCtrl:colorsYouCtrl:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3882 | keyword:Protection:Card.Green:green:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3883 | keyword:Protection:Card.IsRingbearer:Ring-bearers | 1 | 0 | 1 |
| 3884 | keyword:Protection:Card.MultiColor:multicolored | 1 | 0 | 1 |
| 3885 | keyword:Protection:Card.Red:red:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3886 | keyword:Protection:Card.White:white:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3887 | keyword:Protection:Card.cmcChosenEvenOdd,Emblem.cmcChosenEvenOdd:each mana value of chosenEvenOdd. | 1 | 0 | 1 |
| 3888 | keyword:Protection:Card.cmcNEChosenNumber,Emblem:each mana value other than ChosenNumber | 1 | 0 | 1 |
| 3889 | keyword:Protection:Card.nonColorless:each color:Aura | 1 | 0 | 1 |
| 3890 | keyword:Protection:ChosenName | 1 | 0 | 1 |
| 3891 | keyword:Protection:ChosenType | 1 | 0 | 1 |
| 3892 | keyword:Protection:Cleric | 1 | 0 | 1 |
| 3893 | keyword:Protection:Creature.ChosenType:ChosenType | 1 | 0 | 1 |
| 3894 | keyword:Protection:Creature.NotedType | 1 | 0 | 1 |
| 3895 | keyword:Protection:Creature:creatures | 1 | 0 | 1 |
| 3896 | keyword:Protection:Demon | 1 | 0 | 1 |
| 3897 | keyword:Protection:Devil | 1 | 0 | 1 |
| 3898 | keyword:Protection:Dog | 1 | 0 | 1 |
| 3899 | keyword:Protection:Enchantment | 1 | 0 | 1 |
| 3900 | keyword:Protection:Enchantment:enchantments:Card.CardUID_HostCardUID | 1 | 0 | 1 |
| 3901 | keyword:Protection:Gorgon | 1 | 0 | 1 |
| 3902 | keyword:Protection:Instant:instants | 1 | 0 | 1 |
| 3903 | keyword:Protection:Kindred | 1 | 0 | 1 |
| 3904 | keyword:Protection:Land | 1 | 0 | 1 |
| 3905 | keyword:Protection:Planeswalker | 1 | 0 | 1 |
| 3906 | keyword:Protection:Player.PlayerUID_ChosenPlayerUID:ChosenPlayerName | 1 | 0 | 1 |
| 3907 | keyword:Protection:Rat | 1 | 0 | 1 |
| 3908 | keyword:Protection:Rogue | 1 | 0 | 1 |
| 3909 | keyword:Protection:Salamander | 1 | 0 | 1 |
| 3910 | keyword:Protection:Vampire | 1 | 0 | 1 |
| 3911 | keyword:Protection:Zombie | 1 | 0 | 1 |
| 3912 | keyword:ProtectionColor | 1 | 0 | 1 |
| 3913 | keyword:Provoke | 1 | 0 | 1 |
| 3914 | keyword:Read ahead | 1 | 0 | 1 |
| 3915 | keyword:Renown:1 | 1 | 0 | 1 |
| 3916 | keyword:Saddle:2 | 1 | 0 | 1 |
| 3917 | keyword:Soulshift:N | 1 | 0 | 1 |
| 3918 | keyword:Spells and abilities you control can't cause you to search your library. | 1 | 0 | 1 |
| 3919 | keyword:Toxic:2 | 1 | 0 | 1 |
| 3920 | keyword:Toxic:9 | 1 | 0 | 1 |
| 3921 | keyword:Unleash | 1 | 0 | 1 |
| 3922 | keyword:UntapAdjust:Land.nonBasic:1 | 1 | 0 | 1 |
| 3923 | keyword:UntapAdjust:Permanent:2 | 1 | 0 | 1 |
| 3924 | keyword:Ward:PayLife<3> | 1 | 0 | 1 |
| 3925 | keyword:Ward:Sac<1/Permanent> | 1 | 0 | 1 |
| 3926 | keyword:Ward:X | 1 | 0 | 1 |
| 3927 | keyword:You assign combat damage of each creature attacking you. | 1 | 0 | 1 |
| 3928 | keyword:You may pay 0 rather than pay the echo cost for permanents you control. | 1 | 0 | 1 |
| 3929 | loseControl:EndOfCombat | 1 | 0 | 1 |
| 3930 | mana-cost:AddCounter<0/LOYALTY> | 1 | 0 | 1 |
| 3931 | mana-cost:Sac<1/Swamp> | 1 | 0 | 1 |
| 3932 | mana-cost:Sac<3/Food> | 1 | 0 | 1 |
| 3933 | mana-cost:SubCounter<0/LOYALTY> | 1 | 0 | 1 |
| 3934 | mana-cost:SubCounter<1/DREAM/NICKNAME> | 1 | 0 | 1 |
| 3935 | mana-cost:SubCounter<10/LOYALTY> | 1 | 0 | 1 |
| 3936 | mana-cost:SubCounter<2/LOYALTY> | 1 | 0 | 1 |
| 3937 | mana-cost:tapXType<X/Card.token/token> | 1 | 0 | 1 |
| 3938 | mana-produced:Combo AnyDifferent | 1 | 0 | 1 |
| 3939 | mana-produced:Combo B G | 1 | 0 | 1 |
| 3940 | mana-produced:Combo B R | 1 | 0 | 1 |
| 3941 | mana-produced:Combo U R W | 1 | 0 | 1 |
| 3942 | mode:missing | 1 | 0 | 1 |
| 3943 | newController:ImprintedController | 1 | 0 | 1 |
| 3944 | newController:Opponent | 1 | 0 | 1 |
| 3945 | newController:Player.withMostCardsInHand | 1 | 0 | 1 |
| 3946 | newController:Player.withMostTypeCreatureOnly | 1 | 0 | 1 |
| 3947 | newController:Player.withMostTypeWizardOnly | 1 | 0 | 1 |
| 3948 | newController:Remembered | 1 | 0 | 1 |
| 3949 | newController:RememberedController | 1 | 0 | 1 |
| 3950 | param:ActivationZone | 1 | 0 | 1 |
| 3951 | param:Activator | 1 | 0 | 1 |
| 3952 | param:AddHiddenKeyword | 1 | 0 | 1 |
| 3953 | param:AddPhase.ConditionDefined | 1 | 0 | 1 |
| 3954 | param:AddReplacementEffect | 1 | 0 | 1 |
| 3955 | param:AddTurn.ConditionPresent | 1 | 0 | 1 |
| 3956 | param:AddTurn.IsPresent | 1 | 0 | 1 |
| 3957 | param:AddTurn.NonBasicSpell | 1 | 0 | 1 |
| 3958 | param:AddTurn.PresentCompare | 1 | 0 | 1 |
| 3959 | param:AddTurn.ShowMessage | 1 | 0 | 1 |
| 3960 | param:AlterAttribute.ConditionCheckSVar | 1 | 0 | 1 |
| 3961 | param:AlterAttribute.ConditionDefined | 1 | 0 | 1 |
| 3962 | param:AlterAttribute.ConditionSVarCompare | 1 | 0 | 1 |
| 3963 | param:AlterAttribute.ConditionZone | 1 | 0 | 1 |
| 3964 | param:AlterAttribute.IncludeAllComponentCards | 1 | 0 | 1 |
| 3965 | param:AlterAttribute.RememberAltered | 1 | 0 | 1 |
| 3966 | param:AlterAttribute.RememberTargets | 1 | 0 | 1 |
| 3967 | param:Amass.CheckSVar | 1 | 0 | 1 |
| 3968 | param:Amass.ConditionCheckSVar | 1 | 0 | 1 |
| 3969 | param:Amass.Defined | 1 | 0 | 1 |
| 3970 | param:Animate.ConditionDefined | 1 | 0 | 1 |
| 3971 | param:AnimateAll.ConditionPresent | 1 | 0 | 1 |
| 3972 | param:Attach.ChoiceZone | 1 | 0 | 1 |
| 3973 | param:Attach.ConditionCheckSVar | 1 | 0 | 1 |
| 3974 | param:Attach.Defined | 1 | 0 | 1 |
| 3975 | param:Attach.PlayerChoices | 1 | 0 | 1 |
| 3976 | param:Attach.TargetMax | 1 | 0 | 1 |
| 3977 | param:Attach.TargetMin | 1 | 0 | 1 |
| 3978 | param:Boast | 1 | 0 | 1 |
| 3979 | param:Branch.BranchConditionSVarCompare:EQPlayerCountOpponents$Amount | 1 | 0 | 1 |
| 3980 | param:Branch.PlayerTurn | 1 | 0 | 1 |
| 3981 | param:Branch.TargetMax | 1 | 0 | 1 |
| 3982 | param:Branch.TargetMin | 1 | 0 | 1 |
| 3983 | param:CalcKeywordN | 1 | 0 | 1 |
| 3984 | param:CantFizzle | 1 | 0 | 1 |
| 3985 | param:CantHaveKeyword | 1 | 0 | 1 |
| 3986 | param:ChangeTargets.Chooser | 1 | 0 | 1 |
| 3987 | param:ChangeTargets.ConditionPlayerContains | 1 | 0 | 1 |
| 3988 | param:ChangeTargets.ConditionPlayerDefined | 1 | 0 | 1 |
| 3989 | param:ChangeTargets.GameActivationLimit | 1 | 0 | 1 |
| 3990 | param:ChangeTargets.ModeCost | 1 | 0 | 1 |
| 3991 | param:ChangeTargets.RandomTarget | 1 | 0 | 1 |
| 3992 | param:ChangeTargets.RandomTargetRestriction | 1 | 0 | 1 |
| 3993 | param:ChangeZone.AdditionalActivationZone | 1 | 0 | 1 |
| 3994 | param:ChangeZone.AnnounceTitle | 1 | 0 | 1 |
| 3995 | param:ChangeZone.ConditionManaNotSpent | 1 | 0 | 1 |
| 3996 | param:ChangeZone.ConditionPhases | 1 | 0 | 1 |
| 3997 | param:ChangeZone.ConditionZone | 1 | 0 | 1 |
| 3998 | param:ChangeZone.DestAltSVarCompare | 1 | 0 | 1 |
| 3999 | param:ChangeZone.DifferentCMC | 1 | 0 | 1 |
| 4000 | param:ChangeZone.DifferentPower | 1 | 0 | 1 |
| 4001 | param:ChangeZone.ForetoldCost | 1 | 0 | 1 |
| 4002 | param:ChangeZone.ImprintLast | 1 | 0 | 1 |
| 4003 | param:ChangeZone.OpponentTurn | 1 | 0 | 1 |
| 4004 | param:ChangeZone.Pawprint | 1 | 0 | 1 |
| 4005 | param:ChangeZone.PresentCompare | 1 | 0 | 1 |
| 4006 | param:ChangeZone.ReturnAbility | 1 | 0 | 1 |
| 4007 | param:ChangeZone.ReturnValid | 1 | 0 | 1 |
| 4008 | param:ChangeZone.StaticEffectCheckSVar | 1 | 0 | 1 |
| 4009 | param:ChangeZone.StaticEffectSVarCompare | 1 | 0 | 1 |
| 4010 | param:ChangeZone.TargetValidTargeting | 1 | 0 | 1 |
| 4011 | param:ChangeZone.TargetsAtRandom | 1 | 0 | 1 |
| 4012 | param:ChangeZone.UnlessResolveSubs | 1 | 0 | 1 |
| 4013 | param:ChangeZone.WithCountersPlacer | 1 | 0 | 1 |
| 4014 | param:ChangeZone.WithNotedCounters | 1 | 0 | 1 |
| 4015 | param:ChangeZone.WithTotalCardTypes | 1 | 0 | 1 |
| 4016 | param:ChangeZone.WithTotalPower | 1 | 0 | 1 |
| 4017 | param:ChangeZone.XMax | 1 | 0 | 1 |
| 4018 | param:ChangeZoneAll.ChangeNum | 1 | 0 | 1 |
| 4019 | param:ChangeZoneAll.CheckSVar | 1 | 0 | 1 |
| 4020 | param:ChangeZoneAll.ConditionOptionalPaid | 1 | 0 | 1 |
| 4021 | param:ChangeZoneAll.ConditionSVarCompare | 1 | 0 | 1 |
| 4022 | param:ChangeZoneAll.IsPresent | 1 | 0 | 1 |
| 4023 | param:ChangeZoneAll.Pawprint | 1 | 0 | 1 |
| 4024 | param:ChangeZoneAll.PowerUp | 1 | 0 | 1 |
| 4025 | param:ChangeZoneAll.Random | 1 | 0 | 1 |
| 4026 | param:ChangeZoneAll.RememberTargets | 1 | 0 | 1 |
| 4027 | param:ChangeZoneAll.SVarCompare | 1 | 0 | 1 |
| 4028 | param:ChangeZoneAll.TargetMax | 1 | 0 | 1 |
| 4029 | param:Charm.ActivationPhases | 1 | 0 | 1 |
| 4030 | param:Charm.GameActivationLimit | 1 | 0 | 1 |
| 4031 | param:Charm.PlayerTurn | 1 | 0 | 1 |
| 4032 | param:Charm.RandomCompare | 1 | 0 | 1 |
| 4033 | param:Charm.RandomCompareSVar | 1 | 0 | 1 |
| 4034 | param:Charm.XColor | 1 | 0 | 1 |
| 4035 | param:ChooseCard.ChosenMap | 1 | 0 | 1 |
| 4036 | param:ChooseCard.ConditionManaNotSpent | 1 | 0 | 1 |
| 4037 | param:ChooseCard.ControlAndNot | 1 | 0 | 1 |
| 4038 | param:ChooseCard.EachDifferentPower | 1 | 0 | 1 |
| 4039 | param:ChooseCard.IncludeSpellsOnStack | 1 | 0 | 1 |
| 4040 | param:ChooseCard.LockInText | 1 | 0 | 1 |
| 4041 | param:ChooseCard.ModeCost | 1 | 0 | 1 |
| 4042 | param:ChooseColor.CheckSVar | 1 | 0 | 1 |
| 4043 | param:ChooseColor.Forecast | 1 | 0 | 1 |
| 4044 | param:ChooseColor.InstantSpeed | 1 | 0 | 1 |
| 4045 | param:ChooseColor.SVarCompare | 1 | 0 | 1 |
| 4046 | param:ChoosePlayer.CantChooseSubAbility | 1 | 0 | 1 |
| 4047 | param:ChoosePlayer.ChooseSubAbility | 1 | 0 | 1 |
| 4048 | param:ChoosePlayer.ConditionCheckSVar | 1 | 0 | 1 |
| 4049 | param:ChoosePlayer.ConditionNotPresent | 1 | 0 | 1 |
| 4050 | param:ChoosePlayer.ConditionPresent | 1 | 0 | 1 |
| 4051 | param:ChoosePlayer.OrOtherConditionSVarCompare | 1 | 0 | 1 |
| 4052 | param:ChoosePlayer.RememberChosen | 1 | 0 | 1 |
| 4053 | param:ChoosePlayer.Secretly | 1 | 0 | 1 |
| 4054 | param:ChooseType.PlayerTurn | 1 | 0 | 1 |
| 4055 | param:ChooseType.ValidTgts | 1 | 0 | 1 |
| 4056 | param:Clash.Defined | 1 | 0 | 1 |
| 4057 | param:Cleanup.ConditionDefined | 1 | 0 | 1 |
| 4058 | param:Cleanup.ConditionPresent | 1 | 0 | 1 |
| 4059 | param:Clone.Activation | 1 | 0 | 1 |
| 4060 | param:Clone.AddStaticAbilities | 1 | 0 | 1 |
| 4061 | param:Clone.ChoiceOptional | 1 | 0 | 1 |
| 4062 | param:Clone.ConditionCheckSVar | 1 | 0 | 1 |
| 4063 | param:Clone.ConditionDefined | 1 | 0 | 1 |
| 4064 | param:Clone.ConditionSVarCompare | 1 | 0 | 1 |
| 4065 | param:Clone.ConditionZone | 1 | 0 | 1 |
| 4066 | param:Clone.GameActivationLimit | 1 | 0 | 1 |
| 4067 | param:Clone.ImprintRememberedNoCleanup | 1 | 0 | 1 |
| 4068 | param:Clone.KeepName | 1 | 0 | 1 |
| 4069 | param:Clone.PumpDuration | 1 | 0 | 1 |
| 4070 | param:Clone.PumpKeywords | 1 | 0 | 1 |
| 4071 | param:Clone.RemoveCardTypes | 1 | 0 | 1 |
| 4072 | param:Clone.RemoveSubTypes | 1 | 0 | 1 |
| 4073 | param:ConditionNotPresent | 1 | 0 | 1 |
| 4074 | param:ConditionPresent2 | 1 | 0 | 1 |
| 4075 | param:CopyPermanent.AtEOTCondition | 1 | 0 | 1 |
| 4076 | param:CopyPermanent.AttachAfter | 1 | 0 | 1 |
| 4077 | param:CopyPermanent.ConditionDefined | 1 | 0 | 1 |
| 4078 | param:CopyPermanent.ConditionManaNotSpent | 1 | 0 | 1 |
| 4079 | param:CopyPermanent.ConditionManaSpent | 1 | 0 | 1 |
| 4080 | param:CopyPermanent.ImprintTokens | 1 | 0 | 1 |
| 4081 | param:CopyPermanent.ModeCost | 1 | 0 | 1 |
| 4082 | param:CopyPermanent.NewName | 1 | 0 | 1 |
| 4083 | param:CopyPermanent.Pawprint | 1 | 0 | 1 |
| 4084 | param:CopyPermanent.SetLoyalty | 1 | 0 | 1 |
| 4085 | param:CopyPermanent.TargetingPlayer | 1 | 0 | 1 |
| 4086 | param:CopyPermanent.TargetingPlayerControls | 1 | 0 | 1 |
| 4087 | param:CopyPermanent.TargetsForEachPlayer | 1 | 0 | 1 |
| 4088 | param:CopyPermanent.TokenRemembered | 1 | 0 | 1 |
| 4089 | param:CopyPermanent.UnlessResolveSubs | 1 | 0 | 1 |
| 4090 | param:CopySpellAbility.CheckSVar | 1 | 0 | 1 |
| 4091 | param:CopySpellAbility.ConditionDefined | 1 | 0 | 1 |
| 4092 | param:CopySpellAbility.ConditionSVarCompare | 1 | 0 | 1 |
| 4093 | param:CopySpellAbility.ConditionZone | 1 | 0 | 1 |
| 4094 | param:CopySpellAbility.ModeCost | 1 | 0 | 1 |
| 4095 | param:CopySpellAbility.SVarCompare | 1 | 0 | 1 |
| 4096 | param:CopySpellAbility.UseOriginalHost | 1 | 0 | 1 |
| 4097 | param:Counter.ConditionDefined | 1 | 0 | 1 |
| 4098 | param:Counter.ConditionManaSpent | 1 | 0 | 1 |
| 4099 | param:Counter.NonBasicSpell | 1 | 0 | 1 |
| 4100 | param:Counter.RememberCounteredSA | 1 | 0 | 1 |
| 4101 | param:Counter.RememberSplicedOntoCounteredSpell | 1 | 0 | 1 |
| 4102 | param:Counter.RememberTargets | 1 | 0 | 1 |
| 4103 | param:Counter.TargetsWithControllerProperty | 1 | 0 | 1 |
| 4104 | param:DamageAll.ActivationPhases | 1 | 0 | 1 |
| 4105 | param:DamageAll.Announce | 1 | 0 | 1 |
| 4106 | param:DamageAll.CheckSVar | 1 | 0 | 1 |
| 4107 | param:DamageAll.XMax | 1 | 0 | 1 |
| 4108 | param:DealDamage.AnnounceType | 1 | 0 | 1 |
| 4109 | param:DealDamage.ConditionCompare | 1 | 0 | 1 |
| 4110 | param:DealDamage.ConditionOpponentTurn | 1 | 0 | 1 |
| 4111 | param:DealDamage.ConditionSVarCompare | 1 | 0 | 1 |
| 4112 | param:DealDamage.DivideEvenly | 1 | 0 | 1 |
| 4113 | param:DealDamage.DividerOnResolution | 1 | 0 | 1 |
| 4114 | param:DealDamage.ExcessDamageCondition | 1 | 0 | 1 |
| 4115 | param:DealDamage.Max | 1 | 0 | 1 |
| 4116 | param:DealDamage.Min | 1 | 0 | 1 |
| 4117 | param:DealDamage.PresentZone | 1 | 0 | 1 |
| 4118 | param:DealDamage.RelativeTarget | 1 | 0 | 1 |
| 4119 | param:DealDamage.RememberAmount | 1 | 0 | 1 |
| 4120 | param:DealDamage.RememberRedirectedExcess | 1 | 0 | 1 |
| 4121 | param:DealDamage.ReplaceDyingCondition | 1 | 0 | 1 |
| 4122 | param:DealDamage.SVarCompare | 1 | 0 | 1 |
| 4123 | param:DealDamage.XAnnounceTitle | 1 | 0 | 1 |
| 4124 | param:Debuff.ActivationPhases | 1 | 0 | 1 |
| 4125 | param:Debuff.AllSuffixKeywords | 1 | 0 | 1 |
| 4126 | param:Debuff.Keywords | 1 | 0 | 1 |
| 4127 | param:DelayedTrigger.AttackingPlayer | 1 | 0 | 1 |
| 4128 | param:DelayedTrigger.CombatDamage | 1 | 0 | 1 |
| 4129 | param:DelayedTrigger.ConditionCheckSVar | 1 | 0 | 1 |
| 4130 | param:DelayedTrigger.ConditionZone | 1 | 0 | 1 |
| 4131 | param:DelayedTrigger.OptionalDecider | 1 | 0 | 1 |
| 4132 | param:DelayedTrigger.Stackable | 1 | 0 | 1 |
| 4133 | param:DelayedTrigger.TgtZone | 1 | 0 | 1 |
| 4134 | param:DelayedTrigger.TriggerZones | 1 | 0 | 1 |
| 4135 | param:DelayedTrigger.ValidSource | 1 | 0 | 1 |
| 4136 | param:DelayedTrigger.ValidTarget | 1 | 0 | 1 |
| 4137 | param:Destroy.Announce | 1 | 0 | 1 |
| 4138 | param:Destroy.AnnounceTitle | 1 | 0 | 1 |
| 4139 | param:Destroy.ConditionManaNotSpent | 1 | 0 | 1 |
| 4140 | param:Destroy.ConditionManaSpent | 1 | 0 | 1 |
| 4141 | param:Destroy.ConditionOptionalPaid | 1 | 0 | 1 |
| 4142 | param:Destroy.ForgetOtherTargets | 1 | 0 | 1 |
| 4143 | param:Destroy.IsPresent | 1 | 0 | 1 |
| 4144 | param:Destroy.PresentCompare | 1 | 0 | 1 |
| 4145 | param:Destroy.SVarCompare | 1 | 0 | 1 |
| 4146 | param:Destroy.TargetsWithControllerProperty | 1 | 0 | 1 |
| 4147 | param:Destroy.UnlessResolveSubs | 1 | 0 | 1 |
| 4148 | param:DestroyAll.ActivationPhases | 1 | 0 | 1 |
| 4149 | param:DestroyAll.ConditionCheckSVar | 1 | 0 | 1 |
| 4150 | param:DestroyAll.GameActivationLimit | 1 | 0 | 1 |
| 4151 | param:DestroyAll.Hidden | 1 | 0 | 1 |
| 4152 | param:DestroyAll.Pawprint | 1 | 0 | 1 |
| 4153 | param:DestroyAll.RememberAllObjects | 1 | 0 | 1 |
| 4154 | param:Dig.ActivationPhases | 1 | 0 | 1 |
| 4155 | param:Dig.Announce | 1 | 0 | 1 |
| 4156 | param:Dig.AnnounceTitle | 1 | 0 | 1 |
| 4157 | param:Dig.CheckSVar | 1 | 0 | 1 |
| 4158 | param:Dig.ConditionNotPresent | 1 | 0 | 1 |
| 4159 | param:Dig.ConditionSVarCompare | 1 | 0 | 1 |
| 4160 | param:Dig.FaceDown | 1 | 0 | 1 |
| 4161 | param:Dig.FaceDownPower | 1 | 0 | 1 |
| 4162 | param:Dig.FaceDownSetType | 1 | 0 | 1 |
| 4163 | param:Dig.FaceDownToughness | 1 | 0 | 1 |
| 4164 | param:Dig.GainControl | 1 | 0 | 1 |
| 4165 | param:Dig.IsPresent | 1 | 0 | 1 |
| 4166 | param:Dig.Mandatory | 1 | 0 | 1 |
| 4167 | param:Dig.Pawprint | 1 | 0 | 1 |
| 4168 | param:Dig.SVarCompare | 1 | 0 | 1 |
| 4169 | param:Dig.StaticEffect | 1 | 0 | 1 |
| 4170 | param:Dig.WithDifferentPowers | 1 | 0 | 1 |
| 4171 | param:DigUntil.CheckSVar | 1 | 0 | 1 |
| 4172 | param:DigUntil.ConditionDefined | 1 | 0 | 1 |
| 4173 | param:DigUntil.Exhaust | 1 | 0 | 1 |
| 4174 | param:DigUntil.MaxRevealed | 1 | 0 | 1 |
| 4175 | param:DigUntil.NoMoveFound | 1 | 0 | 1 |
| 4176 | param:DigUntil.NoneFoundDestination | 1 | 0 | 1 |
| 4177 | param:DigUntil.NoneFoundLibraryPosition | 1 | 0 | 1 |
| 4178 | param:DigUntil.OptionalNoDestination | 1 | 0 | 1 |
| 4179 | param:DigUntil.ShuffleCondition | 1 | 0 | 1 |
| 4180 | param:DigUntil.XMax | 1 | 0 | 1 |
| 4181 | param:Discard.ConditionDefined | 1 | 0 | 1 |
| 4182 | param:Discard.ConditionManaSpent | 1 | 0 | 1 |
| 4183 | param:Discard.ConditionZone | 1 | 0 | 1 |
| 4184 | param:Discard.ModeCost | 1 | 0 | 1 |
| 4185 | param:Discard.TargetsAtRandom | 1 | 0 | 1 |
| 4186 | param:Discover.ConditionCheckSVar | 1 | 0 | 1 |
| 4187 | param:Draw.Amount | 1 | 0 | 1 |
| 4188 | param:Draw.ConditionPhases | 1 | 0 | 1 |
| 4189 | param:Draw.ConditionPlayerContains | 1 | 0 | 1 |
| 4190 | param:Draw.ConditionPlayerDefined | 1 | 0 | 1 |
| 4191 | param:Draw.ConditionPlayerTurn | 1 | 0 | 1 |
| 4192 | param:Draw.GameActivationLimit | 1 | 0 | 1 |
| 4193 | param:Draw.LockInText | 1 | 0 | 1 |
| 4194 | param:Draw.ManaRestriction | 1 | 0 | 1 |
| 4195 | param:Draw.OrOtherConditionSVarCompare | 1 | 0 | 1 |
| 4196 | param:Draw.OrString | 1 | 0 | 1 |
| 4197 | param:Draw.ReduceAmount | 1 | 0 | 1 |
| 4198 | param:Effect.Activation | 1 | 0 | 1 |
| 4199 | param:Effect.AddSVar | 1 | 0 | 1 |
| 4200 | param:Effect.Affected | 1 | 0 | 1 |
| 4201 | param:Effect.AffectedZone | 1 | 0 | 1 |
| 4202 | param:Effect.ConditionPlayerContains | 1 | 0 | 1 |
| 4203 | param:Effect.ConditionPlayerDefined | 1 | 0 | 1 |
| 4204 | param:Effect.ConditionSVarCompare | 1 | 0 | 1 |
| 4205 | param:Effect.ConditionZone | 1 | 0 | 1 |
| 4206 | param:Effect.CounterNum | 1 | 0 | 1 |
| 4207 | param:Effect.CounterType | 1 | 0 | 1 |
| 4208 | param:Effect.ExileOnLost | 1 | 0 | 1 |
| 4209 | param:Effect.ExileOnMoved.Exile,Stack | 1 | 0 | 1 |
| 4210 | param:Effect.ForgetOnMoved.Graveyard,Exile | 1 | 0 | 1 |
| 4211 | param:Effect.ForgetOnMoved.Graveyard,Stack | 1 | 0 | 1 |
| 4212 | param:Effect.IsPresent | 1 | 0 | 1 |
| 4213 | param:Effect.ModeCost | 1 | 0 | 1 |
| 4214 | param:Effect.NoteCounterDefined | 1 | 0 | 1 |
| 4215 | param:Effect.Pawprint | 1 | 0 | 1 |
| 4216 | param:Effect.PresentZone | 1 | 0 | 1 |
| 4217 | param:Effect.RememberObjects.Caster & Valid Permanent.OppCtrl | 1 | 0 | 1 |
| 4218 | param:Effect.RememberObjects.ChosenCardController | 1 | 0 | 1 |
| 4219 | param:Effect.RememberObjects.ChosenPlayer & Targeted | 1 | 0 | 1 |
| 4220 | param:Effect.RememberObjects.DefendingPlayer | 1 | 0 | 1 |
| 4221 | param:Effect.RememberObjects.DelayTriggerRememberedLKI | 1 | 0 | 1 |
| 4222 | param:Effect.RememberObjects.DelayTriggerRememberedLKI & Self | 1 | 0 | 1 |
| 4223 | param:Effect.RememberObjects.Equipped | 1 | 0 | 1 |
| 4224 | param:Effect.RememberObjects.ExiledCards.Other | 1 | 0 | 1 |
| 4225 | param:Effect.RememberObjects.Player.Opponent+IsRemembered | 1 | 0 | 1 |
| 4226 | param:Effect.RememberObjects.Remembered.YouOwn | 1 | 0 | 1 |
| 4227 | param:Effect.RememberObjects.RememberedFirst | 1 | 0 | 1 |
| 4228 | param:Effect.RememberObjects.Targeted & TargetedController | 1 | 0 | 1 |
| 4229 | param:Effect.RememberObjects.Targeted & TargetedOwner | 1 | 0 | 1 |
| 4230 | param:Effect.RememberObjects.Targeted & TriggeredTarget | 1 | 0 | 1 |
| 4231 | param:Effect.RememberObjects.TargetedOrController | 1 | 0 | 1 |
| 4232 | param:Effect.RememberObjects.TargetedPlayer & RememberedCard | 1 | 0 | 1 |
| 4233 | param:Effect.RememberObjects.TargetedPlayer & ThisTargetedCard | 1 | 0 | 1 |
| 4234 | param:Effect.RememberObjects.ThisTargetedCard & ThisTargetedPlayer | 1 | 0 | 1 |
| 4235 | param:Effect.RememberObjects.TriggeredActivator | 1 | 0 | 1 |
| 4236 | param:Effect.RememberObjects.TriggeredAttackers | 1 | 0 | 1 |
| 4237 | param:Effect.RememberObjects.TriggeredBlockerLKICopy | 1 | 0 | 1 |
| 4238 | param:Effect.RememberObjects.TriggeredCards | 1 | 0 | 1 |
| 4239 | param:Effect.RememberObjects.TriggeredDefendingPlayer | 1 | 0 | 1 |
| 4240 | param:Effect.RememberObjects.TriggeredTargetLKICopy | 1 | 0 | 1 |
| 4241 | param:Effect.RememberObjects.Valid Artifact.Other | 1 | 0 | 1 |
| 4242 | param:Effect.RememberObjects.Valid Aura.AttachedTo Targeted | 1 | 0 | 1 |
| 4243 | param:Effect.RememberObjects.Valid Creature.ActivePlayerCtrl+nonWall | 1 | 0 | 1 |
| 4244 | param:Effect.RememberObjects.Valid Creature.blockedBySource,Creature.blockingSource | 1 | 0 | 1 |
| 4245 | param:Effect.RememberObjects.Valid Land.YouCtrl | 1 | 0 | 1 |
| 4246 | param:Effect.RememberObjects.Valid Permanent.YouCtrl+HasCounters | 1 | 0 | 1 |
| 4247 | param:Effect.RememberObjects.ValidExile Card.ExiledWithSource | 1 | 0 | 1 |
| 4248 | param:Effect.RememberObjects.ValidExile Card.ExiledWithSource+nonLand | 1 | 0 | 1 |
| 4249 | param:Effect.RememberObjects.You & Targeted | 1 | 0 | 1 |
| 4250 | param:Effect.RememberSpell | 1 | 0 | 1 |
| 4251 | param:Effect.TargetingPlayer | 1 | 0 | 1 |
| 4252 | param:Effect.TargetsWithSameCreatureType | 1 | 0 | 1 |
| 4253 | param:Effect.Unique | 1 | 0 | 1 |
| 4254 | param:Effect.sVars | 1 | 0 | 1 |
| 4255 | param:Fight.ConditionCheckSVar | 1 | 0 | 1 |
| 4256 | param:Fight.ReplaceDyingExiledWith | 1 | 0 | 1 |
| 4257 | param:FlipCoin.ForEachPlayer | 1 | 0 | 1 |
| 4258 | param:FlipCoin.RememberResult | 1 | 0 | 1 |
| 4259 | param:Fog.ActivationFirstCombat | 1 | 0 | 1 |
| 4260 | param:Fog.ActivationPhases | 1 | 0 | 1 |
| 4261 | param:Fog.Condition | 1 | 0 | 1 |
| 4262 | param:Fog.ConditionManaSpent | 1 | 0 | 1 |
| 4263 | param:Fog.ConditionOptionalPaid | 1 | 0 | 1 |
| 4264 | param:FromDraftNotes | 1 | 0 | 1 |
| 4265 | param:GainLife.ConditionLifeAmount | 1 | 0 | 1 |
| 4266 | param:GainLife.ConditionLifeTotal | 1 | 0 | 1 |
| 4267 | param:GainLife.ConditionOptionalPaid | 1 | 0 | 1 |
| 4268 | param:GainLife.ConditionPhases | 1 | 0 | 1 |
| 4269 | param:GainLife.ConditionPlayerTurn | 1 | 0 | 1 |
| 4270 | param:GainLife.ConditionSVarCompare | 1 | 0 | 1 |
| 4271 | param:GainLife.LockInText | 1 | 0 | 1 |
| 4272 | param:GainLife.SVarCompare | 1 | 0 | 1 |
| 4273 | param:GenericChoice.ConditionPresent | 1 | 0 | 1 |
| 4274 | param:GenericChoice.ConditionZone | 1 | 0 | 1 |
| 4275 | param:GenericChoice.NumRandomChoices | 1 | 0 | 1 |
| 4276 | param:GenericChoice.Pawprint | 1 | 0 | 1 |
| 4277 | param:GenericChoice.TargetType | 1 | 0 | 1 |
| 4278 | param:Goad.NoLonger | 1 | 0 | 1 |
| 4279 | param:IgnoreEffectCost | 1 | 0 | 1 |
| 4280 | param:ImmediateTrigger.Defined | 1 | 0 | 1 |
| 4281 | param:ImmediateTrigger.IsPresent | 1 | 0 | 1 |
| 4282 | param:ImmediateTrigger.PresentZone | 1 | 0 | 1 |
| 4283 | param:ImmediateTrigger.RememberDiscarded | 1 | 0 | 1 |
| 4284 | param:ImmediateTrigger.XAnnounceTitle | 1 | 0 | 1 |
| 4285 | param:ImmediateTrigger.XColor | 1 | 0 | 1 |
| 4286 | param:ImprintCards | 1 | 0 | 1 |
| 4287 | param:Incubate.Defined | 1 | 0 | 1 |
| 4288 | param:Investigate.RememberInvestigatingPlayers | 1 | 0 | 1 |
| 4289 | param:Investigate.ValidTgts | 1 | 0 | 1 |
| 4290 | param:KeywordDefined | 1 | 0 | 1 |
| 4291 | param:LoseLife.AnnounceType | 1 | 0 | 1 |
| 4292 | param:LoseLife.Max | 1 | 0 | 1 |
| 4293 | param:LoseLife.Min | 1 | 0 | 1 |
| 4294 | param:LoseLife.ModeCost | 1 | 0 | 1 |
| 4295 | param:LoseLife.Pawprint | 1 | 0 | 1 |
| 4296 | param:LoseLife.ReduceAmount | 1 | 0 | 1 |
| 4297 | param:LoseLife.XMax | 1 | 0 | 1 |
| 4298 | param:MakeCard.AttachedTo | 1 | 0 | 1 |
| 4299 | param:MakeCard.Booster | 1 | 0 | 1 |
| 4300 | param:MakeCard.FaceDown | 1 | 0 | 1 |
| 4301 | param:MakeCard.Filter | 1 | 0 | 1 |
| 4302 | param:MakeCard.OptionPrompt | 1 | 0 | 1 |
| 4303 | param:MakeCard.SpellbookAmount | 1 | 0 | 1 |
| 4304 | param:MakeCard.TargetType | 1 | 0 | 1 |
| 4305 | param:Mana.ConditionZone | 1 | 0 | 1 |
| 4306 | param:Mana.Each | 1 | 0 | 1 |
| 4307 | param:ManaCost | 1 | 0 | 1 |
| 4308 | param:Manifest.Activator | 1 | 0 | 1 |
| 4309 | param:Manifest.TargetMin | 1 | 0 | 1 |
| 4310 | param:Manifest.ValidTgts | 1 | 0 | 1 |
| 4311 | param:ManifestDread.ConditionCheckSVar | 1 | 0 | 1 |
| 4312 | param:Mill.ConditionCheckSVar | 1 | 0 | 1 |
| 4313 | param:Mill.ConditionManaSpent | 1 | 0 | 1 |
| 4314 | param:Mill.ModeCost | 1 | 0 | 1 |
| 4315 | param:Mill.ShowMilledCards | 1 | 0 | 1 |
| 4316 | param:MoveCounter.CheckSVar | 1 | 0 | 1 |
| 4317 | param:MoveCounter.RememberAmount | 1 | 0 | 1 |
| 4318 | param:MoveCounter.SVarCompare | 1 | 0 | 1 |
| 4319 | param:MoveCounter.ValidDefined | 1 | 0 | 1 |
| 4320 | param:MultiplyCounter.ConditionSVarCompare | 1 | 0 | 1 |
| 4321 | param:MustBlock.CheckSVar | 1 | 0 | 1 |
| 4322 | param:MustBlock.Choices | 1 | 0 | 1 |
| 4323 | param:MustBlock.Chooser | 1 | 0 | 1 |
| 4324 | param:MustBlock.SVarCompare | 1 | 0 | 1 |
| 4325 | param:OpponentTurn | 1 | 0 | 1 |
| 4326 | param:OptionQuestion | 1 | 0 | 1 |
| 4327 | param:Pawprint | 1 | 0 | 1 |
| 4328 | param:PeekAndReveal.CheckSVar | 1 | 0 | 1 |
| 4329 | param:Phases.Announce | 1 | 0 | 1 |
| 4330 | param:Phases.AnnounceTitle | 1 | 0 | 1 |
| 4331 | param:Phases.RememberValids | 1 | 0 | 1 |
| 4332 | param:Phases.Tapped | 1 | 0 | 1 |
| 4333 | param:Play.Boast | 1 | 0 | 1 |
| 4334 | param:Play.CastFaceDown | 1 | 0 | 1 |
| 4335 | param:Play.ChoiceNum | 1 | 0 | 1 |
| 4336 | param:Play.Condition | 1 | 0 | 1 |
| 4337 | param:Play.ControlledByPlayer | 1 | 0 | 1 |
| 4338 | param:Play.Mandatory | 1 | 0 | 1 |
| 4339 | param:Play.PlayRaiseCost | 1 | 0 | 1 |
| 4340 | param:Play.PlayReduceCost | 1 | 0 | 1 |
| 4341 | param:Play.PlayerTurn | 1 | 0 | 1 |
| 4342 | param:Play.RandomNum | 1 | 0 | 1 |
| 4343 | param:Play.RememberObjects | 1 | 0 | 1 |
| 4344 | param:Play.ReplaceIlluMask | 1 | 0 | 1 |
| 4345 | param:Play.ShowCards | 1 | 0 | 1 |
| 4346 | param:Play.TargetMax | 1 | 0 | 1 |
| 4347 | param:Play.TargetsForEachPlayer | 1 | 0 | 1 |
| 4348 | param:Play.ZoneRegardless | 1 | 0 | 1 |
| 4349 | param:Poison.ConditionCheckSVar | 1 | 0 | 1 |
| 4350 | param:PresentCompare | 1 | 0 | 1 |
| 4351 | param:PreventDamage.CardChoices | 1 | 0 | 1 |
| 4352 | param:PreventDamage.CheckSVar | 1 | 0 | 1 |
| 4353 | param:PreventDamage.CombatDamage | 1 | 0 | 1 |
| 4354 | param:PreventDamage.PlayerChoices | 1 | 0 | 1 |
| 4355 | param:PreventDamage.Random | 1 | 0 | 1 |
| 4356 | param:PreventDamage.SVarCompare | 1 | 0 | 1 |
| 4357 | param:Proliferate.RememberPut | 1 | 0 | 1 |
| 4358 | param:Protection.Activator | 1 | 0 | 1 |
| 4359 | param:Protection.ConditionCheckSVar | 1 | 0 | 1 |
| 4360 | param:Protection.ConditionDefined | 1 | 0 | 1 |
| 4361 | param:Protection.ConditionPresent | 1 | 0 | 1 |
| 4362 | param:Protection.Duration | 1 | 0 | 1 |
| 4363 | param:Pump.ConditionManaSpent | 1 | 0 | 1 |
| 4364 | param:Pump.ConditionPlayerContains | 1 | 0 | 1 |
| 4365 | param:Pump.ConditionPlayerDefined | 1 | 0 | 1 |
| 4366 | param:Pump.CounterNum | 1 | 0 | 1 |
| 4367 | param:Pump.NoRepetition | 1 | 0 | 1 |
| 4368 | param:Pump.Pawprint | 1 | 0 | 1 |
| 4369 | param:Pump.RandomKWNum | 1 | 0 | 1 |
| 4370 | param:Pump.TargetingPlayer | 1 | 0 | 1 |
| 4371 | param:Pump.UnlessResolveSubs | 1 | 0 | 1 |
| 4372 | param:PumpAll.AtEOT | 1 | 0 | 1 |
| 4373 | param:PumpAll.Condition | 1 | 0 | 1 |
| 4374 | param:PumpAll.ConditionPhases | 1 | 0 | 1 |
| 4375 | param:PumpAll.ConditionPlayerTurn | 1 | 0 | 1 |
| 4376 | param:PumpAll.ConditionSVarCompare | 1 | 0 | 1 |
| 4377 | param:PumpAll.GameActivationLimit | 1 | 0 | 1 |
| 4378 | param:PumpAll.SVarCompare | 1 | 0 | 1 |
| 4379 | param:PutCounter.AltChoiceForEach | 1 | 0 | 1 |
| 4380 | param:PutCounter.AnnounceType | 1 | 0 | 1 |
| 4381 | param:PutCounter.ConditionPhases | 1 | 0 | 1 |
| 4382 | param:PutCounter.ConditionPlayerContains | 1 | 0 | 1 |
| 4383 | param:PutCounter.ConditionPlayerDefined | 1 | 0 | 1 |
| 4384 | param:PutCounter.ConditionZone | 1 | 0 | 1 |
| 4385 | param:PutCounter.DividedUpTo | 1 | 0 | 1 |
| 4386 | param:PutCounter.ForColor | 1 | 0 | 1 |
| 4387 | param:PutCounter.Mandatory | 1 | 0 | 1 |
| 4388 | param:PutCounter.OnlyNewKind | 1 | 0 | 1 |
| 4389 | param:PutCounter.Pawprint | 1 | 0 | 1 |
| 4390 | param:PutCounter.PresentDefined | 1 | 0 | 1 |
| 4391 | param:PutCounter.PutOnDefined | 1 | 0 | 1 |
| 4392 | param:PutCounter.PutOnEachOther | 1 | 0 | 1 |
| 4393 | param:PutCounter.RandomNumTargets | 1 | 0 | 1 |
| 4394 | param:PutCounter.RandomType | 1 | 0 | 1 |
| 4395 | param:PutCounter.SharedKeywords | 1 | 0 | 1 |
| 4396 | param:PutCounter.SharedKeywordsZone | 1 | 0 | 1 |
| 4397 | param:PutCounter.SharedRestrictions | 1 | 0 | 1 |
| 4398 | param:PutCounter.SpecifyCounter | 1 | 0 | 1 |
| 4399 | param:PutCounter.TargetsAtRandom | 1 | 0 | 1 |
| 4400 | param:PutCounter.TypeList | 1 | 0 | 1 |
| 4401 | param:PutCounter.UniqueType | 1 | 0 | 1 |
| 4402 | param:PutCounter.UnlessResolveSubs | 1 | 0 | 1 |
| 4403 | param:PutCounter.ValidCards | 1 | 0 | 1 |
| 4404 | param:PutCounterAll.ConditionPhases | 1 | 0 | 1 |
| 4405 | param:PutCounterAll.ConditionPlayerTurn | 1 | 0 | 1 |
| 4406 | param:PutCounterAll.ModeCost | 1 | 0 | 1 |
| 4407 | param:PutCounterAll.PowerUp | 1 | 0 | 1 |
| 4408 | param:PutCounterAll.RememberAmount | 1 | 0 | 1 |
| 4409 | param:PutCounterAll.RememberPut | 1 | 0 | 1 |
| 4410 | param:Regenerate.CheckSVar | 1 | 0 | 1 |
| 4411 | param:Regenerate.ConditionCheckSVar | 1 | 0 | 1 |
| 4412 | param:Regenerate.ConditionZone | 1 | 0 | 1 |
| 4413 | param:Regenerate.RememberObjects | 1 | 0 | 1 |
| 4414 | param:Regenerate.SVarCompare | 1 | 0 | 1 |
| 4415 | param:RememberTargets | 1 | 0 | 1 |
| 4416 | param:RemoveCounter.ChoiceNum | 1 | 0 | 1 |
| 4417 | param:RemoveCounter.ChoiceZone | 1 | 0 | 1 |
| 4418 | param:RemoveCounter.ConditionCheckSVar | 1 | 0 | 1 |
| 4419 | param:RemoveCounter.ConditionPresent | 1 | 0 | 1 |
| 4420 | param:RemoveCounter.CounterNumShared | 1 | 0 | 1 |
| 4421 | param:RemoveCounter.IsPresent | 1 | 0 | 1 |
| 4422 | param:RemoveCounter.PlayerTurn | 1 | 0 | 1 |
| 4423 | param:RemoveCounter.PresentZone | 1 | 0 | 1 |
| 4424 | param:RemoveCounter.UnlessResolveSubs | 1 | 0 | 1 |
| 4425 | param:RemoveKeyword | 1 | 0 | 1 |
| 4426 | param:RemoveNonManaAbilities | 1 | 0 | 1 |
| 4427 | param:Repeat.RepeatOptionalDecider | 1 | 0 | 1 |
| 4428 | param:RepeatEach.CheckSVar | 1 | 0 | 1 |
| 4429 | param:RepeatEach.ConditionDefined | 1 | 0 | 1 |
| 4430 | param:RepeatEach.ConditionManaSpent | 1 | 0 | 1 |
| 4431 | param:RepeatEach.ConditionZone | 1 | 0 | 1 |
| 4432 | param:RepeatEach.DefinedCards:DirectRemembered.Land | 1 | 0 | 1 |
| 4433 | param:RepeatEach.DefinedCards:Remembered.Plains | 1 | 0 | 1 |
| 4434 | param:RepeatEach.DefinedCards:RememberedCard | 1 | 0 | 1 |
| 4435 | param:RepeatEach.DefinedCards:RememberedLKI | 1 | 0 | 1 |
| 4436 | param:RepeatEach.IsCurse | 1 | 0 | 1 |
| 4437 | param:RepeatEach.LoseLifeMap | 1 | 0 | 1 |
| 4438 | param:RepeatEach.OptionPrompt | 1 | 0 | 1 |
| 4439 | param:RepeatEach.Optional | 1 | 0 | 1 |
| 4440 | param:RepeatEach.PrecostDesc | 1 | 0 | 1 |
| 4441 | param:RepeatEach.RepeatPlayers:.Chosen,You | 1 | 0 | 1 |
| 4442 | param:RepeatEach.RepeatPlayers:ImprintedController | 1 | 0 | 1 |
| 4443 | param:RepeatEach.RepeatPlayers:NonOpponent | 1 | 0 | 1 |
| 4444 | param:RepeatEach.RepeatPlayers:OppNonRememberedController | 1 | 0 | 1 |
| 4445 | param:RepeatEach.RepeatPlayers:Opponent.LostLifeThisTurn | 1 | 0 | 1 |
| 4446 | param:RepeatEach.RepeatPlayers:Player.Allies | 1 | 0 | 1 |
| 4447 | param:RepeatEach.RepeatPlayers:Player.NotedForDiscard | 1 | 0 | 1 |
| 4448 | param:RepeatEach.RepeatPlayers:Player.NotedForFame | 1 | 0 | 1 |
| 4449 | param:RepeatEach.RepeatPlayers:Player.NotedForFortune | 1 | 0 | 1 |
| 4450 | param:RepeatEach.RepeatPlayers:Player.NotedForFriends | 1 | 0 | 1 |
| 4451 | param:RepeatEach.RepeatPlayers:Player.NotedForMoney | 1 | 0 | 1 |
| 4452 | param:RepeatEach.RepeatPlayers:Player.NotedForSecrets | 1 | 0 | 1 |
| 4453 | param:RepeatEach.RepeatPlayers:Player.YourTeam | 1 | 0 | 1 |
| 4454 | param:RepeatEach.RepeatPlayers:RememberedController | 1 | 0 | 1 |
| 4455 | param:RepeatEach.RepeatPlayers:TargetedAndYou | 1 | 0 | 1 |
| 4456 | param:RepeatEach.RepeatPlayers:TriggeredAttackedTarget | 1 | 0 | 1 |
| 4457 | param:RepeatEach.RepeatPlayers:You | 1 | 0 | 1 |
| 4458 | param:RepeatEach.RepeatSpellAbilities | 1 | 0 | 1 |
| 4459 | param:RepeatEach.SVarCompare | 1 | 0 | 1 |
| 4460 | param:RepeatEach.TgtZone | 1 | 0 | 1 |
| 4461 | param:RepeatEach.Ultimate | 1 | 0 | 1 |
| 4462 | param:RepeatEach.XMax | 1 | 0 | 1 |
| 4463 | param:Reveal.PlayerTurn | 1 | 0 | 1 |
| 4464 | param:Reveal.RevealTitle | 1 | 0 | 1 |
| 4465 | param:Reveal.RevealToAll | 1 | 0 | 1 |
| 4466 | param:RevealHand.Optional | 1 | 0 | 1 |
| 4467 | param:RevealHand.PlayerTurn | 1 | 0 | 1 |
| 4468 | param:RevealHand.RememberRevealedPlayer | 1 | 0 | 1 |
| 4469 | param:RevealHand.RevealType | 1 | 0 | 1 |
| 4470 | param:RollDice.ActivationPhases | 1 | 0 | 1 |
| 4471 | param:RollDice.Defined | 1 | 0 | 1 |
| 4472 | param:RollDice.DifferentResults | 1 | 0 | 1 |
| 4473 | param:RollDice.IgnoreLower | 1 | 0 | 1 |
| 4474 | param:RollDice.MaxRollsResults | 1 | 0 | 1 |
| 4475 | param:RollDice.NoteDoubles | 1 | 0 | 1 |
| 4476 | param:RollDice.RememberHighestPlayer | 1 | 0 | 1 |
| 4477 | param:RollDice.RerollResults | 1 | 0 | 1 |
| 4478 | param:RollDice.StoreResults | 1 | 0 | 1 |
| 4479 | param:RollDice.SubsForEach | 1 | 0 | 1 |
| 4480 | param:RollDice.UseHighestRoll | 1 | 0 | 1 |
| 4481 | param:Sacrifice.ConditionSVarCompare | 1 | 0 | 1 |
| 4482 | param:Sacrifice.ConditionZone | 1 | 0 | 1 |
| 4483 | param:Sacrifice.Mandatory | 1 | 0 | 1 |
| 4484 | param:Sacrifice.ModeCost | 1 | 0 | 1 |
| 4485 | param:Sacrifice.OrOtherConditionSVarCompare | 1 | 0 | 1 |
| 4486 | param:Sacrifice.Pawprint | 1 | 0 | 1 |
| 4487 | param:Sacrifice.SacValid-missing | 1 | 0 | 1 |
| 4488 | param:Sacrifice.ShowSacrificedCards | 1 | 0 | 1 |
| 4489 | param:Sacrifice.UnlessColor | 1 | 0 | 1 |
| 4490 | param:SacrificeAll.Activator | 1 | 0 | 1 |
| 4491 | param:SacrificeAll.ConditionCheckSVar | 1 | 0 | 1 |
| 4492 | param:SacrificeAll.Controller | 1 | 0 | 1 |
| 4493 | param:SacrificeAll.ImprintSacrificed | 1 | 0 | 1 |
| 4494 | param:Scry.CheckSVar | 1 | 0 | 1 |
| 4495 | param:Scry.ConditionOptionalPaid | 1 | 0 | 1 |
| 4496 | param:Scry.ConditionPhases | 1 | 0 | 1 |
| 4497 | param:Scry.ConditionSVarCompare | 1 | 0 | 1 |
| 4498 | param:Scry.GameActivationLimit | 1 | 0 | 1 |
| 4499 | param:Scry.OrOtherConditionSVarCompare | 1 | 0 | 1 |
| 4500 | param:Scry.PlayerTurn | 1 | 0 | 1 |
| 4501 | param:Scry.SVarCompare | 1 | 0 | 1 |
| 4502 | param:SecondSVarCompare | 1 | 0 | 1 |
| 4503 | param:Seek.OrOtherConditionSVarCompare | 1 | 0 | 1 |
| 4504 | param:SetLife.ChoiceAmount | 1 | 0 | 1 |
| 4505 | param:SetLife.ChoicePrompt | 1 | 0 | 1 |
| 4506 | param:SetLife.PlayerChoices | 1 | 0 | 1 |
| 4507 | param:SetLife.Redistribute | 1 | 0 | 1 |
| 4508 | param:SetState.Amount | 1 | 0 | 1 |
| 4509 | param:SetState.Mandatory | 1 | 0 | 1 |
| 4510 | param:SetState.MinAmount | 1 | 0 | 1 |
| 4511 | param:SetState.NewState | 1 | 0 | 1 |
| 4512 | param:SetState.PresentDefined | 1 | 0 | 1 |
| 4513 | param:SetState.RevealFirst | 1 | 0 | 1 |
| 4514 | param:SetState.ValidNewFace | 1 | 0 | 1 |
| 4515 | param:Surveil.Condition | 1 | 0 | 1 |
| 4516 | param:Surveil.ConditionDefined | 1 | 0 | 1 |
| 4517 | param:Surveil.ConditionOptionalPaid | 1 | 0 | 1 |
| 4518 | param:Surveil.Exhaust | 1 | 0 | 1 |
| 4519 | param:Tap.Announce | 1 | 0 | 1 |
| 4520 | param:Tap.AnnounceTitle | 1 | 0 | 1 |
| 4521 | param:Tap.ChoicePrompt | 1 | 0 | 1 |
| 4522 | param:Tap.ConditionPhases | 1 | 0 | 1 |
| 4523 | param:Tap.ConditionPlayerTurn | 1 | 0 | 1 |
| 4524 | param:Tap.OpponentTurn | 1 | 0 | 1 |
| 4525 | param:Tap.RememberTargets | 1 | 0 | 1 |
| 4526 | param:Tap.SVarCompare | 1 | 0 | 1 |
| 4527 | param:Tap.Tapper | 1 | 0 | 1 |
| 4528 | param:Tap.TargetsAtRandom | 1 | 0 | 1 |
| 4529 | param:Tap.XColor | 1 | 0 | 1 |
| 4530 | param:TapAll.RememberTargets | 1 | 0 | 1 |
| 4531 | param:TapAll.UnlessResolveSubs | 1 | 0 | 1 |
| 4532 | param:TapOrUntap.Tapper | 1 | 0 | 1 |
| 4533 | param:TapOrUntap.TargetingPlayer | 1 | 0 | 1 |
| 4534 | param:TargetOnly.Announce | 1 | 0 | 1 |
| 4535 | param:TargetOnly.AnnounceTitle | 1 | 0 | 1 |
| 4536 | param:TargetOnly.Choices | 1 | 0 | 1 |
| 4537 | param:TargetOnly.ConditionPresent | 1 | 0 | 1 |
| 4538 | param:TargetOnly.Exhaust | 1 | 0 | 1 |
| 4539 | param:TargetOnly.Mandatory | 1 | 0 | 1 |
| 4540 | param:TargetOnly.TargetsAtRandom | 1 | 0 | 1 |
| 4541 | param:TargetOnly.staticAbilities | 1 | 0 | 1 |
| 4542 | param:TargetType | 1 | 0 | 1 |
| 4543 | param:Token.ConditionZone | 1 | 0 | 1 |
| 4544 | param:TopCardOfLibraryIs | 1 | 0 | 1 |
| 4545 | param:TransferActivator | 1 | 0 | 1 |
| 4546 | param:TwoPiles.ConditionCheckSVar | 1 | 0 | 1 |
| 4547 | param:TwoPiles.KeepRemembered | 1 | 0 | 1 |
| 4548 | param:TwoPiles.LeftRightPile | 1 | 0 | 1 |
| 4549 | param:UnlessResolveSubs | 1 | 0 | 1 |
| 4550 | param:Untap.ConditionPlayerTurn | 1 | 0 | 1 |
| 4551 | param:Untap.ConditionSVarCompare | 1 | 0 | 1 |
| 4552 | param:Untap.OpponentTurn | 1 | 0 | 1 |
| 4553 | param:Untap.Radiance | 1 | 0 | 1 |
| 4554 | param:Untap.RememberTargets | 1 | 0 | 1 |
| 4555 | param:Untap.UntapExactly | 1 | 0 | 1 |
| 4556 | param:UntapAll.ControllerUntaps | 1 | 0 | 1 |
| 4557 | param:UntapAll.OpponentTurn | 1 | 0 | 1 |
| 4558 | param:Vote.RememberVotedObjects | 1 | 0 | 1 |
| 4559 | param:Vote.TargetType | 1 | 0 | 1 |
| 4560 | param:Vote.TgtZone | 1 | 0 | 1 |
| 4561 | param:Vote.ValidTgts | 1 | 0 | 1 |
| 4562 | param:Vote.Zone | 1 | 0 | 1 |
| 4563 | param:WinsGame.ConditionSVarCompare | 1 | 0 | 1 |
| 4564 | param:XMin | 1 | 0 | 1 |
| 4565 | produced:Combo Chosen | 1 | 0 | 1 |
| 4566 | produced:Combo NotedColors | 1 | 0 | 1 |
| 4567 | produced:Special EachColorAmong_ExiledWith | 1 | 0 | 1 |
| 4568 | prompt:after-damageall | 1 | 0 | 1 |
| 4569 | prompt:after-destroyall | 1 | 0 | 1 |
| 4570 | prompt:after-diguntil | 1 | 0 | 1 |
| 4571 | prompt:after-exchangecontrol | 1 | 0 | 1 |
| 4572 | pt:Power=Targeted$CardToughness | 1 | 0 | 1 |
| 4573 | pump-param:KW."Left" pile | 1 | 0 | 1 |
| 4574 | pump-param:KW."Right" pile | 1 | 0 | 1 |
| 4575 | pump-param:KW.Annihilator:1 | 1 | 0 | 1 |
| 4576 | pump-param:KW.Blitz:CardManaCost:Spell.Creature | 1 | 0 | 1 |
| 4577 | pump-param:KW.CARDNAME can't attack. | 1 | 0 | 1 |
| 4578 | pump-param:KW.Casualty:2 | 1 | 0 | 1 |
| 4579 | pump-param:KW.Cumulative upkeep:1 | 1 | 0 | 1 |
| 4580 | pump-param:KW.Cumulative upkeep:2 | 1 | 0 | 1 |
| 4581 | pump-param:KW.Embalm:CardManaCost | 1 | 0 | 1 |
| 4582 | pump-param:KW.Encore:CardManaCost | 1 | 0 | 1 |
| 4583 | pump-param:KW.Equip:1 | 1 | 0 | 1 |
| 4584 | pump-param:KW.Escape:3 B ExileFromGrave<4/Card.Other/other> | 1 | 0 | 1 |
| 4585 | pump-param:KW.Escape:CardManaCost ExileFromGrave<2/Card.Other/other> | 1 | 0 | 1 |
| 4586 | pump-param:KW.Escape:CardManaCost ExileFromGrave<3/Card.Other/other> | 1 | 0 | 1 |
| 4587 | pump-param:KW.Flashback:2 R G | 1 | 0 | 1 |
| 4588 | pump-param:KW.HIDDEN Damage that would be dealt to CARDNAME can't be redirected. | 1 | 0 | 1 |
| 4589 | pump-param:KW.Harmonize | 1 | 0 | 1 |
| 4590 | pump-param:KW.Hexproof:Black | 1 | 0 | 1 |
| 4591 | pump-param:KW.Hexproof:Blue | 1 | 0 | 1 |
| 4592 | pump-param:KW.Jump-start | 1 | 0 | 1 |
| 4593 | pump-param:KW.Landwalk | 1 | 0 | 1 |
| 4594 | pump-param:KW.Landwalk:ChosenType.Snow:Snow ChosenType | 1 | 0 | 1 |
| 4595 | pump-param:KW.Mobilize:1 | 1 | 0 | 1 |
| 4596 | pump-param:KW.Offspring:1 | 1 | 0 | 1 |
| 4597 | pump-param:KW.Protection:Creature | 1 | 0 | 1 |
| 4598 | pump-param:KW.Protection:Player.OpponentOf PlayerUID_ChosenPlayerUID:all opponents of ChosenPlayerName | 1 | 0 | 1 |
| 4599 | pump-param:KW.Prowess | 1 | 0 | 1 |
| 4600 | pump-param:KW.Rampage:2 | 1 | 0 | 1 |
| 4601 | pump-param:KW.Rampage:3 | 1 | 0 | 1 |
| 4602 | pump-param:KW.Storm | 1 | 0 | 1 |
| 4603 | pump-param:KW.Unearth:1 R | 1 | 0 | 1 |
| 4604 | pump-param:KW.Unearth:5 | 1 | 0 | 1 |
| 4605 | pump-param:KW.Unearth:CardManaCost | 1 | 0 | 1 |
| 4606 | pump-param:KW.Ward:1 | 1 | 0 | 1 |
| 4607 | pump-param:KW.Warp:0 | 1 | 0 | 1 |
| 4608 | reflect-valid:Defined.Imprinted | 1 | 0 | 1 |
| 4609 | repeat:Abandon.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4610 | repeat:AlterAttribute.Defined | 1 | 0 | 1 |
| 4611 | repeat:Attach.Choices | 1 | 0 | 1 |
| 4612 | repeat:Attach.RememberAttached | 1 | 0 | 1 |
| 4613 | repeat:Bookkeeping.RememberZone | 1 | 0 | 1 |
| 4614 | repeat:Bookkeeping.UnlessPayer | 1 | 0 | 1 |
| 4615 | repeat:ChangeZone.AlternativeDecider | 1 | 0 | 1 |
| 4616 | repeat:ChangeZone.AttachedTo | 1 | 0 | 1 |
| 4617 | repeat:ChangeZone.RememberSearcher | 1 | 0 | 1 |
| 4618 | repeat:ChangeZone.ShowCurrentCard | 1 | 0 | 1 |
| 4619 | repeat:ChooseCard.Amount | 1 | 0 | 1 |
| 4620 | repeat:ChooseCard.ChoiceTitleAppend | 1 | 0 | 1 |
| 4621 | repeat:ChooseCard.ConditionDefined | 1 | 0 | 1 |
| 4622 | repeat:ChooseNumber.Max.expr | 1 | 0 | 1 |
| 4623 | repeat:ChoosePlayer.RememberChosen | 1 | 0 | 1 |
| 4624 | repeat:Cleanup.ConditionPresent | 1 | 0 | 1 |
| 4625 | repeat:Cleanup.ForgetDefined | 1 | 0 | 1 |
| 4626 | repeat:Clone.CloneTarget | 1 | 0 | 1 |
| 4627 | repeat:Clone.Defined | 1 | 0 | 1 |
| 4628 | repeat:CopyPermanent.AttachedTo | 1 | 0 | 1 |
| 4629 | repeat:CopyPermanent.Defined | 1 | 0 | 1 |
| 4630 | repeat:CopySpellAbility.Controller | 1 | 0 | 1 |
| 4631 | repeat:CopySpellAbility.RememberCopies | 1 | 0 | 1 |
| 4632 | repeat:Counter.StackDescription | 1 | 0 | 1 |
| 4633 | repeat:Counter.UnlessPayer | 1 | 0 | 1 |
| 4634 | repeat:DamageAll.NumDmg.expr | 1 | 0 | 1 |
| 4635 | repeat:DealDamage.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4636 | repeat:DelayedTrigger.ConditionDefined | 1 | 0 | 1 |
| 4637 | repeat:DelayedTrigger.Execute.expr | 1 | 0 | 1 |
| 4638 | repeat:DelayedTrigger.ValidCard | 1 | 0 | 1 |
| 4639 | repeat:Destroy.ConditionCheckSVar | 1 | 0 | 1 |
| 4640 | repeat:Destroy.StackDescription | 1 | 0 | 1 |
| 4641 | repeat:Destroy.UnlessPayer | 1 | 0 | 1 |
| 4642 | repeat:Dig.ChangeValid | 1 | 0 | 1 |
| 4643 | repeat:Dig.DigNum.expr | 1 | 0 | 1 |
| 4644 | repeat:DigUntil.Defined | 1 | 0 | 1 |
| 4645 | repeat:DigUntil.RememberFound | 1 | 0 | 1 |
| 4646 | repeat:DigUntil.RememberRevealed | 1 | 0 | 1 |
| 4647 | repeat:Draw.NumCards | 1 | 0 | 1 |
| 4648 | repeat:Draw.UnlessPayer | 1 | 0 | 1 |
| 4649 | repeat:Fight.Defined | 1 | 0 | 1 |
| 4650 | repeat:GainControl.Choices | 1 | 0 | 1 |
| 4651 | repeat:GainControl.Defined | 1 | 0 | 1 |
| 4652 | repeat:ImmediateTrigger.Execute.expr | 1 | 0 | 1 |
| 4653 | repeat:ImmediateTrigger.RememberObjects | 1 | 0 | 1 |
| 4654 | repeat:LoseLife.ConditionDefined | 1 | 0 | 1 |
| 4655 | repeat:LoseLife.Defined | 1 | 0 | 1 |
| 4656 | repeat:LoseLife.LifeAmount | 1 | 0 | 1 |
| 4657 | repeat:MakeCard.DefinedName | 1 | 0 | 1 |
| 4658 | repeat:MakeCard.RememberMade | 1 | 0 | 1 |
| 4659 | repeat:Mana.Amount.expr | 1 | 0 | 1 |
| 4660 | repeat:PeekAndReveal.Defined | 1 | 0 | 1 |
| 4661 | repeat:PeekAndReveal.PeekAmount.expr | 1 | 0 | 1 |
| 4662 | repeat:Play.Controller | 1 | 0 | 1 |
| 4663 | repeat:Play.Defined | 1 | 0 | 1 |
| 4664 | repeat:Pump.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4665 | repeat:Pump.RememberPumped | 1 | 0 | 1 |
| 4666 | repeat:PumpAll.ShowCurrentCard | 1 | 0 | 1 |
| 4667 | repeat:PumpAll.UnlessPayer | 1 | 0 | 1 |
| 4668 | repeat:PutCounter.Choices | 1 | 0 | 1 |
| 4669 | repeat:PutCounter.CounterNum.expr | 1 | 0 | 1 |
| 4670 | repeat:PutCounter.RememberCards | 1 | 0 | 1 |
| 4671 | repeat:PutCounterAll.ValidCards | 1 | 0 | 1 |
| 4672 | repeat:Reveal.RememberRevealed | 1 | 0 | 1 |
| 4673 | repeat:Reveal.RevealDefined | 1 | 0 | 1 |
| 4674 | repeat:Sacrifice.SacValid | 1 | 0 | 1 |
| 4675 | repeat:SacrificeAll.ValidCards | 1 | 0 | 1 |
| 4676 | repeat:Shuffle.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4677 | repeat:StoreSVar.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4678 | repeat:Tap.CardChoices | 1 | 0 | 1 |
| 4679 | repeat:Tap.ChoiceAmount | 1 | 0 | 1 |
| 4680 | repeat:Tap.ConditionCheckSVar.expr | 1 | 0 | 1 |
| 4681 | repeat:Tap.RememberTapped | 1 | 0 | 1 |
| 4682 | repeat:Tap.Tapper | 1 | 0 | 1 |
| 4683 | repeat:Token.ConditionDefined | 1 | 0 | 1 |
| 4684 | replacement:AddCounter.OnlyOnePoison | 1 | 0 | 1 |
| 4685 | replacement:AssembleContraption.AssembleTwo | 1 | 0 | 1 |
| 4686 | replacement:Attached.ChooseCard | 1 | 0 | 1 |
| 4687 | replacement:Attached.ChooseColor | 1 | 0 | 1 |
| 4688 | replacement:Attached.ChooseName | 1 | 0 | 1 |
| 4689 | replacement:Connive.DBDraw | 1 | 0 | 1 |
| 4690 | replacement:CreateToken | 1 | 0 | 1 |
| 4691 | replacement:CreateToken.DoubleToken | 1 | 0 | 1 |
| 4692 | replacement:CreateToken.ETBYourCtrl | 1 | 0 | 1 |
| 4693 | replacement:CreateToken.HalveToken | 1 | 0 | 1 |
| 4694 | replacement:DamageDone.AddCounters | 1 | 0 | 1 |
| 4695 | replacement:DamageDone.CaromDmg | 1 | 0 | 1 |
| 4696 | replacement:DamageDone.ChangeZone | 1 | 0 | 1 |
| 4697 | replacement:DamageDone.ChoosePlayer | 1 | 0 | 1 |
| 4698 | replacement:DamageDone.CreateTokensInstead | 1 | 0 | 1 |
| 4699 | replacement:DamageDone.CultistDestroy | 1 | 0 | 1 |
| 4700 | replacement:DamageDone.DamageControllerInstead | 1 | 0 | 1 |
| 4701 | replacement:DamageDone.DamageCreature | 1 | 0 | 1 |
| 4702 | replacement:DamageDone.DamageEffectYou | 1 | 0 | 1 |
| 4703 | replacement:DamageDone.DamageGuerrillasCreature | 1 | 0 | 1 |
| 4704 | replacement:DamageDone.DamageSourceInstead | 1 | 0 | 1 |
| 4705 | replacement:DamageDone.DamageYou | 1 | 0 | 1 |
| 4706 | replacement:DamageDone.DealDamage | 1 | 0 | 1 |
| 4707 | replacement:DamageDone.DmgTrice | 1 | 0 | 1 |
| 4708 | replacement:DamageDone.DmgTwo | 1 | 0 | 1 |
| 4709 | replacement:DamageDone.DmgYou | 1 | 0 | 1 |
| 4710 | replacement:DamageDone.ExileCards | 1 | 0 | 1 |
| 4711 | replacement:DamageDone.ExileFromLibInstead | 1 | 0 | 1 |
| 4712 | replacement:DamageDone.GainLife | 1 | 0 | 1 |
| 4713 | replacement:DamageDone.GeneralDmg | 1 | 0 | 1 |
| 4714 | replacement:DamageDone.GideonSac | 1 | 0 | 1 |
| 4715 | replacement:DamageDone.GraceDmg | 1 | 0 | 1 |
| 4716 | replacement:DamageDone.HazduhrDmg | 1 | 0 | 1 |
| 4717 | replacement:DamageDone.HostilityTokens | 1 | 0 | 1 |
| 4718 | replacement:DamageDone.ImpactCounters | 1 | 0 | 1 |
| 4719 | replacement:DamageDone.ManeuverDmg | 1 | 0 | 1 |
| 4720 | replacement:DamageDone.RaziaDmg | 1 | 0 | 1 |
| 4721 | replacement:DamageDone.ReplaceDamage | 1 | 0 | 1 |
| 4722 | replacement:DamageDone.Sac | 1 | 0 | 1 |
| 4723 | replacement:DamageDone.SavingGraceDmg | 1 | 0 | 1 |
| 4724 | replacement:DamageDone.ShuffleCreature | 1 | 0 | 1 |
| 4725 | replacement:DamageDone.Token | 1 | 0 | 1 |
| 4726 | replacement:DamageDone.TurnTheTables | 1 | 0 | 1 |
| 4727 | replacement:DamageDone.WardDmg | 1 | 0 | 1 |
| 4728 | replacement:DamageDone.ZealousDmg | 1 | 0 | 1 |
| 4729 | replacement:DamageDone.ZhalfirinDmg | 1 | 0 | 1 |
| 4730 | replacement:DeclareBlocker.DBCamouflage | 1 | 0 | 1 |
| 4731 | replacement:Destroy.CracklingEgress | 1 | 0 | 1 |
| 4732 | replacement:Destroy.HarmoniousEgress | 1 | 0 | 1 |
| 4733 | replacement:Destroy.RemoveDamage | 1 | 0 | 1 |
| 4734 | replacement:Draw.ABDraw | 1 | 0 | 1 |
| 4735 | replacement:Draw.AladdinDraw | 1 | 0 | 1 |
| 4736 | replacement:Draw.BounceAll | 1 | 0 | 1 |
| 4737 | replacement:Draw.DBChooseOpp | 1 | 0 | 1 |
| 4738 | replacement:Draw.EnduringRevealTop | 1 | 0 | 1 |
| 4739 | replacement:Draw.RepMangarasTome | 1 | 0 | 1 |
| 4740 | replacement:Draw.RepParallelThoughts | 1 | 0 | 1 |
| 4741 | replacement:Draw.RevealTop | 1 | 0 | 1 |
| 4742 | replacement:Draw.TutorSideboard | 1 | 0 | 1 |
| 4743 | replacement:Draw.WarDamage | 1 | 0 | 1 |
| 4744 | replacement:Draw.WasteCard | 1 | 0 | 1 |
| 4745 | replacement:Draw.WildToken | 1 | 0 | 1 |
| 4746 | replacement:Draw.WordLife | 1 | 0 | 1 |
| 4747 | replacement:Explore.DBScry | 1 | 0 | 1 |
| 4748 | replacement:Learn.Return | 1 | 0 | 1 |
| 4749 | replacement:LifeReduced.Transform | 1 | 0 | 1 |
| 4750 | replacement:Moved.DBChangeZone | 1 | 0 | 1 |
| 4751 | replacement:Moved.DBChooseBasic | 1 | 0 | 1 |
| 4752 | replacement:Moved.DBPutCounter | 1 | 0 | 1 |
| 4753 | replacement:Moved.DBTapped | 1 | 0 | 1 |
| 4754 | replacement:Moved.ETBYourCtrl | 1 | 0 | 1 |
| 4755 | replacement:Moved.EffDBChangeZone | 1 | 0 | 1 |
| 4756 | replacement:Moved.EnterAsCopy | 1 | 0 | 1 |
| 4757 | replacement:Moved.JayaMoveExile | 1 | 0 | 1 |
| 4758 | replacement:Moved.LoseLife | 1 | 0 | 1 |
| 4759 | replacement:Moved.PutLibrary | 1 | 0 | 1 |
| 4760 | replacement:Moved.PutP1P1 | 1 | 0 | 1 |
| 4761 | replacement:Moved.RepExile | 1 | 0 | 1 |
| 4762 | replacement:Moved.ReplaceHand | 1 | 0 | 1 |
| 4763 | replacement:Moved.ReturnToHand | 1 | 0 | 1 |
| 4764 | replacement:Moved.RuneswordExile | 1 | 0 | 1 |
| 4765 | replacement:Moved.SphereTapped | 1 | 0 | 1 |
| 4766 | replacement:Moved.TrigPrepare | 1 | 0 | 1 |
| 4767 | replacement:PayLife.ExileTop | 1 | 0 | 1 |
| 4768 | replacement:Planeswalk.Chaos | 1 | 0 | 1 |
| 4769 | replacement:RemoveCounter | 1 | 0 | 1 |
| 4770 | replacement:Scry.ScryP1 | 1 | 0 | 1 |
| 4771 | replacement:Transform.Attach | 1 | 0 | 1 |
| 4772 | replacement:Transform.DBChoose | 1 | 0 | 1 |
| 4773 | replacement:TurnFaceUp.MorphChoice | 1 | 0 | 1 |
| 4774 | replacement:Untap.RepPutCounter | 1 | 0 | 1 |
| 4775 | replacement:Untap.RepRemoveCounter | 1 | 0 | 1 |
| 4776 | replacement:prevent:ActiveZones | 1 | 0 | 1 |
| 4777 | replacement:prevent:ValidCause | 1 | 0 | 1 |
| 4778 | selector:AdventureCard | 1 | 0 | 1 |
| 4779 | selector:Angrath | 1 | 0 | 1 |
| 4780 | selector:AttachedTo Creature.EquippedBy | 1 | 0 | 1 |
| 4781 | selector:ChosenCtrl | 1 | 0 | 1 |
| 4782 | selector:EnteredUnder You | 1 | 0 | 1 |
| 4783 | selector:HasCounters | 1 | 0 | 1 |
| 4784 | selector:IsSolved | 1 | 0 | 1 |
| 4785 | selector:NotedNameNobleBanneret | 1 | 0 | 1 |
| 4786 | selector:Rowan | 1 | 0 | 1 |
| 4787 | selector:blockingSource | 1 | 0 | 1 |
| 4788 | selector:blockingValid Creature.EquippedBy | 1 | 0 | 1 |
| 4789 | selector:blockingValid Goblin | 1 | 0 | 1 |
| 4790 | selector:blockingValid Orc | 1 | 0 | 1 |
| 4791 | selector:counters_LT3_LEVEL | 1 | 0 | 1 |
| 4792 | selector:counters_LT8_LEVEL | 1 | 0 | 1 |
| 4793 | selector:dealtDamagetoAny | 1 | 0 | 1 |
| 4794 | selector:enchanted | 1 | 0 | 1 |
| 4795 | selector:hasKeywordFlash | 1 | 0 | 1 |
| 4796 | selector:modified | 1 | 0 | 1 |
| 4797 | selector:namedBride's Gown | 1 | 0 | 1 |
| 4798 | selector:namedGroom's Finery | 1 | 0 | 1 |
| 4799 | shape:exchangeTargetCount | 1 | 0 | 1 |
| 4800 | static-param:Continuous.AddAbility.ChangeZoneAll | 1 | 0 | 1 |
| 4801 | static-param:Continuous.AddAbility.ChooseColor | 1 | 0 | 1 |
| 4802 | static-param:Continuous.AddAbility.ChooseSource | 1 | 0 | 1 |
| 4803 | static-param:Continuous.AddAbility.ControlPlayer | 1 | 0 | 1 |
| 4804 | static-param:Continuous.AddAbility.DamageAll | 1 | 0 | 1 |
| 4805 | static-param:Continuous.AddAbility.DelayedTrigger | 1 | 0 | 1 |
| 4806 | static-param:Continuous.AddAbility.MakeCard | 1 | 0 | 1 |
| 4807 | static-param:Continuous.AddAbility.Mill | 1 | 0 | 1 |
| 4808 | static-param:Continuous.AddAbility.Regenerate | 1 | 0 | 1 |
| 4809 | static-param:Continuous.AddAbility.RemoveCounter | 1 | 0 | 1 |
| 4810 | static-param:Continuous.AddAbility.SacrificeAll | 1 | 0 | 1 |
| 4811 | static-param:Continuous.AddAbility.SetState | 1 | 0 | 1 |
| 4812 | static-param:Continuous.AdditionalVillainousChoice | 1 | 0 | 1 |
| 4813 | static-param:Continuous.AdditionalVote | 1 | 0 | 1 |
| 4814 | static-param:Continuous.CalcKeywordN | 1 | 0 | 1 |
| 4815 | static-param:Continuous.ChangeColorWordsTo | 1 | 0 | 1 |
| 4816 | static-param:Continuous.ControlOpponentsSearchingLibrary | 1 | 0 | 1 |
| 4817 | static-param:Continuous.DeclaresBlockers | 1 | 0 | 1 |
| 4818 | static-param:Continuous.FromDraftNotes | 1 | 0 | 1 |
| 4819 | static-param:Continuous.GainTextAbilities | 1 | 0 | 1 |
| 4820 | static-param:Continuous.GainTextOf | 1 | 0 | 1 |
| 4821 | static-param:Continuous.GainsStickerAbilitiesOf | 1 | 0 | 1 |
| 4822 | static-param:Continuous.GainsStickerAbilitiesOfDefined | 1 | 0 | 1 |
| 4823 | static-param:Continuous.IgnoreEffectCost | 1 | 0 | 1 |
| 4824 | static-param:Continuous.KeywordDefined | 1 | 0 | 1 |
| 4825 | static-param:Continuous.LockInText | 1 | 0 | 1 |
| 4826 | static-param:Continuous.SecondSVarCompare | 1 | 0 | 1 |
| 4827 | static:AlternativeCost:cost:X | 1 | 0 | 1 |
| 4828 | static:AlternativeCost:count:PlayerCountPropertyYou | 1 | 0 | 1 |
| 4829 | static:AlternativeCost:param:XAlternative | 1 | 0 | 1 |
| 4830 | static:AlternativeCost:validCard:Card.Rune | 1 | 0 | 1 |
| 4831 | static:AlternativeCost:validSA:Spell.Samurai | 1 | 0 | 1 |
| 4832 | static:CantAttach:param:ValidCardToTarget | 1 | 0 | 1 |
| 4833 | static:CantBeActivated:selector:ChosenCard | 1 | 0 | 1 |
| 4834 | static:CantBeActivated:valid_sa:Activated.!ManaAbility+!Loyalty | 1 | 0 | 1 |
| 4835 | static:CantBeCast:selector:cmcEven | 1 | 0 | 1 |
| 4836 | static:CantBeCast:selector:namedTidal Influence | 1 | 0 | 1 |
| 4837 | static:CantBeCast:selector:setARN | 1 | 0 | 1 |
| 4838 | static:CantBeCast:selector:sharesCardTypeWith EachTopLibrary | 1 | 0 | 1 |
| 4839 | static:CantBeCast:selector:sharesNameWith Imprinted | 1 | 0 | 1 |
| 4840 | static:CantBeCast:selector:sharesNameWith NonToken | 1 | 0 | 1 |
| 4841 | static:CantBeCast:zone:Graveyard,Hand,Library,Command,Stack | 1 | 0 | 1 |
| 4842 | static:CantBeSuspected | 1 | 0 | 1 |
| 4843 | static:CantChangeDayTime | 1 | 0 | 1 |
| 4844 | static:CantDiscard | 1 | 0 | 1 |
| 4845 | static:CantExile | 1 | 0 | 1 |
| 4846 | static:CantGainControl | 1 | 0 | 1 |
| 4847 | static:CantPhaseIn | 1 | 0 | 1 |
| 4848 | static:CantTarget:param:SourceCanOnlyTarget | 1 | 0 | 1 |
| 4849 | static:CantTarget:selector:!attackedThisTurn | 1 | 0 | 1 |
| 4850 | static:CantTarget:selector:!blockedThisTurn | 1 | 0 | 1 |
| 4851 | static:CantVenture | 1 | 0 | 1 |
| 4852 | static:CastWithFlash:condition:Ferocious | 1 | 0 | 1 |
| 4853 | static:CastWithFlash:param:Condition | 1 | 0 | 1 |
| 4854 | static:CastWithFlash:param:Phases | 1 | 0 | 1 |
| 4855 | static:CastWithFlash:param:PlayerTurn | 1 | 0 | 1 |
| 4856 | static:CastWithFlash:selector:powerEven | 1 | 0 | 1 |
| 4857 | static:CastWithFlash:selector:powerOdd | 1 | 0 | 1 |
| 4858 | static:CastWithFlash:valid_sa:Spell.Teamwork | 1 | 0 | 1 |
| 4859 | static:GainLifeRadiation | 1 | 0 | 1 |
| 4860 | static:IgnorePlaneswalkerZeroLoyaltyRule | 1 | 0 | 1 |
| 4861 | static:MaxCounter | 1 | 0 | 1 |
| 4862 | static:MayLookAt:maylookat:param.GameStage | 1 | 0 | 1 |
| 4863 | static:MayLookAt:maylookat:param.IsPresent | 1 | 0 | 1 |
| 4864 | static:MayLookAt:maylookat:zone.Library,Battlefield | 1 | 0 | 1 |
| 4865 | static:MayPlay:mayplay:effect-zone.Exile,Graveyard | 1 | 0 | 1 |
| 4866 | static:MayPlay:mayplay:no-affected | 1 | 0 | 1 |
| 4867 | static:MayPlay:mayplay:param.ActivationZone | 1 | 0 | 1 |
| 4868 | static:MayPlay:mayplay:param.AddKeyword | 1 | 0 | 1 |
| 4869 | static:MayPlay:mayplay:param.CharacteristicDefining | 1 | 0 | 1 |
| 4870 | static:MayPlay:mayplay:param.CheckThirdSVar | 1 | 0 | 1 |
| 4871 | static:MayPlay:mayplay:param.Duration | 1 | 0 | 1 |
| 4872 | static:MayPlay:mayplay:param.MayPlaySnowIgnoreColor | 1 | 0 | 1 |
| 4873 | static:MayPlay:mayplay:top-library-mixed | 1 | 0 | 1 |
| 4874 | static:MayPlay:mayplay:value | 1 | 0 | 1 |
| 4875 | static:MayPlay:mayplay:zone.All | 1 | 0 | 1 |
| 4876 | static:MayPlay:mayplay:zone.Exile,Graveyard | 1 | 0 | 1 |
| 4877 | static:MayPlay:mayplay:zone.Library,Hand | 1 | 0 | 1 |
| 4878 | static:MayPlay:mayplay:zone.Sideboard,Graveyard | 1 | 0 | 1 |
| 4879 | static:MayPlay:mayplay:zone.none | 1 | 0 | 1 |
| 4880 | static:MayPlay:valid:!OwnedBy ActivePlayer | 1 | 0 | 1 |
| 4881 | static:MayPlay:valid:!ThisTurnEnteredFrom_Battlefield | 1 | 0 | 1 |
| 4882 | static:MayPlay:valid:ControlledBy Player.Active | 1 | 0 | 1 |
| 4883 | static:MayPlay:valid:Robot | 1 | 0 | 1 |
| 4884 | static:MayPlay:valid:TopGraveyard | 1 | 0 | 1 |
| 4885 | static:MayPlay:valid:cmcLTX | 1 | 0 | 1 |
| 4886 | static:MayPlay:valid:faceUp | 1 | 0 | 1 |
| 4887 | static:MayPlay:valid:milledThisTurn | 1 | 0 | 1 |
| 4888 | static:MayPlay:valid:numColorsEQ3 | 1 | 0 | 1 |
| 4889 | static:MayPlay:valid:sharesCardTypeWith Imprinted.ExiledWithSource | 1 | 0 | 1 |
| 4890 | static:PhaseReversed | 1 | 0 | 1 |
| 4891 | static:PlotZone | 1 | 0 | 1 |
| 4892 | static:RaiseCost:activator:Player.EnchantedBy | 1 | 0 | 1 |
| 4893 | static:RaiseCost:amount:X | 1 | 0 | 1 |
| 4894 | static:RaiseCost:valid:DrawnThisTurn | 1 | 0 | 1 |
| 4895 | static:RaiseCost:valid:wasCastFromCommand | 1 | 0 | 1 |
| 4896 | static:RaiseCost:valid:wasCastFromExile | 1 | 0 | 1 |
| 4897 | static:RaiseCost:valid:wasCastFromGraveyard | 1 | 0 | 1 |
| 4898 | static:RaiseCost:validTarget:Spell | 1 | 0 | 1 |
| 4899 | static:ReduceCost:activator:You.Active | 1 | 0 | 1 |
| 4900 | static:ReduceCost:amount:Col | 1 | 0 | 1 |
| 4901 | static:ReduceCost:amount:CommanderCast | 1 | 0 | 1 |
| 4902 | static:ReduceCost:amount:CostReduction | 1 | 0 | 1 |
| 4903 | static:ReduceCost:amount:Count$CountersRemovedThisTurn ENERGY You | 1 | 0 | 1 |
| 4904 | static:ReduceCost:amount:Count$YourSpeed | 1 | 0 | 1 |
| 4905 | static:ReduceCost:amount:ReduceCost | 1 | 0 | 1 |
| 4906 | static:ReduceCost:amount:SacrificedPermanentsTypes | 1 | 0 | 1 |
| 4907 | static:ReduceCost:amount:XGrave | 1 | 0 | 1 |
| 4908 | static:ReduceCost:amount:Z | 1 | 0 | 1 |
| 4909 | static:ReduceCost:cond:condition:Night | 1 | 0 | 1 |
| 4910 | static:ReduceCost:cond:param:Condition | 1 | 0 | 1 |
| 4911 | static:ReduceCost:cond:selector:!namedMothrider Cavalry | 1 | 0 | 1 |
| 4912 | static:ReduceCost:cond:selector:attackingYou | 1 | 0 | 1 |
| 4913 | static:ReduceCost:type:Foretell | 1 | 0 | 1 |
| 4914 | static:ReduceCost:valid:DrawnThisTurn | 1 | 0 | 1 |
| 4915 | static:ReduceCost:valid:YouDontOwn | 1 | 0 | 1 |
| 4916 | static:ReduceCost:valid:faceDown | 1 | 0 | 1 |
| 4917 | static:ReduceCost:valid:hasXCost | 1 | 0 | 1 |
| 4918 | static:ReduceCost:valid:inZoneBattlefield | 1 | 0 | 1 |
| 4919 | static:ReduceCost:valid:powerLTtoughness | 1 | 0 | 1 |
| 4920 | static:ReduceCost:valid:sharesCardTypeWith Imprinted | 1 | 0 | 1 |
| 4921 | static:ReduceCost:valid:sharesCreatureTypeWith | 1 | 0 | 1 |
| 4922 | static:ReduceCost:valid:wasCastFromCommand | 1 | 0 | 1 |
| 4923 | static:ReduceCost:valid:wasCastFromExile | 1 | 0 | 1 |
| 4924 | static:ReduceCost:validSpell:Spell.IsTargeting Valid Creature | 1 | 0 | 1 |
| 4925 | static:ReduceCost:validTarget:Player | 1 | 0 | 1 |
| 4926 | static:ReduceCost:validTarget:inZoneBattlefield | 1 | 0 | 1 |
| 4927 | static:SurveilNum | 1 | 0 | 1 |
| 4928 | static:TurnReversed | 1 | 0 | 1 |
| 4929 | static:WitherDamage | 1 | 0 | 1 |
| 4930 | static:mode.AlternativeCost | 1 | 0 | 1 |
| 4931 | static:mode.AttackVigilance | 1 | 0 | 1 |
| 4932 | static:mode.BlockRestrict | 1 | 0 | 1 |
| 4933 | static:mode.CanAdapt | 1 | 0 | 1 |
| 4934 | static:mode.CantBecomeMonarch | 1 | 0 | 1 |
| 4935 | static:mode.CantBlockUnless | 1 | 0 | 1 |
| 4936 | static:mode.CantPutCounter | 1 | 0 | 1 |
| 4937 | static:mode.IgnoreLegendRule | 1 | 0 | 1 |
| 4938 | static:mode.IgnoreShroud | 1 | 0 | 1 |
| 4939 | static:mode.Panharmonicon | 1 | 0 | 1 |
| 4940 | static:mode.UnspentMana | 1 | 0 | 1 |
| 4941 | static:mode.UntapOtherPlayer | 1 | 0 | 1 |
| 4942 | svar-missing:Count$YourSpeed | 1 | 0 | 1 |
| 4943 | svar-missing:X | 1 | 0 | 1 |
| 4944 | target:ambiguous | 1 | 0 | 1 |
| 4945 | targets:ChangeZone.TargetType | 1 | 0 | 1 |
| 4946 | targets:ChangeZone.TgtZone | 1 | 0 | 1 |
| 4947 | targets:Counter.TargetType.Activated,Triggered,Spell.Legendary | 1 | 0 | 1 |
| 4948 | targets:Counter.TargetType.Activated,Triggered,Spell.nonCreature | 1 | 0 | 1 |
| 4949 | targets:Counter.TargetType.Activated.YouDontCtrl,Triggered.YouDontCtrl | 1 | 0 | 1 |
| 4950 | targets:Counter.TargetType.Instant,Sorcery,Triggered | 1 | 0 | 1 |
| 4951 | targets:Counter.TargetType.Spell.Colorless,Triggered | 1 | 0 | 1 |
| 4952 | targets:Counter.TargetType.Spell.Instant,Spell.Sorcery,Activated,Triggered | 1 | 0 | 1 |
| 4953 | targets:Investigate | 1 | 0 | 1 |
| 4954 | targets:Manifest | 1 | 0 | 1 |
| 4955 | targets:Regenerate.defined | 1 | 0 | 1 |
| 4956 | targettype:Instant | 1 | 0 | 1 |
| 4957 | targettype:Instant.singleTarget | 1 | 0 | 1 |
| 4958 | targettype:Sorcery | 1 | 0 | 1 |
| 4959 | targettype:Sorcery.singleTarget | 1 | 0 | 1 |
| 4960 | targettype:Spell.singleTarget+IsTargeting You | 1 | 0 | 1 |
| 4961 | targettype:SpellAbility.numTargets EQ1 | 1 | 0 | 1 |
| 4962 | targettype:SpellAbility.numTargets EQ1+IsTargeting Self | 1 | 0 | 1 |
| 4963 | token-owner:DelayTriggerRememberedController | 1 | 0 | 1 |
| 4964 | token-owner:EnchantedPlayer | 1 | 0 | 1 |
| 4965 | token-owner:NonTargeted | 1 | 0 | 1 |
| 4966 | token-owner:Player.controlsCreature_EQX | 1 | 0 | 1 |
| 4967 | token-owner:TriggeredSourceController | 1 | 0 | 1 |
| 4968 | token-owner:TriggeredTargetController | 1 | 0 | 1 |
| 4969 | token-param:ActivationAfterBlockers | 1 | 0 | 1 |
| 4970 | token-param:AddTriggersFrom | 1 | 0 | 1 |
| 4971 | token-param:ConditionLifeAmount | 1 | 0 | 1 |
| 4972 | token-param:ConditionLifeTotal | 1 | 0 | 1 |
| 4973 | token-param:ConditionPresent2 | 1 | 0 | 1 |
| 4974 | token-param:Exhaust | 1 | 0 | 1 |
| 4975 | token-param:LockInText | 1 | 0 | 1 |
| 4976 | token-param:TokenRemembered | 1 | 0 | 1 |
| 4977 | token-param:ValidAfterStack | 1 | 0 | 1 |
| 4978 | token-param:XMin | 1 | 0 | 1 |
| 4979 | trigger-mana:defined:TriggeredCardController | 1 | 0 | 1 |
| 4980 | trigger-mana:param:CheckDefinedPlayer | 1 | 0 | 1 |
| 4981 | trigger-mana:param:OptionalDecider | 1 | 0 | 1 |
| 4982 | trigger-mana:param:PresentDefined | 1 | 0 | 1 |
| 4983 | trigger-mana:param:RestrictValid | 1 | 0 | 1 |
| 4984 | trigger-mana:valid:sharesNameWith Imprinted | 1 | 0 | 1 |
| 4985 | trigger-param:Attached.ActivationLimit | 1 | 0 | 1 |
| 4986 | trigger-param:AttackerBlocked.IsPresent | 1 | 0 | 1 |
| 4987 | trigger-param:AttackerBlocked.IsPresent2 | 1 | 0 | 1 |
| 4988 | trigger-param:AttackerBlocked.PresentCompare2 | 1 | 0 | 1 |
| 4989 | trigger-param:AttackerBlocked.ValidBlockerAmount | 1 | 0 | 1 |
| 4990 | trigger-param:AttackerUnblocked.OptionalDecider | 1 | 0 | 1 |
| 4991 | trigger-param:AttackersDeclared.ActivationLimit | 1 | 0 | 1 |
| 4992 | trigger-param:AttackersDeclared.FirstCombat | 1 | 0 | 1 |
| 4993 | trigger-param:AttackersDeclared.GameActivationLimit | 1 | 0 | 1 |
| 4994 | trigger-param:AttackersDeclared.PresentCompare | 1 | 0 | 1 |
| 4995 | trigger-param:AttackersDeclared.Threshold | 1 | 0 | 1 |
| 4996 | trigger-param:Attacks.AttackDifferentPlayers | 1 | 0 | 1 |
| 4997 | trigger-param:Attacks.IsPresent2 | 1 | 0 | 1 |
| 4998 | trigger-param:Attacks.Mandatory | 1 | 0 | 1 |
| 4999 | trigger-param:Attacks.Metalcraft | 1 | 0 | 1 |
| 5000 | trigger-param:Attacks.PresentPlayer | 1 | 0 | 1 |
| 5001 | trigger-param:Attacks.Static | 1 | 0 | 1 |
| 5002 | trigger-param:Attacks.TargetMax | 1 | 0 | 1 |
| 5003 | trigger-param:Attacks.TargetMin | 1 | 0 | 1 |
| 5004 | trigger-param:Attacks.ValidSource | 1 | 0 | 1 |
| 5005 | trigger-param:BecomesTarget.Static | 1 | 0 | 1 |
| 5006 | trigger-param:BecomesTarget.TriggerZones | 1 | 0 | 1 |
| 5007 | trigger-param:BecomesTargetOnce.ActivationLimit | 1 | 0 | 1 |
| 5008 | trigger-param:Blocks.IsPresent | 1 | 0 | 1 |
| 5009 | trigger-param:Blocks.PresentCompare | 1 | 0 | 1 |
| 5010 | trigger-param:Blocks.Static | 1 | 0 | 1 |
| 5011 | trigger-param:ChangesZone.BoonAmount | 1 | 0 | 1 |
| 5012 | trigger-param:ChangesZone.PresentDefined | 1 | 0 | 1 |
| 5013 | trigger-param:ChangesZone.TargetMax | 1 | 0 | 1 |
| 5014 | trigger-param:ChangesZone.TargetMin | 1 | 0 | 1 |
| 5015 | trigger-param:ChangesZone.ValidCards | 1 | 0 | 1 |
| 5016 | trigger-param:ChangesZoneAll.BoonAmount | 1 | 0 | 1 |
| 5017 | trigger-param:ChangesZoneAll.InvertValidCause | 1 | 0 | 1 |
| 5018 | trigger-param:ChangesZoneAll.TriggerZones | 1 | 0 | 1 |
| 5019 | trigger-param:CounterAddedAll.ActivationLimit | 1 | 0 | 1 |
| 5020 | trigger-param:CounterAddedOnce.PlayerTurn | 1 | 0 | 1 |
| 5021 | trigger-param:CounterAddedOnce.Static | 1 | 0 | 1 |
| 5022 | trigger-param:Cycled.CheckSVar | 1 | 0 | 1 |
| 5023 | trigger-param:Cycled.TriggerZones | 1 | 0 | 1 |
| 5024 | trigger-param:DamageDealtOnce.ActivationLimit | 1 | 0 | 1 |
| 5025 | trigger-param:DamageDealtOnce.AtLeastOneInstance | 1 | 0 | 1 |
| 5026 | trigger-param:DamageDone.Delirium | 1 | 0 | 1 |
| 5027 | trigger-param:DamageDone.PresentDefined | 1 | 0 | 1 |
| 5028 | trigger-param:DamageDone.PresentZone | 1 | 0 | 1 |
| 5029 | trigger-param:DamageDone.ResolvedLimit | 1 | 0 | 1 |
| 5030 | trigger-param:DamageDone.TargetRelativeToCause | 1 | 0 | 1 |
| 5031 | trigger-param:DamageDone.TargetRelativeToSource | 1 | 0 | 1 |
| 5032 | trigger-param:DamageDone.ValidCause | 1 | 0 | 1 |
| 5033 | trigger-param:DamageDoneOnce.ActiveZones | 1 | 0 | 1 |
| 5034 | trigger-param:DamageDoneOnce.CheckDefinedPlayer | 1 | 0 | 1 |
| 5035 | trigger-param:DamageDoneOnce.FirstTime | 1 | 0 | 1 |
| 5036 | trigger-param:DamageDoneOnce.PresentPlayer | 1 | 0 | 1 |
| 5037 | trigger-param:Discarded.PlayerTurn | 1 | 0 | 1 |
| 5038 | trigger-param:Discover.ActivationLimit | 1 | 0 | 1 |
| 5039 | trigger-param:Drawn.ActivationLimit | 1 | 0 | 1 |
| 5040 | trigger-param:Drawn.OpponentTurn | 1 | 0 | 1 |
| 5041 | trigger-param:LandPlayed.OneOff | 1 | 0 | 1 |
| 5042 | trigger-param:LandPlayed.TriggerZones | 1 | 0 | 1 |
| 5043 | trigger-param:LifeGained.Spell | 1 | 0 | 1 |
| 5044 | trigger-param:LifeGained.ValidPlayer | 1 | 0 | 1 |
| 5045 | trigger-param:LifeGained.ValidSource | 1 | 0 | 1 |
| 5046 | trigger-param:LifeLost.ActivationLimit | 1 | 0 | 1 |
| 5047 | trigger-param:LifeLost.LifeAmount | 1 | 0 | 1 |
| 5048 | trigger-param:LifeLost.ValidCause | 1 | 0 | 1 |
| 5049 | trigger-param:LifeLost.ValidPlayer | 1 | 0 | 1 |
| 5050 | trigger-param:MilledAll.ActivationLimit | 1 | 0 | 1 |
| 5051 | trigger-param:Phase.APlayerHasMostCardsInHand | 1 | 0 | 1 |
| 5052 | trigger-param:Phase.ConditionZone | 1 | 0 | 1 |
| 5053 | trigger-param:Phase.FirstCombat | 1 | 0 | 1 |
| 5054 | trigger-param:Phase.FirstUpkeep | 1 | 0 | 1 |
| 5055 | trigger-param:Phase.Metalcraft | 1 | 0 | 1 |
| 5056 | trigger-param:Phase.PresentCompare2 | 1 | 0 | 1 |
| 5057 | trigger-param:Phase.PresentPlayer2 | 1 | 0 | 1 |
| 5058 | trigger-param:Phase.PresentZone2 | 1 | 0 | 1 |
| 5059 | trigger-param:Phase.ResolvedLimit | 1 | 0 | 1 |
| 5060 | trigger-param:Phase.SorcerySpeed | 1 | 0 | 1 |
| 5061 | trigger-param:Phase.TargetMax | 1 | 0 | 1 |
| 5062 | trigger-param:Phase.TargetMin | 1 | 0 | 1 |
| 5063 | trigger-param:Phase.TgtZone | 1 | 0 | 1 |
| 5064 | trigger-param:Phase.Threshold | 1 | 0 | 1 |
| 5065 | trigger-param:Proliferate.ActivationLimit | 1 | 0 | 1 |
| 5066 | trigger-param:Sacrificed.ResolvedLimit | 1 | 0 | 1 |
| 5067 | trigger-param:Scry.PresentCompare | 1 | 0 | 1 |
| 5068 | trigger-param:Scry.ResolvedLimit | 1 | 0 | 1 |
| 5069 | trigger-param:Scry.ToBottom | 1 | 0 | 1 |
| 5070 | trigger-param:SpellAbilityCast.ActivationLimit | 1 | 0 | 1 |
| 5071 | trigger-param:SpellCast.ActivatorThisTurnCastEach | 1 | 0 | 1 |
| 5072 | trigger-param:SpellCast.EffectZone | 1 | 0 | 1 |
| 5073 | trigger-param:SpellCast.GameActivationLimit | 1 | 0 | 1 |
| 5074 | trigger-param:SpellCast.HasXManaCost | 1 | 0 | 1 |
| 5075 | trigger-param:SpellCast.NoColoredMana | 1 | 0 | 1 |
| 5076 | trigger-param:SpellCast.PresentCompare | 1 | 0 | 1 |
| 5077 | trigger-param:SpellCast.PresentDefined | 1 | 0 | 1 |
| 5078 | trigger-param:SpellCast.SnowSpentForCardsColor | 1 | 0 | 1 |
| 5079 | trigger-param:Surveil.PresentCompare | 1 | 0 | 1 |
| 5080 | trigger-param:Surveil.PresentDefined | 1 | 0 | 1 |
| 5081 | trigger-param:Surveil.PresentPlayer | 1 | 0 | 1 |
| 5082 | trigger-param:Surveil.PresentZone | 1 | 0 | 1 |
| 5083 | trigger-param:Surveil.TriggerZones | 1 | 0 | 1 |
| 5084 | trigger-param:Taps.FirstTime | 1 | 0 | 1 |
| 5085 | trigger-param:Taps.ValidActivatingPlayer | 1 | 0 | 1 |
| 5086 | trigger-param:TapsForMana.Activator | 1 | 0 | 1 |
| 5087 | trigger-param:TapsForMana.CheckDefinedPlayer | 1 | 0 | 1 |
| 5088 | trigger-param:TapsForMana.IsPresent | 1 | 0 | 1 |
| 5089 | trigger-param:TapsForMana.OptionalDecider | 1 | 0 | 1 |
| 5090 | trigger-param:TapsForMana.PresentDefined | 1 | 0 | 1 |
| 5091 | trigger-param:TapsForMana.Produced | 1 | 0 | 1 |
| 5092 | trigger-param:TurnFaceUp.GameActivationLimit | 1 | 0 | 1 |
| 5093 | trigger-param:TurnFaceUp.Static | 1 | 0 | 1 |
| 5094 | trigger-param:Untaps.Phase | 1 | 0 | 1 |
| 5095 | trigger-valid:(none) | 1 | 0 | 1 |
| 5096 | trigger-valid:Artifact.YouCtrl+HasCounters | 1 | 0 | 1 |
| 5097 | trigger-valid:Artifact.nonColorless | 1 | 0 | 1 |
| 5098 | trigger-valid:Aura.YouCtrl+wasCastByYou | 1 | 0 | 1 |
| 5099 | trigger-valid:Card.!wasCastFromYourHandByYou+Self | 1 | 0 | 1 |
| 5100 | trigger-valid:Card.ActivePlayerCtrl+!token | 1 | 0 | 1 |
| 5101 | trigger-valid:Card.Adventure,Dragon | 1 | 0 | 1 |
| 5102 | trigger-valid:Card.AnyChosenColor | 1 | 0 | 1 |
| 5103 | trigger-valid:Card.BorderColorBlack | 1 | 0 | 1 |
| 5104 | trigger-valid:Card.BorderColorSilver | 1 | 0 | 1 |
| 5105 | trigger-valid:Card.BorderColorWhite | 1 | 0 | 1 |
| 5106 | trigger-valid:Card.ChosenCard | 1 | 0 | 1 |
| 5107 | trigger-valid:Card.ChosenCard,Card.IsRemembered | 1 | 0 | 1 |
| 5108 | trigger-valid:Card.IsUnearthed | 1 | 0 | 1 |
| 5109 | trigger-valid:Card.Kraken+wasCastFromYourHandByYou,Card.Leviathan+wasCastFromYourHandByYou,Card.Octopus+wasCastFromYourHandByYou,Card.Serpent+wasCastFromYourHandByYou | 1 | 0 | 1 |
| 5110 | trigger-valid:Card.NamedCard+YouCtrl | 1 | 0 | 1 |
| 5111 | trigger-valid:Card.Ninja+YouCtrl | 1 | 0 | 1 |
| 5112 | trigger-valid:Card.Party | 1 | 0 | 1 |
| 5113 | trigger-valid:Card.Self+!HasCounters | 1 | 0 | 1 |
| 5114 | trigger-valid:Card.Self+!wasCastFromExile | 1 | 0 | 1 |
| 5115 | trigger-valid:Card.Self+AttachedTo Card | 1 | 0 | 1 |
| 5116 | trigger-valid:Card.Self+NotedGuessPhantasm | 1 | 0 | 1 |
| 5117 | trigger-valid:Card.Self+counters_EQ0_Indestructible | 1 | 0 | 1 |
| 5118 | trigger-valid:Card.Self+namedApproach of the Second Sun | 1 | 0 | 1 |
| 5119 | trigger-valid:Card.Self+wasCastFromYourGraveyardByYou,Creature.YouCtrl+wasCastFromYourGraveyardByYou | 1 | 0 | 1 |
| 5120 | trigger-valid:Card.Self,Artifact.Other+DoubleFaced+YouCtrl | 1 | 0 | 1 |
| 5121 | trigger-valid:Card.Self,Card.namedVerdant Dread | 1 | 0 | 1 |
| 5122 | trigger-valid:Card.Self,Creature.PairedWith | 1 | 0 | 1 |
| 5123 | trigger-valid:Card.Self,Creature.enchanted+YouCtrl | 1 | 0 | 1 |
| 5124 | trigger-valid:Card.SharesCMCWith Imprinted.ExiledWithSource,Card.SharesColorWith Imprinted.ExiledWithSource | 1 | 0 | 1 |
| 5125 | trigger-valid:Card.Vampire+sharesNameWith Remembered.ExiledWithSource | 1 | 0 | 1 |
| 5126 | trigger-valid:Card.YouDontOwn+nonCreature | 1 | 0 | 1 |
| 5127 | trigger-valid:Card.cmcChosenEvenOdd | 1 | 0 | 1 |
| 5128 | trigger-valid:Card.cmcEQY | 1 | 0 | 1 |
| 5129 | trigger-valid:Card.cmcEven | 1 | 0 | 1 |
| 5130 | trigger-valid:Card.cmcOdd | 1 | 0 | 1 |
| 5131 | trigger-valid:Card.namedGollum; Obsessed Stalker | 1 | 0 | 1 |
| 5132 | trigger-valid:Card.nonColorless | 1 | 0 | 1 |
| 5133 | trigger-valid:Card.nonCreature+ManaCostPartialBlue | 1 | 0 | 1 |
| 5134 | trigger-valid:Card.numColorsEQ2 | 1 | 0 | 1 |
| 5135 | trigger-valid:Card.numTypesGE2 | 1 | 0 | 1 |
| 5136 | trigger-valid:Card.powerEQX,Card.toughnessEQX,Card.baseLoyaltyEQX | 1 | 0 | 1 |
| 5137 | trigger-valid:Card.prepared | 1 | 0 | 1 |
| 5138 | trigger-valid:Card.sharesCardTypeWith Imprinted.ExiledWithSource | 1 | 0 | 1 |
| 5139 | trigger-valid:Card.sharesCardTypeWith ValidExile Card.ExiledWithSource | 1 | 0 | 1 |
| 5140 | trigger-valid:Card.sharesNameWith Imprinted+!token | 1 | 0 | 1 |
| 5141 | trigger-valid:Card.sharesNameWith Remembered | 1 | 0 | 1 |
| 5142 | trigger-valid:Creature.!token+YouCtrl+!wasCastFromYourHandByYou | 1 | 0 | 1 |
| 5143 | trigger-valid:Creature.!token+YouCtrl+doesNotShareNameWith YourGraveyard+doesNotShareNameWith OtherYourBattlefield | 1 | 0 | 1 |
| 5144 | trigger-valid:Creature.ChosenColor+inZoneBattlefield | 1 | 0 | 1 |
| 5145 | trigger-valid:Creature.DamagedBy RememberedLKI | 1 | 0 | 1 |
| 5146 | trigger-valid:Creature.EnchantedPlayerCtr+!token | 1 | 0 | 1 |
| 5147 | trigger-valid:Creature.Gorgon+YouCtrl,Creature.Snake+YouCtrl | 1 | 0 | 1 |
| 5148 | trigger-valid:Creature.HasCounters | 1 | 0 | 1 |
| 5149 | trigger-valid:Creature.IsImprinted | 1 | 0 | 1 |
| 5150 | trigger-valid:Creature.IsRenowned+YouCtrl | 1 | 0 | 1 |
| 5151 | trigger-valid:Creature.IsSaddled+YouCtrl | 1 | 0 | 1 |
| 5152 | trigger-valid:Creature.NamedCard | 1 | 0 | 1 |
| 5153 | trigger-valid:Creature.OppCtrl+!SharesColorWith Valid Creature.YouCtrl | 1 | 0 | 1 |
| 5154 | trigger-valid:Creature.OppCtrl+IsSuspected | 1 | 0 | 1 |
| 5155 | trigger-valid:Creature.Other+!token+!wasCast+YouCtrl | 1 | 0 | 1 |
| 5156 | trigger-valid:Creature.Other+!token+enchanted+YouCtrl,Creature.Other+!token+equipped+YouCtrl | 1 | 0 | 1 |
| 5157 | trigger-valid:Creature.Other+!wasCast+YouCtrl | 1 | 0 | 1 |
| 5158 | trigger-valid:Creature.Other+DamagedBySpider.YouCtrl | 1 | 0 | 1 |
| 5159 | trigger-valid:Creature.Other+YouCtrl+basePowerEQ1 | 1 | 0 | 1 |
| 5160 | trigger-valid:Creature.Other+YouCtrl+powerGTY | 1 | 0 | 1 |
| 5161 | trigger-valid:Creature.Other+YouCtrl+powerGTY,Creature.Other+YouCtrl+toughnessGTZ | 1 | 0 | 1 |
| 5162 | trigger-valid:Creature.Other+enchanted+YouCtrl,Creature.Other+equipped+YouCtrl,Card.Self+equipped,Card.Self+enchanted | 1 | 0 | 1 |
| 5163 | trigger-valid:Creature.YouCtrl+EquippedByValid Equipment.Legendary | 1 | 0 | 1 |
| 5164 | trigger-valid:Creature.YouCtrl+IsUnearthed | 1 | 0 | 1 |
| 5165 | trigger-valid:Creature.YouCtrl+basePowerEQ0 | 1 | 0 | 1 |
| 5166 | trigger-valid:Creature.YouCtrl+basePowerEQ2+baseToughnessEQ2 | 1 | 0 | 1 |
| 5167 | trigger-valid:Creature.YouCtrl+cmcGTX | 1 | 0 | 1 |
| 5168 | trigger-valid:Creature.YouCtrl+enchanted | 1 | 0 | 1 |
| 5169 | trigger-valid:Creature.YouCtrl+enlistedThisCombat | 1 | 0 | 1 |
| 5170 | trigger-valid:Creature.YouCtrl+hasManaAbility | 1 | 0 | 1 |
| 5171 | trigger-valid:Creature.YouCtrl+sharesCreatureTypeWith | 1 | 0 | 1 |
| 5172 | trigger-valid:Creature.YouCtrl+turnedFaceUpThisTurn | 1 | 0 | 1 |
| 5173 | trigger-valid:Creature.YouCtrl+withDeathtouch+inZoneBattlefield | 1 | 0 | 1 |
| 5174 | trigger-valid:Creature.YourTeamCtrl | 1 | 0 | 1 |
| 5175 | trigger-valid:Creature.attacking+IsGoaded,Creature.blocking+IsGoaded | 1 | 0 | 1 |
| 5176 | trigger-valid:Creature.blockingSource | 1 | 0 | 1 |
| 5177 | trigger-valid:Creature.cmcEQX | 1 | 0 | 1 |
| 5178 | trigger-valid:Creature.faceDown | 1 | 0 | 1 |
| 5179 | trigger-valid:Creature.hadToAttackThisCombat | 1 | 0 | 1 |
| 5180 | trigger-valid:Creature.wasCast | 1 | 0 | 1 |
| 5181 | trigger-valid:Creature.wasCastByYou+YouCtrl+Other | 1 | 0 | 1 |
| 5182 | trigger-valid:Creature.wasCastFromYourGraveyard | 1 | 0 | 1 |
| 5183 | trigger-valid:Creature.wasCastFromYourLibrary | 1 | 0 | 1 |
| 5184 | trigger-valid:Dragon.wasCastFromYourGraveyard | 1 | 0 | 1 |
| 5185 | trigger-valid:Instant,Card.hasKeywordFlash | 1 | 0 | 1 |
| 5186 | trigger-valid:Instant,Sorcery,Otter.!CastSaSource | 1 | 0 | 1 |
| 5187 | trigger-valid:Instant.Red,Sorcery.Red,Creature.Red+inZoneBattlefield | 1 | 0 | 1 |
| 5188 | trigger-valid:Instant.cmcGTX,Sorcery.cmcGTX | 1 | 0 | 1 |
| 5189 | trigger-valid:Instant.sharesNameWith YourGraveyard,Sorcery.sharesNameWith YourGraveyard | 1 | 0 | 1 |
| 5190 | trigger-valid:Instant.wasCastFromTheirHand,Sorcery.wasCastFromTheirHand | 1 | 0 | 1 |
| 5191 | trigger-valid:Instant.wasCastFromYourGraveyard,Sorcery.wasCastFromYourGraveyard | 1 | 0 | 1 |
| 5192 | trigger-valid:Land.YouCtrl+YouDontOwn | 1 | 0 | 1 |
| 5193 | trigger-valid:Land.sharesNameWith Imprinted+OppCtrl | 1 | 0 | 1 |
| 5194 | trigger-valid:Permanent.Lhurgoyf+YouOwn | 1 | 0 | 1 |
| 5195 | trigger-valid:Permanent.Transformed+YouCtrl | 1 | 0 | 1 |
| 5196 | trigger-valid:Permanent.YouCtrl+HasCounters | 1 | 0 | 1 |
| 5197 | trigger-valid:Permanent.inZoneBattlefield | 1 | 0 | 1 |
| 5198 | trigger-valid:Player.Chosen | 1 | 0 | 1 |
| 5199 | trigger-valid:Player.Other | 1 | 0 | 1 |
| 5200 | trigger-valid:Player.controlsLand.counters\_GE1\_CONTESTED | 1 | 0 | 1 |
| 5201 | trigger-valid:Player.counters_EQ0_Contract | 1 | 0 | 1 |
| 5202 | trigger-valid:Player.wasDealtCombatDamageThisTurnBySourceTimes EQ1 | 1 | 0 | 1 |
| 5203 | trigger-valid:Player.wasDealtDamageThisTurnBySource GE10 | 1 | 0 | 1 |
| 5204 | trigger-valid:Player.withMoreLandsThanYou | 1 | 0 | 1 |
| 5205 | trigger-valid:Sliver.inZoneBattlefield | 1 | 0 | 1 |
| 5206 | trigger-valid:ValidBlocker.Card.EffectSource | 1 | 0 | 1 |
| 5207 | trigger-valid:ValidCard.(none) | 1 | 0 | 1 |
| 5208 | trigger-valid:ValidCard.Card.FortifiedBy | 1 | 0 | 1 |
| 5209 | trigger-valid:ValidCard.Card.Land | 1 | 0 | 1 |
| 5210 | trigger-valid:ValidCard.Card.NamedCard+OwnedBy Player.Chosen | 1 | 0 | 1 |
| 5211 | trigger-valid:ValidCard.Card.OwnedBy Opponent.!Active | 1 | 0 | 1 |
| 5212 | trigger-valid:ValidCard.Card.Self+ActivePlayerCtrl | 1 | 0 | 1 |
| 5213 | trigger-valid:ValidCard.Card.YouOwn+Dragon | 1 | 0 | 1 |
| 5214 | trigger-valid:ValidCard.Card.nonLand | 1 | 0 | 1 |
| 5215 | trigger-valid:ValidCard.Creature.Other+inZoneBattlefield+Colorless | 1 | 0 | 1 |
| 5216 | trigger-valid:ValidCard.Creature.attacking Opponent | 1 | 0 | 1 |
| 5217 | trigger-valid:ValidCard.Creature.enchanted+YouCtrl | 1 | 0 | 1 |
| 5218 | trigger-valid:ValidCard.Creature.inRealZoneBattlefield | 1 | 0 | 1 |
| 5219 | trigger-valid:ValidCard.Land.ExiledWithSourceLKI | 1 | 0 | 1 |
| 5220 | trigger-valid:ValidCard.Land.FortifiedBy | 1 | 0 | 1 |
| 5221 | trigger-valid:ValidCard.Land.YouCtrl+sharesNameWith Remembered | 1 | 0 | 1 |
| 5222 | trigger-valid:ValidCard.Land.YouOwn+sharesCardTypeWith Imprinted.ExiledWithSource | 1 | 0 | 1 |
| 5223 | trigger-valid:ValidCard.Land.numTypesGE2+YouCtrl | 1 | 0 | 1 |
| 5224 | trigger-valid:ValidCard.Land.sharesCardTypeWith ValidExile Card.ExiledWithSource | 1 | 0 | 1 |
| 5225 | trigger-valid:ValidCard.Land.sharesNameWith Imprinted | 1 | 0 | 1 |
| 5226 | trigger-valid:ValidCard.Permanent.Other+YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5227 | trigger-valid:ValidCard.Permanent.inZoneBattlefield | 1 | 0 | 1 |
| 5228 | trigger-valid:ValidCards.Card.!token+!copiedSpell | 1 | 0 | 1 |
| 5229 | trigger-valid:ValidCards.Card.OppOwn+!token+nonCopiedSpell | 1 | 0 | 1 |
| 5230 | trigger-valid:ValidCards.Card.Other+!token+!copiedSpell | 1 | 0 | 1 |
| 5231 | trigger-valid:ValidCards.Creature.!token+wasCastFromExile,Creature.!token+ThisTurnEnteredFrom_Exile | 1 | 0 | 1 |
| 5232 | trigger-valid:ValidCards.Creature.YouCtrl+ThisTurnEnteredFrom_Graveyard,Creature.YouCtrl+wasCastFromGraveyard | 1 | 0 | 1 |
| 5233 | trigger-valid:ValidCards.Creature.basePowerEQ1+baseToughnessEQ1+Other+YouCtrl | 1 | 0 | 1 |
| 5234 | trigger-valid:ValidSource.(none) | 1 | 0 | 1 |
| 5235 | trigger-valid:ValidSource.Ability.Backup | 1 | 0 | 1 |
| 5236 | trigger-valid:ValidSource.Ability.Land+namedLabyrinth of Skophos+YouCtrl | 1 | 0 | 1 |
| 5237 | trigger-valid:ValidSource.Ability.YouCtrl | 1 | 0 | 1 |
| 5238 | trigger-valid:ValidSource.Ability.numTargets EQ1 | 1 | 0 | 1 |
| 5239 | trigger-valid:ValidSource.Activated.Creature+Other+namedGoblin Artisans | 1 | 0 | 1 |
| 5240 | trigger-valid:ValidTarget.Card.Creature+inZoneBattlefield | 1 | 0 | 1 |
| 5241 | trigger-valid:ValidTarget.Card.Self,Spirit.YouCtrl+Other+inZoneBattlefield | 1 | 0 | 1 |
| 5242 | trigger-valid:ValidTarget.Cleric.Creature+YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5243 | trigger-valid:ValidTarget.Creature.Other+YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5244 | trigger-valid:ValidTarget.Creature.Sliver+YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5245 | trigger-valid:ValidTarget.Creature.YouCtrl+counters_GE1_P1P1+inZoneBattlefield | 1 | 0 | 1 |
| 5246 | trigger-valid:ValidTarget.Creature.inZoneBattlefield | 1 | 0 | 1 |
| 5247 | trigger-valid:ValidTarget.Dragon.YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5248 | trigger-valid:ValidTarget.Dragon.inZoneBattlefield+YouCtrl | 1 | 0 | 1 |
| 5249 | trigger-valid:ValidTarget.Permanent.YouCtrl+Other+inZoneBattlefield | 1 | 0 | 1 |
| 5250 | trigger-valid:ValidTarget.Player,Permanent | 1 | 0 | 1 |
| 5251 | trigger-valid:ValidTarget.Player.Chosen | 1 | 0 | 1 |
| 5252 | trigger-valid:ValidTarget.Spell | 1 | 0 | 1 |
| 5253 | trigger-valid:ValidTarget.Wolf.YouCtrl+inZoneBattlefield,Werewolf.YouCtrl+inZoneBattlefield | 1 | 0 | 1 |
| 5254 | trigger-valid:ValidTarget.You,Permanent.YouCtrl+Other+inZoneBattlefield | 1 | 0 | 1 |
| 5255 | trigger-valid:Vehicle.CrewedBySourceThisTurn | 1 | 0 | 1 |
| 5256 | trigger-zone:Destination.(none) | 1 | 0 | 1 |
| 5257 | trigger-zone:Origin.Ante | 1 | 0 | 1 |
| 5258 | trigger-zone:Origin.AttractionDeck | 1 | 0 | 1 |
| 5259 | trigger-zone:TriggerZones.Battlefield,Graveyard | 1 | 0 | 1 |
| 5260 | trigger-zone:TriggerZones.Hand,Library,Graveyard,Exile,Stack | 1 | 0 | 1 |
| 5261 | trigger:Abandoned | 1 | 0 | 1 |
| 5262 | trigger:Adapt | 1 | 0 | 1 |
| 5263 | trigger:CaseSolved | 1 | 0 | 1 |
| 5264 | trigger:ClaimPrize | 1 | 0 | 1 |
| 5265 | trigger:FightOnce | 1 | 0 | 1 |
| 5266 | trigger:FlippedCoinOnce | 1 | 0 | 1 |
| 5267 | trigger:Forage | 1 | 0 | 1 |
| 5268 | trigger:Foretell | 1 | 0 | 1 |
| 5269 | trigger:PhaseOutAll | 1 | 0 | 1 |
| 5270 | trigger:SpellAbilityCopy | 1 | 0 | 1 |
| 5271 | trigger:Trains | 1 | 0 | 1 |
| 5272 | trigger:UntapAll | 1 | 0 | 1 |
| 5273 | type:ChosenType2 | 1 | 0 | 1 |
| 5274 | unless:cost:CollectEvidence<9> | 1 | 0 | 1 |
| 5275 | unless:cost:DefinedSACost_TriggeredSpellAbility | 1 | 0 | 1 |
| 5276 | unless:cost:Discard<1/Card> | 1 | 0 | 1 |
| 5277 | unless:cost:Draw<1/Player.TriggeredTarget> | 1 | 0 | 1 |
| 5278 | unless:cost:Draw<4/Player.targetedBy> | 1 | 0 | 1 |
| 5279 | unless:cost:ExileFromGrave<3/Card> | 1 | 0 | 1 |
| 5280 | unless:cost:ExileFromTop<1/Card> | 1 | 0 | 1 |
| 5281 | unless:cost:FlipCoin<1> | 1 | 0 | 1 |
| 5282 | unless:cost:GainControl<1/Land.YouDontCtrl/land you don't control> | 1 | 0 | 1 |
| 5283 | unless:cost:LifeTotalHalfUp | 1 | 0 | 1 |
| 5284 | unless:cost:Mandatory PayEnergy<N> | 1 | 0 | 1 |
| 5285 | unless:cost:Mill<2> | 1 | 0 | 1 |
| 5286 | unless:cost:N:count:ChosenNumber | 1 | 0 | 1 |
| 5287 | unless:cost:PayEnergy<N> | 1 | 0 | 1 |
| 5288 | unless:cost:PayLife<Y> | 1 | 0 | 1 |
| 5289 | unless:cost:PutCardToLibFromGrave<2/-1/Card> | 1 | 0 | 1 |
| 5290 | unless:cost:PutCardToLibFromHand<1/0/Card> | 1 | 0 | 1 |
| 5291 | unless:cost:Reveal<2/Card.Black> | 1 | 0 | 1 |
| 5292 | unless:cost:Sac<1/CARDNAME> | 1 | 0 | 1 |
| 5293 | unless:cost:Sac<1/Permanent.!IsRemembered+nonLand/another nonland permanent> | 1 | 0 | 1 |
| 5294 | unless:cost:Sac<X/Permanent> | 1 | 0 | 1 |
| 5295 | unless:cost:X:count:Enchanted | 1 | 0 | 1 |
| 5296 | unless:cost:X:count:OptionalGenericCostPaid | 1 | 0 | 1 |
| 5297 | unless:cost:X:count:TriggeredPlayer | 1 | 0 | 1 |
| 5298 | unless:cost:Y:valid:EnchantedPlayerCtrl | 1 | 0 | 1 |
| 5299 | unless:cost:tapXType<1/Artifact> | 1 | 0 | 1 |
| 5300 | unless:cost:tapXType<1/Card.TriggeredCard/that card> | 1 | 0 | 1 |
| 5301 | unless:payer:EnchantedPlayer | 1 | 0 | 1 |
| 5302 | unless:payer:NonTriggeredCardController | 1 | 0 | 1 |
| 5303 | unless:payer:Player.targetedBy | 1 | 0 | 1 |
| 5304 | unless:payer:RememberedController | 1 | 0 | 1 |
| 5305 | unless:payer:TriggeredAttackerController | 1 | 0 | 1 |
| 5306 | unless:payer:TriggeredAttackingPlayer | 1 | 0 | 1 |
| 5307 | unless:payer:TriggeredCardLKIController | 1 | 0 | 1 |
| 5308 | unless:payer:TriggeredSpellAbilityController | 1 | 0 | 1 |
| 5309 | unparsed | 1 | 0 | 1 |
| 5310 | valid:!BottomLibrary | 1 | 0 | 1 |
| 5311 | valid:!CardOwner | 1 | 0 | 1 |
| 5312 | valid:!ChosenCardStrict | 1 | 0 | 1 |
| 5313 | valid:!Dinosaur | 1 | 0 | 1 |
| 5314 | valid:!Dragon | 1 | 0 | 1 |
| 5315 | valid:!TriggeredCardController | 1 | 0 | 1 |
| 5316 | valid:!TriggeredTarget | 1 | 0 | 1 |
| 5317 | valid:!inZoneBattlefield | 1 | 0 | 1 |
| 5318 | valid:!inZoneStack | 1 | 0 | 1 |
| 5319 | valid:!namedBurning-Rune Demon | 1 | 0 | 1 |
| 5320 | valid:!namedDetention Sphere | 1 | 0 | 1 |
| 5321 | valid:!namedStaff of Eden; Vault's Key | 1 | 0 | 1 |
| 5322 | valid:!namedTiamat | 1 | 0 | 1 |
| 5323 | valid:!sharesNameWith TriggeredCard | 1 | 0 | 1 |
| 5324 | valid:!wasCastFromHand | 1 | 0 | 1 |
| 5325 | valid:!wasCastFromYourHand | 1 | 0 | 1 |
| 5326 | valid:$StickerPower | 1 | 0 | 1 |
| 5327 | valid:$StickerToughness | 1 | 0 | 1 |
| 5328 | valid:Ape | 1 | 0 | 1 |
| 5329 | valid:Artifact & Creature & Enchantment & Land & Planeswalker | 1 | 0 | 1 |
| 5330 | valid:Artifact & Creature.nonArtifact | 1 | 0 | 1 |
| 5331 | valid:Artifact & Land | 1 | 0 | 1 |
| 5332 | valid:AttachedTo Creature.attacking | 1 | 0 | 1 |
| 5333 | valid:AttachedTo Player.You | 1 | 0 | 1 |
| 5334 | valid:Attraction | 1 | 0 | 1 |
| 5335 | valid:Basic & Plains.Basic | 1 | 0 | 1 |
| 5336 | valid:Basic & Shrine | 1 | 0 | 1 |
| 5337 | valid:Berserker | 1 | 0 | 1 |
| 5338 | valid:Black & Card.Green & Card.Blue | 1 | 0 | 1 |
| 5339 | valid:BottomLibrary_Creature | 1 | 0 | 1 |
| 5340 | valid:CanBeSacrificedBy | 1 | 0 | 1 |
| 5341 | valid:CanEnchantRemembered | 1 | 0 | 1 |
| 5342 | valid:CastSa Spell.ManaFromArtifact | 1 | 0 | 1 |
| 5343 | valid:CastSa Spell.ManaFromTreasure | 1 | 0 | 1 |
| 5344 | valid:ChoosePlayer.ChosenCardController | 1 | 0 | 1 |
| 5345 | valid:ChoosePlayer.Player.!IsRemembered | 1 | 0 | 1 |
| 5346 | valid:ChoosePlayer.Player.IsRemembered | 1 | 0 | 1 |
| 5347 | valid:ChoosePlayer.Player.NotedForHighest | 1 | 0 | 1 |
| 5348 | valid:ChoosePlayer.Player.Opponent+!EnchantedBy | 1 | 0 | 1 |
| 5349 | valid:ChoosePlayer.Player.Opponent+!IsRemembered | 1 | 0 | 1 |
| 5350 | valid:ChoosePlayer.Player.Opponent+withMoreLandsThanYou | 1 | 0 | 1 |
| 5351 | valid:ChoosePlayer.Player.withLowestLife | 1 | 0 | 1 |
| 5352 | valid:ChoosePlayer.Player.withMostLife | 1 | 0 | 1 |
| 5353 | valid:Chosen | 1 | 0 | 1 |
| 5354 | valid:ChosenModeBelieve | 1 | 0 | 1 |
| 5355 | valid:ChosenModeBrotherhood | 1 | 0 | 1 |
| 5356 | valid:ChosenModeCosplay | 1 | 0 | 1 |
| 5357 | valid:ChosenModeDoubt | 1 | 0 | 1 |
| 5358 | valid:ChosenModeEnclave | 1 | 0 | 1 |
| 5359 | valid:ChosenModeLegion | 1 | 0 | 1 |
| 5360 | valid:ChosenModeMirran | 1 | 0 | 1 |
| 5361 | valid:ChosenModeNCR | 1 | 0 | 1 |
| 5362 | valid:ChosenModePhyrexian | 1 | 0 | 1 |
| 5363 | valid:ChosenModeScience | 1 | 0 | 1 |
| 5364 | valid:ChosenSector | 1 | 0 | 1 |
| 5365 | valid:ControlledBy ChosenPlayer | 1 | 0 | 1 |
| 5366 | valid:ControlledBy NextOpponentToYourLeft | 1 | 0 | 1 |
| 5367 | valid:ControlledBy NextPlayerToYourLeft | 1 | 0 | 1 |
| 5368 | valid:ControlledBy Opponent.IsCorrupted | 1 | 0 | 1 |
| 5369 | valid:ControlledBy ParentTargetedController | 1 | 0 | 1 |
| 5370 | valid:ControlledBy Player.NotedForDiversion | 1 | 0 | 1 |
| 5371 | valid:ControlledBy Player.NotedForPeace | 1 | 0 | 1 |
| 5372 | valid:ControlledBy Player.NotedForRedWaterfall | 1 | 0 | 1 |
| 5373 | valid:ControlledBy Player.NotedForWar | 1 | 0 | 1 |
| 5374 | valid:ControlledBy Player.wasDealtCombatDamageThisCombatBy ParentTarget | 1 | 0 | 1 |
| 5375 | valid:ControlledBy Player.wasDealtCombatDamageThisTurnBySource | 1 | 0 | 1 |
| 5376 | valid:ControlledBy RememberedController | 1 | 0 | 1 |
| 5377 | valid:ControlledBy ThisTargetedPlayer | 1 | 0 | 1 |
| 5378 | valid:ControlledBy TriggeredCardController | 1 | 0 | 1 |
| 5379 | valid:ControlledBy TriggeredTargetController | 1 | 0 | 1 |
| 5380 | valid:Creature & Planeswalker | 1 | 0 | 1 |
| 5381 | valid:DamagedBy | 1 | 0 | 1 |
| 5382 | valid:Doctor | 1 | 0 | 1 |
| 5383 | valid:DrawnThisTurn | 1 | 0 | 1 |
| 5384 | valid:EACH Forest | 1 | 0 | 1 |
| 5385 | valid:EACH Land | 1 | 0 | 1 |
| 5386 | valid:EnchantedBy Aura.YouCtrl | 1 | 0 | 1 |
| 5387 | valid:EquippedByEnchanted | 1 | 0 | 1 |
| 5388 | valid:FortifiedBy | 1 | 0 | 1 |
| 5389 | valid:IsSolved | 1 | 0 | 1 |
| 5390 | valid:IsSuspected | 1 | 0 | 1 |
| 5391 | valid:Locus | 1 | 0 | 1 |
| 5392 | valid:Monkey | 1 | 0 | 1 |
| 5393 | valid:Mutant | 1 | 0 | 1 |
| 5394 | valid:NameNotEnchantingEnchantedPlayer | 1 | 0 | 1 |
| 5395 | valid:NotDefinedParentTarget | 1 | 0 | 1 |
| 5396 | valid:NotDefinedTriggeredTarget | 1 | 0 | 1 |
| 5397 | valid:NotedForGreenAnchor | 1 | 0 | 1 |
| 5398 | valid:NotedForMaelstromArchangelAvatar | 1 | 0 | 1 |
| 5399 | valid:NotedForVolatileChimera | 1 | 0 | 1 |
| 5400 | valid:NotedNameAetherSearcher | 1 | 0 | 1 |
| 5401 | valid:NotedNameNobleBanneret | 1 | 0 | 1 |
| 5402 | valid:Otter | 1 | 0 | 1 |
| 5403 | valid:OwnedBy Player.Active | 1 | 0 | 1 |
| 5404 | valid:OwnedBy Player.Other | 1 | 0 | 1 |
| 5405 | valid:OwnedBy Spawner>TriggeredTarget | 1 | 0 | 1 |
| 5406 | valid:OwnedBy TargetedPlayer | 1 | 0 | 1 |
| 5407 | valid:Party | 1 | 0 | 1 |
| 5408 | valid:Player.!EnchantedBy | 1 | 0 | 1 |
| 5409 | valid:Player.!TriggeredActivator | 1 | 0 | 1 |
| 5410 | valid:Player.Opponent+Active | 1 | 0 | 1 |
| 5411 | valid:Player.OpponentOf TriggeredPlayer+hasFewerCreaturesInYardThanTriggeredPlayer | 1 | 0 | 1 |
| 5412 | valid:Player.OpponentOf TriggeredPlayer+hasMoreCardsInHandThanTriggeredPlayer | 1 | 0 | 1 |
| 5413 | valid:Player.OpponentOf TriggeredPlayer+hasMoreLifeThanTriggeredPlayer | 1 | 0 | 1 |
| 5414 | valid:Player.OpponentOf TriggeredPlayer+withMoreCreaturesThanTriggeredPlayer | 1 | 0 | 1 |
| 5415 | valid:Player.OpponentOf TriggeredPlayer+withMoreLandsThanTriggeredPlayer | 1 | 0 | 1 |
| 5416 | valid:Player.Other | 1 | 0 | 1 |
| 5417 | valid:Player.wasDealtCombatDamageThisTurnBySource | 1 | 0 | 1 |
| 5418 | valid:Reflection | 1 | 0 | 1 |
| 5419 | valid:Rigger | 1 | 0 | 1 |
| 5420 | valid:Satyr | 1 | 0 | 1 |
| 5421 | valid:Servo | 1 | 0 | 1 |
| 5422 | valid:SharesCMCWith TriggeredCard | 1 | 0 | 1 |
| 5423 | valid:SharesColorWith Equipped | 1 | 0 | 1 |
| 5424 | valid:SharesColorWith Sacrificed | 1 | 0 | 1 |
| 5425 | valid:SharesColorWith TopOfLibrary | 1 | 0 | 1 |
| 5426 | valid:SharesColorWith Valid Permanent.YouCtrl | 1 | 0 | 1 |
| 5427 | valid:Shrine | 1 | 0 | 1 |
| 5428 | valid:Sphere | 1 | 0 | 1 |
| 5429 | valid:Spider | 1 | 0 | 1 |
| 5430 | valid:Survivor | 1 | 0 | 1 |
| 5431 | valid:ThisTurnCast | 1 | 0 | 1 |
| 5432 | valid:ThisTurnEnteredFrom_Graveyard | 1 | 0 | 1 |
| 5433 | valid:Thopter | 1 | 0 | 1 |
| 5434 | valid:Thrull | 1 | 0 | 1 |
| 5435 | valid:Time Lord | 1 | 0 | 1 |
| 5436 | valid:Trap | 1 | 0 | 1 |
| 5437 | valid:TriggeredAttacker | 1 | 0 | 1 |
| 5438 | valid:Urza's | 1 | 0 | 1 |
| 5439 | valid:White & Card.Blue & Card.Black & Card.Red & Card.Green | 1 | 0 | 1 |
| 5440 | valid:YouOwn & Land.YouOwn | 1 | 0 | 1 |
| 5441 | valid:YouOwn & Land.YouOwn & Card.nonCreature | 1 | 0 | 1 |
| 5442 | valid:attackedYouThisTurn | 1 | 0 | 1 |
| 5443 | valid:attacking EnchantedPlayer | 1 | 0 | 1 |
| 5444 | valid:attacking Player | 1 | 0 | 1 |
| 5445 | valid:attacking TriggeredDefender | 1 | 0 | 1 |
| 5446 | valid:attacking Valid Planeswalker.OppCtrl | 1 | 0 | 1 |
| 5447 | valid:basePowerEQ4 | 1 | 0 | 1 |
| 5448 | valid:basePowerLE1 | 1 | 0 | 1 |
| 5449 | valid:baseToughnessEQ3 | 1 | 0 | 1 |
| 5450 | valid:baseToughnessLE1 | 1 | 0 | 1 |
| 5451 | valid:blockedBySourceThisTurn | 1 | 0 | 1 |
| 5452 | valid:blockedByThisTurn | 1 | 0 | 1 |
| 5453 | valid:blockedByValidThisTurn Creature.Legendary | 1 | 0 | 1 |
| 5454 | valid:blockedByValidThisTurn Targeted | 1 | 0 | 1 |
| 5455 | valid:blockedByValidThisTurn Zombie | 1 | 0 | 1 |
| 5456 | valid:blockedValidThisTurn Creature.Legendary | 1 | 0 | 1 |
| 5457 | valid:blockedValidThisTurn Zombie | 1 | 0 | 1 |
| 5458 | valid:blockingCreatureYouCtrl | 1 | 0 | 1 |
| 5459 | valid:blockingEquipped | 1 | 0 | 1 |
| 5460 | valid:canProduceSameManaTypeWith | 1 | 0 | 1 |
| 5461 | valid:cmcEQV | 1 | 0 | 1 |
| 5462 | valid:cmcEQW | 1 | 0 | 1 |
| 5463 | valid:cmcEQZ | 1 | 0 | 1 |
| 5464 | valid:cmcEven | 1 | 0 | 1 |
| 5465 | valid:cmcGEX | 1 | 0 | 1 |
| 5466 | valid:cmcLEZ | 1 | 0 | 1 |
| 5467 | valid:cmcOdd | 1 | 0 | 1 |
| 5468 | valid:counters_GT2_OIL | 1 | 0 | 1 |
| 5469 | valid:counters_LT1_FATE | 1 | 0 | 1 |
| 5470 | valid:counters_LT1_P1P1 | 1 | 0 | 1 |
| 5471 | valid:dealtCombatDamageThisCombat | 1 | 0 | 1 |
| 5472 | valid:doesNotShareNameWith Aura.YouCtrl | 1 | 0 | 1 |
| 5473 | valid:doesNotShareNameWith OtherYourBattlefield | 1 | 0 | 1 |
| 5474 | valid:doesNotShareNameWith Remembered | 1 | 0 | 1 |
| 5475 | valid:greatestCMC_Creature | 1 | 0 | 1 |
| 5476 | valid:greatestRememberedCMC | 1 | 0 | 1 |
| 5477 | valid:hasAbility Activated.Exhaust | 1 | 0 | 1 |
| 5478 | valid:inZoneExile | 1 | 0 | 1 |
| 5479 | valid:isBlockedByRemembered | 1 | 0 | 1 |
| 5480 | valid:leastToughness | 1 | 0 | 1 |
| 5481 | valid:leastToughnessControlledByOpponent | 1 | 0 | 1 |
| 5482 | valid:leastToughnessControlledByTriggeredPlayer | 1 | 0 | 1 |
| 5483 | valid:lowestRememberedCMC | 1 | 0 | 1 |
| 5484 | valid:namedAjani; Inspiring Leader | 1 | 0 | 1 |
| 5485 | valid:namedAjani; Valiant Protector | 1 | 0 | 1 |
| 5486 | valid:namedAlpine Watchdog | 1 | 0 | 1 |
| 5487 | valid:namedAltanak; the Thrice-Called | 1 | 0 | 1 |
| 5488 | valid:namedAndromedan Automatons | 1 | 0 | 1 |
| 5489 | valid:namedAngrath; Minotaur Pirate | 1 | 0 | 1 |
| 5490 | valid:namedArachnus Web | 1 | 0 | 1 |
| 5491 | valid:namedAshiok; Sculptor of Fears | 1 | 0 | 1 |
| 5492 | valid:namedAudacious Knuckleblade | 1 | 0 | 1 |
| 5493 | valid:namedBasri; Devoted Paladin | 1 | 0 | 1 |
| 5494 | valid:namedBattalion Foot Soldier | 1 | 0 | 1 |
| 5495 | valid:namedBoulderborn Dragon | 1 | 0 | 1 |
| 5496 | valid:namedBrothers Yamazaki | 1 | 0 | 1 |
| 5497 | valid:namedBubbling Cauldron | 1 | 0 | 1 |
| 5498 | valid:namedCalim; Djinn Emperor | 1 | 0 | 1 |
| 5499 | valid:namedChandra; Bold Pyromancer | 1 | 0 | 1 |
| 5500 | valid:namedChandra; Flame's Catalyst | 1 | 0 | 1 |
| 5501 | valid:namedChandra; Flame's Fury | 1 | 0 | 1 |
| 5502 | valid:namedChandra; Pyrogenius | 1 | 0 | 1 |
| 5503 | valid:namedChitterspitter | 1 | 0 | 1 |
| 5504 | valid:namedCommand Tower | 1 | 0 | 1 |
| 5505 | valid:namedDemigod of Revenge | 1 | 0 | 1 |
| 5506 | valid:namedDomri; City Smasher | 1 | 0 | 1 |
| 5507 | valid:namedDovin; Architect of Law | 1 | 0 | 1 |
| 5508 | valid:namedDragonstorm Globe | 1 | 0 | 1 |
| 5509 | valid:namedEivor; Battle-Ready | 1 | 0 | 1 |
| 5510 | valid:namedElspeth; Undaunted Hero | 1 | 0 | 1 |
| 5511 | valid:namedFestering Newt | 1 | 0 | 1 |
| 5512 | valid:namedGalactus; Devourer of Worlds | 1 | 0 | 1 |
| 5513 | valid:namedGarruk; Savage Herald | 1 | 0 | 1 |
| 5514 | valid:namedGathering Throng | 1 | 0 | 1 |
| 5515 | valid:namedGideon; Martial Paragon | 1 | 0 | 1 |
| 5516 | valid:namedGideon; the Oathsworn | 1 | 0 | 1 |
| 5517 | valid:namedGod-Pharaoh's Gift | 1 | 0 | 1 |
| 5518 | valid:namedGruff_Triplets | 1 | 0 | 1 |
| 5519 | valid:namedGuan Yu; Sainted Warrior | 1 | 0 | 1 |
| 5520 | valid:namedHeart-Piercer Bow | 1 | 0 | 1 |
| 5521 | valid:namedHuatli; Dinosaur Knight | 1 | 0 | 1 |
| 5522 | valid:namedIgneous Cur | 1 | 0 | 1 |
| 5523 | valid:namedIvory Guardians | 1 | 0 | 1 |
| 5524 | valid:namedJace; Arcane Strategist | 1 | 0 | 1 |
| 5525 | valid:namedJace; Ingenious Mind-Mage | 1 | 0 | 1 |
| 5526 | valid:namedKobolds of Kher Keep | 1 | 0 | 1 |
| 5527 | valid:namedLegion Conquistador | 1 | 0 | 1 |
| 5528 | valid:namedLiliana; Death Mage | 1 | 0 | 1 |
| 5529 | valid:namedLiliana; Death Wielder | 1 | 0 | 1 |
| 5530 | valid:namedMagnifying Glass | 1 | 0 | 1 |
| 5531 | valid:namedMidnight Clock | 1 | 0 | 1 |
| 5532 | valid:namedMirror-Mad Phantasm | 1 | 0 | 1 |
| 5533 | valid:namedMonk of the Open Hand | 1 | 0 | 1 |
| 5534 | valid:namedMu Yanling | 1 | 0 | 1 |
| 5535 | valid:namedMu Yanling; Celestial Wind | 1 | 0 | 1 |
| 5536 | valid:namedNicol Bolas; the Deceiver | 1 | 0 | 1 |
| 5537 | valid:namedNissa's Chosen | 1 | 0 | 1 |
| 5538 | valid:namedOko; the Trickster | 1 | 0 | 1 |
| 5539 | valid:namedOminous Traveler | 1 | 0 | 1 |
| 5540 | valid:namedRal; Caller of Storms | 1 | 0 | 1 |
| 5541 | valid:namedRowan; Fearless Sparkmage | 1 | 0 | 1 |
| 5542 | valid:namedScion of Darkness | 1 | 0 | 1 |
| 5543 | valid:namedSorin; Vampire Lord | 1 | 0 | 1 |
| 5544 | valid:namedSpirit of the Night | 1 | 0 | 1 |
| 5545 | valid:namedStarship Enterprise | 1 | 0 | 1 |
| 5546 | valid:namedSunlit Hoplite | 1 | 0 | 1 |
| 5547 | valid:namedSyr Joshua and Syr Saxon | 1 | 0 | 1 |
| 5548 | valid:namedTARDIS | 1 | 0 | 1 |
| 5549 | valid:namedTeferi; Timebender | 1 | 0 | 1 |
| 5550 | valid:namedTeferi; Timeless Voyager | 1 | 0 | 1 |
| 5551 | valid:namedTezzeret; Master of Metal | 1 | 0 | 1 |
| 5552 | valid:namedThe Animus | 1 | 0 | 1 |
| 5553 | valid:namedThe Spear of Leonidas | 1 | 0 | 1 |
| 5554 | valid:namedThe Underworld Cookbook | 1 | 0 | 1 |
| 5555 | valid:namedThe Unspeakable | 1 | 0 | 1 |
| 5556 | valid:namedThinking Cap | 1 | 0 | 1 |
| 5557 | valid:namedUnbreakable Remnant | 1 | 0 | 1 |
| 5558 | valid:namedVial of Dragonfire | 1 | 0 | 1 |
| 5559 | valid:namedVivien; Nature's Avenger | 1 | 0 | 1 |
| 5560 | valid:namedVolo's Journal | 1 | 0 | 1 |
| 5561 | valid:namedVraska; Regal Gorgon | 1 | 0 | 1 |
| 5562 | valid:namedVraska; Scheming Gorgon | 1 | 0 | 1 |
| 5563 | valid:nonArchon | 1 | 0 | 1 |
| 5564 | valid:nonArmy | 1 | 0 | 1 |
| 5565 | valid:nonBolas | 1 | 0 | 1 |
| 5566 | valid:nonBrushwagg | 1 | 0 | 1 |
| 5567 | valid:nonDetective | 1 | 0 | 1 |
| 5568 | valid:nonDoctor | 1 | 0 | 1 |
| 5569 | valid:nonGoat | 1 | 0 | 1 |
| 5570 | valid:nonImp | 1 | 0 | 1 |
| 5571 | valid:nonLesson | 1 | 0 | 1 |
| 5572 | valid:nonOoze | 1 | 0 | 1 |
| 5573 | valid:nonQuintorius | 1 | 0 | 1 |
| 5574 | valid:nonShark | 1 | 0 | 1 |
| 5575 | valid:nonSpacecraft | 1 | 0 | 1 |
| 5576 | valid:numColorsEQ3 | 1 | 0 | 1 |
| 5577 | valid:numColorsEQX | 1 | 0 | 1 |
| 5578 | valid:powerEven | 1 | 0 | 1 |
| 5579 | valid:powerLTTriggeredCard$CardPower | 1 | 0 | 1 |
| 5580 | valid:powerOdd | 1 | 0 | 1 |
| 5581 | valid:sharesCardTypeWith | 1 | 0 | 1 |
| 5582 | valid:sharesCardTypeWith RememberedLKI | 1 | 0 | 1 |
| 5583 | valid:sharesCardTypeWith TriggeredCardLKICopy | 1 | 0 | 1 |
| 5584 | valid:sharesCreatureTypeWith Equipped | 1 | 0 | 1 |
| 5585 | valid:sharesCreatureTypeWith Remembered | 1 | 0 | 1 |
| 5586 | valid:sharesCreatureTypeWith Self | 1 | 0 | 1 |
| 5587 | valid:sharesCreatureTypeWith Targeted | 1 | 0 | 1 |
| 5588 | valid:sharesCreatureTypeWith TriggeredAttackerLKICopy | 1 | 0 | 1 |
| 5589 | valid:sharesNameWith Imprinted | 1 | 0 | 1 |
| 5590 | valid:sharesOwnerWith TriggeredCard | 1 | 0 | 1 |
| 5591 | valid:sharesPermanentTypeWith | 1 | 0 | 1 |
| 5592 | valid:stickered | 1 | 0 | 1 |
| 5593 | valid:stickeredWith PT | 1 | 0 | 1 |
| 5594 | valid:totalPT_GE5 | 1 | 0 | 1 |
| 5595 | valid:totalPT_GE9 | 1 | 0 | 1 |
| 5596 | valid:totalPT_LE4 | 1 | 0 | 1 |
| 5597 | valid:totalPT_LE8 | 1 | 0 | 1 |
| 5598 | valid:toughnessLEX | 1 | 0 | 1 |
| 5599 | valid:toughnessLEY | 1 | 0 | 1 |
| 5600 | valid:wasDealtDamageByThisGame | 1 | 0 | 1 |
| 5601 | valid:withDouble Strike | 1 | 0 | 1 |
| 5602 | valid:withStart your engines | 1 | 0 | 1 |
| 5603 | valid:yardGreatestPower | 1 | 0 | 1 |
| 5604 | zone:ChangeZone.Destination.Ante | 1 | 0 | 1 |
| 5605 | zone:ChangeZone.Destination.Graveyard | 1 | 0 | 1 |
| 5606 | zone:ChangeZone.Destination.Hand | 1 | 0 | 1 |
| 5607 | zone:ChangeZone.Destination.Sideboard | 1 | 0 | 1 |
| 5608 | zone:ChangeZone.LibraryPosition | 1 | 0 | 1 |
| 5609 | zone:ChangeZone.Origin.Battlefield,Hand,Graveyard | 1 | 0 | 1 |
| 5610 | zone:ChangeZone.Origin.Battlefield,Library | 1 | 0 | 1 |
| 5611 | zone:ChangeZone.Origin.Graveyard | 1 | 0 | 1 |
| 5612 | zone:ChangeZone.Origin.Graveyard,Hand | 1 | 0 | 1 |
| 5613 | zone:ChangeZone.Origin.Hand,Battlefield | 1 | 0 | 1 |
| 5614 | zone:ChangeZone.Origin.Hand,Command | 1 | 0 | 1 |
| 5615 | zone:ChangeZone.Origin.Library,Hand | 1 | 0 | 1 |
| 5616 | zone:ChangeZone.Origin.Library,Sideboard | 1 | 0 | 1 |
| 5617 | zone:ChangeZoneAll.Destination.Command | 1 | 0 | 1 |
| 5618 | zone:ChangeZoneAll.Origin.Ante | 1 | 0 | 1 |
| 5619 | zone:ChangeZoneAll.Origin.Command | 1 | 0 | 1 |
| 5620 | zone:ChangeZoneAll.Origin.Command,Graveyard | 1 | 0 | 1 |
| 5621 | zone:ChangeZoneAll.Origin.Graveyard,Battlefield | 1 | 0 | 1 |
| 5622 | zone:ChangeZoneAll.Origin.Graveyard,Library | 1 | 0 | 1 |
| 5623 | zone:ChangeZoneAll.Origin.Hand,Graveyard,Battlefield | 1 | 0 | 1 |
| 5624 | zone:ChangeZoneAll.Origin.Library,Sideboard | 1 | 0 | 1 |
| 5625 | zone:ChangeZoneAll.Origin.Stack | 1 | 0 | 1 |
| 5626 | zone:Continuous.AffectedZone.Graveyard,Stack | 1 | 0 | 1 |
| 5627 | zone:Continuous.AffectedZone.Library | 1 | 0 | 1 |
| 5628 | zone:Continuous.AffectedZone.Stack,Battlefield | 1 | 0 | 1 |
| 5629 | zone:Counter.Destination.Battlefield | 1 | 0 | 1 |
| 5630 | zone:Counter.Destination.BottomOfLibrary | 1 | 0 | 1 |
| 5631 | zone:Library | 1 | 0 | 1 |
| 5632 | zone:MakeCard.none | 1 | 0 | 1 |
| 5633 | zone:Stack | 1 | 0 | 1 |

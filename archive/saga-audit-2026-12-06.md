# Saga chapter coverage audit, Tom Bombadil deck (2026-12-06)

Source: webatrice#157 plan item 1. Deck: tasogare-digitalily/mtg-decks 'tom bombadil.cod' (104 cards, 24 faces with a Chapter keyword). Checker: rules::checkSupport (face veto) plus rules::checkAbilityLink on each chapter's SVar chain (the same check the server runs when a chapter offer is resolved), on commander-rules at 3b5b768f1. Every face is un-vetoed (no face-level static/replacement veto); all blocks are in chapter chains.

Totals: 85 chapters, 38 ok, 47 blocked.

## Per chapter

| card | chapter | status | reasons |
|---|---|---|---|
| Summon: Bahamut | 1/4 | ok |  |
| Summon: Bahamut | 2/4 | ok |  |
| Summon: Bahamut | 3/4 | ok |  |
| Summon: Bahamut | 4/4 | blocked | expr:DealDamage.NumDmg |
| Summon: Esper Valigarmanda | 1/4 | blocked | param:ChangeZone.DefinedPlayer; param:ChangeZone.Chooser |
| Summon: Esper Valigarmanda | 2/4 | blocked | param:Play.ManaConversion; param:Play.WithoutManaCost; param:Play.Valid |
| Summon: Esper Valigarmanda | 3/4 | blocked | param:Play.ManaConversion; param:Play.WithoutManaCost; param:Play.Valid |
| Summon: Esper Valigarmanda | 4/4 | blocked | param:Play.ManaConversion; param:Play.WithoutManaCost; param:Play.Valid |
| Summon: G.F. Ifrit | 1/4 | ok |  |
| Summon: G.F. Ifrit | 2/4 | ok |  |
| Summon: G.F. Ifrit | 3/4 | ok |  |
| Summon: G.F. Ifrit | 4/4 | ok |  |
| Summon: Primal Odin | 1/3 | ok |  |
| Summon: Primal Odin | 2/3 | blocked | api:LosesGame; grants:sVars |
| Summon: Primal Odin | 3/3 | ok |  |
| Summon: Yojimbo | 1/4 | ok |  |
| Summon: Yojimbo | 2/4 | ok |  |
| Summon: Yojimbo | 3/4 | ok |  |
| Summon: Yojimbo | 4/4 | blocked | expr:Token.TokenAmount |
| Esper Terra | 1/4 | blocked | param:CopyPermanent.AtEOT; param:CopyPermanent.RememberTokens; copy:exceptions; defined:PutCounter.Remembered.Saga; param:PutCounter.UpTo |
| Esper Terra | 2/4 | blocked | param:CopyPermanent.AtEOT; param:CopyPermanent.RememberTokens; copy:exceptions; defined:PutCounter.Remembered.Saga; param:PutCounter.UpTo |
| Esper Terra | 3/4 | blocked | param:CopyPermanent.AtEOT; param:CopyPermanent.RememberTokens; copy:exceptions; defined:PutCounter.Remembered.Saga; param:PutCounter.UpTo |
| Esper Terra | 4/4 | blocked | targets:none |
| Ballad of the Black Flag | 1/4 | blocked | param:Mill.Imprint; param:ChangeZone.ChangeType; param:ChangeZone.Hidden; targets:none; zone:ChangeZone.Origin.Graveyard,Exile |
| Ballad of the Black Flag | 2/4 | blocked | param:Mill.Imprint; param:ChangeZone.ChangeType; param:ChangeZone.Hidden; targets:none; zone:ChangeZone.Origin.Graveyard,Exile |
| Ballad of the Black Flag | 3/4 | blocked | param:Mill.Imprint; param:ChangeZone.ChangeType; param:ChangeZone.Hidden; targets:none; zone:ChangeZone.Origin.Graveyard,Exile |
| Ballad of the Black Flag | 4/4 | blocked | static:mode.ReduceCost |
| Battle at the Helvault | 1/3 | blocked | valid:nonSaga; param:ChangeZone.TargetsForEachPlayer; param:ChangeZone.Duration |
| Battle at the Helvault | 2/3 | blocked | valid:nonSaga; param:ChangeZone.TargetsForEachPlayer; param:ChangeZone.Duration |
| Battle at the Helvault | 3/3 | ok |  |
| Binding the Old Gods | 1/3 | ok |  |
| Binding the Old Gods | 2/3 | ok |  |
| Binding the Old Gods | 3/3 | ok |  |
| City of Death | 1/6 | ok |  |
| City of Death | 2/6 | blocked | valid:nonSaga |
| City of Death | 3/6 | blocked | valid:nonSaga |
| City of Death | 4/6 | blocked | valid:nonSaga |
| City of Death | 5/6 | blocked | valid:nonSaga |
| City of Death | 6/6 | blocked | valid:nonSaga |
| In the Darkness Bind Them | 1/4 | blocked | api:RingTemptsYou |
| In the Darkness Bind Them | 2/4 | blocked | api:RingTemptsYou |
| In the Darkness Bind Them | 3/4 | blocked | api:RingTemptsYou |
| In the Darkness Bind Them | 4/4 | blocked | param:TargetsForEachPlayer; param:TargetMax; api:RingTemptsYou |
| Medomai's Prophecy | 1/4 | ok |  |
| Medomai's Prophecy | 2/4 | blocked | api:NameCard |
| Medomai's Prophecy | 3/4 | blocked | trigger-param:SpellCast.OneOff; trigger-valid:Card.NamedCard |
| Medomai's Prophecy | 4/4 | blocked | api:PeekAndReveal |
| One Ring to Rule Them All | 1/3 | blocked | api:RingTemptsYou; expr:Mill.NumCards |
| One Ring to Rule Them All | 2/3 | ok |  |
| One Ring to Rule Them All | 3/3 | blocked | repeat:LoseLife.LifeAmount.expr |
| Tale of Tinúviel | 1/3 | blocked | param:Pump.Duration |
| Tale of Tinúviel | 2/3 | ok |  |
| Tale of Tinúviel | 3/3 | ok |  |
| The Akroan War | 1/3 | blocked | duration:GainControl |
| The Akroan War | 2/3 | ok |  |
| The Akroan War | 3/3 | blocked | api:EachDamage |
| The Bath Song | 1/3 | ok |  |
| The Bath Song | 2/3 | ok |  |
| The Bath Song | 3/3 | blocked | param:ChangeZone.Shuffle |
| The Eldest Reborn | 1/3 | ok |  |
| The Eldest Reborn | 2/3 | ok |  |
| The Eldest Reborn | 3/3 | blocked | param:ChangeZone.GainControl |
| The First Iroan Games | 1/4 | ok |  |
| The First Iroan Games | 2/4 | ok |  |
| The First Iroan Games | 3/4 | blocked | param:Draw.ConditionPresent |
| The First Iroan Games | 4/4 | ok |  |
| The Flux | 1/6 | ok |  |
| The Flux | 2/6 | blocked | static:mode.Continuous |
| The Flux | 3/6 | blocked | static:mode.Continuous |
| The Flux | 4/6 | blocked | static:mode.Continuous |
| The Flux | 5/6 | blocked | static:mode.Continuous |
| The Flux | 6/6 | ok |  |
| The Kami War | 1/3 | ok |  |
| The Kami War | 2/3 | ok |  |
| The Kami War | 3/3 | ok |  |
| The Mending of Dominaria | 1/3 | ok |  |
| The Mending of Dominaria | 2/3 | ok |  |
| The Mending of Dominaria | 3/3 | blocked | param:ChangeZoneAll.Shuffle; zone:ChangeZoneAll.Destination.Library |
| There and Back Again | 1/3 | blocked | pump-param:KW.HIDDEN CARDNAME can't block.; param:Pump.Duration; api:RingTemptsYou |
| There and Back Again | 2/3 | ok |  |
| There and Back Again | 3/3 | ok |  |
| Trial of a Time Lord | 1/4 | blocked | param:ChangeZone.Duration |
| Trial of a Time Lord | 2/4 | blocked | param:ChangeZone.Duration |
| Trial of a Time Lord | 3/4 | blocked | param:ChangeZone.Duration |
| Trial of a Time Lord | 4/4 | blocked | api:Vote |

Not scripts in Forge cardsfolder (deck-list tokens/emblems, not Sagas): Treasure Token, The Ring, Smaug, Avacyn.

## Reasons ranked by chapters blocked (a chapter can carry several reasons)

| reasons | chapters | cards | open PR coverage |
|---|---|---|---|
| valid:nonSaga (Valid selector) | 7 | City of Death, Battle at the Helvault (also ChangeZone.TargetsForEachPlayer/Duration) | none open (#248 SEL-OTHER covers other selectors, not nonSaga) |
| api:RingTemptsYou | 6 | In the Darkness Bind Them, One Ring to Rule Them All, There and Back Again | none |
| param:ChangeZone.Duration | 5 | Battle at the Helvault (2), Trial of a Time Lord (3) | none; #250 is Pump/PumpAll only |
| targets:none | 4 | Esper Terra IV, Ballad of the Black Flag I-III (the targetless Mill/ChangeZone chain) | none |
| static:mode.Continuous (Effect creating a static) | 4 | The Flux II-V | none (#269 is replacements) |
| param:Play.ManaConversion / WithoutManaCost / Valid | 3 | Summon: Esper Valigarmanda II-IV | none |
| CopyPermanent AtEOT/RememberTokens/exceptions, PutCounter Remembered.Saga/UpTo | 3 | Esper Terra I-III | none |
| Mill.Imprint, ChangeZone ChangeType/Hidden, ChangeZone Origin Graveyard,Exile (reanimate from graveyard/exile) | 3 | Ballad of the Black Flag I-III | none |
| param:Pump.Duration | 2 | Tale of Tinuviel I, There and Back Again I | #250 (Permanent, UntilYourNextTurn) likely, confirm per script |
| param:ChangeZone.TargetsForEachPlayer | 2 | Battle at the Helvault I-II | none |
| single-chapter blockers (1 each) | 1 | LosesGame (Primal Odin II) | #266 LIFE-END |
| | 1 | PeekAndReveal (Medomai's Prophecy IV) | #257 CHOICE-APIS |
| | 1 | duration:GainControl (The Akroan War I), ChangeZone.GainControl (The Eldest Reborn III) | #249/#250 touch GainControl durations; confirm |
| | 1 | expr:DealDamage.NumDmg, expr:Token.TokenAmount, expr:Mill.NumCards, repeat:LoseLife.LifeAmount.expr | none (X/amount expressions) |
| | 1 | ChangeZone.Shuffle, ChangeZoneAll.Shuffle/Destination.Library | none |
| | 1 | ChangeZone.DefinedPlayer/Chooser, Draw.ConditionPresent, static:mode.ReduceCost, NameCard, trigger SpellCast OneOff/NamedCard, EachDamage, Vote, TargetMax/TargetsForEachPlayer, KW HIDDEN can't block | none (#249 covers hidden can't-block as a combat restriction, not as a Pump KW) |

Highest leverage first: nonSaga selector (7), RingTemptsYou (6), ChangeZone Duration (5), the targetless graveyard/exile reanimation chain (4), Effect-created statics (4). Open PRs mentioned: #250 durations, #252 amass (no Saga here uses Amass beyond what the table shows), #255 activation zone, #256 trigger context, #269 replacements: none of them clears a top-5 reason by itself.

Note: the checker lives in tests only as an ad hoc dump (not committed); the table came from a throwaway gtest over the deck names.

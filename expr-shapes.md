# Expression shapes behind expr:DealDamage.NumDmg, Draw.NumCards, Token.TokenAmount, GainLife.LifeAmount (EXPR-S1, 2026-12-05)

Face counts by refusal (coverage run on commander-rules 1edf030c0, then with this slice):

| reason | before | after |
|---|---|---|
| expr:DealDamage.NumDmg | 468 | 387 |
| expr:Draw.NumCards | 324 | 218 |
| expr:Token.TokenAmount | 294 | 224 |
| expr:GainLife.LifeAmount | 275 | 210 |

Forms now evaluated (shared CountExpr, filled by effect_support boardFor at plan time):
- `Remembered$Amount|CardPower|CardToughness|CardManaCost|Valid <sel>`, `Count$RememberedSize`: cards an earlier link of the same resolve remembered (summed, as Forge adds them). Unknown when no earlier link produced a remembering.
- `Targeted$CardToughness|CardManaCost|Amount|Valid <sel>` (with `Targeted$CardPower` as before): the link's targeted card.
- `Count$CardCounters.<TYPE>`: counters on the source card.
- `Count$Valid <sel>$GreatestCardPower|CardToughness|CardManaCost`: the largest value among matching permanents.
- `PlayerCountOpponents$Amount`, `PlayerCountPlayers$Amount`, `TargetedPlayer$CardsInHand`, `Count$CardsInYourHand`.

Still manual, with the reason naming the form (rough count of faces per dump, largest first):
- `ParentTargeted$CardPower` (78, DealDamage): needs the parent link's target; belongs with TGT-LINKS (#158).
- `TriggerCount$...`, `TriggeredCard$...`, `TriggeredPlayer$`, `TriggeredSpellAbility$...`, `TriggeredAttacker$` (about 100 across the four): the trigger offer does not carry the event's amount or card to the resolve.
- `Sacrificed$...`, `Discarded$...` (about 50): the cost payment does not keep the paid cards with their last known values.
- `RememberedLKI$`, `Remembered$Amount` after a remembering from another resolve (imprint, delayed triggers).
- `$Colors`, `$DifferentCardNames`, `ValidHand` with a filter, `ChosenNumber`, `Converge`, `Intensity`, `ThisTurn...`, `PlayerCountPropertyYou`, `YouDrewThisTurn`, `TotalDamageDoneByThisTurn`, `Random`: need state the server does not keep.
- Selectors with `ControlledBy TriggeredPlayer`, `TargetedPlayerCtrl`, `StrictlyOther`, `Colorless` and colours in a count.

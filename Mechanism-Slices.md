# Mechanism Slices

> **Updated 2026-12-23** against the coverage dump of `develop` at `c07404464` (**91.6%** full). The remaining engine work is cut by shared mechanism first and by effect second.

## Why the list was re-cut

The earlier list cut the remaining work by reason tag, which gave 605 slices. Checking them showed that many tags are labels over the same reader: `replacement:<Event>.<SVar>` names a script variable, not a feature, and keys such as `Defined`, `ValidTgts` or an amount expression are refused by many effects for the same missing form. Fixing those one effect at a time repeats the same change and leaves leftovers. A mechanism slice widens one shared reader for every effect that refuses the key.

## Where it stands

- **397 slices** in total: **205 merged, 192 open** (178 queued, 5 running, 4 with an open PR, 5 needing attention).
- The open slices list **940 rules** that the dump still raises, on **1,454 cards**. **1,014** of those cards have no other blocker, so they become fully automated if every open slice finishes its whole list.
- **2,977 cards** are still blocked by something. The rest of them are shelved formats, the parked long tail, or rules no open slice lists.
- Slices are in the overnight queue as `train-t8-NNN-*`, where `NNN` is the slice number below.

## What changed since 21 Dec

- The first cut had 180 slices. The wide ones were split into parts, because slices with long rule lists left too much unfinished.
- Follow-up slices were added for Still-Manual rows, and for cards that turned manual when the parser stopped accepting forms the server did not really handle.
- Leftovers from merged slices are regrouped into new slices by the kind of work they need.
- Every slice still queued on 22 Dec was checked for rules that are really a combination of pieces the engine already has. Its spec says which pieces to reuse.
- Rules that no longer block any card were removed from the queued slices, and nine slices were folded into others that do the same work.

## How leftovers are handled

- **Measured in cards.** Before opening its PR a worker builds the coverage dump on its branch and compares it with the slice's list. A rule counts as finished only when its cards leave the dump, so renaming a reason counts as nothing.
- **Carried forward.** Up to four leftovers go to the next part of the same split. The rest wait in a pool that is regrouped about every 50 finished slices. A rule with nowhere sensible to go is marked manual.
- The dump only sees parser refusals. A form the parser accepts but the server runs wrongly is not caught by this check.

## By mechanism

| Mechanism | Slices | Done | Open | Rules left in open slices | Cards they touch | Cards with no other blocker |
|---|---|---|---|---|---|---|
| Regrouped leftovers | 53 | 31 | 22 | 116 | 309 | 182 |
| Amount and count reader | 29 | 1 | 28 | 138 | 199 | 124 |
| Acting-player reader | 20 | 0 | 20 | 109 | 226 | 112 |
| Single-effect work | 65 | 42 | 23 | 101 | 161 | 89 |
| Card-valued references | 25 | 8 | 17 | 78 | 149 | 70 |
| Cast and cost statics: remaining forms | 9 | 0 | 9 | 61 | 95 | 69 |
| Shared keys | 19 | 8 | 11 | 25 | 76 | 39 |
| Trigger parameters | 21 | 12 | 9 | 49 | 60 | 34 |
| Zone words on statics and effects | 8 | 2 | 6 | 31 | 91 | 31 |
| Selector terms: X binding, combat groups, shares-with references | 8 | 3 | 5 | 31 | 35 | 30 |
| Condition gates | 16 | 9 | 7 | 33 | 54 | 29 |
| Follow-up slices | 33 | 28 | 5 | 24 | 54 | 21 |
| Shared target keys | 11 | 8 | 3 | 13 | 31 | 19 |
| Keyword forms | 3 | 0 | 3 | 19 | 22 | 14 |
| For-each loop bodies | 14 | 9 | 5 | 25 | 35 | 11 |
| Cost parts | 8 | 4 | 4 | 16 | 16 | 11 |
| Continuous static keys | 12 | 5 | 7 | 34 | 46 | 11 |
| Effect memory: Remembered and Imprinted | 17 | 10 | 7 | 36 | 42 | 10 |
| Replacement bodies | 10 | 9 | 1 | 6 | 12 | 8 |
| Zone-move options | 8 | 8 | 0 | 0 | 0 | 0 |
| Spell and ability property selector | 6 | 6 | 0 | 0 | 0 | 0 |
| Trigger event objects (scope table) | 2 | 2 | 0 | 0 | 0 | 0 |

A card can be touched by more than one mechanism, so the card columns do not add up.

## Open slices

In the order the queue takes them: priority first, then cards cleared.

| # | Status | Mechanism | Slice | Rules | Cards | Cards with no other blocker | After |
|---|---|---|---|---|---|---|---|
| 057 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: AlternativeCost | 10 | 17 | 15 | 230 |
| 121 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: smaller keys | 9 | 8 | 7 | 230 |
| 108 | queued | Keyword forms | Keyword forms: other keywords | 8 | 10 | 5 | 395 |
| 153 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: CantBeCast | 9 | 9 | 3 | 230, 121 |
| 126 | queued | Amount and count reader | Amount and count reader: Amount | 8 | 9 | 2 |  |
| 402 | queued | Regrouped leftovers | Re-bucketed leftovers: damage replaced by an effect body | 5 | 45 | 31 |  |
| 451 | queued | Regrouped leftovers | Re-bucketed leftovers: random picks and shuffles on zone moves second try | 2 | 23 | 15 |  |
| 418 | queued | Regrouped leftovers | Re-bucketed leftovers: zone moves that enter attacking or under control | 9 | 33 | 14 |  |
| 453 | queued | Regrouped leftovers | Re-bucketed leftovers: x binding in power, toughness and mana value tests | 8 | 13 | 10 |  |
| 459 | needs attention | Regrouped leftovers | Re-bucketed leftovers: target shapes and prevention filters | 4 | 19 | 10 |  |
| 461 | running | Regrouped leftovers | Re-bucketed leftovers: remembered cards and references | 5 | 13 | 10 |  |
| 040 | queued | Replacement bodies | Replacement bodies: smaller keys (part 2 of 3) | 6 | 12 | 8 |  |
| 203 | queued | Follow-up slices | Still-manual follow-up: repeat loops: optional and per-player forms | 4 | 10 | 5 |  |
| 259 | queued | Amount and count reader | Amount and count reader: count forms (part 2 of 3) (part 3 of 5) | 5 | 6 | 4 | 258 |
| 263 | queued | For-each loop bodies | For-each loop bodies: amounts (.expr) (part 2 of 5) | 5 | 12 | 4 |  |
| 356 | PR open | Continuous static keys | Continuous static keys: keys (part 3 of 3) (part 1 of 4) | 5 | 7 | 4 |  |
| 426 | running | Regrouped leftovers | Re-bucketed leftovers: history terms in selectors | 4 | 4 | 4 |  |
| 430 | queued | Regrouped leftovers | Re-bucketed leftovers: attach choices and targets | 4 | 7 | 4 |  |
| 449 | needs attention | Regrouped leftovers | Re-bucketed leftovers: durations and effect bookkeeping | 6 | 15 | 4 |  |
| 218 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 1 of 2) (part 4 of 4) | 4 | 30 | 3 |  |
| 261 | queued | Amount and count reader | Amount and count reader: count forms (part 2 of 3) (part 5 of 5) | 4 | 5 | 3 | 260, 259 |
| 357 | queued | Continuous static keys | Continuous static keys: keys (part 3 of 3) (part 2 of 4) | 5 | 7 | 3 | 356 |
| 457 | queued | Regrouped leftovers | Re-bucketed leftovers: choice zones and choice lists | 6 | 8 | 3 | 442 |
| 336 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 3 of 3) (part 2 of 4) | 4 | 4 | 2 |  |
| 338 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 3 of 3) (part 4 of 4) | 5 | 5 | 2 | 337 |
| 413 | needs attention | Regrouped leftovers | Re-bucketed leftovers: single replacement events | 3 | 3 | 2 |  |
| 440 | queued | Regrouped leftovers | Re-bucketed leftovers: top of library and this-turn filters | 5 | 5 | 2 |  |
| 127 | needs attention | Card-valued references | Card-valued references: ChoiceZone | 6 | 8 | 0 |  |
| 359 | queued | Continuous static keys | Continuous static keys: keys (part 3 of 3) (part 4 of 4) | 5 | 5 | 0 | 358 |
| 375 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: RememberObjects (part 2 of 2) (part 3 of 4) + Effect memory: Remembered and Imprinted: RememberObjects (part 2 of 2) (part 4 of 4) (merged t8-376) | 7 | 8 | 0 | 374 |
| 410 | queued | Regrouped leftovers | Re-bucketed leftovers: zone-move replacements with small bodies | 8 | 49 | 34 |  |
| 075 | queued | Card-valued references | Card-valued references: DamageSource | 2 | 21 | 17 |  |
| 216 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 1 of 2) (part 2 of 4) | 5 | 22 | 16 |  |
| 065 | queued | Acting-player reader | Acting-player reader: Controller | 4 | 22 | 15 | 064 |
| 079 | queued | Card-valued references | Card-valued references: AttachedTo | 5 | 23 | 14 |  |
| 084 | queued | Acting-player reader | Acting-player reader: DefinedPlayer | 6 | 36 | 14 | 064, 079 |
| 198 | queued | Follow-up slices | Still-manual follow-up: statics: look at hands, haste for abilities, ignore hexproof | 5 | 19 | 14 | 164 |
| 110 | queued | Shared keys | Key `SubAbility` (param) across 1 effects + Costs: small single-effect pieces (Unless-cost on a step) (merged t8-178) | 2 | 12 | 11 |  |
| 230 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: ReduceCost (part 1 of 4) | 6 | 21 | 11 |  |
| 078 | queued | Single-effect work | Copies and tokens: small single-effect pieces 2 of 2 (Token options, Copy / clone options) | 7 | 14 | 10 |  |
| 099 | queued | Shared target keys | Shared target keys: Radiance | 6 | 10 | 10 |  |
| 291 | queued | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) (part 1 of 5) | 5 | 10 | 10 | 078 |
| 296 | queued | Amount and count reader | Amount and count reader: smaller keys (part 3 of 3) (part 1 of 4) | 6 | 11 | 9 |  |
| 327 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: MayPlay (part 1 of 3) + Cast and cost statics: remaining forms: MayPlay (part 3 of 3) (merged t8-329) | 7 | 12 | 9 | 230 |
| 438 | queued | Regrouped leftovers | Re-bucketed leftovers: draw and token replacement bodies | 7 | 13 | 9 |  |
| 077 | queued | Acting-player reader | Acting-player reader: payer | 7 | 13 | 8 | 064 |
| 090 | queued | Shared target keys | Shared target keys: WithTotalCMC | 3 | 12 | 8 |  |
| 137 | queued | Single-effect work | Shield or replace-dying follow-up that names the target card (ShieldEffectTarget, ReplaceDyingDefined on Fight) + PreventDamage: 3 small server branch pieces (merged t8-146) | 4 | 9 | 8 |  |
| 234 | queued | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references (part 1 of 7) | 4 | 8 | 8 |  |
| 241 | queued | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) (part 1 of 5) | 5 | 15 | 8 |  |
| 242 | queued | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) (part 2 of 5) | 5 | 10 | 8 | 241 |
| 257 | queued | Amount and count reader | Amount and count reader: count forms (part 2 of 3) (part 1 of 5) | 5 | 8 | 8 | 244 |
| 282 | running | Single-effect work | Trigger matching: small single-effect pieces (Trigger event not supported: NewGame, Trigger event not supported: ExcessD (part 2 of 2) | 5 | 11 | 8 |  |
| 300 | queued | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) (part 1 of 5) | 6 | 13 | 8 |  |
| 360 | queued | Acting-player reader | Acting-player reader: ValidTgts (part 1 of 3) | 4 | 15 | 8 | 064, 160 |
| 101 | queued | Single-effect work | Trigger source filter on a spell's type or an ability's traits (Spell.Aura, Instant, numTargets, Backup, Activated.Creature+named) | 5 | 10 | 7 |  |
| 104 | queued | Card-valued references | Card-valued references: DefinedCards | 7 | 17 | 7 |  |
| 105 | queued | Shared keys | Key `staticAbilities` (grants) across 7 effects | 3 | 18 | 7 |  |
| 109 | queued | Single-effect work | Combat static whose gate or selector the combat check cannot judge (falls to bare static:Mode tag) | 4 | 13 | 7 |  |
| 132 | queued | Amount and count reader | Amount and count reader: BranchConditionSVar | 1 | 11 | 7 |  |
| 150 | queued | Shared keys | Key `SharedRestrictions` (param) across 4 effects + Key `SharedKeywordsZone` (param) across 3 effects (merged t8-151) | 7 | 9 | 7 |  |
| 239 | queued | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references (part 6 of 7) + Selector terms: X binding, combat groups, shares-with references: shares-with references (part 7 of 7) (merged t8-240) | 9 | 8 | 7 | 238 |
| 328 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: MayPlay (part 2 of 3) | 4 | 9 | 7 | 327 |
| 349 | queued | Condition gates | Condition gates: smaller keys (part 3 of 4) | 6 | 7 | 7 | 348 |
| 377 | queued | Amount and count reader | Amount and count reader: Announce (part 1 of 2) | 5 | 11 | 7 |  |
| 387 | queued | Acting-player reader | Acting-player reader: Defined (part 2 of 2) | 6 | 13 | 7 | 386 |
| 125 | queued | Single-effect work | Extra turn with a delayed trigger at its end step (lose the game, make an effect) | 2 | 6 | 6 |  |
| 231 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: ReduceCost (part 2 of 4) | 6 | 11 | 6 | 230 |
| 236 | queued | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references (part 3 of 7) | 6 | 6 | 6 |  |
| 280 | queued | Single-effect work | Static abilities: small single-effect pieces 1 of 4 (Continuous: other, Other static modes, Cost changes (ManaConvert)) (part 2 of 2) | 5 | 8 | 6 |  |
| 292 | queued | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) (part 2 of 5) | 3 | 7 | 6 | 291 |
| 386 | queued | Acting-player reader | Acting-player reader: Defined (part 1 of 2) | 5 | 8 | 6 | 064 |
| 408 | queued | Regrouped leftovers | Re-bucketed leftovers: untap and phase replacements | 6 | 11 | 6 |  |
| 085 | queued | Acting-player reader | Acting-player reader: Chooser | 5 | 28 | 5 | 064 |
| 129 | queued | Single-effect work | Rest of: Enforce activation limits on mana abilities (Activation condition like Metalcraft, ActivationZone Hand or Graveyard, ActivationPhases, Activa | 4 | 6 | 5 |  |
| 145 | queued | Single-effect work | Trigger-valid forms not read + Misfiled or unplaced rules in Restrictions (cannot / must) (merged t8-118) | 6 | 6 | 5 |  |
| 152 | queued | Single-effect work | CopySpellAbility modifies the copy (SetPower, SetToughness, AddTypes, SetColor) | 4 | 5 | 5 |  |
| 223 | running | Condition gates | Condition gates: after-&lt;api&gt; links (part 5 of 7) | 2 | 10 | 5 |  |
| 232 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: ReduceCost (part 3 of 4) | 5 | 7 | 5 | 231 |
| 237 | queued | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references (part 4 of 7) | 6 | 7 | 5 | 236 |
| 243 | queued | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) (part 3 of 5) | 5 | 7 | 5 | 242 |
| 260 | queued | Amount and count reader | Amount and count reader: count forms (part 2 of 3) (part 4 of 5) | 5 | 6 | 5 | 259 |
| 275 | queued | Card-valued references | Card-valued references: smaller keys (part 1 of 3) (part 2 of 5) | 5 | 12 | 5 |  |
| 322 | queued | Amount and count reader | Amount and count reader: count forms (part 3 of 3) (part 1 of 5) | 5 | 5 | 5 |  |
| 370 | queued | Acting-player reader | Acting-player reader: smaller keys (part 1 of 3) | 5 | 9 | 5 | 064 |
| 384 | queued | Condition gates | Condition gates: branches (part 1 of 2) | 6 | 8 | 5 |  |
| 395 | queued | Keyword forms | Keyword forms: Protection (part 1 of 2) | 6 | 7 | 5 | 150 |
| 445 | queued | Regrouped leftovers | Re-bucketed leftovers: mana ability triggers and mana options | 5 | 5 | 5 |  |
| 116 | queued | Single-effect work | Mana whose type depends on remembered or counted game facts (Special LastNotedType, EachColoredManaSymbol_Milled, EnchantedManaCost, EachColorAmong_Ex | 7 | 8 | 4 |  |
| 122 | queued | Trigger parameters | Trigger parameters: ValidCause | 6 | 10 | 4 |  |
| 154 | queued | Shared keys | Key `Modifier` (param) across 1 effects | 1 | 4 | 4 |  |
| 156 | PR open | Single-effect work | History this turn: 3 small support check pieces | 4 | 4 | 4 |  |
| 161 | queued | Shared keys | Key `CopyForEachCanTarget` (param) across 1 effects | 1 | 11 | 4 |  |
| 161 | queued | Shared keys | Key `CopyForEachCanTarget` (param) across 1 effects | 1 | 11 | 4 | 065 |
| 224 | queued | Condition gates | Condition gates: after-&lt;api&gt; links (part 6 of 7) + Condition gates: after-&lt;api&gt; links (part 7 of 7) (merged t8-225) | 9 | 13 | 4 | 223 |
| 229 | queued | Trigger parameters | Trigger parameters: player filters and deciders (part 4 of 4) | 5 | 6 | 4 |  |
| 238 | queued | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references (part 5 of 7) | 6 | 6 | 4 | 237 |
| 258 | queued | Amount and count reader | Amount and count reader: count forms (part 2 of 3) (part 2 of 5) | 4 | 4 | 4 | 257 |
| 293 | queued | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) (part 3 of 5) | 4 | 6 | 4 | 292, 291 |
| 297 | queued | Amount and count reader | Amount and count reader: smaller keys (part 3 of 3) (part 2 of 4) | 5 | 5 | 4 | 296 |
| 301 | queued | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) (part 2 of 5) | 5 | 9 | 4 | 300 |
| 305 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 2 of 2) (part 1 of 4) | 6 | 12 | 4 |  |
| 319 | queued | Cost parts | Cost parts: unless cost (part 3 of 5) | 5 | 5 | 4 | 299 |
| 320 | queued | Cost parts | Cost parts: unless cost (part 4 of 5) | 5 | 5 | 4 | 319, 077 |
| 323 | queued | Amount and count reader | Amount and count reader: count forms (part 3 of 3) (part 2 of 5) | 5 | 5 | 4 | 322 |
| 324 | queued | Amount and count reader | Amount and count reader: count forms (part 3 of 3) (part 3 of 5) | 5 | 6 | 4 | 323 |
| 342 | queued | Card-valued references | Card-valued references: smaller keys (part 3 of 3) (part 1 of 5) | 4 | 5 | 4 | 287 |
| 361 | queued | Acting-player reader | Acting-player reader: ValidTgts (part 2 of 3) | 4 | 13 | 4 | 360 |
| 362 | queued | Acting-player reader | Acting-player reader: ValidTgts (part 3 of 3) | 4 | 9 | 4 | 361 |
| 372 | queued | Acting-player reader | Acting-player reader: smaller keys (part 3 of 3) | 4 | 11 | 4 | 371, 370 |
| 396 | queued | Keyword forms | Keyword forms: Protection (part 2 of 2) | 5 | 5 | 4 | 395 |
| 419 | queued | Regrouped leftovers | Re-bucketed leftovers: zone filters on mass effects | 5 | 8 | 4 |  |
| 064 | needs attention | Acting-player reader | Acting-player reader: controller and owner words | 15 | 16 | 3 |  |
| 133 | queued | Acting-player reader | Acting-player reader: Placer | 2 | 10 | 3 | 064 |
| 158 | queued | Single-effect work | Rest of: Effect options: 5 small new state pieces across sub-buckets | 4 | 4 | 3 |  |
| 164 | queued | Single-effect work | Rest of: Other static modes: 3 small new feature pieces | 4 | 3 | 3 |  |
| 276 | queued | Card-valued references | Card-valued references: smaller keys (part 1 of 3) (part 3 of 5) | 4 | 5 | 3 | 275 |
| 277 | queued | Card-valued references | Card-valued references: smaller keys (part 1 of 3) (part 4 of 5) | 4 | 6 | 3 | 276, 275 |
| 298 | queued | Amount and count reader | Amount and count reader: smaller keys (part 3 of 3) (part 3 of 4) | 6 | 11 | 3 | 297 |
| 302 | queued | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) (part 3 of 5) | 6 | 6 | 3 | 301, 122 |
| 306 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 2 of 2) (part 2 of 4) | 6 | 19 | 3 | 305 |
| 325 | queued | Amount and count reader | Amount and count reader: count forms (part 3 of 3) (part 4 of 5) | 5 | 5 | 3 | 324, 323 |
| 348 | queued | Condition gates | Condition gates: smaller keys (part 2 of 4) | 3 | 4 | 3 |  |
| 363 | queued | Acting-player reader | Acting-player reader: RepeatPlayers (part 1 of 4) | 6 | 7 | 3 | 064, 361 |
| 371 | queued | Acting-player reader | Acting-player reader: smaller keys (part 2 of 3) | 4 | 6 | 3 | 370 |
| 383 | queued | Single-effect work | Static abilities: small single-effect pieces 3 of 4 (Restrictions (cannot / must)) (part 2 of 2) | 4 | 5 | 3 |  |
| 385 | queued | Condition gates | Condition gates: branches (part 2 of 2) | 6 | 10 | 3 | 384 |
| 400 | queued | Acting-player reader | Acting-player reader: ControlledBy / OwnedBy (part 1 of 2) | 5 | 5 | 3 | 064 |
| 401 | queued | Acting-player reader | Acting-player reader: ControlledBy / OwnedBy (part 2 of 2) | 6 | 7 | 3 | 400 |
| 411 | queued | Regrouped leftovers | Re-bucketed leftovers: attach and transform replacements | 6 | 6 | 3 |  |
| 427 | queued | Regrouped leftovers | Re-bucketed leftovers: granted statics and odd static forms | 4 | 6 | 3 |  |
| 442 | queued | Regrouped leftovers | Re-bucketed leftovers: single effect options | 7 | 23 | 3 |  |
| 115 | queued | Single-effect work | Effect options: small single-effect pieces 5 of 5 (counter, SetState, cda) | 7 | 13 | 2 |  |
| 171 | queued | Shared keys | Key `AllValid` (param) across 2 effects | 2 | 7 | 2 |  |
| 209 | queued | Follow-up slices | Still-manual follow-up: triggered attackers, blockers and attacked players | 5 | 3 | 2 |  |
| 233 | queued | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: ReduceCost (part 4 of 4) | 5 | 6 | 2 | 232 |
| 244 | queued | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) (part 4 of 5) | 5 | 16 | 2 | 243, 242 |
| 249 | queued | Trigger parameters | Trigger parameters: smaller keys (part 1 of 2) (part 4 of 5) | 5 | 4 | 2 |  |
| 264 | queued | For-each loop bodies | For-each loop bodies: amounts (.expr) (part 3 of 5) | 4 | 6 | 2 | 263 |
| 265 | queued | For-each loop bodies | For-each loop bodies: amounts (.expr) (part 4 of 5) | 5 | 8 | 2 | 264 |
| 266 | queued | For-each loop bodies | For-each loop bodies: amounts (.expr) (part 5 of 5) | 6 | 7 | 2 | 265 |
| 278 | queued | Card-valued references | Card-valued references: smaller keys (part 1 of 3) (part 5 of 5) | 6 | 7 | 2 | 277, 276 |
| 287 | queued | Card-valued references | Card-valued references: smaller keys (part 2 of 3) (part 5 of 5) | 5 | 6 | 2 | 278 |
| 299 | queued | Amount and count reader | Amount and count reader: smaller keys (part 3 of 3) (part 4 of 4) | 6 | 7 | 2 | 298, 297 |
| 303 | queued | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) (part 4 of 5) | 6 | 7 | 2 | 302, 301 |
| 304 | queued | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) (part 5 of 5) | 5 | 6 | 2 | 303, 302 |
| 307 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 2 of 2) (part 3 of 4) | 5 | 6 | 2 | 306 |
| 321 | queued | Cost parts | Cost parts: unless cost (part 5 of 5) | 5 | 5 | 2 | 320 |
| 326 | queued | Amount and count reader | Amount and count reader: count forms (part 3 of 3) (part 5 of 5) | 6 | 6 | 2 | 325 |
| 337 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 3 of 3) (part 3 of 4) | 5 | 7 | 2 | 336 |
| 343 | queued | Card-valued references | Card-valued references: smaller keys (part 3 of 3) (part 2 of 5) | 3 | 3 | 2 | 342 |
| 345 | queued | Card-valued references | Card-valued references: smaller keys (part 3 of 3) (part 4 of 5) | 5 | 7 | 2 | 344 |
| 346 | queued | Card-valued references | Card-valued references: smaller keys (part 3 of 3) (part 5 of 5) | 6 | 5 | 2 | 345, 343 |
| 350 | queued | Condition gates | Condition gates: smaller keys (part 4 of 4) | 1 | 2 | 2 | 349, 326 |
| 358 | queued | Continuous static keys | Continuous static keys: keys (part 3 of 3) (part 3 of 4) | 5 | 4 | 2 | 357 |
| 364 | queued | Acting-player reader | Acting-player reader: RepeatPlayers (part 2 of 4) | 6 | 4 | 2 | 363 |
| 368 | queued | Card-valued references | Card-valued references: ChooseCard forms (part 2 of 3) | 6 | 16 | 2 |  |
| 374 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: RememberObjects (part 2 of 2) (part 2 of 4) | 4 | 4 | 2 | 200 |
| 390 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: ImprintCards (part 1 of 2) | 5 | 5 | 2 | 360 |
| 443 | queued | Regrouped leftovers | Re-bucketed leftovers: trigger flags | 3 | 3 | 2 |  |
| 147 | PR open | Shared keys | Key `TriggerZones` (trigger-zone) across 5 effects | 5 | 4 | 1 |  |
| 157 | queued | Single-effect work | Rest of: persist chosen player on permanent | 4 | 5 | 1 |  |
| 160 | queued | Single-effect work | Rest of: Effect keys unread: EffectOwner, Unique, AffectedZone, OneOff, AddSVar, sVars, CounterNum, CounterType | 5 | 5 | 1 |  |
| 167 | queued | Card-valued references | Card-valued references: ChooseFromDefined | 1 | 6 | 1 |  |
| 175 | queued | Single-effect work | Player-level notes: Bookkeeping NoteCards / NoteCardsFor / ClearNotedCardsFor and Player.NotedFor&lt;name&gt; selector | 3 | 13 | 1 |  |
| 179 | queued | Cost parts | Cost parts: smaller keys | 1 | 1 | 1 |  |
| 180 | queued | Shared keys | Key `TopCardOfLibraryIs` (param) across 1 effects | 1 | 3 | 1 |  |
| 245 | queued | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) (part 5 of 5) | 5 | 4 | 1 | 244, 243 |
| 250 | queued | Trigger parameters | Trigger parameters: smaller keys (part 1 of 2) (part 5 of 5) | 5 | 6 | 1 | 249 |
| 294 | queued | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) (part 4 of 5) | 4 | 4 | 1 | 293 |
| 310 | queued | Continuous static keys | Continuous static keys: keys (part 2 of 3) (part 2 of 4) | 4 | 8 | 1 |  |
| 316 | queued | Continuous static keys | Continuous static keys: keys (part 1 of 3) (part 4 of 4) | 5 | 9 | 1 |  |
| 344 | queued | Card-valued references | Card-valued references: smaller keys (part 3 of 3) (part 3 of 5) | 3 | 2 | 1 | 343 |
| 355 | running | For-each loop bodies | For-each loop bodies: smaller keys (part 1 of 2) (part 5 of 5) | 5 | 4 | 1 |  |
| 365 | queued | Acting-player reader | Acting-player reader: RepeatPlayers (part 3 of 4) | 6 | 13 | 1 | 364 |
| 369 | queued | Card-valued references | Card-valued references: ChooseCard forms (part 3 of 3) | 6 | 8 | 1 | 368 |
| 378 | queued | Amount and count reader | Amount and count reader: Announce (part 2 of 2) | 6 | 6 | 1 | 377 |
| 394 | queued | Shared target keys | Shared target keys: smaller keys (part 1 of 2) (part 3 of 3) | 4 | 9 | 1 | 366 |
| 134 | queued | Single-effect work | Rest of: Misfiled or unplaced rules in Other predicates | 3 | 3 | 0 |  |
| 148 | queued | Single-effect work | Rest of: Misfiled or unplaced rules in Ability granted by another card | 5 | 5 | 0 |  |
| 149 | queued | Single-effect work | Choose the copy source from a pool (ValidSupportedCopy) or a source line with no Defined/target/Choices | 3 | 5 | 0 |  |
| 169 | queued | Shared keys | Key `RepeatTargeted` (param) across 1 effects + Shared target keys: TgtPrompt (merged t8-170) | 2 | 8 | 0 |  |
| 172 | queued | Shared keys | Key `ChangeController` (param) across 1 effects | 1 | 3 | 0 |  |
| 176 | queued | Single-effect work | Continuous color or keyword change with an unreadable value | 2 | 1 | 0 |  |
| 200 | queued | Follow-up slices | Still-manual follow-up: statics: counts, cast bans, command zone | 4 | 8 | 0 |  |
| 212 | queued | Follow-up slices | Still-manual follow-up: random and secret choices | 6 | 14 | 0 |  |
| 295 | queued | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) (part 5 of 5) | 5 | 5 | 0 | 294 |
| 308 | queued | Zone words on statics and effects | Zone words on statics and effects: zone words (part 2 of 2) (part 4 of 4) | 5 | 9 | 0 | 307, 305 |
| 312 | PR open | Continuous static keys | Continuous static keys: keys (part 2 of 3) (part 4 of 4) | 5 | 11 | 0 |  |
| 366 | queued | Acting-player reader | Acting-player reader: RepeatPlayers (part 4 of 4) | 5 | 6 | 0 | 365 |
| 391 | queued | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: ImprintCards (part 2 of 2) | 6 | 10 | 0 | 390 |
| 446 | queued | Regrouped leftovers | Re-bucketed leftovers: guards after a choice or counter removal | 4 | 6 | 0 | 385 |

## Mechanisms: the shared change

### Replacement bodies

All replacement:&lt;Event>.&lt;SVar> tags are one label over per-event body allowlists in ReplacementSpec::bodySupported (replacement_spec.cpp:3931). Make the allowlist an event-keyed table, relabel the refusal by the first body API that fails, and widen the existing chain readers (parseRunChain :269, parseDamageChain :3038, drawChainLinkOk :2994) instead of adding one reader per SVar name.

### Acting-player reader

Player-valued keys (Defined, ValidTgts, Chooser, Controller, DefinedPlayer, RepeatPlayers, EffectOwner, payer, ...) are parsed by hand per effect while PlayerSpec (about 30 forms) and the server's defined_choosers.h (chooserFor, definedChoosers, planForChoosers) already exist. Route the key through PlayerSpec for every effect that refuses it; add a missing player form to PlayerSpec once, not per effect.

### For-each loop bodies

Every repeat:&lt;api>.&lt;key> tag is emitted by one function in repeat_each.cpp (lines 700-795). Widen that one body check: per-iteration selectors, the amount planner behind the .expr tags (use takesCountAmount() instead of the local two-entry amountKey), and Remembered inside the loop.

### Amount and count reader

Amount-valued keys and count:/expr: tags all go through CountExpr. Add the missing form to CountExpr::parseAmount once and let every amount key (takesCountAmount) and every SVar comparison pick it up, instead of fixing one effect's amount at a time.

### Spell and ability property selector

ReduceCost, RaiseCost, CastWithFlash, CantBeActivated, CantBeCast, MayPlay and AlternativeCost each refuse spell-property filters separately (cost_modifier.cpp:203 refuses every ValidSpell except plain Spell; cast_restriction.cpp:217-232; play_permission_static.cpp:204/379). Build one selector for Spell.&lt;prop> / Activated.&lt;prop> terms evaluated on the spell or ability being cast, and call it from all of them.

### Cast and cost statics: remaining forms

What is left on the cast/cost statics after the shared spell selector: amount forms, conditions, zones and one-off params, grouped by static mode.

### Trigger event objects (scope table)

Triggered* words are answered from the triggerScopeFor table (script_support.cpp about 740-920). Add the missing trigger modes and LKI-copy forms to that table once; every effect reading TriggeredCard/TriggeredPlayer/TriggeredObject then gets them.

### Effect memory: Remembered and Imprinted

Remember/Imprint/Forget forms and the 'Remembered without producer' gate share one helper set (memory_spec, effect_static.cpp:911/936). Credit the missing producers (RepeatEach, Vote, TwoPiles, ...) and add the missing value forms once.

### Shared target keys

Target-shaping keys (Radiance, TargetsWithDefinedController, ThisDefinedAndTgts, TargetMin/Max, TgtZone, WithTotalCMC, ...) are gated by sharedTargetKeySupported (script_support.cpp:604). Teach the shared gate and the target planner the key once for all effects.

### Selector terms: X binding, combat groups, shares-with references

Selector terms refused by narrow allowlists: bindsX is true for three keys only and combatGroups lists five APIs (script_support.cpp:2469-2494); sharesXWith accepts a fixed set of reference words (valid_selector.cpp:897-932). Widen the allowlist or reference set once.

### Trigger parameters

Trigger-level keys refused per mode: Static$ True, the game-long per-trigger counter (GameActivationLimit, OneOff, BoonAmount), eventparams::playerFilter for ValidPlayer (triggers/event_params.h), ValidCause, OptionalDecider. Each is one shared reader that modes opt into.

### Zone-move options

ChangeZone-family options (face-down fields, Shuffle, StaticEffect, WithCountersType, AtEOT, Attacking, GainControl, ChangeType, zone words) live in ZoneMoveSpec but are allowed per variant (zone_move_spec.cpp:248-302, zone.cpp:255/279). Carry the field through every variant (ChangeZoneAll, Dig, SetState) once.

### Zone words on statics and effects

zone:&lt;X> tags: a static or effect names a zone its reader does not list. Use one shared zone-word helper.

### Card-valued references

Card-valued keys (DefinedCards, DamageSource, AttachedTo, ChooseFromDefined, CloneTarget, Choices and the remaining defined: words) should all read through DefinedSpec. Choices$ desugars to ChooseCard followed by Defined$ ChosenCard. Add the missing reference word once.

### Condition gates

Condition*/IsPresent keys and the condition:after-&lt;api> tags go through the link-condition gate (link_condition.h:324 playerFormReadable, static_condition.cpp:315-349). Hook the gate up registry-wide instead of per effect and add the missing forms once.

### Cost parts

unless:cost, trigger-cost and mana-cost tags all come from the payable-part reader (unless_spec.cpp payablePart; isDefinedPayer :411-420). Each new cost kind added there unblocks all three.

### Continuous static keys

static-param:Continuous.&lt;Key> is one catch-all label (continuous.cpp:588-590) for keys the continuous-static reader does not take.

### Keyword forms

Keyword grants refused by form; keyword_grant.cpp:247 vetoes every Protection quality containing Player/Emblem/Chosen/Remembered.

## Parked long tail

Counted on 21 Dec: 302 rules with no slice, because the engine never reads the key and at most three scripts use it.

| Family | Rules | Examples |
|---|---|---|
| param | 146 | `param:Pump.DefinedLandwalk`, `param:ChangeZone.SameNameAsEach`, `param:ChangeZone.SameNameAsEach`, `param:ChangeZone.SameNameAsEach` |
| selector | 72 | `selector:DirectlyAbove`, `valid:CanBeSacrificedBy`, `valid:HasDevoured`, `valid:OppProtect` |
| static | 34 | `static:keyword`, `static:keyword:keyword:Prevent all combat damage that would be dealt by CARDNAME.`, `static:keyword:keyword:Prevent all damage that would be dealt by CARDNAME.`, `static:keyword:keyword:Protection from everything` |
| api | 13 | `api:FlipOntoBattlefield`, `api:GameDrawn`, `api:MultiplePiles`, `api:RemoveFromGame` |
| trigger | 10 | `trigger:ExcessDamageAll`, `trigger:BecomesPlotted`, `trigger:PayEcho`, `trigger:SeekAll` |
| duration | 7 | `duration:UntilAnimatedFaceup`, `duration:UntilHostLeavesPlayOrEndOfCombat`, `duration:UntilStateBasedActionChecked`, `duration:UntilTargetedUntaps` |
| token-param | 5 | `token-param:Token.AddTriggersFrom`, `token-param:Token.AtEOTCondition`, `token-param:Token.TokenRemembered`, `token-param:Token.TokenColors` |
| shape | 3 | `shape:noTarget`, `shape:targetAndDefined`, `shape:exchangeTargetCount` |
| granted-grant | 2 | `granted:grant:Mana.rider`, `granted:grant:Mana.condition` |
| type | 2 | `type:ChosenType2`, `type:AllNonBasicLandType` |
| dig | 1 | `dig:destination` |
| trigger-mana | 1 | `trigger-mana:unread` |
| granted-selector | 1 | `granted:selector:Communicator` |
| granted-valid | 1 | `granted:valid:NotDefinedOriginalHost` |
| choosenumber | 1 | `choosenumber:unused` |
| copy | 1 | `copy:exceptions` |
| choosedirection | 1 | `choosedirection:unused` |
| gift | 1 | `gift:condition` |


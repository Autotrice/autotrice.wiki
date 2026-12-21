# Mechanism Slices

> **Updated 2026-12-21** against the coverage dump at `ca386d719` (**89.8%** full). This page replaces the per-effect slice lists for engine work: the remaining rules are cut by shared mechanism first and by effect second.

## Why the list was re-cut

The earlier list cut the remaining work by reason tag, which gave 605 slices. Checking them showed that many tags are labels over the same reader: `replacement:<Event>.<SVar>` names a script variable, not a feature, and keys such as `Defined`, `ValidTgts` or an amount expression are refused by many effects for the same missing form. Fixing those one effect at a time repeats the same change and leaves leftovers. A mechanism slice widens one shared reader for every effect that refuses the key.

## Where it stands

- **2,629 rule/value units** block **2,891 card faces**. The re-cut covers them in **180 slices**.
- **117 slices (1,861 rules)** are shared mechanisms or shared keys. The rest is single-effect work, pooled by system where the pieces are small.
- **302 rules are parked** with no slice: keys the engine never reads and at most three scripts use. They are the only blocker for 241 faces.
- Doing every slice unblocks **2,572 faces**.
- **All 180 slices are in the overnight queue** as `train-t8-NNN-*`, where `NNN` is the slice number below.
- The first slice of each mechanism puts the shared reader or table in place; later slices of that mechanism depend on it (the *After* column).

## How to read the confidence column

Most mechanism slices are marked low or medium. The descriptions come from reading the parser, not from a build, and the server side was mostly not checked. Each queued spec tells the worker to open two example scripts per key and confirm the gap before writing code, and to list anything it could not finish under Still manual in the PR.

## How leftovers are kept inside their mechanism

- **Measured, not claimed.** Before opening its PR a worker runs a leftover check that builds the coverage dump on the branch and compares it with the slice's rule list. The check never fails the slice; it prints the `## Next` and `## Still manual` text for the PR.
- **Carried forward.** A listed rule that is still raised is carried to the next unstarted slice of the same mechanism, which picks it up as extra scope. A rule carried twice, or one with no later slice, goes to Still manual with what is missing. Single-effect slices have no shared reader to carry to, so their leftovers go to Still manual directly.
- **Existing Still-Manual rows.** 331 open rows are attached to the slices whose rules they were matched to, as optional scope: a worker closes a row only if the change it is making anyway covers it.
- The dump only sees parser refusals. A form the parser accepts but the server runs wrongly is not caught by this check.

Slices started under the old cut: PRs `#2358` and `#2359` were closed unmerged and their rules folded in here (branches kept). Old slice 25 (effect object) was left to finish as it was.

## By mechanism

| Mechanism | Slices | Rules | Faces touched | Faces with no other blocker | Old slices it draws from |
|---|---|---|---|---|---|
| Single-effect work | 63 | 463 | 635 | 435 | 202 |
| Acting-player reader | 11 | 195 | 188 | 117 | 66 |
| Card-valued references | 11 | 192 | 192 | 131 | 72 |
| Amount and count reader | 9 | 190 | 246 | 197 | 56 |
| Replacement bodies | 8 | 175 | 265 | 231 | 36 |
| Effect memory: Remembered and Imprinted | 6 | 119 | 151 | 102 | 26 |
| Trigger parameters | 6 | 114 | 157 | 117 | 28 |
| Selector terms: X binding, combat groups, shares-with references | 3 | 100 | 140 | 107 | 26 |
| Shared keys | 19 | 98 | 85 | 43 | 47 |
| Condition gates | 5 | 97 | 126 | 91 | 32 |
| For-each loop bodies | 5 | 94 | 113 | 85 | 12 |
| Zone-move options | 8 | 88 | 113 | 86 | 46 |
| Shared target keys | 7 | 80 | 101 | 74 | 35 |
| Cast and cost statics: remaining forms | 5 | 65 | 90 | 71 | 29 |
| Continuous static keys | 3 | 60 | 79 | 38 | 21 |
| Cost parts | 4 | 56 | 67 | 54 | 16 |
| Zone words on statics and effects | 2 | 44 | 97 | 74 | 20 |
| Trigger event objects (scope table) | 2 | 42 | 47 | 37 | 15 |
| Spell and ability property selector | 1 | 33 | 41 | 35 | 18 |
| Keyword forms | 2 | 19 | 21 | 18 | 9 |
| Parked long tail | - | 302 | 319 | 241 | - |

## Slices in payoff order

| # | Queued | Mechanism | Slice | Rules | Faces | Alone | Unblocked here | Running | Conf | After | Old slices |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `t8-001` | Zone words on statics and effects | Zone words on statics and effects: zone words (part 1 of 2) | 22 | 65 | 53 | 53 | 65 | low |  | 29, 40, 41, 43, 44, 49, 83, 91 +5 |
| 2 | `t8-002` | Condition gates | Condition gates: after-&lt;api> links | 37 | 71 | 51 | 51 | 116 | low |  | 21, 35, 51, 91, 104, 149, 291, 396 +3 |
| 3 | `t8-003` | Replacement bodies | Replacement bodies: Moved | 39 | 65 | 50 | 50 | 166 | low |  | 4, 10, 123, 151, 155, 234 |
| 4 | `t8-004` | Amount and count reader | Amount and count reader: count forms (part 1 of 3) | 26 | 50 | 44 | 44 | 210 | low |  | 6, 8, 14, 33, 53 |
| 5 | `t8-005` | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: X and named-value stat tests | 28 | 54 | 39 | 39 | 249 | low |  | 5, 63, 205 |
| 6 | `t8-006` | Replacement bodies | Replacement bodies: smaller keys (part 3 of 3) | 19 | 40 | 33 | 38 | 287 | low | 3 | 33, 71, 79, 111, 115, 270, 464, 512 |
| 7 | `t8-007` | Replacement bodies | Replacement bodies: DamageDone (part 1 of 2) | 23 | 42 | 38 | 39 | 326 | low | 3 | 17, 56, 59, 106 |
| 8 | `t8-008` | Zone-move options | Zone-move options: smaller keys (part 1 of 2) | 19 | 39 | 35 | 35 | 361 | low |  | 27, 67, 96, 220, 242, 263, 335, 502 +3 |
| 9 | `t8-009` | Trigger parameters | Trigger parameters: player filters and deciders | 22 | 46 | 29 | 30 | 391 | low |  | 16, 50, 71, 85, 173, 198 |
| 10 | `t8-010` | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: ReduceCost | 22 | 38 | 27 | 36 | 427 | medium |  | 37, 119, 132, 176, 213, 341, 362, 369 +3 |
| 11 | `t8-011` | For-each loop bodies | For-each loop bodies: smaller keys (part 2 of 2) | 24 | 43 | 28 | 31 | 458 | low |  | 9, 30, 52, 65, 110, 116, 135, 179 |
| 12 | `t8-012` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 2 of 3) | 23 | 40 | 24 | 32 | 490 | medium |  | 102, 104, 143, 199, 237 |
| 13 | `t8-013` | Replacement bodies | Replacement bodies: DamageDone (part 2 of 2) | 23 | 35 | 34 | 34 | 524 | low | 3 | 106, 111, 128, 155, 262 |
| 14 | `t8-014` | Zone-move options | Zone-move options: smaller keys (part 2 of 2) | 19 | 34 | 21 | 30 | 554 | low | 8 | 27, 94, 96, 125, 152, 209, 222, 261 +8 |
| 15 | `t8-015` | Single-effect work | Card and player filters: small single-effect pieces 2 of 2 (Other predicates, Player filters, History this tur | 12 | 28 | 27 | 27 | 581 | low |  | 2, 77, 161, 168, 196, 312, 441, 502 |
| 16 | `t8-016` | Single-effect work | Static abilities: small single-effect pieces 2 of 4 (Other static modes, Restrictions (cannot / must), Permiss | 12 | 29 | 26 | 26 | 607 | low |  | 75, 249, 269, 370, 392, 404, 461, 523 +2 |
| 17 | `t8-017` | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: shares-with references | 40 | 47 | 39 | 39 | 646 | medium | 5 | 8, 33, 45, 74, 86, 147, 150, 168 +9 |
| 18 | `t8-018` | Amount and count reader | Amount and count reader: smaller keys (part 2 of 3) | 28 | 38 | 33 | 33 | 679 | low | 4 | 3, 26, 71, 80, 139, 241, 280, 334 +6 |
| 19 | `t8-019` | Trigger parameters | Trigger parameters: smaller keys (part 1 of 2) | 28 | 38 | 32 | 32 | 711 | high | 9 | 71, 117, 131, 171, 206, 257, 273, 339 +4 |
| 20 | `t8-020` | Spell and ability property selector | Spell and ability property selector: selector | 33 | 41 | 35 | 35 | 746 | low |  | 20, 71, 119, 176, 191, 249, 254, 260 +10 |
| 21 | `t8-021` | Amount and count reader | Amount and count reader: count forms (part 2 of 3) | 26 | 34 | 33 | 33 | 779 | low | 4 | 53, 54, 71, 78, 124, 162, 169, 188 +1 |
| 22 | `t8-022` | For-each loop bodies | For-each loop bodies: amounts (.expr) | 28 | 38 | 28 | 31 | 810 | low | 11 | 12, 108, 386 |
| 23 | `t8-023` | Shared target keys | Shared target keys: targets | 10 | 26 | 22 | 22 | 832 | low |  | 13, 126, 158, 265, 287, 403 |
| 24 | `t8-024` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 1 of 3) | 23 | 35 | 26 | 27 | 859 | medium | 12 | 24, 33, 55, 65, 66, 89 |
| 25 | `t8-025` | Selector terms: X binding, combat groups, shares-with references | Selector terms: X binding, combat groups, shares-with references: combat-state terms | 32 | 39 | 29 | 29 | 888 | medium | 5 | 1, 8, 46, 181, 188, 346, 372, 397 |
| 26 | `t8-026` | Trigger parameters | Trigger parameters: Static | 17 | 32 | 12 | 20 | 908 | low | 9 | 7, 186 |
| 27 | `t8-027` | Single-effect work | New mechanics: small single-effect pieces (ManaReflected, ControlPlayer, Foretell) | 10 | 24 | 20 | 20 | 928 | low |  | 291, 296, 306, 408, 416, 417, 491, 492 +1 |
| 28 | `t8-028` | Card-valued references | Card-valued references: smaller keys (part 1 of 3) | 28 | 37 | 26 | 27 | 955 | low |  | 15, 39, 78, 89, 145, 181, 223, 239 +10 |
| 29 | `t8-029` | Single-effect work | Player choices: small single-effect pieces 1 of 2 (Choose- forms, Random picks, Choose-source forms) | 11 | 30 | 10 | 15 | 970 | low |  | 154, 159, 208, 211, 335, 545, 590 |
| 30 | `t8-030` | Single-effect work | Static abilities: small single-effect pieces 1 of 4 (Continuous: other, Other static modes, Cost changes (Mana | 12 | 34 | 11 | 11 | 981 | medium |  | 142, 298, 370, 460, 482, 528, 556 |
| 31 | `t8-031` | Single-effect work | Effect memory: small single-effect pieces 2 of 2 (Write: record for later, Read: Remembered, Read: objects use | 10 | 34 | 4 | 23 | 1004 | low |  | 15, 55, 58, 143, 180, 188 |
| 32 | `t8-032` | Single-effect work | Trigger matching: small single-effect pieces (Trigger event not supported: NewGame, Trigger event not supporte | 11 | 24 | 20 | 20 | 1024 | low |  | 248, 279, 339, 357, 388, 445, 484, 506 +1 |
| 33 | `t8-033` | Card-valued references | Card-valued references: smaller keys (part 2 of 3) | 28 | 40 | 21 | 21 | 1045 | low | 28 | 15, 18, 32, 39, 71, 145, 181, 247 +7 |
| 34 | `t8-034` | Shared target keys | Shared target keys: smaller keys (part 2 of 2) | 19 | 28 | 19 | 25 | 1070 | low | 23 | 18, 60, 61, 100, 118, 240, 247, 253 +4 |
| 35 | `t8-035` | Amount and count reader | Amount and count reader: smaller keys (part 1 of 3) | 28 | 36 | 25 | 26 | 1096 | low | 4 | 3, 22, 26, 95, 136, 170, 334, 336 +4 |
| 36 | `t8-036` | Amount and count reader | Amount and count reader: smaller keys (part 3 of 3) | 28 | 39 | 20 | 23 | 1119 | low | 4 | 3, 26, 124, 139, 190, 199, 261, 334 +7 |
| 37 | `t8-037` | Trigger parameters | Trigger parameters: smaller keys (part 2 of 2) | 28 | 32 | 28 | 28 | 1147 | medium | 9 | 11, 131, 257, 310, 339, 364, 388, 402 +5 |
| 38 | `t8-038` | Cost parts | Cost parts: trigger-cost | 20 | 25 | 22 | 25 | 1172 | low |  | 71, 219, 300, 305, 366, 387, 444, 563 |
| 39 | `t8-039` | Zone words on statics and effects | Zone words on statics and effects: zone words (part 2 of 2) | 22 | 32 | 21 | 22 | 1194 | low | 1 | 225, 233, 243, 259, 289, 381, 389, 460 |
| 40 | `t8-040` | Replacement bodies | Replacement bodies: smaller keys (part 2 of 3) | 20 | 26 | 22 | 23 | 1217 | low | 3 | 71, 234, 274, 278, 299, 380, 448, 463 |
| 41 | `t8-041` | Replacement bodies | Replacement bodies: smaller keys (part 1 of 3) | 20 | 25 | 23 | 23 | 1240 | low | 3 | 234, 274, 277, 353, 380, 456, 463, 537 |
| 42 | `t8-042` | Continuous static keys | Continuous static keys: keys (part 2 of 3) | 20 | 37 | 8 | 12 | 1252 | low |  | 70, 76, 155, 183, 201, 226, 229, 276 +3 |
| 43 | `t8-043` | Continuous static keys | Continuous static keys: keys (part 1 of 3) | 20 | 33 | 13 | 27 | 1279 | low | 42 | 23, 31, 69 |
| 44 | `t8-044` | Cost parts | Cost parts: unless cost | 25 | 31 | 21 | 26 | 1305 | low | 38 | 71, 175, 219, 305, 366, 387, 395, 449 +3 |
| 45 | `t8-045` | Amount and count reader | Amount and count reader: count forms (part 3 of 3) | 26 | 28 | 21 | 25 | 1330 | low | 4 | 200, 202, 301, 313, 363, 400, 474, 478 +3 |
| 46 | `t8-046` | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: MayPlay | 13 | 21 | 19 | 20 | 1350 | low | 10 | 20, 127, 207, 343 |
| 47 | `t8-047` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: RememberObjects (part 1 of 2) | 21 | 24 | 17 | 23 | 1373 | medium | 12 | 62, 167, 193 |
| 48 | `t8-048` | Single-effect work | Effect options: small single-effect pieces 3 of 5 (Pump, Play, Phases) | 11 | 22 | 14 | 17 | 1390 | low |  | 271, 275, 375, 428, 436, 439, 501, 558 +1 |
| 49 | `t8-049` | Trigger event objects (scope table) | Trigger event objects (scope table): smaller keys (part 2 of 2) | 21 | 25 | 20 | 22 | 1412 | low |  | 8, 71, 141, 156, 204, 227, 301, 384 +4 |
| 50 | `t8-050` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: producer and value forms (part 3 of 3) | 21 | 26 | 17 | 21 | 1433 | medium | 12 | 293, 333, 374, 377, 423, 450, 476, 585 |
| 51 | `t8-051` | Replacement bodies | Replacement bodies: Draw | 25 | 26 | 23 | 24 | 1457 | low | 3 | 155, 187, 274, 352, 407, 462, 472 |
| 52 | `t8-052` | Card-valued references | Card-valued references: smaller keys (part 3 of 3) | 27 | 28 | 22 | 24 | 1481 | low | 28 | 18, 32, 39, 46, 91, 145, 223, 247 +6 |
| 53 | `t8-053` | Condition gates | Condition gates: smaller keys | 27 | 26 | 22 | 26 | 1507 | low | 2 | 71, 114, 136, 148, 165, 180, 261, 272 +6 |
| 54 | `t8-054` | Single-effect work | Granted abilities: small single-effect pieces 1 of 2 (Ability granted by another card) | 8 | 18 | 15 | 17 | 1524 | low |  | 73, 91, 174, 324, 362 |
| 55 | `t8-055` | For-each loop bodies | For-each loop bodies: smaller keys (part 1 of 2) | 25 | 27 | 15 | 21 | 1545 | low | 11 | 9, 65, 107, 110, 135, 179 |
| 56 | `t8-056` | Single-effect work | Zone moves: small single-effect pieces (Option on a move: AttachedToPlayer, Option on a move: WithCounters, Op | 12 | 24 | 15 | 15 | 1560 | low |  | 64, 235, 236, 243, 381, 406, 443, 457 +2 |
| 57 | `t8-057` | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: AlternativeCost | 12 | 18 | 17 | 18 | 1578 | low | 10 | 71, 330, 344, 421, 431, 469, 554 |
| 58 | `t8-058` | Single-effect work | Targeting: small single-effect pieces (Target shape on this effect, Read: target of an earlier step) | 7 | 16 | 9 | 16 | 1594 | low |  | 13, 18, 46, 47, 166 |
| 59 | `t8-059` | Trigger event objects (scope table) | Trigger event objects (scope table): smaller keys (part 1 of 2) | 21 | 22 | 17 | 21 | 1615 | low | 49 | 8, 82, 138, 227, 327, 384 |
| 60 | `t8-060` | Single-effect work | Effect options: small single-effect pieces 4 of 5 (RepeatEach, PutCounter, Regenerate) | 11 | 18 | 15 | 16 | 1631 | low |  | 122, 275, 323, 359, 424, 435, 479, 511 |
| 61 | `t8-061` | Continuous static keys | Continuous static keys: keys (part 3 of 3) | 20 | 23 | 17 | 18 | 1649 | low | 42 | 421, 442, 459, 466, 524, 525, 558 |
| 62 | `t8-062` | Single-effect work | Player choices: small single-effect pieces 2 of 2 (Who chooses / optional steps, Random picks) | 10 | 25 | 7 | 7 | 1656 | low |  | 267, 329, 335, 379, 413, 493, 567, 590 |
| 63 | `t8-063` | Single-effect work | Step sequencing: small single-effect pieces (Delayed triggers, Repeat set-up, Ability granted by another card) | 6 | 15 | 7 | 15 | 1671 | low |  | 68, 167, 170, 412, 454 |
| 64 | `t8-064` | Acting-player reader | Acting-player reader: controller and owner words | 23 | 24 | 14 | 17 | 1688 | medium |  | 32, 71, 129, 169, 177, 180, 247, 282 +5 |
| 65 | `t8-065` | Acting-player reader | Acting-player reader: Controller | 14 | 17 | 16 | 17 | 1705 | low | 64 | 71, 87, 140, 172, 181, 203, 227, 326 +1 |
| 66 | `t8-066` | Single-effect work | Card and player filters: small single-effect pieces 1 of 2 (Filter passed to an effect, Combat relationships,  | 12 | 16 | 10 | 16 | 1721 | low |  | 161, 168, 230, 246, 393, 422, 572 |
| 67 | `t8-067` | Acting-player reader | Acting-player reader: ValidTgts | 36 | 29 | 19 | 21 | 1742 | low | 64 | 60, 101, 105, 265, 287, 316, 319, 514 +1 |
| 68 | `t8-068` | Acting-player reader | Acting-player reader: RepeatPlayers | 23 | 21 | 13 | 17 | 1759 | medium | 64 | 8, 47, 48, 129, 181, 210, 405, 426 +1 |
| 69 | `t8-069` | Card-valued references | Card-valued references: ChooseCard forms | 17 | 21 | 11 | 13 | 1772 | medium | 28 | 159, 221, 283, 321, 322, 383, 425, 546 |
| 70 | `t8-070` | Single-effect work | Rest of: Let targeting, Valid params and trigger sources read the combat-reference props the matcher already a | 6 | 13 | 6 | 13 | 1785 | medium |  | 1 |
| 71 | `t8-071` | Single-effect work | Resume the rest of the chain after a prompt that follows another effect (Discard or Sacrifice pick whose optio | 6 | 13 | 10 | 13 | 1798 | medium |  | 92 |
| 72 | `t8-072` | Acting-player reader | Acting-player reader: smaller keys | 20 | 22 | 13 | 15 | 1813 | low | 64 | 28, 47, 71, 90, 114, 173, 180, 241 +5 |
| 73 | `t8-073` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: RememberObjects (part 2 of 2) | 20 | 19 | 10 | 16 | 1829 | medium | 12 | 193, 199, 237, 258, 293, 320, 423, 450 +1 |
| 74 | `t8-074` | Amount and count reader | Amount and count reader: Announce | 14 | 16 | 12 | 15 | 1844 | medium | 4 | 133, 437 |
| 75 | `t8-075` | Card-valued references | Card-valued references: DamageSource | 16 | 16 | 16 | 16 | 1860 | low | 28 | 78, 82, 97, 129, 138, 140, 141, 240 +3 |
| 76 | `t8-076` | Trigger parameters | Trigger parameters: game-long counter | 13 | 15 | 14 | 15 | 1875 | medium | 9 | 231, 303, 498, 553 |
| 77 | `t8-077` | Acting-player reader | Acting-player reader: payer | 7 | 13 | 11 | 13 | 1888 | medium | 64 | 134, 394, 563 |
| 78 | `t8-078` | Single-effect work | Copies and tokens: small single-effect pieces 2 of 2 (Token options, Copy / clone options) | 8 | 13 | 13 | 13 | 1901 | low |  | 34, 316, 331, 368, 555 |
| 79 | `t8-079` | Card-valued references | Card-valued references: AttachedTo | 18 | 16 | 12 | 16 | 1917 | low | 28 | 8, 18, 65, 113, 140, 253, 331, 451 +2 |
| 80 | `t8-080` | Single-effect work | Static abilities: small single-effect pieces 4 of 4 (Restrictions (cannot / must)) | 10 | 14 | 13 | 13 | 1930 | low |  | 440, 458, 468, 519, 552, 556 |
| 81 | `t8-081` | Single-effect work | Static abilities: small single-effect pieces 3 of 4 (Restrictions (cannot / must)) | 12 | 15 | 13 | 13 | 1943 | low |  | 249, 260, 308, 340, 373, 409 |
| 82 | `t8-082` | Zone-move options | Zone-move options: WithCountersType | 9 | 13 | 2 | 13 | 1956 | low | 8 | 189, 467, 483 |
| 83 | `t8-083` | Single-effect work | Durations: small single-effect pieces (When the effect ends / end-of-turn cleanup) | 11 | 14 | 12 | 13 | 1969 | low |  | 36, 163, 197, 307, 490, 565 |
| 84 | `t8-084` | Acting-player reader | Acting-player reader: DefinedPlayer | 15 | 23 | 5 | 6 | 1975 | low | 64 | 28, 47, 57, 140, 180, 204, 351 |
| 85 | `t8-085` | Acting-player reader | Acting-player reader: Chooser | 19 | 23 | 3 | 21 | 1996 | medium | 64 | 28, 47, 141, 160, 180, 203, 224, 451 |
| 86 | `t8-086` | Condition gates | Condition gates: branches | 12 | 14 | 13 | 13 | 2009 | low | 2 | 81 |
| 87 | `t8-087` | Acting-player reader | Acting-player reader: Defined | 21 | 18 | 12 | 14 | 2023 | low | 64 | 8, 18, 28, 47, 78, 101, 140, 204 +5 |
| 88 | `t8-088` | Single-effect work | Effect options: small single-effect pieces 1 of 5 (Animate, ChangeTargets, AddOrRemoveCounter) | 11 | 13 | 11 | 12 | 2035 | low |  | 178, 255, 338, 360, 415, 480 |
| 89 | `t8-089` | Condition gates | Condition gates: ConditionDefined | 6 | 11 | 0 | 11 | 2046 | low | 2 | 15, 74, 165, 253 |
| 90 | `t8-090` | Shared target keys | Shared target keys: WithTotalCMC | 10 | 12 | 7 | 12 | 2058 | low | 23 | 281, 378 |
| 91 | `t8-091` | Zone-move options | Zone-move options: GainControl | 7 | 11 | 10 | 11 | 2069 | low | 8 | 18, 42, 65, 71, 224, 457 |
| 92 | `t8-092` | For-each loop bodies | For-each loop bodies: Defined | 11 | 12 | 9 | 12 | 2081 | low | 11 | 9, 107, 110 |
| 93 | `t8-093` | Effect memory: Remembered and Imprinted | Effect memory: Remembered and Imprinted: ImprintCards | 11 | 12 | 8 | 12 | 2093 | low | 12 | 91, 143, 199, 237, 333, 455 |
| 94 | `t8-094` | Single-effect work | Copies and tokens: small single-effect pieces 1 of 2 (Copy / clone options) | 8 | 11 | 10 | 11 | 2104 | low |  | 195, 250, 251, 288, 331 |
| 95 | `t8-095` | Shared target keys | Shared target keys: smaller keys (part 1 of 2) | 20 | 18 | 9 | 12 | 2116 | low | 23 | 8, 47, 60, 240, 261, 282, 284, 325 +7 |
| 96 | `t8-096` | Single-effect work | Amounts and counting: small single-effect pieces (Number parameter on an effect, Counts inside statics / repla | 7 | 17 | 2 | 4 | 2120 | low |  | 26, 137, 263, 315, 494, 503, 600 |
| 97 | `t8-097` | Keyword forms | Keyword forms: Protection | 11 | 12 | 10 | 11 | 2131 | medium |  | 291, 306, 446, 559, 560 |
| 98 | `t8-098` | Condition gates | Condition gates: Condition | 15 | 13 | 5 | 12 | 2143 | low | 2 | 223, 376, 401, 497 |
| 99 | `t8-099` | Shared target keys | Shared target keys: Radiance | 6 | 10 | 10 | 10 | 2153 | medium | 23 | 295, 544 |
| 100 | `t8-100` | Acting-player reader | Acting-player reader: ControlledBy / OwnedBy | 11 | 11 | 10 | 11 | 2164 | low | 64 | 46, 101, 169, 471, 591 |
| 101 | `t8-101` | Single-effect work | Trigger source filter on a spell's type or an ability's traits (Spell.Aura, Instant, numTargets, Backup, Activ | 5 | 10 | 8 | 8 | 2172 | medium |  | 121 |
| 102 | `t8-102` | Cost parts | Cost parts: mana-cost | 10 | 10 | 10 | 10 | 2182 | low | 38 | 216, 305, 449, 505, 516, 594 |
| 103 | `t8-103` | Zone-move options | Zone-move options: AtEOT | 6 | 9 | 9 | 9 | 2191 | low | 8 | 36 |
| 104 | `t8-104` | Card-valued references | Card-valued references: DefinedCards | 15 | 11 | 8 | 11 | 2202 | low | 28 | 74, 180, 275, 284, 327, 382, 405, 451 +1 |
| 105 | `t8-105` | Shared keys | Key `staticAbilities` (grants) across 7 effects | 7 | 11 | 7 | 7 | 2209 | medium |  | 72, 362 |
| 106 | `t8-106` | Single-effect work | Effect that carries its own activated Abilities | 7 | 9 | 0 | 9 | 2218 | low |  | 314 |
| 107 | `t8-107` | Card-valued references | Card-valued references: Choices | 19 | 14 | 7 | 10 | 2228 | low | 28 | 46, 71, 101, 140, 244, 485, 595 |
| 108 | `t8-108` | Keyword forms | Keyword forms: other keywords | 8 | 9 | 8 | 9 | 2237 | low | 97 | 291, 306, 328, 433, 517, 588 |
| 109 | `t8-109` | Single-effect work | Combat static whose gate or selector the combat check cannot judge (falls to bare static:Mode tag) | 4 | 8 | 8 | 8 | 2245 | medium |  | 84 |
| 110 | `t8-110` | Shared keys | Key `SubAbility` (param) across 1 effects | 9 | 9 | 9 | 9 | 2254 | low |  | 19, 488 |
| 111 | `t8-111` | Single-effect work | Rest of: Triggered mana abilities (TapsForMana bonus) in shapes manaBonuses does not read: IsPresent or Presen | 10 | 9 | 8 | 9 | 2263 | low |  | 38 |
| 112 | `t8-112` | Replacement bodies | Replacement bodies: CreateToken | 6 | 8 | 8 | 8 | 2271 | low | 3 | 112 |
| 113 | `t8-113` | Single-effect work | Effect memory: small single-effect pieces 1 of 2 (Read: Remembered, Read: ChosenName, Read: ExiledWith) | 10 | 10 | 5 | 7 | 2278 | low |  | 33, 74, 78, 140, 180, 224, 351, 571 |
| 114 | `t8-114` | Single-effect work | Effect options: small single-effect pieces 2 of 5 (Continuous, ChooseNumber, ChooseCard) | 11 | 10 | 3 | 7 | 2285 | low |  | 157, 238, 382, 480, 507 |
| 115 | `t8-115` | Single-effect work | Effect options: small single-effect pieces 5 of 5 (counter, SetState, cda) | 7 | 8 | 4 | 7 | 2292 | low |  | 178, 245, 371, 592, 605 |
| 116 | `t8-116` | Single-effect work | Mana whose type depends on remembered or counted game facts (Special LastNotedType, EachColoredManaSymbol_Mill | 7 | 8 | 4 | 7 | 2299 | medium |  | 256 |
| 117 | `t8-117` | Single-effect work | Selector superlatives: $Greatest/$CardTypes/$Different | 6 | 7 | 6 | 7 | 2306 | low |  | 294 |
| 118 | `t8-118` | Single-effect work | Misfiled or unplaced rules in Restrictions (cannot / must) | 6 | 7 | 1 | 7 | 2313 | low |  | 297 |
| 119 | `t8-119` | Shared keys | Key `Valid` (param) across 1 effects | 9 | 7 | 0 | 7 | 2320 | low |  | 18, 46, 101, 202, 393, 422 |
| 120 | `t8-120` | Shared target keys | Shared target keys: targettype | 9 | 7 | 7 | 7 | 2327 | low | 23 | 88 |
| 121 | `t8-121` | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: smaller keys | 9 | 7 | 4 | 7 | 2334 | medium | 10 | 254, 286, 308, 599 |
| 122 | `t8-122` | Trigger parameters | Trigger parameters: ValidCause | 6 | 8 | 2 | 5 | 2339 | medium | 9 | 309 |
| 123 | `t8-123` | For-each loop bodies | For-each loop bodies: ValidCards | 6 | 7 | 5 | 6 | 2345 | low | 11 | 9, 65, 107 |
| 124 | `t8-124` | Shared keys | Key `Duration` (param) across 4 effects | 4 | 6 | 6 | 6 | 2351 | medium |  | 163, 252 |
| 125 | `t8-125` | Single-effect work | Extra turn with a delayed trigger at its end step (lose the game, make an effect) | 4 | 6 | 6 | 6 | 2357 | medium |  | 337 |
| 126 | `t8-126` | Amount and count reader | Amount and count reader: Amount | 8 | 9 | 3 | 4 | 2361 | low | 4 | 26, 71, 355, 494, 503, 504 |
| 127 | `t8-127` | Card-valued references | Card-valued references: ChoiceZone | 6 | 7 | 2 | 7 | 2368 | medium | 28 | 71, 222, 356 |
| 128 | `t8-128` | Single-effect work | Rest of: Dynamic card/state predicates (DirectlyAbove, !copiedSpell, TopLibrary, canBeTurnedFaceUp, canReceive | 5 | 6 | 5 | 6 | 2374 | medium |  | 45 |
| 129 | `t8-129` | Single-effect work | Rest of: Enforce activation limits on mana abilities (Activation condition like Metalcraft, ActivationZone Han | 5 | 6 | 5 | 6 | 2380 | medium |  | 114 |
| 130 | `t8-130` | Single-effect work | Rest of: Zone moves: 5 small support check pieces across sub-buckets | 5 | 9 | 3 | 3 | 2383 | medium |  | 209 |
| 131 | `t8-131` | Shared keys | Key `DestAltSVar` (param) across 1 effects | 5 | 6 | 0 | 6 | 2389 | low |  | 253, 443 |
| 132 | `t8-132` | Amount and count reader | Amount and count reader: BranchConditionSVar | 6 | 6 | 6 | 6 | 2395 | low | 4 | 22, 426, 536 |
| 133 | `t8-133` | Acting-player reader | Acting-player reader: Placer | 6 | 6 | 1 | 6 | 2401 | medium | 64 | 47, 203, 224, 547 |
| 134 | `t8-134` | Single-effect work | Rest of: Misfiled or unplaced rules in Other predicates | 4 | 6 | 1 | 5 | 2406 | low |  | 311 |
| 135 | `t8-135` | Single-effect work | Rest of: Player property filters (controls an Island, more lands, at most 3 lands, corrupted, enchanted by, no | 6 | 6 | 5 | 5 | 2411 | high |  | 232 |
| 136 | `t8-136` | Zone-move options | Zone-move options: Attacking | 10 | 6 | 4 | 6 | 2417 | low | 8 | 47, 91, 140, 354, 372, 381, 438 |
| 137 | `t8-137` | Single-effect work | Shield or replace-dying follow-up that names the target card (ShieldEffectTarget, ReplaceDyingDefined on Fight | 4 | 7 | 3 | 3 | 2420 | low |  | 93 |
| 138 | `t8-138` | Single-effect work | Rest of: Trigger player or card predicate tied to an enchanting Curse or a player's counters/lands (Player.Enc | 4 | 5 | 4 | 5 | 2425 | medium |  | 185 |
| 139 | `t8-139` | Single-effect work | Rest of: Mana-ability predicates on a card or targeted permanent (hasManaAbility, !hasManaAbility, canProduceM | 4 | 5 | 5 | 5 | 2430 | medium |  | 192 |
| 140 | `t8-140` | Single-effect work | Granted abilities: small single-effect pieces 2 of 2 (Ability granted by another card, Continuous) | 7 | 6 | 1 | 5 | 2435 | low |  | 155, 362, 363, 364 |
| 141 | `t8-141` | Single-effect work | Other static modes: 3 small support check pieces | 5 | 5 | 5 | 5 | 2440 | medium |  | 98 |
| 142 | `t8-142` | Single-effect work | Other amounts: 3 small support check pieces | 5 | 5 | 5 | 5 | 2445 | low |  | 99 |
| 143 | `t8-143` | Single-effect work | Selector relations to the triggered player (OpponentOf TriggeredPlayer with more creatures / lands / life / ca | 5 | 5 | 5 | 5 | 2450 | low |  | 109 |
| 144 | `t8-144` | Single-effect work | Combined Mode$ Continuous,CantAttack,CantBlock,CantBeActivated/CantBeCast/CantPlayLand line (with IgnoreEffect | 5 | 5 | 3 | 5 | 2455 | medium |  | 212 |
| 145 | `t8-145` | Single-effect work | Trigger-valid forms not read | 5 | 5 | 5 | 5 | 2460 | low |  | 214 |
| 146 | `t8-146` | Single-effect work | PreventDamage: 3 small server branch pieces | 5 | 5 | 1 | 5 | 2465 | medium |  | 218 |
| 147 | `t8-147` | Shared keys | Key `TriggerZones` (trigger-zone) across 5 effects | 5 | 5 | 1 | 5 | 2470 | low |  | 257, 318 |
| 148 | `t8-148` | Single-effect work | Rest of: Misfiled or unplaced rules in Ability granted by another card | 6 | 6 | 1 | 4 | 2474 | low |  | 71 |
| 149 | `t8-149` | Single-effect work | Choose the copy source from a pool (ValidSupportedCopy) or a source line with no Defined/target/Choices | 6 | 5 | 0 | 5 | 2479 | medium |  | 568 |
| 150 | `t8-150` | Shared keys | Key `SharedRestrictions` (param) across 4 effects | 6 | 9 | 0 | 1 | 2480 | low |  | 140, 253, 573, 578 |
| 151 | `t8-151` | Shared keys | Key `SharedKeywordsZone` (param) across 3 effects | 7 | 8 | 0 | 7 | 2487 | low |  | 122, 574, 577 |
| 152 | `t8-152` | Single-effect work | CopySpellAbility modifies the copy (SetPower, SetToughness, AddTypes, SetColor) | 8 | 5 | 5 | 5 | 2492 | medium |  | 217 |
| 153 | `t8-153` | Cast and cost statics: remaining forms | Cast and cost statics: remaining forms: CantBeCast | 9 | 6 | 4 | 4 | 2496 | medium | 10 | 260, 308, 373, 404 |
| 154 | `t8-154` | Shared keys | Key `Modifier` (param) across 1 effects | 3 | 4 | 4 | 4 | 2500 | low |  | 137, 255 |
| 155 | `t8-155` | Shared keys | Key `DamagedBy` (selector) across 3 effects | 3 | 4 | 4 | 4 | 2504 | medium |  | 147, 188 |
| 156 | `t8-156` | Single-effect work | History this turn: 3 small support check pieces | 4 | 4 | 4 | 4 | 2508 | low |  | 120 |
| 157 | `t8-157` | Single-effect work | Rest of: persist chosen player on permanent | 4 | 4 | 2 | 4 | 2512 | medium |  | 181 |
| 158 | `t8-158` | Single-effect work | Rest of: Effect options: 5 small new state pieces across sub-buckets | 4 | 4 | 3 | 4 | 2516 | low |  | 272 |
| 159 | `t8-159` | Shared keys | Key `ValidAfterStack` (param) across 3 effects | 4 | 4 | 4 | 4 | 2520 | medium |  | 371, 428, 589 |
| 160 | `t8-160` | Single-effect work | Rest of: Effect keys unread: EffectOwner, Unique, AffectedZone, OneOff, AddSVar, sVars, CounterNum, CounterTyp | 5 | 4 | 2 | 4 | 2524 | low |  | 241 |
| 161 | `t8-161` | Shared keys | Key `CopyForEachCanTarget` (param) across 1 effects | 7 | 4 | 4 | 4 | 2528 | medium |  | 74, 414, 509, 549 |
| 162 | `t8-162` | Zone-move options | Zone-move options: ChangeType | 11 | 4 | 4 | 4 | 2532 | low | 8 | 74, 101, 164, 227 |
| 163 | `t8-163` | Single-effect work | Trigger event objects: small single-effect pieces (TriggeredActivator, TriggeredCard, TriggeredAttacker) | 3 | 3 | 2 | 3 | 2535 | low |  | 8, 253, 372 |
| 164 | `t8-164` | Single-effect work | Rest of: Other static modes: 3 small new feature pieces | 4 | 3 | 3 | 3 | 2538 | medium |  | 418 |
| 165 | `t8-165` | Single-effect work | Other predicates: 2 small server branch pieces | 4 | 3 | 2 | 3 | 2541 | low |  | 453 |
| 166 | `t8-166` | Zone-move options | Zone-move options: Zone | 7 | 4 | 1 | 2 | 2543 | low | 8 | 255, 511, 597 |
| 167 | `t8-167` | Card-valued references | Card-valued references: ChooseFromDefined | 9 | 3 | 3 | 3 | 2546 | medium | 28 | 8, 222, 534 |
| 168 | `t8-168` | Card-valued references | Card-valued references: CloneTarget | 9 | 3 | 3 | 3 | 2549 | low | 28 | 46, 140, 141, 182, 569 |
| 169 | `t8-169` | Shared keys | Key `RepeatTargeted` (param) across 1 effects | 3 | 5 | 0 | 0 | 2549 | medium |  | 210, 240 |
| 170 | `t8-170` | Shared target keys | Shared target keys: TgtPrompt | 6 | 5 | 0 | 5 | 2554 | low | 23 | 513 |
| 171 | `t8-171` | Shared keys | Key `AllValid` (param) across 2 effects | 8 | 4 | 1 | 1 | 2555 | low |  | 74, 434, 530 |
| 172 | `t8-172` | Shared keys | Key `ChangeController` (param) across 1 effects | 3 | 3 | 0 | 3 | 2558 | medium |  | 531, 532 |
| 173 | `t8-173` | Shared keys | Key `RepeatTypesFrom` (param) across 1 effects | 3 | 2 | 0 | 2 | 2560 | medium |  | 8, 405, 451 |
| 174 | `t8-174` | Shared keys | Key `VoteCard` (param) across 1 effects | 3 | 2 | 0 | 2 | 2562 | medium |  | 422, 596 |
| 175 | `t8-175` | Single-effect work | Player-level notes: Bookkeeping NoteCards / NoteCardsFor / ClearNotedCardsFor and Player.NotedFor&lt;name> select | 24 | 3 | 0 | 3 | 2565 | high |  | 427 |
| 176 | `t8-176` | Single-effect work | Continuous color or keyword change with an unreadable value | 5 | 2 | 1 | 2 | 2567 | low |  | 184 |
| 177 | `t8-177` | Shared keys | Key `ValidCards` (param) across 2 effects | 5 | 2 | 2 | 2 | 2569 | low |  | 255, 266, 535 |
| 178 | `t8-178` | Single-effect work | Costs: small single-effect pieces (Unless-cost on a step) | 1 | 1 | 1 | 1 | 2570 | high |  | 481 |
| 179 | `t8-179` | Cost parts | Cost parts: smaller keys | 1 | 1 | 1 | 1 | 2571 | low | 38 | 516 |
| 180 | `t8-180` | Shared keys | Key `TopCardOfLibraryIs` (param) across 1 effects | 4 | 1 | 1 | 1 | 2572 | medium |  | 238, 533 |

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


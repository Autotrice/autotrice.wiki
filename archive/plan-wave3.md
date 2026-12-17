# Wave 3: new rules-automation tracks

Written 2026-12-05 (fable planner) against `commander/commander-rules` at f31043f90.
Sizes: S = under ~300 lines, M = 300-800, L = more. "Sole" = faces whose only blocker is this
reason in docs/forge-coverage.md (2026-12-04); "files" = grep of the local Forge cardsfolder
(34,482 files, 35,471 faces). File counts overstate the win because most cards have other blockers too.

Path shorthand:
- `R/` = libcockatrice_rules/libcockatrice/rules/
- `G/` = libcockatrice_network/libcockatrice/network/server/remote/game/
- `T/` = tests/rules/
- HOT1 = `G/server_card_effects.cpp`, HOT2 = `R/script_support.cpp`. Both are edited by the running
  resolver slices (EOT buffs, prompt S2, counters S2, counterspell S1, replacement S0+S1).

Resolver today: Draw, GainLife, LoseLife, Destroy, DestroyAll, ChangeZone (battlefield origin, one target),
DealDamage, DamageAll, Mill, Tap, Untap, Token, Charm, ChoosePlayer, BecomeMonarch, TakeInitiative, Cleanup.
Statics: P/T Continuous only. Triggers: self ETB and self dies.
Already queued elsewhere: Pump/PumpAll, PutCounter/RemoveCounter, Counter, Discard, Sacrifice, Scry/Surveil/Dig,
ChooseType/Color, Mana, library search, trigger modes, replacement events, commander tax (mana S3),
commander damage (combat S3), advisory SBAs (counters S4).

## 1. Tracks, ranked by faces per unit of work

| # | Track | Sole faces | Files | Size |
|---|---|---:|---:|---|
| 0 | SEAM: per-family effect handler files | enabler | - | S |
| 1 | AMT: amounts, multi-target, Defined breadth | ~410 | 2,324 expr / 848 multi | M+M+S |
| 2 | SEL: ValidSelector breadth | 177 | - | S |
| 3 | KW: granted-keyword statics | 254 (+122) | 1,847 | S+M |
| 4 | ZONE: moves from graveyard/hand/exile, ChangeZoneAll | 169 | 2,113 + 812 + 590 | S+M+M |
| 5 | CR: combat-restriction statics | ~330 | 877 | S+M |
| 6 | CM: cost-modifier statics | 222 | 606 | S+M |
| 7 | ATT: Auras and Equipment attach | not counted | 1,923 | S+M+M |
| 8 | MASS: small fixed APIs | ~200 | 678 + 617 + 163 | S each |
| 9 | FX: `Effect` API | 308 | 1,833 | L |
| 10 | ANIM: Animate / AnimateAll | 178 | 1,164 | M+M |
| 11 | COPY: CopyPermanent, Clone, CopySpellAbility | 97 | 792 | M+M |
| 12 | CTRL: GainControl | 49 | 336 | M |
| 13 | FLOW: DelayedTrigger, RepeatEach, Branch, coin/dice | ~100 | 785 + 380 + 481 | M each |
| 14 | ALT: Cycling, Flashback, Kicker | not counted | 1,015 | M each |
| 15 | CMD: partner/background pairing, eminence, commander counts | not counted | 189 + 226 | S each |

### 0. SEAM (first quiet point)
- SEAM-S0 (S): `EffectHandler` registration; each API family supplies `check(ability)` for HOT2 and
  `plan/execute/undo` for HOT1 from its own file. Existing APIs stay. Needs the running HOT1/HOT2 slices merged.
  Footprint: HOT1 dispatch (~30 lines), HOT2 `supportedApis`, new `G/effect_handler.h`, `R/effect_registry.{h,cpp}`.

### 1. AMT
- AMT-S1 (M): `CountExpr` for NumDmg, LifeAmount, NumCards, Mill NumCards (X SVar, `Count$Valid`,
  `Targeted$CardPower`). Removes `expr:*` (200 sole). HOT1, HOT2 `numericParams`, `R/count_expr.*`.
- AMT-S2 (M): `TargetMin/TargetMax` > 1 from several arrows; removes `targets:many` (58), `damage:cards-only` (77).
  After AMT-S1. HOT1 target planning, `R/target_spec.*`, HOT2 `checkTargets`.
- AMT-S3 (S): `Defined$ Targeted/TargetedController/TargetedOwner/Self` across supported APIs (~50 sole). After AMT-S2.

### 2. SEL
- SEL-S1 (S): selector terms `powerGE/LE`, `toughnessGE/LE`, `cmcGE/LE`, `with<Keyword>`, `attacking`,
  `blocking`, `tapped/untapped`, `nonToken`. 177 sole. `R/valid_selector.{h,cpp}`, `G/server_rules_support.cpp`
  (`factsOf`), new `T/valid_selector_test.cpp`. Check EOT buffs doesn't touch `factsOf`.

### 3. KW
- KW-S1 (S): parse `Continuous` + `AddKeyword$` (Affected, `AffectedDefined$ Self`, EnchantedBy/EquippedBy)
  into `KeywordGrant`. Parser + tests only: new `R/keyword_grant.*`, `T/keyword_grant_test.cpp`, two CMakeLists.
- KW-S2 (M): server computes granted keywords next to P/T statics, sends them on the card, merges into
  `combatKeywordsOf` and target legality; unveto `Continuous.AddKeyword` and `AffectedDefined`.
  After KW-S1, EOT buffs, combat S2. `G/server_pt_statics.*`, `G/server_combat.cpp`, HOT2 `checkStatic`.

### 4. ZONE
- ZONE-S1 (S): parse ChangeZone/ChangeZoneAll into `ZoneMoveSpec`. Parser only: new `R/zone_move_spec.*`, test, CMake.
- ZONE-S2 (M): targeted moves from Graveyard (reanimate, regrowth, graveyard hate): 2,113 files, 78 sole.
  After ZONE-S1, counterspell S1 (`CardRef.zone`), SEAM-S0. Handler `G/server_effects_zone.cpp`.
- ZONE-S3 (M): ChangeZoneAll (590 files, 91 sole), reuses DestroyAll snapshot/undo. After ZONE-S2.
- ZONE-S4 (M): hidden-zone moves chosen by prompt (812 files). After ZONE-S2, prompt S2.

### 5. CR
- CR-S1 (S): parse `CantBlockBy`, `CantAttack`, `CantBlock`, `MustAttack`, `CantAttackUnless`, `MinMaxBlocker`,
  `CanAttackDefender` into `CombatRestriction`. Parser only: new `R/combat_restriction.*`, test, CMake.
- CR-S2 (M): report restrictions as combat issues (advisory, `force` overrides), unveto. Replaces the
  enforced-statics part of combat S6. After CR-S1, combat S2. `G/server_combat.*`, HOT2 `checkStatic`.

### 6. CM
- CM-S1 (S): parse `ReduceCost`/`RaiseCost` into `CostModifier`; pure `apply(cost, modifiers)` on `rules::Cost`.
  New `R/cost_modifier.*`, test, CMake.
- CM-S2 (M): PayCost shows the adjusted cost; unveto. After CM-S1, mana S3. Replaces mana plan item 7.

### 7. ATT
- ATT-S1 (S): parse `K:Enchant <valid>`, `K:Equip <cost>`, `Attach` params into `AttachSpec`. New `R/attach_spec.*`, test, CMake.
- ATT-S2 (M): resolving an Aura with one arrow attaches it; valid-target query from `K:Enchant`. After ATT-S1, SEAM-S0.
- ATT-S3 (M): Equip and `AB$ Attach` via `Command_ActivateAbility`. After ATT-S2, stack-effects S2.

### 8. MASS (handler files after SEAM-S0)
- MASS-S1: Investigate and other fixed-token makers as `Token` aliases (`R/token_effect.cpp`, one HOT2 line).
- MASS-S2: TapAll, UntapAll, SacrificeAll (354 files). New `G/server_effects_mass.cpp`.
- MASS-S3: PutCounterAll, Proliferate (413 files). After counters S2, prompt S2.
- MASS-S4: Fight (163 files). After AMT-S2.
- MASS-S5: Regenerate shield cleared at end of turn (269 files, 140 sole). After EOT buffs, stack-effects S2.

### 9-12. Larger families
- FX-S1 (M): `Effect` with supported `StaticAbilities$`, end-of-turn duration. After EOT buffs, KW-S2.
- FX-S2 (M): `Effect` with `ReplacementEffects$` (fogs). After FX-S1, replacement S2/S4.
- FX-S3 (M): `Effect` with `Triggers$`, emblems. After FX-S1, trigger slice 3.
- ANIM-S1 (M): Animate P/T/types/keywords until EOT. After EOT buffs, KW-S2. ANIM-S2: AnimateAll, permanent durations.
- COPY-S1 (M): CopyPermanent/Clone as a token carrying the target's script name. After active face S2.
- COPY-S2 (M): CopySpellAbility, optional new targets. After counterspell S1.
- CTRL-S1 (M): GainControl (permanent and until EOT), undoable. After EOT buffs.

### 13-14. Control flow and alternative casts
- FLOW-S1: DelayedTrigger/ImmediateTrigger. After trigger slice 3.
- FLOW-S2: RepeatEach. After AMT-S3, SEAM-S0.
- FLOW-S3: Branch, GenericChoice, FlipCoin, RollDice. After prompt S2.
- ALT-S1: Cycling/TypeCycling (407 files). After stack-effects S2, mana S3.
- ALT-S2: Flashback/Unearth/Escape (309 files). After ALT-S1, replacement S2.
- ALT-S3: Kicker/Multikicker/Buyback (299 files). After mana S6, prompt S2.

### 15. CMD
- CMD-S1 (S): pairing check when a second commander is designated (Partner, Partner with, Background,
  Friends forever, Doctor's companion; 189 files). Advisory notice, never blocks. New `R/commander_pairing.*`,
  test; later a few lines in `G/server_player.cpp` (after mana S2 merges).
- CMD-S2 (S): `CountExpr` commander cast count and `IsCommander` selector. After SEL-S1.
- CMD-S3 (S): eminence / command-zone triggers and statics. After trigger slice 2.

## 2. Parallel-safe now
1. KW-S1  2. SEL-S1  3. CR-S1  4. CM-S1  5. ATT-S1  6. ZONE-S1  7. CMD-S1 (rules half only)

Parser slices each add one line to `libcockatrice_rules/CMakeLists.txt` and `tests/rules/CMakeLists.txt`;
those one-line conflicts are expected. Each parser gets its own test file. Not safe now: anything editing
HOT1/HOT2 (AMT, ZONE-S2+, MASS, FX, ANIM, COPY, CTRL) until SEAM-S0.

## 3. Proto number needs (kinds only; reserve before starting)
- None: SEAM-S0, all parser slices, AMT-S1/S3, MASS-S1/S2/S4, CR-S2, CMD-S3.
- AMT-S2: maybe one NoticeType. KW-S2: one ServerInfo_Card field (or reuse eot_buffs 22).
- ZONE-S2/S3: 1-2 NoticeTypes. ZONE-S4, FLOW-S3, ALT-S3, MASS-S3: new prompt enum values (FLOW-S3 + one NoticeType).
- CM-S2: message-local PayCost fields. ATT-S2/S3: one NoticeType. MASS-S5: one NoticeType (+ optional card field).
- FX: one game-state field, 1-2 NoticeTypes. ANIM: one card field. COPY-S1: one card field; COPY-S2 one NoticeType.
- CTRL-S1, FLOW-S1, CMD-S1: one NoticeType each. ALT-S1/S2: activation field or new GameCommand + NoticeType each.

## Open points
- ATT and ALT lack coverage numbers because `checkSupport` ignores `K:` lines; add a coverage section for `K:` abilities.
- CR-S2 and CM-S2 change the scope of combat S6 and mana item 7; update those plans when claimed.

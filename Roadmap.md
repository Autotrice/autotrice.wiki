# Commander Rules Automation Roadmap

> Updated 2026-12-17 (`commander-rules` `53a5eb8c8`, PR `#1573`). See `cockatrice-plans/pillar-trains-plan-3.md` for file-disjoint train ownership, `[[Still-Manual]]` for silent gameplay gaps, `[[remaining-blockers-full]]` for the full tag breakdown, and `[[deck-audit]]` for priority deck coverage.

## Where We Are Today (`53a5eb8c8`)
- **79.1%** of all Magic card faces ever printed are fully automated (**`28,068 / 35,471`**, up from `76.5%` / `27,119` on 2026-12-15).
- **65 of 65 (100%)** priority commanders are fully automated (including *Yarus*, *Magus Lucea Kane*, and *Mendicant Core* — all landed).
- **6,598 real Commander-eligible faces** remain blocked (`3,705` sole-blocker + `2,893` multi-blocker across `4,350` tags), plus **805 shelved** non-Commander faces (Alchemy, Planechase, Archenemy, Un-sets, Ante).

---

## Master Phased Roadmap (Everything Outside the Long Tail)

Completing **Phases 0–4** touches **`5,788 / 6,598` (`87.7%`)** of remaining real blocked faces and clears **`5,062` (`76.7%`)**, taking full automation from **`79.1%` → `~93.4%` (`33,130 / 35,471`)**. **Phase 5** runs in parallel on Trains `T` and `U` to close the largest silent gameplay gaps in `[[Still-Manual]]`.

### Phase 0 — Drain the Active Queue & Re-Baseline *(In Flight)*
- **37 active C++ slices** already queued (`DR2a–j` object/trigger/player references & `ImmediateTrigger`, `CS3–10` cast-paid/origin/mana-provenance/`AbilityCast` facts, `CE5–7` `Effect` imprint/end/owner, `M1–3` `valid:Player`/`MayPlaySource`/dice-coins, `RX1–3` once-only `Effect` prevention/redirect, `AG2–3` granted statics, `CY2–3` Monarch/Connive replaced draws, `ZO1`, `RP1`, `C1-5`, `F3-2`, `SL1` single-command repeat).
- **3 active Webatrice slices** (`web-granted-cycling`, `web-prepared-ui`, `web-fetchland-dedup`).
- **Housekeeping on completion:** prune completed rows from `[[Still-Manual]]` and run `regen-coverage.sh` for clean Phase 1 numbers.

### Phase 1 — Shared Core Primitives *(Unblocks Phases 2–4)*
*Built first so downstream pillars share one clean mechanism instead of per-API workarounds.*
1. **Shared Long Durations (`Train R` — `R1`):** Extend `effect_duration.h` for `UntilTheEndOfYourNextTurn`, `UntilYourNextUpkeep`, `UntilTheEndOfYourNextUntap`, `UntilHostLeavesPlay`, and `ChangeZone`/`Clone`/`Pump` durations.
2. **Apply-Time Step Conditions & Post-Step Prompts (`Train P` — `P1a–c`, `~238` faces):** Evaluate `condition:after-*` (`93`), `prompt:after-*` (`59`), `branch:after-*` (`30`), and remaining `BranchConditionSVar` (`32`) *after* an earlier board-mutating step; fixes blind Connive draw-then-discard (`~34` silent).
3. **`ValidSelector` & `Count$` Core Expansion (`Train Q` `Q1a–c` `~655` net + `Train P` `P2a–b` `~480` net):**
   - `valid:<stat><cmp><val>` (`cmcEQX`/`cmcLEX`/`cmcLEY` `71`), `valid:!<negated>` (`39`), `valid:(not)shares<Attr>` (`29`), source-relative combat/zone/choice qualifiers (`blockingSource`, `nonChosenCard`, `DrawnThisTurn`).
   - `expr:ChangeZone.ChangeNum` (`34`), `expr:Token.TokenAmount` (`31`), `expr:Dig.DigNum` (`10`), and memory `count:*` (`Imprinted`, `AffectedX`, `TriggerCount`, `Exiled`).
4. **Universal Targeting & Zone-Target Routing (`Train S` — `S1a–b`, `~150` `targets:*` + `70` `ValidTgts` + `44` `TgtZone`):** Clear `targets:none` (`52`), `targets:many` (`27`), cross-API `ValidTgts` (`70`), `TgtZone` (`44`), and `TargetingPlayer` (`24`).

### Phase 2 — The Four Big Engine Pillars *(Biggest Raw Card Jumps; Parallel Trains)*
1. **`ChangeZone` & `ChangeZoneAll` Sweep (`Train Q` — `Q2a–d`, `~658` faces + `~94` silent):** `DefinedPlayer` (`56`), `ChangeType` (`51`), `Origin.Library`/`Command`/`Hand`/`Exile`, `Hidden` (`39`), `GainControl` (`30`), `WithCounters` (`28` + silent decayed/exalted keyword counters `~94`), `AttachedTo` (`26`), `Chooser` (`24`), `ChangeZoneAll.Defined` (`26`).
2. **`Continuous` Statics & Layer Grants (`Train R` — `R2a–c`, `~528` faces):** `static:mode.Continuous` (`88`), `AddAbility.<API>` (`63`), `AddKeyword` (`45`), `AddTrigger` (`45`), `EffectZone` (`40`), `IsPresent` (`39`), `CheckSVar`/`SVarCompare` (`69`), `AffectedZone.Stack` (`28`), `SetPower`/`SetToughness` (`25`), `RemoveAllAbilities` (`20`).
3. **Replacements — `Moved`, `DamageDone` & `Remembered` (`Train S` — `S2a–c`, `~455` net faces):** `replacement:Moved.<SVar>` (`161`, `101` sole), remaining `replacement:DamageDone.<SVar>` (`~95` net after `RX1–3`), `replacement:remembered` (`88`), `replacement:Draw.<SVar>` (`32`), `replacement:Counter` (`16`), plus silent `NoPrevention$ True` (`13`) and shockland enter-tapped timeout default (`~30`).
4. **Triggers & Trigger-Gates Sweep (`Train P` — `P3a–d`, `~850` net faces excl. `Mutates`):** `Phase.IsPresent`/`CheckSVar`/`ValidPlayer`, cross-event `*.Static` (`83`), remaining `trigger:remembered` (`69`), `delayed:*` (`52`), `trigger-cost:*` (`96`), plus silent `ActivationFirstCombat` (`33`).

### Phase 3 — Permissions, Choices, Costs & Loops *(Next High-Yield Tier)*
1. **Non-Continuous Statics & `Play` / `MayPlay` Links (`Train R` — `R3a–b`, `~555` statics + `~109` `Play`):** `CantBeCast` (`30`), `static:remembered` (`23`), `static:combat` (`22`), `ReduceCost` relative/X, `MayPlay` hand/command/`MayPlayLimit > 1`, `ExileFaceDown` `MayPlay` (*Gonti*), and `Play` links (`nothing-remembered`, `Valid`, `source`, `Controller`).
2. **Choices & NameCard (`Train Q` — `Q3a–c`, `~200` faces + `~47` silent):** `choose:spell-reader` (`39`), silent `SP$ ChooseType`/`ChooseColor` on spells (`~47`), `ChooseCard` (`no-choices`/`defined`/`Library`/`Graveyard`), `ChooseNumber` bounds (`16`), plus optional free-text NameCard (`Q3c`) if `PICK_TEXT` lands in Webatrice (`U2`).
3. **Costs, `UnlessCost`, Mana Costs & `ManaConvert` (`Train S` — `S3a–b`, `~155` faces + silent edges):** `unless:*` (`117`, `91` sole — per-counter & non-caster payers), `UnlessResolveSubs` (`26`), `mana-cost:*` (`37`), `ManaConvert` during `UnlessCost`/ward/Command/Effect, and Snow/Phyrexian `PayCost` (`~20`).
4. **Non-Flat `Repeat` & `RepeatEach` Loops (`Train Q` — `Q4`, `~220` net faces):** Board re-measuring `Repeat` (`MaxRepeat:missing` `35`, `RepeatCheckSVar` `24`), `RepeatEach.RepeatPlayers` (`28`), `UseImprinted` (`22`), and `repeat:*.Defined`/expr.

### Phase 4 — Medium Cross-Cutting Cleanup *(High Conversion After Phases 1–3)*
1. **Copy & Clone Sweep (`Train Q` — `Q5`, `~192` + `~117` silent):** `source:Clone` (`26`), `CopySpellAbility` (`18`), `CopyPermanent` (`9`), plus silent `Clone Duration$` (`65`), `Clone GainThisAbility$` (`24`), `CopyPermanent RememberTokens$` (`~18`), and graveyard/`ChoiceZone` clones (`~10`).
2. **Pump Off-Battlefield, `PumpKeywords`, Tokens & Damage/Draw (`Train S` — `S4a–c`):** `PumpZone` (`25`), `pump-param:KW.*` (`100`), `token-param:RememberTokens`/`ValidTgts`/`token-owner:*` (`132`), `DealDamage.ExcessSVar` (`22`), `Draw.RememberDrawn` (`21`), `OptionalDecider` (`15`), plus silent Fight/DealDamage printed Lifelink/Infect/Wither/Deathtouch (`~25+`) & phantom counter-removal (`13`).
3. **Residual `Effect`, Grants & `Defined$` (`Train R` `R4` + `Train P` `P4`):** `Effect.SetChosenNumber` (`22`), `Effect.Boon` (`20`), `Effect.ExileOnMoved.Stack` (`18`), residual `grants:*`/`keyword:Enchant`/`zone-keyword:*`, and remaining `Defined$` cross-API glue.

### Phase 5 — Silent Runtime Quality & Standalone Mechanics *(Parallel Quality Lane Throughout Phases 1–4)*
*Runs continuously on **Train T** (server) and **Train U** (Webatrice) alongside Phases 1–4 so gameplay correctness keeps pace with coverage:*
- **Combat correctness (`T1a–b`):** layer-computed effective types in `server_combat.cpp` instead of printed types, commander combat **Infect**, `cmdDealCombatDamage` during open damage choices, and combat damage to **Battles** (`~37`).
- **Cross-player casting, theft & undo (`T2`):** stolen-card cast triggers/storm/restrictions/undo, object-ID control-change undo, and Madness/exile cast triggers.
- **Standalone silent mechanics (`T3–T6`):** `Partner with` ETB tutor (`~52`), targeted Venture / Undercity dungeon rooms (`~45`), double-faced Saga final-chapter transform (`~42`), and Megamorph / non-mana Morph turn-up costs (`~35`).
- **Webatrice client (`U0–U2`):** queued Cycling/Prepared/fetchland slices, storage-land X picker in the Web mana dialog (`~14`) + restricted-mana pool tooltips, and optional `PICK_TEXT` prompt UI (done, webatrice `#385`).
- **Webatrice consolidation and reach (`U3–U9`, `plan-webatrice-ux-polish.md` §6):** the client has several overlapping surfaces for the same job, and some server features have no way in from webatrice. The slices, in order:
  - `U3` one cost panel, so each ability has a single "Activate" entry instead of two.
  - `U4` one docked place for every question the game asks.
  - `U5` one ability list per card in every zone. It covers hand, graveyard, exile and command-zone activation, granted abilities (`ability_key`), `player_id`, `x` and `unearth`; the client never sends these today.
  - `U6` a targeting mode driven by the server, with minimum and maximum targets, dividing, and targets chosen before casting.
  - `U7` the drag gesture split by meaning when automation is on.
  - `U8` a quick-action bar on your selected permanent, built on the `U5` ability list.
  - `U9` replay tests that seek back and forth across stack, combat, damage, active-face and counter-type events (none exist today).

---

## Train Map (`pillar-trains-plan-3.md`, Zero File Overlaps)

| Train | Lane Focus | Phases |
|---|---|---|
| **P** | Conditions, Triggers, `Defined$` & `Count$` | 1, 2, 4 |
| **Q** | `ValidSelector`, `ChangeZone`, Choices, `Repeat`/`RepeatEach` & Copy/Clone | 1, 2, 3, 4 |
| **R** | Shared Durations, `Continuous` Statics, Non-Continuous Statics, `Effect` & `Play` | 1, 2, 3, 4 |
| **S** | Targeting, Replacements, Costs/`Unless`/`ManaConvert`, Pump, Tokens & Damage/Draw | 1, 2, 3, 4 |
| **T** | Silent Runtime Quality & Standalone Mechanics (Combat, Theft, Partner with, Venture, Sagas, Morph) | 5 *(parallel)* |
| **U** | Webatrice Client (`webatrice` repo): rules UI, plus consolidating the UI and reaching server features (`U3–U7`) | 5 *(parallel)* |

---

## Explicit Cutoff — Left in the Long Tail & Shelved
- **Long tail (`~1,536` real faces across `896` tags):** single-set / niche mechanics (`Mutates` `32` — skipped; `attribute:Solved` `15`; `TwoPiles` `13`; `Airbend` `12`; `VillainousChoice` `12`; `Cloak` `10`; `ControlPlayer` `8`) and 1–20 card per-API parameter leftovers.
- **Shelved non-Commander (`805` faces):** Alchemy (`Perpetual`/`Conjure`/`Seek`/`Specialize`), Planechase, Archenemy, Un-sets (`Stickers`/`Attractions`/`Contraptions`), Ante.

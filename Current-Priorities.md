# Current Priorities

> **Status 2026-12-21:** the remaining engine work is now planned by shared mechanism on [[Mechanism-Slices]] (180 slices over 2,629 rules, all queued). Use that page for what to build next.

> **Status 2026-12-19:** almost every slice on this page has merged into `develop` since it was written. Live status and the next work are tracked in GitHub issues: [roadmap tracker #1897](https://github.com/Autotrice/autotrice/issues/1897) (sub-issues [#1894](https://github.com/Autotrice/autotrice/issues/1894) wiki refresh, [#1895](https://github.com/Autotrice/autotrice/issues/1895) T2 cast-undo leftover, [#1896](https://github.com/Autotrice/autotrice/issues/1896) next trains). Auth epic: [autotrice-web#316](https://github.com/Autotrice/autotrice-web/issues/316). Versioning: [autotrice-web#552](https://github.com/Autotrice/autotrice-web/issues/552), [#550](https://github.com/Autotrice/autotrice-web/issues/550).

Live operational priorities across `Autotrice/autotrice` (`commander-rules`) and `Autotrice/autotrice-web` (`main`), ranked per [[Prioritization-Methodology]].

> **Latest Baseline (`95cb3d6bb`, PR `#1677`, 2026-12-17):** **`28,667 / 35,471`** faces full (**`80.8%`**, `+599` faces / `+1.7 pts` vs `53a5eb8c8`), `1,684` partly automated (`4.7%`), `5,120` manual (`14.4%`), `30,470 / 37,214` abilities supported (**`81.9%`**), `6,196 / 7,774` `SP$` spells (**`79.7%`**). Blocked faces: **`6,804`** total = **`6,013` real Commander-eligible** (`3,513` sole + `2,500` multi across `4,145` distinct rules) + **`791` shelved**. Priority decks (`73` deduplicated: `22` submitted + `51` seed — [[deck-audit]]): **`65 / 65` commanders full (`100%`, `24 / 24` submitted FULL)**, **`5,972 / 6,720` weighted deck-slots full (`88.9%`)**, **`2,497 / 3,018` unique non-basics full (`82.7%`)**. Open [[Still-Manual]] rows: **`372`** across **`183`** areas.

---

## P0 — Keep Baselines Green & Open PRs Moving

- **Rebase & finish `autotrice#1650`** (`fix-base-red-rest-20261217`, draft, `CONFLICTING`): update remaining stale test assertions from `#1641` and merge.
- **Review & merge open PRs:** `autotrice#1678` (`smtp-registration-email`) and Webatrice `#389` (`fix(game): get the Web Tests baseline green`), `#388` (hand type sort), `#387` (turn-bar emblems & lasting effects).
- **Check in fresh `docs/forge-coverage.md` & prune [[Still-Manual]]:** open a `COV-REGEN` PR (`bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr`) so the checked-in `docs/forge-coverage.md` matches `95cb3d6bb`, and mark newly shipped [[Still-Manual]] rows done.

---

## P1 — Ready-to-Claim Engine Slices (Dequeued for Collaborators)

All remaining unblocked C++ slices have been moved out of the overnight queue into **[[Remaining-Slices]]** with full ordered specs, expected files, card examples, and verification plans:

1. **Train S — Replacement Engine & Combat/Damage Follow-Through (`S2a1` → `S2a2` → `S2b` → `S2c` → `S4c1`):**
   - `autotrice#1666` (`P2b`) is now **merged** (`d0daa8b14`), so **`S2a1`** (`Event$ Moved` exile/shuffle redirects, `51` cards) can start immediately, followed sequentially by structural ETB replacements (`S2a2`, `53` cards), `DamageDone` redirects/doubling (`S2b`, `41` cards), `replacement:Counter` + `NoPrevention$ True` + enter-tapped timeout default (`S2c`, `17` cards + ~30 silent), and `DealDamage.ExcessSVar` + Fight/DealDamage damage keywords & phantom counter removal (`S4c1`, `28` cards + ~38+ silent).
2. **Train Q — `ChangeZone` Sweep & Trigger-Object Selectors (`Q2a` → `Q2b` → `Q2c` → `Q2d` and `Q1b-rest`):**
   - **`Q2a`** (`ChangeZoneAll` player `Defined$`, `ChangeZone` `DefinedPlayer` with `Imprint`/`RememberChanged` on opponent hidden picks, multi-zone picks, `45` cards — previous attempt hit only a Windows CMake/Ninja generate glitch) unblocks **`Q2b`** (`Origin$ Library`, two-zone caster picks, `59` cards) → **`Q2c`** (`Origin$ Command` self-exile Effects, `ExileFaceDown`, `67` cards) → **`Q2d`** (`AttachedTo`, `GainControl`, exile `WithCountersType`, `71` cards).
   - **`Q1b-rest`** (`12` cards: `TriggeredCard`/`TriggeredAttacker`/`TriggeredNewCard`/`TriggeredTarget` in `ValidSelector`) is independent (`effect_support.*` is unowned).
3. **Train R — `Play` & `Effect` Continuations (`R3b2-rest` || `R4a-rest`):**
   - Leftover forms from `#1674` (`Play` `Controller$` pools/copies `15`, general `Valid$` pools `23`) and `#1675` (`Effect` `Boon$ True` `21`, `ExileOnMoved$ Stack`/nothing-remembered `25`) — both completely independent.
4. **Cleanup Verification (`E1-rest2`):** audit any remaining `valid:Player`, `ControlledBy Spawner>...`, and `valid:You` gaps after `#1398`.

---

## P2 — Cross-Cutting Architectural Rollup (`95cb3d6bb`)

Cross-cutting engine pillars **01–08** touch **`5,267 / 6,013` (`87.6%`)** of real blocked faces and **completely clear `4,363 / 6,013` (`72.6%`)** without adding niche `api:*` mechanics ([[remaining-blockers-full]] · [[coverage-blockers]]):

| Architectural Pillar | Real Faces Touched | Sole-Pillar Faces | Top Blockers Now at `95cb3d6bb` |
|---|---:|---:|---|
| **04. Subjects, Selectors & Targets** | 1,439 | 719 | `param:ChangeZone.DefinedPlayer` (`52`), `targets:none` (`52`), `valid:Player` (`42`), `param:ChangeZoneAll.Defined` (`26`) |
| **02. Context: Remembered / LKI / Triggered** | 1,184 | 474 | `replacement:remembered` (`83`), `trigger:remembered` (`38`), `param:Play.nothing-remembered` (`25`), `param:ChangeZone.RememberChanged` (`24`) |
| **07. Triggers, Replacements & Delayed** | 1,035 | 683 | `trigger:Mutates` (`32`), `replacement:prevent:ValidTarget` (`21`), `replacement:Moved.Exile` (`20`), `replacement:Counter` (`16`) |
| **08. Costs, Mana, Flow & Other Statics** | 826 | 509 | `static:combat` (`22`), `repeat:until.spliced-pass` (`20`), `static:ReduceCost:cond:Relative` (`18`), `static:mode.CantRegenerate` (`18`) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 747 | 310 | `param:ChangeZone.ChangeType` (`48`), `param:ChangeZone.Hidden` (`39`), `zone:ChangeZone.Origin.Command` (`39`), `param:ChangeZone.GainControl` (`31`) |
| **01. Condition & Activation Timing Gates** | 639 | 234 | `trigger-param:Phase.IsPresent` (`40`), `static-param:Continuous.IsPresent` (`35`), `trigger-param:Phase.CheckSVar` (`32`), `trigger-param:SpellCast.Static` (`31`) |
| **03. Continuous, Layers, Durations & Grants** | 614 | 262 | `static:mode.Continuous` (`53`), `static-param:Continuous.AddTrigger` (`43`), `static-param:Continuous.EffectZone` (`39`), `param:Pump.PumpZone` (`25`) |
| **05. Expressions, Counts & Amounts** | 411 | 228 | `expr:Token.TokenAmount` (`26`), `expr:ChangeZone.ChangeNum` (`15`), `zone:ChangeZone.ChangeNum` (`13`), `count:AffectedX` (`9`) |
| **09. Distinct Unimplemented APIs & Mechanics** | 406 | **215** | `choose:spell-reader` (`21`), `source:CopySpellAbility` (`18`), `keyword:Enchant:Creature` (`16`), `attribute:Solved` (`15`) |
| **10. Other Per-API Parameters** | 1,044 | 434 | `param:DealDamage.ExcessSVar` (`22`), `param:Branch.BranchConditionSVar` (`20`), `param:Effect.Boon` (`20`), `param:Effect.ExileOnMoved.Stack` (`19`) |

---

## P3 — Silent Runtime Quality (`Train T`) & Webatrice Client (`Train U`)

See [[Remaining-Slices]] §§4–5 and [[plan-webatrice-ux-polish]] §6 for full specs:
- **Train T (`autotrice`, independent):** **`T1a`** (layer-computed effective types in `server_combat.cpp`, commander combat Infect, `cmdDealCombatDamage` during open damage choices), **`T2`** (stolen-card cast triggers/storm/restrictions/modes/undo, object-ID control-change undo, Madness/exile cast triggers), **`T3`** (`Partner with` ETB tutor, ~52 faces), **`T4`** (targeted Venture / Undercity rooms, ~45 faces), **`T5`** (DFC Saga final-chapter transform, ~42 faces).
- **Train U (`webatrice/main`):** **`U1`** (storage-land X picker + restricted-mana tooltips), **`U3`** (unified cost panel), **`U4`** (single docked decision queue in `ActionRail`), **`U5`** (shared multi-zone ability list with `ability_key`/`player_id`/`x`/`unearth`), **`U6`** (server-driven min/max/divide targeting mode), **`U7`** (clean drag gesture split), **`U8`** (selected-permanent quick-action bar), **`U9`** (replay seek tests for rules events).

---

## P4 — Needs Re-Scope or Prerequisite Verification First

Inspect `commander-rules` at `95cb3d6bb` before picking up (details in [[Remaining-Slices]] §3): `N2-rest` (after `Q2c`), `H4b` (check 7 `CS3`-enabled `Branch` cards), `J2b` (check if only command-zone `Continuous` statics remain), `E6-rest` (server/proto `PICK_TEXT` for `NameCard`), `I2-rest` (`count_expr.*` player counter), `F3-8` (re-check 5 `Phase`-mode `DelayedTrigger` cards after `#1657`/`#1662`), `DR2j-rest`, and `P3b`.

---

## P5 — Explicit Cutoff (Long Tail & Shelved)

- **Long tail:** low-frequency single-set mechanics (`trigger:Mutates` `32` — skipped; `attribute:Solved` `15`, `TwoPiles` `13`, `Airbend` `12`, `VillainousChoice` `12`, `Cloak` `10`) and `< 10–20` card parameter tails.
- **Shelved non-Commander (`791` faces at `95cb3d6bb`):** Planechase (`ChaosEnsues` `158`, `PlaneswalkedTo` `58`), Alchemy (`Perpetual` `124`, `makecard:name` `67`, `Specializes` `42`, `MakeCard.DefinedName` `41`, `Draft` `39`), Archenemy (`SetInMotion` `84`), Un-sets (`Bookkeeping` `58`, `CrankContraption` `45`, Stickers/Attractions), Ante/Subgame.
- **Separate non-rules epics:** Auth enforcement (`cockatrice-commander#771`–`#779`), Proxy art uploads (`webatrice#277`).

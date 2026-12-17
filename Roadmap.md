# Commander Rules Automation Roadmap

> Updated 2026-12-17 (`commander-rules` `efe9e2279`, PR `#1673`; last coverage regen at `53a5eb8c8`, PR `#1573`). See `cockatrice-plans/pillar-trains-plan-3.md` for file-disjoint train ownership, `[[Still-Manual]]` for silent gameplay gaps, `[[remaining-blockers-full]]` for the full tag breakdown, and `[[deck-audit]]` for priority deck coverage.

## Where We Are Today
- **Last measured coverage baseline (`53a5eb8c8`, PR `#1573`):** **`79.1%`** (`28,068 / 35,471` faces full), **`65 / 65` (`100%`)** priority commanders full, `6,598` real Commander-eligible blocked faces + `805` shelved.
- **102 PRs (`#1574`–`#1673`) merged since that regen** — completing all of Phase 0 (`37` C++ + `3` Webatrice slices), nearly all of Phase 1 (`R1`, `P1a–c`, `P2a`, `Q1a–c`, `S1a–b`), `Continuous` statics (`R2a–c`), triggers (`P3a/c/d`), choices & NameCard (`Q3a–c` + webatrice `U2` `#385`), costs/`UnlessCost` (`S3a–b`), `Repeat`/`RepeatEach` (`Q4`), Copy/Clone (`Q5a–b`), Pump/Tokens/Draw (`S4a`, `S4b1–2`, `S4c2`), residual `Defined$` & grants (`P4a–b`, `R4b`), Battles (`T1b`), and Megamorph/Morph (`T6`).
- **Housekeeping due:** run `regen-coverage.sh` + prune `[[Still-Manual]]` once the `11` remaining queued C++ slices drain.

---

## Remaining Engine Work (Outside the Long Tail)

### In Flight / Queued (`11` C++ slices in `overnight-queue.json`)
- **`P2b` *(PR `#1666` open)*:** computed token amounts and memory counts (`62` cards).
- **`R3b2` *(running)*:** `Play` effect remembered, `Valid`, `source`, and `Controller` forms (`64` cards).
- **`R4a` *(running)*:** `Effect` `SetChosenNumber`, `Boon`, and `ExileOnMoved` (`67` cards).
- **`Q2b–d` *(pending — `ChangeZone` sweep)*:**
  - `Q2b`: `Defined` moves out of the library and two-zone hidden picks (`59` cards).
  - `Q2c`: `Effect` self-exile from the command zone and `ExileFaceDown` moves (`67` cards).
  - `Q2d`: `ChangeZone` `AttachedTo`, `GainControl` from hidden zones, counters on exiled cards (`71` cards + silent decayed/exalted keyword counters).
- **`S2a–c` *(pending — Replacements sweep)*:**
  - `S2a1`: `Moved` replacements with named exile/shuffle bodies (`51` cards).
  - `S2a2`: structural `Moved` bodies on entering (`53` cards).
  - `S2b`: `DamageDone` redirect-to-self and doubling bodies (`41` cards).
  - `S2c`: conditional can't-be-countered, `NoPrevention$ True`, and enter-tapped timeout default (`17` cards + silent).
- **`S4c1` *(pending)*:** `DealDamage` excess damage, printed damage keywords (`Lifelink`/`Infect`/`Wither`/`Deathtouch`) in Fight/DealDamage, phantom counter-removal (`28` cards + silent).

### Quarantined — Recheck After Regen (`3` Plan-3 items)
- **`Q2a`:** `ChangeZone` other players' picks (`DefinedPlayer`/`Chooser`) and `ChangeZoneAll` player `Defined` (`45` cards — infra failure, retry).
- **`Q1b-rest`:** remaining negated & `shares<Attr>` selector forms (blocked on shared `effect_support.cpp` claim).
- **`P3b`:** `Static$ True` triggers on other events (premise mismatch — re-scope after fresh regen).

---

## Remaining Silent Runtime Quality & Standalone Mechanics (`Train T`, unqueued)
- **`T1a` (Combat correctness):** layer-computed effective types in `server_combat.cpp` instead of printed types, commander combat **Infect**, and `cmdDealCombatDamage` during open damage choices.
- **`T2` (Cross-player casting, theft & undo):** stolen-card cast triggers/storm/restrictions/undo, object-ID control-change undo, and Madness/exile cast triggers.
- **`T3`:** `Partner with` ETB tutor (`~52` faces).
- **`T4`:** targeted Venture / Undercity dungeon rooms (`~45` faces).
- **`T5`:** double-faced Saga final-chapter transform (`~42` faces).

---

## Remaining Webatrice Client (`Train U`, `webatrice` repo)
- **Open PRs:** `#387` (emblems & lasting effects in turn bar, `cockatrice-commander#1225`), `#388` (sort hand by type without imported card DB, `cockatrice-commander#1227`).
- **`U1`:** storage-land X picker in the Web mana dialog (`~14`) + restricted-mana pool tooltips.
- **Webatrice consolidation and reach (`U3–U9`, `plan-webatrice-ux-polish.md` §6):** the client has several overlapping surfaces for the same job, and some server features have no way in from webatrice. The slices, in order:
  - `U3` one cost panel, so each ability has a single "Activate" entry instead of two.
  - `U4` one docked place for every question the game asks.
  - `U5` one ability list per card in every zone. It covers hand, graveyard, exile and command-zone activation, granted abilities (`ability_key`), `player_id`, `x` and `unearth`; the client never sends these today.
  - `U6` a targeting mode driven by the server, with minimum and maximum targets, dividing, and targets chosen before casting.
  - `U7` the drag gesture split by meaning when automation is on.
  - `U8` a quick-action bar on your selected permanent, built on the `U5` ability list.
  - `U9` replay tests that seek back and forth across stack, combat, damage, active-face and counter-type events (none exist today).

---

## Remaining Train Map (`pillar-trains-plan-3.md`, Zero File Overlaps)

| Train | What Remains |
|---|---|
| **P** | `P2b` (PR `#1666` open) + `P3b` (recheck after regen) |
| **Q** | `Q2b–d` (pending) + `Q2a` / `Q1b-rest` (recheck after regen) |
| **R** | `R3b2` & `R4a` (running) |
| **S** | `S2a1`, `S2a2`, `S2b`, `S2c`, `S4c1` (pending) |
| **T** | Silent runtime & standalone mechanics (`T1a`, `T2`, `T3–T5`, unqueued) |
| **U** | Webatrice client (`#387`–`#388` open, `U1`, `U3–U9`) |

---

## Explicit Cutoff — Left in the Long Tail & Shelved
- **Long tail (`~1,536` real faces across `896` tags at `53a5eb8c8`):** single-set / niche mechanics (`Mutates` `32` — skipped; `attribute:Solved` `15`; `TwoPiles` `13`; `Airbend` `12`; `VillainousChoice` `12`; `Cloak` `10`; `ControlPlayer` `8`) and 1–20 card per-API parameter leftovers.
- **Shelved non-Commander (`805` faces):** Alchemy (`Perpetual`/`Conjure`/`Seek`/`Specialize`), Planechase, Archenemy, Un-sets (`Stickers`/`Attractions`/`Contraptions`), Ante.

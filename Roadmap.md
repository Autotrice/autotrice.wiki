# Commander Rules Automation Roadmap

> **Status 2026-12-19:** almost every slice on this page has merged into `develop` since it was written. Live status and the next work are tracked in GitHub issues: [roadmap tracker #1897](https://github.com/Autotrice/autotrice/issues/1897) (sub-issues [#1894](https://github.com/Autotrice/autotrice/issues/1894) wiki refresh, [#1895](https://github.com/Autotrice/autotrice/issues/1895) T2 cast-undo leftover, [#1896](https://github.com/Autotrice/autotrice/issues/1896) next trains). Auth epic: [autotrice-web#316](https://github.com/Autotrice/autotrice-web/issues/316). Versioning: [autotrice-web#552](https://github.com/Autotrice/autotrice-web/issues/552), [#550](https://github.com/Autotrice/autotrice-web/issues/550).

> Updated 2026-12-17 (`commander-rules` `95cb3d6bb`, PR `#1677`). See **[[Coverage-Overview]]** for full metrics, **[[Remaining-Slices]]** for collaborator slice specs, file lanes, and dependencies, `[[Still-Manual]]` for silent gameplay gaps, `[[remaining-blockers-full]]` for the full tag breakdown, and `[[deck-audit]]` for priority deck coverage.

## Where We Are Today
- **Latest measured coverage (`95cb3d6bb`, PR `#1677`):** **`80.8%`** (`28,667 / 35,471` faces full, `+599` / `+1.7 pts` vs `53a5eb8c8`), **`65 / 65` (`100%`)** priority commanders full (`5,972 / 6,720` weighted deck-slots full / `88.9%`), **`6,013`** real Commander-eligible blocked faces + **`791`** shelved.
- **What just landed (`#1574`–`#1677`):** Phase 0 (`37` C++ + `3` Webatrice slices), nearly all of Phase 1 (`R1`, `P1a–c`, `P2a–b` `#1666`, `Q1a–c`, `S1a–b`), `Continuous` statics (`R2a–c`), triggers (`P3a/c/d`), `MayPlay`/`Play` & `Effect` partial forms (`R3a1`, `R3b1–2` `#1674`, `R4a` `#1675`, `R4b`), choices & NameCard (`Q3a–c` + webatrice `U2` `#385`), costs/`UnlessCost` (`S3a–b`), `Repeat`/`RepeatEach` (`Q4`), Copy/Clone (`Q5a–b`), Pump/Tokens/Draw (`S4a`, `S4b1–2`, `S4c2`), residual `Defined$` (`P4a–b`), Battles (`T1b`), and Megamorph/Morph (`T6`).
- **Housekeeping due:** the automated `overnight-queue.json` pending backlog has been dequeued for manual/collaborator pickup; open a `COV-REGEN` PR (`regen-coverage.sh --open-pr`) to check `docs/forge-coverage.md` into `commander-rules` and prune `[[Still-Manual]]`.

---

## Remaining Engine Work (Outside the Long Tail)

See **[[Remaining-Slices]]** for detailed scope, card examples, expected files, dependencies, and test plans for every item below.

### Open PRs Ready to Review / Finish
- **`fix-base-red-rest-20261217` *(`autotrice#1650`, draft, `CONFLICTING`)*:** remaining stale tests from `#1641` (batches 1–2) — needs rebase and test run.
- **`smtp-registration-email` *(`autotrice#1678`, open)*:** Registration e-mail: Autotrice wording and Google Workspace setup (`#771`).

### Ready for Collaborators (Dequeued C++ Slices — see [[Remaining-Slices]])
- **`Q2a–d` *(`ChangeZone` sweep — sequential)*:**
  - `Q2a`: `ChangeZone` other players' picks (`DefinedPlayer`/`Chooser`) and `ChangeZoneAll` player `Defined` (`45` cards — stopped only by a transient Windows CMake/Ninja generate error).
  - `Q2b` *(after `Q2a`)*: `Defined` moves out of the library and caster two-zone hidden picks (`59` cards).
  - `Q2c` *(after `Q2b`)*: `Effect` self-exile from the command zone and `ExileFaceDown` moves (`67` cards).
  - `Q2d` *(after `Q2c`)*: `ChangeZone` `AttachedTo`, `GainControl` from hidden zones, counters on exiled cards (`71` cards).
- **`Q1b-rest` *(independent)*:** `TriggeredCard` / `TriggeredAttacker` / `TriggeredNewCard` / `TriggeredTarget` as `ValidSelector` properties inside offered-trigger resolution (`12` cards; `effect_support.*` is now free).
- **`R3b2-rest` *(independent continuation of `#1674`)*:** remaining `Play` `Controller$` pool/copy/targeted casts (`15` cards) and general `Valid$` zone-pool forms (`23` cards).
- **`R4a-rest` *(independent continuation of `#1675`)*:** `Effect` `Boon$ True` one-shot delayed triggers (`21` cards) and `ExileOnMoved$ Stack` / nothing-remembered Effect endings (`25` cards).
- **`P2b-rest` *(independent continuation of `#1666`, which landed only `TriggerCount$Result`/`ScryNum`)*:** `Count$Imprinted` (`3` cards), `Exiled$Card*` cost memory (`11`), `ExcessSVar` on DealDamage (`24`, overlaps `S4c1`), `TriggerObjectsAttackers$Valid` (`2`), `Count$Emerged` (`1`), remaining `Token.TokenAmount` heads, and `TriggerCount$Result` on `RolledDieOnce`.
- **`S2a–c` & `S4c1` *(`P2b` `#1666` merged — ready now, sequential)*:**
  - `S2a1`: `Moved` replacements with named exile/shuffle bodies (`51` cards).
  - `S2a2` *(after `S2a1`)*: structural `Moved` bodies on entering (`53` cards).
  - `S2b` *(after `S2a2`)*: `DamageDone` redirect-to-self and doubling bodies (`41` cards).
  - `S2c` *(after `S2b`)*: conditional can't-be-countered, `NoPrevention$ True`, and enter-tapped timeout default (`17` cards + silent).
  - `S4c1` *(after `S2c`)*: `DealDamage` excess damage, printed damage keywords (`Lifelink`/`Infect`/`Wither`/`Deathtouch`) in Fight/DealDamage, phantom counter-removal (`28` cards + silent).
- **`E1-rest2` *(cleanup/verification)*:** check what remains of `valid:Player` handlers, `ControlledBy Spawner>...`, `valid:You`, and server resolve tests after `#1398`.

### Needs Re-Scope, Coverage Probe, or Prerequisite First (see [[Remaining-Slices]])
- **`N2-rest`** (`NameCard` hidden picks/multi-origin — pick up after `Q2c`), **`H4b`** (re-check 7 `alt-cost-paid`/mana-source `Branch` cards after `CS3` `#1579`), **`J2b`** (re-check command-zone `Continuous` statics after `#1651`/`#1658`/`#1663`), **`E6-rest`** (server+proto `PICK_TEXT` for `NameCard`; Webatrice `U2` `#385` already merged), **`I2-rest`** (1 card — *Lumbering Megasloth* player-counter count in `count_expr.*`), **`F3-8`** (re-scope to 5 `Phase`-mode `DelayedTrigger` cards after checking `#1657`/`#1662`), **`DR2j-rest`** (0 sole blockers, unbuilt prerequisites), and **`P3b`** (`Static$ True` triggers — re-probe sole blockers after coverage regen).

---

## Remaining Silent Runtime Quality & Standalone Mechanics (`Train T`, unqueued)
- **`T1a` (Combat correctness):** layer-computed effective types in `server_combat.cpp` instead of printed types, commander combat **Infect**, and `cmdDealCombatDamage` during open damage choices.
- **`T2` (Cross-player casting, theft & undo):** stolen-card cast triggers/storm/restrictions/undo, object-ID control-change undo, and Madness/exile cast triggers.
- **`T3`:** `Partner with` ETB tutor (`~52` faces).
- **`T4`:** targeted Venture / Undercity dungeon rooms (`~45` faces).
- **`T5`:** double-faced Saga final-chapter transform (`~42` faces).

---

## Remaining Webatrice Client (`Train U`, `webatrice` repo)
- **Open PRs:** `#387` (emblems & lasting effects in turn bar, `cockatrice-commander#1225`), `#388` (sort hand by type without imported card DB, `cockatrice-commander#1227`), `#389` (get the Web Tests baseline green).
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

## Remaining Train Map (Zero File Overlaps — details in [[Remaining-Slices]])

| Train | What Remains |
|---|---|
| **P** | `P2b-rest` / `P3b` / `H4b` / `F3-8` / `DR2j-rest` (re-scope; `P2b` partially merged in `#1666`) |
| **Q** | `Q2a`–`Q2d`, `Q1b-rest`, `E1-rest2` + re-scoped `N2-rest` / `E6-rest` |
| **R** | `R3b2-rest`, `R4a-rest` + re-check `J2b` |
| **S** | `S2a1`, `S2a2`, `S2b`, `S2c`, `S4c1` (unblocked now that `#1666` merged) + re-check `I2-rest` |
| **T** | Silent runtime & standalone mechanics (`T1a`, `T2`, `T3–T5`, unqueued) |
| **U** | Webatrice client (`#387`–`#389` open, `U1`, `U3–U9`) |

---

## Explicit Cutoff — Left in the Long Tail & Shelved
- **Long tail (`~1,536` real faces across `896` tags at `53a5eb8c8`):** single-set / niche mechanics (`Mutates` `32` — skipped; `attribute:Solved` `15`; `TwoPiles` `13`; `Airbend` `12`; `VillainousChoice` `12`; `Cloak` `10`; `ControlPlayer` `8`) and 1–20 card per-API parameter leftovers.
- **Shelved non-Commander (`805` faces):** Alchemy (`Perpetual`/`Conjure`/`Seek`/`Specialize`), Planechase, Archenemy, Un-sets (`Stickers`/`Attractions`/`Contraptions`), Ante.

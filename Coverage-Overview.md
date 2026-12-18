# Coverage Overview

Human-readable summary of card automation across `DanFLewis/autotrice` (`commander-rules`).

> **Latest Baseline (`95cb3d6bb`, PR `#1677`, 2026-12-17):** **`28,667 / 35,471`** faces fully automated (**`80.8%`**), `27,961` with anything automated (`78.8%`). Priority decks (`73` deduplicated: `22` submitted + `51` seed) hit **`65 / 65` commanders full (`100%`)**, with **`5,972 / 6,720` weighted deck-slots full (`88.9%`)**.

---

## 1. Latest Full Baseline (`95cb3d6bb`, PR `#1677`)

### All Magic Cards (`34,482` cards / `35,471` faces)

| Metric | Count | Share | Delta vs `53a5eb8c8` (`#1573`) |
|---|---:|---:|---:|
| **Fully automated** | **28,667** | **80.8%** | **+599 (+1.7 pts)** |
| **Partly automated** | **1,684** | **4.7%** | -128 (-0.4 pts) |
| **Manual** | **5,120** | **14.4%** | -471 (-1.4 pts) |
| **Anything automated** | **27,961** | **78.8%** | **+471 (+1.3 pts)** |
| **Faces with abilities, all automated** | **26,283** | **74.1%** | **+599 (+1.7 pts)** |
| **Abilities supported** | **30,470 / 37,214** | **81.9%** | **+630 (+1.7 pts)** |
| **Spell abilities (`SP$`) supported** | **6,196 / 7,774** | **79.7%** | **+169 (+2.2 pts)** |
| **Vanilla / no-ability faces** | 2,384 | 6.7% | — |
| **Vetoed by static/replacement** | 1,211 | 3.4% | -65 (-0.2 pts) |

*Note:* `14,395 / 14,577` `ValidTgts$` values (`98.8%`) also parse as supported selectors in the informational audit (`182` unsupported).

### Historical Progress Milestones (`commander-rules`)

| Milestone | Commit / PR | Faces Full | Commanders Full | Weighted 73-Deck Full | Key Additions |
|---|---|---:|---:|---:|---|
| **Baseline (Dec 11)** | `4a120c029` (`#871`) | `24,645 / 35,471` (`69.5%`) | `60 / 65` (`92.3%`) | `5,325 / 6,720` (`79.2%`) | Early Wave 19 baseline (`24 / 24` submitted commanders full) |
| **Mid-Wave (Dec 17)** | `53a5eb8c8` (`#1573`) | `28,068 / 35,471` (`79.1%`) | **`65 / 65` (`100%`)** | `5,908 / 6,720` (`87.9%`) | Waves 19–24 + Train Phase 0 start (`+3,423` full faces) |
| **Current (Dec 17)** | **`95cb3d6bb` (`#1677`)** | **`28,667 / 35,471` (`80.8%`)** | **`65 / 65` (`100%`)** | **`5,972 / 6,720` (`88.9%`)** | Phase 0 + Trains `P`/`Q`/`R`/`S` + Battles (`T1b`) + Morph (`T6`) |

See **[[Roadmap]]** and **[[Remaining-Slices]]** for what remains (`Q2a–d`, `R3b2-rest`, `R4a-rest`, `S2a–c`, `S4c1`, `Train T`, and Webatrice `Train U`).

### Priority Commander Decks (`73` deduplicated decks: `22` submitted + `51` seed — [[deck-audit]])

| Metric | Count | Share |
|---|---:|---:|
| **Unique commanders full** | **65 / 65** | **100.0%** *(24 / 24 submitted FULL; 0 partial, 0 manual)* |
| **Weighted deck-slots full** | **5,972 / 6,720** | **88.9%** |
| **Weighted deck-slots partial** | 260 / 6,720 | 3.9% |
| **Weighted deck-slots manual** | 488 / 6,720 | 7.3% |
| **Unique non-basic cards full** | **2,497 / 3,018** | **82.7%** *(175 partial / 346 manual; 5 not in cardsfolder)* |

---

## 2. Plain-English Glossary

- **Full:** Every scripted rule on the card face is supported by `checkSupport`; the server automates the whole card.
- **Partial:** Some abilities automate while others fall back to manual play (for example, the main spell automates while a flashback or static rider is still manual).
- **Manual:** The card has scripted rules that are currently blocked; players resolve it by hand as in standard Cockatrice.
- **Still-Manual:** A card marked Full/Partial in `forge_coverage_test` that still has an unimplemented secondary behavior logged in [[Still-Manual]].

---

## 3. Architectural Breakdown of Remaining Blockers (`95cb3d6bb`)

Out of **`6,804`** blocked faces: **`791`** are strictly non-Commander/shelved formats (Alchemy `Perpetual`/`Conjure`/`Seek`/`Specialize`, Planechase `ChaosEnsues`, Archenemy `SetInMotion`, Un-sets `Contraptions`/`Stickers`, Ante, `Draft`, `Bookkeeping`), leaving **`6,013` real Commander-eligible blocked faces** (`3,513` sole-blocker / `58.4%` + `2,500` multi-blocker across **`4,145`** distinct rules).

Cross-cutting engine pillars **01–08** touch **`5,267 / 6,013` (`87.6%`)** of real blocked faces and **completely clear `4,363 / 6,013` (`72.6%`)** without adding any new niche `api:*`. Distinct unimplemented APIs (`09`) are only **`215`** sole faces (`3.6%`).

| Architectural Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Top 4 Tags |
|---|---:|---:|---:|---|
| **01. Condition & Activation Timing Gates** | 639 | 234 | 282 | `trigger-param:Phase.IsPresent` (40), `static-param:Continuous.IsPresent` (35), `trigger-param:Phase.CheckSVar` (32), `trigger-param:SpellCast.Static` (31) |
| **02. Context: Remembered / LKI / Triggered** | 1,184 | 474 | 632 | `replacement:remembered` (83), `trigger:remembered` (38), `param:Play.nothing-remembered` (25), `param:ChangeZone.RememberChanged` (24) |
| **03. Continuous, Layers, Durations & Grants** | 614 | 262 | 201 | `static:mode.Continuous` (53), `static-param:Continuous.AddTrigger` (43), `static-param:Continuous.EffectZone` (39), `param:Pump.PumpZone` (25) |
| **04. Subjects, Selectors & Targets** | 1,439 | 719 | 835 | `param:ChangeZone.DefinedPlayer` (52), `targets:none` (52), `valid:Player` (42), `param:ChangeZoneAll.Defined` (26) |
| **05. Expressions, Counts & Amounts** | 411 | 228 | 175 | `expr:Token.TokenAmount` (26), `expr:ChangeZone.ChangeNum` (15), `zone:ChangeZone.ChangeNum` (13), `count:AffectedX` (9) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 747 | 310 | 233 | `param:ChangeZone.ChangeType` (48), `param:ChangeZone.Hidden` (39), `zone:ChangeZone.Origin.Command` (39), `param:ChangeZone.GainControl` (31) |
| **07. Triggers, Replacements & Delayed** | 1,035 | 683 | 480 | `trigger:Mutates` (32), `replacement:prevent:ValidTarget` (21), `replacement:Moved.Exile` (20), `replacement:Counter` (16) |
| **08. Costs, Mana, Flow & Other Statics** | 826 | 509 | 431 | `static:combat` (22), `repeat:until.spliced-pass` (20), `static:ReduceCost:cond:Relative` (18), `static:mode.CantRegenerate` (18) |
| **09. Distinct Unimplemented APIs & Mechanics** | 406 | **215** | 171 | `choose:spell-reader` (21), `source:CopySpellAbility` (18), `keyword:Enchant:Creature` (16), `attribute:Solved` (15) |
| **10. Other Per-API Parameters** | 1,044 | 434 | 531 | `param:DealDamage.ExcessSVar` (22), `param:Branch.BranchConditionSVar` (20), `param:Effect.Boon` (20), `param:Effect.ExileOnMoved.Stack` (19) |
| **11. Unclassified** | 313 | 68 | 174 | `Graveyard` (41), `Exile` (37), `Library` (13), `Hand` (13) |

See [[remaining-blockers-full]] for the full pillar tables, cross-API parameter breakdown, and per-tag counts, [[Still-Manual]] for the `372` silent partial-automation items, and [[Remaining-Slices]] / [[Roadmap]] for ready-to-claim collaborator work.

---

## 4. How to Regenerate Coverage

Run the zero-LLM script (do **not** spend LLM tokens on coverage regens):
```bash
bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr
```
This refreshes `seam-map.md`, builds and runs `forge_coverage_test` in `cockatrice-cov-regen`, updates `docs/forge-coverage.md` and `coverage-blockers.md`, regenerates `remaining-blockers-full.md` via `gen-remaining-blockers.py`, and optionally opens a `COV-REGEN` PR. To refresh [[deck-audit]], run:
```bash
DECK_AUDIT_REPORT=C:/Users/Dan/projects/cockatrice-commander.wiki/deck-audit.md \
  bash C:/Users/Dan/projects/cockatrice-plans/quiet-test.sh C:/Users/Dan/projects/cockatrice-cov-regen deck_audit_driver
```

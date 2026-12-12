# Coverage Overview

Human-readable summary of card automation across `DanFLewis/cockatrice-commander`.

> **Latest Baseline (`4a120c029`, PR `#871`, 2026-12-11):** `24,645 / 35,471` faces fully automated (**`69.5%`**), `24,555` with anything automated (`69.2%`). Priority decks (`73` deduplicated: `22` submitted + `51` seed) hit **`60 / 65`** commanders full (**`92.3%`**, **`24 / 24` submitted FULL!**).

---

## 1. Latest Full Baseline (`4a120c029`)

### All Magic Cards (`34,482` cards / `35,471` faces)

| Metric | Count | Share | Delta vs `e3d0f6ee8` |
|---|---:|---:|---:|
| **Fully automated** | **24,645** | **69.5%** | **+233 (+0.7 pts)** |
| **Partly automated** | **2,341** | **6.6%** | -58 (-0.2 pts) |
| **Manual** | **8,485** | **23.9%** | -175 (-0.5 pts) |
| **Anything automated** | **24,555** | **69.2%** | **+175 (+0.5 pts)** |
| **Abilities supported** | 26,198 / 36,875 | 71.0% | +228 (+0.6 pts) |
| **Spell abilities (`SP$`)** | 5,218 / 7,774 | 67.1% | +43 (+0.5 pts) |
| **Vanilla / no-ability faces** | 2,398 | 6.8% | — |
| **Vetoed by static/replacement** | 2,056 | 5.8% | -54 |

### Multi-Wave Projected Trajectory (`4a120c029` $\rightarrow$ Wave 23, Collapsed-Seam Roadmap)

| Wave | Plan | Slices | Projected Faces Full | Delta | Submitted / All-73 Decks | Real Blocked Left | Priority Milestone |
|---|---|---:|---:|---:|---|---:|---|
| **Baseline** | `#871` (`4a120c029`) | — | `24,645 / 35,471` (`69.5%`) | — | `82.2%` / `81.0%` | `9,992` | `60 / 65` commanders (`24 / 24` submitted full) |
| **Wave 19 + In-Flight** | [[wave19-plan]] | 16 + 6 WT | `25,284` (`71.3%`) | `+639` | `83.2%` / `81.9%` | `9,333` | `#727`/`#743`/`#270`/`#660`/`#545`, *Magus Lucea Kane* (`61/65`), `ActivationLimit`/`AtEOT` |
| **Wave 20** | [[wave20-plan]] | 16 | `26,426` (`74.5%`) | `+1,142` | `85.6%` / `84.2%` | `8,191` | **`65 / 65` (100%) commanders**, `Prepared` (`#638`/`#639`), hidden selector & cross-API giants |
| **Wave 21** | [[wave21-plan]] | 16 | `27,482` (`77.5%`) | `+1,056` | `87.8%` / `86.1%` | `7,135` | Generic `Continuous.AddAbility`/`AddKeyword`, `targets:none`, `ChangeZone` sweep, `Panharmonicon` |
| **Wave 22** | [[wave22-plan]] | 15 | `28,313` (`79.8%`) | `+831` | **`90.0%`** / `87.6%` | `6,304` | Generic `ReplaceWith$` engine (*Abundance*/*Chekov*), *Mana Drain*/*Sylvan Library*, Imprint, `Play`/Clones |
| **Wave 23** | [[wave23-plan]] | 13 | **`28,696` (`80.9%`)** | `+383` | **`91.7%` / `89.4%`** | `5,921` | *Takenuma*/*Crawlspace*/*Nykthos*/*The Ozolith* staples, `Still-Manual` Madness/Foretell, Web UX |
| **Wave 24** | [[wave24-plan]] | 14 | `~28,696` *(silent gaps)* | — | *(partial $\rightarrow$ full quality)* | — | `Still-Manual` burn-down: `RestrictValid$` mana, `MayPlay` costs, Disguise Ward, Finality, Ninjutsu, reconnect sync |

### Priority Commander Decks (`73` deduplicated decks: `22` submitted + `51` seed — `[[deck-audit]]`)

| Metric | Count | Share |
|---|---:|---:|
| **Unique commanders full** | **60 / 65** | **92.3%** *(24 / 24 submitted FULL; 5 seed remaining)* |
| **Weighted deck-slots full** | **5,325 / 6,720** | **79.2%** |
| **Weighted deck-slots partial** | 460 / 6,720 | 6.8% |
| **Weighted deck-slots manual** | 935 / 6,720 | 13.9% |
| **Unique non-basic cards full** | **2,104 / 3,018** | **69.7%** *(276 partial / 638 manual)* |

---

## 2. Plain-English Glossary

- **Full:** Every scripted rule on the card face is supported by `checkSupport`; the server automates the whole card.
- **Partial:** Some abilities automate while others fall back to manual play (for example, the main spell automates while a flashback or static rider is still manual).
- **Manual:** The card has scripted rules that are currently blocked; players resolve it by hand as in standard Cockatrice.
- **Still-Manual:** A card marked Full/Partial in `forge_coverage_test` that still has an unimplemented secondary behavior logged in `[[Still-Manual]]`.

---

## 3. Architectural Breakdown of Remaining Blockers (`e3d0f6ee8`)

Out of `11,059` blocked faces: **`834` (`7.5%`)** are strictly non-Commander/shelved formats (Alchemy `Perpetual`/`Conjure`/`Seek`, Planechase `ChaosEnsues`, Archenemy `SetInMotion`, Un-sets, Ante, `Bookkeeping`), leaving **`10,225` real Commander-eligible blocked faces**.

**91.5% (`9,357 / 10,225`)** of real blocked faces touch **8 cross-cutting engine pillars**, and **73.2% (`7,486 / 10,225`)** flip completely to Full from those 8 pillars alone (only `290` sole faces / `2.8%` require distinct unimplemented `api:*` mechanics):

| Architectural Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Primary Bottleneck |
|---|---:|---:|---:|---|
| **04. Subjects, Selectors & Targets** | 3,351 | 1,413 | 1,335 | `targets:none` (`316`), `valid:Player` (`117`), `targets:many` (`82`), `param:ChangeZone.Chooser` (`79`) |
| **02. Context: Remembered / LKI / Triggered** | 1,889 | 617 | 694 | `replacement:remembered` (`112`), `trigger:remembered` (`100`), `Play.nothing-remembered` (`56`), `ImmediateTrigger.RememberObjects` (`46`) |
| **07. Triggers, Replacements & Delayed** | 1,565 | 867 | 526 | `replacement:Untap` (`43`), `delayed:ability-line` (`42`), `AbilityCast.ValidSA` (`41`), `SpellCast.ValidSA` (`38`) |
| **03. Continuous, Layers, Durations & Grants** | 1,558 | 610 | 251 | `Continuous.AddKeyword` (`148`), `Continuous.EffectZone` (`110`), `static:mode.Continuous` (`103`), `Continuous.AddTrigger` (`97`) |
| **01. Condition & Activation Timing Gates** | 1,387 | 462 | 394 | `Continuous.Condition` (`81`), `Phase.IsPresent` (`66`), `Continuous.CheckSVar` (`64`), `Continuous.IsPresent` (`57`) |
| **08. Costs, Mana, Flow & Other Statics** | 1,337 | 754 | 521 | `param:SubAbility` (`42`), `static:OptionalCost` (`40`), `static:combat` (`39`), `static:mode.CantBeCast` (`30`) |
| **06. Zone-Move, Hidden Search & Play-Exile** | 1,301 | 418 | 259 | `ChangeZone.ChangeType` (`119`), `ChangeZone.Hidden` (`82`), `Origin.Library` (`72`), `Origin.Exile` (`64`) |
| **05. Expressions, Counts & Amounts** | 759 | 344 | 184 | `expr:ChangeZone.ChangeNum` (`66`), `expr:Token.TokenAmount` (`53`), `DividedAsYouChoose` (`27`), `LibraryPosition` (`27`) |
| **09. Distinct Unimplemented APIs & Mechanics** | 997 | **290** | 263 | Long tail (`ChooseSource` `64`, `NameCard` `53`, `Prepared` `39`, `ChooseNumber` `39`) |

See `[[remaining-blockers-full]]` for the full pillar tables, cross-API parameter diagnostic audit, and rule list, `[[wave19-plan]]`..`[[wave24-plan]]` for the 6-wave roadmap addressing them, and `[[Current-Priorities]]` for live execution status.

---

## 4. How to Regenerate Coverage

Run the zero-LLM script (do **not** spend Claude or Antigravity LLM tokens on coverage regens):
```bash
bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr
```
This refreshes `seam-map.md`, builds and runs `forge_coverage_test` in `cockatrice-cov-regen`, updates `docs/forge-coverage.md` and `coverage-blockers.md`, regenerates `remaining-blockers-full.md` via `gen-remaining-blockers.py`, and optionally opens a `COV-REGEN` PR.

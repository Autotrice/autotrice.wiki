# Coverage Overview

Human-readable summary of card automation across `DanFLewis/cockatrice-commander`.

> **Latest Baseline (`09f9de5fc`, 2026-12-09):** `23,517 / 35,471` faces fully automated (**`66.3%`**), `23,680` with anything automated (**`66.8%`**). Priority decks (`68` deduplicated: `17` submitted + `51` seed) hit **`49 / 60`** commanders full and **`78.1%`** weighted deck-slots full.
> **Note (2026-12-10):** Waves 15–18 (`#673`–`#735`) have merged since this full audit snapshot (an intermediate local regen at `1aa48ea24` already reached `23,880 / 35,471` = `67.3%` anything automated, `21,347` = `60.2%` all-automated abilities). Run `regen-coverage.sh` + `deck_audit_driver` to refresh the tables below.

---

## 1. Latest Full Baseline (`09f9de5fc`)

### All Magic Cards (`34,482` cards / `35,471` faces)

| Metric | Count | Share | Delta vs `f97208904` |
|---|---:|---:|---:|
| **Fully automated** | **23,517** | **66.3%** | **+988 (+2.8 pts)** |
| **Partly automated** | **2,594** | **7.3%** | -121 (-0.4 pts) |
| **Manual** | **9,360** | **26.4%** | -867 (-2.4 pts) |
| **Anything automated** | **23,680** | **66.8%** | **+867 (+2.5 pts)** |
| **Abilities supported** | 24,972 / 36,850 | 67.8% | +1,022 (+2.8 pts) |
| **Spell abilities (`SP$`)** | 5,025 / 7,774 | 64.6% | +198 (+2.5 pts) |
| **Vanilla / no-ability faces** | 2,398 | 6.8% | — |
| **Vetoed by static/replacement** | 2,214 | 6.2% | -243 |

### Priority Commander Decks (`68` deduplicated decks: `17` submitted + `51` seed — `[[deck-audit]]`)

| Metric | Count | Share |
|---|---:|---:|
| **Unique commanders full** | **49 / 60** | **81.7%** *(16 / 19 submitted; 11 remaining)* |
| **Weighted deck-slots full** | **4,893 / 6,265** | **78.1%** |
| **Weighted deck-slots partial** | 462 / 6,265 | 7.4% |
| **Weighted deck-slots manual** | 910 / 6,265 | 14.5% |
| **Unique non-basic cards full** | **1,933 / 2,839** | **68.1%** *(285 partial / 621 manual)* |

---

## 2. Plain-English Glossary

- **Full:** Every scripted rule on the card face is supported by `checkSupport`; the server automates the whole card.
- **Partial:** Some abilities automate while others fall back to manual play (for example, the main spell automates while a flashback or static rider is still manual).
- **Manual:** The card has scripted rules that are currently blocked; players resolve it by hand as in standard Cockatrice.
- **Still-Manual:** A card marked Full/Partial in `forge_coverage_test` that still has an unimplemented secondary behavior logged in `[[Still-Manual]]`.

---

## 3. Architectural Breakdown of Remaining Blockers (`09f9de5fc`)

Out of `11,954` blocked faces: **`828` (`6.9%`)** are strictly non-Commander/shelved formats (Alchemy `Perpetual`/`Conjure`/`Seek`, Planechase `ChaosEnsues`, Archenemy `SetInMotion`, Un-sets, Ante, `Bookkeeping`), leaving **`11,126` real Commander-eligible blocked faces**.

**92.4% (`10,277 / 11,126`)** of real blocked faces touch **8 cross-cutting engine pillars**, and **73.5% (`8,176 / 11,126`)** flip completely to Full from those 8 pillars alone (only `273` sole faces / `2.5%` require distinct unimplemented `api:*` mechanics):

| Architectural Pillar | Real Faces Touched | Sole-Pillar Faces | Distinct Tags Collapsed | Primary Bottleneck |
|---|---:|---:|---:|---|
| **04. Subjects, Selectors & Targets** | 3,420 | 1,323 | 1,300 | `targets:none` (`ChangeZone` implicit `Self`), `valid:Player`, `targets:many`, `TgtZone$` |
| **02. Context: Remembered / LKI / Triggered** | 2,051 | 513 | 661 | Cross-resolve `Server_Card` object memory (`replacement:remembered`, `trigger:remembered`, `Play.nothing-remembered`) |
| **03. Continuous, Layers, Durations & Grants** | 2,024 | 656 | 255 | `static:count` (`EffectStatic` multi/repl), `Continuous` facet composition, `Pump.Duration` |
| **07. Triggers, Replacements & Delayed** | 1,779 | 892 | 529 | `Phase.Phase`/`ValidPlayer`, `trigger:Always`, `replacement:Untap`, `prevent:ValidSource` |
| **01. Condition & Activation Timing Gates** | 1,705 | 606 | 462 | Diagnostic masking (`ConditionCheckSVar`/`ConditionPresent`) + missing `ActivationPhases$`/`PlayerTurn$` |
| **06. Zone-Move, Hidden Search & Play-Exile** | 1,620 | 480 | 265 | `ChangeZone.ChangeType`, `Hidden`, `GainControl`, `DefinedPlayer`, `Origin.Exile` |
| **08. Costs, Mana, Flow & Other Statics** | 1,473 | 769 | 538 | `static:OptionalCost`, `static:combat`, `repeat:ChooseCard.Choices`, `param:SubAbility` |
| **05. Expressions, Counts & Amounts** | 1,133 | 511 | 113 | Signed `+X`/`-X`, `TriggerCount$*`, `Count$ResolvedThisTurn`, `Count$RememberedNumber` |
| **09. Distinct Unimplemented APIs & Mechanics** | 1,023 | **273** | 263 | Long tail (`ChooseSource`, `NameCard`, `ChooseNumber`, `Empower`, `Airbend`, etc.) |

See `[[remaining-blockers-full]]` for the full pillar tables, cross-API parameter diagnostic audit, and rule list, `[[wave15-plan]]` for the 15-slice pillar roadmap addressing them, and `[[Current-Priorities]]` for Waves 15–18 execution progress.

---

## 4. How to Regenerate Coverage

Run the zero-LLM script (do **not** spend Claude or Antigravity LLM tokens on coverage regens):
```bash
bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr
```
This refreshes `seam-map.md`, builds and runs `forge_coverage_test` in `cockatrice-cov-regen`, updates `docs/forge-coverage.md` and `coverage-blockers.md`, regenerates `remaining-blockers-full.md` via `gen-remaining-blockers.py`, and optionally opens a `COV-REGEN` PR.

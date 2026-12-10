# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

> **Full Wiki Audit Baseline (`09f9de5fc`, 2026-12-09):** `23,517 / 35,471` faces full (**`66.3%`**), `11,126` real Commander-eligible blocked faces (`+ 828` shelved). Priority decks (`68` deduplicated): **`49 / 60`** commanders full, **`78.1%`** weighted deck-slots full.
> **Snapshot Status (2026-12-10):** Intermediate local regen (`1aa48ea24`, 05:08 CST) reached **`23,880 / 35,471` (`67.3%` anything automated, `21,347` = `60.2%` all-automated abilities)**, and Waves 15–18 have since merged ~50 PRs through `#735` (fresh `regen-coverage.sh` + `deck_audit_driver` refresh due).

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Open PRs & Active Wave 15–18 Queue
- **Open PRs (2026-12-10):**
  - `#734` (`w18-magar-replacement`: `StaticEffect` grants exile-instead-of-leaving)
  - `#725` (Initiative / Undercity venturing + `Dig WithCounters` — `#637` waits on this)
  - `#672` (draft `valid-selector-monocolor` — leave alone; owns `valid_selector.cpp`)
- **Recent Wave Progress (Waves 15–18):**
  - **Wave 15 (`#673`–`#712`):** *Strefan* lost-life count, *Bumi* extra-combat delayed trigger, *Beamtown* delayed exile, *Aminatou* gain-control direction, blocker root-cause attribution, `EffectStatic` durations, `Phase` intervening-if & `ValidPlayer` gates, `Exploit`, `PersistentMana`, `ChangeZone` self/`DefinedPlayer`/face-down, `DamageSource$` forms.
  - **Wave 16 (`#713`–`#717`):** Token-amount expressions, Magar `StaticEffect$` grants, combat-prevention-to-token (*Inkshield* shape), remembered-token sweeps/pump/attach, `RepeatEach ChooseEach` (*Tragic Arrogance*).
  - **Wave 17 (`#723`–`#724`):** `RepeatEach StartingWith$` turn order, Magar animate-noted-card + copy cast.
  - **Wave 18 & Feature Slices (`#718`, `#726`, `#731`–`#735`):** `KW-OVERLOAD` (`#718`, *Cyclonic Rift*), filter-land mana fix (`#731`), `ChangeType$ EACH` library search (`#732`), extra-phase step triggers (`#733`), Magar exile replacement (`#734`, open), prerelease pools & Swiss pairing (`#726`, `#735`).
- **Immediate Next Queue (`orchestrator-state.md`):**
  1. **Refresh coverage & `[[deck-audit]]`** (`regen-coverage.sh` + `deck_audit_driver` — *Strefan*, *Bumi*, *Beamtown*, and ~50 Wave 15–18 PRs merged since `09f9de5fc`).
  2. **Wave 18 & PR follow-ups:** Magar return-to-hand cost leaves skipping `moveVerdict`/`ChangeZone` (`#734`), `EACH` search from non-library zones (`#732`), `#637` arrowless aura attach target-pick (after `#725` merges), `#692` *Emergent Sequence* overcount.
  3. **Next pillar & commander slices:** *Ojer Axonil* (`ChangeZone TriggeredCard + Transformed`), `ChangeZone.WithCounters`, `Pump.Duration` & `PumpZone$`, remembered tokens read by `Effect`/`DelayedTrigger`/`PutCounterAll`, non-combat prevention-to-token (*Ria Ivor* form), history counts for `Phase CheckSVar`, *Intrepid Paleontologist*, *Yarus* (`TurnFaceUp`), `Continuous.AddTrigger`, `#720` Prerelease follow-ups.
  4. **Parked / lower priority:** *Lorehold* miracle, *Yurlok* `ManaBurn`, *Mendicant* speed, *Magus Lucea Kane* delayed copy.

---

## P2 — Pillar Roadmap Reference (`[[wave15-plan]]`)
- `[[wave15-plan]]` holds the 8-pillar roadmap guiding Waves 15–18 (`92.4%` of real blocked faces touch 8 cross-cutting engine pillars).
- Prior wave plans (`[[wave10-plan]]`, `[[wave11-plan]]`, and earlier wave docs) are archived under `[[Home]]` for historical reference only.

---

## P3 — Webatrice Parity & Open Issues
- **Web mana picker:** Currently applies one color to all mana, blocking filter lands (`#731` follow-up for mixed `{U}{B}` choices).
- Keep `vendor/cockatrice` submodule bumps synced after `.proto` changes merge on `commander-rules`.
- Triage and drain open `webatrice` PRs & player-submitted issues/gaps via `pr-triage-lite` and `triage-submissions.sh`.

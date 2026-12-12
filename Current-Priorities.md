# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

> **Refreshed Baseline (`e3d0f6ee8`, 2026-12-11):** `24,412 / 35,471` faces full (**`68.8%`**), `25,970 / 36,875` abilities supported (**`70.4%`**), `10,225` real Commander-eligible blocked faces (`+ 834` shelved). Priority decks (`73` deduplicated): **`59 / 65`** commanders full (**`23 / 24`** submitted), **`79.2%`** weighted deck-slots full (`[[deck-audit]]`).

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Open PRs, Commander Closure & Player Bug Fixes (`[[wave19-plan]]` Track 1)
- **Open PRs (`cockatrice-commander`, 2026-12-11 21:50 CST):**
  - `#832` (`Debuff: RemoveAllAbilities`), `#831` (`Continuous EffectZone$ Battlefield`), `#830` (`COV-REGEN` from `e3d0f6ee8`), `#829` (`Phase Revolt/Delirium`), `#828` (`DamageDone damage-to-counters`), `#827` (`Goad Duration$ Permanent`), `#826` (`PutCounter RememberCards/RememberPut`), `#815` (`PeekAndReveal`), `#792` (`Condition$ Blessing`), `#672` (draft `MonoColor`).
- **In-flight branches (`orchestrator-state.md`):** `static-reducecost-amount-x`, `static-mayplay-expand`, `gaincontrol-durations`, `changezone-attached-to` (plus queued `continuous-goad-effectzone`, `static-assign-no-combat-damage`).
- **Remaining 6 blocked commanders (`[[deck-audit]]` `## b.`):**
  1. ***Yuna, Grand Summoner*** (sub, 1 blocker: `param:SubAbility` on `AB$ Mana`) $\rightarrow$ **`[[wave19-plan]]` Row 1** (*unblocks `24 / 24` submitted commanders + shared with *Magus Lucea Kane**).
  2. *Lorehold, the Historian* (seed, 1: `zone:Continuous.AffectedZone.Hand`)
  3. *Magus Lucea Kane* (seed, 1: `param:SubAbility`) $\rightarrow$ **Row 1 prereq**
  4. *Yurlok of Scorch Thrash* (seed, 1: `static:ManaBurn`)
  5. *Mendicant Core, Guidelight* (seed, 2: `Continuous.AddTrigger`, `Continuous.Condition`) $\rightarrow$ **Row 12**
  6. *Yarus, Roar of the Old Gods* (seed, 4: `TurnFaceUp`, `ConditionDefined`, `faceDown`, `valid:Permanent`)
- **Active Player Bugs pulled into `[[wave19-plan]]` Rows 2–4:**
  - `commander#727` — *Watery Grave* / shockland `UnlessCost$ PayLife<2>` skipped on library fetch (`ChangeZone` from library) $\rightarrow$ **Row 2**.
  - `commander#743` (*Grand Crescendo* `TokenAmount$ X` via `Count$xPaid`) & `webatrice#270` (*Pest Infestation* `Destroy TargetMax$ X`) $\rightarrow$ **Row 3**.
  - `commander#660` (*Dowsing Dagger* `0/1` vs `0/2` token display mismatch) & `commander#545` (`Command_UndoResolve` enters `SpellCast` block) $\rightarrow$ **Row 4**.

---

## P2 — Active Wave 19 Pillar-First Backlog (`[[wave19-plan]]`)
- **Immediately disjoint slices (launchable now):**
  - **Row 1 `W19-MANA-SUBABILITY-YUNA`:** `AB$ Mana | SubAbility$` (*Yuna* $\rightarrow$ `24/24` submitted, `31` sole faces).
  - **Row 7 `W19-UNLESS-PAYER-PLAYER-AND-DEFINED-MANA`:** `unless:payer:Player` + `defined:Mana` (`32` combined sole faces).
  - **Row 16 `W19-WEB-HAND-ACTIVATION-AND-FETCH-UX`:** Webatrice repo (`#278` *Gideon's Memorial* hand activation, `#635` fetchland duplicate popups, `#731` filter-land multi-color mana picker).
- **Serialized Pillar Tracks (Rows 5–6, 8–15 in `[[wave19-plan]]`):** Activation middleware (`ActivationPhases$`/`PlayerTurn$`/`ActivationLimit`), `targets:many` + `Counter.TargetValidTargeting`, `SpellCast/AbilityCast.ValidSA` + `RolledDie`, `ChangeZone` `ChangeNum`/`LibraryPosition`/`WithCounters`/`Origin.Stack+Parent`, `PutCounter` LKI + `AtEOT`, `Continuous.AddTrigger+AddSVar`/`AddStaticAbility`/`RemoveLandTypes`, `NameCard` + `valid:You`/`wasCast`.

---

## P3 — Webatrice Parity & Separate Epics
- **Wave 19 Track 5 (`Row 16`):** `webatrice#278` (`ActivationZone$ Hand`), `commander#635` (fetchland popups), filter-land mixed mana picker (`Still-Manual` L460 / `#731`); keep `webatrice#260` (play from revealed library top) queued behind server `ValidZone$ Library` / `MayLookAt`.
- **Separate Epics (tracked outside rules waves):** Auth enforcement (`commander#771`–`#779` + `webatrice#316`/`#318`/`#320`), Proxy art uploads (`webatrice#277`), Live Status Dashboard (`commander#556`), `Prepared` (`commander#638`/`#639`).
- Keep `vendor/cockatrice` submodule bumps synced after `.proto` changes merge on `commander-rules`, and drain PRs via `pr-triage-lite`.

# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

> **Refreshed Baseline (`4a120c029`, PR `#871`, 2026-12-11 23:45 CST — plus `#848` & `#870` merged):** `24,645 / 35,471` faces full (**`69.5%`**), `26,198 / 36,875` abilities supported (**`71.0%`**), `9,992` real Commander-eligible blocked faces (`+ 834` shelved). Priority decks (`73` deduplicated): **`60 / 65`** commanders full (**`24 / 24` submitted FULL!** — *Yuna, Grand Summoner* & *Magar of the Magic Strings* are full; `[[deck-audit]]`).

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Open PRs, Commander Closure & Player Bug Fixes (`[[wave19-plan]]` + `[[wave20-plan]]`)
- **Open PRs (`2026-12-12 00:52 CST`):** `cockatrice-commander` `#873` (`PickShuffleTest`/`ZoneEffectTest`), `#872` (`Blessing` trigger/activation/link gates), `#672` (draft `MonoColor`); `webatrice` `#330` (`City's Blessing` UI), `#328` (submodule bump).
- **Active `.slice-active` worktrees (keep out of their file lanes until merged):** `copy-exceptions-setcreaturetypes`, `trigger-discarded-all`, `static-assign-unblocked`, `counter-target-valid-targeting` (W19 Row 6a), `changezone-with-counters` (W19 Row 10a), `static-continuous-affectedx`.
- **Remaining 5 blocked seed commanders (`[[deck-audit]]` + `4a120c029`):**
  1. *Magus Lucea Kane* (`param:SubAbility` on `AB$ Mana`) $\rightarrow$ **`[[wave19-plan]]` Row 1**
  2. *Lorehold, the Historian* (`zone:Continuous.AffectedZone.Hand`) $\rightarrow$ **`[[wave20-plan]]` Row 2**
  3. *Mendicant Core, Guidelight* (`Continuous.AddTrigger` in W19 Row 12 + `Continuous.Condition`) $\rightarrow$ **`[[wave20-plan]]` Row 3**
  4. *Yurlok of Scorch Thrash* (`static:ManaBurn`) $\rightarrow$ **`[[wave20-plan]]` Row 4**
  5. *Yarus, Roar of the Old Gods* (`mode:TurnFaceUp`, `ConditionDefined`, `faceDown`, `valid:Permanent`) $\rightarrow$ **`[[wave20-plan]]` Row 5** (*completes `65 / 65` = 100% priority commanders!*)
- **Active Player Bugs pulled into `[[wave19-plan]]` Rows 2–4 & `[[wave20-plan]]` Row 1:**
  - `commander#727` — *Watery Grave* / shockland `UnlessCost$ PayLife<2>` skipped on library fetch (`ChangeZone` from library) $\rightarrow$ **W19 Row 2**.
  - `commander#743` (*Grand Crescendo* `TokenAmount$ X` via `Count$xPaid`) & `webatrice#270` (*Pest Infestation* `Destroy TargetMax$ X`) $\rightarrow$ **W19 Row 3**.
  - `commander#660` (*Dowsing Dagger* `0/1` vs `0/2` token display mismatch) & `commander#545` (`Command_UndoResolve` enters `SpellCast` block) $\rightarrow$ **W19 Row 4**.
  - `commander#639` / `#638` (`Prepared` mechanic rules & Webatrice badge) $\rightarrow$ **W20 Rows 1 & 16**.

---

## P2 — Active Wave 19 Remaining Queue & Multi-Wave Runway (`[[wave19-plan]]` $\rightarrow$ `[[wave24-plan]]`)
- **Wave 19 Remaining Status (1 done [Row 7], 4 partial/in-flight [Rows 6, 8, 10, 13], 11 unstarted):**
  - **Row 1 `W19-MANA-SUBABILITY-YUNA`:** `AB$ Mana | SubAbility$` (*Magus Lucea Kane* + `31` sole faces — **Immediate**, `script_support.cpp` lane).
  - **Row 2 `W19-FIX-727-SHOCKLAND-FETCH`:** shockland fetch replacement (`commander#727` — **Immediate**, `zone_handler.cpp` lane).
  - **Row 8b (`SpellCast`/`AbilityCast.ValidSA`)** (`RolledDie` `#843` done — **Immediate**) & **Row 11 `W19-PUTCOUNTER-TRIGGEREDSOURCE-AND-ATEOT`** (`delayed_trigger_handler.cpp` — **Immediate**).
  - **Row 16 `W19-WEB-HAND-ACTIVATION-AND-FETCH-UX`:** Webatrice repo (`#278` *Gideon's Memorial* hand activation, `#635` fetchland duplicate popups, `#731` filter-land multi-color mana picker — **Immediate**).
  - **Serialized Wave 19 rows:** Rows 3–5, 6b (`targets:many`), 9, 10b (`Origin.Stack+Parent`), 12, 13c (`CantBlockBy`), 14, 15 in `[[wave19-plan]]`.
- **5-Wave Runway after Wave 19 (`71.3%` $\rightarrow$ `80.9%` MTG, `83.2%` $\rightarrow$ `91.7%` submitted decks, plus `Still-Manual` burn-down; `regen-coverage.sh --open-pr` between waves):**
  - **[[wave20-plan]] (`~71.3%` $\rightarrow$ `74.5%` | `85.6%` sub):** 100% Commander closure (`65/65`), `Prepared`, hidden `valid_selector` (`named*`/`!`/`statcmp`/`shares`) & cross-API condition/activator middleware, chain middleware.
  - **[[wave21-plan]] (`~74.5%` $\rightarrow$ `77.5%` | `87.8%` sub):** Generic `Continuous.AddAbility.*` / `AddKeyword` + parameterized keywords, `targets:none` cleanup, `ChangeZone` full sweep, universal trigger conditions, `Panharmonicon` + `Mutates`.
  - **[[wave22-plan]] (`~77.5%` $\rightarrow$ `79.8%` | `90.0%` sub):** Generic `ReplaceWith$` engine (*Abundance*/*Chekov*/Damage/Moved), remembered state, *Mana Drain*/*Arcane Denial*, Imprint, *Sylvan Library*/*Miracle* draw tracking, `Play`/`MayPlay`, Clones, `Repeat`.
  - **[[wave23-plan]] (`~79.8%` $\rightarrow$ `80.9%` | `91.7%` sub):** Cast/combat/mana/counter staples (*Takenuma*, *Crawlspace*, *Nykthos*, *War Room*, *The Ozolith*), `Still-Manual` gameplay closure (Madness/Foretell), Webatrice multi-wave UX parity.
  - **[[wave24-plan]] (`Still-Manual` burn-down, 14 slices):** Silent-only gaps on Full/Partial cards (`RestrictValid$` mana pools, `MayPlay` free/alt/any-color cost overrides, non-EOT pump durations, Disguise Ward `{2}`, `GainControl` attached, non-mana unless costs, Finality counters, *River's Rebuke*, Commander Ninjutsu, Suspend X, MustBlock evasion, Phasing/Protection/Loyalty X, Cumulative Upkeep/Dice/Coins, Fog/Goad reconnect sync).

---

## P3 — Webatrice Parity & Separate Epics
- **Webatrice backlog across waves:** `W19 Row 16` (`#278`/`#635`/`#731`) $\rightarrow$ `W20 Row 16` (`#638` Prepared marker, `webatrice#260` play from revealed library top) $\rightarrow$ `W23 Row 13` (interactive damage division / source / number / counter-move / pawprint UI + Crew/Convoke) $\rightarrow$ `W24 Row 14` (reconnect Fog/Goad badges, restricted-mana pool tooltips, anonymous Disguise Ward `{2}`).
- **Separate Epics (tracked outside rules waves):** Auth enforcement (`commander#771`–`#779` + `webatrice#316`/`#318`/`#320`), Proxy art uploads (`webatrice#277`), Live Status Dashboard (`commander#556`).

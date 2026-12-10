# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

> **Baseline (`09f9de5fc`, 2026-12-09):** `23,517 / 35,471` faces full (**`66.3%`**), `11,126` real Commander-eligible blocked faces (`+ 828` shelved). Priority decks (`68` deduplicated): **`49 / 60`** commanders full, **`78.1%`** weighted deck-slots full.

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Drain In-Flight PRs & Clear Remaining Low-Blocker Commanders (Pillar-First)
- **Open / in-flight work (`orchestrator-state.md`):** `#673` (P0 CI-fix), `#674` (`deal-damage-self`), `#675` (`expr-card-trigger-counts`), `cmd-bumi-extra-combat`, `repeat-choosecard-choices`, `static-addtrigger-grant`.
- **Remaining 1–2 blocker commanders (`[[deck-audit]]` `## b.`), built via generic pillars:**
  1. **Strefan, Maurer Progenitor** (sub, 1 blocker: `expr:Token.TokenAmount` / `PlayerCountPlayers$HasProperty*`) $\rightarrow$ handled in `[[wave15-plan]]` Row 3 (`W15-COUNTEXPR-SIGNED-AND-EVENTS`) after `#675`.
  2. **Lorehold, the Historian** (seed, 1 blocker: `zone:Continuous.AffectedZone.Hand`) + **Mendicant Core, Guidelight** (seed, 2 blockers: `Continuous.AddTrigger` + `Continuous.Condition`) $\rightarrow$ handled in `[[wave15-plan]]` Row 6 (`W15-CONTINUOUS-COMBINATOR`).
  3. **Ojer Axonil, Deepest Might** (seed, 2 blockers: `ChangeZone.TriggeredCard` + `Transformed`) $\rightarrow$ handled in `[[wave15-plan]]` Row 11 (`W15-CHANGEZONE-SELF-AND-TRANSFORM`) once parked `Magar` claim on `effects/zone.cpp` clears.
  4. **Yurlok of Scorch Thrash** (`static:ManaBurn`) + **Magus Lucea Kane** (`param:SubAbility`) $\rightarrow$ handled in `[[wave15-plan]]` Row 14 (`W15-STATICS-MANABURN-SUBABILITY-OPTCOST`).

---

## P2 — Active Wave 15 Pillar-First Backlog (`[[wave15-plan]]`)

**92.4%** of real blocked faces touch 8 cross-cutting engine pillars (`73.5%` completely cleared). Immediate disjoint Wave 15 lanes (avoiding files held by in-flight branches):
1. **Row 1 `W15-BLOCKER-ATTRIBUTION-SHELVING`** — Emit root-cause `count:`/`valid:`/`defined:` reasons instead of `param:<API>.Condition*` / `expr:<API>.*`, and separate `828` shelved non-Commander faces in `forge-coverage.md` (`script_support.cpp` lane).
2. **Row 5 `W15-EFFECTSTATIC-MULTI-AND-REPL`** — Extend `DB$ Effect` (`effect_static`) for replacement-only & multi-static effects, clearing `static:count` (`302` faces, #2 overall, w=22 in priority decks).
3. **Row 8 `W15-CARD-OBJECT-MEMORY-STORE`** — Unify `Server_Card` persistent object-link memory (`imprintedCards`/`chosenCards`/`exiledWith`/`rememberedObjects`) for `DefinedResolver` & `Play` (`defined:Remembered`, `Play.nothing-remembered`, `ForgetOtherRemembered`).
4. **Row 13 `W15-TARGETS-PLAYERSPEC-REGISTRY-HYGIENE`** — Expand `valid:Player`/`TgtZone$`/`targets:many` and migrate the 8 non-`checkLinkParams` outlier specs.
5. **Row 14 `W15-STATICS-MANABURN-SUBABILITY-OPTCOST`** — `ManaBurn` (*Yurlok*), `param:SubAbility` (*Magus Lucea Kane*), `OptionalCost`, combat statics.
6. **Row 15 `W15-EXTRACT-BUILTIN-STEPS`** — Opportunistic behavior-neutral extraction of inline `Step::Draw`/`Mill`/`Life` out of `server_card_effects.cpp` (when no other PR touches it).

---

## P3 — Webatrice Parity & Open Issues
- Keep `vendor/cockatrice` submodule bumps synced after `.proto` changes merge on `commander-rules`.
- Triage and drain open `webatrice` PRs & player-submitted issues/gaps via `pr-triage-lite` and `triage-submissions.sh`.

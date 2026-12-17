# cockatrice-commander Wiki

## Start Here (Most Relevant)
- **[[Roadmap]]** — Current post-wave engine & client roadmap (`commander-rules`, `Train P–U`), open PRs, and long-tail cutoff.
- **[[Remaining-Slices]]** — Self-contained collaborator pickup guide with exact scopes, card examples, expected files, dependencies, and tests for every unqueued slice.
- **[[Coverage-Overview]]** — Human-readable automation breakdown across all 35,471 Magic faces, 73 priority Commander decks, and architectural pillar progress.
- **[[Current-Priorities]]** — What we are building right now (P0 CI gates, Wave 19 queue, Waves 20–23 runway, open PRs & player bug fixes, priority commanders, Webatrice parity).
- **[[Prioritization-Methodology]]** — How next slices are ranked (`docs/forge-coverage.md` + `FORGE_COVERAGE_DUMP` co-occurrence bundles + `deck-audit.md` submitted-deck tie-breakers + `Still-Manual`).
- **[[Agent-Rules]]** — Standing engineering, worktree, ownership, state-symmetry, and token-budget rules for all agents.
- **[[Plan]]** — Lean live coordination sheet (`Claims`, `Decisions for you`, `Issues`, newest 25 `Log` entries).

---

## Files Agents Should NOT Read Whole (Token Guardrails)

| File / Area | Approx Size | Why / How to Access Instead |
|---|---|---|
| [[remaining-blockers-full]] | ~468 KB | Full `FORGE_COVERAGE_DUMP` bundle table. Never read whole — use `pack-slice.py` or targeted `grep`. |
| [[Still-Manual]] | ~75 KB | Append-only silent-gap ledger. Never read whole — use `manual-gap.sh` or `grep` by area. |
| `Plan-Log-Archive-*.md` (3 files) | ~190 KB total | Forensic log history (`2026-12-04` to `2026-12-07`). Do not load unless auditing past PR merges. |
| [[Plan]] | `< 10 KB` | Live log/issues sheet — still prefer `bash C:/Users/Dan/projects/cockatrice-plans/plan.sh toc\|issues\|log\|claims`. |
| Retired wave plans (`wave7-plan`..`wave15-plan`, `wave9-next-candidates*`, `plan-wave3..6`, `fable-*-2026-12-05`) | ~9–35 KB each | Superseded by [[Current-Priorities]] and [[wave19-plan]]..[[wave24-plan]]; read only if explicitly cited. |
| Code repo mega-files (`card_effects_test.cpp`, `server_card_effects.cpp`, `card_script_test.cpp`) | 132–316 KB | Never read whole or append to `card_effects_test.cpp` / `card_script_test.cpp`; use `seam-map.md` + line-range reads. |

---

## Active Operations & Reference
- **[[wave19-plan]]** — Active Wave 19 roadmap (`4a120c029` baseline: *Magus Lucea Kane* unblock, `#727`/`#743`/`#270`/`#660`/`#545` fixes, top pillars, Webatrice parity; 1 done, 4 partial/in-flight, 11 unstarted).
- **[[wave20-plan]]** — Wave 20 roadmap (`~71.3%` $\rightarrow$ **`74.5%` MTG**, **`85.6%`** sub, **`65/65` (100%) priority commanders**, `Prepared`, hidden selector & cross-API giants).
- **[[wave21-plan]]** — Wave 21 roadmap (`~74.5%` $\rightarrow$ **`77.5%` MTG**, **`87.8%`** sub, generic `Continuous.AddAbility.*`/`AddKeyword`, `targets:none`, `ChangeZone` sweep, `Panharmonicon`).
- **[[wave22-plan]]** — Wave 22 roadmap (`~77.5%` $\rightarrow$ **`79.8%` MTG**, **`90.0%`** sub, generic `ReplaceWith$` engine, *Mana Drain*/*Arcane Denial*, Imprint, *Sylvan Library*/*Miracle*, `Play`/`MayPlay`, Clones).
- **[[wave23-plan]]** — Wave 23 roadmap (`~79.8%` $\rightarrow$ **`80.9%` MTG**, **`91.7%`** sub, *Takenuma*/*Crawlspace*/*Nykthos*/*The Ozolith* staples, `Still-Manual` Madness/Foretell closure, Webatrice UX parity).
- **[[wave24-plan]]** — Wave 24 **`Still-Manual` Burn-Down** (14 slices: `RestrictValid$` mana, `MayPlay` cost overrides, non-EOT pumps, Disguise Ward `{2}`, `GainControl` attached, Finality counters, *River's Rebuke*, Commander Ninjutsu, Suspend X, MustBlock, Phasing, reconnect sync).
- **[[proto-numbers]]** — Reserved protobuf field/command/event numbers across parallel branches.
- **[[deck-audit]]** — Priority Commander deck coverage audit (73 deduplicated decks: 22 submitted + 51 seed).
- **[[Still-Manual]]** — Silent partial-automation gaps tracked via `manual-gap.sh`.

## Design Docs & Subsystem Plans
- **Design docs:** [[design-4p-simulator]] · [[design-granted-abilities]] · [[design-i009-tgtzone-stack]] · [[design-phasing]] · [[design-player-subjects]] · [[design-priority-decks]]
- **Webatrice UX & board plans:** [[plan-combat-ux]] · [[plan-counters-ux]] · [[plan-webatrice-ux-polish]] · [[plan-target-highlighting]]
- **Server subsystem plans:** [[plan-active-face-and-capabilities]] · [[plan-combat]] · [[plan-creature-damage]] · [[plan-mana-costs]] · [[plan-named-counters-and-eot-buffs]] · [[plan-prompt-protocol]] · [[plan-replacement-effects]] · [[plan-stack-effects-and-abilities]] · [[plan-stack-priority]] · [[plan-trigger-types]]

## Historical Waves, Audits & Log Archives
- **Log archives:** [[Plan-Log-Archive-2026-12-06-to-07]] · [[Plan-Log-Archive-2026-12-05-to-06]] · [[Plan-Log-Archive-2026-12-04-to-05]]
- **Past waves:** [[wave15-plan]] · [[wave11-plan]] · [[wave10-plan]] · [[wave9-plan]] · [[wave9-next-candidates]] · [[wave9-next-candidates-2]] · [[wave9-next-candidates-3]] · [[wave9-next-candidates-4]] · [[wave8-plan]] · [[wave7-plan]] · [[plan-wave6]] · [[plan-wave5]] · [[plan-wave4-batch]] · [[plan-wave3]] · [[fable-step7-plan]] · [[fable-step7b-plan]]
- **Shape & historical audits:** [[coverage-blockers]] · [[ui-e2e-candidates]] · [[saga-audit-2026-12-06]] · [[fable-priorities-2026-12-05]] · [[fable-local-verification-2026-12-05]] · [[continuous-shapes]] · [[expr-shapes]] · [[static-count-shapes]] · [[targets-many-shapes]] · [[targets-none-shapes]]

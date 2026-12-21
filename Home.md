# Autotrice Wiki

*(Formerly `cockatrice-commander` Wiki — `Autotrice/autotrice` server + `Autotrice/autotrice-web` client.)*

## Start Here (Most Relevant)
- **[[Roadmap]]** — Current post-wave engine & client roadmap (`commander-rules`, `Train P–U`), open PRs, and long-tail cutoff.
- **[[Mechanism-Slices]]** — What is left for full automation at `89.8%`, cut by shared mechanism: 180 slices in payoff order, which are queued, and the parked long tail.
- **[[Remaining-Slices]]** — Self-contained collaborator pickup guide with exact scopes, card examples, expected files, dependencies, and tests for every unqueued slice.
- **[[Coverage-Overview]]** — Measured automation breakdown at `95cb3d6bb` (**`89.8%`** full, **`65 / 65` commanders full**), 73 priority Commander decks, and architectural pillar progress.
- **[[Current-Priorities]]** — Live P0–P5 priorities across `commander-rules` and Webatrice, ranked per [[Prioritization-Methodology]].
- **[[Prioritization-Methodology]]** — How work is ranked (`docs/forge-coverage.md` + `FORGE_COVERAGE_DUMP` co-occurrence bundles + [[deck-audit]] tie-breakers + [[Still-Manual]]).
- **[[Agent-Rules]]** — Standing engineering, worktree, ownership, state-symmetry, and token-budget rules.
- **[[Plan]]** — Live coordination sheet (`Decisions for you`, `Issues`, and `Log`).

---

## Files Agents Should NOT Read Whole (Token Guardrails)

| File / Area | Approx Size | Why / How to Access Instead |
|---|---|---|
| [[remaining-blockers-full]] | ~395 KB | Full `FORGE_COVERAGE_DUMP` bundle table (`95cb3d6bb`). Never read whole — use targeted `grep` or line-range reads on sections 1–3. |
| [[Still-Manual]] | ~85 KB | Append-only silent-gap ledger (`516` open rows). Never read whole — use `manual-gap.sh` or `grep` by area. |
| `archive/Plan-Log-Archive-*.md` (3 files) | ~190 KB total | Historical log archives (`2026-12-04` to `2026-12-07`). Do not load unless auditing old PR merges. |
| [[Plan]] | `< 20 KB` | Decisions, issues, and log — prefer `bash C:/Users/Dan/projects/cockatrice-plans/plan.sh toc\|issues\|log\|claims`. |
| [[Archive]] (`archive/*`) | — | Archived waves (`Wave 3`–`Wave 24`), Fable plans, and Dec 5–6 shape snapshots — superseded by [[Roadmap]], [[Remaining-Slices]], [[Coverage-Overview]], and [[Current-Priorities]]. |
| Code repo mega-files (`card_effects_test.cpp`, `server_card_effects.cpp`, `card_script_test.cpp`) | 132–316 KB | Never read whole or append to `card_effects_test.cpp` / `card_script_test.cpp`; use `seam-map.md` + line-range reads. |

---

## Active Operations & Reference
- **[[coverage-blockers]]** — Top 25 refusal reasons by card face (`95cb3d6bb`).
- **[[proto-numbers]]** — Reserved protobuf field/command/event numbers across parallel branches.
- **[[deck-audit]]** — Priority Commander deck coverage audit (`73` deduplicated decks: `22` submitted + `51` seed, updated at `95cb3d6bb`).
- **[[Still-Manual]]** — Silent partial-automation gaps tracked via `manual-gap.sh`.
- **[[Archive]]** — Superseded Wave 3–24 plans, Fable milestones, Dec 5–6 audits, and log archives moved under `archive/`.

## Design Docs & Subsystem Plans
- **Design docs:** [[design-4p-simulator]] · [[design-granted-abilities]] · [[design-i009-tgtzone-stack]] · [[design-phasing]] · [[design-player-subjects]] · [[design-priority-decks]]
- **Webatrice UX & board plans:** [[plan-webatrice-ux-polish]] · [[plan-combat-ux]] · [[plan-counters-ux]] · [[plan-target-highlighting]] · [[ui-e2e-candidates]]
- **Server subsystem plans:** [[plan-active-face-and-capabilities]] · [[plan-combat]] · [[plan-creature-damage]] · [[plan-mana-costs]] · [[plan-named-counters-and-eot-buffs]] · [[plan-prompt-protocol]] · [[plan-replacement-effects]] · [[plan-stack-effects-and-abilities]] · [[plan-stack-priority]] · [[plan-trigger-types]]

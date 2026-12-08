# Wave 7 plan (2026-12-05, restructured Wave 7A / 7B)

> **RETIRED / COMPLETED (2026-12-06):** Wave 7A/7B, `SIM-S0..S3`, and `PRIORITY-DECKS` have landed. Active priorities are now in [wave8-plan.md](wave8-plan.md).

Sources: `fable-priorities-2026-12-05.md` (ranked wins, lanes), `fable-local-verification-2026-12-05.md` (scenario runner), and the 2026-12-05 strategic review approved by Dan.

## Wave 7 guardrails (standing rules for every slice)
- **State lifecycle checklist:** Any server PR adding fields to `Server_Card` or `Server_Game` must answer in its PR body: *cleared on zone change? serialized on reconnect? reverted on undo?*
- **No single-API fillers:** New server slices must come from top entries in a refreshed `deck-audit.md` or live-play bug reports (`targets:none`, `static:count`, non-Commander faces, and low-frequency single-API fillers stay pushed down).
- **Design first (keep out of parallel waves until designed):** `I-009` (`TgtZone$ Stack`), `api:Phases`, Wave 8 `GRANTED-ABILITIES`, Wave 8 `PLAYER-SUBJECTS`.

## Wave 7A — Stabilize, Verify & Carve (gate before Wave 7B features)

Goal: finish in-flight high-value work, restore 100% green CI baselines + fast headless server gating, split the server monoliths + centralize mutation hooks before starting more feature waves, and sync `webatrice` + the shared e2e binary.

### 1. Drain in-flight PRs (do not add new feature slices while draining)
| Slice | Repo | Status / Action |
|---|---|---|
| `VALAKUT-PROMPT` (#246 / webatrice #166) | both | High-value live bug fix; review & merge |
| `TAPS-TRIGGER` (#247), `TRIG-CTX-a` (#256), `ACTIVATION-ZONE` (#255), `CHOICE-APIS` (#257), `TEST-NOPOPUP` (#258), `VERIFY-S1` (#259) | server | High-value / already in flight; review & merge |
| `SEL-OTHER` (#248), `HIDDEN-KW-CANTBLOCK` (#249), `DURATIONS-PUMP` (#250), `MANA-SUB` (#254) | server | Finish / merge (`SAC-DISCARD-MODE` completes resolver queue) |
| `AMASS-PROTECT` (#252), `CHANGE-TARGETS` (#253), `MULTIPLY-COUNTER` (#251) | server | Low deck priority 6s fillers: merge only if clean, otherwise park/close |
| `VERIFY-S2` (#168), `CBX-W2` (#165), `CTR-W1` (#167) | webatrice | Already open; review & merge |

### 2. Stabilize, verify & carve slices
| Slice | Size | Repo | Scope / Files | Lane | Waits on |
|---|---|---|---|---|---|
| `BASELINE-GREEN` | S-M | both | Fix red baseline tests (`TEST-FIX` #265 on `commander-rules`; update or replace obsolete upstream UI assertions in `PlayerBoard.characterization.spec` and `Game.*.spec` on `webatrice/main` with Commander UX / `test:scenarios`) | test / web-test | - |
| `FAST-SERVER-CI` + `CI-MUTE` | S | both | Mute inherited upstream workflows (`cockatrice-commander` #272, `webatrice` #176) to `workflow_dispatch:` only; run coalesced `push`-only headless checks (`server-tests.yml` #270 on `commander-rules`, `web-tests.yml` #176 on `main`, `cancel-in-progress: true`); keep per-PR verification local | ci | - |
| `VERIFY-S1` | M | server | `tests/scenarios` `scenario_runner`, JSON format, `verify.sh`, Sulu + Valakut scenarios, tap-path matrix, **plus reconnect snapshot parity (`Event_GameStateChanged` round-trip) and undo round-trip invariants** | test | - |
| `RESOLVER-SPLIT` | M | server | Move high-volume arms out of `G/server_card_effects.cpp` (246 KB) into handler pairs (Pump, Discard, Sacrifice first; behaviour-neutral) | resolver slot | `SAC-DISCARD-MODE` + `HIDDEN-KW` pump caller merged; runs alone in `server_card_effects.cpp` |
| `STATIC-SEAM` | M | server | Split `checkStatic` (`R/script_support.cpp`) into one file per static mode (`R/statics/*.cpp`, behaviour-neutral) | static | 6s static slices merged |
| `MUTATION-HOOKS` | M | server | Centralize `setCardTapped`, `moveCard`, `modifyCounters`, `dealDamage`, `changeLife` into single authoritative mutators that emit triggers, check replacements, and record undo | core-mutators | After `RESOLVER-SPLIT` (or coordinated cleanly on empty resolver slot) |
| `CARD-STATE-LIFECYCLE` | S-M | server | Group per-card rules fields into `CardRulesState` on `Server_Card` (`resetOnZoneChange`, `fillInfo`, `snapshot`/`restore`) + unify `fillRulesGameState()` in `server_game.cpp` (merges split `activationCounts` cleanup & duplicate `pending_prompt` assembly) | state-lifecycle | After `RESOLVER-SPLIT` + `MUTATION-HOOKS` |
| `VERIFY-S3` | S-M | webatrice + plans | Shared commit-stamped `servatrice` + `scenario_runner`, stale-stamp fail-fast in `global-setup.ts`, real-card mode, real-pointer Playwright drag spec | e2e | `VERIFY-S1`, `VERIFY-S2` |
| `WAVE-SYNC` | S | plans + webatrice | `AUDIT-REFRESH` (`deck-audit.md`), `COV-REGEN` (`docs/forge-coverage.md`), bump `vendor/cockatrice` pin in `webatrice` (behind since #227), rebuild stamped shared `servatrice` | none | Wave 7A server & test slices merged |

## Wave 7B — High-Impact Deck Plumbing + Live-Play UX (~50/50 server/client rebalance)

Starts after Wave 7A gate lands. Server breadth slows down; client UX and core 4-player Commander reliability get equal capacity.

### Server (deck-weighted plumbing on split handlers; real-card scenarios + State Lifecycle check)
| Slice | Size | Area / Notes | Lane | Waits on |
|---|---|---|---|---|
| `IMPULSE` | M | Effect-hosted `MayPlay` (`R/effects/effect_static.cpp`, `G/effects/effect_static_handler.cpp`, `G/server_effect_statics.cpp`, shared `MAYPLAY-GY` permission path) | effect-static | `MAYPLAY-GY`, `STATIC-SEAM` |
| `TRIG-COND` | M | Shared intervening-if condition gate on all trigger modes (`R/trigger_spec.*`, `R/triggers/*.cpp`, `G/server_trigger_offers.cpp`) | trigger | `TRIG-CTX-a` (#256) |
| `TRIG-CTX-b` | M | `TriggerCount$`, `Triggered<Obj>$<Prop>` amounts, `TriggeredNewCard*` `Defined$` (`R/count_expr.*`, `R/defined_spec.*`, `G/defined_resolver.*`) | amounts | `TRIG-CTX-a` (#256) |
| `BLINK` | S-M | `ChangeZone` `GainControl$`, `Origin$ All`, `RememberTargets` (`R/effects/zone.cpp`, `G/effects/zone_handler.cpp`) | zone | `RESOLVER-SPLIT` / `DURATIONS-PUMP`; not alongside `I-009` |
| `LIFE-END` | S | `LosesGame`, `WinsGame`, `SetLife`, `Poison` handlers (advisory notice + offer only, never auto-concede) | new-handlers | - |

### Webatrice (~50% effort: 4-player Commander loop UX & live-play fixes)
| Slice | Size | Scope / Notes | Waits on |
|---|---|---|---|
| `Combat UX` W3–W5 + Interaction Mode | M | Block panel per defender, legality hints, **Unified Board Interaction Mode** (`idle \| targeting \| declaring-attackers \| declaring-blockers \| prompt` replacing ad-hoc guards across `usePendingTarget`/`useCombatPick`/`useSeatDnd`), consolidate duplicate confirm button into `ActionRail`, e2e + 1280x720 check | #165 (`CBX-W2`) |
| `Counters UX` W2–W5 | M | `+1/+1` / `-1/-1` in P/T box, loyalty/defense corner badge, menu/banner/info tokens, keyword/oil glyphs + layout check | #167 (`CTR-W1`), `CTR-S1` |
| `ActionRail` & `ServerPromptDialog` | M | `plan-webatrice-ux-polish.md` W1–W2 (`ActionRail` hosting unified combat/prompt/priority controls, `SharedStackPanel` polish), responsive prompt UX | - |
| `AUTOPASS-FIX` (draw step) | S | Fix draw-step hang when held by a trigger | - |
| Live-play triage | ongoing | Bugs filed via the in-game Report Issue button during 4-player Commander test games; each gets a failing `VERIFY-S1`/`S2` scenario first | `VERIFY-S1`, `VERIFY-S2` |

## 4-Player Headless Simulator & Suites (`design-4p-simulator.md`)

Protocol-only multi-turn 4P simulation + 4 repeatable test suites (committed portable Tier A synthetic + Tier B real-card decks, strict mana tapping via `Command_TapForMana` / `Command_PayCost`, 6-point invariant oracle):

| Slice | Size | Repo | Scope / Files | Lane | Waits on |
|---|---|---|---|---|---|
| `SIM-S0` | M | server | Extend `tests/scenarios/scenario_runner.cpp` to 4P (`A`–`D`, life 40, command zone), add missing verbs (`next_phase`, `next_turn`, `pay_cost`, `declare_blocker`, `deal_combat_damage`, `undo`, `assert_reconnect_parity`), add Suite 1 (`tests/scenarios/commander4p/*.json`) | test | `VERIFY-S1` (#259) merged |
| `SIM-S1` | M | server | Build `tests/sim/sim_runner` (`SeededRng`, `.cod` deck loader, protocol-only strict mana-tapping bot, Invariants 1–4, transcript bundles), Tier A synthetic fixtures (`tests/sim/fixtures/`), Tier B 4 real-card `.cod` decks (`tests/sim/decks/`), Suite 2 | sim | `CARD-STATE-LIFECYCLE` (#279), `MUTATION-HOOKS` (#280) |
| `SIM-S2` | S-M | server | Add `--probe-undo` (strict completed resolves + `Command_UndoMana`; soft warning log on prompt-resumed undo), `--policy=adversarial`, mana telemetry, `sim-telemetry.md` (Suite 3) | sim | `SIM-S1` |
| `SIM-S3` | S | webatrice | Add 4-context Playwright smoke helpers + Suite 4 (`4p-combat-and-prompt.spec.ts`, `4p-reconnect.spec.ts`) | e2e | Refreshed `cockatrice-e2e-server`, `BLOCK-PANEL-FIX` (#194) |

## Community Priority Decks (`design-priority-decks.md`)

Let players/contributors link and submit commonly used Commander decks into `docs/priority-decks/` (stored as normalized offline card lists + optional source URL) to weight `deck-audit.md` priorities:

| Slice | Size | Repo | Scope / Files | Lane | Waits on |
|---|---|---|---|---|---|
| `PRIORITY-DECKS-S1` | S | server | Add `.github/ISSUE_TEMPLATE/priority-deck.yml` (`deck-priority` label), `docs/priority-decks/README.md`, and update `tests/rules/deck_audit_driver.cpp` to read `docs/priority-decks/*.txt` by default (`--extra-decks-dir` optional) | audit | - |
| `PRIORITY-DECKS-W1` | S | webatrice | Add **"Submit for Rules Priority"** action/dialog in `features/decks/` reusing `ReportIssue` / `Command_ReportIssue` (`deck-priority` label, active deck serializer + optional URL/paste fallback) | web-decks | - |
| `PRIORITY-DECKS-S2` | S | server | Add sync helper script to ingest `deck-priority` issues (incl. Archidekt JSON fallback), deduplicate into `docs/priority-decks/`, refresh `deck-audit.md`, and optionally reply with automation summary | audit | `PRIORITY-DECKS-S1` |

## Wave 8+ (ranked after `AUDIT-REFRESH`, design file required where noted)
- `GRANTED-ABILITIES` (Continuous `AddAbility` / `AddTrigger` — needs stable ability IDs)
- `PLAYER-SUBJECTS` (unified player-valued `Defined$` / `ValidTgts$`)
- `LKI-PAID` (`Sacrifice` / `Discard` `Remember*` + `RememberLKI$` reuses `TriggerEventRecord` snapshot)
- `I-009` (`design-i009-tgtzone-stack.md`) and `api:Phases` (`design-phasing.md`)

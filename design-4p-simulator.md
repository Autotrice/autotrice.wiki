# Design: 4-Player Headless Commander Simulator & Test Suites

Written 2026-12-06 (Dan approved portable test decks, strict mana tapping, undo-probe scope, and keeping personal multi-deck sweeps out of repeatable testing).
Design only: nothing here is claimed or started.

`R/` = `libcockatrice_rules/libcockatrice/rules/`, `G/` = `libcockatrice_network/libcockatrice/network/server/remote/game/`.

---

## 1. Goal & Core Principle

Provide **hands-off, multi-turn 4-player Commander simulation** and **4 repeatable test suites** runnable by any contributor, agent, or CI runner—not tied to Dan's local deck directory—to catch crashes, mana-source bugs, state-lifecycle leaks, reconnect drift, undo mismatches, APNAP ordering errors, and multiplayer combat/prompt regressions before they reach live play.

**Rule that matters most:** Every action the simulator takes goes **strictly through `Server_Player::processGameCommand()`** using the exact protobuf commands Webatrice sends. Setup uses `Command_DeckSelect` + `Command_ReadyStart` (no hand-crafted shortcut state), and the bot uses `Command_QueryCardSupport` and `Command_QueryValidTargets` to decide legal plays—so discovery queries, mana tapping, prompts, combat, stack resolution, and state cleanup are all tested together.

- **No duplicated rules logic:** Reuses `Server_Game`, `Server_Player`, `ScriptedServer` (`CardScriptLibrary`), `CardRulesState`, and `Server_Game::fillRulesGameState()`.
- **Deterministic reproduction:** Uses `SeededRng(seed)` (replacing `LowestRng` for sim runs) so any failure prints an exact CLI invocation (`--decks ... --seed <N> --turns <T> --policy ...`) that reproduces the failure bit-for-bit.

---

## 2. Portable Test Decks & Script Tiers (Non-Local & CI-Ready)

To ensure other developers, agents, and `server-tests.yml` CI can run simulations without Dan's personal files:

| Tier | Where it lives | Script source | Runs in CI? | Purpose |
|---|---|---|---|---|
| **Tier A: Synthetic 4P Pod** | `tests/sim/fixtures/decks/sim_pod_{a,b,c,d}.cod` + `tests/sim/fixtures/cardsfolder/` | Clean-room minimal scripts committed in repo (no GPL Forge vendoring) | **Always** (even without `FORGE_CARDSFOLDER`) | Guarantees every PR/push on Ubuntu CI runs full 4-player multi-turn simulations covering mana sources, triggers, counters, prompts, combat, tokens, and stack wars. |
| **Tier B: Curated Real-Card 4P Pods** | `tests/sim/decks/pod_{triggers,counters,impulse,combat}/*.cod` | Real scripts loaded from `--cards` / `FORGE_CARDSFOLDER` | Whenever `FORGE_CARDSFOLDER` is present (skips gracefully under bare `ctest`; strict fail with `VERIFY_STRICT=1`) | Exercises real Forge card scripts across 4×100-card Commander archetypes with rich real mana bases (basics, shocks, snarls, fetches, signets, dorks, `Produced$ Any`, `EachColorAmong`, `MANA-SUB`). |

Optional ad-hoc local runs can also point `--decks <4 .cods>` or `--decks-dir <dir>` at custom decks for one-off manual stress testing, outside the repeatable test suites.

### Tier A Synthetic Fixture Coverage (`tests/sim/fixtures/cardsfolder/`)
Four 40–60 card singleton Commander fixture decks built from clean-room synthetic scripts matching real patterns:
- **Mana variety**: Basic lands, tapped duals, check/snarl-style ETB-tapped replacements (`Moved.DBTap`), mana dorks (`{T}: Add {G}`), mana rocks (`Produced$ Any`), `EachColorAmong`, and `MANA-SUB` riders (`{T}: Add {C}, gain 1 life` / `lose 1 life`).
- **Triggers & stack**: ETB triggers, dies watchers, `Taps` triggers, spell-cast triggers, Ward/counterspells, `ChangeTargets`, `CopySpell`.
- **Counters & combat**: `+1/+1` counters, proliferate, keyword counters (canonical IDs 111–125), `Pump` EOT buffs, tokens entering attacking, multi-defender combat restrictions (`CantAttack`, `CantBlock`), fight/burn, wraths.
- **Prompts & exile**: Modal choices (`PICK_MODE`), discard/sac (`PICK_CARDS`), optional `"you may"` (`CONFIRM`), `UNLESS_PAY`, divided damage (`DIVIDE`), scry/search, graveyard/exile `MayPlay` (`IMPULSE`).

---

## 3. CLI & Harness Design (`tests/sim/sim_runner`)

Target: `tests/sim/sim_runner` (registered under `tests/sim/CMakeLists.txt` using the shared `ScriptedServer` + `QuietUserInterface` scaffold without Qt GUI dependencies).

### CLI Flags
```text
sim_runner
  --decks <a.cod> <b.cod> <c.cod> <d.cod>   # explicit 4-deck pod
  --decks-dir <dir>                         # optional ad-hoc manual pod sampling across custom *.cod files
  --cards <cardsfolder>                     # overrides FORGE_CARDSFOLDER (defaults to Tier A fixtures if --tier=a)
  --seed <uint64>                           # RNG seed (or --seeds <start..end>)
  --turns <int>                             # full turn cycles per game (default: 8)
  --policy <normal|random|adversarial>      # bot decision profile (default: normal)
  --probe-undo                              # run undo round-trip invariant before/after resolves & mana taps
  --parity-every <step|phase|turn>          # reconnect snapshot parity frequency (default: phase)
  --transcripts <dir>                       # failure bundle & telemetry output dir
  --telemetry-out <path>                    # optional Markdown telemetry report (sim-telemetry.md)
```

### Supported Protobuf Commands Driven by Bot
`Command_DeckSelect`, `Command_ReadyStart`, `Command_MoveCard`, `Command_TapForMana`, `Command_PayCost`, `Command_QueryCardSupport`, `Command_QueryValidTargets`, `Command_CreateArrow`, `Command_ResolveCard`, `Command_ActivateAbility`, `Command_PromptResponse`, `Command_DeclareAttacker`, `Command_DeclareBlocker`, `Command_ConfirmCombat`, `Command_DealCombatDamage`, `Command_NextTurn`, `Command_SetActivePhase`, `Command_UndoResolve`, `Command_UndoMana`, `Command_SetCardAttr` (cleanup only if needed for non-automated fallback).

---

## 4. Bot Policy: Strict Mana Tapping & Turn Loop

**Strict mana rule (Dan's requirement):** The bot **must always tap mana sources (`Command_TapForMana`) and call `Command_PayCost`** before moving a spell to the stack or activating a mana-cost ability. There is no free-cast shortcut.

1. **Mana solver + stress reporting**:
   - Inspects untapped mana sources (`table` permanents with `is_mana_ability` from `Command_QueryCardSupport`, lands, dorks not summoning-sick, rocks).
   - Plans exact `Command_TapForMana` activations (including color choices for `Produced$ Any` / duals / `EachColorAmong`) to satisfy a card's cost (`PayCost`), exercising `MANA-SUB` riders and `server_mana` tracking.
   - If a spell/ability cannot be funded legally, it is skipped. Any `MANA_REFUSED`, unexpected pool mismatch, `Command_UndoMana` failure, or broken tap-ability response is logged as a **mana-source failure** in telemetry / failure bundles.

2. **Per-step Priority / Decision Loop** (capped at 250 actions per turn, 60 per phase to catch infinite loops):
   - **Step 1 — Prompts first (any seat A–D)**: While any player has `pending_prompt`, answer legally respecting `[min, max]` (`PICK_CARDS`, `PICK_MODE`, `CONFIRM`, `ORDER_CARDS`, `DIVIDE`, `UNLESS_PAY`, `PICK_AMOUNTS`).
   - **Step 2 — Stack & offered triggers**: Resolve top of stack via `Command_ResolveCard` / offer token resolution; in `random` policy, occasionally respond with an instant or activated ability before resolving.
   - **Step 3 — Main phase plays**:
     - Play up to available land drops (including MDFC land faces via `active_face` and graveyard/exile `play_permissions` when advertised).
     - Query `Command_QueryCardSupport` across hand, command zone (accounting for commander tax), and permitted graveyard/exile cards; select a castable automated/partial spell whose cost can be paid by tapping available mana sources; query `Command_QueryValidTargets` and draw legal arrows if targeted; tap mana; call `Command_PayCost`; move to stack (and set `active_face` when modal/split/adventure).
     - Activate up to 2 automated non-mana abilities per main phase (from battlefield, hand, or graveyard per `ACTIVATION-ZONE`).
   - **Step 4 — Combat phases (`declare_attackers`, `declare_blockers`, `combat_damage`)**:
     - Split eligible non-sick creatures across living opponents (`B`/`C`/`D`) via `Command_DeclareAttacker` to exercise multi-defender combat, then `Command_ConfirmCombat`.
     - Each attacked defender assigns legal blockers (`Command_DeclareBlocker`, or none in `adversarial` "take lethal" / "chump" tests) and confirms.
     - Run `Command_DealCombatDamage` and resolve resulting combat triggers.
   - **Step 5 — Cleanup & elimination**: Discard down to max hand size (`7`) at cleanup, advance turn via `Command_NextTurn`, and handle player elimination (`life <= 0`, `commander_damage >= 21`, `poison >= 10`, empty-library draw) so **4P → 3P → 2P** seat transitions run to completion.

3. **Three Decision Policies**:
   - `normal`: plays lands on curve, casts highest-affordable automated spell, answers prompts cleanly, attacks profitably.
   - `random`: seeded shuffle over legal plays/targets/modes/defenders; responds occasionally on opponent priority.
   - `adversarial`: declines optional `"you may"` triggers, picks `min` targets (`0` when `min = 0`), cancels cancellable prompts (`cancel = true`), declines `UNLESS_PAY` sometimes, declares multi-player split attacks into blockers.

---

## 5. Always-On Invariant Oracle (6 Checks)

Checked automatically after commands / phase boundaries:

1. **Crash / Hang / Infinite Loop**: No segfaults, unhandled assertions, or action-budget exhaustion (`>60` actions in one phase or `>250` in one turn — catches runaway `Panharmonicon` / `BLINK` / token trigger loops).
2. **Card Conservation & Pointer Integrity**:
   - Total non-token card count across `{hand, table, grave, exile, library, stack, sideboard}` per owner equals initial deck size at all times (only token/clone-token cards are ephemeral).
   - Every card in a private/owner zone (`hand`, `library`, `graveyard`, `exile`) belongs to its owner; no dangling `parentCard`, `attachedCards`, `chosenCards`, or `imprintedCards` pointers.
3. **`CardRulesState` Lifecycle Hygiene**:
   - No card outside `ZoneNames::TABLE` retains `tapped`, `attacking`, `summoningSick`, `damage > 0`, counters (except where explicitly preserved, e.g., skullbriar-like cases if any—none in default fixtures), `chosenCards`, `imprintedCards`, or `copyOf`.
   - No `EndOfTurnBuff` or `EffectStatic` outlives its expiry turn/cleanup boundary.
4. **Reconnect Snapshot Parity**:
   - Periodically invoke `Server_Game::fillRulesGameState()` + `Server_Card::getInfo()` for every seat (`A`–`D`, plus spectator view) and verify:
     - Hidden-zone privacy: opponents' hands and libraries never expose card names, `active_face`, or scripts.
     - Public-state parity: serialized `ServerInfo_Card` fields (`tapped`, `damage`, `counters`, `active_face`, `copy_of`, `summoning_sick`, `eot_buffs`, `ability_token`, `ability_source_id`) match live server state.
     - Combat, `pending_prompt`, `play_permissions`, and `phase_stops` reference only valid live card/player IDs.
5. **Undo Round-Trip Probe (`--probe-undo`)**:
   - **Strict checks (fail on mismatch)**: completed `Command_ResolveCard` -> `Command_UndoResolve` and `Command_TapForMana` -> `Command_UndoMana` must restore exact zone locations, life totals, mana pool, counters, tapped flags, `CardRulesState`, and drop any newly offered triggers/tokens before re-applying.
   - **Pass-1 soft check (warning + telemetry only)**: when a resolve paused on an interactive prompt mid-resolution, `Command_UndoResolve` mismatches are logged cleanly under `prompt_undo_warnings` in `sim-telemetry.md` rather than failing the run (per Dan's decision), giving an exact prioritized list of prompt-undo gaps to fix next.
6. **Live Gameplay Telemetry (`sim-telemetry.md`)**:
   - Records total games/turns simulated, spells cast/resolved, mana sources tapped vs. `MANA_REFUSED`, and ranks every `CARD_PARTIALLY_RESOLVED` / refusal reason by **actual live-play encounter frequency** alongside deck-audit static weight.

### Failure Bundle (`transcripts/<run-id>/`)
Whenever an invariant triggers:
- Exact repro CLI (`sim_runner --decks ... --seed <N> --turns <T> --policy ...`).
- Last 30 commands + normalized server events (`id` → `"CardName (seat A)"`).
- Violated invariant diff (expected vs. actual zone/state/snapshot).
- Auto-generated starter JSON snippet compatible with `scenario_runner`.

---

## 6. Four Repeatable Test Suites

| # | Suite | Harness & Path | Cadence & Scope | Dependencies |
|---|---|---|---|---|
| **1** | **4P Commander Mechanics Matrix** | `scenario_runner` (`tests/scenarios/commander4p/*.json`) | **Every push (`server-tests.yml`)** · ~2s. Covers: (a) 4-seat APNAP trigger order after a board wipe; (b) multi-defender combat (`B`/`C`/`D`), per-opponent commander damage (`>=21` elimination), 4P → 3P turn order; (c) multiplayer prompts (`Each opponent` sac/discard, `UNLESS_PAY` across seats); (d) 3-player stack wars (`Counter`, `ChangeTargets`, `CopySpell`, `Ward`, undo); (e) commander tax + stolen/blinked commander zone redirect. | `SIM-S0` |
| **2** | **Portable 4-Pod Simulations (`sim-pods`)** | `sim_runner` (Tier A synthetic pod + Tier B 4 archetype decks) | **Every push (`server-tests.yml`)** for Tier A (~5s, zero Forge dependency); **every wave / local `verify.sh`** for Tier B when `FORGE_CARDSFOLDER` is set (~15s). 8 turns × 3 fixed seeds, strict mana tapping, Invariants 1–4. | `SIM-S1` |
| **3** | **Undo, Mana & Reconnect Chaos (`sim-invariants`)** | `sim_runner --probe-undo --policy=adversarial` (Tier A + Tier B pods) | **Wave boundary / nightly / local** · ~20s. Exercises `Command_UndoResolve` + `Command_UndoMana`, mid-prompt reconnect snapshot parity, `min=0` / `cancel` prompt edge cases, and mana-source undo/color selection. | `SIM-S2` |
| **4** | **Thin 4P Browser Smoke (`rules-e2e`)** | Playwright (`packages/webatrice/rules-e2e/specs/4p-*.spec.ts`, 4 browser contexts) | **UI / proto / ActionRail / Combat changes** · ~30s against stamped `cockatrice-e2e-server`. Two specs: (a) 4-seat board layout + multi-defender combat chips + simultaneous prompt/block panel in `ActionRail`; (b) mid-game browser reload/reconnect on a cluttered 4-player board. | `SIM-S3` |

---

## 7. Phased Rollout Slices (`SIM-S0` .. `SIM-S3`)

| Slice | Size | Repo | Scope / Files | Lane | Waits on |
|---|---|---|---|---|---|
| **`SIM-S0`** | M | server | Extend `tests/scenarios/scenario_runner.cpp` to 4 players (`A`–`D`, life 40, command zone), add missing verbs (`next_phase`, `next_turn`, `pay_cost`, `declare_blocker`, `deal_combat_damage`, `undo`, `assert_reconnect_parity`), and add **Suite 1** (`tests/scenarios/commander4p/*.json`) | test | `VERIFY-S1` (#259) merged |
| **`SIM-S1`** | M | server | Build `tests/sim/sim_runner` (`SeededRng`, `.cod` deck loader, protocol-only strict mana-tapping bot, Invariants 1–4, transcript bundles), **Tier A** synthetic fixtures (`tests/sim/fixtures/`), **Tier B** 4 real-card `.cod` decks (`tests/sim/decks/`), and **Suite 2** runner wiring | sim | `CARD-STATE-LIFECYCLE` (#279), `MUTATION-HOOKS` (#280) — already merged! |
| **`SIM-S2`** | S–M | server | Add `--probe-undo` (strict on completed resolves + `Command_UndoMana`; soft warning log on prompt-resumed undo), `--policy=adversarial`, mana-source telemetry, and `sim-telemetry.md` output (**Suite 3**) | sim | `SIM-S1` |
| **`SIM-S3`** | S | webatrice | Add 4-context Playwright smoke helpers + **Suite 4** (`4p-combat-and-prompt.spec.ts`, `4p-reconnect.spec.ts`) | e2e | Refreshed `cockatrice-e2e-server`, `BLOCK-PANEL-FIX` (#194) |

---

## 8. Open Questions / Later Refinements
1. Tier B deck list curation: pick 4 representative 100-card Commander lists using well-covered Forge scripts (target ≥80% automated cards per deck so simulations exercise rich chains rather than immediately stalling on manual cards).
2. Consider adding `sim_runner --tier=a` directly to `ctest` (not labeled `bench`) so `server-tests.yml` runs Suite 1 + Suite 2 (Tier A) automatically on every push to `commander-rules`.

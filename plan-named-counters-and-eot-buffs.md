# Plan: named card counters, temporary EOT buffs (Pump), and advisory SBAs

Bases: server PRs cut from `commander/commander-rules`; webatrice PRs from `origin/main`. No stacked branches.
Paths: `PB` = `libcockatrice_protocol/libcockatrice/protocol/pb`, `R` = `libcockatrice_rules/libcockatrice/rules`, `G` = `libcockatrice_network/libcockatrice/network/server/remote/game`, `W` = `webatrice/packages`.

## 1. Why this exists (biggest corpus multipliers in `cov_final.txt`)
- `api:Pump` (**2,789 faces**) + `api:PumpAll` (**650 faces**) is the **#1 blocker in the entire 35,471-face Forge corpus** (and blocks hundreds of Attack/SpellCast triggers + combat tricks).
- `api:PutCounter` (**1,694 faces**) + `K:etbCounter` (**479 faces**) is blocked because Cockatrice card counters are currently unnamed integer color slots `0..5`. Unnamed counters also force a fragile "single counter kind heuristic" in `plan-creature-damage.md` for Planeswalker loyalty / Battle defense, block `+1/+1` & `-1/-1` counter P/T adjustment in PR #8 (`pt-statics`), and force webatrice PR #27 (`feat/saga-lifecycle`) to track Saga lore counters client-side.
- Lightweight non-blocking **Advisory State-Based Actions** (Legend Rule, 0-toughness, `+1/+1` vs `-1/-1` annihilation, unattached Auras) catch the most frequently missed Commander board checks without ever gating manual play.

## 2. Core decisions

### A. Named card counter types (backwards-compatible with slots 0..5)
1. **Wire format:** Add `optional string counter_type = 3;` to `ServerInfo_CardCounter` (`PB/serverinfo_cardcounter.proto`) and `optional string counter_type = 5;` to `Command_SetCardCounter` and `Event_SetCardCounter`.
2. **Canonical counter names (lowercase Forge-aligned):**
   - `"+1/+1"` (canonical id `100`), `"-1/-1"` (id `101`), `"loyalty"` (id `102`), `"lore"` (id `103`), `"defense"` (id `104`), `"charge"` (id `105`), `"shield"` (id `106`), `"stun"` (id `107`), `"oil"` (id `108`), `"time"` (id `109`), `"finality"` (id `110`), `"experience"` / custom strings (dynamically assigned ids `>= 200` per card).
   - Existing unnamed color counters `0..5` remain completely untouched (`counter_type` empty) for manual play and desktop clients!
3. **`Server_Card` storage:** Add `QMap<int, QString> counterTypes` alongside `QMap<int, int> counters` (cleared in `resetState()` and snapshotted in `ResolveSnapshotCard`). Helper `counterIdForType(const QString &type)` returns the canonical id for well-known types or allocates/reuses an id `>= 200` for arbitrary Forge counter names (`P1P1` -> `"+1/+1"`, `M1M1` -> `"-1/-1"`, `LOYALTY` -> `"loyalty"`, `LORE` -> `"lore"`, `DEFENSE` -> `"defense"`, etc.).
4. **Immediate pay-offs once S1 merges:**
   - **PR #8 (`pt-statics`):** `recomputeStatics()` adds `(count("+1/+1") - count("-1/-1"))` to computed P/T automatically (layer 7c).
   - **Planeswalkers & Battles (`plan-creature-damage.md`, `plan-combat.md` S5):** `loyaltyCounterOf()` checks explicit `"loyalty"` / `"defense"` counter first and only falls back to the single-counter heuristic if absent — works cleanly even when a Planeswalker also has shield/oil/brick counters!
   - **Sagas (webatrice PR #27):** Lore counters become server-held (`counter_type = "lore"`), surviving reconnects and visible to spectators/replays.
   - **Proliferate / "+1 all counters" safety:** Because `damage` stays on `AttrDamage` (not a counter), bumping counters never accidentally bumps marked damage, while Proliferate correctly sees named counters.

### B. `PutCounter`, `RemoveCounter`, and `etbCounter` (S2)
1. **Rules (`R/script_support.cpp`):** Add `PutCounter` (`CounterType$`, `CounterNum$`, `Defined$`, `ValidTgts$`) and `PutCounterAll` (`ValidCards$`, `CounterType$`, `CounterNum$`) plus `RemoveCounter` (`CounterType$`, `CounterNum$`, `Defined$`, `ValidTgts$`). `CounterNum$` accepts integer literals or `CountExpr` from PR #8.
2. **Resolver (`G/server_card_effects.cpp`):** Reuses `ResolveUndoStep::CardCounter` (extended with `QString counterType`) so `Command_UndoResolve` reverses counter changes cleanly (and restores pre-resolve counter types in `ResolveSnapshotCard`).
3. **`K:etbCounter` (479 faces):** Feeds directly into `plan-replacement-effects.md` S6 (`applyEnterReplacements`) using `counterIdForType()` — e.g., Walking Ballista / Planeswalkers starting loyalty / Sagas entering with 1 `lore` counter / Hydras.

### C. Temporary End-of-Turn Buffs (`Pump` / `PumpAll`, S3)
1. **Storage on `Server_Game` (no shadow drift):**
   - `struct EndOfTurnBuff { int targetPlayerId; int targetCardId; int addPower; int addToughness; QStringList addKeywords; QString sourceName; };`
   - Owned by `Server_Game::eotBuffs`, pruned automatically whenever a card leaves its `TABLE` zone (hook next to `CombatState` / arrow pruning) or when a player concedes/leaves.
   - Cleared on every turn change inside `Server_Game::setActivePlayer()` (right next to creature damage clearing), gated on `automateCardEffects`, followed by `recomputeStatics(ges)` and one `EOT_BUFFS_CLEARED` notice (notice 39) if any buffs expired.
2. **Layer integration:**
   - `recomputeStatics()` (from PR #8) folds active `eotBuffs` into displayed P/T (layer 7c) and writes compact `ServerInfo_Card.eot_buffs` (field 22, e.g., `"+3/+3, Trample"`) so clients can render a distinct EOT pill alongside P/T.
   - `combatKeywordsOf()` (from `plan-combat.md` S2) merges `eotBuffs.addKeywords` (Flying, Trample, Deathtouch, Lifelink, First Strike, Double Strike, Vigilance, Menace, Indestructible, Hexproof, Reach) so combat tricks like Giant Growth, Craterhoof Behemoth, Overrun, and Heroic Intervention work seamlessly in combat math!
3. **Resolver & Undo:**
   - `api:Pump` (`NumAtt$`, `NumDef$`, `KW$`, `ValidTgts$`, `Defined$`) and `api:PumpAll` (`ValidCards$`, `NumAtt$`, `NumDef$`, `KW$`) — accepts integer literals or `CountExpr` (so Craterhoof Behemoth's `Count$Valid Creature.YouCtrl` works!).
   - Unsupported `Pump` params (`Permanent$ True`, `Duration$ UntilYourNextTurn`, `IsCurse$ True` with custom triggers, unknown keywords) return stable reasons (`pump-param:...`) and stay manual.
   - `ResolveUndoStep::EotBuff { QList<EndOfTurnBuff> added; }` removes the exact buffs on `Command_UndoResolve` and re-runs `recomputeStatics(ges)`.
4. **Reconnect:** `Server_Game::createGameStateChangedEvent` / `createGameJoinedEvent` already send `ServerInfo_Card` (carrying computed `pt` + `eot_buffs`).

### D. Advisory State-Based Actions (S4, never blocks manual play)
- After `CardEffectResolver::resolve()`, `CombatResolver::deal()`, and `recomputeStatics()`, run a read-only `Server_Game::checkAdvisorySbas(ges)` pass when `automateCardEffects` is on:
  - **Legend Rule (`SBA_LEGEND_RULE = 36`):** A player controls 2+ face-up Legendary permanents with the same canonical name (unless a face-up `S:Mode$ Continuous` / Mirror Box rule disables legend rule -> skip silently). Notice names the duplicates; controller moves extras manually.
  - **0-Toughness (`SBA_ZERO_TOUGHNESS = 37`):** A face-up creature has known computed toughness `<= 0` (e.g., from `-1/-1` counters or `-X/-X` Pump). Notice names the creature (or optional auto-move inside the `Resolve` that caused it, matching `plan-creature-damage.md` Decision 4 — confirm with Dan before S4).
  - **Unattached Aura (`SBA_UNATTACHED_AURA = 38`):** A face-up Aura on the table has `parentCard == nullptr`. Notice only.
  - **`+1/+1` & `-1/-1` counter cancellation:** Inside `Resolve` (when both counter types are present on the same card after resolution), cancel `min(p1p1, m1m1)` cleanly with undo steps; on manual edits, notice only.
- Deduplicated per command so repeated notices don't spam the log.

## 3. Protocol (reserved in `proto-numbers.md`)
- `PB/serverinfo_cardcounter.proto`: `optional string counter_type = 3;`
- `PB/command_set_card_counter.proto`: `optional string counter_type = 5;`
- `PB/event_set_card_counter.proto`: `optional string counter_type = 5;`
- `PB/serverinfo_card.proto`: `optional string eot_buffs = 22;` (human/structured summary of active until-EOT buffs)
- `PB/event_game_log_notice.proto`: `SBA_LEGEND_RULE = 36`, `SBA_ZERO_TOUGHNESS = 37`, `SBA_UNATTACHED_AURA = 38`, `EOT_BUFFS_CLEARED = 39`

## 4. Slices (priority order)
| # | Repo | Content | Needs |
|---|---|---|---|
| **S1** | server | Named counter types (`counter_type` on proto + `Server_Card` + `ResolveSnapshotCard`), `+1/+1`/`-1/-1` P/T adjustment in `recomputeStatics()`, explicit `"loyalty"`/`"defense"` lookup in `loyaltyCounterOf()`. Desktop client ignores unknown optional field 3/5 safely. | PR #8 (`pt-statics`) merged |
| **S2** | server | `PutCounter`, `PutCounterAll`, `RemoveCounter` in `script_support.cpp` + `CardEffectResolver` + undo. Feeds `K:etbCounter` in `plan-replacement-effects.md` S6. | S1 merged |
| **S3** | server | `EndOfTurnBuff` on `Server_Game`, pruning + `setActivePlayer` clear + `EOT_BUFFS_CLEARED`, `recomputeStatics` + `combatKeywordsOf` integration, `Pump` & `PumpAll` in `CardEffectResolver` + undo, `ServerInfo_Card.eot_buffs`. | PR #8 + `plan-combat.md` S2 (`combatKeywordsOf` seam) |
| **S4** | server | `checkAdvisorySbas` (Legend Rule, 0-toughness, Unattached Aura, `+1/+1`/`-1/-1` cancellation inside Resolve). | S1 + S3 |
| **W1** | webatrice | Submodule bump, `datatrice` `counterType` on card counters, distinct `SeatCard` pills for `+1/+1`, `-1/-1`, `loyalty` (shield icon), `lore` (chapter badge), `stun`/`shield`, card menu "Add named counter > ...", sync PR #27 Saga lore counters to server `counter_type = "lore"`. | S1 merged + PR #27 merged |
| **W2** | webatrice | `SeatCard` EOT buff badge (`eotBuffs`), log descriptors for notices `36–39`, quick-action "+1/+1" / "Loyalty" / "Lore" buttons in `plan-webatrice-ux-polish.md` W4. | S3 + S4 merged |

## 5. Tests
- `tests/rules/card_script_test.cpp`: `PutCounter`/`PutCounterAll`/`RemoveCounter` and `Pump`/`PumpAll` (integer + `CountExpr` + keywords + refused params).
- `tests/movecard_tests/card_effects_test.cpp`:
  - Named counters survive reconnect, feed P/T (`+1/+1` raises, `-1/-1` lowers), undo restores type + value.
  - Planeswalker with both `"loyalty"` and `"shield"` counters loses loyalty cleanly on Bolt.
  - Giant Growth / Overrun / Craterhoof apply P/T + keywords until `setActivePlayer`, clear on turn change, prune on zone leave, and undo cleanly.
  - Advisory SBAs fire once per condition and never block manual moves.
- `tests/rules/forge_coverage_test.cpp`: verify before/after face counts on `api:Pump`, `api:PumpAll`, `api:PutCounter`.

## 6. Risks
- **Desktop clients** only know color ids `0..5` for `ServerInfo_CardCounter`: map ids `>= 100` safely in desktop client's `CardItem::setCounter` (clamp color palette index modulo 6 or render a neutral badge) so desktop users don't crash on named counters.
- **Sticky manual P/T override (`ptOverride` from PR #8):** When a player manually edits P/T, `pt-statics` respects the override; `Pump` should either refuse with `"manual P/T override active"` or apply as a delta on top of the override (prefer delta on top + clear note in log, consistent with `plan-creature-damage.md` Decision 3).

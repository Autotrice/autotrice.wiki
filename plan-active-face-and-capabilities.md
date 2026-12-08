# Plan: active card face, rules capabilities, and protocol hygiene

Bases: server PRs cut from `commander/commander-rules`; webatrice PRs from `origin/main`. No stacked branches: each slice merges before dependents cut.
Paths: `PB` = `libcockatrice_protocol/libcockatrice/protocol/pb`, `R` = `libcockatrice_rules/libcockatrice/rules`, `G` = `libcockatrice_network/libcockatrice/network/server/remote/game`, `W` = `webatrice/packages`.

## 1. Why this exists (force multipliers across active plans)
1. **Multi-face blindness blocks 4 parallel plans.** Split cards (`Fire // Ice`), MDFCs, Adventures, and transformed DFCs currently refuse or drop out across `plan-creature-damage.md` (§8), `plan-mana-costs.md` (§Risks), `plan-target-highlighting.md` (§Other cases), and `plan-replacement-effects.md` (§5) because `Server_Card` only stores the full card name (`cardRef.name`) and never records which face was cast or is currently face-up. Meanwhile webatrice PR #29 (`feat/dfc-flipside-and-details`) already lets players cast/flip DFC backsides from hand. One small `active_face` field unlocks all five at once.
2. **Protocol number drift across parallel worktrees.** Multiple agents edit `.proto` files in parallel; `plan-stack-priority.md` and `plan-target-highlighting.md` already drifted from `proto-numbers.md`. Checking a registry and an automated collision test into the server repo turns number collisions into an instant CI failure instead of a merge-time surprise.
3. **Client/server feature negotiation & automation transparency.** As rules slices roll out incrementally across servers (prompts, combat, priority, creature damage, named counters), webatrice should know which capabilities the connected server actually supports (and whether a Forge `cardsfolder` is loaded) rather than probing commands until `RespFunctionNotAllowed`. Players also need an on-demand way to see whether a card is Automated, Partial, or Manual (+ the `checkSupport` reason) in the Card Info sidebar.
4. **Parse-once caching & cross-subsystem tests.** Watcher and replacement scans run on every gated command; parsing `TriggerSpec` / `ReplacementSpec` / `ManaAbility` once per `CardFace` avoids repeated string parsing. A small multi-subsystem CTest integration suite guards interactions as slices merge.

## 2. Core decisions
1. **`active_face` on `Server_Card`, never mutating `cardRef.name`.**
   - `Server_Card` gains `QString activeFace` (empty = default/front face or single-face card). `cardRef.name` stays the canonical card name so decks, ownership, commander identity, replays, and desktop clients never lose identity.
   - `Server_Card::resetState()` clears `activeFace` when returning to hidden zones (`hand`, `deck`, `grave`, `exile`, `sideboard`, `command`), while preserving it across `stack -> table` so an MDFC permanent cast on its back face enters the battlefield on that back face! (A manual move from `hand`/`grave`/`exile`/`command` to `stack` or `table` sets `activeFace` if `CardToMove.active_face` is provided.)
   - Mid-battlefield transforms (e.g., DFC flip in PR #29, Daybound/Nightbound, Saga chapter 3 transform) use `Command_SetCardAttr` with `AttrActiveFace = 10` (`attr_value` = face name, or empty string for front face).
   - `Command_ResolveCard` gains optional `string face_name = 2`: if set and non-empty, overrides `card->getActiveFace()` for that resolve (lets older moves or split casts pick the half at resolve time too).
   - `faceOf(library, card)` (shared helper in `G/server_rules_support.*`) resolves in priority order: `card->getActiveFace()` (if non-empty and matches one of the card's script faces) -> `card->getName()` (exact face match) -> front face for single-face/transform cards -> ambiguous (`nullptr` / `lookup.face < 0`) only for unpicked Split/Adventure faces.
2. **Checked-in Proto Registry + CI collision check (server S1).**
   - Add `docs/proto-registry.md` in `cockatrice-commander` mirroring `cockatrice-plans/proto-numbers.md`.
   - Add `tests/protocol/proto_numbers_test.py` (registered in CTest) scanning all `.proto` files under `libcockatrice_protocol` for:
     - Duplicate `extend GameCommand`, `extend GameEvent`, `extend Response`, `extend CommandContainer`, `extend SessionCommand`, `extend RoomCommand` field numbers.
     - Duplicate `Event_GameLogNotice::NoticeType` and `CardAttribute` enum values.
     - Duplicate field numbers within `ServerInfo_Card`, `ServerInfo_Game`, `Event_GameStateChanged`, `CardToMove`.
3. **Rules capabilities bitmask on `ServerInfo_Game` (server S3).**
   - New message `RulesCapabilities` (or `uint64 rules_capabilities = 25` bitmask on `ServerInfo_Game`, populated in `Server_Game::getInfo()`):
     - bit 0: `forge_scripts_loaded` (cardsfolder present and non-empty)
     - bit 1: `active_face`
     - bit 2: `creature_damage`
     - bit 3: `valid_targets`
     - bit 4: `prompt_protocol`
     - bit 5: `combat_model`
     - bit 6: `stack_order`
     - bit 7: `priority_passing`
     - bit 8: `named_counters`
     - bit 9: `mana_costs`
     - bit 10: `card_support_query`
   - Additive: older servers omit field 25 (`0`), and webatrice falls back to today's behavior.
4. **Card support transparency query (`Command_QueryCardSupport` = 1342, `Response_CardSupport` = 1305).**
   - Stateless read-only request: `{ optional string card_name = 1; optional string face_name = 2; }`.
   - Replies to requester only (`Response_CardSupport`): `{ optional SupportStatus status = 1; repeated string reasons = 2; optional string summary = 3; repeated string face_names = 4; }` where `SupportStatus` is `AUTOMATED | PARTIAL | MANUAL | NO_SCRIPT`.
   - Never queues game events; no hidden-info leakage (only evaluates public card scripts by name, never board state). Client caches responses in memory per `(cardName, faceName)` for the session.
5. **Hidden information & desktop client safety.**
   - When `card->getFaceDown()` is true, `Server_Card::getInfo()` omits `active_face` for players who cannot see the card (same guard as `name`/`provider_id`).
   - Desktop client: add `AttrActiveFace` no-op/log case in `libcockatrice_game/.../player_event_handler.cpp` and `replay_event_index.cpp` so older desktop builds never misinterpret enum 10 as `AttrTapped` (ship server + desktop case together, same rule as `AttrDamage`).

## 3. Protocol (reserved in `proto-numbers.md`)
- `PB/card_attributes.proto`: `AttrActiveFace = 10;`
- `PB/command_move_card.proto` (`CardToMove`): `optional string active_face = 5;`
- `PB/serverinfo_card.proto` (`ServerInfo_Card`): `optional string active_face = 21;`
- `PB/command_resolve_card.proto` (`Command_ResolveCard`): `optional string face_name = 2;`
- `PB/serverinfo_game.proto` (`ServerInfo_Game`): `optional uint64 rules_capabilities = 25;`
- `PB/command_query_card_support.proto`: `Command_QueryCardSupport` (`GameCommand ext = 1342`)
- `PB/response_card_support.proto`: `Response_CardSupport` (`Response ext = 1305`, `CARD_SUPPORT = 1305` in `response.proto`)

## 4. Slices (priority order)
| # | Repo | Content | Needs |
|---|---|---|---|
| **S1** | server | `docs/proto-registry.md` + CTest `proto_numbers_test` checking zero duplicate extension/enum/field numbers across all `.proto` files. Zero runtime changes. | start anytime |
| **S2** | server | `active_face` on `Server_Card`, `CardToMove`, `ServerInfo_Card`, `AttrActiveFace = 10`, `Command_ResolveCard.face_name`, `faceOf()` resolution order, face-down privacy guard, `ResolveSnapshotCard.activeFace` for undo, desktop `AttrActiveFace` log handler. Tests: `card_effects_test.cpp` (split half Fire/Ice, MDFC back-face cast & persist stack->table, DFC transform updates `faceOf`, face-down hides `active_face`, undo restores face) + `reconnect_test.cpp`. | start after PR #8 (`server_rules_support`) merges to avoid textual conflict |
| **S3** | server | `ServerInfo_Game.rules_capabilities` bitmask, `Command_QueryCardSupport` / `Response_CardSupport`, cached parsed specs on `rules::CardFace` (`cachedTriggers` / `cachedReplacements` / `cachedManaAbilities`), and multi-subsystem `tests/movecard_tests/rules_integration_test.cpp`. | after S2 |
| **W1** | webatrice | Submodule bump, `sockatrice` + `datatrice` `activeFace` on card model & `AttrActiveFace` reducer, wire PR #29 DFC flipside play/flip to send `active_face` / `AttrActiveFace`, add Split/Adventure face chooser when casting from hand (defaulting to card's chosen half), read `rulesCapabilities` selector. | S2 merged + PR #29 merged |
| **W2** | webatrice | `queryCardSupport` command + session cache, Automated / Partial / Manual pill + `checkSupport` reason in `CardInfo` sidebar and `SharedStackPanel` tooltip. | S3 merged |

## 5. Risks
- `AttrActiveFace = 10` has the same stale-client enum risk as `AttrDamage = 8`: desktop handler and webatrice submodule bump must ship before enabling `AttrActiveFace` in production UI.
- `active_face` string is client-supplied: server validates that it matches a face name in `CardScriptLibrary` before trusting it for rules lookup (invalid strings fall back to front/ambiguous, never crash; still stored for visual display only if within `MAX_TEXT_LENGTH`).
- Re-syncing `docs/proto-registry.md` with `cockatrice-plans/proto-numbers.md`: once S1 merges, `docs/proto-registry.md` becomes the canonical checked-in source and `cockatrice-plans/proto-numbers.md` links to it.

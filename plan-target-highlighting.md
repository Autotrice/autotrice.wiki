# Plan: valid-target highlighting (server-computed)

## Decision
- Compute on the server with a request/response command. No TS port of ValidSelector: the resolver already owns TargetSpec/ValidSelector/keyword refusal, and the client has no Forge scripts.
- Rejected: pushing an event when a card enters the stack. It would need a private per-caster event recomputed on every board change, and does not cover arrows dragged from hand.
- Highlighting is advisory. Arrows to any target stay allowed; Command_ResolveCard still re-checks at resolve.

## Protocol (additive, proto2 extensions)
- `command_query_valid_targets.proto`: `Command_QueryValidTargets { optional sint32 card_id = 1 [default = -1]; optional string zone = 2; }`, GameCommand ext and `QUERY_VALID_TARGETS = 1303`. `zone` is the requester's own `stack` (default) or `hand`.
- `response_valid_targets.proto`: `Response_ValidTargets` as Response ext, `VALID_TARGETS = 1300` in response.proto:
  - `status`: `OK`, `NO_SCRIPT`, `NO_TARGETS`, `UNSUPPORTED` (selector part, several SP modes, several targeted links, split card, face-down spell); `reason` string for the non-OK cases.
  - `repeated CardRef legal_cards` and `repeated CardRef unknown_cards` (`player_id` = battlefield owner, `card_id`; zone is always table), `repeated sint32 legal_player_ids`.
  - Any table card or player not listed is illegal. `unknown_cards` are neither highlighted nor dimmed.
- No game events are queued, so nothing reaches other players, spectators or the replay.

## Server PR (branch `valid-target-query`, cut from commander-rules f832fcaf0)
1. `libcockatrice_protocol/.../pb`: the two protos, CMakeLists.txt, game_commands.proto, response.proto.
2. `server_card_effects.cpp/.h`: split `findTarget` so the resolver and the query share one check.
   - `targetedLink(face)`: single SP ability, SubAbility$ chain walk, first link with ValidTgts$ (lifted from `CardEffectResolver::resolve`). It needs only `TargetSpec::isSupported()`, not `checkSupport` of the effects, so a spell whose effect is not automated still gets highlighting.
   - `cardTargetLegality(library, caster, spec, card)` -> Legal / Illegal / Unknown + reason: table zone only, live controller, `spec.cards.matches(factsOf(...))`, then Shroud and opposing Hexproof = Illegal, Protection and Ward = Unknown (the cases the resolver sends to "resolve it by hand").
   - `playerTargetLegality(spec, caster, player)`: conceded players and `OpponentsOnly` vs caster.
   - `findTarget` calls these and keeps its current refusal strings (existing tests must pass unchanged).
   - New `CardEffectResolver::validTargets(const Server_Card *spell, ValidTargets &out)` loops `livePlayers` and their table zones.
3. `Server_AbstractParticipant::cmdQueryValidTargets` (default RespFunctionNotAllowed, switch case next to RESOLVE_CARD) and `Server_Player::cmdQueryValidTargets` in server_player.cpp: same guards as `cmdResolveCard` (automate flag, started, not conceded, library present), card looked up only in the caller's own stack or hand (else RespNameNotFound), response set on `rc`.
4. docs/forge-rules.md: move highlighting from "later work" to a done step; list the gaps below.

Hidden information
- Only table cards are evaluated; hand, library, graveyard and exile targets are never listed.
- A face-down permanent is evaluated as a typeless 2/2 creature and its script keywords are skipped (`factsOf` and the keyword loop already do this), so the answer cannot reveal its identity.
- The source must be the caller's own card; spectators and judges get RespFunctionNotAllowed.
Other cases
- No script (most tokens) as a target: `Match::Unknown` -> `unknown_cards`. As the source: `NO_SCRIPT`.
- Split card (`lookup.face < 0`): `UNSUPPORTED`, same as resolve. Transform/MDFC use the face name the card currently shows.
- Not seen: granted keywords, player hexproof, colour-based protection. Documented, same as resolve.
- Performance: one pass over table cards with a cached script lookup per query; no caching needed.
- Desktop client: no change. It never sends the command and ignores nothing new.

Server tests
- tests/rules/card_script_test.cpp: TargetSpec player/card split cases already exist; add `Any` + unsupported term.
- tests/movecard_tests/card_effects_test.cpp (uses server_test_helpers.h):
  - Destroy `Creature.OppCtrl`: own creature illegal, opposing creature legal, land illegal.
  - `Any`: all live players and creatures legal; conceded player absent. `Opponent`: caster absent.
  - Shroud and opposing Hexproof absent; own Hexproof legal; Protection/Ward and scriptless token in `unknown_cards`.
  - Face-down hexproof card answers the same as a face-down vanilla card.
  - Source in own hand works; another player's stack card -> RespNameNotFound; spectator and non-automated game -> RespFunctionNotAllowed.
  - `NO_SCRIPT`, `NO_TARGETS` (Wrath), `UNSUPPORTED` (cmcLE3, split, two SP modes).
  - Query queues no game events; existing resolve refusal strings unchanged.

## Webatrice PR (branch `feat/valid-target-highlighting`, cut from main)
1. sockatrice: `src/commands/game/queryValidTargets.ts` (pattern of dumpZone.ts: `responseExt`, `onSuccess`, `onError` -> cleared), export in commands/game/index.ts, `validTargetsReceived` on `IGameResponse` (types/WebClientResponse.ts) and the `__mocks__/WebClient.ts` mock.
2. datatrice: `GameResponseImpl.validTargetsReceived`; `validTargetsReceived` / `validTargetsCleared` in game.actions.ts; `validTargets?: { source, status, legalCardKeys, unknownCardKeys, legalPlayerIds }` on the game entry (game.interfaces.ts, new game.reducer case); `getValidTargets` and `getTableSignature` (ids, tapped, faceDown, name of all table cards, player conceded flags) in game.selectors.ts. Cleared on game leave/disconnect.
3. webatrice `hooks/useValidTargets.ts` (called from Game.tsx beside `useGameArrowInteractions`):
   - Focus spell = the arrow drag source or `pendingTarget.pending` arrow source when it is the local player's stack or hand card ("aiming"); otherwise the local player's newest stack card with no arrow from it ("passive").
   - Only when `info.automateCardEffects`, not spectator, not replay. Sends the query when the focus spell changes.
   - Staleness: re-query, debounced 150 ms, when `getTableSignature` changes; drop responses whose source no longer matches the focus spell; clear when focus ends. Cards that entered after the snapshot stay neutral until the refresh.
4. Rendering: add `validTargets` and `aiming` to `CardVisualStateContext`; Battlefield.tsx card wrapper and PlayerInfoPanel.tsx player target set `data-target-legality="legal|illegal"`; Game.css rules: ring on legal in both modes, dim illegal only while aiming. Status other than OK renders nothing. Stack, hand, graveyard and exile cards are never marked.
5. Arrow code (`useArrowDrag`, `usePendingTarget`, `arrowResolution`) keeps accepting every target.
6. Changeset in .changeset/.

Webatrice tests (vitest; `npm test`, `npm run test:integration`)
- sockatrice `queryValidTargets.spec.ts`: sends the ext, maps the response, error -> cleared.
- datatrice game.reducer.spec.ts and game.selectors.spec.ts: received/cleared, signature changes on move, tap, flip.
- `useValidTargets.spec.tsx`: gating on automateCardEffects/spectator, query on drag start and on pending arrow, passive mode, debounce re-query, stale response dropped, clear on cancel.
- Battlefield and PlayerInfoPanel specs: attributes for legal/illegal/unknown, none when status is not OK.
- Game.arrowDestinations.spec.tsx: an arrow to an illegal target is still sent.
- The e2e servatrice (docker/servatrice) has no forge cardsfolder, so the round trip is checked by hand against a local server.

## Sequencing
1. Open the server PR first. The proto shape is the contract; review it before the client hardens.
2. Develop webatrice against the server branch meanwhile: `git -C vendor/cockatrice fetch commander valid-target-query`, checkout FETCH_HEAD, `npm run -w @cockatrice/sockatrice proto:generate` (generated code is not committed). Keep the PR as a draft with the submodule pointer on the branch SHA.
3. After the server PR merges, set vendor/cockatrice to the commander-rules merge commit (as in #14, d2a5c204) as the last commit, then mark ready. A squash merge makes the branch SHA unreachable, so the re-bump is required either way.
4. Deploy order: server before client. An old server answers the unknown command with an error and the client shows no highlighting.

## Risks and open points
- feat/stack-rework (another session, uncommitted) touches the stack UI. Cut the webatrice branch after it merges, or expect conflicts in Game.tsx and stack components.
- Passive mode (ring without dimming while a spell just sits on the stack) is a choice; drop it if it is noisy.

## Decision (Dan, 2026-12-04)
Drop the always-on passive mode. Query and highlight only (a) while actively aiming a resolve/arrow and (b) while hovering a spell in SharedStackPanel. No re-query on every tap/move otherwise. Server Command_QueryValidTargets is unchanged.

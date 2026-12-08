# Plan: shared stack, priority passing and auto-pass (Commander multiplayer)
Read from: cockatrice-plan-base @ f832fcaf0 (commander-rules), branch etb-triggers (unmerged), webatrice feat/stack-rework @ 827257c8.
Note: that checkout now has ONE uncommitted change (`M vendor/cockatrice`, the submodule pointer), not 26 files; the rest is in 827257c8.
Server paths below are under libcockatrice_network/libcockatrice/network/server/remote/game/ (G/) and libcockatrice_protocol/libcockatrice/protocol/pb/ (P/).
## 1. Decisions
1. Stack order: KEEP per-player stack zones, ADD a game-level order. Zones stay the owner of cards (MoveCard, arrows, Command_ResolveCard,
   ResolveRecord/undo, desktop client, offered-trigger tokens all keep working). Server_Game gains `QList<StackRef{playerId,cardId}> stackOrder`
   (bottom to top). Card ids are per player (Server_AbstractPlayer::newCardId) and change on cross-player/face-down moves, so the ref is the pair.
2. Priority is tracked, never enforced as a gate. No existing command is refused because of priority. Only Command_PassPriority is holder-only.
   The game flag is "priority passing" (the "enforce priority" toggle); off = today's behaviour exactly.
3. Auto-pass settings live on the server (Server_Player), evaluated when priority is granted. Works with a background tab, survives reconnect, no client races.
4. Scope: needs commander_rules and max_players >= 3 at create (refused otherwise, like automate_card_effects without a cardsfolder). The engine is
   N-player generic, so a pod that shrinks to 2 keeps working; nothing 2-player-specific is designed. Independent of automate_card_effects.
## 2. Server design
Stack order (G/server_game.{h,cpp}, G/server_cardzone.cpp)
- Hook the one choke point: Server_CardZone::insertCard / removeCard when zone name == ZoneNames::STACK call game->stackCardAdded/Removed(player, card).
  This covers MoveCard, createToken (trigger offers), destroy-on-move, concede clearZones, resolver moves and undo without touching each path.
- Same-zone stack->stack move (owner reorders): keep global slot relative to that owner's neighbours instead of jumping to top. Id change = remove+add.
- Changes only set `stackDirty`; `Server_Game::flushRulesState(ges)` emits one Event_StackChanged (full list, idempotent) after the command's own events.
  Call it at the end of Server_AbstractParticipant::processGameCommand (cmdJudge goes through it too) and in nextTurn, setActivePhase, removeParticipant, cmdConcede.
- ResolveRecord gets `globalStackIndex`; CardEffectResolver::undo restores the spell at that global slot (today only originalStackIndex per zone).
Priority engine (new G/server_priority.{h,cpp}, class PriorityEngine owned by Server_Game, always called under gameMutex)
- State: enabled, holder (-1 none), passed set, seq, awaitingResolve (StackRef or none), deadline, per-player consecutiveTimeouts.
- Turn order = existing seatOrder + turnOrderReversed, skipping conceded and departed players (same walk as Server_Game::nextTurn; factor out `nextLivingPlayer`).
- Grant rules: (a) step begins (setActivePhase; phase 0 untap gets no priority): passes cleared, active player holds. (b) card added to any stack by P:
  passes cleared, P holds (caster retains priority; default auto-pass "after my own spell" hands it on). (c) card leaves a stack (resolved, countered,
  declined trigger, moved by hand): passes cleared, active player holds. (d) Command_PassPriority by holder: next living player in turn order.
- All living players passed in a row: stack non-empty -> awaitingResolve = top; its controller is prompted (Event_PriorityChanged.awaiting_resolution).
  They use Command_ResolveCard or move it by hand; rule (c) then restarts the round. Stack empty -> server advances: setActivePhase(next) or nextTurn().
- Turn-based actions on a server-driven advance only: untap-all for the new active player at phase 0 then straight to upkeep, drawCards(1) at phase 2.
  Manual Command_SetActivePhase / Command_NextTurn stay allowed (active player or judge), reset the engine via rule (a) and run no turn-based actions.
Never deadlock
- Conceded/left/kicked: removed from the round at once (hooks in Server_AbstractPlayer::cmdConcede, Server_Game::removeParticipant); if holder, pass on.
- Disconnected (userInterface null, pingTime -1): auto-pass after a short grace (10 s). AFK: per-game `priority_timeout_seconds` (0 = off, default 60);
  on expiry the server passes for them with a PRIORITY_TIMEOUT notice; after 2 in a row it sets their "pass until I act" yield, cleared by any command of theirs.
  Both run from Server_Game::pingClockTimeout (already a 1 s tick under gameMutex) -> PriorityEngine::tick().
- awaitingResolve with an absent controller: timeout cannot resolve a card safely, so it only posts a notice; exits are the controller acting, concede/kick
  (clearZones empties their stack -> rule c), host/judge Command_PassPriority{player_id}, the active player changing phase, or the host turning the mode off.
- Auto-pass loop is bounded: at most one full lap per grant, then it must stop on a human or reach all-pass.
Auto-pass (settings message AutoPassSettings on Server_Player, set with Command_SetAutoPass)
- stops_own_turn / stops_other_turns (phase bitmasks; defaults own: main1, declare attackers, main2; others: none): empty stack + no stop here -> pass.
- pass_own_spells (default on), pass_until_end_of_turn (one-shot, cleared in setActivePlayer and by the player adding to a stack), yield_until_i_act.
- stop_when_targeted (default on): overrides every auto-pass while a stack card has a Server_Arrow at the player or a card on their battlefield.
- stop_on_opponent_spell (default on): never auto-pass a non-empty stack unless pass_when_nothing below says so.
- pass_when_nothing: asks the seam `IActionOracle::mayAct(player, ctx) -> Yes | No | Unknown`; only No auto-passes.
Seam for the mana/costs plan (new G/priority_oracle.h)
- `IActionOracle` is the only way priority code asks "could this player do anything". v1 `ConservativeActionOracle` needs no mana: No only when every card in
  hand and command zone has a script and is sorcery-speed outside the player's own empty-stack main phase (no Instant type, no Flash), no graveyard/exile card
  has a cast-from-there keyword, and no untapped permanent has a non-mana `A:AB$` line. Any scriptless card, or no cardsfolder, gives Unknown (= stop).
- The mana plan later supplies `ManaActionOracle` (affordability from its pool/cost types) behind the same interface; priority never reads mana state.
- Reverse hook for the mana plan: `Server_Game::stepEnding(oldPhase)` called before any phase change, for emptying pools. Costs are still not checked on cast.
Triggers (after etb-triggers merges)
- Server_Game::offerTriggers sorts pending offers APNAP (active player first, then turn order) before createTokenCard, so stackOrder is APNAP by construction;
  a controller reorders their own contiguous tokens with a stack->stack move until someone passes. Offers then follow rule (b) with holder = active player.
Undo
- Command_UndoResolve: unchanged authority (caster or judge); restore at globalStackIndex, then rule (c) semantics with passes cleared.
- Command_PassPriority{take_back=true}: allowed for the last passer while `seq` shows only passes since (no resolve, no step advance, no stack change).
  An all-pass result is not undone by this; the active player can step the phase back by hand and UndoResolve covers resolves.
Reconnect / join
- Event_GameStateChanged carries stack_order, priority state and (recipient only) own AutoPassSettings. Add to BOTH builders:
  Server_Game::createGameStateChangedEvent and the separate player_list block in createGameJoinedEvent. Settings stay on Server_Player across a dropped socket.
## 3. Protocol (numbers chosen clear of unmerged branches; notice 13 is already claimed twice, by etb-triggers and partial-resolve-warning)
- P/room_commands.proto Command_CreateGame: `priority_passing = 18`, `priority_timeout_seconds = 19`. P/serverinfo_game.proto: `priority_passing = 19`.
  G/game_config.h GameConfig.priorityPassing/priorityTimeoutSeconds; server_protocolhandler.cpp cmdCreateGame validation; Server_Game::getInfo.
- Commands (P/game_commands.proto + new files): PASS_PRIORITY = 1310 {player_id (host/judge only), take_back}; SET_AUTO_PASS = 1311 {AutoPassSettings};
  SET_PRIORITY_MODE = 1312 {enabled, timeout_seconds} host/judge, mid-game.
- Events (P/game_event.proto): STACK_CHANGED = 2030 {repeated StackEntry{player_id, card_id}}; PRIORITY_CHANGED = 2031 {enabled, holder_id,
  repeated passed_ids, repeated auto_passed_ids, awaiting_resolution StackEntry, seconds_left, seq, reason enum}.
- Event_GameStateChanged: `repeated StackEntry stack_order = 10`, `PriorityState priority = 11`, `AutoPassSettings own_auto_pass = 12`.
- Event_GameLogNotice: PRIORITY_TIMEOUT = 20, PRIORITY_AUTO_ADVANCED = 21. game_event_context.proto: Context_PriorityAdvance (marks server-driven phase events).
## 4. What this changes in feat/stack-rework (build on it, keep the panel)
- game.stackOrder stays, but its source changes: reducer for Event_StackChanged / GameStateChanged.stack_order writes it. pushStackOrder/removeStackOrder
  (game.reducer.helpers.ts, called from game.reducer.primitives.ts) become a fallback used only until a server order has been seen for that game. Today the
  list is arrival-order guesswork and is deleted on every full resync (`delete game.stackOrder` in the players-replace reducer), so a reconnecting client
  falls back to seat-concatenated order and disagrees with the table. summarizeStack(seats, stackOrder) and its spec stay as they are.
- SharedStackPanel footer: "Waiting on {name}" names the owner of the top card; it must name the priority holder. Resolve is offered on any selected own item
  and by double-click; with priority on, the primary Resolve shows only for awaiting_resolution on your item, and resolving anything else is a menu override.
- resolveItem decides spell vs permanent on the client (knownPermanent -> MoveCard to battlefield). Stays as the fallback; the server takes over in S5.
- playToStack preference (usePreference in useGameDnd, HandCardMenu, usePlayerTargetCommands, useHandCardOps): forced on while priority_passing is on,
  otherwise a cast never reaches a stack and passes are not reset. Lands still bypass.
- TurnBar "Pass" (useTurnBar handlePass = pass turn) and useNextPhaseAction (client untap/draw follow-ups) collide with pass priority: see W2.
## 5. Webatrice UI (packages/sockatrice, packages/datatrice, packages/webatrice)
- Priority indicator: ring + "Priority" chip on the holder's seat (PlayerBoard), holder name and countdown in TurnBar, passed players dimmed in the turn order.
- Pass button: primary button in SharedStackPanel footer and TurnBar when you hold priority; label "Pass" / "Resolve" (awaiting, your card) / "Waiting on X".
- Shortcuts (feature-widgets/shortcuts/defaults.ts, hooks/useGameShortcuts.ts): game.passPriority (Space), game.passUntilEndOfTurn (Shift+Space),
  game.takeBackPass; in priority mode the existing next-phase action sends passPriority instead and skips nextPhaseActionPlan follow-ups.
- Stops: toggle dots on PhaseTrack steps (own turn / others' turns rows), auto-pass popover with the switches of section 2; stored via Command_SetAutoPass and
  mirrored into a preference so they are re-sent on join. CreateGameDialog (useCreateGameForm, createGameDefaults, createGamePresets): "Priority passing" + timeout,
  enabled only with Commander rules and 3+ players. Host menu: turn priority passing off/on, pass for an absent player.
## 6. Slices, in priority order (server PRs cut from commander-rules, webatrice PRs from main, each cut only after its dependencies have merged)
S1 Server: global stack order. stackOrder, zone hooks, flushRulesState, Event_StackChanged, GameStateChanged.stack_order, ResolveRecord.globalStackIndex.
   Tests: new tests/movecard_tests/stack_order_test.cpp, cases in reconnect_test.cpp and card_effects_test.cpp (undo slot). Update docs/forge-rules.md.
W1 Webatrice (needs feat/stack-rework merged + vendor/cockatrice bump to S1): sockatrice events/game/stackChanged.ts, datatrice reducer/selectors, fallback rule.
S2 Server: priority core. Flag + create validation, PriorityEngine rules a-d, all-pass (awaitingResolve / advance with untap+draw), PASS_PRIORITY,
   SET_PRIORITY_MODE, Event_PriorityChanged, state in GameStateChanged, concede/leave/disconnect skipping. Tests: tests/movecard_tests/priority_test.cpp.
W2 Webatrice: create-game toggle, indicator, Pass button, shortcut, panel footer semantics, forced playToStack, next-phase rewiring.
S3 Server: liveness. Timers in pingClockTimeout, PRIORITY_TIMEOUT, yield after repeated timeouts, host/judge pass-for, take_back.
S4 Server: auto-pass. AutoPassSettings, SET_AUTO_PASS, stops, until-EOT, own spells, stop_when_targeted, IActionOracle + ConservativeActionOracle.
W3 Webatrice: stops on PhaseTrack, auto-pass popover, countdown, pass-until-EOT and take-back shortcuts, host controls.
S5 Server (needs etb-triggers merged): APNAP ordering in offerTriggers; on all-pass the server resolves a script-supported top itself (CardEffectResolver for the controller, permanents to their battlefield); a refusal or scriptless card falls back to awaitingResolve.
W4 Webatrice: trigger-offer ordering affordance, auto-resolve feedback in the log; drop the client permanent/spell guess when the server resolved.
S6 (owned by the mana plan): ManaActionOracle and stepEnding consumer.
## 7. Risks
- Server-driven untap/draw duplicates webatrice's client follow-ups if W2 lags S2: gate the client follow-ups on `!priority_passing` in W2 and keep S2's
  flag unreachable from webatrice until W2 ships. Desktop clients in a priority game see the phase move without having clicked.
- Rule (b) lets any player grab priority by putting a card on a stack. Intended (players can always act), but a misdrop resets a round; W2 shows who reset it.
- awaitingResolve depends on a human for scriptless cards; a slow controller stalls the table until the host intervenes. S5 narrows it, never removes it.
- stop_when_targeted reads arrows, which are deleted on phase change and only cover drawn targets; an undrawn target is not seen.
- Merge order: etb-triggers splits processGameCommand into processGameCommand/dispatchGameCommand, the same spot as flushRulesState (which must run after offerTriggers); whichever lands second rebases. Re-check protocol numbers at PR time.

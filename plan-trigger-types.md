# Plan: more offered trigger types (dies, phase, cast, attacks)

Base: `commander/commander-rules` after PR #9 (`etb-triggers`, 09b8fdcc7) merges. One PR per slice, each cut from commander-rules, none stacked. Paths: G = `libcockatrice_network/libcockatrice/network/server/remote/game`, R = `libcockatrice_rules/libcockatrice/rules`.

## What exists (PR #9)
- `Server_Player::onCardBeingMoved` calls `Server_Game::noteEntered`; `Server_AbstractParticipant::processGameCommand` calls `offerTriggers(ges)` only after a successful MOVE_CARD, otherwise `clearEntered()`. So resolves, undos and judge commands never offer.
- An offer is a `createTokenCard` token on the controller's STACK with `Server_Card::offeredTrigger` (index into `face.triggers`) and `offeredTriggerSource`, plus a `TRIGGER_OFFERED` notice. `CardEffectResolver::resolve` runs the `Execute$` chain; `ResolveSnapshotCard` restores the marker on undo.
- `checkTrigger`/`isSelfEntersTrigger` in R/script_support.cpp accept only ChangesZone to Battlefield with `ValidCard$ Card.Self`.

## Shared design (lands in slice 1)
- **Event queue.** Replace `enteredCards` with `QList<TriggerEvent> pendingTriggerEvents` in G/server_game.h. `TriggerEvent` = kind (Entered, LeftToGraveyard, Cast, Attacks, Phase), `QPointer` subject, last-known `rules::CardFacts`, name, providerId, face-down flag, controller id (battlefield or stack player at event time), turn player id, phase. `noteEntered` becomes `noteTriggerEvent`; `clearEntered` becomes `clearTriggerEvents`.
- **New files** G/server_trigger_offers.{h,cpp}: `offerTriggers(Server_Game*, events, ges)` moved out of server_game.cpp. Export `faceOf`/`factsOf` from G/server_card_effects.h (they are file-local today).
- **New files** R/trigger_spec.{h,cpp} + tests/rules/trigger_spec_test.cpp: `TriggerSpec::parse(const ScriptAbility&)` gives event kind, `ValidSelector validCard`, `selfOnly`, player filter (You/Opponent/Player from `ValidPlayer$` or `ValidActivatingPlayer$`), phase, `TriggerZones`, condition, `unsupported` reasons. `checkTrigger` becomes a thin wrapper, `isSelfEntersTrigger` is removed, and the server asks `TriggerSpec::matches(event kind)`.
- **Command gate.** `processGameCommand` gets `commandOffersTriggers(type)`: MOVE_CARD in slice 1; SET_ACTIVE_PHASE and NEXT_TURN in slice 3; SET_CARD_ATTR in slice 5. Everything else clears the queue as today.
- **Whose stack.** The trigger source's controller at event time: the player whose battlefield the card left (dies), whose battlefield the watcher is on (watchers, phase, attacks), or whose stack holds the spell (self cast). "You" at resolve stays the token's stack owner, as in PR #9.
- **Ordering.** The server only makes creation order deterministic: APNAP by seat from the active player, then event order, then trigger index. Each player's offers sit on their own stack and can be resolved in any order, which is rule 603.3b. Nothing is enforced.
- **Protocol.** No proto change in slices 1-5. `TRIGGER_OFFERED` is reused as is. The token annotation comes from the trigger's `TriggerDescription$` (read at runtime, truncated to MAX_TEXT_LENGTH) with the fixed "Resolve to run it, or move it away to decline." suffix.
- **Flood cap.** PR #9 has none. A cap needs a new notice value (14 is the next free one); allocate it only after checking the in-flight prompt and target-highlighting PRs. Until then keep the documented risk.

## How the server learns each event
- **Dies.** Hook at the top of `Server_AbstractPlayer::processMoveCard` (G/server_abstract_player.cpp ~401), before `removeCard`. `onCardBeingMoved` is too late: a token is destroyed at ~451 and the hook at ~569 is skipped for it, and attributes are reset. Condition: start zone TABLE, target zone GRAVE (any player's), not an offered-trigger token. Facts are captured before the move. "Creature" is decided by the trigger's `ValidCard$` against those facts, not by the hook, so `Card.Self` triggers on auras and artifacts also work.
  - Tokens: a scripted token name gets its self trigger; an unscripted token with P/T is a Creature for watchers (existing `factsOf` rule), otherwise Unknown and no offer. Step 7b's `tokenScript` makes script-made tokens typed.
  - Face-down: no self triggers; watchers see a 2/2 creature.
  - Commanders: under current rules a commander does go to the graveyard and its dies trigger fires, so table to graveyard offers and the existing `notifyCommanderZoneChange` notice still prompts the move to the command zone. Table straight to command zone offers nothing; documented.
  - Deaths caused by a resolver Destroy/DestroyAll do not offer until slice 6.
- **Phase.** `Server_Game::setActivePhase` (G/server_game.cpp ~957) notes a Phase event; cmdSetActivePhase and cmdNextTurn already run inside `processGameCommand`. Forge names map to Cockatrice phase numbers: Upkeep 1, Draw 2, Main1 3, BeginCombat 4, EndCombat 8, Main2 9, End of Turn 10. Untap and Cleanup are unsupported.
  - Once per turn: `offeredPhasesThisTurn` bitmask on Server_Game, reset in `setActivePlayer`. A phase is offered the first time it is entered or skipped over in a turn (jumping 0 to 3 offers upkeep and draw). No per-permanent bookkeeping is needed: a permanent present when the phase is first reached gets one offer, later arrivals get none.
  - Skipped end step: `nextTurn` notes End of Turn for the outgoing player when bit 10 is unset, following the `runEndStepHooks`/`endStepHandled` precedent. The event carries the turn player id so `ValidPlayer$ You` is judged against the outgoing player.
  - nextTurn from concede or leave is not gated in, and it only reaches phase 0, so nothing is lost.
- **Cast.** A MOVE_CARD that puts a non-token, face-up card on the mover's own STACK from HAND, COMMAND, GRAVE, EXILE or DECK. This is what webatrice 827257c8 (`autoPlayCard`, `seatDropPlan.ts` with `playToStack`) sends for non-land hand cards. Not from TABLE, not STACK to STACK. Skip cards whose script types include Land. Copies are created tokens, not moves, so they are not casts. A misdrag back to hand and out again offers twice; the player declines one.
- **Attacks.** There is no combat model, and no client sets `AttrAttacking` today (desktop and webatrice only render it). The event is a false-to-true change of `attacking` on a face-up TABLE card in `Server_AbstractPlayer::setCardAttrHelper` under a SET_CARD_ATTR command, including the `cardId == -1` bulk form. A tap-during-declare-attackers heuristic is rejected: mana taps and vigilance make it wrong both ways.
  - New `Server_Game::clearAttackers()` clears the flag (with `Event_SetCardAttr`) when the phase leaves 5-8 and in `setActivePlayer`, only with automateCardEffects, so the next turn's declaration is a fresh change.
  - Needs a webatrice "Attack" action that sends `Command_SetCardAttr(AttrAttacking, "1")`. Separate webatrice PR.

## Matching and conditions
- **Self triggers:** `ValidCard$ Card.Self` (and `Card.Self,<other terms>` once watchers exist). Looked up by the event's name, so it works after the card has left.
- **Watchers (slice 2):** for each event scan every non-conceded player's face-up, scripted, non-vetoed TABLE cards for triggers of that mode with `TriggerZones$ Battlefield`, and evaluate `validCard.matches(facts)` with `youControl = subject controller == watcher controller` and `isSource = subject == watcher`. Offer on Match::Yes only; Unknown and No give no offer. For dies, cards that left in the same command also count as watchers (Blood Artist in a hand-moved wipe), using their captured state.
- **Player filters:** `ValidPlayer$` (Phase) and `ValidActivatingPlayer$` (SpellCast): You, Opponent, Player, or absent. `PlayerTurn$`/`OpponentTurn$ True` compare with `activePlayer`. Anything else is `trigger-param:<Mode>.<Key>`.
- **Intervening if, supported:** `IsPresent$` with a supported ValidSelector, `PresentCompare$` (GE/GT/LE/LT/EQ/NE n, default GE1), `PresentZone$` Battlefield or absent. Counted at offer time across all tables relative to the controller, and again at resolve in `CardEffectResolver::resolve` (refuse "condition no longer true; move it away") unless `NoResolvingCheck$ True`.
- **Unsupported for now (named reasons, so coverage shows them):** `CheckSVar`/`SVarCompare` (needs `CountExpr` from the unmerged pt-statics branch; revisit after it merges, it gates 30 of 50 end-step chains), `Revolt`, `Metalcraft`, `LifeTotal`/`LifeAmount`, `CheckDefinedPlayer`, `PresentZone$ Hand/Graveyard`, `PresentDefined`, `Static$ True`, `ActivationLimit`, `ResolvedLimit`, `ActivatorThisTurnCast`, `TargetsValid`, `ValidSA`, `Alone`, `Attacked`, `CheckOnTriggeredCard`, selector props the ValidSelector lacks (`counters_*`, `powerGE*`, `attacking`, `EquippedBy`, `AttachedBy`, `wasCast*`).
- **OptionalDecider and the step 4 prompt protocol.** `You` (and `TriggeredCardController` on a `Card.Self` trigger, which is the same player) needs no prompt: declining the token is the "may". To stay compatible with the prompt plan in progress:
  - Add no accept/decline command and no second pending-item store; the token stays the only representation, addressed by card id, so a prompt can name it as its subject.
  - Choices inside an effect are raised from `CardEffectResolver::resolve`, which is where the prompt PR will hook in.
  - Other deciders (Opponent, TriggeredPlayer, a non-self TriggeredCardController) keep the stable reason `trigger-param:<Mode>.OptionalDecider` until a prompt can be sent to another player.
  - Take no new notice or event numbers in these slices.

## Undo and snapshots
- Offers made by gated commands are not part of any ResolveRecord; undo ignores them, as in PR #9.
- `snapshotCard`/`recreateToken` already carry the marker. For dies the source is no longer on a TABLE, so `recreateToken` leaves the source null; the resolver already handles a null source and finds the face by the token's name.
- Slice 6 adds `offeredTriggerPlayerId` to Server_Card and ResolveSnapshotCard, and a `ResolveUndoStep::OfferedTriggers` with the created token ids. Undo destroys those still on a stack; one that was resolved is a later ResolveRecord and has to be undone first.

## Slices, in priority order
1. **Event queue, TriggerSpec, self dies.** The refactor above with ETB behaviour unchanged (existing `OfferedTriggersTest` must pass untouched), plus `Origin$ Battlefield | Destination$ Graveyard | ValidCard$ Card.Self`. Server only.
2. **Watchers for ETB and dies.** `ValidCard$` through ValidSelector, `TriggerZones$ Battlefield`, simultaneous leavers, APNAP creation order.
3. **Phase triggers.** Upkeep and End of Turn (BeginCombat, Draw, Main1, Main2, EndCombat come free from the table), `ValidPlayer$`, once-per-turn bitmask, skipped end step, `IsPresent$`.
4. **SpellCast.** Self and watchers, `ValidActivatingPlayer$`, turn filters. Add `colors` to `rules::CardFacts` (from `CardFace::colors`/`manaCost`) and colour props (White ... Colorless) to R/valid_selector.cpp.
5. **Attacks.** `ValidCard$ Card.Self` and watchers, `clearAttackers()`. Ships with the webatrice Attack action PR.
6. **Triggered players and resolver-caused events.** `Defined$ TriggeredCardController`/`TriggeredPlayer`/`TriggeredActivator` as players, and RESOLVE_CARD added to the gate with the undo step above.

## Tests
- tests/rules/trigger_spec_test.cpp: one supported and several refused shapes per mode, with the exact reason strings. tests/rules/card_script_test.cpp: `checkSupport` entries per mode; update the cases that expect `trigger:Attacks` etc.
- tests/movecard_tests/card_effects_test.cpp (`OfferedTriggersTest`), per slice:
  - Dies: table to own graveyard offers on the controller's stack; table to exile, hand or command does not; a token with a scripted name offers; face-down does not; a commander to graveyard offers and still raises the zone-change notice; a resolver Destroy does not offer (until slice 6); undo of a resolved dies offer recreates the token with a null source and it resolves again.
  - Watchers: `Creature.Other+YouCtrl` does not fire for itself or an opponent's creature; an unscripted token without P/T gives no offer; two watchers under two players are created in APNAP order; a hand-moved wipe offers for a watcher that left in the same move.
  - Phase: upkeep offers once; returning to upkeep does not; 0 to 3 offers upkeep; next turn offers again; NEXT_TURN from main offers the outgoing player's end-step trigger; `ValidPlayer$ You` skips an opponent's turn; `IsPresent$` false gives no offer, and a resolve after it turns false refuses.
  - Cast: hand to stack offers for self and watchers; a land, a token, table to stack and stack reorder do not; `ValidActivatingPlayer$ You` skips an opponent's spell.
  - Attacks: 0 to 1 offers, 1 to 1 does not, bulk set offers per card, the flag clears on leaving combat, and a resolver or undo setting the flag does not offer.
  - Every slice: a game without the flag, and a vetoed face, give no offer; a command that changes nothing sends no events.
- tests/rules/forge_coverage_test.cpp: supported counts per Mode (split ChangesZone by ETB/dies and Phase by phase) and the top `trigger-param:` reasons per mode.

## Docs (docs/forge-rules.md, each PR)
Build order note per slice; Resolving row lists the events that offer; Known gaps: no combat model so attacks come only from the attacking flag, cast means "moved to your stack", skipped phases are offered late, commander straight to command zone, unknown-type tokens, the unsupported condition list, resolver-caused events (until slice 6).

## Coverage estimate
Python approximation of the PR #9 checker over 17,518 `T:` lines. "Chain ok" = `Execute$` chain supported today on an unvetoed face, whatever the trigger shape.
| Mode | T: lines | Chain ok | Offered after its slice |
|---|---|---|---|
| ChangesZone dies | 1,364 | 170 | about 60 self (slice 1), about 40 more with watchers; 53 more chains wait only on `Defined$ TriggeredCardController` (slice 6) |
| Phase Upkeep | 1,179 | 49 | about 30, plus about 5 with `IsPresent$` |
| Phase End of Turn | 697 | 50 | about 6, plus about 5 with `IsPresent$`; 30 need `CheckSVar` |
| Phase BeginCombat | 363 | 5 | about 5 |
| SpellCast | 1,437 | 167 | 11 self, about 40 type-only watchers, about 25 more with colour props |
| Attacks | 1,636 | 73 | 37 self, about 10 watchers and `IsPresent$` |
- ETB for reference: 6,048 lines, 610 chain ok.
- Total: roughly 230-270 new offered triggers at today's effect whitelist. The effect whitelist is the real limit. Single-blocker chains: dies Token 214, PutCounter 147; Attacks Pump 297, Token 119, PumpAll 83; SpellCast PutCounter 165, Token 153, Pump 106; Upkeep PutCounter 120, Sacrifice 109, SetState 78; End of Turn Token 98, PutCounter 69. Step 7b (Token) roughly doubles dies.

## Risks and blockers
- Implementation waits on PR #9 merging. pt-statics (`recomputeStatics` in `processGameCommand`) and 7b (`createTokenCard`) touch the same functions; whichever merges later rebases.
- Attacks is not usable by players until webatrice has an Attack action; the server slice is testable alone.
- Cast offers depend on webatrice feat/stack-rework (827257c8) being merged, and on desktop users enabling "play nonlands onto the stack".
- Watcher scans run on every gated command: parse `TriggerSpec` once per face and cache it beside `checkSupport`.

## Decision (Dan, 2026-12-04): trigger flood cap
Soft cap: at most ~25 new offers per command and ~50 pending offered-trigger tokens per player (make both server config keys). Excess triggers are not offered; emit notice 35 TRIGGER_FLOOD_CAPPED once per command: 'N additional triggers omitted; resolve manually'. Manual play unaffected. Land it in trigger-types slice 1 (event queue).

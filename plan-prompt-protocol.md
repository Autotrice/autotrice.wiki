# Step 4 plan (Fable): prompt protocol

## Core decision: stateless re-plan, not a suspended resolver
- Split `CardEffectResolver::resolve()` (server_card_effects.cpp) into `plan(card, stack, answers) -> Refused(reason) | NeedsPrompt(PromptSpec) | Ready(Plan)` and `execute(Plan, ges, recordOut)`.
- `PromptCursor::ask(spec)` returns the next stored answer if it validates against the freshly computed spec, else aborts planning with NeedsPrompt.
- Every answer triggers a full re-plan against the live board with all answers so far. No locking; a stale answer (card moved, hand changed) fails validation and the resolve is refused.
- Nothing mutates until Ready; cancel/timeout leave the game unchanged. ResolveRecord only from execute, so CardEffectResolver::undo is unchanged.
- Limit: a choice depending on an earlier link's outcome (Draw then Discard) can't be asked up front; checkSupport reports `prompt:after-<api>` and it stays manual.

## Proto (numbers per scratchpad proto-numbers.md)
- `serverinfo_prompt.proto` ServerInfo_Prompt: prompt_id, kind (CONFIRM, PICK_PLAYER, PICK_CARDS, PICK_MODE, PICK_TEXT, DIVIDE, ORDER_CARDS; clients drop unknown kinds), caster_player_id, responder_player_id, source_card_id, source_card_name, text, min, max, total, seconds_left, step, step_count, repeated PromptOption { label, player_id, zone_name, card_id, ServerInfo_Card card, group }.
- `event_prompt_request.proto` Event_PromptRequest ext 2024: full copy SendToPrivate to responder; options-stripped copy SendToOthers (precedent eventPrivate, server_player.cpp ~366).
- `event_prompt_closed.proto` Event_PromptClosed ext 2025: prompt_id, reason (ANSWERED, CANCELLED, TIMEOUT, STALE, SUPERSEDED). RESOLVE_REFUSED notice still carries the human reason.
- `command_prompt_response.proto` Command_PromptResponse GameCommand ext 1303: prompt_id, cancel, repeated uint32 option, repeated sint32 amount (DIVIDE). Answers are indexes into server-listed options only.
- Event_GameStateChanged: `optional ServerInfo_Prompt pending_prompt = 10` (absent = none).

## Server state machine
- Server_Game holds one PendingResolve { promptId, casterId, cardId, responderId, answers, currentSpec, deadline } (new server_prompt.h): beginPrompt, answerPrompt, cancelPrompt(reason, ges).
- cmdResolveCard calls plan; NeedsPrompt -> store, emit Event_PromptRequest, RespOk.
- Server_Player::cmdPromptResponse (dispatch in Server_AbstractParticipant::processGameCommand): check prompt_id and sender is responder (or judge), append answer, re-plan -> next request, or execute + pushResolveRecord + CARD_RESOLVED, or refusal.
- Cancel: cancel=true from responder, caster or judge; a new Command_ResolveCard from the caster (SUPERSEDED); caster/responder concedes or leaves (Server_Game::removeParticipant).
- Timeout: Server_Game::pingClockTimeout vs deadline; ini key `game/prompt_timeout_seconds`, default 120, reset per question.
- Stale: cheap post-command check that the source card is still on the caster's stack.
- Every exit emits Event_PromptClosed and RESOLVE_REFUSED. A resolve by another player while one waits is refused. Manual commands and Command_UndoResolve are never blocked.
- Reconnect: pending_prompt in both state builders (server_game.cpp ~344 and ~1193), full for responder/omniscient, stripped otherwise. Disconnect doesn't cancel; timer keeps running.
- Desktop client ignores 2024 -> times out -> refused; caster can cancel sooner.
- Sacrifice/Discard TgtChoose answered by the affected player; "each opponent" = sequential prompts in seat order.

## Effects (supportedApis() in script_support.cpp)
- S1: `Optional$ True` / `OptionalDecider$ You` on any supported link (CONFIRM); Charm (PICK_MODE; Choices, CharmNum, MinCharmNum; chosen SVars spliced into the chain; one-arrow rule after the pick); ChoosePlayer + `Defined$ ChosenPlayer` (PICK_PLAYER; Choices Player/Player.Opponent).
- S2: Discard Mode$ TgtChoose (PICK_CARDS own hand, private; NumCards, Defined, ValidTgts, DiscardValid), Sacrifice (PICK_CARDS own battlefield; SacValid, Amount, Defined, ValidTgts). New undo steps Discard (hand->graveyard), Sacrifice (reuse LeaveBattlefield).
- S3: Scry, Surveil, Dig (ORDER_CARDS/PICK_CARDS over top N, private) after the hidden-info review; public "looked at top N" notice.
- S4: ChooseType, ChooseColor (PICK_TEXT) after pt-statics merges; chosenType/chosenColor on Server_Card, ChosenType term in ValidSelector.
- S5: DividedAsYouChoose, multi-target (DIVIDE/PICK_CARDS) after creature damage.

## webatrice (W1 after S1)
- Bump vendor/cockatrice, `npm run proto:generate` in packages/sockatrice.
- sockatrice: commands/game/promptResponse.ts (like resolveCard.ts), events/game/promptRequest.ts + promptClosed.ts, WebClientResponse types.
- datatrice: GameResponseImpl.promptRequest/promptClosed, GameActions.serverPromptReceived/serverPromptClosed, game.reducer.prompt.ts (game.serverPrompt), pending_prompt in game.reducer.helpers.ts (~293, beside lastResolve) and primitives, selector getServerPrompt, log descriptors.
- webatrice: features/game/dialogs/ServerPromptDialog/ (non-modal floating panel, useFloatingPanelGeometry; ConfirmBody, OptionListBody, CardPickBody reusing ZoneCardCell; countdown; Cancel always; unknown kind -> "resolve by hand"), ServerPromptBanner in components/TurnBar/ beside UndoResolveBanner, mounted in Game.tsx beside IncomingRevealDialog. Name pieces ServerPrompt* (local PromptState already exists in hooks/dialogs/seatPrompts.ts).

## Tests
- Server (card_effects_test.cpp PromptTest, reconnect_test.cpp): nothing changes until answered; answer executes and is undoable; cancel/timeout/leave/concede refuse with no change; stale answers refuse; wrong prompt_id, non-responder, out-of-range/duplicate options, min/max violations rejected; supersede; other player's resolve refused; non-responders get no options; rejoin dump has pending_prompt; Charm then player pick; each-opponent sequence; never-answering client times out; manual moves work while open.
- Rules (card_script_test.cpp): reasons for each new param, `prompt:after-draw`. Coverage before/after per API.

## Coverage (upper bounds, card files): Optional 2,587; Charm 844; ChoosePlayer 122; Discard 1,093; Sacrifice 847; Scry 457; Surveil 260; Dig 967; ChooseType 179; ChooseColor 135; Divided 133.

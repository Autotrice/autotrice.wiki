# Step 7 plan (Fable): offered triggers, ChangesZone ETB first

Assumes the code after the step 6 rebase onto forge-rules (with ResolveRecord, Command_UndoResolve from PR #6).

## Scope (one PR)
When a card with a script enters its mover's battlefield by a hand move, the server puts an offer on that player's stack. The card needs a trigger `T:Mode$ ChangesZone | Origin$ Any(or absent) | Destination$ Battlefield | ValidCard$ Card.Self | Execute$ X` whose Execute$/SubAbility$ chain the resolver already supports. Nothing runs until the player resolves the offer.

Out of scope:
- Watchers of other cards (`Creature.Other+YouCtrl`).
- `Card.Self+kicked` and `wasCast*`.
- Conditions (CheckSVar, IsPresent, Revolt).
- `Static$ True`.
- Other trigger modes.
- New effect APIs.
- Desktop client UI.

## Protocol
- Add `TRIGGER_OFFERED = 13` to event_game_log_notice.proto (11 and 12 are taken by undo). card_name is the source, card_id is the offer token's id. It is sent under the controller's player id.
- Nothing else changes:
  - The offer arrives as Event_CreateToken.
  - Resolving it is Command_ResolveCard.
  - Declining it is any move off the stack (the token is destroyed).
  - Undoing it is Command_UndoResolve.

## Rules library (script_support.cpp/.h)
- Replace the blanket `trigger:<Mode>` reason with `checkTrigger(face, trigger, reasons)`:
  - A Mode other than ChangesZone gives `trigger:<Mode>`.
  - The trigger must have `Destination$ Battlefield`, exactly `ValidCard$ Card.Self`, `Origin$` absent or `Any`, `Execute$` naming an existing SVar, and `OptionalDecider$` absent or `You`.
  - Skip the isIgnoredParam keys and `Secondary`. Any other key gives `trigger-param:ChangesZone.<Key>`.
  - Then run checkChain on the Execute$ SVar, with the same one-target limit.
- `entry.supported = reasons.isEmpty() && !vetoed`, so anythingAutomated and coverage pick triggers up.
- Export `bool isSelfEntersTrigger(const ScriptAbility &)`.

## Server state
- server_card: `int offeredTrigger = -1` (index into face.triggers), `QPointer<Server_Card> offeredTriggerSource`, and `isOfferedTrigger()`. These are server-only, not in ServerInfo_Card.
- server_game: `QList<QPointer<Server_Card>> enteredCards`, `noteEntered`, `offerTriggers(ges)`, `clearEntered()`.

## Hooks
1. Detect in `Server_Player::onCardBeingMoved`. Record the card only when all of these hold:
   - automateCardEffects is on.
   - The target zone is TABLE and the start zone is not TABLE.
   - `targetzone->getPlayer() == this`.
   - The card is not face-down.
   - `!destroyOnZoneChange`.
   - `!isOfferedTrigger`.
   Only record here; don't create the offer yet, because that would disturb the move loop's indexes.
2. In `Server_AbstractParticipant::processGameCommand`, after dispatch:
   - If the command was MOVE_CARD and returned RespOk, call `offerTriggers(ges)`. Otherwise call `clearEntered()`.
   - Then `recomputeStatics`.
   - Skip both for LEAVE_GAME and KICK, and clear in removeParticipant.
   Because of this, resolver moves and undo moves never offer.
3. offerTriggers: for each recorded card still face-up on its player's TABLE:
   - Look it up.
   - Skip it if it has no script, if `lookup.face < 0` (split cards), or if the face is vetoed.
   - For each supported `T:i`, create an offer.
4. Factor the tail of cmdCreateToken (server_abstract_player.cpp ~1107-1120) into `createTokenCard(zone, cardRef, x, y, annotation, destroyOnZoneChange)`. The offer is a token on the controller's STACK:
   - It takes the source's name and providerId.
   - destroyOnZoneChange is true.
   - Its annotation reads "Trigger: when this enters. Resolve to run it, or move it away to decline."
   - The marker is set to (i, source).
   Then send the TRIGGER_OFFERED notice.
5. Keep the offer inert:
   - shouldDestroyOnMove destroys an offered-trigger card on any move to a different zone, including stack to table.
   - `serverrules::faceOf` returns nullptr for offered-trigger cards, so statics and selectors never count them.

## Resolve and decline
- `CardEffectResolver::resolve` picks the first link by card kind:
  - A spell uses its single SP ability.
  - An offered trigger uses `face.triggers[i]` with the parsed Execute$ SVar, and support entry `T:i`.
  - If the index or the SVar is gone, refuse with a reason.
- Pull the shared body out into `runChain(face, firstLink, stackCard, sourcePermanent, ...)`.
- Targets come from arrows drawn from the offer token. Pass the source permanent so `factsOf(..., isSource)` is true for it, and `Other` then excludes it.
- "You" is the token's stack owner. If the source has left, the trigger still resolves (the source is null).
- At the end, the move to the graveyard destroys the token and CARD_RESOLVED is sent. A refusal keeps the token on the stack, with RESOLVE_REFUSED.
- Undo: ResolveSnapshotCard gains offeredTrigger and offeredTriggerSourceId, and recreateToken restores the marker.

## Stays manual
- Unsupported shapes and chains (no offer at all).
- Face-down and morph entries, and turning a card face up.
- Tokens and copies.
- Cards that another player or a judge puts on your battlefield.
- Control changes.
- Split cards.
- Cards with a vetoing S: or R: line.
- MDFC and transform back faces.
- Trigger ordering and timing.
- "As enters" replacements.
- Desktop client users, who have no Resolve button.

## Tests
card_script_test.cpp:
- A self ETB with a Draw chain is supported.
- Each of these is refused with the right reason:
  - another Mode
  - `Creature.Other+YouCtrl`
  - `Card.Self+kicked`
  - `Origin$ Graveyard`
  - `Static$ True`
  - `CheckSVar`
  - `OptionalDecider$ Opponent`
  - a missing SVar
  - an unsupported API
  - two targeted links
- `OptionalDecider$ You` is supported. A vetoing S: line makes the trigger unsupported.
- Update the existing test (~line 199) that expects `trigger:` for every trigger.

card_effects_test.cpp, new fixture OfferedTriggersTest:
- Hand → battlefield puts one token on the mover's stack and sends the notice. Nothing has run yet.
- Stack → battlefield and graveyard → battlefield also offer.
- Resolving draws, destroys the token and sends CARD_RESOLVED.
- Targeted triggers:
  - No arrow refuses.
  - An arrow from the token resolves Destroy.
  - An arrow at the source with `Creature.Other` refuses.
- Moving the token anywhere destroys it and runs nothing.
- There is no offer for:
  - a game without the flag
  - a face-down entry, or a later flip
  - a token entering
  - a table-to-table move
  - a card moved onto another player's battlefield
  - an unscripted card
  - an unsupported chain
  - a vetoed face
  - a split card
- Two triggers on one card give two offers. Two cards in one move give one offer each.
- A resolve that moves cards does not offer. An UndoResolve of a DestroyAll does not offer.
- Undoing a resolved trigger recreates the token, and it resolves again.
- The offer token is not counted by an anthem or DestroyAll. If the source leaves before resolve, the trigger still resolves.
- A P/T recompute pass sends no extra events (extend CommandThatChangesNothingSendsNoPtEvents).

forge_coverage_test.cpp: add a triggers section with supported counts per Mode and the top `trigger-param:` reasons.

## Docs (forge-rules.md)
- Build order 7 done note.
- Resolving row: how an offer is shown, resolved and declined.
- Prompt protocol: triggers and "you may" no longer wait on it.
- Known gaps: add the manual list. Remove the stale Undo gap. Note Token as the next step.

## Coverage estimate (Python approximation)
- Trigger lines: 17,518. 6,048 are ChangesZone → Battlefield, and 4,863 of those are exactly Card.Self.
- About 395-488 self-ETB triggers become supported:
  - Draw 178
  - GainLife 103
  - ChangeZone 65
  - Destroy 65
  - DealDamage 36
  - LoseLife 35
  - DestroyAll 6
- The biggest single blockers left (chains with exactly one reason):
  - Token 548
  - PutCounter 231
  - Pump 172
  - Charm 122
  - Discard 112
  - Dig 97
  - Sacrifice 85
  - Scry 82
  - Mill 70
  - BecomeMonarch 41
  - TakeInitiative 19
- Token is the obvious step 7b.

## Risks
- A mass move can flood the stack with offers (no cap yet).
- The log reads "creates token: <name>".
- webatrice needs Resolve on stack tokens (check usePlayerCardCommands.ts) and needs to render TRIGGER_OFFERED (game.reducer.chat.ts). That is a separate webatrice PR.

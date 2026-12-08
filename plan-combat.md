# Combat model plan (rules-assisted Commander, multiplayer)

Server base: cockatrice-plan-base @ f832fcaf0 (paths below are under `libcockatrice_network/.../server/remote/game/`). Client: webatrice origin/main @ d2a5c204.
Parallel plans (creature damage, stack/priority, trigger types) and the step 4 prompt protocol were NOT in the scratchpad when this was written; interfaces assumed are in section 2. Re-check against them before slice S4.

## 1. Core decisions
- **Dedicated combat state, not arrows or AttrAttacking alone.** `Server_Arrow` has no order/amounts and is deleted on phase change (`Server_Game::removeArrows`), `attacking` is one bool. New `CombatState` on `Server_Game` (new `server_combat.h/.cpp`): attacks `{attacker card, controller, defender player id, defender card id or -1}`, per attack an ordered blocker list, flags `attackersConfirmed`, `blockersConfirmed`, `damageStep` (None / FirstStrikeDone / Done), `dealtFirstStrike` ids, `tappedByDeclare` ids.
- **No shadow drift** (forge-rules.md "Drift"): state holds ids only and is pruned from the live board: card leaves its table zone (hook next to arrow removal in `Server_AbstractPlayer::moveCard`), AttrAttacking set to 0 by hand (`setCardAttrHelper`), player concedes/leaves (`removeArrowsRelatedToPlayer` call sites), phase set outside 5..8 or turn change (`setActivePhase`, `nextTurn`) clears everything and clears AttrAttacking on declared attackers.
- **Never blocks manual play.** Phase changes, moves, life/counter edits, attack toggles all still work with or without combat state. Every refusal is a notice with a reason and changes nothing. Every legality check has `force` (UI: "Declare anyway").
- **Gate:** all combat commands need `automateCardEffects` (keywords come from scripts); commander damage also needs `commanderRules`. Otherwise `RespFunctionNotAllowed`; existing games unchanged.
- **One damage code path.** `CombatResolver::plan()` builds assignments (pure, used by preview and deal); `CombatResolver::deal()` applies a plan as one undo unit. "Deal combat damage" click = `Command_DealCombatDamage`. "Automatic at the step" = the client sends the same command as a phase follow-up when it advances to phase 7 (existing pattern: `phaseFollowUp` 'untapAll'/'drawOne' in `PhaseTrack/phaseActions.ts`), behind a per-user setting, default off. No server mode state, nothing extra to restore on reconnect. Server-driven auto waits for the stack/priority plan.
- **No damage assignment order.** Current rules (510.1c since Foundations, Nov 2024) dropped ordering: the attacker divides freely among blockers; only trample needs lethal on every blocker first. So no ordering prompt. The division travels in the command (`assignments`), edited in the preview dialog; server default = lethal to each blocker in declaration order, rest to the last (or over with trample). No dependency on the step 4 prompt protocol; when it lands, a server-initiated divide prompt can replace the dialog.
- **Explicit assignments are the escape hatch.** Without `assignments`, anything the server is unsure of refuses the whole deal and names the card (all-or-nothing, like Resolve). With `assignments` (from the edited preview) the server only checks sources/targets are in combat and applies the numbers. Covers granted keywords, prevention, protection, odd P/T.
- **P/T source:** the displayed `ptString` (what players see, includes manual edits; becomes computed P/T when pt-statics merges). Unparsable (`*/2`, empty) -> that creature needs explicit numbers.
- **Keywords:** one seam `combatKeywordsOf(library, card)` in `server_combat.cpp`, reading `K:` of the card's own face via `faceOf()` (move it and `factsOf()` out of the anonymous namespace in `server_card_effects.cpp` into a shared internal header). Granted keywords and script-less tokens are unseen; the trigger/static plan plugs in here later.
- **Undo:** generalise `Server_Game::resolveHistory` to one history of units with a `kind` (Spell / CombatDamage). `Command_UndoResolve` pops the top unit whatever it is, so units can't be undone out of order. Combat units may be undone by the active player or a judge.

## 2. Assumed creature-damage interface (plan file missing; S4 only)
- `Server_Card::damage` (int) + `dealtDeathtouchDamage` (bool), sent in `ServerInfo_Card`, cleared at cleanup and on zone change (`resetState`), hand-editable by players.
- `Server_AbstractPlayer::markDamage(ges, card, amount, deathtouch, ResolveUndoStep *undo)` emitting an ordinary event, and a `ResolveUndoStep::CardDamage` kind that `CardEffectResolver::undo` reverses.
- `bool hasLethalDamage(card)` (damage >= toughness from ptString, or any deathtouch damage; indestructible via existing `isIndestructible`) and a lethal pass `applyLethalDamage(game, ges, record)` that moves dead creatures with `LeaveBattlefield` steps appended to the caller's record, so deaths belong to the combat unit. If that plan only *offers* destruction, S4 leaves deaths to it and the unit covers damage only.
- Nothing needed for planeswalker loyalty/battle defense; see section 4.

## 3. Protocol (numbers are proposals; reconcile with the parallel plans before S1 merges)
Commands (`game_commands.proto` 1310-1314, new `command_*.proto` files, handlers `Server_Player::cmd*` + dispatch in `server_abstract_participant.cpp`):
- `Command_DeclareAttacker {card_id, defender_player_id, defender_card_id=-1, remove, force}`: one attacker at a time, re-declare retargets.
- `Command_DeclareBlocker {card_id, attacker_player_id, attacker_card_id, remove, force}`.
- `Command_ConfirmCombat {step: ATTACKERS|BLOCKERS, unconfirm}`: locks the declaration, runs whole-set checks (menace), taps non-vigilance attackers; unconfirm untaps `tappedByDeclare`.
- `Command_DealCombatDamage {preview, repeated CombatAssignment assignments}`: `preview` returns `Response_CombatDamagePlan` to the caller only and changes nothing.
- Undo: existing `Command_UndoResolve`.
Events:
- `Event_CombatChanged {ServerInfo_Combat combat}` (2030): full snapshot after every change (state is tiny; snapshot keeps clients and replays trivially consistent).
- `Event_GameStateChanged.combat` (field 20) in both builders (`server_game.cpp` ~line 330 and `createGameJoinedEvent`) for reconnect/spectators; add `last_resolve_kind`.
- `Event_GameLogNotice`: `COMBAT_DAMAGE_DEALT` (reason = human summary), `COMBAT_REFUSED`, `COMBAT_DAMAGE_UNDONE` (20-22). Damage itself goes out as ordinary counter/attr/move events, so old clients and replays stay correct.
Messages: `ServerInfo_Combat {repeated Attack{attacker pid/cid, defender pid/cid, repeated Blocker{pid,cid}}, attackers_confirmed, blockers_confirmed, damage_step}`; `CombatAssignment {source pid/cid, target pid/cid(-1 = player), amount, flags: lethal, commander, trample_over, poison}`; `Response_CombatDamagePlan {repeated CombatAssignment, repeated Issue{card, reason}, repeated life/poison/commander totals per player}`.

## 4. Rules coverage
Declare attackers (phase 5, active player, own table): untapped, creature when `typesKnown`, no `Defender`; defender is a live opponent, or a card on a live opponent's table whose types include Planeswalker/Battle. Attacking AttrAttacking=1 is set through the existing attribute so old clients see it. A creature toggled attacking by hand has no defender: auto-assigned when only one opponent is live, else reported by plan() as "no defender chosen". Summoning sickness, attack taxes, "must attack", goad: not checked (listed unsupported).
Declare blockers (phase 6, any defending player): untapped creature on the table of the attacked player (or of the attacked permanent's controller; battle protectors unsupported); many blockers per attacker; one blocker blocks one attacker (multi-attacker blocks unsupported -> manual). Flying needs Flying/Reach on the blocker. Menace checked at confirm (>= 2 blockers). Other evasion (`Shadow`, `Horsemanship`, `Fear`, `Intimidate`, `Skulk`, landwalk, `CantBeBlockedBy`) is not evaluated: confirm succeeds but the snapshot/plan carries an "unchecked" issue naming the card.
"Can't attack/block" statics: unsupported first. A face-up permanent with an `S:` line whose mode is a CantAttack/CantBlock family adds an "unchecked static" issue; no enforcement until the static plan lands.
Vigilance: not tapped at confirm. Others tapped, recorded in `tappedByDeclare`.
Damage (phase 6 or 7; server moves to 7): if any participant has First/Double Strike and `damageStep == None`, the first deal covers only those and sets FirstStrikeDone; the next deal covers participants not in `dealtFirstStrike` plus double strikers. Each deal is its own undo unit.
- Unblocked: full power to the defender. Blocked with no blockers left: nothing unless Trample.
- Trample: lethal (toughness minus marked damage; 1 with Deathtouch) to every blocker, excess to the defending player. Excess over a planeswalker/battle is not redirected (unsupported).
- Deathtouch: `markDamage(..., deathtouch=true)`. Lifelink: `changeLife(+dealt)` for the source's controller in the same unit.
- Players: `Server_Player::changeLife(-n)`. Commander source (`Server_Card::isCommander`) + `commanderRules`: raise the victim's counter `getCommanderDamageCounterId(card)` through the counter path only; `onCounterChanged` already mirrors it onto life and raises `COMMANDER_DAMAGE_LETHAL` at 21. Never also call `changeLife` (double count). No linked counter (stolen commander hitting its owner): plain life loss plus an issue line.
- Infect vs player: poison counter (`getPoisonCounterId`), no life loss; Infect on a commander is refused (the mirror would cost life). Infect/Wither vs creatures and Toxic: unsupported -> issue, explicit numbers only.
- Planeswalkers/battles: declaration and arrows supported from S1; damage to them is reported in the plan and log as "N to <card>, adjust by hand" until loyalty/defense has a server convention (S5).
- Any face-up `R:` `DamageDone` replacer (`damageReplacer()`), Protection on a participant, or prevention: refuse the automatic plan; explicit assignments allowed.
Undo (`CombatResolver::undo`, dispatched from `cmdUndoResolve` by kind): check every touched card is where the deal left it, then reverse life deltas, counter deltas (commander counter via the counter path so life follows; poison), marked damage, lifelink, restore creatures that died (`LeaveBattlefield` steps), then restore the saved `CombatState` snapshot (blocks, `damageStep`, `dealtFirstStrike`) and send `Event_CombatChanged`. New `ResolveUndoStep::Counter {playerId, counterId, delta}`.
Triggers: on ATTACKERS confirm and after each deal, call the trigger plan's offer hook (attack / combat-damage triggers) if present; offered, never auto-run. Not part of these slices.

## 5. Webatrice (protos via `vendor/cockatrice` submodule bump inside each PR)
- sockatrice: `commands/game/{declareAttacker,declareBlocker,confirmCombat,dealCombatDamage}.ts`, `events/game/combatChanged.ts`, `gameStateChanged.ts` carries `combat`.
- datatrice: `store/games/game.reducer.combat.ts`, `game.listeners.combat.ts`, `game.types.ts` (`GameEntry.combat`), selectors `getCombat`, `getAttackOf(card)`, log lines in `game.reducer.chat.ts` / `messageLog.ts`, generalised `getLastResolve` (kind).
- Attack arrows: `GameArrowOverlay/useGameArrowOverlay.ts` merges arrows derived from `combat` (new `useCombatArrows.ts`; attack = solid red to seat or permanent, block = blue from blocker to attacker with the blocker's index badge). They are not `Server_Arrow`s, so they survive phase changes and reconnect.
- Declaring: `hooks/arrowResolution.ts` gains plan kinds `attack` (own untapped creature dragged to an opponent seat/planeswalker/battle in phase 5) and `block` (own creature dragged to an attacker aimed at you in phase 6); otherwise the ordinary arrow. Card context menu: "Attack > <player>" and "Remove from combat". Refusal toast with "Declare anyway" (`force`).
- `components/combat/CombatBar` beside `TurnBar`: Confirm attackers / Confirm blocks / Deal combat damage (label switches to "first strike" / "regular"), issues list. `CombatDamagePreviewDialog`: per source the targets and amounts (editable when > 1 blocker or flagged), per player the life/poison/commander totals, lethal markers; submits `assignments`.
- `PhaseTrack/phaseActions.ts`: `PhaseFollowUp` 'dealCombatDamage' when the user setting "Deal combat damage automatically" is on and a preview has no issues and needs no division.
- `TurnBar/UndoResolveBanner.tsx`: label by kind ("Undo combat damage"), shown to active player/judge.
- Read-only for spectators/replays (`GameReadOnlyContext`); keyboard: seats and attackers are focusable drop targets (follow `PendingTargetArrows`).

## 6. Slices (each server PR cut from commander-rules after the previous one merged; each webatrice PR from main; no stacked branches)
| # | Repo | Content | Needs |
|---|---|---|---|
| S1 | server | `CombatState`, `Command_DeclareAttacker`, `Command_ConfirmCombat(ATTACKERS)` + vigilance tap, pruning/cleanup hooks, `Event_CombatChanged`, `GameStateChanged.combat`, reconnect; tests `tests/movecard_tests/combat_test.cpp`, `reconnect_test.cpp` | start now |
| S2 | server | `Command_DeclareBlocker`, `ConfirmCombat(BLOCKERS)`, flying/reach/menace, unchecked-evasion and can't-attack/block issues, shared `faceOf`/`combatKeywordsOf` | S1; start now |
| S3 | server | Undo history kinds; `CombatResolver::plan/deal/undo` for damage to **players** only: unblocked attackers, first/double strike steps, lifelink, commander damage, infect->poison, preview response, explicit assignments. Blocked attackers and blockers are reported as "manual" issues | S1 (S2 for blocked detection); start now, no creature damage |
| S4 | server | Creature combat damage: division among blockers, trample, deathtouch, lethal pass and deaths inside the unit, first-strike kills before the regular step, undo of all of it | **creature damage merged** + S3 |
| S5 | server | Planeswalker/battle damage, trample-over | creature-damage plan's permanent-damage convention + S4 |
| S6 | server | Attack/damage trigger offers, enforced can't-attack/block statics, granted keywords, server-driven auto at the step | trigger, static and stack/priority plans |
| W1 | webatrice | Submodule bump, store/commands, attack declaration drag + menu, combat arrows, CombatBar (confirm attackers), reconnect | S1 merged; start as soon as S1 protos are stable |
| W2 | webatrice | Block assignment drag, block arrows, confirm blocks, issues list | S2 merged, W1 |
| W3 | webatrice | Deal button, preview dialog (players only), undo banner by kind, auto follow-up setting, log lines | S3 merged, W2 |
| W4 | webatrice | Division editor, lethal/marked-damage preview on creatures | **creature damage (server + its webatrice badge)**, S4, W3 |

## 7. Risks / open points
- Proto numbers and the shape of the shared undo history must be agreed with the creature-damage and stack plans before S3; S3 and creature damage both touch `ResolveUndoStep` and `resolveHistory`.
- `setActivePhase` has no `GameEventStorage`; combat cleanup there must send its own container (as `removeArrows` does).
- Commander damage counters are keyed by card pointer and mirrored to life; S3 tests must cover deal + undo not double-counting life, and the 21 notice firing once.
- ptString may be stale or hand-edited; preview before deal is the mitigation, default auto-deal is off.
- Rules-change note: if the group wants the pre-2024 ordering behaviour, it is UI-only (the dialog can enforce order); the protocol does not change.

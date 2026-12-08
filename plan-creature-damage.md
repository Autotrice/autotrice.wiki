# Plan: damage marked on creatures (branch `creature-damage`, cut from commander-rules)
Paths: G = libcockatrice_network/libcockatrice/network/server/remote/game, R = libcockatrice_rules/libcockatrice/rules, PB = libcockatrice_protocol/libcockatrice/protocol/pb, W = webatrice/packages.

## Decisions
1. **Storage: a `Server_Card` field `int damage`**, not a counter and not the annotation. Card counters have no names (ids 0-5 are free colours; webatrice's "+1 every counter" shortcut and proliferate-by-hand would bump damage), and the annotation is player free text that already carries the "Owner:" hack. `Server_Card::resetState()` zeroes it, so damage goes away on any zone change like counters and P/T.
2. **Wire format: reuse the attribute path.** Add `AttrDamage = 8` to PB/card_attributes.proto and `optional sint32 damage = 18` to PB/serverinfo_card.proto. Changes travel as the existing `Event_SetCardAttr`; a manual edit is the existing `Command_SetCardAttr` (own battlefield only, as today). No new command or event. Risk: a stale client decodes an unknown enum as `AttrTapped` and would untap the card, so server, desktop and the webatrice vendor bump ship together.
3. **Toughness = the displayed P/T string** (`Server_Card::getPT()`, integer after the slash); if empty, the script's `CardFace::basePowerToughness`; otherwise unknown. Same code before and after PR #8: before, it is what players keep on the card; after, it is the computed value or the sticky override. **No dependency on #8.**
4. **Lethal damage: destroyed only inside the Resolve that dealt it, flagged everywhere else.** After the whole chain is planned (SBAs are not checked mid-resolution), creatures whose marked + new damage >= known toughness leave in one final `LeaveBattlefield` step of the same `ResolveRecord`, so `Command_UndoResolve` brings them back with counters, attachments and pre-resolve damage. Precedent: Destroy/DestroyAll already move opponents' permanents, and otherwise the caster cannot finish their own Lightning Bolt.
   Flag only (`LETHAL_DAMAGE` notice naming the card, nothing moves): toughness unknown, own script has Indestructible or a `Regenerate` ability, or `findOwner()` would refuse. Nothing is ever destroyed outside a Resolve (manual damage edit, toughness dropping later): clients highlight damage >= toughness and the controller moves the card by hand.
   Owner call: if auto-destroy is unwanted, drop the final step and everything is flag-only; the rest of the plan is unchanged.
5. **Clearing:** `Server_Game::setActivePlayer` (reached from `nextTurn` and from a direct active-player set) clears damage on every battlefield when `automateCardEffects` is on: one `AttrDamage` "0" event per damaged card, under its controller's id. Not tied to `commanderRules` (`runCleanupHooks` is) or to a phase, since phases can be skipped. Manual: the controller sets damage to 0 or any value from the card menu; a wrong clear is fixed the same way.
6. **Planeswalkers and battles:** damage removes loyalty/defense counters, but counters are unnamed. If the target's script type is Planeswalker or Battle (not Creature) and it carries exactly one counter kind, that counter is reduced through `cmdSetCardCounter` (ordinary events); zero or several kinds refuses with a reason. At 0 only a `LOYALTY_ZERO` notice is sent; the controller moves it (a defeated battle is cast transformed, which is manual anyway).
7. **Still refused:** Lifelink and Infect as today, plus Wither and Deathtouch on the source (no instant or sorcery in the corpus has `K:Deathtouch`; a "damaged by deathtouch" bit comes when permanents' abilities resolve). An `R:` DamageDone permanent still refuses all damage. Regeneration stays unsupported (`NoRegen` ignored); granted indestructible/deathtouch/regeneration are not seen.
8. **Fire // Ice: not solved here.** Two separate blockers: the server cannot tell which half was cast (fix: an optional face name on `Command_ResolveCard`, its own small PR), and Fire is `DividedAsYouChoose`, which needs the prompt protocol (build order step 4). Only 5 split halves in the corpus have a damage chain this plan would otherwise run.

## Server steps
1. PB: the two additions above; `LETHAL_DAMAGE` and `LOYALTY_ZERO` in PB/event_game_log_notice.proto.
2. G/server_card.h/.cpp: `damage`, `getDamage`/`setDamage` (clamp 0..MAX_COUNTER_VALUE), `resetState`, a case in `setAttribute` (non-integer becomes 0; the event carries the clamped value), `getInfo` (set only when > 0).
3. R/script_support.cpp: `checkTargets` drops `damage:cards-only`; `supportedApis` gains `DamageAll {ValidCards, ValidPlayers, NumDmg, NoPrevention}` (`ValidPlayers` limited to `supportedDefinedPlayers`; needs `NumDmg` and at least one Valid key) and `Defined` on DealDamage (You/Player/Opponent, so an untargeted DealDamage is no longer `targets:none`).
4. G/server_card_effects.cpp, planning in `CardEffectResolver::resolve`:
   - helpers `toughnessOf`, `hasRegenerate`, `loyaltyCounterOf`; `Step::Damage` (card, controller, amount) and `Step::CardCounter`; a `QMap<Server_Card *, int> plannedDamage` across the chain.
   - DealDamage with `target.card`: `findTarget` already checks `ValidTgts` (`TargetSpec` expands `Any` to Creature, Planeswalker, Battle) and Shroud/Hexproof/Protection/Ward. Creature (script type, face-down 2/2, or token with P/T): Damage step. Planeswalker/Battle: CardCounter step (decision 6). Anything else: refuse with a reason.
   - DealDamage with `Defined`: Life steps for `definedPlayers()`.
   - DamageAll: `ValidCards` over every battlefield as DestroyAll does (`Match::Unknown` refuses and names the card); creatures get Damage steps, planeswalkers CardCounter steps; `ValidPlayers` gives Life steps.
   - one `damageRefusal()` for the Lifelink/Infect/Wither/Deathtouch and `damageReplacer` checks, used by all three.
   - after the loop, build the lethal `LeaveBattlefield` step through the existing `leave()` (skip cards already in `leaving`; a `leave()` refusal downgrades to a flag instead of refusing the resolve).
5. Execution: Damage through `controller->setCardAttrHelper(..., AttrDamage, ...)`, CardCounter through `cmdSetCardCounter` (as `restoreCardState` does). A dying creature gets its damage event first, then the move, so the log reads in order.
6. Undo (G/server_card_effects.h/.cpp): `ResolveUndoStep::Damage {playerId, cardId, delta}` and `::CardCounter {playerId, cardId, counterId, delta}`; `ResolveSnapshotCard::damage` holds the pre-resolve value and `restoreCardState` re-applies it (creatures that died get no separate Damage entry). `undo()` phase 1: a CardCounter target must still be on that battlefield, else `UNDO_RESOLVE_FAILED` as today for moved cards. A Damage target that has left, or whose damage a turn change cleared, is not a refusal: the delta is subtracted clamped at 0, or skipped, because that damage no longer exists.
7. Desktop client (same repo, minimum): `AttrDamage` cases in libcockatrice_game/libcockatrice/game/player/player_event_handler.cpp and cockatrice/src/interface/widgets/replay/replay_event_index.cpp (log line, no board UI), plus the two notices.

## Landing relative to PR #8 (pt-statics)
- Either order works; no stacking. Textual conflicts only: #8 adds `basePT`/`ptOverride` next to where `damage` goes in `Server_Card`, `resetState` and `ResolveSnapshotCard`, and moves `livePlayers`/`faceOf`/`factsOf` to G/server_rules_support.*. Whichever lands second rebases; `toughnessOf` then lives in server_rules_support.
- After #8 the lethal check improves for free (anthems are in the displayed P/T). Optional follow-ups once both are in: `Server_Game::recomputeStatics` sends `LETHAL_DAMAGE` when a toughness drop makes marked damage lethal, and `NumDmg$ X` uses `rules::CountExpr` (105 damage spells are blocked only by a non-integer `NumDmg`).

## webatrice
- Bump `vendor/cockatrice` and regenerate (`npm run -w @cockatrice/sockatrice proto:generate`).
- W/datatrice/src/store/games/game.reducer.helpers.ts: `damage` on the card model (default 0, read from `ServerInfo_Card`) and an `AttrDamage` case in the attribute reducer. messageLog.ts, messageLog.legacy.ts, types/gameLog.ts and W/webatrice/src/feature-widgets/replay-player/formatLogDescriptor.ts: "X now has N damage" and the two notices.
- W/webatrice/src/features/game/components/ui/SeatCard/SeatCard.tsx (+ cardLabel.ts, SeatCard.i18n.json): a damage badge beside the P/T pill, distinct from counter dots, and a lethal style when damage >= toughness parsed from `pt`. Derived only from `pt` and `damage`, so it follows manual P/T edits and #8's recomputes with no extra server state.
- context-menus/CardContextMenu/cardContextMenu.model.ts + cardAttributeEdits.ts: "Set damage...", "Clear damage", and on a lethal card "Destroy" (an ordinary moveCard to the graveyard by its controller). sockatrice commands/game/setCardAttr.ts already sends any attribute; add `bulkSetDamage` beside bulk/bulkSetPT.ts. usePreviewBoardModel.ts passes `damage` through.

## Tests
tests/rules/card_script_test.cpp: creature-only `ValidTgts` DealDamage supported; DamageAll supported, and refused for X amounts, unknown `ValidPlayers` or no Valid key; DealDamage `Defined$ You`; two targeted links still `targets:many`.
tests/movecard_tests/card_effects_test.cpp:
- bolt at a 2/2 destroys it, at a 4/4 marks 3; a second bolt adds to marked damage and kills; damage event precedes the move.
- displayed P/T edited to 5/5 survives 4 damage; empty P/T falls back to script P/T; `*` toughness is flagged only.
- indestructible and Regenerate-ability creatures keep the damage and stay; a face-down target is a 2/2.
- token with P/T takes damage and dies; token without P/T and a noncreature target refuse with reasons.
- stolen creature dies to its owner's graveyard; stolen creature with attachments is flagged and the resolve still succeeds.
- planeswalker with one counter kind loses loyalty; with none or two it refuses; battle likewise.
- DamageAll: each creature, `Creature.OppCtrl`, with `ValidPlayers`; an unknown-type permanent refuses and changes nothing.
- Lifelink/Infect/Wither/Deathtouch source and an `R:` DamageDone permanent refuse; a split card still refuses.
- undo: damage removed; killed creature back with counters, attachments and pre-resolve damage; token recreated; loyalty restored; undo after a turn change, and after the damaged creature was moved by hand, succeeds without touching it.
- `setActivePlayer` clears damage only with the flag on; manual `AttrDamage` set/clear, clamping, own cards only; damage cleared by a zone change; `ServerInfo_Card.damage` present for a joining player.
tests/game/game_event_handler_test.cpp: the desktop client logs `AttrDamage` without touching tapped state.
webatrice specs: reducer, SeatCard badge and lethal style, context-menu model, log formatting.

## Docs (docs/forge-rules.md)
- Decisions: a new "Damage" row (decisions 1, 3, 4, 5). Build order: step 5b "damage on permanents" with its done note.
- Known gaps: delete "Damage marked on creatures is not modelled"; rewrite the DealDamage bullet (creatures, walkers by single counter kind, DamageAll; `Any` is now honest in the coverage report); add: no combat damage, no prevention shields, granted keywords unseen, lethal from a later toughness drop is only highlighted, the loyalty counter rule is a heuristic. The Undo bullet gains damage and counters; the split-card bullet names its two blockers.
- webatrice: .github/instructions/webatrice-game.instructions.md gets the damage attribute and badge.

## Coverage estimate
From a Python port of `checkSupport` run over the 34,482 scripts (an approximation, not the repo's coverage test): 517 single-spell faces pass today. Newly passing: **59** creature/planeswalker-only DealDamage spells + **34** DamageAll = **+93 (about +18%)**, and 6 more with `Defined$` DealDamage. Separately, **100** spells with `ValidTgts$ Any` already count as supported but refuse an arrow at a creature; they become fully usable. Damage spells still blocked by a single thing afterwards: 105 by non-integer `NumDmg`, 30 by selector terms, 17 by `Effect`, 11 by multiple targets.

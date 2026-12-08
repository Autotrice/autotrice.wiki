# Plan: counterspells, activated abilities, private library search, and unified undo

Bases: server PRs cut from `commander/commander-rules`; webatrice PRs from `origin/main`. No stacked branches.
Paths: `PB` = `libcockatrice_protocol/libcockatrice/protocol/pb`, `R` = `libcockatrice_rules/libcockatrice/rules`, `G` = `libcockatrice_network/libcockatrice/network/server/remote/game`, `W` = `webatrice/packages`.

## 1. Why this exists
- **Counterspells (`api:Counter` = 396 faces):** Now that `SharedStackPanel` (#28) and `stack-order` (Stack S1) give the table a unified LIFO stack, counterspells (Counterspell, Swan Song, Negate, Arcane Denial, Fierce Guardianship) are one of the highest-impact Commander spell classes and only need stack-zone targeting + a stack-removal undo step.
- **Activated abilities (`A:AB$`):** Thousands of Commander staples (fetchlands, Skullclamp, Sensei's Divining Top, Planeswalker loyalty abilities, utility creatures) are activated abilities rather than `SP$` spells. Reusing PR #9's offered-trigger stack-token machinery lets activated abilities sit on the shared stack, receive targets/responses/counterspells, and resolve through `CardEffectResolver` without inventing a second stack model.
- **Library search (`ChangeZone` `Origin$ Library` = 904 faces):** Ramp spells (Cultivate, Rampant Growth, Farseek, Kodama's Reach) and tutors are the #1 most repetitive manual chore in Commander. Once Prompt Protocol S3 (`PICK_CARDS` over hidden zones) lands, filtered library search + auto-shuffle solves it cleanly.
- **Unified Undo:** With `resolveHistory` (Spells + Combat Damage) on `Server_Game` and `manaHistory` (TapForMana + PayCost + PoolEmptied) on `Server_Player`, clients risk rendering multiple competing undo banners. Exposing one player-relative `UndoSummary` + `Command_UndoLast` gives every player a single predictable Undo button.

## 2. Core decisions

### A. Counterspells (`api:Counter`, S1)
1. **Stack-zone targeting (`findTarget` & `validTargets`):**
   - Extend `TargetSpec` / `cardTargetLegality()` to accept `ZoneNames::STACK` targets when `ValidTgts$` matches spells (`Card` / `Spell` / `Instant` / `Sorcery` / `Creature` / `NonCreature`, etc. inside `api:Counter`).
   - Exclude the counterspell itself (`card != spell`). Check `K:CantBeCountered` (refuse with `"<card> can't be countered"`, or allow manual move).
   - Valid-target query (`Command_QueryValidTargets`) returns legal stack cards with a new optional `zone` field on `CardRef` (default `table`, `"stack"` for stack targets) so `SharedStackPanel` highlights legal spells to counter!
2. **Execution & Replacement Layer:**
   - Default destination is owner's `ZoneNames::GRAVE` (or `ZoneNames::EXILE` when `Destination$ Exile`, or `ZoneNames::DECK` / `ZoneNames::HAND` when specified).
   - Passes through `ReplacementLayer` (`plan-replacement-effects.md` S2) if present (so Rest in Peace exiles countered spells, and Flashback/Commander redirect notices fire properly).
   - If the countered card is an offered trigger or activated-ability token (`destroyOnZoneChange`), it is simply removed from the stack (countered ability).
3. **Undo:**
   - New `ResolveUndoStep::CounterSpell` storing `ResolveSnapshotCard` + `globalStackIndex` (from Stack S1). `Command_UndoResolve` recreates/returns the countered spell back onto its owner's stack at `globalStackIndex` (refusing if the card moved again from its destination zone).
   - Emits `SPELL_COUNTERED = 41` notice.

### B. Activated abilities (`Command_ActivateAbility`, S2)
1. **Protocol:** `Command_ActivateAbility` (`GameCommand ext = 1340`): `{ optional sint32 card_id = 1; optional string zone = 2 [default = "table"]; optional uint32 ability_index = 3; optional bool pay_cost = 4 [default = false]; }`.
2. **Reusing the stack-token pipeline (no second stack model):**
   - Server validates `automateCardEffects`, started, not conceded, card controlled by sender in `zone` (v1: `table` only; non-mana `A:AB$` abilities — mana abilities stay on `Command_TapForMana`).
   - Validates `ability_index` points to a supported non-mana `AB$` on `faceOf(library, card)`.
   - Optionally runs `CostPayer` (`plan-mana-costs.md` S3/S5) for the ability's `Cost$` (`T`, `Sac<1/CARDNAME>`, `SubCounter`/`AddCounter` loyalty, mana) when `pay_cost = true` — or leaves cost payment manual when `pay_cost = false`, preserving the "never blocks manual play" rule.
   - Calls `createTokenCard()` on the sender's `ZoneNames::STACK` carrying `offeredAbilityIndex` + `offeredTriggerSource` (same marker mechanism as PR #9's `offeredTrigger`), annotated with `SpellDescription$` (or `"Activated ability of <name>"`).
   - Emits `ABILITY_ACTIVATED = 40` notice and flushes `Event_StackChanged` + priority reset (when Stack S2 is active).
   - Resolving the token runs through `Command_ResolveCard` -> `CardEffectResolver::resolve()` unchanged! Removing the token cancels/declines it.
3. **Hidden info & restrictions:** Face-down permanents refuse (`RespFunctionNotAllowed`). Loyalty abilities: v1 does not enforce once-per-turn or sorcery-speed as a hard gate (advisory notice only if activated twice in one turn).

### C. Private Library Search (`ChangeZone` `Origin$ Library`, S3)
1. **Depends on Prompt Protocol S3 (`PICK_CARDS` over hidden zones):**
   - `script_support.cpp` unblocks `ChangeZone` with `Origin$ Library`, `Destination$ Hand | Battlefield | Graveyard | Exile`, `ChangeType$` (supported `ValidSelector`, e.g., `Land.Basic`, `Forest`, `Creature.cmcLE3`), `ChangeNum$` (integer, `Optional$ True`, `Tapped$ True`, `Shuffle$ True` / `Mandatory$ False`).
2. **Server execution (stateless re-plan):**
   - Scans only the searcher's own `ZoneNames::DECK` (sent privately via `Event_PromptRequest` to responder; other players see options-stripped prompt `"Alex is searching their library..."`).
   - Lists matching cards (plus empty/fewer selection allowed whenever `ChangeType$` is present, per MTG "fail to find" rule CR 701.19b!).
   - On answer: moves picked card(s) to destination (applying `Tapped$ True` and `ReplacementLayer`), reveals if `Destination$ Hand` and `ChangeType$` restricts the search (public `LIBRARY_SEARCHED = 42` notice naming the revealed card(s), matching MTG rules!), and shuffles `ZoneNames::DECK` via `Server_Player::cmdShuffle` if `Shuffle$` is not `False`.
   - **Undo:** `ResolveUndoStep::LibrarySearch` moves picked cards back into `ZoneNames::DECK` (and restores pre-shuffle deck order snapshot so undo is exact and doesn't leak information!).

### D. Unified Undo (`UndoSummary` + `Command_UndoLast`, S4)
1. **Problem solved:** Players shouldn't see both an `UndoResolveBanner` and a separate `UndoManaBanner`.
2. **Design:**
   - Each `ResolveRecord` (on `Server_Game`) and `ManaRecord` (on `Server_Player`) receives a monotonically increasing game-wide `uint64 undoSeq`.
   - `Server_Game::undoSummaryFor(playerId)` compares the top of `resolveHistory` (if `playerId` is its caster/active player or judge) against the top of `player->manaHistory` and picks whichever has the higher `undoSeq` (and is still valid).
   - Sent per-player in `Event_GameStateChanged.undo_summary` (field 26) and updated via `Event_GameLogNotice` / state delta: `{ uint64 seq; enum Kind { SPELL, COMBAT_DAMAGE, MANA_TAP, MANA_PAY, POOL_EMPTIED }; string label; }`.
   - `Command_UndoLast` (`GameCommand ext = 1341`) `{ optional uint64 expected_seq = 1; }` dispatches to `cmdUndoResolve` or `cmdUndoMana` cleanly and rejects stale `expected_seq` (avoiding accidental double-undo on laggy clicks). Existing `Command_UndoResolve` and `Command_UndoMana` remain supported for compatibility.

## 3. Protocol (reserved in `proto-numbers.md`)
- `PB/command_activate_ability.proto`: `Command_ActivateAbility` (`GameCommand ext = 1340`)
- `PB/command_undo_last.proto`: `Command_UndoLast` (`GameCommand ext = 1341`)
- `PB/event_game_log_notice.proto`: `ABILITY_ACTIVATED = 40`, `SPELL_COUNTERED = 41`, `LIBRARY_SEARCHED = 42`
- `PB/event_game_state_changed.proto`: `optional ServerInfo_UndoSummary undo_summary = 26;`
- `PB/response_valid_targets.proto` (`CardRef`): optional `string zone = 3;` (default `"table"`, `"stack"` for counterspell targets)

## 4. Slices (priority order)
| # | Repo | Content | Needs |
|---|---|---|---|
| **S1** | server | `api:Counter` in `script_support.cpp`, stack targeting in `findTarget` & `validTargets` (`CardRef.zone = "stack"`), `ResolveUndoStep::CounterSpell`, `SPELL_COUNTERED = 41`, `CantBeCountered` check. | Stack S1 (`globalStackIndex`) + `valid-target-query` merged |
| **S2** | server | `Command_ActivateAbility` (1340), stack ability token reusing PR #9 marker/resolver, `ABILITY_ACTIVATED = 40`, optional `CostPayer` integration. | PR #9 (`etb-triggers`) merged (cost hook optional, connects after Mana S3) |
| **S3** | server | Private library search (`ChangeZone` `Origin$ Library`) with fail-to-find, reveal notice `LIBRARY_SEARCHED = 42`, auto-shuffle, and deck-order snapshot undo. | Prompts S3 merged |
| **S4** | server | `undoSeq`, `ServerInfo_UndoSummary` (field 26), `Command_UndoLast` (1341) unifying Spell, Combat, and Mana undo. | Combat S3 + Mana S2 merged |
| **W1** | webatrice | Counterspell target highlighting inside `SharedStackPanel` (`CardRef.zone === 'stack'`), activated ability menu & quick-action pill (`Command_ActivateAbility`), log lines for notices `40–42`. | S1 + S2 merged |
| **W2** | webatrice | Private library search picker inside `ServerPromptDialog` (with search filter + "Fail to find" 0-selection confirmation) and single `Undo` pill backed by `Command_UndoLast`. | S3 + S4 merged |

## 5. Tests
- `tests/movecard_tests/card_effects_test.cpp`:
  - Counterspell counters opponent's spell on stack, moves to owner's graveyard (or exile with Rest in Peace), refuses self-target and `CantBeCountered`, undo restores spell to `globalStackIndex`.
  - `Command_ActivateAbility` creates ability token on stack, resolves via `Command_ResolveCard`, refuses unsupported/face-down, undo reverses cleanly.
  - Library search sends options only to searcher (empty to opponents), allows fail-to-find (0 picks), shuffles, reveals filtered search to hand, undo restores exact pre-shuffle deck order.
  - `Command_UndoLast` pops newest of Spell / Combat / Mana by `undoSeq` and rejects stale `expected_seq`.

## 6. Risks
- **Countering a spell with an active prompt:** If another player counters a spell while a prompt is open on it, the existing stale-check in `plan-prompt-protocol.md` ("source card still on caster's stack") automatically cancels the prompt with `STALE` — verify with a dedicated test.
- **Hidden library order on undo:** `ResolveUndoStep::LibrarySearch` must keep the pre-shuffle deck order strictly server-side (never echoed to clients), and if a player drew or scried from the deck after searching, undo refuses cleanly (`UNDO_RESOLVE_FAILED`).
- **Simultaneous double-face/multi-ability cards:** `ability_index` indexes into the active face's `AB$` list (`faceOf()`), so `active_face` (`plan-active-face-and-capabilities.md` S2) should be respected when activating abilities on transformed permanents.

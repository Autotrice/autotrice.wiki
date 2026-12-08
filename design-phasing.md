# Design: phasing (`api:Phases`)

Written 2026-12-05. Design only: nothing here is claimed or started.

Source read at `commander/commander-rules` 3b5b768f1 with `git show` (the local checkout is on an old branch). Line
numbers are from that commit. `R/` = `libcockatrice_rules/libcockatrice/rules/`, `G/` =
`libcockatrice_network/libcockatrice/network/server/remote/game/`. Anything marked **guess** was not checked in code.
Rule numbers (CR 702.26) are from memory; check them against the current rules text before quoting them in a PR.

## 1. What this is, and the short answer

A phased-out permanent stays on the battlefield with everything it has (counters, attachments, tapped state, damage)
but is treated as though it does not exist. It phases back in just before its controller untaps on their next turn.
Nothing on the server knows the idea today: a search for `phased`, `phasing` and `"Phases"` in the server and rules
libraries finds nothing.

Proposal: a `phasedOut` flag on `Server_Card`, sent to clients as a card attribute like `tapped`. The card stays in the
table zone. One predicate and one enumerator say "the permanents that exist", and automation code is moved onto them
subsystem by subsystem. Players can set and clear the flag by hand, so manual play covers everything automation does
not.

The cost is not the effect handler. It is the audit: at least 370 references in at least 45 server files reach the
table zone directly (my listing was cut at 45 files), and each one that means "permanents that exist" has to skip phased-out cards. Section 6 splits that into
parallel slices and section 8 says how to keep new code from regressing it.

## 2. Deck-audit weight

`deck-audit.md` row 14: `api:Phases` w28, 10 cards, 20 decks, sole 4 (w6). From `deck-audit-cards.tsv`:

| Card | Decks | Other reasons on the card | After this design |
|---|--:|---|---|
| Teferi's Protection | 8 | `defined:Pump.You`, `duration:UntilYourNextTurn`, `param:Pump.Duration`, `pump-param:KW.Protection from everything`, `static:mode.CantChangeLife` | Phase-out link automated; the life and protection half stays manual |
| Talon Gates of Madara | 8 | `param:ChangeZone.ActivationZone`, `zone:ChangeZone.Origin.Hand` | Enter trigger automated; hand ability waits on ACTIVATION-ZONE (wave 7) |
| Clever Concealment | 3 | none | Full (needs several targets, P1) |
| March of Swirling Mist | 2 | `static:ReduceCost:cond:Relative` | Phase-out automated |
| Teferi, Master of Time | 2 | `api:AddTurn`, `static:CastWithFlash` | -3 automated |
| Galadriel's Dismissal | 1 | none | Needs `AllValid$` and kicker condition (P5) |
| Slip Out the Back | 1 | none | Full (`Defined$ Targeted`, P1) |
| Vanishing | 1 | none | Full (`Defined$ Enchanted`, P1) |
| Ripples of Potential | 1 | `param:Proliferate.RememberPut` | later (`AnyNumber$` choice) |
| Perch Protection | 1 | many | later |

The audit is from 9f4e677c3 and stale for other reasons; `api:Phases` itself has not moved (no handler on head).

All Forge faces: 58 scripts use the `Phases` API, 13 have the `Phasing` keyword, 7 have a trigger on `PhaseIn` /
`PhaseOut` / `PhaseOutAll`, 9 use a `phasedOut*` selector. Parameters on `Phases` links, by count: `Defined$` 42,
`ValidTgts$` 23, `AllValid$` 11, `PhaseInOrOut$` 8, `WontPhaseInNormal$` 5, `RememberAffected$` 4, `AnyNumber$` 2,
`UnlessCost$` 2, `Tapped$` 1.

## 3. Example scripts

```
Teferi's Protection: ... SubAbility$ DBPhases ; DBPhases: DB$ Phases | Defined$ Valid Permanent.YouCtrl | SubAbility$ DBChange
Clever Concealment:  SP$ Phases | ValidTgts$ Permanent.nonLand+YouCtrl | TargetMin$ 0 | TargetMax$ MaxTgts     (MaxTgts = Count$Valid Permanent.nonLand+YouCtrl)
Talon Gates:         DB$ Phases | ValidTgts$ Creature | TargetMin$ 0 | TargetMax$ 1                            (enter trigger)
Teferi, Master:      AB$ Phases | Cost$ SubCounter<3/LOYALTY> | Planeswalker$ True | ValidTgts$ Creature.YouDontCtrl
Slip Out the Back:   SP$ PutCounter | ValidTgts$ Creature | ... | SubAbility$ DBPhase ; DBPhase: DB$ Phases | Defined$ Targeted
Vanishing:           AB$ Phases | Cost$ U U | Defined$ Enchanted
Galadriel's Dismissal: SP$ Phases | ValidTgts$ Creature | TargetMin$ X | TargetMax$ X | SubAbility$ DBPhaseOutAll ;
                     DBPhaseOutAll: DB$ Phases | ValidTgts$ Player | AllValid$ Creature.TargetedPlayerCtrl | Condition$ Kicked
```

Three subject forms cover the deck cards: targets (`ValidTgts$`, one or many), a `Defined$` reference (`Targeted`,
`Enchanted`, `Self`), and a mass form (`Defined$ Valid <selector>` or `AllValid$`).

## 4. Rules summary the design follows

1. Phasing out is not a zone change. No leaves or enters triggers. Tokens survive. Counters, tapped state, attachments,
   stickers and chosen values stay.
2. While phased out the permanent is treated as though it does not exist: it can't be targeted, attacked, blocked with,
   counted, sacrificed, destroyed, affected by "each" or "all" effects; its abilities, statics and triggers do nothing;
   it does not untap.
3. Auras, Equipment and Fortifications attached to it phase out with it ("indirectly") and come back with it, still
   attached. Something that phased out indirectly does not phase in on its own.
4. Each phased-out permanent phases in during the untap step of the player who controlled it when it phased out, before
   that player untaps.
5. Phasing out removes the permanent from combat. Spells and abilities that target it lose that target.
6. Until-end-of-turn effects on it still end. Damage is removed at cleanup as usual.
7. A permanent that phases in is not summoning sick because of it (**from memory**; confirm the rule before relying on
   it). On this server sickness is cleared at the controller's turn start anyway, so it only matters for ordering.
8. The `Phasing` keyword makes a permanent phase out during its controller's untap step. Not in the first slices.

## 5. Current code touchpoints

### State on a card and how clients learn it

- `Server_Card` fields and attribute switch: `G/server_card.h`, `Server_Card::setAttribute` (`G/server_card.cpp:160-197`,
  cases `AttrTapped` ... `AttrActiveFace`).
- Attributes on the wire: `card_attributes.proto` (`AttrTapped = 1` ... `AttrSummoningSick = 11`), `ServerInfo_Card`
  (`serverinfo_card.proto`, fields up to 30), `Event_SetCardAttr`, `Command_SetCardAttr`.
- Setting from server code: `Server_AbstractPlayer::setCardAttrHelper` (used at
  `G/server_abstract_player.cpp:761-788`); card info filled at `:1856` and `:2033`.
- Attachments: `Server_Card::getParentCard()` / `getAttachedCards()` (`G/server_card.h:337-343`).
- Snapshot for undo: `ResolveSnapshotCard` (`G/server_card_effects.h:28`), `effectsupport::snapshotCard` /
  `restoreCardState`.

### Turn start

- `Server_Game::setActivePlayer` runs `turnHooks.runTurnEnded`, announces the player, then `setActivePhase(0)` and
  `untapForOtherPlayerStatics()` (`G/server_game.cpp:2025-2041`). The latter (`:2043`) is the model to follow: gated on
  `automateCardEffects`, collects first and then changes, own `GameEventStorage`.
- Turn hooks: `G/server_turn_hooks.h` (turn ended, phase began); registrations at `G/server_game.cpp:1829-1842`
  (`clearUntilNextTurnAtTurnStart`, `returnGainedControl`, and others).
- The untap itself is a player command, not a server step (**guess**, from `AttrDoesntUntap`'s comment "when the untap
  command is sent" and from finding no server untap-all at turn start). Phased-out cards must be skipped by that
  command: the untap-all path near `G/server_abstract_player.cpp:1659-1692`.

### Everything that reads "the permanents that exist"

`ZoneNames::TABLE` references per file (count at head; not every one is an enumeration, some are lookups by id):

| Area | File (refs) | Entry points seen |
|---|---|---|
| Resolver, targets | `G/server_card_effects.cpp` (59) | `CardEffectResolver::validTargets` (`:3790-3905`), `cardTargetLegality`, mass effects, lethal pass |
| Board for counting and selectors | `G/server_rules_support.cpp` (6) | `serverrules::buildBoard` (11 callers), `factsOf`, `anyTypeChangingStatic` |
| Effect handlers | `G/effects/*.cpp` (about 160 across 24 files; `zone_handler` 28, `attach_handler` 19, `zone_all_handler` 12, `copy_permanent_handler` 11, `choose_handler` 11) | each handler's `plan` and `legalTargets` |
| Defined$ | `G/defined_resolver.cpp` (3) | `resolveCards` |
| Triggers | `G/server_trigger_offers.cpp` (5), `G/server_game.cpp` (21) | `offerTriggers` (`:85`), event noting in `server_game.cpp`, `untapForOtherPlayerStatics` |
| Statics | `G/server_pt_statics.cpp` (3), `G/server_keyword_statics.cpp` (1), `G/server_effect_statics.cpp`, `G/server_etb_counters.cpp` (2), `G/server_enter_copy.cpp` (5) | `recomputePtStatics`, `grantedKeywordsOf`, `effectStaticSources`, `effectTriggerSources`, `effectReplacementSources` |
| Combat | `G/server_combat.cpp` (20), `G/server_combat_restrictions.cpp` (3) | `declareAttacker` (`:462`), `declareBlocker` (`:663`), `confirmCombat` (`:873`), `CombatResolver::plan` (`:1099`), `cardLeft` (`:407`), `combatRestrictionIssues` |
| State-based actions | `G/server_sba.cpp` (5) | `computeAdvisorySbas`, `runAdvisorySbas` |
| Mana and abilities | `G/server_mana.cpp` (22), `G/server_abilities.cpp` | tap for mana, activate ability, cost payment (sacrifice, tap) |
| Sagas | `G/server_saga.cpp` (5) | chapter counters at precombat main |
| Core Cockatrice | `G/server_abstract_player.cpp` (23), `G/server_player.cpp` (11), `G/server_card.cpp` (2) | move, attach, set attr, untap-all, card info: these must keep seeing every card |

There is no shared "permanents on the battlefield" helper. `buildBoard` is the closest, and counting goes through it,
but targets, mass effects, triggers and combat walk `getCards()` themselves.

### Effect family seams

- Support check registry: `R/effect_registry.{h,cpp}`, one file per family under `R/effects/`.
- Handler registry: `G/effect_handler.{h,cpp}`, one file per family under `G/effects/`; undo steps of kind
  `ResolveUndoStep::Handler` with `handler` and `data`, plus `combatBefore` (used by Regenerate to put a creature back
  into combat on undo).
- A many-target, tap-like family to copy from: `G/effects/tap_untap_handler.cpp`, `tap_untap_all_handler.cpp` (with its
  cap on how many permanents one effect changes).
- Until-your-next-turn durations (DURATIONS, #239): `Server_Game::clearUntilNextTurnAtTurnStart`
  (`G/server_game.cpp:1953`).

## 6. Proposed data model

### 6.1 On the card

```cpp
// Server_Card
bool phasedOut = false;          // treated as though it does not exist
bool phasedOutIndirectly = false; // phased out because its host did; phases in only with the host
```

- The card stays in its controller's table zone, at its x/y, with all its state. Nothing is moved.
- "Who controlled it when it phased out" is the zone's player, and the card cannot change zones while phased out by
  automation (see 6.5), so no extra field is needed. A manual drag to another player's table while phased out is a
  manual choice; the card then phases in on the new player's turn. Acceptable.
- No "until" turn number is stored. Phase-in is "the next time this zone's player becomes the active player".
- `WontPhaseInNormal$` (5 scripts, none in the decks) would need a third flag. Refused for now with its own reason.

### 6.2 On the wire

- `CardAttribute AttrPhasedOut` and `ServerInfo_Card.phased_out` (bool, omitted when false). Claim numbers through
  `proto-numbers.md` (12 and 31 look free to me; the registry decides).
- `phasedOutIndirectly` is not sent: the client shows an attached card phased out because the flag is set on it too.
- Notices: `PHASED_OUT` and `PHASED_IN` (card name, count for mass effects; "N more" pattern as the SBA notices use).
- `Command_SetCardAttr` accepts `AttrPhasedOut` from the card's controller (see 6.6).
- Old clients ignore an unknown attribute (**guess**: check how the web client handles an unknown `CardAttribute`
  value before merging the server slice ahead of the client slice).

### 6.3 One meaning of "exists"

New in `G/server_rules_support.{h,cpp}`:

```cpp
namespace serverrules {
/// False for a phased-out permanent. True for everything else, in any zone.
bool exists(const Server_Card *card);
/// The permanents on @p player's battlefield that exist (phased-out ones left out).
QList<Server_Card *> permanentsOf(const Server_Player *player);
/// Every card physically in the table zone, phased out or not. For protocol and manual-play code only.
const QList<Server_Card *> &tableCardsOf(const Server_Player *player);
}
```

Rule for all automation code: enumerate with `permanentsOf`; when a card is reached another way (an arrow, a stored
id, `getParentCard()`, a remembered pointer, a combat entry), test `exists` before acting. The second half matters as
much as the first: most stale references come from arrows and stored ids, not loops.

I recommend this explicit pair over the alternatives:

- **Filter inside `Server_CardZone::getCards()` for the table.** Fewer call sites to edit, but core Cockatrice code
  (moves, grid positions, card info for joins and reconnects, lookups by id) uses the same accessor and must see every
  card. A wrong default there breaks manual play, which is the one thing that must never break.
- **Move phased-out cards to a hidden per-player zone.** Every existing loop would ignore them for free. But leaving
  the table is what clears counters, attachments and damage and destroys tokens in Cockatrice (the proto comments on
  `destroy_on_zone_change` and `AttrDamage` say so; I did not re-read `moveCard` for this), it emits zone-change events
  that set off leave and enter triggers, and clients would need a new zone. That is rebuilding phasing out of the one
  thing it is defined not to be.

### 6.4 What ignores a phased-out permanent

| Reader | Behaviour | Where |
|---|---|---|
| Targeting | not listed by valid-target queries; an arrow to it makes the target illegal ("phased out") | `validTargets`, `cardTargetLegality`, each handler's `legalTargets` |
| Mass and "each" effects, `Defined$ Valid ...` | skipped | `buildBoard`, `resolveCards`, DestroyAll / DamageAll / PumpAll / ChangeZoneAll / TapAll arms |
| Counting (`Count$Valid`, devotion, "for each") | not counted | `buildBoard` (one edit covers the 11 callers) |
| Its own triggers | not offered | `offerTriggers`, `effectTriggerSources`, combat trigger offers, phase triggers |
| Events about it | none raised (it does not tap, die, deal damage) | follows from the rows above |
| Its statics (anthems, cost changes, keyword grants, restrictions, Panharmonicon, hand size, untap-other) | off | `recomputePtStatics`, `grantedKeywordsOf`, `effectStaticSources`, cost modifier gathering, `untapForOtherPlayerStatics` |
| Statics of others applied to it | not applied; its displayed P/T is left alone and recomputed on phase-in | `recomputePtStatics` |
| Its replacement effects | off | `effectReplacementSources`, `blockingReplacer`, `moveVerdict` |
| Activated and mana abilities | refused with "phased out" | `G/server_abilities.cpp`, `G/server_mana.cpp` |
| Costs (sacrifice, tap another) | not a candidate | `R/cost_payment`, its server caller |
| Combat | can't be declared as attacker or blocker; removed from combat when it phases out | `declareAttacker`, `declareBlocker`, `servercombat::cardLeft` |
| State-based actions | skipped (no legend rule against it, no zero-toughness, no unattached-aura finding for an indirectly phased Aura) | `computeAdvisorySbas` |
| Untap | skipped by untap-all and by UntapAll effects | untap path in `server_abstract_player.cpp`, `tap_untap_all_handler.cpp` |
| Saga chapters, ETB counters, enters-as-copy choices | skipped | `server_saga.cpp`, `server_enter_copy.cpp` |
| End-of-turn buffs and until-next-turn effects on it | still expire | no change |
| Summoning-sick clear at turn start | still clears | no change (must include phased-out cards) |
| Commander tax, command zone, hand, library | unaffected | no change |
| Selectors `phasedOut*` (9 scripts) | refused with their own reason | later |

Every check is advisory in the usual sense: a phased-out card refuses automation with a reason, and never blocks a
player from doing the same thing by hand.

### 6.5 Phasing out (the effect)

`G/effects/phases_handler.cpp`, family `Phases`:

1. Collect subjects: targets, the `Defined$` cards, or the mass selector through `permanentsOf` + `factsOf`. Cap mass
   size the way `tap_untap_all_handler.cpp` does (Teferi's Protection on a token board).
2. Drop subjects that do not exist or are already leaving in this resolve (`ctx.isLeaving`).
3. For each subject: set `phasedOut`. For each card in `getAttachedCards()` (recursively: Equipment on a creature that
   has an Aura): set `phasedOut` and `phasedOutIndirectly`, unless it is itself a direct subject of this effect.
4. Remove each from combat (`servercombat::cardLeft`) and delete arrows that start or end on them (**guess**: this
   needs a small new helper; I did not find one that drops a card's arrows without a zone move). Trigger offers and
   abilities already on the stack stay: they are independent of their source.
5. Recompute statics once (`recomputePtStatics`, keyword grants) because anthems may have left.
6. One `PHASED_OUT` notice.
7. Undo step: list of `(playerId, cardId, indirectly)` plus `combatBefore` and the deleted arrows.

Parameters in the first handler slice: `ValidTgts`, `TargetMin`, `TargetMax`, `Defined` (`Self`, `Targeted`,
`Enchanted`, `Valid <selector>`), `IsCurse` (ignored, AI hint), `TgtPrompt`. Refused with a named reason: `AllValid`,
`PhaseInOrOut`, `WontPhaseInNormal`, `RememberAffected`, `AnyNumber`, `UnlessCost`, `Tapped`, `Condition*`.

While a card is phased out, automation never moves it: gain-control return at end of turn
(`effecthandlers::returnGainedControl`), unearth exile (`exileUnearthed`), delayed "sacrifice at end step" and
"return at end of turn" triggers must skip it. By the rules those effects simply fail to find it; some then never
happen (a token that was to be sacrificed at end step stays). Each of those hooks needs the `exists` test.

### 6.6 Phasing in

- `Server_Game::phaseInForActivePlayer()`, called from `setActivePlayer` after the active-player event and before
  `setActivePhase(0)`, so everything that reacts to the untap phase sees the permanents. Gated on
  `automateCardEffects`, like `untapForOtherPlayerStatics`.
- For each card in the new active player's table with `phasedOut && !phasedOutIndirectly`: clear the flag on it and on
  every attached card that has `phasedOutIndirectly`. Then clear any leftover indirect flag whose host is gone or not
  phased out (a host moved away by hand).
- Recompute statics once. One `PHASED_IN` notice.
- No enters triggers. `PhaseIn` trigger mode (4 scripts) stays manual.
- Skipped turns and extra turns: phase-in is tied to becoming the active player, so an extra turn phases in. Correct.
- A player who leaves the game: their zones go away as today. Nothing special.

**By hand.** `Command_SetCardAttr` with `AttrPhasedOut` works for the card's controller at any time, automation on or
off, exactly like tapping. Setting it by hand applies the same attached-cards rule (so the picture stays consistent)
but raises no notice beyond the ordinary attribute log line and makes no undo record: the player flips it back. With
automation off this is the whole feature: a marker the players maintain, and no automatic phase-in, in line with
"automation-off games automate nothing".

### 6.7 Undo

- **Phase-out by an effect:** the handler's step clears the flags it set (and only those: a card that was already
  phased out before the resolve is not in the list), restores combat from `combatBefore`, redraws the arrows it
  deleted, recomputes statics. `checkUndo` refuses when a listed card is no longer on that table or is no longer phased
  out (it phased in, or a player toggled it), with the usual reason.
- **Phase-in at turn start:** I found no undo for a turn change (the undo command is `cmdUndoResolve` over
  `resolveHistory`; **guess** that nothing records turn starts). Proposed: no record. The correction path is the
  manual toggle. If Dan wants turn-start actions undoable, that is a general feature (it would also cover
  `clearUntilNextTurnAtTurnStart` and `returnGainedControl`), not part of phasing.
- **Other records.** Add `phasedOut` to `ResolveSnapshotCard` so a card that an effect removed and an undo brings back
  keeps its flag. An undo that restores state on a card that has since phased out restores it as stored and leaves the
  flag alone.

## 7. What the client must show

The web client files could not be named: the webatrice checkout I could reach is on an old ref. Behaviour:

1. **Phased-out look.** Dimmed and desaturated card with a small "phased out" badge, in place on the battlefield, with
   its attachments dimmed with it. Still hoverable and readable. Counters and tapped state still drawn.
2. **Not a target.** Target highlights never include it (the server leaves it out). Dragging an arrow to it by hand is
   still possible, as for any card.
3. **Card menu.** "Phase out" / "Phase in" entry next to tap and flip, sending `Command_SetCardAttr`. On an attached
   card whose host is phased out the entry is hidden or disabled with "phases in with <host>" (**open question 4**).
4. **Counts the client computes itself** (creature count badges, combat helpers, "untap all" preview, **guess** that
   some exist) must skip phased-out cards.
5. **Log lines** for `PHASED_OUT` / `PHASED_IN`, mass form collapsed ("Dan's 14 permanents phase out").
6. **Combat UI.** A phased-out creature is not offered as attacker or blocker; one that phases out mid-combat drops
   out through the existing combat-changed event.
7. **Reconnect and spectators** get the flag from `ServerInfo_Card.phased_out`.
8. **Stock desktop client:** not updated by this design; it would ignore the attribute (**guess**).

## 8. Slices

P0 first, alone in its files for a short time. Then P1, P2 and the P3 group can run together; each P3 slice owns a
disjoint set of files. P4 is the client and can start as soon as P0's proto numbers are claimed.

| # | Slice | Size (guess) | Files | Collides with |
|--:|---|---|---|---|
| P0 | PHASE-STATE: flags on `Server_Card`, `AttrPhasedOut`, `ServerInfo_Card.phased_out`, manual set and clear with the attached-cards rule, `serverrules::exists` / `permanentsOf` / `tableCardsOf`, snapshot field, notices reserved. No automation reads it yet | S-M | `G/server_card.{h,cpp}`, `G/server_abstract_player.cpp` (card info, set-attr), `G/server_rules_support.{h,cpp}` (three new functions only), `G/server_card_effects.h` + `G/effect_support.cpp` (snapshot field), `card_attributes.proto`, `serverinfo_card.proto`, `event_game_log_notice.proto`, `proto-numbers.md`, new `tests/movecard_tests/phased_state_test.cpp` | TRIG-CTX-a edits `server_card.h` (additive both ways, trivial rebase) |
| P1 | PHASES-EFFECT: support check and handler for targets, `Defined$` and `Defined$ Valid`; undo; removes from combat and drops arrows | M | new `R/effects/phases.cpp`, new `G/effects/phases_handler.cpp`, one registry line each in `R/effect_registry.cpp` and `G/effect_handler.{h,cpp}`, CMakeLists, new `tests/movecard_tests/phases_test.cpp`, coverage regen | LIFE-END and CHOICE-APIS append to the same registries (one-line conflicts) |
| P2 | PHASE-IN: `phaseInForActivePlayer` at turn start, untap-all skips phased-out cards, end-of-turn hooks (`returnGainedControl`, `exileUnearthed`) skip them | S | `G/server_game.{h,cpp}` (new function, one call, two hook guards), `G/server_abstract_player.cpp` (untap-all guard), `G/effects/gain_control_handler.cpp` (guard), new `tests/movecard_tests/phase_in_test.cpp` | Any slice in `setActivePlayer`; DURATIONS follow-ups |
| P3a | IGNORE-BOARD: `buildBoard`, `factsOf` callers, `resolveCards`, SBA, sagas | S-M | `G/server_rules_support.cpp`, `G/defined_resolver.cpp`, `G/server_sba.cpp`, `G/server_saga.cpp` | TRIG-CTX-b (`defined_resolver`) |
| P3b | IGNORE-TARGETS: valid-target query, target legality on resolve, built-in mass effects | M | `G/server_card_effects.cpp` | **Resolver slot.** Do it inside or right after RESOLVER-SPLIT, not during |
| P3c | IGNORE-HANDLERS: every `G/effects/*_handler.cpp` that walks the table or reads a card from an arrow | M (wide, mechanical) | `G/effects/*.cpp`, `G/effect_support.cpp` | Any slice open in a handler file; split by handler family if needed. BLINK and I-009 hold `zone_handler.cpp` |
| P3d | IGNORE-TRIGGERS-STATICS: trigger offers, effect statics, P/T and keyword statics, ETB counters, enter-copy, untap-other | M | `G/server_trigger_offers.cpp`, `G/server_effect_statics.cpp`, `G/server_pt_statics.cpp`, `G/server_keyword_statics.cpp`, `G/server_etb_counters.cpp`, `G/server_enter_copy.cpp`, `G/server_game.cpp` (event noting, `untapForOtherPlayerStatics`) | TRIG-CTX-a and TRIG-COND (`server_trigger_offers.cpp`): go after them. STATIC-SEAM touches `R/`, not these |
| P3e | IGNORE-COMBAT-MANA: combat declare, block, damage plan, restrictions; activate ability, tap for mana, cost payment | M | `G/server_combat.cpp`, `G/server_combat_restrictions.cpp`, `G/server_abilities.cpp`, `G/server_mana.cpp` | ACTIVATION-ZONE (`server_abilities.cpp`): go after it |
| P3z | GUARD: a test that fails when a file outside an allow-list (core protocol files) reaches the table zone's `getCards()` without going through `permanentsOf` / `tableCardsOf` | S | new script or test under `tests/`, CI wiring | After P3a-e, or it fails at once |
| P4 | Client: dimmed look, badge, menu entry, log lines, target and combat filters, one e2e | M | webatrice repo | none on the server |
| P5 | PHASES-MORE: `AllValid$` with a targeted player and `Condition$ Kicked` (Galadriel's Dismissal), `AnyNumber$` (Ripples of Potential), `RememberAffected$` | S-M | `R/effects/phases.cpp`, `G/effects/phases_handler.cpp` | P1 only |
| P6 | PHASING-KEYWORD (not in the decks' top lists): `K:Phasing` phases out at its controller's untap step; `PhaseInOrOut$`; `PhaseIn` / `PhaseOut` trigger modes | M | `G/server_game.cpp`, `R/triggers/` new files, handler | later |

**Shipping order matters.** P1 and P2 without the P3 group give a phase-out that looks right but is still counted,
targeted and triggered by automation. That is worse than manual. Either hold `api:Phases` as unsupported in the support
check until P3a-e are in (P1 lands behind a constant, flipped by the last P3 slice), or accept a short window. I
recommend the constant.

## 9. Test plan

Per slice, its own test targets only.

- **P0** `phased_state_test`: set and clear by command; attribute event and card info carry it; attached Aura and
  Equipment follow the host both ways; an indirectly phased card can't be cleared alone (or can, per open question 4);
  token keeps existing; counters, tapped and damage unchanged; `exists` / `permanentsOf` / `tableCardsOf` answers;
  works with automation off; reconnect dump includes it.
- **P1** `phases_test`: one target; zero targets with `TargetMin$ 0`; several targets (Clever Concealment shape);
  `Defined$ Targeted` after a PutCounter link (counter is on the card, then it phases out); `Defined$ Enchanted`;
  `Defined$ Valid Permanent.YouCtrl` phases out lands, tokens and attachments on another player's creature (my Aura on
  an opponent's creature phases out directly, alone); attacker phases out mid-combat and leaves combat; undo restores
  flags, combat and arrows; undo refused after phase-in; no leaves or enters trigger offered; refused parameters give
  named reasons; coverage report shows the new reasons.
- **P2** `phase_in_test`: phases in when its controller's turn starts, not on other players' turns; attachments come
  back attached; before untap (the card is untappable by the untap command in the same turn); extra turn; no enters
  trigger; automation off: nothing phases in; untap-all skips phased-out cards on other turns; gained-control return
  skips a phased-out card.
- **P3a-e**, one test file per slice, same pattern: build a board, phase a permanent out, assert the subsystem ignores
  it, phase it in, assert it is back. Minimum cases: `Count$Valid` drops by one; anthem from a phased-out lord stops
  and returns; a phased-out creature is not in valid targets and an arrow to it is illegal on resolve; DestroyAll
  skips it; its attack trigger and its phase trigger are not offered; its mana ability and activated ability are
  refused with "phased out"; it can't be declared as attacker or blocker; legend rule does not see it; a saga does not
  advance; sacrifice-as-cost does not list it.
- **P3z**: the guard fails on a planted raw loop and passes on head.
- **Scenario runner** (VERIFY-S1, when it exists): Teferi's Protection in response to a board wipe with real scripts:
  nothing of the caster's is destroyed, everything returns on their turn.
- **Manual checks:** phase a card out by menu with automation off and on; drag a phased-out card to the graveyard by
  hand (flag clears on leaving the table, **guess**: make it so in P0).

## 10. Risks

1. **Missed readers.** With several hundred table references, some loop or stored reference will be missed and a phased-out
   permanent will be counted, hit or triggered. Mitigations: the single `exists` predicate, the P3z guard, the
   per-subsystem tests, and the support-check constant that keeps `api:Phases` off until the group is in.
2. **Stale references** (arrows, combat entries, remembered and imprinted pointers, trigger offers' sources, delayed
   triggers, gain-control returns) are not loops and the guard cannot see them. Each P3 slice must grep its files for
   stored card pointers and ids, not only for `TABLE`.
3. **Resolver slot.** P3b lives in `server_card_effects.cpp`, the file every wave queues on. It should be folded into
   RESOLVER-SPLIT's wake.
4. **Wide mechanical change across handlers (P3c)** conflicts with whatever is open. Do it at a wave boundary or split
   per family.
5. **Static recompute cost.** Teferi's Protection flips dozens of flags; recompute once per effect, not per card.
6. **Events from flag changes.** One `Event_SetCardAttr` per card is fine for 50 permanents (**guess**); if not, a
   batched event is a protocol addition.
7. **Effects that end while phased out.** Until-end-of-turn buffs live in `Server_Game` keyed by card id and expire on
   their own; good. Effects that should have acted on the card at end of turn and found nothing are simply lost, which
   matches the rules but will surprise players (a "sacrifice it at end step" token survives). Notices should say so.
8. **Displayed P/T while phased out** is frozen at its last value. Players may read it as live. The dimmed look is the
   mitigation.
9. **Manual toggling during automation** (a player phases a card in by hand mid-stack). Treated like untapping by
   hand: allowed, no record, undo checks refuse when the state no longer matches.
10. **Rules memory.** Section 4 items 3, 4 and 7 are from memory of CR 702.26. Verify before writing tests that pin
    them.

## 11. Open questions for Dan

1. **Gate or window?** Keep `api:Phases` reported as unsupported until all P3 slices land (my recommendation), or ship
   P1 + P2 first and accept automation mis-seeing phased-out cards for a few PRs?
2. **Explicit helper or filtered accessor?** I chose `permanentsOf` / `exists` at each reader (safe for manual play,
   wide diff) over filtering inside the zone's `getCards()` (small diff, risk to core move and layout code). Agree?
3. **Undo of turn-start phase-in:** none, with the manual toggle as the fix. Or do you want turn-start actions
   recorded for undo as a general feature first?
4. **Manual toggle on an indirectly phased-out attachment:** allow it (full manual freedom, state can look odd) or
   refuse with "phases in with <host>"?
5. **Automation off:** the flag is a manual marker and nothing phases in automatically. Is a reminder notice at the
   controller's turn start ("you have 3 phased-out permanents") wanted, or does that count as automating?
6. **Look.** Dimmed in place, or moved to a strip at the edge of the battlefield? In place keeps positions and
   attachments obvious; a strip frees board space on a Teferi's Protection turn.
7. **Mass cap.** `TapAll` caps how many permanents one effect changes and leaves the rest to the players. For "all
   permanents you control phase out" a partial result is dangerous (half a board left for the wrath). Raise the cap for
   this family, or refuse the whole effect above the cap?
8. **`Phasing` keyword and `PhaseIn` triggers (P6):** in scope at all? No deck card in the audit's top lists needs
   them.
9. **Stock desktop client:** leave it unaware, or add the dim and menu entry there too?

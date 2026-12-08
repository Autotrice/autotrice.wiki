# Design: I-009, targeting things on the stack (`TgtZone$ Stack`)

Written 2026-12-05. Design only: nothing here is claimed or started.

Source read at `commander/commander-rules` 3b5b768f1 with `git show` (the local checkout is on an old branch). Line
numbers are from that commit. `R/` = `libcockatrice_rules/libcockatrice/rules/`, `G/` =
`libcockatrice_network/libcockatrice/network/server/remote/game/`. Anything marked **guess** was not checked in code.

## 1. What this is, and the short answer

Eight deck cards return, exile or bury a spell that is on the stack without countering it. They stay manual today
because `ChangeZone` only reads battlefield and graveyard origins.

The main finding: the server already takes a spell off a stack without resolving it, with undo. The built-in `Counter`
effect does it, to graveyard, exile, hand or library. So I-009 is mostly three things:

1. Lift that removal into one shared primitive that does not say "countered" and does not apply "can't be countered".
2. Teach `ChangeZone` to pick its target on the stack, alone or mixed with the battlefield.
3. One shared answer to "is this stack object a spell, an activated ability or a trigger".

No new protocol message is needed for the first slices. One new log notice is.

## 2. Deck-audit weight

From `deck-audit-cards.tsv` (generated at 9f4e677c3, before #244 merged, so reason names are stale: the audit says
`param:ChangeZone.TgtZone`, head says `targets:ChangeZone.TgtZone`). `deck-audit.md` row 30 gives
`param:ChangeZone.TgtZone` w22 on 12 cards in 14 decks, sole 3 (w4). That row also counts `TgtZone$ Battlefield` and
graveyard cards that #244 has since covered (Aether Channeler, Get Out, Soul-Guide Lantern). The numbers below are my
own regrouping of the TSV against the Forge scripts.

| Group | Cards (decks) | Weight | Notes |
|---|---|--:|---|
| Stack is a target zone | Sink into Stupor (9), Hullbreaker Horror (2), Venser Shaper Savant (1), Unsubstantiate (1), Reprieve (1), Mindbreak Trap (1), Aven Interrupter (1), Commit // Memory (1) | 17 on 8 cards | The I-009 list in Plan.md |
| Of those, every listed reason is in this design | Sink into Stupor, Hullbreaker Horror, Venser, Unsubstantiate, Reprieve | 14 on 5 cards | Become fully automated after S1 + S2 |
| Still partly manual afterwards | Mindbreak Trap (`AlternativeCost` count, `targets:many`), Aven Interrupter (`api:AlterAttribute`, `RaiseCost`), Commit // Memory (`expr:ChangeZone.LibraryPosition`, the Memory half) | 3 on 3 cards | The stack link itself resolves |
| A spell that moves another stack object by `Defined$` | Narset's Reversal (1) | 1 | S3; also needs `api:CopySpellAbility` (#236, merged) |
| A spell that moves itself (`Origin$ Stack`, `Defined$ Parent` or `Self`) | Green Sun's Zenith (2), Beacon of Immortality (2), Mizzix's Mastery (1), Mnemonic Deluge (1) | 6 on 4 cards | Not targeting; related leaf, S5 |
| Countering an ability (`targets:Counter.TargetType.*`) | Stubborn Denial (3), Trickbind (2), Nimble Obstructionist, Siren Stormtamer, Spider-Sense, Tishana's Tidebinder (1 each) | 9 on 6 cards, 0 sole | S4, optional |

All Forge faces: 72 scripts carry `TgtZone$ Stack` (26 `ChangeZone`, 11 `Animate`, 9 `TargetOnly`, 7 `ChangeText`, 6
`Effect`, 3 `Counter`). 248 scripts have an `Origin$` that names Stack; most are a spell moving itself (141 to exile, 36
`Defined$ Parent`). `TargetType$` values: `Spell` 510, `Spell,Activated,Triggered` 15, `Activated,Triggered` 12,
`Activated.YouCtrl,Triggered.YouCtrl` 11, `Activated` 11, then `singleTarget` / `numTargets` forms (21).

Out of scope here (other items in I-009's last sentence): `Play.TgtZone` (Conduit of Worlds, Chandra), `Clone.TgtZone`
(Shifting Woodland), `Effect.TgtZone` (Hidden Retreat), and statics over spells on the stack
(`zone:Continuous.AffectedZone.Stack`, `valid:wasCast`).

## 3. Example scripts (the shapes to cover)

```
Reprieve:        SP$ ChangeZone | ValidTgts$ Card.inZoneStack | TgtZone$ Stack | Origin$ Stack | Destination$ Hand | SubAbility$ DBDraw
Hullbreaker:     DB$ ChangeZone | ValidTgts$ Card.YouDontCtrl | TargetType$ Spell | TgtZone$ Stack | Origin$ Stack | Destination$ Hand   (a Charm mode)
Aven Interrupter:DB$ ChangeZone | TargetType$ Spell | ValidTgts$ Card | TgtZone$ Stack | Origin$ Stack | Destination$ Exile | RememberChanged$ True | SubAbility$ DBPlot
Sink into Stupor:SP$ ChangeZone | ValidTgts$ Permanent.nonLand+OppCtrl,Card.inZoneStack+OppCtrl | TgtZone$ Stack,Battlefield | Origin$ Battlefield,Stack | Destination$ Hand
Venser:          DB$ ChangeZone | ValidTgts$ Permanent,Card.inZoneStack | TgtZone$ Stack,Battlefield | Origin$ Battlefield,Stack | Destination$ Hand
Commit:          SP$ ChangeZone | TgtZone$ Stack,Battlefield | Origin$ Battlefield,Stack | Destination$ Library | ValidTgts$ Permanent.nonLand,Card.inZoneStack | LibraryPosition$ 1
Mindbreak Trap:  SP$ ChangeZone | TargetType$ Spell | ValidTgts$ Card | TgtZone$ Stack | Origin$ Stack | Destination$ Exile | TargetMin$ 0 | TargetMax$ MaxTgts   (MaxTgts = Count$ValidStack Card)
Narset's Reversal: SP$ CopySpellAbility | ValidTgts$ Instant,Sorcery | TargetType$ Spell | SubAbility$ DBReturn ; DBReturn: DB$ ChangeZone | Defined$ Targeted | Origin$ Stack | Destination$ Hand
Green Sun's Zenith: DB$ ChangeZone | Origin$ Stack | Destination$ Library | Shuffle$ True | Defined$ Parent
```

Two ways a script says "a spell, not an ability": `TargetType$ Spell`, or the selector word `inZoneStack` (in Forge a
`Card.` selector matches cards, and an ability on the stack is not a card). Both must give the same answer.

## 4. Current code touchpoints

### How the stack is modelled

- Each player has their own stack zone (`ZoneNames::STACK`). The game-wide order is `Server_Game::stackOrder`, a list of
  `StackRef{playerId, cardId}` (`G/server_game.h:81`, `:132`). `stackCardAdded` / `stackCardRemoved` / `setStackSlot` /
  `globalStackIndexOf` (`G/server_game.h:379-385`, bodies near `G/server_game.cpp:2549-2597`). `stackCardRemoved`
  remembers the last removed slot so a card put straight back returns to its place.
- A spell is its real `Server_Card` on the caster's stack zone. The controller of a stack object is the zone's player.
  `Server_Card` has no owner field (I grepped `server_card.h` for `owner` and found only the trigger-event fields).
- An activated ability or a trigger offer is a token on the stack carrying an `AbilityTokenMark{source, abilityIndex,
  triggerIndex}` (`G/server_abstract_player.h:17`). `Server_Card::isOfferedTrigger()` (`G/server_card.h:508`),
  `isOfferedAbility()` (`:512`), `getOfferedTriggerSource()` (`:537`).
- A copy of a spell is a token on the copier's stack with the original's name and marks
  (`G/effects/copy_spell_handler.cpp`, `CopySpellEffect::execute`).

### Taking a spell off the stack without resolving it (exists, inside Counter)

- Support check: `R/script_support.cpp:511-527` (the `api == "Counter"` block). `TargetType$` must be exactly `Spell`
  (else `targets:Counter.TargetType.<x>`); `Destination$` may be Graveyard, Exile, Hand or Library.
- Legality: `stackTargetLegality` (`G/server_card_effects.cpp:495`, anonymous namespace). Checks the card is on a stack,
  is not the resolving spell, its controller is still in the game, it is not a trigger offer, it matches the selector,
  and `cantBeCountered` (`:473`). Note it rejects `isOfferedTrigger()` but I did not see it reject `isOfferedAbility()`;
  check that in S0 (**guess**: an activated-ability token passes a `Card` selector today).
- Plan: `Step::Counter` built at `G/server_card_effects.cpp:2471`; the comment at `:2487` says Rest in Peace exiles a
  countered spell and commander redirects are offered, so the move goes through `effectsupport::moveVerdict`.
- Execute: `case Step::Counter` at `:3468`. Snapshots the card (`effectsupport::snapshotCard`), records its slot in the
  holder's stack and in the global order, sends `SPELL_COUNTERED`, moves it with `effectsupport::moveCards` to the
  **stack holder's** zone named by `Destination$`.
- Undo: `ResolveUndoStep::CounterSpell` (`G/server_card_effects.h:138`, fields `countered`, `counteredStackIndex`,
  `counteredGlobalIndex`). Check at `G/server_card_effects.cpp:4183`, reverse at `:4248`: finds the card by id (top or
  bottom of the library when it went there), moves it back to its stack slot, `restoreCardState`, `setStackSlot`. A
  token is rebuilt with `recreateToken`.
- Valid-target query: the Counter branch of `CardEffectResolver::validTargets` (`:3837-3862`) lists stack cards with
  `CardRef.zone = "stack"`. So the client can already highlight and arrow a stack card for a counterspell.

### Telling spells from abilities (exists twice, privately)

- `stackKindOf` and `targetTypeAllows` in `G/effects/copy_spell_handler.cpp:44-70` (anonymous namespace). Reads
  `TargetType$` as a comma list of `Spell` / `Activated` / `Triggered`, each optionally `.YouCtrl`.
- `R/copy_spec.cpp:175-183` parses `TargetType$` for the support check (`targettype:<x>` reasons).
- Branch `commander/change-targets` (wave 6s, not merged; `G/effects/change_targets_handler.cpp`, 384 lines) targets a
  spell on a stack too and its header says it repeats the `TargetType$` reading. Third copy if nothing is shared.

### ChangeZone

- Support: `R/effects/zone.cpp`, `checkChangeZone`. The targeted arm (`:279-316`) allows `TgtZone` only when it equals
  `Origin` (`:285-288`, reason `targets:ChangeZone.TgtZone`), allows origins Battlefield and Graveyard, and gives
  `zone:ChangeZone.Origin.<x>` for the rest. `TargetType` is not in the allowed set, so it surfaces as
  `param:ChangeZone.TargetType`.
- Selector: `inZoneStack` is not known to `R/valid_selector.cpp` (no `inZone` match), so it surfaces as
  `valid:inZoneStack`.
- Spec: `R/zone_move_spec.h` already has `Zone::Stack` and a list of origins; `TgtZone` is listed as "checked against
  Origin by the support check" (`R/zone_move_spec.cpp:56`).
- Resolve: `G/effects/zone_handler.cpp`, `ZoneHandler` (`:318`). `targetZones()` returns table and graveyard (`:333`);
  `legalTargets` (`:343`) lists one origin zone; planned effects are `LeaveBattlefieldEffect` (`:113`),
  `LeaveGraveyardEffect` (`:163`), `LeaveHandEffect` (`:214`), `LeaveRememberedEffect` (`:265`). `multipleTargets()`
  is true.
- Generic target check and query: `EffectHandler::targetZonesFor` (`G/effect_handler.h`) and the `otherZones` loops in
  `CardEffectResolver::validTargets` (`G/server_card_effects.cpp:3813-3905`).
- A spell that exiles itself: `ScriptAbility::isSpellSelfExile` (`R/card_script.cpp:96`), read at
  `G/server_card_effects.cpp:2206`. Where the resolved spell goes: `ResolveRecord::spellZone` / `spellMovedCardId`, and
  the flashback and buyback branches at `:3134-3165`.

### TargetOnly

- `R/effects/target_only.cpp:26-32` allows `TgtZone$ Graveyard` only (`targets:TargetOnly.TgtZone` otherwise).

## 5. Proposed data model

### 5.1 One shared file for stack objects (new `G/stack_objects.{h,cpp}`)

```cpp
namespace stackobjects {
enum class Kind { Spell, SpellCopy, Activated, Triggered };
Kind kindOf(const Server_Card *card);                       // from isOfferedTrigger / isOfferedAbility / token
// `TargetType$` as written; empty means "a card selector decides" (see wantsSpellOnly below).
bool targetTypeAllows(const QString &targetType, const Server_Card *card,
                      const Server_Player *controller, const Server_Player *caster);
// Is this card on a live player's stack, not the resolving object, matching the selector? No counter-immunity test.
Legality targetLegality(..., const Server_Card *card, const Server_Card *source, Server_Player *&controller, QString &reason);
// Why the card can't be countered, or empty. Only Counter calls this.
QString cantBeCounteredReason(const rules::CardScriptLibrary &, const Server_Card *);

struct Removal { Server_Player *holder; Server_Card *card; QString destination; int libraryPosition; bool countered; };
// Takes the object off its stack through the ordinary move primitive and appends the undo step.
void remove(Server_Game *, const Removal &, GameEventStorage &, QList<ResolveUndoStep> &undoSteps, QList<Event_GameLogNotice> &notices);
QString checkUndoRemoval(Server_Game *, const ResolveUndoStep &);
void undoRemoval(Server_Game *, const ResolveUndoStep &, GameEventStorage &);
}
```

- `SpellCopy` is a token that is neither kind of ability. It matters only for the destination: a copy that leaves the
  stack ceases to exist. Tokens are already destroyed on a zone change, so `remove` needs no special move; undo
  rebuilds it with `recreateToken` as the Counter undo does today.
- The undo step stays `ResolveUndoStep::CounterSpell` with its three fields. Renaming the enum is optional; adding a
  `bool countered` (or reading it from `data`) lets the undo log line say the right verb.
- Rules-side twin: move the `TargetType$` parse out of `R/copy_spec.cpp` into a tiny `R/stack_target_type.{h,cpp}`
  (`struct StackTargetType { bool spell, activated, triggered; controller qualifier; QStringList unsupported; }`), used
  by Counter, CopySpellAbility, ChangeTargets and ChangeZone support checks. `singleTarget` / `numTargets` /
  `Spell.Instant` forms stay refused with their own reason.

### 5.2 Countered versus removed

Two things differ, and both must be explicit in the primitive's caller, not inferred from the API name deep inside:

| | Counter | ChangeZone from the stack |
|---|---|---|
| "Can't be countered" (`K:CantBeCountered`, `R:Event$ Counter`) | target stays legal, effect does nothing to it (today: listed as illegal) | does not apply; the spell moves |
| Log notice | `SPELL_COUNTERED` | new `SPELL_LEFT_STACK` (zone_name says where it went) |
| Watchers for "countered" events | none automated today (**guess**: I found no Countered trigger mode in `R/triggers/`) | never |
| Destination | script's `Destination$`, default graveyard | script's `Destination$` |

Returning Hullbreaker Horror's own target or an Abrupt Decay to hand is legal; countering them is not. A regression
test must pin that.

### 5.3 Selectors and zones for one link

For a targeted `ChangeZone` the handler computes, per link:

- **Target zones** = `TgtZone$` when present, else `Origin$`. Each of the two lists must be a subset of
  {Battlefield, Graveyard, Stack} for the first slices and they must name the same set; anything else keeps
  `targets:ChangeZone.TgtZone`.
- **Per-alternative routing** when both Stack and Battlefield are named. `ValidTgts$` is a comma list of alternatives.
  An alternative containing the word `inZoneStack` is tested against stack objects only, with the word removed before
  the selector is matched. The other alternatives are tested against battlefield permanents only. This is what
  `Permanent.nonLand+OppCtrl,Card.inZoneStack+OppCtrl` means. `inZoneStack` becomes a known qualifier in
  `R/valid_selector` that the matcher reads from `CardFacts` (new `CardFacts::zone` or `onStack` flag, **guess** on the
  exact field: check what `CardFacts` already carries for zone before adding).
- **Spell only.** A stack object is a candidate when `TargetType$` allows its kind, or, with no `TargetType$`, when it
  is a `Spell` or `SpellCopy`. Ability tokens never match a `Card.` selector.
- **Controller words** (`YouCtrl`, `OppCtrl`, `YouDontCtrl`) read the stack zone's player, as `stackTargetLegality`
  does now (`factsOf(..., controller == caster, ...)`).
- **The resolving object itself** is never a candidate.
- **Face-down spells** (morph): `factsOf` knows nothing. Listed as unknown, resolve by hand. Same as Counter.
- **Recheck on resolve.** The target must still be on a stack and still match; otherwise the link does nothing and the
  rest of the chain goes on (Reprieve still draws: the spell has one target, so by 608.2b it would not resolve at all.
  Follow what the resolver already does for a single illegal target, do not special-case it here).

### 5.4 Where the card goes

- Hand, graveyard, exile, library top, library bottom, library position N (Commit's `LibraryPosition$ 1`; a plain
  integer needs no expression work, but the audit lists `expr:ChangeZone.LibraryPosition` on it, so check why the
  check calls an integer an expression before promising Commit).
- Destination zone belongs to the stack holder (today's Counter behaviour). That is the owner in almost every game. A
  spell cast from another player's library or graveyard is the exception, and the server cannot tell: see risk 1.
- The move runs through `moveVerdict`, so graveyard redirects and the commander-zone offer keep working. Hand and
  library destinations are also commander redirect cases (903.9b); confirm `moveVerdict` offers them from the stack
  (**guess**: it was written for graveyard and exile).
- `RememberChanged$ True` (Aven Interrupter) puts the moved card in `RememberedCards` like the other ChangeZone arms.

### 5.5 What else on the stack points at the removed object

- **Its own arrows** are deleted when it moves (the `EffectPlanContext::arrows` comment says so). I did not see the
  CounterSpell undo draw them back. If that is right, undoing a counter or a bounce restores the spell with no targets
  and the caster must redraw. S0 should snapshot the removed object's arrows (start card, target, colour, drawer) and
  redraw them on undo; `change_targets_handler.cpp` has a `TargetRef` to-and-from-map for exactly this.
- **Arrows pointing at it** (another counterspell, a copy effect, ChangeTargets) also die with the move. Those spells
  then resolve with no legal target, which is correct. Undo should restore these too, or the second counterspell on
  the stack silently loses its target after an undo.
- **Trigger offers about it** (`Server_Card::getOfferedEventSpell`, set at `G/server_trigger_offers.cpp:569`): the
  pointer stays valid because a card keeps its object across zones, but the spell is gone. The CopySpell handler must
  refuse `Defined$ TriggeredSpellAbility` when the spell is no longer on a stack (**guess** that it does; add a test).
- **Paid state** on the spell: X (`getXPaid`), kicker (`getTimesKicked`), flashback or other alt-cast marks, active
  face (split, adventure, MDFC). `ResolveSnapshotCard` carries `activeFace`, trigger marks and `copyOf`; I did not see
  X or kicker in it. Undo must put those back or a restored X spell resolves for 0. Add the fields in S0.
- **A flashback spell** that is bounced goes to exile instead of the hand (702.34a). The resolver's flashback branch
  (`:3145`) covers the resolved spell only. `stackobjects::remove` needs the same test, or the first slice refuses a
  target that was cast with an alt-cast mark and says "resolve by hand".
- **Mana spent** on the removed spell is not refunded, and its cast triggers stay. Nothing to do.

### 5.6 Automation off, manual play

- Every path above starts from a resolve of an automated link. With `automateCardEffects` off there is no resolve, so
  nothing new runs.
- Dragging a spell from the stack to hand, exile or library by hand already works and is untouched: `stackCardRemoved`
  runs from the ordinary move.
- A refused link (unknown selector, face-down target, departed player) leaves the game as it was with the usual
  "resolve it by hand" reason.

## 6. Interaction with existing counter, copy and change-targets code

| Code | Today | After |
|---|---|---|
| Built-in Counter (`G/server_card_effects.cpp`) | owns legality, removal and undo privately | unchanged in S0-S3. Its private copies are replaced by `stackobjects::` when RESOLVER-SPLIT moves the Counter arm out, or in S4 |
| `copy_spell_handler.cpp` `stackKindOf` / `targetTypeAllows` | private | call `stackobjects::` (S0, a few lines) |
| `change_targets_handler.cpp` (unmerged) | own copy | after it merges, a follow-up swaps it to `stackobjects::`; do not block it |
| `R/copy_spec.cpp` `TargetType$` parse | private | `R/stack_target_type` (S0) |
| Narset's Reversal chain | copy resolves, bounce link refused | S3: `Defined$ Targeted` with `Origin$ Stack` reads the parent's stack target. The copy is made first, from the original still on the stack, then the original leaves. Undo order (reverse) puts the original back before removing the copy, which is fine because the copy does not depend on it |
| Counter + ChangeZone on the same spell in one stack | n/a | second effect to resolve finds the target gone and does nothing |

## 7. Undo

- One resolve, one `ResolveRecord`, as now. Each removed object adds one step (the existing CounterSpell shape plus
  arrows and paid state from 5.5).
- `checkUndo` refuses when the holder has left, when the card is no longer where it was sent (hand card played or
  discarded, library shuffled or drawn from), or when the destination was the library and it has been shuffled since
  (today's check trusts "top or bottom is still that card": keep that test, add position N for Commit, and refuse on a
  shuffle between).
- A card sent to a hidden zone and brought back: undo by the top/bottom index is only safe if nothing touched the
  library. The existing Counter-to-library undo has the same limit; keep its rule.
- Token objects (copies, ability tokens) are rebuilt, so their card id changes. Anything that stored the old id
  (`stackOrder` is fixed by `setStackSlot`; arrows by the redraw) must be re-pointed. `ResolveRecord::offeredTokens`
  is by id too: check whether an earlier record can still hold the old id (**guess**: it can, and its undo then skips
  the offer; acceptable, note it in the test).
- Mindbreak Trap removes several spells in one resolve: steps are undone in reverse order so stack slots line up.

## 8. What the client must show

Server protocol is enough for S1-S3 except one notice. The webatrice checkout I could reach is on an old ref, so I
could not name client files; the items are stated as behaviour.

1. **Targets on the stack.** `Response_ValidTargets.CardRef.zone = "stack"` is already sent for counterspells. The
   client must honour it for any spell, and must cope with one response that mixes stack refs and battlefield refs
   (Sink into Stupor). **Guess**: it keys highlights by player + zone + card id already; verify with one e2e.
2. **Ability tokens are not targets** for these cards. Nothing to draw; the server leaves them out of the response.
3. **Log line.** New notice `SPELL_LEFT_STACK` (claim the number in `proto-numbers.md`; 65 looks free but the registry
   decides): "<caster>'s <spell> returns <target> to <owner>'s hand / exiles <target> / puts <target> into <owner>'s
   library". It must not say "countered".
4. **Undo summary** (`Event_GameStateChanged.undo_summary`) uses the same verb.
5. **Stack order** updates through `Event_StackChanged` as for any removal. Nothing new.
6. **Countered abilities (S4 only):** `Event_DestroyCard` with `ability_token` (OFFER-TARGET, message-local field 3)
   already exists; the log line should say "<ability> is countered", not "token destroyed".

## 9. Slices

Order: S0 first. S1 then S2 then S3 in one lane (same two files). S4 and S5 are independent of S1-S3 once S0 is in.
None of S0-S3 touches `G/server_card_effects.cpp`, so they do not need the resolver slot.

| # | Slice | Size (guess) | Files | Collides with |
|--:|---|---|---|---|
| S0 | STACK-OBJ: `stackobjects::` (kind, target type, legality, remove, undo with arrows and paid state), `R/stack_target_type`; copy-spell switched to it; Counter left alone. No behaviour change | S-M | new `G/stack_objects.{h,cpp}`, new `R/stack_target_type.{h,cpp}`, `R/copy_spec.cpp` (parse only), `G/effects/copy_spell_handler.cpp` (two helpers), `G/server_card_effects.h` and `G/effect_support.cpp` (snapshot fields for X and kicker: additive), both CMakeLists, new `tests/movecard_tests/stack_objects_test.cpp` | CHANGE-TARGETS only by duplication, not by file. `server_card_effects.h` is additive |
| S1 | TGT-STACK-SPELL: `ChangeZone` with `TgtZone$ Stack` / `Origin$ Stack`, one target, `TargetType$ Spell`, `inZoneStack`, destinations hand / exile / graveyard / library top, bottom, N; `RememberChanged`; notice `SPELL_LEFT_STACK` | M | `R/effects/zone.cpp`, `R/valid_selector.{h,cpp}`, `R/zone_move_spec.cpp`, `G/effects/zone_handler.cpp` (new `LeaveStackEffect`, `targetZonesFor`, `legalTargets`), `event_game_log_notice.proto`, `proto-numbers.md`, new `tests/movecard_tests/tgtzone_stack_test.cpp`, coverage regen | BLINK (same `zone.cpp` / `zone_handler.cpp`): run one before the other. SEL-OTHER if it is still open in `valid_selector` |
| S2 | TGT-STACK-MIXED: `TgtZone$ Stack,Battlefield` with `Origin$ Battlefield,Stack`, per-alternative routing | S-M | same two zone files, `G/server_card_effects.cpp` only if the generic `otherZones` loop needs the per-alternative rule (aim to keep it inside `ZoneHandler::legalTargets` so it does not) | S1's lane |
| S3 | TGT-STACK-MANY: several targets (`TargetMin$ 0`, `TargetMax$` from `Count$ValidStack Card`), and `Defined$ Targeted` / `ParentTarget` with `Origin$ Stack` | S-M | zone files, `R/count_expr.cpp` (`ValidStack`), `G/defined_resolver.cpp` if parent targets on the stack are not carried | TRIG-CTX-b (`count_expr`, `defined_resolver`): small, order by whoever lands first |
| S4 | ABILITY-COUNTER (optional, w9, 0 sole): `Counter` with `TargetType$` naming Activated / Triggered; Counter moved onto `stackobjects::` | M | `R/script_support.cpp` (Counter block), `G/server_card_effects.cpp` (Counter arm) | Needs the resolver slot, or do it as part of RESOLVER-SPLIT's Counter arm |
| S5 | SPELL-SELF-DEST: a resolving spell that sends itself to library (with `Shuffle$`), hand or exile by `Defined$ Parent` / `Self` (Green Sun's Zenith w2, Beacon of Immortality w2) | S | `R/card_script.cpp` (`isSpellSelfExile` widened), `G/server_card_effects.cpp:2206` and the spell-placement block near `:3134` | Resolver slot. `param:ChangeZone.Shuffle` is a separate reason these cards also carry |
| S6 | Client check: mixed-zone highlight, log and undo text, one e2e (cast Reprieve at a spell, undo it) | S | webatrice repo | none on the server |

TargetOnly, Animate, Effect and ChangeText with `TgtZone$ Stack` reuse `stackobjects::targetLegality` later; they are
not in these slices.

## 10. Test plan

Per slice, its own targets only (no full ctest), plus the coverage report diff.

- **S0** `stack_objects_test`: `kindOf` for a spell, a copy, an activated-ability token, a trigger offer;
  `targetTypeAllows` for each written form in section 2's list; remove + undo keeps the per-player slot and the global
  slot with three objects from two players; arrows from and to the removed object are back after undo; X and kicker
  survive; removed copy token is rebuilt; `copy_spell_test` passes untouched.
- **S1** `tgtzone_stack_test`: Reprieve shape (spell to hand, then the Draw link runs); exile; library top, bottom and
  position 1; target is a trigger offer or ability token: not listed, refused if arrowed; target is the resolving
  spell: refused; target has `K:CantBeCountered`: **moves** (and the same spell under a Counter is still refused);
  target left the stack before resolve: link does nothing; face-down target: unknown, by hand; commander spell to hand:
  redirect offer appears; target cast with flashback: exile or refusal, as decided; undo after each; undo refused once
  the returned card was recast; automation off: `ChangeZone` link resolves nothing (the existing off-switch test
  pattern); valid-target query lists stack refs with `zone = "stack"`.
- **S2**: Sink into Stupor shape lists an opponent's spell and an opponent's nonland permanent, not their land, not my
  spell, not an opponent's ability token; Venser shape lists my own spells too; each target kind resolves and undoes.
- **S3**: Mindbreak Trap shape with zero, one and three targets, undo restores all three in order; Narset's Reversal
  chain: copy exists, original in hand, undo removes the copy and restores the original with its arrows.
- **S4**: counter a trigger offer and an activated-ability token; `YouDontCtrl` variant; undo rebuilds the token with
  its mark and event fields.
- **Scenario runner** (VERIFY-S1, when it exists): one scripted game per shape with the real card scripts.
- **Manual check**: with automation on, drag a spell from the stack to hand by hand; nothing prompts, stack order
  updates.

## 11. Risks

1. **Owner versus controller.** The card goes to the stack holder's zone. A spell cast from another player's zone goes
   to the wrong hand. The server has no owner on `Server_Card`. Mitigation: none cheap; say so in the notice text only
   if the server can tell (it can't today). Rare in these decks (**guess**).
2. **Undo fidelity** for arrows, X, kicker, alt-cast marks (5.5). If S0 skips this, every undo of a bounce leaves a
   subtly wrong spell on the stack. This is the main reason S0 exists.
3. **"Can't be countered" leaking** into the ChangeZone path through shared code. Pinned by a test in S1.
4. **Library undo** after a shuffle. Existing limit of Counter-to-library; S1 adds position N and must not weaken it.
5. **Duplication window.** Until RESOLVER-SPLIT or S4, Counter keeps its private copies. Two implementations of
   "remove from stack" can drift. Keep S0's tests running against both (call Counter and ChangeZone on the same setup).
6. **Mixed-zone routing** changes how a comma list of alternatives is read for one handler. Keep it inside
   `ZoneHandler` and keyed on the `inZoneStack` word so no other family's targets change.
7. **Split, adventure and MDFC spells** returning to hand must show their front face again. `moveCard` may already
   reset the active face on a zone change (**guess**); test it.
8. **BLINK ordering.** Same two zone files. Whichever goes second rebases.

## 12. Open questions for Dan

1. **Flashback or other "exile instead" spells that get bounced:** implement the exile redirect in S0 (correct, a bit
   more work), or refuse those targets with "resolve by hand" at first?
2. **Wrong-owner case (risk 1):** accept "goes to the caster's zone" with no warning, or add an owner field to
   `Server_Card` as its own slice? An owner field would also help BLINK ("returns under its owner's control") and
   theft effects.
3. **Counter and uncounterable spells.** Today an uncounterable spell is not a legal counter target. By the rules it
   is a legal target and the counter just fails. Change that in S4, or leave it (it protects players from wasting a
   counterspell)?
4. **S4 at all?** Countering abilities is w9 with no sole card. Do it inside RESOLVER-SPLIT's Counter arm, or drop it
   from this plan?
5. **S5 in this item or its own?** It needs the resolver slot and shares only the word "Stack" with I-009.
6. **Notice wording** for hidden destinations: "puts <spell> second from the top of <player>'s library" names a card
   everyone already saw on the stack, so I assume naming it is fine. Confirm.
7. **S0 without touching Counter:** I chose duplication over waiting for the resolver slot so the work can run in
   parallel. If you would rather have one implementation from day one, S0 moves into the resolver slot and grows to M.

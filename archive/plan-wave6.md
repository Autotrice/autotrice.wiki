# Wave 6: activation, remaining triggers, effects with duration, control flow, alternative casts, priority

Written 2026-12-05 (fable planner). The parser halves FLOW-S0a (flow-spec), XFORM-S1a (setstate-spec), COPY-S1a
(copy-spec), CTRL-S1a (control-spec), TRIG-S4a (#60), TRIG-S5a, ALT-S1a and ANIM-S1a are already claimed and
running; they are dependencies here, not slices. Follows plan-wave5.md; same shorthand (`R/`, `G/`, `T/`, `M/`, `W/`, HOT1,
HOT2), same size letters, same "sole" numbers (docs/forge-coverage.md, 2026-12-04, stale upper bounds).
Regenerate forge-coverage after wave 5 and re-rank before starting: wave 5 changes most of these numbers.

Every effect family here is a handler pair (`R/effects/<family>.cpp`, `G/effects/<family>_handler.cpp`, own
test in `M/`, the six one-line list appends described in plan-wave5.md section 0). Unless a slice says
otherwise its checklist answers are the handler defaults:

> **H defaults.** (1) Manual play is unchanged; the effect runs only on Resolve. (2) No new advisory checks; a
> case the handler cannot compute is the existing resolve refusal or a partial resolve. (3) Planned from the
> live board at resolve; nothing cached. (5) One `ResolveUndoStep::Handler` record, undone as a unit, refused
> when a card it moved or changed has moved on. (7) As listed under "Proto".

Each slice below then gives (4) what stays manual and (6) hidden information and bounds, plus any answer that
differs from the defaults.

## Files that force serial order

| File / function | Lane (in order) |
|---|---|
| `game_commands.proto`, `G/server_abstract_participant.*`, `G/server_player.cpp` (new commands) | MANA-S3b (running) -> ACT-S2 -> STACK-S2 |
| `G/server_trigger_offers.cpp`, the mode gates in `R/trigger_spec.cpp`, HOT2 `checkTrigger` | TRIG-S3b (running) -> TRIG-SEAM -> then one file per mode |
| `G/server_combat.cpp` | (wave 5: KW-S2b, CR-S2b) -> TRIG-S5b -> TRIG-S7b -> TRIG-S8 |
| `G/server_game.cpp` `setActivePlayer` / `setActivePhase` | TRIG-S3b (running) -> TURN-SEAM -> STACK-S2 |
| `G/server_pt_statics.cpp`, `G/server_keyword_statics.cpp`, `G/server_combat_restrictions.cpp` (extra static sources) | (wave 5: KW-S3b) -> FX-S1 -> ANIM-S1b |
| `G/server_rules_support.cpp` `factsOf` / `faceOf` | ANIM-S1b -> COPY-S1b -> MANA-S7 |
| `G/effect_handler.h` `EffectPlanContext` | (wave 5 lane) -> FLOW-R1 |
| `G/server_mana.cpp` | CM-S2 (wave 5) -> ACT-S2 cost hook -> ALT-S1b -> MANA-S7 |
| `G/effects/saga_*`, `G/server_saga.*` | SAGA-S2 -> SAGA-S3 |

## 1. Batch A: enablers and the largest wins (start as their own dependencies merge; parallel)

### A1. ACT-S2: `Command_ActivateAbility` (M; unlocks every supported `A:` chain: Pump 840, Mana 538, Token 142, PutCounter 141 sole are counted today but cannot be run)
- Goal: activating ability N of a permanent puts an ability token on the stack that resolves through the
  existing resolver (plan-stack-effects-and-abilities.md B). Cost payment is offered through PayCost, never
  required.
- Files: new `command_activate_ability.proto`, `game_commands.proto`, `G/server_abstract_participant.*`,
  `G/server_player.cpp`, new `G/server_abilities.{h,cpp}`, `event_game_log_notice.proto`, `M/activate_ability_test.cpp`.
- Waits on: MANA-S3b. Does not wait on wave 5; it can start the day MANA-S3b merges.
- Proto: one GameCommand (1340 reserved), one NoticeType (40 reserved).
- (1) tapping and moving by hand unchanged. (2) refusal only for an ability index that does not exist or an
  unsupported chain; costs are advisory. (4) abilities with unsupported chains or costs: existing reasons;
  mana abilities keep going through TapForMana. (5) declining is moving the token off the stack; resolve undo as
  spells. (6) no hidden zones; one token per command.

### A2. TRIG-SEAM: one file per trigger mode (S, enabler)
- Goal: mode table for `checkTrigger`, the `TriggerSpec` gates and `offerTriggers` matching, so each later mode
  adds `R/triggers/<mode>.cpp` and at most one event-emit call. Behaviour-neutral.
- Files: `G/server_trigger_offers.cpp`, `R/trigger_spec.{h,cpp}`, HOT2 `checkTrigger`, `T/trigger_spec_test.cpp`.
- Waits on: TRIG-S3b, TRIG-S4a (#60), TRIG-S5a (all edit `trigger_spec.*`). Proto: none.
- (1)-(7): no behaviour change; existing trigger tests pass untouched.

### A3. TRIG-S5b: Attacks triggers (M; 876 sole)
- Goal: offer `Mode$ Attacks` triggers (self and watchers) when attackers are confirmed.
- Files: `R/triggers/attacks.cpp`, one emit call in `G/server_combat.cpp` `confirmCombat`, `M/trigger_attacks_test.cpp`.
- Waits on: TRIG-SEAM, CR-S2b (combat file). Proto: none (notice 14 exists).
- Not H. (1) declaring by hand unchanged; attacks marked only by tapping are not seen and offer nothing.
  (2) offers, never auto-run. (3) from `CombatState` at confirm. (4) `Alone$`, `Attacked$` filters the spec
  cannot express: `trigger-param:Attacks.<Key>`. (5) unconfirming removes the offers it made. (6) the offer caps
  apply. (7) none.

### A4. TRIG-S4b: SpellCast triggers (M; 822 sole)
- Goal: offer `Mode$ SpellCast` triggers when a card is put on the stack from hand or command zone.
- Files: `R/triggers/spell_cast.cpp`, `R/valid_selector.*` (colour terms, `CardFacts.colors`),
  `G/server_rules_support.cpp` (`factsOf` colours), one emit call where stack entry is already noted for
  `stack_order`, test.
- Waits on: TRIG-SEAM. Proto: none.
- Not H. (1) unchanged. (2) offers only. (3) the move event. (4) face-down casts, copies, `ValidSA$` filters:
  reason kept. (5) decline by moving the token. (6) caps apply; a face-down cast offers nothing that names it.
  (7) none.

### A5. SEARCH-S3: private library search (L; 904 files; DH: fetchlands' effect, ramp spells)
- Goal: `ChangeZone` with `Origin$ Library` and `ChangeType$`: the searcher picks privately, may fail to find,
  the result is revealed where the card says, the library is shuffled.
- Files: `R/effects/library_search.cpp`, `G/effects/library_search_handler.cpp`, test, notice enum.
- Waits on: PROMPT-S3 (wave 5 B1). Proto: one NoticeType (42 reserved); prompt kind reused.
- (4) searches of another player's library, `ChangeNum` by expression before AMT-S1. (5) undo is refused after
  the shuffle; the pre-shuffle order is not kept (it would be hidden state). (6) library contents go only to
  the searcher through the prompt; candidates capped by page; others see "searched" and the revealed card.

### A6. TURN-SEAM: end-of-turn and phase hook list (S, enabler)
- Goal: `G/server_turn_hooks.{h,cpp}`: subsystems register "turn ended" / "phase began" callbacks, so FX,
  CTRL, FLOW-S1, Regenerate and priority do not each edit `setActivePlayer`. EOT buffs move onto it unchanged.
- Files: `G/server_game.cpp` (two call sites), the new files, `M/card_eot_buffs_test.cpp` passes untouched.
- Waits on: TRIG-S3b. Proto: none. (1)-(7): behaviour-neutral.

### A7. TRIG-S7a: parse DamageDone / DamageDoneOnce (S, parser only; 622 sole behind it)
- Files: `R/triggers/damage_done.cpp`, `T/` test. Waits on: TRIG-SEAM. Proto: none. Stays gated like TRIG-S3a.

## 2. Batch B: after ACT-S2, TURN-SEAM, TRIG-SEAM and wave 5's KW lane (parallel, 10 slices)

### B1. TRIG-S7b: DamageDone offers (M; 524 + 98 sole; DH: Eivor)
- Files: emit calls in `G/server_combat.cpp` (combat damage) and from the resolver's Damage step through
  `effect_support`, test. Waits on: TRIG-S7a, TRIG-S5b (combat file), Combat S4. Proto: none.
- Not H: offers only; (4) `CombatDamage$`/`ValidTarget$` shapes not parsed stay manual; damage typed in by hand
  as a life change offers nothing; (5) combat-damage undo removes its offers; (6) caps apply.

### B2. FX-S1: `Effect` with static abilities until end of turn (M; share of 308 sole)
- Goal: a resolved `Effect` is a temporary static source held as ids in a game list, read by the P/T, keyword
  and combat-restriction computes, cleared by a turn hook.
- Files: handler pair `effect_static`, `G/server_game.h` (list), the three compute files, test.
- Waits on: KW-S3b, CR-S2b, TURN-SEAM. Proto: one Event_GameStateChanged / ServerInfo_Game field, one NoticeType.
- (3) the list stores ids and the SVar name only, pruned on leave/concede and at end of turn. (4) `Effect` with
  `Triggers$`, `ReplacementEffects$`, `Duration$` other than end of turn. (6) bounded by resolves.

### B3. ANIM-S1b: Animate until end of turn (M; 145 sole)
- Files: handler pair `animate`, `EndOfTurnBuff` extended with types and set-P/T (`G/server_game.h`),
  `G/server_rules_support.cpp` `factsOf`, `G/server_pt_statics.cpp`, `serverinfo_card.proto`.
- Waits on: ANIM-S1a, FX-S1 (compute files). Proto: one ServerInfo_Card field (or an extension of `eot_buffs`).
- (4) permanent durations, `AnimateAll`, added abilities/triggers: reasons kept. (6) no.

### B4. MASS-S5: Regenerate shield (S; 140 sole)
- Files: handler pair `regenerate`; shield as an EOT buff kind; consumed in the lethal-destroy path through
  `effect_support`. Waits on: ACT-S2, TURN-SEAM. Proto: one NoticeType.
- (4) "can't be regenerated" already ignored where regeneration is unmodelled: now honoured. (5) undo removes
  the shield; refused once consumed.

### B5. SAGA-S2: Saga chapters as offers (M; DH: 17 Sagas, Esper Terra)
- Goal: when a lore counter is added (by anyone, by hand or by effect) and reaches chapter N, offer that
  chapter as a stack token; lore counter on entry and after draw as offers; final-chapter sacrifice as an
  advisory SBA notice.
- Files: new `G/server_saga.{h,cpp}`, hook where card counters change, `R/triggers/chapter.cpp`, test.
- Waits on: SAGA-S1, TRIG-SEAM, SBA-S4b. Proto: one NoticeType.
- Not H. (1) counters stay hand-editable. (2) offers and notices only. (3) from the lore counter and the script.
  (4) chapters whose effect chain is unsupported are offered as tokens that resolve manually (partial resolve
  rules). (5) decline by moving the token. (6) caps apply.

### B6. FLOW-R1: remembered cards across links (M, enabler; DH: Terra, Eivor; not the FLOW-S0a parser)
- Goal: cross-link "remembered" set in `EffectPlanContext` (`RememberMilled`, `RememberChanged`,
  `Defined$ Remembered`), valid within one resolve only.
- Files: `G/effect_handler.h`, HOT1 context setup, the Mill and zone handlers, HOT2 `supportedDefinedPlayers`
  equivalent for cards. Waits on: wave 5 HOT1 lane finished, FLOW-S0a (reads its spec). Proto: none.
- (3) never stored past the resolve. (4) remembered across resolves (imprint, "exiled with") stays manual.

### B7. FLOW-S2: RepeatEach and Repeat (M; 69 sole)
- Files: handler pair `repeat`, reading FLOW-S0a's spec. Waits on: FLOW-S0a, AMT-S3, FLOW-R1. Proto: none.
- (4) repeats that need a choice per iteration. (6) capped at 25 iterations with the flood notice.

### B8. COPY-S1b: CopyPermanent and Clone, server half (M; 58 sole)
- Files: handler pair `copy_permanent`, `G/server_rules_support.cpp` `faceOf` (copy-of name), card field.
- Waits on: COPY-S1a (copy-spec), ANIM-S1b (`server_rules_support.cpp`). Proto: one ServerInfo_Card field.
- (4) copies with exceptions ("except it's ..."), copies of face-down or already-copied cards: principle 4 keeps
  them manual. (6) token cap applies.

### B9. CTRL-S1b: GainControl, server half (M; 49 sole)
- Files: handler pair `gain_control`; until-EOT returns registered on a turn hook.
- Waits on: CTRL-S1a (control-spec), TURN-SEAM. Proto: one NoticeType.
- (3) the return list stores ids, pruned when the card leaves. (5) undo moves it back; refused if it left.

### B10. TRIG-S9: event trigger modes (M, may split per mode; ~396 sole: Drawn 76, Taps 72, BecomesTarget 68, ChangesZoneAll 57, LifeGained 48, Discarded 42, Sacrificed 33; DH: Narci, Smothering Tithe)
- Files: one `R/triggers/<mode>.cpp` each, emit calls where the server already sees the event (draw, attribute
  change, life counter, zone move). Waits on: TRIG-SEAM. Proto: none.
- Not H: offers only; (4) a hand-made zone move cannot tell discard or sacrifice from any other move, so those
  two offer only for automated discards and sacrifices; (6) Drawn offers name no card; caps apply.

## 3. Batch C: follow-ons (parallel within the lanes above, 12 slices)

| Slice | Goal | Size | Sole / files | Waits on | Files beyond its handler pair | Proto |
|---|---|---|---|---|---|---|
| TRIG-S8 | AttackersDeclared, AttackerBlocked, AttackerBlockedByCreature, AttackerUnblocked | M | 303 | TRIG-S7b | `R/triggers/*`, emit calls in `G/server_combat.cpp` | none |
| ATT-S3 | Equip and `AB$ Attach` | M | 1,923 files shared with ATT-S2 | ACT-S2, ATT-S2 | `G/effects/attach_handler.cpp` | none |
| ALT-S1b | Cycling / TypeCycling | M | 407 files | ALT-S1a, ACT-S2, SEARCH-S3 (TypeCycling) | `G/server_abilities.cpp` (activate from hand), `G/server_mana.cpp` | message-local field on ActivateAbility, one NoticeType |
| ALT-S2 | Flashback / Unearth / Escape | M | 309 files | ALT-S1b, REPL-S2b | cast-from-graveyard flag on the stack card; exile on leaving the stack via the layer | one NoticeType |
| ALT-S3 | Kicker / Multikicker / Buyback | M | 299 files | ALT-S1b, PROMPT-S4 | kicked flag read by `amountOf` and conditions | prompt-kind value |
| PROMPT-S4 | ChooseType / ChooseColor | S | 314 files | PROMPT-S3 | handler pair `choose`; chosen value on the card as an annotation-backed field | one ServerInfo_Card field |
| REPL-S4 | damage prevention (PreventDamage, `replacement:DamageDone` shields) | M | 189 | REPL-S2b, TURN-SEAM | `G/effect_support.cpp` layer, Damage step | one NoticeType |
| FX-S2 | `Effect` with replacement effects (fogs) | M | share of 308 | FX-S1, REPL-S4 | `effect_static` handler | none |
| FX-S3 | `Effect` with triggers, emblems | M | share of 308 | FX-S1, TRIG-SEAM | `effect_static` handler | none |
| FLOW-S1 | DelayedTrigger / ImmediateTrigger | M | 28 | FLOW-S0a, TURN-SEAM, TRIG-SEAM | pending-trigger id list on the game | one NoticeType |
| FLOW-S3 | Branch, GenericChoice, FlipCoin, RollDice | M | 27 + | FLOW-S0a, PROMPT-S3 | handler pair `choice` | prompt-kind value, one NoticeType |
| COPY-S2 | CopySpellAbility | M | 39 | COPY-S1a, COPY-S1b, AMT-S2 | handler pair `copy_spell` | one NoticeType |

Checklist for the table rows: H defaults, with (4) each handler lists its unsupported parameters as
`param:<api>.<key>`; (6) coin and dice results are public notices; copies and repeats are capped (25 per
resolve); nothing reads a hidden zone except TypeCycling, which goes through SEARCH-S3's private pick.
ALT rows differ on (1) and (2): casting by dragging still works and the alternative cost is offered through
PayCost, never demanded.

## 4. Batch D: smaller or later (parallel, 9 slices)

| Slice | Goal | Size | Sole / files | Waits on | Proto |
|---|---|---|---|---|---|
| TRIG-S6 | `Defined$ Triggered*` players and resolver-caused events | M | part of every trigger count | TRIG-S9, AMT-S3 | none |
| SAGA-S3 | final-chapter event, read ahead (DH: Tom Bombadil's cascade trigger, Narci, Historian's Boon, Barbara Wright) | S | - | SAGA-S2 | none |
| DIG-S2 | DigUntil and Dig with `ChangeValid$` (DH: Tom Bombadil) | M | 12 + | PROMPT-S3, FLOW-R1 | none |
| CNT-S5 | MoveCounter, RemoveCounter with a counter-kind pick (DH: counter cards) | M | - | ACT-S2, PROMPT-S3 | prompt-kind value |
| MASS-S3 | Proliferate | S | 11 + | PROMPT-S3 | none |
| PROMPT-S5 | divided damage | M | 133 files | AMT-S2, PROMPT-S3 | prompt-kind value |
| PROMPT-S6 | "unless pays" (`UnlessCost$`) as a prompt to the other player (DH: Smothering Tithe) | M | - | ACT-S2, MANA-S3b | prompt-kind value |
| MANA-S7 | land-type statics (`AddType$`), `ManaReflected`, counted mana, `TapsForMana` bonus (DH: land tables) | M | 35 + 11 + | KW-S3b, COPY-S1b (`factsOf`), CM-S2 | none |
| ANIM-S2 | AnimateAll, permanent durations | M | 33 | ANIM-S1b | none |

Checklist: H defaults; (6) DIG-S2 reveals cards publicly only when the card says reveal, otherwise privately to
the looker, capped at 60 cards per resolve with the remainder left manual; PROMPT-S6's prompt has a timeout
and defaults to "does not pay" being left to the players (the trigger simply stays on the stack).

## 5. Stack and priority (last by faces: zero cards gained, tracked and never a gate)

### P1. STACK-S2: priority core (L)
- Files and scope as plan-stack-priority.md section 6 S2: `PriorityEngine`, `Command_PassPriority`,
  `Command_SetPriorityMode`, `Event_PriorityChanged`, state in `Event_GameStateChanged`; registers on TURN-SEAM
  instead of editing `setActivePlayer`.
- Waits on: ACT-S2 (command lane), TURN-SEAM. Proto: GameCommands, one GameEvent, state fields, NoticeTypes (all
  inside the reserved stack/priority ranges).
- Not H. (1) every command works whoever holds priority. (2) only PassPriority is holder-only. (3) holder and
  pass set are ephemeral ids, reset on stack change, turn change, leave and concede. (4) n/a. (5) a pass is
  taken back by any stack change; nothing else to undo. (6) one event per change. (7) reserved ranges.

### P2. STACK-S5: APNAP order for offers and auto-resolve of a supported top (M)
- Waits on: STACK-S2, TRIG-SEAM. Proto: none new. (2) a refused auto-resolve falls back to waiting for a manual
  Resolve. S3 (timeouts) and S4 (auto-pass) follow in a later wave.

## 6. Webatrice

| Slice | Size | Waits on | Notes |
|---|---|---|---|
| WEB-ACT: generic "Activate" entries in the battlefield menu from the server's ability list, ability tokens on the shared stack | M | ACT-S2, #62, DH-W0 | the generic UI that replaces the name-keyed menu entries |
| WEB-SEARCH: library search picker in `ServerPromptDialog` | S | SEARCH-S3, WEB-PROMPT-W2 | |
| WEB-SAGA: `SagaChapterBadge` and lore offers driven by the server | S | SAGA-S2 | keeps the generic badge, drops the lifecycle hook's per-card effects |
| WEB-ALT: cycle / flashback / kicker entries from the server's cast options | S | ALT-S1b | |
| WEB-FX: temporary-effect and control-change chips, copy-of label | S | FX-S1, CTRL-S1b, COPY-S1b | |
| WEB-PRIORITY: stack W2 (indicator, Pass button, shortcut) | M | STACK-S2 | |
| WEB-ACTIONRAIL: UX polish W1 docked rail | M | combat W3, WEB-PRIORITY | `Game.tsx`; serial with anything else touching the bars |
| WEB-NOTICES-3 | S | this wave's notices | |
| DH-D5 fetchlands and ramp | S | SEARCH-S3, ACT-S2, WEB-ACT | deletes `landSearchRules.ts` entries except the two in plan-wave5.md 8.4 |
| DH-D6 Terra / Esper Terra | S | FLOW-R1, XFORM-S1b, ACT-S2, SAGA-S2 | |
| DH-D7 Sagas, final-chapter payoffs, Tithe, Eivor, Narci | S, repeated | SAGA-S2/S3, DIG-S2, TRIG-S7b/S9, PROMPT-S6 | one PR per group as the names report turns green |
| DH-D8 counter cards, Dance of the Manse | S | CNT-S5, MASS-S3, ALT-S3, ANIM-S1b | |
| DH-D9 land tables, Utopia Sprawl and land Auras | S | MANA-S7, PROMPT-S4 | |

Webatrice checklist: as plan-wave5.md section 7. DH-D slices follow plan-wave5.md section 8.2 (names report as
evidence; one at a time on the two menu files).

## 7. Counts

- Server: 40 slices. Batch A 7 (two of them enablers, TRIG-SEAM and TURN-SEAM), batch B 10, batch C 12,
  batch D 9, priority 2.
- Webatrice: 13 (8 UI, 5 DH deletions).
- First to start, each on its own trigger: ACT-S2 when MANA-S3b merges; TRIG-SEAM and TURN-SEAM when TRIG-S3b
  and the two trigger parser halves merge; SEARCH-S3 when PROMPT-S3 merges.

## Held and why

- STACK-S3 timeouts, STACK-S4 auto-pass, stack W3/W4: after P1 has been played with.
- Replacement S3, S5-S8 (conditional enters tapped, optional/"unless you pay" replacements, enters with
  counters, life/draw/token modifiers, global ETB and untap): after REPL-S4; plan a wave 7 from the regenerated
  coverage.
- Trigger modes with no server-visible event (TurnFaceUp 94, SetInMotion 82, CrankContraption 45, Mutates 32,
  Cycled 42 before ALT-S1b): manual.
- The Ring (tempt), phasing, mana provenance: see plan-wave5.md 8.3 and 8.4.
- CMD-S3 (eminence, command-zone statics and triggers): needs `TriggerZones$ Command` in TRIG-SEAM's table and
  command-zone sources in the static computes; small, schedule after FX-S1.
- Unified undo (stack-effects S4, `Command_UndoLast`): after ACT-S2; not a faces win, so not ranked here.

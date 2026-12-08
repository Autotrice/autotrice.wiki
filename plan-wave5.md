# Wave 5: handler families after SEAM-S0, combat-gated statics, de-hardcoding the client

Written 2026-12-05 (fable planner) against `commander/commander-rules` at 5cb0c0582 (#45, #47, #49-#54 merged),
the SEAM-S0 branch `effect-handler-seam` at ea3f63f8b (PR #55, open) and webatrice `origin/main` at 3c1189d60.

Sizes: S = under ~300 lines, M = 300-800, L = more. "Sole" = faces whose only blocker is that reason in
docs/forge-coverage.md (snapshot of 2026-12-04, so stale and an upper bound); "files" = wave-3 grep counts.
Slices are listed inside each batch in order of faces won per unit of work.

Path shorthand: `R/` = libcockatrice_rules/libcockatrice/rules/, `G/` =
libcockatrice_network/libcockatrice/network/server/remote/game/, `T/` = tests/rules/, `M/` = tests/movecard_tests/,
HOT1 = `G/server_card_effects.cpp`, HOT2 = `R/script_support.cpp`,
`W/` = packages/webatrice/src/features/game/components/ (webatrice repo).

Already claimed and running, so not planned here and treated as dependencies: the parser halves TRIG-S4a
(#60, open), TRIG-S5a, ALT-S1a, ANIM-S1a, FLOW-S0a (flow-spec), XFORM-S1a (setstate-spec), COPY-S1a (copy-spec),
CTRL-S1a (control-spec); and Combat S4, SBA-S4a, MANA-S3b, TRIG-S3b.

Worker rules are the ones at the top of plan-wave4-batch.md (worktree per slice, one PR, targeted tests only,
made-up fixtures, reserve proto numbers in proto-numbers.md before coding).

## 0. What SEAM-S0 gives, and what it does not

Read from the branch, not assumed:

- A family is two files: `R/effects/<family>.cpp` (`register<Family>Checks`) and
  `G/effects/<family>_handler.cpp` (`make<Family>Handler`). Tap/Untap is the worked example.
- Every family still adds one line to each of six shared lists: `R/effect_registry.h` (declaration),
  `R/effect_registry.cpp` (constructor), `G/effect_handler.h` (declaration), `G/effect_handler.cpp`
  (constructor), `libcockatrice_rules/CMakeLists.txt`, remote `CMakeLists.txt`; plus a test block in
  `M/CMakeLists.txt`. These are the expected one-line conflicts: keep each list alphabetical by family so
  inserts land at different anchors; the second to merge rebases.
- Limits of `EffectPlanContext` today: one target, found by HOT1's `findTarget` from one arrow, on the
  battlefield or the stack only; no amounts helper; no prompt answers; no cross-link state (cards already
  leaving, planned damage); `snapshotCard`, `restoreCardState`, `moveCards`, `findOwner`, `blockingReplacer` and
  token creation are private to HOT1. `Command_QueryValidTargets` is answered in HOT1 (`validTargets`).
  HOT2 `checkChain` still allows one targeted link per chain.

So "no longer edit HOT1/HOT2" holds only for untargeted or single-battlefield-target families that need no
helper. Everything else needs **SEAM-S1** first, which is why it heads the wave.

### Files that force serial order

| File / function | Lane (in order) |
|---|---|
| HOT1 (`resolve()`, `findTarget`, `validTargets`, `blockingReplacer`) and the `EffectPlanContext` struct in `G/effect_handler.h` | SEAM-S1 -> AMT-S2 -> REPL-S2b -> AMT-S3 -> KW-S2c. One editor at a time. |
| HOT2 `checkStatic` | KW-S2b -> CR-S2b -> KW-S3b |
| HOT2 `checkSupport` + `R/script_support.h` + `T/forge_coverage_test.cpp` | KCOV only |
| HOT2 `checkParams` / `numericParams` | AMT-S1 only |
| HOT2 `checkTargets` / `checkChain` | AMT-S2 only |
| `G/server_combat.cpp` | Combat S4 (running) -> KW-S2b -> CR-S2b |
| `G/server_keyword_statics.cpp` | KW-S2b -> KW-S3b |
| `G/effects/zone_handler.cpp` | ZONE-S2 -> ZONE-S4 |
| `game_commands.proto`, `G/server_abstract_participant.*`, `G/server_player.cpp` | MANA-S3b (running) -> CM-S2 / CMD-S1b (wave 6: ACT-S2 -> STACK-S2) |
| `event_game_log_notice.proto`, `docs/proto-registry.md` | every slice that adds a notice appends one enum line and one table row: expected one-line conflicts |

HOT2 function-level ownership above is deliberate: KCOV, AMT-S1, AMT-S2 and the `checkStatic` lane edit
different functions and may overlap in time. If a worker finds it needs another function, it stops and logs.

## 1. Batch A: start when #55 merges (7 server slices, all parallel)

### A1. SEAM-S1: handler context breadth (enabler, M, the HOT1 editor of this batch)
- Goal: give handlers what the later families need so they stay out of HOT1. No new card is automated.
- Files: HOT1 (`resolve()` context setup, `findTarget`, `validTargets`, moving helpers out), `G/effect_handler.h`
  (`EffectPlanContext`, `EffectHandler`), `G/effect_handler.cpp`, new `G/effect_support.{h,cpp}`,
  `M/effect_handler_test.cpp`, remote `CMakeLists.txt`, docs/forge-rules.md ("Effect handlers").
- Contents, all behaviour-neutral: (a) export `snapshotCard`, `restoreCardState`, `moveCards`, `findOwner`,
  `blockingReplacer` and the token-creation planner through `effect_support.h`; (b) `amountOf(link, key, ctx,
  &out)` in `effect_support.cpp`, integers only for now, and every built-in `.toInt()` amount read in HOT1 routed
  through it; (c) context gains `targets` (a list, still at most one), `targetZone`, the raw arrow list, and the
  cross-link sets (`leaving`, `damaged`) as read/mark callbacks; (d) optional `EffectHandler::targetZones()` and
  `legalTargets()` so a handler can accept targets outside the battlefield and answer the valid-target query;
  (e) the pending prompt answers for the link (the stateless re-plan of plan-prompt-protocol.md), so a handler
  can ask for a pick.
- Waits on: #55. Proto: none.
- Checklist: (1) unchanged. (2) no new checks. (3) nothing stored; the context is rebuilt per resolve.
  (4) coverage unchanged. (5) existing undo paths untouched; the fake-family test covers handler undo with the new
  fields. (6) the prompt hook reuses the private-send path that exists; no new output. (7) none.
- Done: `effect_handler_test`, `card_effects_test`, `proto_numbers_test` pass with no fixture edited.

### A2. ATT-S2: resolving an Aura attaches it (M; 1,923 files, sole not counted)
- Goal: an Aura spell with one arrow to a battlefield permanent resolves onto the battlefield attached to it.
- Files (new): `R/effects/attach.cpp`, `G/effects/attach_handler.cpp`, `M/attach_effect_test.cpp`; the six list
  lines. Reads `R/attach_spec.*`, does not edit it.
- Uses today's context (`targetCard`, legality from the `SP$ Attach` link's `ValidTgts$`), so it does not wait
  for SEAM-S1. Player Auras (Curses), `AB$ Attach` and Equip stay manual (ATT-S3, wave 6).
- Waits on: #55. Proto: one NoticeType.
- Checklist: (1) dragging an Aura onto a permanent by hand still attaches it. (2) an illegal target is the
  existing resolve refusal; nothing new blocks. (3) attachment is the card's own parent link. (4) Curses,
  enchant-zone-other-than-battlefield, `Enchant` variants `AttachSpec` marks unsupported: reason `attach:<why>`.
  (5) one Handler step: detach and return to the caster's stack; refused if the Aura or host left. (6) no.
  (7) NoticeType, not reserved yet.

### A3. KCOV: `K:` lines in the coverage report (S; measures ATT, ALT, SAGA, etbCounter)
- Goal: `checkSupport` reports `K:` abilities (Enchant, Equip, Cycling, Flashback, Kicker, Chapter, ...) as
  their own section with reasons, without changing which faces count as automated. Also print support for a
  names file (`FORGE_COVERAGE_NAMES`, one card name per line, kept in cockatrice-plans, not in the repo) so the
  DH section below can be gated on facts.
- Files: HOT2 `checkSupport` only, `R/script_support.h` (`FaceSupport::keywordLines`), `T/forge_coverage_test.cpp`,
  `T/card_script_test.cpp`, docs/forge-coverage.md regenerated.
- Waits on: #55 (same file as SEAM-S0's edits). Proto: none.
- Checklist: (1) unchanged. (2) none. (3) parsed from the script. (4) this is the reporting itself; `K:` reasons
  are informational and veto nothing. (5) n/a. (6) no. (7) none.

### A4. MASS-S2: TapAll and UntapAll (S; part of 354 files)
- Goal: untargeted `ValidCards$` tap and untap.
- Files (new): `R/effects/tap_untap_all.cpp`, `G/effects/tap_untap_all_handler.cpp`, `M/tap_untap_all_test.cpp`;
  list lines. SacrificeAll moves to ZONE-S3, which has the snapshot helpers.
- Waits on: #55. Proto: none.
- Checklist: (1) unchanged. (2) none. (3) matches `factsOf` on the live board at resolve. (4) a selector match of
  Unknown refuses the link ("can't tell whether X is ..."); face-down cards never match. (5) one Handler step
  listing the ids changed; a card that left is skipped, never a refusal. (6) capped at 200 cards with one
  summary log line. (7) none.

### A5. SAGA-S1: parse Saga chapters (S, parser only; needed by DH)
- Goal: `SagaSpec` from `K:Chapter` lines: chapter count, which SVar each chapter runs, read-ahead flag.
- Files (new): `R/saga_spec.{h,cpp}`, `T/saga_spec_test.cpp`; one line each in the two CMakeLists.
- Waits on: nothing (can start before #55). Proto: none.
- Checklist: (1)-(3) parser only. (4) every Saga stays manual; KCOV reports `keyword:Chapter`. (5)-(7) none.

### A6. KW-S3a: static conditions (S, parser and pure evaluator; needed by DH and by 8+ sole faces)
- Goal: `StaticCondition` for `CheckSVar$`/`SVarCompare$` and `IsPresent$`/`PresentCompare$` on `Continuous`
  statics, with `evaluate(counts)` where the caller supplies the counts.
- Files (new): `R/static_condition.{h,cpp}`, `T/static_condition_test.cpp`; CMake lines. Does not edit
  `R/keyword_grant.*`, `R/pt_static.*` or HOT2.
- Waits on: nothing. Proto: none.
- Checklist: (1)-(3) pure function. (4) conditions it cannot express return Unknown; statics keep
  `static-param:Continuous.Condition`. (5)-(7) none.

### A7. SBA-S4b: emit the advisory SBA notices (S)
- Goal: call SBA-S4a's compute after a resolve and after combat damage, and send notices 36-38.
- Files: `G/server_sba.cpp` (emit function), one call each in `Server_AbstractParticipant` post-command path
  (worker confirms the hook with the SBA-S4a author's notes), `event_game_log_notice.proto`, proto-registry.
- Waits on: SBA-S4a merged, and MANA-S3b if it is still editing `server_abstract_participant.*`.
  Proto: NoticeTypes (36-38, reserved).
- Checklist: (1) unchanged. (2) notices only; nothing moves. (3) recomputed from the board. (4) n/a. (5) nothing
  to undo. (6) at most 10 notices per command, then one "N more". (7) reserved.

## 2. Batch B: start when SEAM-S1 merges (7 slices, parallel; AMT-S2 is the HOT1 editor)

### B1. PROMPT-S3: Scry, Surveil, Dig (L; 221 sole: Dig 138, Scry 53, Surveil 30)
- Goal: the affected player orders or picks among the top N of their library through the prompt protocol.
- Files (new): `R/effects/library_look.cpp`, `G/effects/library_look_handler.cpp`, `M/library_look_test.cpp`;
  list lines; prompt proto file for the new prompt kind values.
- Waits on: SEAM-S1 (prompt answers in the context). Proto: prompt-kind enum values (message-local), NoticeType
  from the reserved prompt block 15-19.
- Checklist: (1) the library menu actions still work. (2) none. (3) reads the library at resolve; nothing kept
  but the prompt id. (4) Dig with `ChangeValid$`, `DigUntil`, reveal-to-all variants stay manual with
  `param:Dig.<key>`. (5) undo restores the top-N order; refused once any of those cards moved or the library was
  shuffled. (6) card identities go only to the looking player by the existing private send; others get "looked
  at the top N". N capped at 20. (7) partly reserved (15-19).

### B2. AMT-S1: computed amounts (M; 200 sole)
- Goal: `NumDmg`, `LifeAmount`, `NumCards`, `CounterNum`, `NumAtt/NumDef` accept X SVars, `Count$Valid`,
  `Targeted$CardPower`.
- Files: `G/effect_support.cpp` (`amountOf` only), `R/count_expr.{h,cpp}`, HOT2 `numericParams`/`checkParams`,
  `T/count_expr_test.cpp` (or the existing count test), `M/card_effects_test.cpp` new cases.
- Waits on: SEAM-S1. Proto: none.
- Checklist: (1) unchanged. (2) none. (3) evaluated from the board when the resolve is planned. (4) expressions
  `CountExpr` cannot evaluate keep `expr:<api>.<param>`; X from a cost stays manual until mana S5. (5) undo
  records the number used, so it does not re-evaluate. (6) a count that reads a hidden zone (cards in hand of an
  opponent is public as a number; library contents are not) is refused. (7) none.

### B3. AMT-S2: several targets (M; 135 sole: `targets:many` 58, `damage:cards-only` 77)
- Goal: `TargetMin/TargetMax` above 1 from several arrows, and damage to a mix of players and cards.
- Files: HOT1 (`findTarget`, the one-target refusals, `validTargets`), `G/effect_handler.h` (lift the cap on
  `targets`), `R/target_spec.*`, HOT2 `checkTargets`/`checkChain`.
- Waits on: SEAM-S1. Proto: possibly one NoticeType.
- Checklist: (1) arrows are drawn as today. (2) wrong arrow count is the existing refusal naming the range.
  (3) arrows on the board. (4) divided damage, "another target", distinct-controller targets stay manual.
  (5) existing per-step undo. (6) at most `TargetMax` steps. (7) not reserved.

### B4. ZONE-S3: ChangeZoneAll and SacrificeAll (M; 91 sole, 590 files; DH: Replenish, Resurgent Belief)
- Goal: mass moves by `ChangeType$`, from the battlefield or a graveyard, to any public zone or the battlefield.
- Files (new): `R/effects/zone_all.cpp`, `G/effects/zone_all_handler.cpp`, `M/zone_all_test.cpp`; list lines.
  Reads `R/zone_move_spec.*`.
- Waits on: SEAM-S1 (snapshot and move helpers). Proto: one NoticeType (cap notice).
- Checklist: (1) unchanged. (2) none. (3) selection from the live zones at resolve. (4) hand/library origins,
  `Defined$ Remembered` and Auras that need a host on entry (they need a pick) stay manual. (5) one step with a
  snapshot per card, as DestroyAll; refused when a moved card has left its destination. (6) graveyards and
  exile are public; capped at 100 cards per resolve with the notice. (7) not reserved.

### B5. ZONE-S2: targeted moves out of a graveyard (M; 78 sole, 2,113 files)
- Goal: reanimate, regrowth and graveyard hate with one arrow to a graveyard card.
- Files (new): `R/effects/zone.cpp`, `G/effects/zone_handler.cpp`, `M/zone_effect_test.cpp`; list lines.
- Waits on: SEAM-S1 (`targetZones()`, `legalTargets()`). Proto: one NoticeType.
- Checklist: (1) unchanged. (2) existing target refusal. (3) the arrow and the zones. (4) hand, library and
  exile origins and `ChangeNum` above 1: `zone:ChangeZone.Origin.<Zone>`. (5) card returns to its graveyard
  slot; refused if it left the destination. (6) graveyards are public. (7) not reserved.

### B6. XFORM-S1b: transform and flip, server half (S-M; 36 sole; DH: Terra's Trance)
- Goal: `SetState` with `Mode$ Transform`/`Flip` on self or one target sets `AttrActiveFace`.
- Files (new): `R/effects/set_state.cpp`, `G/effects/set_state_handler.cpp`, `M/set_state_test.cpp`; list lines.
  Reads the spec XFORM-S1a adds (branch setstate-spec, running); does not edit it.
- Waits on: SEAM-S1, XFORM-S1a. Proto: none (AttrActiveFace 10 exists).
- Checklist: (1) the flip button still works. (2) none. (3) the card's own `active_face`. (4) `TurnFaceUp`,
  `Meld`, specialize stay manual. (5) restores the previous face; refused if the card left the battlefield.
  (6) no. (7) none.

### B7. MASS-S1: fixed token makers (S)
- Goal: Investigate and the other fixed-token APIs run as Token effects.
- Files (new): `R/effects/fixed_tokens.cpp`, `G/effects/fixed_tokens_handler.cpp`, cases in an own test; list
  lines. Calls the exported token planner; does not edit `R/token_effect.*` beyond a lookup table if needed.
- Waits on: SEAM-S1. Proto: none.
- Checklist: (1) unchanged. (2) none. (3) n/a. (4) APIs whose token script is missing from the operator's
  checkout refuse with the existing token reason. (5) existing CreateTokens undo. (6) the 100-token cap applies.
  (7) none.

## 3. Batch C: start when AMT-S2 merges (3 slices; REPL-S2b is the HOT1 editor)

### C1. REPL-S2b: replacement layer core, graveyard redirects (M; up to 153 sole `replacement:Moved`)
- Goal: automated moves to a graveyard honour the two redirect shapes REPL-S2a parses (self "would die" and
  global graveyard-to-exile) instead of refusing.
- Files: HOT1 (`blockingReplacer` call sites, leave-battlefield planning), `G/effect_support.cpp`
  (`blockingReplacer` becomes a verdict with a redirect), `R/replacement_spec.cpp` (`kind` for supported
  redirects), `M/card_effects_test.cpp`, `event_game_log_notice.proto`.
- Waits on: SEAM-S1, AMT-S2 (HOT1 lane), TRIG-S3b if it still edits `G/server_game.cpp`. Proto: one NoticeType.
- Checklist: (1) manual moves do not pass through the layer (plan-replacement-effects.md decision 3). (2) none.
  (3) replacers are found on the live board per move. (4) conditional, optional and two-replacer cases keep the
  refusal. (5) undo returns the card from where it actually went. (6) one notice per redirected batch. (7) not
  reserved.

### C2. ZONE-S4: moves from hand chosen by prompt (M; part of 812 files)
- Goal: "put a card from your hand onto the battlefield / on top of your library" by a private pick.
- Files: `R/effects/zone.cpp`, `G/effects/zone_handler.cpp`, `M/zone_effect_test.cpp`.
- Waits on: ZONE-S2 (same files), SEAM-S1. Proto: prompt-kind value only if PICK_CARDS does not fit.
- Checklist: (1) unchanged. (2) none. (3) the hand at resolve. (4) library origins wait for SEARCH-S3 (wave 6).
  (5) as ZONE-S2. (6) the pick goes only to the hand's owner. (7) none expected.

### C3. MASS-S4: Fight (S; 163 files)
- Goal: two targeted creatures deal damage equal to their power to each other.
- Files (new): `R/effects/fight.cpp`, `G/effects/fight_handler.cpp`, test; list lines.
- Waits on: AMT-S2 (two targets). Proto: none.
- Checklist: (1) unchanged. (2) none. (3) computed power at resolve. (4) unknown power (unparsable P/T) refuses.
  (5) two Damage steps. (6) no. (7) none.

## 4. Batch D: tail of the HOT1 lane (serial)

### D1. AMT-S3: `Defined$ Targeted*` (S; ~50 sole; DH: Swan Song, An Offer You Can't Refuse)
- Goal: `Targeted`, `TargetedController`, `TargetedOwner`, `Self` as `Defined$` across supported APIs.
- Files: HOT1 `definedPlayers`, HOT2 `supportedDefinedPlayers`, tests. Waits on: REPL-S2b. Proto: none.
- Checklist: (1)-(3) as AMT-S2. (4) `Remembered`/`Triggered*` stay manual (`defined:`). (5) existing. (6) no. (7) none.

### D2. KW-S2c: granted hexproof, shroud and protection in target legality (S)
- Goal: `cardTargetLegality` and `validTargets` read granted keywords, so KW-S2b's exclusion can be lifted.
- Files: HOT1 `cardTargetLegality`, HOT2 `checkStatic` (one line). Waits on: AMT-S3, KW-S2b. Proto: none.
- Checklist: (1) unchanged. (2) existing target refusal. (3) `grantedKeywordsOf` per call. (4) `unknown` grants
  refuse the resolve. (5) n/a. (6) no. (7) none.

## 5. Combat-gated: start when Combat S4 merges (serial on `server_combat.cpp` and `checkStatic`)

### K1. KW-S2b: granted keywords reach combat and the card (M; 376 sole: AddKeyword 254, AffectedDefined 122)
- Files: `G/server_combat.cpp` (`combatKeywordsOf`), `G/server_card.cpp`/`serverinfo_card.proto` (keyword list),
  HOT2 `checkStatic`, `M/keyword_statics_test.cpp`, proto-registry.
- Unveto only grants of combat keywords; grants of Hexproof, Shroud, Protection, Ward keep the veto until KW-S2c.
- Waits on: Combat S4. Proto: one ServerInfo_Card field.
- Checklist: (1) annotations still editable. (2) none. (3) computed per call. (4) `unknown` keeps the face
  manual with its reason. (5) n/a. (6) public board only. (7) not reserved.

### K2. CR-S2b: combat restrictions shown as issues (S; ~330 sole)
- Files: `G/server_combat.cpp` (`confirmCombat`, `declareAttacker`), HOT2 `checkStatic`, `M/combat_test.cpp`.
- Waits on: KW-S2b. Proto: none (existing `ServerInfo_Combat.Issue`).
- Checklist: (1) unchanged. (2) every issue has the `force` path. (3) per call. (4) conditional and `Target$`
  restrictions stay vetoed. (5) n/a. (6) capped at 25. (7) none.

### K3. KW-S3b: conditional grants and P/T statics (S; DH: Tom Bombadil's static)
- Files: `G/server_keyword_statics.cpp`, `G/server_pt_statics.cpp` (evaluate `StaticCondition` with board
  counts, counters on permanents included), HOT2 `checkStatic`, tests.
- Waits on: KW-S2b, KW-S3a. Proto: none.
- Checklist: (1) unchanged. (2) none. (3) counts from the board each call. (4) Unknown condition => `unknown`.
  (5)-(7) none.

## 6. Mana-gated: start when MANA-S3b merges (parallel with each other)

### N1. CM-S2: PayCost shows the adjusted cost (M; 222 sole: ReduceCost 185, RaiseCost 37)
- Files: `G/server_mana.cpp` (collect `CostModifier`s from the board, pass to `planPayment`), HOT2 is not
  touched if the unveto goes in after the `checkStatic` lane is idle, else wait for it; `M/mana_test.cpp`.
- Proto: message-local `Response_PayCost` fields.
- Checklist: (1) pool counters stay hand-editable. (2) `override` remains. (3) modifiers read per payment.
  (4) conditional modifiers stay vetoed. (5) the payment undo records what was paid. (6) no. (7) message-local.

### N2. CMD-S1b: commander pairing notice (S; 189 files)
- Files: `G/server_player.cpp` (where a commander is designated), `event_game_log_notice.proto`.
- Proto: one NoticeType.
- Checklist: (1) designation always succeeds. (2) advisory notice only. (3) from the two designated cards.
  (4) n/a. (5) n/a. (6) one notice. (7) not reserved.

## 7. Webatrice slices that are free

`#62` (combat W2) owns `arrows/*`, `useCombat.ts`, `useGameArrowInteractions.ts`, `BattlefieldCardMenu.tsx`,
`game.reducer.combat.ts`, `game.selectors.ts`, `game.types.ts`, `types/enriched.ts`, `GameResponseImpl.ts`;
combat W3 follows it. `i18n-default.json` is regenerated by every UI slice: the second to merge reruns the script.

| Slice | Size | Waits on | Files | Proto |
|---|---|---|---|---|
| DH-W0, DH-W1 | S, S | see section 8 | section 8 | none |
| WEB-BADGES: EOT buff pill and named-counter labels on `SeatCard` (client reads neither `eot_buffs` nor `counter_type` today) | S | nothing | `W/ui/SeatCard/*` new badge component + spec; no reducer edits (worker confirms the fields arrive through the generated types) | none |
| WEB-TARGETS: `useValidTargets` (1304), highlight while aiming and on stack hover | M | #62 | new `sockatrice/commands/game/queryValidTargets.ts`, new hook, card outline class; not `arrows/*` | none |
| WEB-PAYCOST: PayCost dialog (mana W2) | M | MANA-S3b, WEB-MANA-W1 | new command file, `ManaChoiceDialog` sibling | none |
| WEB-PROMPT-W2: order/pick bodies for Scry, Surveil, Dig | S | PROMPT-S3 | `ServerPromptDialog` bodies | none |
| WEB-KW: granted keyword chips | S | KW-S2b, WEB-BADGES | `W/ui/SeatCard/*` | none |
| WEB-NOTICES-2: log lines for this wave's notices | S | #63 and the server slices | `game.reducer.chat.ts`, `gameNoticePolicy.ts` | none |

Checklist for all of them: (1) display or an added path beside the manual one. (2) nothing modal; refusals fall
back to manual. (3) from the server snapshot. (4) n/a. (5) n/a or the server's undo. (6) only what the server
sent this client. (7) none.

## 8. DH: de-hardcode client card rules

Dan, 2026-12-05: avoid card-specific rules; move what webatrice does by card name into the generic layers
(Forge-script parser, then server handler or static/trigger layer, then generic client UI). Card-name code
stays only where no generic mechanism can work, with the reason written down.

### 8.1 Inventory (origin/main 3c1189d60; `W/ui/` paths)

| File | Lines | What is keyed on names |
|---|---:|---|
| `SeatCard/manaIndicators.ts` | 1,463 | ~50 lands, rocks, dorks, land Auras and type-changing permanents: what a permanent taps for |
| `PlayerBoard/useSagaLifecycle.ts`, `SeatCard/sagaEffects.ts`, `sagaRules.ts`, `SagaBanner.tsx` | 1,300 + 708 + 197 | lore counters and sacrifice (generic), chapter effects for 17 named Sagas, Smaug, The Ring, Barbara Wright |
| `PlayerBoard/useCounterManipulation.ts`, `SeatCard/counterRules.ts`, `CounterManipulationBanner.tsx` | 917 + 259 | Clockspinning, Ripples of Potential, Hex Parasite, Thrull Parasite, Power Conduit, O'aka, Goldberry, Satsuki, Scholar of New Horizons, Sigurd, Xavier Sal |
| `PlayerBoard/useEnchantressPayoffs.ts`, `SeatCard/enchantressRules.ts`, `EnchantressPayoffBanner.tsx` | 811 + 247 | Tom Bombadil, Eidolon of Blossoms, Entity Tracker, Setessan Champion, Historian's Boon, Narci, Smothering Tithe, Eivor, Terra / Esper Terra, Utopia Sprawl, Replenish, Resurgent Belief, Dance of the Manse, Dryad of the Ilysian Grove, Prismatic Omen, Yavimaya |
| `PlayerBoard/useLandSearch.ts`, `SeatCard/landSearchRules.ts`, `LandSearchBanner.tsx` | 273 | 10 fetchlands, Evolving Wilds, Terramorphic Expanse, Fabled Passage, Prismatic Vista, 7 ramp spells, Plaza of Heroes, Path of Ancestry |
| `PlayerBoard/useInteractionSpells.ts`, `SeatCard/interactionSpells.ts`, `InteractionSpellBanner.tsx` | 46 | Heroic Intervention, An Offer You Can't Refuse, Swan Song |
| `context-menus/SeatCardMenus/BattlefieldCardMenu.tsx`, `StackCardMenu.tsx` | - | menu entries that call the hooks above (`tom_bombadil_cascade`, `terra_trance`, `utopia_sprawl_setup`, crack fetch, client resolvers on the stack) |

The grep was for lowercase name compares and name-keyed tables under `packages/`; other hits (deck pricing,
catalog lookup, chat highlight) compare names as data and are not rules.

### 8.2 The gate (what "removed only once the server covers it" means)

- **DH-W0 (S, parallel-safe, waits on AF-W2, webatrice #64, which adds the client side of `Command_QueryCardSupport`).**
  One registry, `W/ui/SeatCard/clientCardRules.ts`: every name-keyed rule is looked up through
  `clientRuleFor(cardName, abilityId)`, which returns nothing when the game has automation on and the server
  reported the card's face as supported. Existing rule files keep their tables for now and only change their
  lookup call. Result: the moment a server slice covers a card, its client rule goes quiet in automated games
  with no name list to edit, and the two can never both act.
- **DH-W1 (S, parallel-safe now).** A spec that fails when a lowercase card-name literal appears outside the
  rule tables listed in an allowlist file, and that fails when an allowlisted name is absent (so deletions
  shrink the list). It stops the tables growing while the migration runs.
- **Deletion steps (DH-D*).** A table entry is deleted when KCOV's names report (run with
  `cockatrice-plans/dh-names.txt`) shows the card fully supported on `commander-rules` and the webatrice
  submodule has been bumped past that commit. Each DH-D slice deletes whole entries and, when a file's table
  is empty, the file, its banner, its menu entries and its i18n keys.
- Decision for Dan (not made here): deleting an entry also removes that assist from games created with
  automation off and from servers without a Forge checkout. rules-design-approach.md says such games behave
  like stock Cockatrice, so this plan deletes; say so if the client assists should instead survive for
  non-automated games, in which case DH-D slices stop at the gate and delete nothing.

### 8.3 Per card: generic mechanism, slice, deletion step

Mechanisms are stated from the cards' printed rules; each worker confirms against the names report before
deleting. "W6" = plan-wave6.md.

| Card(s) | Generic server mechanism | Slice(s) | Deletion |
|---|---|---|---|
| Tom Bombadil: hexproof and indestructible at 4+ lore counters | conditional keyword-grant static (`Continuous` + `AddKeyword$` + count condition) | KW-S2b, KW-S3a, KW-S3b; KW-S2c for the hexproof half | DH-D4 |
| Tom Bombadil: reveal until a Saga when a final chapter resolves | Saga chapter abilities run by the server, a "final chapter resolved" trigger event, `DigUntil` | W6 SAGA-S2, SAGA-S3, DIG-S2 | DH-D7 |
| Eidolon of Blossoms, Entity Tracker, Setessan Champion | `ChangesZone` watcher trigger (merged, trigger slice 2) with Draw / PutCounter | none new expected; names report decides | DH-D2 |
| Historian's Boon, first ability | same watcher + Token | none new expected | DH-D2 |
| Historian's Boon second ability, Narci's drain | "final chapter" trigger event | W6 SAGA-S3 | DH-D7 |
| Narci: draw on sacrificing an enchantment | `Sacrificed` trigger | W6 TRIG-S9 | DH-D7 |
| Replenish, Resurgent Belief | `ChangeZoneAll` from graveyard to battlefield | ZONE-S3 (B4); Auras among them need a host pick, so Aura returns stay partial-resolve until W6 ATT-S3 | DH-D3 |
| Dance of the Manse | `ChangeZone` with X targets from the graveyard + conditional Animate | ZONE-S2, AMT-S2, W6 ANIM-S1b, mana S5 (X) | DH-D8 |
| Terra, Magical Adept: ETB mill and pick | ETB trigger (merged) + Mill + pick among the milled cards (`Remembered`) | W6 FLOW-R1 | DH-D6 |
| Terra: Trance; Esper Terra | activated ability + `SetState` transform + Saga on the back face | XFORM-S1b (B6), W6 ACT-S2, mana S3b (cost), SAGA-S2 | DH-D6 |
| Utopia Sprawl, and the land Auras in `manaIndicators.ts` (Wild Growth, Fertile Ground, ...) | Aura attach, choose colour on entry, `TapsForMana` trigger adding mana | ATT-S2 (A2), W6 PROMPT-S4, W6 MANA-S7 | DH-D9 |
| Smothering Tithe | `Drawn` trigger + "unless pays" prompt + Token | W6 TRIG-S9, W6 PROMPT-S6 | DH-D7 |
| Eivor, Wolf-Kissed | `DamageDone` trigger + Mill + pick among milled | W6 TRIG-S7b, FLOW-R1 | DH-D7 |
| Dryad of the Ilysian Grove, Prismatic Omen, Yavimaya, Urborg, Blood Moon, Magus of the Moon, Harbinger of the Seas, Spreading Seas | `Continuous` + `AddType$` land-type statics feeding the server's tap-for-mana options | W6 MANA-S7 | DH-D9 |
| Named lands, rocks and dorks in `manaIndicators.ts` | server tap-for-mana (merged, mana S2) for the action; for the pips, the catalog's produced-mana data instead of a name table | WEB-MANA-W1 (running) + DH-W2 below | DH-D1 |
| Reflecting Pool, Exotic Orchard, Fellwar Stone, Nykthos, Bloom Tender, Faeburrow Elder, Sanctum Weaver | board-dependent mana (`ManaReflected`, counted amounts) | W6 MANA-S7 | DH-D9 |
| Fetchlands, Evolving Wilds, Terramorphic Expanse, Fabled Passage, Prismatic Vista | activated ability with a sacrifice cost + private library search | W6 ACT-S2, SEARCH-S3, mana S5 | DH-D5 |
| Cultivate, Kodama's Reach, Farseek, Nature's Lore, Three Visits, Rampant Growth, Skyshroud Claim | private library search (`ChangeZone` `Origin$ Library`) | W6 SEARCH-S3 | DH-D5 |
| Heroic Intervention | `PumpAll` with keywords (built in) | names report decides; if it is refused only for the keyword list, a one-line fix in the Pump keyword table | DH-D1 |
| Swan Song, An Offer You Can't Refuse | Counter (merged) + Token for `TargetedController` | AMT-S3 (D1) | DH-D3 |
| Hex Parasite, Thrull Parasite, Power Conduit, O'aka, Goldberry, Satsuki, Scholar of New Horizons, Sigurd, Xavier Sal | activated abilities + RemoveCounter / PutCounter / MoveCounter with a counter-kind pick, Proliferate | W6 ACT-S2, CNT-S5, MASS-S3 | DH-D8 |
| Clockspinning | same counter-kind pick, on a spell; buyback | W6 CNT-S5, ALT-S3 | DH-D8 |
| The 17 Sagas in `sagaEffects.ts` | chapter abilities from `K:Chapter` offered as stack tokens when a lore counter is added; each chapter then needs its own effect APIs | SAGA-S1 (A5), W6 SAGA-S2 | DH-D7, one Saga at a time as the names report turns green |
| Smaug | dies trigger (merged) + Token | none new expected | DH-D2 |
| The Ring (tempt) | a designation like monarch (`Command_SetDesignation`) plus the tempt effect API | not planned in W5/W6; generic is possible, so it is deferred, not exempt | later |
| Barbara Wright (read ahead for all Sagas) | static that changes the Saga entry prompt | W6 SAGA-S3 | DH-D7 |

### 8.4 What stays by name, and why

- **Path of Ancestry's scry and Plaza of Heroes' mana rider.** Both depend on what a particular mana was spent
  on. The server pool is the six mana counters with no record of where each mana came from
  (plan-mana-costs.md), and players can edit those counters by hand, so no generic mechanism can know. They stay
  as client menu reminders. Their plain mana abilities and Plaza's protect ability do move (mana S2, W6 ACT-S2).
- **Ripples of Potential (phasing).** Cockatrice has no phased-out state for a card, on the server or in the
  protocol, so there is nothing generic to drive. Its proliferate half moves (W6 MASS-S3); the phasing half stays
  a client reminder until someone decides phasing deserves a card attribute.
- Everything else in the inventory has a generic route. Entries whose slice is in wave 6 or "later" stay
  behind the DH-W0 gate until then; that is a schedule, not an exemption.

### 8.5 DH slices

| Slice | Repo | Size | Waits on | Parallel-safe |
|---|---|---|---|---|
| DH-W1 name-literal ratchet spec | webatrice | S | nothing | yes, now |
| DH-W0 `clientCardRules` gate | webatrice | S | AF-W2 (webatrice #64, open) | yes; touches the lookup line in each rule file, so before any DH-D |
| DH-W2 generic mana pips from catalog produced-mana data | webatrice | M | DH-W0 | yes (only `manaIndicators.ts` and its callers) |
| DH-S1 names report | server | - | folded into KCOV (A3) | - |
| DH-D1 delete plain mana tables and Heroic Intervention | webatrice | S | DH-W2, names report | serial with other DH-D on the menus |
| DH-D2 delete enchantress ETB payoffs, Smaug | webatrice | S | names report green | as above |
| DH-D3 delete Replenish, Resurgent Belief, Swan Song, Offer | webatrice | S | ZONE-S3, AMT-S3 | as above |
| DH-D4 delete Tom Bombadil's keyword rule (#56) | webatrice | S | KW-S3b, KW-S2c, WEB-KW | as above |
| DH-D5 to DH-D9 | webatrice | S each | wave 6 slices named above | as above |

DH-D slices all edit `BattlefieldCardMenu.tsx` / `StackCardMenu.tsx` and the shared banners, so they run one
at a time and after #62. DH-W0, DH-W1, DH-W2 and every server slice are parallel-safe.
Checklist for DH-W0/W1/W2: (1) manual play untouched. (2) nothing blocks. (3) support comes from the server's
answer, cached per card name for the game. (4) cards the server does not cover keep their client rule. (5) n/a.
(6) the query returns only script support, nothing about hidden cards. (7) none.
Checklist for DH-D*: (1) the manual action remains; only the name-keyed assist goes. (4) the names report is
the evidence, linked in the PR. Others n/a.

## 9. Counts and order

- Server: 24 slices. Batch A 7, batch B 7, batch C 3, batch D 2 (serial), combat-gated 3 (serial), mana-gated 2
  (A7 may slip to mana-gated).
- Webatrice: 6 rules-UI slices (section 7 without the DH row) + DH-W0, DH-W1, DH-W2 + DH-D1 to DH-D4 = 13.
- By faces per unit of work across the wave: KW-S2b (376, wiring only), CR-S2b (~330, wiring only), CM-S2 (222),
  PROMPT-S3 (221), AMT-S1 (200), REPL-S2b (153), AMT-S2 (135), ZONE-S3 (91), ZONE-S2 (78), AMT-S3 (~50),
  XFORM-S1b (36); ATT-S2 is uncounted until KCOV lands and may rank near the top.

## Held and why

- ATT-S3 (Equip, `AB$ Attach`), MASS-S5 (Regenerate), ALT, all `A:` non-spell abilities in practice: no
  `Command_ActivateAbility` yet (1340 is reserved, not in use). ACT-S2 heads wave 6.
- MASS-S3: PutCounterAll is already built in; what is left is Proliferate, which needs a pick over permanents
  and players. Wave 6.
- SEARCH-S3 (library search, 904 files): after PROMPT-S3. Wave 6.
- Prompt S4 (ChooseType/Color), S5 (divided damage): after PROMPT-S3 and AMT-S2. Wave 6.
- FX, ANIM/COPY/CTRL server halves, FLOW, stack S2, trigger types 4+: wave 6.
- CMD-S2 CountExpr half (commander cast count): `R/count_expr.*` belongs to AMT-S1 in this wave; after it.
- UX polish W1 (ActionRail): `Game.tsx` and the bars combat W2/W3 are editing. Wave 6.

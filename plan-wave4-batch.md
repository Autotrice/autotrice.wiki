# Wave 4 batch: eight slices that can run now

Written 2026-12-05 against `commander/commander-rules` at 9eb0f48b6 (server PRs #8-#44 and #46 merged) and
webatrice `origin/main` at 2e10f095 (#45 prompt dialog and #47 damage UI are merged; only #54 is open).

In flight, and therefore off limits:

- **#45 Combat S3** (`combat-player-damage`): `G/server_combat.{h,cpp}`, `G/server_card_effects.h`
  (`ResolveUndoStep` enum tail, `ResolveRecord`), `G/server_card_effects.cpp` (`undo()` plus two new functions
  before it), `G/server_abstract_participant.*`, `G/server_player.{h,cpp}`, `game_commands.proto`,
  `response.proto`, `event_game_log_notice.proto`, `pb/CMakeLists.txt`, `tests/movecard_tests/CMakeLists.txt`
  (block inserted after `combat_test`), proto-registry.
- **Active face S3** (`rules-capabilities`): `G/server_abstract_participant.*`, `G/server_game.cpp`
  (`applyEnterReplacements`, `getInfo`), `G/server_trigger_offers.cpp` (`offerTriggers`), HOT1 include block and
  `blockingReplacer`, `R/card_script.h`, new `R/parsed_specs.*`, `G/server_rules_capabilities.*`,
  `serverinfo_game.proto`, `game_commands.proto`, `response.proto`, both CMakeLists lists,
  `tests/movecard_tests/CMakeLists.txt` (block appended at the end), proto-registry.
- **SEAM-S0** (`effect-handler-seam`, worktree cockatrice-seam-s0): HOT1 dispatch in `resolve()`, HOT2
  `supportedApis` / `checkAbilityLink`, `G/effect_handler.h`, `R/effect_registry.*`.
- **webatrice #54** (`combat-attackers`): datatrice `game.reducer*.ts` (combat, helpers, primitives, index),
  `game.selectors.ts`, `game.types.ts`, `types/enriched.ts`, `GameResponseImpl.ts`; sockatrice
  `commands/game/index.ts`, `gameCommands.spec.ts`, `events/game/index.ts`, `WebClientResponse.ts`; webatrice
  `Game.tsx`, `arrows/*`, `BattlefieldCardMenu.tsx`, `useGame.ts`, `useGameArrowInteractions.ts`,
  `arrowResolution.ts`, `i18n-default.json`.

Note for the SEAM-S0 worker: HOT1 is not fully quiet. #45 adds two `case ResolveUndoStep::Counter` arms inside
`CardEffectResolver::undo()` and appends `Counter` to the `ResolveUndoStep::Kind` enum; AF S3 changes one line in
`blockingReplacer` and adds an include. Stay out of `undo()` and the enum tail, or wait for #45.

Path shorthand: `R/` = libcockatrice_rules/libcockatrice/rules/, `G/` =
libcockatrice_network/libcockatrice/network/server/remote/game/, `T/` = tests/rules/, `M/` = tests/movecard_tests/.

## Rules for every worker in this batch

- Server: repo DanFLewis/cockatrice-commander, cut a worktree from `commander/commander-rules`
  (`git -C C:/Users/Dan/projects/cockatrice fetch commander && git -C C:/Users/Dan/projects/cockatrice worktree add <worktree> -b <branch> commander/commander-rules`).
  Webatrice: repo DanFLewis/webatrice, worktree from `origin/main`. One PR per slice, no stacking, no force-push,
  no Co-Authored-By or Generated-with lines.
- Read `docs/rules-design-approach.md` (in the repo) first. Add your row to PLAN.md "In implementation".
- Touch only the files your brief lists. If you find you need another file, stop and log it in PLAN.md.
- Server build: configure a `build` directory in your worktree with the same generator and options as an
  earlier slice (see `C:\Users\Dan\projects\cockatrice-kw-s1\build\CMakeCache.txt`), build only your test
  target(s) with `cmake --build build --target <target>`, and run
  `ctest --test-dir build -R "<target>|proto_numbers_test" --output-on-failure`. Do not run the full ctest.
- Test fixtures are made-up cards in Forge syntax; never copy Forge scripts into the repo.
- No slice here adds a protocol number. If you think you need one, stop: it belongs to the follow-up slice.
  Free numbers checked against base, #45 (GameCommand 1313, Response 1311, notices 20 and 22) and AF S3
  (ServerInfo_Game 25, GameCommand 1342, Response 1305), for the follow-ups to reserve in
  `proto-numbers.md` when they start: NoticeType 48 and up (15-19, 23-29, 32-34, 36-38, 40, 42 are reserved
  for other plans); GameCommand 1352 and up in the mana block (1314, 1320-1329, 1340, 1341 reserved);
  Response 1312 and up; ServerInfo_Card field 23 and up.

## 1. KW-S2a: granted keywords computed from the board

- Branch `keyword-statics`, worktree `C:\Users\Dan\projects\cockatrice-kw-s2a`, server / `commander-rules`.
- Goal: the compute half of KW-S2. A function that says which keywords the battlefield's
  `S:Mode$ Continuous | AddKeyword$` statics grant a card, derived from the live board on each call. Wiring it
  into `combatKeywordsOf` (two lines in `G/server_combat.cpp`, which #45 edits), the card field and the
  `checkStatic` unveto are KW-S2b, after #45 merges.
- Files (new): `G/server_keyword_statics.h`, `G/server_keyword_statics.cpp`, `M/keyword_statics_test.cpp`.
  List appends: `libcockatrice_network/libcockatrice/network/server/remote/CMakeLists.txt` (header after
  `game/server_mana.h`, source after `game/server_mana.cpp`), `M/CMakeLists.txt` (a `cockatrice_add_test`
  block copied from `card_eot_buffs_test`, inserted between the `stack_order_test` and `active_face_test`
  blocks so it does not sit where #45 or AF S3 insert).
- Do not edit: `G/server_combat.*`, `G/server_pt_statics.*`, `R/script_support.cpp`, `R/keyword_grant.*`,
  `R/valid_selector.*`, `G/server_rules_support.*`.
- API: `struct GrantedKeywords { QStringList keywords; bool unknown; }` and
  `GrantedKeywords grantedKeywordsOf(Server_Game *game, const rules::CardScriptLibrary &library, const Server_Card *card);`
  Walk every live player's table (`serverrules::livePlayers`), take each face-up permanent's face
  (`serverrules::faceOf`), parse each static with `rules::KeywordGrant::parse`, and match `grant.affected`
  against `serverrules::factsOf(library, card, youControl, isSource, sourceAttachedTo)` where "you" is the
  static's controller and `sourceAttachedTo` is true when the source's parent card is `card`. A grant that is
  `present` but not `supported()`, or a selector match of `Match::Unknown`, sets `unknown = true` and adds
  nothing (principle 4). Face-down sources and face-down subjects grant and receive nothing.
  `server_pt_statics.cpp` shows the same walk for P/T; copy its structure, do not refactor it.
- Tests (`keyword_statics_test`, modelled on `M/card_eot_buffs_test.cpp` and `M/server_test_helpers.h`):
  anthem-style `Affected$ Creature.YouCtrl` grants to your creatures and not an opponent's; `AffectedDefined$ Self`;
  Aura (`Enchanted`) and Equipment (`Equipped`) grant only to the attached card and stop when detached by a
  manual move; several keywords; an unsupported grant yields `unknown`; face-down source grants nothing;
  moving the source off the battlefield by hand removes the grant on the next call.
- Done: target builds, `keyword_statics_test` and `proto_numbers_test` pass, nothing outside the file list changed.
- Checklist: (1) nothing a player does changes; no caller yet. (2) no checks or refusals. (3) recomputed from the
  board on every call, no cache. (4) unsupported grants and unknown matches report `unknown`; coverage is
  unchanged until KW-S2b unvetoes `Continuous.AddKeyword`. (5) nothing to undo. (6) reads only face-up
  battlefield cards; output bounded by the board. (7) none.

## 2. CR-S2a: combat restriction issues computed from the board

- Branch `combat-restriction-issues`, worktree `C:\Users\Dan\projects\cockatrice-cr-s2a`, server / `commander-rules`.
- Goal: the compute half of CR-S2. Given the board and the declared attacks, return the advisory issues that
  combat-restriction statics imply. Calling it from `confirmCombat` / `declareAttacker` (in `G/server_combat.cpp`)
  and the `checkStatic` unveto are CR-S2b, after #45 merges.
- Files (new): `G/server_combat_restrictions.h`, `G/server_combat_restrictions.cpp`,
  `M/combat_restrictions_test.cpp`. List appends: remote `CMakeLists.txt` (header next to `game/server_combat.h`,
  source directly after `game/server_combat.cpp`), `M/CMakeLists.txt` (block inserted between the
  `player_order_test` and `commander_rules_test` blocks).
- Do not edit: `G/server_combat.*` (include `server_combat.h` read-only for `CombatAttack` and `CombatIssue`),
  `R/combat_restriction.*`, `R/script_support.cpp`.
- API: `QList<CombatIssue> combatRestrictionIssues(Server_Game *game, const rules::CardScriptLibrary &library, const QList<CombatAttack> &attacks, bool blockersDeclared);`
  For each face-up battlefield permanent parse its statics with `rules::CombatRestriction::parse`; skip any that
  is not `isSupported()`. Report: `CantAttack` when a declared attacker matches; `CantBlock` when a declared
  blocker matches; `CantBeBlocked` when the attacker matches and one of its blockers matches `blocker`;
  `BlockerCount` when `blockersDeclared` and the blocker count is outside min/max (0 blockers is always fine);
  `MustAttack` when attackers are declared and an untapped matching creature of the active player is not among
  them; `AttackCost` as a reminder issue naming the cost ("pay {cost} to attack with X"), never a check.
  `IgnoreDefender` produces nothing. Each issue names the card (`playerId`, `cardId`) and a short reason that
  names the source permanent. Cap the list at 25 issues and add one "N more" issue past that (principle 8).
- Tests (`combat_restrictions_test`, modelled on `M/combat_test.cpp`): one test per kind above, a static with a
  condition (`IsPresent$`) producing no issue, a face-down source producing no issue, the cap.
- Done: target builds, `combat_restrictions_test` and `proto_numbers_test` pass.
- Checklist: (1) declaring attackers and blockers is unchanged; no caller yet. (2) everything is an advisory
  `CombatIssue`; CR-S2b shows them through the existing `force` path on `Command_ConfirmCombat`. (3) computed
  from the board and the attack list passed in. (4) restrictions with conditions, `Target$`, or unsupported
  selectors are skipped; coverage unchanged until CR-S2b. (5) nothing to undo. (6) face-up battlefield only;
  capped at 25. (7) none (issues travel in the existing `ServerInfo_Combat.Issue`).

## 3. CMD-S2a: `IsCommander` selector

- Branch `is-commander-selector`, worktree `C:\Users\Dan\projects\cockatrice-cmd-s2a`, server / `commander-rules`.
- Goal: the selector half of CMD-S2. `ValidSelector` understands the `IsCommander` and `IsNotCommander`
  properties (as in `Creature.IsCommander+YouCtrl`, `Permanent.IsCommander+YouOwn`), answered from
  `Server_Card::isCommander()`. The `CountExpr` commander-cast-count half waits (it shares `R/count_expr.*`
  with AMT-S1).
- Files: `R/valid_selector.h` (add `bool commanderKnown = false; bool isCommander = false;` at the end of
  `CardFacts`, update the class comment), `R/valid_selector.cpp` (parse and `matchTerm`),
  `G/server_rules_support.cpp` (`factsOf` only: set both fields from `card->isCommander()`),
  `T/valid_selector_test.cpp`, and the two fixtures that list unsupported selectors if they mention
  `IsCommander` (grep `T/card_script_test.cpp` and `T/forge_coverage_test.cpp` first; #46 did the same for
  powerGE).
- Do not edit: `R/script_support.cpp`, `R/count_expr.*`, `G/server_card_effects.cpp`.
- Behaviour: `commanderKnown == false` gives `Match::Unknown` (rules-library callers that build `CardFacts` by
  hand, such as graveyard views, leave it false unless they know). First run
  `git grep -n "IsCommander" -- <forge cardsfolder>` if a Forge checkout is configured, to confirm the spellings
  in use; support only the plain property, and leave variants (`IsCommander+Other`, `CommanderOf`) unsupported
  unless they fall out of existing `+` handling.
- Tests (`valid_selector_test`): matches a commander, rejects a non-commander, Unknown when not known, combined
  with `YouCtrl` and `nonToken`, `IsNotCommander`, and the parse no longer lists it in `unsupported`.
  Also build and run `card_script_test` because the selector feeds `checkSupport`.
- Done: `valid_selector_test`, `card_script_test`, `proto_numbers_test` pass.
- Checklist: (1) unchanged. (2) no checks. (3) read from the card's own commander flag at call time. (4) other
  commander selectors stay unsupported and keep their `valid:` reason in forge-coverage. (5) nothing to undo.
  (6) commander designation is public; no fan-out. (7) none.

## 4. MANA-S3a: payment planner (rules half of PayCost v1)

- Branch `cost-payment-plan`, worktree `C:\Users\Dan\projects\cockatrice-mana-s3a`, server / `commander-rules`.
- Goal: the pure half of mana S3 (plan-mana-costs.md decisions 4 and 9). Given a parsed `rules::Cost`, a pool
  and the commander tax owed, say whether the payment is forced, needs a choice, or cannot be made, and what it
  takes from the pool. `Command_PayCost`, `CostPayer` in `G/server_mana.cpp`, `Response_PayCost` and the undo
  record are the server half, held until #45 and AF S3 merge (they share `server_abstract_participant`,
  `game_commands.proto`, `server_player.cpp`).
- Files (new): `R/cost_payment.h`, `R/cost_payment.cpp`, `T/cost_payment_test.cpp`. One-line list appends:
  `libcockatrice_rules/CMakeLists.txt` (header and source), `T/CMakeLists.txt`.
- Do not edit: `R/cost.*`, `R/cost_modifier.*`, `G/server_mana.*`.
- API (namespace `rules`): `struct ManaPool { int w, u, b, r, g, c; }` with `total()`;
  `struct PaymentChoice { ManaPool spend; int life = 0; }`;
  `struct PaymentPlan { enum Status { Forced, NeedsChoice, Insufficient, Unsupported } status; PaymentChoice payment; Cost effectiveCost; QStringList reasons; int shortfall = 0; bool needsTap = false; };`
  `PaymentPlan planPayment(const Cost &cost, const ManaPool &pool, int commanderTax, const QList<CostModifier> &modifiers = {});`
  and `QString checkPayment(const Cost &effectiveCost, const ManaPool &pool, const PaymentChoice &chosen);`
  (empty when the caller's chosen payment pays exactly the cost). Rules: add `commanderTax` as generic; apply
  `applyCostModifiers` when modifiers are passed; v1 pays what `Cost::unsupportedReasons()` allows (generic,
  WUBRG, C, two-colour hybrid, `T`, `PayLife<int>`); anything else returns `Unsupported` with those reasons.
  `Forced` only when coloured shards are fixed and the generic part can be paid one way (one mana type left, or
  the pool total equals the cost); otherwise `NeedsChoice` with nothing chosen. `C` shards need colourless mana;
  generic accepts any. `noCost` is `Unsupported` ("cost:no-cost").
- Tests (`cost_payment_test`, style of `T/cost_test.cpp`): exact pool forced; one colour only forced; two ways
  gives NeedsChoice; shortfall count; hybrid with one of the colours available; commander tax 2 and 4 added;
  `T` sets `needsTap`; `PayLife<2>` sets life; X, Phyrexian, Sac give Unsupported; a reduce modifier lowering
  generic; `checkPayment` accepts a valid choice and names the problem for overpay, underpay and wrong colour.
- Done: `cost_payment_test`, `cost_test`, `proto_numbers_test` pass.
- Checklist: (1) unchanged; no caller yet, pool counters stay hand-editable. (2) no refusals; the server half
  keeps `override`. (3) the pool is passed in from the six live counters, nothing stored. (4) unsupported
  costs return reasons already used by `Cost::unsupportedReasons()`. (5) nothing to undo here; the plan's
  `payment` is exactly what the server half records. (6) pool and tax are public; no fan-out. (7) none now;
  the server half should reserve GameCommand 1352 `Command_PayCost` and Response 1312 `Response_PayCost`.

## 5. REPL-S2a: parse graveyard and dies redirects

- Branch `replacement-redirect-spec`, worktree `C:\Users\Dan\projects\cockatrice-repl-s2a`, server / `commander-rules`.
- Goal: the parser half of replacement S2 (plan-replacement-effects.md S2): recognise the two redirect shapes,
  self "would die -> exile / hand / library" and global "graveyard -> exile" (Rest in Peace, Leyline of the
  Void shapes), and describe them on `ReplacementSpec`. The layer in the resolver is the server half, held for
  SEAM-S0, #45 and AF S3.
- Files: `R/replacement_spec.h`, `R/replacement_spec.cpp`, new `T/replacement_spec_test.cpp`, one line in
  `T/CMakeLists.txt`.
- Do not edit: `R/script_support.cpp`, `R/card_script.h`, `R/parsed_specs.*`, anything under `G/`.
- Hard constraint: `kind` stays `Unsupported` for these lines and `isApplied()` stays false. The server's
  `blockingReplacer` refuses automated moves next to an `Unsupported` replacement, and forge-coverage keeps the
  face manual; both must behave exactly as today. Add the description beside it:
  `struct Redirect { bool present = false; bool selfOnly = false; QString newDestination; int libraryPosition = 0; ValidSelector validCard; bool ownerFilterOpponent = false; QStringList reasons; bool supported() const; } redirect;`
  filled for `Event$ Moved | Destination$ Graveyard` lines whose `ReplaceWith$` SVar is a `DB$ ChangeZone` with
  `Defined$ ReplacedCard` and a fixed `Destination$`. Conditions, `Optional$`, `ValidLKI$` shapes the selector
  can't express, and extra parameters go into `redirect.reasons`.
- Tests (`replacement_spec_test`): self dies -> exile; self dies -> library top/bottom; global graveyard ->
  exile for all cards; opponent-only variant; a conditional line (reasons set, `supported()` false); an
  enters-tapped line and a damage line have `redirect.present == false`; for every fixture `kind`, `events`,
  `label` and `matchesMove` equal what they are on the base branch. Also run `card_script_test` (it has the
  existing replacement cases) and confirm it passes unchanged.
- Done: `replacement_spec_test`, `card_script_test`, `proto_numbers_test` pass; no behaviour change on the server.
- Checklist: (1) unchanged. (2) none. (3) parsed from the script each time (AF S3's cache will pick it up).
  (4) all of these stay manual and keep their `replacement:` reason. (5) nothing to undo. (6) no. (7) none.

## 6. TRIG-S3a: parse Phase triggers

- Branch `trigger-phase-spec`, worktree `C:\Users\Dan\projects\cockatrice-trig-s3a`, server / `commander-rules`.
- Goal: the parser half of trigger slice 3 (plan-trigger-types.md, "Phase" and "Player filters"). `TriggerSpec`
  describes `Mode$ Phase` triggers. Noting the Phase event in `setActivePhase` and offering it
  (`G/server_game.cpp`, `G/server_trigger_offers.cpp`, both edited by AF S3) is the server half.
- Files: `R/trigger_spec.h`, `R/trigger_spec.cpp`, `T/trigger_spec_test.cpp`.
- Do not edit: `R/script_support.cpp` (`checkTrigger`), `G/*`.
- Hard constraint: a Phase trigger must still report `trigger:Phase` in `unsupported`, so `supported()` and
  `matches()` stay false and `checkTrigger` keeps the face manual. (`checkTrigger` returns early for any mode
  other than ChangesZone, so dropping the reason would mark Phase triggers supported without checking their
  Execute$ chain.) Add next to it: `Event::Phase`; `int phase = -1` using the Cockatrice numbers Upkeep 1, Draw 2,
  Main1 3, BeginCombat 4, EndCombat 8, Main2 9, End of Turn 10 (Untap and Cleanup stay unparsed);
  `enum class PlayerFilter { Any, You, Opponent }` from `ValidPlayer$`; `bool phaseReady` true when the only
  thing keeping the trigger manual is the `trigger:Phase` gate itself; other parameters (`IsPresent$`,
  `PlayerTurn$`, `OpponentTurn$`, `TriggerZones$` other than Battlefield, anything unknown) add
  `trigger-param:Phase.<Key>` and clear `phaseReady`. Leave a one-line comment at the gate naming the server
  slice that removes it.
- Tests (`trigger_spec_test`): your upkeep; each player's upkeep; opponent's end step; each phase name maps to
  its number; Untap and Cleanup not ready; `IsPresent$` not ready with its reason; all existing ChangesZone
  cases unchanged; every Phase fixture has `supported() == false`.
- Done: `trigger_spec_test`, `card_script_test`, `proto_numbers_test` pass.
- Checklist: (1) unchanged. (2) none. (3) parsed from the script. (4) every Phase trigger stays manual with the
  same `trigger:Phase` reason. (5) nothing to undo. (6) no; the server half inherits the existing offer cap.
  (7) none.

## 7. WEB-NOTICES: log lines and toasts for the new server notices

- Branch `rules-notices-log`, worktree `C:\Users\Dan\projects\webatrice-notices`, webatrice / `main`.
- Goal: the client shows the notices the server now sends and the client ignores: `TRIGGER_FLOOD_CAPPED` 35,
  `EOT_BUFFS_CLEARED` 39, `SPELL_COUNTERED` 41, `ENTERED_TAPPED` 43, `MANA_ADDED` 44, `MANA_REFUSED` 45,
  `MANA_UNDONE` 46, `UNDO_MANA_FAILED` 47 (also `COMBAT_REFUSED` 21 if it has no line yet; check). Leave 20 and
  22 alone, they arrive with server #45.
- Files: `vendor/cockatrice` gitlink bumped to exactly 9eb0f48b6 (WEB-MANA-W1 bumps to the same commit, so the
  two changes are identical and merge cleanly; follow the earlier "chore(protocol): bump vendor/cockatrice"
  commits and run `npm run -w @cockatrice/sockatrice proto:generate`),
  `packages/datatrice/src/store/games/game.reducer.chat.ts` and its spec,
  `packages/webatrice/src/features/game/components/TurnBar/gameNoticePolicy.ts`, `GameNoticeHost.tsx` and their
  specs. If the strings go through i18n, put them in a component-level `*.i18n.json` and regenerate
  `i18n-default.json` with the repo script; #54 also regenerates that file, so the second to merge reruns it.
- Do not edit: any other `game.reducer*.ts`, `game.selectors.ts`, `types/enriched.ts`, `GameResponseImpl.ts`,
  `WebClientResponse.ts`, `Game.tsx`, anything under `arrows/`.
- Behaviour: each notice gets a log line in the existing style (see how `LETHAL_DAMAGE` and `RESOLVE_REFUSED`
  are formatted). Policy: 45 and 47 are actor-only warning toasts; 35 is a toast to everyone ("N more triggers
  were not offered; resolve them by hand"); the rest are log-only. Nothing is modal.
- Tests: reducer spec cases for each notice, policy spec for the three toasts. Run
  `npm run typecheck`, `npm run lint`, and vitest for the datatrice and webatrice packages limited to the
  touched specs, plus `npm run -w @cockatrice/webatrice i18n:check` if strings were added.
- Done: checks above pass; PR lists the notice numbers handled.
- Checklist: (1) unchanged; display only. (2) notices are advisory, shown next to the log or as a toast, never
  modal. (3) straight from the server event. (4) n/a. (5) n/a. (6) uses only fields the server already sent
  to this client; one line per notice. (7) none.

## 8. WEB-MANA-W1: server tap-for-mana

- Branch `server-tap-for-mana`, worktree `C:\Users\Dan\projects\webatrice-mana-w1`, webatrice / `main`.
- Goal: plan-mana-costs.md W1. In games with automated card effects, tapping a land asks the server first
  (`Command_TapForMana`, GameCommand ext 1350; `Response_TapForMana`, Response ext 1310), shows the server's
  options in the existing `ManaChoiceDialog` when it answers NeedsChoice, and falls back to today's client
  heuristic when the server refuses as unsupported. Adds "Undo mana" (`Command_UndoMana`, 1351).
- Files: `vendor/cockatrice` gitlink to exactly 9eb0f48b6 (same as WEB-NOTICES) plus proto regeneration;
  new `packages/sockatrice/src/commands/game/tapForMana.ts`, `undoMana.ts` (pattern: `undoResolve.ts`; the
  response is read in the command's own callback, as `resolveCard.ts` or `dumpZone.ts` do) and a new
  `tapForMana.spec.ts`; two export lines appended to `commands/game/index.ts` (#54 appends two lines there too:
  accepted barrel-list overlap); `packages/webatrice/src/features/game/components/ui/PlayerBoard/useLandTapMana.ts`
  and spec, `ManaChoiceDialog.tsx` only if it needs a prop for server-supplied options, `PlayerBoard.tsx` /
  `usePlayerSeat.tsx` only for the Undo mana control.
- Do not edit: `gameCommands.spec.ts`, `WebClientResponse.ts`, `GameResponseImpl.ts`, any `game.reducer*.ts`,
  `game.reducer.chat.ts` (WEB-NOTICES owns the mana log lines), `BattlefieldCardMenu.tsx`, `Game.tsx`.
- Behaviour: the pool counters update through the ordinary counter events the server already sends; the client
  keeps no pool of its own. A refusal that is not "unsupported" is left to the notice (45) and does nothing
  else. With automation off, or when the server lacks the command, behaviour is exactly today's.
- Tests: `tapForMana.spec.ts` (command encoding, Done / NeedsChoice / Refused handling),
  `useLandTapMana.spec.ts` (server-first in automated games, fallback on unsupported, untouched in manual
  games), `ManaChoiceDialog.spec.tsx` if changed. Run `npm run typecheck`, `npm run lint`, and vitest on the
  touched specs.
- Done: checks pass; manual tap in a non-automated game verified unchanged in the spec.
- Checklist: (1) tapping by hand and editing pool counters still work; the server path only adds the mana for
  you. (2) a server refusal never blocks the tap: the client falls back or leaves the land as the player set
  it. (3) pool comes from the server's counters. (4) abilities the server does not model fall back to the
  client heuristic. (5) Undo mana sends 1351; the server refuses it when the board moved on and notice 47 says
  so. (6) the option list comes only to the requester; nothing hidden is read. (7) none new (1350, 1351 and
  Response 1310 are already on the base).

## Overlap check inside the batch

| File | Slices | Kind |
|---|---|---|
| remote `CMakeLists.txt` | 1, 2 (and AF S3) | one-line list appends at different anchors |
| `M/CMakeLists.txt` | 1, 2 (and #45, AF S3) | test blocks at four different anchors |
| `libcockatrice_rules/CMakeLists.txt` | 4 (and AF S3) | one-line append |
| `T/CMakeLists.txt` | 4, 5 | one line each |
| `vendor/cockatrice` gitlink | 7, 8 | identical change |
| `commands/game/index.ts` | 8 (and #54) | barrel-list append |

`R/valid_selector.*` is edited only by slice 3 (1, 2, 5 and 6 read it; the new `CardFacts` fields default to
false). No slice edits HOT1, HOT2, any `.proto`, `docs/proto-registry.md`, `server_combat.*`,
`server_player.*`, `server_game.*`, `server_abstract_participant.*` or `server_trigger_offers.*`.

## Held and why

- SEAM-S0: already running (cockatrice-seam-s0 / effect-handler-seam).
- AMT-S1/S2/S3, ZONE-S2+, ATT-S2, MASS-S1+, Prompt S3/S4/S5, FX/ANIM/COPY/CTRL/FLOW: all add branches inside
  `CardEffectResolver::resolve()` or `supportedApis`; wait for SEAM-S0. (AMT-S1 has no parser half worth
  splitting: `CountExpr` already handles `SVar$` and `Count$Valid`; the work is in HOT1 and `numericParams`.)
- Replacement S2 server half (layer core): HOT1 planning plus `blockingReplacer` and
  `Server_Game::applyEnterReplacements`, both edited by AF S3. After SEAM-S0 and AF S3; uses slice 5.
- KW-S2b (wire into `combatKeywordsOf`, ServerInfo_Card field 23, `checkStatic` unveto) and CR-S2b (call from
  `confirmCombat`, unveto): `G/server_combat.cpp`, which #45 rewrites around line 8-20 and extends. After #45.
- Combat S4 (creature combat damage), combat S5/S6: after #45.
- CMD-S1 server hook: `G/server_player.cpp` (#45 edits it) and one NoticeType in `event_game_log_notice.proto`
  (#45 edits it). After #45; reserve NoticeType 48 then.
- Mana S3 server half (`Command_PayCost`, `CostPayer`, commander tax cast info): new GameCommand means
  `game_commands.proto`, `server_abstract_participant.*` and `server_player.cpp`, shared with #45 and AF S3.
  After both; uses slice 4. CM-S2 follows it.
- CMD-S2 CountExpr half (commander cast count): `R/count_expr.*`, kept free for AMT-S1.
- Trigger slice 3 server half: `G/server_trigger_offers.cpp` (`offerTriggers`) and `G/server_game.cpp`, edited
  by AF S3. After AF S3; uses slice 6. Trigger slices 4-6 follow.
- Stack S2 priority core, stack-effects S2 `Command_ActivateAbility`: new GameCommand, same shared files as
  mana S3; also `setActivePlayer` in `server_game.cpp`.
- Counters S4 advisory SBAs: dropped only by the cap of eight. Its compute half (new `G/server_sba.*` plus a
  test, notices 36-38 already reserved) is collision-free and is the first candidate when a slot opens.
- Coverage section for `K:` abilities (wave-3 open point): `checkSupport` in HOT2 and `script_support.h`;
  disjoint from SEAM-S0's functions but in its file, so after SEAM-S0.
- Webatrice AF W1 (active face wiring), EOT buff badge, named-counter pills: need card-model changes in
  datatrice `game.reducer.primitives.ts` / `types/enriched.ts`, which #54 edits. After #54.
- Webatrice combat W2 (blockers), `useValidTargets` hook, counterspell stack highlighting: `arrows/*`,
  `WebClientResponse.ts`, `GameResponseImpl.ts`, all in #54. After #54 (combat W2 also wants server #45 for
  damage).
- Webatrice AF W2 capability badge: needs AF S3 merged (ServerInfo_Game 25, command 1342, response 1305).
- Webatrice prompt W2: nothing to do now; W1 (#45, merged) already has `CardPickBody` for PICK_CARDS. Reopen
  with Prompt S3 (Scry/Surveil/Dig).
- Webatrice mana W2 (PayCost dialog): after mana S3 server half.

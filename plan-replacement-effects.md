# Plan: replacement effects (Forge `R:` lines)
Base: default branch at f832fcaf0 (PR #7). Paths: `rules/` = libcockatrice_rules/libcockatrice/rules,
`game/` = libcockatrice_network/libcockatrice/network/server/remote/game. Server-only PRs cut from commander-rules.
## 1. Measurements (forge cardsfolder, 34,482 files; my script splits 35,376 faces, the tool says 35,471)
- 1,753 `R:` lines on 1,691 faces (1,688 files). 1,491 of those faces are vetoed ONLY by `R:` (their `S:` lines
  pass today's checkStatic); 1,086 of the 1,491 have an `A:`/`T:` line. Tool baseline: 7,576 faces vetoed in all.
- By Event$: Moved 999, DamageDone 220, Untap 158, Counter 119, Draw 39 (+2 DrawCards), AddCounter 36,
  CreateToken 34, GainLife 21, BeginPhase 21, GameLoss 20, ProduceMana 18, TurnFaceUp 8, LifeReduced 8,
  Destroy 6, LoseMana 5, GameWin 5, BeginTurn 5, Transform 4, RollDice 4, Attached 3, 14 others at 1-2.
- By key: ReplaceWith 1349, ValidCard 1292, Destination 990, ReplacementResult 884 (Updated 879, Replaced 5),
  ActiveZones 670, Layer 320 (CantHappen 304, Copy 11, Control 4), ValidTarget 203, ValidStepTurnToController 156,
  ValidPlayer 147, ValidSource 132, ValidSA 119, Prevent 81, PreventionEffect 62, IsCombat 49, Origin 38,
  ValidLKI 32, IsPresent 29, ValidToken 27, AlwaysReplace 27, ValidCounterType 26, Skip 24, Optional 20.
- Moved: Destination Battlefield 899 / Graveyard 91; ValidCard Card.Self 898. ReplaceWith: ETBTapped 631,
  LandTapped 145, Exile 69, DBTap 46, DBExile 11.
- Classes (lines; faces un-vetoed cumulatively in this order, of the 1,491):
  A1 self enters tapped, unconditional 599 -> 568 | C3 outside the server's model (Counter, ProduceMana,
  LoseMana, GameLoss/Win, BeginPhase/Turn) 193 -> 695 | C1 self "doesn't untap" 43 -> 731 | B1 self
  to-graveyard redirect 46 -> 757 | A2 self enters tapped, conditional 134 -> 889 | D1 damage Prevent$ True
  72 -> 937 | B2 global to-graveyard 45 -> 970 | A3 tapped unless you pay 46 -> 1016 | A4 tapped + sub 21 ->
  1034 | B3 global ETB 53 -> 1074 | D2 damage ReplaceWith 148 -> 1209 | C2 untap of others 115 -> 1298.
- Not `R:` lines but the same feature: `K:etbCounter` 479 lines (not judged at all today), and 503 SVar-held
  replacements created by `Effect` (274 DamageDone fogs, 109 Moved) - those come with the Effect API, not here.
- Un-vetoing is an upper bound on gain: a tapland whose only ability is `AB$ Mana` still automates nothing; S0 reports the real gain.
## 2. Decisions
1. Where: the resolver already plans `Step`s before changing anything (CardEffectResolver::resolve). The layer
   rewrites planned events between planning and execution, so "refused resolve leaves the game as it was" holds.
   New `game/server_replacements.{h,cpp}`: `ReplacementLayer(game, library)` with `collect()` (scan face-up
   permanents on every table each resolve, no shadow state, same scan as today's `damageReplacer`) and
   `apply(RulesEvent&) -> QString refusal`. `Step` grows into `RulesEvent {kind: Move|Damage|LifeGain|LifeLoss|
   Draw|AddCounter|CreateToken, affected card/player, source, amount, origin, destination}`; Step::Life must stop
   conflating damage, loss and gain.
2. Rules side: new `rules/replacement_spec.{h,cpp}`: `ReplacementSpec::parse(face, ability)` -> kind (Inert,
   SelfEntersTapped, SelfDoesntUntap, MoveRedirect, PreventDamage, ModifyAmount, ..., Unsupported) + selectors +
   `unsupported` reasons. checkSupport and the server both call it, so the coverage count and the runtime agree.
3. Manual moves do NOT pass through the layer (no global redirect, prevention or doubling on hand-made moves or
   life edits). One exception, to confirm with the user because docs say "moving a card by hand never runs an
   effect": self enter-state (tapped, doesn't-untap, later counters) is applied when a card is moved by hand onto
   its mover's battlefield, in the same place etb-triggers offers triggers. Reason: no automated effect puts
   cards onto the battlefield yet, so otherwise 600 "supported" lines never apply anywhere; the desktop client
   already does this from `cipt`, and the move's `tapped` flag is OR-ed so it is idempotent. Strict alternative:
   classify A1 as supported and apply it only to automated entries (zero server code now).
4. Board guard (correctness fix, slice 0): today only DamageDone is guarded; a Wrath under Rest in Peace sends
   cards to graveyards. Generalise `damageReplacer` to `blockingReplacer(eventKinds)`: refuse the resolve, naming
   the card, when a face-up permanent has an Unsupported replacement whose Event$ matches an event the resolve
   would cause (Card.Self lines only count when that card is the one affected).
5. Applying (CR 614.15/616.1): per event, loop: applicable and not yet applied -> self-replacements first -> if
   one is left apply it -> if several are left and they commute (same kind: two redirects to exile, two
   prevent-all, two doublers) apply in any order -> otherwise the affected player/controller chooses. Until the
   prompt protocol (step 4) exists, the non-commuting case and `Optional$` refuse with "several replacement
   effects apply to X; resolve by hand". Each replacement applies once per event.
6. Inert class: events the server never causes (no counterspell API, mana, phase enforcement, or auto loss -
   LIFE_LETHAL is only a notice) do not veto. The list sits beside `supportedApis()` with a rule: adding `Counter`,
   `Mana` or phase automation must move that Event$ out of Inert in the same PR.
7. ETB replacements vs offered triggers (PR #9): in `Server_AbstractParticipant::processGameCommand`, call new
   `Server_Game::applyEnterReplacements(ges)` over `enteredCards` BEFORE `offerTriggers(ges)`, MOVE_CARD only, so
   the offer sees the final state and resolves/undos never re-apply. Conditions ("unless you control a Mountain")
   are evaluated excluding the entering card. An unsupported ETB replacement vetoes the face, so no offer is made.
8. Undo: rewritten steps are recorded as executed, so existing ResolveUndoStep kinds cover redirects
   (snapshot.destinationZone), changed life deltas and draw counts; fully prevented events record nothing. Add
   `ResolveRecord::appliedReplacements` (source name + line) only for the log. Enter-state from a manual move is
   not in any resolve record; the player untaps by hand. `undo()` moves bypass the layer.
9. Visibility: new `Event_GameLogNotice::REPLACEMENT_APPLIED` (card_name = source, reason = description).
## 3. Coverage tool (tests/rules/forge_coverage_test.cpp, rules/script_support.cpp)
- checkSupport: veto only when `ReplacementSpec` is Unsupported; reasons become `replacement:Moved.<what>`
  (e.g. `replacement:Moved.ReplaceWith.ChooseType`, `replacement-param:DamageDone.ValidSource`), still once per face.
- FaceSupport gains `vetoedByStatic` / `vetoedByReplacement`. Report adds: R lines total / applied / inert /
  unsupported per Event$; faces vetoed only by R:; faces un-vetoed that now have an automated ability.
- An R: line counts as supported only if every key is understood (or ignored via isIgnoredParam) and its
  ReplaceWith$ SVar body matches the recognised shape exactly; `K:etbCounter` is judged from slice 6 on.
## 4. Slices (priority = faces un-vetoed per unit of work)
- S0 Classify + guard + report. `replacement_spec`, checkSupport split, coverage section, Inert class (193 lines,
  ~127 faces), `blockingReplacer` for Move/Life/Draw. No new effects. Deps: none.
- S1 Self enters tapped, unconditional (599 lines, 568 faces) + self doesn't-untap via `AttrDoesntUntap` (43).
  `Server_Game::applyEnterReplacements`, hook in processGameCommand, notice type. Deps: PR #9 (`noteEntered`,
  `enteredCards`); decision 3 confirmed.
- S2 Layer core in the resolver: `RulesEvent`, `ReplacementLayer::apply`, commuting rule; self "would die ->
  exile/hand/library" (46) and global graveyard -> exile (45; ValidCard / ValidLKI / Origin via ValidSelector with
  owner facts), applied to Destroy, DestroyAll, ChangeZone and to the resolved spell's own stack -> graveyard
  move. Deps: S0. Commander redirect stays a notice.
- S3 Conditional enters tapped (134 lines, ~132 faces): `ConditionPresent$`/`ConditionCompare$` by counting
  ValidSelector matches; `ConditionCheckSVar$` needs `count_expr` from PR #8. Deps: S1, PR #8 for the SVar half.
- S4 Damage: Prevent$ True (72) and `ReplaceDamage | Amount$ N` at players; `IsCombat$ True` lines never apply to
  resolver damage, so they stop blocking; `damageReplacer` shrinks to Unsupported lines only. Creature targets
  (`ValidTarget$ Card.Self`, the bulk of D2's 148) wait for plan-creature-damage.md. Deps: S2.
- S5 Choice of order, `Optional$` (20), "tapped unless you pay N life" (46). Deps: prompt protocol (step 4), S1, S2.
- S6 Enters with counters: `K:etbCounter` (479), tapped + PutCounter sub (21), AddCounter +1/double (36).
  Deps: counters / P-T PR #8 (PutCounter effect), S1, S2.
- S7 Amount modifiers: GainLife double / redirect (21), Draw (39; most need prompts or hidden-zone review),
  CreateToken doublers (34). Deps: S2; prompts; token-effect branch for tokens.
- S8 Global ETB (53, "permanents opponents control enter tapped") and untap of other cards (115): only for
  automated entries, so after an effect can put cards onto the battlefield. Deps: S2, reanimate/token effects.
## 5. Tests, docs, risks
- tests/rules/card_script_test.cpp: ReplacementSpec per class, made-up fixtures only (never Forge scripts).
  tests/movecard_tests/card_effects_test.cpp: guard refusals, enter-tapped on a manual move and not on undo, wipe
  under a graveyard-to-exile permanent (incl. the spell itself) and its undo, commuting pair, refusing pair.
- docs/forge-rules.md: Decisions row "Replacements", amend "Resolving" for decision 3, update Known gaps.
- Owner is annotation-based: `YouOwn`/`OppOwn` need `ownerOf`. Untyped tokens give Match::Unknown -> refuse.
- Emblems / command-zone Effects (`ActiveZones$ Command`) are unseen: Unsupported. Split and transformed
  permanents (face unknown) are left out of `collect()`; refuse when one is the affected card.

## Decision (Dan, 2026-12-04)
Approved: self enter-state replacements (enters tapped, doesn't untap, later counters) apply on manual MOVE_CARD entry via Server_Game::applyEnterReplacements, before offerTriggers. Update forge-rules.md's 'moving by hand never runs an effect' line in S1.

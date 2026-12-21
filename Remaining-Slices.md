# Remaining Slices & Collaborator Pickup Guide

> **Status 2026-12-21:** the remaining engine work is now planned by shared mechanism on [[Mechanism-Slices]] (180 slices over 2,629 rules; 101 queued). Use that page for what to build next.

> **Status 2026-12-19:** almost every slice on this page has merged into `develop` since it was written. Live status and the next work are tracked in GitHub issues: [roadmap tracker #1897](https://github.com/Autotrice/autotrice/issues/1897) (sub-issues [#1894](https://github.com/Autotrice/autotrice/issues/1894) wiki refresh, [#1895](https://github.com/Autotrice/autotrice/issues/1895) T2 cast-undo leftover, [#1896](https://github.com/Autotrice/autotrice/issues/1896) next trains). Auth epic: [autotrice-web#316](https://github.com/Autotrice/autotrice-web/issues/316). Versioning: [autotrice-web#552](https://github.com/Autotrice/autotrice-web/issues/552), [#550](https://github.com/Autotrice/autotrice-web/issues/550).

> **Updated:** 2026-12-17 against `Autotrice/autotrice` (`commander-rules` `95cb3d6bb`, PR `#1677`, **`80.8%`** full / `28,667 / 35,471` faces) and `Autotrice/autotrice-web` (`main`). See [[Coverage-Overview]] and [[Roadmap]] for high-level stats, [[Still-Manual]] for silent gameplay gaps, [[remaining-blockers-full]] for the raw blocker-tag breakdown, and [[deck-audit]] for priority Commander decks.

The automated `overnight-queue.json` pending backlog has been dequeued so human collaborators can pick up remaining slices directly via normal feature-branch PRs.

---

## Collaborator Quick-Start & Guardrails

- **Repositories & base branches:**
  - **C++ rules/server:** `Autotrice/autotrice` — target base **`commander-rules`**
  - **Web client:** `Autotrice/autotrice-web` — target base **`main`**
- **Path shorthands:**
  - `R/` = `libcockatrice_rules/libcockatrice/rules/`
  - `G/` = `libcockatrice_network/libcockatrice/network/server/remote/game/`
  - `W/` = `packages/webatrice/src/features/game/`
- **Rules engineering invariants:**
  1. **Generic Forge rules only:** never branch on a card name; keep unsupported forms refused with `gaplog::recordGap` and a clear human-readable reason.
  2. **End-to-end slices:** finish each supported form across parser (`R/`), server resolve (`G/`), and symmetric undo (`undoResolve` / `Command_UndoResolve`) rather than shipping a parser-only stub.
  3. **Check current `commander-rules` first:** verify the live code before writing and skip any form that already works (`autotrice#1666` `P2b`, `#1674` `R3b2`, and `#1675` `R4a` are all merged on `commander-rules`).
  4. **Test placement:** put new tests in focused `tests/rules/*_spec_test.cpp` and `tests/movecard_tests/*_test.cpp` files. Never append to frozen `card_effects_test.cpp` or `card_script_test.cpp`.
  5. **Generated/forbidden files:** never hand-edit or commit `docs/forge-coverage.md` (`regen-coverage.sh` regenerates it in dedicated docs PRs).
  6. **Commit discipline:** never include `Co-Authored-By` or `Generated with` trailers; keep edits scoped to your slice's files.
- **Parallelism across trains:**
  - Trains `P`, `Q`, `R`, `S`, `T`, and `U` have disjoint subsystem file lanes so separate collaborators can work in parallel with minimal conflicts.
  - **Shared hub files** (`R/script_support.cpp`, `G/server_card_effects.cpp`, `G/server_rules_support.cpp`, `G/server_player.*`, `G/server_abstract_player.*`, `G/server_abstract_participant.*`, `G/server_game.*`) may be touched by multiple slices and are straightforward to rebase.

---

## 1. Open PRs Ready to Review / Unstick

| Repo & PR | Slice / Title | State | What Is Needed |
|---|---|---|---|
| `autotrice#1650` | `fix-base-red-rest-20261217` — Fix remaining stale tests from `#1641` (batches 1–2) | Draft, `CONFLICTING` | Rebase onto `commander-rules`, verify the affected test targets pass, and mark ready for review. |
| `autotrice#1678` | `smtp-registration-email` — Registration e-mail: Autotrice wording and Google Workspace setup (`#771`) | Open, `MERGEABLE` | Review email template / config changes and merge. |
| `webatrice#389` | `fix(game): get the Web Tests baseline green` | Open, `MERGEABLE` | Review and merge to keep `main` Web Tests green. |
| `webatrice#388` | `Sort hand by type without an imported card database` (`#1227`) | Open, `MERGEABLE` | Review, run Vitest/`typecheck`/`lint`, and merge. |
| `webatrice#387` | `Show emblems and lasting effects in the turn bar` (`#1225`) | Open, `MERGEABLE` | Review, run Vitest/`typecheck`/`lint`, and merge. |

---

## 2. Ready-to-Implement C++ Engine Slices (`commander-rules`)

### Train Q — `ChangeZone` & Selectors

#### `Q2a` (`train-q2a-changezone-definedplayer-chooser`)
- **Dependencies:** none (`Q1a`, `DR2a`, `ZO1`, `R1b` are merged).
- **Expected files:** `R/effects/zone.cpp`, `R/effects/zone_all.cpp`, `R/zone_move_spec.cpp`, `G/effects/zone_handler.cpp`, `G/effects/zone_all_handler.cpp`, `R/script_support.cpp` *(do not edit `library_search.*` — Train T owns those)*.
- **Exact scope (in order):**
  1. `ChangeZoneAll` `Defined$ TargetedController | Targeted | ParentTarget | TriggeredCardOwner | TriggeredCardController | TriggeredDefendingPlayer` (`24` cards: *Counterbore*, *Eradicate*, *Declaration in Stone*, *Lobotomy*, *Emrakul, the Aeons Torn*): extend `zone_all.cpp` (~L107) and `zone_all_handler.cpp` to resolve the player from the link's target or trigger record (`script_support` chain visibility), while keeping `ValidTgts` on the same link refused.
  2. `ChangeZone` `DefinedPlayer$ Targeted | TargetedOwner | TriggeredTarget` with `Imprint$` or `RememberChanged$` on another player's hidden pick (`16` cards: *Arcane Artisan*, *Bend Mortal Limits*, *Knowledge Exploitation*, *Fear of Ridicule*, *Unmoored Ego*): extend `definedPlayerReasons` (`zone.cpp` ~L293) and `playerTargetPickReasons`, imprinting/remembering the picked cards on the source after the pick is revealed.
  3. Multi-zone picks `Origin$ Hand,Graveyard` / `Graveyard,Hand,Library` with `Chooser$ You` and `DefinedPlayer$ Targeted` (`7` cards: *Agonizing Remorse*, *Memoricide*, *Ancient Vendetta*, *Never Happened*, *Memory Leak*).
  4. **Out of scope:** leave `Chooser$ ChosenPlayer/Opponent` on exile origins and `Sideboard` origins refused; list any needed `library_search.*` follow-ups separately.
- **Notes & gotchas:** previously stopped only due to a transient Windows CMake/Ninja generate failure (`ninja.exe -t restat build.ninja` exit `0xc0000142` + 250-char `CMAKE_OBJECT_PATH_MAX` warning from a long worktree directory name). Use a short worktree folder name on Windows.
- **Verification:** `tests/rules/` spec tests + `tests/movecard_tests/` server resolve/undo tests for all three forms + `gap_guard_test`.

#### `Q2b` (`train-q2b-changezone-library-hidden`)
- **Dependencies:** `Q2a`.
- **Expected files:** `R/effects/zone.cpp`, `R/zone_move_spec.cpp`, `G/effects/zone_handler.cpp` *(do not edit `library_search.*`)*.
- **Exact scope (in order):**
  1. `Defined$ TopOfLibrary | Remembered | ChosenCard | Imprinted` with `Origin$ Library` (`38` cards: *Domri Rade*, *Frost Augur*, *Break Out*, *Archghoul of Thraben*, *Planar Genesis*): add the Library origin branch in `checkChangeZoneDefined` (`zone.cpp` ~L987–1030) and `zone_handler.cpp` for `Hand`, `Graveyard`, `Exile`, `Battlefield`, and `Library` destinations, revealing per `Hidden$`/`NoReveal$` semantics.
  2. Untargeted two-zone picks of the caster's own zones `Origin$ Hand,Graveyard | Library,Graveyard | Hand,Library` without `DefinedPlayer`/`Chooser` (`22` cards: *Dakkon, Shadow Slayer*, *Danitha, Benalia's Hope*, *Bruna, Light of Alabaster*, *Verdant Crescendo*, *Doomsday*): single pick across both zones, showing hidden-zone cards only to the chooser.
  3. **Out of scope:** `Sideboard` wish origins (`16` cards — Commander has no sideboard).
- **Verification:** focused spec + movecard resolve/visibility/undo tests + `gap_guard_test`.

#### `Q2c` (`train-q2c-changezone-origins-facedown`)
- **Dependencies:** `Q2b`.
- **Expected files:** `R/effects/zone.cpp`, `R/zone_move_spec.cpp`, `G/effects/zone_handler.cpp`, `G/server_card_effects.cpp`.
- **Exact scope (in order):**
  1. `DB$ ChangeZone | Defined$ Self | Origin$ Command | Destination$ Exile` inside an `Effect`'s SVars (`44` cards: *Agyrem*, *Blinding Beam*, *Calix, Destiny's Hand*, *Captain's Maneuver*, *Sizzling Soloist*): map it to removing that Effect record in one undo unit (`zone.cpp` ~L1013).
  2. `ExileFaceDown$ True` from `Hand`, `Library`, or `TopOfLibrary` (`24` cards: *Bane Alley Broker*, *Gustha's Scepter*, *Hoarding Broodlord*, *Intet, the Dreamer*, *Knowledge Vault*): exile face-down using existing face-down card state, visible to its owner only.
  3. **Out of scope:** keep non-Self `Defined$` hand moves (`10` cards) and remaining `Exile`/`Graveyard` origin shapes refused.
- **Verification:** focused spec + movecard Effect-removal/face-down-visibility/undo tests + `gap_guard_test`.

#### `Q2d` (`train-q2d-changezone-control-counters-attach`)
- **Dependencies:** `Q2c`.
- **Expected files:** `R/effects/zone.cpp`, `R/etb_counter.{h,cpp}`, `G/effects/zone_handler.cpp`, `G/server_etb_counters.{h,cpp}`.
- **Exact scope (in order):**
  1. `AttachedTo$ Self | Creature.YouCtrl | ChosenCard | Targeted | ParentTarget | DelayTriggerRememberedLKI` (`27` cards: *Bruna, Light of Alabaster*, *Nomad Mythmaker*, *Boonweaver Giant*, *Gift of Immortality*, *Cass, Hand of Vengeance*; `attachedToReasons` in `zone.cpp` ~L201–237).
  2. `GainControl$ True` with `Origin$ Library | Exile | Hand` onto the caster's battlefield (`24` cards: *Acquire*, *Bribery*, *Dichotomancy*, *Ashiok, Nightmare Weaver*, *Clone Shell*).
  3. `WithCountersType$` when `Destination$ Exile` (`TIME`, `MEMORY`, `HIT` counters; `20` cards: *Alaundo the Seer*, *Amy's Home*, *Etrata, the Silencer*, *Hex*, *Kellan's Companion*, *Ertai's Meddling*).
  4. **Out of scope:** [[Still-Manual]] L212's decayed/exalted counters on graveyard returns match 0 `ChangeZone` scripts today — do not build them.
- **Verification:** focused spec + movecard attach/control/exile-counter/undo tests + `gap_guard_test`.

#### `Q1b-rest` (`train-q1b-valid-negated-and-shares-rest`)
- **Dependencies:** none (`#1646` landed `firstTurnControlled` and `TriggeredCardLKICopy` shares; `#1661` released `effect_support.*`).
- **Expected files:** `R/valid_selector.{h,cpp}`, `R/script_support.cpp`, `G/server_rules_support.cpp`, `G/effect_support.{h,cpp}`.
- **Exact scope:** remaining `12` cards (*Eye of Singularity*, *Geralf, the Fleshwright*, *Shared Animosity*, *Martial Impetus*, *Mondassian Colony Ship*) using `TriggeredCard`, `TriggeredAttacker`, `TriggeredNewCard`, and `TriggeredTarget` as `ValidSelector` properties inside an offered trigger's resolution. Pass the candidate card through `applyTriggeredTargetFacts` in `G/effect_support.{h,cpp}` so it can be compared against the offered trigger's event record at resolve time.
- **Verification:** selector spec tests + trigger-resolve & undo tests + `gap_guard_test`.

---

### Train R — `Play` & `Effect` Continuations

#### `R3b2-rest` (`train-r3b2-play-effect-links-rest`)
- **Dependencies:** none (`PR #1674` merged).
- **Expected files:** `R/effects/play.cpp`, `G/effects/play_handler.cpp`, `G/server_play_permissions.cpp`.
- **Exact scope (leftover from `PR #1674`):**
  1. Remaining `Play` `Controller$` shapes — pool/copy/targeted casts by another player (`15` cards: *Allure of the Unknown*, *Audacious Swap*, *Knowledge Pool*).
  2. Remaining general `Play` `Valid$` zone-pool forms not covered in `#1674` (`23` cards: *Alaundo the Seer*, *Arcane Savant*, *Ashiok, Nightmare Muse*).
- **Notes:** check `play.cpp` and `play_handler.cpp` post-`#1674` first so only missing forms are added; route casts through the standard cast path with symmetric undo.
- **Verification:** focused spec + movecard cast-permission/undo tests + `gap_guard_test`.

#### `R4a-rest` (`train-r4a-effect-chosen-number-boon-exile-on-moved-rest`)
- **Dependencies:** none (`PR #1675` merged).
- **Expected files:** `R/effects/effect_static.{h,cpp}`, `G/effects/effect_static_handler.cpp`, `G/server_effect_statics.{h,cpp}`.
- **Exact scope (leftover from `PR #1675`):**
  1. `Effect` `Boon$ True` (`21` cards: *Arcane Archery*, *Champions of Tyr*, *Dunbarrow Revivalist*): one-shot delayed trigger that removes the `Effect` record after it fires once.
  2. `ExileOnMoved$ Stack` and `ExileOnMoved` where the `Effect` remembered nothing itself (`25` cards: *Boreal Outrider*, *Dire Fleet Daredevil*, *Communal Brewing*): end the `Effect` when the remembered spell/card leaves the tracked zone, restoring cleanly on undo.
- **Verification:** focused spec + movecard Boon/ExileOnMoved/undo tests + `gap_guard_test`.

#### `P2b-rest` (`train-p2b-expr-token-and-memory-counts-rest`)
- **Dependencies:** none (`PR #1666` merged at `d0daa8b14`, partial: only `TriggerCount$Result` and `TriggerCount$ScryNum` landed; merged by hand after the reviewer returned an empty REQUEST_CHANGES).
- **Expected files:** `R/count_expr.{h,cpp}`, `R/script_support.h`, board-view fill sites for resolve, cost-payment path for exile-from-graveyard.
- **Exact scope (leftover from `PR #1666`):**
  1. `Count$Imprinted` (`3` cards: *Grizzled Huntmaster*, *Oblivious Bookworm*, *Unexpected Conversion*): add a `BoardView` imprinted-cards field filled at every resolve board-build site (`Server_Card::getImprintedCards` exists), plus `Imprinted$CardManaCost`-style facts.
  2. `Exiled$Card*` (`11` cards: *Corpse Explosion*, *Dread Defiler*, *Effluence Devourer*): `paidExiled` cost memory beside `paidSacrificed`/`paidDiscarded` for exile-from-graveyard costs on abilities and spells.
  3. `ExcessSVar` on DealDamage (`24` cards; overlaps `S4c1` excess damage, coordinate with it).
  4. `TriggerObjectsAttackers$Valid <filter>` (`2` cards): the attack offer must carry the attackers, not just a count.
  5. `Count$Emerged` (`1` card: *Adipose Offspring*) and the remaining `Token.TokenAmount` heads; `TriggerCount$Result` on `RolledDieOnce`.
- **Verification:** focused count_expr spec + movecard resolve/undo tests + `gap_guard_test`.

---

### Train S — Replacements & Damage/Fight

#### `S2a1` (`train-s2a1-replacement-moved`)
- **Dependencies:** none (`autotrice#1666` `P2b` merged into `commander-rules` at `d0daa8b14`).
- **Expected files:** `R/replacement_spec.{h,cpp}`, `G/effect_support.{h,cpp}`, `G/effects/replacement_body.{h,cpp}`, `G/server_player.cpp`.
- **Exact scope (in order):** `Event$ Moved` lines whose `ReplaceWith$` body redirects the move elsewhere:
  1. `Moved.Exile` (`21` cards: *Abandoned Sarcophagus*, *Containment Priest*, *Cosmic Intervention*, *Darigaaz Reincarnated*).
  2. `Moved.DBExile` (`11`: *Frostwielder*, *Hallowed Moonlight*, *Incendiary Oracle*, *Kumano's Blessing*) and `Moved.MoveExile` / `ReplaceExile` / `ExileCreature` / `JayaMoveExile` (`11`: *Glimpse the Cosmos*, *Feather, the Redeemed*, *Lilah, Undefeated Slickshot*).
  3. `Moved.DBShuffle` / `MoveLibrary` (`8`: *Blightsteel Colossus*, *Darksteel Colossus*, *Legacy Weapon*, *Quintorius, Loremaster*).
- **Implementation notes:** parse `DB$ ChangeZone` to Exile/Library (+ optional `RememberChanged`/`Shuffle`) into move redirects applied by `moveVerdict` (`G/effect_support.cpp` `firstBlocker`/`moveVerdict`) for both resolve moves and manual moves. Order multi-replacement choices per CR 616.1 (`design-f2-replacement-order.md`); undo restores original zone and any remembered card; any other link stays refused.
- **Verification:** replacement spec + redirect/manual-move/ordering/undo tests + `gap_guard_test`.

#### `S2a2` (`train-s2a2-replacement-moved-structural`)
- **Dependencies:** `S2a1`.
- **Expected files:** `R/replacement_spec.{h,cpp}`, `G/effects/replacement_body.cpp`, `G/server_enter_event.{h,cpp}`.
- **Exact scope (in order):** `Event$ Moved` lines into the battlefield modifying how the card enters (CR 614.1c, 614.12):
  1. Enter tapped bodies `Moved.ETBTapped` / `LandTapped` (`16` cards: *Ashling's Prerogative*, *Due Respect*, *Edgar, Master Machinist*, *Captivating Crossroads*).
  2. Pay-or-else on entering `Moved.PayBeforeETB` / `SurpriseETB` (`13` cards: *Balduvian Trading Post*, *Heart of Yavimaya*, *Kjeldoran Outpost*, *Loxodon Smiter*, *Obstinate Baloth*) via the enter prompt queue.
  3. Counter bodies `Moved.DBPutP1P1` / `AddExtraCounter` / `ETBCounter` (`14` cards: *Communal Brewing*, *Runadi, Behemoth Caller*, *Arlinn, the Pack's Hope*, *Gluttonous Hellkite*).
  4. `Moved.DoDay` (`10` cards: *Brimstone Vandal*, *Celestus Sanctifier*, *Firmament Sage*): becomes day as the card enters if it is neither day nor night.
- **Out of scope:** 1–4 card SVar tails stay refused.
- **Verification:** replacement spec + `server_enter_event` prompt/counter/day/undo tests + `gap_guard_test`.

#### `S2b` (`train-s2b-replacement-damagedone`)
- **Dependencies:** `S2a2`.
- **Expected files:** `R/replacement_spec.{h,cpp}`, `G/effects/replacement_body.{h,cpp}`, `G/effects/replacement_order.h`, `G/effects/deal_damage_arm.cpp`, `G/server_card_effects.cpp` *(must not edit `G/effect_support.*`)*.
- **Exact scope (in order):** `replacement:DamageDone.<SVar>`:
  1. Redirect damage to this permanent instead: `SelflessDmg` (`15`: *Aegis of Honor*, *Beacon of Destiny*, *Eye for an Eye*, *Glarecaster*), `EnKorDmg` (`6`: *Lancers en-Kor*, *Nomads en-Kor*, *Shaman en-Kor*), `DmgSelf` / `DmgMe` / `DamageEventDmg` (`9`: *Kjeldoran Royal Guard*, *Shield Dancer*, *Heroic Sacrifice*, *Martyrdom*).
  2. Double damage `DmgTwice` (`12`: *Bitter Feud*, *Curse of Bloodletting*, *Desperate Gambit*, *Goblin Goliath*).
- **Implementation notes:** read `DB$ DealDamage` (`DamageSource$ ReplacedSource`, `NumDmg$` from replaced amount, `Defined$ Self` or doubled) as a `DamageBodyLine` variant and execute it for non-combat resolve damage (`deal_damage_arm`) through `planReplacementBody`; keep combat refusing when two sources hit simultaneously (`design-f2-replacement-order.md`). Preserve CR 615 / 616.1 ordering with `RX1`–`RX3` shields; symmetric undo. Leave other `DamageDone` bodies (`Counters`, `Prevent`, `DBReplace`, etc.) refused.
- **Verification:** replacement spec + resolve/ordering/undo tests + `gap_guard_test`.

#### `S2c` (`train-s2c-replacement-remembered-draw-counter`)
- **Dependencies:** `S2b`.
- **Expected files:** `R/replacement_spec.{h,cpp}`, `G/effect_support.cpp`, `G/effects/deal_damage_arm.cpp`, `G/effects/prevent_damage_handler.cpp`, `G/server_enter_event.cpp`, `G/server_card_effects.cpp`.
- **Exact scope (in order):**
  1. `replacement:Counter` (`17` cards: *Banefire*, *Demonfire*, *Dragonlord's Prerogative*, *Cunning Nightbonder*, *Autumn's Veil*, *Determined*): `Event$ Counter | Layer$ CantHappen` lines with `CheckSVar$`/`SVarCompare$`, `ValidCause$`, `wasCastByYou`/flash selectors, or an `Effect` host; read into `SelfCantBeCountered`/`GrantedCantBeCountered` judged when the counter resolves (CR 101.2).
  2. Silent: `NoPrevention$ True` on `DealDamage` (`13` cards, [[Still-Manual]] L492, CR 615.12): shields and prevention effects must not reduce that damage.
  3. Silent: enter-tapped prompts (shocklands pay 2 life, reveal-a-card) that time out or are superseded by another resolve (~30 cards, [[Still-Manual]] L478): default to entering tapped with symmetric undo.
- **Note:** `replacement:remembered` (Effect-hosted static lines in Train R) and single-card `replacement:Draw.<SVar>` bodies remain excluded.
- **Verification:** spec + counter/no-prevention/timeout-tapped/undo tests + `gap_guard_test`.

#### `S4c1` (`train-s4c1-damage-excess-and-fight-keywords`)
- **Dependencies:** `S2c`.
- **Expected files:** `R/effects/fight.cpp`, `G/effects/fight_handler.cpp`, `G/effects/deal_damage_arm.cpp`, `G/effects/each_damage_handler.cpp`, `G/effects/damage_counter_removal.{h,cpp}`, `R/script_support.cpp`, `G/server_card_effects.cpp`.
- **Exact scope (in order):**
  1. `DealDamage` `ExcessSVar` / `ExcessSVarCondition` / `ExcessDamage` (`28` cards: *Archaic's Agony*, *Bolg of the North*, *Bottle-Cap Blast*, *Flame Spill*, *Lacerate Flesh*): compute excess damage beyond lethal (CR 120.4a: toughness minus damage, or loyalty/defense) and expose it to later links.
  2. Silent: `Fight`, `DealDamage`, `DamageAll`, and `DamageSource$` forms currently refuse when a fighter or source has printed Lifelink, Infect, Wither, or Deathtouch (~25+ cards, [[Still-Manual]] L227): apply them identically to combat damage (CR 702.15, 702.90, 702.80, 702.2).
  3. Silent: `Fight` and `EachDamage` into creatures that remove +1/+1 counters instead of taking damage (`13` cards, [[Still-Manual]] L515: Phantom creatures, *Oathsworn Knight*): route through `damage_counter_removal` like `DealDamage`. Symmetric undo for damage, life, and counters.
- **Verification:** focused spec + movecard excess/keyword-damage/counter-removal/undo tests + `gap_guard_test`.

---

### Cleanup / Audit Verification

#### `E1-rest2` (`train-e1-valid-player-you-rest2`)
- **Dependencies:** none (`PR #1398` merged).
- **Expected files:** `R/valid_selector.{h,cpp}`, `R/player_spec.{h,cpp}`, `R/script_support.cpp`, `G/server_rules_support.cpp` *(plus target handlers if still missing `valid:Player`)*.
- **Exact scope:** inspect `commander-rules` first; confirm how much of these leftovers still exists after `PR #1398` and Trains 2–3:
  1. Player-target path in PutCounter / RemoveCounter / Pump / Destroy / ChangeZone / Counter for `valid:Player` (`checkTargets`).
  2. `ControlledBy Spawner>...` (spawning trigger event carried onto delayed triggers) and the `valid:You` / `trigger-valid:ValidTarget.You` player path.
  3. Server-level resolve tests for `ControlledBy TargetedController | ChosenPlayer | ParentTarget`.
- **Verification:** close as done if already landed cleanly, or ship targeted fixes + server tests.

---

## 3. Items Needing Re-Scope, Coverage Probe, or Prerequisites First

These slices were quarantined with real structural blockers and should **not** be started verbatim until re-checked against `commander-rules` (ideally after running `regen-coverage.sh`):

| Slice | Current Blocker & What Must Happen First |
|---|---|
| `N2-rest` (`NameCard` spells) | Already got `TargetedPlayer$CardsIn...` via `PR #1661` (`P2a`), but still needs targeted hidden-zone `DefinedPlayer$`/`Chooser$` and multi-origin `ChangeZone` (`Q2a` → `Q2b` → `Q2c`). Pick up after `Q2c` lands. |
| `H4b` (`BranchConditionSVar`) | Quarantined Dec 16 waiting on `alt-cost-paid` (`5` cards) and mana-color/source-per-cast (`2` cards); `PR #1579` (`CS3`) later merged cost-paid facts. Re-check if those `7` cards now wire cleanly; leave `foretold`, `starting player`, `Ring level`, `intensity`, and `sneak` out until their mechanics exist. |
| `J2b` (`Continuous` conditions/`EffectZone`) | Quarantined for graveyard/stack/command-zone statics; `PR #1651` (`R2a3`) and `#1658`/`#1663` (`R2b`) subsequently landed stack, graveyard, and hand grants. Re-check whether only command-zone statics remain before writing any new slice. |
| `E6-rest` (`NameCard` ETB/free-text) | Webatrice `U2` (`PICK_TEXT` prompt UI, `#385`) is now merged, so the remaining prerequisite is the **protocol + server** side: text field on `Command_PromptResponse`, `PICK_TEXT` handling in `Server_Player::cmdPromptResponse` / `Server_Game::fillPrompt`, and card-DB name validation (`choose.cpp`, `choose_handler.cpp`, `server_card.*`). |
| `I2-rest` (`ReduceCost` player counters) | Only `1` card left (*Lumbering Megasloth* player-counter count), which belongs in `R/count_expr.{h,cpp}` rather than `cost_modifier.*`. Add `count_expr.*` to scope or drop into the long tail. |
| `F3-8` (`DelayedTrigger.RememberObjects`) | Spec targeted `ChangesZone` (`0` cards). Rewrite spec around the `5` actual `Phase`-mode `DelayedTrigger.RememberObjects$ TriggeredCardLKICopy` cards — first verifying whether `PR #1657`/`#1662` (`P3c`) already handled them. |
| `DR2j-rest` (`ImmediateTrigger.RememberObjects`) | Remaining forms (`Sacrificed`, `Discarded`, `ChosenCard`, player-valued, `ReplacedSource`) have `0` sole-blocked cards and require unbuilt features (sacrifice LKI inside reflexive triggers, `RepeatEach` players, `DelayTriggerRemembered`, replacement source). Skip unless coverage shows sole blockers after regen. |
| `P3b` (`*.Static` triggers) | Probe showed most `Static$ True` tags echo other blockers (freeing only ~1 card without new replacement machinery). Re-run a coverage probe on `commander-rules` first and re-scope only real sole blockers. |

---

## 4. Train T — Silent Runtime Quality & Standalone Mechanics (`commander-rules`)

Independent lane covering high-impact runtime bugs and self-contained Commander mechanics (`T1b` and `T6` already merged):

| ID | Focus | Scope & Notes | Candidate Files |
|---|---|---|---|
| `T1a` | Combat correctness | Read layer-computed effective types in `server_combat.cpp` instead of printed `typesOf` ([[Still-Manual]] L518–519); support commander combat **Infect** (L525); fix `cmdDealCombatDamage` returning `COMBAT_REFUSED` while a damage choice is open (L517). | `G/server_combat.*`, `G/server_combat_restrictions.*`, `R/combat_restriction.*`, `G/server_sba.*` |
| `T2` | Cross-player casting, theft & undo | Fix stolen-card cast triggers, storm count, cast-restriction notices, cast-mode choices, and cross-player cast undo (L509–510); track control-change undo by card object ID instead of table position (L520); fix Madness/exile cast triggers (L12–18). | `G/server_abstract_player.*`, `G/server_player.*`, `G/server_card_effects.cpp`, `G/effects/gain_control_handler.cpp` |
| `T3` | `Partner with` ETB tutor | Automate `Partner with` ETB library search & reveal (`~52` faces, L116 — *Pir/Toothy*, *Brallin/Shabraz*, *Zndrsplt/Okaun*). | `R/commander_pairing.*`, `R/effects/library_search.cpp`, `G/effects/library_search_handler.cpp`, `G/server_enter_event.*` |
| `T4` | Targeted Venture / Undercity | Support targeted dungeon rooms & Undercity/Initiative-only dungeons (`~45` faces, L210). | `R/effects/venture.cpp`, `G/effects/venture_handler.cpp`, `R/target_spec.*` |
| `T5` | Double-faced Sagas | Support double-faced Saga final-chapter exile-and-return transformed (`~42` faces, L240). | `R/saga_spec.*`, `G/server_saga.*`, `G/effects/zone_handler.cpp` |

---

## 5. Train U — Webatrice Client Slices (`webatrice`, base `main`)

After merging/resolving `#387`–`#389` (`U2` already merged as `webatrice#385`):

| ID | Slug | Scope | Dependencies |
|---|---|---|---|
| `U1` | `web-mana-x-and-restricted-tooltips` | Storage-land X picker in Web mana dialog (`~14` faces, [[Still-Manual]] L465) + restricted-mana pool tooltips (L522). | None |
| `U3` | `web-cost-panel` *(ux-polish W7)* | Consolidate `CastManaDialog`, `PayCostDialog`, and stack menu `"Pay cost…"`: clicking `"Activate"` always sends `pay_cost`, opening one shared panel for `NeedsChoice`/`Insufficient` (X, kicker, alt costs, choices) with `"Put on stack, pay by hand"` as a panel option instead of a second menu entry. | None (`plan-mana-costs` W2 merged) |
| `U4` | `web-decision-surface` *(ux-polish W8)* | Convert `ManaChoiceDialog`, `TapAbilityChoiceDialog`, and `DigRevealDialog` into `ServerPromptDialog`-style prompt bodies; dock every question/alert in the `ActionRail` primary slot with one queue (`"N more waiting"`). | Can run beside `U3` |
| `U5` | `web-ability-list` *(ux-polish W6)* | Build one shared ability list per card across all zones (`Response_CardSupport`) sending `zone` (`hand`/`grave`/`exile`/`command`), `ability_key` (granted abilities), `player_id`, `x`, and `unearth`; delete regex hand matchers and separate Cycle hooks; reuse in context menu, tap chooser, Flashback/Escape entries, and `U8`. *(If `Response_CardSupport` lacks `zone` or `ability_key`, land a small `U5-S` server pre-slice first.)* | `U3` |
| `U6` | `web-target-mode` *(ux-polish W9)* | Server-driven targeting mode with min/max target counts, damage division, `hand`-zone `Command_QueryValidTargets` before casting, and arrows drawn as picks (prompt fallback only when nothing picked). *(If `Response_ValidTargets` lacks min/max, land `U6-S` server pre-slice after `S1a–b`.)* | `U5` |
| `U7` | `web-gesture-split` *(ux-polish W10)* | When automation is on, drag gestures draw target arrows only in targeting mode; Attach goes through `U5` abilities, Attack/Block through `CombatBar`; keep manual modifier-key colored arrows as an explicit annotation tool. | `U5`, `U6` |
| `U8` | `web-permanent-action-bar` *(ux-polish W4)* | Compact contextual bar on a single selected own permanent showing `<= 3–4` valid actions (Tap for mana / Untap, Attack, Block, Activate, Transform, `⋯` overflow) backed by `U5`'s ability list; hidden on multi-select, opponent cards, drags, and read-only; viewport-clamped for 4-player boards. | `U5` |
| `U9` | `web-replay-rules-events` *(ux-polish W5)* | Replay forward/backward seek tests across `Event_StackChanged`, `Event_CombatChanged`, damage, active-face, and `counter_type` changes, plus asserting `Event_PromptRequest` is stripped; fix any projection bugs found. | None |

- **Webatrice verification baseline:** `vitest` on touched specs + `board-motion-guard.spec.ts` (every `transition-*` paired with `board-motion`), `npm run typecheck -w @cockatrice/webatrice`, `npm run i18n:check -w @cockatrice/webatrice`, and `eslint --max-warnings 0`.

---

## 6. Recommended Parallel Pick-Up Order & Explicit Cutoff

### Parallel Lanes (Minimal Merge Friction)
```text
Lane 1 (Train S):  S2a1 ─▶ S2a2 ─▶ S2b ─▶ S2c ─▶ S4c1    (#1666 P2b merged)
Lane 2 (Train Q):  Q2a ─▶ Q2b ─▶ Q2c ─▶ Q2d              (also independent: Q1b-rest, E1-rest2)
Lane 3 (Train R):  R3b2-rest  ||  R4a-rest
Lane 4 (Train T):  T1a  ─▶  T2  ||  T3  ||  T4  ||  T5
Lane 5 (Train U):  webatrice#387–389  ||  U1  ||  U9  ||  U3 ─▶ U5 ─▶ U8 / U6 ─▶ U7
                                                       └─ U4 ┘
Housekeeping:      rebase/merge #1650; open COV-REGEN PR for docs/forge-coverage.md + prune Still-Manual.md
```

### Left Out by Design (Long Tail & Shelved)
- **Long tail (`~1,536` real faces across `896` low-count tags at `53a5eb8c8`):** niche/single-set mechanics (`Mutates` `32`, `attribute:Solved` `15`, `TwoPiles` `13`, `Airbend` `12`, `VillainousChoice` `12`, `Cloak` `10`, `ControlPlayer` `8`) and `< 10–20` card parameter leftovers.
- **Shelved non-Commander (`791` faces at `95cb3d6bb`):** Alchemy (`Perpetual`/`Conjure`/`Seek`/`Specialize`), Planechase, Archenemy, Un-sets (`Stickers`/`Attractions`/`Contraptions`), Ante, `Subgame`, `Draft`, `Bookkeeping`/`StoreSVar`.

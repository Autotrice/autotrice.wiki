# Priorities: recurring and far-reaching wins (fable, 2026-12-05)

Advice only; nothing here is claimed or started.

## Where the numbers come from

- **Deck weight** ("w", "s" = sole weight): `deck-audit.md` / `deck-audit-cards.tsv`, generated at commander-rules 9f4e677c3.
  That is **before** #229-#245 merged, so it is stale (see section 2). Family totals below are my own regrouping of the
  TSV by reason prefix; a card counts once per family, "family-sole" means every reason on the card is in that family.
- **Faces**: `docs/forge-coverage.md` at commander-rules head 3b5b768f1 (generated at 3d6c9c388). Current.
- **Source checks**: `git show commander/commander-rules:...` (the local checkout is on an old branch, so I read the
  remote ref). Files are abbreviated `R/` = `libcockatrice_rules/libcockatrice/rules/`, `G/` =
  `libcockatrice_network/.../server/remote/game/`.
- Sizes are guesses from reading the code, not from trying the change.

The short version: most single-reason blockers that topped the deck audit are already merged or running. What is left
at the top is no longer "one reason, one slice". It is five or six pieces of shared plumbing that each sit behind many
differently named reasons, plus two files that force slices to queue.

## 1. Wins to move up (ranked)

### 1. TRIG-CTX: one trigger event record, read by Defined$, amounts and token owner (M-L, far-reaching)

- **Unlocks (decks):** the "Triggered*" family is w179 on 129 cards, family-sole 32 cards (w50). Of the amount forms
  still refused on deck cards, the largest are trigger values: `TriggerCount$DamageAmount` w32 (Hunter's Insight,
  Balefire Dragon), `TriggeredCard$CardPower` w18 (Terror of the Peaks), `Count$TriggerRememberAmount` w12 (Mana Drain),
  plus `TriggeredCard$CardCounters`, `TriggeredSpellAbility$CardManaCostLKI`, `TriggeredDefendingPlayer$`. That is most
  of what remains of `expr:Draw.NumCards` (w39) and `expr:DealDamage.NumDmg` (w32).
  Also `defined:ChangeZone.TriggeredNewCardLKICopy` w29 (19 cards: Luminous Broodmoth, Enduring Vitality),
  `defined:CopyPermanent.TriggeredCardLKICopy` w11, `defined:LoseLife.TriggeredCardController` w7 (s7),
  `defined:Dig.TriggeredTarget` w7, `defined:DealDamage/Draw.TriggeredPlayer` w12.
- **Unlocks (all faces):** `defined:ChangeZone.TriggeredNewCardLKICopy` 194 faces (33 sole),
  `defined:Pump.TriggeredAttackerLKICopy` 29 sole, `token-owner:TriggeredCardController` 26 sole, and about 100 faces of
  the 639 sole `expr:` faces (expr-shapes.md: "the trigger offer does not carry the event's amount or card").
- **Why it recurs:** every slice log ends with the same sentence: TAP-DEFINED "still manual: Triggered*", TARGETS-NONE-2
  "TriggeredCard", EXPR-S1 "TriggerCount$, TriggeredCard$, TriggeredPlayer$, TriggeredAttacker$". Today the context is a
  set of one-off fields: `TriggerScope` has six booleans (`R/script_support.h:64`), `triggerScopeForEvent` is a switch
  per event, the offer token carries separate fields on `Server_Card` (`G/server_card.h:98-108`) and
  `EffectPlanContext` has `triggeredCard` and `triggeredSpell` (`G/effect_handler.h:93-97`). Each new Triggered* name
  has cost its own slice.
- **Shape:** one record on the offer (card id + last-known snapshot of P/T, cmc, counters, controller, owner; player;
  activator; attacker; target; amount), filled by each trigger mode where it emits, and read in three places:
  `DefinedSpec`/`defined_resolver`, `CountExpr` (`TriggerCount$X`, `Triggered<Obj>$<Prop>`), token owner. Split it as
  TRIG-CTX-a (record + migrate the existing fields, behaviour-neutral) then one small slice per reader.
- **Depends on:** nothing merged later; collides with `G/server_trigger_offers.cpp`, `R/script_support.cpp`
  (`TriggerScope`), `R/defined_spec.*`, `R/count_expr.*`.
- **Risk:** last-known information for a card that changed zones must not leak hidden cards (snapshot only what was
  public on the battlefield); undo of the triggering move has to drop the record with the offer. "NewCard" forms need
  the card to be found in its new zone and refused if it has moved again.

### 2. IMPULSE: `Effect` that hosts a `MayPlay` static on remembered cards (M)

- **Unlocks:** `static:mode.Continuous` is #1 by deck weight (w89, 46 cards, 41 of 53 decks, 5 sole w9) and #1 by faces
  (531; 77 sole). The reason is emitted at `R/effects/effect_static.cpp:357` when an `Effect` link names a Continuous
  static that is not additive P/T, a keyword grant or a combat restriction. A scan of SVar-hosted `Mode$ Continuous`
  lines in the cardsfolder: **388 carry `MayPlay$`**, against AddType 59, AddKeyword 29, AddPower 15. So this reason is
  mostly "exile the top N, you may play them this turn" (Jeska's Will, Valakut Exploration, Escape to the Wilds,
  Professional Face-Breaker). Related deck weight: `param:Play.nothing-remembered` w28, `zone:ChangeZoneAll.Origin.Exile`
  w22, `duration:Permanent` w35.
- **Why it recurs:** red and green card advantage in every deck; it also shows up under three or four differently named
  reasons, so no single-reason slice has picked it up.
- **Depends on:** MAYPLAY-GY (running) for the play-permission path; do this as its direct follow-up so the permission
  is one mechanism for static and Effect hosts. `ForgetOnMoved$ Exile` and `RememberObjects$` are already parsed.
- **Risk:** permission must be advisory (manual play from exile already works and must keep working). "Until end of
  your next turn" and "this turn" durations both occur; `MayPlayWithoutManaCost`/alt-cost variants should stay manual
  with their own reason in the first slice.

### 3. TRIG-COND: one intervening-if gate for every trigger mode (M)

- **Unlocks (decks):** `trigger-param:Phase.IsPresent` w31 (24 cards, Mana Vault, The Ozolith), `ChangesZone.IsPresent`
  w18 (s7), `Phase.CheckSVar` w18 (s6), `Phase.PresentCompare` w11, `ChangesZone.CheckSVar` w9, `SVarCompare` w8,
  `AttackersDeclared.CheckSVar` w3: about w100 together.
- **Unlocks (faces):** `trigger-param:Phase.IsPresent` 279 (36 sole), `Phase.CheckSVar` 52 sole, `ChangesZone.CheckSVar`
  41 sole, `ChangesZone.IsPresent` 32 sole.
- **Why it recurs:** the evaluator already exists (`R/static_condition.h`: CheckSVar/SVarCompare/IsPresent/
  PresentCompare/PresentZone and named conditions), but only Continuous statics use all of it. Phase triggers read
  CheckSVar only (`R/triggers/phase.cpp:35`); `attackers_declared.cpp`, `blocks.cpp`, `cycled.cpp` each say in their
  header comment that conditions "keep the trigger manual". The same gate is also missing on effects
  (`param:Draw.ConditionPresent` w13, `param:Effect.ConditionPresent` w11, `param:Play.ConditionCheckSVar` w16) and cost
  modifiers (`static:ReduceCost:cond:IsPresent` 27 sole faces, `cond:CheckSVar` 16).
- **Shape:** parse the gate once in the common `TriggerSpec` path, test it when the offer is made and again on resolve
  (CR 603.4). Second slice: the same for `Condition*` on effect links and for cost modifiers.
- **Depends on:** nothing. Touches `R/trigger_spec.*`, `G/server_trigger_offers.cpp`: serialise with TRIG-CTX-a.
- **Risk:** an Unknown answer must offer the trigger (never suppress); selectors the board can't measure keep the reason.

### 4. BLINK: ChangeZone "returns under your control" (S-M)

- **Unlocks (decks):** `param:ChangeZone.GainControl` is #2 by deck weight (w48, 28 cards, 23 decks, s7: Reanimate,
  Cloudshift, Conjurer's Closet), with its usual partners `zone:ChangeZone.Origin.All` w21, `param:ChangeZone.
  RememberTargets` w19 (s5), `RememberLKI` w11. Faces: `param:ChangeZone.GainControl` 202 (12 sole spells).
- **Why it recurs:** flicker and reanimation are one script shape (`ChangeZone ... RememberTargets$ True` then
  `ChangeZone | Defined$ Remembered | Origin$ All | Destination$ Battlefield | GainControl$ True`). Brago, Aminatou,
  Pantlaza and Meren decks are built on it.
- **Size reasoning (guess):** the gain_control handler already moves a card to the caster's battlefield (CTRL-S1b), so
  the zone handler needs a controller argument plus `Origin$ All` for a remembered card.
- **Depends on:** DURATIONS-PUMP releasing `gain_control*`; touches `R/effects/zone.cpp`, `G/effects/zone_handler.cpp`
  (same files as queued I-009, so order them).
- **Risk:** owner vs controller on later zone changes; enters triggers must be offered to the new controller.

### 5. RESOLVER-SPLIT and STATIC-SEAM: remove the two queues (M each, behaviour-neutral)

- **Evidence:** of 342 commits on commander-rules since 2026-12-04, 117 touch `G/server_card_effects.cpp` (246 KB,
  4,789 lines) and 92 touch `R/script_support.cpp`. wave6s-status.md has a named "core resolver slot" with three slices
  queued behind it. The effects still inside the monolith are the highest-volume ones: ChangeZone, Destroy, Discard,
  Counter, Pump, Sacrifice, DealDamage, DamageAll, Draw, GainLife, Token, counters.
- **RESOLVER-SPLIT:** move those arms into handler pairs like the 28 families that already have one. No coverage
  change, but SAC-DISCARD-MODE, the Pump follow-ups and the ChangeZone params stop waiting on each other.
- **STATIC-SEAM:** `checkStatic` (`R/script_support.cpp:715`) is an if-chain per static mode; effects have a registry
  and triggers have one file per mode (TRIG-SEAM), statics have neither. Sole static faces waiting behind it: 839
  (`static:CantBlockBy` 75, `CantAttack` 46, `CastWithFlash` 38, `CantBeCast` 36, `OptionalAttackCost` 23,
  `CanAttackDefender` 18, `CantTarget` 18, `CantBeActivated` 16). Deck family "other static modes": w235 on 151 cards,
  family-sole 74 cards (w110), the largest family-sole weight after missing APIs.
- **Risk:** a big mechanical move conflicts with everything in flight. Do it at a wave boundary, with the resolver slot
  empty, and require the existing tests to pass untouched.

### 6. ACTIVATION-ZONE: abilities activated from hand or graveyard (S-M)

- **Unlocks:** `param:ChangeZone.ActivationZone` w29 (9 cards, 21 decks, s5: Otawara, Talon Gates, Multani), family
  w70. Faces: 73 sole for ChangeZone, plus `Pump.ActivationZone` 23, `token-param:ActivationZone` 21, `PutCounter` 11,
  `DealDamage` 7, `Dig` 3: about 138 sole faces.
- **Why it recurs:** one parameter refused once per API. On head it is read only in `R/mana_ability.cpp:246`.
- **Shape:** allow it in the common params and gate it once in `G/server_abilities.cpp` (cycling already activates from
  hand through the same command).
- **Risk:** low. Hidden-zone activation must not reveal anything beyond the card being activated.

### 7. GRANTED-ABILITIES: Continuous statics that add abilities or triggers (M-L)

- **Unlocks (faces):** `static-param:Continuous.AddTrigger` 251 (75 sole), `AddAbility.Mana` 44 sole, `AddAbility.Pump`
  25, `AddAbility.DealDamage` 21, `AddSVar` 180, `AddStaticAbility` 12; `grants:Abilities` 14 sole spells.
  **Decks:** family w64 on 46 cards, family-sole 15 (w20); `AddAbility.Mana` alone w20 (s8).
- **Why it recurs:** auras, equipment and lords. The list of a permanent's abilities and triggers is read from its own
  script only; one "own plus granted" accessor would serve activation, mana abilities and trigger offers.
- **Depends on:** STATIC-SEAM helps; touches `G/server_abilities.cpp`, `G/server_trigger_offers.cpp`,
  `G/server_mana.cpp`.
- **Risk:** medium. Ability indexes shift when a grant comes and goes, so `Command_ActivateAbility` needs a stable id.

### 8. PLAYER-SUBJECTS: one resolver for player-valued Defined$ / ValidTgts$ (M)

- **Unlocks (faces):** `valid:Player` 262 (54 sole), `defined:PutCounter.You` 172 (67 sole: energy, poison,
  experience), `param:ChangeZone.DefinedPlayer` 207 (25 sole), `param:ChangeZone.Chooser` 176, `param:Draw.ValidTgts`
  34 sole, `token-owner:*` 40 sole. **Decks:** family w146 on 91 cards, but only 12 family-sole cards (w13).
- **Why it recurs:** the card side has `DefinedSpec`; the player side is a four-name set (`supportedDefinedPlayers`,
  `R/script_support.cpp:137`) plus per-API checks. `TargetedController`, `TargetedOwner`, `TargetedAndYou` and a
  targeted player each fail per API.
- **Note:** this is a breadth win (all-faces number), not a deck win; it is here because it removes a co-blocker from 91
  deck cards and so makes later single-reason slices land.

### 9. LKI-PAID: remember what was sacrificed, discarded or moved, with last-known values (S-M)

- **Unlocks (decks):** `param:Sacrifice.RememberSacrificed` w28 (16 cards: Braids, Scapeshift), `RememberedLKI$` w11
  (Reanimate's life loss), `Sacrificed$CardPower` w3 (Greater Good), `param:ChangeZone.RememberLKI` w11.
  Faces: about 50 `Sacrificed$/Discarded$` amount faces (expr-shapes.md).
- **Why it recurs:** same snapshot type as TRIG-CTX. Build the snapshot struct once there and reuse it here.

### 10. Small ones worth batching (S each)

- **AUDIT-REFRESH first.** See section 2; every later ranking should use the refreshed TSV.
- **Life and game-end APIs:** `api:LosesGame` w12, `WinsGame` w6, `SetLife` w5, `Poison` w5. None has a handler on head.
  Game end must stay a notice and an offer, never an automatic concede (guess: S each).
- **`api:GenericChoice`** 60 sole faces (w15) and **`api:PeekAndReveal`** w14: both fit prompts that already exist.
- **Land plays:** `static-param:Continuous.AdjustLandPlays` w26 with `valid:You` w24 (the same 12 cards: Exploration,
  Azusa, The Gitrog Monster) and Explore's Effect form. I found no land-play counter in the server headers, so this is M
  and advisory only. Guess.

## 2. What I would push down

- **Planning from the deck audit's sole list.** 14 of its 15 top sole blockers are merged, running or queued:
  Moved.DBTap (#229), TriggeredActivator and cmcLEX (#234), Branch (#233), CopySpellAbility (#236), AddOneMoreCounters
  (#237), Panharmonicon entering form (#238), mana Any (#231), Counter.UnlessCost (#235), UntapOtherPlayer (#230);
  ChangeTargets, MultiplyCounter, SubAbility (MANA-SUB) running; EachColorAmong queued. Only `static:mode.Continuous`
  is open. Re-run the audit before choosing more from it.
- **`targets:none`** (394 faces, w38). It is a co-reason: 20 sole faces and 0 sole deck cards. Three slices have already
  gone at it (1949 -> 394); the rest falls out of items 1, 4 and 8.
- **`static:count`** (317 faces, w20, 0 sole in decks). static-count-shapes.md shows about 343 of these are `Effect`
  links with only `ReplacementEffects$`. It is replacement work under another name, not a counting problem.
- **`param:ChangeZone.ChangeType`** (242 faces, w28) and **`param:ChangeZone.Shuffle`** (w28): 0 sole deck cards each.
- **All-faces sole leaders that are not Commander cards.** `trigger:SetInMotion` 82 (Archenemy schemes),
  `trigger:CrankContraption` 45, `trigger:Specializes` 35 and `api:MakeCard` 172 (digital-only), `trigger:UnlockDoor`
  30, `trigger:Mutates` 32. None appears in the deck audit's top lists. Rank by deck weight first, faces second.
- **AMASS-PROTECT and similar single-API slices** (`api:Amass` 47 sole faces, `api:Protection` w5): fine as fillers,
  not as wave leaders. Amass is not in the deck audit's top 25 APIs.
- **`api:Phases`** (w28, Teferi's Protection) and **I-009 TgtZone Stack** (w22, s4): both real, both need their own
  design (phased-out state; moving spells off the stack with undo). Keep them out of the parallel wave and give each a
  plan file first.
- **Pump keyword long tail** (`pump-param:KW.*`, 227 sole faces): HIDDEN-KW covers the top one (69); the rest are 23,
  18 and below.

## 3. Suggested next wave (after wave 6s merges)

Lanes are chosen so no two slices in the same lane run together; different lanes can.

| # | Slice | Size | Files / area | Lane | Waits on |
|--:|---|---|---|---|---|
| 0 | AUDIT-REFRESH + COV-REGEN | S | no source; plans folder, `docs/forge-coverage.md` | none | wave 6s merges |
| 1 | TRIG-CTX-a: event record, migrate existing Triggered* fields (no behaviour change) | M | `G/server_trigger_offers.cpp`, `G/server_card.h`, `G/effect_handler.h`, `R/script_support.*` (TriggerScope) | trigger | - |
| 2 | TRIG-COND: shared condition gate on all trigger modes | M | `R/trigger_spec.*`, `R/triggers/*.cpp`, `G/server_trigger_offers.cpp` | trigger | #1 |
| 3 | IMPULSE: Effect-hosted MayPlay | M | `R/effects/effect_static.cpp`, `G/effects/effect_static_handler.cpp`, `G/server_effect_statics.cpp`, play-permission code from MAYPLAY-GY | effect-static | MAYPLAY-GY, HIDDEN-KW-CANTBLOCK |
| 4 | BLINK: ChangeZone GainControl$, Origin$ All, RememberTargets | S-M | `R/effects/zone.cpp`, `G/effects/zone_handler.cpp`, `R/zone_move_spec.*` | zone | DURATIONS-PUMP; before or after I-009, not with it |
| 5 | ACTIVATION-ZONE | S-M | `G/server_abilities.cpp`, common params in `R/script_support.cpp` (one line), test | abilities | - |
| 6 | STATIC-SEAM: one file per static mode, table in checkStatic | M | `R/script_support.cpp` (checkStatic only), new `R/statics/*.cpp` | static | resolver slot idle is not needed; avoid other checkStatic edits |
| 7 | LIFE-END: LosesGame, WinsGame, SetLife, Poison handlers | S | new handler pairs under `R/effects/`, `G/effects/`; registry appends | new-handlers | - |
| 8 | CHOICE-APIS: GenericChoice, PeekAndReveal | S-M | new handler pairs; `R/effects/choose.cpp` only if shared | new-handlers (separate files from #7) | - |
| 9 | TRIG-CTX-b: `TriggerCount$`, `Triggered<Obj>$<Prop>` amounts and `TriggeredNewCard*` Defined | M | `R/count_expr.*`, `R/defined_spec.*`, `G/defined_resolver.*` | amounts | #1 |
| 10 | RESOLVER-SPLIT (Pump, Discard, Sacrifice first) | M | `G/server_card_effects.cpp`, new handler pairs | resolver slot | SAC-DISCARD-MODE and the HIDDEN-KW pump caller merged; nothing else in the slot |

Notes on the table:

- #1, #3, #4, #5, #6, #7, #8 can start together (seven lanes). #2 and #9 follow #1. #10 runs when the resolver slot is
  empty and should be the only slice in `server_card_effects.cpp` while it is open.
- #5 and #6 both edit `R/script_support.cpp` in different functions; expect one trivial rebase.
- GRANTED-ABILITIES (item 7) and PLAYER-SUBJECTS (item 8) are the wave after: both are easier once STATIC-SEAM and
  RESOLVER-SPLIT have landed, and both need a short plan file for the id and resolver shapes.
- Standing rules hold for all of the above: each is a generic layer keyed on script parameters, none names a card;
  every new check is advisory or an offer; nothing runs when automation is off.

## Things I am not sure of

- Deck weights are pre-#229. Items 1-4 are open on head by the coverage report and the source, but their exact deck
  weights will have moved; `duration:Permanent` (w35) in particular is partly covered by DURATIONS (#239).
- What MAYPLAY-GY builds for play permission: I read only its claim line, not its branch. If it is graveyard-specific,
  IMPULSE grows from M toward L.
- The 388 MayPlay count is a regex over SVar-hosted Continuous lines, not a parse; treat it as a proportion.
- "117 of 342 commits" counts merge commits too; the share is indicative, not exact.
- Sizes for LIFE-END, land plays and BLINK are guesses.

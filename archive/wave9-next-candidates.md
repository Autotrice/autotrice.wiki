# Wave 9 next candidates (2026-12-07)

Source: remaining-blockers-full.md (commander-rules 2b558b2bb / 429d65cd9). Section 6 table, "Sole Faces" column = faces that have only that blocker, i.e. the cleanest estimate of faces a slice newly clears. Line numbers below are in that file. Dataset predates merges #441-#458, so rows touched by CONDITION-GATE, EXPR-COUNT-2, BOLSTER, STAPLES-1 etc. are probably a bit lower now; re-run the coverage dump at claim time. "Faces" is sole-face sum (upper bound for fully automated; coupled multi-blocker faces would add more). Example cards are real scripts in forge-cards that contain the API/mode (verified by grep); they are not verified to be sole-blocked.

Excluded: all claimed/running/in-review/merged slices, queued MAYLOOKAT-TOPLIB / AURA-ATTACH / Remember-state / SpellCast-from-exile, schemes/contraptions, card-specific items, Werewolf Transform pair (in TRIGGER-GATES-2), `defined:*Triggered*` (LKI-TRIGGERED), Mutates (mutation hooks claimed earlier).

## Ranked

### 1. EXPR-AMOUNTS-3 (~330 faces, no contended files)
- Blockers: `expr:DealDamage.NumDmg` (L338, 77 sole), `expr:Token.TokenAmount` (L354, 69), `expr:Draw.NumCards` (L355, 47), `expr:GainLife.LifeAmount` (L384, 39), `expr:PutCounter.CounterNum` (L381, 38), `expr:Pump.NumAtt` (L351, 29), `expr:LoseLife.LifeAmount` (L404, 17), `expr:Sacrifice.Amount` (L493, 17).
- Cards: any X/count-scaled damage, token and draw spells; pick the most frequent unsupported count shapes from the dump's per-expression list (first step of the slice).
- Code: libcockatrice_rules count_expr.cpp/.h (+ expr_eval_test). Same area as merged EXPR-COUNT-2/COUNT-EXPR, so quick to extend.
- server_card_effects.cpp / server_mana.cpp: no (rules-only unless an amount needs LKI capture).

### 2. TRIGGER-MODES-3 (~180 faces)
- Blockers: `trigger:Always` (L426, 40 sole), `trigger:CounterAddedOnce` (L477, 35), `trigger:AbilityCast` (L488, 28), `trigger:Transformed` (L562, 27), `trigger:LandPlayed` (L480, 14), `trigger:DiscardedAll` (L698, 11), `trigger:CounterAdded` (L785, 11), `trigger:Scry` (L700, 9), `trigger:Surveil` (L862, 6). Skip `Specializes` (Alchemy), `Exploited`.
- Cards: Shalai and Hallar, Casey Jones Back-Alley Brute (CounterAddedOnce); Satoru Umezawa, Runic Armasaur (AbilityCast); Cult of the Waxing Moon (Transformed); Magmakin Artillerist, Marauding Mako (DiscardedAll); Shiv, Call to Arms (Always, state trigger).
- Code: libcockatrice_rules triggers/*.cpp (new mode files, trigger_mode table), script_support.cpp triggerScopeForEvent; network server_trigger_offers.cpp event emit. Overlaps TRIGGER-GATES-2 only in script_support.cpp (small hunk); avoid Phase.* params.
- server_card_effects.cpp / server_mana.cpp: no.

### 3. API-SMALL-1 (~160 faces)
- Blockers: `api:TapOrUntap` (L499, 39 sole), `api:Debuff` (L487, 37), `api:Connive` (L473, 35), `api:Fog` (L579, 25), `api:Goad` (L435, 23).
- Cards: Twiddlestick Charger, Granite Witness (TapOrUntap); Kinscaer Harpoonist, Leering Gargoyle (Debuff); Illuminator Virtuoso, Tiger Shark (Connive); Dawn Charm, Jaheira's Respite (Fog); Vislor Turlough, Death Kiss (Goad).
- Code: new libcockatrice_rules effects/<api>.cpp + supportedApis in script_support.cpp; network effects/<api>_handler.cpp registered in effect_handler.{h,cpp}. Fog is a PreventDamage shield (reuse VALID-PLAYER shields); Goad needs a goaded-until flag read by attack validation (server_combat.cpp).
- server_card_effects.cpp / server_mana.cpp: no, if each API goes through the effects/ handler pattern from the wave 9 plan. Flag if Goad forces a must-attack check there.

### 4. FIGHT-DIVIDED (~110 faces)  -- FLAG: likely server_card_effects.cpp
- Blockers: `targets:Fight.count` (L402, 44 sole), `targets:many` (L393, 28), `param:PutCounter.DividedAsYouChoose` (L471, 28), `expr:DealDamage.DividedAsYouChoose` (L664, 9).
- Cards: Smell Fear, Atzocan Archer, Wicked Wolf (Fight); divided-counter/damage spells (DAMAGE-MAP already merged for the damage side).
- Code: rules effects/fight.cpp target counting; network target selection (readLinkTargets / target-count validation) and divided allocation prompt. Contended: server_card_effects.cpp. Schedule after CHANGEZONE-V3 merges.

### 5. SEEK-MAKECARD (~90 faces, Alchemy-heavy)
- Blockers: `api:MakeCard` (L340, 54 sole), `api:Seek` (L375, 35).
- Cards: Skyshroud Lookout, Kardum Patron of Flames, Cerise Slayer of Fear (Seek); Preponderant Pearl, Suntail Squadron, Bone Rattler (MakeCard, Alchemy). Not Commander-legal, so low deck value but real faces. MakeCard conjures by Name$ from the card db (generic param, not card-specific).
- Code: new rules effects/seek.cpp, make_card.cpp; network effects/*_handler.cpp (Seek = random matching card library to hand; MakeCard = create card in zone). Needs a card-lookup service in the server (check how Token handler resolves scripts).
- server_card_effects.cpp / server_mana.cpp: no.

### 6. EXTRA-TURNS (~65 faces)
- Blockers: `api:AddTurn` (L454, 34 sole), `api:AddPhase` (L458, 11), `api:SkipPhase` (L854, 11), `api:SkipTurn` (L949, 8).
- Cards: Second Chance, Lighthouse Chronologist, Lost Isle Calling (AddTurn); Savage Beating, Raph & Leo (AddPhase, extra combat).
- Code: rules effects/add_turn.cpp; network turn-order queue in server_game.{h,cpp} (extra-turn stack, additional combat phase insertion), effects/*_handler.cpp. Check Still-Manual for existing extra-turn handling.
- server_card_effects.cpp / server_mana.cpp: no (server_game.cpp only).

### 7. SACRIFICE-PARAMS (~60 faces; coupled bundle may add more)
- Blockers: `param:Sacrifice.SacMessage` (L462, 13 sole), `expr:Sacrifice.Amount` (L493, 17 - shared with slice 1, assign it here if both are not run), `param:SacrificeAll.Defined` (L466, 52 touched, 0 sole), `valid:SacrificeAll.nothing-valid` (52 touched, 0 sole), `param:SacrificeAll.Controller` (L849, 17), `param:Sacrifice.ConditionPresent` (L610, 31; may already be cleared by CONDITION-GATE).
- The SacrificeAll triple (Defined + nothing-valid + Controller) is a coupled bundle: faces with all three are fully cleared only together, count is unmeasured here, so the face estimate is 30 sole plus up to ~50 bundle.
- Cards: Szat's Will, Global Ruin, Bronze Bombshell (SacrificeAll).
- Code: rules effects/sacrifice*.cpp (SacrificeAll valid/defined handling), network effects/sacrifice handler.
- server_card_effects.cpp / server_mana.cpp: no.

### 8. RING-VENTURE (~53 faces)
- Blockers: `api:Venture` (L500, 27 sole), `api:RingTemptsYou` (L512, 26).
- Cards: Zombie Ogre, Immovable Rod, Fly (Venture); Fiery Inscription, There and Back Again, Slip On the Ring (RingTemptsYou).
- Code: new per-player state (dungeon progress, Ring-bearer level) in server_player.{h,cpp} + rules effects; Dungeon room data needs generic tables, not per-card code. Larger design than the others; Ring needs legendary/can't-be-blocked-by-greater-power statics on the bearer.
- server_card_effects.cpp / server_mana.cpp: no, but touches combat block validation for Ring.

## Reserves (not ranked)
- DIG-PARAMS (~40 sole, bundle with MayPlay): `param:Dig.ValidTgts` (L448, 18), `Dig.Tapped` (L608, 10), `expr:Dig.DigNum` (L620, 10), `Dig.ExileFaceDown` (L484, 48 touched), `Dig.WithMayLook` (L645, 28 touched).
- MAYPLAY-STATICS-2 (~27 sole, large multi-blocker pool ~400 touched): `static:MayPlay:mayplay:condition` (L410, 71), `limit` (L442, 59), `without-mana-cost` (L453, 55), `IgnoreType` (L520, 41), `alt-cost` (L528, 40). Overlaps queued MAYLOOKAT-TOPLIB and REMEMBERED-PLAY; start only after those merge.
- Contended: `valid:Player` (198) and `targets:none` (405) are big but multi-blocker and touch selectors/targeting; not recommended as standalone.

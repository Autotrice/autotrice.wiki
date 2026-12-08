# Wave 9 next candidates, batch 4 (2026-12-07)

Source: remaining-blockers-full.md section 6, "Sole Faces" column (file mtime 2026-12-07 13:18; built from commander-rules 95d89260a, the COV-REGEN10 #504 regen). docs/forge-coverage.md on commander/commander-rules last changed in bcfc5e00d (11:54, same regen; branch tip 24edca232 = #511), so it is not newer; coverage-blockers.md (2026-12-05) is older. Line numbers below are in remaining-blockers-full.md. The dataset predates #505-#511 (merged) and #512-#516 (open), so every count is an upper bound: re-run the coverage dump at claim time. Example cards are real scripts in forge-cards containing the key (grep-verified), not verified sole-blocked.

Excluded: every item in wave9-next-candidates.md, -2 and -3 that is merged or open (#456-#516: CONT-GRANTS-3 GainControl part, CHANGEZONE-V4/V5, TRIGGER-GATES-3 ActivationLimit/OptionalDecider/TriggerZones.Graveyard, REPLACE-MOVED ValidLKI, LOSELIFE-TARGETED, API-SMALL-2, PUMP-TAIL, TRIGGER-VALID-SADDLE, CHARM-CHOICE-TAIL ChoiceRestriction/produced:Chosen, DESTROY-REMEMBER, VALID-TAIL enchanted/HasCounters, TOKEN-ATTACHED); running TRIGGER-MODES-4 (UnlockDoor, AttackersDeclaredOneTarget, ValidAttackersAmount), GAINCONTROL-DURATION (duration:GainControl, LoseControl), THIS-TURN-ENTERED (valid:ThisTurnEntered); schemes (trigger:SetInMotion), contraptions (CrankContraption, AssembleContraption), planar (ChaosEnsues, PlaneswalkedTo, planar trigger:Always lines); Un-set and Alchemy-only (Specializes, Empower, PutSticker, Draft, PowerUp, Perpetual, OpenAttraction); card-specific items; targets:none / targets:many (multi-blocker, contended selectors).

Contended: server_card_effects.cpp, server_trigger_offers.cpp, effect_support.cpp, script_support.cpp, valid_selector.cpp. Open PRs hold server_card_effects.cpp (#512, #514, #516), effect_support.cpp (#512, #516), valid_selector.cpp (#512, #516; THIS-TURN-ENTERED stacked on #512), server_trigger_offers.cpp (#513), script_support.cpp (#512-#516, small hunks), token_effect.cpp (#515), control_spec.cpp and gain_control.cpp (#512, #516, GAINCONTROL-DURATION). TRIGGER-MODES-4 holds triggers/*.cpp, server_trigger_offers.cpp and script_support.cpp.

## Ranked

### 1. API-SMALL-3 (~115 sole faces) -- parallel-safe
- Blockers: `api:Connive` (L713, 37 sole / 49), `api:Earthbend` (L786, 24 / 34), `api:AddPhase` (L705, 13 / 53), `api:Detain` (L1160, 11 / 12), `api:SkipPhase` (L1042, 11 / 16), `api:Endure` (L1163, 10 / 12), `api:ProtectionAll` (L1209, 10 / 11).
- Cards: Atlantean Skirmisher, A.I.M. Scientists, Baron Helmut Zemo (Connive); Aang at the Crossroads, Avatar Kyoshi Earthbender, Badgermole (Earthbend); Aggravated Assault, Akki Battle Squad, All-Out Assault (AddPhase); Archon of the Triumvirate, Azorius Arrester, Azorius Justiciar (Detain); Avizoa, Blinding Angel, Brine Elemental (SkipPhase); Amber-Plate Ainok, Anafenza Unyielding Lineage, Descendant of Storms (Endure); Akroma's Blessing, Aven Warcraft, Borg Incursion (ProtectionAll).
- Files: new rules effects/connive.cpp, earthbend.cpp, add_phase.cpp, detain.cpp, skip_phase.cpp, endure.cpp, protection_all.cpp registered in effect_registry.cpp; network effects/*_handler.cpp. AddPhase/SkipPhase need turn-structure hooks next to EXTRA-TURNS (#473) code; Detain needs a "until your next turn" restriction (reuse combat_restriction.cpp + activation block). Earthbend: animate land + counters + return-tapped delayed trigger, reuse animate and DELAYED-TRIGGER (#452). No contended file expected beyond a possible one-line script_support.cpp list entry.
- Parallel: yes. Split AddPhase/SkipPhase off if the turn-structure hook grows.

### 2. COMBAT-STATICS (~125 sole faces) -- parallel-safe
- Blockers: `static-param:Continuous.CanBlockAmount` (L873, 20 sole / 25), `pump-param:KW.Fear` (L932, 17 / 21), `static:CombatDamageToughness` (L948, 16 / 20), `static:AssignCombatDamageAsUnblocked` (L1101, 13 / 14), `static:CantBlockBy` (L919, 13 / 22), `static:CantAttack` (L854, 13 / 27), `static:CantAttack,CantBlock` (L1103, 11 / 14), `pump-param:KW.HIDDEN All creatures able to block CARDNAME do so.` (L1161, 11 / 12), `pump-param:KW.HIDDEN CARDNAME must be blocked if able.` (L1104, 10 / 14), `static:IgnoreLandWalk` (L1279, 10 / 10).
- Cards: Act of Heroism, Anurid Swarmsnapper, Brave the Sands (CanBlockAmount); Abyssal Nocturnus, Aphotic Wisps, Breach (Fear grant); Ancient Lumberknot, Arcades the Strategist, Assault Formation (CombatDamageToughness); Deathcoil Wurm, Garruk Savage Herald, Gurzigost (AssignCombatDamageAsUnblocked); Crevasse, Deadfall, Gosta Dirk (IgnoreLandWalk).
- Files: rules combat_restriction.cpp (new modes and the residual CantAttack/CantBlockBy shapes), keyword evasion table for Fear; network server_combat_restrictions.cpp (block legality, lure/must-be-blocked), server_combat damage step (toughness-as-damage, assign-as-unblocked choice). No contended file.
- Parallel: yes (#490 has merged, server_combat_restrictions.cpp is free). Check TRIGGER-MODES-4 does not edit server_combat for AttackersDeclaredOneTarget before claiming; if it does, rebase after it.

### 3. EXPR-AMOUNTS-4 (~150 sole faces after shape triage; ~290 upper bound) -- parallel-safe if kept in count_expr.cpp
- Blockers: `expr:DealDamage.NumDmg` (L624, 70 sole / 172), `expr:Token.TokenAmount` (L632, 64 / 121), `expr:Draw.NumCards` (L634, 41 / 119), `expr:GainLife.LifeAmount` (L654, 40 / 88), `expr:PutCounter.CounterNum` (L650, 38 / 93), `expr:LoseLife.LifeAmount` (L674, 21 / 67), `expr:Pump.NumAtt` (L662, 18 / 84).
- Cards: grep at claim time per shape; the rows aggregate many different Count$ shapes, so dump the unsupported SVar shapes first (expr_scan.py in cockatrice-plans) and take the top 3-5 shapes that cut across all seven APIs.
- Files: rules count_expr.cpp (new Count$ terms); per-API consumers already route through it. Token.TokenAmount also reads token_effect.cpp (#515) and fixed_tokens_handler.cpp.
- Parallel: yes while the work stays in count_expr.cpp; any hunk in effect_support.cpp or server_card_effects.cpp waits for #512/#516. Counts are rough until the shape dump; the previous batch skipped expr rows because EXPR-AMOUNTS-3 (#472) was in flight, it has merged.

### 4. CONT-GRANTS-4 (~140 sole faces) -- parallel-safe, not alongside GAINCONTROL-DURATION if it touches continuous.cpp
- Blockers: `grants:Abilities` (L710, 28 sole / 51), `static-param:Continuous.AddTrigger` (L629, 26 / 133), `param:RemoveAllAbilities` (L732, 16 / 43), `static-param:Continuous.AddType` (L1009, 15 / 17), `types:ChosenType` (L825, 14 / 29), `static-param:Continuous.AddStaticAbility` (L696, 13 / 56), `grants:staticAbilities` (L673, 12 / 68), `static-param:Continuous.RemoveLandTypes` (L936, 12 / 21), `param:AddAllCreatureTypes` (L1102, 12 / 14).
- Cards: Aether Syphon, Agent of the Iron Throne, Agent of the Shadow Thieves (AddTrigger); Alpine Moon, Abigale Eloquent First Year (RemoveAllAbilities); Dream Thrush, Elsewhere Flask, Grixis Illusionist (Animate Types$ ChosenType); grants:Abilities and AddType: grep at claim time.
- Files: rules continuous.cpp, ability_grant.cpp, animate_spec.cpp / effects/animate.cpp (RemoveAllAbilities, ChosenType from the Choose step via choose.cpp state); network server_granted_abilities.cpp, choose_handler.cpp. types:ChosenType stays out of valid_selector.cpp: read the chosen type in animate, not as a selector term.
- Parallel: yes. CONT-GRANTS-3 (#505) only ran GainControl auras, so these are untouched. Serialise with GAINCONTROL-DURATION only if that slice edits continuous.cpp.

### 5. TRIGGER-MODES-5 (~125 sole faces) -- NOT parallel-safe (server_trigger_offers.cpp, script_support.cpp)
- Blockers: `trigger:Transformed` (L781, 33 sole / 35), `trigger:AbilityCast` (L720, 28 / 47), `trigger:Exploited` (L872, 23 / 25), `trigger:Always` (L676, 41 / 65, non-planar part only: 64 non-planar scripts use Mode$ Always), `trigger-valid:Creature.DamagedBy` (L935, 14 / 21), `trigger:CounterAdded` (L969, 11 / 19), `trigger:RolledDie` (L951, 11 / 20), `trigger:DiscardedAll` (L890, 11 / 24).
- Cards: Afflicted Deserter, Alluring Suitor, Archangel Avacyn (Transformed); Adrenaline Jockey, Afterburner Expert, Ajani Unrelenting (AbilityCast); Colonel Autumn, Diver Skaab, Fell Stinger (Exploited); Afiya Grove, Barbarian Outcast, Bog Serpent (Always, state triggers); Abattoir Ghoul, Axelrod Gunnarson, Baron Sengir (DamagedBy).
- Files: new rules triggers/transformed.cpp, ability_cast.cpp, exploited.cpp, always.cpp (state trigger checked after state-based actions), counter_added.cpp; trigger_spec.cpp; network server_trigger_offers.cpp event emitters (transform in zone.cpp / server_card, ability activation, sacrifice-by-exploit), script_support.cpp trigger mode list.
- Parallel: no. Serialise after TRIGGER-MODES-4 and #513 merge.

### 6. CHANGEZONE-V6 (~75 sole faces) -- NOT parallel-safe (server_card_effects.cpp, effect_support.cpp)
- Blockers: `param:ChangeZone.TargetsWithDefinedController` (L762, 24 sole / 38), `param:ChangeZone.DefinedPlayer` TriggeredPlayer / TriggeredCardController / ParentTarget forms (L619, ~8 sole left after #516 / 22 scripts), `param:ChangeZone.GainControl` (L639, 16 / 109), `param:ChangeZone.WithCounters` (L684, 14 / 61), `param:ChangeZone.AttachedTo` (L748, 12 / 40).
- Cards: Aetherstorm Roc, Alela Cunning Conqueror, Aphetto Vulture (TargetsWithDefinedController); Blood Clock, Braids, Pattern of Rebirth (DefinedPlayer trigger forms, from #516 Still manual); GainControl / WithCounters / AttachedTo: grep at claim time.
- Files: rules effects/zone.cpp, zone_move_spec.cpp, player_spec.cpp (trigger-scoped DefinedPlayer in the support check), defined_resolver.cpp; network effects/zone_handler.cpp, defined_choosers.h, effect_support.cpp, server_card_effects.cpp ChangeZone path. GainControl on arrival also reads control_spec.cpp.
- Parallel: no. Stack on #516 (which includes #512); keep the GainControl part until GAINCONTROL-DURATION lands.

### 7. REPLACE-MOVED-2 (~70 sole faces) -- parallel-safe
- Blockers: `replacement:Moved.ETBTapped` (L770, 22 sole / 37), `replacement:DamageDone.DBReplace` (L988, 11 / 18), `replacement:Untap` (L708, 10 / 52), `replacement:DamageDone.DBRemoveCounters` (L1278, 10 / 10), `replacement:DamageDone.Counters` (L970, 10 / 19), `replacement:CreateToken.DBReplace` (L1212, 9 / 11).
- Cards: Abandoned Outpost, Abraded Bluffs, Adagia Windswept Bastion (ETBTapped, conditional enters-tapped); Alirios Enraptured, Altar Golem, Amber Prison ("doesn't untap", from batch 3); DamageDone/CreateToken DBReplace: grep at claim time.
- Files: rules replacement_spec.cpp (new event kinds and replace bodies); network zone-move replacement hook in server_game, untap step in the turn code, damage replacement in the damage handler. REPLACE-MOVED (#500) only did ValidLKI graveyard-to-exile.
- Parallel: yes if kept in replacement files; CreateToken.DBReplace touches token_replace.cpp, do it after #515.

### 8. TOKEN-TAIL (~60 sole faces) -- NOT parallel-safe (token_effect.cpp #515, server_card_effects.cpp)
- Blockers: `token-param:RememberTokens` (L687, 32 sole / 60, shapes left after TOKEN-ATEOT #402), `token-param:ActivationZone` (L850, 22 / 27), plus the #515 Still-manual forms: a second Role from the same player on one host, CopyPermanent with AttachedTo.
- Cards: Additive Evolution, Ajani's Chosen, Alien Invasion (RememberTokens); Born to Drive, Careful Cultivation, Creative Outburst (ActivationZone); Arna Kennerud Skycaptain, Domesticated Mammoth, Peacekeeper Avatar (CopyPermanent AttachedTo).
- Files: rules token_effect.cpp, copy_spec.cpp; network server_card_effects.cpp (RememberTokens arm), effects/attach_handler.cpp, token handlers. Second Role: on a new Role from the same controller, put the older one into the graveyard (rule 303.7 Role uniqueness), generic over Role subtype.
- Parallel: no. Stack on #515; server_card_effects.cpp hunk waits for #512/#514/#516.

### 9. BRANCH-SUBABILITY (~50 sole faces) -- parallel-safe
- Blockers: `param:Branch.BranchConditionSVar` (L716, 26 sole / 48), `param:SubAbility` (L800, 24 / 32).
- Cards: Aether Searcher, Agrus Kos Spirit of Justice, Anduril Flame of the West (BranchConditionSVar); SubAbility: grep at claim time (shape unclear, investigate first).
- Files: rules branch_spec.cpp, flow_spec.cpp (condition SVar evaluation through count_expr.cpp); network Branch handler. No contended file expected.
- Parallel: yes; coordinate with EXPR-AMOUNTS-4 only if both add count_expr.cpp terms.

### 10. TRIGGERED-DEFINED-2 (~50 sole faces) -- NOT parallel-safe (valid_selector.cpp, server_trigger_offers.cpp)
- Blockers: `valid:ControlledBy TriggeredDefendingPlayer` (L761, 27 sole / 38), `defined:PutCounter.TriggeredSourceLKICopy` (L949, 13 / 20), `defined:Sacrifice.TriggeredPlayer` (L920, 10 / 22).
- Cards: Abyssal Nightstalker, Ace Fearless Rebel, Acquired Mutation (TriggeredDefendingPlayer); TriggeredSourceLKICopy / Sacrifice TriggeredPlayer: grep at claim time.
- Files: rules valid_selector.cpp (ControlledBy term, as TRIGGERED-TARGET-2 #498 did for TriggeredTarget), defined_resolver.cpp, player_spec.cpp; network server_trigger_offers.cpp (carry the defending player in the trigger context).
- Parallel: no. After #512/#516 and THIS-TURN-ENTERED (valid_selector.cpp) and TRIGGER-MODES-4 (server_trigger_offers.cpp).

## Reserves (not ranked, small or doubtful)
- VALID-TAIL-2: `valid:cmcLEX` (L833, 17 sole, ~8 left after #512), `valid:cmcEQX` (L763, 16, ~6 left), `valid:modified` (L934, 16), `valid:You` (L789, 12), `valid:blockingSource` (L876, 11): ~50, all valid_selector.cpp; cmc X remains in ValidCards APIs other than DestroyAll/GainControl/ChangeZone (needs X evaluated in those resolvers). Stack on THIS-TURN-ENTERED.
- `trigger:Mutates` (L799, 32 sole): Mutate is a full mechanic (merged permanents, mutate casting); large, own plan first.
- `attribute:Prepared` (L754, 21): new Strixhaven mechanic, touches alter_attribute.cpp and server_trigger_offers.cpp; after TRIGGER-MODES-4.
- `param:Pump.Duration` (L633, 24), `static:ReduceCost:amount:X` (L787, 24), `unless:payer:Player` (L908, 17), `param:Counter.TargetValidTargeting` (L933, 16), `param:ChangeZone.StaticEffect` (L717, 16): residual shapes after PUMP-PARAMS / REDUCECOST-X / UNLESS-COSTS; shape-dump before slicing.
- `api:PermanentCreature` (L851, 20): script-level parse, probably unmodelled, low deck value.
- `static:mode.Continuous` (L635, 20), `static-param:Continuous.Condition` (L640, 13), `static-param:Continuous.EffectZone` (L627, 11): fold into CONT-GRANTS-4 if the dump shows them still blocked.

## Parallel summary
- Safe to start now: API-SMALL-3, COMBAT-STATICS, EXPR-AMOUNTS-4 (count_expr.cpp only), CONT-GRANTS-4 (check GAINCONTROL-DURATION's files), REPLACE-MOVED-2 (CreateToken part after #515), BRANCH-SUBABILITY.
- Not parallel-safe: TRIGGER-MODES-5 (after TRIGGER-MODES-4 and #513), CHANGEZONE-V6 (stack on #516), TOKEN-TAIL (stack on #515), TRIGGERED-DEFINED-2 (after #512/#516, THIS-TURN-ENTERED, TRIGGER-MODES-4).
- Recommended order: API-SMALL-3, COMBAT-STATICS, EXPR-AMOUNTS-4, CONT-GRANTS-4, REPLACE-MOVED-2, BRANCH-SUBABILITY, then TRIGGER-MODES-5 / CHANGEZONE-V6 / TOKEN-TAIL / TRIGGERED-DEFINED-2 as the contended files free up.

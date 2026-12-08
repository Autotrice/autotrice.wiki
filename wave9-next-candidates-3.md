# Wave 9 next candidates, batch 3 (2026-12-07)

Source: remaining-blockers-full.md section 6, "Sole Faces" column (file mtime 2026-12-07 01:50; built from commander-rules 429d65cd9). docs/forge-coverage.md on commander/commander-rules is still at 429d65cd9 (last changed 01:15, branch tip 5d9ae806c), so it is not newer; no worktree copy was newer either. Line numbers below are in remaining-blockers-full.md. The dataset predates every merge through #482, so every count is an upper bound: re-run the coverage dump at claim time. Example cards are real scripts in forge-cards containing the key (grep-verified), not verified sole-blocked.

Excluded: wave9-next-candidates.md and -2 items; every slice in the Plan.md Claims row (#466-#497, MAYPLAY-STATICS-2, TRIGGERED-TARGET-2, ATTACH-CHOICES); everything covered by open or merged PR titles (e.g. Manifest/Incubate, RevealHand/RearrangeTop, Repeat, AlterAttribute Suspected, Vote/Clash/TwoPiles, ExchangeControl, CantBlockBy DefenderCtrl, ReduceCost X, Ring/Venture, ReplaceDyingDefined, DamageDone.Prevent, TriggeredAttacker/NewCard forms); schemes, contraptions, planar; Un-set and Alchemy-only (Draft, Empower, PutSticker, Specializes, PowerUp); card-specific items; queued RING-BEARER, TOKEN-ATTACHED, TRIGGER-MODES-4, Reveal Random/RevealDefined/RevealAllValid, Clashed, TwoPiles FaceDown, Suspected un-suspect, Devotion, multi-zone counts. Also skipped: all `trigger-param:Phase.*` and `expr:*` rows (CONDITION-GATE, TRIGGER-GATES-2, EXPR-AMOUNTS-3 territory).

Contended: server_card_effects.cpp, server_trigger_offers.cpp, effect_support.cpp, script_support.cpp, valid_selector.cpp. Open PRs hold valid_selector.cpp (#490, #496), server_combat_restrictions.cpp (#490), CreateTokens in server_card_effects.cpp and effect_support.cpp (#483, #488).

## Ranked

### 1. CONT-GRANTS-3 (~105 sole faces) -- parallel-safe
- Blockers: `static-param:Continuous.AddTrigger` (L346, 31 sole / 151), `static-param:Continuous.GainControl` (L511, 27 / 42), `static-param:Continuous.CanBlockAmount` (L682, 20 / 25), `static-param:Continuous.AddStaticAbility` (L449, 13 / 56), `param:RemoveAllAbilities` (L507, 14 / 43).
- Cards: Aether Syphon, Agent of the Iron Throne, Agent of the Shadow Thieves (AddTrigger); Abduction, Annex, Become the Pilot (GainControl); Act of Heroism, Anurid Swarmsnapper, Brave the Sands (CanBlockAmount); Alpine Moon, Abigale Eloquent First Year (RemoveAllAbilities).
- Files: libcockatrice_rules continuous.cpp, ability_grant.cpp, control_spec.cpp, combat_restriction.cpp; network control-change path in server_card, block validation for CanBlockAmount.
- Parallel: yes. server_combat_restrictions.cpp is held by #490, so do CanBlockAmount last or after #490 merges. Re-measure: CONT-GRANTS-2 (#463) already merged.

### 2. CHANGEZONE-V4 (~135 sole faces) -- NOT parallel-safe (server_card_effects.cpp)
- Blockers: `param:ChangeZone.DefinedPlayer` (L332, 27 / 207), `WithCountersType` (L356, 25 / 125), `Tapped` (L470, 19 / 51), `Shuffle` (L369, 19 / 103), `TargetsWithDefinedController` (L541, 19 / 38), `ConditionCheckSVar` (L461, 14 / 52), `Mandatory` (L360, 12 / 115).
- Cards: Advanced Reconstruction, Aggressive Negotiations, Agonizing Remorse (DefinedPlayer); Aberrant Return, Abuelo's Awakening, Admiral Brass (WithCountersType); Abnormal Endurance, Aerial Surveyor (Tapped); Alabaster Dragon, Angel of Fury (Shuffle); Aphetto Vulture, Arm with Aether (TargetsWithDefinedController).
- Files: rules zone_move_spec.cpp, effects/change_zone; network server_card_effects.cpp ChangeZone path.
- Parallel: no, contends server_card_effects.cpp (#483/#488 hold CreateTokens there). CHANGEZONE-V2/V3 merged, so re-measure before claiming; split by param if the dump shows fewer.

### 3. TRIGGER-GATES-3 (~100 sole faces) -- NOT parallel-safe
- Blockers: `trigger-param:ChangesZoneAll.ActivationLimit` (L533, 25 sole / 39), `ChangesZone.OptionalDecider` (L534, 24 / 39), `ChangesZone.ActivationLimit` (L716, 13 / 23), `ChangesZone.CheckSVar` (L658, 15 / 27), `Attacks.IsPresent` (L662, 11 / 27), `TriggerZones.Graveyard` (L684, 14 / 25).
- Cards: Anje Maid of Dishonor, Back-Alley Gardener, Baron Bertram Graywater (ActivationLimit on ChangesZoneAll); Acid-Web Spider, Act of Authority, Admonition Angel (OptionalDecider).
- Files: rules trigger_attacks.cpp, flow_spec.cpp, script_support.cpp (trigger param table); network server_trigger_offers.cpp (per-turn limit counter, decider choice).
- Parallel: no, server_trigger_offers.cpp and script_support.cpp; serialise against TRIGGER-MODES-4.

### 4. REPLACE-MOVED (~41 sole faces) -- parallel-safe
- Blockers: `replacement:Moved.ETBTapped` (L546, 22 sole / 37), `replacement:Moved.Exile` (L583, 10 / 33), `replacement:Untap` (L463, 9 / 52).
- Cards: Abandoned Air Temple, Abandoned Campground, Abandoned Outpost (ETBTapped, lands that enter tapped); Alirios Enraptured, Altar Golem, Amber Prison (Untap replacement, "doesn't untap").
- Files: rules replacement table (replacement_spec / REPLACE-QW area); network zone-move replacement hook in server_game. Check whether ETBTapped is only the conditional shapes (unless you control...); basic enters-tapped is already handled.
- Parallel: yes if kept in replacement files; avoid server_card_effects.cpp.

### 5. LOSELIFE-TARGETED (~40 sole faces) -- parallel-safe, small
- Blockers: `defined:LoseLife.Targeted` (L502, 21 sole / 44), `defined:DealDamage.Targeted` (L548, 13 / 37), `param:DealDamage.DamageSource` (L513, 12 / 42; may be cleared by DAMAGE-PARAMS #488).
- Cards: Archon of Cruelty, Atrocious Experiment, Bitter Downfall (LoseLife Defined Targeted); Abyssal Hunter, Afflicted Deserter, Agate Assault (DealDamage).
- Files: rules defined_spec.cpp (Targeted for player/controller-of-target resolution), effects lose_life / deal_damage; network handlers via effects/. No contended file expected.
- Parallel: yes, but share deal_damage_handler with #488/#494 merge order.

### 6. API-SMALL-2 (~46 sole faces) -- parallel-safe
- Blockers: `api:Learn` (L714, 19 sole / 23), `api:EachDamage` (L683, 14 / 25), `api:RemoveFromCombat` (L669, 13 / 26).
- Cards: Academic Dispute, Arcane Subtraction, Cram Session (Learn: rummage or fetch a Lesson from outside the game, so here only the rummage branch plus Lesson from sideboard if a sideboard exists); Allies at Last, Alpha Brawl, Band Together (EachDamage); Bill Ferny, Disharmony, Goblin Cadets (RemoveFromCombat).
- Files: new rules effects/learn.cpp, each_damage.cpp, remove_from_combat.cpp + supportedApis (small script_support.cpp hunk); network effects/*_handler.cpp. RemoveFromCombat needs combat-state removal in server_combat (not server_combat_restrictions.cpp).
- Parallel: yes (small script_support.cpp hunk only).

### 7. PUMP-TAIL (~42 sole faces) -- parallel-safe
- Blockers: `param:Pump.AtEOT` (L715, 18 sole / 23), `duration:GainControl` (L597, 14 / 32), `param:RemoveKeywords` (L717, 10 / 23).
- Cards: Ach Hans Run, Akoum Stonewaker, Altair ibn-La'Ahad (AtEOT); Amber Prison, Ashnod's Battle Gear, Deserter's Quarters (GainControl duration, until untaps / lose control); Ageless Sentinels, Animate Dead, Arcane Lighthouse (RemoveKeywords).
- Files: rules pump_spec / control_spec.cpp (duration enum), animate_spec.cpp; network pump handler end-of-turn cleanup, control-change duration expiry in server_card. Overlaps CONT-GRANTS-3 on control_spec.cpp, so run one after the other.
- Parallel: yes; not with CONT-GRANTS-3.

### 8. TRIGGER-VALID-SADDLE (~33 sole faces) -- check contention
- Blockers: `trigger-valid:Card.Self+IsSaddled` (L654, 20 sole / 27), `trigger-valid:Card.Self+wasCastByYou` (L660, 13 / 27).
- Cards: Alacrian Jaguar, Archmage's Newt, Autarch Mammoth (IsSaddled); wasCastByYou: find via grep at claim time. Saddle state: check the SADDLE keyword is automated; if not, bundle K:Saddle (a Crew-like synthetic ability) first.
- Files: rules trigger valid-card parser (trigger_*.cpp), server_card saddled flag cleared at end of turn.
- Parallel: avoid valid_selector.cpp (#490, #496); keep the new valid terms in trigger code. Otherwise safe.

### 9. CHARM-CHOICE-TAIL (~43 sole faces) -- parallel-safe
- Blockers: `param:Charm.ChoiceRestriction` (L637, 15 sole / 28), `produced:Chosen` (L730, 15 / 22), `types:ChosenType` (L628, 13 / 29).
- Cards: Breeches Eager Pillager, By Elspeth's Command, Captive Audience (ChoiceRestriction, modes not repeatable or conditioned on prior picks); ChosenType/produced:Chosen: grep at claim time (mana of a chosen color or type).
- Files: rules effects/charm.cpp, mana_ability.cpp (produced:Chosen); network charm prompt filtering. ChosenType in types touches valid_selector.cpp (held by #490, #496), so leave it for last.
- Parallel: yes except the ChosenType part.

### 10. DESTROY-REMEMBER (~33 sole faces) -- parallel-safe
- Blockers: `param:DestroyAll.RememberDestroyed` (L563, 19 sole / 35), `expr:Scry.ScryNum` (L659, 14 / 27).
- Cards: Acolyte Hybrid, Avenge, Bane of Progress (RememberDestroyed); Alibou Ancient Witness, Anchor to Reality, Boing (Scry ScryNum X).
- Files: rules effects/destroy_all.cpp (remember the destroyed set, as ChangeZoneAll RememberChanged), effects/scry; network handlers. Folds into the Remember-state follow-up if that has not started, so ask first.
- Parallel: yes.

## Reserves (not ranked, small or doubtful)
- `token-param:ActivationZone` (L653, 21 sole): likely a Token granting abilities from a zone; check against CONT-GRANTS-3.
- `api:PermanentCreature` (L655, 19): script-level spell-ability parse, probably unmodelled, low deck value.
- `static:CantAttack` (L661, 12), `static:combat` (L391, 11), `grants:Abilities` (L469, 28), `grants:staticAbilities` (L418, 11): fold into CONT-GRANTS-3 if the dump shows them still blocked.
- `valid:cmcLEX` (L594, 20), `cmcEQX` (L558, 14), `ThisTurnEntered` (L656, 19), `HasCounters` (L663, 11), `enchanted` (L697, 12): all valid_selector.cpp, wait for #490/#496.
- `param:SubAbility` (L556, 27), `prompt:after-changezone` (L536, 10): unclear shapes; investigate before slicing.

## Parallel summary
- Safe to start now: CONT-GRANTS-3 (CanBlockAmount part after #490), REPLACE-MOVED, LOSELIFE-TARGETED, API-SMALL-2, PUMP-TAIL (not alongside CONT-GRANTS-3), CHARM-CHOICE-TAIL, DESTROY-REMEMBER, TRIGGER-VALID-SADDLE (keep out of valid_selector.cpp).
- Not parallel-safe: CHANGEZONE-V4 (server_card_effects.cpp), TRIGGER-GATES-3 (server_trigger_offers.cpp, script_support.cpp; serialise with TRIGGER-MODES-4).
- Recommended order: CONT-GRANTS-3, API-SMALL-2, REPLACE-MOVED, LOSELIFE-TARGETED, then CHANGEZONE-V4 / TRIGGER-GATES-3 when the contended files free up.

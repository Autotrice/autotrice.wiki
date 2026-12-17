# Wave 9 next candidates, batch 2 (2026-12-07)

Source: remaining-blockers-full.md section 6 (commander-rules 2b558b2bb / 429d65cd9). Line numbers below are in that file. "Sole" = faces whose only blocker is that rule (cleanest estimate of faces newly cleared). The dataset predates merges #441-#472, so rows touched by in-review slices (EXPR-AMOUNTS-3, API-SMALL-1, SEEK-MAKECARD, SACRIFICE-PARAMS, CHANGEZONE-V3, CONT-GRANTS-2, TRIGGER-MODES-3/GATES-2, LKI-TRIGGERED, REMEMBERED-PLAY) were avoided; re-run the coverage dump at claim time. Example cards are real scripts in forge-cards containing the API/mode (grep-verified); not verified sole-blocked.

Excluded: all claimed/running/in-review/merged slices, schemes/contraptions (SetInMotion, CrankContraption, ChaosEnsues, PlaneswalkedTo planar items), card-specific items, MAYPLAY-STATICS-2, FIGHT-DIVIDED, AURA-ATTACH, Remember-state follow-up, TriggerCount$DamageAmount / Devotion / targeted-player counts, `Branch.BranchConditionSVar` and `Phase.*` (CONDITION-GATE / TRIGGER-GATES-2 territory), `ChangeZone.*` params (CHANGEZONE-V3), Specializes/Alchemy-only items, items in wave9-next-candidates.md.

Contended files = server_card_effects.cpp, server_trigger_offers.cpp, effect_support.cpp, script_support.cpp. Running slices: MAYLOOKAT-TOPLIB, RING-VENTURE, DIG-PARAMS, EXTRA-TURNS.

## Ranked

### 1. MANIFEST-FAMILY (~76 sole faces) -- parallel-safe
- Blockers: `api:Incubate` (L592, 24 sole / 32), `api:Earthbend` (L580, 23 / 33), `api:Manifest` (L607, 15 / 31), `api:ManifestDread` (L596, 14 / 32).
- Cards: Abhorrent Oculus, Bashful Beastie, Break Down the Door (Manifest/ManifestDread); Blight Titan, Bloated Processor, Assimilate Essence (Incubate); Badgermole, Avatar Kyoshi Earthbender (Earthbend).
- Code: new libcockatrice_rules effects/manifest.cpp, incubate.cpp, earthbend.cpp (+ supportedApis); network effects/*_handler.cpp via effect_handler.{h,cpp}. Manifest = face-down 2/2 from top of library (reuse morph face-down + turn-up-if-creature rule); Incubate = Incubator token (reuse token creation) with Transform ability; Earthbend = animate land + counters + return trigger (reuse Animate and delayed-trigger).
- Contended files: script_support.cpp (small supportedApis hunk only). server_card_effects.cpp: no if handlers go through effects/. Parallel with running slices: yes (no overlap with MAYLOOKAT-TOPLIB, RING-VENTURE, DIG-PARAMS, EXTRA-TURNS).

### 2. REVEAL-LOOK (~69 sole faces) -- parallel-safe, small overlap
- Blockers: `api:RearrangeTopOfLibrary` (L591, 28 sole / 32), `api:Reveal` (L432, 23 / 61), `api:RevealHand` (L421, 18 / 67).
- Cards: Aven Fateshaper, Crystal Seer, Dewdrop Spy (RearrangeTopOfLibrary); Alhammarret High Arbiter, Anointed Peacekeeper, Arachne Psionic Weaver (RevealHand).
- Code: rules effects/reveal.cpp, reveal_hand.cpp, rearrange_top.cpp; network handlers plus a reveal notice (public event) and a rearrange-order prompt (reuse scry order prompt). RevealHand with a chooser/ChangeZone follow-up reuses existing target-opponent selection.
- Contended files: script_support.cpp (small). server_card_effects.cpp: no. Overlap: library visibility with MAYLOOKAT-TOPLIB is conceptual only (it is a continuous static; this is effect handlers), so parallel OK; coordinate if both add a "reveal" event type to server_player.

### 3. TRIGGER-MODES-4 (~66 sole faces) -- NOT parallel-safe with another trigger-offers slice
- Blockers: `trigger:UnlockDoor` (L616, 30 sole / 30), `trigger:AttackersDeclaredOneTarget` (L582, 22 / 33), `trigger-param:AttackersDeclared.ValidAttackersAmount` (L619, 14 / 30).
- Cards: Bottomless Pool // Locker Room, Central Elevator // Promising Stairs (UnlockDoor); Akiri Fearless Voyager, Archnemesis, Attuma Atlantean Warlord (AttackersDeclared one-target). Check the cockatrice-attack-one-target worktree first: it may already have started the OneTarget/ValidAttackersAmount part.
- Code: rules triggers/*.cpp new mode files; UnlockDoor needs Room (split card) door-unlocked state and a "you unlock a door" event (server_player/server_game), the larger piece. Attack triggers need the declared-attackers event to carry attacked-target counts.
- Contended files: server_trigger_offers.cpp (event emit) and script_support.cpp (triggerScopeForEvent). Parallel with the four running slices: yes (none touch triggers), but serialise against TRIGGER-MODES-3 / TRIGGER-GATES-2 merges.

### 4. ALTER-REPEAT (~65 sole faces) -- parallel-safe
- Blockers: `api:AlterAttribute` (L387, 36 sole / 85), `api:Repeat` (L443, 29 / 58).
- Cards: Absolving Lammasu, Agrus Kos Spirit of Justice, Abigale Poet Laureate (AlterAttribute); Adeline Resplendent Cathar, Ainok Strike Leader, Aetherspouts (Repeat).
- Code: rules effects/alter_attribute.cpp (set a permanent attribute flag: suspected/saddled/solved/etc. by `Attributes$`), repeat.cpp (loop RepeatSubAbility until condition via the existing SubAbility/condition evaluator); network handlers, plus a per-card flag store in server_card. Repeat needs an iteration cap and a RepeatCheck evaluation using the CONDITION-GATE evaluator.
- Contended files: effect_support.cpp likely (sub-ability chaining for Repeat); script_support.cpp (small). server_card_effects.cpp: no. Parallel: yes.

### 5. PUMP-PARAMS (~63 sole faces) -- parallel-safe
- Blockers: `pump-param:KW.Shroud` (L617, 22 sole / 30), `param:Pump.Duration` (L358, 21 / 119; may be lower after #450-#464), `param:Pump.KWChoice` (L627, 20 / 29).
- Cards: Advanced Hoverguard, Aerie Mystics, Armored Guardian (KW Shroud grants); Alchemist's Gift, Angelic Skirmisher, Argivian Avenger (KWChoice, choose a keyword at resolution).
- Code: rules effects/pump.cpp (KWChoice: choose-one-of prompt, then grant; Shroud keyword exists in K: handling? add targeting-legality check in targeting code), duration enum extension in pump duration parsing; network pump handler + keyword-choice prompt (reuse Charm/Choose prompt).
- Contended files: possibly effect_support.cpp (duration expiry). server_card_effects.cpp: no. Parallel: yes. Verify Pump.Duration residual shapes in a fresh dump first (DURATIONS work already merged).

### 6. DAMAGE-PARAMS (~59 sole faces) -- check contention
- Blockers: `param:DealDamage.ReplaceDyingDefined` (L501, 26 sole / 44), `replacement:DamageDone.Prevent` (L626, 21 / 29), `param:DealDamage.DamageSource` (L513, 12 / 42).
- Cards: Agate Assault, Anger of the Gods, Annihilating Fire (ReplaceDyingDefined: exile if it would die this turn). DamageSource = alternate damage source (Defined) for Fling-style effects; DamageDone.Prevent replacement for "prevent all damage that would be dealt" statics.
- Code: rules effects/deal_damage.cpp (new params), replacement table for DamageDone; network: damage handler (register a "dies this turn -> exile" marker on the card, consumed by the SBA/destroy path in server_game or server_card) and the prevention shield check (reuse VALID-PLAYER shields from API-SMALL-1 / Fog).
- Contended files: possibly server_card_effects.cpp (damage dealing path); decide at claim time, ideally keep all code in effects/deal_damage_handler. Parallel: yes with the four running; schedule after API-SMALL-1 (#464) merges because Fog shields land there.

### 7. MINIGAMES (~59 sole faces) -- parallel-safe, UI-heavy
- Blockers: `api:Clash` (L635, 23 sole / 28), `api:Vote` (L606, 21 / 31), `api:TwoPiles` (L636, 15 / 28).
- Cards: Adder-Staff Boggart, Bog Hoodlums, Broken Ambitions (Clash); Cirdan the Shipwright, Coercive Portal, Council Guardian (Vote); Abstract Performance, Atris Oracle of Half-Truths, Bend or Break (TwoPiles).
- Code: rules effects/clash.cpp, vote.cpp, two_piles.cpp; network handlers using existing choose-prompt plumbing: Clash = both reveal top card and optionally bottom it, compare mana values; Vote = each player in turn order votes, tally to SVars, resolve SubAbility per choice; TwoPiles = separator splits, chooser picks. Webatrice needs a pile-split prompt (Vote and Clash reuse existing prompts), so likely a paired webatrice slice for TwoPiles.
- Contended files: effect_support.cpp likely (per-choice SubAbility dispatch); no server_card_effects.cpp. Parallel: yes.

### 8. COMBAT-REQS (~58 sole faces) -- parallel-safe
- Blockers: `static:CantBlockBy` (L593, 21 sole / 32), `defined:Regenerate` (L652, 22 / 27), `api:MustBlock` (L657, 15 / 27). Optional add-on: `api:ExchangeControl` (L581, 23 / 33; control swap, server_card control-change path) would lift it to ~81.
- Cards: Access Tunnel, Aether Tunnel, Aetherling (CantBlockBy); Avalanche Tusker, Blaze of Glory, Crashing Boars (MustBlock); Arteeoh Dread Scavenger, Chromeshell Crab (ExchangeControl).
- Code: rules statics/cant_block_by.cpp (valid blocker/attacker pair restriction read by block validation), effects/must_block.cpp, regenerate shield defined handling; network server_combat.cpp block validation (+ must-block enforcement at declare blockers, similar to must-attack), regeneration shield consumption in destroy path.
- Contended files: none of the four if kept in server_combat.cpp and effects/. Parallel: yes (EXTRA-TURNS touches server_game turn order, not block validation; merge conflicts possible only if it also edits server_combat.cpp for extra combat steps, so ask the EXTRA-TURNS owner).

## Reserves (not ranked, below ~45 sole faces)
- `static:ReduceCost:amount:X` (L525, 26 sole): extends cost_change; check X-from-SVar shapes.
- `api:Empower` (L564, 17), `api:PutSticker` (L567, 12), `api:Draft` (L535, 13): Un-set/Alchemy mechanics, not Commander-legal, low deck value.
- `trigger-param:ChangesZone.OptionalDecider` (L534, 24) and `ChangesZoneAll.ActivationLimit` (L533, 25): TRIGGER-GATES-2 adjacent; re-measure after it merges.
- `defined:Discard.TriggeredTarget` (L478, 33): LKI-TRIGGERED territory, re-check after #457.

## Parallel summary
- Safe to start now (no contended file, no overlap with MAYLOOKAT-TOPLIB / RING-VENTURE / DIG-PARAMS / EXTRA-TURNS): MANIFEST-FAMILY, REVEAL-LOOK, ALTER-REPEAT, PUMP-PARAMS, COMBAT-REQS, MINIGAMES (small script_support.cpp / effect_support.cpp hunks only).
- Needs care: TRIGGER-MODES-4 (server_trigger_offers.cpp), DAMAGE-PARAMS (after #464; possible server_card_effects.cpp).

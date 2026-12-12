# Wave 19 Plan (2026-12-11 — Commander Closure, Open Bug Fixes & Pillar-First Engine Roadmap from `e3d0f6ee8`)

> **Live Baseline (`e3d0f6ee8`, 2026-12-11):** `24,412 / 35,471` faces fully automated (**`68.8%`**), `2,399` partly automated (`6.8%`), `8,660` manual (`24.4%`); `24,380` with anything automated (`68.7%`); `25,970 / 36,875` abilities supported (**`70.4%`**), `5,175 / 7,774` `SP$` spells (`66.6%`).
> **Remaining Blockers (`e3d0f6ee8`):** `11,059` blocked faces (`10,225` real Commander-eligible + `834` shelved non-Commander; `5,295` sole-blocker faces across `5,225` rules).
> **Priority Deck Audit (`73` deduplicated decks: `22` submitted + `51` seed):** **`59 / 65`** unique commanders full (**`23 / 24`** submitted — only *Yuna, Grand Summoner* remaining among submitted), **`5,325 / 6,720`** weighted deck-slots full (**`79.2%`**).
> **Active / In-Flight at Plan Creation (keep out of their file lanes until merged):** Open PRs `#832` (`Debuff: RemoveAllAbilities`), `#831` (`Continuous EffectZone$ Battlefield`), `#830` (`COV-REGEN`), `#829` (`Phase Revolt/Delirium`), `#828` (`DamageDone damage-to-counters`), `#827` (`Goad Duration$ Permanent`), `#826` (`PutCounter RememberCards/RememberPut`), `#815` (`PeekAndReveal`), `#792` (`Condition$ Blessing`), `#672` (draft `MonoColor`); in-flight branches `static-reducecost-amount-x`, `static-mayplay-expand`, `gaincontrol-durations`, `changezone-attached-to`.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave19-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `script_support.cpp`: **Row 1 $\rightarrow$ Row 3 $\rightarrow$ Row 5**
  - `target_spec.cpp`: **Row 3 $\rightarrow$ Row 6**
  - `server_card_effects.cpp`: **Row 3 $\rightarrow$ Row 4**
  - `effects/zone.cpp` / `effects/zone_handler.cpp`: wait for `changezone-attached-to`, then **Row 2 $\rightarrow$ Row 9 $\rightarrow$ Row 10**
  - `trigger_spec.cpp` / `server_trigger_offers.cpp`: wait for `#829`, then **Row 8 $\rightarrow$ Row 15**
  - `effects/delayed_trigger_handler.cpp`: wait for `#826`, then **Row 11 $\rightarrow$ Row 15**
  - `statics/continuous.cpp`: wait for `#831`, then **Row 12**
  - `server_combat.cpp`: wait for `#828`, then **Row 13**
  - `valid_selector.cpp`: coordinate with draft `#672` before launching **Row 14**
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp` (only update broken expectations in `card_script_test.cpp` when automating a previously-manual shape).
- **Still-Manual closures:** Check `manual-gap.sh --find` and close resolved open rows via `manual-gap.sh --done` or `finish-slice.sh --close-gap`.

---

## Wave 19 PR Backlog (16 Slices across 5 Tracks)

### Track 1 — Commander Closure, Open Bug Reports & Universal Activation Middleware (5 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W19-MANA-SUBABILITY-YUNA`** | **Cmdr Unblock + Pillar 08** | Allow `SubAbility$` on `AB$ Mana` (`31` sole / `42` total `param:SubAbility` — **unblocks *Yuna, Grand Summoner* -> 24/24 submitted commanders!**, *Astrolabe*, *Gemstone Caverns*, prereq for *Magus Lucea Kane*). | `mana_ability.h`, `mana_ability.cpp`, `server_mana.cpp`, `script_support.cpp` | **Immediate** (`script_support.cpp` lane) |
| **2. `W19-FIX-727-SHOCKLAND-FETCH`** | **Player Bug (`commander#727`)** | Fix shockland `UnlessCost$ PayLife<2>` enters-tapped replacement skipped when a fetchland puts *Watery Grave* (etc.) onto the battlefield via `ChangeZone` from Library. | `effects/zone_handler.cpp`, `effect_support.cpp`, `server_game.cpp` | Wait for `changezone-attached-to` (`zone_handler.cpp`) |
| **3. `W19-FIX-743-270-XPAID-TOKEN-TARGETMAX`** | **Player Bugs (`#743`, `web#270`) + Pillar 05** | Support `Count$xPaid` / `SVar$X/Twice` computed `TokenAmount$` (`18` sole / `53` total `expr:Token.TokenAmount`, fixes *Grand Crescendo* `#743`) and `TargetMax$ X` on `Destroy` (fixes *Pest Infestation* `webatrice#270`). | `token_effect.cpp`, `target_spec.cpp`, `server_card_effects.cpp`, `script_support.cpp` | Wait for Row 1 (`script_support.cpp`) |
| **4. `W19-FIX-660-545-TOKEN-UNDO-CLEANUP`** | **Player Bugs (`#660`, `#545`)** | Repro & fix *Dowsing Dagger* (`#660`) `0/1` vs `0/2` token display mismatch across seats, and guard `Command_UndoResolve` graveyard->stack restore from entering the `SpellCast` block (`#545`). | `server_player.cpp`, `server_card_effects.cpp` | Wait for Row 3 (`server_card_effects.cpp`) |
| **5. `W19-ACTIVATION-TIMING-AND-LIMIT`** | **Pillar 01 (Middleware)** | Universal activation middleware: `param:ActivationLimit` (`17` sole), `ActivationPhases$` (`131` faces / `24` APIs), `PlayerTurn$` (`114` faces / `27` APIs), clearing `10` exact-2 `ChangeZone.ActivationPhases+PlayerTurn`. | `script_support.cpp`, `server_abilities.h`, `server_abilities.cpp`, `server_card.h` | Wait for Row 3 (`script_support.cpp`) |

---

### Track 2 — Targeting, Unless-Payer, Defined Mana & Event Triggers (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **6. `W19-TARGETS-MANY-AND-COUNTER-TARGETING`** | **Pillar 04** | Multi-target `targets:many` (`39` sole / `82` total — *Anthousa*, *Court of Cunning*, `10` priority decks) + `param:Counter.TargetValidTargeting` (`16` sole / `21` total — *Avoid Fate*, *Confound*). | `target_spec.cpp`, `effects/counter_pick.cpp`, `effects/counter_pick_handler.cpp` | Wait for Row 3 (`target_spec.cpp`) |
| **7. `W19-UNLESS-PAYER-PLAYER-AND-DEFINED-MANA`** | **Pillar 08** | `unless:payer:Player` / `EachPlayer` (`18` sole / `23` total — *Aether Rift*, *Argothian Wurm*) + `defined:Mana` (`14` sole / `15` total — *Belbe*, *Blinkmoth Urn*, *Eladamri's Vineyard*). | `effects/mana.cpp`, `effects/mana_handler.cpp`, `effects/discard_unless.cpp`, `effects/discard_unless_handler.cpp` | **Immediate** (disjoint!) |
| **8. `W19-TRIGGERS-VALIDSA-AND-ROLLEDDIE`** | **Pillar 07** | `trigger-param:SpellCast.ValidSA` (`14` sole / `38` total), `AbilityCast.ValidCard+ValidSA` (`15` exact-2 — *Ashnod the Uncaring*, *Battlemage's Bracers*), and `trigger:RolledDie` (`13` sole / `16` total — *As Luck Would Have It*). | `trigger_spec.cpp`, `trigger_mode.cpp`, `effects/dice_handler.cpp`, `server_trigger_offers.cpp` | Wait for `#829` (`trigger_spec.cpp`) |

---

### Track 3 — Zone-Move Positions/Counters & Delayed LKI / `AtEOT` (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **9. `W19-CHANGEZONE-LIBPOS-AND-CHANGENUM-EXPR`** | **Pillar 05 + 06** | Computed `expr:ChangeZone.ChangeNum` (`20` sole / `66` total — *Goblin Recruiter*, *Grozoth*) + `expr:ChangeZone.LibraryPosition` (`17` sole / `27` total — *Bury in Books*, *Bookwurm*). | `zone_move_spec.cpp`, `effects/zone.cpp`, `effects/zone_handler.cpp`, `count_expr.cpp` | Wait for Row 2 (`effects/zone_handler.cpp`) |
| **10. `W19-CHANGEZONE-STACK-PARENT-AND-WITHCOUNTERS`** | **Pillar 06** | `param:ChangeZone.WithCounters` (`15` sole / `51` total, `12` priority decks — *Luminous Broodmoth*, *Abuelo's Awakening*) + `defined:ChangeZone.Parent + zone:ChangeZone.Origin.Stack` (`13` exact-2 — *Ever After*, *Molten Birth*, *Mizzix's Mastery*). | `effects/zone.cpp`, `effects/zone_handler.cpp`, `server_etb_counters.cpp` | Wait for Row 9 (`effects/zone.cpp`) |
| **11. `W19-PUTCOUNTER-TRIGGEREDSOURCE-AND-ATEOT`** | **Pillar 02 + 07** | `defined:PutCounter.TriggeredSourceLKICopy` (`13` sole / `19` total — *Cazur*, *Aveline*) + generic `param:AtEOT` (`16` sole / `30` total — *Apprentice Necromancer*, *Ayara, Furnace Queen*). | `effects/counter_defined.cpp`, `effects/counter_defined_handler.cpp`, `defined_resolver.cpp`, `effects/delayed_trigger_handler.cpp` | Wait for `#826` (`counter_defined*`) |

---

### Track 4 — Continuous Grants, Land-Type Removal, Combat Statics & `NameCard` / Selectors (4 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **12. `W19-CONT-ADDTRIGGER-ADDSVAR-AND-ADDSTATIC`** | **Pillar 03** | `Continuous.AddTrigger` (`29` sole / `97` total) + `Continuous.AddSVar+AddTrigger` (`20` exact-2 — *Blue Mage's Cane*) + `Continuous.AddStaticAbility` (`17` sole / `48` total — *Acolyte of Bahamut*, *Dungeon Delver*, *Mendicant Core* prereq). | `statics/continuous.cpp`, `ability_grant.cpp`, `server_granted_abilities.cpp`, `server_effect_statics.cpp` | Wait for `#831` (`statics/continuous.cpp`) |
| **13. `W19-CONT-REMOVELANDTYPES-AND-COMBAT-STATICS`** | **Pillar 03 + 08** | `Continuous.RemoveLandTypes` (`14` sole / `21` total — *Blood Moon*, *Contaminated Ground*), `static:CantBlockBy` (`13` sole / `18` total), and `static:mode.AssignNoCombatDamage` (`14` sole / `24` total). | `statics/combat.cpp`, `server_combat_restrictions.cpp`, `server_combat.cpp`, `server_keyword_statics.cpp` | Wait for `#828` (`server_combat.cpp`) |
| **14. `W19-NAMECARD-AND-SELECTORS-YOU-WASCAST`** | **Pillar 04 + 09** | `api:NameCard + valid:NamedCard` (`13` exact-2 / `53` total — *Demonic Consultation*, *Cursed Scroll*), `valid:You` (`13` sole / `34` total — *Aegis of the Gods*, *Crystal Barricade*), `valid:wasCast + AffectedZone.Stack` (`17` exact-2 — *Chief Engineer*, *Dazzling Theater*). | `effects/choose.cpp`, `effects/choose_handler.cpp`, `card_script.cpp`, `valid_selector.cpp` | Coordinate with draft `#672` (`valid_selector.cpp`) |
| **15. `W19-DELAYED-LKI-AND-PHASE-LIFE-ISPRESENT`** | **Pillar 01 + 07** | `DelayedTrigger.RememberObjects.TriggeredAttackerLKICopy+TriggeredBlockerLKICopy` (`12` exact-2 — *Cockatrice*, *Deathgazer*) + `trigger-param:Phase.IsPresent` (`14` sole / `66` total) + `Phase.LifeAmount+LifeTotal` (`8` exact-2 — *Arguel's Blood Fast*). | `trigger_spec.cpp`, `server_trigger_offers.cpp`, `effects/delayed_trigger_handler.cpp` | Wait for Rows 8 & 11 |

---

### Track 5 — Webatrice Parity & Client Bug Fixes (1 PR, Sibling Repo `webatrice`)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **16. `W19-WEB-HAND-ACTIVATION-AND-FETCH-UX`** | **Webatrice UI (`#278`, `#635`, `#731`)** | Wire `ActivationZone$ Hand` abilities in Webatrice `HandCardMenu` (fixes `webatrice#278` *Gideon's Memorial*), deduplicate fetchland activation popups (`commander#635`), and allow per-mana color picks on hybrid filter lands (`Still-Manual` L460 / `#731`). | `webatrice` (`HandCardMenu`, mana picker, fetchland menu) | **Immediate** (Webatrice repo — disjoint!) |

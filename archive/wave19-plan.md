# Wave 19 Plan (2026-12-11 — Commander Closure, Open Bug Fixes & Pillar-First Engine Roadmap from `4a120c029`)

> **Refreshed Baseline (`4a120c029`, PR `#871`, 2026-12-11 23:45 CST — plus `#848` & `#870` merged):** `24,645 / 35,471` faces fully automated (**`69.5%`**), `2,341` partly automated (`6.6%`), `8,485` manual (`23.9%`); `24,555` with anything automated (`69.2%`); `26,198 / 36,875` abilities supported (**`71.0%`**), `5,218 / 7,774` `SP$` spells (`67.1%`), `2,056` vetoed (`5.8%`).
> **Remaining Blockers (`4a120c029`):** `10,826` blocked faces (`9,992` real Commander-eligible + `834` shelved non-Commander; `5,186` sole-blocker faces across `5,232` rules).
> **Priority Deck Audit (`73` deduplicated decks: `22` submitted + `51` seed):** **`60 / 65`** unique commanders full (**`24 / 24`** submitted commanders FULL — *Yuna, Grand Summoner* & *Magar of the Magic Strings* are already FULL at `4a120c029`! Only 5 seed commanders remain: *Magus Lucea Kane* in Row 1, plus 4 in [[wave20-plan]]).
> **Active / In-Flight (`2026-12-12 00:52 CST` — keep out of their file lanes until merged):** Merged `#831`–`#871`, `#848` (`GAP-LOG`), `#870` (`Ascend` / `City's Blessing`). Open `cockatrice-commander` PRs: `#873` (`PickShuffleTest`/`ZoneEffectTest`), `#872` (`Blessing` gates), `#672` (draft `MonoColor`); `webatrice` PRs: `#330` (`City's Blessing` UI), `#328` (submodule bump). Active `.slice-active` worktrees: `copy-exceptions-setcreaturetypes`, `trigger-discarded-all`, `static-assign-unblocked`, `counter-target-valid-targeting` (Row 6a), `changezone-with-counters` (Row 10a), `static-continuous-affectedx`.
> **Wave 19 Remaining Progress (as of `4a120c029`):** **1 Done** (Row 7), **4 Partial / In-Flight** (Rows 6, 8, 10, 13), **11 Unstarted** (Rows 1–5, 9, 11, 12, 14, 15, 16). Followed by the 4-wave runway [[wave20-plan]] $\rightarrow$ [[wave21-plan]] $\rightarrow$ [[wave22-plan]] $\rightarrow$ [[wave23-plan]].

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
| **1. `W19-MANA-SUBABILITY-YUNA`** | **Cmdr Unblock + Pillar 08** | Allow `SubAbility$` on `AB$ Mana` (`31` sole / `42` total `param:SubAbility` — *Yuna, Grand Summoner* is already FULL; **unblocks *Magus Lucea Kane***, *Astrolabe*, *Gemstone Caverns*). | `mana_ability.h`, `mana_ability.cpp`, `server_mana.cpp`, `script_support.cpp` | **Unstarted — Immediate** (`script_support.cpp` lane) |
| **2. `W19-FIX-727-SHOCKLAND-FETCH`** | **Player Bug (`commander#727`)** | Fix shockland `UnlessCost$ PayLife<2>` enters-tapped replacement skipped when a fetchland puts *Watery Grave* (etc.) onto the battlefield via `ChangeZone` from Library. | `effects/zone_handler.cpp`, `effect_support.cpp`, `server_game.cpp` | **Unstarted — Immediate** (`zone_handler.cpp` lane) |
| **3. `W19-FIX-743-270-XPAID-TOKEN-TARGETMAX`** | **Player Bugs (`#743`, `web#270`) + Pillar 05** | Support `Count$xPaid` / `SVar$X/Twice` computed `TokenAmount$` (`18` sole / `53` total `expr:Token.TokenAmount`, fixes *Grand Crescendo* `#743`) and `TargetMax$ X` on `Destroy` (`param:TargetMax` `10` total, fixes *Pest Infestation* `webatrice#270`). | `token_effect.cpp`, `target_spec.cpp`, `server_card_effects.cpp`, `script_support.cpp` | **Unstarted** — wait for Row 1 (`script_support.cpp`) |
| **4. `W19-FIX-660-545-TOKEN-UNDO-CLEANUP`** | **Player Bugs (`#660`, `#545`)** | Repro & fix *Dowsing Dagger* (`#660`) `0/1` vs `0/2` token display mismatch across seats, and guard `Command_UndoResolve` graveyard->stack restore from entering the `SpellCast` block (`#545`). | `server_player.cpp`, `server_card_effects.cpp` | **Unstarted** — wait for Row 3 (`server_card_effects.cpp`) |
| **5. `W19-ACTIVATION-TIMING-AND-LIMIT`** | **Pillar 01 (Middleware)** | Universal activation middleware: `param:ActivationLimit` (`17` sole), `ActivationPhases$` (`131` faces / `24` APIs), `PlayerTurn$` (`114` faces / `27` APIs), clearing `10` exact-2 `ChangeZone.ActivationPhases+PlayerTurn`. | `script_support.cpp`, `server_abilities.h`, `server_abilities.cpp`, `server_card.h` | **Unstarted** — wait for Row 3 (`script_support.cpp`) |

---

### Track 2 — Targeting, Unless-Payer, Defined Mana & Event Triggers (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **6. `W19-TARGETS-MANY-AND-COUNTER-TARGETING`** | **Pillar 04** | Multi-target `targets:many` (`40` sole / `84` total — *Anthousa*, *Court of Cunning*, `10` priority decks) + `param:Counter.TargetValidTargeting` (`16` sole / `21` total — *Avoid Fate*, *Confound*). | `target_spec.cpp`, `effects/counter_pick.cpp`, `effects/counter_pick_handler.cpp` | **Partial / In-Flight**: `counter-target-valid-targeting` **IN FLIGHT** (`cockatrice-w12-combat-reducecost`); remaining: `targets:many` (wait for Row 3) |
| **7. `W19-UNLESS-PAYER-PLAYER-AND-DEFINED-MANA`** | **Pillar 08** | `unless:payer:Player` / `EachPlayer` (`18` sole / `23` total — *Aether Rift*, *Argothian Wurm*) + `defined:Mana` (`14` sole / `15` total — *Belbe*, *Blinkmoth Urn*, *Eladamri's Vineyard*). | `effects/mana.cpp`, `effects/mana_handler.cpp`, `effects/discard_unless.cpp`, `effects/discard_unless_handler.cpp` | **DONE** (`#859` `UnlessPayer$ Player` + `#845` `Mana: Defined$`) |
| **8. `W19-TRIGGERS-VALIDSA-AND-ROLLEDDIE`** | **Pillar 07** | `trigger-param:SpellCast.ValidSA` (`14` sole / `40` total), `AbilityCast.ValidCard+ValidSA` (`5` sole / `43` total — *Ashnod the Uncaring*, *Battlemage's Bracers*), and `trigger:RolledDie` (`#843`). | `trigger_spec.cpp`, `trigger_mode.cpp`, `effects/dice_handler.cpp`, `server_trigger_offers.cpp` | **Partial**: `RolledDie` **DONE** (`#843`); remaining: `SpellCast/AbilityCast.ValidSA` (**Immediate**) |

---

### Track 3 — Zone-Move Positions/Counters & Delayed LKI / `AtEOT` (3 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **9. `W19-CHANGEZONE-LIBPOS-AND-CHANGENUM-EXPR`** | **Pillar 05 + 06** | Computed `expr:ChangeZone.ChangeNum` (`20` sole / `67` total — *Goblin Recruiter*, *Grozoth*) + `expr:ChangeZone.LibraryPosition` (`17` sole / `28` total — *Bury in Books*, *Bookwurm*). | `zone_move_spec.cpp`, `effects/zone.cpp`, `effects/zone_handler.cpp`, `count_expr.cpp` | **Unstarted** — wait for Row 2 & `changezone-with-counters` (`effects/zone_handler.cpp`) |
| **10. `W19-CHANGEZONE-STACK-PARENT-AND-WITHCOUNTERS`** | **Pillar 06** | `param:ChangeZone.WithCounters` (`15` sole / `52` total, `12` priority decks — *Luminous Broodmoth*, *Abuelo's Awakening*) + `defined:ChangeZone.Parent` + `zone:ChangeZone.Origin.Stack` (`35` / `47` total — *Ever After*, *Molten Birth*, *Mizzix's Mastery*). | `effects/zone.cpp`, `effects/zone_handler.cpp`, `server_etb_counters.cpp` | **Partial / In-Flight**: `changezone-with-counters` **IN FLIGHT** (`cockatrice-w12-trigger-mutate`); remaining: `Parent + Origin.Stack` (wait for Row 9) |
| **11. `W19-PUTCOUNTER-TRIGGEREDSOURCE-AND-ATEOT`** | **Pillar 02 + 07** | `defined:PutCounter.TriggeredSourceLKICopy` (`13` sole / `20` total — *Cazur*, *Aveline*) + generic `param:AtEOT` (`16` sole / `32` total — *Apprentice Necromancer*, *Ayara, Furnace Queen*). | `effects/counter_defined.cpp`, `effects/counter_defined_handler.cpp`, `defined_resolver.cpp`, `effects/delayed_trigger_handler.cpp` | **Unstarted — Immediate** (`effects/delayed_trigger_handler.cpp` lane) |

---

### Track 4 — Continuous Grants, Land-Type Removal, Combat Statics & `NameCard` / Selectors (4 PRs)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **12. `W19-CONT-ADDTRIGGER-ADDSVAR-AND-ADDSTATIC`** | **Pillar 03** | `static-param:Continuous.AddTrigger` (`28` sole / `96` total) + `static-param:Continuous.AddSVar` (`20` exact-2 — *Blue Mage's Cane*) + `static-param:Continuous.AddStaticAbility` (`17` sole / `48` total — *Acolyte of Bahamut*, *Dungeon Delver*, *Mendicant Core* prereq). | `statics/continuous.cpp`, `ability_grant.cpp`, `server_granted_abilities.cpp`, `server_effect_statics.cpp` | **Unstarted** — wait for `static-continuous-affectedx` (`statics/continuous.cpp`) |
| **13. `W19-CONT-REMOVELANDTYPES-AND-COMBAT-STATICS`** | **Pillar 03 + 08** | `static-param:Continuous.RemoveLandTypes` (`#862`), `static:CantBlockBy` (`13` sole / `18` total), and `static:mode.AssignNoCombatDamage` (`#861`). | `statics/combat.cpp`, `server_combat_restrictions.cpp`, `server_combat.cpp`, `server_keyword_statics.cpp` | **Partial**: `RemoveLandTypes` (`#862`) & `AssignNoCombatDamage` (`#861`) **DONE**; remaining: `static:CantBlockBy` (wait for `static-assign-unblocked`) |
| **14. `W19-NAMECARD-AND-SELECTORS-YOU-WASCAST`** | **Pillar 04 + 09** | `api:NameCard` + `valid:NamedCard` (`74` / `43` total — *Demonic Consultation*, *Cursed Scroll*), `valid:You` (`13` sole / `35` total — *Aegis of the Gods*, *Crystal Barricade*), `valid:wasCast` + `zone:Continuous.AffectedZone.Stack` (`39` / `73` total — *Chief Engineer*, *Dazzling Theater*). | `effects/choose.cpp`, `effects/choose_handler.cpp`, `card_script.cpp`, `valid_selector.cpp` | **Unstarted** — coordinate with draft `#672` (`valid_selector.cpp`) |
| **15. `W19-DELAYED-LKI-AND-PHASE-LIFE-ISPRESENT`** | **Pillar 01 + 07** | `DelayedTrigger.RememberObjects.TriggeredAttackerLKICopy+TriggeredBlockerLKICopy` (`12` exact-2 — *Cockatrice*, *Deathgazer*) + `trigger-param:Phase.IsPresent` (`14` sole / `67` total) + `trigger-param:Phase.LifeAmount` (`8` exact-2 — *Arguel's Blood Fast*). | `trigger_spec.cpp`, `server_trigger_offers.cpp`, `effects/delayed_trigger_handler.cpp` | **Unstarted** — wait for Rows 8 & 11 |

---

### Track 5 — Webatrice Parity & Client Bug Fixes (1 PR, Sibling Repo `webatrice`)

| PR Slice | Pillar / Kind | Scope & Exact Blockers (`e3d0f6ee8`) | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **16. `W19-WEB-HAND-ACTIVATION-AND-FETCH-UX`** | **Webatrice UI (`#278`, `#635`, `#731`)** | Wire `ActivationZone$ Hand` abilities in Webatrice `HandCardMenu` (fixes `webatrice#278` *Gideon's Memorial*), deduplicate fetchland activation popups (`commander#635`), and allow per-mana color picks on hybrid filter lands (`Still-Manual` L460 / `#731`). | `webatrice` (`HandCardMenu`, mana picker, fetchland menu) | **Unstarted — Immediate** (Webatrice repo — disjoint!) |

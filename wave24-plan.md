# Wave 24 Plan (`Still-Manual` Burn-Down & Silent Gameplay Polish)

> **Purpose:** Dedicated **`Still-Manual.md` Burn-Down & Silent Gameplay Polish** wave targeting high-impact partial-automation gaps on cards already marked Full/Partial in `forge_coverage_test` (`~700+` estimated `Still-Manual` face-instances across restricted mana, `MayPlay` costs, non-EOT pumps, Disguise Ward, `GainControl` attached permanents, non-mana unless costs, Finality counters, *River's Rebuke*, Commander Ninjutsu, Suspend, MustBlock, Phasing, Cumulative Upkeep, Dice/Coins, and reconnect sync).
> **Note:** Waves 19–23 already sweep `~18` of the top `25` overlap `Still-Manual.md` rows as byproduct of unlocking blocked engine seams; Wave 24 targets the remaining **silent-only** gameplay gaps not visible in `coverage-dump.tsv`.
> **Refresh Gate:** Run `bash C:/Users/Dan/projects/cockatrice-plans/manual-gap.sh --find ""` / audit remaining open `Still-Manual.md` rows after Wave 23 merges.

---

## Sizing & Parallel Policy

- **Pack command:** `python C:/Users/Dan/projects/cockatrice-plans/pack-slice.py --prepare-worktree --plan C:/Users/Dan/projects/cockatrice-plans/wave24-plan.md --row <N> --slug <slug>`
- **File ownership:** Every row owns **`<= 4` non-test files** and 1 subsystem. Serialize hot files across parallel launches:
  - `server_mana.cpp`: **Row 1 $\rightarrow$ Row 2**
  - `cost_payment.cpp`: **Row 1 $\rightarrow$ Row 6 $\rightarrow$ Row 12**
  - `server_game.cpp`: **Row 3 $\rightarrow$ Row 12 $\rightarrow$ Row 13**
  - `server_abilities.cpp`: **Row 4 $\rightarrow$ Row 9 $\rightarrow$ Row 11**
  - `server_combat.cpp`: **Row 4 $\rightarrow$ Row 10**
  - `server_trigger_offers.cpp`: **Row 4 $\rightarrow$ Row 9 $\rightarrow$ Row 13**
- **Freeze mega-tests:** Put new tests in focused `tests/rules/*_test.cpp` or `tests/movecard_tests/*_test.cpp` files; never append to `card_effects_test.cpp` or `card_script_test.cpp`.
- **Close resolved `Still-Manual.md` rows:** Every Wave 24 PR must close its corresponding open `Still-Manual.md` row(s) via `manual-gap.sh --done "<substr>" "#<pr>"` or `finish-slice.sh --close-gap`.

---

## Wave 24 PR Backlog (14 Slices across 4 Tracks)

### Track 1 — High-Volume Mana, Costs, Durations, Morph & Control Polish (6 PRs)

| PR Slice | Pillar / Kind | Scope & `Still-Manual.md` Targets | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **1. `W24-SM-MANA-RESTRICTVALID-AND-TAPSFORMANA`** | **`Still-Manual` L243 (`~177`), L119** | Enforce `RestrictValid$` restricted mana pools on `AB$ Mana` (creature-only / ability-only / commander-only mana instead of advisory flag) + `TapsForMana` bonus color pick when a tap produces 2+ mana kinds. | `mana_ability.cpp`, `cost_payment.cpp`, `server_mana.cpp`, `triggers/taps_for_mana.cpp` | **Immediate** (`server_mana.cpp`, `cost_payment.cpp` lane) |
| **2. `W24-SM-MAYPLAY-COST-OVERRIDES`** | **`Still-Manual` L195 (`~110`)** | Enforce `MayPlay` price overrides — free-cast (`WithoutManaCost`), alternate costs (`AltCost`), and spend-mana-as-any-color (`MaySpendManaAsAnyColor`). | `play_permission_static.cpp`, `statics/may_play.cpp`, `server_play_permissions.cpp`, `server_mana.cpp` | Wait for Row 1 (`server_mana.cpp`) |
| **3. `W24-SM-PUMP-DURATIONS-AND-DOUBLE-PT`** | **`Still-Manual` L143/L444/L466 (`~95`), L63, L144** | Auto-expire `UntilHostLeavesPlayOrEOT` and `UntilYourNextUpkeep` pumps + `PumpAll` `NumAtt$`/`NumDef$` `Double` + `KWChoice$` newly supported keywords. | `effects/pump_arm.cpp`, `server_card.h`, `server_game.cpp`, `server_pt_statics.cpp` | **Immediate** (`server_game.cpp` lane) |
| **4. `W24-SM-DISGUISE-WARD-AND-NINJUTSU-CMDR`** | **`Still-Manual` L58 (`~90`), L55** | Offer anonymous Ward `{2}` on face-down Disguise permanents without leaking hidden card name + `K:Commander ninjutsu` (*Yuriko, the Tiger's Shadow* from command zone). | `server_morph.cpp`, `server_abilities.cpp`, `server_combat.cpp`, `server_trigger_offers.cpp` | **Immediate** (`server_abilities.cpp`, `server_combat.cpp` lane) |
| **5. `W24-SM-GAINCONTROL-ATTACHED-PERMANENTS`** | **`Still-Manual` L239 (`~73`)** | Allow `GainControl` to steal attached Equipment/Auras cleanly while preserving attachment state, undo, and controller sync. | `effects/gain_control.cpp`, `effects/gain_control_handler.cpp`, `server_control_statics.cpp`, `effects/attach_handler.cpp` | **Immediate** (disjoint!) |
| **6. `W24-SM-UNLESS-NONMANA-COSTS`** | **`Still-Manual` L67 (`~60`)** | Support non-mana `UnlessCost$` options (`PayEnergy`, `Return`, `ExileFromGrave`, `AddCounter`, `SubCounter`) and non-mana unless costs asked of targeted/countered players. | `unless_spec.cpp`, `effects/discard_unless.cpp`, `effects/discard_unless_handler.cpp`, `cost_payment.cpp` | Wait for Row 1 (`cost_payment.cpp`) |

---

### Track 2 — Counters, Zone-Move Edge Cases, Suspend & Combat Requirements (4 PRs)

| PR Slice | Pillar / Kind | Scope & `Still-Manual.md` Targets | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **7. `W24-SM-FINALITY-COUNTERS-AND-ETB-OTHER`** | **`Still-Manual` L100, L371** | Automatically exile any creature with a finality counter when it would die + *Metallic Mimic*-style `ETBReplacement:Other` (other entering creatures of chosen type enter with counters). | `effect_support.cpp`, `server_etb_counters.cpp`, `etb_counter.cpp`, `server_card_effects.cpp` | **Immediate** (disjoint!) |
| **8. `W24-SM-CHANGEZONEALL-TARGETED-AND-DIG-CHOOSER`** | **`Still-Manual` L86 (`~10`), L138 (`~8`)** | Support `ChangeZoneAll` with a targeted player and battlefield origin (*River's Rebuke*, *Hurkyl's Recall*) + `Dig` `Choser$ Targeted` (target player chooses instead of caster). | `effects/zone_all.cpp`, `effects/zone_all_handler.cpp`, `effects/library_look.cpp`, `effects/library_look_handler.cpp` | **Immediate** (disjoint!) |
| **9. `W24-SM-SUSPEND-X-AND-COUNTERREMOVED-CAST`** | **`Still-Manual` L78–L81** | Expand `K:Suspend:X`, trigger free-cast whenever the last time counter is removed outside upkeep, support *Greater Gargadon* suspended exile gate, and Suspend as special action (CR 116.2f). | `server_abilities.cpp`, `server_counter.cpp`, `server_trigger_offers.cpp`, `valid_selector.cpp` | Wait for Row 4 (`server_abilities.cpp`, `server_trigger_offers.cpp`) |
| **10. `W24-SM-COMBAT-MUSTBLOCK-EVASION-AND-CHOOSER`** | **`Still-Manual` L152–L154, L215** | Enforce full evasion checks on `MustBlock` (menace, shadow, landwalk, protection) + `MustBlock` `Choices$`/`Chooser$` and `ValidTgts$ Creature.DefenderCtrl` (*Avalanche Tusker*). | `effects/must_block.cpp`, `effects/must_block_handler.cpp`, `server_combat_restrictions.cpp`, `server_combat.cpp` | Wait for Row 4 (`server_combat.cpp`) |

---

### Track 3 — Phasing, Cumulative Upkeep, Dice/Coins & Reconnect State Sync (3 PRs)

| PR Slice | Pillar / Kind | Scope & `Still-Manual.md` Targets | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **11. `W24-SM-PHASING-PROTECTION-AND-LOYALTY-X`** | **`Still-Manual` L24, L28, L30, L121, L314** | Complete Phasing arrow/Imprinted cleanup + `PhaseIn` activation, player protection (`ValidPlayers$` / protection from everything), and X loyalty costs (`SubCounter X`). | `server_phasing.cpp`, `protection_spec.cpp`, `effects/protection_all_handler.cpp`, `server_abilities.cpp` | Wait for Row 9 (`server_abilities.cpp`) |
| **12. `W24-SM-CUMULATIVE-UPKEEP-AND-DICE-COINS`** | **`Still-Manual` L16–L17, L25–L26, L405 (`~20`)** | Non-mana / variable / other-payer Cumulative Upkeep costs + multi-die/modifier `RollDice` (`Amount$ 2`, `RememberSVarAmount`) + `FlipCoin` (`FlipUntilYouLose`, `Amount`, per-player flips). | `effects/dice.cpp`, `effects/dice_handler.cpp`, `server_game.cpp`, `cost_payment.cpp` | Wait for Rows 3 & 6 (`server_game.cpp`, `cost_payment.cpp`) |
| **13. `W24-SM-TRIGGERS-WEREWOLF-EFFECTLIMIT-RECONNECT`** | **`Still-Manual` L120, L123, L289** | Count graveyard/exile casts for Werewolf last-turn spell count, enforce `ActivationLimit` on `fromEffect` triggers, and sync Fog/Goad active rules state in `fillRulesGameState` on client reconnect. | `turn_history.cpp`, `server_trigger_offers.cpp`, `server_game.cpp`, `server_rules_support.cpp` | Wait for Rows 9 & 12 (`server_trigger_offers.cpp`, `server_game.cpp`) |

---

### Track 4 — Webatrice Reconnect Badges, Restricted Mana & Anonymous Ward UX (1 PR, Sibling Repo `webatrice`)

| PR Slice | Pillar / Kind | Scope & `Still-Manual.md` Targets | Files Owned (`<= 4` non-test) | Parallel Lane |
|---|---|---|---|---|
| **14. `W24-WEB-RECONNECT-AND-RESTRICTED-MANA-UX`** | **Webatrice UI (`Still-Manual` L58, L123, L243)** | Render Fog/Goad reconnect badges from `fillRulesGameState`, display restricted-mana pool tooltips/spending indicators, and show anonymous Disguise Ward `{2}` prompts without leaking card identity. | `webatrice` (`ManaPoolBar`, `CardBadges`, `WardPrompt`, proto sync) | Wait for Rows 1, 4 & 13 (Webatrice repo) |

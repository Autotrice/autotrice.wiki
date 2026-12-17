# Wave 10 plan (2026-12-07 — High-Impact Silent Fixes, Commander Staples, Coupled Bundles & Webatrice UI Parity)

> **Status: Retired / Historical** — superseded by `[[wave15-plan]]` (pillar-first roadmap) and `[[Current-Priorities]]`.

Queued next after Wave 9 Round 4 drains ([wave9-next-candidates-4.md](wave9-next-candidates-4)). Picks up the highest-ROI tracks outside Round 4's `Sole Faces` list: silent runtime gaps in [Still-Manual.md](Still-Manual), submitted-deck Commander staples in [deck-audit.md](deck-audit), invisible multi-blocker bundles in [remaining-blockers-full.md](remaining-blockers-full), and Webatrice UI parity.

**Baseline (post-`COV-REGEN10` `#504` at `95d89260a`, prior to `#505`–`#515` + Round 4):**
- **Forge coverage:** `21,365 / 35,471` full (**60.2%**), `2,970` partial (8.4%), `11,136` manual (31.4%); `21,904` anything automated (**61.8%**).
- **Priority decks (`54` decks: `3` submitted, `51` seed):** `1,452 / 2,428` unique non-basic cards full (**59.8%**), `3,460 / 4,868` weighted slots full (**71.1%**).
- **`Still-Manual.md`:** `243` open items across `130` areas (`125` numeric rows totaling `~4,956` faces, including `~1,268` Aura-attachment faces).
- **Webatrice:** `0` open PRs (`#242` Morph/Disguise+Suspend UI and `#243` submodule bump to `822a4a008` merged); `3` open issues (`#217`, `#157`, `#133`).

---

## PR-Combining Policy

Combine or split work based on shared file ownership, blast radius, and parallel safety:

- **Combine into one PR** when changes touch the **same hot files/helpers** (`server_mana.cpp`, `server_player.cpp`, `token_effect.cpp`, `copy_permanent.cpp`, `apps/web/src/`) and don't add independent `.proto` schema changes. Combining cuts CI churn, avoids rebase conflicts between sibling PRs, and keeps related tests together.
- **Keep separate** when a change modifies a **high-blast-radius core lifecycle path** (e.g., `enterPermanentSpell` affecting ~1,268 Auras), adds **isolated `.proto` fields**, or touches **disjoint files** so multiple workers can ship in parallel without serialization.

---

## Wave 10 PR Backlog (15 Planned PRs across 4 Tracks)

### Track 1 — High-Impact Silent `Still-Manual.md` Fixes (7 PRs)

These cards are already counted as "automated" by `forge_coverage_test` (except where noted), so fixing them yields the biggest real-game improvement per line changed.

| PR Slice | Combined? | Scope & Items Covered | Files Owned | Parallel-Safe Now? |
|---|---|---|---|---|
| **1. `W10-AURA-ATTACH`** | **Separate** *(high blast radius)* | Attach Aura spells with only `K:Enchant:` onto their targeted permanent on resolve (`~1,268` faces — largest single row in `Still-Manual.md`), checking `CantAttach` + clean undo | `effects/permanent_handler.cpp` (`enterPermanentSpell`), `server_card_effects.cpp` (only if undo hook needed) | Wait for `#512`/`#514`/`#516` (`server_card_effects.cpp`), or keep cleanly inside `permanent_handler.cpp` |
| **2. `W10-ETB-TRIGGERS-AND-REPLACEMENTS`** | **Combined (2)** | (a) Non-token cards entering via effects (`ChangeZone`, `ChangeZoneAll`, `Dig`, `DigUntil`, library search) fire `ChangesZone` ETB triggers (`server_game.cpp:1650` `TOKEN-ETB`); (b) Token ETBs run `applyEnterReplacements` (`etbCounter` + enters-tapped replacements) | `server_game.cpp` (`offerZoneBatches`), `server_abstract_participant.cpp`, `server_card_effects.cpp` | **No** — wait for `#516` + Round 4 (`TRIGGER-MODES-4`) |
| **3. `W10-SPELLCAST-EXILE-AND-GRAVE`** | **Combined (5+ rows)** | Emit `Event::SpellCast` for casts from **exile** (Foretell, Madness, Cascade, Discover, Adventure — closes **4+ `Still-Manual.md` rows at once**) and **graveyard / library** (`server_player.cpp:769`) | `server_player.cpp`, `server_game.cpp`, `effects/cascade_handler.cpp`, `effects/discover_handler.cpp` | **Yes** (check `server_game.cpp` vs Round 4 turn hooks) |
| **4. `W10-GRAVEYARD-REDIRECT-MILL-COUNTER`** | **Separate** *(tiny, isolated fix)* | Wire `effectsupport::moveVerdict` (`Rest in Peace`, `Leyline of the Void`) into `Step::Mill` and `Step::Counter` (existing `TODO(replacement-effects S2)` at `server_card_effects.cpp:3205, 4120-4144`) | `server_card_effects.cpp`, `effect_support.cpp` | **No** — wait for `#512`/`#514`/`#516` (trivial after they merge) |
| **5. `W10-KEYWORD-COUNTERS-AND-SBA`** | **Combined (2)** | (a) Keyword counters (`Flying`, `Lifelink`, `Deathtouch`, `Indestructible`, etc.) grant keywords in `grantedKeywordsOf`/`combatKeywordsOf` + unblock graveyard-return keyword counters (`~94` faces); (b) Wire `SbaFinding::CounterCancel` (`+1/+1` + `-1/-1` annihilation, `CR 704.5q`) in `server_sba.cpp:252, 430` | `server_sba.{h,cpp}`, `server_card.cpp`, `server_combat.cpp`, `server_cast_restrictions.cpp`, `effects/zone.cpp` | Wait for Round 4 `COMBAT-STATICS` (`server_combat.cpp`) |
| **6. `W10-MANA-PAYCOST-BUNDLE`** | **Combined (3)** *(split `Escape` off only if prompt logic grows)* | (a) `Command_PayCost` uses `AddAbility$`-granted mana abilities (`server_mana.cpp:992`, `~96` faces); (b) Phyrexian, snow, and twobrid shard support in `cost_payment.cpp` (`~60` faces); (c) `Escape` graveyard-exile card-pick payment (`~32` faces) — **`~188` total faces** | `server_mana.cpp`, `cost_payment.cpp`, `cost_modifier.cpp` | **Yes** (`server_mana.cpp` & `cost_payment.cpp` free after `#496`) |
| **7. `W10-SELECTOR-BLOCKING-AND-AUDIT`** | **Combined (2)** | (a) Populate `blockingKnown`/`blocking` in `serverrules::factsOf` (`~185` silent faces); (b) Teach `forge_coverage_test.cpp`'s `ValidTgts$` audit to recognize player/any nouns (`Player` 1,174, `Any` 956, `Opponent` 855 — eliminating `2,985 / 3,405` false positives so the real `~420` selector gaps stand out) | `server_rules_support.cpp`, `tests/rules/forge_coverage_test.cpp` | **Yes** (check `valid_selector.cpp` vs `#512`/`#516`/`THIS-TURN-ENTERED` — this only edits `server_rules_support.cpp` + `forge_coverage_test.cpp`) |

---

### Track 2 — Submitted Commander Deck Staples ([deck-audit.md](deck-audit), 4 PRs)

Prioritizes blockers from the 3 real submitted decks + 51 seed decks (`54` total) not covered by Round 4:

| PR Slice | Combined? | Scope & Cards Unlocked | Files Owned | Parallel-Safe Now? |
|---|---|---|---|---|
| **8. `W10-STAPLES-CHOSENTYPE-AND-CANTCHANGELIFE`** | **Combined (2)** | (a) `type:ChosenType` (`#1` sole blocker in `deck-audit.md` — *Roaming Throne*, *Metallic Mimic*); (b) `static:mode.CantChangeLife` (*Teferi's Protection*, *Perch Protection* — 8 decks) | `libcockatrice_rules/.../statics/`, `server_card_effects.cpp` (`Step::Life` / gain/lose life guards), `valid_selector.cpp` (only if needed beyond existing `choose.cpp`) | Wait for `VALID-TAIL`/`#512`/`THIS-TURN-ENTERED` on `valid_selector.cpp` |
| **9. `W10-STAPLES-CHANGEZONE-REANIMATE`** | **Combined (3)** | (a) `param:ChangeZone.StaticEffect` (`#2` sole — *Enduring Vitality*, *Enduring Curiosity*, *Enduring Tenacity*); (b) `param:ChangeZone.OriginAlternative` (`#3` sole — *Finale of Devastation*, *Invasion of Arcavios*); (c) `defined:ChangeZone.ExiledWith` + `zone:ChangeZone.Origin.Exile` (`18` exact-2 faces — *Champions of the Perfect*) | `effects/zone.cpp`, `zone_move_spec.cpp`, `defined_resolver.cpp`, `effects/zone_handler.cpp` | **No** — sequence cleanly after `#516` (`CHANGEZONE-V5`) |
| **10. `W10-STAPLES-MANA-AMOUNT`** | **Separate** *(disjoint files, immediate parallel lane)* | `expr:Mana.Amount` dynamic mana expressions (*Mana Drain*, *Nykthos, Shrine to Nyx*, *Klauth*, *Culling Ritual* — **15 priority decks**) | `mana_ability.cpp`, `count_expr.cpp`, `server_mana.cpp` | **Yes** *(coordinate with Round 4 `EXPR-AMOUNTS-4` only if both add the same `Count$` terms)* |
| **11. `W10-STAPLES-COPY-EXCEPTIONS`** | **Combined (2)** | (a) Common `copy:exceptions` (`NonLegendary`, `AddTypes`, `AddKeywords`, `SetPower`/`SetToughness`, reusing `#416` ETB-clone support); (b) `defined:CopyPermanent.TriggeredCardLKICopy` (*Miirym*, *Vaultborn Tyrant*, *Astral Dragon*, *Bramble Sovereign* — **13 priority decks**) | `copy_spec.{h,cpp}`, `effects/copy_permanent.cpp`, `effects/copy_permanent_handler.cpp`, `defined_resolver.cpp` | **Yes** (`copy_*` files are completely uncontested right now) |

---

### Track 3 — Multi-Blocker Coupled Bundles (3 PRs)

Targets high-frequency exact multi-blocker signatures invisible to Round 4's `Sole Faces` filter. *(Note: `Continuous.AddSVar` + `AddTrigger` [25 exact-2] and `PlayerCountOpponents` + `CheckSVar/SVarCompare` [16 exact-3] overlap Round 4's `CONT-GRANTS-4` and `EXPR-AMOUNTS-4`, so they are left to Round 4 / post-Round-4 regen rather than duplicated here.)*

| PR Slice | Combined? | Scope & Exact Bundles | Files Owned | Parallel-Safe Now? |
|---|---|---|---|---|
| **12. `W10-COUPLED-PUMP-AND-SUPPORT`** | **Combined (2)** | (a) `expr:Pump.NumAtt` + `expr:Pump.NumDef` (`36` exact-2 — *Ambergris, Agent of Tyranny*); (b) `counter:PutCounter.type` + `param:PutCounter.Support` (`14` exact-2 — *Aerie Auxiliary*, Support N) — **50 exact-2 faces** | `effects/pump.cpp`, `effects/pump_arm.cpp`, `effects/counter_defined.cpp`, `effects/counter_defined_handler.cpp` | **Yes** (`pump_arm.cpp` and `counter_*` are uncontested) |
| **13. `W10-TOKEN-OWNER-TARGETED`** | **Combined (2)** | (a) `token-owner:Targeted` + `token-param:ValidTgts` (`14` exact-2, 10 priority decks: *Baffling End*, *Forbidden Orchard*); (b) `token-param:ConditionCheckSVar` + `ConditionSVarCompare` (`15` exact-2 — *Containment Breach*) — **29 exact-2 faces** | `token_effect.cpp`, `effects/fixed_tokens_handler.cpp`, `link_condition_gate.cpp` | Wait only for `#515` check *(already merged! Check `token_effect.cpp` vs Round 4 `TOKEN-TAIL`)* — mostly **Yes** after quick check |
| **14. `W10-CHANGEZONE-MILL-PICK`** | **Separate** *(sequences behind `#516` + PR 9)* | `ChangeZone.ChangeType` + `Hidden` + `SelectPrompt` + `targets:none` + `Origin.Graveyard,Exile` (`19` exact-5 faces — *Barrowgoyf*, *Ainok Wayfarer*) | `effects/zone.cpp`, `effects/zone_handler.cpp`, `effect_support.cpp` | **No** — sequence after PR 9 (`W10-STAPLES-CHANGEZONE-REANIMATE`) |

---

### Track 4 — Webatrice UI Parity & Wave Boundary Hygiene (1 PR + Operational Checklist)

| Item | Combined? | Scope | Files Owned | Parallel-Safe Now? |
|---|---|---|---|---|
| **15. `W10-WEB-MECHANIC-BADGES-AND-QUEUE`** | **Combined (1)** | Wire already-synced proto fields (from `#243` `822a4a008`) into UI: **Suspected** badge (`ServerInfo_Card.suspected`), **Extra-turn / Skip-turn queue** indicator (`Event_GameStateChanged.extra_turn_players`/`skip_turn_players`), and **Ring-bearer / Ring level / Dungeon** room indicators | `apps/web/src/...` *(proto fields already present in `@cockatrice/sockatrice`)* | **Yes** (`DanFLewis/webatrice` has `0` open PRs) |
| **Issue Triage** | Operational | Retest & close `webatrice#217` (*Resurgent Belief* Suspend) & `#133` (*Summon: Bahamut*), decide `#157` (Saga UX) | GitHub issues only | Anytime |
| **Boundary Regen** | Operational *(post-Round 4)* | Run `COV-REGEN11` + refresh `deck-audit.md` + regenerate `remaining-blockers-full.md`; archive old `Plan.md` log entries (bring `Plan.md` back from ~41 KB under ~20 KB Rule 13 target); optionally run `prune-web-worktrees.sh` | `docs/forge-coverage.md`, `cockatrice-plans/`, `cockatrice-commander.wiki/` | After Round 4 drains |

---

## Parallel Launch Schedule

- **Start immediately alongside Round 4 (7 parallel-safe PRs, non-overlapping files):**
  1. `W10-MANA-PAYCOST-BUNDLE` (`server_mana.cpp`, `cost_payment.cpp`)
  2. `W10-STAPLES-COPY-EXCEPTIONS` (`copy_spec.*`, `copy_permanent*`, `defined_resolver.cpp`)
  3. `W10-COUPLED-PUMP-AND-SUPPORT` (`pump*`, `counter_defined*`)
  4. `W10-TOKEN-OWNER-TARGETED` (`token_effect.cpp`, `fixed_tokens_handler.cpp`, `link_condition_gate.cpp`)
  5. `W10-SELECTOR-BLOCKING-AND-AUDIT` (`server_rules_support.cpp`, `forge_coverage_test.cpp`)
  6. `W10-STAPLES-MANA-AMOUNT` (`mana_ability.cpp`, `count_expr.cpp`) *(check `count_expr.cpp` vs Round 4 `EXPR-AMOUNTS-4`)*
  7. `W10-WEB-MECHANIC-BADGES-AND-QUEUE` (`webatrice/apps/web/src/...` — zero PR contention)
- **Start right after Round 4 / `#516` drains (8 PRs touching contended core files):**
  - First wave post-`#516`: `W10-AURA-ATTACH`, `W10-GRAVEYARD-REDIRECT-MILL-COUNTER`, `W10-SPELLCAST-EXILE-AND-GRAVE`, `W10-KEYWORD-COUNTERS-AND-SBA`, `W10-STAPLES-CHOSENTYPE-AND-CANTCHANGELIFE`, `W10-STAPLES-CHANGEZONE-REANIMATE`
  - Second wave: `W10-ETB-TRIGGERS-AND-REPLACEMENTS`, `W10-CHANGEZONE-MILL-PICK` -> then `COV-REGEN11` & `Plan.md` log archive.

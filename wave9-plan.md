# Wave 9 plan (2026-12-07 — Shared Engine Primitives, Bundle Unlocks & Webatrice Parity)

Supersedes [wave8-plan.md](wave8-plan) for all new slices while the last two Wave 8 `K:` slices finish (`KW-SUSPEND2`, `KW-MORPH`). (`#436`, `#424`, `#432`, `#434`, and `#435` have all merged.)

**Baseline (`commander-rules` `2b558b2bb` / `429d65cd9`, `35,471` faces):**
- **Script coverage:** `19,421` full (`54.8%`), `3,039` partial (`8.6%`), `13,011` manual (`36.7%`) -> `16,050` script-blocked faces (`15,104` excluding `946` non-Commander/Alchemy/Planechase/Archenemy/Un-set faces). `8,621` (`53.7%`) of blocked faces have 2+ blockers.
- **Commander priority decks (`deck-audit.md`, 53 seed decks):** `1,260 / 2,375` unique cards full (`53.1%`), `65.2%` weighted by deck slots.
- **Partial leftovers (`Still-Manual.md`):** `54` open items across `36` areas (tracked inside the `19,421` automated bucket).
- **Keywords (`K:`):** `4,909` spec-parsed (`4,628` completely; `485` unparsed lines across 11 keywords) + `13,514` without a spec parser (mostly evergreen combat/timing keywords; major unmodelled/partial ones are `Morph`, `Suspend`, `Madness`, `Echo`, `StickerSheet`).
- Full data breakdown: [remaining-blockers-full.md](remaining-blockers-full).

---

## Policy & Ranking Upgrade

1. **Green CI baselines & `pr-watch` merge gate remain P0.**
2. **Bundle-aware Rule 12 ranking:** Because `53.7%` of blocked faces have 2+ blockers, prioritize server slices by **Bundle-Cleared + Unblocked Faces** (cross-cutting primitives + coupled blocker pairs/triples in [remaining-blockers-full.md](remaining-blockers-full)), alongside `Sole blockers`, `K:` keyword gaps, and `Still-Manual.md` items (half weight). Exclude the `946` shelved non-Commander/Alchemy/Planechase/Archenemy/Un-set faces (`MakeCard`, `Seek`, `Perpetual`, `Specializes`, `ChaosEnsues`, `SetInMotion`, `CrankContraption`, `StickerSheet`, `Ante`).
3. **Commander Staple Quick-Wins lane:** Maintain a dedicated parallel track for high-frequency Commander staples from [deck-audit.md](deck-audit) that sit on 6–16+ decks with small sole/coupled blockers.
4. **Handler-boundary & parallel-lane discipline:** Keep the stateful `resolveImpl` / `undo` orchestrator together in `server_card_effects.cpp` (splitting that core state machine would risk state-tracking / rollback drift). Instead, keep routing self-contained mechanics through the existing `effects/*_handler.cpp` (`EffectHandler` + `ResolveUndoStep::Handler`) boundary, and pair at most 1 `server_card_effects.cpp` PR at a time with parallel `effects/*_handler.cpp`, `libcockatrice_rules` (`count_expr.cpp`, `valid_selector.cpp`, `static_condition.cpp`, `replacement_spec.cpp`, `cost_payment.cpp`), and Webatrice lanes.
5. **Local resource hygiene:** Keep running all C++ builds through `build-slot.sh` (with shared `ccache` `C:/Users/Dan/.cache/ccache`), all Webatrice checks through `web-slot.sh`, and prune stale worktrees via `prune-worktrees.sh` / `prune-web-worktrees.sh` (`clean-builds.sh`).

---

## P0 — Immediate Baseline, Wave 8 Drain & Blind-Spot Fixes

| Task | Repo | Scope / Action | Notes |
|---|---|---|---|
| **Drain remaining Wave 8 work & submodule bump** | server/web | Land `KW-SUSPEND2`, `KW-MORPH`, and `webatrice#238` (`vendor/cockatrice` bump) | `#436`, `#424`, `#432`, `#434`, `#435` merged `2026-12-07` |
| **Keep `server_card_effects.cpp` orchestrator unified** | server | Keep `resolveImpl`/`undo` state machine in `server_card_effects.cpp`; route new self-contained APIs to `effects/*_handler.cpp` (`EffectHandler` + `ResolveUndoStep::Handler`) | Avoids state/undo drift; leaves parallel `effects/` + `libcockatrice_rules` lanes uncontested |
| **Gate CI with `sim_runner --tier=a`** | server | Run `sim_runner --tier=a` in `server-tests.yml` (unlabelled `bench`) | Catches 4P runtime regressions as Tier 1 primitives change core paths |
| **Close coverage measurement blind spots** | server | Add informational `ValidTgts$` selector audit + `Cost$` v1 payability gap (`3,683` unpayable `A: Cost$` lines) to `forge_coverage_test` | Currently `ValidTgts$` values are not validated and `Cost$` v1 failures don't veto |

---

## P1 — Tier 1: Shared Engine Primitives (Highest Overlap & Bundle Synergy)

Shipping these shared infrastructure layers collapses ~1,100+ rule strings into 5 core primitives and takes full automation from **54.8% -> ~67.4% overall (~70%+ of paper Commander)**:

| Rank | Slice | Rules Collapsed | Sole | Cleared (+Synergy) | Touched | Core Files / Scope |
|--:|---|--:|--:|--:|--:|---|
| 1 | **`CONDITION-GATE`** | 329 | 262 | **610 (+348)** | **2,043** | Shared `ConditionPresent` / `ConditionDefined` / `ConditionCompare` / `ConditionCheckSVar` + `IsPresent` / `SVarCompare` evaluator across `A:`/`T:`/`S:`/`Token:` |
| 2 | **`EXPR-COUNT-2`** | 107 | 573 | **675 / +728 cumul** | **1,855** | Coupled pairs `expr:Pump.NumAtt`+`NumDef` (45 exact-2) & `token-param:TokenPower`+`TokenToughness` (38 exact-2), plus remaining `expr:*` + `static:count` (`count_expr.cpp`) |
| 3 | **`LKI-TRIGGERED`** | 214 | 367 | **423 (+56)** | **1,213** | `TriggeredNewCardLKICopy` (194), `TriggeredAttackerLKICopy` (94), `TriggeredTarget`/`TriggeredPlayer`/`TriggeredDefendingPlayer` LKI capture |
| 4 | **`CHANGEZONE-V2`** | 193 | 306 | **477 (+171)** | **1,800** | `WithCountersType`+`WithCountersAmount` (20 exact-2, *Arc Blade*), `AlternativeDecider`+`DestinationAlternative`+`LibraryPositionAlternative` (21 exact-3, *Aether Gust*), `ChangeType`/`Hidden`/`DefinedPlayer`/`Chooser`/`Shuffle`, `Origin.Exile/Hand/Command` |
| 5 | **`REMEMBERED-PLAY`** | 312 | 120 | **156 (+36)** | **1,612** | `RememberObjects`/`RememberChanged`/`ForgetOtherRemembered`, `Play.Valid+ValidSA+nothing-remembered` (154 faces; 17 exact-3 *Baral's Expertise*), `trigger:remembered`, `replacement:remembered` |

---

## P2 — Tier 2: High-Yield Coupled Bundles & Commander Staple Quick-Wins

Great for parallel workers alongside Tier 1 (largely independent files):

### Coupled Bundles
| Slice | Cleared / Touched | Notes / Key Signatures |
|---|--:|---|
| **`SET-PT-STATION`** | ~100+ cleared / 576 touched | `SetPower`+`SetToughness` on `Continuous` & `Animate` (102 faces with all 4; 21 exact-2 *Aettir and Priwen*) + `Station` thresholds (29 exact-6 *Atmospheric Greenhouse*, 69 `K:Station` lines, closes `Station` in `Still-Manual.md`) |
| **`CONT-GRANTS-2`** | 212 cleared (+49) / 655 touched | `Continuous.AddSVar` + `AddTrigger` (28 exact-2 *Blue Mage's Cane*), `AddAbility.*`, `AddStaticAbility`, `grants:*` |
| **`TRIGGER-GATES-2`** | 288 cleared (+58) / 836 touched | `Phase.TriggerZones`/`ValidPlayer`/`Phase`, `TriggerZones.Graveyard/Command/Exile` (also helps `Suspend`), `ChangesZone.Static`, `Werewolf` transform pair (58) |
| **`ATTACH-NONSPELL`** | 92 cleared (+47) / 220 touched | `attach:not-a-spell` + `param:Attach.Defined` (102 together, 15 exact-2; *Mithril Coat*/*Animate Dead*) + `param:Attach.Object` |
| **`MAYLOOKAT-TOPLIB`** | 22 exact-3 | `Continuous.MayLookAt` + `valid:TopLibrary` + `AffectedZone.Library` (hits 12 priority decks: *Realmwalker*, *Oracle of Mul Daya*, *Traveling Chocobo*) |
| **`POPULATE`** | 21 exact-3 | `CopyPermanent.Populate` + `source:CopyPermanent` + `defined:CopyPermanent.` |
| **`BOLSTER`** | 20 exact-3 | `PutCounter.Bolster` + `counter:PutCounter.type` + `targets:none` |
| **`DELAYED-TRIGGER`** | 18+ exact-4 / 171 touched | `delayed:mode.ChangesZone` + `Origin` + `Destination` + `ValidCard` (*A Good Day to Die*) |
| **`UNLESS-COSTS`** | 203 cleared / 335 touched | `unless:cost:*` (`Discard<1/Card>` 52, `Sac<1/Creature>`, `PayLife`, `X`/`Y`) + `unless:payer:*` |

### Commander Staple Quick-Wins (`deck-audit.md`)
- `valid:hasABasicLandType` (16 seed decks — *Boseiju, Who Endures*)
- `ChangeZoneAll.ValidTgts` + `targets:ChangeZoneAll` (16 seed decks — *Bojuka Bog*, *Rakdos Charm*, *Endurance*)
- `expr:Mana.Amount` (15 seed decks — *Mana Drain*, *Nykthos, Shrine to Nyx*, *Culling Ritual*)
- `reflect:Is` (12 seed decks — *Plaza of Heroes*, *Chrome Mox*, *Mox Amber*)
- `defined:Pump.You` + `Protection from everything` (12 seed decks — *Teferi's Protection*, *The One Ring*)
- `trigger-mana:effect` (8 seed decks — *Kinnan, Bonder Prodigy*, *Dictate of Karametra*)
- `mana-cost:Sac<1/Creature>` (7 seed decks — *Ashnod's Altar*, *Phyrexian Altar*, *Phyrexian Tower*)
- `replacement:Moved.DBTap` (17 sole weight — *Game Trail* / Reveal lands) & `replacement:AddCounter.AddOneMoreCounters` (*Hardened Scales*, *Pir*)

---

## P3 — Tier 3: `Still-Manual.md` Cross-Mechanic Closures & Webatrice Parity

### Server Partial Closures & `K:` Tail
- **`SpellCast` triggers from exile:** closes **3** `Still-Manual.md` rows at once (`Foretell`, `Madness`, `Cascade`).
- **Foretell `{2}` payment:** largest server-side `Still-Manual.md` numeric item (`~55` faces).
- **Remaining `K:` parser gaps:** `ETBReplacement` (`264` of `430` — choice zones/copy exceptions), `etbCounter` (`52` of `479`), `Class` (`46` of `76`), `Equip` (`31` of `656`).

### Webatrice Lane (`DanFLewis/webatrice`, 1 auto-bump PR `#238` + 4 open issues)
- **Morph / Disguise UI:** Cast face down (`{3}`) & Turn face up (pay cost) actions — `~200` faces, largest single item in `Still-Manual.md`.
- **Open issues triage (5 closed `#200`/`#195`/`#129`/`#108`/`#94`; 4 open):**
  - `#217` (*Resurgent Belief* / Suspend) — in progress on server (`#434` merged; `KW-SUSPEND2` remaining).
  - `#133` (*Summon: Bahamut* attack/block hints, labeled `question`) — needs retesting (`#198` deployed).
  - `#157` (Saga chapter resolution / any-order UX) — awaiting input on whether remaining generic-coverage gaps keep it open or close it.
  - `#235` (`[low priority]` commander duplicated when loading decklists in the editor).

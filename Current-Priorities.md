# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `tasogare-digitalily/webatrice` (`main`), ranked per `[[Prioritization-Methodology]]`.

> **Refreshed Baseline (`0dd8a7ebe`, PR `#1187`, 2026-12-14):** `26,787 / 35,471` faces full (**`75.5%`**), `1,917` partly automated (`5.4%`), `6,767` manual (`19.1%`), `28,414 / 36,941` abilities supported (**`76.9%`**), `5,650 / 7,774` spells (`72.7%`). Blocked faces: **`8,684`** total = **`7,881` real Commander-eligible** (`4,026` sole + `3,855` multi) + **`803` shelved**. Priority decks (`73` deduplicated: `22` submitted + `51` seed — `[[deck-audit]]`): **`60 / 65` commanders full (`24 / 24` submitted FULL)**, **`5,676 / 6,720` weighted deck-slots full (`84.5%`)**, **`2,316 / 3,018` unique non-basics full (`76.7%`)**. Open `[[Still-Manual]]` rows: **`409`** across `191` areas (16 shipped Wave 23–24 rows pruned 2026-12-14).

---

## P0 — Keep Baselines Green & Fresh
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** always take precedence over feature slices.
- Merge open `COV-REGEN` PR **`#1187`** once CI is green; keep `deck-audit.md`, `remaining-blockers-full.md`, and `Still-Manual.md` refreshed at wave boundaries via zero-LLM `regen-coverage.sh` + `deck_audit_driver`.

---

## P1 — Remaining Seed Commanders & Top Priority-Deck / Live-Game Hits *(Pillar-First)*

1. **`replacement:Counter` ("can't be countered" replacement)** — **#1 priority across every metric**: `#1` in `[[deck-audit]]` (`39` decks, `26` cards, **`22` sole cards** — *Hullbreaker Horror*, *Void Rend*, *Nezahal*), **`#1` global sole blocker (`85` sole / `117` total)**, and a live player gap (*Lier*).
2. **Remaining 5 seed commanders (`60 / 65` $\rightarrow$ `65 / 65`):**
   - **Mendicant Core, Guidelight** (`2` blockers: `static-param:Continuous.AddTrigger` [`76` faces / `18` sole; `11` priority decks incl. *Tandem Lookout*, *Windcrag Siege*] + `static-param:Continuous.Condition` [`56` faces]; also unblocks live-game *Frostcliff Siege*).
   - **Yurlok of Scorch Thrash** (`1` blocker: `static:ManaBurn` — clean isolated slice).
   - **Lorehold, the Historian** (`2` blockers: `zone:Continuous.AffectedZone.Hand` + `zone-keyword:Miracle` — pair with `AffectedZone.Stack`/`Graveyard`).
   - **Yarus, Roar of the Old Gods** (`3` blockers: `mode:TurnFaceUp`, `param:ChangeZone.ConditionDefined`, `trigger-valid:Creature.faceDown+YouCtrl`).
   - **Design Epic — Magus Lucea Kane** (`1` blocker: `param:SubAbility` on `AB$ Mana` $\rightarrow$ `Effect`-with-`Triggers$` riders: `OneOff`, `SpellCast`/`SpellAbilityCast`, `HasXManaCost`, `CopySpellAbility`, ETB counter replacement; needs multi-subsystem design doc before slicing).
3. **Top priority-deck & live-game staple clusters (`[[deck-audit]]` + `triage-gaps.md`):**
   - **Mana Drain / Scattering Stroke cluster** (`10–11` priority decks): `expr:Mana.Amount`, `Counter.RememberCounteredCMC`, `DelayedTrigger.RememberNumber`, `Phase.RememberNumber`.
   - **Live-game staple hits:** `static:OptionalCost` (*Defiler of Vigor*, `40` faces), `CopyPermanent` `Targeted`/`TriggeredCards` (*Court of Vantress*, *Kambal*), `Charm.Pawprint` (*Season of the Burrow*), `ChangeZone` `ChangeType`/`Hidden`/`targets:none` (*Town Greeter*, *Eivor*, *Command Beacon*, *Aminatou's Augury*), `condition:Remembered` (*Saw in Half*, *Victimize*, *Cartographer's Hawk*).

---

## P2 — Highest-ROI Cross-Cutting Engine Pillars *(Bulk Full-Face Yield)*

Cross-cutting engine pillars **01–08** touch **`7,177 / 7,881` (`91.1%`)** of real blocked faces and completely clear **`5,774` (`73.3%`)** without adding niche `api:*` mechanics (`[[remaining-blockers-full]]`).

| Priority | Pillar / Seam | Real Touched / Sole | Highest-Yield Targets |
|--:|---|---:|---|
| **2.1** | **Generic Replacement Engine** *(Pillar 07)* | `1,370` / `804` | `replacement:Counter` (`117` / `85` sole), `DamageDone.<SVar>` (`185` / `69` sole), `Moved.<SVar>` (`168` / `99` sole), `Untap` (`43`), `Draw.<SVar>` (`39` / `28` sole), `BeginPhase` (`20` / `13` sole) |
| **2.2** | **Subjects, Selectors & Targets** *(Pillar 04)* | `2,447` / `988` | `targets:none` (`294` / `48` sole; `#2` in `deck-audit`), `*.ValidTgts` (`172`), `valid:Player` (`121`), `targets:many` (`51` / `22` sole), `valid:<stat><cmp><val>` (`83` / `40` sole), `valid:shares*` (`60` / `23` sole), `ControlledBy` (`52` / `24` sole), `valid:!<neg>` (`51` / `25` sole) |
| **2.3** | **Continuous Statics, Off-Battlefield Zones & Grants** *(Pillar 03)* | `1,103` / `457` | `AffectedZone.Stack` (`65` / `36` sole; `7` priority decks / `5` sole) & `Graveyard` (`34` / `15` sole) & `Hand`, `Continuous.AddAbility.<API>` (`91` / `33` sole), `AddKeyword` (`89`), `AddTrigger` (`76` / `18` sole), `grants:staticAbilities` (`31` / `14` sole) |
| **2.4** | **Zone-Move & Hidden Search Sweep** *(Pillar 06)* | `1,014` / `303` | `ChangeZone.ChangeType` (`121`; `#3` in `deck-audit`), `Hidden` (`82`), `Chooser` (`76`), `DefinedPlayer` (`55`), `WithCounters` (`51` / `15` sole), `Origin.Library`/`Command`/`Exile`/`Stack` (`47–73` each) |
| **2.5** | **Remembered / LKI / Triggered Memory** *(Pillar 02)* | `1,588` / `534` | `*.RememberObjects` (`167`), `replacement:remembered` (`119`), `trigger:remembered` (`103`), `ConditionDefined` (`80`), `Effect.ImprintCards` (`40`), `RepeatEach.UseImprinted` (`41`) |
| **2.6** | **Timing/Condition Gates & Trigger Filters** *(Pillars 01 & 07)* | `973` / `295` | `*.Static` triggers (`108`), `*.IsPresent` (`81`), `*.CheckSVar` (`69`), `SpellCast`/`AbilityCast.ValidSA` (`64` / `27` sole), `*.ActivationPhases` (`54`), `*.Activator` (`46` / `32` sole), `Branch.BranchConditionSVar` (`33` / `15` sole) |
| **2.7** | **Cost/Mana/Combat Statics, Per-API Cleanup & Expressions** *(Pillars 05, 08, 10)* | `1,070` / `576` | `OptionalCost` (`40`), `static:combat` (`40`), `MayPlay:not-remembered` (`36`), `CantBeCast` (`30`), `ReduceCost` (`28`), `mana-cost:*` (`67` / `55` sole), `expr:Token.TokenAmount` (`50` / `19` sole), `expr:ChangeZone.ChangeNum` (`40`), `Pump.PumpZone` (`43`), `RemoveAllAbilities` (`39` / `19` sole), `Repeat.MaxRepeat:missing` (`35`), `choosenumber:bounds` (`31`), `Clone.CloneTarget` (`31`) |

---

## P3 — True Silent `Still-Manual` Gaps & Webatrice UX Parity *(Real-Game Quality)*

1. **Webatrice UX & Protocol Parity (`W23-13` + `W24-14`, parallel `webatrice` repo):** interactive prompts/UI for `DividedAsYouChoose`, `ChooseNumber`, `MoveCounter`, `Pawprint`, Crew X / face-down Convoke, restricted-mana pool tooltips, Fog/Goad reconnect badges, and anonymous Disguise Ward `{2}`.
2. **Remaining silent server gameplay leftovers (unstarted/partial `[[wave23-plan]]` / `[[wave24-plan]]`):**
   - **Madness & exile-cast `SpellCast` triggers** (`W23-11` — discard-as-cost/cycling madness + cast triggers for Cascade/Discover/Adventure/Madness).
   - **Non-mana `UnlessCost$` for targeted/countered players** & X/mixed unless costs (`~70` faces, `W24-6`).
   - **Keyword (`K:`) spec parser gaps** *(informational)*: `ETBReplacement` (`214 / 430` unparsed), `Class` (`46 / 76` unparsed), `Equip` (`29`), `etbCounter` (`22`), `Overload` (`15`), non-mana `Morph` (`12`).
   - **Suspend X & non-upkeep last-time-counter cast** (`W24-9`), **Commander Ninjutsu** (`W24-4`), **Foretell** (`W23-12` — `Foretold`/`ForetellAnyTurn`/`Mode$ Foretell`/`MayPlay Foretold` + Copy `NewName`).
   - **Phasing (`PhaseIn`/Imprinted cleanup), Player Protection & X Loyalty** (`W24-11`), **Cumulative Upkeep & FlipCoin/Dice modifiers** (`W24-12`).
   - **Tail polish:** Copy spell target retargeting, non-mana `Ward` & Ward vs abilities, Megamorph/Cloak (`~35`), Modal spells (don't let 1 unsupported mode veto the whole spell), non-mana `MayPlay` alt costs, unreadable `RestrictValid$` mana restrictions, *Hurkyl's Recall* (`TargetedPlayerOwn`).

---

## P4 — Standalone Unimplemented Commander APIs & Mechanics *(Isolated)*
Only `188` sole faces (`2.4%`) sit in distinct unimplemented `api:*` mechanics:
1. **`trigger:Mutates`** — **32 faces (all 32 sole)** — cleanest standalone mechanic win.
2. **`api:ChooseSource`** — **66 faces** (pairs heavily with `replacement:DamageDone.ExileEffect`, `23` exact combo; needs Webatrice source picker).
3. **`api:NameCard` + `valid:NamedCard`** — **53 real faces** (`16` exact combo; needs card-name picker UI).
4. **Long tail (`<= 12` faces each):** `Airbend` (`12`), `ChangeText` (`12`), `VillainousChoice` (`11`, needs prompt), `Cloak` (`10`), `ChangeCombatants` (`8`), `ControlPlayer` (`8`), `EndTurn` (`8`), `TimeTravel` (`7`), `Assimilate` (`7`), `EndOfTurn` (`7`), `Meld` (`7`), `Unattach` (`6`), `DayTime` (`5` + `10` trigger), plus non-evergreen unparsed keywords (`Landwalk` `133`, `Echo` `52`, `Start your engines` `46`, `Infect` `45`).

---

## P5 — Shelved / Out of Priority Scope
- **Non-Commander formats (`803` faces):** Planechase (`ChaosEnsues` `158`, `PlaneswalkedTo` `58`), Alchemy (`Perpetual` `125`, `makecard:name` `88`, `Specializes` `42`, `Draft` `39`, `Intensity` `15`, `Heist` `8`), Archenemy (`SetInMotion` `84`, `Abandon` `17`), Un-sets (`Bookkeeping` `58`, `CrankContraption` `45`, `PutSticker` `34`, `OpenAttraction` `21`, `AssembleContraption` `19`), Ante/Subgame (`8`).
- **Trap refactors:** Keep plan-then-execute (do not rewrite to chase `condition:after-*` / `prompt:after-*`).
- **Separate Non-Rules Epics:** Auth enforcement (`commander#771`–`#779` + `webatrice#316`/`#318`/`#320`), Proxy art uploads (`webatrice#277`), Live Status Dashboard (`commander#556`).

# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `tasogare-digitalily/webatrice` (`main`), ranked per `[[Prioritization-Methodology]]`.

> **Refreshed Baseline (`591dc8919`, PR `#1342`, 2026-12-15):** `27,119 / 35,471` faces full (**`76.5%`**, `+332` vs `0dd8a7ebe`), `1,872` partly automated (`5.3%`), `6,480` manual (`18.3%`), `28,875 / 37,112` abilities supported (**`77.8%`**), `5,744 / 7,774` spells (`73.9%`). Blocked faces: **`8,352`** total = **`7,549` real Commander-eligible** (`3,811` sole + `3,738` multi) + **`803` shelved**. Priority decks (`73` deduplicated: `22` submitted + `51` seed — `[[deck-audit]]`): **`62 / 65` commanders full (`24 / 24` submitted FULL)**, **`5,785 / 6,720` weighted deck-slots full (`86.1%`)**, **`2,371 / 3,018` unique non-basics full (`78.6%`)**. Open `[[Still-Manual]]` rows: **`404`** across `189` areas (`6` newly shipped rows pruned 2026-12-15).

---

## P0 — Keep Baselines Green & Fresh
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** always take precedence over feature slices.
- Merge open P0 CI-fix **PR `#1341`** (`ci-fix-stale-manual-1215`, updating 4 stale `stays-manual` test assertions after `#1285`/`#1297`/`#1304`/`#1306`) once `Server Tests` completes green.
- `COV-REGEN` PR **`#1342`** merged (`591dc8919`); keep `deck-audit.md`, `remaining-blockers-full.md`, and `Still-Manual.md` refreshed at wave boundaries via zero-LLM `regen-coverage.sh` + `deck_audit_driver`.

---

## P1 — Remaining Seed Commanders (`62 / 65` $\rightarrow$ `65 / 65`) & Top Priority-Deck / Live-Game Hits *(Pillar-First)*

*(Note: *Yurlok of Scorch Thrash* `#1189`, *Lorehold, the Historian*, and almost all `replacement:Counter` cards `#1254`/`#1333` shipped! Only 3 seed commanders remain blocked.)*

1. **Remaining 3 seed commanders:**
   - **Yarus, Roar of the Old Gods** (`1` blocker left: `param:ChangeZone.ConditionDefined` — `sonnet-yarus-faceup-return-r3` already in flight!).
   - **Mendicant Core, Guidelight** (`2` blockers: `static-param:Continuous.AddTrigger` [`74` faces / `17` sole; `#5` in `deck-audit` across `11` decks incl. *Tandem Lookout*, *Windcrag Siege*] + `static-param:Continuous.Condition` [`56` faces] / `MaxSpeed`).
   - **Design Epic — Magus Lucea Kane** (`1` blocker: `param:SubAbility` on `AB$ Mana` $\rightarrow$ `Effect`-with-`Triggers$` riders; `opus-mana-subability-effect-trigger-rider` currently in flight).
2. **Top priority-deck & live-game staple clusters (`[[deck-audit]]` + `triage-gaps.md`):**
   - **`targets:none`** (**`#1` in `deck-audit`**: `27` decks, `22` cards; **`294` global faces / `48` sole** — *Aminatou's Augury*, *Jin-Gitaxias, Progress Tyrant*, *Command Beacon*).
   - **`ChangeZone` hidden/filter/zone cluster** (**`#2` in `deck-audit`**: `ChangeType` `19` decks / `121` faces, `Hidden` `10` decks / `82` faces, `DefinedPlayer` `10` decks / `55` faces, `NoReveal` `9` decks, `Destination.Battlefield` `8` decks, `Origin.Exile` `8` decks, `WithCounters` `7` decks / `51` faces).
   - **Mana Drain / Scattering Stroke (`expr:Mana.Amount`)** (**`#3` in `deck-audit`**: `11` decks, `3` cards, `1` sole).
   - **`condition:Remembered` & `condition:after-changezone`** (**`#4` & `#9` in `deck-audit`**: `10` & `8` decks — *Saw in Half*, *Victimize*, *Cartographer's Hawk*, *Scholar of New Horizons*, *Phelia*, *Tithe*).
   - **Live-game staple hits:** `CopyPermanent` `TriggeredCards` (*Kambal*), `Charm.Pawprint` (*Season of the Burrow*), `Counter.Defined` + `targets:Counter.TargetType.` (*Jin-Gitaxias*, *Boromir*, *Stubborn Denial*), `SpellCast.ValidSA` (*Thundermane Dragon*, *Serra Paragon*), `grants:staticAbilities` (*Druid Class*, *Monk Class*, `34` global faces / `14` sole).

---

## P2 — Highest-ROI Cross-Cutting Engine Pillars *(Bulk Full-Face Yield)*

Cross-cutting engine pillars **01–08** touch **`6,884 / 7,549` (`91.2%`)** of real blocked faces and completely clear **`5,487` (`72.7%`)** without adding niche `api:*` mechanics (`[[remaining-blockers-full]]`).

| Priority | Pillar / Seam | Real Touched / Sole | Highest-Yield Targets |
|--:|---|---:|---|
| **2.1** | **Subjects, Selectors & Targets** *(Pillar 04)* | `2,373` / `983` | `targets:none` (`294` / `48` sole; `#1` in `deck-audit`), `*.ValidTgts` (`171`), `valid:Player` (`121`), `targets:many` (`44` / `14` SP sole), `valid:<stat><cmp><val>` (`80` / `41` sole), `valid:shares*` (`60` / `23` sole), `ControlledBy` (`52` / `24` sole), `valid:!<neg>` (`44` / `26` sole) |
| **2.2** | **Generic Replacement Engine** *(Pillar 07)* | `1,229` / `712` | `DamageDone.<SVar>` (`185` / `69` sole), `Moved.<SVar>` (`168` / `101` sole), `Untap` (`43`), `Draw.<SVar>` (`39` / `28` sole), `Moved.PayBeforeETB` (`8` sole) |
| **2.3** | **Continuous Statics, Off-Battlefield Zones & Grants** *(Pillar 03)* | `1,065` / `389` | `Continuous.AddAbility.<API>` (`91` / `33` sole), `AddKeyword` (`89`), `static:mode.Continuous` (`88`), `AddTrigger` (`74` / `17` static sole), `AffectedZone.Stack` (`56`; `6` priority decks) & `Graveyard` (`34` / `15` sole), `grants:staticAbilities` (`34` / `14` sole) |
| **2.4** | **Zone-Move & Hidden Search Sweep** *(Pillar 06)* | `1,000` / `311` | `ChangeZone.ChangeType` (`121`), `Hidden` (`82`), `Chooser` (`76`), `DefinedPlayer` (`55`), `WithCounters` (`51` / `15` sole), `Origin.Library`/`Command`/`Exile`/`Stack` (`47–73` each) |
| **2.5** | **Remembered / LKI / Triggered Memory** *(Pillar 02)* | `1,534` / `522` | `*.RememberObjects` (`162`), `replacement:remembered` (`119`), `trigger:remembered` (`103`), `ConditionDefined` (`80`), `Effect.ImprintCards` (`40`), `RepeatEach.UseImprinted` (`41`) |
| **2.6** | **Timing/Condition Gates & Trigger Filters** *(Pillars 01 & 07)* | `942` / `279` | `*.Static` triggers (`108`), `*.ConditionCheckSVar` (`91`), `*.IsPresent` (`76`), `*.CheckSVar` (`66`), `SpellCast`/`AbilityCast.ValidSA` (`64` / `27` sole), `*.ActivationPhases` (`54`), `*.Activator` (`39` / `26` sole), `Branch.BranchConditionSVar` (`32` / `15` sole) |
| **2.7** | **Cost/Mana/Combat Statics, Per-API Cleanup & Expressions** *(Pillars 05, 08, 10)* | `1,026` / `554` | `static:combat` (`40`), `MayPlay:not-remembered` (`36`), `OptionalCost` (`35`), `CantBeCast` (`30`), `ReduceCost` (`28`), `AssignCombatDamageAsUnblocked` (`13` sole), `expr:Token.TokenAmount` (`44` / `18` sole), `expr:ChangeZone.ChangeNum` (`37`), `Repeat.MaxRepeat:missing` (`35`), `choosenumber:bounds` (`31`), `Clone.CloneTarget` (`30`), `Discard.Mode` (`30`) |

---

## P3 — True Silent `Still-Manual` Gaps & Webatrice UX Parity *(Real-Game Quality)*

1. **Webatrice UX & Protocol Parity (`W23-13` + `W24-14`, parallel `webatrice` repo):** interactive prompts/UI for `DividedAsYouChoose`, `ChooseNumber`, `MoveCounter`, `Pawprint`, Crew X / face-down Convoke, restricted-mana pool tooltips, Fog/Goad reconnect badges, and anonymous Disguise Ward `{2}`.
2. **Remaining silent server gameplay leftovers (`404` open rows across `189` areas; `W23-11`, `W24-6`, `W24-11`, `W24-12`):**
   - **Madness & exile-cast `SpellCast` triggers** (`W23-11` — discard-as-cost/cycling madness + cast triggers for Cascade/Discover/Adventure/Madness).
   - **Non-mana `UnlessCost$` for targeted/countered players** & X/mixed unless costs (`~70` faces, `W24-6`).
   - **Keyword (`K:`) spec parser gaps** *(informational; 5,633 / 5,819 parsed)*: `ETBReplacement` (`~200`), `Equip`, `etbCounter`, `Overload`, non-mana `Morph`.
   - **Non-upkeep last-time-counter Suspend cast** (`CounterRemoved` trigger / *Greater Gargadon*, `W24-9` leftover), **Foretell** (`Foretold`/`ForetellAnyTurn`/`Mode$ Foretell`/`MayPlay Foretold` + Copy `NewName`, `W23-12`).
   - **Phasing `PhaseIn` & X Loyalty (`SubCounter X`)** (`W24-11`), **Cumulative Upkeep (non-mana/variable) & FlipCoin/Dice modifiers** (`W24-12`).
   - **Tail polish:** Copy spell target retargeting, non-mana `Ward` & Ward vs abilities, Megamorph/Cloak (`~35`), Modal spells (don't let 1 unsupported mode veto the whole spell), non-mana `MayPlay` alt costs, unreadable `RestrictValid$` mana restrictions, *Hurkyl's Recall* (`TargetedPlayerOwn`), commander Infect combat damage.

---

## P4 — Standalone Unimplemented Commander APIs & Mechanics *(Isolated)*
Only `166` sole faces (`2.2%`) sit in distinct unimplemented `api:*` mechanics:
1. **`api:ChooseSource`** — **66 faces** (`opus-penance-choosesource-prevention` already in flight!).
2. **`api:NameCard` + `valid:NamedCard`** — **53 real faces** (`16` exact combo; needs card-name picker UI).
3. **`trigger:Mutates`** — **32 faces (all 32 sole)** — cleanest standalone mechanic win.
4. **Long tail (`<= 12` faces each):** `Airbend` (`12`), `VillainousChoice` (`11`, needs prompt), `Cloak` (`10`), `ChangeCombatants` (`8`), `ControlPlayer` (`8`), `TimeTravel` (`7`), `EndOfTurn` (`7`), `Meld` (`7`), `Unattach` (`6`), `DayTime` (`5` + `10` trigger), plus non-evergreen unparsed keywords (`Start your engines` `46`, `Infect` `45`, `AlternateAdditionalCost` `44`).

---

## P5 — Shelved / Out of Priority Scope
- **Non-Commander formats (`803` faces):** Planechase (`ChaosEnsues` `158`, `PlaneswalkedTo` `58`), Alchemy (`Perpetual` `125`, `makecard:name` `88`, `Specializes` `42`, `Draft` `39`, `Intensity` `15`, `Heist` `8`), Archenemy (`SetInMotion` `84`, `Abandon` `17`), Un-sets (`Bookkeeping` `58`, `CrankContraption` `45`, `PutSticker` `34`, `OpenAttraction` `21`, `AssembleContraption` `19`), Ante/Subgame (`8`).
- **Trap refactors:** Keep plan-then-execute (do not rewrite to chase `condition:after-*` / `prompt:after-*`).
- **Separate Non-Rules Epics:** Auth enforcement (`commander#771`–`#779` + `webatrice#316`/`#318`/`#320`), Proxy art uploads (`webatrice#277`), Live Status Dashboard (`commander#556`).

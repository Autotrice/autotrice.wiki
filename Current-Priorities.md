# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Active Wave 10 Backlog ([[wave10-plan]])

### Shipped (Wave 10)
- `#524` `W10-AURA-ATTACH` · `#525` `W10-COUPLED-PUMP-AND-SUPPORT` (`Support$ N`) · `#526` `W10-SELECTOR-BLOCKING-AND-AUDIT` · `#529` `W10-STAPLES-MANA-AMOUNT` · `#532` `W10-MANA-PAYCOST-BUNDLE` · `#536` `API-SMALL-4` (`Detain`) · `#538` `W10-COPY-EXCEPTIONS` (row 11a) · `#542` `W10-SPELLCAST-EXILE-AND-GRAVE` · `#543` `W10-CHANGEZONE-REANIMATE` (row 9a `StaticEffect`) · `#544` `W10-GRAVEYARD-REDIRECT-MILL-COUNTER` (`Counter`) · `webatrice#245` (`W10-WEB-MECHANIC-BADGES`).

### In Review / Draining
- `#539` `cardfacts-name-manacost` (`Devotion`, `DifferentCardNames`)
- `#540` `control-timestamp-returnto`
- `#541` `W10-TOKEN-OWNER-TARGETED` (`server_card_effects.cpp` currently locked by `#541` until merged)

### Queued Next (Disjoint Server Slices)
1. **`w10-coupled-pump-support` (row 12a remainder):** `expr:Pump.NumAtt` + `expr:Pump.NumDef` (`effects/pump.cpp`, `effects/pump_arm.cpp`).
2. **`w10-keyword-counters-sba` (row 5):** Keyword counters in `grantedKeywordsOf`/`combatKeywordsOf` + `SbaFinding::CounterCancel` (`CR 704.5q`).
3. **`w10-copy-lki-triggered` (row 11b):** `defined:CopyPermanent.TriggeredCardLKICopy` (*Miirym*, *Vaultborn Tyrant*, *Astral Dragon*).
4. **`w10-etb-triggers` (row 2):** Non-token effect ETB triggers + token `applyEnterReplacements` (`server_game.cpp`, `server_abstract_participant.cpp`).
5. **`w10-changezone-origin-alt` (row 9b):** `param:ChangeZone.OriginAlternative` (*Finale of Devastation*, *Invasion of Ikoria*).
6. **Held on `#541` (`server_card_effects.cpp`):** Row 8 `W10-STAPLES-CHOSENTYPE-AND-CANTCHANGELIFE` (*Roaming Throne*, *Teferi's Protection*), `W10-MILL-REDIRECT-UNDO`, and Row 14 `W10-CHANGEZONE-MILL-PICK` (after row 9 finishes).
7. **Leftovers / Design-Heavy:** `COPY-TOKEN-EXCEPTIONS`, `COPY-NONLEGENDARY`, `W10-CHANGEZONE-EXILEDWITH` (row 9c), `SPELLCAST` Foretell cost gating / Madness flow tests, `AddPhase/SkipPhase` phase queue, `Earthbend`, `ConniveNum`, `Animate` `RemoveAllAbilities`.

---

## P2 — Wave 10 Boundary Hygiene (`COV-REGEN11`)
Once the Wave 10 queue drains:
1. Run zero-LLM `bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr` to update `docs/forge-coverage.md`, `seam-map.md`, and `remaining-blockers-full.md`.
2. Refresh [[deck-audit]] (`deck_audit_driver`) so Wave 11 ranks against post-Wave-10 numbers.

---

## P3 — Webatrice Parity & Open Issues
- Triage and retest `webatrice#217` (*Resurgent Belief* Suspend), `webatrice#133` (*Summon: Bahamut*), and `webatrice#157` (Saga UX).
- Keep `vendor/cockatrice` submodule bumps synced after `.proto` changes merge on `commander-rules`.

---

## Open Human Decisions
- See [[Plan#decisions-for-you]]: **Decision #5** (Combat UX: keep defenders' blocks visible before confirmation vs. hide — awaiting Dan's final call).

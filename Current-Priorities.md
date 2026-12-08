# Current Priorities

Live operational priorities across `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

---

## P0 — Always First: Keep Default Branches Green
- **`Server Tests` (`commander-rules`) and `Web Tests` (`webatrice/main`)** must stay green.
- Check `bash C:/Users/Dan/projects/cockatrice-plans/pr-preflight.sh` before starting feature work. If `HEAD_CI: RED` with `P0_GATE=0`, a `ci-fix-*` PR takes precedence over all new feature slices (`HEAD_CI: PENDING` after a P0 merge = wait, do not double-launch).

---

## P1 — Active Wave 11 Backlog ([[wave11-plan]]) + Wave 10 Finishers

Wave 10 shipped (`#524`–`#554`, lifting full coverage `+1,164` faces to **63.5%** in `COV-REGEN11` PR `#557`). Two Wave 10 PRs remain open (`#552` `W10-COPY-EXCEPTIONS-COMMON`, `#555` `W10-EXILEDWITH-LEFTOVERS` — both awaiting rebase onto `f97208904`).

### Immediate Disjoint Wave 11 Queue ([[wave11-plan]])
1. **Row 1 `W11-EXPR-DEAL-DAMAGE`** (`expr:DealDamage.NumDmg` / `DividedAsYouChoose`, `TriggeredPlayer`) $\rightarrow$ then Row 2 `W11-EXPR-DRAW-AND-LIFE` (91 sole faces) $\rightarrow$ Row 3 `W11-TOKEN-EXPR-AND-PUMP`.
2. **Row 4 `W11-PUMP-DURATION-AND-HAND`** (`Pump.Duration` / `choosecard:zone.Hand`).
3. **Row 5 `W11-TARGETS-MANY-AND-NONE`** (`targets:many` / `targets:none` / `AllValid`).
4. **Row 6 `W11-UNTAP-PARAMS-AND-CANTPREVENT`** $\rightarrow$ then Row 12 `W11-CONT-UNTIL-HOST-LEAVES-COMBAT` $\rightarrow$ Row 13 `W11-CONT-REMOVE-TYPE-AND-SVAR`.
5. **Row 7 `W11-TRIGGER-ABILITYCAST-EXPLOITED`** (`86` sole faces) $\rightarrow$ then Row 8 `W11-TRIGGER-PHASE-ISPRESENT` $\rightarrow$ Row 9 `W11-TRIGGER-COMMITCRIME-DAYTIME`.
6. **Rows 14–16 (disjoint):** `W11-API-PERMANENT-CREATURE-EMPOWER` (`55` sole), `W11-STILL-MANUAL-REVEAL-DIG` (`~82` Still-Manual), `W11-STILL-MANUAL-MANA-RESTRICTED` (`~177` Still-Manual + *Kinnan*).
7. **After `#555` merges:** Row 10 `W11-CHANGEZONE-MILL-PICK` & Row 11 `W11-CHANGEZONE-SHUFFLE-STACK`.

---

## P2 — Merge `COV-REGEN11` (#557) & Refresh `deck-audit`
- Merge `COV-REGEN11` (`PR #557`) into `commander-rules` and refresh [[deck-audit]] (`deck_audit_driver`) to update Commander deck percentages.

---

## P3 — Webatrice Parity & Open Issues
- Triage and retest `webatrice#217` (*Resurgent Belief* Suspend), `webatrice#133` (*Summon: Bahamut*), and `webatrice#157` (Saga UX).
- Keep `vendor/cockatrice` submodule bumps synced after `.proto` changes merge on `commander-rules`.

---

## Open Human Decisions
- See [[Plan#decisions-for-you]]: **Decision #5** (Combat UX: keep defenders' blocks visible before confirmation vs. hide — awaiting Dan's final call).

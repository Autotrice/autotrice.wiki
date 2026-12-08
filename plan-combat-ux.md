# Combat UX redesign (webatrice) — plan

Written 2026-12-05. Follows plan-combat.md, which built the protocol and the first UI. This plan changes how players declare attackers and blockers. It adds no rules.

## Why

Declaring today means a right-click submenu ("Attack > player", "Block > attacker") on every creature, or dragging an arrow. With five attackers and three opponents that is fifteen menu trips. Defenders get the same menu and no summary of what is coming at them.

## What exists (do not rebuild)

Server, on commander-rules: `Command_DeclareAttacker` (with `defender_card_id` for planeswalkers), `Command_DeclareBlocker`, `Command_ConfirmCombat` (ATTACKERS / BLOCKERS, `unconfirm`, `force`), `Command_DealCombatDamage` (`preview`), `Event_CombatChanged` with a full `ServerInfo_Combat` snapshot, per-defender `blockers_confirmed_player_id`, `Issue` list, `force` on every check, AUTO-PASS step advance (#213).

Client, on webatrice main: `hooks/useCombat.ts` (declare, remove, block, removeBlock, confirmAttackers, confirmBlockers, blockableAttacks, attackOf, blockOf, previewDamage, refusal + forceRefused), `components/combat/CombatBar.tsx`, `useCombatCommands.ts`, `useCombatArrows.ts`, menu entries in `BattlefieldCardMenu.tsx`, drag plans `attack` / `block` in `hooks/arrowResolution.ts`, `summoningSick` / `hasHaste` on cards, `usePendingTarget.ts` (click-to-pick for arrows and attach).

## Design

1. **Choose on the board.** No separate list of creatures; the battlefield is the list.
2. **Arm, then click.** During declare attackers the bar shows one chip per possible defender (each opponent, and each of their planeswalkers). Click a chip to arm it, then each click on one of your creatures toggles it attacking that defender. Clicking a creature first and then a chip or the opponent's seat does the same thing. Selecting several creatures and clicking a chip sends them all. Nothing changes about clicks while no chip is armed, so manual play is untouched. Escape disarms.
3. **The bar is the summary.** Rows grouped by defender: "Bob (31 life): Atraxa, 2 Soldiers, 9 damage, 21 commander damage so far". Buttons: Clear, Skip combat, Attack.
4. **Defenders block in parallel**, each from a panel that lists only the attacks aimed at them. Click an attacker row, then click your creature (or the reverse). The footer says "Taking N if nothing changes". Buttons: No blocks, Confirm blocks. One line covers the rest of combat ("Also: Atraxa attacks Carol").
5. **Hints, never locks.** Creatures that cannot attack or block are dimmed with the reason in the tooltip. Clicking one still sends the command; the server refusal and "Declare anyway" stay as they are.
6. **Old paths stay.** Menu entries, drag arrows and manual tapping keep working and keep their tests.
7. Damage division stays in `CombatDamagePanel`. Not in this plan.

## Slices

All webatrice, one PR each from `origin/main`, own worktree. Gate everything on `combat.enabled`.

| Slice | What | Files (new unless noted) | Depends on |
|---|---|---|---|
| **CBX-W1** | Armed-defender click-to-declare. `useCombatPick` holds the armed defender (player id, optional card id) and the picked creature; battlefield card click and seat click route to `combat.declare` / `combat.remove` only while armed or picked. Defender chips in the bar. Multi-select sends all. Planeswalker defenders if `declare` passes `defenderCardId` (add the argument if missing). | `hooks/useCombatPick.ts`, `components/combat/DefenderChips.tsx`; edits: `CombatBar.tsx` (mount), `Battlefield.tsx` click handler, seat header click | none |
| **CBX-W2** | Attack summary grouped by defender, with damage per defender and commander damage so far (from the commander counters). Clear (remove all my attacks), Skip combat (confirm with no attackers; AUTO-PASS moves on), Attack. | `components/combat/AttackSummary.tsx`; edit `CombatBar.tsx` (attack step body) | none; small `CombatBar.tsx` overlap with W1 |
| **CBX-W3** | Block panel for each defender: attack rows from `blockableAttacks`, blocker chips, "Add blocker" slot, click attacker row then creature via `useCombatPick` block mode, "Taking N if nothing changes" (sum of unblocked power, client-side), No blocks, Confirm blocks, per-defender progress, "Also this combat" line. | `components/combat/BlockPanel.tsx`; edit `CombatBar.tsx` (block step body), `useCombatPick.ts` | W1 |
| **CBX-W4** | Legality hints. Dim creatures that are tapped, summoning sick without haste, or not creatures while a defender is armed; dim blockers that are tapped; outline legal attackers and blockable attackers. Tooltip gives the reason. Client-side only, from fields already on the card. | `hooks/combatHints.ts`; edits: `SeatCard.tsx` (one class), styles | W1 |
| **CBX-W5** | Tests that pin the result: Playwright spec for a 4-player attack split across two defenders and both defenders blocking at once; layout harness check at 1280x720 that the bar and panel do not cover lands. | `e2e/combat-ux.spec.ts`, layout harness mode | W1-W3 |

W1 and W2 start together. W3 and W4 start when W1 merges. W5 last.

Optional server slices, only if play shows the need. Reserve numbers in proto-numbers.md before starting.

- **CBX-S1** Defenders who are not attacked, or have no untapped creature, are counted as confirmed so nobody waits on them. Check first whether `confirmCombat` already does this. No proto.
- **CBX-S2** Server-computed eligibility (Defender, CantAttack / CantBlock statics, flying / reach) sent with the combat snapshot, so W4 hints match what the server will refuse. Needs one field on `ServerInfo_Combat`.

## Collisions

- plan-webatrice-ux-polish W1 (`ActionRail`) docks `CombatBar` as a unit. Keep `CombatBar` the single exported component so either order merges.
- ux-polish W4 (`PermanentActionBar`) Attack / Block buttons should call `useCombatPick`, not add a third path.
- webatrice #28 (stack rework, Antigravity) touches TurnBar, not `components/combat/`.

## Tests per slice

Own spec files only (`useCombatPick.spec.ts`, `AttackSummary.spec.tsx`, `BlockPanel.spec.tsx`, `combatHints.spec.ts`), plus the existing `CombatBar.spec.tsx` and menu specs unchanged and green. `npx tsc --noEmit -p .`, eslint on touched paths, `npm run translate` and `npm run i18n:check` after i18n edits.

## Open decision

Blocks are visible to everyone as they are made (today's behaviour, and what the rules say). Hiding each defender's blocks until all have confirmed would need a server change. Recommendation: keep them visible.

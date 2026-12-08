# Plan: Webatrice rules UX consolidation and polish

Base: webatrice PRs cut from `origin/main` (each slice in its own worktree after its dependencies merge; no stacked branches).
Paths: `W` = `webatrice/packages/webatrice/src/features/game`, `D` = `webatrice/packages/datatrice/src`, `S` = `webatrice/packages/sockatrice/src`.

## 1. Why this exists
Six+ client features are landing in parallel (`feat/stack-rework` #28, `trigger-offers` #25/#33, `partial-resolve-warning` #26, `saga-lifecycle` #27, `dfc-flipside` #29, `game-notifications` #31, plus upcoming W1–W4 slices for Prompts, Combat, Priority, Targeting, Creature Damage, and Mana). Without an intentional layout and interaction architecture:
- Floating banners (`CommanderReturnBanner`, `UndoResolveBanner`, `PartialResolveWarning`, `CombatBar`, `ServerPromptBanner`, `UndoManaBanner`) will stack over the local player's lands at 1280×720.
- `SharedStackPanel` needs clean seams for trigger offers, target visibility, mana payment, and non-land drag feedback.
- Decision #2 (no noisy passive target highlighting) and the 1-click soft auto-aim flow need a clear client design before `feat/valid-target-highlighting` lands.
- Right-click context menus are growing past 13 items; frequent turn actions belong on a compact contextual micro-bar.

## 2. Core decisions
1. **Single Docked Action Rail (`ActionRail`) between `.game__board` and `BoardTray`.**
   - Replaces the `absolute bottom-2.5 left-28` floating overlay container in `W/Game.tsx` (lines 275–283) with a sleek, zero-height-when-empty docked strip directly below `.game__board` and above `BoardTray` (so it never covers any battlefield card).
   - **Two slots with strict priority rules:**
     - **Left (Primary slot — at most ONE item shown):** `ServerPrompt` (active responder) > `CombatBar` (Declare Attackers/Blockers/Deal Damage) > `Priority` status (when `priority_passing` is on and local player holds priority).
     - **Right (Secondary compact pills):** Single unified `Undo` pill (backed by `lastResolve` now, `undoSummary` / `Command_UndoLast` once `plan-stack-effects-and-abilities.md` S4 lands) + `CommanderReturn` pill(s) + collapsible `PartialResolve` warning badge (#26).
   - Responsive (`< 640px`): wraps cleanly onto 2 compact lines or collapses secondary pills into a single count chip.
   - Read-only / spectator / replay mode: rail hides all action buttons (`useGameReadOnly()`).
2. **`SharedStackPanel` as the unified stack hub.**
   - **Offered Triggers (integrating PR #25/#33 + #28):** Detect offered trigger tokens (annotation/marker from `TRIGGER_OFFERED` or server flag), render a distinct trigger header badge (`⚡ Trigger`) + dashed accent border, and add a 1-click **"Decline" (`×`)** button right on the card header (moves the token away from stack via `moveCard` to `grave` / destroys token) so players don't have to drag optional triggers off the stack.
   - **Target Chips & Hover Isolation:** Read `Server_Arrow` entries originating from each stack card (`startZone === ZoneName.STACK && startCardId === item.cardId`). Show a compact `→ <target name>` chip at the bottom of the stack card; hovering the stack card sets `hoveredStackCardKey` in `CardVisualStateContext` so `GameArrowOverlay` brightens that card's outgoing arrows and dims unrelated arrows.
   - **Cast-from-Hand Drag Feedback:** In `Battlefield.tsx` / `SeatDropPreview`, when dragging a hand card with `playToStack` enabled and `card.isLand === false` over your own battlefield, suppress the misleading battlefield landing-slot rectangle and render a compact **"Cast → Stack"** badge on the drag ghost + highlight the `SharedStackPanel` drop zone. (Lands and unknown-metadata cards keep the exact battlefield slot preview.)
   - **Mana Payment Seam (for `plan-mana-costs.md` W2):** Reserve a footer-strip slot on each `SharedStackCard` for the compact `Paid ✓` / `Pay {cost}` button so mana payment lives right on the card without cluttering `StackCardMenu`.
3. **Targeting Flow: Hover-on-Stack + Soft Auto-Aim (implements Decision #2).**
   - **Drop passive ambient highlighting** from `plan-target-highlighting.md` (nothing lights up just because a spell sits on the stack while players talk).
   - **Two active highlight triggers:**
     1. **Aiming:** While right-dragging an arrow, in `pendingTarget` mode, OR in **Soft Auto-Aim**.
     2. **Hovering on `SharedStackPanel`:** Hovering a spell you control on the shared stack fires `Command_QueryValidTargets` (cached/debounced by `getTableSignature`) and shows legal rings without dimming illegal cards — zero ambient noise when idle.
   - **Soft Auto-Aim on cast (opt-in preference, default on with `automateCardEffects`):** When the local player moves a spell from hand to stack and `Command_QueryValidTargets` returns `status === OK` with `legal_cards.length + legal_player_ids.length > 0` and no arrow exists yet from that spell, automatically enter `pendingTarget` mode with a subtle hint (`"Click a legal target, or Esc to skip"`). Left-clicking any legal target attaches the red arrow; pressing `Esc`, clicking empty space, or clicking any other UI control exits immediately without blocking anything.
4. **Permanent Quick-Action Micro-Bar (`PermanentActionBar`).**
   - Shown only on the local player's **single selected permanent** on their own battlefield (never on multi-select, never on opponent cards, hidden during drags and in read-only mode), floating cleanly along the top edge of the selected card (`z-20`, `board-motion`).
   - Shows at most **3–4 contextually valid icon+label pills** depending on the card and current phase/capabilities:
     - Land / mana rock: **Tap for Mana** (or **Untap** if tapped)
     - Untapped creature in Declare Attackers (phase 5, combat enabled): **Attack**
     - Creature in Declare Blockers (phase 6, defender, combat enabled): **Block**
     - Permanent with supported `AB$` ability: **Activate** (dropdown if >1)
     - DFC / Transform card (PR #29): **Transform / Flip**
     - Damaged/lethal creature: **Clear Dmg** / **Destroy**
     - Overflow `⋯` opens the full `CardContextMenu`.
5. **Automation Transparency & Replay Resilience.**
   - **Card Info Badge:** When `automateCardEffects` and server capability `card_support_query` are on, `BigCardPreview` / Card Info sidebar displays a compact pill (`✦ Automated`, `⚠ Partial`, or `✋ Manual`) with the 1-line `checkSupport` reason on hover/expand.
   - **Replay Player (`src/feature-widgets/replay-player`):** Add explicit state-projection & scrub-backward unit tests for every new rules event (`Event_StackChanged`, `Event_CombatChanged`, `AttrDamage`, `AttrActiveFace`, `counter_type`, `Event_PromptRequest` stripped).
   - **Protocol Submodule Cadence:** Batch `vendor/cockatrice` bumps into dedicated `chore(protocol): bump vendor/cockatrice` PRs to `main` after server PR groups land, rather than bumping inside every feature PR, to eliminate cross-PR submodule merge conflicts.

## 3. Slices (priority order)
| # | Repo | Content | Needs |
|---|---|---|---|
| **W1** | webatrice | **Unified `ActionRail`** in `W/components/ActionRail/`: dock `CommanderReturnBanner`, `UndoResolveBanner`, and `PartialResolveWarning` (#26) cleanly between `.game__board` and `BoardTray`; keep `inline` props for standalone tests; responsive mobile wrap; layout-test snapshot check at 1280×720 & 1440×900. | PR #26 + PR #28 merged |
| **W2** | webatrice | **`SharedStackPanel` Hub Polish**: offered-trigger badge + 1-click Decline `×` button, outgoing target chips + hover arrow isolation (`hoveredStackCardKey` in `CardVisualStateContext` + `GameArrowOverlay`), **"Cast → Stack"** drag preview for non-land hand drags over own battlefield (keep `Game.seatDnd.spec.tsx` green by showing cast preview on ghost/stack). | PR #28 + PR #33 merged |
| **W3** | webatrice | **Hover-on-Stack + Soft Auto-Aim Targeting** (extends `plan-target-highlighting.md` W1): remove passive ambient mode, wire `SharedStackPanel` card hover to `useValidTargets`, add skippable Soft Auto-Aim preference on cast, highlight legal stack targets when `CardRef.zone === 'stack'`. | `valid-target-query` server PR + W2 merged |
| **W4** | webatrice | **`PermanentActionBar` Quick-Action Micro-Bar**: contextual 3-button strip on single selected own permanent (`Tap for Mana`, `Transform`, `Attack`/`Block`, `Activate`, `⋯`), keyboard-accessible, `board-motion` compliant. | PR #29 merged (additional buttons light up progressively as Combat W1 / Mana W1 / Abilities W1 land) |
| **W5** | webatrice | **Automation Transparency Badge + Replay Scrubbing Suite**: `CardInfo` support pill (`Command_QueryCardSupport` + session cache) and replay reducer/scrub tests covering all new rules events/attributes. | `plan-active-face-and-capabilities.md` S3 merged |

## 4. Tests & Visual Verification
- Unit/component specs: `ActionRail.spec.tsx` (priority slot preemption: Prompt > Combat > Priority; zero-height when empty; spectator hides all), `SharedStackPanel.spec.tsx` (trigger Decline 1-click, target chip + hover isolation, cast-to-stack preview), `useValidTargets.spec.tsx` (no passive query on idle; queries on hover + soft auto-aim; Esc cancels cleanly), `PermanentActionBar.spec.tsx` (contextual buttons by card type/phase; hidden on multi-select/opponent/readOnly).
- Layout & visual verification: update `layout-tests/harness/` with `?rail=1` and `?stack=1` modes; verify 4-player Commander board at `1280×720` and `1440×900` has zero overlap between `ActionRail`, `SharedStackPanel`, and battlefield cards.
- Must satisfy `board-motion-guard.spec.ts` (every `transition-*` paired with `board-motion`), `i18n:check`, `lint --max-warnings 0`, and `typecheck` (including `e2e` and `layout-tests`).

## 5. Risks
- **Test coupling on `Game.seatDnd.spec.tsx` line 231** (`previews the landing slot on the board under the drag`): Note that `SHOCK` in `Game.seatDnd.spec.tsx` uses `unknownCardCatalog` (`isLand === undefined`), so it continues showing the battlefield landing-slot preview and passes unchanged; only cards with known `isLand === false` switch to the `Cast → Stack` preview.
- **Soft Auto-Aim feeling intrusive:** Must be 100% skippable (any click on another card/button or `Esc` exits immediately without error) and backed by a user preference toggle ("Auto-aim targeted spells on cast", default on in automated games).
- **Quick-Action Micro-Bar overlap on dense 4p boards:** Position with Floating UI / viewport clamping (same pattern as context menus) and show only on explicit single-card selection (not hover-spam) so moving the mouse across a 40-card Commander board stays calm.

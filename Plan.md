# Cockatrice rules: shared plan (started 2026-12-04)

This is the shared coordination doc for every Claude session and agent working on the Cockatrice rules. Read it before starting work and update it when you start, finish or change direction.

- **Server:** DanFLewis/cockatrice-commander. PRs go into `commander-rules`; local checkout `C:\Users\Dan\projects\cockatrice`.
- **Client:** DanFLewis/webatrice. PRs go into `main`; local checkout `C:\Users\Dan\projects\webatrice`.
- **Plans:** everything lives in this folder, `C:\Users\Dan\projects\cockatrice-plans\`. Each `plan-*.md` file is one design.
- **Protocol numbers:** `proto-numbers.md` in this folder.

## Rules for everyone
- Keep as many non-colliding slices running as possible; when the queue runs dry, plan further ahead (Dan 2026-12-05).

1. **Claim before you start.** Add a row under "Claims" naming your session or agent, branch, worktree and the files or area you will touch. Check the table first and don't take files someone else has claimed. Remove your row when your PR merges or you stop.
2. **Protocol numbers.** Reserve any new proto number (notice type, command, event, response, state field, card attribute) in `proto-numbers.md` before using it. Edit only your own line.
3. **Never work in another session's checkout.** Each branch gets its own `git worktree` cut from `commander/commander-rules` (server) or `origin/main` (webatrice). Don't stack branches: one PR per step.
4. **Before building or committing,** check `git status`. Stage only your own files. No force-push, and no Co-Authored-By or Generated-with lines.
5. **Manual play must always work.** Rules automation assists play and never blocks it.
6. **Talk through the Log.** Questions, heads-ups ("I'm changing X, which you also touch") and handoffs go in the Log at the bottom, newest first, each entry prefixed with date, time and who you are. Decisions only Dan can make go under "Decisions"; don't decide them yourself.
7. **Keep edits small.** Change only the rows or lines that are yours, then re-read the file before you write it, because several agents edit it.
8. **Don't read this whole file.** Use `bash C:/Users/Dan/projects/cockatrice-plans/plan.sh`: `toc` (headings + line numbers), `section <text>`, `issues [open|claimed|pr|fixed]`, `log [n]`, `claims`. To edit, read only the lines `toc` points to (Read with offset/limit).

## Claims

| Who | Branch / worktree | Area / files | Since |
|---|---|---|---|
| rules-loop session (Opus) and its workers | see "In implementation" below | all branches listed there | 2026-12-04 |
| Antigravity session | webatrice #28 feat/stack-rework (`C:\Users\Dan\projects\webatrice`) | client stack UI, SharedStackPanel, TurnBar (PR #28 open, verified) | 2026-12-04 |
| other session | server #10 / webatrice #26 partial-resolve-warning | notice 13, partial-resolve UI | before 2026-12-04 |
| PR-SWEEP (tasogare-digitalily's session) | review worktree `cockatrice-commander-saga-creature` (review-<n> branches) | reviewing and merging open PRs on both repos in the plan's merge order; pushes only merge-with-base and review fixes to PR branches | 2026-12-05 |

## Open PRs (waiting on review/merge)

Rebuilt from GitHub 2026-12-05 (gh pr list --state open). Merged today: server #196, #200, #201; webatrice #140.

| PR | What | Notes |
|---|---|---|
| server #189 | COV-REGEN3: regenerate forge-coverage.md |  |
| server #190 | SICK-STATE: report summoning sickness and haste per card |  |
| server #191 | PICK-AMOUNTS: MoveCounter EachNotOn/Any/NonZero/RememberPut and ConditionCheckSVar | tasogare-digitalily |
| server #192 | COST-RED-X (server): record sacrifices in TurnHistory and enable PlayerCount*$SacrificedThisTurn | tasogare-digitalily |
| server #193 | ISSUE-REPORT: file client bug reports as GitHub issues | needs the issue-report token (Dan) |
| server #194 | TRIG-MODES: Blocks, Sacrificed, TapsForMana, TurnFaceUp trigger modes |  |
| server #197 | ANIMATE-TRIGGERS: granted triggers from Animate Triggers$ |  |
| server #202 | KICKER: Card.Self+kicked enters triggers |  |
| server #204 | PW-LOYALTY: loyalty abilities |  |
| server #205 | REPEAT-EACH: RepeatEach over players |  |
| server #206 | WHEELS: Discard Mode Hand, Windfall draw, Rhystic/Remora payer |  |
| server #207 | RAMP-SEARCH: remembered land searches, shuffle, conditional untap |  |
| server #208 | ALT-COST: pay a spell's alternative cost |  |
| server #209 | FACES-S: split halves and adventure exile |  |
| server #210 | COMMAND-SEED: seed the command zone from flagged commanders |  |
| server #211 | TGT-NONE: Exile CARDNAME sends the resolving spell to exile |  |
| server #212 | ETB-COUNTERS: enters with N counters |  |
| webatrice #131 | feat(game): DIVIDE prompt body; divide-damage e2e |  |
| webatrice #134 | fix(game): let each defending player confirm their own blockers (#132) | tasogare-digitalily |
| webatrice #135 | Pay cost: X input (Command_PayCost.x / x_paid), un-fixme prompt-x-cost |  |
| webatrice #137 | Render ability tokens as abilities; one-click remove (#120) |  |
| webatrice #138 | feat(game): pick players in PICK_CARDS prompts (#129) |  |
| webatrice #139 | feat(game): summoning-sickness marker (#117) | merge after server #190 |
| webatrice #143 | feat(game): Kick, Multikicker and Buyback in the pay-cost dialog |  |
| webatrice #9, #11, #102 | dependabot dependency bumps | |

## In implementation (server worktrees, one PR each)

| Work | Worktree / branch | Status |
|---|---|---|
| Simple no-choice effects | cockatrice-simple-effects / simple-effects | merged 2026-12-05 |
| Valid-target query (server half of highlighting) | cockatrice-valid-targets / valid-target-query | merged 2026-12-05 |
| Combat S1: attackers, combat state, reconnect | cockatrice-combat / combat-attackers | merged 2026-12-05 |
| Stack S1: server-held global stack order | cockatrice-stack-order / stack-order | PR #14 open (audit: no blockers) |
| Prompts S1: prompt protocol, Optional, Charm, ChoosePlayer | cockatrice-prompts / prompt-protocol | merged 2026-12-05 |
| Damage on creatures (damage attr, lethal destroy inside Resolve, end-of-turn clear) | cockatrice-creature-damage / creature-damage | merged 2026-12-05 |
| Replacement S0: classifier, board guard for all events, coverage section | cockatrice-replacements / replacement-classify | PR #20 open (audit over-refusal fixed) |
| Notice 13 to 14 renumber | server #9 (6362d8af4, pushed), webatrice #33 | done; PRs open |
| Named counters S1: counter_type on ServerInfo_CardCounter / SetCardCounter | cockatrice-named-counters / named-counters | merged 2026-12-05 |
| Replacement S1: self enters tapped + AttrDoesntUntap | cockatrice-enters-tapped / enters-tapped | pr: https://github.com/DanFLewis/cockatrice-commander/pull/26 |
| Replacement S0+S1 combined (replaces #20 and #26, Dan 2026-12-05) | cockatrice-replacement / replacement-s0-s1 | merged 2026-12-05 |
| Trigger types slice 1: event queue, TriggerSpec, self dies | cockatrice-trigger-queue / trigger-event-queue | merged 2026-12-05 |
| EOT buffs (Pump/PumpAll), named counters S3 | cockatrice-eot-buffs / eot-buffs | pr: https://github.com/DanFLewis/cockatrice-commander/pull/42 |
| Active face S2 | cockatrice-active-face / active-face | merged 2026-12-05 |
| Combat S2 blockers | cockatrice-combat-s2 / combat-blockers | merged 2026-12-05 |
| Mana S2 tap-for-mana + undo | cockatrice-mana-s2 / tap-for-mana | pr: https://github.com/DanFLewis/cockatrice-commander/pull/39 |
| Prompt S2 Discard/Sacrifice | cockatrice-prompt-s2 / prompt-discard-sacrifice | pr: https://github.com/DanFLewis/cockatrice-commander/pull/43 |
| Named counters S2 PutCounter/RemoveCounter/etbCounter | cockatrice-counters-s2 / put-counter | pr: https://github.com/DanFLewis/cockatrice-commander/pull/33 |
| Trigger slice 2 dies/ETB watchers | cockatrice-trigger-s2 / trigger-watchers | pr: https://github.com/DanFLewis/cockatrice-commander/pull/31 |
| Counterspell S1 (api:Counter) | cockatrice-counterspell / counterspell | pr: https://github.com/DanFLewis/cockatrice-commander/pull/35 |
| Webatrice prompt dialog W1 | webatrice-prompt-w1 / prompt-dialog | pr: https://github.com/DanFLewis/webatrice/pull/45 |
| Webatrice creature damage UI | webatrice-damage / creature-damage-ui | pr: https://github.com/DanFLewis/webatrice/pull/47 |
| Wave 3 planning (fable) -> plan-wave3.md | - | running |
| Mana S1: cost parsing | cockatrice-mana-costs / mana-cost-parse | merged 2026-12-05 (https://github.com/DanFLewis/cockatrice-commander/pull/24) |
| Active face S1: checked-in proto registry + CTest duplicate-number guard | cockatrice-proto-registry / proto-registry-guard | merged 2026-12-05 (https://github.com/DanFLewis/cockatrice-commander/pull/23) |
| KW-S1 keyword grant parser | cockatrice-kw-s1 / keyword-grant | pr: https://github.com/DanFLewis/cockatrice-commander/pull/38 |
| SEL-S1 selector breadth | cockatrice-sel-s1 / selector-breadth | pr: https://github.com/DanFLewis/cockatrice-commander/pull/37 |
| CR-S1 combat restriction parser | cockatrice-cr-s1 / combat-restriction | pr: https://github.com/DanFLewis/cockatrice-commander/pull/32 |
| CM-S1 cost modifier parser | cockatrice-cm-s1 / cost-modifier | pr: https://github.com/DanFLewis/cockatrice-commander/pull/36 |
| ATT-S1 attach spec parser | cockatrice-att-s1 / attach-spec | pr: https://github.com/DanFLewis/cockatrice-commander/pull/41 |
| ZONE-S1 zone move parser | cockatrice-zone-s1 / zone-move-spec | pr: https://github.com/DanFLewis/cockatrice-commander/pull/34 |
| CMD-S1 commander pairing (rules only) | cockatrice-cmd-s1 / commander-pairing | pr: https://github.com/DanFLewis/cockatrice-commander/pull/40 |
| Webatrice combat W1 attackers | webatrice-combat-w1 / combat-attackers | running |
| Combat S3 player/commander damage | cockatrice-combat-s3 / combat-player-damage | pr: https://github.com/DanFLewis/cockatrice-commander/pull/45 |
| SEAM-S0 effect handler registry | cockatrice-seam-s0 / effect-handler-seam | pr: https://github.com/DanFLewis/cockatrice-commander/pull/55 |
| KW-S2a keyword statics compute | cockatrice-kw-s2a / keyword-statics | pr: https://github.com/DanFLewis/cockatrice-commander/pull/52 |
| CR-S2a combat restriction issues | cockatrice-cr-s2a / combat-restriction-issues | pr: https://github.com/DanFLewis/cockatrice-commander/pull/54 |
| SBA-S4a advisory SBA compute | cockatrice-sba-s4a / advisory-sba-compute | running |
| CMD-S2a IsCommander selector | cockatrice-cmd-s2a / is-commander-selector | pr: https://github.com/DanFLewis/cockatrice-commander/pull/49 |
| MANA-S3a payment planner | cockatrice-mana-s3a / cost-payment-plan | pr: https://github.com/DanFLewis/cockatrice-commander/pull/53 |
| REPL-S2a redirect spec | cockatrice-repl-s2a / replacement-redirect-spec | pr: https://github.com/DanFLewis/cockatrice-commander/pull/51 |
| TRIG-S3a Phase trigger spec | cockatrice-trig-s3a / trigger-phase-spec | pr: https://github.com/DanFLewis/cockatrice-commander/pull/50 |
| WEB-NOTICES rules notices log | webatrice-notices / rules-notices-log | pr: https://github.com/DanFLewis/webatrice/pull/63 |
| WEB-MANA-W1 server tap-for-mana | webatrice-mana-w1 / server-tap-for-mana | running |
| Combat S4 creature combat damage | cockatrice-combat-s4 / combat-creature-damage | running |
| Combat W2 blockers UI | webatrice-combat-w2 / combat-blockers | pr: https://github.com/DanFLewis/webatrice/pull/62 |
| Combat W3 deal combat damage UI | webatrice-combat-w3 / combat-damage | queued: starts when W2 merges (brief scratchpad/combat-w3-brief.md) |
| Webatrice Cancel-button test fix | webatrice-test-cancel / fix-cancel-button-tests | pr: https://github.com/DanFLewis/webatrice/pull/61 |
| Active face S3 rules capabilities | cockatrice-af-s3 / rules-capabilities | pr: https://github.com/DanFLewis/cockatrice-commander/pull/47 |

## Plans written, slices still queued

**Prompt protocol** (plan-prompt-protocol.md)
- S2 Discard/Sacrifice
- S3 Scry/Surveil/Dig
- S4 ChooseType/Color, after #8
- S5 divided damage, after creature damage
- webatrice W1: ServerPromptDialog, after S1

**Stack + priority + auto-pass** (plan-stack-priority.md)
- S2 priority core (tracked, never a gate)
- S3 timeouts
- S4 auto-pass toggles
- S5 APNAP, after #9
- S6 mana hook
- webatrice W1-W4
- Conflicts with the webatrice feat/stack-rework branch (another session), so the client slices wait for it to merge.

**Combat** (plan-combat.md)
- S2 blockers
- S3 player and commander damage
- S4 creature damage, after the creature-damage PR
- S5 planeswalkers and battles
- S6 combat triggers
- webatrice W1-W4

**Valid-target highlighting** (plan-target-highlighting.md)
- Webatrice useValidTargets hook, after feat/stack-rework merges.

**Damage on creatures** (plan-creature-damage.md)
- Webatrice: damage badge, lethal style, Set/Clear damage, Destroy menu items.
- Must ship together with the server, because old clients misread the new attribute.
- About +93 spells.

**More trigger types** (plan-trigger-types.md), all after #9:
1. event queue and self dies
2. dies/ETB watchers
3. upkeep and end-of-turn
4. spell cast
5. attacks (needs a webatrice Attack action)
6. triggered-player targets

About 230-270 new trigger offers.

**Mana and costs** (plan-mana-costs.md)

The pool stays the six existing server mana counters.
- S1 cost parsing
- S2 server tap-for-mana + undo
- S3 Command_PayCost v1 (generic, coloured, hybrid, tap, life, commander tax)
- S4 pool emptying
- S5 X, Phyrexian, sacrifice-self, loyalty
- S6 choice costs
- webatrice W1-W4

Paying is explicit and never blocks resolving.

**Replacement effects** (plan-replacement-effects.md)
- S1 enters tapped (about 600 lines), after #9
- S2 layer core and graveyard-to-exile
- S3 conditional enters tapped, after #8
- S4 damage prevention
- S5 optional and "unless you pay", after prompts
- S6 enters with counters, after #8
- S7 life, draw and token modifiers
- S8 global ETB and untap

**Active face, capabilities & proto hygiene** (plan-active-face-and-capabilities.md)
- S1 checked-in `docs/proto-registry.md` + CTest duplicate-number guard
- S2 `active_face` on `Server_Card` / `CardToMove` / `AttrActiveFace` (unblocks Split, MDFC, Adventure, Transform across damage, mana, targeting, replacements, and PR #29)
- S3 `ServerInfo_Game.rules_capabilities` bitmask, `Command_QueryCardSupport`, cached parsed specs on `CardFace`, cross-subsystem CTest integration suite
- webatrice W1–W2: DFC/split `active_face` wiring, capability checks, Card Info automation badge

**Named counters, EOT buffs (Pump) & advisory SBAs** (plan-named-counters-and-eot-buffs.md)
- S1 named `counter_type` on `ServerInfo_CardCounter` / `SetCardCounter` (`+1/+1`, `-1/-1`, `loyalty`, `lore`, `defense`, `shield`, `stun`, etc.); feeds PR #8 P/T, replaces Planeswalker single-counter heuristic, server-backs PR #27 Sagas
- S2 `PutCounter`, `PutCounterAll`, `RemoveCounter` (1,694 faces) + `K:etbCounter` (479 faces)
- S3 `EndOfTurnBuff` on `Server_Game` for `Pump` (2,789 faces) & `PumpAll` (650 faces), cleared in `setActivePlayer`, folded into `recomputeStatics` & `combatKeywordsOf`
- S4 advisory SBAs (Legend Rule, 0-toughness, unattached Auras, `+1/+1`/`-1/-1` cancellation)
- webatrice W1–W2: named counter badges, EOT buff pills, Saga server sync

**Counterspells, activated abilities, library search & unified undo** (plan-stack-effects-and-abilities.md)
- S1 `api:Counter` (396 faces) with stack-zone targeting (`CardRef.zone = "stack"`) and `ResolveUndoStep::CounterSpell`
- S2 `Command_ActivateAbility` reusing PR #9's stack-token + `CardEffectResolver` pipeline (optional `CostPayer` hook)
- S3 private library search (`ChangeZone` `Origin$ Library`, 904 faces) with fail-to-find, reveal notice, auto-shuffle, and pre-shuffle undo (after Prompts S3)
- S4 unified `UndoSummary` + `Command_UndoLast` bridging Spell, Combat, and Mana undo histories
- webatrice W1–W2: stack counterspell highlighting, activated ability UI, library search picker, single Undo pill

**Webatrice UX consolidation & polish** (plan-webatrice-ux-polish.md)
- W1 Unified Docked `ActionRail` (Prompt > Combat > Priority on left; unified Undo, Commander Return, Partial Resolve on right — zero battlefield overlap)
- W2 `SharedStackPanel` hub polish (offered-trigger badge + 1-click Decline `×`, target chips + hover arrow isolation, `Cast → Stack` drag preview)
- W3 Hover-on-stack + skippable Soft Auto-Aim targeting (implements Decision #2)
- W4 `PermanentActionBar` quick-action micro-bar on single selected own permanent
- W5 Automation transparency badge + replay scrubbing suite for all new rules events

## Biggest remaining blockers (step 8 snapshot, faces held back by one reason)

| Blocker | Faces | Covered by |
|---|---|---|
| ChangesZone triggers | 4313 | trigger types 1-2 |
| Pump | 1296 | plan-named-counters-and-eot-buffs.md S3 (after #8) |
| Phase triggers | 1201 | trigger types 3 |
| Attacks triggers | 876 | trigger types 5 + combat |
| SpellCast triggers | 822 | trigger types 4 |
| Mana | 563 | mana S2 |
| Charm | 543 | prompts S1 |
| DamageDone triggers | 524 | combat S6 |
| Token | 450 | PR #11 |

## Decisions for you

1. **Enter-tapped on manual moves:** decided yes (2026-12-04). Replacement S1 will apply it once #9 merges.
2. **Passive highlighting mode:** decided (2026-12-04): limit it to hovering. Highlight legal targets only while aiming and while hovering a spell on the shared stack. Nothing lights up just because a spell is on the stack.
3. **Trigger flood cap:** decided yes (2026-12-04). A soft cap of about 25 offers per command and 50 pending per player, both configurable, with notice 35 TRIGGER_FLOOD_CAPPED: "N additional triggers omitted; resolve manually". It lands in trigger-types slice 1.
4. **Account registration lockdown model (GH webatrice#24 / I-005):** pending. Servatrice already supports `method=sql` + `regonly=true` with either (a) closed registration (`registration/enabled=false`), (b) manual moderator activation (`requireemailactivation=true` + `enableinternalsmtpclient=false` + `Command_ForceActivateUser`), or (c) `emailproviderwhitelist`. Decide whether one of those configs is enough (client `RespRegistrationRequired` display is already fixed in PR #35) or if you want an optional `[registration] invite_code` field added to server + `RegisterForm`.
- [open] I-006 server|webatrice: Pinnacle Monk // Mystic Peak misbehaves when played as Mystic Peak (MDFC back face). Suspects: the live server is older than active_face (f7415befb), or the client sends no active_face until webatrice #140 merges, so the server reads Pinnacle Monk (front ETB trigger, no land); the back face shock-style replacement (Moved -> Tap UnlessCost PayLife<3>) is still manual. Check on an updated server after #140. Reported by Dan 2026-12-05.
- [open] I-007 server: Heartwood token (Forge tokenscripts/rg_a_heartwood.txt, used by Aerid Konstrari, Hungering Puppetbeast, Tenured Tethermage and the Soul Tether cards) must reach the server. No code change: servatrice reads token scripts from the Forge checkout once at startup (servatrice.cpp initServer), and the script landed in Forge ddaa5a06 on 2026-12-04, so a server whose forge checkout is older needs `git pull` in forge-cards (tokenscripts must be in the sparse checkout) and a servatrice restart. Scripts are never vendored. Clients also need a Heartwood token in their card database to show the art. Reported by Dan 2026-12-05. Agents: do not claim (Dan 2026-12-05).

## Issues (bugs and fixes; one line each, oldest first)

Format, so `plan.sh issues` can filter it. Keep it one line; put long details in `issues/<id>.md`:

`- [open] I-001 server|webatrice: short title. Details. Reported by <who> <date>.`

Change only the tag as it moves: `[open]` -> `[claimed: <who>, <branch>]` -> `[pr: <url>]` -> `[fixed]`. Never reuse an id.

- [pr: https://github.com/DanFLewis/webatrice/pull/32] I-001 webatrice: improve app cachebusting on deploys without busting cached card images (GH webatrice#23). Versioned app/SW cachebusting while preserving `card-images` caches. Reported by Dan 2026-12-04.
- [pr: https://github.com/DanFLewis/webatrice/pull/35, https://github.com/DanFLewis/cockatrice-commander/pull/13] I-002 server|webatrice: email signups not working at all (GH webatrice#30). Moved activation dialog state to external `activationAttempt` store to survive `SessionScope` remounts; fixed `QxtSmtp` RFC 5321 EHLO/HELO and STARTTLS `acceptallcerts`. Reported by Dan 2026-12-04.
- [merged server #21 2026-12-05; webatrice #36 open: https://github.com/DanFLewis/cockatrice-commander/pull/21, https://github.com/DanFLewis/webatrice/pull/36] I-003 server|webatrice: Create Game with "Automate card effects" fails without explanation when server has no Forge cardsfolder (GH webatrice#17). Advertise `supports_card_effect_automation` in `Event_ServerIdentification` (field 6, not `ServerOptions` enum), add `--forge-cardsfolder` to `servatrice/dev`, handle `RespFunctionNotAllowed` in `CommandFailureNotices.tsx`, and disable toggle in `CreateGameDialog.tsx`. Details in `issues/I-003.md`. Reported by Dan 2026-12-04.
- [pr: https://github.com/DanFLewis/webatrice/pull/38] I-004 webatrice: add a dedicated Commander slot to decklists (GH webatrice#21). Dedicated Commander + Partner slot bar at top of `DeckMainPane` with quick search/swap picker, preserving `.cod` `isCommander` storage. Details in `issues/I-004.md`. Reported by Dan 2026-12-04.
- [shelved: Dan 2026-12-05, no lockdown for now; config-only options 1-3 in issues/I-005.md if signups become a problem] I-005 server|webatrice: restrict account creation and login to prevent random signups (GH webatrice#24). Client `RespRegistrationRequired` display fixed in webatrice PR #35; awaiting Decision #4 on server lockdown model (existing Servatrice SQL/regonly config vs optional invite code). Details in `issues/I-005.md`. Reported by Dan 2026-12-04.

## Log
- AUTO-PASS: PR #213 (a38692480) auto-advance draw/attackers/blockers/damage/end-of-combat via Server_Game::autoPassSteps; no proto
- 2026-12-05 orchestrator: webatrice #143 WEB-KICKER merged origin/main (no rebase), head 2bec88927, MERGEABLE, 12 files. main's history had been rewritten (22 conflicts, took main then re-applied kicker diff). 4 PlayerBoard.characterization spec failures come from main, not #143. WEB-ALT-COST still waits on #143 merging.
- 2026-12-05 orchestrator: TARGETS-NONE pass 1 -> server #211 (daf49a96b, Exile CARDNAME self-exile; targets:none 1035->950). TARGETS-NONE-2 launched (Fight/GainControl/SetState/TargetOnly Defined). Queued: TAP-DEFINED (Untap/Tap Defined incl. untap-self, ~28 audit cards) after #207; counters Defined/Adapt/Monstrosity/Choices$ after ETB-COUNTERS.
- 2026-12-05 orchestrator: AUTO-PASS (server step auto-advance: draw->main1, attackers confirmed->blockers, blockers locked->damage, damage->end of combat->main2; automation on only, halts at stops and pending offers) launched, branch auto-pass. I-007 Heartwood token logged (forge pull + servatrice restart, no code).
- 2026-12-05 WEB-KICKER opened webatrice #143 (3bca4748f): PayCostDialog Kick/Multikicker/Buyback controls sending kicks/buyback; kicker spells open the dialog on cast. Open question for Dan: kick option in 'chosen' payment mode. WEB-ALT-COST held until #143 merges (same dialog).
- 2026-12-05 FACES-S opened #209 (1785b95e6): split cards target by cast half, adventures exile 'On an adventure' with undo. Left: Fuse, casting from adventure exile. Logged I-006 (Mystic Peak back face).
- 2026-12-05 Dan: command zone should fill from the decklist commander slot. Starting COMMAND-SEED (server: DeckList keeps commander="1" flag, seed all flagged commanders incl. partners/backgrounds, banner-card fallback).
- 2026-12-05 ALT-COST opened #208 (f29d2ad57): Command_PayCost.alt_cost=9, Response_PayCost.alt_cost_paid=18; Cost 0, mana and PayLife alt costs with condition and EffectZone. Deadly Rollick, Fierce Guardianship, Flawless Maneuver full. Queued: WEB-ALT-COST (after WEB-KICKER, same pay dialog), ALT-COST-PICK (ExileFromHand/Sac/Return/GainLife costs, after #208 merges: Force of Negation, Force of Vigor, Invigorate).
- 2026-12-05 RAMP-SEARCH opened #207 (a5f98c68f): Cultivate, Kodama's Reach, Fabled Passage untap, Worldly Tutor, DB Shuffle; supported abilities 14667/36319 (40.4%). Left: Chaos Warp (Dig), other ConditionDefined, LibraryPosition. Starting TARGETS-NONE (Defined forms for non-tap handlers).
- 2026-12-05 PR-SWEEP (tasogare-digitalily's session): reviewing and merging the open PRs on both repos. Order: server #196 -> #201 -> #200; #190 before webatrice #139; webatrice #137/#138 after #201; #131 vs #135 vendor bumps sequenced; #189 coverage regen last. Merged so far: #203 (GCC -Werror fix: PromptOption::zoneName default; the Arch job failed on every PR), #198, #195. Each PR is merged with current commander-rules locally and the full server ctest run before merging. #202 carries a stray root file `1` (coverage output), which gets removed. Webatrice vendor pins get re-pointed to the squash-merged server commits.
- 2026-12-05 WHEELS opened #206 (63234b325): Discard Mode Hand, Windfall RememberDiscarded count, UnlessPayer TriggeredActivator in SpellCast triggers. Wheel of Fortune, Magus, Windfall, Reforge, Rhystic Study, Mystic Remora full. Left: Gamble (random discard), Return of the Wildspeaker, Disciple of Freyalise. TOKEN-ATTACKING held until #200 merges (token code).
- 2026-12-05 REPEAT-EACH opened #205 (d69bafaf1): RepeatEach over players, PlayerCountRemembered per player; Heartless Hidetsugu full. Left: RepeatCards/DefinedCards (Rakdos Charm, Sylvan Library), ChooseOrder, nested. Queued: REPEAT-CARDS (after #205), TOKEN-ATTACKING (Adeline, Ainok), LifeLostThisTurn/Monarch counts.
- 2026-12-05 PW-LOYALTY opened #204 (ba2247c7c): loyalty costs as counter moves, one loyalty ability per permanent per turn, starting loyalty on enter, 0-loyalty advisory only. Left: X loyalty, ChangeZone planeswalkers. Starting ETB-COUNTERS.
- 2026-12-05 WEB-FACES webatrice #140 now at 510daf361: a drop chooser for multi-face cards (falls back to the front face), and the stack shows the active face. tsc clean after npm ci in the worktree; 174 vitest + 48 datatrice pass. Not checked by hand. Started WEB-KICKER.
- 2026-12-05 The plan moved to this wiki page (cockatrice-commander wiki, Plan). Editing is restricted to collaborators. Log lines go in with plan-log.sh, which pulls, adds the line, and pushes.
- 2026-12-05 WEB-FACES opened webatrice #140 (92c581ea1): a hand menu entry 'Play <face>' sends active_face; the stack and battlefield show the active face. The drag chooser is being added to the same PR. Typecheck has not passed in the worktree (stale junctioned node_modules); the agent is fixing it with npm ci. WEB-KICKER waits for #140.
- 2026-12-05 KICKER opened #202 (6cd8afc42, branch kicker-2): Card.Self+kicked enters triggers (43 cards). Kicker, multikicker and buyback were already done by #150. Left: enters-with-counters reading Count$TimesKicked (168 refusals, waits for PW-LOYALTY), Burst Lightning WasKicked, two-cost Kicker lines, and a client check that kicks and buyback are sent (WEB-KICKER, waits for WEB-FACES). Started ALT-COST and FACES-S. Checked for unclaimed issues: none.
- 2026-12-05 WEB-SICK opened webatrice #139 (3831e78a3): summoning-sickness marker shown only when automation is on (webatrice #117). Vendors sick-state 29ff31184; #190 must merge first, then re-point the vendor pin. The 8 game-feature menu/snapshot failures are pre-existing (identical with the changes stashed).
- 2026-12-05: DECK-AUDIT done: deck-audit.md plus deck-audit-cards.tsv. 2465 unique cards: 39% full, 14% partial, 47% manual. Planeswalkers 0/69 full. Started PW-LOYALTY, RAMP-SEARCH, REPEAT-EACH, WHEELS, WEB-FACES (briefs in wave6m). Held: ALT-COST (static:AlternativeCost, e.g. Fierce Guardianship) and FACES-S (split half on the stack, adventure exile-then-cast) until KICKER, which shares the cast path; TARGETS-NONE until RAMP-SEARCH (ChangeZone); SNARL (Moved.DBTap); Panharmonicon; CopySpellAbility; MayPlay from graveyard; Rooms/Battles. TapsForMana, TurnFaceUp and Sacrificed are already in #194.
- 2026-12-05: WEB-PLAYER-PICK opened webatrice #138 (8a7c58070): PICK_CARDS shows player options (avatar and name), min/max counts players and cards, clicking a life block picks that player. Vendors #201. ServerPromptDialog tests 15/15. Gaps: clicking a name plate in the player list isn't wired.
- 2026-12-05: Started wave 6m (scratchpad wave6m-briefs.md): WEB-PLAYER-PICK (player options in PICK_CARDS, vendors #201), WEB-SICK (#117, vendors #190), KICKER (server optional costs: kicker, multikicker, buyback), DECK-AUDIT (mechanics inventory of Dan's 53 decks, written to deck-audit.md; enhancement slices get planned from it).
- 2026-12-05: webatrice #137 now at 328b3351e. The vendored protocol now points at #201 (f8604de45). An ability-token Event_DestroyCard no longer logs "destroys" (#129). Store tests 775/775. Merge order: #196, then #201, then #137.
- 2026-12-05: #201 now at f8604de45. 10 targeted test targets pass (card_effects 266, activate_ability 12, event_triggers 15 and others). The stale no-arrow refusal test was rewritten to expect the prompt.
- 2026-12-05: OFFER-TARGET opened #201 (eafd5fde7, contains #196): a targeted offer with no arrow sends a PICK_CARDS prompt; no legal target or cancel removes the offer and destroys nothing; lore counter added on resolve. The "destroys <Saga>" line came from Event_DestroyCard for the offer token, so the event gets ability_token (field 3) and desktop skips that log line. saga_chapters 26/26. To do: webatrice must skip the destroy log when ability_token is set (follow-up to #137); player targets in PICK_CARDS; activate_ability and trigger-offer tests (agent sent back to run them).
- 2026-12-05: WEB-ABILITY opened webatrice #137 (8ee37f9cd): ability-token chip, source hover ring, ABILITY_ACTIVATED log, and Decline / Remove from stack for every ability token (Dan's stack-removal report). Vendors #196, so merge #196 first. Gaps: rules-e2e not run; source ring only for the activating seat; no test for the menu item. PlayerBoard.characterization failure predates this PR (also seen in #135).
- 2026-12-05: TOKEN-COUNT opened #200 (43bdc5582, contains #196 via merge; merge #196 first): planned Token links add token facts to the board view so later Count$Valid sees them; Aerid {6} now automates (real script test in issue_sweep_test, needs FORGE_CARDSFOLDER). activate_ability 12/12, card_effects 265, forge_coverage pass. Still refused: counted amounts after Copy/Play token links; removal-then-count not modelled.
- 2026-12-05: WEB-XPAY opened webatrice #135 (0c25185c0): vendor -> b427e9a0f, Command_PayCost.x / Response_PayCost.x_paid, X input in PayCostDialog (stack menu + cast gate), prompt-x-cost e2e passes; rules-e2e 32 pass 4 skip. PlayerBoard.characterization fails on the 'Set damage...' entry, which is already on main (stale snapshot, not this PR). Not wired: kicks/buyback. #131 and #135 both bump vendor; whichever merges second needs main merged in.
- 2026-12-05: SAGA-FIX opened #198 (8f201b675, tests only, saga_chapters 24/24): server chapters work when the player draws an arrow from the offer token; no engine bug. #129's log shows the player is never asked for a target and the offer 'destroys' the Saga name. Started OFFER-TARGET (branch offer-target): PICK_CARDS target prompt when a targeted offer resolves without an arrow, no destroy log on resolve/decline, lore counter on cast path.
- 2026-12-05: ANIMATE-TRIGGERS opened #197 (504358448): Animate Triggers$ grants triggers (via EndOfTurnBuff; offered like printed ones), Defined$ Targeted after a targeted Pump, so Herd Heirloom resolves. grants:Triggers gone (17 sole blockers). Coverage on its branch: 14944 anything (42.1%), 11919 all (33.6%). Recursion depth guard added. Manual: LTB modes, targeted/remembered chains, UntilHostLeavesPlay, Abilities$/staticAbilities$. #195 split slow corpus test into opponent_tapland_corpus_test (7.4 s; 527 s was build contention).
- 2026-12-05: Started WEB-ABILITY (webatrice, web-ability: render ability tokens and log ABILITY_ACTIVATED using #196's fields) and TOKEN-COUNT (server, token-count: counts in sub-abilities see tokens made by earlier links, then lift #196's refusal so Aerid's {6} automates).
- 2026-12-05: ABILITY-MARK opened #196 (54d3e18fc): ServerInfo_Card 28 ability_token / 29 ability_source_id / 30 ability_index; Event_CreateToken 12-14; Event_GameLogNotice 7 source_card_id. Aerid root cause 2: the +X pump counted before the Heartwood exists (X=0), so 'token then counted pump' is now refused whole. Tests: activate_ability 12/12, card_effects 265, saga_chapters 20. Next: WEB-ABILITY client slice; server planned-token count awareness.
- 2026-12-05: MANA-ISSUES opened #195 (tests only): #110 back-face land enters tapped did not reproduce (regression test added, cast-then-resolve path untested); #94 = the 10 'unless two or more opponents' lands, all parse (corpus test, slow ~527 s); #108 colour persistence is client-side, server keeps no remembered colour. #110/#94 need repros from reporters.
- 2026-12-05: ISSUE-REPORT opened #193 (209559731): Command_ReportIssue (1038) / Response_ReportIssue (1109) files client bug reports as GitHub issues via servatrice ini [issues] (token, repo, labels, max_per_hour 5); includes game headers in the context block. issue_reporter_test 16/16. Needs Dan's fine-grained token (Issues r/w on DanFLewis/webatrice). Client side (#107) next.
- 2026-12-05: TRIG-MODES opened #194 (f27a3971f): Blocks, Sacrificed, TapsForMana (static mana triggers resolve via manaBonuses, no stack), TurnFaceUp (flip command). Sole-blocker reasons 70+75+44+107 -> 0. Tests: combat_triggers 13/13, leave_mana_flip 8/8, event_triggers 15/15. Manual: drag-to-graveyard isn't sacrifice, SacrificeAll unhooked, Sacrificed with PlayerTurn/Origin/Destination/ActivationLimit.
- 2026-12-05: WEB-XCOST opened webatrice #131 (443a69227): DIVIDE prompt body, divide-damage e2e passes (rules-e2e 32 pass, 4 skip; vitest 17/17). Still fixme: X cost (vendored proto lacks PayCost.x, no X input) and counter-kind pick. Started WEB-XPAY (proto bump + X input). The count_expr.cpp merge marker it reports was already fixed by #186.
- 2026-12-05: ISSUE-REPORT interim: committed 1933d3717 (branch issue-report, not pushed). Command_ReportIssue SessionCommand 1038, Response_ReportIssue 1109 (FILED/NOT_CONFIGURED/RATE_LIMITED/INVALID/FAILED). [issues] ini: enabled, repo, token, labels, max_per_hour=5, max_title_length, max_body_length. issue_reporter_test 16/16. Waiting on servatrice_core build, then push + PR. Dan must create a fine-grained token (Issues read/write on DanFLewis/webatrice) for the server ini.
- 2026-12-05: SICK-STATE opened #190 (29ff31184): ServerInfo_Card 26 summoning_sick, 27 has_haste, AttrSummoningSick=11; sick_state_test 6/6. Left: has_haste only computed at card-info build (no live event on mid-turn haste grant); undo-restore untested. Unblocks client #117. Dan asked to pick up webatrice #129 (sagas: Binding the Old Gods chapter trigger leaves the stack without a target prompt, no lore counter logged); claimed and started SAGA-FIX (branch saga-fix).
- 2026-12-05: COV-REGEN3 opened #189 (b7bf46b6a): anything automated 14733 faces (41.5%, was 40.7%), all automated 11732 (33.1%, was 32.1%); top blockers prompt:after-draw 134, DealDamage.NumDmg 111, TurnFaceUp 107, RepeatEach 102, Token.TokenAmount 97 (scratchpad blockers-cov3.txt). Its marker-line commit is moot: commander-rules has no merge markers now. Aerid #120 root cause: activated/offered ability tokens are named after the source card and nothing in ServerInfo_Card/Event_CreateToken marks them as abilities, so the client shows and logs a copy of the creature; the player removed it and the ability never resolved. Started ABILITY-MARK (server: mark ability tokens + Aerid end-to-end test); a client slice to render them follows.
- 2026-12-05: ISSUE-SWEEP-S opened #188 (0ac4e7413). Great Henge fixed: enters-trigger offers carry the entered card, so PutCounter with TriggeredCard works. Herd Heirloom is refused whole because Animate Triggers$ isn't supported. Aerid did not reproduce, so the live server's tokenscripts path is suspect. #110 and #94 not done; the agent was sent back to run forge_coverage_test. Started MANA-ISSUES (branch mana-issues: #110, #94, #108) and ANIMATE-TRIGGERS (branch animate-triggers: runtime-granted triggers, which unblock Herd Heirloom).
- 2026-12-05: Dan chose a server endpoint for webatrice #107. Started ISSUE-REPORT (branch issue-report): new proto command, servatrice files GitHub issues from an [issues] ini section (token from Dan, never committed or logged), with per-user rate limits. The client slice follows once the proto numbers are known.
- 2026-12-05 loop: #177, #178, #180 and #182 merged on commander-rules; webatrice #103, #113 and #122 merged. Started SICK-STATE (branch sick-state, summoning sickness state for #117, new proto field), WEB-XCOST (webatrice xcost-divide: X-cost and DIVIDE prompt bodies, rebuild the e2e server, drop fixmes) and COV-REGEN3 (branch cov-regen3). Still running: TRIG-MODES, ISSUE-SWEEP-S, and PROMPT-AFTER's cancel-after-reveal change on #185.
- 2026-12-05: Dan decided #185's cancel behaviour: cancelling after the reveal draws the revealed cards and leaves the rest of the spell manual. The PROMPT-AFTER agent was sent back to implement it.
- 2026-12-05: webatrice #124 at 12b55cd4e. Enchantress ETB rules deleted, and every remaining #42 card-name rule now goes through automateCardEffects (Goldberry and Xavier Sal were ungated before). The rest of the card-name rules (counter, interaction, land-search, enchantress payoffs, counter manipulation) still need generic server layers before they can be deleted.
- 2026-12-05: PROMPT-AFTER opened #185 (225cd2a6f). The planner simulates Draw so that a later Discard can pick from hand plus the drawn cards, all asked up front with no proto change. prompt:after-draw is gone, after 39.1% of abilities. Open question: a cancelled prompt shows the caster the top cards. after-changezone and after-sacrifice are still manual.
- 2026-12-05: WEB-ISSUES opened webatrice #124 (a6d758291): #109 gated, being changed to deletion, #119 offers can't be dragged and get a Decline button, Aerid reminder text ignored in mana detection. Not done: #108 (the color comes from the server's tapForMana result, so it needs a server check), #117 (the server doesn't expose summoning sickness), #107 (needs a token or a backend endpoint, Dan's design call). #106 skipped (tasogare). #111 was merged by tasogare in #121.
- 2026-12-05: TRIG-MODES started (branch trig-modes: Blocks, Sacrificed, TapsForMana, TurnFaceUp). WEB-PROMPT-FIX webatrice #122 merged origin/main at 758222c21, now MERGEABLE (rules-e2e 31 pass, 5 skip). Claimed webatrice #120 #110 #94 #109 #108 #119 #117 #107 (assigned DanFLewis plus a claim comment, the same convention tasogare-digitalily uses). #106 is now tasogare's, so WEB-ISSUES dropped it.
- 2026-12-05: Issue scan (15 open webatrice issues + Dan's notes: Great Henge counter missing, Herd Heirloom trample not granted, Aerid Konstrari shown as mana source). Started ISSUE-SWEEP-S (server: Henge, Heirloom, Aerid #120, #110, #94) and WEB-ISSUES (client: #109, Aerid pips, #108, #119, #117, #106, #107). Left: #92/#104/#111 claimed by tasogare-digitalily; #118 auto-offer pay, #91 MoveCounter, #90 SubCounter-other cost.
- 2026-12-05: TURN-HISTORY #182 (da4a3b642, merges #177): rules/turn_history, Count$ LifeYouGainedThisTurn/LifeOppsLost/YouDrew/raid/Morbid/ThisTurnEntered/ThisTurnCast; undo restores; Phase.CheckSVar 296->147. turn_history 9/9, phase_triggers 18/18. Raid untested in phase_triggers.
- 2026-12-05: WEB-PROMPT-FIX webatrice #122 (df8097165, merges e2e-prompts #113, merge after it): librarySearched log renderer (crash fix), OrderCardsBody for ORDER_CARDS; rules-e2e 23 pass 3 skip (X-cost, DIVIDE fixmes). Next: rebuild cockatrice-e2e-server. Issue scan: 15 open webatrice issues, none tracked by number in PLAN.
- 2026-12-05: CZ-TYPE #180 (dcc6ea5e4): untargeted Origin$ Battlefield Hidden ChangeType picks; param:ChangeZone.ChangeType 345->242. Manual: Exile/Graveyard origins, ValidTgts/Defined, Tapped/RememberChanged, other chooser. Library-search brief cases not re-checked vs library_search_test.
- 2026-12-05: PROMPT-AFTER started (branch prompt-after): ask hand/board picks after a zone-changing link (prompt:after-draw 309 faces); brief in scratchpad wave6l-briefs.md.
- 2026-12-05 Dan: don't link the design doc from webatrice (docs/rules-design-approach.md stays server-only).
- 2026-12-05 E2E-B opened webatrice #114 (e254f2379, merges #103): helpers-board.ts + targeting/combat/stack-order/counterspell specs, 15 pass / 2 fixme, twice. Both fixmes need the e2e servatrice.exe rebuilt (built at 83e1c01, before #158 and #170). TODO: rebuild cockatrice-e2e-server after WEB-PROMPT-FIX finishes, then drop the fixmes.
- 2026-12-05 TGT-ONLY opened #178 (1c2387885): TargetOnly handler picks targets for later links (Defined$ Targeted / ParentTarget), one undo; lone TargetOnly still refused. api:TargetOnly 378 -> gone as a reason (TgtZone$/Origin$ get their own reasons, not itemized). target_only_test 4, coverage + proto OK.
- 2026-12-05 CONT-S2 #173 re-merged at ecd9a7a2a, all 7 targets pass (card_effects 261). TRIG-CHECKSVAR opened #177 (a3a810a63): Phase CheckSVar/SVarCompare gate via EXPR-S1, offer skipped when false, rechecked on resolve. Only 315 -> 296: most gates read this-turn history (life gained, raid, morbid, cast counts). Recheck test is weak. Starting TURN-HISTORY.
- 2026-12-05 E2E-A opened webatrice #113 (237bbae89, merges #103): 6 prompt specs, 20 pass / 6 fixme, twice. Client bugs found: library-search answer crashes board (TypeError reading 'segments'), ORDER_CARDS unsupported (blocks Dig), no offline X dialog, DIVIDE unsupported. Opponent-payer UNLESS_PAY waits on E2E-B. Starting WEB-PROMPT-FIX for the crash + ORDER_CARDS.
- 2026-12-05 CONT-S2 opened #173 (bbaa12029, merges #164): subtype AddType supported (289 -> 0), Condition PlayerTurn/NotPlayerTurn/Threshold/Hellbent/Metalcraft/Delirium (313 -> 162), AddAbility refusals split by kind (still manual). Rules tests + coverage + proto OK; server tests being re-run after final merge. Left: AddAbility execution, conditional/ChosenType AddType.
- 2026-12-05 COV-REGEN2 opened #172 (08d21ec86, at 887577e61): fully automated 11781 -> 13256 (37.4%), manual 20693 -> 19042. Top: targets:none 1356, Continuous mode 525, NumDmg 384, TargetOnly 378, ChangeZone.ChangeType 344, AddAbility 337, Phase.CheckSVar 315, static:count 314, Condition 313, prompt:after-draw 309. Starting TRIG-CHECKSVAR and TGT-ONLY.
- 2026-12-05 ZONE-SELF opened #171 (f3394fac2, merges #166): ChangeZone with no Defined/targets/chooser params and Origin Battlefield or Graveyard gets Defined$ Self via addImplicitSelfZone. targets:none 1949 -> 1135 (with #166). defined_resolver 13, card_effects 257, zone_effect 22, card_script 83, coverage + proto OK. Manual: ActivationZone$ self-returns, library searches, ChangeZoneAll.
- 2026-12-05 PERM-RESOLVE opened #170 (47ae0fa46): Resolve on a permanent spell enters via the Play move, one undo unit; enters-tapped + ETB offers after, withdrawn on undo. card_effects_test 119 pass, proto OK, forge_coverage_test pass. Copy/choose prompts are separate undo units; Auras keep Attach. Webatrice rules-e2e fixme for this can be dropped (not yet identified).
- 2026-12-05 E2E-PR0 webatrice #103 (e6585b228): per-spec decks (startGame deck option, drawAll, putOnLibraryTop), promptDialog/expectLog, prompt-charm spec; 7/7 twice. Server always shuffles (no seed). Quirk: 'Top of library (random order)' log says 'bottom'. Started E2E-A (e2e-prompts) and E2E-B (e2e-board), both merge e2e-helpers.
- 2026-12-05 11:43 Antigravity session: opened webatrice PR #101 (`docs/rules-design-approach`) adding `docs/rules-design-approach.md` (client companion linked to canonical `cockatrice-commander` `docs/rules-design-approach.md`, aligned with Principles 1–10 including no per-card branching and phase stops) plus links in `README.md` and `.github/instructions/webatrice-game.instructions.md`.
- 2026-12-05 TGT-NONE #166 (3194efda2): missing Defined$ on Pump/PutCounter/RemoveCounter reads as Self. targets:none 1949->1356; all-automated 11781->12402. Body fixed (#158 now via commander-rules). Not run: proto check, target_keywords_test. Started PERM-RESOLVE (perm-resolve) and ZONE-SELF (zone-self, merges #166: ChangeZone with no Defined$, ~440 links).
- 2026-12-05 TRIG-LTB #167 (2d91d37d5): ChangesZone Origin Battlefield + Destination Any/zone/list; Dies event now fires for every battlefield->other-zone move with LKI + destination. After-count not measured (report printed no reasons); confirm in next COV-REGEN. Manual: Destination Stack, Origin Any+Destination Any, Phase.CheckSVar 315 (needs per-watcher expr eval).
- 2026-12-05 EXPR-S1 #165 (aac960968, branch expr-amounts2): Remembered/Targeted/CardCounters/Greatest*/player-count amount forms. NumDmg 468->387, Draw 324->218, TokenAmount 294->224, LifeAmount 275->210. Left: ParentTargeted (after #158), Trigger*/Triggered* (offer has no event data), Sacrificed/Discarded (no paid-card record), LKI, Colors, ChosenNumber, Converge. Caveat: Remembered$CardPower sums (unverified vs Forge). Webatrice #98 MERGED.
- 2026-12-05 UI test survey -> ui-e2e-candidates.md (24 rows, PRs 0/A-E). E2E-PR0 started on Dan's OK (webatrice e2e-helpers, merges rules-e2e #98): per-spec decks/fixtures, promptDialog, expectLog.
- 2026-12-05 CONT-S2 started (continuous-layers, merges #164): Continuous AddType 289 / AddAbility 337 / Condition 313; no SetPower (EXPR-S1 in evaluator).
- 2026-12-05 CONT-S1 #164 (46e5e76b6): AffectedDefined Self/AttachedBy, ValidSelector counters_*/tribal subtypes, generic reasons only when nothing more specific; FORGE_COVERAGE_DUMP. Any-automated 12488->12881, all-automated 9658->9990; AffectedDefined 1417->63, AddKeyword 1127->159. Most of the old counts were noise next to the real blocker (AddType/SetPower/Condition). Manual: player statics, colour, ChosenMode, Protection, AddType/SetPower/AddAbility/AddTrigger layers.
- 2026-12-05 Deleted stray GitHub branch effect-statics (was 431a24be3, no open PR) on Dan's OK.
- 2026-12-05 UI-E2E webatrice #98 (c582cf527): packages/webatrice/rules-e2e, Playwright vs local servatrice.exe (C:/Users/Dan/projects/cockatrice-e2e-server build, auth none, no DB); 6 tests pass (game start, cast+resolve, trigger offer accept/decline/ignore, automation off). Two flakes seen once, not chased. Found: Resolve refuses permanent spells (must use stack Play) -> queued PERM-RESOLVE after TGT-NONE (same resolve path).
- 2026-12-05 FX-PREVENT follow-up #161 (bc95c3a5c): combat prevention test + firstBlocker fix (an effect's supported prevention line was treated as an unsupported replacer, refusing automated spell damage while a prevention effect is active; likely live on commander-rules since #157). replacement:DamageDone.Prevent 179 -> 43.
- 2026-12-05 Starts from refreshed blockers: CONT-S1 (Continuous AffectedDefined/AddKeyword), EXPR-S1 (NumDmg/NumCards/TokenAmount/LifeAmount expressions), TGT-NONE (targets:none, merges target-links), TRIG-LTB (ChangesZone Origin Battlefield / Destination Any). #157 merged before its combat test landed; FX-PREVENT agent putting that test on a new branch.
- 2026-12-05 #155-#157 merged. COST-S1 #159 (16565bb28): ReduceCost/RaiseCost with countable Amount$ X, Type$ Ability statics price ability costs; ReduceCost sole blockers now 126 by named reason. Manual: conditions (ValidTarget/IsPresent/CheckSVar/Condition), unreadable counts, ValidSpell on abilities.
- 2026-12-05 #154 merged. TGT-LINKS #158 (e38aeb59a): per-link arrows (declaration order when counts fixed, else PICK_MODE per link), illegal targets dropped at resolve (CARD_PARTIALLY_RESOLVED), all illegal = fizzle; targets:links gone from top 60. Note: an arrow illegal at declaration now fizzles instead of refusing. Left: valid-targets query still advisory-refuses multi-link spells.
- 2026-12-05 #155 merged. FX-PREVENT #157 (a0ac76300): effect DamageDone Prevent lines stop combat + DealDamage (IsCombat$, ValidSource$, ValidTarget$), DAMAGE_PREVENTED notice. Manual: prevent-next-N shields, Remembered/Chosen/Self filters, effect Untap. PR conflicted after #155 merged; agent sent back to merge commander-rules, add a combat test, record coverage.
- 2026-12-05 COV-REGEN2 #156 (eba2c7334, docs only): faces fully/partly/manual 9300/2377/23794 -> 11781/2997/20693 (33.2% fully); coverage-blockers.md rewritten. Top: targets:none 1949, Continuous.AffectedDefined 1417, AddKeyword 1127. UI-E2E start (webatrice rules-e2e: Playwright vs local servatrice.exe, Dan asked for UI testing).
- 2026-12-05 TGT-MANY #154 (5f932f6d8): Pump/Tap/Untap/Put/RemoveCounter on every arrow, TargetMax$ expressions, same/different-controller checks; targets:many 1023->287, multi-link chains now targets:links (509). FX-REPL #155 (c3bb237b8): effect statics list + effect replacements (global graveyard redirect only); param:Effect.ReplacementEffects 386->0, static:count 409->341. Starts: TGT-LINKS (per-link arrows, merges targets-many), FX-PREVENT (effect damage prevention, merges effect-replacements).
- 2026-12-05 #148-#151 merged. DELAY-S1 #153 (6f426a4f0): one-shot DelayedTrigger on the FX-S3 offer path (phase or trigger mode, RememberObjects, ThisTurn/NextTurn, undo); api:DelayedTrigger 430 gone. Manual: unreadable modes, extra Condition shapes. COV-REGEN2 start.
- 2026-12-05 MANA-S9 #152 (ccb004cfb): mana abilities with 1 T / T Sac self / T PayLife / Sac self, SP$/DB$ Mana; (mana-cost) refusals 254->85, api:Mana gone. Manual: tapXType, discard, exile from graveyard, sac other, ambiguous pool payment. COST-S1 start (cost-change, ReduceCost/RaiseCost).
- 2026-12-05 STATIC-COUNT found static:count is Effect links with ReplacementEffects$ only (343) or several statics (~60), not count exprs (static-count-shapes.md). Redirected to FX-REPL (effect-replacements).
- 2026-12-05 #146/#147 merged. ALT-S3 #150 (520423833): Kicker/Multikicker/Buyback, Command_PayCost 7/8, Response_PayCost 16/17; manual: Card.Self+kicked triggers, Condition$ Kicked <n>, two-cost Kicker. ZONE-S3 #151 (7f1aade39): hidden library/graveyard/hand picks, ChangeType 509->343, Hidden 495->269; manual: DefinedPlayer$/Chooser$, Shuffle$ False; not re-merged with commander-rules. Started MANA-S9 (mana-ability-costs), STATIC-COUNT (static-count).
- 2026-12-05 TARGET-KW #149 (ba4cca9ef): targeting reads granted Shroud/Hexproof; Ward {mana} vs spells via offer + UNLESS_PAY. Manual: Ward non-mana cost, Ward vs abilities (no BecomesTarget for ability arrows), Hexproof-from-colour. TGT-MANY start (targets-many).
- 2026-12-05 FX-S4 #148 (bf7a3e5fa): Effect RememberObjects/ExileOnMoved/ForgetOnMoved off the blocker list; IsRemembered selector. Left: effect triggers reading the set; IsRemembered on permanent statics may count as supported but is unknown at runtime. DELAY-S1 start (delayed-trigger).
- 2026-12-05 #143, #145 merged. DIG-S3 #147 (a0200a5e3): dig reveal/destination/ChangeNum/RememberChanged all off the blocker list (only Dig.DigNum 11 left). Gap: undo of exile-all + follow-up ChangeZone chain refused. ZONE-S3 start (changezone-hidden): ChangeType/Hidden.
- 2026-12-05 XPAID #146 (5debd45ec): X sent in PayCost.x=6 / ActivateAbility.x=7, Response_PayCost.x_paid=15; Count$xPaid reads it; NumDmg now 473, NumCards 326 (no clean before). ALT-S3 start (kicker), merges x-paid if #146 open; MANA-S9 after ALT-S3 (both in cost path).
- 2026-12-05 #139-#142, #144 merged. TARGET-KW start (target-keywords): granted Hexproof/Shroud in targeting, Ward via UNLESS_PAY.
- 2026-12-05 PROMPT-S4b #145 (07ea4430a): ETBReplacement ChooseType/ChooseColor via ETB-COPY hook + PICK_MODE, one undo unit; ETBReplacement 0->144/430 parsed. Manual: color shapes, land/planeswalker types, 2nd card per command. Resolve entry untested.
- 2026-12-05 FX-S4 start (effect-remember): Effect RememberObjects/ForgetOnMoved/ExileOnMoved from coverage blockers.
- 2026-12-05 WEB-UNLESS webatrice #85 (174a116d5): UNLESS_PAY kind 7 panel, Pay=[0]/Don't pay=[1]; server pays from pool, so no PayCost dialog.
- 2026-12-05 WEB-CYCLE-GATE webatrice #84 (efa374830): Cycle gate reads server is_cycling, client text match removed; one entry per cycling ability (TypeCycling uses server label).
- 2026-12-05 DIG-S3 start (dig-reveal): dig reveal/destination/ChangeNum/RememberChanged from coverage blockers.
- 2026-12-05 DEFINED-S1 #143 (acd5c2676): Defined$ resolver; Pump.Defined 1660->0, ChangeZone.Defined 708->0, targets:none 4326->2022. Manual: TriggeredCard/LKI, Targeted w/o earlier target, Remembered w/o producer (Pump/Destroy), Defined+ValidTgts.
- 2026-12-05 Batch K start: PROMPT-S4b (enters-choose), WEB-UNLESS (unless-pay), WEB-CYCLE-GATE (cycle-gate); webatrice vendor e22fa9db4 already has #130/#134. DEFINED-S1 resumed after turn limit. ALT-S3, MANA-S9 held behind XPAID; TARGET-KW behind #142.
- 2026-12-05 CR-FIX: no PR; #138 (5da165d82) already fixed the Test Cobbler fixture; card_effects_test 248 pass on commander-rules.
- 2026-12-05 STATIC-KW #142 (aa8cff601): AddKeyword on additive P/T statics, AffectedDefined Enchanted/Equipped, display-only Hexproof/Shroud/fixed Ward/trigger keywords via granted_keywords. Coverage: AddKeyword 1537->1129, AffectedDefined 1509->1425. Manual: Protection, non-mana Ward, other AffectedDefined forms. Held: TARGET-KW (targeting reads granted Hexproof/Shroud, Ward offers its trigger) after #142 merges, so display-only becomes enforced.
- 2026-12-05 MANA-S8 #141 (0c5b016b2): AB$ Mana/ManaReflected judged by the mana path (api:Mana 2087->94); Cost$ T PayLife<N> mana abilities run. 251 faces now mana-cost:<cost>. Manual: SP$/DB$ Mana, Sac/tapXType/discard/mana-in-cost, Produced$ Chosen. XPAID started; MANA-S9 (mana-ability cost parts, SP$/DB$ Mana) waits for it (same files).
- 2026-12-05 SAGA-DFC #140 (3718f2ffc): last chapter of a DFC Saga exiles it and returns it transformed (self exile + Defined$ Remembered return Transformed$ True), one undo unit. No proto numbers. Manual: other shapes, activated exile-and-return, no back face, not owned, copies/face-down. Unchecked: back-face ETB triggers on re-entry. webatrice #75 transform offer can drop for this shape when automation is on.
- 2026-12-05 EXPR-S1 #139 (334412d66): Count$CardPower/Toughness/YourLifeTotal/Compare, +X/-X, TokenAmount expressions, Dig ChangeNum All/Any. Coverage: NumDmg 624->582, NumAtt 429->264, TokenAmount 427->355, NumCards 378->375. Manual: xPaid (not recorded), Remembered$/Triggered*, chained SVar math. commander-rules breakage: card_effects_test NoOfferForUnscripted... (Test Cobbler) fails since reveal Dig landed. Next: XPAID slice after MANA-S8 (about 220 faces).
- 2026-12-05 TOKEN-CAP #137 (add775f7b, Fixes #88): EffectPlanContext::tokensPlanned carries the running token count into the Investigate and CopyPermanent handlers, so the 100 cap counts every link of a resolve; going over refuses the whole resolve. No proto numbers. Over-cap test not run without the fix.
- 2026-12-05: Batch J started from coverage-blockers.md: DEFINED-S1 (Defined$ resolver, targets:none), STATIC-KW (AddKeyword, AffectedDefined), EXPR-S1 (Count$ amounts), MANA-S8 (api:Mana).
- 2026-12-05 COV-REGEN #136 (db0cc8e06): forge-coverage.md regenerated from 94695b0cc; added FORGE_COVERAGE_SHA and FORGE_COVERAGE_TOP. 35471 faces: fully 26.2%, partly 6.7%, manual 67.1%. Top-25 in coverage-blockers.md.
- 2026-12-05: #127-#132 merged. SAGA-DFC started (saga-dfc, exile-and-return transformed after the final chapter).
- 2026-12-05 ETB-COPY #135 (b3d761939): clone-style enters-as-a-copy via PICK_CARDS (min 0 if optional) on resolve or hand move, COPY-S1b copy applied before ETB triggers, SBA-S4b trusts it. No proto numbers. Manual: zone/AddTypes/SetPower/sub-ability/Defined variants, copying tokens/copies/face-down, second copier per command. Gap: the Clone resolve-path copy is its own undo record. PROMPT-S4b waits for #135 to merge.
- 2026-12-05: Batch I started: COV-REGEN (coverage-regen, step 8 doc regen + coverage-blockers.md) and TOKEN-CAP (token-chain-cap, #88). ETB-COPY still running.
- 2026-12-05 DIG-S2 #133 (7e098c9be): DigUntil (own library, Amount 1, found to hand/battlefield/exile, rest bottom/graveyard/exile, ORDER_CARDS or random, cap 60), Dig ChangeValid$ and public reveal. NoticeType 62 DIG_UNTIL.
- 2026-12-05 PROMPT-S6 #134 (5757bc710): UnlessCost mana payments via payer prompt, ServerInfo_Prompt.Kind UNLESS_PAY=7; non-mana costs, other payers, counter-unless stay manual. Clients don't answer kind 7 yet: WEB-UNLESS held until #134 merges (needs vendor bump). ALT-S3 held until #134 merges.
- 2026-12-05 UNDO-REM #132 (e1589aba2): resolve undo follows remembered cards across repeated moves (fromId remap, reverse order); saga entry/chapter offers join the resolve record so undo withdraws them. Hand moves after the resolve and library-bound remembered cards still refuse. No proto numbers.
- 2026-12-05 Disk was full (C: 6 MB free); deleted build/ in 105 worktrees of merged branches, now 322 GB free. Batch H started: ETB-COPY (etb-copy, Clone-style enters-as-copy + SBA trust), UNDO-REM (undo-remembered, FLOW-R1 two-move undo + saga lore offer undo). Held: PROMPT-S4b behind ETB-COPY, ALT-S3 behind PROMPT-S6.
- 2026-12-05 ALT-S2 #131 (527b30fc4): Flashback/Escape cast from graveyard priced via PayCost, flashback exiles on resolve, Unearth via ActivateAbility field 6. NoticeType 61 ALT_CAST_EXILED. Escape's exile-others, unearth undo stay manual.
- 2026-12-05 CAP-CYCLE #130 (b8eb394eb): card support lists Cycling/TypeCycling with Response_CardSupport.Ability.is_cycling=7 (message-local). MANA-S7 #129 (b41cc03f9): AddType land statics in factsOf, counted Amount$ X, ManaReflected, fixed TapsForMana bonuses; Blood Moon-style statics stay manual. No proto numbers.
- 2026-12-05 ANIM-S2 #128 (dcbb7b13c): AnimateAll resolves (one buff per match, cap 200), Duration$ Permanent via EndOfTurnBuff::permanent; colours/types/abilities/UntilHostLeavesPlay stay manual. No proto numbers.
- 2026-12-05 TRIG-DISCARD #127 (ebc74d924): Discarded trigger mode, emitted from effect discard and cycling; ValidCard/ValidPlayer judged; ValidCause, non-battlefield TriggerZones, hand drags and cleanup discard stay manual. No proto numbers.
- 2026-12-05 WEB-FX webatrice #81 (ef620fb78): copy_of chip + CONTROL_CHANGED log line; bumps vendor to 064d03cf9 itself (supersedes #80). No per-card control field, so log only.
- 2026-12-05 Server #121-#125 and webatrice #78 merged. Batch G started (scratchpad wave6g-briefs.md): ALT-S2, DIG-S2, PROMPT-S6, MANA-S7, ANIM-S2, WEB-FX. CAP-CYCLE told to merge #125 and automate TypeCycling entries. Still held: ALT-S3 (after PROMPT-S6, prompt-kind serial), TRIG-S6 (AMT-S3 unplanned), DH-D.
- 2026-12-05 TRIG-CYCLE: PR #125 (772b9d4f9). Cycled trigger mode (self + watchers), TypeCycling search via SEARCH-S3 on the stack; no proto numbers. Manual: Discarded mode, FirstTime/CheckSVar/non-battlefield zones, undo of the search. Batch F started: CAP-CYCLE (card support reports cycling) and TRIG-DISCARD.
- 2026-12-05 REPL-S4 damage prevention: PR #124 (a945248c3). End-of-turn prevent shields consumed by resolver + combat damage, lifelink adjusted, undo restores; NoticeType 60 DAMAGE_PREVENTED. Manual: player shields, divided/computed amounts, R: DamageDone lines, manual damage, fights with shields.
- 2026-12-05 COPY-S1b copy permanent: PR #122 (c191c30ef). CopyPermanent token copies + Clone via ability/trigger links; ServerInfo_Card field 25 copy_of; faceOf reads the copied script (0-toughness trust follows). Gap: no ETB replacement dispatch, so real Clone cards' enters-as-a-copy isn't hooked up (new slice). Manual: copy exceptions, computed counts, CopySpellAbility.
- 2026-12-05 FLOW-R1 remembered cards: PR #123 (03be5519d). RememberMilled/RememberChanged + Defined$ Remembered ChangeZone within one resolve; no proto numbers. Manual: cross-resolve memory, picking among remembered, tokens/face-down. Gap: undo refused (whole) when remembered cards move twice in one resolve (new ids, e.g. flicker). Other rules test targets not re-run.
- 2026-12-05 WEB-ALT cycle entries: webatrice PR #79 (948dce437). Hand Cycle entry (payCost), CYCLED 59 logged, client Read ahead chooser removed. Gap: can-cycle is read from rules text since Response_CardSupport has no cycle flag; TypeCycling stays manual on the client until the server exposes it.
- 2026-12-05 WEB-SEARCH library search picker: webatrice PR #78 (bca2af520). Deck-zone PICK_CARDS get a filtered picker with Find nothing; notice 42 logged. Specs only; no card images for library options (server sends no card field).
- 2026-12-05 CNT-S5 counter-kind pick: PR #121 (74724fa78). RemoveCounter Any + MoveCounter via PICK_MODE, no new proto numbers; forge_coverage/proto check not re-run after the commander-rules merge. Manual: unnamed counters, CounterNum Any/All, CounterType All, UpTo, player targets, SubCounter costs.
- 2026-12-05 #109-#120 and webatrice #74-#76 merged. Started batch E (scratchpad wave6e-briefs.md): COPY-S1b, FLOW-R1, REPL-S4, TRIG-CYCLE (new: Cycled mode + TypeCycling), WEB-SEARCH, WEB-ALT (+drop client Read ahead chooser). CNT-S5 still running. Held: ALT-S2 (after REPL-S4, shared layer), ANIM-S2 (after COPY-S1b), DIG-S2 (after FLOW-R1), PROMPT-S6/ALT-S3 (after CNT-S5, prompt kinds), MANA-S7 (after COPY-S1b), WEB-FX (after COPY-S1b).
- 2026-12-05 ALT-S1b PR #119 (cycling 426d53127): cycle from hand via ActivateAbility field 5 cycle, NoticeType 59 CYCLED; pays cost when pay_cost set (one UndoMana), discard+draw; cycling 7/7, activate_ability 9/9, forge_coverage, proto OK. Manual: TypeCycling (needs #109), 'when you cycle' (no Cycled trigger mode -> future TRIG slice after #119 merges), face-down/split. Held after merges: Cycled trigger mode, ALT-S2, ALT-S3, WEB-ALT.
- 2026-12-05 PROMPT-S5 PR #118 (divided-damage 309b8b0af): DividedAsYouChoose via existing DIVIDE=5 kind + PromptResponse.amount; Option field 7 suggested (message-local); even default, min 1, bad split refused, one undo; divided_damage 5/5, multi_targets 7, card_effects 248, card_script 81, forge_coverage, proto OK. Started CNT-S5 (counter-kind pick).
- 2026-12-05 SAGA-S3 PR #117 (saga-final eaab48c21): Read ahead offer (kReadAheadOffer 998, PickMode), skipped chapters not offered; final_chapter trigger mode (ChapterResolved/ChapterTriggered); Saga entering via resolve gets lore/read-ahead offer; saga_chapters 15/15, trigger_spec 15, forge_coverage, proto OK. Manual: DFC exile-and-return (ChangeZone/Remembered). #75 can drop Read-ahead chooser after merge. Started PROMPT-S5 (divided-damage) and ALT-S1b (cycling, TypeCycling manual until #109).
- 2026-12-05 PROMPT-S4 #113 fixed (293ad32f4): creature types derived from cardsfolder Types: lines during indexing (CardScriptLibrary::creatureTypes); empty -> resolve stays manual (choose:creature-types-unavailable); choose 7/7.
- 2026-12-05 MASS-S3 PR #116 (proliferate 2b18dcbf8): one PICK_CARDS min 0 over permanents with counters + players with poison/energy/experience/rad (card_id -1); +1 each kind; one undo unit; proliferate 4/4, forge_coverage (pre-merge), proto OK; no proto numbers. Manual: Amount$, life/mana/commander counters, >150 options.
- 2026-12-05 FX-S3 PR #115 (effect-triggers 202b47777): Effect Triggers$ + Duration$ Permanent emblems as watchers without source card; offer index range 100000+; refused once effect ends; effect_static 10/10, trigger_spec 14, forge_coverage, proto OK; no proto numbers. Manual: other durations, remembered objects, nested Effect in effect trigger.
- 2026-12-05 TRIG-S8 PR #114 (combat-triggers c78d2dd4e): AttackersDeclared/AttackerBlocked/AttackerBlockedByCreature/AttackerUnblocked, one file each, offers at declare/confirm-blockers, unconfirm withdraws; combat_triggers 9, attacks_triggers 10, trigger_spec 16, trigger_attacks 6; no proto. Manual: ValidAttackersAmount, CheckSVar, IsPresent, ValidDefender, ValidBlockerAmount. REPL-S4 unblocks when #114 merges.
- 2026-12-05 PROMPT-S4 PR #113 (choose-type b65a6fcd0): ChooseType/ChooseColor via PICK_MODE, ServerInfo_Card field 24 chosen, ChosenType selector; choose 6/6, forge_coverage, proto OK. Sent back: replace hardcoded-from-memory creature type list with runtime derivation from cardsfolder. Gap: 'As X enters, choose' (ETB replacement) not automated -> needs own slice (PROMPT-S4b). Manual: random/secret, ChosenColor selectors, AddType$ ChosenType.
- 2026-12-05 ATT-S3 PR #112 (equip-attach ed317d28d): Equip + simple AB$ Attach via ActivateAbility (virtual ability indexes after A: lines), one undo unit, sorcery speed advisory; Equip skips the face-wide unsupported-statics veto (flagged to Dan). equip 11, attach 6, activate 9, forge_coverage 1, proto OK. Manual: Equip cost mods, ActivationLimit$ not enforced, Move$, curses, DB$ Attach.
- 2026-12-05 Started 6 (briefs scratchpad/wave6c-briefs.md, workers open PRs): TRIG-S8 (combat-triggers), ATT-S3 (equip-attach), PROMPT-S4 (choose-type, one ServerInfo_Card field), FX-S3 (effect-triggers), MASS-S3 (proliferate), SAGA-S3 (saga-final: read ahead, final-chapter event, resolve-entry lore offer, DFC transform). Held: COPY-S1b (#111), FLOW-R1 (#109), REPL-S4 (after TRIG-S8, combat), CNT-S5/PROMPT-S5/PROMPT-S6 (prompt-kind values, one at a time), TRIG-S6 (AMT-S3 unplanned).
- 2026-12-05 ANIM-S1b PR #111 (animate-eot 6cf64be65): Animate EOT via extended EndOfTurnBuff (set P/T 7b, added types, keywords); animate 4/4, effect_static 5/5, regenerate 8/8, forge_coverage PASSED, proto OK. forge_coverage skip = FORGE_CARDSFOLDER unset (by design). Manual: AnimateAll, Defined$ Targeted, non-EOT, colours, removed types, granted abilities. COPY-S1b waits on #111 merge.
- 2026-12-05 WEB-SAGA #75 follow-up d2946bfe8: chapter effects/advancement/final notice stay deleted (server SAGA-S2 covers); restored generic Read ahead chooser + DFC Saga transform offer (useSagaOffers, SagaOffersBanner, sagaRules hasReadAhead/transformTarget), off with automation off; Barbara Wright rule stays deleted. tsc/lint/i18n clean, specs 230+103 pass; e2e/layout tsc not run. Ready for review. Gap: server doesn't transform finished DFC Sagas.
- 2026-12-05 TRIG-S9b PR #110 (zone-all-triggers 2f8263169): ChangesZoneAll, one offer per batch, hidden moves judged without facts; event_triggers 11, attacks_triggers 10, trigger_spec 15, forge_coverage 1, proto OK. Manual: ActivationLimit$ (~40/136), ResolvedLimit$, PlayerTurn$, ValidCause$, CheckSVar$, Discarded/Sacrificed (TRIG-S6). Build note: one ninja target at a time (LNK1235).
- 2026-12-05 SEARCH-S3 PR #109 (library-search 4e2993b18): Origin$ Library ChangeZone = own-library search via PICK_CARDS, NoticeType 42; library_search 6/6, zone_effect 14/14, multi_targets 7/7, forge_coverage 1/1, proto OK. Manual: Defined$ other library, ChangeNum>1, other destinations, Shuffle$ False, put-on-top tutors. FLOW-R1 waits on #109 merge.
- 2026-12-05 Dan merged #106, #107, #108 (FX-S1 squash 5bfde0ee2). Post-merge check: effect_static 5/5, regenerate 8/8, proto OK; forge_coverage_test Report SKIPPED in that build (cause unchecked). Verifier re-created remote branch effect-statics (stray, identical to commander-rules). Started ANIM-S1b (animate-eot). COPY-S1b waits on ANIM-S1b.
- 2026-12-05 WEB-ACT #74 follow-up (dcc9bf5a6): i18n:check, tsc, eslint clean; isServerAbilityToken keeps name-keyed stack resolvers off ability tokens; 19+21 spec tests pass; main's vendor 5bfde0ee2 taken. Ready for review.
- 2026-12-05 WEB-SAGA webatrice #75 (saga-offers, e9d08bedd): SagaSacrificeBanner for notice 55, deleted useSagaLifecycle/SagaBanner/saga chapter tables and read-ahead/transform code, vendor 4031bdfa5; specs pass. Sent back: verify each deletion is server-covered (restore read-ahead etc. if not), tsc/lint/i18n:check.
- 2026-12-05 WEB-ACT webatrice #74 (activate-ability, e15af9459): generic Activate entries from Response_CardSupport abilities, vendor 4031bdfa5; spec tests pass. Covered-not-deleted for DH-D5: landSearchRules (fetch, Plaza, Path of Ancestry), counterRules abilities (Power Conduit, Goldberry, Hex/Thrull Parasite, O'aka, Satsuki, Scholar, Sigurd, Xavier), enchantressRules (bombadil, tithe, eivor, terra, utopia sprawl) where A: automated. Sent back: i18n:check, tsc/lint, StackCardMenu must skip ability tokens.
- 2026-12-05 Dan merged #100, #102-#105 (server) and webatrice #71, #72. FX-S1 opened #108 (effect-statics, 690ed3bde), report pending. Started SEARCH-S3 (library-search, NoticeType 42), TRIG-S9b (zone-all-triggers, ChangesZoneAll), WEB-ACT (activate-ability) and WEB-SAGA (saga-offers); both web slices bump vendor to 4031bdfa5. Still held: FLOW-R1 (after SEARCH-S3), ANIM-S1b/COPY-S1b (after FX-S1 merges), WEB-FX, TRIG-S6 (AMT-S3 status unknown).
- 2026-12-05 MASS-S5 #106 updated (ffc4fee81): regenerating removes the creature from combat (701.19a) in the same undo unit; regenerate_test 8/8, combat_test 30/30. Gap closed.
- 2026-12-05 TRIG-S7b PR #107 (damage-done-offers, 2a1db1c36): DamageDone offers from combat + resolved effect damage; merged commander-rules, damage_done_offers_test 13/13, trigger_damage_done_test 8/8, trigger_spec_test 14/14, forge_coverage + proto OK. Manual: handler damage (fight), unparsed shapes. forge-coverage.md regen still pending.
- 2026-12-05 MASS-S5: #106 (regenerate, a877aa42d). Shield = EndOfTurnBuff::regenShield, cleared by turn-ended hook; Destroy/DestroyAll/resolve and combat lethal damage spend it (tap + heal); NoRegen$ honoured; undo both ways. NoticeType 58 REGENERATED. Gap: regenerated creature is NOT removed from combat (701.19a) - follow-up. Manual: Defined$ other than Self, RegenerateAll, double regen in one resolve (refused). regenerate 7/7, forge_coverage, proto OK.
- 2026-12-05 ACT-S3: #105 (ability-list, c07331885). Response_CardSupport field 5 abilities (nested Ability 1-6: ability_index, text, cost, is_mana_ability, automated, reason), message-local. checkAbility(face,index) shared by activateAbility and the list; AB lines only; single face only (client passes face_name for multi-face). activate_ability 9/9, rules_integration 8/8, forge_coverage, proto OK. WEB-ACT restarts after #105 merges.
- 2026-12-05 TRIG-S9 (partial): #104 (event-triggers, 678343f86). Drawn, Taps, LifeGained, BecomesTarget (one file each in rules/triggers/ + event_params.h); manual DRAW_CARDS, tap SET_CARD_ATTR, life counter up, CREATE_ARROW note events; noteCardEvent/notePlayerEvent. event_triggers 5/5, attacks_triggers 10/10, forge_coverage, proto OK. Left as TRIG-S9b after #104: ChangesZoneAll; Discarded/Sacrificed need TRIG-S6 resolver events. Effect-caused draws/life/taps don't offer yet (TRIG-S6). forge-coverage.md not regenerated.
- 2026-12-05 CTRL-S1b: #102 (gain-control, d809cd471). GainControl moves target to caster's battlefield via move primitive, Untap$, AddKWs$+LoseControl$ EOT; EOT return list (ids, game dynamic property) handed back by TURN-SEAM turn-ended hook; undo refused if card left. NoticeType 56 CONTROL_CHANGED. Manual: player targets, Defined$, NewController$, non-EOT durations, ExchangeControl, ControlPlayer, control statics, attached. gain_control 7, set_state 5, forge_coverage, proto OK. WEB-FX waits on FX-S1 + COPY-S1b too.
- 2026-12-05 SAGA-S2: #103 (saga-chapters, a3337d2e0). Lore counter up by any route offers reached chapters; entry/main-1 lore offer; final-chapter sacrifice advisory (NoticeType 55 SBA_SAGA_SACRIFICE). Also hooks resolver + server_sba beyond spec list. saga_chapters 9/9, forge_coverage, proto OK after merge. Gap: Saga entering via resolve (not MOVE_CARD) gets no entry lore offer. WEB-SAGA waits on #103.
- 2026-12-05 WEB-ACT blocked: no protocol message lists a face's A: abilities/indices. Started ACT-S3 (ability-list): Response_CardSupport gains an Ability list (index, text, cost, mana flag, automated/reason). WEB-ACT restarts after it merges; worktree webatrice-activate kept, empty.
- 2026-12-05 #95-#99 merged (and #101 shadowing fix). Started TRIG-S7b (damage-done-offers), FX-S1 (effect-statics, notice 57), MASS-S5 (regenerate, notice 58), WEB-ACT (webatrice activate-ability). SEARCH-S3 still waits on #100.
- 2026-12-05 ZONE-S4: #100 (zone-hand-pick, 713546ad2): hand to battlefield/library by private PICK_CARDS pick, no new proto. Missing Mandatory$ = optional pick (Forge semantics; kept). Not rebuilt on merged tree (merge-tree clean). SEARCH-S3 waits on #100 merging (same zone files, no stacking).
- 2026-12-05 Started SAGA-S2 (saga-chapters, NoticeType 55), CTRL-S1b (gain-control, 56), TRIG-S9 (event-triggers). Held: MASS-S5 (waits #96 ACT-S2), FLOW-R1 (zone/Mill handlers, after ZONE-S4 and SEARCH-S3), FX-S1 (#99), TRIG-S7b (#97), WEB-ACT (#96), COPY-S1b (after ANIM-S1b).
- 2026-12-05 MASS-S4 #95 (5da3d5173) verified: effect_handler_test 9/9, card_effects_test 243/243 after the markDamaged change.
- 2026-12-05 KW-S3b: #99 (kw-conditions, 1d1d842ad): CheckSVar/IsPresent gates on Continuous statics, CardCounters count form; buildBoard moved to serverrules (covers the AMT-S1 boardFor fold follow-up? check). Hexproof/Shroud/Protection/Ward grants still vetoed until KW-S2c, so the client Bombadil helper stays until KW-S2c lands (server doesn't cover it fully yet). FX-S1 waits on #99. card_effects_test/card_eot_buffs_test not rerun after the commander-rules merge.
- 2026-12-05 #94 ZONE-S2 merged (with multipleTargets fix). New PRs: #95 MASS-S4 Fight, #97 TRIG-S5b (forge-coverage.md not regenerated; TRIG-S7b waits on #97), #98 REPL-S2b (NoticeType 54 GRAVEYARD_REDIRECTED). Started ZONE-S4 (zone-hand-pick). SEARCH-S3 next after ZONE-S4 (same zone_handler files). buildwt.cmd fails to configure fresh worktrees (no vswhere/vcpkg toolchain); workers use their own cfg scripts.
- 2026-12-05 ACT-S2: #96 (activate-ability, 59b12dab1): Command_ActivateAbility 1340, NoticeType 40, server_abilities.cpp, refusals via RESOLVE_REFUSED. Manual: mana abilities, {T}/Sac costs, face-down/split. WEB-ACT waits on #96 merge. No response message; client reads token id from events.
- 2026-12-05 WEB-PAYCOST: webatrice #72 (pay-cost, ebbba1478): vendor bump to 29fca5363, payCost command, PayCostDialog via stack card menu (offered, never auto). #71 and #72 both bump vendor; on conflict take the newer gitlink (29fca5363). Open: auto-offer after hand-to-stack not done.
- 2026-12-05 WEB-STOPS: webatrice #71 (phase-stops, 07877f2c5): vendor bump to 3df9eeda6, setPhaseStops, PhaseTrack hover toggle, PHASE_STOP toast. Pre-existing: game.listeners.characterization.spec 10 failures (grantedKeywords snapshot drift), not from this PR.
- 2026-12-05 #90-#93 merged; webatrice #65-#70 merged. Started WEB-PAYCOST (webatrice pay-cost). SEARCH-S3 held until #94 merges (ZONE-S2's handler now owns ChangeZone, library origin must route through it). REPL-S2b resumed after turn limit.
- 2026-12-05 ZONE-S2: #94 (graveyard ChangeZone, 01d8beee5, NoticeType 53). Registered ChangeZone handler replaced the builtin and dropped AMT-S2's multi-target ChangeZone (multipleTargets() false); sent back to fix before merge. ZONE-S4 starts when #94 merges.
- 2026-12-05 Started 6: REPL-S2b (repl-redirect, NoticeType 54), MASS-S4 Fight (fight-effect), ACT-S2 (activate-ability, 1340/40), TRIG-S5b (attacks-triggers), KW-S3b (kw-conditions), WEB-STOPS (webatrice phase-stops). Held: TRIG-S7b (after TRIG-S5b, server_combat lane), ZONE-S4 (after ZONE-S2), SEARCH-S3 (after #91).
- 2026-12-05 XFORM-S1b: #92 (SetState Transform/Flip, 8fcf20ca0), no protos; 701.28f (already transformed since) not done. TRIG-S4b: #93 (SpellCast triggers, 805f7dd64), gate removed, emit in server_player onCardBeingMoved; command-zone cast untested, forge-coverage.md not regenerated.
- 2026-12-05 PROMPT-S3: #91 (Scry/Surveil/Dig, 25828392b). NoticeType 15 LIBRARY_LOOKED; PromptSpec::OrderCards=6; cap 20; undo restores top-N order. Manual: Dig ChangeValid/reveal/other dest. Open: Scry after Draw/Mill in same chain not refused up front (needs prompt:after-<api> guard in script_support.cpp). Merged so far: #82-#89 (MASS-S1 = #88, fixture fix #89). Open: #90 ZONE-S3, #91, #92 XFORM-S1b, #93 TRIG-S4b.
- 2026-12-05 ZONE-S3: #90 (ChangeZoneAll, 7148dcb23). Finisher committed, fixed replacement_spec include, merged commander-rules (4 registration conflicts, kept both). zone_all 8, forge_coverage pass; proto OK. Manual: hand/library origins, library destination, Tapped/GainControl/ChangeNum/Defined, Auras entering.
- 2026-12-05 AMT-S1: #87 (computed amounts, feature a5ed6991a, head 07a061783). CountExpr amounts (incl. Targeted$CardPower) for NumDmg/LifeAmount/NumCards/CounterNum/NumAtt/NumDef; refuses when amountOf fails instead of 0. Manual: Count$xPaid, unevaluable exprs, library counts. card_effects 243, card_script 81, forge_coverage pass; proto OK, no numbers. Follow-up: fold effect_support boardFor() into server_pt_statics buildBoard.
- 2026-12-05 TRIG-S7a: #86 (DamageDone parser, ba1a6be65). DamageDoneSpec (source/target, combat/noncombat, OptionalDecider You, Execute, TriggerZones Battlefield); trigger_spec.h gains damageDone member. Gate trigger:DamageDone stays (453 faces) until TRIG-S7b adds Event::DamageDone. trigger_damage_done 8, trigger_spec 14, forge_coverage pass; proto OK, no numbers. TRIG-S7b starts when #86 merges.
- 2026-12-05 AMT-S2: #85 (multi-targets, 1fbaeae2a). TargetMin/Max>1 for DealDamage, Destroy, ChangeZone; EffectHandler::multipleTargets() default false; checkChain unchanged (two targeted links stay manual). multi_targets 7, card_script 79, forge_coverage pass; proto OK, no numbers (54 unused). Batch C (wave5) starts when #85 merges.
- 2026-12-05 TURN-SEAM: #84 (turn-hooks, b24181e36). Header-only server_turn_hooks.h; EOT buff clear is a turn-ended hook, phase offers then stops are phase-began hooks; damage wear-off stays inline. turn_hooks 3, card_eot_buffs 14, phase_triggers 12, forge_coverage pass; proto OK.
- 2026-12-05 Started 10 slices (workers open their own PRs): wave5 Batch B PROMPT-S3 (prompt-library-look, notice in 15-19), AMT-S1 (computed-amounts), AMT-S2 (multi-targets, HOT1 editor, notice 54 if needed), ZONE-S3 (zone-all, notice 52), ZONE-S2 (zone-graveyard-target, notice 53), XFORM-S1b (set-state-transform), MASS-S1 (fixed-tokens); wave6 TURN-SEAM (turn-hooks), TRIG-S4b (spellcast-triggers), TRIG-S7a (damage-done-parser). Waiting: TRIG-S5b and KW-S3b on #82; ACT-S2 on #83.
- 2026-12-05 CR-S2b: #82 (cr-s2b-restriction-issues, e186b2368). refreshIssues now calls combatRestrictionIssues; conditional/Target$ restrictions flagged manual; checkStatic stops vetoing supported restriction statics. combat_restrictions 13, combat 30, combat_damage 22, keyword_statics 10, forge_coverage pass; proto OK (checked by main). Merged so far: #72-#81.
- 2026-12-05 SBA-S4b: #83 (sba-notices, 92c54a889). Merged base; conflict in resolve undo (noSpell vs spellPlaced) kept both. PtStaticsTest anthem test now uses 2/1 (2/0 bear correctly auto-dies). sba 23, card_effects 241, keyword_statics 10, combat_damage 22, effect_handler 5, active_face 12, rules_integration 8, forge_coverage pass; proto OK. Unblocks ACT-S2.
- 2026-12-05 DH-W0 client rule gate: webatrice #70 (d74def6e5, client-rule-gate). clientRuleFor off when automation off or server reports card automated; manaIndicators pips left ungated (DH-W2 replaces). Pre-existing failure: PlayerBoard.characterization battlefield-card menu (two extra damage entries), not from this PR.
- 2026-12-05 TRIG-SEAM #80 verified: card_effects_test 241 (OfferedTriggers, DiesTriggers) and rules_integration_test 8 pass unchanged. Proto check needs -DPROTO_DIR=<worktree>/libcockatrice_protocol; a bare cmake -P exits 1.
- 2026-12-05 TRIG-SEAM opened as #80 (trigger-mode-seam). Worker is verifying the Entered/Dies offer path, which it rewired but did not test, before merge. TRIG-S5b, TRIG-S4b and TRIG-S7a wait for #80.
- 2026-12-05 CM-S2 opened as #79 (cost-modifiers, e0f159bcf): ReduceCost/RaiseCost adjust PayCost; Response_PayCost fields 13/14. Ability costs left for the ACT-S2 cost hook.
- 2026-12-05 SEAM-S1 opened as #78 (handler-context). Batch B of plan-wave5 starts once it merges.
- 2026-12-05 Gate worker queue done: #74 SAGA-S1, #75 KW-S3a, #77 KCOV open. CR-S2b moved to branch cr-s2b-restriction-issues (combat-restriction-issues was CR-S2a #54); checking overlap with #54 first.
- 2026-12-05 KW-S2b #69 merged. Started CR-S2b (combat-restriction-issues) and DH-W0 (webatrice client-rule-gate; clientRuleFor returns nothing when automation is off, or when it's on and the server supports the face). CM-S2 resumed after its turn limit, self-gating. Open: #72 CMD-S1b, #73 MASS-S2, #74 saga-spec, #75 static-condition, #76 STOPS-S1.
- 2026-12-05 STOPS-S1 opened as #76 (phase-stops, end-step stops on pass fixed, one replay record per stop). ATT-S2 #70 merged.
- 2026-12-05 TRIG-SEAM (wave6 A2) started: branch trigger-mode-seam, worktree cockatrice-trig-seam; claims server_trigger_offers.cpp, trigger_spec.*, checkTrigger. TURN-SEAM waits for STOPS-S1 (both edit setActivePhase).
- 2026-12-05 MASS-S2 opened as #73 (tap-all). Merged: #66 COPY-S1a, #67 CTRL-S1a, #68 FLOW-S0a, #71 TRIG-S5a.
- 2026-12-05 STOPS-S1 done (46b6c848b, phase-stops): GameCommand 1360 SetPhaseStops, NoticeType 51 PHASE_STOP, GameStateChanged field 30. Audit: phase entry sends only matched trigger offers. Worker is fixing end-step stops skipped by nextTurn and the duplicate replay entry, then opening its own PR.
- 2026-12-05 CMD-S1b opened as #72 (commander-pairing-notice, e24993e83): COMMANDER_PAIRING notice, NoticeType 48.
- 2026-12-05: ATT-S2 opened as #70 (aura-attach, merged with base, all tests pass).
- 2026-12-05: SEAM-S1 (50306832b), ATT-S2 (c0bac5b41) and MASS-S2 (4b00576d4) are done; each worker merges the base, gates and opens its own PR. Batch B in plan-wave5 starts once SEAM-S1 merges.
- 2026-12-05: KW-S2b opened as #69 (ServerInfo_Card field 23). CR-S2b, which surfaces the unknown-keyword flag as a combat issue, waits for #69 to merge. MASS-S2 hit its turn limit and was resumed.
- 2026-12-05: Opened #66 COPY-S1a, #67 CTRL-S1a, #68 FLOW-S0a. They briefly conflicted in tests/rules/CMakeLists.txt after the base moved; the gate worker is re-merging them and will push fast-forward only, then gate TRIG-S5a, SAGA-S1, KW-S3a and KCOV with a re-check right before each push.
- 2026-12-05: Server #61-#63 and #65 merged; webatrice #66 merged. Started CM-S2 (cost-modifiers) and CMD-S1b (commander-pairing). ACT-S2 waits for SBA-S4b (both edit server_abstract_participant). WEB-PAYCOST waits for webatrice #65.
- 2026-12-05: Combat W3 (combat-damage) opened on webatrice. Follow-ups: hand-split damage assignments (trample and blockers) in the panel, and showing the server's refusal reason.
- 2026-12-05: WEB-TARGETS (valid-targets) done and opened on webatrice. Open gap: abilities of battlefield permanents need server valid-targets support.
- 2026-12-05: Dan OK'd the zero-toughness auto-move, but only when the server can trust the toughness: copies such as Phyrexian Metamorph are printed 0/0 and copy isn't implemented. SBA-S4b (sba-notices) started: auto-move only fully covered cards with no unmodelled P/T effects (copy, CDA, unapplied counters), never a hand-set P/T; otherwise a move-by-hand notice.
- 2026-12-05: Dan: a phase or step makes an offer only when something relevant applies, or when a player has turned a stop on for it (to play interaction). STOPS-S1 (phase-stops, server) started: audit phase sends, evaluate IsPresent$/PlayerTurn$ before offering, per-player stops plus a stop notice. WEB-STOPS (PhaseTrack toggles) queued after it merges.
- 2026-12-05: Dan decided: automation-off games automate nothing, client card helpers included. DH deletions remove client card helpers everywhere once the server covers a card; until then DH-W0's gate must also switch them off when automation is off. Added to design doc PR #65. Opened webatrice #66 (DH-W1) and #67 (WEB-BADGES, with a datatrice counterType fix); #64 merged main, mergeable. KCOV done, queued for the gate worker.
- 2026-12-05: XFORM-S1a opened as #63. CTRL-S1a (9d1cfb3b3), FLOW-S0a (a7e323628), SAGA-S1 (2caa466db), KW-S3a (385129d3b), COPY-S1a and TRIG-S5a done; one gate worker merging base and opening their PRs. Started SEAM-S1 (handler-context), ATT-S2 (aura-attach), KCOV (keyword-coverage), MASS-S2 (tap-all), KW-S2b (granted-keywords-combat), Combat W3 (webatrice combat-damage), WEB-TARGETS (webatrice valid-targets, vendor ff2975476), and a merge of main into webatrice #64. Queued: CR-S2b then KW-S3b after KW-S2b; a Condition$ name table (PlayerTurn, Threshold: ~210 statics) after KW-S3a merges.
- 2026-12-05: MANA-S3b opened as #61 (proto 1352/1312, notice 49) and TRIG-S3b as #62. Fable finished plan-wave5.md and plan-wave6.md. Started SAGA-S1 (saga-spec), KW-S3a (static-condition), DH-W1 (webatrice card-name-ratchet) and WEB-BADGES (webatrice card-badges). XFORM-S1a is done and being merged with base. Held: SBA-S4b, ACT-S2, CM-S2 and CMD-S1b wait for #61. DH-W0 waits for webatrice #64. Batch A waits for #55. DH deletion policy is waiting on Dan's decision.
- 2026-12-05: #57 (ALT-S1a) and #58 (SBA-S4a) merged. WEB-MANA-W1 opened as webatrice #65. TRIG-S3b (phase-trigger-offers) went back for a base merge after a conflict in trigger_spec.h. TRIG-S5a was merged with base and is rebuilding. SBA-S4b is unblocked, but the zero-toughness auto-move still needs Dan's OK.
- 2026-12-05: TRIG-S4a opened as cockatrice-commander #60. AF-W2 opened as webatrice #64. TRIG-S5a (trigger-attacks-spec) went back to its worker to merge base, because of conflicts in trigger_spec. Started parser slices FLOW-S0a (flow-spec), XFORM-S1a (setstate-spec, generic transform for Esper Terra), COPY-S1a (copy-spec) and CTRL-S1a (control-spec). Dan wants no card-specific rules; the DH track is in Fable's wave-5 plan.
- 2026-12-05: ANIM-S1a -> PR (no Defined/ValidTgts = Self). MANA-S3b and TRIG-S3b resumed after turn limits.
- 2026-12-05: SBA-S4a -> #58 (base merged, sba_test 15/15). TRIG-S4a sent back: merge base (trigger_spec conflicts after #50 squash) and add OpponentTurn/PlayerTurn. AF-W2 resumed after turn limit.
- 2026-12-05: Combat S4 -> server PR #56 (conflicts with #55 in server_card_effects.h; second to merge takes a base merge). ALT-S1a -> #57. SBA-S4a merged base for CMake conflicts, rebuilding. Dan: avoid card-specific rules; generalize Tom Bombadil / enchantress / Esper Terra client code into the server layers. Fable adds a DH (de-hardcode) section to plan-wave5.md.
- 2026-12-05: Cancel-button test fix -> webatrice#61 (19 -> 3 failures; 2 cardMenus + 1 PlayerBoard characterization still fail, pre-existing). SEAM-S0 sent back to merge base (3 conflicts). WEB-MANA-W1 resumed after turn limit.
- 2026-12-05: Dan: combat damage UI (Combat W3) queued to start after Combat W2 merges, own PR from main.
- 2026-12-05: started SBA-S4a (Counters S4 compute half, G/server_sba.*).
- 2026-12-05: KW-S2a #52, MANA-S3a #53, CR-S2a #54 opened (compute halves; S2b wiring waits for merge).
- 2026-12-05: REPL-S2a (redirect spec, ed5d3cf6f) opened as cockatrice-commander #51. Resolver half held for SEAM-S0 and AF S3.
- 2026-12-05: #45 (server) and webatrice #54 merged; started Combat S4, Combat W2 and the webatrice Cancel-button test fix.
- 2026-12-05: wave 4 batch (plan-wave4-batch.md): 8 slices started, KW-S2a, CR-S2a, CMD-S2a, MANA-S3a, REPL-S2a, TRIG-S3a, WEB-NOTICES, WEB-MANA-W1.
- 2026-12-05 02:32 Antigravity session: reviewed merged server #44 (`docs/rules-design-approach.md`) and opened follow-up docs PR server #48 (`docs/fix-rules-design-approach`) aligning partial spell resolution (`CARD_PARTIALLY_RESOLVED`), two-step proto reservation (`proto-numbers.md` -> `docs/proto-registry.md`), manual-move hooks, `force` vs non-`force` refusals, ephemeral state pruning, undo/flood-cap specifics, and client `ServerPromptDialog` / snapshot wording with the merged codebase.
- 2026-12-05 rules-loop: webatrice #54 merged with main (0c598201). Pre-existing on main 9481019a: 13 cancel-button test failures (Game.seatPrompts, MoveTopUntilDialog) from the Common.action.cancel stub in __test-utils__/renderWithProviders.tsx; fix-up slice on main after #54 merges (it touches that file).
- 2026-12-05 rules-loop: opened #45 Combat S3 (player damage; blocked attackers are MANUAL issues, S4 does blocked combat). Unblocks Combat S4 / webatrice combat W2 after merge.
- 2026-12-05 rules-loop: opened webatrice #54 (combat W1 attackers); main moved during the push, so the worker is merging origin/main into it (no force-push).
- 2026-12-05 rules-loop: #39 mana S2 merged. Opened #44 docs/rules-design-approach.md (design principles for new slices; read it before designing a slice). Combat S3 rebasing again (conflicts with #39); webatrice combat W1 rebasing (Game.tsx conflict).
- 2026-12-05: Opened #43 prompt S2 (Discard/Sacrifice PICK_CARDS). AF S3 sent back to rebase (server_trigger_offers.cpp conflict). Prompt S3+ now unblocked once #43 merges.
- 2026-12-05: Opened #42 EOT buffs (rebased 3e33b3a53, field 22 / notice 39 free, combatKeywordsOf folded in). Shares HOT1/HOT2 with #33/#35/#39.
- 2026-12-05: Usage limit stopped 6 workers; all resumed. Webatrice #44 merged (#47 still clean). Opened #41 ATT-S1.
- 2026-12-05: Opened #36 CM-S1, #37 SEL-S1, #38 KW-S1, #39 mana S2, #40 CMD-S1, webatrice #47 damage UI. EOT buffs sent back to rebase on 3e33b3a53 (5 conflicts) + fold keywords into combatKeywordsOf.
- 2026-12-05: Opened #33 (counters S2 put-counter), #34 (ZONE-S1 parser), #35 (counterspell S1). #33 and #35 share card_effects_test/HOT1, so the second to merge needs a rebase.
- 2026-12-05: CR-S1 parser opened as #32 (combat-restriction, 62ff6d1b0, 19/19 tests). Propaganda-style Target$ unsupported pending a defender-selector parser.
- 2026-12-05: Opened webatrice #45 (prompt dialog W1). Counterspell sent back to rebase over #29. Started webatrice combat W1 (attackers).
- 2026-12-05: #29 merged. Opened #31 (trigger watchers, rebased a118e5abe). Started Combat S3 (cockatrice-combat-s3 / combat-player-damage) and Active face S3 (cockatrice-af-s3 / rules-capabilities). Held Replacement S2 (resolver layer core collides with counters S2, prompt S2, counterspell, EOT buffs in server_card_effects.cpp). Counters S2 and mana S2 rebasing.
- 2026-12-05: #28 and #30 merged (base 16a48998a); trigger-watchers sent back to rebase. Wave 3 plan saved (plan-wave3.md); started 7 parser slices KW-S1, SEL-S1, CR-S1, CM-S1, ATT-S1, ZONE-S1, CMD-S1. Combat S3 and Active face S3 now unblocked.
- 2026-12-05: Dan: always run as many non-colliding slices as possible and plan ahead when the queue runs dry. Started webatrice prompt dialog W1, webatrice creature damage UI, and a fable wave-3 planner. Held: Stack S2 (setActivePlayer overlaps EOT buffs), Prompt S4/S5 (prompt resolver overlaps Prompt S2).
- 2026-12-05: Dan merged #18, #19, #22, #25; commander-rules f31043f90. Opened #28 (active face S2). Started prompt S2, counters S2, trigger slice 2, counterspell S1.
- 2026-12-05: Dan merged #11, #15, #17, #27; commander-rules now 6b5659a55. Active face, EOT buffs, combine workers told to rebase onto it. Stray remote branch trigger-event-queue (9fa6e07e3) recreated by a late push after #27 merged; deleted with Dan OK.
- 2026-12-05 rules-loop: Dan says slices run only the tests for their new functionality (plus proto_numbers_test), not the full ctest. A separate pass fixes breakage on commander-rules after merges.
- 2026-12-05 01:35 rules-loop: Dan merged server #10, #12, #14, #21, #23 and #24. commander-rules is now 842172066. Unblocked: mana S2, stack S2+. Branches cut from 10ecd4bd3 (eot-buffs, active-face, replacement-s0-s1) are being rebased, and #27 is getting a merge of commander-rules.
- 2026-12-05 rules-loop: Dan shelved I-005 (signup lockdown). No code. Config options are documented in issues/I-005.md.
- 2026-12-05 rules-loop: Dan decided I-004 (the commander shows in the deck list, which webatrice #38 already does) and combining server #20 and #26 into one replacement S0+S1 PR (branch replacement-s0-s1).

Newest first. Start each entry with the date, time and who you are.

- 2026-12-05 issue-worker: opened server #21 + webatrice #36 (I-003, field 6 reserved), webatrice #38 (I-004 commander slots). I-005 left open for Decision #4 (question in issues/I-005.md).
- 2026-12-04 23:55 Antigravity issues session: closed GH webatrice#16 (spectating), opened GH webatrice#30 (email signups), and opened verified PRs webatrice #29 (`feat/dfc-flipside-and-details`), webatrice #32 (`fix/app-cachebust-preserve-images`, GH #23 / I-001), server #13 (`fix/smtp-ehlo-and-email-signup`), and webatrice #35 (`fix/email-signup-activation`, GH #30 / I-002 + client `RespRegistrationRequired` fix for GH #24). Logged remaining open issues I-003 (GH #17), I-004 (GH #21), and I-005 (GH #24) in `PLAN.md` + `issues/I-003.md`..`I-005.md` and added Decision #4 for GH #24. Stopping here per Dan's request.
- 2026-12-04 23:45 Antigravity session: opened webatrice PR #28 (`feat/stack-rework`, green on all checks). Added 4 Dan-approved implementation plans (`plan-active-face-and-capabilities.md`, `plan-named-counters-and-eot-buffs.md`, `plan-stack-effects-and-abilities.md`, `plan-webatrice-ux-polish.md`) and reserved their proto numbers in `proto-numbers.md`. Heads-up for other sessions: (1) `plan-stack-priority.md` §3 still mentions 1310/2030/20/field-10 and `plan-target-highlighting.md` mentions 1303 — always use `proto-numbers.md` (1320/2040/23/21-25 and 1304); (2) consider wiring trigger-types slice 5 Attacks offers directly to `Command_ConfirmCombat(ATTACKERS)` instead of a separate `AttrAttacking` client action.
- 2026-12-04 rules-loop session: created this shared doc. The plan files and proto-numbers.md moved here from a session scratchpad. Webatrice #25 had already merged while still using notice 13; webatrice #33 moves it to 14 and should merge together with server #9.

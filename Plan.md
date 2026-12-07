# Cockatrice rules: shared plan (started 2026-12-04)

This is the shared coordination doc for every Claude session and agent working on the Cockatrice rules. Read it before starting work and update it when you start, finish or change direction.

- **Server:** DanFLewis/cockatrice-commander. PRs go into `commander-rules`; local checkout `C:\Users\Dan\projects\cockatrice`.
- **Client:** DanFLewis/webatrice. PRs go into `main`; local checkout `C:\Users\Dan\projects\webatrice`.
- **Plans:** everything lives in `C:\Users\Dan\projects\cockatrice-plans\`. Each `plan-*.md` / `design-*.md` file is one design.
- **Protocol numbers:** `proto-numbers.md` in `C:\Users\Dan\projects\cockatrice-plans\`.
- **PR & coverage truth:** GitHub PRs/Issues are the source of truth for open and merged work; `deck-audit.md` and `docs/forge-coverage.md` (refreshed at each wave boundary) are the source of truth for coverage rankings.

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
9. **Green baselines & push-only coalesced CI.** Never normalize red tests on `main` / `commander-rules`. Per-PR verification is local (`verify.sh` / `test:scenarios`), while GitHub Actions runs coalesced post-merge `push`-only checks (`server-tests.yml` on `commander-rules`, `web-tests.yml` on `main`, `cancel-in-progress: true`). Inherited upstream workflows (`desktop-build.yml`, `codeql.yml`, `desktop-lint.yml`, `documentation-build.yml`, `translations-*`, upstream `webatrice` `ci.yml`) stay muted to `workflow_dispatch:` only.
10. **State lifecycle checklist.** Any server PR that adds fields to `Server_Card` or `Server_Game` must include a 1-line check in the PR body: cleared on zone change? serialized on reconnect? reverted on undo?
11. **Centralized state mutators.** Route core server transitions (`setCardTapped`, `moveCard`, `modifyCounters`, `dealDamage`, `changeLife`) through single authoritative helpers that emit triggers, run replacements, and record undo rather than duplicating hooks per call site.
12. **No single-API filler slices.** New server slices must come from top items in a refreshed `deck-audit.md` or live-play bug reports; no low-frequency filler APIs as wave leaders or fillers.
13. **GitHub is the source of truth for PRs.** Do not manually mirror open/merged PR tables in `Plan.md`. Keep `Plan.md` under ~20 KB by periodically archiving old `## Log` entries into dated archive pages.
14. **Local resource budget (20 cores / 32 GB RAM).** Route all C++ configures/builds/compiling `ctest` runs through `bash C:/Users/Dan/projects/cockatrice-plans/build-slot.sh` (6 half-slots = 12 max jobs + memory guard: `--light` / `-j 2` for warm incremental partial builds, `--heavy` / `-j 4` for cold/proto/server builds), reuse `recycle-worktree.sh`, and build only targeted `--target`s. Route Webatrice `vitest` / `vite build` / `tsc` / `playwright` runs through `bash C:/Users/Dan/projects/cockatrice-plans/web-slot.sh` (2 slots; `--exclusive` for Playwright) and pass `--maxWorkers=3` (or `2` for single-spec runs) to Vitest instead of the 75%/15-worker default. Periodically run `clean-builds.sh` to trim stale merged build folders.

## Claims

| Who | Branch / worktree | Area / files | Since |
|---|---|---|---|
| rules-loop session (Opus) and its workers | active wave worktrees | see `wave7-plan.md` and `wave6s-status.md` | 2026-12-04 |
| PR-SWEEP (tasogare-digitalily's session) | review worktree `cockatrice-commander-saga-creature` (review-<n> branches) | reviewing and merging open PRs on both repos in the plan's merge order; pushes only merge-with-base and review fixes to PR branches | 2026-12-05 |
| combat-ux (CBX-W1/W2) | webatrice #165 combat-ux-w2 (`webatrice-combat-ux-w2`; #164 merged) | components/combat/, hooks/useCombatPick.ts, combatPickStore.ts, useSeatDnd.ts (one guard); remove this row when #165 merges | 2026-12-05 |
| counters-ux orchestrator (Opus) and worker | webatrice ctr-w1 (`webatrice-ctr-w1`, PR #167) | CTR-W1 (plan-counters-ux.md): SeatCard/counterRegistry.ts, CounterToken.tsx, counter block of SeatCard.tsx | 2026-12-05 |
| counters-ux orchestrator (Opus) and worker | server ctr-s1 (`cockatrice-ctr-s1`) | CTR-S1: CANONICAL_COUNTERS in server_card.cpp, server_card_counter_test.cpp | 2026-12-05 |

## Active Wave & Direction (Wave 7A / 7B)

Open/merged PR tracking lives directly on GitHub (`DanFLewis/cockatrice-commander`, `DanFLewis/webatrice`). Active wave plan: `C:\Users\Dan\projects\cockatrice-plans\wave7-plan.md`.

### Wave 7A — Stabilize, Verify & Carve (gate before new Wave 7 feature waves)
1. **Drain current in-flight PRs:** Land open high-value PRs (`VALAKUT-PROMPT` #246/#166, `TAPS-TRIGGER` #247, `TRIG-CTX-a` #256, `ACTIVATION-ZONE` #255, `CHOICE-APIS` #257, `TEST-NOPOPUP` #258, `VERIFY-S1` #259, `VERIFY-S2` #168, `Combat UX` #165, `Counters UX` #167). Park or only-merge-if-clean lower-priority 6s fillers (`AMASS-PROTECT` #252, `CHANGE-TARGETS` #253, `MULTIPLY-COUNTER` #251).
2. **Green baselines & push-only CI (`BASELINE-GREEN`, `FAST-SERVER-CI`, CI mute PRs):** Fix the 3 known red baselines (`TEST-FIX` #265 on `commander-rules`; update or replace obsolete upstream UI assertions in `PlayerBoard.characterization.spec` and `Game.*.spec` on `webatrice/main` with Commander UX / `test:scenarios`). Mute inherited upstream workflows to `workflow_dispatch:` only (`cockatrice-commander` #272, `webatrice` #176) and run coalesced post-merge `push`-only checks (`server-tests.yml` #270 on `commander-rules`, `web-tests.yml` #176 on `main`, `cancel-in-progress: true`).
3. **Structural carve (`RESOLVER-SPLIT`, `STATIC-SEAM`, `MUTATION-HOOKS`, `CARD-STATE-LIFECYCLE`):** Pull `RESOLVER-SPLIT` (`server_card_effects.cpp`, 246 KB) and `STATIC-SEAM` (`script_support.cpp` `checkStatic`) ahead of `IMPULSE`, `BLINK`, `TRIG-COND`, and `GRANTED-ABILITIES`. Pair with single authoritative server mutators (`setCardTapped`, `moveCard`, `modifyCounters`, `dealDamage`, `changeLife`) so trigger emission, replacement checks, and undo hooks live centrally rather than per call site, plus `CARD-STATE-LIFECYCLE` (group per-card rules/trigger fields on `Server_Card` into a `CardRulesState` sub-struct with `resetOnZoneChange()`, `fillInfo(ServerInfo_Card *)`, and `snapshot()` / `restore()`, and unify reconnect/state-snapshot assembly in `server_game.cpp` into one `fillRulesGameState()` helper, removing split `activationCounts` cleanup at `server_game.cpp:1180` and duplicate `pending_prompt` filling at `server_game.cpp:477` / `:2668`).
4. **Verification invariants (`VERIFY-S1` + `VERIFY-S3`):** Extend `scenario_runner` with reconnect snapshot parity (`Event_GameStateChanged` serialization round-trip) and undo round-trip checks on key steps. Complete `VERIFY-S3` (stamped shared `servatrice`, real-card mode, real-pointer Playwright drag smoke).
5. **Wave-boundary sync (`WAVE-SYNC`):** Run `AUDIT-REFRESH` + `COV-REGEN`, bump `vendor/cockatrice` in `webatrice` (pinned at #227), and rebuild the stamped shared `servatrice` binary.

### Wave 7B — High-Impact Deck Plumbing + Live-Play UX (~50/50 server/client rebalance)
- **Server (deck-weighted plumbing on split handlers):** `IMPULSE` (Effect-hosted `MayPlay`), `TRIG-COND`, `TRIG-CTX-b`, `BLINK`, then `GRANTED-ABILITIES` / `PLAYER-SUBJECTS` / designed `I-009` & `Phasing` ranked from refreshed `deck-audit.md`. Every slice carries real-card scenarios and the State Lifecycle PR checklist.
- **Webatrice (4-player Commander play loop polish):** `Combat UX` W3–W5 + **Unified Board Interaction Mode** (extract one discriminated interaction-mode state `idle | targeting | declaring-attackers | declaring-blockers | prompt` replacing ad-hoc precedence guards across `usePendingTarget`, `useCombatPick`, and `useSeatDnd`, and consolidate combat confirm controls into `ActionRail`), `Counters UX` W2–W5, `ActionRail`, `ServerPromptDialog` polish, fix `AUTOPASS-FIX` draw-step trigger hang, and address live-play bugs filed via the in-game Report Issue button.

## Plans written, slices still queued

Active planning and design docs in `C:\Users\Dan\projects\cockatrice-plans\` (earlier completed subsystem `plan-*.md` files remain there for reference):
- **Active wave & priorities:** `wave7-plan.md`, `fable-priorities-2026-12-05.md`, `fable-local-verification-2026-12-05.md`.
- **Webatrice UX:** `plan-combat-ux.md` (CBX-W3–W5), `plan-counters-ux.md` (CTR-W2–W5, CTR-S1), `plan-webatrice-ux-polish.md` (`ActionRail`, `SharedStackPanel`, hover/auto-aim, `PermanentActionBar`, replay scrubbing).
- **Design-first server work:** `design-i009-tgtzone-stack.md` (`TgtZone$ Stack` spells off stack + undo), `design-phasing.md` (`api:Phases` phased-out state), `design-4p-simulator.md` (`SIM-S0..S3`: 4P `scenario_runner` + headless protocol-only `sim_runner` with committed Tier A synthetic + Tier B real-card test decks, strict mana tapping, 6-point invariant oracle, and 4 repeatable test suites), `design-priority-decks.md` (`PRIORITY-DECKS-S1`, `PRIORITY-DECKS-W1`, `PRIORITY-DECKS-S2`: community deck submission from Webatrice Deck Editor & GitHub Issue form into `docs/priority-decks/` feeding `deck-audit.md`).
- **Queued Wave 8+ (after `STATIC-SEAM` + `RESOLVER-SPLIT` + short design docs):** `GRANTED-ABILITIES` (Continuous `AddAbility` / `AddTrigger`), `PLAYER-SUBJECTS` (unified player-valued `Defined$` / `ValidTgts$`), `LKI-PAID` (`RememberSacrificed` / LKI values).

## Decisions for you

1. **Enter-tapped on manual moves:** decided yes (2026-12-04). Replacement S1 will apply it once #9 merges.
2. **Passive highlighting mode:** decided (2026-12-04): limit it to hovering. Highlight legal targets only while aiming and while hovering a spell on the shared stack. Nothing lights up just because a spell is on the stack.
3. **Trigger flood cap:** decided yes (2026-12-04). A soft cap of about 25 offers per command and 50 pending per player, both configurable, with notice 35 TRIGGER_FLOOD_CAPPED: "N additional triggers omitted; resolve manually". It lands in trigger-types slice 1.
4. **Account registration lockdown model (GH webatrice#24 / I-005):** pending. Servatrice already supports `method=sql` + `regonly=true` with either (a) closed registration (`registration/enabled=false`), (b) manual moderator activation (`requireemailactivation=true` + `enableinternalsmtpclient=false` + `Command_ForceActivateUser`), or (c) `emailproviderwhitelist`. Decide whether one of those configs is enough (client `RespRegistrationRequired` display is already fixed in PR #35) or if you want an optional `[registration] invite_code` field added to server + `RegisterForm`.
5. **Combat UX: hide blocks until every defender confirms?** pending (2026-12-05). Today blocks show to everyone as they are made, which matches the rules. Hiding them needs a server change. Recommendation: keep them visible.
6. **Counters: canonical ids for keyword counters (CTR-S1):** decided yes (2026-12-05, Dan: "do it"). Ids 111-125 for the 15 CR 122.1b keyword counters; in progress on branch ctr-s1.

## Issues (bugs and fixes; one line each, oldest first)

Format, so `plan.sh issues` can filter it. Keep it one line; put long details in `issues/<id>.md`:

`- [open] I-001 server|webatrice: short title. Details. Reported by <who> <date>.`

Change only the tag as it moves: `[open]` -> `[claimed: <who>, <branch>]` -> `[pr: <url>]` -> `[fixed]`. Never reuse an id.

- [pr: https://github.com/DanFLewis/webatrice/pull/32] I-001 webatrice: improve app cachebusting on deploys without busting cached card images (GH webatrice#23). Versioned app/SW cachebusting while preserving `card-images` caches. Reported by Dan 2026-12-04.
- [pr: https://github.com/DanFLewis/webatrice/pull/35, https://github.com/DanFLewis/cockatrice-commander/pull/13] I-002 server|webatrice: email signups not working at all (GH webatrice#30). Moved activation dialog state to external `activationAttempt` store to survive `SessionScope` remounts; fixed `QxtSmtp` RFC 5321 EHLO/HELO and STARTTLS `acceptallcerts`. Reported by Dan 2026-12-04.
- [merged server #21 2026-12-05; webatrice #36 open: https://github.com/DanFLewis/cockatrice-commander/pull/21, https://github.com/DanFLewis/webatrice/pull/36] I-003 server|webatrice: Create Game with "Automate card effects" fails without explanation when server has no Forge cardsfolder (GH webatrice#17). Advertise `supports_card_effect_automation` in `Event_ServerIdentification` (field 6, not `ServerOptions` enum), add `--forge-cardsfolder` to `servatrice/dev`, handle `RespFunctionNotAllowed` in `CommandFailureNotices.tsx`, and disable toggle in `CreateGameDialog.tsx`. Details in `issues/I-003.md`. Reported by Dan 2026-12-04.
- [pr: https://github.com/DanFLewis/webatrice/pull/38] I-004 webatrice: add a dedicated Commander slot to decklists (GH webatrice#21). Dedicated Commander + Partner slot bar at top of `DeckMainPane` with quick search/swap picker, preserving `.cod` `isCommander` storage. Details in `issues/I-004.md`. Reported by Dan 2026-12-04.
- [shelved: Dan 2026-12-05, no lockdown for now; config-only options 1-3 in issues/I-005.md if signups become a problem] I-005 server|webatrice: restrict account creation and login to prevent random signups (GH webatrice#24). Client `RespRegistrationRequired` display fixed in webatrice PR #35; awaiting Decision #4 on server lockdown model (existing Servatrice SQL/regonly config vs optional invite code). Details in `issues/I-005.md`. Reported by Dan 2026-12-04.
- [fixed] I-006 server|webatrice: Pinnacle Monk // Mystic Peak misbehaves when played as Mystic Peak (MDFC back face). Merged server https://github.com/DanFLewis/cockatrice-commander/pull/242 (combat reads active face) + webatrice https://github.com/DanFLewis/webatrice/pull/162 (cast gate honours `active_face`: land = no cost, no stack); back-face shock replacement (`Moved -> Tap UnlessCost PayLife<3>`) stays manual. Reported by Dan 2026-12-05.
- [open] I-007 server: Heartwood token (Forge tokenscripts/rg_a_heartwood.txt, used by Aerid Konstrari, Hungering Puppetbeast, Tenured Tethermage and the Soul Tether cards) must reach the server. No code change: servatrice reads token scripts from the Forge checkout once at startup (servatrice.cpp initServer), and the script landed in Forge ddaa5a06 on 2026-12-04, so a server whose forge checkout is older needs `git pull` in forge-cards (tokenscripts must be in the sparse checkout) and a servatrice restart. Scripts are never vendored. Clients also need a Heartwood token in their card database to show the art. Reported by Dan 2026-12-05. Agents: do not claim (Dan 2026-12-05).
- [pr: https://github.com/DanFLewis/cockatrice-commander/pull/243] I-008 server: tutors, fetches and digs refused with "a card in the library can't be checked against X; search by hand" when any one library card had no readable script. Root cause: "Front // Back" deck names of adventure/omen/prepare cards (11), a CopyFaceFrom back face (1), split cards/Rooms resolving to no face (7); all fixed in CardScriptLibrary/factsOf, plus accent/quote folding. Handlers now offer unchecked cards marked "(not checked)" (DigUntil asks per card); a search refuses only when >1/4 of the library is unchecked. Reported by Dan 2026-12-05.
- [pr: https://github.com/DanFLewis/cockatrice-commander/pull/299] I-009 server: TgtZone$ Stack targets (Sink into Stupor, Venser, Unsubstantiate, Mindbreak Trap, Aven Interrupter, Reprieve, Hullbreaker Horror, Commit // Memory) stay manual: ChangeZone with Origin$ Stack needs spells moved off the stack (to hand, library position, exile) with no resolve of the spell, spell-vs-ability selectors (TargetType$ Spell, inZoneStack), and undo; this needs its own design, not the graveyard path from TGTZONE (#244). Also still manual: Play.TgtZone (Conduit of Worlds, Chandra Acolyte of Flame), Clone.TgtZone (Shifting Woodland), Effect.TgtZone (Hidden Retreat). Reported by tgtzone slice 2026-12-05.

## Log
- Resumed SUBMIT-DB (#349 merged w/ follow-ups), LOCK-TOKEN-SCRIPT, PUMP-DEFINED; #355 ready (static 793->707); #354 rerunning; started COUNT-EXPR, TRIG-DAMAGE-ONCE
- 2026-12-06 MANUAL-TOKEN-TYPES: cockatrice-commander#361 (token-script lookup + Command_CreateToken.types) & webatrice#225 (Types field + relatedCardActions wiring); server + web unit tests verified.
- 2026-12-06 TOKEN-OWNER: PR https://github.com/DanFLewis/cockatrice-commander/pull/359 (e6cecd5b8) wires TokenOwner$ via PlayerSpec/resolvePlayers (unlocks Aerid ETB+dies TriggeredCardController) and skips uncomputable Pump links as CARD_PARTIALLY_RESOLVED when earlier links already ran (so Aerid {6} still makes Heartwood); card_script 102/102, card_effects 277/277, issue_sweep 8/8, token_etb 5/5, forge_coverage, proto_numbers pass
- Usage limit hit (resets 18:10 CT). Resume: SUBMIT-DB af42d35f, LOCK-TOKEN-SCRIPT a7227147, PUMP-DEFINED #357 a3e8b994; then trigger-gap + CountExpr slices
- 2026-12-06 PR-WATCH 2223-Z: webatrice #215 single Report a bug entry merged c3ce1952f (lint fix 4aaa9a19d).
- 2026-12-06 PR-WATCH 2223-Z: webatrice #214 bug report to server merged 8b7a03ae9; proto overlay removed (vendor carries #323/#330).
- 2026-12-06 PR-WATCH 2223-Z: webatrice #213 DECK-SYNC merged a3be9367a (main already pinned 55059a109 = server #330; tests green).
- PUMP-DEFINED: PR #357 (stacked on #347), pump_defined/defined_spec/deck_audit pass
- CAST-RESTRICT: PR #354 ready, cast_restrict_test 6/6, forge_coverage unnamed=3 preexisting
- 2026-12-06 PR-WATCH 2223-K: TriggerDamageDone.ShapesTheServerCannotJudgeNameTheirReason passes at d1e21d0cf locally and passed in run 47708842531; no fix needed. That run's 8 real failures (TriggerSpec.Watcher..., SbaTest, ZoneEffect, EffectStatic, Discover, AttachSpecEquip, ReplacementRedirect x2) are unowned here.
- UNDO-FIX-4 #350 ready: undo_fidelity, combat_damage, combat, combat_triggers, damage_done_offers all pass
- PR-WATCH 2223-I: merged #340 (d1e21d0cf); held #338 behind #335, #336/#337/#342 behind #334 (Dan: pull script vs SUBMIT-DB)
- COST-COND #356 ready: IsPresent 28, CheckSVar 17, ValidTarget 37+10 cleared; amount:X 39 (CountExpr gaps) queued
- COMBAT-COND: PR #355 ready, CantAttack 47->12, CantBlockBy 52->35, tests pass
- COST-COND: PR https://github.com/DanFLewis/cockatrice-commander/pull/356, cost tests pass, 4 codes cleared
- GAP-QUEUE-2 #358 ready, supersedes #336; merge after #334 and #335; tests green
- GAP-QUEUE-2: PR #358 (supersedes #336), submission_queue 22, gap_queue 8, gap_log 5, py 17 pass
- UNDO-FIX-4 #350: combat issue undo, redo trigger id reuse, Izzet Charm was probe bug; 6 sim seeds pass; gtests pending
- PUTCOUNTER-NUM #353 done: card_effects 278 pass, Ruinous Intrusion + Astarion's Thirst full, undo and automation-off checked
- COST-COND #356 and CAST-RESTRICT #354 still draft; agents finishing builds/tests at -j2
- PUTCOUNTER-NUM: PR #353, card_script/card_effects/deck_audit tests; no movecard scenario yet
- #351 CHANGEZONE-NUM done: Last March, Ghalta, Oreskos Explorer now full. Known stale test on base: zone_effect TgtZoneMatchingOriginIsAutomated (I-009 accepts Origin Stack)
- Shelved: schemes (SetInMotion) and contraptions (CrankContraption) until the end or a deck/request needs them (Dan)
- GIFT #347 ready (4 Gift cards lose gift reasons); web #220 re-verified after repin; #351 CHANGEZONE-NUM + #350 UNDO-FIX-4 finishing tests
- GIFT #347: server half pushed (giftPromisedTo, cast-time pick, GiftAbility first); gift_test 6 pass; no card to full (LockTokenScript/Pump)
- WEB-SUBMISSIONS-PAGE: PR #220 (base web-bug-report), deck+report pages, list/ack cmds; tsc+vitest targeted pass; needs server #349
- Static-veto wave: COMBAT-COND, CAST-RESTRICT, COST-COND started against the 793-face (static) sole-blocker group
- WEB-FEATURES: PR https://github.com/DanFLewis/webatrice/pull/219, +hashed_password_login; challenge_response_auth (scrypt) left as gap; specs+tsc pass
- tick: #325/#326/#330/#339/#344 merged; conflict-fix worker on #331/#333/#336 + web#213; started PUTCOUNTER-NUM, CHANGEZONE-NUM
- UNDO-FIX-4 PR #350 (base sim-undo-hard): fixed undo-resolve-trigger-lost (graveyard-origin targets); left izzet-charm, redo ids, combat issues, Condemn
- 2026-12-06 PR-WATCH: #330 DECK-SYNC merged 55059a109 (rebased after #323; fetcher test 17/17)
- 2026-12-06 PR-WATCH: #329 SIM-S2 held: SIM_SUITE3 ProbeUndoTierB seeds 2,3 hang (60-action cap); rebased to 884fa9724
- 2026-12-06 PR-WATCH: #325 CHARM-NUM merged 83ea74650; #326 EVENT-CARD-AMOUNTS merged 3d7278986 (own commits cherry-picked)
- 2026-12-06 PR-WATCH: #323 SUBMIT-QUEUE merged b9199509a (rebased; submission_queue_test 20/20); webatrice #212 pin needs re-pointing
- SUBMIT-DB: PR #349 (base gap-triage), DB table, public list, mod ack; sqlite+gap tests, proto check, triage pass
- GIFT: draft PR #347 rules layer only; server cast-time promise, test, undo not done
- 2026-12-06 PR-WATCH: web #213 held on server #330 (DECK-SYNC open); base retargeted to main, lint fix 803702ea3, checks pass on local rebase
- 2026-12-06 PR-WATCH: web #212 merged (d00367693) after server #323 (b9199509a); vendor re-pointed, rebased, lint fix, decks tests pass
- web #213: merged lint commit from web-deck-submit (5 conflicts, kept both sides), tsc clean, deck tests pass; #343 #344 #345 up; UNDO-FIX-4, SIM-HANG-60, GIFT started
- TARGET-DAMAGE-SOURCE: PR #346 (incl #332), Archdruid/Backlash/Stump Stomp full; 4 targets pass; Contest/Chandra blocked
- WEB-STACK-MERGE: #212-#214 merged with main after #210
- TARGETS-MANY: PR https://github.com/DanFLewis/cockatrice-commander/pull/345, targets_many 9, multi_targets, kicker, card_script, coverage ok
- REDUCE-COST: PR #344, cost_change_test 11 pass incl real Otawara, forge_coverage_test pass
- SIM-UNDO-HARD: PR #343 (base sim-s2), 3 XFAILs hard; probe finds 5 new undo/hang repros listed, sim tests 6 pass
- WEB-REPORT-ONE: all report entries in-app
- tick: merged #322 #323 #324 #327 #341, web #210; retargeted #334 #336 to commander-rules; GAP-LOG-3 is #342; WEB-STACK-MERGE fixing #212 conflict
- GAP-LOG-3: PR #342 (base gap-triage), quiet probes, deck/player keys, reason codes; gap_guard/log/queue/activate/card_script+py pass
- Dan: pipeline flag not needed; issue/gap reporting stays on, 2nd public page kept; WEB-ISSUE-FLAG cancelled
- Dan: issue/gap reports on a 2nd public page; whole non-GitHub issue pipeline behind code flag, off; decks unaffected. SUBMIT-DB + WEB-ISSUE-FLAG(#214)
- Dan: web page = deck submissions only for now; public List returns decks only, issue/gap kinds moderator-only; told SUBMIT-DB
- COV-REGEN8 #341 merged 9d8d562cc: 17846 faces (50.3%) with anything automated, 18257/36319 abilities
- Dan: hold WEB-REPORT-ONE (webatrice #215, merged report entries); PR set to draft, no follow-up on report entries
- Dan: submissions page viewable to all; List -> SessionCommand (any user), Ack stays moderator-only; told SUBMIT-DB
- PRs #339 ADD-KEYWORD, #340 DRAW-NUMCARDS up; started TARGETS-MANY, ATTACK-ONE-TARGET, REDUCE-COST audit slices
- DRAW-NUMCARDS: PR https://github.com/DanFLewis/cockatrice-commander/pull/340, draw_numcards_test+expr_eval_test pass; stacks #326,#327
- ADD-KEYWORD: PR https://github.com/DanFLewis/cockatrice-commander/pull/339, keyword_grant_test + keyword_statics_test pass
- owner asked: submissions to DB + moderator web page, no local secrets; SUBMIT-DB started on #337; web page slice next; #334 pull script to be removed
- WEB-REPORT-ONE: PR https://github.com/DanFLewis/webatrice/pull/215, 255 tests in 23 files pass, tsc+i18n clean
- GAP-LOG-2: PR #338 (on #335), amount/pick/manual gaps + guard test; gap_guard/gap_log/activate_ability/card_script pass
- 2026-12-06 PR-WATCH: #323 DECK-SUBMIT held: SUBMIT-QUEUE still being pushed (20:52Z); released
- 2026-12-06 PR-WATCH: #324 EXPR-GREATEST-POWER merged 090babf8a after #318; dropped its commits (expr_eval, valid_selector, card_effects, forge_coverage pass)
- 2026-12-06 PR-WATCH: #322 SIM-S1 merged 509a2baf6 (sim_runner 6/6)
- 2026-12-06 PR-WATCH: #321 PRIORITY-DECKS seed tier merged 9a6261607 (deck_audit_driver 9/9, scripts 30/30)
- GAP-TRIAGE: PR https://github.com/DanFLewis/cockatrice-commander/pull/337 (base gap-queue), 9 python tests pass
- GAP-QUEUE: PR https://github.com/DanFLewis/cockatrice-commander/pull/336, gap_queue/submission_queue/gap_log tests + py pass
- WEB-BUG-REPORT: PR https://github.com/DanFLewis/webatrice/pull/214, sockatrice+dialog+deck+menu specs, tsc+i18n ok
- tick: #318/#319/#316 merged, webatrice #208 merged; started DRAW-NUMCARDS, ADD-KEYWORD; 5 workers still running
- WEB-DECK-SYNC: PR https://github.com/DanFLewis/webatrice/pull/213 (base web-deck-submit), 253 specs, tsc+i18n ok; needs #212, server #330
- GAP-LOG: PR #335, gap_log_test 5/5; recorder+file sink, hooks at resolve/activate/mana/trigger/selector
- PULL-SCRIPT: PR https://github.com/DanFLewis/cockatrice-commander/pull/334 (base deck-submit), 12 python tests
- UNDO-FIDELITY: PR #333 undo restores spell arrows, trigger ids, slots; undo_fidelity+4 tests pass
- DAMAGE-SOURCE: PR https://github.com/DanFLewis/cockatrice-commander/pull/332, damage_source_test 6 + card_script_test pass
- TRIGGERED-CARD-DEFINED: PR #331 (stacks #326), event_triggers 32, card_script 101, forge_coverage pass
- DECK-SYNC: PR https://github.com/DanFLewis/cockatrice-commander/pull/330, external_deck_fetcher_test 17/17, servatrice builds
- 2026-12-06 PR-WATCH 2023-X: web#212 held, waits for server #323 DECK-SUBMIT
- 2026-12-06 PR-WATCH 2023-X: web#208 WEB-FREEFORM-FLAG merged 194266485 (vendor d7ccc14f1, command port fix)
- 2026-12-06 PR-WATCH 2023-X: web#204 WEB-ISSUES-3 merged 3f8dbf7b1 (rebased off #203, vendor d7ccc14f1)
- 2026-12-06 PR-WATCH 2023-X: web#211 SIM-S3 merged 62964ecdc (4p rules-e2e 2/2)
- 2026-12-06 PR-WATCH 2023-X: web#209 WEB-CLIENT-FEATURE merged 6dcc96988 (commander_rules_v1 advertised)
- SUBMIT-QUEUE: PR #323 reworked (file queue, issue reports, admin list/ack); submission_queue_test 20/20, proto OK
- 2026-12-06 PR-WATCH: merged #319 DISCOVER as 3e6c68c4e (discover 7/7); coverage moved, COV-REGEN due
- 2026-12-06 PR-WATCH: merged #318 EXPR-AMOUNTS Dig DigNum as b426d5d03 (library_look 12/12)
- 2026-12-06 PR-WATCH: merged #316 PHASE-CHECKSVAR as d61ecbf49 (phase_triggers 21/21)
- 2026-12-06 PR-WATCH: merged #320 CLIENT-GATE as f6bd0f922 (gate tests 3/3); webatrice #209 must deploy first
- tick: #321/#320/#317/#315 merged; web#209/#211 merged; started TRIGGERED-CARD-DEFINED, DAMAGE-SOURCE; running SUBMIT-QUEUE, UNDO-FIDELITY, GAP-LOG
- WEB-DECK-SUBMIT: PR 212 follow-up, loaded deck prefill, 28 specs green, tsc clean
- SIM-S2: PR #329 (incl #322), probe-undo/adversarial/telemetry, TierA 1-3 + B1 pass, 3 XFAILs
- PR-WATCH 1913-A: #328 COV-REGEN7 merged d4b4c8408 (49.0% faces automated)
- PR-WATCH 1913-A: #299 I009-STACK merged 59880ba76 (NoticeType 68)
- DESTROYALL-COLOR: PR #327, positive colour/Colorless in ValidSelector; card_effects, card_script, valid_selector tests pass
- EVENT-CARD-AMOUNTS: PR https://github.com/DanFLewis/cockatrice-commander/pull/326, event_triggers 28, card_effects 273, expr_eval 13 pass
- CHARM-NUM: PR #325, CharmNum/MinCharmNum expressions + multi-mode; charm_num_test 6, card_effects_test 272 pass
- 2026-12-06 PR-WATCH: merged #317 DESTROYALL-DIES (434539c07); scenarios 18, event_triggers 24, card_effects 272, phase_triggers 18 pass.
- 2026-12-06 PR-WATCH: merged #315 CMDR-DAMAGE-LOSS (77c45f50c); scenario_runner 16 pass.
- PR-WATCH 1913-B: merged #304 REANIMATE-LKI (b490a812) without #299's commits; lki 7/7
- PR-WATCH 1913-B: merged #308 COLORS-AMONG (b7b45f23); eachcolor 7/7, expr 10/10
- 2026-12-06 PR-WATCH: merged #313 DOUBLE-TOKEN (2d4683032); double_token 9, fixed_tokens 7, replacement_spec 12 pass.
- tick: started EVENT-CARD-AMOUNTS, DESTROYALL-COLOR, CHARM-NUM; running SIM-S2, SEED-TIER vote split. New PRs #323 #324 web#211 #212
- 2026-12-06 PR-WATCH: merged #312 LAND-PLAYS (ed902add2); effect_static 20, play_permission 8 pass.
- PR-WATCH 1913-B: merged #306 SAGA-ZERO (b04a22ff); saga 33/33
- PR-WATCH 1913-A: #300 DAMAGE-AMOUNT merged 334639be4 (tests + DamageDoneOnce stays manual)
- PR-WATCH 1913-B: merged #305 DEVOUR (ec7312ef) +phasing guard; devour 8/8
- PR-WATCH 1913-A: #302 PLAYER-SUBJECTS S2 merged 8198da301 (own 4 commits only)
- WEB-DECK-SUBMIT: PR https://github.com/DanFLewis/webatrice/pull/212, vitest 78 pass, tsc clean; needs server #323
- PR-WATCH (1913-B): merged #303 COST-PAID-LKI as c51661cb (rebased off #297, count_expr conflict with TRIG-CTX-b resolved, phased-out sac-cost guard c602483b)
- 2026-12-06 PR-WATCH 1913-W: webatrice #203 merged (3adfe77c5; vendor -> commander-rules d7ccc14f1)
- 2026-12-06 PR-WATCH 1913-W: webatrice #206 merged (0a16c4918; i18n key-map fix)
- 2026-12-06 PR-WATCH 1913-W: webatrice #205 merged (d6d8a5554; no server dep; isFieldFreeform not wired yet)
- 2026-12-06 PR-WATCH 1913-W: webatrice #207 merged (e62968ae2; fixed backspace-char regex)
- EXPR-GREATEST-POWER: PR https://github.com/DanFLewis/cockatrice-commander/pull/324, expr_eval 13, card_effects 273, coverage pass
- PR-WATCH (1913-B): merged #297 LKI-PAID as 25b24cc5 (lki_paid_test 5/5)
- PR-WATCH 1913-A: #296 PLAYER-SUBJECTS S1 merged f8be68fc2
- DECK-SUBMIT: PR #323, ext 1039/1110, submitter 10 + py push 6 + sync 20 tests pass
- SIM-S3: webatrice #211 (4p combat+reconnect e2e). e2e server stale vs vendor pin: run refresh-server.sh. combat-ux stacked-corner click fails (pre-existing)
- SIM-S3: PR https://github.com/DanFLewis/webatrice/pull/211, 4p-combat-and-prompt + 4p-reconnect pass locally (unstamped server)
- PR-WATCH 1913-A: #301 GRANTED-ABILITIES S2 merged 794f0b9ab (phasing exists() moved into ContinuousWalk)
- 2026-12-06 PR-WATCH (1913-C): merged #310 SIM-S0 as e6c989a8 (scenario_runner 16/16, 2 XFAIL: DestroyAll dies triggers, commander-damage loss)
- 2026-12-06 PR-WATCH (1913-C): merged #311 FREEFORM-PROP as d7ccc14f (reconnect_test 5/5, proto numbers OK); webatrice #205 can pin d7ccc14f
- 2026-12-06 PR-WATCH (1913-C): merged #307 PRIORITY-DECKS-S2 as c09e4723 (fixed ' / ' partner dedupe, dropped .pyc; unittest 16/16)
- 2026-12-06 PR-WATCH (1913-C): merged #309 PRIORITY-DECKS-S1 as db3ad1b8 (deck_audit_driver 5/5; 13 seed files have bad commander headers, noted on PR)
- tick: SEED-TIER resumed for vote split (#321); SIM-S1, EXPR-GREATEST-POWER, SIM-S3, DECK-SUBMIT still running
- PR-WATCH (1913-B): merged #298 PHASING as 009921e8 (phasing_test 11/11, proto_numbers, forge_coverage pass)
- SIM-S1: PR #322 (bot sim, Tier A 3/3; Tier B running with local cardsfolder). Also open: #318 #319 #320 #321
- SIM-S1: PR https://github.com/DanFLewis/cockatrice-commander/pull/322, sim_runner TierA seeds 1-3 pass, TierB skipped (no FORGE_CARDSFOLDER)
- PRIORITY-DECKS-SEED-TIER: PR #321 (follows #309), deck_audit_driver 7/7, converter py tests 14/14
- CLIENT-GATE: PR https://github.com/DanFLewis/cockatrice-commander/pull/320, server_commander_client_gate_test 3/3
- DISCOVER: PR https://github.com/DanFLewis/cockatrice-commander/pull/319, discover_test 7/7 incl real cards
- WEB-CLIENT-FEATURE: PR https://github.com/DanFLewis/webatrice/pull/209, clientConfig+room specs pass
- PR-WATCH 1913-A: merged #295 GRANTED-ABILITIES S1 (62e3ad3d5); ability_grant_test 11/11
- EXPR-AMOUNTS: PR https://github.com/DanFLewis/cockatrice-commander/pull/318, library_look 12/12, card_script 100, forge_coverage
- WEB-FREEFORM-FLAG: PR https://github.com/DanFLewis/webatrice/pull/208, selector/command/menu/Battlefield specs pass; stacked on #205, not #203
- PRs #315 CMDR-DAMAGE advisory, #316 PHASE-CHECKSVAR, #317 DESTROYALL-DIES open. Gap: DestroyAll valid:White color filter refused
- DESTROYALL-DIES: PR #317 (incl #310), Dies passes offerZoneBatches; scenario_runner+5 trigger tests pass
- PHASE-CHECKSVAR: PR https://github.com/DanFLewis/cockatrice-commander/pull/316, phase_triggers 20/21, forge_cov ok
- CMDR-DAMAGE-LOSS: PR #315 (advisory kept, scenario asserts notice, XFAIL off; incl #310), scenario_runner 16 pass
- DOUBLE-TOKEN: PR #313 open (token x2/x3 replacement; double_token_test 9/9)
- 2026-12-06 PR-WATCH: merged #314 CI-FIX (7d19efaee): PhaseTriggers pass test follows STOP-ON-PASS #293.
- 2026-12-06 PR-WATCH: correction: Dan chose option 1 for #294; merged COUNTERS-FIX (1ffb7a4c6), old-client test now expects +1/+1 5/5.
- DOUBLE-TOKEN: PR https://github.com/DanFLewis/cockatrice-commander/pull/313, double_token/fixed_tokens/repl_spec/forge_cov pass
- LAND-PLAYS: PR opened, effect_static/play_permission tests pass, unlimited=-1
- Tick: merged 286/289/292/293 + web 185-194. CMDR-DAMAGE-LOSS -> advisory notice (matches life<=0). #204 merging main.
- Decision (Dan): commander-rules games refuse clients w/o commander_rules_v1 feature; CLIENT-GATE + WEB-CLIENT-FEATURE started; old-client compat dropped
- SIM-S0: PR #310 (16/16, 2 XFAIL); started DESTROYALL-DIES + CMDR-DAMAGE-LOSS stacked on it
- FREEFORM-PROP: PR https://github.com/DanFLewis/cockatrice-commander/pull/311, reconnect_test 5/5, proto check ok
- SIM-S0: PR https://github.com/DanFLewis/cockatrice-commander/pull/310, scenario_runner 16 pass (2 xfail: APNAP wipe, 21 elim)
- 2026-12-06 PR-WATCH: held #294 COUNTERS-FIX: option 2, ids stay unnamed; webatrice to send counter_type. Released.
- 2026-12-06 PR-WATCH: merged #289 TRIG-RECHECK (3ba946f3d), rebased off #286; phase_triggers_test EndStepOnce fails on base too.
- 2026-12-06 PR-WATCH: merged #286 TRIG-CTX-b (b1d97a127), rebased, rules tests green.
- deck-audit regen (#309): 53 decks 47.6% full; started DOUBLE-TOKEN, EXPR-AMOUNTS, LAND-PLAYS, PHASE-CHECKSVAR from top blockers
- WEB-TAP-AMONG: PR https://github.com/DanFLewis/webatrice/pull/207, useLandTapMana+manaIndicators specs pass
- PRIORITY-DECKS-S1: PR #309, deck_audit_driver 5/5 pass, 53 seed decks, report regenerated
- PRIORITY-DECKS-W1: PR https://github.com/DanFLewis/webatrice/pull/206, 11 new specs + header/editor specs pass
- 2026-12-06 PR-WATCH: merged webatrice #191 (prompt dialog UX) after rebase; all five hourly webatrice PRs landed
- Dan asked for headless 4P testing in parallel: started SIM-S0 (4P scenario_runner + Suite 1) and SIM-S1 (sim_runner, Tier A/B pods, Suite 2)
- COLORS-AMONG: PR https://github.com/DanFLewis/cockatrice-commander/pull/308, mana_eachcolor_test 7 + card_script_test 99 pass
- 2026-12-06 PR-WATCH: merged webatrice #187 (sick marker) after rebase; dropped stale vendor pin, fixed Battlefield.spec
- PRIORITY-DECKS-S2: PR #307 (standalone, pairs w/ S1), 11 unittest pass
- SAGA-ZERO: PR #306 test only, no server bug found (likely false positive), saga_chapters_test 27/27
- WEB-ISSUES-3: PR https://github.com/DanFLewis/webatrice/pull/204, menu/enchantress/dialog specs + tsc pass
- WEB-FREEFORM: PR https://github.com/DanFLewis/webatrice/pull/205, #189 fixed, #190 partial; specs pass
- DEVOUR: PR https://github.com/DanFLewis/cockatrice-commander/pull/305, devour_test 8/8 + forge_coverage pass
- REANIMATE-LKI: PR https://github.com/DanFLewis/cockatrice-commander/pull/304, lki_paid_test 7 pass, coverage ok
- PRIORITY-DECKS S1/W1/S2 started as priority (Dan): issue form + seed lists + driver, deck-editor submit, sync script
- 2026-12-06 Design added (`design-priority-decks.md`, Dan approved): community deck linking/submission into `docs/priority-decks/` feeding `deck-audit.md` priorities — `PRIORITY-DECKS-W1` (1-click "Submit for Rules Priority" in Webatrice Deck Editor via `Command_ReportIssue` + optional URL/paste fallback), `PRIORITY-DECKS-S1` (`.github/ISSUE_TEMPLATE/priority-deck.yml` + `deck_audit_driver` default read of `docs/priority-decks/`), and `PRIORITY-DECKS-S2` (sync/Archidekt fallback/feedback script).
- 2026-12-06 PR-WATCH: merged webatrice #185 (COMBAT-UX-W5, rebased dropping squashed W3); #186 merged by tasogare-digitalily
- - 2026-12-06 PR-WATCH: #293 STOP-ON-PASS merged 70132b412 and #292 RECONNECT-STATE merged 9adb47888 (both squash-merged by tasogare-digitalily 18:33Z during PR-WATCH review); post-merge auto_pass 27/27, reconnect 4/4 green.
- 2026-12-06 Design added (`design-4p-simulator.md`, Dan approved): 4P `scenario_runner` + headless protocol-only `sim_runner` (`SIM-S0..S3`) with committed portable test decks only (Tier A synthetic fixtures for CI + Tier B 4 archetype decks; no personal multi-deck sweep in repeatable testing), strict `Command_TapForMana`/`Command_PayCost` mana tapping, 6-point invariant oracle (strict completed-resolve + mana undo probes; prompt-resumed undo mismatches logged as pass-1 warnings), and 4 repeatable test suites.
- 2026-12-06 PR-WATCH: merged webatrice #198 (combat hints printed P/T) after rebase; vitest 6/6
- WEB-PHASING: PR https://github.com/DanFLewis/webatrice/pull/203, specs: datatrice reducer/helpers/primitives, webatrice cardContextMenu.model/gameNoticePolicy/formatLogDescriptor/SeatCard/PlayerBoard menus; Game.cardMenus counters snapshot fails on main too
- COST-PAID-LKI: PR https://github.com/DanFLewis/cockatrice-commander/pull/303 (stacks #297), cost_paid_lki_test+lki_paid_test pass
- PLAYER-SUBJECTS S2: PR https://github.com/DanFLewis/cockatrice-commander/pull/302, 5 targets + forge_coverage pass
- GRANTED-ABILITIES-S2: PR https://github.com/DanFLewis/cockatrice-commander/pull/301, ability_grant/granted_mana/keyword_statics/mana tests pass
- DAMAGE-AMOUNT: PR https://github.com/DanFLewis/cockatrice-commander/pull/300, card_script_test+damage_done_offers_test+forge_coverage pass
- I009-STACK: PR https://github.com/DanFLewis/cockatrice-commander/pull/299, tgtzone_stack 9/9, card_effects, forge_coverage, proto OK
- PHASING: PR https://github.com/DanFLewis/cockatrice-commander/pull/298, phasing_test 11/11, forge_coverage, proto OK
- LKI-PAID #297 (Remember*). COST-PAID-LKI started on it. Held: ChangeZone RememberLKI until I009-STACK lands.
- LKI-PAID: PR #297, RememberSacrificed/Discarded; lki_paid 5 + sac/wheels pass; RememberLKI, Sacrificed$ held
- PLAYER-SUBJECTS-S1: PR https://github.com/DanFLewis/cockatrice-commander/pull/296, player_spec/defined_resolver/player_order/forge_coverage pass
- DAMAGE-AMOUNT started (TriggerCount$DamageAmount, ~244 scripts). Queued: DEVOUR keyword (unmodelled; wait for zone_handler claims to clear).
- GRANTED-ABILITIES-S1: PR https://github.com/DanFLewis/cockatrice-commander/pull/295, ability_grant_test+keyword_grant+forge_coverage pass
- COUNTERS-FIX: server #294, webatrice #201 open. GRANTED-ABILITIES S1 + PLAYER-SUBJECTS S1 started; LKI-PAID resumed.
- COUNTERS-FIX: PRs https://github.com/DanFLewis/cockatrice-commander/pull/294 https://github.com/DanFLewis/webatrice/pull/201
- TICK: started LKI-PAID, I009-STACK, PHASING; fable writing GRANTED-ABILITIES + PLAYER-SUBJECTS designs; counters bug confirmed on main
- TICK: closed #290 (superseded by #291); block panel report was a stale build; #194 kept for prompt+blockers case
- BLOCK-PANEL-FIX: PR #194 - server prompt preempted CombatBar in ActionRail, hiding defender's block panel; show both
- PR-WATCH: #288 IMPULSE rebased+merged (bc341ad92); CI-FIX #291 TriggerDamageDone stale after TRIG-COND, merged (4d35d7742), Server Tests 47680216305 green; COV-REGEN deferred (#289 fresh).
- STOP-ON-PASS: PR #293 - pass-turn halts at opponent stops
- PROMPT-DIALOG-UX: webatrice PR #191 - pinned footer + option filter
- RECONNECT-STATE: PR #292 - phase_stops+effect_statics moved into fillRulesGameState (join/reconnect snapshot)
- - 2026-12-06 PR-WATCH: webatrice #183 merged (vendor pin cba13c1da, on commander-rules); #184 COMBAT-UX-W3 rebased and merged (42c0cecbf). Main has a pre-existing sockatrice max-len lint error (queryCardSupport.spec.ts:75).
- SICK-MARKER-FIX: webatrice PR #187 - creature-only marker, moved top-left off P/T
- RANDOM-FIRST: stopped (Dan) - seat randomize/shufflePlayers already picks first seat at random; 2 local commits unpushed
- CI-FIX-ISPRESENT: PR #290 - IsPresent is a shared trigger gate since #282; tests now use IsPresent2
- Tick: CI red on TriggerDamageDone IsPresent (stale after #282); CI-FIX-ISPRESENT started; RANDOM-FIRST resumed
- SICK-MARKER-FIX started (Dan bug): zz marker only on creatures, moved off P/T
- TRIG-RECHECK: #289 opened (603.4 resolve-time re-check, fizzle path), stacked on #286
- RANDOM-FIRST started (Dan ask): manual random first player command + webatrice menu action, turn 1 only
- COUNTERS-VIEW: webatrice #186. RECONNECT-STATE started (phase_stops + effect_statics in reconnect snapshot)
- COUNTERS-VIEW started (counters in info panel + zone viewer), from origin/main
- COMBAT-UX-W5: webatrice #185 (4p e2e + 1280x720 layout), stacked on #184; fixed CombatBar height
- PR-WATCH: P10a done (#284, #282, #279 merged); Server Tests on 56c5c03e2 run 47677472708 still in progress at 17:20Z (P10a)
- TRIG-CTX-b amounts on #286 (DamageAmount, TriggeredCard P/T/CMC). TRIG-RECHECK started stacked on #286
- #279/#282/#285 merged. TRIG-CTX-b amounts half resumed on #286; TRIG-COND resolve-time re-check queued after it
- IMPULSE: #288 opened (effect-hosted MayPlay, this turn/next turn). #283 merged
- - 2026-12-06 PR-WATCH: merged #287 COV-REGEN6 as 56c5c03e2 (forge-coverage.md at 0cdf40a50; faces w/ anything automated 48.1%, abilities 48.2%).
- COMBAT-UX-W3: webatrice #184 (W3+W4+interaction mode). W5 e2e/layout started stacked on it
- - 2026-12-06 PR-WATCH: merged #285 BLINK as 0cdf40a50 (zone_effect_test 34/34, forge_coverage ok, no proto).
- - 2026-12-06 PR-WATCH: merged #283 PLAY-PERMISSION as cba13c1da (play_permission_test 8/8, forge_coverage ok, proto 66/field 13).
- - 2026-12-06 PR-WATCH P10w: merged webatrice #182 COUNTERS-UX (2191bdf53) after rebase on #181 and i18n:check fix b6484c68e.
- - 2026-12-06 PR-WATCH P10w: merged webatrice #181 ACTION-RAIL (d02e1deba); duplicate attacker-confirm buttons from #165 still present.
- TRIG-CTX-b: #286 opened (Defined$ TriggeredNewCard). Amounts half (TriggerCount/Triggered*$Prop) queued until #279+#282 merge
- PR-WATCH: merged #279 CARD-STATE-LIFECYCLE (rebased, merges dropped; choose_test 22, event_triggers 20) as c0decd176 (P10a)
- Started TRIG-CTX-b, IMPULSE (stacked on #283), COMBAT-UX-W3+interaction mode; Dan reviews open PRs
- PR-WATCH: merged #282 TRIG-COND (rebased; trigger_spec 23, event_triggers 20) as 11a2a4cb2; changes forge_coverage; follow-up: resolution re-check on gate.conditional now unblocked (P10a)
- PR-WATCH: merged #284 CI-FIX turn_hooks rng + SupportCheck ChosenCard fix as 83939c2a6; Server Tests dispatched run 47676158035 (P10a)
- BLINK: PR #285 ChangeZone RememberTargets, Origin All, GainControl return/reanimate; zone_effect_test 34 pass
- LIFE-END already merged (#266). BLINK started (worktree cockatrice-blink), avoiding #279 files.
- Server Tests red after #280: turn_hooks_test lacked rng def on Linux; fix in #284.
- 2026-12-06 PR-WATCH: Server Tests run 47627914796 (e827f2e07) red: turn_hooks_test link fails on GNU ld, missing rng stub (pre-existing, #84); deck_list_model_custom_zones gone. Skip reasons corrected: #279 no handoff, #282 waits on #280, #181 handoff after pass
- #280/#281/#278 merged; #279 merging commander-rules in (lands second). TRIG-CTX-b/BLINK/LIFE-END still wait on #279.
- PLAY-PERMISSION #283 up: play-permission book, land-play counter, play_state proto 13
- COUNTERS-UX #182 layout strict at 1080p; 720p cards ~34x46 overlap name/PT: follow-up scale over-art font with card width
- ACTION-RAIL #181 layout ok 1280/1920. Pre-existing on main: game-board.layout.spec fails (info clipped 720p, cards cropped 1080p)
- 2026-12-06 PR-WATCH: skipped #279 (author active), #282 and webatrice #181 (just opened); #279 needs rebase on #280
- 2026-12-06 PR-WATCH: merged #281 AUTOPASS-FIX e827f2e07 (auto_pass 22/22)
- 2026-12-06 PR-WATCH: merged #278 FAST-SERVER-CI f58ed860d + CR strip in event_triggers_test (GCC)
- 2026-12-06 PR-WATCH: merged #280 MUTATION-HOOKS 777da04ce (46 targets ok; TapUntapDefinedTest.SupportCheck stale ChosenCard expectation pre-existing)
- 2026-12-06 PR-WATCH: merged webatrice #180 (board-motion; vitest 18/18, rules-e2e 7 pass 1 skip)
- 2026-12-06 PR-WATCH: merged #277 BASELINE-GREEN (test expectations; effect_handler 9/9)
- TRIG-CTX-b stopped: needs effect_support.cpp boardFor (#279/#280) + script_support TriggerScope; rerun after gate
- TRIG-COND #282 up: one intervening-if gate on all modes at offer time; resolve re-check waits on #280
- AUTOPASS-FIX #281 up: held draw hop re-runs after trigger resolve/decline; auto_pass_test 22/22
- Dan 12-06: PLAY-PERMISSION started early (replaces stopped MAYPLAY-GY); IMPULSE follows it
- Dan 12-06: start 7B early. Now: TRIG-COND, TRIG-CTX-b, ActionRail, Counters UX W2-W5, AUTOPASS-FIX. Held: BLINK/LIFE-END (#280), IMPULSE, Combat UX (after ActionRail)
- 2026-12-06 BASELINE-GREEN-W: webatrice PR #180 greens board-motion guard + combat/targeting/automation-off rules-e2e (all stale specs/markers, no client bug)
- WAVE-SYNC-a webatrice: no PR, pin already c83bf5321 via #179 (no proto drift to e486acb50); rules-e2e 4 fail/29 pass at server 7d741df80 (automation-off, combat x2, targeting)
- MUTATION-HOOKS #280 ready: central tap/move/counter/damage/life mutators, call sites converted incl. #276 files
- CARD-STATE-LIFECYCLE #279: CardRulesState on Server_Card with one resetOnZoneChange call, fillRulesGameState shared by broadcast and join
- 2026-12-06 PR-WATCH: merged webatrice #178 VERIFY-S3 (d0e82b901) after rebase; stamp 7/7, scenarios 48/48 (slice and real), real-card-drag 1/1 vs stamped 1e55bf60b
- 2026-12-06 PR-WATCH: merged webatrice #179 (e80dc3d68) pin 67788f8a8->c83bf5321 (forward; HEAD adds no proto); board-motion-guard spec fails on main too
- 2026-12-06 PR-WATCH: merged #276 RESOLVER-SPLIT (e486acb50), verbatim move confirmed, targeted tests same as base, forge_coverage report byte-identical, no regen
- 2026-12-06 PR-WATCH: merged #274 (a80633c7b) qt6-svg-dev; dispatched Server Tests now passes Configure, fails Build on deck_list_model_custom_zones_test / load_benchmark missing headers
- BASELINE-GREEN-2 #277: effect_handler test expected stale defined:Tap.ChosenCard reason; ChosenCard became read in #232
- Dan 12-06: start all remaining gate slices now. MUTATION-HOOKS (draft, skips #276 files), CARD-STATE-LIFECYCLE, WAVE-SYNC-a pin bump started; seams in gate-seams.
- Dan 12-06: drag does not cancel a pending arrow/target pick (keep #116 behaviour). Stale upstream CI runs cancelled; Server Tests unblocked.
- 2026-12-06 VERIFY-S3: PR https://github.com/DanFLewis/webatrice/pull/178, stamp fail-fast + real-card mode + Valakut drag spec
- 2026-12-06 RESOLVER-SPLIT: PR #276, Pump + Discard/Sacrifice plan/exec/undo arms to effects/*_arm.cpp, behaviour-neutral
- 2026-12-06 PR-WATCH P6: COV-REGEN5 #275 merged (7d741df80) at 1e55bf60b: any automation 16857 (47.5%), all automated 13904 (39.2%); #274 left open for its author
- 2026-12-06 PR-WATCH P6: webatrice merged #177 BASELINE-GREEN (05285ddd3, 528/528), #176 mute CI + web-tests (f6a6b0b07, ci.yml conflict with #168 resolved), #175 WEB-CHAPTERS (80b8305e6, no pin needed)
- 2026-12-06 PR-WATCH P6: server merged #270 FAST-SERVER-CI (a02c87d61), #272 mute upstream CI (aeb634b85), #271 SAGA-AUDIT (4be74f7f0, saga_chapters 26 pass/6 skip), #273 STATIC-SEAM (1e55bf60b, behaviour-neutral, forge report byte-identical)
- 2026-12-06 CI-QT-SVG: PR #274 re-lands qt6-svg-dev (pushed after #270 merged); #259's xfail removal already landed in the squash
- 2026-12-06 FAST-SERVER-CI #270: first run failed at Configure (no Qt6 Svg); added qt6-svg-dev, re-dispatched run 47615170014
- 2026-12-06 PR-WATCH S3: merged #269 REPL-UNTAP-PREVENT (14f2f4f1c); CMakeLists conflict with #266 resolved, repl_untap_prevent 6/6, replacement_spec 12/12, card_effects 272/272, combat_damage 23/23, stack_order 8/8, card_script 99/99, forge_coverage green. S3 done: all 9 merged.
- 2026-12-06 PR-WATCH S3: merged #268 MANA-EACHCOLOR (2e476e8bb); CMakeLists conflict with #254 resolved, mana_eachcolor 4/4, mana 32/32, mana_sub 10/10, card_script 99/99.
- 2026-12-06 PR-WATCH W2: merged webatrice #170 bb7b88d0c, #167 4c018637e, #173 1924d6a16, #174 e37fc12e5 (pin -> 67788f8a8), #168 19a243673 (Valakut it.fails now plain test after #166); none held; #168 points CI at main, so pre-existing main failures will show red
- 2026-12-06 PR-WATCH S3: merged #267 SAC-DISCARD-MODE (7faad02c8); sac_discard_mode 4/4, card_effects 272/272, wheels 4/4, card_script 99/99.
- 2026-12-06 PR-WATCH S3: merged #266 LIFE-END (c83bf5321); fixed deferred concede to take gameMutex (b61a3b024), life_end 6/6, card_script 99/99, forge_coverage, proto green.
- 2026-12-06 PR-WATCH S1: merged #265 db7672cdc, #258 7123633fc, #261 862ae7175 (check.sh .exe fix), #260 a61cc0bbf, #263 f25224ee4, #264 67788f8a8 (proto CardToMove 10/11, ServerInfo_Card 40/41, Event_MoveCard 20/21), #262 f9da634a5, #259 3c6e93efe; none held
- 2026-12-06 VERIFY-S1 #259: merged base, Sulu/Valakut xfails removed, 10 ok 0 xfail
- 2026-12-06 PR-WATCH S3: merged #257 CHOICE-APIS (7e19deaa1); peek_reveal 3/3, card_script 99/99, forge_coverage green.
- 2026-12-06 STATIC-SEAM: PR #273, checkStatic split into 7 statics/*.cpp files, coverage output identical
- 2026-12-06 PR-WATCH S2: merged #252 AMASS-PROTECT (c5d00efb7); amass_protect 4/4, card_script 99/99. Follow-up: Protection has no runtime test (Gains$ Choice prompt, undo).
- 2026-12-06 PR-WATCH S2: merged #251 MULTIPLY-COUNTER (45f65a15d); multiply_counter 7/7, card_script 99/99.
- 2026-12-06 PR-WATCH S2: merged #250 DURATIONS-PUMP (cf3402531); fixed Duration check to Pump/PumpAll only (Effect Duration$ EOT regressed), durations_pump 4/4, card_eot_buffs 14/14, effect_static 19/19.
- 2026-12-06 PR-WATCH S2: merged #249 HIDDEN-KW-CANTBLOCK (e21db8c3c); combat_restriction 29/29, combat_restrictions 24/24, card_script 99/99.
- 2026-12-06 PR-WATCH S2: merged #248 SEL-OTHER (f44da13d9); valid_selector 10/10, card_script 99/99, trigger_spellcast 9/9.
- 2026-12-06 PR-WATCH S2: merged #247 TAPS-TRIGGER (66a9c44a3); explore 5/5, combat 34/34.
- 2026-12-06 PR-WATCH S2: merged #246 VALAKUT-PROMPT (d3ee06ffb); card_effects 272/272.
- 2026-12-06 PR-WATCH S3: merged #256 TRIG-CTX (84bc664e8); pure refactor, event_triggers 19/19, copy_spell 5/5, unless_pays 13/13, card_effects 272/272, target_keywords 4/4.
- 2026-12-06 PR-WATCH S3: merged #255 ACTIVATION-ZONE (48f659f30); activation_zone 4/4, activate_ability 24/24, card_script 99/99. Follow-up: unpaid discard/exile-self costs stay a pay-by-hand advisory.
- 2026-12-06 PR-WATCH S3: merged #254 MANA-SUB (3ad2b3e01); rebased clean, mana_sub 10/10, mana 32/32, card_script 99/99.
- 2026-12-05 BASELINE-GREEN (web): PR #177, 14 stale PlayerBoard/Game specs updated, no prod code
- 2026-12-06 PR-WATCH S3: merged #253 CHANGE-TARGETS (963db4f28); rebased clean, change_targets 5/5, card_script 99/99, forge_coverage, proto green.
- 2026-12-05 FAST-SERVER-CI: PR #270, headless server-tests.yml pushed; run queued 19+ min on GH runners, timing/result unverified
- 2026-12-06 PR-WATCH W1: merged webatrice #171 (7014beed3), #169 (26e22d0ea), #166 (962441b8f, fixed a mis-encoded em dash in its spec), #165 (25444c592, renderWithProviders conflict with #164 resolved), #172 (82532fe05). Typecheck and targeted vitest green; Game.tray 'vertical-hand' failure is pre-existing on main.
- 2026-12-05 CI updated (Dan approved): heads-up `rules-loop` / `FAST-SERVER-CI` — updated PR #270 (`804432f1d`) in-place to coalesced `push`-only (`commander-rules`) + `workflow_dispatch` (queued run `47610147180` stays alive for first Ubuntu smoke), opened server PR #272 muting inherited upstream workflows (`desktop-build.yml`, `codeql.yml`, `desktop-lint.yml`, `documentation-build.yml`, `translations-*`) to `workflow_dispatch:` only, opened `webatrice` PR #176 muting upstream `ci.yml`/`translations-pull.yml` and adding push-only `web-tests.yml`, and commented on `webatrice#168` to drop its `ci.yml` diff.
- 2026-12-06 SAGA-AUDIT: PR #271 (test only, no server bug; 3 Sagas resolve in any order). Audit saga-audit-2026-12-06.md: 38/85 chapters ok. WEB-CHAPTERS: webatrice #175.
- 2026-12-05 Plan updated (Dan approved): added CARD-STATE-LIFECYCLE (CardRulesState sub-struct + unified fillRulesGameState in server_game.cpp) to Wave 7A and Unified Board Interaction Mode (idle|targeting|declaring-attackers|declaring-blockers|prompt across usePendingTarget/useCombatPick/useSeatDnd) to Wave 7B.
- WEB-CHAPTERS: webatrice PR #175 (any-order trigger list + Handled for refused chapters, part 2 of #157)
- 2026-12-05 rules-loop: adopting Wave 7A gate. Holding 7B/filler slices (PLAY-PERMISSION, GenericChoice, TRIG-COND, BLINK). Started BASELINE-GREEN (web) + FAST-SERVER-CI. #265 covers the server baseline.
- 2026-12-06 SAGA-AUDIT claimed (branch saga-audit): docs/saga audit file, tests/movecard_tests/saga_chapters_test.cpp (test only)
- Claimed webatrice#157 (Saga chapter regression, Tom Bombadil deck): slices SAGA-AUDIT (server, audit + saga_chapters_test out-of-order test) and WEB-CHAPTERS (webatrice, any-order resolve + Handled/Remove).
- 2026-12-05 REPL-UNTAP-PREVENT: PR #269 (1a68c22fa) aura-style Untap lines hold matching tapped permanents through the untap step; permanent Prevent$ True shields applied to combat/effect/fight damage; conditional shields and next-untap-step effects stay manual
- Wave 6s: PRs #248-#254, #267 SAC-DISCARD-MODE, #268 MANA-EACHCOLOR open; REPL-UNTAP-PREVENT still running. MAYPLAY-GY: rejected parser-only (would count 178 faces supported with nothing running); queued a real slice PLAY-PERMISSION (land-play counter + zone play permission, new proto number) to start after ACTIVATION-ZONE #255 merges (both edit server_player.cpp). IMPULSE waits on it. Follow-ups queued: Pump HIDDEN can't-block caller (69 faces, needs resolver slot), GainControl UntilYourNextTurn (turn-start hook), MANA-SUB refusal notice.
- 2026-12-05 REPL-UNTAP-PREVENT claimed (branch repl-untap-prevent): replacement_spec.*, untap step, damage application
- 2026-12-05 MANA-EACHCOLOR: PR #268 (cd8f1f45a) AB$ Mana Produced$ Special EachColorAmong_Valid runs at tap time; ExiledWith stays manual
- 2026-12-05 SAC-DISCARD-MODE: PR #267 (f56f03aa0) Discard Random/RevealYouChoose/LookYouChoose/YouChoose + Sacrifice default Self run; other Discard modes stay manual
- 2026-12-05 MANA-EACHCOLOR claimed (branch mana-eachcolor): mana_ability.*, server_mana.cpp, tests/movecard_tests/mana_eachcolor_test.cpp
- LIFE-END PR #266 took NoticeType 65 (GAME_END_EFFECT); I-009/Phasing designs must re-pick any proto number they proposed as 65. #266 also appends one line to effect_handler.h (TRIG-CTX-a #256 owns it): expect a trivial merge conflict.
- 2026-12-05 LIFE-END: PR #266 (ae77bf91d) LosesGame/WinsGame post notice 65 and offer concede (never automatic), SetLife/Poison change counters with undo; stays manual: PlayerChoices SetLife
- 2026-12-05 TEST-FIX: PR #265 fixes stale defined_resolver_test expectations (ChosenCard/Imprinted supported since #232); fails on base, not just #256
- 2026-12-05 CTR-S1 PR open: DanFLewis/cockatrice-commander#260 (ctr-s1 -> commander-rules). Keyword counter ids: 111 flying, 112 first strike, 113 double strike, 114 deathtouch, 115 decayed, 116 exalted, 117 haste, 118 hexproof, 119 indestructible, 120 lifelink, 121 menace, 122 reach, 123 shadow, 124 trample, 125 vigilance. W5 should match these names.
- 2026-12-05 Plan restructured (Dan approved course changes): split Wave 7 into Wave 7A (Stabilize, Verify & Carve: fix red baselines, fast headless server CI, RESOLVER-SPLIT + STATIC-SEAM + central mutation hooks, reconnect/undo invariants in scenario_runner, VERIFY-S3, wave-boundary sync) and Wave 7B (50/50 server deck plumbing + webatrice UX polish, no single-API fillers); archived pre-Wave 6s log to Plan-Log-Archive-2026-12-04-to-05.
- Follow-up queued: after #247 merges, drop Sulu xfail lines in tests/scenarios (#259) and confirm they pass; after #246 merges, same for Valakut land-face-on-stack. Taps matrix still lacks T-cost ability, Tap effect, tap-all rows.
- 2026-12-05 VERIFY-S1: PR #259 (69fe6b8b6) scenario_runner + JSON scenarios + verify.sh; Sulu/Valakut/taps matrix run, 7 scenarios xfail until #247/#246 merge
- Wave 7 PRs: VERIFY-S2 webatrice#168, TRIG-CTX-a #256, CHOICE-APIS #257 (PeekAndReveal only). GenericChoice queued until 6s frees server_card_effects.cpp. VERIFY-S1 and LIFE-END still running.
- ACTIVATION-ZONE PR https://github.com/DanFLewis/cockatrice-commander/pull/255 (only open PR touching server_player.cpp, checked).
- 2026-12-05 TEST-NOPOPUP: PR #258 (bd4a0f708) Windows test exes get no_crash_dialogs.cpp (stderr instead of CRT dialogs); no gameplay change
- 2026-12-05 CHOICE-APIS: PR #257 (581924caf) PeekAndReveal runs (own library, private look or public reveal, remember); GenericChoice manual (needs resolver splice in server_card_effects.cpp)
- 2026-12-05 TRIG-CTX-a: PR #256 (fd41dc924) Server_Card carries one TriggerEventRecord (player, cmc, owner, amount, card, spell) filled in server_trigger_offers.cpp; per-field accessors kept as views; behaviour-neutral, nothing newly automated. Readers in server_card_effects.cpp/copy_spell* migrate after wave 6s.
- 2026-12-05 TEST-NOPOPUP claimed (branch test-nopopup): tests/CMakeLists.txt, tests/test_support/no_crash_dialogs.cpp
- 2026-12-05 counters-ux: claimed CTR-S1 (Dan decided yes): canonical ids 111-125 for keyword counters, branch ctr-s1 from commander-rules.
- Designs done: I-009 TgtZone Stack (design-i009-tgtzone-stack.md, slices S0-S6, 7 open questions) and Phasing (design-phasing.md, P0-P6, 9 open questions; keep api:Phases gated until P3 audit group lands). TEST-NOPOPUP slice started (CRT dialogs -> stderr in test exes).
- 2026-12-05 ACTIVATION-ZONE claimed (branch activation-zone): server_abilities.cpp, server_player.cpp (cmdActivateAbility zone gate), script_support.cpp commonParams, tests/movecard_tests/activation_zone_test.cpp
- 2026-12-05 VERIFY-S2: webatrice PR #168 (409b8bbdc) test:scenarios real-card intent tests (11 shapes x 4 gestures, 44 pass), Valakut modal case it.fails until #166 merges, CI now triggers on main; server scenario file reading (sparse-checkout) still not done
- 2026-12-05 VERIFY-S2 claimed (branch verify-intents): webatrice scenarios/intents.spec.tsx, fixtures/carddb, scripts/extract-carddb.mjs, ci.yml
- 2026-12-05 VERIFY-S1 claimed (branch verify-scenarios): tests/scenarios/ (scenario_runner target, JSON scenarios, verify.sh), tests/CMakeLists.txt one add_subdirectory line
- 2026-12-05 counters-ux: CTR-W1 PR https://github.com/DanFLewis/webatrice/pull/167 (branch ctr-w1, faf08f0ff). Tests, tsc, eslint and i18n pass. CTR-W2..W5 start once #167 merges; CTR-S1 added to Decisions for you.
- 2026-12-05 LIFE-END claimed (branch life-end): rules/effects/life_end.cpp, game/effects/life_end_handler.cpp (LosesGame, WinsGame, SetLife, Poison), NoticeType 65, tests/movecard_tests/life_end_test.cpp
- 2026-12-05 CHOICE-APIS claimed (branch choice-apis): new files rules/effects/peek_reveal.cpp, choice.cpp + network effects/*_handler.cpp, new choice_handlers.h; one include + add() lines in effect_handler.cpp, register lines in effect_registry
- 2026-12-05 TRIG-CTX-a claimed (branch trig-ctx): server_card.h (TriggerEventRecord), server_trigger_offers.cpp, effect_handler.h (comments), script_support.h (TriggerScope comment)
- 2026-12-05 Dan approved wave 7 plan: six start-now slices launched (VERIFY-S1, VERIFY-S2 incl. webatrice CI on main, TRIG-CTX-a, ACTIVATION-ZONE, LIFE-END, CHOICE-APIS); I-009 pulled from 6s queue for a design file; design files for I-009 and Phasing in progress.
- 2026-12-05 SAC-DISCARD-MODE claimed (branch sac-discard-mode): server_card_effects.cpp Discard/Sacrifice, script_support.cpp
- 2026-12-05 MANA-SUB: PR #254 (81e69e600) GainLife/LoseLife/Draw/DealDamage/PutCounter/Poison/Effect riders on mana abilities run via resolver token, undo reverses; targeted/choice riders stay manual
- 2026-12-05 MANA-SUB claimed (branch mana-sub): mana_ability.*, server_mana.*
- 2026-12-05 CHANGE-TARGETS: PR #253 (068e8b651) ChangeTargets runs for a one-target spell (pick new target, undo restores); magnet/random/chooser/unless-cost, multi-target spells and abilities on the stack stay manual
- Wave 7 planned (cockatrice-plans/wave7-plan.md): start-now VERIFY-S1, VERIFY-S2, TRIG-CTX-a, ACTIVATION-ZONE, LIFE-END, CHOICE-APIS; after 6s: AUDIT-REFRESH, IMPULSE, BLINK, STATIC-SEAM, TRIG-COND, TRIG-CTX-b, RESOLVER-SPLIT, VERIFY-S3; design first: I-009, Phases.
- 2026-12-05 AMASS-PROTECT: PR #252 (20f139eec) Amass (token+counters+type buff, Army pick) and Protection (EOT keyword buff, color pick) run; computed Num, Duration, non-color protection, enforcement stay manual
- 2026-12-05 MULTIPLY-COUNTER: PR #251 (a19f3874f) MultiplyCounter runs on Self/Defined/arrow targets, per kind or all kinds, via counter replacement layer; player counters and kind lists stay manual
- 2026-12-05 DURATIONS-PUMP: PR #250 (c39667808) Pump/PumpAll run Permanent + UntilYourNextTurn (incl KW); other durations, GainControl stay manual
- 2026-12-05 PR-WATCH: merged webatrice #163 click to target (b6d02a9a9) and #164 defender chips (24ebcd261). The PlayerBoard.characterization 4 failures were already on main. Still open and unclaimed: server #246-#249 and webatrice #165/#166, for the next pass.
- 2026-12-05 PR-WATCH: merged webatrice #162 I-006 land face (4c1d1eaaf). Spec fix 92775be90 waits for #160's async alt-cost query.
- 2026-12-05 PR-WATCH: merged webatrice #161 pin bump to 5a4f9d0a6 (a559fafe3), then #160 alt cost from the advertised list (f09de36a5). #160 needed #161's pin, and its pin conflict was resolved to main.
- 2026-12-05 PR-WATCH: merged #245 COV-REGEN4 (3b5b768f1). Anything automated is now 16221 (45.7%), up from 41.5%. All automated 13158 (37.1%), fully automated 15633 (44.1%), abilities 16437/36319 (45.3%).
- 2026-12-05 PR-WATCH: merged server #242 I-006 (67b978e32), #243 LIB-UNKNOWN (7dcf9838b) and #244 TGTZONE (3d6c9c388). Rebases only.
- 2026-12-05 PR-WATCH: merged server #240 ACTIVATION-LIMIT (363262b7c, fix cdb8412f4) and #241 COMBAT-RESTRICT-2 (06a27b6a8, fix e51a6a802).
- 2026-12-05 PR-WATCH: merged server #238 PANHARMONICON (d1cafd1d5) and #239 DURATIONS (4d15cbce3). Rebases only (union of the UntapOtherPlayer and Panharmonicon blocks).
- 2026-12-05 PR-WATCH: merged server #233 BRANCH-SUB (b6ea58b42), #234 DAMAGE-ACTIVATOR (e2be3bcdd), #235 COUNTER-UNLESS (0806ed100), #236 COPY-SPELL (5cb580294) and #237 COUNTER-REPLACE (77a5a93e5). Rebases only.
- 2026-12-05 PR-WATCH: merged server #232 CHOSEN-STATE (881df38f6) with fixes 037d128c1 and 9426aa530. choose 20/20, counter_defined 12/12.
- 2026-12-05 PR-WATCH: merged server #229 SNARL (3f26a0a39), #230 UNTAP-OTHER (89903a95e) and #231 MANA-ANY (7fde78dd5). No fixes; targeted tests passed.
- 2026-12-05 counters-ux: claimed CTR-W1 (registry, CounterToken, left-edge stack) on branch ctr-w1. W2-W5 wait for W1 to merge (plan: no stacking).
- 2026-12-05 HIDDEN-KW-CANTBLOCK: PR #249 (c1bb89e8f) Continuous+AddHiddenKeyword can't block/attack(/or block) runs as CombatRestriction (advisory, automation on); CombatRestriction::fromHiddenKeyword reusable for Pump; manual declares unrestricted
- 2026-12-05 combat-ux orchestrator (Opus): CBX-W1 PR webatrice #164 (6997759cf) defender chips + armed click-to-declare via useCombatPick/combatPickStore; player chips only (opponent cards carry no typed card type, so no planeswalker chips); while armed, useSeatDnd skips presses on own battlefield cards. Known gap: no check against a pending usePendingTarget pick. CBX-W2 PR webatrice #165 AttackSummary (grouped by defender, power from card.pt, my commander damage from 'Cmdr dmg: X (me)' counters, Clear/Skip/Attack; the old combat-confirm button stays as a duplicate). jsdom tests only. PlayerBoard.characterization.spec has 4 failures that also fail on main. CBX-W3/W4 can start once #164 merges.
- VALAKUT-PROMPT: webatrice PR for MDFC tablerow 0 -> played as land; front face now decides
- 2026-12-05 SEL-OTHER: PR #248 (d5bd0038a) StrictlyOther/non<Color>/MultiColor/EQ numeric selectors run; nonColorless stays manual
- 2026-12-05 TAPS-TRIGGER: PR #247 adds the Explore effect (CR 701.44) and notes Taps for attackers tapped on confirm; explore_test, combat_test, proliferate_test, forge_coverage_test pass.
- 2026-12-05 MULTIPLY-COUNTER claimed (branch multiply-counter): rules/effects/multiply_counter.cpp, effects/multiply_counter_handler.cpp, tests/movecard_tests/multiply_counter_test.cpp
- 2026-12-05 HIDDEN-KW-CANTBLOCK claimed (branch hidden-kw-cantblock): combat_restriction.*, effect_static.* (no edit expected)
- 2026-12-05 DURATIONS-PUMP claimed (branch durations-pump): server_card_effects.cpp Pump area, script_support.cpp Pump/PumpAll, tests/movecard_tests/durations_pump_test.cpp
- 2026-12-05 CTR counters: Dan approved the mockup. Glyphs: Mana font, except charge=bolt, shield=shield, time=clock (lucide). Lore token only on cards without the Saga chapter display. Tokens on the left edge. Nothing claimed or started.
- 2026-12-05 CHANGE-TARGETS claimed (branch change-targets): effects/change_targets.cpp, change_targets_handler.cpp, copy_spell*, copy_spec.*
- 2026-12-05 SEL-OTHER claimed (branch sel-other): valid_selector.*, tests/rules/valid_selector_test.cpp
- 2026-12-05 AMASS-PROTECT claimed (branch amass-protect): rules/effects/amass.cpp, network effects/amass_handler.cpp
- 2026-12-05 wave 6s started (orchestrator, scratchpad wave6s-status.md): DURATIONS-PUMP (owns server_card_effects.cpp, keyword_grant, gain_control), SEL-OTHER, CHANGE-TARGETS, MULTIPLY-COUNTER, MANA-SUB, HIDDEN-KW-CANTBLOCK (Effect statics), AMASS-PROTECT, MAYPLAY-GY. Queued: SAC-DISCARD-MODE, REPL-UNTAP-PREVENT (after TAPS-TRIGGER), I-009 claimed for wave 6s, MANA-EACHCOLOR.
- Older entries (2026-12-04 through pre-Wave 6s) archived in [[Plan-Log-Archive-2026-12-04-to-05]].

# Cockatrice rules: shared plan (started 2026-12-04)

This is the shared coordination doc for every Claude session and agent working on the Cockatrice rules. Read it before starting work and update it when you start, finish or change direction.

- **Server:** DanFLewis/cockatrice-commander. PRs go into `commander-rules`; local checkout `C:\Users\Dan\projects\cockatrice`.
- **Client:** DanFLewis/webatrice. PRs go into `main`; local checkout `C:\Users\Dan\projects\webatrice`.
- **Plans:** shared plans and design docs live in this wiki (`cockatrice-commander.wiki`, e.g. [[Home]], each `plan-*` / `design-*` / `wave*-plan` page). Local helper scripts remain in `C:\Users\Dan\projects\cockatrice-plans\`.
- **Protocol numbers:** [[proto-numbers]] in this wiki (`proto-numbers.md`).
- **PR & coverage truth:** GitHub PRs/Issues are the source of truth for open and merged work; `docs/forge-coverage.md` (enabled-face counts / sole blockers, refreshed at each wave boundary) is the primary source of truth for server feature prioritization, with `deck-audit.md` and live-play issues as secondary Commander tie-breakers.

## Rules for everyone
- Keep as many non-colliding slices running as possible; when the queue runs dry, plan further ahead (Dan 2026-12-05).

1. **Claim before you start.** Add a row under "Claims" naming your session or agent, branch, worktree and the files or area you will touch. Check the table first and don't take files someone else has claimed. Remove your row when your PR merges or you stop.
2. **Protocol numbers.** Reserve any new proto number (notice type, command, event, response, state field, card attribute) in `proto-numbers.md` before using it. Edit only your own line.
3. **Never work in another session's checkout.** Each branch gets its own `git worktree` cut from `commander/commander-rules` (server) or `origin/main` (webatrice). Prefer independent branches off default; stack at most 1 deep only when an open PR explicitly owns a shared file (see `owned.sh`), otherwise park.
4. **Before building or committing,** check `git status`. Stage only your own files. No force-push, and no Co-Authored-By or Generated-with lines.
5. **Manual play must always work.** Rules automation assists play and never blocks it.
6. **Talk through the Log.** Questions, heads-ups ("I'm changing X, which you also touch") and handoffs go in the Log at the bottom, newest first, each entry prefixed with date, time and who you are. Decisions only Dan can make go under "Decisions"; don't decide them yourself.
7. **Keep edits small.** Change only the rows or lines that are yours, then re-read the file before you write it, because several agents edit it.
8. **Don't read this whole file.** Use `bash C:/Users/Dan/projects/cockatrice-plans/plan.sh`: `toc` (headings + line numbers), `section <text>`, `issues [open|claimed|pr|fixed]`, `log [n]`, `claims`. To edit, read only the lines `toc` points to (Read with offset/limit).
9. **Green baselines, P0 CI priority & `pr-watch` merge gate.** Never normalize red tests on `main` / `commander-rules`. Do not freeze parallel non-colliding feature slices, **but** restoring green `Server Tests` (`commander-rules`) and `Web Tests` (`main`) baselines is always **P0 (highest priority)** and merges first. Hard `pr-watch` merge gate: never ignore a compile break or regression on HEAD as "pre-existing", run the full fast suite (`ctest -LE bench` on server / `test:integration` on webatrice) locally before merging PRs that touch core resolver, undo, static/replacement, or board-interaction/websocket files, and run `ctest -R proto_numbers_test` whenever `.proto` or `docs/proto-registry.md` changes (even on a clean rebase, since `docs/proto-registry.md` uses `merge=union`). GitHub Actions runs post-merge `push`-only checks (`server-tests.yml` on `commander-rules` with `cancel-in-progress: false`, `web-tests.yml` on `main`); inherited upstream workflows stay muted to `workflow_dispatch:` only.
10. **State lifecycle checklist.** Any server PR that adds fields to `Server_Card` or `Server_Game` must include a 1-line check in the PR body: cleared on zone change? serialized on reconnect? reverted on undo?
11. **Centralized state mutators.** Route core server transitions (`setCardTapped`, `moveCard`, `modifyCounters`, `dealDamage`, `changeLife`) through single authoritative helpers that emit triggers, run replacements, and record undo rather than duplicating hooks per call site.
12. **Rank by enabled faces & bundle unlocks (no low-yield fillers).** New server slices are prioritized by quantity of newly enabled card faces across `docs/forge-coverage.md` **and** bundle-cleared / unblocked face counts (`FORGE_COVERAGE_DUMP` co-occurrence bundles in `remaining-blockers-full.md`), unmodelled `K:` keyword face counts (since `checkKeywords` is currently informational-only), and open [[Still-Manual]] rows (half weight), excluding shelved non-Commander/Alchemy/Planechase/Archenemy/Un-set faces (~946 faces: schemes/contraptions/Planechase/Alchemy/stickers/Ante). Maintain a parallel Commander Staple Quick-Wins lane from `deck-audit.md` plus live-play bug fixes.
13. **GitHub is the source of truth for PRs.** Do not manually mirror open/merged PR tables in `Plan.md`. Keep `Plan.md` under ~20 KB by periodically archiving old `## Log` entries into dated archive pages.
14. **Local resource budget (20 cores / 32 GB RAM).** Route all C++ configures/builds/compiling `ctest` runs through `bash C:/Users/Dan/projects/cockatrice-plans/build-slot.sh` (6 half-slots = 12 max jobs + memory guard: `--light` / `-j 2` for warm incremental partial builds, `--heavy` / `-j 4` for cold/proto/server builds), reuse `recycle-worktree.sh`, and build only targeted `--target`s. Route Webatrice `vitest` / `vite build` / `tsc` / `playwright` runs through `bash C:/Users/Dan/projects/cockatrice-plans/web-slot.sh` (2 slots; `--exclusive` for Playwright) and pass `--maxWorkers=3` (or `2` for single-spec runs) to Vitest instead of the 75%/15-worker default. Periodically run `clean-builds.sh` to trim stale merged build folders.
15. **Still-manual gaps count as partial blockers.** Every slice records what it leaves manual with `manual-gap.sh` (wiki page [[Still-Manual]]) and lists it in the PR body. When ranking under rule 12, open Still-Manual rows count by their face estimate, at half weight against a sole blocker, since the cards already work by hand.

## Claims

| Who | Branch / worktree | Area / files | Since |
|---|---|---|---|
| rules-loop session (Opus) and its workers | recycled worktrees, claims in scratchpad claims-*.txt | wave 9: in review: `W10-STAPLES-MANA-AMOUNT` #529, `API-SMALL-4` #536 (stacked on #523), `TRIGGER-MODES-5` #534, `CONT-GRANTS-5` #533 (stacked on #522), `W10-MANA-PAYCOST-BUNDLE` #532, `CHANGEZONE-V6` #531, `TOKEN-TAIL` #530, `REPLACE-MOVED-2` #528, `W10-WEB-BADGES` webatrice #245, `BRANCH-SUBABILITY` #527, `CI-FIX-STALE-EXPECTATIONS` #535 (P0), `W10-SELECTOR-BLOCKING` #526, `W10-COUPLED-PUMP-AND-SUPPORT` #525, `W10-AURA-ATTACH` #524, `API-SMALL-3` #523 (Connive, Endure, ProtectionAll), `CONT-GRANTS-4` #522 (Animate RemoveLandTypes, AddAllCreatureTypes, ChosenType), `TRIGGER-MODES-4` #520 (UnlockDoor, AttackersDeclaredOneTarget), `THIS-TURN-ENTERED` #519 (ThisTurnEntered selectors), `GAINCONTROL-DURATION` #517 (LoseControl, Duration) (#488-#516, #518, #521 merged 2026-12-07; #517 on hold for review fixes). running (12-07 20:15): none; in review from this window: `W10-TOKEN-OWNER-TARGETED` #541, `W10-GRAVEYARD-REDIRECT-MILL-COUNTER` #544 (stacked on #541), `ci-fix-gapguard` #537 (P0), `W10-COPY-EXCEPTIONS` #538, `CARDFACTS-NAME-MANACOST` #539, `CONTROL-TIMESTAMP` #540, `W10-SPELLCAST-EXILE-AND-GRAVE` #542, `W10-CHANGEZONE-REANIMATE` #543 (StaticEffect only).   Merged: #481 MAYLOOKAT-FIX, #480 CI-FIX-LKI-CRLF, #479 COMBAT-REQS, #478 MINIGAMES, #476 MAYLOOKAT-TOPLIB, #475 PUMP-PARAMS, #472 EXPR-AMOUNTS-3, #471 GAP-GUARD-ZERO, #470 CHANGEZONE-V3, #469 STAPLES-2, #468 SACRIFICE-PARAMS, #467 SEEK-MAKECARD, #465 MANA-QW, #464 API-SMALL-1, #463 CONT-GRANTS-2, #460 K-TAIL, #457 LKI-TRIGGERED, #456 REMEMBERED-PLAY, #461 TRIGGER-GATES-2, #462 REPLACE-QW-2, #459 CANTATTACH, #458 FORETELL-PAY, #455 CHANGEZONE-V2, #450 SET-PT-STATION, #451 REPLACE-QW, #452 DELAYED-TRIGGER, #453 BOLSTER, #442 MORPH-TIDY, #443 CONDITION-GATE, #444 KW-SUSPEND2, #445 POPULATE, #447 UNLESS-COSTS, #446 ATTACH-NONSPELL, #449 STAPLES-1. Next when a slot frees (also see wave9-next-candidates.md): TRIGGER-MODES-3 after TRIGGER-GATES-2, FIGHT-DIVIDED after CHANGEZONE-V3, MAYLOOKAT-TOPLIB after CONT-GRANTS-2 (continuous.cpp) | 2026-12-07 |

## Active Wave & Direction (Wave 9 — Shared Engine Primitives, Bundle Unlocks & Webatrice Parity)

Open/merged PR tracking lives directly on GitHub (`DanFLewis/cockatrice-commander`, `DanFLewis/webatrice`). Active wave plan: `C:\Users\Dan\projects\cockatrice-plans\wave9-plan.md` (full 3-layer blocker dataset: `remaining-blockers-full.md`; `2b558b2bb` / `429d65cd9` baseline: `19,421` full / `54.8%`, `3,039` partial / `8.6%`, `13,011` manual / `36.7%`).

### P0 — Green Baselines, Wave 8 Drain & CI/Coverage Guardrails
1. **Monitor `Server Tests` (`ae5c61514`) & keep `Web Tests` green:** `#436`, `#424`, `#432`, `#434`, and `#435` merged cleanly; keep `commander-rules` and `webatrice/main` green ahead of features (`pr-watch-brief.md`).
2. **Drain remaining Wave 8 work:** `KW-SUSPEND2`, `KW-MORPH`, and `webatrice#238` (`vendor/cockatrice` bump).
3. **Orchestrator unity & CI/coverage hardening:** keep the stateful `resolveImpl`/`undo` core unified in `server_card_effects.cpp` (routing self-contained APIs into `effects/*_handler.cpp` via `EffectHandler` + `ResolveUndoStep::Handler`); wire `sim_runner --tier=a` into `server-tests.yml` for 4P runtime regression gating; add informational `ValidTgts$` selector & `Cost$` v1 payability audits to `forge_coverage_test`.

### P1 — Tier 1: Shared Engine Primitives (Highest Overlap & Bundle Synergy)
Because `8,621` (`53.7%`) of blocked faces have 2+ blockers, solving these 5 shared primitives clears **~2,700–3,000+ faces** directly (and Tier 1–2 combined lift automation from `54.8%` → `~67.4%` overall / `~70%+` paper Commander):
1. **`CONDITION-GATE`** (`ConditionPresent`/`Defined`/`Compare`/`CheckSVar` + `IsPresent`/`SVarCompare` across `A:`/`T:`/`S:`/`Token:`): collapses `329` rules, clears **610 faces (+348 synergy)**, touches **2,043**.
2. **`EXPR-COUNT-2`** (`Pump.NumAtt`+`NumDef` 45 exact-2, `TokenPower`+`TokenToughness` 38 exact-2, remaining `expr:*` + `static:count`): collapses `107` rules, **+728 cumulative cleared**, touches **1,855**.
3. **`LKI-TRIGGERED`** (`TriggeredNewCardLKICopy` 194, `TriggeredAttackerLKICopy` 94, `TriggeredTarget`/`Player`/`DefendingPlayer`): collapses `214` rules, **+497 cleared**, touches **1,213**.
4. **`CHANGEZONE-V2`** (`WithCountersType`+`Amount` 20 exact-2, `AlternativeDecider`/`DestinationAlternative` 21 exact-3, `ChangeType`/`Hidden`/`DefinedPlayer`/`Chooser`/`Shuffle`, `Origin.Exile/Hand/Command`): collapses `193` rules, **+641 cleared**, touches **1,800**.
5. **`REMEMBERED-PLAY`** (`RememberObjects`/`Changed`, `Play.Valid+ValidSA+nothing-remembered` 154 faces / 17 exact-3, `trigger/replacement:remembered`): collapses `312` rules, touches **1,612**.

### P2 — Tier 2: High-Yield Coupled Bundles & Commander Staple Quick-Wins (Parallel Lanes)
- **Coupled bundles:** `SET-PT-STATION` (`SetPower`+`SetToughness` on Continuous & `Station`: ~100+ faces, closes `Station` in `Still-Manual.md`), `CONT-GRANTS-2` (`AddSVar`+`AddTrigger`+`AddAbility`/`grants:*`: +281 cleared), `TRIGGER-GATES-2` (`Phase.TriggerZones`/`ValidPlayer`, `TriggerZones.Graveyard/Command/Exile`, `ChangesZone.Static`, `Werewolf`: +302 cleared), `ATTACH-NONSPELL` (92 cleared), `MAYLOOKAT-TOPLIB` (22 exact-3 / 12 decks), `POPULATE` (21 exact-3), `BOLSTER` (20 exact-3), `DELAYED-TRIGGER` (18+ exact-4), `UNLESS-COSTS` (203 cleared).
- **Commander Staple Quick-Wins (`deck-audit.md`):** `valid:hasABasicLandType` (16 decks — *Boseiju*), `ChangeZoneAll.ValidTgts` + `targets:ChangeZoneAll` (16 decks — *Bojuka Bog*/*Rakdos Charm*/*Endurance*), `expr:Mana.Amount` (15 decks — *Mana Drain*/*Nykthos*), `reflect:Is` (12 decks — *Plaza of Heroes*/*Chrome Mox*), `defined:Pump.You` + `Protection from everything` (12 decks — *Teferi's Protection*/*The One Ring*), `trigger-mana:effect` (8 decks — *Kinnan*), `mana-cost:Sac<1/Creature>` (7 decks — altars), `replacement:Moved.DBTap` (17 sole weight).

### P3 — Tier 3: `Still-Manual.md` Closures & Webatrice Parity (`webatrice#238` + 4 Open Issues)
- **Server:** `SpellCast` triggers firing on casts from exile (closes 3 `Still-Manual.md` rows at once: Foretell, Madness, Cascade); Foretell `{2}` payment (`~55` faces); `ETBReplacement` (`264`) / `etbCounter` (`52`) / `Class` (`46`) `K:` gaps.
- **Webatrice:** Morph/Disguise Cast face down & Turn face up UI (`~200` faces, largest `Still-Manual.md` item); open issues now narrowed to 4 (`#217` Suspend in progress, `#133` *Summon: Bahamut* needs retesting, `#157` Saga UX awaiting close/keep decision, `#235` low-priority duplicated commander; `#200`, `#195`, `#129`, `#108`, `#94` closed).

## Plans written, slices still queued

Planning and design docs live in this wiki (see [[Home]]; [[wave7-plan]] and [[wave8-plan]] retired/draining; earlier completed subsystem `plan-*` files remain for reference):
- **Active wave, blockers & PR queue:** [[wave9-plan]] (Round 4 in flight via [[wave9-next-candidates-4]]), [[wave10-plan]] (queued next: silent `Still-Manual` fixes, submitted Commander staples, coupled bundles & Webatrice parity), [[remaining-blockers-full]], [[deck-audit]] (local PR-watch queues in `cockatrice-plans\pr-watch-queue.md`, `pr-watch-brief.md`).
- **Webatrice UX:** [[plan-combat-ux]], [[plan-counters-ux]], [[plan-webatrice-ux-polish]].
- **Reference designs:** [[design-i009-tgtzone-stack]], [[design-phasing]], [[design-4p-simulator]], [[design-priority-decks]].

## Decisions for you

1. **Enter-tapped on manual moves:** decided yes (2026-12-04). Applied in replacement S1.
2. **Passive highlighting mode:** decided (2026-12-04): limit it to hovering. Highlight legal targets only while aiming and while hovering a spell on the shared stack.
3. **Trigger flood cap:** decided yes (2026-12-04): soft cap ~25 offers/command, 50 pending/player, notice 35 `TRIGGER_FLOOD_CAPPED`.
4. **Account registration lockdown model (GH webatrice#24 / I-005):** shelved (Dan 2026-12-05, no lockdown for now; config-only options in `issues/I-005.md`).
5. **Combat UX: hide blocks until every defender confirms?** pending (2026-12-05). Recommendation: keep them visible (matches rules, avoids server change).
6. **Counters: canonical ids for keyword counters (CTR-S1):** decided yes (2026-12-05, Dan: "do it"). Ids 111–125 for the 15 CR 122.1b keyword counters.

## Issues (bugs and fixes; one line each, oldest first)

Format, so `plan.sh issues` can filter it. Keep it one line; put long details in `issues/<id>.md`:

`- [open] I-001 server|webatrice: short title. Details. Reported by <who> <date>.`

Change only the tag as it moves: `[open]` -> `[claimed: <who>, <branch>]` -> `[pr: <url>]` -> `[fixed]`. Never reuse an id.

- [fixed] I-001 webatrice: improve app cachebusting on deploys without busting cached card images (GH webatrice#23, merged https://github.com/DanFLewis/webatrice/pull/32). Versioned app/SW cachebusting while preserving `card-images` caches. Reported by Dan 2026-12-04.
- [fixed] I-002 server|webatrice: email signups not working at all (GH webatrice#30, merged https://github.com/DanFLewis/webatrice/pull/35, https://github.com/DanFLewis/cockatrice-commander/pull/13). Moved activation dialog state to external `activationAttempt` store; fixed `QxtSmtp` RFC 5321 EHLO/HELO and STARTTLS `acceptallcerts`. Reported by Dan 2026-12-04.
- [fixed] I-003 server|webatrice: Create Game with "Automate card effects" fails without explanation when server has no Forge cardsfolder (GH webatrice#17, merged https://github.com/DanFLewis/cockatrice-commander/pull/21, https://github.com/DanFLewis/webatrice/pull/36). Advertise `supports_card_effect_automation` in `Event_ServerIdentification` field 6, `--forge-cardsfolder`, `CommandFailureNotices.tsx`, and disabled toggle in `CreateGameDialog.tsx`. Reported by Dan 2026-12-04.
- [fixed] I-004 webatrice: add a dedicated Commander slot to decklists (GH webatrice#21, merged https://github.com/DanFLewis/webatrice/pull/38). Dedicated Commander + Partner slot bar at top of `DeckMainPane`, preserving `.cod` `isCommander` storage. Reported by Dan 2026-12-04.
- [shelved: Dan 2026-12-05, no lockdown for now; config-only options 1-3 in issues/I-005.md if signups become a problem] I-005 server|webatrice: restrict account creation and login to prevent random signups (GH webatrice#24). Client `RespRegistrationRequired` display fixed in webatrice PR #35. Reported by Dan 2026-12-04.
- [fixed] I-006 server|webatrice: Pinnacle Monk // Mystic Peak misbehaves when played as Mystic Peak (MDFC back face). Merged server https://github.com/DanFLewis/cockatrice-commander/pull/242 + webatrice https://github.com/DanFLewis/webatrice/pull/162. Reported by Dan 2026-12-05.
- [open] I-007 server: Heartwood token (Forge tokenscripts/rg_a_heartwood.txt, used by Aerid Konstrari, Hungering Puppetbeast, Tenured Tethermage and the Soul Tether cards) must reach the server. No code change: servatrice reads token scripts from the Forge checkout once at startup (`servatrice.cpp initServer`), and the script landed in Forge ddaa5a06 on 2026-12-04, so a server whose forge checkout is older needs `git pull` in forge-cards (tokenscripts must be in the sparse checkout) and a servatrice restart. Scripts are never vendored. Clients also need a Heartwood token in their card database to show the art. Reported by Dan 2026-12-05. Agents: do not claim (Dan 2026-12-05).
- [fixed] I-008 server: tutors, fetches and digs refused with "a card in the library can't be checked against X; search by hand" when any one library card had no readable script (merged https://github.com/DanFLewis/cockatrice-commander/pull/243). Fixed in `CardScriptLibrary/factsOf`, plus unchecked-card marking and 25% threshold. Reported by Dan 2026-12-05.
- [fixed] I-009 server: TgtZone$ Stack targets moved off the stack with no resolve + undo (merged https://github.com/DanFLewis/cockatrice-commander/pull/299). Still manual: `Play.TgtZone`, `Clone.TgtZone`, `Effect.TgtZone`. Reported by tgtzone slice 2026-12-05.

## Log
- 2026-12-08 PR-WATCH: #541 W10-TOKEN-OWNER-TARGETED merged c1c140341 after fix 6a664d2bb (Targeted read only as TokenOwner, per loop review).
- PR-WATCH: merged #543 CHANGEZONE-STATIC as 7ed6554f2 (fix 85faecec0: support check refuses StaticEffect$ from non-battlefield/graveyard origins; coverage unchanged)
- 2026-12-07 PR-WATCH: merged #544 W10-GRAVEYARD-REDIRECT-MILL-COUNTER as 3b3ff3771 (dropped #541's stacked commits, format fix 3f0034963; #541 still open)
- 2026-12-08 PR-WATCH: merged #536 API-SMALL-4 Detain as 4fe0e5ce5 (no fixes; api_small_4 4/4 and gap_guard 5/5, with and without cardsfolder).
- 2026-12-07
- 2026-12-07 PR-WATCH: #542 W10-SPELLCAST-EXILE-AND-GRAVE merged eeeea34af (comment/format fix f56ffcf91; 4 targeted tests green both FORGE modes)
- 2026-12-07 w10-graveyard-redirect-mill-counter -> #544 (Counter redirects to exile; Mill refuses under a redirect; stacked on #541; Next: apply redirects to Mill)
- 2026-12-07 w10-changezone-reanimate -> #543 (ChangeZone StaticEffect only; Next: OriginAlternative, ExiledWith)
- 2026-12-07 w10-spellcast-exile-grave -> #542 (SpellCast for exile/graveyard/library casts; face delta 0; Next: Foretell cost gating, Madness flow)
- w10-token-owner-targeted -> #541 (row 13 a+b)
- 2026-12-07 19:50 orchestrator: launched w10-spellcast-exile-grave, w10-graveyard-redirect-mill-counter, w10-changezone-reanimate (slice-worker/sonnet); 4 in flight; 5h 6%, weekly 55%; HEAD red, P0 #537 open
- control-timestamp-returnto -> #540 (#517 until-source layering, #505 static recompute; owned.sh not run)
- cardfacts-name-manacost -> #539 (Devotion, DevotionDual, DifferentCardNames; CardFacts name/manaCost)
- w10-copy-exceptions #538: Clone exceptions AddTypes/AddKeywords/SetPT; Next: token-copy exceptions, NonLegendary, TriggeredCardLKICopy
- ci-fix-gapguard #537 P0: gap_guard allowlist fizzle (608.3b server-applied) + 2 stale SupportCheck tests after #531; test-only
- 19:4x launched control-timestamp-returnto (Dan-approved via PR-WATCH, R517); 5h 1%, weekly 55%; 5 in flight
- 19:33 launched ci-fix-gapguard (P0), w10-copy-exceptions, w10-token-owner-targeted, cardfacts-name-manacost; 5h 1%, weekly 55%; 4 in flight
- 2026-12-07
- 2026-12-07
- 2026-12-08 PR-WATCH: merged #533 CONT-GRANTS-5 as e6539c8f3 (restacked onto #522 squash, pushed 118b5e198).
- 2026-12-08 PR-WATCH: webatrice #244 merged 9ec6f29bd (vendor 72545f7e3, includes #535; protocol same as server head)
- 2026-12-08 PR-WATCH: commander-rules red locally: GapGuardTest.ManualPlayNotesRouteThroughTheRecorder fails on attach_handler.cpp fizzle note (#524 a1eefba97); needs a CI fix.
- 2026-12-08 PR-WATCH: merged #517 GAINCONTROL-DURATION (0c715a7f5) with review fixes: CR 611.2b start check, LoseControl baseline, per-game guard; CR 613.7 returnTo still awaits Dan
- 2026-12-08 PR-WATCH: merged #531 CHANGEZONE-V6 as 61e982d0d after #535; no foreign hunks; gap_guard red on base from #530 (attach_handler fizzle notice)
- 2026-12-08 PR-WATCH: merged #522 CONT-GRANTS-4 as 15009f29b; mana_test 36/36 both modes after #535.
- PR-WATCH: #526 W10-SELECTOR-BLOCKING-AND-AUDIT merged 40e9a668a (fixes: audit uses TargetSpec, blocking gated on confirmed blocks; ValidTgts 97.1%)
- 2026-12-08 PR-WATCH: #530 TOKEN-TAIL merged be6b43e13 after #535; fix 4ea553eb4 (older Role leaves only when the new Role attaches)
- 2026-12-08 PR-WATCH: #527 BRANCH-SUBABILITY merged 7a6798f99 after CI fix #535; card_script_test green on merge
- 2026-12-07 PR-WATCH merged #528 REPLACE-MOVED-2 as c285147 (fixes: AddToken that-many, 616.1 refusals, 614.12 self/simultaneous)
- PR-WATCH: #529 W10-STAPLES-MANA-AMOUNT merged f6700dc0d after #535; no fixes; mana tests green on merged tree.
- 2026-12-08 PR-WATCH: merged #534 TRIGGER-MODES-5 as e352e7557 after CI fix #535.
- - 2026-12-08 PR-WATCH: merged #532 W10-MANA-PAYCOST-BUNDLE as 72545f7e3 after #535; no fixes; follow-up: webatrice ability_key, Phyrexian life check
- 2026-12-08 PR-WATCH: merged #525 W10-COUPLED-PUMP-AND-SUPPORT (a0537f946) after CI-fix #535; Support$ N automated, +14 faces.
- 2026-12-08 PR-WATCH: merged #524 W10-AURA-ATTACH (a1eefba97) after CI fix #535; added protection-refusal test ae655fa6e
- - 2026-12-08 PR-WATCH: merged #535 CI fix (stale ThisTurnEntered/Fear/GE2 expectations) as ccf2a582d; 10 test exes green both FORGE_CARDSFOLDER modes.
- 2026-12-07
- PR-WATCH: #534 TRIGGER-MODES-5 reviewed+tested at 017646d7f, held for #535 (ready to merge)
- 2026-12-08 PR-WATCH: #527 BRANCH-SUBABILITY reviewed OK at d3dde6090, held for CI fix #535
- #529 W10-STAPLES-MANA-AMOUNT: Combo Any/colours with any Amount (+4 faces); count_expr.cpp untouched, CARDFACTS hold freed
- #536 API-SMALL-4: Detain (+11), stacked on #523; AddPhase/SkipPhase, ConniveNum, Earthbend manual
- PR-WATCH: webatrice #245 W10-WEB-MECHANIC-BADGES merged 8eb4db3d2 (max-len fix ef46bef77; vitest 806+326, tsc, vite build OK)
- #535 CI-FIX-STALE-EXPECTATIONS: 17 stale test expectations updated (tests only), matches run 47947449742 list
- #534 TRIGGER-MODES-5: Transformed, CounterAdded (+34); rest manual
- - 2026-12-08 PR-WATCH: #523 reviewed, Connive draw-replacement fix 20ac96d04 pushed; held for the CI-fix PR
- #533 CONT-GRANTS-5: Animate Abilities$ grants activated abilities (+18/+22), stacked on #522
- #532 W10-MANA-PAYCOST-BUNDLE: granted-mana PayCost, Phyrexian/snow/twobrid, Escape exile pick; 2 base failures (ThisTurnEntered expectations) noted
- Budget: applied Fable token advice (budget-rules.md): max 6 in flight, Sonnet-only slices, 60-request cap, launch gate 5h%+2.5x(n+1)<=85, no launches before 19:31 reset
- CHANGEZONE-V6 #531 in review (+181 faces incl. merge; TargetsWithDefinedController); ParentTarget left manual
- TOKEN-TAIL #530 in review (+172 faces: token ActivationZone, Attach after RememberTokens, Role uniqueness)
- REPLACE-MOVED-2 #528 in review (+27 faces: global ETBTapped, AddToken); W10-WEB-BADGES webatrice #245 in review
- BRANCH-SUBABILITY #527 in review: Branch check uses trigger scope and target (+5 faces); mana SubAbility riders left manual
- - 2026-12-07 PR-WATCH: #522 CONT-GRANTS-4 fixed (ee0ae9c6d: Animate land types drive intrinsic mana; AddAllCreatureTypes timestamp order), tested; HOLD until CI-fix PR merges
- W10-SELECTOR-BLOCKING #526 in review: blocking facts from CombatState, ValidTgts audit 76.7%->97.1% supported; 0 faces moved
- #523 API-SMALL-3 to PR-WATCH (+46); #518 merged; API-SMALL-4 started (Detain, ConniveNum, AddPhase/SkipPhase, Earthbend); CHANGEZONE-V6 told to ship at turn limit
- #521 merged (squash 1366e2d2c + CreatureType fix); MANA-AMOUNT told to rebase onto commander-rules; #517 on hold for review fixes
- 2026-12-07 PR-WATCH: #521 EXPR-AMOUNTS-4 merged 1366e2d2c (fix c7d394260: $CreatureType skips non-creature subtypes)
- #522 CONT-GRANTS-4 to PR-WATCH (+47); CONT-GRANTS-5 started, stacked on #522 (continuous AddTrigger/AddType family, Animate ability grants, RemoveAllAbilities)
- 2026-12-07 PR-WATCH: merged #518 COMBAT-STATICS (58959905e); Pump grants Fear/Intimidate/Skulk/Shadow/Horsemanship, flagged unchecked like printed evasion; combat_restriction_test 34/34 x2
- PR-WATCH R519: merged #519 THIS-TURN-ENTERED as e6bd5daa7 (rebased on #516 and #520; this_turn_entered_test 9/9 with cardsfolder, 8+1 skip without)
- #521 EXPR-AMOUNTS-4 to PR-WATCH (+29); W10-STAPLES-MANA-AMOUNT started, stacked on #521; CARDFACTS-NAME-MANACOST queued after SELECTOR-BLOCKING
- 2026-12-07 PR-WATCH: R520 merged #520 TRIGGER-MODES-4 (ae4f5bf75); no fixes; proto ServerInfo_Card 45 unlocked_doors; trigger_modes_4/attacks/spec tests pass both cardsfolder modes
- Wave 10 early starts: MANA-PAYCOST, PUMP-AND-SUPPORT, SELECTOR-BLOCKING (on #519), AURA-ATTACH, WEB badges; COPY-EXCEPTIONS/TOKEN-OWNER/MANA-AMOUNT held for running file owners
- 2026-12-07 PR-WATCH: #517 GAINCONTROL-DURATION held (live tasogare claim 23:15Z); tests green on rebase over dc286cb09; fix Untap 611.2b, LoseControl baseline, static running guard before merge
- TRIGGER-MODES-4 #520 handed to PR-WATCH (head 8f0750b11, +43 faces, UnlockDoor + Room door state proto field 45, AttackersDeclaredOneTarget); TRIGGER-MODES-5 started stacked on #520
- 2026-12-07 WAVE10-PLAN (Dan): Planned Wave 10 (15 PRs across silent Still-Manual fixes, submitted Commander staples, coupled multi-blocker bundles & Webatrice parity; 9 combined + 6 kept separate; 7 parallel-safe alongside Round 4) in wave10-plan.md.
- Round 5 started: REPLACE-MOVED-2, TOKEN-TAIL, BRANCH-SUBABILITY, CHANGEZONE-V6 (#512-#516 merged, unblocked)
- THIS-TURN-ENTERED #519 handed to PR-WATCH (head ab3e94ff7, +50 faces, per-turn entered record in TurnHistory)
- COMBAT-STATICS #518 handed to PR-WATCH (head c85cc85f4 incl. clang-format, +34 faces, Pump evasion keywords; block-count/damage statics manual)
- PR-WATCH R516: merged #516 CHANGEZONE-V5 as 6c1d9c766 (restacked after #512, APNAP chooser-order fix 986b20fbe)
- GAINCONTROL-DURATION #517 handed to PR-WATCH (head 7b3bb8b2d incl. clang-format, +24 faces, until-source/timed control return)
- - 2026-12-07 PR-WATCH: R515 merged #515 TOKEN-ATTACHED (dc286cb09); re-cast RespContextError was a test helper picking the undo-restored spell (duplicate arrow), strong test restored; declaration moved to effect_handler.h
- candidates-4 written; started API-SMALL-3, COMBAT-STATICS, EXPR-AMOUNTS-4
- 2026-12-07 PR-WATCH: #513 TRIGGER-GATES-3 merged fc337cb8b (clean rebase on #514, no fixes; follow-ups: server offer test for SpellCast/Attacks from Graveyard/Command, undo restore of activationCounted)
- 2026-12-07 PR-WATCH: #514 CHARM-CHOICE-TAIL merged a3c3489df; YourLastCombat left manual (no per-player combat history; 2 faces), Combo W Chosen offers W unchosen
- 2026-12-07 PR-WATCH: #512 VALID-TAIL merged fd710db6f (clean rebase on #511, no fixes; enchanted/HasCounters, X bound for DestroyAll/GainControl, +98 faces)
- CHANGEZONE-V5 #516 handed to PR-WATCH (head fbc9ffc75 incl. clang-format, +22 faces, DefinedPlayer per-player choosers; includes #512, merge after it)
- started THIS-TURN-ENTERED (stacked on #512)
- TOKEN-ATTACHED #515 handed to PR-WATCH (head 6287296fd, +157 all-automated faces vs doc base; AttachedTo blocker cleared)
- - 2026-12-07 PR-WATCH: merged #511 CHANGEZONE-V4 (24edca232), clean, no build; forge_coverage 21500->21541.
- started TRIGGER-MODES-4 and GAINCONTROL-DURATION (round 3 brief wave9-cand3c-brief.md)
- CHARM-CHOICE-TAIL #514 handed to PR-WATCH (head d9eca3b87, +177 faces: ChoiceRestriction, Produced Chosen)
- TRIGGER-GATES-3 #513 handed to PR-WATCH (head 37846a848, +112 faces: ActivationLimit, OptionalDecider, Graveyard/Command TriggerZones)
- Started CHANGEZONE-V5 (DefinedPlayer, cmc X on ChangeZone) in VALID-TAIL's slot
- VALID-TAIL #512 handed to PR-WATCH (enchanted, HasCounters, cmcLEX/EQX X binding; +98 faces; head 1f715525f)
- Started TOKEN-ATTACHED in CHANGEZONE-V4's freed slot
- CHANGEZONE-V4 #511 handed to PR-WATCH (Tapped, Shuffle; +41 faces; head be3c52863)
- Hold over 16:32; #488-#510 merged; started CHANGEZONE-V4, TRIGGER-GATES-3, CHARM-CHOICE-TAIL, VALID-TAIL (brief wave9-cand3b-brief.md)
- 2026-12-07 PR-WATCH: #510 REAL-CARD-TESTS merged 096e6c533 (clean, no build; fixes RealCharmEachCreatureHurtsItsController + 5 other real-card tests)
- 2026-12-07 PR-WATCH: #508 API-SMALL-2 (Learn/EachDamage/RemoveFromCombat) squash-merged e1951fdf6; clean rebase on #507, compile check only, no fixes.
- - 2026-12-07 PR-WATCH: #507 TRIGGER-VALID-SADDLE merged 9ab801dcd (clean review, compile check only)
- API-SMALL-2 #508 handed to PR-WATCH (Learn, EachDamage, RemoveFromCombat; +44 faces; head 5ae29a24e)
- 2026-12-07 PR-WATCH: #505 CONT-GRANTS-3 held: live loop-session claim; NEEDS-CHANGE: a later Control Magic leaving doesn't hand control back to an earlier one still attached (CR 613.7)
- #507 TRIGGER-VALID-SADDLE to PR-WATCH (+39; K:Saddle synthetic, IsSaddled/wasCastByYou)
- 2026-12-07 PR-WATCH: #506 PUMP-TAIL reviewed CLEAN, held on a live adversarial-review claim (20:59Z); worktree cockatrice-pump-tail kept for the merge pass.
- #505 CONT-GRANTS-3 to PR-WATCH (+29, GainControl static; AddTrigger/AddStaticAbility/RemoveAllAbilities/CanBlockAmount logged manual)
- #506 PUMP-TAIL to PR-WATCH (+23; GainControl durations logged manual, need server_card state)
- #502 LOSELIFE-TARGETED to PR-WATCH (+40); slices paused by 5h limit, resumed; no new slices until Dan's interview ends 16:30
- 2026-12-07 STILL-MANUAL-PRE350 (Dan): Audited all 345 merged PRs #1-#349 in 3 parallel streams vs bcfc5e00d; added 43 verified silent-runtime/partial gaps and refined 9 rows in Still-Manual.md (now 18 done, 243 open); refreshed remaining-blockers-full.md Section 4.
- 2026-12-07 WAVE9-DRAIN (Dan): Merged remaining server PRs (#497,#487,#483,#466,#488,#495,#474,#485,#494,#501,#500,#473,#496,#477,#489) + P0 CI #503 + COV-REGEN10 #504 (full 54.8%->60.2%, weighted priority decks 65.2%->71.1%); merged webatrice#242 Morph/Disguise+Suspend UI; audited Still-Manual.md (16 done, 201 open); bumped ccache to 30G.
- 2026-12-07 PR-WATCH: #501 DESTROY-REMEMBER review CLEAN, held behind #474 (waits on #466); restack = cherry-pick 0f111b567 720419df0
- PR-WATCH: #491 RING-TEMPTS merged 339133bb1 (fixed 701.54 no-bearer tempt trigger + 701.54c control change)
- #501 DESTROY-REMEMBER to PR-WATCH (+27, after #474); CONT-GRANTS-3 relaunched for GainControl static only
- 2026-12-07 PR-WATCH: #492 DISCARD-TRIGGERED merged f59ff9f0e; fix keeps TriggeredTarget manual unless ValidTarget is player-only (not DealtOnce), +3-player test
- TRIGGER-VALID-SADDLE started (batch 3 #8)
- PR-WATCH R498: #498 review CLEAN; held on #492 (still open), released; restack needs valid_selector resolution + targeted retest
- #500 REPLACE-MOVED to PR-WATCH at ea133797f (+2, after #494); ETBTapped globals and conditional Untap parked on Still-Manual
- 2026-12-07 PR-WATCH: #499 ATTACH-CHOICES merged b5b850ddf (fix: unjudgeable Choices$ candidates refuse instead of silent drop; Move$ gates host skip)
- 2026-12-07 PR-WATCH: #493 ATTACH-PARAMS merged dd3081a1d (review clean, clean rebase after CI #486)
- #498 TRIGGERED-TARGET-2 to PR-WATCH at ce039b349 (rebased on #492, merged #490, tests pass)
- 2026-12-07 PR-WATCH: #484 RING-VENTURE merged ebd80e324 after CI fix #486 (CMakeLists conflict resolved; venture 6/6, gap_guard 5/5 x2)
- PR-WATCH: #497 MAYPLAY-STATICS-2 held at 2c979133e (fix: gated effect MayPlay stays manual; tests green after #486). Merge stopped after a classifier block was reported; ready to merge.
- PR-WATCH: #490 COMBAT-REQS-2 squash 1be62db9e after CI #486; dup OtherLinesAreNone commit dropped; combat/gain-control tests green
- batch 3 started: CONT-GRANTS-3, API-SMALL-2, REPLACE-MOVED, LOSELIFE-TARGETED, DESTROY-REMEMBER (wave9-next-candidates-3.md)
- PR-WATCH: merged #486 (fc4850041) CI fix: Effect triggers with non-battlefield TriggerZones stay manual (regressed by #461); OtherLinesAreNone uses CantTarget after #479; Server Tests 3218/3218 green (run 47862430047). #490's test swap is now redundant.
- ATTACH-CHOICES #499 to PR-WATCH (+2, Choices/Move via PickCards). TRIGGERED-TARGET-2 #498 opened (+41) but rebasing onto #492 fix a79ad12e6 (player-only rule vs card-valued TriggeredTarget)
- Server Tests red on commander-rules: effect_static TriggersSupportCheck L569 + CombatRestriction.OtherLinesAreNone (#479); PR-WATCH CI-fix PR in prep, merges held until it lands
- MAYPLAY-STATICS-2 #497 to PR-WATCH: +30 faces (price words read, host conditions gated); MayPlayLimit (~59) still manual; effect_static_test L569 Elsewhere fails, likely base
- REDUCECOST-X #496 to PR-WATCH: +62 faces (Permanent off-bf, Historic, YourStartingLife); Devotion and multi-zone counts still manual
- MINIGAMES-2 #495 to PR-WATCH: +37 faces, after #483; Clashed trigger + TwoPiles FaceDown/other zones still manual
- DAMAGE-PARAMS-2 #494 to PR-WATCH: +21 faces, re-cut on #488 cea124382, 4 tests pass
- ATTACH-PARAMS #493 (+6) to PR-WATCH; started ATTACH-CHOICES (after #493); queued TOKEN-ATTACHED (token AttachedTo, 41/8 sole) until #483 and #488 merge
- Started TRIGGERED-TARGET-2 (stacked on #492)
- DISCARD-TRIGGERED #492 (+41) to PR-WATCH
- Started MAYPLAY-STATICS-2
- RING-TEMPTS #491 (+28) to PR-WATCH; queued RING-BEARER (legendary, block restriction, level 2-4 triggers) until #490 merges (shares server_combat_restrictions.cpp)
- Started REDUCECOST-X (X-valued ReduceCost)
- COMBAT-REQS-2 #490 (ExchangeControl +15, CantBlockBy DefenderCtrl) to PR-WATCH
- Started ATTACH-PARAMS (Attach Choices/TargetMin/Move, token AttachedTo)
- REVEAL-FROM-HAND #489 (api:Reveal, +15) to PR-WATCH; started DAMAGE-PARAMS-2 (after #488) and DISCARD-TRIGGERED
- ALTER-ATTRIBUTE #487 (Suspected, +6 sole faces, proto field 44) and DAMAGE-PARAMS #488 (+94) to PR-WATCH
- COMBAT-REQS-2 hit turn limit (ExchangeControl in, +15 faces, untested); continuation running for tests + CantBlockBy + PR
- AURA-ATTACH dropped: Aura resolve-attach already shipped (ATT-S2). Started MINIGAMES-2 and COMBAT-REQS-2
- Started RING-TEMPTS (on #484) and REVEAL-FROM-HAND (on #485)
- REVEAL-LOOK #485 to PR-WATCH, +39 faces; Reveal-from-hand (~23) next
- 2026-12-07 PR-WATCH: #482 ALTER-REPEAT merged (5d9ae806c); repeat_each RealCharmEachCreatureHurtsItsController already failed on base (needs cardsfolder)
- RING-VENTURE #484 to PR-WATCH, +27 faces (Venture only); RingTemptsYou next
- FIGHT-DIVIDED #483 to PR-WATCH, +75 faces; AURA-ATTACH started stacked on fight-divided
- PR-WATCH: #479 COMBAT-REQS squash-merged 4cdce1176 after #480 (clean replay, no rebuild)
- 2026-12-07 PR-WATCH: #478 MINIGAMES Vote merged f07d5f6d9 (fix: votes in seat/turn order); vote_test+gap_guard_test 5/5 x2
- ALTER-REPEAT #482 to PR-WATCH (Repeat fixed count, +2; AlterAttribute next); repeat_each Charm test 13/14 to check on base
- ALTER-REPEAT: PR https://github.com/DanFLewis/cockatrice-commander/pull/482, alter_repeat 9/9, gap_guard ok, +2 faces; AlterAttribute next
- 2026-12-07 PR-WATCH: merged #481 MAYLOOKAT-FIX as c2cba267b (clean review, clean rebase, no rebuild)
- MAYLOOKAT-FIX #481 to PR-WATCH (own-toggle bug, look+reveal); DAMAGE-PARAMS continuation started
- PR-WATCH: merged #480 CI fix (strip 8 stray CRs in lki_paid_test.cpp:126 from #472; GCC compile break)
- COMBAT-REQS #479 to PR-WATCH, +47 faces; #476 merged; queued MAYLOOKAT own-toggle fix
- 2026-12-07 PR-WATCH: #476 MAYLOOKAT-TOPLIB merged 04bbc1e2a (clean review, clean rebase, no rebuild)
- MINIGAMES #478 (Vote) to PR-WATCH, +3 faces, fmt 51464c460
- 2026-12-07 PR-WATCH: merged #475 PUMP-PARAMS (ab897afd8); review clean, rebased as one commit, pump_params_test 11/11 (8+3 skip unset)
- MANIFEST-FAMILY #477 open (0fed67977, after #466): Manifest/ManifestDread/Incubate, +36 faces; Earthbend next
- MAYLOOKAT-TOPLIB #476 open (478715f93): MayLookAt top-of-library static, +26 faces; play-from-top waits on server_play_permissions (#466/#473)
- 2026-12-07 PR-WATCH: #473 EXTRA-TURNS held, waiting on #466; field 32 clashes with RANDOM-FIRST, renumber to 33/34.
- PUMP-PARAMS #475 open (763a52092): KWChoice, EOT durations, Shroud grant; KW.Shroud 19 + KWChoice 18 faces off blockers
- DIG-PARAMS #474 open (3880df54e, after #466): targeted Dig, Tapped, ExileFaceDown, target DigNum; +32 faces; WithMayLook waits on MAYLOOKAT
- PR-WATCH: #466 TRIGGER-MODES-3 restacked+formatted (841f6cf0b), tests green; held for Dan's merge OK
- EXTRA-TURNS #473 a7daf2850 (AddTurn/SkipTurn ~+42) stacked on #466; conflicts in server_game.h after #461 squash-merged, PR-WATCH to resolve after #466
- PR-WATCH: merged #461 TRIGGER-GATES-2 (993a6663f); fix: werewolf conditions read previous TurnHistory (undo-aware)
- PLAN-NEXT-3 wrote wave9-next-candidates-2.md (8 ranked). Started MANIFEST-FAMILY, ALTER-REPEAT, PUMP-PARAMS, COMBAT-REQS, MINIGAMES; REVEAL-LOOK waits on DIG/MAYLOOKAT, TRIGGER-MODES-4 on #461/#466, DAMAGE-PARAMS on #464/#470
- PR-WATCH: #471 GAP-GUARD-ZERO squash d469aaa3d; rebased clean, gap_guard_test 5/5 from 2 dirs, nothing new flagged
- 2026-12-07 PR-WATCH: #472 EXPR-AMOUNTS-3 clean rebase, no fixes, merged 1da3cf845
- PR-WATCH: merged #457 LKI-TRIGGERED (d3076bf6f) after clean replay on 995af8f9d; retested 4 targets both Forge modes, all green; #456 still open
- EXPR-AMOUNTS-3 #472 81eb359b4 CLEAN +85 faces (base 8 behind, trial merge clean); Next: TriggerCount$DamageAmount after #457, Devotion/targeted-player counts after #460
- - 2026-12-07 PR-WATCH: merged #456 REMEMBERED-PLAY (38148d520) after clean rebase on 995af8f9d + targeted retest (overlap script_support/test-list)
- GAP-GUARD-ZERO #471 94a7972c8 CLEAN: gap_guard_test finds sources from any cwd, fails on 0 files; tap_untap 'asked' allowlisted
- PR-WATCH: #470 CHANGEZONE-V3 squash 16c5d5937 (clean rebase, no fixes)
- PR-WATCH: #468 SACRIFICE-PARAMS clean rebase, no fixes, squash-merged e85899215
- PR-WATCH: #469 STAPLES-2 player protection merged 19c9caeb5 (clean rebase, no fixes)
- - 2026-12-07 PR-WATCH: #467 SEEK-MAKECARD merged 1c59b0628 (clean review, clean rebase, no rebuild)
- 2026-12-07 PR-WATCH: #464 API-SMALL-1 (TapOrUntap/Debuff/Fog/Goad) clean rebase, no fixes, merged 765ff3caa.
- PR-WATCH: #465 MANA-QW merged 93a147d8e (clean rebase, no fixes)
- 2026-12-07 PR-WATCH: #463 CONT-GRANTS-2 merged 9f72f0262 (clean rebase, no fixes, no retest).
- SACRIFICE-PARAMS #468 db8c53b4e CLEAN +23 faces; CHANGEZONE-V3 #470 febb9e822 CLEAN (Arc Blade, LibraryPosition 1 undo; WithCounters gy/library step waits on #456)
- TRIGGER-MODES-3 PR #466 opened (Scry/Surveil/LandPlayed/CounterAddedOnce, +39), merge after #461/#457; sent to PR-WATCH.
- STAPLES-2 PR #469 opened (player Protection from everything, +1); sent to PR-WATCH. Mana-cost Sac deferred to Next.
- SEEK-MAKECARD PR #467 opened (+23); sent to PR-WATCH.
- API-SMALL-1 PR #464 (+87) and MANA-QW PR #465 (+14) opened; sent to PR-WATCH.
- 2026-12-07 PR-WATCH: merged #460 K-TAIL (995af8f9d) after C4834 fix + rebase onto 2bf2031a9 (include conflict); etb 17, pay_cost 18, foretell 15, card_script 111, coverage 1 pass, skips clean without Forge.
- CONT-GRANTS-2 PR #463 opened (head eb07bf131, +82 fully-auto, 44 own); verified, sent to PR-WATCH.
- #454 CI fix merged 2bf2031a9. recycle-worktree.sh now skips worktrees with .slice-active or git/ninja activity in the last 45 min (DELAYED-TRIGGER/CI4 collision). Queued: gap_guard_test should fail when it scans 0 files.
- PR-WATCH CI4: merged #454 (2bf2031a9): stale SetState/CumulativeUpkeep tests after #443/#447, foretell cost-changer gap from #458; #448 closed (dup of #452)
- #462 REPLACE-QW-2 merged d829a8e4d; gap: player +1-counter replacements only apply to direct player-counter effects; CHANGEZONE-V3 told to merge it
- 2026-12-07 PR-WATCH: merged #462 REPLACE-QW-2 (d829a8e4d), clean rebase, no build
- SACRIFICE-PARAMS started (candidates #7, SacrificeAll bundle + SacMessage/ConditionPresent; Amount left to EXPR-AMOUNTS-3)
- REPLACE-QW-2 #462 opened, counter replacements by source controller + Pir label fix, +4 faces, sent to PR-WATCH
- TRIGGER-MODES-3 started, stacked on #461
- TRIGGER-GATES-2 #461 opened (stacked on #457), phase triggers from GY/command/exile + werewolf conditions, +73 faces, sent to PR-WATCH
- SEEK-MAKECARD started (candidates #5, Seek + MakeCard APIs)
- K-TAIL #460 opened, mana-spent tracking plus Converge/Adamant, +25 etbCounter parses, formatted and retested at e7794908a, sent to PR-WATCH
- PR-WATCH: merged #459 CANTATTACH (5d7c0618e); clang-format fix a01d79648, clean rebase on #458; equip 13, attach_nonspell 11, card_script 111, forge_coverage ok
- Queue refilled from wave9-next-candidates.md: started EXPR-AMOUNTS-3, API-SMALL-1, EXTRA-TURNS; TRIGGER-MODES-3 after TRIGGER-GATES-2, FIGHT-DIVIDED after CHANGEZONE-V3
- CANTATTACH #459 open, +5 faces, sent to PR-WATCH. Found: K:Enchant Auras never attach on resolve, queued as AURA-ATTACH after CHANGEZONE-V3 (server_card_effects). CONT-GRANTS-2 resumed to ship ~56 faces
- CHANGEZONE-V3 started (Arc Blade, LibraryPosition 1 undo); K-TAIL told to merge #458
- Merged #458 FORETELL-PAY, #455 CHANGEZONE-V2
- - 2026-12-07 PR-WATCH: merged #458 FORETELL-PAY (445d6f5c); clean rebase, no fixes, no retest
- STAPLES-2 started (Pump.You protection from everything, Sac mana cost)
- FORETELL-PAY #458 open, 0 faces (runtime-only), sent to PR-WATCH
- TRIGGER-GATES-2 started, stacked on #457
- 2026-12-07 PR-WATCH: merged #455 CHANGEZONE-V2 (e4a96aefa); clean review, clean rebase, no build
- LKI-TRIGGERED #457 open, +106 faces, sent to PR-WATCH (retest after re-merge)
- REMEMBERED-PLAY #456 open (21520e80e), +20 faces (Expertise cycle etc.), remembered_play_test 3/3; sent to PR-WATCH
- CHANGEZONE-V2 #455 open (379617dc1), +37 faces, zone_effect_test 40; #450 merged; started CONT-GRANTS-2 + MANA-QW; sent #455 to PR-WATCH
- PR-WATCH: merged webatrice #240 (WEB-235 commander dedupe on decklist load) as 21fbb96f6; diff replayed onto main, no code changes
- PR-WATCH: merged #450 SET-PT-STATION (11036b67b) after rebase + clang-format 0e1eeed14; set_pt 6, card_effects 289, card_script 111, forge_coverage 1 pass
- WEB-235 webatrice#240 open (2896b6a1c), commander dedupe in decklistParser, 53 specs pass; sent to PR-WATCH
- #451 #452 #453 merged; Pir +1 unconfirmed (another Pir line blocks) -> REPLACE-QW-2
- 2026-12-07 PR-WATCH: #451 REPLACE-QW merged (0d5e6b2d2); clang-format fix, tests green; Pir coverage gain not reproduced
- PR-WATCH: webatrice #239 merged (62cae25f3), vendor/cockatrice bumped to 5a3695a7d (pay_cost proto, typecheck+1243 sockatrice+846 datatrice tests green)
- 2026-12-07 PR-WATCH: merged #453 BOLSTER as 513649e44 (clean squash replay onto 29e35e9d6, review clean, no build)
- BOLSTER #453 open (e0fd42183), +19 faces, counter_defined_test 23/23; sent to PR-WATCH
- - 2026-12-07 PR-WATCH: merged #452 DELAYED-TRIGGER (29e35e9d6); clean squash replay on 5a3695a7d, no fixes, no rebuild; #448 open, will rebase over the server_morph allowlist line.
- DELAYED-TRIGGER #452 open (149b6b6a9), +11 faces, delayed_trigger_test 12/12, gap_guard allowlist for #439; sent to PR-WATCH
- REPLACE-QW #451 open (6f8659f8a), +1 face (Pir), replace_qw_test 6/6; unformatted; sent to PR-WATCH
- SET-PT-STATION #450 open (91de4e9b8), +65 faces, set_pt_test 6/6 + 14 suites; sent to PR-WATCH with re-merge + format caveat
- #446 ATTACH-NONSPELL (review fix: CantAttach gate to manual) and #449 STAPLES-1 merged; queued CANTATTACH generic evaluator
- - 2026-12-07 PR-WATCH: merged #446 ATTACH-NONSPELL (5a3695a7d); fix: CantAttach statics now send attaches to manual; attach/equip/nonspell tests 6/11/10 pass with and without Forge.
- 2026-12-07 PR-WATCH: merged #449 STAPLES-1 (9b943af00); clean rebase, test-line wrap fix f5a8be973, Code Style green, staples1 7/7 forge, 2+5skip unset.
- #445 POPULATE and #447 UNLESS-COSTS merged (PR-WATCH); clang-format 18.1.3 (CI version) now at C:/Users/Dan/AppData/Roaming/Python/Python313/Scripts/clang-format.exe
- 2026-12-07 PR-WATCH: merged #445 POPULATE (9f209b69); clean rebase, clang-format fix 9a396ae4, 3 targets pass both Forge modes
- K-TAIL (P3 K: parser gaps) started in the slot STAPLES-1 freed; CONT-GRANTS-2/MAYLOOKAT wait on continuous.cpp, TRIGGER-GATES-2 on trigger offers
- STAPLES-1 #449 open (0a0afbe44), +19 faces, staples1_test 7/7, valid_selector 15/15, zone_all 9/9; sent to PR-WATCH
- 2026-12-07 PR-WATCH: merged #447 UNLESS-COSTS (2e918203d) after a clean rebase; unless_pays 30/30, condition_gate 5/5
- UNLESS-COSTS #447 open (a740ba8a0), +61 faces, unless_pays_test 30/30; sent to PR-WATCH with re-merge note (#443 not in tested head)
- Started LKI-TRIGGERED, CHANGEZONE-V2 (P1, unheld after #444 merged); BOLSTER resumed after turn cap (WIP bdf1769b3)
- ATTACH-NONSPELL #446 open (23c9e431d), +75 faces, attach_nonspell_test 9/9; sent to PR-WATCH. #442/#443/#444 merged, so CHANGEZONE-V2/REMEMBERED-PLAY/LKI-TRIGGERED are unheld
- POPULATE #445 open (a7c25447e), +22 faces, populate_test 5/5; sent to PR-WATCH
- 2026-12-07 PR-WATCH: merged #438 SIM-CI-GATE (squash 457ac3c); added if: !cancelled() && build ok so the sim gate isn't skipped behind ctest failures; Server Tests run 47795167449 (bc9482f): Sim gate passed (3 tests, 4 s), job red only from known DefinedSpecSupport/GapGuard failures
- - 2026-12-07 PR-WATCH: merged #444 KW-SUSPEND2 (254aff229) after clean review and clean rebase on #443; no build (clean-rebase rule).
- PR-WATCH: merged #443 CONDITION-GATE (e70ed1711), clean rebase, no fixes, no build
- KW-SUSPEND2 #444 open (b7066e4ec), 72/72 K:Suspend recognised, face delta 0; sent to PR-WATCH. Collision hold on CHANGEZONE-V2/REMEMBERED-PLAY/LKI-TRIGGERED lifts once #444 merges
- CONDITION-GATE #443 open (2ed29aaa7), +183 faces, condition_gate_test 5/5; sent to PR-WATCH
- CI3: #440 (b6d5c75c6) fixes stale DefinedSpecSupport assertion after #434; #436 (89da67eda) GapGuard Crew allowlist; tip runs in progress
- PR-WATCH: merged #442 MORPH-TIDY (bcc1cf7c), clean rebase, no-build fast path
- MORPH-TIDY #442 open (918dd6213), #439 test renames + comment, PtStaticsTest 50/50; sent to PR-WATCH
- #441 EXPR-COUNT-2 merged (bc9482ff7); two Pump Double leftovers logged in Still-Manual
- - 2026-12-07 PR-WATCH: merged #441 EXPR-COUNT-2 (clean rebase on #439, no fixes, no build) as bc9482ff7.
- #439 KW-MORPH + #437 + webatrice#238 merged; MORPH-TIDY started for #439 nits; Webatrice Morph UI waits for a vendor bump past 2eefed640
- 2026-12-07 PR-WATCH: #439 KW-MORPH squash-merged 2eefed6 (clean re-apply, no build; client code uncompiled in CI, dispatch Build Desktop)
- EXPR-COUNT-2 #441 open (X/X tokens + Pump Double, +52 faces), notified PR-WATCH
- 2026-12-07 PR-WATCH: webatrice #238 merged (0142d3975), vendor/cockatrice -> ae2dce015 (#424/#432/#434/#435/#437/#394); typecheck, i18n, 72 protocol vitest pass.
- KW-MORPH #439 open (Morph 141/153, Disguise 46/47, desktop actions uncompiled), notified PR-WATCH
- SIM-CI-GATE #438 open (Tier A sim step in server-tests.yml), notified PR-WATCH
- PR-WATCH: merged #437 COV-AUDIT (ValidTgts audit + Cost v1 gap, test-only) as ae2dce015; clean, no rebuild
- COV-AUDIT #437 open (test-only ValidTgts/Cost audit lines, delta 0), notified PR-WATCH
- 2026-12-07 rules-loop: wave 9 started: SIM-CI-GATE, COV-AUDIT (P0), CONDITION-GATE, EXPR-COUNT-2 (P1); KW-MORPH + KW-SUSPEND2 resumed on plain commander-rules; CHANGEZONE-V2/REMEMBERED-PLAY wait for Suspend2, LKI-TRIGGERED for a free server_card_effects lane
- 2026-12-07 PR-MERGE-ALL (Dan): Merged all 5 open server PRs in order (#436 CI fix -> #424 PCH -> #432 Madness 09528df + #434 Suspend-prereq 8d064b6 -> #435 Ninjutsu ae5c615); all targeted tests verified locally with ccache; 0 open PRs remain across server & webatrice.
- 2026-12-07 WAVE9 (Dan): Cut wave9-plan.md (bundle-aware shared primitives + Commander staple quick-wins + server_card_effects modularization + Webatrice Saga/Morph lane) and updated Plan.md Rule 12 / Active Wave.
- 2026-12-07
- 2026-12-07 PR-WATCH: merged DanFLewis/cockatrice-commander#394 (COV-REGEN9 / COV-KW-FIX) -> 429d65cd9; regenerated docs/forge-coverage.md at 2b558b2bb (54.8% fully automated, 55.9% abilities supported)
- 2026-12-07
- KW-NINJUTSU: PR #435, ninjutsu_test 3/3 storm 8/8 card_script 110/110, rest manual-gapped
- 2026-12-07 PR-WATCH: #424 PCH-SHARE held. Fixed the GCC -fpie PCH reject (executables keep their own PCH, 3c1a4eb07). Server Tests fails only GapGuardTest.ManualPlayNotesRouteThroughTheRecorder, which also fails on commander-rules 7a5a79938; merge once base is green.
- PR-WATCH: #431 KW-FORETELL merged 2b558b2bb (fix: foretell only on own turn, CR 702.143a; foretell 9 + flashback 12 pass)
- 2026-12-07 KW-SUSPEND prereq PR #434 notified; KW-SUSPEND2 (rest of Suspend) starting stacked on #434; KW-MORPH resumed, stacked on #432
- KW-SUSPEND: PR #434 suspend-prereq (hand-Self WithCounters + Play Self), 3 targets pass; #383/#426 merged, rest of Suspend unblocked
- 2026-12-07 PR-WATCH: #433 CI CCACHE_SLOPPINESS merged (f286ddc1a)
- - 2026-12-07 PR-WATCH: #431 KW-FORETELL NEEDS-CHANGE: no own-turn check on foretell; to fix queue (worktree kw-foretell kept)
- KW-MADNESS: PR #432 open, madness_test 7/7, alt_cast_spec ok, proto ok; still-manual rows added
- 2026-12-07 #383 + #426 merged; KW-MORPH proto slice starting in cockatrice-kw-morph; stacked slices re-merge commander-rules only
- 2026-12-07 FLOW-HARDEN (Dan): Hardened cockatrice-plans scripts (stale-lock recovery across recycle/release/prune/plan-log/manual-gap, web-slot Windows commit+disk guard, recycle-worktree untracked clean without mutating CMakeCache, prune-web-worktrees.sh, owned.sh 1-call GraphQL + test-list.cmake, loop-watchdog stuck-slot alert, manual-gap pipe escaping, removed 4 .bak files); aligned Rule 3/9 + pr-watch-brief proto_numbers_test guard; opened CCACHE_SLOPPINESS CI PR ahead of #424.
- PR-WATCH F383: merged #383 MODES-AT-CAST as dbbeeb39a; SecondCharm refusal was the PumpAll-over-no-creatures count fixed by #428, rebase only
- - 2026-12-07 PR-WATCH: #426 KW-STORM fixed (all players, cast-time snapshot, CurrentStormCount), rebased on 7a5a79938, squash-merged 03ce901f5
- KW-FORETELL: PR #431 (incl #383), foretell_test 8 + flashback 12 + coverage pass
- 2026-12-07 Still-Manual page + manual-gap.sh added; briefs require it per item left manual; rule 15 ranks open rows at half weight. Backfill from merged PRs running.
- 2026-12-07 PR-WATCH: #430 TEST-LIST merged 7a5a79938 (CLEAN, no build; per-test settings intact; proto-registry union kept, proto_numbers_test guards .proto dups)
- 2026-12-07 PR-WATCH CI3: merged #428 (138ee4898), Server Tests fix after 3bca571da: real-card skips (#405), PumpAll no-match regression (#397), protection gap report (#414), stale rules tests (#399/#393/#419).
- TEST-LIST: PR https://github.com/DanFLewis/cockatrice-commander/pull/430, 140 movecard tests -> test-list.cmake+foreach; targets/ctest identical
- 2026-12-07 KW-MORPH parked: needs proto (Command_TurnFaceUp or pay_cost on FlipCard) + Server_Card morph state; decision: approved as a proto slice, start after #383 and #426 merge (design in scratchpad morph-owned.txt)
- KW-MADNESS: held, 1 owner (#383) now but needs hand-discard replacement + paid optional exile cast; design in kw-madness-owned.txt
- KW-MORPH: parked again, needs proto change (turn-face-up-with-cost cmd) + #383/#426 stack; design in morph-owned.txt
- 2026-12-07 FLOW-REVIEW applied: owned.sh live check, no coverage-doc commits, 6 build slots, no level flip unless <120G, maxTurns 80, CI no-cancel #429, TEST-LIST + watchdog slices started, parked KW slices restarted
- - 2026-12-07 PR-WATCH: 0420-O held #383 (cast_modes SecondCharm resolve refused, needs code fix), released
- - 2026-12-07 PR-WATCH: 0420-O merged #387 b6b89f27c, #368 46e870326 (earlier #373, #374, #375)
- 2026-12-07 PR-WATCH: #425 KW-EVOKE merged d246cf0cb; fixed hard-cast no-op sac offer via generic Card.Self+evoked selector; format.sh not run (no clang-format)
- 2026-12-07 PR-WATCH: merged #427 CREW-COST (squash 8b668772d); conflicts with #383 in server_player.cpp/server_prompt.h
- PR-WATCH: #426 KW-STORM NEEDS-CHANGE: storm must count all players' spells (drop YouCtrl) and only those before it; line 696 over 120 cols
- CREW-COST: PR https://github.com/DanFLewis/cockatrice-commander/pull/427, crew_test 16, activate_ability 26, convoke 12 pass
- KW-STORM: PR #426 K:Storm via SpellCast self trigger; storm_test 8, spell_cast 20, coverage Storm 37/37
- 2026-12-07 PR-WATCH: N5 merged #421 SPELLCAST-SELF (9589411ab; clean rebase, coverage regen dropped) and #423 KW-CASCADE (7ce62aab9; card_script/script_support conflicts kept both sides, spell_cast_triggers/cascade/forge_coverage tests pass with and without FORGE_CARDSFOLDER). commander-rules Server Tests red with 11 failures from earlier merges (protection/damage/saga/rules parse), not from these.
- KW-EVOKE: PR https://github.com/DanFLewis/cockatrice-commander/pull/425, evoke_test 10, alt_cost 27, card_script 110, alt_cast_spec 20 pass
- 2026-12-07 PCH-SHARE: PR #424, 19 PCHs share 2 bases, server+oracle build ok, tests pass
- KW-CASCADE: PR #423 (on #421), cascade_test 7/7; Cascade K: 42/42 parsed
- 2026-12-07 PRW 0420-X: KW batch merged: #412 5caf272c7, #409 4c066813e, #413 aa61a2297, #408 dc25df903, #410 b9cd5b749, #411 863bb5070, #414 97d52f7db (Protection unreadable-line fix). Coverage doc left to COV-REGEN9.
- 2026-12-07 PR-WATCH: #422 KW-CUMULATIVE-UPKEEP merged 327388f4c (rebased, dropped duplicate KW-PROWESS block; cumulative_upkeep 10, unless_pays 22, forge_coverage ok)
- 2026-12-07 Disk: release-worktree.sh (PR-WATCH calls it at release) keeps the pool at 5 and deletes extras on the spot; prune-worktrees.sh is the backstop only. Pruned 10 surplus, C: 260 GB free. #422 KW-CUMULATIVE-UPKEEP open
- 2026-12-07 PR-WATCH N3: #419 VALID-SELECTOR-EXT merged 6848f81d7 (fix: ChangeZoneAll resolver reads X for cmcLEX; coverage doc left to COV-REGEN)
- KW-CUMULATIVE-UPKEEP: PR https://github.com/DanFLewis/cockatrice-commander/pull/422, cumulative_upkeep_test 10, unless_pays 22, coverage ok
- 2026-12-07 PR-WATCH: #418 KW-STATION squash-merged 05b591139 after #411 (clean rebase, no retest)
- - 2026-12-07 PR-WATCH: 0420-W merged #404 659ae6f23, #407 22821fdff, #402 34ad1a278, #406 f9b252f67, #403 70062983d (keys now G:<ctrl>:<card>:<SVar>), #405 8d18bd977. Coverage regen left to #394.
- 2026-12-06 Disk: slice configures use COCKATRICE_DEBUG_INFO_LEVEL=0 (build-slot.sh), reuse pool 5, auto-prune below 80 GB free; PCH-SHARE slice started
- SPELLCAST-SELF: PR #421, spell_cast_triggers_test 20/20; own cast trigger offered from stack
- PR-WATCH CI2: #420 merged (ee86655ca), card_effects_test token-row expectations updated to #381 grid rows; Server Tests dispatched run 47759609897
- 2026-12-07 PR-WATCH: N1 done (#417,#415,#416 merged); post-merge Server Tests cancelled by newer pushes, next completed run is the check
- 0420-S: #390 merged 3f30d6a7b (conflicts resolved, targeted tests green except known TokenEffects pair); #388-#393 all done
- VALID-SELECTOR-EXT: PR #419, valid_selector_test+forge_coverage_test pass; wasDealt/equipped->0, cmcLEX 55->40
- 2026-12-07 PR-WATCH: #416 ETB-CLONE-MODS merged 531001283 (ETBReplacement parsed 154->166); only known TokenEffectsTest x2 red
- 2026-12-07 PR-WATCH: #415 KW-CONVOKE merged c41f188f4 (coverage 52.9->53.0%)
- 2026-12-07 PR-WATCH: #417 KW-CLASS merged 297af2582 (coverage 51.3->52.9%)
- - 2026-12-07 PR-WATCH: 0420-S merged #388 f4439eb10, #391 4a78411e4, #393 0b8a791ad, #392 5ebc9b507; #390 held on open #380.
- 2026-12-06 PR-WATCH 0420-V: merged #397 PUMP-HIDDEN-KW 92ea7874e; all six 0420-V PRs done
- - 2026-12-06 PR-WATCH: 0420-P merged #376 cfe7b9a7e, #380 4f355c3f1; #375 held for #373; TokenEffectsTest row tests red on base after #381
- 2026-12-06 PR-WATCH 0420-V: base regression from #381 TOKEN-PLACEMENT: card_effects_test TokenEffectsTest x2 expect token getY()==2, get 0
- 2026-12-06 PR-WATCH 0420-V: merged #401 925ed754f, #395 GENERIC-CHOICE 90dae685e, #396 VALID-PLAYER d00957381, #399 TRIGGER-PARAMS-REST 71962f320, #398 DICE-AND-COINS 01df79ecf
- KW-STATION: PR #418 (stacked on #411), station ability only; thresholds manual. station_test 8, crew_test 11 pass
- 2026-12-07 PR-WATCH 0420-U: #400 CI PlayerCounters test merged 631db0025 (card_effects_test 287/287 with cardsfolder, 278+9 skipped without).
- 2026-12-07 PR-WATCH 0420-R: merged #386 (293ad6ff9), #385 (039cc7d5d), #381 token-placement (e8f88e518), #382 trigger-params-2 (f1ea2800d); held #383/#387 until #371/#373/#375 land (released).
- - 2026-12-06 PR-WATCH: 0420-P merged #377 4599cbc53, #378 a53d3ebd6, #379 76f3141b5; #376/#380 green, waiting on #400; #375 waiting on #373
- KW-CASCADE: split out SPELLCAST-SELF (stack-self cast watcher, on #393); Cascade stacks on it; KW-STORM resumes after
- KW-EVOKE: allowed small additive evoked flag (like buybackPaid), stacked on #415; started VALID-SELECTOR-EXT (8B #3, no PR yet)
- KW-STORM: parked at STEP 0, needs stack-self SpellCast watcher in server_trigger_offers.cpp (9 open PRs); kw-storm-owned.txt
- KW-NINJUTSU: parked at STEP 0, needs return-attacker cost + enter-attacking state; owned by #368 #397 #414 etc (kw-ninjutsu-owned.txt)
- - 2026-12-07 PR-WATCH: 0420-S merged #389 (a7c9d5686); #388/#391/#393 tested+fixed, waiting on CI-FIX #400; #390 held on #380, #392 held on #382.
- KW-MADNESS: parked at STEP 0, needs madness-exiled state + exile alt-cast; files owned by #368 + many (kw-madness-owned.txt); started KW-STORM
- KW-FORETELL: parked at STEP 0, needs foretold-turn field+proto, files owned by #368 #370 etc (foretell-owned.txt); shares fix w/ Suspend/Morph
- KW-CLASS: PR #417 (github.com/DanFLewis/cockatrice-commander/pull/417), class_test 10 + card_script + forge_coverage pass
- ETB-CLONE-MODS: PR #416 (incl #412), enter-copy applies AddTypes/Keywords/SetPT, ETBReplacement parsed 154->166, etb_copy 12 + copy_spec 14 pass
- KW-CONVOKE: PR https://github.com/DanFLewis/cockatrice-commander/pull/415, convoke_test 12 pass, coverage regen
- KW-SUSPEND: parked, needs proto suspend field + play-self path; core files owned by #385 #388 #403 etc (suspend-owned.txt); started KW-STATION
- KW-PROTECTION: PR #414, protection_test 9, Protection 215/222; started KW-SUSPEND
- KW-PROTECTION: PR https://github.com/DanFLewis/cockatrice-commander/pull/414, protection_test 9/9, forge_coverage_test
- KW-MORPH: parked, files owned by 2-16 open PRs + needs proto fields; design in scratchpad/morph-owned.txt; started KW-CLASS
- KW-ETBCOUNTER: #413 real-card tests added (14/14); started KW-CUMULATIVE-UPKEEP
- KW-ETBCOUNTER: PR #413, etbCounter 396->427/479; computed counts+Adamant held; started KW-CONVOKE
- KW-ETBCOUNTER: PR https://github.com/DanFLewis/cockatrice-commander/pull/413, etb_counters 11/11, card_script 108 pass, cond gaps 41->12
- KW-ETBREPLACEMENT: PR #412 (coverage-only, 144->154); started ETB-CLONE-MODS (Clone AddTypes/AddKeywords, ~59)
- KW-ETBREPLACEMENT: PR #412, Copy lines recognised in coverage (154/430), copy_spec_test ok; next: Clone AddTypes/Keywords
- KW-CREW: PR #411, crew_test 11; crew tapped at resolve (cost-time held); started KW-MORPH
- KW-CREW: PR https://github.com/DanFLewis/cockatrice-commander/pull/411, crew_test 11 pass, forge_coverage regen
- KW-PROWESS: PR #410 (prowess 5, card_script 108, trigger_spellcast 9); started KW-PROTECTION
- KW-PROWESS: PR #410 https://github.com/DanFLewis/cockatrice-commander/pull/410, prowess/card_script/trigger_spellcast/forge_coverage tests pass
- KW-AFFINITY: PR #409, cost_modifier 16, cost_change 21; started KW-ETBREPLACEMENT
- KW-AFFINITY: PR https://github.com/DanFLewis/cockatrice-commander/pull/409, cost_modifier/cost_change/forge_coverage tests pass
- KW-DEVOID: PR #408, spell_cast_triggers 18/18; started KW-CREW
- KW-DEVOID: PR #408 https://github.com/DanFLewis/cockatrice-commander/pull/408, spell_cast_triggers_test 18 pass + coverage regen
- UNLESS-VARIABLE-MANA: PR #407 (after #404), unless_pays 22/22; started KW-ETBCOUNTER
- UNLESS-VARIABLE-MANA: PR https://github.com/DanFLewis/cockatrice-commander/pull/407, unless_pays_test 22/22, +32 faces
- Loop: #402 #405 #406 up (merge #376 before #406); started KW-DEVOID, KW-PROWESS, KW-AFFINITY
- ANIMATE-POLISH: PR #406 (on #376), Animate colors+remove-types done; animate_test 11, animate_spec_test, coverage
- REPLACEMENT-DAMAGE: PR #405 (incl #396,#373), DmgTwice+DBReplace prevent-N applied; damage_amount/coverage/mana/prevent tests pass
- LIVE-PLAY-VERIFY: #110,#120,#107 fixed; #108 no persistence found in code, retest. No PR. Verdicts in scratchpad
- DRAW-AND-UNLESS: PR #404 (Draw.ValidTgts); unless half -> UNLESS-VARIABLE-MANA started stacked on #404; recycle-worktree.sh hung once (fresh wt, cold build)
- DRAW-AND-UNLESS: PR #404 Draw.ValidTgts done; unless X/Y/Discard held; card_effects+coverage ok
- PRIORITY-DECKS-WEB: PR #401 (Spock, Choco, Pantlaza added; Miirym seed votes 2); ack the 4 web items after merge
- CONT-ADDABILITY: PR #403 merged-ready; follow-up queued: webatrice must send ability_key to activate granted abilities
- CONT-ADDABILITY: PR https://github.com/DanFLewis/cockatrice-commander/pull/403, cont_addability/addtrigger/activate tests pass
- TOKEN-ATEOT: PR #402 (stacks #381), token_ateot_test 6, card_script_test, forge_coverage_test pass
- CI-PLAYER-COUNTERS: PR https://github.com/DanFLewis/cockatrice-commander/pull/400, card_effects_test 278 pass
- TRIGGER-PARAMS-REST: PR #399, trigger_zones/trigger_spec/event_triggers tests pass, faces 18134->18209
- DICE-AND-COINS: PR https://github.com/DanFLewis/cockatrice-commander/pull/398, dice_coins_test 4/4, forge_coverage pass
- PUMP-HIDDEN-KW: PR #397 (DanFLewis/cockatrice-commander), card_eot_buffs_test 19/19, ~147 faces
- VALID-PLAYER: PR https://github.com/DanFLewis/cockatrice-commander/pull/396, prevent_damage_test 8/8, sole valid:Player 53->6
- GENERIC-CHOICE: PR #395, generic_choice_test 6 pass, api:GenericChoice sole faces 62->0, opponent chooser prompt
- DECK-AUDIT: no PR needed, headers already parse; deck-audit.md regenerated, full 47.6%->53.1%
- COV-REGEN9: PR https://github.com/DanFLewis/cockatrice-commander/pull/394, forge_coverage_test passes
- SPELLCAST-TARGETS-VALID: PR https://github.com/DanFLewis/cockatrice-commander/pull/393, event_triggers_test 35 pass, 62->0 blockers
- EFFECT-DRAW-EVENTS: PR https://github.com/DanFLewis/cockatrice-commander/pull/392, event_triggers_test 38 pass (stacked on #382)
- CANT-BLOCK-BY: PR https://github.com/DanFLewis/cockatrice-commander/pull/391, combat_restriction(s)_test pass, blocked faces 35->20
- Realign (Dan 2026-12-06): free slots follow Plan order; started COV-REGEN9 (+COV-KW-FIX) and PUMP-HIDDEN-KW
- LOYALTY-COST: #385 now refuses insufficient loyalty, activate_ability_test 26/26
- HASTE-SICKNESS: PR cockatrice-commander#389 + webatrice companion; sick_state_test 9/9, web specs pass
- COUNT-EXPR-2: PR #390 (incl #380), Phase.CheckSVar 130->103, expr_eval 20 + phase_triggers 22 pass
- CHANGEZONE-DURATION: PR https://github.com/DanFLewis/cockatrice-commander/pull/388, changezone_duration 4/4, coverage +62 faces
- FIZZLE-SINGLE-TARGET: PR https://github.com/DanFLewis/cockatrice-commander/pull/387, fizzle_single_target_test 8/8, card_effects_test 286/286
- 2026-12-06 CI-FIX #384 merged eb92c22f8: CantTarget/ContAddTrigger skip w/o FORGE_CARDSFOLDER; DamageDealtOnce added to TriggerModeTable; Linux CI green
- PR-WATCH: webatrice #228 (scry/surveil prompt buttons) merged as 09414de8d; typecheck, eslint, i18n and vitest (33/33) passed, no fixes (tick 0230-Q)
- MANUAL-TOKEN-TRIGGERS: PR #386, manual_token_trigger_test 4/4; manual create-token now offers ETB triggers
- LOYALTY-COST: PR #385, loyalty-only cost paid at activation w/o pay_cost, activate_ability_test 25/25; X loyalty held
- STACK-MODE-LABEL: PR https://github.com/DanFLewis/webatrice/pull/230, SharedStackPanel.spec 19/19, tsc clean
- COUNTER-ICON-SIZE: PR https://github.com/DanFLewis/webatrice/pull/229, SeatCard specs 154 pass, tsc clean
- MODES-AT-CAST: PR https://github.com/DanFLewis/cockatrice-commander/pull/383, cast_modes/charm_num/cast_restrict pass; includes #371 #375
- TRIGGER-PARAMS-2: PR #382, event_triggers_test 36 pass, Drawn.Number done; Phase.CheckSVar blocked on count_expr (EXPR-AMOUNTS)
- TOKEN-PLACEMENT: PR #381, token_row 6, card_script 107, fixed_tokens 7, copy_permanent 5
- EXPR-AMOUNTS: #380 +44 full faces; DEFILER #379 (OptionalCost veto, Permanent-on-stack); web#228 scry; started CHANGEZONE-DURATION, FIZZLE-SINGLE-TARGET, TOKEN-PLACEMENT
- EXPR-AMOUNTS: PR #380, +38 faces auto, +56 abilities; expr_eval/card_script/card_effects pass; includes #363
- DEFILER-CAST-TRIGGER: PR https://github.com/DanFLewis/cockatrice-commander/pull/379, spell_cast_triggers/valid_selector/trigger_spellcast pass
- SCRY-SURVEIL-BUTTONS: web#228 Move to bottom/graveyard + Leave on top, 33/33 vitest
- SCRY-SURVEIL-BUTTONS: PR https://github.com/DanFLewis/webatrice/pull/228, vitest ServerPromptDialog 33 pass
- 2026-12-07 PR-WATCH: merged #369 CANT-TARGET (6b843157)
- 2026-12-07 PR-WATCH: merged #366 TRIG-DAMAGE-ONCE (9c7a4c1a), fixed dealt-once candidate index
- 2026-12-07 PR-WATCH: merged #365 CONT-ADDTRIGGER (95c39e4c)
- SAGA-ISSUES: web #200 #195 #157 #129 already fixed on main/commander-rules (saga 33/33, web 25/25); commented, none closed
- DEFINED-GAPS: #378 PutCounter.You +74 faces; started DEFILER-CAST-TRIGGER, SCRY-SURVEIL-BUTTONS, MODES-AT-CAST from Dan live-play reports
- DEFINED-GAPS: PR https://github.com/DanFLewis/cockatrice-commander/pull/378, counter_defined_test 17/17, +74 faces
- TICK: Dan merged #362 #363 #365 #367 web#227; Web Tests green, Server Tests running; #373-#377 open; SAGA-ISSUES, DEFINED-GAPS, EXPR-AMOUNTS running
- BAHAMUT-133: PR https://github.com/DanFLewis/cockatrice-commander/pull/377, combat_test 35/35; server fine, client fixed by #198
- 2026-12-07 PR-WATCH: #363 COUNT-EXPR rebased, merged 36101b403; expr_eval_test 16/16, cost_change_test 19/19 (tick 0125-L)
- 2026-12-07 PR-WATCH: #362 LOCK-TOKEN-SCRIPT rebased (dropped stray ownerIsPromised from GIFT WIP), merged f6e1174ea; lock_token_script_test 3/3 (tick 0125-L)
- 2026-12-07 PR-WATCH: #367 CI-BASELINE-SERVER merged (6efa08ebb); fixes the 4 SqliteSubmissionTest exit SEGFAULTs; dispatched Linux run 47729684005 2681/2681 (tick 0125-L)
- ATTACHED-BY-STATIC: PR https://github.com/DanFLewis/cockatrice-commander/pull/376, static 3/3 trigger 4/4, stacks #374
- TARGET-UNIQUE: PR #375 (includes #373), target_unique_test 4/4 pass, coverage full 17972->17973
- 2026-12-07 PR-WATCH: merged webatrice #227 CI-BASELINE-WEB (620f1e46c); fixes all 8 main Web Tests integration failures; dispatched Web Tests on head green.
- ATTACHED-BY-VALID: PR #374, attached_by_trigger_test 4 pass, coverage full 17938->18039
- DAMAGE-MAP: PR https://github.com/DanFLewis/cockatrice-commander/pull/373, divided_damage_test 8/8, +34 faces auto
- TICK: CI still red pending #367/web#227; #372 PANHARMONICON open; BAHAMUT-133 started; DAMAGE-MAP, ATTACHED-BY-VALID running
- 2026-12-06 KEYWORDS (Dan): Added high-yield unmodelled K: keyword slices (ETBReplacement, Protection, Morph/Disguise, Crew, Devoid, Prowess, Convoke, etbCounter, Affinity, Suspend, Station, etc.) and COV-KW-FIX (forge_coverage_test.cpp keyword table bug) to Wave 8B in Plan.md and wave8-plan.md.
- PANHARMONICON: PR #372, any/dying/attacks/drawn forms, sole blocker 21->9, event_triggers+card_script tests pass
- FLASH-TIMING: PR #371 ready, cast_restrict_test 14 pass, coverage +27 fully automated
- OPT-ATTACK-COST: PR https://github.com/DanFLewis/cockatrice-commander/pull/368 ready; 5/5 tests; row 23 -> 0
- ALTCOST-SVAR: PR https://github.com/DanFLewis/cockatrice-commander/pull/370, static_condition+alt_cost tests pass, +10 faces
- CANT-TARGET: PR https://github.com/DanFLewis/cockatrice-commander/pull/369, cant_target_test 5/5, coverage row cleared
- CI-BASELINE-WEB: webatrice #227 ready, 8/8 fixed (1 app race in useDeckEditor), tsc clean; merge with #367 first
- 2026-12-06 DIRECTION (Dan): Rank Wave 8B server slices by enabled-face quantity in docs/forge-coverage.md (sole blockers + shared plumbing, excl. shelved modes) rather than deck-audit.md; Rule 12 and wave8-plan.md updated.
- Tick: CI red both (#367 ready, web #227 WIP); started OPT-ATTACK-COST, CANT-TARGET, ALTCOST-SVAR, PANHARMONICON (stacked on #365/#366)
- CI-BASELINE-SERVER: #367 verified locally (30/30, exit 0); ready for Dan to merge first
- Slice briefs now require recycle-worktree.sh for worktrees and build-slot.sh / web-slot.sh for every build and test run (rule 14)
- Dan: CI baselines top priority. Started CI-BASELINE-SERVER (4 SQLite segfaults, run 47723557647) and CI-BASELINE-WEB (8 integration fails, run 47722823758)
- TRIG-DAMAGE-ONCE: PR opened, DamageDealtOnce blocker 40->0 faces; trigger_damage_done/damage_dealt_once/damage_done_offers tests pass
- COUNT-EXPR: PR #363, ReduceCost-only faces 62->43, expr_eval+cost_change pass
- CONT-ADDTRIGGER: PR #365, ability_grant_test+cont_addtrigger_test pass, AddTrigger sole 76->33
- LOCK-TOKEN-SCRIPT: PR https://github.com/DanFLewis/cockatrice-commander/pull/362, lock_token_script_test+forge_coverage pass
- 2026-12-06 PLAN-AUDIT (Dan): Reset plan to Wave 8 (`wave8-plan.md`), archived Wave 6s–7 log to [[Plan-Log-Archive-2026-12-05-to-06]]. No feature freeze, but P0 #1 (`CI-BASELINE-SERVER` + `CI-BASELINE-WEB`) and P0 #2 (`pr-watch` hard merge gate) are top priority; cleaned up `pr-watch-queue.md` and `pr-watch-brief.md`.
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
- Older entries archived in [[Plan-Log-Archive-2026-12-05-to-06]] and [[Plan-Log-Archive-2026-12-04-to-05]].

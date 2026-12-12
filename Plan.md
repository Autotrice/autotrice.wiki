# Cockatrice rules: shared plan (started 2026-12-04)

Lean live coordination sheet for `DanFLewis/cockatrice-commander` (`commander-rules`) and `DanFLewis/webatrice` (`main`).

- **Start here:** [[Home]] · [[Coverage-Overview]] · [[Current-Priorities]] · [[Prioritization-Methodology]] · [[Agent-Rules]]
- **Active wave & proto:** [[wave15-plan]] · [[proto-numbers]] · [[deck-audit]] · [[Still-Manual]]

## Rules for everyone
- All engineering, worktree, ownership, state-lifecycle, and token-budget rules live in **[[Agent-Rules]]**.
- Use `bash C:/Users/Dan/projects/cockatrice-plans/plan.sh` (`toc`, `section`, `issues`, `log`, `claims`) instead of reading whole wiki files, and **never** read [[remaining-blockers-full]], [[Still-Manual]], or `Plan-Log-Archive-*` whole.

## Claims
- **GitHub open PRs + `owned.sh` + `C:\Users\Dan\projects\cockatrice-plans\claims\*.json`** are the single source of truth for active claims (`bash C:/Users/Dan/projects/cockatrice-plans/owned.sh --blocking <files...>`).
- Do not maintain a manual PR/claims table here; protected worktrees (`pr-fix-1`, `pr-fix-2`, `pr-fix-web-1`, `cockatrice-cov-regen`) belong exclusively to the drainer/coverage scripts.

## Active Wave & Direction
- **Current priorities & queue:** see **[[Current-Priorities]]** and **[[wave15-plan]]** (P0 CI green baselines $\rightarrow$ Wave 15–18 pillar-first C++ slices & player bug/feature fixes $\rightarrow$ coverage/deck-audit regen $\rightarrow$ Webatrice parity).
- **Coverage & methodology:** see **[[Coverage-Overview]]** and **[[Prioritization-Methodology]]**.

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
- PR #789 CantAttack Target$ Player.attackedBySourceThisTurn (Bloodthirster, Port Razer)
- PR Drainer: #785 fixed PtStaticsTest (2d9591c3d) and squash-merged; #783/#784 and webatrice#324 already merged before merge step; #672 draft skipped.
- PR #788 DB$ Discard Defined$ Targeted/TargetedPlayer/TargetedOrController
- PR #787 PowerUp$ True once-per-stay + ETB mana cost reduction
- PR #785 Continuous Condition/CheckSVar/IsPresent on CDA P/T statics
- PR #784 ChangeZone WithCounters on TriggeredCard/Transformed (Broodmoth, Kastral, Ojer Axonil)
- PR #783 replacement:remembered (RememberedEntersWithCounters + GraveyardRedirect)
- P0 CI-fix: PR #781 parseTally before CountExpr in cost_modifier.cpp
- PR Drainer: idle sweep; commander HEAD_CI=RED_TESTS (0 actionable, 1 draft #672); webatrice HEAD_CI=GREEN (0 actionable, 3 dependabot)
- PR drainer: cockatrice-commander HEAD_CI=RED_TESTS (0 actionable, 1 draft #672 skipped); webatrice HEAD_CI=GREEN (0 open PRs); stopped early.
- 2026-12-11 00:36 PR Drainer: no actionable PRs (cockatrice-commander HEAD_CI RED_TESTS c86acf932, SKIP=1 draft #672; webatrice HEAD_CI GREEN 9e18a4a0b, 0 open PRs).
- 2026-12-10 22:36 CST [PR-drainer]: cockatrice-commander HEAD_CI=RED_TESTS (c86acf932, 0 actionable PRs, #672 draft skipped); webatrice HEAD_CI=GREEN (9e18a4a0b), closed superseded #300 (per #302).
- PR Drainer (flash): merged cockatrice-commander#763 (added Still manual, diff-only proto review), closed superseded webatrice#297, skipped draft #672 (HEAD_CI RED_TESTS on both repos)
- PR Drainer (flash): cockatrice-commander merged #757,#758,#759(added Still manual),#760,#761,#762 (all clean); left draft #672; webatrice HEAD_CI=RED_TESTS 0 open PRs.
- state triggers (Mode Always)
- RemoveCounter CounterNum All/Any; CounterType Any Defined fix
- AddSVar beside AddTrigger; blocked 124->113
- effect-remembered: Effect triggers with IsRemembered ValidCard; replacement:remembered left
- token-amount-counts: commander-cast and cast-from-graveyard counts; Strefan already supported by #680
- zone-all-from-exile: ChangeZoneAll Origin Exile automated; 5h/wk ~15/82
- pr-drainer: cockatrice-commander merged #753 (P0, added Still manual), #748, #750, #754, #755; skipped #672 (draft); webatrice 0 open PRs.
- STORAGE-MANA: storage lands remove X counters for X mana
- ChangeZone DefinedPlayer: RememberChanged on picks from another player's hand/graveyard
- P0 CI-fix: stale discard expectation + gap-guard allowlist key
- pump-duration: Perpetual + PumpZone
- history-counts-2: counters added + damage dealt this turn; 5h 8% wk 81%
- PR Drainer (flash): merged cockatrice-commander #744,#745,#746,#747 (added Still manual on #745,#747) and webatrice #280,#285 (fixed #285 hoveredRoom & aligned submodule); skipped draft #672.
- orch 14:04-14:22: #745-747; 5h 5% wk 80%; one batch (context)
- phase history counts -> #747
- changezone forget leftovers -> #746
- fix-637 aura no-arrow pick -> #745
- stale fix-645 claim released: #645 merged, no commits
- changezone-forgetother: ForgetOtherRemembered on ChangeZone (wk 80%)
- magar-cost-leaves: cost leaves honor exile replacement (5h ~0%, wk 80%)
- PR Drainer: nothing actionable (cockatrice-commander: 0 actionable, 1 draft SKIP #672, HEAD_CI PENDING; webatrice: 0 open PRs, HEAD_CI RED_TESTS)
- PR Drainer (flash): cockatrice-commander merged 4 (#731,#732,#734,#725), skipped 1 draft (#672); webatrice 0 actionable.
- w18 Magar AddReplacementEffect: PR #734
- feat-659 EACH search: PR #732
- fix-658 filter-land mana: PR #731 (5h 12%+, wk 80%)
- w17-magar-note: Animate noted card + Play CopyCard, PR 724; w17-beamtown no-op (done in 702)
- w17-repeat-startingwith: RepeatEach StartingWith You/Opponent, PR 723; 5h 10% wk 79%
- 2026-12-10 loop: merged #713 (tested locally, no new fails); KW-OVERLOAD #718 merged 6ff504b92 (Cyclonic Rift etc., fixes #661; player-target/Targeted-sub overloads stay manual). #714-#717 testing.
- PR drainer: cockatrice-commander HEAD_CI GREEN, squash-merged 5 FAST_TRACK_GREEN PRs (#713, #714, #715, #716, #717), skipped draft #672; webatrice HEAD_CI RED_TESTS (0 open PRs).
- w16-repeat-choose #717: ChooseEach, ControlledByPlayer Remembered; Tragic Arrogance
- w16-remember-tokens #716: DestroyAll !IsRemembered, pump/attach remembered tokens
- w16-prevent-token #715: Inkshield-style combat prevention makes tokens. 5h~7% wk 79%
- w16-magar-static-remember #714 (StaticEffect AddAbility/AddTrigger; Magar still manual)
- w16-token-amount-expr #713 (13 faces; TokenAmount sole 39->34); 5h 2% wk 78% at launch
- drainer: merged 6 cockatrice-commander PRs (#710 P0 body-fixed + #707 #708 #709 #711 #712); skipped draft #672; webatrice 0 actionable
- Effect Duration UntilHostLeavesPlayOrEOT; MayPlay grant stays manual
- GainControlVariant CardOwner + attachments/phasing; ultimate already worked (#703)
- P0 CI-fix 3 stale test expectations; 5h 0% wk 78%
- w15-count-player-values PR #709: TargetedPlayer/PlayerCountPropertyYou player values; discard/attacked/damage trackers still needed
- w15-damage-source PR #708: DamageSource Enchanted/Equipped/TriggeredTarget/Attacker/self; Valid/ChosenCard/Remembered still manual
- w15-magar-facedown PR #707: FaceDownSetType + targeted face-down returns; Magar still manual (StaticEffect/Remember/Play copy)
- PR Drainer (flash): merged 6 cockatrice-commander PRs (#704,#703,#705,#706,#701,#702; edited #702 Still manual); skipped draft #672; webatrice 0 PRs (HEAD RED_TESTS).
- w15-trigger-exploited #706: K:Exploit + Exploited mode
- w15-phase-checksvar #705: 10 faces unblocked; next needs server trackers after #701
- w15-persistent-mana #704: PersistentMana gate (pools never auto-empty); 5h 8% wk 77%
- w15-gaincontrol-direction #703 opened (Aminatou ultimate); 5h 5% wk 77%
- w15-delayed-remember-targeted #702 opened (Beamtown delayed exile); 5h 5% wk 77%
- w15-pump-duration-zone #701 opened (Pump durations UntilUntaps/AsLongAs*/EndOfCombat); 5h 5% wk 77%
- pr-drainer: cockatrice-commander merged 7 (#694 P0 after adding Still manual, #695-#700; skipped draft #672); webatrice 0 actionable
- w15-changezone-definedplayer: PR #700 (GainControl/DefinedPlayer forms)
- w15-continuous-condition: PR #699 (AddType+Condition, Monarch/FatefulHour; touched mana_ability, keyword_grant, server_mana, server_rules_support)
- w15-phase-trigger-gates: PR #698 (11 faces; added count_expr.cpp). 5h 3% wk 77% at launch
- Player.Other/EnchantedBy/Opponent+Active; wk 76%
- Effect prevention naming remembered cards; wk 76%
- enters-tapped counters + Untap AddSVar; wk 76%
- ci-fix 3 stale expectations; 5h ~0% wk 76%
- PR Drainer: cockatrice-commander HEAD_CI=RED_BUILD -> merged P0 #693 (added Still manual); skipped #672 (draft); webatrice 0 open PRs.
- P0 ci-fix #693 (missing keyword_grant.h include, red since #687); 5h 8% wk 76% at launch
- PR Drainer (flash): cockatrice-commander merged 6 (#687-#692; body-edited Still manual on #688/#689), skipped #672 (draft); webatrice 0 open PRs (HEAD RED_TESTS).
- w15-defined-remembered #692 opened (Emergent Sequence overcounted: refuses at resolve)
- w15-phase-trigger-validplayer #691 opened; 5h 5% wk 76%
- w15-repl-untap-prevent #690 opened; 5h 5% wk 76%
- w15-blocker-attribution: root-cause blocker reasons (face delta 0); wk 76%
- w15-changezone-self-default: self exile + moves out of exile; 5h 3% wk 76%
- w15-continuous-effectzone: gy/exile keyword+ability grants (~5 faces); 5h 3% wk 76%
- PR Drainer (flash): commander merged #685,#684,#682,#683 (added Still manual on #682/#683) and fixed+merged #686 (boardFor sentinel exclusion + test); skipped draft #672; webatrice 0 PRs (HEAD_CI RED_TESTS).
- w15-count-resolved-amount: ResolvedThisTurn + TriggerCount Amount
- w15-playerspec-valid: GainControl ValidTgts player + Defined card; 8 faces
- w15-static-combat: MustAttack player forms; small yield; 5h 0% wk 75%
- cmd-ojer-return-transformed: dies-trigger return tapped+transformed (Ojer)
- effectstatic-multi: Effect Duration UntilEndOfCombat (+expiry); multi-static already supported; 5h 11% wk 75%
- PR Drainer: merged cockatrice-commander #681 (P0 CI-fix + Still manual body edit), #679, #680; skipped draft #672; webatrice 0 open.
- ci-fix-defined-gate PR #681 (tests-only, 3 red tests); 5h 10% wk 75%
- #680 Strefan lost-life count; 5h/wk at launch 9/75
- Magar/Yarus face-down returns (unparked by Dan); FaceDownSetType and noted-name chain still manual
- pr-drainer: cockatrice-commander merged #673 (P0, body fix), #674, #676, #677, #678, and #675 (conflict resolved in pr-fix-1); skipped draft #672; webatrice 0 actionable
- AddTrigger grants: comma AddSVar + granted ActivationLimit; blocker mostly not cleared (105->104)
- RepeatEach ChooseCard choices (Soul Shatter, Onyx -3); Breach still manual. Worker also edited repeat_each/choose/zone_all_handler beyond packed files.
- AddPhase static BeginCombat delayed trigger runs; Bumi still needs Effect UntilEndOfCombat (effect_static.cpp). 5h 5% wk 74%
- expr-card-trigger-counts #675
- deal-damage-self #674
- ci-fix-attach #673 (5h 3% / wk 74%)
- PR Drainer: idle — commander HEAD_CI=RED_TESTS (0 actionable, 1 draft #672 skipped); webatrice HEAD_CI=RED_TESTS (0 open PRs).
- PR Drainer (flash): cockatrice-commander=0 actionable (HEAD RED_TESTS, #672 draft skipped); webatrice=merged #258 (chore(protocol): bump vendor/cockatrice to 9cfe0bd09).
- local qwen3.5:9b draft PR #672 (valid-selector-monocolor)
- 2026-12-09 PR #671: cmd-jace-remember-player
- 2026-12-09 PR #670: cmd-maralen-live-limit
- 2026-12-09 PR #669: api-add-phase
- 2026-12-09 PR #668: player-spec-enchanted
- 2026-12-09 PR #667: cmd-kambal-copy-triggeredcards
- 2026-12-09 PR #666: cmd-strefan-changezone-attacking
- 2026-12-09 PR #665: aura-curse-attach
- 2026-12-09 PR #664: cmd-marvo-clash
- 2026-12-09 PR #663: cmd-maralen-mayplay
- 2026-12-09 PR #662: cmd-jace-cantattack-target
- 2026-12-09 MANA-SAC: server #654 merged as 9cfe0bd09 (Ashnod's Altar, Phyrexian Altar/Tower full; audit full 1920→1925). Client picker webatrice#261 merged as 8df96c2b (vendor → 9cfe0bd09); checked by hand against local servatrice.
- pr-drainer: merged commander#654 (MANA-SAC) and webatrice#257 (vendor/cockatrice bump); 0 blocked, 0 skipped
- 2026-12-09 PR #655: cmd-aminatou-direction
- 2026-12-09 PR #653: valid-controlledby-triggeredplayer
- 2026-12-09 PR #652: token-amount-expr
- 2026-12-09 PR #651: changezone-withcounters
- 2026-12-09 PR #649: fix-explore-reveal
- pr-loop (tasogare): merged #645 (+dd2c5b85c: TriggeredPlayer$ effect amounts stay manual, Black Vise shape), #646 (+stale Player.Other test expectations), #631. Local env fails GapLogTest.RealCards / RealTeferisProtection / RakdosCharmExileMode on base too.
- priority-decks (tasogare): #647 folded 16 pending server deck submissions (14 new, Tom Bombadil + Ashling seeds voted 2). Audit now 68 decks; submitted commanders still blocked: Jace Multiverse Architect, Bumi (AddPhase), Kambal (copies tokens: needs token copy + ChangesZoneAll batch), Marvo, Strefan, Maralen, Magar.
- mana-restrict (tasogare): #648 SP$/DB$ Mana RestrictValid$ added with CARD_PARTIALLY_RESOLVED notice (as mana abilities); Ashling, Rekindled now full (44/60 commanders full).
- fix-645: usesTriggeredPlayer guards (90b912f80); pre-pr result pending
- phase-validplayer-qualifiers: Player.Other/isMonarch on Phase; EnchantedBy deferred
- pr-drainer: commander merged #642,#643,#644 (added Still manual on #643/#644); deferred #631 (active adversarial review); blocked #645 (missing TriggeredPlayer$ guards); webatrice 0 open PRs (HEAD_CI RED_TESTS).
- phase-checksvar-measure: TriggeredPlayer CardsInHand/LifeTotal in Phase gates (+15/+19 faces); 5h 0% wk 66%
- draw-triggeredplayer: tests-only (resolver already supports it); next: Phase ValidPlayer qualifiers
- dig-targeted-owner: Dig Defined TargetedOwner (Audacious Swap shape); touches server_card_effects.cpp +11; coverage delta not measured
- zoneall-remember-changed: ChangeZoneAll RememberChanged True (Ghostway/Arjun/Asmodeus ~14 faces); coverage delta not run
- PR drainer: merged #632, #633 on DanFLewis/cockatrice-commander (added Still manual); deferred #631 (active external review claim); webatrice 0 actionable (HEAD_CI RED_TESTS).
- 2026-12-08 PR #634: triage_issues.py + gap envelope unwrapping
- draw-lose-defined PR #633: Draw TargetedAndYou, TriggeredCardController
- charm-repeat-modes PR #632: Charm CanRepeatModes
- pump-protect-each-color PR #631: Protection from each color pump keyword
- pr-drainer: commander merged #629 #630; deferred #627 (CHANGES_REQUESTED/tasogare) #628 (claimed:tasogare); webatrice 0 actionable (RED_TESTS)
- copy-controller: CopyPermanent Controller$ (#630)
- changezone-reorder: ChangeZone Reorder$ via OrderCards prompt (#629)
- digunit-players: DigUntil for other players + Tapped (#628); 5h 4% wk 65%
- exhaust-trigger #627: AbilityCast Activated.Exhaust triggers
- cmd-ojer-setstate #626: SetState CheckSVar gate, NonCombatDamageThisTurn
- cmd-kotis-rest #625: cast damaged player's exiled card, owner zones, undo (5h 0% wk 65%)
- PR Drainer: cockatrice-commander merged #623 (added Still manual), #624; deferred #622 (claimed); webatrice 0 actionable (HEAD_CI RED_TESTS).
- cmd-chiss-affinity: Chiss-Goria STAffinity automated
- cmd-kotis-play: partial; Kotis still manual (cross-player move to stack)
- cmd-foxglove-drawn: Mr. Foxglove automated (also effect_support.cpp)
- ci-fix-evendo-station: Evendo expectation now AUTOMATED (Station enforced)
- cmd-kynaios-definedplayer: Kynaios and Tiro (wk 64%)
- station-addstatic: Station AddStaticAbility$ (wk 64%)
- exhaust-mana: exhaust mana abilities (5h 8%+, wk 64%)
- pr-drainer: cockatrice-commander merged #615 #616 #617 (FAST_TRACK_GREEN) + #602 (merged commander-rules in pr-fix-1, 11 test targets green); webatrice 0 open PRs (HEAD_CI RED_TESTS)
- cmd-hearthhull-station: PR #617 (wk 64%)
- cmd-chiss-mayplay: PR #616 (wk 64%)
- cmd-ojer-dmgplus: PR #615 (5h ~?%, wk 64%)
- reducecost-computed #614: more computed ReduceCost/RaiseCost amounts
- cmd-loot-exhaust #613: Exhaust activated abilities once per object; exhaust mana still manual
- combat-damage-toughness #612: combat damage uses toughness
- ci-fix-phase-gate-defined #611: test-only fix for 2 HEAD failures (5h 3%, wk 64%)
- PR drainer: merged cockatrice-commander #608, #609, #610 (squash); deferred #602 (claimed); webatrice 0 actionable
- cmd-killian-attackers #610: AttackersDeclared EnchantedBy Aura.YouCtrl
- cmd-ghyrson-damage #609: DamageDone DamageAmount$ + DealDamage TriggeredTarget
- cmd-tam-proliferate #608: Proliferate Amount$ + PlaneswalkerType count (5h 0%/wk 63% at launch)
- PR drainer: merged #606 #603 (cockatrice-commander); deferred #602 (active review comment by tasogare-digitalily); webatrice 0 open PRs
- 2026-12-08 PR #607: fetch_submissions.py + triage_gaps cursor upgrade
- PR Drainer (flash): merged #601 (cockatrice-commander, ac6737d5c); skipped CI_PENDING #602,#603,#606; webatrice 0 open.
- 2026-12-08
- 2026-12-08 PR #604: public submissions list + keyset cursor
- computed Dig.DigNum from attackers (Choco)
- Play ForgetPlayed + library cast fix (Spock)
- phase trigger CheckDefinedPlayer + command-zone presence (Marchesa, Oloro)
- ci-fix stale phase TriggeredPlayer expectation
- PR Drainer (flash): commander merged 8 (#579,#588,#594,#595,#596,#597,#598,#599), skipped 2 deferred (#589,#593); webatrice (HEAD_CI RED_TESTS) merged 1 (#246).
- batch done #579 #597 #598 #599; 5h 12% / weekly 63%
- #599 w15-rolldice-resultsvar opened
- #597 cmd-meren-condition-targeted opened
- #598 cmd-zur-animate-target opened
- #579 fix: play-exile tests + nothing-remembered exemption pushed 395511d1a (5h 9%/wk 62% at launch)
- 2026-12-08 PR #596 (Antigravity claude-sonnet-5-5-medium): Nekusar Phase Defined TriggeredPlayer
- 2026-12-08 PR #595 (Antigravity claude-sonnet-5-5-medium): Hakbal Explore Defined Valid
- 2026-12-08 PR #594 (Antigravity claude-sonnet-5-5-medium): Ketramose ChangesZoneAll PlayerTurn
- 2026-12-08 PR #589 (Antigravity claude-sonnet-5-5-medium): W12-VALID-PLAYER-AND-SELECTORS complete
- 2026-12-08 PR #588 (Antigravity claude-sonnet-5-5-medium): W12-EXPR-PUMP-AND-TAP complete
- 2026-12-08 PR #593 (Antigravity claude-sonnet-5-5-medium): Pantlaza 3b ChangesZone.ResolvedLimit
- 2026-12-08 PR #592 (Antigravity claude-sonnet-5-5-medium): Pantlaza 3a expr:Discover.Num
- 2026-12-08 merged #591 (P0 Chroma CI fix), #583 (ExiledWith), #590 (deck-audit commander weights)
- P0 ci-fix-count-expr: stale Chroma.Red fixtures after #565; 5h 7% wk 62%
- 2026-12-08 PR #589 (Antigravity claude-sonnet-5-5-medium): W12-VALID-PLAYER-AND-SELECTORS
- 2026-12-08 PR #588 (Antigravity claude-sonnet-5-5-medium): W12-EXPR-PUMP-AND-TAP
- PR Drainer: squash-merged cockatrice-commander #585 #587 #584 #586 (added Still manual to #586); skipped #583 (CI_PENDING) & #579 (DEFERRED); webatrice held at HEAD_CI RED P0 gate (#246 held).
- 2026-12-08 PR drainer test run: merged #561, #558, #564, #565, #562, #567; blocked #579 (missing play_exile_test coverage); held webatrice #246 (HEAD RED).
- w13-effect-remember PR #587
- w13-discard-unlesstype PR #586 (5h 3% / wk 62% at launch)
- w12-cantattack -> #585 (13 faces); w12-reducecost-x no PR (held files). 5h/wk see state
- w14-draw-params #584 Draw RememberDrawn/CheckSVar; batch 3 no-PR on held files; 5h 10% wk 61% at launch
- w12-selectors: no PR, modified needs server_rules_support (#564); You/Player/Paired not selector-only
- w13-dice-result: no PR, needs script_support + server_card_effects (held #565 etc); requeue after merges
- w14-charm-repeat: no PR, Charm repeats need server_card_effects (held #565); retry after merge
- #582 w12-putcounter-params opened
- #581 w11-changezoneall-shuffle opened (staples1 Rakdos Charm failure unverified vs base)
- #580 w13-prevent-repl opened; 5h 7%/wk 61% at launch
- W14 play-exile: ChooseCard from exile, Play Defined$ ChosenCard/Imprinted/ExiledWith; +42 abilities
- W13 chooser: Chooser$/DefinedPlayer$ targeted picks; ~+72 faces; 5h 5% wk 60%
- W13 remembered/AtEOT: CopyPermanent AtEOT$, ImmediateTrigger RememberObjects partial; 5h 5% wk 60%
- W14 MayPlay Secondary only; rest blocked by open-PR files
- W14 goad Defined only; SkipPhase/Charm repeat/sac prompt wait on open PRs
- W13 Reveal Random/RevealValid; random discard redraw on re-plan is an untested follow-up
- W11 pump slice: partial (Debuff Defined only); Pump.Duration needs script_support/server_game
- 06:23 batch done #570-#572: 5h 3% / wk 60%
- w12-trigger-mutate: DamagedBy triggers, pure-Cleanup Static
- w11-static-combat: EffectSource statics, CanAttackDefender, MustAttack You
- w13-reveal-peek: PeekAndReveal.Defined (06:xx)
- w12-branch-removeall: PR #569 (+3 faces; rest needs server_card_effects/count_expr)
- w11-untap-params: PR #568 (adopted orphan)
- W11-CHOOSECARD-HAND: no PR (0 face gain until ChangeZone from Hand with Defined$ ChosenCard); parked 9faa2ee18+d44842d6c in cockatrice-w11-choosecard-hand, do not recycle
- W11-CANBLOCKAMOUNT: CanBlockAmount$ N/CanBlockAny multi-block + damage division; new rules/block_count_grant
- W11-REVEAL-YOUCHOOSE: reveal whole hand / LookYouChoose private / RevealNumber; edits server_game.cpp, script_support.cpp
- W11-TOKEN-EXPR-AND-PUMP: token pump + more TokenAmount values; 28 fewer blocked faces; also edits server_card_effects.cpp (overlaps #559). 5h 7% wk 59% at launch
- W11-PHASE-ISPRESENT: Present* params landed (+39 faces); trigger:Always left. wk 59%
- W11-CONT-BLOCKAMOUNT: no change; needs server_combat.cpp/.h (one-block limit in setBlocker). Claim released
- W11-REVEAL-DIG: PeekAndReveal RevealValid/RevealOptional landed (+22 faces); DigMultiple, RevealYouChoose left
- W11-API: PermanentCreature + Earthbend landed; Empower left (needs Jace token). 5h 5%/wk 59% at launch
- w11-targets-many-none PR #561
- w11-expr-deal-damage PR #560
- w10-mill-redirect-remember PR #559
- w10-beholdexile-cost PR #558 (5h 3%+, wk 59%)
- 2026-12-08
- PR-WATCH: merged #551 (w10-pump-count-terms) as 7ad1538a4 after review fixes 2b3e5d1e0 (library-size test, conceded players skipped)
- PR-WATCH: merged #554 W10-MILL-REDIRECT-UNDO as 46bda8638 (clang-format fix fc11eb9c1; 4 targeted tests pass both cardsfolder modes)
- w10-exiledwith-leftovers: #555 ChangeZoneAll + spell exiles recorded; BeholdExile left
- w10-mill-redirect-undo: #554 mill applies exile redirects (MillExile undo); 5h 27%+ weekly 58%
- 2026-12-08 PR-WATCH: merged #553 W10-CHANGEZONE-EXILEDWITH (5a2f83003); format fix 745f1c563, targeted tests green both FORGE modes
- w10-changezone-exiledwith: PR #553; also edits server_effect_statics.h, server_game.cpp, defined_spec
- w10-copy-exceptions-common: PR #552; also edits server_sba.cpp; legendary selectors leftover after #551
- PR-WATCH: merged #549 W10-CHANGEZONE OriginAlternative$ (f26fcb50a); clang-format fix 8139b839a
- PR-WATCH: merged #550 W10-CHOSENTYPE-CANTCHANGELIFE as c6ef73a6c (format fix 70f3210c6; targeted tests green both FORGE_CARDSFOLDER modes).
- W10 pump count terms PR open
- W10 ChosenType + CantChangeLife PR open
- 2026-12-08 PR-WATCH: merged #547 W10-COPY-LKI after #539; rebased, targeted tests green both cardsfolder modes
- W10 OriginAlternative PR open (5h/weekly at launch 20%/57%)
- PR-WATCH: #539 Devotion/DifferentCardNames merged 47358fbbb after fixing hybrid double count (CR 700.5a) and 9 tests using Devotion as unsupported (eaefbf408)
- 2026-12-08 PR-WATCH: merged #548 W10-ETB (a9e50e06e); format fix a1e2fef91, 43 movecard tests green both modes.
- 2026-12-08 PR-WATCH: #547 W10-COPY-LKI held, stacked on #539 (changes requested by loop session); review of own commit clean
- w10-etb-triggers PR #548
- w10-copy-lki-triggered PR #547 STACKED on #539; #539 breaks copy_spec_test NumCopiesThroughCountExpr (still expects Devotion unsupported)
- w10-keyword-counters-sba PR #546; 5h 14% wk 56% at launch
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

Older log entries archived in [[Plan-Log-Archive-2026-12-06-to-07]], [[Plan-Log-Archive-2026-12-05-to-06]], and [[Plan-Log-Archive-2026-12-04-to-05]].
- 2026-12-10 prerelease (webatrice#262):
  - webatrice#271 merged (closes #264): sealed deckbuilder. It adds the meta.prerelease pool record, sealed validation (40+ main, pool-only non-basics, copy limits, basics unlimited), the "Sealed: N" chip and move-one-copy row actions.
  - webatrice#273 merged (closes #265, #266): Sealed deck panel with shape and curve advice, plus basic steppers that use the event set's own printings, full art included.
  - cockatrice-commander#726 merged (closes #719): Server_PrereleasePools with SessionCommand 1042-1044 and Response 1116. Events register with their host through registerEvent; until #720 lands, no events exist at runtime.
  - Next: #720 Swiss lobby (calls registerEvent/unregisterEvent), then webatrice#267 (pool submit flow, needs the vendor proto bump), #268, #269, and server #721, #722.

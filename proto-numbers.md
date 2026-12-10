# Reserved protocol numbers across parallel branches (check before choosing; edit only your line)
## Event_GameLogNotice NoticeType
- 13 CARD_PARTIALLY_RESOLVED (partial-resolve-warning, server PR #10, another session)
- 14 TRIGGER_OFFERED (etb-triggers, PR #9; renumbered from 13)
- 15-19 prompt protocol (step 4)
- 20-22 combat (combat-attackers)
- 23-29 stack/priority (stack-order and later slices)
- 30-34 creature damage
## GameCommand ext
- 1303 Command_PromptResponse (step 4)
- 1304 Command_QueryValidTargets (valid-target-query)
- 1310-1314 combat
- 1320-1329 stack/priority
## Response ext
- 1300 Response_ValidTargets (valid-target-query; VALID_TARGETS = 1300 in response.proto)
## GameEvent ext
- 2024 Event_PromptRequest, 2025 Event_PromptClosed (step 4)
- 2030-2039 combat (Event_CombatChanged 2030)
- 2040-2049 stack/priority
- 2050-2059 prerelease events (Event_PrereleasePairings 2050, Event_PrereleaseStandings 2051, Event_DrawOffer 2052, Event_MatchScore 2053)
## Event_GameStateChanged fields
- 10 pending_prompt (step 4)
- 20 combat
- 21-25 stack/priority

- creature-damage: CardAttribute AttrDamage = 8; ServerInfo_Card field 18 damage; notices 30-34 (LETHAL_DAMAGE = 30).

- NoticeType 35 TRIGGER_FLOOD_CAPPED (trigger-types slice 1).

## Additional planned reservations (2026-12-04, Antigravity planning)
- active-face-and-capabilities (plan-active-face-and-capabilities.md): CardAttribute AttrActiveFace = 10; CardToMove field 5 active_face; ServerInfo_Card field 21 active_face; Command_ResolveCard field 2 face_name; ServerInfo_Game field 25 rules_capabilities; GameCommand ext 1342 Command_QueryCardSupport; Response ext 1305 Response_CardSupport.
- named-counters-and-eot-buffs (plan-named-counters-and-eot-buffs.md): ServerInfo_CardCounter field 3 counter_type; Command_SetCardCounter field 5 counter_type; Event_SetCardCounter field 5 counter_type; ServerInfo_Card field 22 eot_buffs; NoticeType 36-39 (SBA_LEGEND_RULE = 36, SBA_ZERO_TOUGHNESS = 37, SBA_UNATTACHED_AURA = 38, EOT_BUFFS_CLEARED = 39). S1 (branch named-counters) now uses counter_type on ServerInfo_CardCounter 3, Command_SetCardCounter 5, Event_SetCardCounter 5; eot_buffs and notices 36-39 still unused. S3 (branch eot-buffs) now uses ServerInfo_Card 22 eot_buffs and NoticeType 39 EOT_BUFFS_CLEARED; 36-38 untouched.
- stack-effects-and-abilities (plan-stack-effects-and-abilities.md): GameCommand ext 1340 Command_ActivateAbility, 1341 Command_UndoLast; NoticeType 40-42 (ABILITY_ACTIVATED = 40, SPELL_COUNTERED = 41, LIBRARY_SEARCHED = 42); Event_GameStateChanged field 26 undo_summary.

- I-003 (issue-worker, 2026-12-04): Event_ServerIdentification field 6 supports_card_effect_automation.
- replacement-effects S1 (branch enters-tapped, 2026-12-05): NoticeType 43 ENTERED_TAPPED. AttrDoesntUntap already exists as 7.
- active-face S2 (branch active-face, 2026-12-05): using exactly AttrActiveFace = 10; CardToMove field 5 active_face; ServerInfo_Card field 21 active_face; Command_ResolveCard field 2 face_name. No others.
- mana S2 (branch tap-for-mana, 2026-12-05): GameCommand ext 1350 Command_TapForMana, 1351 Command_UndoMana; Response ext 1310 Response_TapForMana (TAP_FOR_MANA = 1310 in response.proto); NoticeType 44-47 (MANA_ADDED = 44, MANA_REFUSED = 45, MANA_UNDONE = 46, UNDO_MANA_FAILED = 47).

- combat S2 (branch combat-blockers, 2026-12-05): GameCommand ext 1311 Command_DeclareBlocker (inside 1310-1314). Message-local only: Command_ConfirmCombat field 3 force, ServerInfo_Combat.Issue / field 5 issue. No other global numbers.

- stack-effects S1 (branch counterspell, 2026-12-05): NoticeType 41 SPELL_COUNTERED; Response_ValidTargets.CardRef field 3 `zone` (message-local). Nothing else from the stack-effects plan (40, 42, 1340, 1341, field 26 stay reserved for S2-S4).

- combat S3 (branch combat-player-damage, 2026-12-05): GameCommand ext 1313 Command_DealCombatDamage; Response ext 1311 Response_CombatDamagePlan (COMBAT_DAMAGE_PLAN = 1311 in response.proto); NoticeType 20 COMBAT_DAMAGE_DEALT, 22 COMBAT_DAMAGE_UNDONE. Message-local: CombatAssignment, Response_CombatDamagePlan fields.
- active-face S3 (branch rules-capabilities, 2026-12-05): using exactly ServerInfo_Game field 25 rules_capabilities; GameCommand ext 1342 Command_QueryCardSupport (QUERY_CARD_SUPPORT); Response ext 1305 Response_CardSupport (CARD_SUPPORT = 1305). No others.

- mana S3b (branch pay-cost-command, 2026-12-05): GameCommand ext 1352 Command_PayCost (PAY_COST); Response ext 1312 Response_PayCost (PAY_COST = 1312 in response.proto); NoticeType 49 COST_PAID (48 stays with CMD-S1). Message-local: Command_PayCost / Response_PayCost fields, ServerInfo_ManaPool (new file).

- KW-S2b (branch granted-keywords-combat, 2026-12-05): ServerInfo_Card field 23 granted_keywords (repeated string). No others.
- ATT-S2 (branch aura-attach, 2026-12-05): NoticeType 50 AURA_ATTACHED. No others.
- STOPS-S1 (branch phase-stops, 2026-12-05): GameCommand ext 1360 Command_SetPhaseStops (SET_PHASE_STOPS); NoticeType 51 PHASE_STOP; Event_GameStateChanged field 30 phase_stops. No others.
- CMD-S1b (branch commander-pairing-notice, 2026-12-05): NoticeType 48 COMMANDER_PAIRING. No others.
- SBA-S4b (branch sba-notices, 2026-12-05): NoticeType 36 SBA_LEGEND_RULE, 37 SBA_ZERO_TOUGHNESS, 38 SBA_UNATTACHED_AURA (the reservation made by named-counters). The "N more" notice reuses the type of the first notice left out, with card_id -1.
- CM-S2 (branch cost-modifiers, 2026-12-05): message-local only: Response_PayCost fields 13 base_cost, 14 adjustments, nested Response_PayCost.Adjustment. No global numbers.
- ZONE-S3 (branch zone-all, 2026-12-05): NoticeType 52 ZONE_ALL_CAPPED. No others.
- ZONE-S2 (branch zone-graveyard-target, 2026-12-05): NoticeType 53 GRAVEYARD_CARD_MOVED. No others.
- PROMPT-S3 (branch prompt-library-look, 2026-12-05): NoticeType 15 LIBRARY_LOOKED (16-19 stay reserved for other prompt slices). ServerInfo_Prompt.Kind ORDER_CARDS = 6 already exists and is used; no new Kind values. No other global numbers.
- REPL-S2b (branch repl-redirect, 2026-12-05): NoticeType 54 GRAVEYARD_REDIRECTED. No others.
- ACT-S2 (branch activate-ability, 2026-12-05): GameCommand ext 1340 `Command_ActivateAbility` and NoticeType 40 `ABILITY_ACTIVATED` now used (no longer reserved). 1341, 42, field 26 stay reserved.
- SAGA-S2 (branch saga-chapters, 2026-12-05): NoticeType 55 reserved.
- CTRL-S1b (branch gain-control, 2026-12-05): NoticeType 56 reserved.
- FX-S1 (branch effect-statics, 2026-12-05): NoticeType 57 reserved. Its Event_GameStateChanged / ServerInfo_Game field: worker re-reads and claims the next free one here.
- MASS-S5 (branch regenerate, 2026-12-05): NoticeType 58 reserved.
- FX-S1 (branch effect-statics, 2026-12-05): claims Event_GameStateChanged field 31 effect_statics (with NoticeType 57).
- FX-S1 final: NoticeType 57 EFFECT_STATICS_ENDED; Event_GameStateChanged field 31 effect_statics (repeated string).
- ACT-S3 (branch ability-list, 2026-12-05): message-local only: Response_CardSupport field 5 abilities, nested Response_CardSupport.Ability fields 1-6 (ability_index, text, cost, is_mana_ability, automated, reason). No global numbers.
- SEARCH-S3 (branch library-search, 2026-12-05): NoticeType 42 LIBRARY_SEARCHED (the stack-effects reservation). No others; PICK_CARDS reused.
- PROMPT-S4 (branch choose-type, 2026-12-05): ServerInfo_Card field 24 chosen. No others (PICK_MODE reused).
- ALT-S1b (branch cycling, 2026-12-05): NoticeType 59 CYCLED. Message-local: Command_ActivateAbility field 5 cycle. No others.
- PROMPT-S5 (branch divided-damage, 2026-12-05): reuses the existing ServerInfo_Prompt.Kind DIVIDE = 5 and Command_PromptResponse.amount; message-local only: ServerInfo_Prompt.Option field 7 suggested (the default even share); for DIVIDE, total is the amount to divide. No global numbers.
- COPY-S1b (branch copy-permanent, 2026-12-05): ServerInfo_Card field 25 copy_of (name of the card this permanent is a copy of). No others.
- CNT-S5 (branch counter-pick, 2026-12-05): no global numbers; PICK_MODE reused, no new prompt kind.
- REPL-S4 (branch prevent-damage, 2026-12-05): NoticeType 60 DAMAGE_PREVENTED. No others.
- CAP-CYCLE (branch cycle-capability, 2026-12-05): message-local only: nested Response_CardSupport.Ability field 7 is_cycling. No global numbers.
- ALT-S2 (branch flashback, 2026-12-05): NoticeType 61 ALT_CAST_EXILED. Message-local: Command_ActivateAbility field 6 unearth. No others.
- DIG-S2 (branch dig-until, 2026-12-05): NoticeType 62 DIG_UNTIL. No others.
- PROMPT-S6 (branch unless-pays, 2026-12-05): ServerInfo_Prompt.Kind UNLESS_PAY = 7. No others.
- X-PAID (branch x-paid, 2026-12-05): message-local only: Command_PayCost field 6 x, Command_ActivateAbility field 7 x, Response_PayCost field 15 x_paid. No global numbers; no new prompt kind (X is chosen in the command, not asked).
- ALT-S3 (branch kicker, 2026-12-05): message-local only: Command_PayCost field 7 kicks, 8 buyback; Response_PayCost field 16 kicks_paid, 17 buyback_paid. No global numbers; no prompt kind.
- TURN-HISTORY (branch turn-history, 2026-12-05): no global numbers; server-only state.
- SICK-STATE (branch sick-state, 2026-12-05): CardAttribute AttrSummoningSick = 11; ServerInfo_Card field 26 summoning_sick, field 27 has_haste. No others.
- ISSUE-REPORT (branch issue-report, 2026-12-05): SessionCommand ext 1038 Command_ReportIssue (REPORT_ISSUE = 1038 in session_commands.proto); Response ext 1109 Response_ReportIssue (REPORT_ISSUE = 1109 in response.proto). Message-local: both messages' fields, Response_ReportIssue.Status. No others.
- ABILITY-MARK (branch ability-mark, 2026-12-05): ServerInfo_Card fields 28 ability_token, 29 ability_source_id, 30 ability_index. Message-local: Event_CreateToken fields 12-14 (same names), Event_GameLogNotice field 7 source_card_id. No others.
- OFFER-TARGET (branch offer-target, 2026-12-05): message-local only: Event_DestroyCard field 3 ability_token. No global numbers; PICK_CARDS reused.
- ALT-COST (branch alt-cost, 2026-12-05): message-local only: Command_PayCost field 9 alt_cost; Response_PayCost field 18 alt_cost_paid. No global numbers; no prompt kind.
- TOKEN-ATTACKING (branch token-attacking, 2026-12-05): NoticeType 63 ENTERED_ATTACKING. No others.
- ALT-COST-PICK (alt-cost-pick, 2026-12-05): no new numbers (reuses PICK_CARDS / PICK_MODE and Command_PayCost.alt_cost).
- ALT-COST-ADVERTISE (branch alt-cost-advertise, 2026-12-05): NoticeType 64 ALT_COST_PAID. Message-local: Response_CardSupport field 6 alt_costs, nested Response_CardSupport.AltCost fields 1-5 (index, text, cost, automated, reason). No others.
- LIFE-END (branch life-end, 2026-12-05): NoticeType 65 GAME_END_EFFECT. No others; CONFIRM prompt reused.
- FREEFORM (branch freeform-battlefield, merged #264, 2026-12-06): CardToMove fields 10 free_x, 11 free_y; ServerInfo_Card fields 40 free_x, 41 free_y; Event_MoveCard fields 20 free_x, 21 free_y. No others.
- PLAY-PERMISSION (branch play-permission, 2026-12-06): NoticeType 66 LAND_PLAY_LIMIT; ServerInfo_PlayerProperties field 13 play_state; new serverinfo_play_state.proto (message-local). No others.
- RANDOM-FIRST (branch random-first, 2026-12-06): GameCommand ext 1361 Command_PickRandomFirstPlayer (PICK_RANDOM_FIRST_PLAYER); NoticeType 67 `RANDOM_FIRST_PLAYER`; Event_GameStateChanged field 32 `turns_begun`. No others.
- I009-STACK (branch i009-stack, 2026-12-06): NoticeType 68 SPELL_LEFT_STACK. No others.
- PHASING (branch phasing, 2026-12-06): CardAttribute AttrPhasedOut = 12; ServerInfo_Card field 42 phased_out; NoticeType 70 PHASED_OUT, 71 PHASED_IN. No others.
- GRANTED-ABILITIES-S2 (branch granted-abilities-s2, 2026-12-06): message-local only: Command_TapForMana field 4 `ability_key`; Response_TapForMana field 8 `ability_key`, Response_TapForMana.Option field 8 `ability_key`. No global numbers.
- FREEFORM-PROP (branch freeform-prop, 2026-12-06): GameCommand ext 1362 Command_SetFreeformBattlefield (SET_FREEFORM_BATTLEFIELD); ServerInfo_PlayerProperties field 14 `freeform_battlefield`. No others.
- DECK-SUBMIT (branch deck-submit, 2026-12-06): SessionCommand ext 1039 Command_SubmitPriorityDeck (SUBMIT_PRIORITY_DECK = 1039 in session_commands.proto); Response ext 1110 Response_SubmitPriorityDeck (SUBMIT_PRIORITY_DECK = 1110 in response.proto). Message-local: both messages' fields, Response_SubmitPriorityDeck.Status. No others.

- SUBMIT-QUEUE (branch deck-submit, 2026-12-06): SessionCommand ext 1040 Command_SubmitIssueReport (SUBMIT_ISSUE_REPORT = 1040); AdminCommand ext 1017 Command_ListSubmissions (LIST_SUBMISSIONS = 1017), ext 1018 Command_AckSubmissions (ACK_SUBMISSIONS = 1018); Response ext 1111 Response_SubmitIssueReport (SUBMIT_ISSUE_REPORT), 1112 Response_ListSubmissions (LIST_SUBMISSIONS), 1113 Response_AckSubmissions (ACK_SUBMISSIONS). Message-local: Command_SubmitPriorityDeck field 6 banner_card (commander now optional), Response_SubmitPriorityDeck field 5 item_id.
- DECK-SYNC (branch deck-sync, 2026-12-06): SessionCommand ext 1050 Command_FetchExternalDeck (FETCH_EXTERNAL_DECK = 1050 in session_commands.proto); Response ext 1120 Response_FetchExternalDeck (FETCH_EXTERNAL_DECK = 1120 in response.proto). Message-local: both messages' fields, Response_FetchExternalDeck.Status. No others.
- SUBMIT-DB (branch submit-db, 2026-12-06, supersedes the admin part of SUBMIT-QUEUE): SessionCommand ext 1041 Command_ListSubmissions (LIST_SUBMISSIONS = 1041, any user); ModeratorCommand ext 1020 Command_AckSubmissions (ACK_SUBMISSIONS = 1020); Response ext 1114 Response_ListSubmissions, 1115 Response_AckSubmissions. AdminCommand 1017/1018 and Response 1112/1113 removed. Message-local: Command_ListSubmissions fields 2-5 (kind, status, since, offset), Response_ListSubmissions Item fields 6-8 and field 3 total.
- CAST-RESTRICT (branch cast-restrict, 2026-12-06): NoticeType 72 CAST_RESTRICTED. No others.
- MANUAL-TOKEN-TYPES (branch manual-token-types, 2026-12-06): message-local only: Command_CreateToken field 14 types. No global numbers.
- OPT-ATTACK-COST (branch opt-attack-cost, 2026-12-06): ServerInfo_Card field 43 `exerted`. No others.
- HASTE-SICKNESS (branch HASTE-SICKNESS, 2026-12-06): CardAttribute AttrHasHaste = 13. No others.
- CONT-ADDABILITY (branch cont-addability, 2026-12-06): message-local only: Command_ActivateAbility field 8 `ability_key`. No global numbers.
- KW-MORPH (branch kw-morph, 2026-12-07): message-local only: Command_FlipCard field 5 `pay_cost`. No global numbers.
- EXTRA-TURNS (branch extra-turns, 2026-12-07): message-local only: Event_GameStateChanged fields 33 extra_turn_players, 34 skip_turn_players. No global numbers.
- ALTER-ATTRIBUTE (branch alter-attribute, 2026-12-07): ServerInfo_Card field 44 suspected. No others.
- PRERELEASE-POOL (branch prerelease-event-pool, 2026-12-10): SessionCommand ext 1042 Command_PrereleasePoolSubmit (PRERELEASE_POOL_SUBMIT), 1043 Command_PrereleasePoolGet (PRERELEASE_POOL_GET), 1044 Command_PrereleasePoolClear (PRERELEASE_POOL_CLEAR); Response ext 1116 Response_PrereleasePool (PRERELEASE_POOL). Message-local: PrereleasePoolCard, all three commands' fields, Response_PrereleasePool fields and Status. No others.
- PRERELEASE-LOBBY (branch prerelease-lobby, 2026-12-10): RoomCommand ext 1005 Command_PrereleaseNextRound (PRERELEASE_NEXT_ROUND = 1005); GameEvent ext 2050 Event_PrereleasePairings, 2051 Event_PrereleaseStandings (block 2050-2059 for prerelease events); Command_CreateGame field 18 prerelease_event; ServerInfo_Game field 19 prerelease_event, 20 prerelease_event_id. Message-local: ServerInfo_PrereleaseTable, ServerInfo_PrereleaseStanding and both events' fields. No others.
- PRERELEASE-RESULTS (branch prerelease-results, 2026-12-10): GameCommand ext 1363 Command_OfferDraw (OFFER_DRAW), 1364 Command_AcceptDraw (ACCEPT_DRAW); RoomCommand ext 1006 Command_PrereleaseSetResult (PRERELEASE_SET_RESULT); GameEvent ext 2052 Event_DrawOffer, 2053 Event_MatchScore. Message-local: ServerInfo_MatchScoreLine and all their fields. No others.
- PRERELEASE-DECK-CHECK (branch prerelease-deck-check, 2026-12-10): Response ext 1117 Response_DeckValidation (DECK_VALIDATION = 1117 in response.proto). Message-local: its problems field. No others.

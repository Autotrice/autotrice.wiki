# Still manual

Parts of recognised mechanics that the server does not automate yet: the player does them by hand. `docs/forge-coverage.md` counts these cards as enabled, so this page is where the leftovers are tracked and ranked (Plan rule 15).

Add a row with `bash C:/Users/Dan/projects/cockatrice-plans/manual-gap.sh "<Area>" "<what stays manual>" "<~faces or ?>" "<PR # or slice>"`. Close one with `manual-gap.sh --done "<what>" "<PR #>"`. Rank open rows by faces, the same way as coverage blockers.

| Status | Area | What stays manual | Faces | Source | Added |
|---|---|---|---|---|---|
| done #458 | Foretell | the {2} foretell payment is not charged (pay by hand) | ~55 | KW-FORETELL | 2026-12-07 |
| done #542 | Foretell | SpellCast triggers do not fire for casts from exile | ? | KW-FORETELL | 2026-12-07 |
| open | Foretell | Foretold/ForetellAnyTurn/Mode$ Foretell trigger and MayPlay Foretold shapes | ~10 | KW-FORETELL | 2026-12-07 |
| done #1039/#1430 | Madness | discard as a cost or by cycling is exiled for madness | ? | KW-MADNESS | 2026-12-18 |
| open | Madness | dragging a card to the graveyard by hand is not exiled for madness | ? | KW-MADNESS | 2026-12-07 |
| done 1039 | Madness | a second madness card in one discard goes to the graveyard (one question at a time) | ? | KW-MADNESS | 2026-12-07 |
| done #1696 | Madness | madness cast from exile fires whenever-you-cast triggers | ? | KW-MADNESS | 2026-12-18 |
| open | Cumulative upkeep | non-mana upkeep costs (PayLife, Discard) are paid by hand | ? | PR #422 | 2026-12-07 |
| open | Cumulative upkeep | upkeep costs with variables or other payers are paid by hand | ? | PR #422 | 2026-12-07 |
| open | SpellCast triggers | a spell cast from Adventure exile does not offer its own cast trigger (Cascade & Discover landed in #1699) | ? | PR #209, #319, #421, #1699 | 2026-12-18 |
| done #450 | Station | Station N threshold abilities (becomes a creature, set P/T) are applied by hand | ? | KW-STATION | 2026-12-07 |
| open | Enters as a copy | ChoiceZone and graveyard copies are chosen and applied by hand | ~10 | PR #416 | 2026-12-07 |
| open | Enters as a copy | copy exceptions AddTriggers/AddAbilities/AddSVars/NewName/NonLegendary by hand | ? | PR #416 | 2026-12-07 |
| open | Crew | Crew X (variable crew power) is crewed by hand | ? | PR #411 | 2026-12-07 |
| open | Convoke | face-down or unscripted creatures are tapped for convoke by hand | ? | PR #415 | 2026-12-07 |
| open | Protection | protection with undecidable selector or source colours is not enforced | ? | PR #414 | 2026-12-07 |
| open | Dice and coins | RollDice with modifiers or several dice is rolled by hand | ? | PR #398 | 2026-12-07 |
| open | Dice and coins | FlipCoin with FlipUntilYouLose, Amount or per-player flips by hand | ? | PR #398 | 2026-12-07 |
| open | Generic choice | AtRandom choices are rolled and applied by hand | ? | PR #395 | 2026-12-07 |
| open | Loyalty cost | X loyalty costs (SubCounter X) are paid by hand | ? | PR #385 | 2026-12-07 |
| open | Optional cost | optional pay-life casting cost (OptionalCost) is paid by hand | ? | PR #379 | 2026-12-07 |
| open | Phasing | PhaseIn/Phasing keyword activation, effect-created phase statics, and clearing/filtering targeting arrows to phased-out permanents by hand (Imprinted/ChosenCard/Remembered survive phasing since #1368/#1617) | ? | PR #298 | 2026-12-07 |
| open | Copy spell | choosing new targets for a copy: redraw its arrows by hand | ? | PR #236 | 2026-12-07 |
| open | Gift | GiftAbility chains with targets are resolved by hand | ? | PR #347 | 2026-12-07 |
| open | Ward | Ward with a non-mana cost, and Ward against abilities, is paid by hand | ? | PR #149 | 2026-12-07 |
| open | Devour | Devour X and Devoured-count cards are counted by hand | ? | PR #305 | 2026-12-07 |
| done 532 | Granted abilities | granted mana abilities with SubAbility or conditions are run by hand | ? | PR #301 | 2026-12-07 |
| open | Impulse play | MayPlay library-zone effect grants (effect-library) are tracked by hand (without-mana-cost/alt-cost parsed by #497; price paid by hand) | ? | PR #288 | 2026-12-07 |
| open | Panharmonicon | extra triggers for LifeGained/SpellCast/BecomesTarget/damage modes are by hand | ? | PR #372 | 2026-12-07 |
| open | Optional attack cost | IsPresent-gated costs and Exerted trigger are handled by hand | ? | PR #368 | 2026-12-07 |
| open | Land plays | AdjustLandPlays with dynamic amounts or conditions is tracked by hand | ? | PR #312 | 2026-12-07 |
| open | Reduce cost | Discard-as-cost for cost reductions is not auto-paid | ? | PR #344 | 2026-12-07 |
| done #447 | Unless cost | non-mana UnlessCost (PayLife, Discard, Sac, X) is paid by hand | ? | PR #134 | 2026-12-07 |
| open | Replacement damage | prevent-half, all-but-1 and X-amount damage shields are applied by hand | ? | PR #405 | 2026-12-07 |
| open | Player counters | rad counters and targeted-player PutCounter are added by hand | ? | PR #378 | 2026-12-07 |
| open | Alternative cost | tapXType and ManaRestriction alternative costs are paid by hand | ? | PR #208 | 2026-12-07 |
| open | Mana abilities | mana abilities with tapXType, discard, or NeedsChoice mana costs are paid by hand | ? | PR #152 | 2026-12-07 |
| open | Monstrous | Adapt and BecomeRenowned trigger modes are offered by hand | ? | PR #228 | 2026-12-07 |
| open | Kicker | two-cost Kicker lines (Kicker:1:G) are paid and tracked by hand; Buyback on spell copies or redirected spells stays manual | ? | PR #150 | 2026-12-07 |
| open | TgtZone | Play.TgtZone, Clone.TgtZone and Effect.TgtZone shapes are moved by hand | ? | I-009 | 2026-12-07 |
| done #444 | Suspend | Upkeep trigger from exile (TriggerZones$ Exile watchers) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | RemoveCounter on a card in exile | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | Haste for a creature cast via suspend (needs a suspended flag) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | Hand ability timing (sorcery speed unless instant/flash) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | K:Suspend expansion into hand ability + upkeep trigger | ? | KW-SUSPEND | 2026-12-07 |
| open | Modal spells | Modes chosen at cast: support still checked on every mode, so one unsupported mode makes the spell manual | ? | #383 (PR-WATCH) | 2026-12-07 |
| done #1337 | Ninjutsu | Commander ninjutsu (K:Commander ninjutsu, activated from the command zone) stays manual | ? | KW-NINJUTSU | 2026-12-07 |
| open | Ninjutsu | Declare-blockers-step timing is not enforced; the unblocked-attacker pick only needs blockers confirmed | ? | KW-NINJUTSU | 2026-12-07 |
| open | Ninjutsu | Activating with no unblocked attacker is not refused up front; payment fails at the pick | ? | KW-NINJUTSU | 2026-12-07 |
| done #903 | Morph/Disguise | Disguise ward {2} on the face-down permanent is not offered (a Ward offer would name the hidden card) | ~90 | KW-MORPH | 2026-12-07 |
| done | Morph/Disguise | Webatrice has no Cast face down or Turn face up (pay cost) action | ~200 | webatrice#242 | 2026-12-07 |
| open | Morph/Disguise | Cloak stays manual (Manifest landed in #477; Megamorph +1/+1 counter landed in #1582) | ~10 | KW-MORPH | 2026-12-07 |
| open | Morph/Disguise | Morph costs other than mana or PayLife (Reveal, Discard...) are paid and turned up by hand (PayLife landed in #1582) | ~30 | KW-MORPH | 2026-12-07 |
| open | Morph/Disguise | Cost changes (reducers/taxes) are not applied to a face-down spell's {3} | ? | KW-MORPH | 2026-12-07 |
| done #899 | Pump | PumpAll NumAtt$/NumDef$ Double (double each creature's power) applied by hand | ? | #441 | 2026-12-07 |
| open | Pump Double | NumDef$ Double ignores toughness changes planned earlier in the same resolve (NumAtt$ counts them) | ? | #441 | 2026-12-07 |
| open | Pump Double | Double on a face-down subject (falls back to manual) | ? | #441 | 2026-12-07 |
| done #1594 | Unless costs | non-mana unless cost asked of a targeted/countered player (unless:cost under Targeted/TargetedController payer) | ~40 | unless-costs | 2026-12-07 |
| done 1041 | Unless costs | PayEnergy, Return, ExileFromGrave, AddCounter/SubCounter unless costs | ~60 | unless-costs | 2026-12-07 |
| open | Unless costs | X/ChosenNumber life, discard or sacrifice amounts and mixed mana+part unless costs | ~30 | unless-costs | 2026-12-07 |
| done dup L33 | Unless costs | Ward with a non-mana cost (life, discard, sacrifice) | ~25 | unless-costs | 2026-12-07 |
| done #499 | Attach | DB$ Attach with Choices$ (player picks the host from a list) | ~22 | ATTACH-NONSPELL | 2026-12-07 |
| done #493 | Attach | DB$ Attach with TargetMin/TargetMax (optional or multiple hosts) | ~16 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | AttachedTo on ChangeZone (remaining Token AttachedTo$ shapes tracked on line 294) | ~80 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | DB$ Attach naming a host by Defined$ while also targeting (Defined + ValidTgts), several hosts, player hosts | ~15 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | an Aura or other attacher whose host legality the server can't read (non-Equipment, non-Fortification, unparsed Enchant) | ? | ATTACH-NONSPELL | 2026-12-07 |
| open | Link conditions | gates behind an earlier board change (apply-time evaluation) | ~56 | CONDITION-GATE | 2026-12-07 |
| open | Link conditions | ConditionDefined RememberedLKI/Sacrificed/TriggeredCardLKICopy and ConditionZone off-battlefield | ~150 | CONDITION-GATE | 2026-12-07 |
| open | Link conditions | Effect/ChangeZone/Draw gates with unsupported selectors | ~200 | CONDITION-GATE | 2026-12-07 |
| done #1269 | Suspend | K:Suspend:X (not expanded) | ~5 | #444 | 2026-12-07 |
| open | Suspend | Last time counter removed outside the upkeep trigger casts nothing (needs CounterRemoved trigger mode) | ? | #444 | 2026-12-07 |
| open | Suspend | Greater Gargadon suspended gate (no suspended property, no PresentZone Exile) | ~1 | #444 | 2026-12-07 |
| open | Suspend | Suspend as a special action without the stack (CR 116.2f) | ? | #444 | 2026-12-07 |
| open | Attach | a Defined$ host (e.g. TriggeredCardLKICopy) that left the battlefield before the attach resolves: refused | ? | ATTACH-NONSPELL | 2026-12-07 |
| open | Copy/Populate | populate whose token copy attacks (TokenAttacking$) | 1 | POPULATE | 2026-12-07 |
| open | Copy/Populate | populate whose copy gains keywords (PumpKeywords$; AtEOT$ done in #577) | 1 | POPULATE | 2026-12-07 |
| open | Copy/Populate | populate when a creature token you control is scriptless, face down, in another face or a copy with exceptions (whole populate stays manual) | ? | POPULATE | 2026-12-07 |
| open | ChangeZoneAll | targeted player with a battlefield origin (River's Rebuke, Hurkyl's Recall) | 2 | STAPLES-1 | 2026-12-07 |
| open | ChangeZoneAll | optional player target (TargetMin 0) or library destination (Endurance); card targets | ~15 | STAPLES-1 | 2026-12-07 |
| open | Delayed triggers | DelayedTrigger on an A: line (AB$/SP$ DelayedTrigger, e.g. Graceful Reprieve, Adarkar Valkyrie): delayed:ability-line | ~30 | DELAYED-TRIGGER | 2026-12-07 |
| done #1657 | Delayed triggers | Delayed ChangesZone with ValidCard Card.Self / StrictlySelf / EnchantedBy (Animate Dead family): delayed:ChangesZone.ValidCard | ~9 | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | Delayed ChangesZone from a zone other than the battlefield (Origin Graveyard/Exile/Any, e.g. Jailbreak): delayed:ChangesZone.Origin | ? | DELAYED-TRIGGER | 2026-12-07 |
| done #1657 | Delayed triggers | Delayed ChangesZone chains that read TriggeredCard to move the dead card (Cryptek, Melira): defined:ChangeZone.TriggeredCard | ~5 | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | RememberObjects forms the delayed spec cannot read (TriggeredNewCardLKICopy and other non-Targeted.<filter> forms) | ~3 | DELAYED-TRIGGER | 2026-12-07 |
| open | Play | Play from a library pool (Valid$ without IsRemembered, ValidZone$ Library) | ? | REMEMBERED-PLAY | 2026-12-07 |
| done #1828 | Play | ValidSA$ cmcLEY/cmcLEZ numeric tests against any computable SVar are read per alternative (Glamdring, Press the Enemy) | 2 | REMEMBERED-PLAY | 2026-12-19 |
| open | Station | Station-gated AddStaticAbility grants beyond keyword/P/T/land-play statics (e.g. MayPlay on Exploration Broodship) are applied by hand | ~15 | SET-PT-STATION | 2026-12-07 |
| open | SetPower | Set P/T statics combined with SetColor, RemoveAllAbilities or AffectedX amounts, and Effect-created Set statics, are applied by hand | ? | SET-PT-STATION | 2026-12-07 |
| done #462 | Counter replacements | One-more-counter lines limited to counters you put (ValidSource$ You \| ValidObject$): Doc Samson, Lae'zel | ~2 | REPLACE-QW | 2026-12-07 |
| done #462 | Counter replacements | One more counter on players (ValidPlayer$ You counter lines): Winding Constrictor, Lae'zel | ~2 | REPLACE-QW | 2026-12-07 |
| open | Enters tapped | Behold unless-cost (enters tapped unless you behold a card): Theorist's Sanctum | ~1 | REPLACE-QW | 2026-12-07 |
| done #902 | Counters | finality counter: a creature with one that would die is not exiled instead (returned-with-finality cards place the counter only) | ? | CHANGEZONE-V2 | 2026-12-07 |
| open | etbCounter | Convoked$Amount, Count$Compare, ExactManaCostGraveyard, ValidExile ExiledWithSource, PlayerCount*, ThisTurnCast, CheckSVar Mod/OtherRedCast counts and conditions | ~20 | K-TAIL | 2026-12-07 |
| open | Mana spent at cast | Converge/Adamant/CastTotalManaSpent, Count$xPaid, and Kicked/Multikicker counts on casts moved to stack without Command_PayCost (spend/kicks unknown) | ? | PR #146, #150, #202, #212, K-TAIL | 2026-12-07 |
| open | ETBReplacement | etbcopy params (copy_spec owned by #445) | 34 | K-TAIL | 2026-12-07 |
| done #1263 | Class | level-up triggers need a server_trigger_offers trigger | 22 | K-TAIL | 2026-12-07 |
| open | Equip | Equip:N:Flavor Name lines read as a selector | 7 | K-TAIL | 2026-12-07 |
| open | Bolster | bolster when a candidate creature's P/T has a static the server can't work out, an unreadable toughness, or an unknown creature match (refused, bolster by hand) | ? | BOLSTER | 2026-12-07 |
| open | Bolster | Bolster$ with RememberCards$ or with a subject param (Defined$/ValidTgts$/Choices$) | ~1 | BOLSTER | 2026-12-07 |
| done #596 | Triggered LKI | Defined$ TriggeredPlayer for Discard and DealDamage (TriggeredTarget on DamageDone done in #492/#498) | ~55 | LKI-TRIGGERED | 2026-12-07 |
| done #589 | Triggered LKI | ValidTgts ControlledBy TriggeredDefendingPlayer selector (ControlledBy TriggeredTarget done in #498) | ~56 | LKI-TRIGGERED | 2026-12-07 |
| open | Triggered LKI | TriggeredNewCard from Sacrificed triggers and exile-origin returns | ? | LKI-TRIGGERED | 2026-12-07 |
| open | Triggered LKI | ConditionDefined TriggeredNewCard / TriggeredAttacker | ? | LKI-TRIGGERED | 2026-12-07 |
| open | Attach | CantAttach ValidCardToTarget$ (Auras cast at a permanent, e.g. Guardian Beast) stays manual when its Target$ matches | 1 | CANTATTACH | 2026-12-07 |
| open | Attach | CantAttach statics whose selector answers Unknown (type tests while a type-changing static is out) leave the attach to the player | ? | CANTATTACH | 2026-12-07 |
| open | Foretell | {2} foretell payment when the pool can pay it more than one way (pay by hand; advisory notice) | ? | #458 | 2026-12-07 |
| open | Foretell | {2} foretell payment while a foretelling cost changer is out (Ranar, Cosmos Charger, Niko Defies Destiny; pay by hand) | ~3 | #458 | 2026-12-07 |
| done #1500 | Partner with | Partner with ETB tutor (target player may search for the named partner) automated in #1500 | ~52 | REPLACE-QW-2 | 2026-12-18 |
| open | Counter replacements | One-more/double counter lines are not applied to proliferate, -1/-1 and poison counters from infect/wither damage, PW loyalty-cost (+N) counters, or Saga lore counters (only PutCounter, ETB counters, starting PW loyalty, devour, explore, multiply) | ? | PR #237, REPLACE-QW-2 | 2026-12-07 |
| done #915 | Mana | TapsForMana reflected bonus when the tap produced 2+ kinds of mana (player picks) | ? | MANA-QW | 2026-12-07 |
| done #905 | Triggers | Werewolf last-turn spell count ignores spells cast from graveyard/exile | ? | TRIGGER-GATES-2 | 2026-12-07 |
| done #1266,#1278 | Player protection | A player with protection from everything can't be enchanted, and the Pump isn't blocked by it for other actors; targeting a protected player by an opponent's spell isn't refused (only damage is prevented) | ~12 | STAPLES-2 | 2026-12-07 |
| done #523 | Effects | Connive (draw, discard, +1/+1 counter if nonland discarded) | 35 | API-SMALL-1 | 2026-12-07 |
| done #914 | Effects | Fog and Goad state is not shown to a reconnecting client (fillRulesGameState in server_game.cpp) | ? | API-SMALL-1 | 2026-12-07 |
| open | Effects | Debuff of keywords read through facts.keywords selectors (not combatKeywordsOf), Indestructible/Hexproof | ? | API-SMALL-1 | 2026-12-07 |
| open | triggers | CounterAddedOnce ValidSource$ (what put the counters) | 13 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | triggers | LandPlayed Static$ (land-play statics) and ValidSA$ | 15 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | triggers | Scry/Surveil limits and gates (FirstTime, ToBottom) | 8 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | SacrificeAll | Defined$ Targeted/Remembered/Triggered/ChosenCard forms and Controller$ TriggeredPlayer/OriginalHostController stay manual | ~15 | SACRIFICE-PARAMS | 2026-12-07 |
| open | Seek | Zone Battlefield/Library MakeCard, Seek from another player's library, Seek count expressions beyond X, multi-selector Types$ | ? | SEEK-MAKECARD | 2026-12-07 |
| open | MakeCard | DefinedName$ / Name$ ChosenName, Spellbook$, Booster$, RememberMade$, TokenCard$, ImprintFound$, Zone Battlefield/Library | ? | SEEK-MAKECARD | 2026-12-07 |
| open | ChangeZone | WithCounters on graveyard ChangeType picks (LeaveRememberedEffect) and library searches | ? | CHANGEZONE-V3 | 2026-12-07 |
| open | ChangeZone | LibraryPosition 1 (second from top) for spells on the stack | ? | CHANGEZONE-V3 | 2026-12-07 |
| done #669 | AddPhase | extra combat/main phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| open | SkipPhase | skipped phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| open | ExtraTurnDelayedTrigger$ | delayed extra-turn triggers stay manual | few | EXTRA-TURNS | 2026-12-07 |
| open | SkipUntap$ | skip-untap stays manual | few | EXTRA-TURNS | 2026-12-07 |
| open | Extra-turn queue UI | Desktop client has no UI for Event_GameStateChanged extra_turn_players/skip_turn_players queue (server proto in #473, Webatrice TurnQueueStatus in webatrice #245) | 0 | EXTRA-TURNS | 2026-12-07 |
| done #901 | Dig | Choser$ Targeted: the target player chooses instead of the caster | ~8 | DIG-PARAMS | 2026-12-07 |
| open | Dig | Attacking$: Dig puts the creature onto the battlefield attacking | ~7 | DIG-PARAMS | 2026-12-07 |
| open | Dig | DigNum count shapes count_expr can't read (ThisTurnEntered, Bargained, CardTypes, TargetedPlayer$CardsInLibrary/HalfUp, ...) | ~28 (12 sole) | DIG-PARAMS -> EXPR-AMOUNTS | 2026-12-07 |
| open | Dig | WithMayLook: looking at the face-down exiled cards after the Dig resolves (shown once at exile; later via manual peek / MayLookAt static) | ? | DIG-PARAMS -> MAYLOOKAT-TOPLIB | 2026-12-07 |
| open | Dig | Targeted Dig putting another player's cards into a hand or onto the battlefield (refused at resolve) | ~0 | DIG-PARAMS | 2026-12-07 |
| done #899 | Pump | Duration$ Perpetual, UntilHostLeavesPlayOrEOT, UntilYourNextUpkeep: apply and end the pump by hand | ~95 | PUMP-PARAMS | 2026-12-07 |
| open | Pump | KWChoice$ offering a keyword the server can't grant (Fear, landwalk, protection...): choose and apply by hand | ? | PUMP-PARAMS | 2026-12-07 |
| open | Pump | Shroud or Hexproof granted to a player (Defined$ You or the player part of a combined Defined): the player's keyword is a manual note | ? | PUMP-PARAMS | 2026-12-07 |
| open | MayLookAt top of library | Look-only (MayLookAt You) cards: casting/playing from the top stays by hand unless reveal is turned on; server_play_permissions needs a public top card | ~14 | MAYLOOKAT-TOPLIB | 2026-12-07 |
| open | MayLookAt top of library | Desktop client has no look-at-top zone property; it shows a private look-at as reveal (player_event_handler) | ? | MAYLOOKAT-TOPLIB | 2026-12-07 |
| done #562 | Earthbend | Earthbend keyword (implicit target land + return-on-death state) | ~23 | MANIFEST-FAMILY | 2026-12-07 |
| open | Manifest | flip a manifested non-morph creature for its mana cost | ? | MANIFEST-FAMILY | 2026-12-07 |
| open | Manifest | Defined$ other than Remembered (ValidLibrary: Orochi Soul-Reaver, Thieving Amalgam), filtered Remembered, DefinedPlayer/ValidTgts shapes, Shuffle$ True after manifesting, Choices$ picks, and Defined$ on ManifestDread/Incubate (Defined$ Remembered with Amount$ and RememberManifested$ landed in #1834) | ? | MANIFEST-FAMILY, PR #1834 | 2026-12-19 |
| open | Incubate | Times on Incubate (computed Amount landed in #1827) | ? | MANIFEST-FAMILY, PR #1827 | 2026-12-19 |
| open | Combat | MustBlock with Choices$/Chooser$ (an opponent picks the creature that must block): the players pick it by hand | ~5 | COMBAT-REQS | 2026-12-07 |
| done #906 | Combat | MustBlock requirement checks flying/reach only; other evasion (menace, shadow, landwalk, protection) is left to the players | ~0 | COMBAT-REQS | 2026-12-07 |
| open | Combat | MustBlock with several attackers and no BlockAllDefined$ True (block one of them): the players pick which | ~2 | COMBAT-REQS | 2026-12-07 |
| open | Combat | CantBlockBy residual shapes (CheckSVar conditions, EnchantedBy/noName/cmcEven selectors) stay unchecked (DefenderCtrl done in #490) | ~21 | COMBAT-REQS | 2026-12-07 |
| open | Vote | StoreVoteNum$ (vote counts) | ~9 | MINIGAMES | 2026-12-07 |
| open | Vote | Secretly$ / VoteCard / player votes | ~9 | MINIGAMES | 2026-12-07 |
| open | Vote | Vote Defined$ other than Player; extra-vote statics (Tivadar-style) | ~9 | MINIGAMES | 2026-12-07 |
| open | Repeat | conditional repeats (RepeatCheckSVar/RepeatPresent/RepeatOptional/RepeatDefined) re-measure the board after each pass | ~40 | ALTER-REPEAT | 2026-12-07 |
| open | Repeat | a Repeat link with its own targets, or a count from trigger values (TriggerCount) | ~8 | ALTER-REPEAT | 2026-12-07 |
| done #487 | AlterAttribute | Suspected/Saddled/Prepared/Commander/Plotted attribute flags not started (split into #487 rows) | ~36 | ALTER-REPEAT | 2026-12-07 |
| open | Divided counters | PutCounter divided via Choices$/ChoiceAmount (no targets), RemovePhase$, and X-sized DividedAsYouChoose on other APIs (PreventDamage, DealDamage expr) | ~35 | FIGHT-DIVIDED | 2026-12-07 |
| open | Fight | Defined$ ParentTarget with no earlier targeted link is not detected by the audit (the resolve refuses it at play time); TriggeredTarget forms unchanged | ? | FIGHT-DIVIDED | 2026-12-07 |
| done #489/#574 dup L170 | Reveal/Look | Reveal (cards from hand: RevealValid/RevealDefined/AnyNumber/Random) is not automated | 23 | REVEAL-LOOK | 2026-12-07 |
| open | Reveal/Look | RevealHand with Optional, ImprintRevealed, RememberRevealedPlayer, RememberTargets, UnlessCost | ~10 | REVEAL-LOOK | 2026-12-07 |
| open | Reveal/Look | RearrangeTopOfLibrary with RearrangePlayer (another player rearranges) | 1 | REVEAL-LOOK | 2026-12-07 |
| open | Aura | Auras put onto the battlefield without being cast (choose host on ETB) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| done #665 | Aura | Enchant-player Curses (attach:player / attach:curse) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| open | Aura | Aura swap / Aura Graft / non-Choices moving of an Aura stays manual | 6 | AURA-ATTACH | 2026-12-07 |
| open | Reveal | RevealDefined$ (reveal Remembered/Self/Chosen cards), RevealAllValid$ (target player's matching cards, look + choose follow-up) | ~30 | REVEAL-FROM-HAND | 2026-12-07 |
| open | Reveal | Reveal Optional with OptionalDecider, RevealToAll/RevealTitle/PlayerTurn/BecomeStartingPlayer (pregame reveals) | ~3 | REVEAL-FROM-HAND | 2026-12-07 |
| open | Damage | ReplaceDyingDefined other Defined forms; DamageDone.Prevent leftovers; DamageSource non-Self forms; manual (non-automated) moves ignore the exile-instead-of-dying mark | ~40 | DAMAGE-PARAMS | 2026-12-07 |
| open | AlterAttribute | Suspected: un-suspecting (Activate$ False) (IsSuspected Valid$/Defined$ selectors landed in #1844) | ~4 | ALTER-ATTRIBUTE, PR #1844 | 2026-12-19 |
| open | AlterAttribute | Saddled, Harnessed, Plotted, Solved, Commander attributes (per-card state not built) | ~10 | ALTER-ATTRIBUTE | 2026-12-07 |
| open | AlterAttribute | Prepared attribute (copy-cast stays manual) | ~20 | ALTER-ATTRIBUTE | 2026-12-07 |
| open | Ring | Ring-bearer is legendary and can't be blocked by creatures with greater power (type add + combat restriction keyed to the bearer flag) | ? | RING-TEMPTS | 2026-12-07 |
| open | Ring | Ring level 2-4 abilities (bearer attacks: loot; becomes blocked: blocker sacrificed; combat damage to a player: opponents lose 3) need a trigger granted to the bearer by level | ? | RING-TEMPTS | 2026-12-07 |
| open | Ring | Whenever the Ring tempts you triggers when you control no creature (no bearer, so no event); tempting a player other than you | ~5 | RING-TEMPTS | 2026-12-07 |
| open | ExchangeControl | player targets, RememberExchanged, ExchangeControlVariant | ? | #490 | 2026-12-07 |
| open | CantBlockBy | CheckSVar this-turn counts (spells cast, cards drawn), Threshold/Blessing, tapped/damage/counter selfs, Land.Snow and +Land DefenderCtrl shapes | ~21 | #490 | 2026-12-07 |
| done #499 | Attach | Attach with a chosen host or Aura (Choices$/ChoiceTitle$/Chooser$/Optional$ pick prompt) | ~22 | ATTACH-PARAMS | 2026-12-07 |
| done #499 | Attach | Move$ True re-attach of an existing Aura or Equipment (needs Choices$ prompt) | ~6 | ATTACH-PARAMS | 2026-12-07 |
| open | Attach | RememberAttached$ and Object$ forms other than Self/Targeted/ParentTarget | ~10 | ATTACH-PARAMS | 2026-12-07 |
| done #515 dup L294 | Tokens | A token created attached (token AttachedTo$ Targeted/Remembered/Self); blocked: needs server_card_effects.cpp CreateTokens hunks owned by #483/#488 | ~41 (8 sole) | ATTACH-PARAMS | 2026-12-07 |
| open | Triggers | Defined$ TriggeredTarget outside DamageDone (e.g. spell-target and BecomesTarget triggers); damage to a permanent names no player (card-valued DamageDone TriggeredTarget done in #498) | ? | DISCARD-TRIGGERED | 2026-12-07 |
| done #498 | Valid selectors | ControlledBy TriggeredTarget in Valid$ filters (damage-trigger target's controller) | 23 | DISCARD-TRIGGERED | 2026-12-07 |
| done #498 | Triggers | Defined$ TriggeredTargetLKICopy / TriggeredTarget as a card (Destroy etc.) | 26 | DISCARD-TRIGGERED | 2026-12-07 |
| done #664 (remainder on L422) | Clash | trigger:Clashed (Mode$ Clashed triggers after a clash) and Clash with RememberClasher or more than one WinSubAbility shape | ~4 | MINIGAMES-2 | 2026-12-07 |
| open | Damage | DamageDone.Prevent shapes needing combat relations (attackersBandedWith, Effect-hosted blockingSource/blockedBySource), enchanted source, withFirst Strike, ValidCause/IsPresent, CheckSVar count | ~14 | DAMAGE-PARAMS-2 | 2026-12-07 |
| open | Damage | param:DealDamage.DamageSource non-Self: Imprinted, ChosenCard (and other unread forms on L449) | ~13 | DAMAGE-PARAMS-2 | 2026-12-07 |
| open | TwoPiles | TwoPiles with FaceDown, Zone$ (non-library piles), DefinedCards$ Targeted, RememberChosen (the piles stay by hand) | ~20 | MINIGAMES-2 | 2026-12-07 |
| open | ReduceCost amount X | Library counts, StartingPlayer, and canProduceManaColor counts in cost amounts | ~28 | REDUCECOST-X | 2026-12-07 |
| done #670 | MayPlay statics | MayPlayLimit (once per turn) permissions; need per-turn use state | ~59 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | MayPlay statics | AffectedZone Hand, ValidSA (Blitz/Warp/Sneak/Mutate/Bestow), EffectZone Command, MayPlayDontGrantZonePermissions, MayPlayPlayer, ValidAfterStack | ~60 | MAYPLAY-STATICS-2 | 2026-12-07 |
| done #908,#917,#1173 | MayPlay statics | MayPlay price words are read but the cost itself (free cast, alt cost, any-type mana) is paid by hand | ~110 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | MayPlay statics | Effect-hosted MayPlay with IsImprinted / ChosenCard / other unread remembered selectors and MayLookAt on private tops | ~80 | MAYPLAY-STATICS-2 | 2026-12-07 |
| done dup L185 | Triggered target | TriggeredTarget on triggers other than DamageDone (BecomesTarget, ChangesZone, Attached) | ~10 | TRIGGERED-TARGET-2 | 2026-12-07 |
| open | Triggered target | ControlledBy TriggeredTarget in handlers with their own fact building (ChangeZone/GainControl pickers) (OwnedBy TriggeredTarget landed in #1825) | ~10 | TRIGGERED-TARGET-2, PR #1825 | 2026-12-19 |
| open | Attach | Choices$ with another chooser (Chooser$ TriggeredCardController): the controller of the triggering card picks | 2 | ATTACH-CHOICES | 2026-12-07 |
| open | Attach | Choices$ / Move$ whose ValidTgts or Choices use AttachedTo or Targeted-relative selectors (move an Aura, same controller as the target) | 5 | ATTACH-CHOICES | 2026-12-07 |
| open | Attach | Player hosts (Choices$ Player / Opponent, PlayerChoices$) | 4 | ATTACH-CHOICES | 2026-12-07 |
| done dup L183 | Attach | RememberAttached$ True (the attached card is not remembered for later links) | 7 | ATTACH-CHOICES | 2026-12-07 |
| done #528 | Replacements | Global 'others enter tapped' (Kismet, Authority of the Consuls, Blind Obedience, Archon of Emeria): needs a Server_Game::applyEnterReplacements hook, parked while server_game.cpp has 5 open PRs | ~13 | #500 REPLACE-MOVED | 2026-12-07 |
| open | Replacements | Conditional 'doesn't untap' (CheckSVar, attackedLastTurn, monarch) | ~9 | #500 REPLACE-MOVED | 2026-12-07 |
| open | Replacements | Moved-to-exile redirects with a SubAbility (Ravenous Slime, Kalitas, Head of the Hunt, Nemata) or an Other selector (Void Maw) | ~8 | #500 REPLACE-MOVED | 2026-12-07 |
| done #1176 | Destroy | targeted Destroy RememberDestroyed (remember the destroyed card for later links) | 11 | DESTROY-REMEMBER | 2026-12-07 |
| open | Scry | ScryNum from a trigger/target-dependent or unsupported Count expression | ? | DESTROY-REMEMBER | 2026-12-07 |
| done #567 | Continuous | Continuous.CanBlockAmount (can block an additional N creatures) stays manual; server_combat_restrictions.cpp held by #490 | ~20 | CONT-GRANTS-3 | 2026-12-07 |
| open | Damage | Defined$ Targeted on Draw, Discard, Sacrifice, Mill (the same earlier-target form, not read there); LoseLife/DealDamage Targeted that names a card for a life effect, ParentTarget, TargetedOwner/TargetedPlayer forms | ~70 | LOSELIFE-TARGETED | 2026-12-07 |
| done #736 | Venture | 704.5t dungeon completion SBA and "completed a dungeon" conditions (DungeonCompleted) automated (`#736`, `#1238`) | ~17 | PR #484 | 2026-12-18 |
| open | Venture | targeted dungeon rooms (Mad Mage, Phandelver, Undercity target lists) and Undercity/Initiative-only dungeons are resolved/entered by hand | ~45 | PR #484 | 2026-12-07 |
| open | Venture | CantVenture and Venture for other players (Defined$ other than You) stay manual | ~1 | PR #484 | 2026-12-07 |
| done n/a (0 scripts) | Counters | WithCounters decayed/exalted keyword counters on graveyard returns are refused (other keyword counters grant keywords and work on graveyard returns since #546) | ~94 | PR #455 | 2026-12-07 |
| done #524 | Aura | Aura spells with only K:Enchant: resolve onto the battlefield unattached and are attached by hand (CantAttach does not run on resolve) | ~1268 | PR #459 | 2026-12-07 |
| open | Triggers | DamageDoneOnce card-valued TriggeredTarget and ControlledBy Spawner>TriggeredTarget stay manual | ? | PR #498 | 2026-12-07 |
| done #790 | Triggers | TriggerCount$DamageAmount on DamageDoneOnce triggers (total batched damage is not recorded) | ~45 | PR #472 | 2026-12-07 |
| open | Crew | Mode$ Crewed triggers ("whenever this crews a Vehicle") do not fire (only Taps fires) and unknown-power (*) creatures cannot crew | ~7 | PR #427 | 2026-12-07 |
| open | SetPower | two SetPower/SetToughness statics setting the same side to different numbers make P/T uncertain/manual (no timestamp order) | ? | PR #450 | 2026-12-07 |
| open | Replacement | Command-zone damage replacement lines, Hellbent/Chosen/Remembered conditions, and multi-token/ReplaceToken replacement lines (e.g. Academy Manufactor; single-token AddToken like Chatterfang done in #528) stay manual | ~37 | PR #405 | 2026-12-07 |
| open | Copy spell | copies of permanent spells on the stack resolve onto the battlefield by hand, and copying a face-down spell on the stack is refused | ? | PR #236 | 2026-12-07 |
| open | Enters as a copy | SetColor, IntoPlayTapped, Duration, SubAbility, RememberCloneOrigin, computed SetPower (X), Defined/CloneTarget stay manual, and added keywords are not seen by targeting/SBA | ~19 | PR #416 | 2026-12-07 |
| open | Attach | DB$ Attach with multiple/computed TargetMax$ (e.g. Armory Automaton) and Object$ + Defined$ together on Choices$ stay manual | ~2 | PR #493 / #499 | 2026-12-07 |
| done #1437/#1636 | Planeswalker | combat damage to planeswalkers and 0-loyalty graveyard SBA stay manual (DealDamage/DamageAll removes loyalty/defense only with 1 counter kind) | ? | PR #15, #45, #204 | 2026-12-07 |
| open | Modal spells | SpellCast triggers fire before cast-time Charm mode prompt completes, and modes-at-cast only probes single-SP Charm spells | ? | PR #383 | 2026-12-07 |
| open | ChangeZone | WithCounters on Defined$ returns (outside Remembered/ExiledWith/Hand), comma type lists (Perennation), and X amounts stay manual | ~5 | PR #455 | 2026-12-07 |
| done #1295 | Combat | combat damage with Toxic or a commander with Infect is refused (deal by hand) | ~48 | PR #45 | 2026-12-07 |
| done #1636 | Combat | combat damage to Battles (defense counter loss) stays manual (adjust by hand) | ~37 | PR #45, #97 | 2026-12-07 |
| open | Fight / Damage | Fight, DealDamage, DamageAll, and RepeatCards (DamageSource$) refuse when a fighter or source has printed Lifelink, Infect, Wither, or Deathtouch | ~25+ | PR #15, #95, #219, #332, #346 | 2026-12-07 |
| open | Fight | Fight damage does not fire Mode$ DamageDone / DamageDoneOnce triggers, and FightHandler refuses when either fighter has a damage prevention shield | ? | PR #107, #124 | 2026-12-07 |
| open | Damage | DamageSource$ TriggeredCard refuses if the entering permanent left the battlefield, Targeted/ParentTarget refuse if earlier link had >1 target, and RepeatCards Remembered skips ValidSource$ prevention | ? | PR #219, #332, #346 | 2026-12-07 |
| open | Replacements | GraveyardRedirect (Rest in Peace, Leyline of the Void) is bypassed by manual moves | ? | PR #98 | 2026-12-07 |
| done #548 | ETB triggers | non-token cards put onto the battlefield by an effect (ChangeZone, ChangeZoneAll, Dig, DigUntil, library search) offer no ChangesZone ETB triggers (exilelinks::returnOrphaned excepted) | ? | PR #9, #110, #224 | 2026-12-07 |
| done #548 | Token ETB | tokens created by an effect (Token, Investigate, CopyPermanent) do not run applyEnterReplacements (no etbCounter or enters-tapped replacements beyond TokenTapped$) | ? | PR #224 | 2026-12-07 |
| open | Triggers | GainLife / lifelink, Tap / TapAll, and SacrificeAll effects do not fire LifeGained, Taps, or Sacrificed triggers | ? | PR #104, #194 | 2026-12-07 |
| open | SpellCast triggers | SpellCast triggers do not fire for spell copies or face-down casts | ? | PR #93 | 2026-12-07 |
| open | ChangeZone | putting face-down/copy/unscripted cards onto the battlefield via effects refuses (Planeswalkers/Battles enter with CARD_PARTIALLY_RESOLVED notice since #1228) | ? | PR #94, #100, #109, #204 | 2026-12-07 |
| done #1832 | ChangeZone | Origin$ Stack moves graveyard casts (Flashback exiles, Escape moves as scripted), commanders (command zone offered, Destination$ Command) and face-down spells (stay hidden), and CounterSpell undo redraws the targeting arrows | ? | PR #299 | 2026-12-19 |
| done #900 | GainControl | GainControl refuses stealing an attached permanent (e.g. an attached Equipment or Aura) | ~73 | PR #102 | 2026-12-07 |
| done #526 | ValidSelector | .blocking in ValidTgts$/ValidCards$ evaluates to Unknown outside combat-trigger events and refuses at resolve | ~185 | PR #37 | 2026-12-07 |
| open | SBA | Legend rule, unattached Auras, and finished Sagas emit advisory notices only (never auto-moved) | ? | PR #58, #83, #103, #198 | 2026-12-07 |
| done #1695 | Saga DFC | double-faced Saga final-chapter exile-and-return transformed automated in `#1695`; stolen/copy/face-down or counters/host edge cases stay tracked in Q6b | ~42 | PR #117, #140, #1695 | 2026-12-18 |
| done #952,#981,#1003,#1013,#1023 | Mana abilities | AB$ Mana abilities with RestrictValid$ (mana.restricted) add unrestricted pool mana with an advisory flag only | ~177 | PR #39, #141, #152 | 2026-12-07 |
| open | Mana | TapForMana refuses whenever a Blood Moon-style land-type-overwriting or ManaConvert static is on the battlefield (tap lands by hand) | ? | PR #39 | 2026-12-07 |
| done 532 | PayCost | Command_PayCost returns Unsupported for Phyrexian, snow, and twobrid mana shards (and ReduceCost leaves non-generic/colored shards unchanged) | ~60 | PR #36, #61, #79 | 2026-12-07 |
| open | Granted keywords | Mode$ Continuous \| AddKeyword$ (and Effect \| AddKeyword$) grants of Riot, Dethrone, Evolve, Training, Mentor, Battle cry, Cascade, Exalted, Prowess, Melee, Hexproof, Shroud, Ward:N, Flash, and Convoke are display-only (Persist/Undying/Myriad landed in #1642; Goad in #1664) | ~17+ | PR #142, #339 | 2026-12-07 |
| done 532 | Granted abilities | Command_PayCost auto-payer skips mana abilities granted by AddAbility$ statics (tap via Command_TapForMana or by hand) | ~96 | PR #301 | 2026-12-07 |
| open | ChangeTargets | DefinedMagnet$, ChangeSingleTarget$, RandomTarget$, Chooser$ and UnlessCost$ variants; TargetType$ filters beyond Spell/Activated/Triggered/SpellAbility (IsTargeting, numTargets other than EQ1); a face-down spell whose arrow points into a hidden zone; a multi-target spell whose slots have different ValidTgts keeps the arrow of a slot outside the first link legal set (several arrows, face-down spells and ability tokens landed in #1826) | ~15 | PR #253, #1826 | 2026-12-19 |
| open | Amass | Amass refuses at resolve when a token doubler/tripler creates >1 Army, an Army token was planned earlier in the resolve, or a type-changing static is out | ? | PR #252, #313 | 2026-12-07 |
| done PR #566 | Discard | Mode$ RevealYouChoose shows the target's hand only to the caster privately without revealing or logging it to the table | ~82 | PR #267 | 2026-12-07 |
| open | Designations | BecomeMonarch and TakeInitiative refuse when commander_rules is off | ~83 | PR #22 | 2026-12-07 |
| done #1239/#1672 | ChooseType / ChooseColor | SP$ ChooseType and SP$ ChooseColor on instants and sorceries refuse at resolve (require permanent source) | ~47 | PR #113 | 2026-12-07 |
| open | LibraryLook | Scry, Surveil, and Dig after Draw or Mill in the same chain skip at execute time when library order changed | ? | PR #91 | 2026-12-07 |
| open | SetState | SetState (Transform / Flip) refuses token copies and face-down permanents at resolve | ? | PR #92 | 2026-12-07 |
| done 532 | Escape | Escape casts via Command_PayCost charge only the mana cost; exiling the other graveyard cards stays manual | ~32 | PR #131 | 2026-12-07 |
| done #1824 | Unearth | Unearth activation is one undo unit: undo returns the card to the graveyard, refunds mana and life, removes Haste and the end-step exile duty (refused once it left the battlefield or the turn changed) | ? | PR #131 | 2026-12-19 |
| open | Unearth | undoing an unearth refunds only mana, life and taps: a cost that moves cards (sacrifice or exile alternative payment) is not reconstructed | ? | PR #1824 | 2026-12-19 |
| open | Adventure | casting the permanent half of an Adventure card from exile (On an adventure) stays manual | ? | PR #209 | 2026-12-07 |
| open | Fuse | split cards with K:Fuse resolve only one chosen face (active_face); fusing both halves is manual | ? | PR #209 | 2026-12-07 |
| open | Unless costs | mana UnlessCost$ prompts needing a colour choice or with a short pool deduct nothing and leave payment by hand | ? | PR #134 | 2026-12-07 |
| open | CopyPermanent / Clone | CopyPermanent, Clone, and ETB-copy (offerEnterCopies) refuse to copy tokens, copies, face-down permanents, or alternate-face permanents | ? | PR #122, #135 | 2026-12-07 |
| open | ETB prompts | a second ETB-copy, ETB-choose, ETB-devour, shockland, or reveal-land entering in one command (or while a prompt is open) refuses and stays manual | ? | PR #135, #145, #162, #229 | 2026-12-07 |
| open | Valid targets query | QueryValidTargets refuses multi-link targeted spells even when resolving them is automated | ? | PR #158 | 2026-12-07 |
| open | Alternative cost | S:Mode$ AlternativeCost cannot be paid for casts from a graveyard | ? | PR #220 | 2026-12-07 |
| open | Type-changing statics | card-type-granting continuous statics (AddType$ Creature / Land ...) force board-wide type tests (SBA, mana, triggers, search) to return Unknown and are not sent to clients | ? | PR #173 | 2026-12-07 |
| open | Counters | counters planned by CounterDefinedHandler (Adapt, Monstrosity, Choices$, comma lists) are unseen by same-resolve Count$CardCounters, and CounterPick ignores unnamed plain counters | ? | PR #121, #231 | 2026-12-07 |
| open | Undo | Command_UndoResolve refuses a resolve with a shuffle step that has no recorded order, and TurnHistory undo only works on the same turn (library search and DB$ Shuffle undo restore the order since #1830) | ? | PR #125, #182, #207, #1830 | 2026-12-19 |
| open | Undo | the manual Shuffle command outside a resolve (cmdShuffle) stays un-undoable; only shuffles recorded as resolve steps keep their order | ? | PR #1830 | 2026-12-19 |
| open | Auto-pass steps | a draw step held back by a trigger never auto-advances to Main 1 after resolving; defender leaving mid-combat, no-attacker combat, and effect draws stay manual | ? | PR #213, #226 | 2026-12-07 |
| open | Manual-move triggers | hand-to-graveyard drags, hand-size cleanup, manual tap changes, and turning permanents face down fire no Discarded, Sacrificed, TapsForMana, or flip triggers | ? | PR #127, #194 | 2026-12-07 |
| open | Scale / History caps | DigUntil (60 cards), Token/CopyPermanent (100 tokens), AnimateAll/TapAll/UntapAll (200 permanents), and TurnHistory (200 entries) refuse or turn Unknown above their per-resolve/turn cap | ? | PR #73, #128, #133, #137, #160 | 2026-12-07 |
| open | Continuous | Continuous.AddTrigger grants: every remaining face fails on its own inner trigger/effect reason (Attacks.CheckSVar, Taps.PlayerTurn, ...) | ~27 | CONT-GRANTS-3 | 2026-12-07 |
| open | Continuous | Continuous.AddStaticAbility grants: no server reader runs a granted static (cost, P/T, untap, equipment) | ~13 | CONT-GRANTS-3 | 2026-12-07 |
| done #1301/#1545/#1669 | Continuous | RemoveAllAbilities (static and Animate): no 'loses all abilities' concept in the server | ~20 | CONT-GRANTS-3 | 2026-12-07 |
| done #517 | GainControl | GainControl durations (until untaps, until host leaves/loses control): control stays until changed by hand | ~32 | PUMP-TAIL | 2026-12-07 |
| open | Pump | AtEOT Library/ExileCombat; Animate RemoveKeywords for non-combat keywords (Hexproof, Indestructible, Enchant) | ~15 | PUMP-TAIL | 2026-12-07 |
| open | Saddle | Count$Valid/Branch on Card.Self+IsSaddled, SaddledThisTurn, Saddled/BecomesSaddled triggers, Creature.IsSaddled+YouCtrl | ? | TRIGGER-VALID-SADDLE | 2026-12-07 |
| open | Triggers | wasCastByYou in comma-alternative selectors and the Card.wasCastByYou+Self word order | ? | TRIGGER-VALID-SADDLE | 2026-12-07 |
| done #933 | Saddle | Saddle TapPowerValue static (saddles as though power were 2 greater) | ? | TRIGGER-VALID-SADDLE | 2026-12-07 |
| open | EachDamage | ToEachOther with player recipients, EachToItself with Defined$, DividedAsYouChoose, ControlledBy-restricted forms, target lists mixing players and permanents, a planeswalker or battle without exactly one kind of counter, and damagers with Lifelink/Infect/Wither/Deathtouch (planeswalker and battle recipients landed in #1829) | ~15 | API-SMALL-2, PR #1829 | 2026-12-19 |
| open | RemoveFromCombat | creatures with other blockers (Disharmony, Bill Ferny, Goblin Cadets) | ~6 | API-SMALL-2 | 2026-12-07 |
| open | Learn | a card drawn earlier in the same resolve is not offered for the rummage discard (hand read at plan time) | ? | API-SMALL-2 | 2026-12-07 |
| done #519 | Valid selectors | ThisTurnEntered (needs a per-card entered-this-turn record) | ~21 | VALID-TAIL | 2026-12-07 |
| done #522 | Valid selectors | types:ChosenType (Animate Types$ ChosenType type grant) | ~14 | VALID-TAIL | 2026-12-07 |
| open | Valid selectors | cmcLEX/cmcEQX on ChangeZone targets, Discard/Sacrifice picks, CopySpellAbility, Clone, and X from trigger values | ~14 | VALID-TAIL | 2026-12-07 |
| done #516/#531 | ChangeZone | DefinedPlayer$ (each player / opponent / triggered player moves their own cards) | ~30 sole | CHANGEZONE-V4 | 2026-12-07 |
| done #531 | ChangeZone | TargetsWithDefinedController$ (targets restricted to a triggered player's graveyard) | ~24 sole | CHANGEZONE-V4 | 2026-12-07 |
| open | ChangeZone | Shuffle$ True with no target or Defined (Cerulean Sphinx), from a hand, or Credit Voucher/See Beyond shapes; WithCountersType shapes, ConditionCheckSVar, Mandatory leftovers | ~3 sole + coupled | CHANGEZONE-V4 | 2026-12-07 |
| open | Charm | ChoiceRestriction when every mode is already barred (refuses: no legal choice of modes) and the cast-time modes path ignores ChoiceRestriction | ? | CHARM-CHOICE-TAIL | 2026-12-07 |
| open | Mana | Produced$ Chosen on DB$ Mana riders/triggers and bonus-path chosen mana (grant:Mana.chosen); chosen colour not set means tap by hand | ? | CHARM-CHOICE-TAIL | 2026-12-07 |
| open | Trigger gates | ActivationLimit on Effect-created triggers (fromEffect) is not counted; cardless leaver watchers count per command only | ? | TRIGGER-GATES-3 | 2026-12-07 |
| open | Trigger gates | OptionalDecider for another player's creature or other decider values (True, TriggeredPlayer) | ~6 | TRIGGER-GATES-3 | 2026-12-07 |
| open | Trigger gates | ChangesZone CheckSVar cast-history gates | ~15 | TRIGGER-GATES-3 | 2026-12-07 |
| open | Trigger gates | Attacks IsPresent with YourTeamCtrl selector (VALID-TAIL) | ~9 | TRIGGER-GATES-3 | 2026-12-07 |
| open | Trigger gates | Exile TriggerZones for SpellCast and Attacks watchers | ? | TRIGGER-GATES-3 | 2026-12-07 |
| open | Token AttachedTo | AttachedTo hosts that are Remembered, a Valid group or a Combined set; tapped, attacking, remembered or end-step attached tokens | ~15 | TOKEN-ATTACHED | 2026-12-07 |
| done #530 | Token AttachedTo | A second Role from the same player on one host: the token is left unattached for the player to settle by hand | ? | TOKEN-ATTACHED | 2026-12-07 |
| open | Token AttachedTo | CopyPermanent with AttachedTo (copy enters attached), doubled Roles, several token owners | ~6 | TOKEN-ATTACHED | 2026-12-07 |
| done #531/#578 | ChangeZone DefinedPlayer | DefinedPlayer$ as TriggeredPlayer/TriggeredCardController (needs trigger scope in the support check) and ParentTarget | ~7 | CHANGEZONE-V5 | 2026-12-07 |
| open | ChangeZone DefinedPlayer | Imprint for non-caster DefinedPlayer$, and RememberChanged for non-caster DefinedPlayer$ outside Hand->Battlefield | ? | CHANGEZONE-V5 | 2026-12-07 |
| open | GainControl | LoseControl$ UntilTheEndOfYourNextTurn / EndOfCombat / UntilSourceUnattached and static StaticCommandCheck durations | ~8 | GAINCONTROL-DURATION | 2026-12-07 |
| open | GainControl | NewController$ naming Triggered* players, TargetedController, Player.withMostLife, NextPlayerToYourRight (only You, ParentTarget, TargetedPlayer, ChosenPlayer are read) | ~20 | GAINCONTROL-DURATION | 2026-12-07 |
| open | GainControl | An until-source steal of a permanent already under a timed steal, or a timed steal of one already stolen until its source leaves | ? | GAINCONTROL-DURATION | 2026-12-07 |
| open | GainControl | GainControl from a spell whose duration is tied to another permanent (no source permanent to follow) | ? | GAINCONTROL-DURATION | 2026-12-07 |
| open | Valid selectors | Card.ThisTurnEnteredYourHand (entered the zone this turn, in its owner's hand) trigger-valid form stays manual | 1 | THIS-TURN-ENTERED | 2026-12-07 |
| open | Valid selectors | OwnedBy player forms the facts do not carry stay unsupported: Player.Active, Triggered* controller forms, EnchantedBy/EnchantedController, Remembered*, TargetedOwner/TargetedController, withMoreLandsThanYou combinations | ? | PR #1825 | 2026-12-19 |
| open | Valid selectors | OwnedBy on a battlefield permanent after a by-hand control change with no owner annotation stays Unknown and refuses | ? | PR #1825 | 2026-12-19 |
| done #567 | Combat | Continuous.CanBlockAmount (block an additional creature) not enforced | ~20 | COMBAT-STATICS | 2026-12-07 |
| done #612 | Combat | CombatDamageToughness (assign damage by toughness) not applied in damage plan | ~16 | COMBAT-STATICS | 2026-12-07 |
| done #1501 | Combat | AssignCombatDamageAsUnblocked optional choice in damage step automated | ~13 | COMBAT-STATICS | 2026-12-18 |
| open | Combat | IgnoreLandWalk, CantAttack/CantBlockBy residual shapes, CantAttack+CantBlock residual | ~45 | COMBAT-STATICS | 2026-12-07 |
| open | Combat | HIDDEN must-be-blocked / all creatures able to block lure keywords from Pump | ~21 | COMBAT-STATICS | 2026-12-07 |
| done #1230 | Combat | Fear/Intimidate/Skulk/Shadow/Horsemanship block enforcement automated (`#1230`) | ? | COMBAT-STATICS | 2026-12-18 |
| done #562 | Earthbend | animate land + counters + return-tapped delayed trigger (api:Earthbend) | 24 | API-SMALL-3 | 2026-12-07 |
| done #669 | AddPhase | extra combat/main phases (api:AddPhase) need turn-structure hooks | 13 | API-SMALL-3 | 2026-12-07 |
| done dup L134 | SkipPhase | skip a step or phase (api:SkipPhase) needs turn-structure hooks | 11 | API-SMALL-3 | 2026-12-07 |
| done #536 | Detain | until-your-next-turn can't attack/block/activate restriction (api:Detain); touches combat restrictions COMBAT-STATICS owns | 11 | API-SMALL-3 | 2026-12-07 |
| open | ProtectionAll | ValidPlayers$ player protection and Gains$ TargetedCardColor; ChosenColor needs a ChooseColor on a spell | ~5 | API-SMALL-3 | 2026-12-07 |
| done dup L339 | Connive | ConniveNum$ X (connive N) | ~3 | API-SMALL-3 | 2026-12-07 |
| open | Rooms | Paying a locked door's mana cost to unlock it from the battlefield (sorcery-speed special action); only casting a half or switching the shown half unlocks a door | ? | TRIGGER-MODES-4 | 2026-12-07 |
| open | Combat triggers | AttackersDeclaredOneTarget cards whose body needs an enchanted-player or attacked-target Defined/Valid shape the effect parsers do not read yet (e.g. Aura attached to a player) | ~20 | TRIGGER-MODES-4 | 2026-12-07 |
| done #539/#565 | Amount expressions | Count$Devotion/DevotionDual/Chroma (needs mana-cost text in CardFacts, filled by server_rules_support) | ~17 | EXPR-AMOUNTS-4 | 2026-12-07 |
| done #539 | Amount expressions | $DifferentCardNames distinct names count (needs card name in CardFacts) | ~9 | EXPR-AMOUNTS-4 | 2026-12-07 |
| open | Amount expressions | TargetedPlayer$DamageThisTurn and remaining PlayerCountPropertyYou$ counts (TargetedPlayer$CardsDiscardedThisTurn landed in #1842) | ~40 | EXPR-AMOUNTS-4, PR #1842 | 2026-12-19 |
| open | Amount expressions | TriggerCount$TriggerRemembered/TriggeredTarget/ReplaceCount/ChosenNumber/Intensity/Imprinted (and TriggerCount$Amount on DiscardedAll/MilledAll/CounterRemovedOnce/CounterAddedAll) | ~120 | EXPR-AMOUNTS-4 | 2026-12-07 |
| open | Amount expressions | Count$ValidStack selectors needing per-spell cast history (wasCastFromYourHand) answer Unknown and stay manual | ? | PR #1827 | 2026-12-19 |
| open | Amount expressions | amounts reading cost-payment LKI (SVar$CostCountersRemoved) or hidden/previous-turn state keep their expr: reasons | ? | PR #1827 | 2026-12-19 |
| open | Amount expressions | ChangeZone ChangeNum$ reading its own link target (other than the TargetedPlayer$CardsIn... chain form) | ? | PR #1827 | 2026-12-19 |
| open | Amount expressions | AffectedX SVars naming TypesSharedWith, TotalValue, ChosenCard$TotalValue, Emerged or $AllTypes stay manual | ? | PR #1842 | 2026-12-19 |
| open | Amount expressions | ExiledWith$ properties outside the shared list reader (SharesCardTypes, Colors) and a source with no recorded exile stay manual | ? | PR #1842 | 2026-12-19 |
| open | Amount expressions | Count$ManaPool reads the six pool counters; restricted-mana lots are not modelled | ? | PR #1842 | 2026-12-19 |
| open | Amount expressions | Teamwork casting is not implemented: a server-cast spell is never teamwork, a manual cast stays unknown | ? | PR #1842 | 2026-12-19 |
| done dup L272 | Animate | Animate RemoveAllAbilities (Humble, Dance of the Skywise, ...): the server has no ability-stripping layer | ~16 | CONT-GRANTS-4 | 2026-12-07 |
| done #533 dup L341/L345 | Animate | Animate Abilities$/staticAbilities$/Replacements$ grants (Banishing Knack, Dragonrage, ...): no timed per-object grant of activated abilities | ~28 | CONT-GRANTS-4 | 2026-12-07 |
| open | Continuous | Static AddStaticAbility and AddAllCreatureTypes on statics (AddType/RemoveLandTypes landed in #862/#1643; AddTrigger in #1359/#1664) | ~80 | CONT-GRANTS-4 | 2026-12-07 |
| open | Replacements | Untap lines with CheckSVar/attackedLastTurn conditions (Goblin Rock Sled, Tsabo's Web) | ~10 | REPLACE-MOVED-2 | 2026-12-07 |
| done f2-7 | Replacements | DamageDone prevent-then-remove-counter / counters-instead lines (Phantom creatures, Phytohydra, Lichenthrope) and prevent-all-but-N / half | ~30 | REPLACE-MOVED-2 | 2026-12-07 |
| open | Replacements | Enters-tapped lines with ValidCause/Origin (Fetching Garden, Uphill Battle), EnchantedPlayerCtrl (Radiant Restraints) and enters-tapped-with-stun-counters (Baloth Prime, Sleep-Cursed Faerie) | ~5 | REPLACE-MOVED-2 | 2026-12-07 |
| open | Pump amounts | Pump NumAtt/NumDef counted from a count term (blockingTriggeredAttacker, Bargained, IfCastInOwnMainPhase, etc.): needs count_expr.cpp terms | ~37 exact-2 | W10-COUPLED-PUMP-AND-SUPPORT | 2026-12-07 |
| open | PutCounter Support | Support$ X (non-numeric count: Blitzball Stadium, The Crowd Goes Wild) needs a variable TargetMax | 2 | W10-COUPLED-PUMP-AND-SUPPORT | 2026-12-07 |
| open | Branch | BranchConditionSVar count terms not in count_expr: AltCost, StartingPlayer, CastTotalManaSpent Treasure, DungeonsCompleted, ManaColorsPaid, remaining PlayerCountPropertyYou, ValidCommand, Foretold, Intensity, Targeted CardCounters | ~30 | BRANCH-SUBABILITY | 2026-12-07 |
| done #mana-subability | Mana ability SubAbility | AB$ Mana with a SubAbility$ rider other than self-damage/simple riders: Effect (doesn't-untap, 15 faces), DelayedTrigger (4), EndOfTurn (2), ChooseColor, LoseLife, Pump, GainControl, RemoveFromMatch | ~26 | BRANCH-SUBABILITY | 2026-12-07 |
| done #1595/#1652 | Branch | Branch sides after an earlier effect link (branch:after-*) and Branch.ValidTgts (own target) stay manual | ~25 | BRANCH-SUBABILITY | 2026-12-07 |
| done #745 | Aura | Aura resolved with no arrow drawn is attached by hand; multi/unreadable Enchant restrictions stay manual | ? | W10-AURA-ATTACH | 2026-12-07 |
| done #648/#704 | Mana | PersistentMana and RestrictValid on Mana (Klauth, Radha, Tanuki, Tundra Fumarole) | ~6 | W10-STAPLES-MANA-AMOUNT | 2026-12-07 |
| open | Mana | Count$Devotion.Chosen mana amount (Nykthos, Nyx Lotus; needs CardFacts mana cost) | 2 | W10-STAPLES-MANA-AMOUNT | 2026-12-07 |
| open | Mana | Mana amounts from CastTotalManaSpent <Type> and RememberCounteredCMC delayed mana (Mana Drain family) | ~8 | W10-STAPLES-MANA-AMOUNT | 2026-12-07 |
| open | Mana | Mana amounts needing sharesCreatureTypeWith TriggeredCard selectors (Mana Echoes) | 2 | W10-STAPLES-MANA-AMOUNT | 2026-12-07 |
| done #669 dup L134 | Turn structure | AddPhase (extra combat/main phases) and SkipPhase stay manual: need a turn-phase script queue in Server_Game | ~24 | API-SMALL-4 | 2026-12-07 |
| open | Connive | Connive N (ConniveNum$ X) stays manual: multi-step draw/discard prompts | ~3 | API-SMALL-4 | 2026-12-07 |
| done #562 | Earthbend | Earthbend keyword stays manual: needs animate land plus return-on-death delayed trigger from the keyword | ~24 | API-SMALL-4 | 2026-12-07 |
| open | Animate grants | Animate staticAbilities$ / Replacements$ grants | ~16 | CONT-GRANTS-5 | 2026-12-07 |
| done dup L272 | Animate grants | Animate RemoveAllAbilities$ (needs a lose-abilities layer) | ~16 | CONT-GRANTS-5 | 2026-12-07 |
| done dup L322 | Continuous static grants | AddType/RemoveLandTypes/AddAllCreatureTypes statics (TypeGrant lives in mana_ability.cpp, owned by W10-STAPLES-MANA-AMOUNT) and AddStaticAbility | ~45 | CONT-GRANTS-5 | 2026-12-07 |
| done dup L428 | Continuous static grants | AddTrigger grants whose own trigger line is manual (no change to the grant path) | ~25 | CONT-GRANTS-5 | 2026-12-07 |
| open | Animate grants | Animate Abilities$ with mana abilities, activation limits or zones, or an unpayable cost | ? | CONT-GRANTS-5 | 2026-12-07 |
| open | Token | RememberTokens chains that AtEOT on the remembered tokens (Elemental Appeal) | 1 | TOKEN-TAIL | 2026-12-07 |
| done dup L296 | Token | CopyPermanent with AttachedTo (Arna Kennerud Skycaptain, Domesticated Mammoth, Peacekeeper Avatar) | ~3 | TOKEN-TAIL | 2026-12-07 |
| open | Webatrice badges | Ring-bearer permanent not badged (ringBearer not in ServerInfo_Card; needs proto field) | ? | webatrice #245 | 2026-12-07 |
| done #1611 | Triggers | trigger:AbilityCast mode (ability activation triggers) | 28 | TRIGGER-MODES-5 | 2026-12-07 |
| done #706 | Triggers | trigger:Exploited mode | 23 | TRIGGER-MODES-5 | 2026-12-07 |
| done #843/#1588 | Triggers | trigger:RolledDie mode | 11 | TRIGGER-MODES-5 | 2026-12-07 |
| done #877 | Triggers | trigger:DiscardedAll mode | 11 | TRIGGER-MODES-5 | 2026-12-07 |
| done #572 | Triggers | ValidCard Creature.DamagedBy trigger-valid | 14 | TRIGGER-MODES-5 | 2026-12-07 |
| done dup L383 | Triggers | trigger:Always state triggers | 41 | TRIGGER-MODES-5 | 2026-12-07 |
| open | Triggers | CounterAdded ValidSource$, CounterType lists/Any | ? | TRIGGER-MODES-5 | 2026-12-07 |
| done #1665 | Selectors | inZoneBattlefield selector property | ? | TRIGGER-MODES-5 | 2026-12-07 |
| open | ChangeZone | ChangeZone TargetsWithDefinedController ParentTarget (Krosan Reclamation) | 5 | CHANGEZONE-V6 | 2026-12-07 |
| done #596 | ChangeZone | ChangeZone Phase-trigger TriggeredPlayer DefinedPlayer (Braids) | ? | CHANGEZONE-V6 | 2026-12-07 |
| open | ChangeZone | ChangeZone WithCounters | ? | CHANGEZONE-V6 | 2026-12-07 |
| open | ChangeZone | ChangeZone AttachedTo | ? | CHANGEZONE-V6 | 2026-12-07 |
| open | ChangeZone | ChangeZone GainControl (waits for #517) | ? | CHANGEZONE-V6 | 2026-12-07 |
| open | PayCost | ReduceCost leaves non-generic/colored shards unchanged | ? | W10-MANA-PAYCOST-BUNDLE | 2026-12-07 |
| open | PayCost | snow sources not tracked: snow shard paid with any mana; Phyrexian life not checked against life total | ~20 | W10-MANA-PAYCOST-BUNDLE | 2026-12-07 |
| open | Granted abilities | web client lacks ability_key support for granted mana sources; land-targeted AddAbility not vetoed | ? | W10-MANA-PAYCOST-BUNDLE | 2026-12-07 |
| done #1624 | Connive | discard choice is made before the draw ("The card you draw" is blind); should use the PROMPT-AFTER revealsDraw path that Draw->Discard uses, which handlers can't reach yet | ~34 | #523 | 2026-12-07 |
| open | Triggers | Transformed on transforming tokens and copies of DFCs (noteTransformed skips them) | ? | #534 | 2026-12-07 |
| open | Triggers | CounterAdded PlayerTurn$, counters on players, >50 counters in one change | ? | #534 | 2026-12-07 |
| open | Copy | CopyPermanent TriggeredCardLKICopy when the card last seen was a token, copy, face down or other face | ? | w10-copy-lki-triggered | 2026-12-07 |
| open | ChangeZone | OriginAlternative$ with AttachedTo/DifferentNames/DestinationAlternative/targets | ? | w10-changezone-origin-alt | 2026-12-07 |
| done #902 | Statics | Metallic Mimic-style ETBReplacement:Other (other creatures of the chosen type enter with a counter) | ? | w10-chosentype-cantchangelife | 2026-12-07 |
| open | Statics | CantGainLife with ValidPlayer Player.IsRemembered / EnchantedBy | 3 | w10-chosentype-cantchangelife | 2026-12-07 |
| open | Count expressions | Pump amounts from blockingTriggeredAttacker, TriggeredBlocker power, ChosenNumber (TopOfLibraryCMC and CardsDiscardedThisTurn landed in #1842) | ? | w10-pump-count-terms, PR #1842 | 2026-12-19 |
| done #552 | Copy | NonLegendary token copies still read as Legendary to selectors/factsOf (legend rule is handled); needs server_rules_support after #551 | ? | w10-copy-exceptions-common | 2026-12-07 |
| done #583 dup L377 | ChangeZone | ExiledWith record is only made by ChangeZone moves from the source's triggers/abilities; cost exiles (BeholdExile), ChangeZoneAll and spell exiles are not recorded, and the return is refused | ? | w10-changezone-exiledwith | 2026-12-07 |
| done #559 dup L378 | Mill | redirect to hand/library, or RememberMilled while redirected | ? | w10-mill-redirect-undo | 2026-12-08 |
| open | Costs | BeholdExile: exiled card is not recorded as ExiledWith, so the leaves-the-battlefield return is by hand | 5 | w10-beholdexile-cost | 2026-12-08 |
| open | Mill | library-top redirect; RememberMilled + exile redirect before a graveyard fetch; Shuffle/Reveal redirect bodies | ? | w10-mill-redirect-remember | 2026-12-08 |
| open | Damage amounts | DividedAsYouChoose$ X and other trigger-object DealDamage amounts stay manual | ? | w11-expr-deal-damage | 2026-12-08 |
| done #815/#1219 | PeekAndReveal | RevealValid$ Card.sharesCreatureTypeWith (Kinship), ImprintRevealed$ | 12 | w11-reveal-dig | 2026-12-08 |
| open | DigMultiple | api:DigMultiple needs a rules check and resolve arm | 12 | w11-reveal-dig | 2026-12-08 |
| done #1084 | Effects | api:Empower (Jace planeswalker token with loyalty abilities) | 10 | w11-api-permcreature | 2026-12-08 |
| open | Triggers | Phase IsPresent gates over library/command zones, hand selectors narrower than Card/Card.YouOwn/Card.YouCtrl, ControlledBy TriggeredPlayer, Solved-case selectors (hand/exile/graveyard presence and You.descended gates landed in #1833; trigger:Always landed in #762) | ~76 | w11-phase-ispresent, PR #1833 | 2026-12-19 |
| open | Discard | Optional$ True on a controller-chosen discard | ~5 | PR #566 | 2026-12-08 |
| open | Combat | CanBlockAmount$ X, command-zone grants and Pump CanBlockAmount/CanBlockAny are not applied | ? | w11-canblockamount | 2026-12-08 |
| open | Untap | UntapType with UntapExactly, computed Amount (X), or Defined TriggeredPlayer picks | ? | w11-untap-params | 2026-12-08 |
| done dup L388 | ChooseCard | choose from hand: follow-ups unsupported (perpetual Pump/Animate on hand cards, ChangeZone Origin Hand Defined ChosenCard); parser/prompt side parked on local branch of w11-choosecard-hand | ? | w11-choosecard-hand | 2026-12-08 |
| open | ChooseCard | choose a card from your hand: follow-ups (Pump PumpZone/Duration, Defined$ ChosenCard from Hand, Perpetual) unsupported, so reading ChoiceZone$ Hand alone adds 0 faces/abilities | ~11 | w11-choosecard-hand | 2026-12-08 |
| open | SetState | count gate after non-token effects (needs execute-time re-read) | ? | w12-branch-removeall | 2026-12-08 |
| open | Combat | Effect statics: AssignNoCombatDamage, Creature.RememberedPlayerCtrl, MustAttack a remembered/chosen player | ~50 | w11-static-combat | 2026-12-08 |
| open | Triggers | trigger:Mutates: server has no mutate (merged permanents), so no event to fire it | 32 | w12-trigger-mutate | 2026-12-08 |
| open | Triggers | ChangesZone Static$ True with a non-Cleanup chain (as-enters choices, remember/forget bookkeeping) stays manual | ? | w12-trigger-mutate | 2026-12-08 |
| open | Turn structure | SkipPhase, prompts after a sacrifice (waiting on open PRs) | ? | w14-skipphase-goad-charm | 2026-12-08 |
| open | Statics | MayPlayLimit > 1, static OptionalCost, extra Panharmonicon modes/conditions | ~130 | w14-optcost-panharmonicon | 2026-12-08 |
| done #1631 | Triggers | ImmediateTrigger chains that read RememberObjects$ (needs script_support + carried-object record) | ~50 | w13-remembered-ateot | 2026-12-08 |
| open | Play/ChooseCard | Effect RememberObjects ChosenCard; another player choosing (an empty remembered list is a no-op since #1828) | ? | w14-play-exile, PR #1828 | 2026-12-19 |
| open | ChangeZone | Chooser$ Opponent/ChosenPlayer, DefinedPlayer$ Remembered, searching a target player's library, Hand,Graveyard origins | ? | w13-chooser | 2026-12-08 |
| done #612 | Combat | CombatDamageToughness static not enforced (needs server_combat damage amount, held by #567) | ~20 | w12-combat-reducecost | 2026-12-08 |
| open | Replacement | Effect prevention lines reading chosen/EffectSource; computed or half DamageDone amounts | ? | w13-prevent-repl | 2026-12-08 |
| open | ChangeZoneAll | library destination without Shuffle$ (LibraryPosition$ order), or Shuffle$ followed by a library-reading link; defined:ChangeZone.Parent | ? | w11-changezoneall-shuffle | 2026-12-08 |
| done #787 | PutCounter | PowerUp$ once-per-object activation limit (and PowerUp cost reduction) | ~30 | w12-putcounter-params | 2026-12-08 |
| open | Draw | RememberDrawn chains whose later links read the drawn cards' zone or pick among them (discard, reveal, Defined Remembered), or that follow another effect | ~28 | w14-draw-params | 2026-12-08 |
| open | Cost statics | ReduceCost Amount$ X: remaining counts need count_expr/valid_selector nodes plus pricing-board data (starting player, attack/damage history, chosen number, speed, attackingYou) | ~35 | w12-reducecost-x | 2026-12-08 |
| open | Combat | CantAttack(,CantBlock): attackedLastTurn, ExtraTurn, attackedBySourceThisTurn, max speed/blessing/damage-to-opps/lowest-hand SVars, soulbond, chosen direction, castSpellThisTurn selectors | ~8 | w12-cantattack | 2026-12-08 |
| open | Dice | RollDice Amount$2 / difference, RememberSVarAmount after a roll, as-enters rolls | ~20 | w15-rolldice-resultsvar | 2026-12-08 |
| open | Triggers | TriggerObjectsAttackers$ GreatestCardPower / Valid reads | ? | cmd-choco-dignum | 2026-12-08 |
| open | Damage triggers | DamageAmount$ on DamageDoneOnce/DamageDealtOnce; DealDamage Defined$ TriggeredTargetController; emblems | ? | cmd-ghyrson-damage | 2026-12-08 |
| open | Activated abilities | Exhaust$ True on APIs with their own param allow-lists stays manual | ? | cmd-loot-exhaust | 2026-12-08 |
| open | Costs | ReduceCost/RaiseCost amounts: starting player, targeted-object counts, attacked/discarded this turn, library or ExiledWithSource counts | ~13 sole | reducecost-computed | 2026-12-08 |
| open | MayPlay statics | Non-Affinity grants on a spell cast via a limited play permission; MayPlayLimit > 1 on a card's own static | ~52 | cmd-chiss-mayplay | 2026-12-08 |
| open | Replacement | DamageDone Plus.Y/Plus.Result amounts | 5 | cmd-ojer-dmgplus | 2026-12-08 |
| done #619 | Station | Station$ N threshold statics with AddStaticAbility$ (granted statics never run) | ~6 | cmd-hearthhull-station | 2026-12-08 |
| open | Station | Exploration Broodship 8+ granted MayPlay static | 1 | station-addstatic | 2026-12-08 |
| open | ChangeZone | DefinedPlayer$ other players + RememberChanged$ outside hand->battlefield | ? | cmd-kynaios-definedplayer | 2026-12-08 |
| done #625 | Play | Cast another player's card (Dig of damaged player's library then Play; needs cross-controller move to stack and owner's graveyard) | ? | cmd-kotis-play | 2026-12-08 |
| open | Turn history | Count$NonCombatDamageThisTurn: damage victim other than Any; damage from a source gone before its trigger resolves, from face-down sources or to planeswalkers is not counted | ? | cmd-ojer-setstate | 2026-12-08 |
| open | Play | stolen spell countered by non-targeted Counter handlers or moved by hand stays in holder's zones | ? | cmd-kotis-rest | 2026-12-08 |
| open | Play | PlayCost$ (and SuspendCost) payment is not charged by the server: the cast is automated, the caster pays by hand | ? | PR #1828 | 2026-12-19 |
| open | Play | remembered lists produced only through Repeat/RepeatEach/GenericChoice branches (Dance with Calamity, Portent of Calamity) are not followed by the static chain flow | ? | PR #1828 | 2026-12-19 |
| open | Play | Defined$ forms the shared resolver does not read on Play (ExiledWithSource, ExiledCards) and Play.Valid selectors the parser cannot read (NotedForX, sharesCardTypeWith Targeted) | ? | PR #1828 | 2026-12-19 |
| open | Play | Discord, Lord of Disharmony ValidSA$ Spell.CouldCastTiming+NamedSpell chosen-name cast | 1 | PR #1828 | 2026-12-19 |
| open | Play | Play parameters ImprintPlayed, WithTotalCMC, AllowRepeats, RandomCopied/AnySupportedCard, PlayReduceCost, ManaConversion, ShowCardToActivator, ReplaceGraveyardValid, ZoneRegardless | ? | PR #1828 | 2026-12-19 |
| open | DigUntil | targeted/trigger-named player, Amount>1, GainControl | ? | digunit-players | 2026-12-08 |
| open | DigUntil | RevealedLibraryPosition$ values other than 0 and -1 (dig:library-position), and replacement-effect DigUntil only accepts -1 (0 and -1 landed in #1831) | ? | PR #1831 | 2026-12-19 |
| open | Copy | CopyPermanent Controller$ remembered/chosen players, TargetedController, NonTargetedController, ParentTarget | ~16 | #630 | 2026-12-08 |
| open | Token/Investigate | Count$Emerged, PlayerCountPropertyYou attack-tracking, Count$CastTotalManaSpent <Type>, TriggerObjectsAttackers$Valid<sel> amount exprs (need new BoardView/server state tracking) | ~10 | token-amount-expr | 2026-12-09 |
| done #670 | MayPlay | MayPlayLimit on a permanent's own continuous static (vs an Effect's stored grant) — limit can't be tracked/spent across live-derived statics yet (Maralen, Fae Ascendant) | ~3 | cmd-maralen-mayplay | 2026-12-09 |
| open | Clash | RememberClasher$ True (clash with every opponent) and more than one WinSubAbility$/OtherwiseSubAbility$ shape still stay manual; Clash's Won/amount info is not remembered for later reads | ~4 | cmd-marvo-clash | 2026-12-09 |
| open | Attach/Curse | a Curse that moves to a new player (TargetChanged/re-enchant) or an Attach ability shaped beyond a plain single player target (Object$/Defined$/Choices$/Move$) stays manual | ~50 cards | aura-curse-attach | 2026-12-09 |
| open | AddPhase | Non-BeginCombat and stack-using ExtraPhaseDelayedTrigger$ stays manual | ? | api-add-phase | 2026-12-09 |
| done #1168 | Expr | Count$ChosenNumber needs ChooseNumber support | 63 | expr-card-trigger-counts | 2026-12-09 |
| open | AddPhase | stack-using ExtraPhaseDelayedTrigger (Moraug, World at War) | 4 | cmd-bumi-extra-combat | 2026-12-09 |
| open | RepeatEach | Breach the Multiverse shape: ImprintChosen from a spell + ChangeZone Defined Imprinted GainControl; per-player ChooseCard from hand/exile | ? | repeat-choosecard-choices | 2026-12-09 |
| open | Static grants | AddTrigger grants needing Paired/ChosenMode selectors, MaxSpeed, or unsupported trigger bodies | 104 | static-addtrigger-grant | 2026-12-09 |
| open | ChangeZone | Hand/exile face-down ChangeZone moves; Magar AddReplacementEffect$ exile-instead (tracked on L459) | 9 | cmd-magar-yarus-facedown | 2026-12-09 |
| open | Continuous, Layers, Durations & Grants | DB$ Effect replacement-only links with unsupported replacement shapes; Effect with only Abilities$ (emblem abilities) | ~420 links | effectstatic-multi | 2026-12-09 |
| open | Combat | static:combat: remembered/chosen player (RememberedPlayerCtrl, Target$ Player.IsRemembered, MustAttack$ ChosenPlayer/RememberedPlayer); needs effect_static to store players | ~30 | w15-static-combat | 2026-12-09 |
| open | Targets | valid:Player left: ChangeZone/Effect/PutCounter player targets, Continuous Affected$ Player, GainControl AllValid$ by targeted player and Player.!CardOwner | ~115 | w15-playerspec-valid | 2026-12-09 |
| open | Triggers | TriggerCount$Amount in DiscardedAll/MilledAll/CounterRemovedOnce/CounterAddedAll modes | ? | w15-count-resolved-amount | 2026-12-09 |
| open | Continuous statics | EffectZone$ Command/Stack/All on S: grants; P/T, type and block-count statics from graveyard/exile | ? | w15-continuous-effectzone | 2026-12-09 |
| open | Triggers | Phase ValidPlayer$ Player.Chosen / CardOwner and other forms, NotThisAbility$ values other than True; Phase$ Untap, Cleanup, Declare Attackers, Upkeep-> (You.descended and Player.IsRemembered controlsCard landed in #1833) | ~50 | w15-phase-trigger-validplayer, PR #1833 | 2026-12-19 |
| open | Replacements | Untap counter-removal/attackedLastTurn/CheckSVar/no-step forms; prevent ChosenCard/EffectSource/withFirst Strike/RelativeToSource | ? | w15-repl-untap-prevent | 2026-12-10 |
| open | Remembered | Defined$ Remembered still manual for CopyPermanent/SacrificeAll/Draw/Clone; PutCounter on a card searched in the same resolve; cross-resolve remembered | ? | w15-defined-remembered | 2026-12-10 |
| done dup L327 | Replacements | enters tapped with stun counters (stun untap rule CR 122.1d not applied) | 2 | w15-replacement-untap-moved | 2026-12-10 |
| open | Targets | player qualifiers needing game history (LostLifeThisTurn, !CardOwner, OpponentOf TriggeredPlayer+..., controlsX); targets:many on Animate/Counter/Draw/Mill | ~60 | w15-targets-playerspec | 2026-12-10 |
| open | Effects | Effect replacement lines: ReplaceWith prevention, remembered Moved/Untap | ~160 | w15-effectstatic-multi-repl | 2026-12-10 |
| open | Phase triggers | intervening-if reading attacked/dealt-damage-this-turn, graveyard order, last-turn/discard/counter history | ~55 | w15-phase-trigger-gates | 2026-12-10 |
| done #870/#872/#1349/#1359 | Continuous statics | Condition$ MaxSpeed/Blessing/EnduringStory: server tracks no speed, city's blessing or enduring story | ~53 | w15-continuous-condition | 2026-12-10 |
| open | Zone moves | GainControl$ ChosenPlayer/remembered players, GainControl on Exile/Library picks and targets; non-GainControl 'from a graveyard' picks only search your own | ? | w15-changezone-definedplayer | 2026-12-10 |
| open | Pump | Duration Perpetual/UntilYourNextUpkeep; PumpZone off the battlefield | ~100 | w15-pump-duration-zone | 2026-12-10 |
| done #1131 | Mana | `emptyManaPools` empties unspent mana at step/phase transitions (`#1131`) | ? | w15-persistent-mana | 2026-12-18 |
| done dup L453 | Phase gates | this-turn trackers: counters added, discards, tokens created, life lost last turn | ~15 | w15-phase-checksvar | 2026-12-10 |
| open | Triggers | Exploit: granted Exploit (AddKeyword/Henry Wu), TriggeredExploited$ amounts, Card.exploited | ? | w15-trigger-exploited | 2026-12-10 |
| done #714/#724 dup L459 | 06. Zone-Move | Face-down move with granted trigger/replacement StaticEffect, Animate RememberObjects, Play a copy of the noted card | 1 | w15-magar-facedown | 2026-12-10 |
| open | DealDamage | DamageSource$ TriggeredSource, Remembered, Valid, Imprinted, ChosenCard, Spawner | ? | w15-damage-source | 2026-12-10 |
| open | Counts | PlayerCountPropertyYou discard/attacked-player/damage counts need server trackers | ~50 | w15-count-player-values | 2026-12-10 |
| open | Continuous/Durations | MayPlay permission with Duration UntilHostLeavesPlayOrEOT | ? | w15-duration-host-leaves-eot | 2026-12-10 |
| open | Control | GainControlVariant ChangeController$ Random / ChooseFromPlayerToTheirRight / ChooseNextPlayerInChosenDirection | 3 | w15-gain-control-variant | 2026-12-10 |
| done #747 | Phase triggers | CheckSVar counts unread by count_expr: counters added/discarded/damage/tokens created this turn, life lost last turn, etc. | 23 | w16-phase-checksvar | 2026-12-10 |
| open | Expressions | Token amounts still manual: DamageDoneOnce totals (script_support/server), subtype/tokenCreated selectors (valid_selector), commander casts, counters-added, opponents-attacked, attacker-list counts | 34 | w16-token-amount-expr | 2026-12-10 |
| open | Continuous/StaticEffect | ChangeZone StaticEffect$ AddReplacementEffect/AddStaticAbility/RemoveAllAbilities, Hidden/Chosen/Imprinted moves | ~13 | w16-magar-static-remember | 2026-12-10 |
| open | Replacements | Prevent-and-make-tokens: non-combat damage, one-shot 'next time' form with SubAbility (Ria Ivor) | 1 | w16-prevent-token | 2026-12-10 |
| open | Tokens | RememberTokens read by Effect/DelayedTrigger/AlterAttribute/PutCounterAll/Fight/RepeatEach/conditions | ? | w16-remember-tokens | 2026-12-10 |
| open | Flow | RepeatEach StartingWith$ values other than You/Opponent, and ChooseCard Choices !IsRemembered/!RememberedPlayerCtrl/Library/Exile pools inside RepeatEach | 8 | w16-repeat-choose | 2026-12-10 |
| open | Context: Remembered/LKI | ChangeZone StaticEffect$ AddReplacementEffect$ (Magar's exile-instead); noted Play after the permanent left or with several noted cards | 1 | w17-magar-note | 2026-12-10 |
| open | Mana | Web mana picker applies one colour to every mana: filter lands cannot make one of each (U+B); needs per-mana picks in webatrice | ? | fix-658-filterland-mana | 2026-12-10 |
| done #746 | ChangeZone | ForgetOtherRemembered with Origin Graveyard,Exile picks, or Defined Remembered plus RememberChanged | ? | changezone-forgetother | 2026-12-10 |
| open | ChangeZone | Graveyard,Exile picks without IsRemembered, to exile, targeting a player, or after a mill redirected to exile | ? | changezone-forget-leftovers | 2026-12-10 |
| done #748 | Phase triggers | history counts still unread: counters added this turn (needs who put them), damage-dealt tallies, LastTurnEntered/attacked-you-last-turn | ~15 | phase-history-counts | 2026-12-10 |
| open | Turn history | attackedYouTheirLastTurn as a player selector or target property (CanAttackDefender ValidAttacked$, DamageDone ValidTarget$), ...DamageThisTurnBy <sources>, NumDamageThisTurn (LastTurnEntered and the PlayerCount attackedYouTheirLastTurn count landed in #1842) | ~15 | history-counts-2, PR #1842 | 2026-12-19 |
| open | Turn history | counters put via prompt answers are credited to the permanent's controller; client increment-counter not recorded | ? | history-counts-2 | 2026-12-10 |
| open | Pump | PumpZone Library/Stack/All and non-perpetual zone grants (flashback, suspend); UntilYourNextUpkeep; perpetual P/T off battlefield | ~60 | pump-duration | 2026-12-10 |
| open | ChangeZone | DefinedPlayer$ Remembered/Player.IsRemembered/RememberedController/ChosenPlayer; Imprint or library remember on another player's pick | ~61 | changezone-definedplayer | 2026-12-10 |
| open | Mana | web mana dialog has no X picker for storage lands (takes every counter); fixed-count SubCounter<1/CHARGE> mana costs | ~14 | storage-land-mana | 2026-12-10 |
| open | ChangeZoneAll | exile origin: face-down exiled cards; ExiledWithSource when the source also exiles via Dig/cost; IsImprinted/IsTriggerRemembered/ChosenCard; undo drops exile counters | ? | zone-all-from-exile | 2026-12-10 |
| done #790 | Counts | TriggerCount$DamageAmount on batched DamageDoneOnce triggers | 5 | token-amount-counts | 2026-12-10 |
| open | Counts | OpponentsAttackedThisTurn/ThisCombat: turn history lacks defending players | 11 | token-amount-counts | 2026-12-10 |
| open | Effect | Effect triggers still manual when they read the remembered set in their Execute chain, or via SpellCast/LandPlayed/Damage/Phase modes; replacement:remembered (Untap hold, die-exile redirect, enters-with-counters) needs effect_support.cpp and new durations | ~270 | effect-remembered | 2026-12-10 |
| open | Continuous grants | AddTrigger statics gated on ChosenMode<X> (chosen mode not tracked) or PairedWith/Paired (MaxSpeed landed in #1349/#1359) | ~40 | grant-addtrigger | 2026-12-10 |
| open | Counters | RemoveCounter RememberRemoved/RememberAmount, ReplaceCount amounts, Choices$ forms | ? | removecounter-amount | 2026-12-10 |
| open | Triggers | Mode$ Always with LifeTotal$/LifeAmount$, ResolvingCheck$, or TriggerZones$ other than Battlefield | ? | state-trigger-always | 2026-12-10 |
| done #793 | Combat | CantAttack CheckSVar$ gates needing a PlayerCountPropertyYou$ history SVar (e.g. Bloodcrazed Goblin's DamageToOppsThisTurn) stay manual until count_expr.cpp (claimed by batched-damage-opponents-attacked) adds that read | ~2 | static-cantattack-combat | 2026-12-11 |
| open | Zone-Move | ChangeZone Origin$ Stack with Defined$ Parent/ReplacedCard/TriggeredSpellAbility/TriggeredCardLKICopy/Targeted, Library/Hand destinations, Shuffle, RememberChanged self-exile | ~60 | changezone-origin-stack | 2026-12-11 |
| open | Statics | Continuous AffectedZone$ Graveyard AddKeyword (Unearth/Escape/Retrace/Scavenge/Embalm; plain-mana Flashback landed in #1658) | ~25 | static-continuous-graveyard | 2026-12-11 |
| open | Counters | PutCounter Defined$ TriggeredSourceLKICopy with RememberCards$/IsPresent$/ConditionDefined$ on the source, and non-DamageDone triggers | ~3 | putcounter-source-ateot | 2026-12-12 |
| open | Delayed effects | AtEOT$ on Animate/ChangeZone/CopyPermanent/Token leftovers (needs animate_spec + zone handlers, held by #872) | ~16 | putcounter-source-ateot | 2026-12-12 |
| open | Replacements | an enter-tapped question (pay life / reveal) that times out or is superseded by another resolve leaves the permanent untapped | ~30 | fix-727-shockland-fetch | 2026-12-12 |
| open | Combat | CantBlockBy: CheckSVar MostProminentCreatureType/HighestValid/CommittedCrime, NoAbilities, ValidDefender rad, cmcEven | ~7 | static-cantblockby | 2026-12-12 |
| open | Mana ability SubAbility | Riders still manual: Effect doesn't-untap (10 lands), mana batteries DB$ Mana Amount$ X, Solar Array, Chocobo Camp, Codie, Rainbow Vale, EndOfTurn, ImmediateTrigger (Magus Lucea Kane landed in #1462) | ~25 | mana-subability | 2026-12-12 |
| open | ChangeZone | LibraryPosition N>=1 from graveyard (Bookwurm, Screaming Swarm) or Defined other than Self (God-Eternals, Shattered Ego) | ? | library-position-n | 2026-12-12 |
| open | ChangeZone | Search prompt shows opponents the maximum when ChangeNum comes from Count$ValidLibrary; hide it | ? | valid-library-count | 2026-12-12 |
| done #1619 | Activation | ActivationFirstCombat: a second combat is not told from the first at declare attackers or later, or when the first had no attackers | 33 | activation-once-boast-phases | 2026-12-12 |
| done #1001 | Copy | CopyPermanent of a targeted token (ValidTgts Permanent.token+YouCtrl): copyBlock always refuses; fixed-count forms are still marked supported | ~15 | copy-permanent-computed-count | 2026-12-12 |
| open | Scry | Optional$ Scry with Defined$ Opponent/Player: the resolver asks the caster, not each player (Eager Construct, Myr Custodian run this way; Kaya, Intangible Slayer stays manual) | 3 | look-defaults-dig-multiple | 2026-12-12 |
| open | Turn structure | SkipPhase with Defined$ TriggeredTarget (Blinding Angel, "that player skips their next combat phase"): needs a scope-aware line in script_support.cpp checkAbilityLink | ? | skip-phase | 2026-12-12 |
| open | Turn structure | SkipPhase \| Step$ Untap (Brine Elemental, Shisato) and Phase$ Main (Fatespinner) | ? | skip-phase | 2026-12-12 |
| open | Turn structure | SkipPhase: clients show no pending phase skip, and a manual jump past draw or combat does not use one up | ? | skip-phase | 2026-12-12 |
| open | Mana abilities | mana abilities whose cost taps two or more other permanents (tapXType<N/..> with N>1 or X) are paid by hand; N=1 is automated by #995 | 7 | #995 | 2026-12-12 |
| open | Damage | CantPreventDamage on the spell itself (ValidSource$ Spell.Self, CheckSVar), on remembered creatures (Affected$ IsRemembered), and an Effect in a Charm mode, trigger or ability whose card also deals damage | 5 | cant-prevent-damage | 2026-12-12 |
| open | Damage | Damage that can't be prevented against a permanent whose line prevents damage and puts counters or makes tokens: the damage is sent by hand | ? | cant-prevent-damage | 2026-12-12 |
| open | Damage | NoPrevention$ True on DealDamage is accepted but not applied: shields and prevent lines still reduce that damage | 13 | cant-prevent-damage | 2026-12-12 |
| open | Damage | Fight and each-creature damage still refuse when the victim has a prevention shield, even if the damage can't be prevented | ? | cant-prevent-damage | 2026-12-12 |
| open | Unless costs | PayEnergy, tapXType and Reveal unless costs; AddCounter on another permanent | ? | 1041 | 2026-12-13 |
| done #1644 | Copy | Clone GainThisAbility$ (copy also has the ability that made it; needs faceOf in server_rules_support.cpp) | 24 | clone-gain-ability | 2026-12-13 |
| done #1654 | Copy | CopyPermanent RememberTokens$ with a later link reading the tokens (needs token-group registration for handler steps in server_card_effects.cpp) | ~18 | copy-remember-readers | 2026-12-13 |
| done #1160/#1550/#1637 | Copy | Clone Duration$ (needs the shared duration record in effect_duration.h) | 65 | clone-duration | 2026-12-13 |
| open | Statics | Protection with trailing exception, cardColors/NotedType/Player protection, Landwalk ChosenType/YourBasic, Ward:X/Sac, Afterlife/Annihilator/Flanking grants | ? | grant-param-keywords-rest | 2026-12-13 |
| open | ChangeZone | computed LibraryPosition X; Stack+Defined Parent to Hand/Library; random library pick (see note-w19-9-measured.md) | ~4+36+16 | changezone-computed | 2026-12-13 |
| open | ChangeZone | Origin$ Stack whose subject is not a spell (ability tokens), Mill from the stack, and Origin$ Stack with Defined$ Self (6 scripts) | 6 | PR #1832 | 2026-12-19 |
| open | ChangeZone | LibraryPosition$ X and DestinationAlternative$ from the stack | ? | PR #1832 | 2026-12-19 |
| open | ChangeZone | a commander spell with another replacement effect on the move stays manual (owner picks the command zone from the notice) | ? | PR #1832 | 2026-12-19 |
| done #1100 | Casting | An opponent's card cast under a MayPlay permission can't be moved to the caster's own stack by Command_MoveCard (Server_AbstractPlayer::moveCard refuses cross-owner moves), so MayPlayIgnoreColor/Type can't be reached for it (Hostage Taker, Stolen Strategy) | ? | mana-any-color | 2026-12-13 |
| done #1100 | Casting | moveCard registers a cross-player card on the stack under its old id, then renumbers it: stackOrder keeps a phantom entry and sorcery-speed payment is refused (server_abstract_player.cpp insertCard before setId) | ? | mana-any-color | 2026-12-13 |
| done #1546 | Casting | MayPlay permissions skip face-down exiled cards (Gonti, Lord of Luxury: ExileFaceDown) | ? | mana-any-color | 2026-12-13 |
| done #1546 | Mana | ManaConvert/MayPlayIgnoreColor are not read when paying UnlessCost or ward (server_card_effects.cpp) | ? | mana-any-color | 2026-12-13 |
| open | Mana | ManaConversion on Play effects / GainsAbilities statics (Effect/Command-hosted ManaConvert landed in #1546) | ? | mana-any-color | 2026-12-13 |
| open | Mana | ManaConvert lines that restrict (Celestial Dawn's <-) still stop automated mana taps and auto-pay; YouDontOwn lines (Nathan Drake) are unread | ? | mana-any-color | 2026-12-13 |
| done #1611 | Triggers | AbilityCast: TriggeredActivator / TriggeredCardController in the effect (needs the AbilityActivated scope in script_support.cpp) | 7 | trigger-conditions-2 | 2026-12-13 |
| open | Triggers | AbilityCast: ValidSA left out, or any non-mana ability without inZoneBattlefield (mana, cycling and unearth activations are not noted) | 9 | trigger-conditions-2 | 2026-12-13 |
| open | Triggers | AbilityCast: Outlast, Embalm, Eternalize, !hasTapCost, SacrificedToPay, CountersRemovedToPay, TargetsValid | 9 | trigger-conditions-2 | 2026-12-13 |
| done #1494 | Casting | Casting another player's card raises triggers, storm count, cast-restriction notice and cast-mode choice (`#1494`) | ? | cast-others-cards | 2026-12-18 |
| open | Casting | Taking back a cast of another player's card: a land play, a cast from an earlier turn, a payment without mana that is not the latest, and a permanent static's MayPlayLimit$ (stays spent this turn) | ? | cast-others-cards | 2026-12-13 |
| done #1329 | Combat | Continuous AddHiddenKeyword (must be blocked, can't block) mixed with P/T, keywords or Goad in one static (Indrik Umbra, Gnarled Scarhide, Predatory Impetus); needs continuous.cpp | ? | #1097 | 2026-12-13 |
| open | Combat | CantBlockUnless/CantAttackUnless with an announced X inside an Effect (War Cadence, Whipgrass Entangler); needs effect_static.cpp | ? | #1097 | 2026-12-13 |
| open | Combat | Gated AttackRestrict and BlockRestrict inside an Effect (Mirri); RememberingAttacker$ combat costs (Nils) | ? | #1097 | 2026-12-13 |
| open | Replacements | Phytohydra / Lichenthrope counters-instead lines beyond what DAMAGE-COUNTERS reads, and prevent-all-but-N / half damage lines | ? | f2-7 | 2026-12-13 |
| open | Replacements | Fight and EachDamage into a creature that loses +1/+1 counters instead of taking damage (Phantom creatures, Oathsworn Knight) are refused | 13 | f2-7 | 2026-12-13 |
| open | Replacements | Damage to counter removal with more parts or another shape: Bloatfly Swarm, Magma Pummeler, Sekki, Rock Hydra, Underdark Beholder | 5 | f2-7 | 2026-12-13 |
| done #1505 | Combat | `cmdDealCombatDamage` answers `COMBAT_REFUSED` cleanly while damage choice open (`#1505`) | ? | f2-7 | 2026-12-18 |
| done #1521 | Continuous static grants | `server_combat.cpp` `typesOf` reads layer-computed effective types (`#1521`) | ? | w21-2-remove-types | 2026-12-18 |
| open | Continuous static grants | Type-removing statics: creature counts and type selectors answer unknown while one is out (anyTypeChangingStatic); lines that also set P/T or grant keywords to a type-tested set (Nim Deathmantle), SetColor, SetName, RemoveAllAbilities, RemoveSubTypes beside a removal | ? | w21-2-remove-types | 2026-12-13 |
| done #1505 | Control changes | Undo of a control change tracks card by object identity (`#1505`) | ? | object-identity-rest | 2026-12-18 |
| open | Damage | DamageAll, DealDamage and Fight amounts that read a card an earlier part put onto the battlefield miss the counters it entered with (Too Greedily, Too Deep; Aspiring Champion; Guild Feud) | ? | object-identity-rest | 2026-12-13 |
| open | Mana abilities | RestrictValid$ unreadable restrictions, Ward/unless cost overrides, and Webatrice restricted-mana pool tooltips | ? | W24-1 leftover | 2026-12-14 |
| open | MayPlay statics | MayPlay non-mana alternate costs (discard/sacrifice alt costs; free-cast, plain-mana alt, and any-color landed in #908/#917/#1173) | ? | W24-2 leftover | 2026-12-14 |
| open | Pump | UntilHostLeavesPlayOrEOT on spell-sourced pumps and Double off the battlefield (permanent pumps + PumpAll Double landed in #899) | ? | W24-3 leftover | 2026-12-14 |
| done #1521 | Combat | combat damage from a commander with Infect automated (`#1521`; Toxic in `#1295`) | ? | PR #45 leftover | 2026-12-18 |
| done #1353/#1510 | Replacements | ChooseSource picker + next-damage Effect prevention (server handler, source-keyed once-shield) | ~66 | penance-choosesource-prevention | 2026-12-15 |

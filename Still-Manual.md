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
| open | Enters as a copy | copy exceptions beyond AddTriggers/AddAbilities/AddSVars (landed in #1912), e.g. NewName/NonLegendary and Equipped/duration copies, by hand | ? | PR #416, #1912 | 2026-12-07 |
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
| open | Morph/Disguise | Cloak for another player, with Choices/Defined sources or Shuffle/Tapped stays manual (Manifest landed in #477; Megamorph +1/+1 counter landed in #1582; Cloak API in #1966, ward {2} on cloaked in #2005) | ~10 | KW-MORPH, PR #1966, #2005 | 2026-12-07 |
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
| done PR #2036 | Vote | StoreVoteNum$ (vote counts) | ~9 | MINIGAMES | 2026-12-07 |
| open | Vote | VoteCard / player votes (Secretly$ landed in #2036) | ~9 | MINIGAMES, PR #2036 | 2026-12-07 |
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
| open | Amount expressions | counts of cards tapped or revealed as a cost, Bargained/Devoured counts, speed counts, CastSA> beyond Adamant, and PlayerCount* forms needing per-player turn history, graveyard contents, noted players, Attractions or starting library size stay manual (Count$Madness landed in #1892) | ? | PR #1852, #1887 | 2026-12-20 |
| open | Amount expressions | Triggered* operands: TriggeredPlayer$DamageToOppsThisTurn, Spawner>TriggeredCard, TriggerCountMax$Result, TriggerObjectsSpellAbilityTargets, TriggeredCardController$ValidGraveyard, TriggeredDefendingPlayer$ValidExile, TriggeredTarget$LifeLostThisTurn, TriggeredCardLKI zone | ? | PR #1876, #1877 | 2026-12-20 |
| open | Amount expressions | count:Devoured/Tapped/Collected/TargetedObjects, ValidAll and Battlefield+Command counts, Revealed$ after a cost reveal, ChosenCard$TotalValue counters, Remembered$SharesCardTypes, ImprintedLKI | ? | PR #1904 | 2026-12-20 |
| open | Amount expressions | expr: reasons for non-amount keys (Cost$, StoreSVar), amounts reading unfilled trigger values, and amount/target kind mismatches stay manual | ? | PR #1879 | 2026-12-20 |
| open | Mayhem | granted Mayhem, non-mana Mayhem costs (Sac<...>), casting from non-graveyard zones, and cost reductions on the Mayhem cost | ? | KW-MAYHEM, PR #1856 | 2026-12-20 |
| open | Discard | Mode$ Defined with DefinedCards$ Self (Circling Vultures), named cards outside a hand, or planned after an earlier hand change stays manual | ? | PR #1857 | 2026-12-20 |
| open | Backup | Backup granting Pump KW$ (most cards) or Animate forms with sVars$, faces with two Backup lines, more than 40 creatures, static Backup grants and token copies | ? | KW-BACKUP, PR #1860 | 2026-12-20 |
| open | Effect statics | Effect-hosted Continuous: UntapAdjust, Piracy/Shaman's Trance/CantSearchLibrary, damage-prevention keyword grants, 'Protection from everything' space form, MayLookAt-only, GainControl/GainsAbilitiesOfDefined, ControlVote, AdjustLandPlays SVar, AbilityGrant refusals, characteristic-defining P/T and type grants with AffectedDefined | ? | PR #1863, #1868 | 2026-12-20 |
| open | RepeatEach | Bookkeeping API outside its narrow trigger form, remembered-set reads inside an iteration with no Cleanup frame, RememberObjects$ Remembered; RepeatOptionalMessage/TgtPrompt/OptionPrompt and ChooseOrder$ targeted stay manual | ? | PR #1862, #1864 | 2026-12-20 |
| open | Token | ValidTgts blocked by TokenBlocking/ValidAfterStack/TokenOwner forms or several targets; plain Condition$ (Delirium/Surge), unreadable IsPresent, CheckSVar, ConditionPresent2/ChosenColor/LifeAmount, ActivationAfterBlockers, Forecast | ~20 | PR #1865 | 2026-12-20 |
| open | Link conditions | ConditionCheckSVar on AB$ Mana and AB$ ChangeZone, Optional$ links with a gate, Remembered reads that are not a list size, OrOtherConditionSVarCompare on SetState, and API-prefixed counts the evaluator can't read | ? | PR #1866 | 2026-12-20 |
| open | Link conditions | gates on DestroyAll/DamageAll, Counter, Token+ClearRemembered, Sacrifice RememberSacrificed, DealDamage, GenericChoice, RepeatEach, WinsGame, GainLife links; ConditionDefined Targeted after a move; gates reading remembered sets the plan doesn't expose | ? | PR #1871, #1872 | 2026-12-20 |
| open | Harmonize | non-mana Harmonize costs, granted Harmonize, unreadable creature power, other graveyard-cast riders; the web client has no Harmonize action | ? | KW-HARMONIZE, PR #1874 | 2026-12-20 |
| open | Sneak | granted Sneak, non-mana Sneak costs, steps other than declare blockers, cost reductions; the permanent enters normally if combat ends first; clients' alt-cost list lacks keyword costs | ? | KW-SNEAK, PR #1888 | 2026-12-20 |
| open | Trigger modes | ValidCause$ forms beyond SpellAbility[.YouCtrl/.OppCtrl], TriggerController$ TriggeredOriginalController, Random$ True on FacesDilemma, LosesGame only on concede, DayTimeChanges after the first set, OptionalDecider other than You | ? | PR #1875 | 2026-12-20 |
| open | Activated abilities | AlternateCost$ on activated abilities is not offered as a payment choice, and NonBasicSpell$ (cleave) multi-SP faces resolve by hand | ? | PR #1881 | 2026-12-20 |
| open | X announce | AnnounceType$ CreatureType, Announce$ X paid by a non-mana cost part, Announce$ placeholders (Number$0), XAnnounceTitle$/AnnounceMax$ | ~15 | PR #1882 | 2026-12-20 |
| open | Animate | Enchant: keyword removal (Animate Dead), RemoveAllAbilities+grants, RememberAnimated, RemoveNonManaAbilities, CantHaveKeyword, Name | ? | PR #1883 | 2026-12-20 |
| open | ChooseCard | ChoiceZone$ naming several zones, chooser other than the caster, DefinedCards$ pools with no server context, unreadable Defined$ chooser forms, Secretly$/WithTotalPower$/StartingWith$/AllCards$ and other handler features | ? | PR #1884 | 2026-12-20 |
| open | Chooser | ChangeZone/ChangeZoneAll with a non-caster chooser (~17), PutCounter Chooser/Placer, Charm Chooser, GainControl Chooser/Choices, Dig Choser TriggeredPlayer/Targeted without a matching target, ChooseNumber Secretly for another player | ~17+ | PR #1885 | 2026-12-20 |
| open | Actor params | Placer/Tapper/Flipper naming another player or several players, ChangeZone AlternativeDecider beyond the library pick, Effect EffectOwner needing chain memory, Play Controller, SacrificeAll Controller other than You | ? | PR #1890 | 2026-12-20 |
| open | Copy subject | CopyPermanent/Clone Defined$ forms Imprinted/RememberedLKI/Revealed/Sacrificed/ParentTarget/Equipped/ChosenCard/ValidExile/ValidGraveyard, CloneTarget$ ChosenCard/Equipped/TriggeredTarget, and subjects the copy handler can't name | ? | PR #1886 | 2026-12-20 |
| open | Pick params | RemoveCounter picks (Choices$, shared budget), ChangeZone AnyNumber$/Exactly$/ChoiceZone$, SetState Choices$, Manifest/Attach/Clone/Play pick params, DealDamage/PreventDamage CardChoices$, Draw Upto$ with RememberDrawn$, Charm ChoiceRestriction YourLastCombat, PutCounter DividedUpTo$ | ? | PR #1889 | 2026-12-20 |
| open | Target forms | Defined$ TargetedSource, Targeted.Artifact+Creature, filters reading unknown facts, and Self/Remembered/TriggeredCard or ParentTarget next to ValidTgts$ stay manual | ? | PR #1891 | 2026-12-20 |
| open | Random | Random-named params (ChoosePlayer, Charm, ChooseNumber, ChangeZone AtRandom, GenericChoice AtRandom, CopyPermanent RandomNum/RandomCopied, Pump RandomKeyword) and the Card.Self+madness selector stay manual; Count$Random needs an RNG | ? | PR #1892 | 2026-12-20 |
| open | Defined$ | ChangeText/PumpAll/Branch/PeekAndReveal Defined$, TapAll/UntapAll Defined player, Amass/Incubate Defined$ TargetedController, RollDice Defined$ Player, ChangeZoneAll TargetedOwner on a sub-link | ~21 | PR #1898 | 2026-12-20 |
| open | Defined$ | ChangeZone DefinedPlayer with Imprint/RememberChanged on another player's hidden pick, Spawner>/CardOwner forms, DamageSource Remembered/TriggeredSource/ChosenCard/Valid, CloneTarget Enchanted/Equipped/ChosenCard, ChooseFromDefined, ThisDefinedAndTgts, Play random cards, CopySpellAbility DefinedTarget, Manifest/ChangeZoneAll DefinedPlayer, DefinedLandwalk | ? | PR #1900 | 2026-12-20 |
| open | Defined$ | Player.<property> forms backed by game history (attackedBySourceThisTurn, wasDealtDamageThisGameBy, withMostTypeCreature, HasCardsInHand), unreadable inner selectors, ChoosingPlayer for another chooser, Player.Chosen without ChoosePlayer, Investigate Defined$ Opponent | ? | PR #1901 | 2026-12-20 |
| open | Defined$ | ParentTargetedController, NewController$ Targeted on GainControl mass take (Reins of Power), Draw Defined$ Targeted inside Repeat, Animate ParentTarget with several parent targets | ? | PR #1902 | 2026-12-20 |
| open | Stack objects | Counter on a Vote choice (Split Decision), ValidStack sharesNameWith ExiledWithSource (Grimoire Thief), Counter TriggeredSpellAbility (Imprison), TriggeredSpellAbility(Targets) subjects, CastSA>Collected, Spawner>TriggeredSpellAbility | ? | PR #1903 | 2026-12-20 |
| open | Duration riders | ChangeZone AtEOT/LeaveBattlefield$/StaticEffect$, CopyPermanent AtEOT/AtEOTTrig, AtEOT$ Hand, Fight ReplaceDyingDefined$, Effect AtEOT/ForgetOnPhasedIn/ExileOnLost, Dig.StaticEffect, Goad AsLongAsControl, Protection Permanent | ? | PR #1905 | 2026-12-20 |
| open | Triggers | trigger-valid hasKeyword selectors backed by a graveyard static (Flame Burst, Muscle Burst), ValidCause on TurnFaceUp, spell filters on SpellCast/SpellCopy, and the party parsers stay manual | ? | PR #1859 | 2026-12-20 |
| open | Craft | the permanent turns over in place (back-face ETB replacements run by hand), ExileFromGrave materials, granted Craft, cost reductions, other zones, unreadable material selectors | ? | KW-CRAFT, PR #1880 | 2026-12-20 |
| open | Link conditions | ImmediateTrigger IsPresent/PresentZone mapping, gates reading board state an earlier link writes (condition:after-*), PresentPlayer$, PresentZone$ Command, +Above selectors | ? | PR #1906 | 2026-12-20 |
| open | Link conditions | ImmediateTrigger/DelayedTrigger Condition* keys, Condition$ flags (Bargain, Revolt, Surge, Foretold, EnduringStory, Teamwork, AltCost), ConditionPlayerDefined Remembered, ConditionPlayerContains isMonarch, ConditionDefined forms outside the basic list, ConditionDefined2/ConditionPresent2 combos | ? | PR #1921 | 2026-12-20 |
| open | Link conditions | CheckSVar/SVarCompare gates on SP$ links reading HasPropertyBeenAttackedThisCombat, Endless Atlas/Izzet Generatorium counts, DB$ links with CheckSVar, Phase/ChangesZone trigger gates with unreadable counts | ? | PR #1917 | 2026-12-20 |
| open | Activation gates | spell PlayerTurn$/OpponentTurn$ and Activation$ <word> gates are not read at cast; mana abilities with Activator$/ActivationPhases$/ActivationZone$/SorcerySpeed$/ActivationLimit$ are not enforced; Activator$ Player.Owner, computed ActivationLimit$, GameActivationLimit$ above 1, and gates naming two conditions | ~20 | PR #1908, #1914 | 2026-12-20 |
| open | ChangeZone | enters-with modifiers: AttachedTo$ hosts chosen or matched at resolve, AttachedToPlayer$ Curse returns, Attacking$ TriggeredTarget forms, GainControl$ from a hidden exile pick or named taker, WithCountersType$ on searches and picks, ExileFaceDown$/FaceDown$ outside the hand/top/search paths, ChangeZoneAll ExileFaceDown and WithCountersType | ~60 | PR #1907 | 2026-12-20 |
| open | Copy | CopyPermanent AttachedTo/AttachAfter, TokenAttacking, AddColors, WithCountersType/Amount, AddStaticAbilities; CopySpellAbility AddTypes/SetPower/SetToughness/SetColor; Dig FaceDown/GainControl; SetState FaceDownPower/SetType/Toughness; Phases Tapped; ChangeCombatants Attacking forms | ? | PR #1912 | 2026-12-20 |
| open | Optional | Scry Optional for another player, DealDamage/DelayedTrigger OptionalDecider, SetState Mandatory, Animate/GainControl/ExchangeControl Optional, and Optional$ with a decider other than True | ~20 | PR #1913 | 2026-12-20 |
| open | Pump keywords | granted keyword rules are applied by hand: cast permissions (Suspend, Rebound, Escape, Unearth, Flashback, Harmonize, Jump-start, Flash), extra costs (Embalm, Encore, Equip, Offspring, Warp, Blitz, cumulative upkeep), triggers (Afterlife, Casualty, Storm, Vanishing); CardManaCost in a granted keyword is not priced per card | ? | PR #1918 | 2026-12-20 |
| open | Pump keywords | Landwalk with no type, variable Ward:<SVar> and Ward:CardManaCost, Protection from everything on a creature pump and 'from red and from blue'; triggers of granted Exalted, Prowess, Battle cry, Melee, Rampage, Annihilator, Firebending, Mobilize and Double team are applied by hand | ? | PR #1920 | 2026-12-20 |
| open | Random picks | ChangeZone AtRandom outside a single hand/graveyard pick, ChangeZone RandomOrder, Dig RandomChange, Play/CopyPermanent RandomCopied/RandomNum, DealDamage/PreventDamage Random | ? | PR #1922 | 2026-12-20 |
| open | ChangeZone | DestAltSVar and DestinationAlternative Battlefield, LibraryPosition for a card that stays in the library or a search that remembers and positions, fixed second-from-top for spells, ChangeNum above one on a targeted move, ChangeZoneAll LibraryPosition beyond top/bottom, ChangeZoneAll Shuffle before a library-reading link, AtRandom searches, Shuffle from exile/hand/no origin | ~40 | PR #1926 | 2026-12-20 |
| open | Repeat | RepeatOptional/RepeatOptionalDecider (7+1 cards), spliced passes with a roll/flip/clash/choice/RepeatEach/unless link (20), set-against-itself checks, hand or battlefield counts the pass changes, RepeatCheckSVar with RepeatDefined/RepeatPresent | ~30 | PR #1928 | 2026-12-20 |
| open | RepeatEach | RepeatPlayers forms other than Player/Opponent/Player.Opponent, RepeatOptionalForEachPlayer, ClearRemembered, RepeatTypesFrom, RepeatTargeted/RepeatSpellAbilities, AmountFromVotes/NextTurnForEachPlayer/LoseLifeMap, nested RepeatEach, remembered DefinedCards$ sources, multi-zone Zone$ lists | ? | PR #1930 | 2026-12-20 |
| open | RepeatEach | iteration reads: ChangeZone AttachedTo and Clone CloneTarget on a remembered card, amount/ConditionCheckSVar reads (LoseLife, Destroy, ChooseCard, Tap), ConditionDefined gates on Token/DelayedTrigger/ChooseCard, and per-API Controller keys | ? | PR #1931 | 2026-12-20 |
| open | Targets | WithTotalCMC, TargetsWithSameCreatureType, Radiance, TargetsAtRandom, MaxTotalTargetCMC/Power, TargetValidTargeting, TargetsWithoutSameCreatureType, TargetsWithEqualToughness, TargetsWithDifferentNames, TargetsWithControllerProperty, DividerOnResolution, TargetType$ on other effects, DifferentCMC/DifferentNames outside the search and ChangeZone paths | ? | PR #1934 | 2026-12-20 |
| open | Targets | target bounds: RepeatEach own targets (14), Play TargetMin/Max (3), ChooseCard target pool, DelayedTrigger bounds (2), Animate TargetMin from Count$Bargained, Untap TargetMin set by a loyalty X | ~22 | PR #1936 | 2026-12-20 |
| open | Selectors | blockingValid Creature.EquippedBy, effect-context hosts inside AttachedTo (Targeted, ParentTarget, IsRemembered, TriggeredAttackerLKICopy), player hosts other than You/Player/EnchantedBy, attachment nesting beyond one level, Vehicle.CrewedBySourceThisTurn | ? | PR #1937 | 2026-12-20 |
| open | Selectors | DamagedBy <arg> forms, Remembered.Equipment+Attached, RememberedPlayerOwn/Player.IsRemembered/Player.Chosen, CanBeTargetedByTriggeredSpellAbility, sharesPermanentTypeWith | ? | PR #1942 | 2026-12-20 |
| open | Triggers | TriggeredCauseController, property forms on a triggered base (TriggeredDefender.Opponent), TriggeredSourcesController on batched sources, and Targeted & You combinations stay manual | ? | PR #1938 | 2026-12-20 |
| open | Remembered | RememberTargets values other than True or without own ValidTgts, Animate RememberTargets, ForgetOtherTargets, condition:Remembered, valid:RememberedPlayerOwn/Remembered/blockingRemembered, defined:AlterAttribute, GainLife Remembered after a targeted player | ? | PR #1939 | 2026-12-20 |
| open | Remembered | Effect RememberObjects: ImmediateTrigger/TargetOnly forms, player-valued forms (You, Player.IsRemembered, TargetedController, DefendingPlayer, ...), RememberedLKI/DelayTriggerRemembered*/TriggeredAttackers/ExiledCards/ValidExile forms, ValidGraveyard, DiscardedCards, combined card+player forms | ? | PR #1941 | 2026-12-20 |
| open | Remembered | newController Remembered/RememberedController, DealDamage ImprintedController, GainLife ChosenCardController, ChangeZone DefinedPlayer Remembered/Player.IsRemembered, and a remembered form with no set refuses at resolve | ? | PR #1943 | 2026-12-20 |
| open | Remembered | ChangeZone Imprint (exile pick, stack link, multi-player search), RememberChanged on a stack self-exile, ForgetChanged, RememberSearcher, ImprintLast, Play RememberPlayed of a copy, Play with a pool remembered by another resolve, ChangeZoneAll RememberChanged with a filter | ~20 | PR #1944 | 2026-12-20 |
| open | Remembered | Effect-held lines: DamageTarget$ Imprinted redirects (Carom, Martyrdom, Razia), replacement:remembered for Draw/GainLife/RollDice/ProduceMana/Destroy, !IsRemembered, ValidCause Remembered, IsPresent Card.IsImprinted conditions | ~10 | PR #1945 | 2026-12-20 |
| open | Remembered | CopyPermanent RememberTokens tails (Animate, Goad, DelayedTrigger, EndOfTurn, type conditions; 10 faces), PutCounter RememberCostMana (2), DealDamage RememberAmount (1) | ~13 | PR #1947 | 2026-12-20 |
| open | Remembered | CopySpellAbility RememberNewCard/RememberCopies, Amass RememberAmass with no Army, ImmediateTrigger RememberEach/RememberDiscarded, Clash/FlipCoin/RollDice remember keys, ChooseSource/ChooseNumber/ChoosePlayer RememberChosen, Phases Remember*, AlterAttribute RememberAltered, Effect RememberSpell, DigMultiple ImprintRest | ~30 | PR #1952 | 2026-12-20 |
| open | Remembered | Counter RememberSplicedOntoCounteredSpell, Draw RememberDrawn after an earlier link, Dig RememberRevealed without Reveal$ True and RevealOptional | ? | PR #1953 | 2026-12-20 |
| open | Trigger modes | SearchedLibrary, Destroyed (cause), ExcessDamage/ExcessDamageAll, ManaAdded, PayLife, PayEcho, PayCumulativeUpkeep, AttackerUnblockedOnce, BlockersDeclared, SpellAbilityCopy, CollectEvidence, Forage, ManifestDread, Exiled with WhileKeyword | ? | PR #1948 | 2026-12-20 |
| open | Trigger gates | ValidPlayer Player.Active/Opponent.Active on Drawn/LifeGained/LifeLost, Taps/CounterAddedOnce/CounterRemoved ValidPlayer, Phase$ Untap/Cleanup on an ordinary line, UpcomingTurn, FirstUpkeepThisGame, CheckDefinedPlayer withMostType/withMostLife/committedCrimeThisTurn, TapsForMana CheckDefinedPlayer (Regal Behemoth) | ? | PR #1949 | 2026-12-20 |
| open | Trigger gates | LifeLost.LifeAmount, Phase APlayerHasMoreLifeThanEachOther/APlayerHasMostCardsInHand, Phase ConditionZone with RememberedLKI (Kari Zev), Revolt$ None, trigger-mana IsPresent/PresentDefined, Always ResolvingCheck | ? | PR #1954 | 2026-12-20 |
| open | Trigger gates | ActivationLimit$ X and other non-numeric limits, Drawn Static$ True, Narset's Stackable delayed trigger, Always LifeTotal$/LifeAmount$ (Opal Avenger), Effect-hosted multi-trigger OneOff$ effects | ? | PR #1961 | 2026-12-20 |
| open | Triggers | Attacks FirstCombat$ (read for Phase only), Attacks IsPresent/CheckSVar/SVarCompare, Attacks OptionalDecider other than You, Alone$ False, AttackerBlocked.ValidBlockerAmount, AttackerUnblocked.ValidDefender, AttackersDeclared AttackedTarget/AttackingPlayer, DamageDone/DamageDoneOnce DamageAmount, Taps.Attacker | ? | PR #1963 | 2026-12-20 |
| open | Triggers | SpellCast CanTargetOtherCondition (Beamsplitter Mage), SpellAbilityCast HasXManaCost/IsSingleTarget/TargetsValid | ~4 | PR #1959 | 2026-12-20 |
| open | Replacement | DamageDone to a card victim or with counter-removing body (Bloatfly Swarm, Ironscale Hydra, Magma Pummeler, Vigor), DBDraw, DBPutCounter, Exile, ImpactCounters, Effect-held GainLifeYou/CreateTokensInstead/ExileFromLibInstead lines, ExileTop (Crumbling Sanctuary) | ~25 | PR #1956 | 2026-12-20 |
| open | Triggered LKI | Animate TriggeredCardLKICopy (spell on the stack; 13 faces), LKI card attachments (Equipment/AttachedBy), Spawner>Triggered*LKICopy in delayed triggers, Goad/Pump/Tap TriggeredObjectLKICopy, ChangeZone TriggeredCardLKICopy with origin not the destination or stack | ~20 | PR #1958 | 2026-12-20 |
| open | Defined$ | Pump ValidLibrary TopLibrary_Creature, Attach Valid host, ChangeCombatants Valid, DealDamage Valid Card.EnchantedBy, Play ValidExile IsImprinted, PutCounter Valid powerGTbasePower, Pump AttachedBy Sacrificed, RememberObjects$ Valid<Zone> beyond the battlefield | ? | PR #1962 | 2026-12-20 |
| open | Delayed triggers | RememberObjects$ Spawner>Triggered*, RememberObjects$ with ExiledCards, delayed:ability-line (7 named faces), Execute ImmediateTrigger/Bookkeeping/DestroyAll | ~12 | PR #1965 | 2026-12-20 |
| open | Bargain | Bargain (sacrifice cost, Card.Self+bargained, Count$Bargained) is not recorded; turning a manifested non-cloak, non-morph creature face up for its mana cost; Cloak for another player, filtered or computed sources; ForetellAnyTurn with other player forms and conditional/counted/coloured foretell cost modifiers; modal per-mode cast costs beyond ChoiceRestriction ThisGame/ThisTurn | ? | PR #1966 | 2026-12-20 |
| open | Replacement amounts | Effect-hosted amount lines (Brad Boimler, Prairie Dog, Kaya, Selesnya Loft Gardens), AddCounter (Zabaz, Melira, Selesnya), CreateToken (Esix, Mirrormind Crown, Flitwing, Jinnie Fay, Crafty Cutpurse), GainLife (Lich, Plague Drone, Rain of Gore), LifeReduced (Enduring Angel), and Mill/PayLife/Proliferate/RemoveCounter/RollDice replacements | ~30 | PR #1968 | 2026-12-20 |
| open | Triggers | AbilityTriggered params, SpellAbilityCast HasXManaCost/IsSingleTarget/TargetsValid, an AbilityCast target that is a spell or graveyard card or comes from a mana ability, ValidSAonCard$ beyond Activated(.YouCtrl/.OppCtrl), IsSingleTarget$ on a granted ability | ? | PR #1969 | 2026-12-20 |
| open | Reveal visibility | Draw Reveal and DestroyAll Hidden params are informational but still refused; Hidden$ False on a pick; Sideboard and some Command origins; RememberRevealed$ beside RevealOptional$ | ? | PR #1970 | 2026-12-20 |
| open | Static triggers | Static$ True chains that target, choose, are optional, charge a cost or use effects outside the small set; Always state triggers re-checked after the run; Bookkeeping NoteNumber/RememberAll/forgets; modes not noted at command end (BecomesTarget) | ? | PR #1971 | 2026-12-20 |
| open | Replacements | Moved redirects: WithCounters on an exile redirect body (Darigaaz Reincarnated, Dauthi Voidwalker), discard-to-battlefield (Dodecapod, Loxodon Smiter), Moved.MoveToBattlefield/ETBYourCtrl/Reveal, DBExile with ExiledWithEffectSource/AddTurn/DamagedByCard, other Moved.Exile payloads (counters, GainControl, face-down) | ~25 | PR #1972 | 2026-12-20 |
| open | Selectors | IsSolved, dealtCombatDamagetoAny/dealtCombatDamageThisTurn/wasDealtDamageByThisGame, EnteredSinceYourLastTurn, HasDevoured, hasANonBasicLandType, set properties (setARN...), Forge '&' compound spellings, Remembered.<bare property> filters | ? | PR #1975 | 2026-12-20 |
| open | Targets | Radiance$ (spread to permanents sharing a colour), dotted TargetType$ forms, TargetsAtRandom$ on Counter/CopySpellAbility/ChangeTargets or with an amount bound, ExchangeControl shared-type keys beyond Defined$ ParentTarget | ? | PR #1978 | 2026-12-20 |
| open | Selectors | IsGoaded, enlisted, attackersBandedWith, hadToAttackThisCombat, attackingSame, attackedBattleThisTurn match Unknown until records are filled; blockingValid/blockedByValidThisTurn answer only 'not in that role'; trigger-valid combat refs and attacking EnchantedPlayer stay manual | ? | PR #1980 | 2026-12-20 |
| open | Triggered LKI | GainControl TriggeredSpellAbilityTargets (Dack Fayden, Loki), ChangeZone Spawner>TriggeredCard in a delayed trigger (Desert Warfare) | 3 | PR #1981 | 2026-12-20 |
| open | Triggers | AttackedTarget$ Opponent.lifeGTX (Breena), AttackersDeclared OptionalDecider TriggeredAttackingPlayer (Curse of Chaos, Curse of Shallow Graves), AttackerBlocked ValidBlockerAmount with a non-literal operand, AttackerUnblocked ValidDefender words the server can't answer, OptionalDecider other than You on block modes | ~6 | PR #1982, #1999 | 2026-12-20 |
| open | Targets | ChangeZone picks from wish/multi-zone/sideboard origins, ChangeZoneAll with TargetedCard or multi-origin targets, DestroyAll with target-power X or AttachedTo Targeted, MoveCounter between two targets, Goad Defined ControlledBy TargetedPlayer, Regenerate Defined Self (Soldevi Sentry), TapAll, TargetOnly Origin, Manifest, ChangeZone TargetType/TgtZone, EachDamage defined | ~25 | PR #1983 | 2026-12-20 |
| open | Targets | ValidTgts on Clash, DelayedTrigger, StoreSVar, Play: a target no part of the link reads, a second Clash arrow, DelayedTrigger TargetMax above 1, StoreSVar not Type$ Targeted, Play with no TgtZone$ | ? | PR #1987 | 2026-12-20 |
| open | Replacements | ETB tap/counter bodies: ETBTapped with ValidCause$ forms, tap follow-ups with unreadable conditions, Animate follow-ups changing types/P/T/colours/abilities or lasting until end of turn, trigger/imprint follow-ups, unreadable counter amounts | ? | PR #1988 | 2026-12-20 |
| open | Defined$ | Play ExiledWithSource/Enchanted/TopOfLibrary, ChosenCard/Sacrificed/Enchanted/Imprinted refused by CopyPermanent/SacrificeAll readers, Convoked/Collected/Blight/ChosenCardStrict/ExiledWithSourceLKI records, ChangeZone ExiledWithSource from exile, AttachedTo with an undecidable selector | ? | PR #1989 | 2026-12-20 |
| open | Selectors | ControlledBy ChoosingPlayer/NextOpponentToYourLeft/DelayTriggerRemembered/RememberedController, ControlledBy wasDealtCombatDamageThisTurnBy, Player.!CardOwner in ValidTgts, EnchantedPlayerCtrl without a source | ? | PR #1990 | 2026-12-20 |
| open | TgtZone | Animate.TgtZone (15 faces: stack-spell colour change, perpetual animation of a graveyard card), ChooseCard.TgtZone (2), Vote/MakeCard/ChangeZone TgtZone, and 8 Pump cards still blocked by PumpZone | ~25 | PR #1993 | 2026-12-20 |
| open | Replacements | Moved enter prompts: PayBeforeETB/SacBeforeETB (Lotus Vale, Mox Diamond), PayLife (Minion of the Wastes), DBChooseOpp, TrigFlip, BecomeDino, ChooseCT (Banner of Kinship), ChooseP, EnterAsCopy (Mystic Reflection), ExileCreature, Discard | ~25 | PR #1994 | 2026-12-20 |
| open | Triggers | BecomesTarget ValidSource Spell.Aura/Instant,Sorcery/Ability.Land+named, Ability.numTargets/Backup, BecomesTargetOnce, a source that targets a spell on the stack (Goblin Artisans) | ~8 | PR #1998 | 2026-12-20 |
| open | Token | RememberSource, TokenBlocking, TokenColors/TokenTypes (ChosenColor/ChosenType), WithCountersAmount/WithCountersType, TokenRemembered, AddTriggersFrom on the made token | ? | PR #2004 | 2026-12-20 |
| open | Auto-pass steps | game start (turn 1) does not auto-advance untap/upkeep/draw to Main 1; concede and leave turn passes do not run the chain | ? | PR #2009 | 2026-12-20 |
| open | Effect | ForgetOnCast with ValidTgts/EffectOwner (Stalwart Realmwarden) or IsRemembered (North Star), SetChosenNumber read by combat/trigger/replacement readers, ExileOnMoved/ForgetOnMoved multi-zone and player remembers, ImprintCards ParentTarget/TriggeredAttacker/Enchanted/AttachedBy/OriginalHost/Remembered, ImprintOnHost | ~30 | PR #2020 | 2026-12-20 |
| open | Replacements | Draw replacements: Effect-hosted lines (Words cycle, Plagiarize, Parallel Thoughts), Chains of Mephistopheles, RememberDrawn+reveal chains, Obstinate Familiar optional skip, Archmage Ascension, Reed Richards, Aladdin's Lamp, Shared Fate, conditional follow-ups (Out of the Tombs) | ~20 | PR #2021 | 2026-12-20 |
| open | Trigger modes | DamagePreventedOnce unregistered; Milled/MilledOnce/MilledAll miss a mill replaced into exile or hand; CounterAddedAll/CounterTypeAddedAll with a CounterType list, Any or players; AttackerBlockedOnce plural Defined$ names blockers only | ? | PR #2022 | 2026-12-20 |
| open | RepeatEach | amounts computed from the remembered set, RememberObjects$ Remembered writes, over-players iterations binding Remembered, per-iteration amounts that are not CardPower/Toughness/ManaCost or a supported count, Mill amounts, ConditionCheckSVar, FlipCoin/DelayedTrigger/ImmediateTrigger sub-abilities, ChooseNumber.Max, ChooseCard.Amount | ? | PR #2024, #2026 | 2026-12-20 |
| open | Replacements | DamageDone DmgTwice with Chosen/Remembered player or EnchantedBy subjects, Revolt$ True, RollDamage, cmcM21 source, remembered/imprinted source with SubAbility (Desperate Gambit) | ~10 | PR #2025 | 2026-12-20 |
| open | Damage triggers | DamageAmount$ on DamageDealtOnce and DamageAll, computed DamageAmount$ X or no compare operator, EQTargetToughness on DamageDoneOnce | ? | PR #2028 | 2026-12-20 |
| open | Replacements | DamageDone bodies: counters-instead beyond DAMAGE-COUNTERS, reflected damage to a creature, MoveCounter/RemoveCounterAll/CounterType Any, ChangeZone bodies naming the replaced card or source, ImmediateTrigger with RememberObjects$ or conditions; redirects to EffectSource (Beacon of Destiny), ChosenCardStrict sources, Enchanted/Equipped/GameEntity destinations | ~25 | PR #2030, #2031 | 2026-12-20 |
| open | Continuous | AffectedZone$ All with P/T statics or keywords the zone reader can't run, multi-zone keyword lists (Teferi, Mage of Zhalfir), Library keyword lines without play permission, graveyard RemoveAllAbilities/gated/AddAbility/AddHiddenKeyword grants, stack AddPower/ChangeColorWordsTo/cast-source selectors | ~15 | PR #2032 | 2026-12-20 |
| open | Copy | Clone ChoiceZone Exile pick (Kaya, Lazav, Valki), TokenAttacking TriggeredAttackedTarget, RandomCopied/ValidSupportedCopy/RandomNum (Momir Vig), copy exceptions for pump keywords with no duration (Helm of the Host), populate with real copy exceptions, Ward:2 grants | ~12 | PR #2033 | 2026-12-20 |
| open | Granted abilities | AddAbility cost parts the payer can't pay (Unattach, Q, SubCounter, multi-pick sacrifice/discard), Mana with a rider or loyalty cost, ManaReflected Valid Defined.Self, Counter ConditionWouldDestroy, EffectOwner, ActivationZone Graveyard, Condition MaxSpeed, ControlPlayer, DelayedTrigger, FlipCoin with ConditionPresent, and outer keys CharacteristicDefining/SetName/RemoveAllAbilities/TopCardOfLibraryIs | ~40 | PR #2034 | 2026-12-20 |
| open | Selectors | X/Y-valued filters in group handlers (PumpAll, TapAll, DamageAll, PutCounterAll), trigger-valid cmc with X, static selectors cmcEQX/cmcLEX/powerLTY, Clone/copy choices valid:cmcEQX, targeted-hand counts, target Y values, baseLoyaltyEQX | ~30 | PR #2035 | 2026-12-20 |
| open | Vote | Sideboard Learn wishes; Vote with card or player choices, Defined$ other than Player/Opponent/You, Secretly$ with a value but True; ExchangeControl, Learn, LibraryLook reorder, RemoveFromCombat, UntapType, TwoPiles, Bolster and manual-move trigger edge cases unchanged | ? | PR #2036 | 2026-12-20 |
| open | Selectors | cast record keeps only altCostPaid: prowled, surged, spectacle, sneaked, CastSa Spell.Mayhem/Warp; exploited, SecondSpellCastThisTurn, Adventure selectors, CostsHybridMana/CostsPhyrexianMana, ManaCostPartialBlue, webSlinged, copiedSpell/nonCopiedSpell, RedSource+YouCtrl | ? | PR #2038 | 2026-12-20 |
| open | Granted abilities | 50 faces with a refused granted static or replacement stay manual: hand-size, top-card, untap-other and CantSacrifice readers scan printed statics only; a granted static from an EffectZone$ Graveyard grantor is not expanded | ~50 | PR #2039 | 2026-12-20 |
| open | Combat | CantAttack attackedLastTurn (Giant Turtle), Condition ExtraTurn (Medomai), DefenderNotNearestToYouInChosenDirection (Pramikon); CantBlockBy MostProminentCreatureType/HighestValid; MustAttack Opponent.lifeEQX/NotedDefender; CanAttackIfHaste (Frenzied Saddlebrute) | ~8 | PR #2040 | 2026-12-20 |
| open | Continuous | Continuous Phases$ windows (Scotty, Zurgo), PresentCompare and PresentZone Library/Stack (Living Conundrum's Library), and IsPresent/Condition/CheckSVar selectors still unread (stickered, NotedName, Intensity, UnlockedDoors, YouRollThisTurn, EnduringStory) | ~10 | PR #2041 | 2026-12-20 |
| open | Replacements | Untap replacement with a counter body (Freyalise's Winds, Bewitching Leechcraft), EnduringStory untap gates (Bombur), Player qualifiers like EnchantedController.!isMonarch (Fall from Favor), untap-effect walk reads only plain IsPresent$ | ~6 | PR #2042 | 2026-12-20 |
| open | MayPlay statics | ValidSA Spell.Mutate/Bestow/Blitz/Warp casts (Brokkos, Sabin), effect-cost-only/condition/library pricing, flash-cost-only, MayPlayPlayer Player\|Exiler, Duration, MayPlaySnowIgnoreColor, AddKeyword, ActivationZone, zone Hand/Sideboard, EffectZone Command | ~25 | PR #2043 | 2026-12-20 |
| open | Trigger modes | BecomesPlotted, CaseSolved, Championed, ElementalBend, Enlisted, Evolved, Mentored, Trains, GiveGift (no action or event on the server) and NewGame (command-zone avatars) | ? | PR #2044 | 2026-12-20 |
| open | Effect statics | CantCrew in printed combined combat modes, CantBeActivated with an unremembered Activator, CantRegenerate gated on the Effect's source or remembered set; CantPhaseIn/CantPhaseOut, IgnoreHexproof/IgnoreShroud, CantTransform/CanAdapt/CantBecomeMonarch, Panharmonicon, AlternativeCost and UntapOtherPlayer hosted in an Effect | ? | PR #2045, #2080 | 2026-12-20 |
| open | ChangeZone | Counter Destination Battlefield (Desertion), battlefield-to-command (Hellkite Courser), ChangeZone Destination Library with positions beyond top/bottom or search-to-top (19 faces), ChangeZoneAll Destination Library with later library-reading links (Head Games), hand pick to graveyard (Song of Seasons) | ~25 | PR #2046 | 2026-12-20 |
| open | ChangeZone | exile-origin moves that change control, add counters, return face down or transform (Shelob, Shorecrasher Elemental), composite Defined$ out of exile (Remembered.<selector>, RememberedLKI), Graveyard,Exile picks not all IsRemembered, Sideboard,Exile picks, ChangeZoneAll from exile or command | ~25 | PR #2047 | 2026-12-20 |
| open | Replacements | damage redirects: DamageTarget Imprinted (Carom, Razia), redirects to You/EffectSource held by Effects (Vassal's Duty), chosen-source split shields (Shining Shoal), dynamic ShieldAmount/Y shields, Player.Chosen victims, damage to a card victim | ~15 | PR #2048 | 2026-12-20 |
| open | Selectors | ControllerControls<type> counts, cmcChosenEvenOdd, cmcEQChosen/powerEQChosen/toughnessEQChosen with an unbound chosen number, countersReceivedThisTurn, ValidSource Ability.numTargets, CastSa Spell.ManaSpent EQ0 | ? | PR #2049 | 2026-12-20 |
| open | Airbend | Airbend that targets a player or a card outside the battlefield/stack, Defined$ TriggeredTarget (Monk Gyatso), multi-target Airbend with fewer arrows; casting the airbent card is still moved to the stack and paid by hand | ~5 | PR #2050 | 2026-12-20 |
| open | Granted abilities | GainsAbilitiesLimitPerTurn, GainsTriggerAbsOf, GainTextOf/GainTextAbilities, GainsAbilitiesOfDefined RememberedLKI/ExiledWith, GainsAbilitiesOf selector forms naming links (ExiledWithSource, Imprinted, Remembered, TopLibrary) or other zones, ManaConversion on a gains line | ? | PR #2051 | 2026-12-20 |
| open | SetPower | CDA with ExcludeZone Battlefield (Grist), and SetPower/SetToughness beside RemoveCardTypes, AddColor, SetName or IsSolved selectors | ? | PR #2052 | 2026-12-20 |
| open | Player selectors | ChoosePlayer choices needing a later target or remembered set, Player.withLowestLife/NotedForHighest/ChosenCardController, ValidTgts player terms needing history (wasDealtDamageThisTurnBySource, attackedWithCreaturesThisTurn), trigger ValidCard player terms | ? | PR #2053 | 2026-12-20 |
| open | Selectors | hasManaAbility, hasNonManaActivatedAbility, hasAbility Activated.hasTapCost, Activated.!ManaAbility, Creature.withDoctor's companion | ? | PR #2055 | 2026-12-20 |
| open | Combat | AssignGroup (friend or foe, Khorvath's Fury), SwitchBlock in General Jarkeld's shape; Block does not re-judge block legality | ~3 | PR #2056 | 2026-12-20 |
| open | Effects | LookAt (4), UnlockDoor (4: choose, lock, undo), ActivateAbility (2), ReorderZone (2), MultiplePiles (1); CantChangeDayTime not checked; GainOwnership/ExchangeZone are ante-only and stay manual | ~13 | PR #2058 | 2026-12-20 |
| open | Effects | seven long-tail APIs (incl. BidLife, ChooseEvenOdd, ChangeX, ManaReflected) are read but have no resolve handler: the card is resolved by hand; BidLife remembered winner, ChangeX Value from trigger amounts, ManaReflected granted/static/trigger-mana forms | ~15 | PR #2059 | 2026-12-20 |
| open | Meld | the SetState handler does not run Meld: the pair is exiled and the melded face put into play by hand; SecondaryType/Tapped/Attacking are not applied; Unspecialize | ~10 | PR #2061 | 2026-12-20 |
| open | Combat | AttackVigilance (Johan), Creature.cmcEQChosen hidden-keyword statics, sector/direction state (Space Beleren, Teyo), AffectedZone Battlefield combat statics (Oracle en-Vec), MustAttack Opponent.lifeEQX, Cost$ X on a block cost | ~8 | PR #2062 | 2026-12-20 |
| open | Selectors | trigger-valid Spell.Aura/Ability.Backup, Clone/CopyPermanent Choices selectors, CanBeSacrificedBy, NameNotEnchantingEnchantedPlayer, OppProtect, hasAbility Activated.Exhaust | ? | PR #2064 | 2026-12-20 |
| open | Attach | Choices$ with sharesControllerWith/sharesCardTypeWith AttachedBy Targeted and Object$ Valid multi-object forms, Aura Graft moving the Aura first, another chooser (Kudzu), several arrows (Armory Automaton), ExchangeControl shapes (Juxtapose, Gilded Drake), Animate over a targeted player's permanents | ~12 | PR #2065 | 2026-12-20 |
| open | Turn structure | ControlPlayer (Mindslaver; 7 faces), ControlSpell (Aethersnatch, Commandeer; 6), EndOfTurn ConditionActivationLimit (Dragon Whelp), AddPhase AfterPhase End of Turn (Y'shtola Rhul); an inserted beginning phase repeats no automatic draw | ~17 | PR #2077 | 2026-12-20 |
| open | VillainousChoice | Davros Opponent.LostLifeThisTurn GE3, Midnight Crusader Shuttle branches, Missy ChaosEnsues/DamageSource, Sycorax Commander count:ValidHand, This Is How It Ends, The Valeyard AdditionalVillainousChoice, unknown Defined$ forms | ~7 | PR #2078 | 2026-12-20 |
| open | Continuous | SetName, RemoveNonManaAbilities, AddColor beside another layer, RemoveCardTypes/RemoveCreatureTypes on a line with P/T or a selector testing the removed type, RemoveKeyword with a keyword grant on one line, EffectZone Hand/Library hosts | ? | PR #2081 | 2026-12-20 |
| open | Trigger costs | trigger root Cost$ shapes refused: Mana<..\NumTimes>, X in mana, CollectEvidence, Forage, Behold<1/Dragon>, SubCounter<X/..>, RemoveAnyCounter, Sac<1/Card.TriggeredSources>, Exile<X/Creature.IsRemembered>, ExiledMoveToGrave | ? | PR #2084 | 2026-12-20 |
| open | Dig | Dig/DigUntil into Ante or PlanarDeck (shelved formats), FoundLibraryPosition other than 0, DigUntil NoneFoundDestination/NoneFoundLibraryPosition/NoMoveFound/ShuffleCondition (Tunnel Vision), Part in Friendship's Branch | ? | PR #2085 | 2026-12-20 |
| open | Selectors | sharesXWith Valid <selector> references, Imprinted/Remembered.ExiledWithSource, MostProminentCreatureTypeInLibrary, Count$ suffixes ($CardTypes, $GreatestCardPower...), SharesColorWith TopOfLibrary/TriggeredProduced/Convoked, AnyChosenColor, canProduceManaColor Colorless | ? | PR #2086 | 2026-12-20 |
| open | Durations | UntilEndOfCombatYourNextTurn on an Effect with a plain static, trigger or replacement; Clone/Animate/CopyPermanent UntilHostLeavesPlay, UntilUnattached, UntilTargetedUntaps | ? | PR #2090 | 2026-12-20 |
| open | Keyword costs | Crew X / Saddle X activation, non-mana Ward, Equip, Morph/Disguise turn-up and cumulative upkeep costs, Mobilize X, granted keyword cost forms (Continuous AddKeyword$) are paid by hand | ? | PR #2093 | 2026-12-20 |
| open | Debuff | Hammerheim AllSuffixKeywords walk, durations other than UntilEndOfTurn/UntilYourNextTurn/Permanent, player Defined$ forms, family spellings (Hexproof:Black, Forestwalk), printed 'prevent all damage' on Glittering Lion/Lynx | ? | PR #2094 | 2026-12-20 |
| open | Link conditions | condition:Remembered from another resolve (Spell Queller), Count$RememberedNumber (Megatron), Remembered across an ImmediateTrigger Execute chain (Gilgamesh, Surtland Flinger) | ~6 | PR #2095 | 2026-12-20 |
| open | Replacements | prevention shields: chosen-source with no ValidTarget or with remembered victims (Circle of Despair, Penance), NextN/ShieldAmount pools (Divine Deflection, Forcefield), chosen colour/type sources (Prismatic Strands), ValidCause, RelativeToSource, remembered-relative filters, Rock Hydra, Camel banding, Battletide Alchemist optional shield | ~30 | PR #2096 | 2026-12-20 |
| open | Granted keywords | granted cost keywords in zone grants are informational only: Improvise, Delve, Assist, Evoke, Ninjutsu, Blitz, Warp, Offspring, Freerunning, Web-slinging, Emerge, Storm, Rebound, Flashback, Dredge, Miracle are applied by hand; Deathtouch on a stack grant, Miracle:ManaCost:N (Aminatou), command-zone Flashback (Otaria) | ? | PR #2098 | 2026-12-20 |
| open | Branch | Branch over Remembered/Chosen/Targeted sets (Celestial Reunion, Gitrog), counts of counters an earlier link just added (Strixhaven Stadium), picks inside multi-mode Charm/GenericChoice chains after a change (Kolaghan's Command), picks after RepeatEach/CopyPermanent, RememberDiscarded, Sacrifice after RememberSacrificed (Invoke Despair) | ~25 | PR #2099 | 2026-12-20 |
| open | Alternative cost | static:AlternativeCost for activated abilities (equip, cycling, crew), ManaRestriction (Security Rhox), AlternativeCost from other cards' spells (Runeforge Champion), X alternative costs (Kentaro), Reveal/GainLife Player.Other/several-pick cost parts, SearchedLibrary/NumDamageThisTurn/YouCastThisGame counts, FromTopGrave | ~25 | PR #2100 | 2026-12-20 |

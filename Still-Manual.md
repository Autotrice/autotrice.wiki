# Still manual

Parts of recognised mechanics that the server does not automate yet: the player does them by hand. `docs/forge-coverage.md` counts these cards as enabled, so this page is where the leftovers are tracked and ranked (Plan rule 15).

Add a row with `bash C:/Users/Dan/projects/cockatrice-plans/manual-gap.sh "<Area>" "<what stays manual>" "<~faces or ?>" "<PR # or slice>"`. Close one with `manual-gap.sh --done "<what>" "<PR #>"`. Rank open rows by faces, the same way as coverage blockers.

| Status | Area | What stays manual | Faces | Source | Added |
|---|---|---|---|---|---|
| done #458 | Foretell | the {2} foretell payment is not charged (pay by hand) | ~55 | KW-FORETELL | 2026-12-07 |
| open | Foretell | SpellCast triggers do not fire for casts from exile | ? | KW-FORETELL | 2026-12-07 |
| open | Foretell | Foretold/ForetellAnyTurn/Mode$ Foretell trigger and MayPlay Foretold shapes | ~10 | KW-FORETELL | 2026-12-07 |
| open | Madness | discard as a cost or by cycling is not exiled for madness | ? | KW-MADNESS | 2026-12-07 |
| open | Madness | dragging a card to the graveyard by hand is not exiled for madness | ? | KW-MADNESS | 2026-12-07 |
| open | Madness | a second madness card in one discard goes to the graveyard (one question at a time) | ? | KW-MADNESS | 2026-12-07 |
| open | Madness | madness cast from exile does not fire whenever-you-cast triggers | ? | KW-MADNESS | 2026-12-07 |
| open | Cumulative upkeep | non-mana upkeep costs (PayLife, Discard) are paid by hand | ? | PR #422 | 2026-12-07 |
| open | Cumulative upkeep | upkeep costs with variables or other payers are paid by hand | ? | PR #422 | 2026-12-07 |
| open | SpellCast triggers | a spell cast from exile (cascade) does not offer its own cast trigger | ? | PR #421 | 2026-12-07 |
| done #450 | Station | Station N threshold abilities (becomes a creature, set P/T) are applied by hand | ? | KW-STATION | 2026-12-07 |
| open | Enters as a copy | ChoiceZone and graveyard copies are chosen and applied by hand | ~10 | PR #416 | 2026-12-07 |
| open | Enters as a copy | copy exceptions AddTriggers/AddAbilities/AddSVars/NewName/NonLegendary by hand | ? | PR #416 | 2026-12-07 |
| open | Crew | Crew X (variable crew power) is crewed by hand | ? | PR #411 | 2026-12-07 |
| open | Convoke | face-down or unscripted creatures are tapped for convoke by hand | ? | PR #415 | 2026-12-07 |
| open | Protection | protection with undecidable selector or source colours is not enforced | ? | PR #414 | 2026-12-07 |
| open | Dice and coins | RollDice with modifiers, result SVars or several dice is rolled by hand | ? | PR #398 | 2026-12-07 |
| open | Dice and coins | FlipCoin with FlipUntilYouLose, Amount or per-player flips by hand | ? | PR #398 | 2026-12-07 |
| open | Generic choice | AtRandom choices are rolled and applied by hand | ? | PR #395 | 2026-12-07 |
| open | Loyalty cost | X loyalty costs (SubCounter X) are paid by hand | ? | PR #385 | 2026-12-07 |
| open | Optional cost | optional pay-life casting cost (OptionalCost) is paid by hand | ? | PR #379 | 2026-12-07 |
| open | Phasing | PhaseIn/Phasing keyword activation and effect-created phase statics by hand | ? | PR #298 | 2026-12-07 |
| open | Copy spell | choosing new targets for a copy: redraw its arrows by hand | ? | PR #236 | 2026-12-07 |
| open | Gift | GiftAbility chains with targets are resolved by hand | ? | PR #347 | 2026-12-07 |
| open | Ward | Ward with a non-mana cost, and Ward against abilities, is paid by hand | ? | PR #149 | 2026-12-07 |
| open | Devour | Devour X and Devoured-count cards are counted by hand | ? | PR #305 | 2026-12-07 |
| open | Granted abilities | granted mana abilities with SubAbility or conditions are run by hand | ? | PR #301 | 2026-12-07 |
| open | Impulse play | MayPlay library-zone effect grants (effect-library) are tracked by hand (without-mana-cost/alt-cost parsed by #497; price paid by hand) | ? | PR #288 | 2026-12-07 |
| open | Panharmonicon | extra triggers for LifeGained/SpellCast/BecomesTarget/damage modes are by hand | ? | PR #372 | 2026-12-07 |
| open | Optional attack cost | IsPresent-gated costs and Exerted trigger are handled by hand | ? | PR #368 | 2026-12-07 |
| open | Land plays | AdjustLandPlays with dynamic amounts or conditions is tracked by hand | ? | PR #312 | 2026-12-07 |
| open | Reduce cost | Discard-as-cost for cost reductions is not auto-paid | ? | PR #344 | 2026-12-07 |
| done #447 | Unless cost | non-mana UnlessCost (PayLife, Discard, Sac, X) is paid by hand | ? | PR #134 | 2026-12-07 |
| open | Replacement damage | prevent-half, all-but-1 and X-amount damage shields are applied by hand | ? | PR #405 | 2026-12-07 |
| open | Player counters | rad counters and targeted-player PutCounter are added by hand | ? | PR #378 | 2026-12-07 |
| open | Alternative cost | tapXType and ManaRestriction alternative costs are paid by hand | ? | PR #208 | 2026-12-07 |
| open | Mana abilities | mana abilities with tapXType or discard costs are paid by hand | ? | PR #152 | 2026-12-07 |
| open | Monstrous | Adapt and BecomeRenowned trigger modes are offered by hand | ? | PR #228 | 2026-12-07 |
| open | Kicker | two-cost Kicker lines (Kicker:1:G) are paid and tracked by hand | ? | PR #150 | 2026-12-07 |
| open | TgtZone | Play.TgtZone, Clone.TgtZone and Effect.TgtZone shapes are moved by hand | ? | I-009 | 2026-12-07 |
| done #444 | Suspend | Upkeep trigger from exile (TriggerZones$ Exile watchers) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | RemoveCounter on a card in exile | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | Haste for a creature cast via suspend (needs a suspended flag) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | Hand ability timing (sorcery speed unless instant/flash) | ? | KW-SUSPEND | 2026-12-07 |
| done #444 | Suspend | K:Suspend expansion into hand ability + upkeep trigger | ? | KW-SUSPEND | 2026-12-07 |
| open | Modal spells | Modes chosen at cast: support still checked on every mode, so one unsupported mode makes the spell manual | ? | #383 (PR-WATCH) | 2026-12-07 |
| open | Ninjutsu | Commander ninjutsu (K:Commander ninjutsu, activated from the command zone) stays manual | ? | KW-NINJUTSU | 2026-12-07 |
| open | Ninjutsu | Declare-blockers-step timing is not enforced; the unblocked-attacker pick only needs blockers confirmed | ? | KW-NINJUTSU | 2026-12-07 |
| open | Ninjutsu | Activating with no unblocked attacker is not refused up front; payment fails at the pick | ? | KW-NINJUTSU | 2026-12-07 |
| open | Morph/Disguise | Disguise ward {2} on the face-down permanent is not offered (a Ward offer would name the hidden card) | ~90 | KW-MORPH | 2026-12-07 |
| done | Morph/Disguise | Webatrice has no Cast face down or Turn face up (pay cost) action | ~200 | webatrice#242 | 2026-12-07 |
| open | Morph/Disguise | Megamorph +1/+1 counter and Cloak stay manual (Manifest landed in #477) | ~35 | KW-MORPH | 2026-12-07 |
| open | Morph/Disguise | Morph costs that are not mana (Reveal, PayLife, Discard...) are paid and turned up by hand | ~30 | KW-MORPH | 2026-12-07 |
| open | Morph/Disguise | Cost changes (reducers/taxes) are not applied to a face-down spell's {3} | ? | KW-MORPH | 2026-12-07 |
| open | Pump | PumpAll NumAtt$/NumDef$ Double (double each creature's power) applied by hand | ? | #441 | 2026-12-07 |
| open | Pump Double | NumDef$ Double ignores toughness changes planned earlier in the same resolve (NumAtt$ counts them) | ? | #441 | 2026-12-07 |
| open | Pump Double | Double on a face-down subject (falls back to manual) | ? | #441 | 2026-12-07 |
| open | Unless costs | non-mana unless cost asked of a targeted/countered player (unless:cost under Targeted/TargetedController payer) | ~40 | unless-costs | 2026-12-07 |
| open | Unless costs | PayEnergy, Return, ExileFromGrave, AddCounter/SubCounter unless costs | ~60 | unless-costs | 2026-12-07 |
| open | Unless costs | X/ChosenNumber life, discard or sacrifice amounts and mixed mana+part unless costs | ~30 | unless-costs | 2026-12-07 |
| open | Unless costs | Ward with a non-mana cost (life, discard, sacrifice) | ~25 | unless-costs | 2026-12-07 |
| done #499 | Attach | DB$ Attach with Choices$ (player picks the host from a list) | ~22 | ATTACH-NONSPELL | 2026-12-07 |
| done #493 | Attach | DB$ Attach with TargetMin/TargetMax (optional or multiple hosts) | ~16 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | tokens created attached (AttachedTo on Token/ChangeZone) | ~80 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | DB$ Attach naming a host by Defined$ while also targeting (Defined + ValidTgts), several hosts, player hosts/curses, Move$ | ~15 | ATTACH-NONSPELL | 2026-12-07 |
| open | Attach | an Aura or other attacher whose host legality the server can't read (non-Equipment, non-Fortification, unparsed Enchant) | ? | ATTACH-NONSPELL | 2026-12-07 |
| open | Link conditions | gates behind an earlier board change (apply-time evaluation) | ~56 | CONDITION-GATE | 2026-12-07 |
| open | Link conditions | ConditionDefined RememberedLKI/Sacrificed/TriggeredCardLKICopy and ConditionZone off-battlefield | ~150 | CONDITION-GATE | 2026-12-07 |
| open | Link conditions | Effect/ChangeZone/Draw gates with unsupported selectors | ~200 | CONDITION-GATE | 2026-12-07 |
| open | Suspend | K:Suspend:X (not expanded) | ~5 | #444 | 2026-12-07 |
| open | Suspend | Last time counter removed outside the upkeep trigger casts nothing (needs CounterRemoved trigger mode) | ? | #444 | 2026-12-07 |
| open | Suspend | Greater Gargadon suspended gate (no suspended property, no PresentZone Exile) | ~1 | #444 | 2026-12-07 |
| open | Suspend | Suspend as a special action without the stack (CR 116.2f) | ? | #444 | 2026-12-07 |
| open | Attach | a Defined$ host (e.g. TriggeredCardLKICopy) that left the battlefield before the attach resolves: refused | ? | ATTACH-NONSPELL | 2026-12-07 |
| open | Copy/Populate | populate whose token copy attacks (TokenAttacking$) | 1 | POPULATE | 2026-12-07 |
| open | Copy/Populate | populate whose copy gains keywords and is sacrificed at end of turn (PumpKeywords$/AtEOT$) | 1 | POPULATE | 2026-12-07 |
| open | Copy/Populate | populate when a creature token you control is scriptless, face down, in another face or a copy with exceptions (whole populate stays manual) | ? | POPULATE | 2026-12-07 |
| open | ChangeZoneAll | targeted player with a battlefield origin (River's Rebuke, Hurkyl's Recall) | ~10 | STAPLES-1 | 2026-12-07 |
| open | ChangeZoneAll | optional player target (TargetMin 0) or library destination (Endurance); card targets | ~15 | STAPLES-1 | 2026-12-07 |
| open | Delayed triggers | DelayedTrigger on an A: line (AB$/SP$ DelayedTrigger, e.g. Graceful Reprieve, Adarkar Valkyrie): delayed:ability-line | ~30 | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | Delayed ChangesZone with ValidCard Card.Self / StrictlySelf / EnchantedBy (Animate Dead family): delayed:ChangesZone.ValidCard | ~9 | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | Delayed ChangesZone from a zone other than the battlefield (Origin Graveyard/Exile/Any, e.g. Jailbreak): delayed:ChangesZone.Origin | ? | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | Delayed ChangesZone chains that read TriggeredCard to move the dead card (Cryptek, Melira): defined:ChangeZone.TriggeredCard | ~5 | DELAYED-TRIGGER | 2026-12-07 |
| open | Delayed triggers | RememberObjects forms the delayed spec cannot read (Targeted.YouDontCtrl, TriggeredNewCardLKICopy) | ~3 | DELAYED-TRIGGER | 2026-12-07 |
| open | Play | Play from a library or exile pool (Valid$ without IsRemembered, ValidZone$ Library/Exile) | ? | REMEMBERED-PLAY | 2026-12-07 |
| open | Play | ValidSA$ cmcLEY/cmcLEZ selectors (Glamdring, Press the Enemy) | 2 | REMEMBERED-PLAY | 2026-12-07 |
| open | Station | Station-gated AddTrigger/AddAbility/AddStaticAbility grants are applied by hand | ~15 | SET-PT-STATION | 2026-12-07 |
| open | SetPower | Set P/T statics combined with SetColor, RemoveAllAbilities or AffectedX amounts, and Effect-created Set statics, are applied by hand | ? | SET-PT-STATION | 2026-12-07 |
| done #462 | Counter replacements | One-more-counter lines limited to counters you put (ValidSource$ You \| ValidObject$): Doc Samson, Lae'zel | ~2 | REPLACE-QW | 2026-12-07 |
| done #462 | Counter replacements | One more counter on players (ValidPlayer$ You counter lines): Winding Constrictor, Lae'zel | ~2 | REPLACE-QW | 2026-12-07 |
| open | Enters tapped | Behold unless-cost (enters tapped unless you behold a card): Theorist's Sanctum | ~1 | REPLACE-QW | 2026-12-07 |
| open | Counters | finality counter: a creature with one that would die is not exiled instead (returned-with-finality cards place the counter only) | ? | CHANGEZONE-V2 | 2026-12-07 |
| open | etbCounter | Convoked$Amount, Count$Compare, ExactManaCostGraveyard, ValidExile ExiledWithSource, PlayerCount*, ThisTurnCast, CheckSVar Mod/OtherRedCast counts and conditions | ~20 | K-TAIL | 2026-12-07 |
| open | Mana spent at cast | Converge/Adamant/CastTotalManaSpent on a cast moved to the stack without Command_PayCost (spend unknown) | ? | K-TAIL | 2026-12-07 |
| open | ETBReplacement | etbcopy params (copy_spec owned by #445) | 34 | K-TAIL | 2026-12-07 |
| open | Class | level-up triggers need a server_trigger_offers trigger | 22 | K-TAIL | 2026-12-07 |
| open | Equip | Equip:N:Flavor Name lines read as a selector | 7 | K-TAIL | 2026-12-07 |
| open | Bolster | bolster when a candidate creature's P/T has a static the server can't work out, an unreadable toughness, or an unknown creature match (refused, bolster by hand) | ? | BOLSTER | 2026-12-07 |
| open | Bolster | Bolster$ with RememberCards$ or with a subject param (Defined$/ValidTgts$/Choices$) | ~1 | BOLSTER | 2026-12-07 |
| open | Triggered LKI | Defined$ TriggeredPlayer for Discard and DealDamage (TriggeredTarget on DamageDone done in #492/#498) | ~55 | LKI-TRIGGERED | 2026-12-07 |
| open | Triggered LKI | ValidTgts ControlledBy TriggeredDefendingPlayer selector (ControlledBy TriggeredTarget done in #498) | ~56 | LKI-TRIGGERED | 2026-12-07 |
| open | Triggered LKI | TriggeredNewCard from Sacrificed triggers and exile-origin returns | ? | LKI-TRIGGERED | 2026-12-07 |
| open | Triggered LKI | ConditionDefined TriggeredNewCard / TriggeredAttacker | ? | LKI-TRIGGERED | 2026-12-07 |
| open | Targeting | Spell with TargetMin$ 0 and no arrow refuses to resolve (Baral's Expertise with no bounce target) | ? | REMEMBERED-PLAY | 2026-12-07 |
| open | Attach | CantAttach ValidCardToTarget$ (Auras cast at a permanent, e.g. Guardian Beast) stays manual when its Target$ matches | 1 | CANTATTACH | 2026-12-07 |
| open | Attach | CantAttach statics whose selector answers Unknown (type tests while a type-changing static is out) leave the attach to the player | ? | CANTATTACH | 2026-12-07 |
| open | Foretell | {2} foretell payment when the pool can pay it more than one way (pay by hand; advisory notice) | ? | #458 | 2026-12-07 |
| open | Foretell | {2} foretell payment while a foretelling cost changer is out (Ranar, Cosmos Charger, Niko Defies Destiny; pay by hand) | ~3 | #458 | 2026-12-07 |
| open | Partner with | Partner with ETB tutor (target player may search for the named partner) is not automated and coverage gives no blocker for it: Pir, Imaginative Rascal and other Partner-with pairs | ~52 | REPLACE-QW-2 | 2026-12-07 |
| open | Counter replacements | One-more/double counter lines are not applied to proliferate or to -1/-1 and poison counters from infect/wither damage (only PutCounter, ETB counters, PW loyalty, devour, explore, multiply) | ? | REPLACE-QW-2 | 2026-12-07 |
| open | Mana | TapsForMana reflected bonus when the tap produced 2+ kinds of mana (player picks) | ? | MANA-QW | 2026-12-07 |
| open | Triggers | Werewolf last-turn spell count ignores spells cast from graveyard/exile | ? | TRIGGER-GATES-2 | 2026-12-07 |
| open | Player protection | A player with protection from everything can't be enchanted, and the Pump isn't blocked by it for other actors; targeting a protected player by an opponent's spell isn't refused (only damage is prevented) | ~12 | STAPLES-2 | 2026-12-07 |
| open | Effects | Connive (draw, discard, +1/+1 counter if nonland discarded) | 35 | API-SMALL-1 | 2026-12-07 |
| open | Effects | Fog and Goad state is not shown to a reconnecting client (fillRulesGameState in server_game.cpp) | ? | API-SMALL-1 | 2026-12-07 |
| open | Effects | Debuff of keywords read through facts.keywords selectors (not combatKeywordsOf), Indestructible/Hexproof | ? | API-SMALL-1 | 2026-12-07 |
| open | triggers | CounterAddedOnce ValidSource$ (what put the counters) | 13 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | triggers | LandPlayed Static$ (land-play statics) and ValidSA$ | 15 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | triggers | Scry/Surveil limits and gates (ActivationLimit, FirstTime, ToBottom) | 8 | TRIGGER-MODES-3 coverage dump | 2026-12-07 |
| open | SacrificeAll | Defined$ Targeted/Remembered/Triggered/ChosenCard forms and Controller$ TriggeredPlayer/OriginalHostController stay manual | ~15 | SACRIFICE-PARAMS | 2026-12-07 |
| open | Seek | Zone Battlefield/Library MakeCard, Seek from another player's library, Seek count expressions beyond X, multi-selector Types$ | ? | SEEK-MAKECARD | 2026-12-07 |
| open | MakeCard | DefinedName$ / Name$ ChosenName, Spellbook$, Booster$, RememberMade$, TokenCard$, ImprintFound$, Zone Battlefield/Library | ? | SEEK-MAKECARD | 2026-12-07 |
| open | ChangeZone | WithCounters on graveyard ChangeType picks (LeaveRememberedEffect) and library searches | ? | CHANGEZONE-V3 | 2026-12-07 |
| open | ChangeZone | LibraryPosition 1 (second from top) for spells on the stack | ? | CHANGEZONE-V3 | 2026-12-07 |
| open | AddPhase | extra combat/main phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| open | SkipPhase | skipped phases stay manual | 11 | EXTRA-TURNS | 2026-12-07 |
| open | ExtraTurnDelayedTrigger$ | delayed extra-turn triggers stay manual | few | EXTRA-TURNS | 2026-12-07 |
| open | SkipUntap$ | skip-untap stays manual | few | EXTRA-TURNS | 2026-12-07 |
| open | Extra-turn queue UI | no client event or notice for the queue | 0 | EXTRA-TURNS | 2026-12-07 |
| open | Dig | Choser$ Targeted: the target player chooses instead of the caster | ~8 | DIG-PARAMS | 2026-12-07 |
| open | Dig | Attacking$: Dig puts the creature onto the battlefield attacking | ~7 | DIG-PARAMS | 2026-12-07 |
| open | Dig | DigNum count shapes count_expr can't read (ThisTurnEntered, Bargained, CardTypes, TargetedPlayer$CardsInLibrary/HalfUp, ...) | ~28 (12 sole) | DIG-PARAMS -> EXPR-AMOUNTS | 2026-12-07 |
| open | Dig | WithMayLook: looking at the face-down exiled cards after the Dig resolves (shown once at exile; later via manual peek / MayLookAt static) | ? | DIG-PARAMS -> MAYLOOKAT-TOPLIB | 2026-12-07 |
| open | Dig | Targeted Dig putting another player's cards into a hand or onto the battlefield (refused at resolve) | ~0 | DIG-PARAMS | 2026-12-07 |
| open | Pump | Duration$ Perpetual, UntilEndOfCombat, UntilHostLeavesPlayOrEOT, UntilUntaps, AsLongAsControl/InPlay, UntilYourNextUpkeep: apply and end the pump by hand | ~95 | PUMP-PARAMS | 2026-12-07 |
| open | Pump | KWChoice$ offering a keyword the server can't grant (Fear, landwalk, protection...): choose and apply by hand | ? | PUMP-PARAMS | 2026-12-07 |
| open | Pump | Shroud or Hexproof granted to a player (Defined$ You or the player part of a combined Defined): the player's keyword is a manual note | ? | PUMP-PARAMS | 2026-12-07 |
| open | MayLookAt top of library | Look-only (MayLookAt You) cards: casting/playing from the top stays by hand unless reveal is turned on; server_play_permissions needs a public top card | ~14 | MAYLOOKAT-TOPLIB | 2026-12-07 |
| open | MayLookAt top of library | Desktop client has no look-at-top zone property; it shows a private look-at as reveal (player_event_handler) | ? | MAYLOOKAT-TOPLIB | 2026-12-07 |
| open | Earthbend | Earthbend keyword (implicit target land + return-on-death state) | ~23 | MANIFEST-FAMILY | 2026-12-07 |
| open | Manifest | flip a manifested non-morph creature for its mana cost | ? | MANIFEST-FAMILY | 2026-12-07 |
| open | Manifest | RememberManifested / Defined / DefinedPlayer / ValidTgts shapes of Manifest | ? | MANIFEST-FAMILY | 2026-12-07 |
| open | Incubate | Times and computed Amount on Incubate | ? | MANIFEST-FAMILY | 2026-12-07 |
| open | Combat | MustBlock with Choices$/Chooser$ (an opponent picks the creature that must block): the players pick it by hand | ~5 | COMBAT-REQS | 2026-12-07 |
| open | Combat | MustBlock requirement checks flying/reach only; other evasion (menace, shadow, landwalk, protection) is left to the players | ~0 | COMBAT-REQS | 2026-12-07 |
| open | Combat | MustBlock with several attackers and no BlockAllDefined$ True (block one of them): the players pick which | ~2 | COMBAT-REQS | 2026-12-07 |
| open | Combat | CantBlockBy residual shapes (CheckSVar conditions, EnchantedBy/noName/cmcEven selectors) stay unchecked (DefenderCtrl done in #490) | ~21 | COMBAT-REQS | 2026-12-07 |
| open | Vote | StoreVoteNum$ (vote counts) | ~9 | MINIGAMES | 2026-12-07 |
| open | Vote | Secretly$ / VoteCard / player votes | ~9 | MINIGAMES | 2026-12-07 |
| open | Vote | Vote Defined$ other than Player; extra-vote statics (Tivadar-style) | ~9 | MINIGAMES | 2026-12-07 |
| open | Repeat | conditional repeats (RepeatCheckSVar/RepeatPresent/RepeatOptional/RepeatDefined) re-measure the board after each pass | ~40 | ALTER-REPEAT | 2026-12-07 |
| open | Repeat | a Repeat link with its own targets, or a count from trigger values (TriggerCount) | ~8 | ALTER-REPEAT | 2026-12-07 |
| open | AlterAttribute | Suspected/Saddled/Prepared/Commander/Plotted attribute flags not started | ~36 | ALTER-REPEAT | 2026-12-07 |
| open | Divided counters | PutCounter divided via Choices$/ChoiceAmount (no targets), RemovePhase$, and X-sized DividedAsYouChoose on other APIs (PreventDamage, DealDamage expr) | ~35 | FIGHT-DIVIDED | 2026-12-07 |
| open | Fight | Defined$ ParentTarget with no earlier targeted link is not detected by the audit (the resolve refuses it at play time); TriggeredTarget forms unchanged | ? | FIGHT-DIVIDED | 2026-12-07 |
| open | Reveal/Look | Reveal (cards from hand: RevealValid/RevealDefined/AnyNumber/Random) is not automated | 23 | REVEAL-LOOK | 2026-12-07 |
| open | Reveal/Look | RevealHand with Optional, ImprintRevealed, RememberRevealedPlayer, RememberTargets, UnlessCost | ~10 | REVEAL-LOOK | 2026-12-07 |
| open | Reveal/Look | RearrangeTopOfLibrary with RearrangePlayer (another player rearranges) | 1 | REVEAL-LOOK | 2026-12-07 |
| open | Aura | Auras put onto the battlefield without being cast (choose host on ETB) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| open | Aura | Enchant-player Curses (attach:player / attach:curse) are attached by hand | ? | AURA-ATTACH | 2026-12-07 |
| open | Aura | Aura swap / moving an Aura (Attach Move, Aura Graft shapes) stays manual | 6 | AURA-ATTACH | 2026-12-07 |
| open | Reveal | Reveal Random$ (random hand card), RevealDefined$ (reveal Remembered/Self/Chosen cards), RevealAllValid$ (target player's matching cards, look + choose follow-up) | ~30 | REVEAL-FROM-HAND | 2026-12-07 |
| open | Reveal | Reveal Optional with OptionalDecider, RevealToAll/RevealTitle/PlayerTurn/BecomeStartingPlayer (pregame reveals) | ~3 | REVEAL-FROM-HAND | 2026-12-07 |
| open | Damage | ReplaceDyingDefined other Defined forms; DamageDone.Prevent leftovers; DamageSource non-Self forms; manual (non-automated) moves ignore the exile-instead-of-dying mark | ~40 | DAMAGE-PARAMS | 2026-12-07 |
| open | AlterAttribute | Suspected: un-suspecting (Activate$ False) and Defined$ Valid ...IsSuspected selectors | ~4 | ALTER-ATTRIBUTE | 2026-12-07 |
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
| open | Tokens | A token created attached (token AttachedTo$ Targeted/Remembered/Self); blocked: needs server_card_effects.cpp CreateTokens hunks owned by #483/#488 | ~41 (8 sole) | ATTACH-PARAMS | 2026-12-07 |
| open | Triggers | Defined$ TriggeredTarget outside DamageDone (e.g. spell-target and BecomesTarget triggers); damage to a permanent names no player (card-valued DamageDone TriggeredTarget done in #498) | ? | DISCARD-TRIGGERED | 2026-12-07 |
| done #498 | Valid selectors | ControlledBy TriggeredTarget in Valid$ filters (damage-trigger target's controller) | 23 | DISCARD-TRIGGERED | 2026-12-07 |
| done #498 | Triggers | Defined$ TriggeredTargetLKICopy / TriggeredTarget as a card (Destroy etc.) | 26 | DISCARD-TRIGGERED | 2026-12-07 |
| open | Clash | trigger:Clashed (Mode$ Clashed triggers after a clash) and Clash with RememberClasher or more than one WinSubAbility shape | ~4 | MINIGAMES-2 | 2026-12-07 |
| open | Damage | DamageDone.Prevent shapes needing combat relations (blockingSource, blockedBySource, attackersBandedWith), enchanted source, withFirst Strike, ValidCause/IsPresent, CheckSVar count | ~14 | DAMAGE-PARAMS-2 | 2026-12-07 |
| open | Damage | param:DealDamage.DamageSource non-Self: Targeted on the same link (target deals damage to itself), TriggeredAttacker(LKICopy), Enchanted, Imprinted, ChosenCard; needs server_card_effects.cpp arm changes | ~13 | DAMAGE-PARAMS-2 | 2026-12-07 |
| open | TwoPiles | TwoPiles with FaceDown, Zone$ (non-library piles), DefinedCards$ Targeted, RememberChosen (the piles stay by hand) | ~20 | MINIGAMES-2 | 2026-12-07 |
| open | ReduceCost amount X | Devotion, multi-zone (Exile/Hand/Library) counts, StartingPlayer, CommanderCastFromCommandZone, DifferentCardNames, CreatureType, modified, canProduceManaColor counts in cost amounts | ~28 | REDUCECOST-X | 2026-12-07 |
| open | MayPlay statics | MayPlayLimit (once per turn) permissions; need per-turn use state | ~59 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | MayPlay statics | AffectedZone Hand, ValidSA (Blitz/Warp/Sneak/Mutate/Bestow), EffectZone Command, MayPlayDontGrantZonePermissions, MayPlayPlayer, ValidAfterStack | ~60 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | MayPlay statics | MayPlay price words are read but the cost itself (free cast, alt cost, any-type mana) is paid by hand | ~110 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | MayPlay statics | Effect-hosted MayPlay with ExiledWithSource / IsImprinted / ChosenCard / remembered selectors and MayLookAt on private tops | ~80 | MAYPLAY-STATICS-2 | 2026-12-07 |
| open | Triggered target | TriggeredTarget on triggers other than DamageDone (BecomesTarget, ChangesZone, Attached) | ~10 | TRIGGERED-TARGET-2 | 2026-12-07 |
| open | Triggered target | ControlledBy TriggeredTarget in handlers with their own fact building (ChangeZone/GainControl pickers); OwnedBy TriggeredTarget | ~10 | TRIGGERED-TARGET-2 | 2026-12-07 |
| open | Attach | Choices$ with another chooser (Chooser$ TriggeredCardController): the controller of the triggering card picks | 2 | ATTACH-CHOICES | 2026-12-07 |
| open | Attach | Choices$ / Move$ whose ValidTgts or Choices use AttachedTo or Targeted-relative selectors (move an Aura, same controller as the target) | 5 | ATTACH-CHOICES | 2026-12-07 |
| open | Attach | Player hosts (Choices$ Player / Opponent, PlayerChoices$, Curses) | 4 | ATTACH-CHOICES | 2026-12-07 |
| open | Attach | RememberAttached$ True (the attached card is not remembered for later links) | 7 | ATTACH-CHOICES | 2026-12-07 |
| open | Replacements | Global 'others enter tapped' (Kismet, Authority of the Consuls, Blind Obedience, Archon of Emeria): needs a Server_Game::applyEnterReplacements hook, parked while server_game.cpp has 5 open PRs | ~13 | #500 REPLACE-MOVED | 2026-12-07 |
| open | Replacements | Conditional 'doesn't untap' (IsPresent, CheckSVar, attackedLastTurn, ChosenType, monarch): needs effect_support.cpp, held by #488/#494/#498 | ~9 | #500 REPLACE-MOVED | 2026-12-07 |
| open | Replacements | Moved-to-exile redirects with a SubAbility (Ravenous Slime, Kalitas, Head of the Hunt, Nemata) or an Other selector (Void Maw) | ~8 | #500 REPLACE-MOVED | 2026-12-07 |
| open | Destroy | targeted Destroy RememberDestroyed (remember the destroyed card for later links) | 11 | DESTROY-REMEMBER | 2026-12-07 |
| open | Scry | ScryNum from a trigger/target-dependent or unsupported Count expression | ? | DESTROY-REMEMBER | 2026-12-07 |
| open | Continuous | Continuous.CanBlockAmount (can block an additional N creatures) stays manual; server_combat_restrictions.cpp held by #490 | ~20 | CONT-GRANTS-3 | 2026-12-07 |
| open | Damage | Defined$ Targeted on Draw, Discard, Sacrifice, Mill (the same earlier-target form, not read there); LoseLife/DealDamage Targeted that names a card for a life effect, ParentTarget, TargetedOwner/TargetedPlayer forms | ~70 | LOSELIFE-TARGETED | 2026-12-07 |
| open | Venture | 704.5t dungeon completion SBA and "completed a dungeon" conditions (DungeonCompleted) stay manual | ~17 | PR #484 | 2026-12-07 |
| open | Venture | targeted dungeon rooms (Mad Mage, Phandelver, Undercity target lists) and Undercity/Initiative-only dungeons are resolved/entered by hand | ~45 | PR #484 | 2026-12-07 |
| open | Venture | CantVenture and Venture for other players (Defined$ other than You) stay manual | ~1 | PR #484 | 2026-12-07 |
| open | Counters | keyword counters (Flying, Lifelink, Deathtouch, Indestructible, ...) do not grant keywords (and WithCounters keyword counters on graveyard returns are refused) | ~94 | PR #455 | 2026-12-07 |
| open | Aura | Aura spells with only K:Enchant: resolve onto the battlefield unattached and are attached by hand (CantAttach does not run on resolve) | ~1268 | PR #459 | 2026-12-07 |
| open | Combat | MustBlock ValidTgts$ with Creature.DefenderCtrl (e.g. Avalanche Tusker attack triggers) stays manual | ~3 | PR #479 | 2026-12-07 |
| open | Triggers | DamageDoneOnce card-valued TriggeredTarget and ControlledBy Spawner>TriggeredTarget stay manual | ? | PR #498 | 2026-12-07 |
| open | Triggers | TriggerCount$DamageAmount on DamageDoneOnce triggers (total batched damage is not recorded) | ~45 | PR #472 | 2026-12-07 |
| open | Crew | Mode$ Crewed triggers ("whenever this crews a Vehicle") do not fire (only Taps fires) and unknown-power (*) creatures cannot crew | ~7 | PR #427 | 2026-12-07 |
| open | SetPower | two SetPower/SetToughness statics setting the same side to different numbers make P/T uncertain/manual (no timestamp order) | ? | PR #450 | 2026-12-07 |
| open | Replacement | Command-zone damage replacement lines, Hellbent/Chosen/Remembered conditions, and ReplaceToken \| Type$ AddToken lines (Academy Manufactor, Chatterfang) stay manual | ~37 | PR #405 | 2026-12-07 |
| open | Copy spell | copies of permanent spells on the stack resolve onto the battlefield by hand | ? | PR #236 | 2026-12-07 |
| open | Enters as a copy | SetColor, IntoPlayTapped, Duration, SubAbility, RememberCloneOrigin, computed SetPower (X), Defined/CloneTarget stay manual, and added keywords are not seen by targeting/SBA | ~19 | PR #416 | 2026-12-07 |
| open | Attach | DB$ Attach with multiple/computed TargetMax$ (e.g. Armory Automaton) and Object$ + Defined$ together on Choices$ stay manual | ~2 | PR #493 / #499 | 2026-12-07 |
| open | Planeswalker | damage to planeswalkers (loyalty loss) and 0-loyalty graveyard SBA stay manual | ? | PR #204 | 2026-12-07 |
| open | Modal spells | SpellCast triggers fire before cast-time Charm mode prompt completes, and modes-at-cast only probes single-SP Charm spells | ? | PR #383 | 2026-12-07 |
| open | ChangeZone | WithCounters on Defined$/Remembered returns, comma type lists (Perennation), and X amounts stay manual | ~5 | PR #455 | 2026-12-07 |

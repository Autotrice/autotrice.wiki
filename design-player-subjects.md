# Design: PLAYER-SUBJECTS (one resolver for player-valued `Defined$` and player `ValidTgts$`)

Written 2026-12-06. Design only; nothing claimed or started. Source read at `commander/commander-rules` 4d35d7742 with
`git show`. `R/` = `libcockatrice_rules/libcockatrice/rules/`, `G/` = `libcockatrice_network/.../server/remote/game/`.
Weights are from `deck-audit-cards.tsv` (generated at 9f4e677c3, so stale: re-run the audit driver before S2 and
re-check the order; some Triggered* forms may already pass). **guess** = not checked. Forge meanings of each form
must be checked against `AbilityUtils.getDefinedPlayers` in the Forge checkout before a slice supports it.

## 1. What exists today

- Support check: `R/script_support.cpp:140 supportedDefinedPlayers()` is `{You, Player, Player.Opponent, Opponent}`;
  `:146 definedPlayerSupported(who, TriggerScope)` adds the remembered player of a RepeatEach and four `Triggered*`
  names gated by `TriggerScope` booleans (`R/script_support.h`); the `playerSupported` lambda at `:265` adds
  `TargetedController`. `:124 takesDefinedCards(api)` decides per API whether `Defined$` means cards or players.
- Resolve: one lambda, `G/server_card_effects.cpp:1037 definedPlayers`, handed to handlers as
  `EffectPlanContext::definedPlayers` (`G/effect_handler.h:103`) and `ResolveArms::definedPlayers`
  (`G/effects/resolve_arms.h:109`). Two hazards in it: (a) any string it doesn't know falls through to "every
  opponent"; (b) `TriggeredPlayer`, `TriggeredCardController` and `TriggeredActivator` all read the one
  `getOfferedEventPlayer()` field, so they can't differ.
- Targets: `R/target_spec.h TargetSpec::Players {None, Any, OpponentsOnly}`; other player terms are unsupported.
  The target itself is `EffectPlanContext::targetPlayer` / `targetController`.
- Ad hoc per handler: "targeted ? target.player : definedPlayers(defined)" is repeated at
  `server_card_effects.cpp:2233-2299` (Draw, Mill and neighbours), `:2496` (`ValidPlayers$`), `:2586`,
  `G/effects/discard_sacrifice_arm.cpp:79`, `life_end_handler.cpp:173`, `library_look_handler.cpp:349`;
  `DefinedPlayer$` is string-compared in `library_search_handler.cpp:255-265`, `server_card_effects.cpp:1361` and
  `script_support.cpp:707`; token owner has its own flags (`ownerIsTargetedController`, `token-owner:*` reasons).
- Card-side model to copy: `R/defined_spec.h DefinedSpec` + `G/defined_resolver.h definedresolver::resolveCards`.

## 2. Proposal

Rules lib, `R/player_spec.{h,cpp}` (parser slice):

```cpp
struct PlayerScope {            // what the link has available; replaces the lambda's ad-hoc arguments
    TriggerScope trigger;       // which TriggerEventRecord fields the trigger mode fills
    bool hasTarget = false;     // this link or a parent link has ValidTgts$
    bool playerChosen = false;  // a ChoosePlayer ran earlier in the chain
    bool inRepeatEach = false;  // RepeatEach iteration player is set
};
struct PlayerSpec {
    enum Kind { Unsupported, You, Each, Opponents,
                Targeted,            // Targeted / TargetedPlayer / ParentTarget / ThisTargetedPlayer: the targeted player
                TargetedController, TargetedOwner,
                TriggeredPlayer, TriggeredActivator, TriggeredCardController, TriggeredCardOwner,
                TriggeredDefendingPlayer, TriggeredAttackerController, TriggeredTarget,
                ChosenPlayer, RememberedPlayer,   // Player.IsRemembered and the RepeatEach form
                RememberedController, RememberedOwner, EnchantedController,
                Selector,            // Player.<quals> the PlayerSelector can read (Player.Other, Player.Opponent...)
                Combined };          // "A & B" (TargetedAndYou parses as Targeted & You)
    Kind kind = Unsupported;
    QString form;
    QList<PlayerSpec> parts;
    static PlayerSpec parse(const QString &value);
    QStringList reasons(const QString &api, const QString &param, const PlayerScope &) const; // defined:<api>.<form>
    bool needsTarget() const; bool needsChosen() const; bool usesTriggered() const;
};
```

`reasons()` keeps today's reason strings (`defined:<api>.<form>`, `param:<api>.DefinedPlayer`, `token-owner:<form>`)
so coverage diffs are comparable. `definedPlayerSupported` becomes a thin wrapper and is deleted in S2.

Server, in `G/defined_resolver.{h,cpp}` beside `resolveCards`:

```cpp
/// Players @p spec names, in turn order from the active player (CR 101.4), conceded players dropped.
/// Returns a refusal reason (nothing changed) or empty. An unknown form is a refusal, never "opponents".
QString resolvePlayers(const rules::PlayerSpec &, const EffectPlanContext &, QList<Server_Player *> &out);
/// The players a link acts on: its player target when it has ValidTgts$, else Defined$ (default per API, usually You).
QString subjectPlayers(const rules::ScriptAbility &link, const EffectPlanContext &, QList<Server_Player *> &out);
/// One player-valued param (DefinedPlayer$, Chooser$, TokenOwner$, UnlessPayer$, ValidPlayers$): must name exactly one
/// player when @p single, else refusal.
QString paramPlayers(const rules::ScriptAbility &link, const QString &param, bool single,
                     const EffectPlanContext &, QList<Server_Player *> &out);
```

`EffectPlanContext` gains `chosenPlayer` and `repeatPlayer` (today captured locals of the lambda) so the resolver is a
free function; `definedPlayers` stays as a one-line shim until the last handler is migrated, then goes. Each
`Triggered*` kind reads its own `TriggerEventRecord` field (`player`, `owner`, plus new `activator`,
`defendingPlayer`, `targetPlayer` ids where a trigger mode supplies them), and `TriggerScope` gets the matching flags.

Player targets: `TargetSpec::Players` becomes a `PlayerSelector` (`Player`, `Opponent`, `Player.Opponent`,
`Player.Other`, `Player.You` **guess**) evaluated against (candidate, caster); target highlighting and
`Command_ResolveCard` validation read the same selector. A term it can't read stays in `unsupported`, as today.

## 3. Slices (ordered by cards unlocked; family w275 on 167 cards, family-sole 32 cards w53)

| Slice | What | Unlocks (deck w, sole) | Test targets |
|---|---|---|---|
| S1 | `PlayerSpec` parser; `resolvePlayers` replaces the lambda body; unknown form refuses. Behaviour-neutral | none (removes hazard a) | new `tests/rules/player_spec_test.cpp`, `defined_resolver_test`, `player_order_test` |
| S2 | Trigger-event players for every player API: separate record fields, `TriggeredActivator` beyond SpellCast (TapsForMana, ability activation), `TriggeredDefendingPlayer`, `TriggeredAttackerController`, `Phase.CheckDefinedPlayer` | `DealDamage.TriggeredActivator` w17 **s16**, `LoseLife.TriggeredCardController` w7 s7, `Draw`/`DealDamage.TriggeredPlayer` w12, `CheckDefinedPlayer` w4 s4, others w~12: about w52, sole w~30 | trigger offer tests per mode, `defined_resolver_test` |
| S3 | `subjectPlayers` in every player API (Draw, Mill, LoseLife, GainLife, Discard, Sacrifice, ChangeZoneAll, Dig, DigUntil, Token owner): `Targeted`, `TargetedController`, `TargetedOwner`, `Targeted & You`, `ParentTarget` | `Draw.ValidTgts` w21, `ChangeZoneAll.ValidTgts` w20, `Dig.TargetedOwner` w15, `Draw.TargetedAndYou` w10, `token-owner:Targeted*` w10, `DigUntil.TargetedController` w6: about w84, sole 0 (co-blocker) | `multi_targets_test`, `target_only_test`, per-API effect tests |
| S4 | `paramPlayers` for `DefinedPlayer$` / `Chooser$` on ChangeZone and PutCounter; prompts routed to a non-caster | `ChangeZone.DefinedPlayer` w22 s5, `ChangeZone.Chooser` w12, repeat/PutCounter forms w8: about w42 | library search tests, prompt tests, `reconnect_test` |
| S5 | `PlayerSelector` for `ValidTgts$` and for statics' `Affected$ You/Player/Opponent` | `valid:You` w24, `valid:Player` w13, `valid:Opponent` w3 (all sole 0) | `target_spec` tests, `target_keywords_test`, statics tests |
| S6 | `ChosenPlayer`, `RememberedOwner/Controller`, `EnchantedController` in all readers | w~10 (Gluntch, Skyclave Apparition, Fraying Sanity) | `defined_resolver_test` |

S2 is first after the neutral slice because it is where whole cards flip (sole weight), not because its total is the
largest. S3 has the largest total but every card in it has another blocker; do it second so later single-reason
slices land. Player-valued `Pump` (`defined:Pump.You` w14, `Pump.You & Valid ...` w6: "you gain hexproof/protection")
needs player keyword state, which does not exist; it stays manual and out of this design.

## 4. New-field checklist

| Field | Zone change | Reconnect | Undo |
|---|---|---|---|
| `PlayerSpec`, `PlayerScope`, `PlayerSelector` | parse-time only, no state | none | none |
| `EffectPlanContext::chosenPlayer` / `repeatPlayer` | rebuilt on every resolve; never stored | none | none (planning only) |
| `TriggerEventRecord::activator` / `defendingPlayer` / `targetPlayer` (ints on the offer token) | die with the token when it leaves the stack, like `player` / `owner` | server-only, like the existing record fields; a reconnect needs nothing because resolve reads the token | undo of the triggering command removes the offer and the record with it (existing path); `Command_UndoResolve` re-creates the token with the same record: check the snapshot copies the new ints |
| S4 prompts to another player | cancelled by `cancelPromptFor` on leave/concede | pending prompt is already in the snapshot; confirm the responder id is the chosen player, not the caster | nothing mutated until every answer is in |

## 5. Rules risks

- **Ids, not pointers:** a player named by the record may have conceded or left; the resolver drops them and the
  effect runs for the rest (an empty result is not a refusal, matching `resolveCards`).
- **"Each opponent" in multiplayer:** always three or more players; order results from the active player so
  simultaneous effects are announced in APNAP order. Don't assume one opponent anywhere.
- **Controller vs owner:** `TargetedController` is read when the link is planned from the board; for a target that
  left, refuse (`Command_ResolveCard` already refuses missing targets). `TargetedOwner` matters for stolen
  permanents: add a fixture with a controlled-but-not-owned target.
- **Hidden information (S4):** another player choosing from their own library or hand must go through the private
  reveal / prompt paths to that player only; the caster sees what a table would see. Timeout falls back to manual.
- **Hexproof/shroud on players, protection:** no player keyword state exists, so player targeting stays advisory;
  never refuse a player target for legality.
- **Default subject:** an absent `Defined$` means `You` for most APIs but not all; `subjectPlayers` takes the default
  from the API's handler, not a global rule, and S3 migrates one API per commit so a wrong default shows in that
  API's tests.
- **No card names; automation off:** the resolver is only reached from `Command_ResolveCard` paths, which are refused
  when the game does not automate card effects. Manual play is untouched: nothing here blocks a move or an arrow.

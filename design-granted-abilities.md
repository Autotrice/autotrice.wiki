# Design: GRANTED-ABILITIES (`AddAbility$` / `AddTrigger$` / `AddStaticAbility$` / `AddKeyword$`)

Written 2026-12-06. Design only; nothing claimed or started. Source read at `commander/commander-rules` 4d35d7742 with
`git show`. `R/` = `libcockatrice_rules/libcockatrice/rules/` (statics live in `R/statics/`, e.g. `R/statics/continuous.cpp`), `G/` = `libcockatrice_network/.../server/remote/game/`.
Weights are from `deck-audit-cards.tsv` (generated at 9f4e677c3, so stale: re-run the audit driver before S1 and
re-check the order). **guess** = not checked in code. CR numbers are from memory; check before quoting in a PR.

## 1. What exists today

- `R/statics/continuous.cpp:checkContinuous` (called last by `checkStatic`, `R/script_support.cpp:727`): `AddAbility`
  always emits `static-param:Continuous.AddAbility.<api>` (line 113); `AddTrigger`, `AddStaticAbility`, `AddSVar`,
  `AddReplacementEffect` fall to the generic `static-param:Continuous.<key>` arm.
- `R/keyword_grant.h:KeywordGrant::parse` + `G/server_keyword_statics.cpp:grantedKeywordsOf`: plain-keyword grants are
  already derived from the live board on every call (walks every face-up permanent's statics plus
  `effectStaticSources`), with `unknown` when a grant or selector can't be read. Sent as
  `ServerInfo_Card.granted_keywords` (23) from `G/server_card.cpp:557`. Same pattern: `grantedTypesOf`.
- ANIM-TRIG is the precedent for a granted trigger: `EndOfTurnBuff.addTriggers`, a `Watcher{granted=true}` in
  `G/server_trigger_offers.cpp:190-216`, offer index `rules::kGrantedTriggerOffer` (92001,
  `R/effects/effect_static.h:22`), the token is named after the **granting** card and `offeredTriggerSvar` names the
  trigger SVar on that card's face; resolved at `G/server_card_effects.cpp:919` ("resolves even if the grant has ended").
- Activated abilities are addressed by position among the face's `A:` lines: `Command_ActivateAbility.ability_index`,
  `checkAbility` / `activateAbility` (`G/server_abilities.h`), `Server_Card::offeredAbility`,
  `ServerInfo_Card.ability_index` (30), `CardRulesState::activationCounts` (keyed by `A:` index).
  `Command_QueryCardSupport` is by card name and never reads the board, so it cannot list granted abilities.
- Mana: `rules::manaAbilities(face, extraTypes)` returns a list (printed `A:` lines, then intrinsic basic types,
  including granted types); `Command_TapForMana.ability_index` is a position in that list (`G/server_mana.cpp:716-740`).
- Nothing removes abilities: `RemoveAllAbilities` is only detected in `server_mana.cpp:57,76` and refused in Animate.

## 2. Proposal

**No stored grant state (principle 3).** "What does this permanent have right now" is recomputed from the board, the
same walk `grantedKeywordsOf` does. Only stack tokens carry an identity, and that identity is self-contained.

**Stable id = where the text lives, not a position.** `GrantKey { int grantorCardId; QString svar; }`, wire form
`G:<grantorCardId>:<SVar>` (printed abilities keep `A:<n>`; an Effect-hosted static uses `E:<effectId>:<SVar>`). The
grantor's card id is fixed while it stays on the battlefield, and the grant ends when it leaves, so the key lives exactly
as long as the grant. Two copies of a lord give two keys (two instances of the ability, which is what the rules say).

Rules lib (`R/ability_grant.{h,cpp}`, parser slice, no server change):

```cpp
struct AbilityGrant {               // one S:Mode$ Continuous line, like KeywordGrant
    bool present = false;
    ValidSelector affected;         // continuousAffectedSelector(): Affected$ / AffectedDefined$ Self|Enchanted|Equipped
    StaticCondition condition;
    QStringList abilities, triggers, statics;  // SVar names from AddAbility$ / AddTrigger$ / AddStaticAbility$ (split on " & ")
    QStringList addSvars;           // AddSVar$: fine when every name is an SVar of the grantor face
    QStringList unsupported;        // stable reasons
    static AbilityGrant parse(const ScriptAbility &, const CardFace &grantorFace);
};
```

`parse` runs the existing checks on each granted line against the **grantor's** face (its SVars hold the chain):
`checkChain` for abilities, `checkTriggerLine` for triggers, `checkStatic` for statics. A failing line keeps today's
reason names (`static-param:Continuous.AddAbility.<api>`, `.AddTrigger`, `.AddStaticAbility`) so coverage diffs stay
readable. `checkContinuous` skips those keys and `AddSVar` when the grant is supported.

Server (`G/server_granted_abilities.{h,cpp}`):

```cpp
struct GrantedLine { GrantKey key; QString grantorName, grantorProviderId, grantorFace; rules::ScriptAbility line; };
struct GrantedSet  { QList<GrantedLine> abilities, triggers, statics; bool unknown = false; };
GrantedSet grantedAbilitiesOf(Server_Game *, const rules::CardScriptLibrary &, const Server_Card *card);
```

First step of S2 is to lift the holder walk out of `grantedKeywordsOf` into one shared
`forEachContinuousGrant(game, library, card, fn)` (holders, condition gate, `factsOf`, `markRemembered`), so keywords,
abilities and later types read one loop. Order of results: seat order, then card id, then script order (deterministic).

Readers (each adds "own plus granted"; printed indices never move because granted entries are appended and keyed):

- **Triggers:** `offerTriggers` adds one `Watcher{granted=true}` per (permanent, grant) exactly as ANIM-TRIG does; the
  offer and resolve paths are reused unchanged. Leavers: a permanent that left in this command keeps the grants it had
  only if the grantor is still on the battlefield or left in the same command (**guess**: needs the leaver's facts).
- **Activated:** `Command_ActivateAbility` gains `optional string ability_key`; when set it wins over `ability_index`.
  `activateAbility` re-derives the set and refuses a key that is absent ("no longer granted"; structural, no `force`).
  The token is named after the grantor, `offeredAbility = rules::kGrantedAbilityOffer` (new, 92002) and the SVar goes
  in `offeredTriggerSvar` (rename to `offeredSvar`); source stays the permanent, so `Self`/`CARDNAME` is the permanent.
- **Mana:** `manaAbilities` gets an overload taking granted lines; their `source` is the key. They sort after printed
  and intrinsic ones. `Command_TapForMana` and `detailed_options` gain `ability_key`; identical granted options
  (same text from two lords) show once in the picker.
- **Statics:** granted `Mode$ Continuous` lines are appended to the holder list as extra holders whose source is the
  affected permanent. One pass only: a granted static may not itself grant abilities (reason `grant:nested`).

**Client.** New card-scoped query (`Command_QueryCardAbilities{card_id, zone}` -> the existing
`Response_CardSupport.Ability` list plus `ability_key` and `granted_by` name), built by the same function
`Command_ActivateAbility` validates with. `ServerInfo_Card` gains `repeated string granted_ability_text` for the
card tooltip. Nothing is sent in a game with automation off. Reserve numbers in `proto-numbers.md` first.

**Layers and timestamps.** Abilities and keywords are layer 6; types (layer 4) are already derived before selectors
match (`buildBoard` / `anyTypeChangingStatic`), P/T (7) after. Within layer 6 only additions are supported, and
additions commute, so no timestamp is needed. The moment anything on the board removes abilities
(`RemoveAllAbilities$`, `RemoveKeyword$`, "loses all abilities" in a static or a running Effect), set `unknown` for
the affected permanents and offer nothing granted for them (principle 4). Dependency (a grant whose `Affected$` reads
a keyword or type another grant adds): types are handled by the existing order; keyword-dependent selectors return
`Match::Unknown` today and stay that way.

## 3. Lifecycle

- Source leaves, condition fails, affected card stops matching: the next derivation simply omits the line. No cleanup.
- Token already on a stack: independent of its source (CR 113.7a); it resolves from the grantor's script by name + SVar.
- Activation in flight (cost prompt open) when the grant ends: re-validate the key at payment; refuse and refund.
- Automation off: `grantedAbilitiesOf` is never called; manual play (tap, move, counters) is unchanged in all cases.

## 4. Slices (ordered by deck weight; family w105 on 71 cards, family-sole 16 cards w21)

| Slice | What | Unlocks (deck w, sole) | Test targets |
|---|---|---|---|
| S1 | `AbilityGrant` parser + `checkContinuous` wiring behind a flag that still reports manual (parser slice) | none | new `tests/rules/ability_grant_test.cpp`, `keyword_grant_test` |
| S2 | Shared walk + granted **mana** abilities (`AddAbility$` whose line is `AB$ Mana`), `ability_key` on TapForMana | `AddAbility.Mana` w20, s8 (Goldspan Dragon, Tyvar Kell) | `keyword_statics_test`, new `granted_mana_test`, mana tap tests |
| S3 | Granted **triggers** via the ANIM-TRIG watcher; `AddSVar` accepted | `AddTrigger` w20, s3; `AddSVar` w21 (co-blocker) | `animate_triggers_test`, new `granted_triggers_test` |
| S4 | Granted **activated** abilities: `ability_key`, `kGrantedAbilityOffer`, card-scoped query | `AddAbility.Pump` w3 s2, `.ChangeZone` w3, `.Draw` w2 | `activate_ability_test`, `reconnect_test`, `proto_numbers_test` |
| S5 | webatrice: ability menu from the card-scoped query, tooltip text, "granted by" label | UI for S2-S4 | webatrice unit tests for the menu |
| S6 | Granted **statics** (`AddStaticAbility$`), one pass | w6, s1 (Windcrag Siege, Tomik) | `keyword_statics_test`, pt statics tests |
| S7 | Residual `AddKeyword` (w28, s0): keywords that are really triggers or replacements (Riot, Protection) routed to the keyword layer; `AddReplacementEffect` w2 | co-blocker only | `keyword_grant_test`, `target_keywords_test` |

S2 goes first because it has the only large sole weight and needs no stack identity. S3 before S4 because the
machinery exists. `grants:Triggers.leaves` (w7) and `grants:Abilities` (w3) are Animate/Effect-hosted, not statics:
out of scope here, but S4's key form (`E:`) is what they would use.

## 5. New-field checklist

| Field | Zone change | Reconnect | Undo |
|---|---|---|---|
| Derived grants | nothing stored | recomputed in `fillInfo` / the card-scoped query | nothing to revert |
| `Server_Card::offeredSvar` (renamed) + `offeredAbility == kGrantedAbilityOffer` | token is destroyed on leaving the stack, as today | `ServerInfo_Card.ability_key` (new) beside `ability_source_id`; `ability_index` omitted | activation undo removes the token, as for `A:` tokens |
| `activationCounts` | S4 refuses granted lines with `ActivationLimit$` (`grant:ActivationLimit`) so the int key is untouched; a later slice re-keys the map by string key | n/a | n/a |
| Mana tap of a granted ability | n/a | n/a | `ManaRecord` must store the key, not the list position; undo is refused if the permanent left (existing rule) |

## 6. Rules risks

- **Whose SVars:** the chain's SVars are the grantor's, `Self` is the affected permanent, `You` is the affected
  permanent's controller. `Count$` expressions inside a granted chain must be evaluated with the affected permanent
  as source. Add a fixture with both cards controlled by different players (Aura on an opponent's creature).
- **Index drift:** any code still sending a position for a granted mana ability can hit the wrong one after a grant
  changes. The key wins when present; without it, a position past the printed range is refused, never guessed.
- **Leaves-the-battlefield triggers** granted by a lord that dies in the same wipe (look-back, CR 603.10a): keep manual
  with `grant:leaver` until the leaver snapshot carries grants.
- **Face-down, copies, phased-out:** face-down permanents neither grant nor receive (as keywords today); copies get
  grants like anything else; phased-out cards must be skipped by the shared walk (see design-phasing.md).
- **Flood:** a lord granting a trigger to N tokens makes N offers per event; the existing 25/50 caps apply, since the
  offers go through `offerTriggers`.
- **No card names:** the fixtures are made-up Forge-syntax cards; nothing branches on a name.

# Step 7b plan (Fable): Forge `Token` effect

## Setup
- Cut the branch from `commander/commander-rules` (f832fcaf0). Local `commander-rules` is stale.
- forge-cards is a sparse checkout, so tokenscripts isn't on disk. Run `git -C C:\Users\Dan\projects\forge-cards sparse-checkout add forge-gui/res/tokenscripts`.
  - That gives 864 files: `forge-gui/res/tokenscripts/<name>.txt`.
  - `TokenScript$ w_1_1_soldier` maps to `w_1_1_soldier.txt`. Key by lower-case file base name, because many scripts share a `Name:`.
  - Check the real script format (Name:/Colors:/Types:/PT:/K:/Oracle:) before coding, since the plan gives it from memory.
- `CountExpr` exists only on the unmerged `pt-statics` branch. So v1 takes integer `TokenAmount$` only.

## Params (v1)
Supported keys:
- `TokenScript$`: one name or a comma list; trim each entry.
- `TokenAmount$`: absent (=1) or a plain integer; each script gets that many.
- `TokenOwner$`: absent or `You`.
- `TokenTapped$`: True/False.
- The existing common and ignored params (Cost, SubAbility, ...).

Unsupported reasons:
- `token-param:<Key>` for any other key: RememberTokens, TokenPower/Toughness, TokenAttacking, AtEOT, AttachedTo, Planeswalker, Condition*, ValidTgts, SorcerySpeed, WithCounters*, TokenTypes/Colors, and so on.
- `token-owner:<Value>`.
- `expr:Token.TokenAmount` for non-integer amounts.
- `token-script:<value>` for a missing or malformed name.

## Token appearance (from the token script face)
- **name:** `Name:` verbatim.
- **color:** one colour gives w/u/b/r/g, two or more give `m`, none gives empty (as dlg_create_token.cpp does).
- **pt:** `PT:` or empty.
- **annotation:** `K:` lines joined with ", ", then `Oracle:`, truncated to MAX_TEXT_LENGTH.
- **providerId:** empty.
- Add a server-only `Server_Card::tokenScript` key, so `faceOf` returns the token script's face. That makes script-made tokens typed for selectors and DestroyAll.
- **Missing script or no tokenscripts folder:** refuse during planning ("no token script 'x' on this server; create the tokens by hand"). Nothing changes. Never guess from the file name.

## Landing
- Caster's table, face-up, `destroyOnZoneChange = true`.
- Row: y=2 for Creature, 0 for Land, 1 otherwise. Check the existing row convention.
- Column: `x = zone->getFreeGridColumn(-1, y, name, false)`, the same as cmdCreateToken; check this.
- Apply `TokenTapped` after creation with `setCardAttrHelper(AttrTapped)`.
- Cap: refuse when more than `MAX_TOKENS_PER_RESOLVE = 100` tokens would be created.

## Implementation
1. card_script_library.{h,cpp}:
   - Add `indexTokens(folder)`, `addTokenScript(key, text)` and `findToken(key)`.
   - Keep them in a separate hash keyed by lower-case base name, with the same lazy parse and cache.
2. New `token_effect.{h,cpp}` in libcockatrice_rules, added to its CMakeLists:
   - `TokenEffect::parse(const ScriptAbility&)` returns `{scripts, amount, tapped, unsupported}`.
   - `tokenAppearance(const CardFace&)` returns `{name, color, pt, annotation, row}`.
3. script_support.cpp:
   - Add a `Token` row to `supportedApis()`.
   - Add a Token branch in `checkParams` that appends `parse().unsupported`.
4. server_abstract_player.{h,cpp}: add `createTokenCard(zone, cardRef, x, y, annotation, destroyOnZoneChange)`, factored out of the tail of cmdCreateToken.
   - Make it byte-identical to the version on branch `etb-triggers` (commit 09b8fdcc7), so the two branches merge cleanly. Check with `git show 09b8fdcc7 -- '*server_abstract_player*'`.
5. server_card.h: add `QString tokenScript` with a getter and setter.
6. server_card_effects.h: add `ResolveUndoStep::CreateTokens` with `QList<int> createdTokenIds`, and `ResolveSnapshotCard::tokenScript`.
7. server_card_effects.cpp:
   - `faceOf`: when `tokenScript` is set, return `library.findToken(...)`'s face.
   - New CreateTokens step:
     - Plan inside the chain loop: look up every script, and refuse if one is missing or the total is over the cap.
     - Execute through `caster->createTokenCard`, set `tokenScript` and tapped, and record the ids.
   - `snapshotCard` and `recreateToken` carry `tokenScript`.
8. servatrice.cpp: after the cardsfolder `index(...)`, call `indexTokens()` on `game/forge_tokenscripts`.
   - Default to the sibling `../tokenscripts` folder of the cardsfolder.
   - Warn when it is empty.
   - Add the key to servatrice.ini.example.

## Undo
- **Check:** every `createdTokenIds` entry must still be on that player's table. Otherwise refuse: "a token created by <spell> has moved or is gone". Counters or tapping on it are fine.
- **Apply:** in reverse order, `moveCard` each token from table to graveyard. `shouldDestroyOnMove` then destroys it.

## Step 6/7 interaction
- Tokens never create offers, because `createTokenCard` doesn't go through `onCardBeingMoved`. No code is needed.
- Statics apply automatically after step 6 merges.

## Tests (made-up names, inline script text only)
card_script_test.cpp:
- TokenEffect::parse: single script, list, default amount, tapped.
- checkSupport:
  - `SP$ Token` is supported, alone and as a SubAbility after Draw.
  - Each unsupported reason gives its message.
- tokenAppearance: mono, multi and colourless colours; no PT; annotation; row.
- findToken: keyed by file name; same `Name:` stays distinct; case-insensitive; unknown returns null; indexTokens over a QTemporaryDir.

card_effects_test.cpp, new TokenEffectsTest:
- N tokens appear with the right name, colour, pt, annotation, face-up and destroyOnZoneChange, and the spell goes to the graveyard.
- A script list creates the right amount of each script.
- Tapped tokens are created tapped.
- Creature and artifact tokens land in the right rows.
- A Draw then Token chain works.
- Each refusal changes nothing: missing script (no draw happens either), no token folder, over the cap.
- Undo:
  - removes the tokens and returns the spell;
  - is refused after a token moved or was destroyed, and changes nothing;
  - still works after a counter is added or the token is tapped.
- A created token is hit by `DestroyAll Creature`. Undoing that restores it, still typed.

forge_coverage_test.cpp: add Token to the per-API list.

## Expected gain (upper-bound estimates)
- Spells: 541 → about 740.
- Fully automated faces: about +265.
- Triggers with Token execute: about +440 once etb-triggers is merged.

## Docs (forge-rules.md)
- Licensing: tokenscripts is read at runtime and never vendored; mention the sparse-checkout line and the config key.
- Build order: a 7b entry.
- Known gaps:
  - Update the tokenscripts bullet.
  - Script-made tokens are now typed; hand-made ones still aren't.
  - Undo covers created tokens.
  - List what is still missing: the unsupported params, integer-only amounts, TokenOwner other than You, default token art, and that a missing script refuses.

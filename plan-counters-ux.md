# Counter rendering redesign (webatrice) — plan

Written 2026-12-05. Follows plan-named-counters-and-eot-buffs.md, which gave counters names on the server. This plan changes how the client draws them. No protocol change. Mockup: counters-mockup.png in this folder.

## Why

Named counters are drawn as text pills ("shield 1", "stun 2", "+1/+1 3") stacked over the card art by `NamedCounterLabel`. Four counters cover the card, the labels are hard to read at board scale, and nothing ties a counter's look to what it is.

## What exists (do not rebuild)

- Server `CANONICAL_COUNTERS` in `server_card.cpp`: 100 `+1/+1`, 101 `-1/-1`, 102 `loyalty`, 103 `lore`, 104 `defense`, 105 `charge`, 106 `shield`, 107 `stun`, 108 `oil`, 109 `time`, 110 `finality`; any other Forge counter name gets an id from 200 (up to 50 per card). The name reaches the client as `counter_type`.
- Client: `counters: { id, value, counterType? }[]` on `SeatCard`; `NamedCounterLabel` in `CardBadges.tsx`; coloured circles for unnamed slots 0-5 (`counterColors.ts`); `CounterManipulationBanner` and the card context menu name counters through `counterSlotShortName`.
- The server already folds +1/+1 and -1/-1 into computed power and toughness.

## Design

1. **One registry.** `counterRegistry.ts` maps a `counterType` string to `{ glyph, colour, labelKey, render }`. `render` is one of `token` (default), `pt` (+1/+1, -1/-1), `corner` (loyalty, defense), `saga` (lore: drawn by the existing Saga chapter display when the card has one, otherwise a token). Everything that shows a counter reads the registry. No card names anywhere.
2. **Tokens.** A round token with the glyph, a count badge when the value is above 1, tooltip and aria-label "N shield counters". Stacked down the left edge of the art. At most three show; the rest collapse into a "+N" token that opens the full list.
3. **Fallback.** A type with no glyph gets a dashed token with its first two letters and a colour hashed from the name. Nothing is ever hidden because an icon is missing.
4. **+1/+1 and -1/-1** are not tokens. The power/toughness box shows the computed value, tinted green or red, with a "+3" or "-2" tag beside it. Tooltip gives the breakdown.
5. **Loyalty and defense** sit in the bottom-right corner in the printed shape.
6. **Keyword counters** (flying, trample, lifelink, deathtouch, hexproof, and so on) are registry entries with ability glyphs.
7. **Unnamed slots 0-5** keep their coloured circles and user-chosen colours.

## Glyph source

Mana icon font (`mana-font` on npm, v1.18.0; font under SIL OFL 1.1, CSS under MIT; the symbols are Wizards of the Coast designs used under their fan content policy). Checked against its CSS on 2026-12-05:

- Counter glyphs present: plus, minus, loyalty, lore, charge, shield, stun, time, finality, rad, brick, doom, flame, flood, fungus, gold, ki, mining, muster, paw, pin, scream, skull, slime, verse, void, vortex, arrow, echo, devotion, goad, damage, deathtouch, skeleton.
- Loyalty and defense shapes: `ms-loyalty-*`, `ms-defense-*`.
- Keyword counters: `ms-ability-*` (flying, first-strike, double-strike, deathtouch, hexproof, indestructible, lifelink, menace, reach, trample, vigilance, haste).
- Missing from our canonical list: **oil**. It uses the fallback until we draw one or take one from game-icons.net (CC BY 3.0, needs a credit line).

Overrides decided by Dan on 2026-12-05, drawn with `lucide-react` (already a webatrice dependency), not the Mana glyph:

- **charge**: lightning bolt (`Zap`)
- **shield**: an actual shield (`Shield`)
- **time**: clock (`Clock`)

So the registry's glyph field takes either a lucide icon or a Mana glyph.

**Lore** keeps the Mana lore glyph but is rarely drawn: on a card with the Saga chapter display the chapter display shows it and no token appears. The token is only for a lore counter on a permanent without that display (a lore counter moved to a non-Saga). The rule keys on whether the card has the chapter display, not on the counter type alone.

Ship only the glyphs the registry uses (subset the font or inline SVG paths) so the bundle does not grow by the whole font.

## Slices

All webatrice, one PR each from `origin/main`, own worktree.

| Slice | What | Files (new unless noted) | Depends on |
|---|---|---|---|
| **CTR-W1** | Registry + `CounterToken` + fallback. Replace `NamedCounterLabel` in `SeatCard` for `token` types; left-edge stack, "+N" overflow. Add the glyph asset (subset). | `SeatCard/counterRegistry.ts`, `SeatCard/CounterToken.tsx`, glyph asset; edits: `SeatCard.tsx`, `CardBadges.tsx` (remove label once unused) | none |
| **CTR-W2** | +1/+1 and -1/-1 in the power/toughness box: tint, delta tag, breakdown tooltip. Those types stop drawing as counters. | edits: `SeatCard.tsx` P/T box, i18n | W1 (registry `render: 'pt'`) |
| **CTR-W3** | Loyalty and defense corner badge. | `SeatCard/CornerCounter.tsx`; edit `SeatCard.tsx` | W1 |
| **CTR-W4** | Same tokens everywhere else: context-menu counter entries, `CounterManipulationBanner`, card info panel, zone viewer. Add-counter menu lists registry types by name with their glyph. | edits: `cardContextMenu.model.ts`, `CounterManipulationBanner.tsx`, `cardLabel.ts`, card info | W1 |
| **CTR-W5** | Keyword-counter entries and the long tail of Mana counter glyphs; oil icon; layout harness check that six-counter cards stay readable at 1280x720. | edits: `counterRegistry.ts`, layout harness fixture | W1 |

W1 first. W2, W3, W4 and W5 start together when it merges; W2 and W3 both edit `SeatCard.tsx` in different blocks.

Optional server slice, only if wanted: **CTR-S1** give common keyword counters canonical ids so they stop taking dynamic ids from 200. No client dependency, since the client keys on the name.

## Collisions

- Saga lore display (webatrice #27 lineage) owns `lore`; the registry marks it `saga`; W1 draws a lore token only on a card without the chapter display.
- plan-webatrice-ux-polish W4 (`PermanentActionBar`) and combat CBX-W4 (dimming) both touch `SeatCard.tsx`; small edits, different blocks.

## Tests per slice

Own spec files (`counterRegistry.spec.ts`, `CounterToken.spec.tsx`, `CornerCounter.spec.tsx`) and the existing `SeatCard.spec.tsx` updated for the new markup. Keep `data-counter-type` on the token so e2e selectors survive. `npx tsc --noEmit -p .`, eslint on touched paths, `npm run translate` and `npm run i18n:check` after i18n edits.

## Open decisions

1. Glyph source: settled 2026-12-05. Mana font, except charge, shield and time, which use lucide icons (see Glyph source).
2. Token placement: left edge of the art, as in the mockup Dan approved on 2026-12-05.

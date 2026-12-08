# targets:none shapes (2026-12-05, TGT-NONE)

Source: checkTargets / checkChain in rules/script_support.cpp emits `targets:none` for an effect that needs a subject
but has neither `ValidTgts$` nor `Defined$`. Grouping of real cardsfolder links (approximate, python scan of A:/SVar lines
for Destroy, ChangeZone, Pump, DealDamage, Counter, PutCounter, RemoveCounter with neither param; ~3235 links):

| links | shape | handled |
|---|---|---|
| ~1300 | ChangeZone with ChangeType$ (search/choose, Hidden$ True or not, Origin Library/Hand/Graveyard) | no: not targets, own path (ZONE-S3); no longer reported as targets:none after ZONE-S3 where read |
| ~480 | PutCounter / RemoveCounter, no Defined$ (Forge default Self) | yes: implicit Defined$ Self |
| ~285 | Pump with NumAtt/NumDef/KW only (default Self) | yes: implicit Defined$ Self |
| ~440 | ChangeZone Origin Battlefield/Graveyard, no Defined$ (default Self, e.g. return itself) | no: zone handler has no non-targeted Defined path yet |
| ~80 | Pump with PumpZone$ / Duration$ Perpetual | no: param reasons stay |
| ~50 | PutCounter/RemoveCounter Choices$ (choose among permanents), Bolster$ | no: reason stays (own prompt) |
| ~5 | DealDamage with CardChoices$/PlayerChoices$ | no: reason stays |

Rule: Forge reads a missing Defined$ as Self for effects that act on a card. ScriptAbility::parse now adds an explicit
`Defined$ Self` to Pump, PutCounter and RemoveCounter links that have none of ValidTgts$, Defined$, Choices$, Bolster$,
Adapt$, Monstrosity$, Proliferate$, Tgt$, Placer$, AllDefined$.

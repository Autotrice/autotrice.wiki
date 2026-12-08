# Continuous static shapes (CONT-S1, 2026-12-05)

Real `S:Mode$ Continuous` lines in the Forge cardsfolder.

AffectedDefined$ values: Self 1042, Enchanted 913, Equipped 612, `AttachedBy Self` 51 (= the enchanted/equipped card).
AddKeyword$ top keywords: Flying 327, Trample 223, Haste 188, Vigilance 180, First Strike 163, Lifelink 120,
Protection 112 (parameterised, manual), Menace 104, Hexproof 101, Deathtouch 87, Indestructible 86, Double Strike 75, Ward 59.

Finding: the 1417 AffectedDefined and 1127 AddKeyword "blockers" were mostly noise. The generic reason was emitted
alongside the real blocker (AddType, SetPower, AddAbility, AddTrigger, Condition, IsPresent...) on the same line.
Only 11 faces had AffectedDefined as the sole reason (Self narrowed by Affected$, or AttachedBy Self).

Done:
- `AffectedDefined$ Self | Affected$ <filter>` reads as `<filter>+Self` (attacking, untapped, counters_GEn_KIND ...).
- `AffectedDefined$ AttachedBy Self` reads as the attached card (same as Enchanted / Equipped).
- Selector: `counters_(GE|LE|EQ)N_KIND` (unknown when the card has counters not tracked by name), and a closed list of
  tribal subtype props (`Permanent.Sliver`).
- Generic AffectedDefined / AddKeyword reasons now appear only when no more specific reason explains the refusal.

Stays manual (reason names the form): Affected$ You (player statics), colour props (White, Red...), ChosenMode*,
IsMonstrous, ThisTurnEntered, equipped/enchanted state props, Protection/MustBe* keywords, conditions the board cannot measure,
AddType / SetPower / AddAbility / AddTrigger (other layers).

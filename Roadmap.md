# Commander Rules Automation Roadmap

> Updated 2026-12-15 (`commander-rules` `591dc8919`, PR `#1342`). See `[[Current-Priorities]]` and `[[Prioritization-Methodology]]` for technical tracking.

## Where We Are Today
- **76.5%** of all Magic card faces ever printed are fully automated (`27,119 / 35,471`).
- **86.1%** of card slots across our 73 priority Commander decks are fully automated.
- **62 of 65** priority commanders are fully automated (**24 of 24** player-submitted commanders are at 100%).

---

## Wrapping Up Right Now (In Flight)
Before starting the next big push, we are finishing four pieces already underway:
- **Faster CI & cleaner tests:** Grouping hundreds of standalone test binaries to slash build times and pruning redundant/brittle tests.
- **Two more priority commanders (`62` -> `64 / 65`):**
  - *Yarus, Roar of the Old Gods* (returning and flipping face-down creatures).
  - *Magus Lucea Kane* (mana abilities that attach "copy / add counters to the next X spell" riders).
- **Damage-source prevention (*Penance* / *Circle of Despair* style):** Choosing a source of damage and consuming a one-shot prevention shield.

---

## The 6 Big Areas We Are Building Next

### 1. The Last Priority Commander & Cards That Grant Abilities to Other Cards
- **Speed / *Start your engines!* & *Mendicant Core, Guidelight*:** Adding player Speed tracking (`0` to `4` / Max Speed) and conditional granted triggers — bringing priority commanders to **65 / 65 (100%)**.
- **Granting triggers, activated abilities, and keywords:** Cards that give other permanents triggered abilities, mana/damage/draw abilities, or keywords (*Windcrag Siege*, *Frostcliff Siege*, *Druid Class*, *Monk Class*, *Barbara Wright*, *Eldrazi Conscription*).
- **Effects that apply off the battlefield:** Static abilities affecting spells on the stack or cards in graveyards (*Hunting Velociraptor*, *Inspiring Statuary*, *Rain of Riches*).

### 2. Searches, Tutors & Complex Zone Moves
- **Filtered & hidden searches:** Tutors and library/graveyard searches with card filters or unrevealed picks (*Sylvan Library*, *Final Parting*, *Lim-Dûl's Vault*, *Town Greeter*, *Eivor*).
- **Non-controller searches:** Effects where an opponent or chosen player searches or picks cards (*Scheming Symmetry*, *Nicol Bolas, Dragon-God*).
- **Entering with extras & unusual origins:** Returning cards with counters or attached to something (*Kastral*, *Nine-Lives Familiar*), and moving cards from the stack, exile, or command zone (*Beacon of Tomorrows*, *Command Beacon*, *Bronzebeak Foragers*).

### 3. A General "Instead" (Replacement Effect) Engine
Instead of hand-coding replacement effects one card at a time, we are designing one general system that lets the server substitute normal game effects whenever a replacement applies — while staying fast on huge 800-permanent boards and preserving single-click Undo:
- **Draw replacements:** *"If you would draw a card, do X instead"* (*Abundance*, *Sages of the Anima*, *Tomorrow*, *Jace, Wielder of Mysteries*).
- **Zone-move & global ETB replacements:** Exiling or shuffling cards instead of normal zone moves (*Containment Priest*, *Hallowed Moonlight*, *Abandoned Sarcophagus*) and global "other permanents enter tapped/untapped" effects (*Archelos, Lagoon Mystic*).
- **Damage replacements & redirection:** Turning damage into mill, counters, or life gain, or redirecting damage to another player/creature (*The Mindskinner*, *Bloatfly Swarm*, *Aegis of Honor*).
- **Untap replacements:** Effects that stop specific permanents from untapping on a player's untap step.

### 4. Untargeted Spells, Conditional Counterspells & Staple Effect Gaps
- **Untargeted / "choose without targeting" effects:** Spells and abilities that affect cards without using targeting arrows (*Aminatou's Augury*, *Jin-Gitaxias, Progress Tyrant*, *Command Beacon*).
- **Non-standard counterspells:** Countering spells defined by a trigger or condition rather than a simple target (*Jin-Gitaxias*, *Boromir*, *Stubborn Denial*).
- **Dynamic amounts & weighted modal spells:** Variable token counts, *Mana Drain*'s delayed colorless mana, multi-target effects, and Pawprint-style budget modal spells (*Season of the Burrow*).

### 5. Smarter Card & Player Matching
Teaching the rules engine to understand the remaining common ways Magic describes *which* cards or players an effect applies to:
- Player filters and dynamic controller checks (*"controlled by the targeted player"*).
- Dynamic stat comparisons (*"mana value equal to X"*, *"power less than or equal to..."*) and negated filters (*"not..."*).
- Shared-attribute checks (*"shares a name / card type with..."*), Siege chosen modes (*Frostcliff Siege*), and Soulbond pairing (*Tandem Lookout*).

### 6. Remembering Cards Across Effects & Smarter Triggers
- **Unified card memory:** Designing one clean way for cards to remember what they exiled, imprinted, targeted, or copied across turns, triggers, and zone changes — unlocking cards like *Saw in Half*, *Victimize*, *Cartographer's Hawk*, *Kambal*, and imprint artifacts/enchantments.
- **Smarter trigger filters:** Properly filtering triggers based on *how* a spell was cast, static trigger conditions, and board-presence checks (*Thundermane Dragon*, *Serra Paragon*, *Intrepid Paleontologist*).

---

## Alongside the Rules Engine (UI & Polish)
- **Webatrice UI parity:** Interactive dialogs and badges for damage division, number picking, moving counters between permanents, Pawprint modal costs, restricted-mana pool tooltips, reconnect Fog/Goad badges, and anonymous Disguise Ward `{2}`.
- **Remaining silent gameplay edge cases (after the core pillars):** Madness when discarded as a cost/cycling, cast-from-exile triggers (Cascade/Discover/Adventure/Madness), non-mana *"unless you pay"* costs, and remaining Foretell shapes.

---

## Target Outcome
Once this cycle lands:
- **65 / 65 (100%)** of priority commanders automated
- **~92–94%** of cards in real Commander decks automated
- **~83–85%** of all Magic cards automated (`~29,500–30,000` faces)

---

## How We Are Keeping Quality High
- **No messy code-splitting for agent convenience:** Core C++ files stay intact and cohesive, with at most one focused worker per area so nothing collides.
- **Design first on the two tricky pieces:** Only the generic replacement engine and unified object memory get upfront architecture docs before implementation.
- **No wasted overhead:** Automated guards block zero-code "pin" PRs and brittle "stays manual" tests, and every replacement/board-scan change gets large-board performance and cache-parity tests.

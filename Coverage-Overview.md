# Coverage Overview

Human-readable summary of card automation across `DanFLewis/cockatrice-commander`.

> **Baseline note:** Exact face counts below come from the latest regenerated `docs/forge-coverage.md` (`95d89260a`, `COV-REGEN10` on 2026-12-07, **prior to Wave 9 Rounds 4–5 and Wave 10 merges `#505`–`#544`**). Running zero-LLM `COV-REGEN11` via `regen-coverage.sh` is queued next to measure the current post-Wave-10 numbers.

---

## 1. Latest Full Baseline (`95d89260a`)

### All Magic Cards (`34,482` cards / `35,471` faces)

| Metric | Count | Share | Meaning |
|---|---:|---:|---|
| **Fully automated** | **21,365** | **60.2%** | Every ability/static/replacement is supported (includes 2,398 vanilla faces, 6.8%) |
| **Partly automated** | **2,970** | **8.4%** | At least one ability works automatically; another part is still blocked |
| **Manual** | **11,136** | **31.4%** | Nothing automated yet (includes ~946 shelved non-Commander/Alchemy/Planechase/Un-set/Ante faces) |
| **Anything automated** | **21,904** | **61.8%** | Full + faces with partial automation |
| **Abilities supported** | 22,771 / 36,850 | 61.8% | Individual `A:`/`T:`/`S:`/`R:` abilities recognized |
| **Spell abilities (`SP$`)** | 4,639 / 7,774 | 59.7% | Instant/sorcery/spell effects supported |

### Priority Commander Decks (`54` decks: `3` submitted + `51` seed — [[deck-audit]])

| Metric | Count | Share |
|---|---:|---:|
| **Weighted deck-slots full** | **3,460 / 4,868** | **71.1%** |
| **Weighted deck-slots partial** | 475 / 4,868 | 9.8% |
| **Weighted deck-slots manual** | 933 / 4,868 | 19.2% |
| **Unique non-basic cards full** | **1,452 / 2,428** | **59.8%** *(308 partial / 668 manual)* |

### Silent Manual Gaps ([[Still-Manual]])
- **~243 tracked rows** (**~4,956** estimated faces) where `forge_coverage_test` already counts the card as automated, but a secondary rule or edge case still requires playing by hand (e.g., Aura attachment before `#524`, Foretell/Madness exile cast triggers, secondary replacement hooks).

---

## 2. Plain-English Glossary

- **Full:** Every scripted rule on the card face is supported by `checkSupport`; the server automates the whole card.
- **Partial:** Some abilities automate while others fall back to manual play (for example, the main spell automates while a flashback or static rider is still manual).
- **Manual:** The card has scripted rules that are currently blocked; players resolve it by hand as in standard Cockatrice.
- **Still-Manual:** A card marked Full/Partial in `forge_coverage_test` that still has an unimplemented secondary behavior logged in [[Still-Manual]].

---

## 3. Major Progress Since `95d89260a` *(Awaiting `COV-REGEN11`)*

Over **35 server PRs (`#511`–`#544`)** plus Webatrice parity landed after the `95d89260a` baseline:
- **Wave 9 Round 4–5 completions:** `VALID-TAIL` (`#512`), `TRIGGER-GATES-3` (`#513`), `CHARM-CHOICE-TAIL` (`#514`), `TOKEN-ATTACHED` (`#515`), `CHANGEZONE-V5` (`#516`), `GAINCONTROL-DURATION` (`#517`), `COMBAT-STATICS` (`#518`), `THIS-TURN-ENTERED` (`#519`), `TRIGGER-MODES-4` (`#520`), `EXPR-AMOUNTS-4` (`#521`), `CONT-GRANTS-4` (`#522`), `API-SMALL-3` (`#523`), `BRANCH-SUBABILITY` (`#527`), `REPLACE-MOVED-2` (`#528`), `TOKEN-TAIL` (`#530`), `CHANGEZONE-V6` (`#531`), `CONT-GRANTS-5` (`#533`), `TRIGGER-MODES-5` (`#534`), `API-SMALL-4` (`#536` Detain).
- **Wave 10 shipped so far:**
  - `W10-AURA-ATTACH` (`#524`) — attaches Aura spells on resolution (addressing the largest `Still-Manual` row, ~1,268 faces).
  - `W10-COUPLED-PUMP-AND-SUPPORT` (`#525`) — `Support$ N` (+14 faces; `Pump.NumAtt`/`NumDef` queued).
  - `W10-SELECTOR-BLOCKING-AND-AUDIT` (`#526`) — blocking facts + `ValidTgts$` audit accuracy (`76.7%` -> `97.1%`).
  - `W10-STAPLES-MANA-AMOUNT` (`#529`) & `W10-MANA-PAYCOST-BUNDLE` (`#532`) — combo mana amounts, granted mana abilities in `PayCost`, Phyrexian/snow/twobrid shards, `Escape` exile picks.
  - `W10-COPY-EXCEPTIONS` (`#538`) — Clone exceptions (`AddTypes`, `AddKeywords`, `SetPower`/`SetToughness`).
  - `W10-SPELLCAST-EXILE-AND-GRAVE` (`#542`) — `SpellCast` triggers for exile/graveyard/library casts.
  - `W10-CHANGEZONE-REANIMATE` 9a (`#543`) & `W10-GRAVEYARD-REDIRECT-MILL-COUNTER` (`#544`).
  - **Webatrice:** Morph/Disguise + Suspend UI (`webatrice#242`) and mechanic badges/turn-queue UI (`webatrice#245`).

---

## 4. Top Remaining Blocker Themes

Grouped from `docs/forge-coverage.md` and [[deck-audit]] (after subtracting already-landed Wave 9/10 fixes):
1. **Zone-move modifiers & hidden searches:** `ChangeZone.ChangeType` / `Hidden` / `OriginAlternative` / `WithCounters` / `RememberChanged` (*Finale of Devastation*, *Luminous Broodmoth*, *Barrowgoyf*, *Ghostway*).
2. **Dynamic continuous effects & granted triggers:** `Continuous.AddTrigger` / `AddKeyword` / `EffectZone` / `Station` P/T (`#522`/`#533` covered part of this), `type:ChosenType` (*Roaming Throne*, *Metallic Mimic*).
3. **Remembered-object & LKI chains:** `replacement:remembered`, `trigger:remembered`, `defined:Remembered`, `Play.ExiledWith` (*Mosswort Bridge* hideaway cycle), `CopyPermanent.TriggeredCardLKICopy` (*Miirym*, *Vaultborn Tyrant*).
4. **Dynamic expressions & targets:** `targets:none`, `expr:DealDamage.NumDmg`, `expr:Token.TokenAmount`, `expr:Draw.NumCards`, `Pump.NumAtt`/`NumDef`.
5. **Silent `Still-Manual` closures:** Keyword counters & `CounterCancel` SBA, ETB triggers/replacements on effect-driven zone changes, `CantChangeLife` (*Teferi's Protection*), Mill redirect undo.

---

## 5. How to Regenerate Coverage

Run the zero-LLM script (do **not** spend Claude or Antigravity LLM tokens on coverage regens):
```bash
bash C:/Users/Dan/projects/cockatrice-plans/regen-coverage.sh --open-pr
```
This refreshes `seam-map.md`, builds and runs `forge_coverage_test` in the protected `cockatrice-cov-regen` worktree, updates `docs/forge-coverage.md`, and optionally opens a `COV-REGEN` PR.

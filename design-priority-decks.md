# Design: Community Priority Decks & Audit Pipeline

Written 2026-12-06 (per Dan: let players/contributors link and submit commonly used decks so they feed rules-implementation priorities).
Design only: nothing here is claimed or started.

---

## 1. Problem & Goal

Today `deck-audit.md` only weights Dan's local 53 `.cod` decks. Giving players and contributors an easy way to link or submit their regular Commander decks turns `deck-audit.md` into a **community-driven implementation priority list**, while staying 100% offline-reproducible and immune to link rot or anti-bot scraping (e.g., Moxfield behind Cloudflare).

---

## 2. Canonical Storage (`cockatrice-commander`)

Store accepted priority decks as plain-text files under `docs/priority-decks/<slug>.txt` (committed directly in `cockatrice-commander`):

```text
# name: Brago Flicker
# commander: Brago, King Eternal
# url: https://archidekt.com/decks/...        (optional)
# submitted_by: @username                    (optional)
# issue: DanFLewis/cockatrice-commander#310
1 Brago, King Eternal
1 Sol Ring
1 Panharmonicon
...
```

- **Why store normalized card lists rather than URLs alone:** Moxfield blocks automated scraping behind Cloudflare, and external URLs can be deleted or set private. Keeping the parsed card list (plus the optional source URL as metadata) lets `deck_audit_driver` run offline in seconds in any checkout or CI job.
- **Deduplication:** Hash normalized `(commander + multiset of card names)` so identical/duplicate submissions merge cleanly or bump a `votes` count without double-counting spam.

---

## 3. Two Low-Friction Submission Paths

### Path A — 1-Click from Webatrice Deck Editor (`PRIORITY-DECKS-W1`)
- Add a **"Submit for Rules Priority"** button/dialog in the Webatrice Deck Editor toolbar (`features/decks/`), reusing the existing `ReportIssue` / `Command_ReportIssue` GitHub issue pipeline (PR #34), filed with label `deck-priority`.
- Because the user already imported or built the deck in Webatrice, 1 click serializes:
  - Deck title & commander(s)
  - Full mainboard card list (`1 Card Name`)
  - Optional **Deck URL** (Moxfield / Archidekt / EDHREC / etc.)
  - Optional **Notes** ("which combo or card matters most")
- Also include a **paste decklist / URL fallback** inside the dialog for players who want to submit another pod deck without saving it locally first.
- *(Nice-to-have)* Show a client-side quick preview if available: *"Ready to submit (99 cards) — helps rank missing rules automation."*

### Path B — GitHub Issue Form (`PRIORITY-DECKS-S1`)
- Add `.github/ISSUE_TEMPLATE/priority-deck.yml` on `DanFLewis/cockatrice-commander` with structured fields:
  - **Deck Name** (input)
  - **Commander(s)** (input)
  - **Deck URL (optional)** (input — Archidekt / Moxfield / etc.)
  - **Decklist (plain text `1 Card Name`, recommended)** (textarea)
- Auto-applies the `deck-priority` label so anyone without the Webatrice app can submit in 30 seconds.

---

## 4. Audit Integration & Player Feedback (`PRIORITY-DECKS-S1` / `S2`)

1. **`deck_audit_driver` update (`PRIORITY-DECKS-S1`):**
   - Support reading `.txt` lists under `docs/priority-decks/` by default (alongside optional `--extra-decks-dir <path>` when Dan also wants to blend in local `.cod` decks).
   - Weight blockers by how many submitted priority decks run each card (`deck-audit.md`).
2. **Sync script (`PRIORITY-DECKS-S2`, run at `AUDIT-REFRESH` wave boundaries or via manual/triggered workflow):**
   - Reads open `deck-priority` GitHub issues via `gh issue list --label deck-priority`.
   - Parses plain-text decklist from the issue body; if only an **Archidekt** URL was provided, fetches its public JSON endpoint to extract cards; if only a **Moxfield**-like URL was provided without a list, comments politely asking the author to paste plain text or click Submit from Webatrice after importing.
   - Writes `docs/priority-decks/<slug>.txt`, deduplicates, runs `deck_audit_driver` to refresh `deck-audit.md`, and optionally posts a reply on the issue:
     *"Added to `docs/priority-decks/`! Your deck currently checks out at **X/99 automated**. Top blockers on head: ..."* and closes the issue.

---

## 5. Rollout Slices

| Slice | Size | Repo | Scope / Files | Lane | Waits on |
|---|---|---|---|---|---|
| **`PRIORITY-DECKS-S1`** | S | server | Add `.github/ISSUE_TEMPLATE/priority-deck.yml`, `docs/priority-decks/README.md` (+ initial curated seed lists), and update `tests/rules/deck_audit_driver.cpp` to read `docs/priority-decks/*.txt` by default (`--extra-decks-dir` optional) | audit | - |
| **`PRIORITY-DECKS-W1`** | S | webatrice | Add **"Submit for Rules Priority"** toolbar button & dialog in `features/decks/` reusing `Command_ReportIssue` / `ReportIssue` pipeline (`deck-priority` label, active deck serializer + optional URL/paste fallback) | web-decks | - |
| **`PRIORITY-DECKS-S2`** | S | server | Add sync helper script (`scripts/sync_priority_decks.py` or `.mjs`) to ingest `deck-priority` issues (incl. Archidekt JSON fallback), deduplicate into `docs/priority-decks/`, refresh `deck-audit.md`, and optionally comment automation summary | audit | `PRIORITY-DECKS-S1` |

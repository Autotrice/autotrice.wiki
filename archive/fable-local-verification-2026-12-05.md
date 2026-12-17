# Local end-to-end verification: design (2026-12-05)

Read-only survey plus a proposal. Nothing here is built. Lines marked **(guess)** were not checked.

## 1. Recommendation

Do not build a mock server, and do not make Playwright the per-PR gate. Add one shared **scenario file format** that names real cards and real client commands, and run it at three depths:

1. **L1, server, every server PR:** a data-driven `scenario_runner` executable that plays scenario files in-process against the real game code with real Forge scripts. Seconds per run, no sockets, no browser. Adding a scenario needs no rebuild.
2. **L2, client, every webatrice PR:** vitest "intent" tests (jsdom, no server, no browser) that seed the client with the real card data for the same cards, perform the gesture a scenario step names (menu Play, drag to stack) and assert the command the client sends is the one the scenario replays on the server.
3. **L3, browser, only when the wire or a UI flow changes:** the existing Playwright `rules-e2e` suite, run against one shared, commit-stamped server binary and able to load real cards.

The scenario file is the contract between the two repos: the server proves "given this command, this happens"; the client proves "this gesture sends this command". Each example bug breaks exactly one of those halves.

## 2. Why the two bugs got through (what I found)

- **Server tests take the shortest path with made-up cards.** `tests/movecard_tests/event_triggers_test.cpp` tests `Mode$ Taps` with a synthetic artifact tapped by hand (`TapsOffersOnlyWhenAnUntappedPermanentIsTapped`). Nothing tapped a creature by attacking, so the missing event in `server_combat.cpp` was invisible. The fix branch `taps-trigger` (7b006d83f) confirms the cause.
- **The client decides where a card goes from its own card data, which no test seeds with real values.** `cardPlacement.ts` reads the card database `tablerow`; the importer files a spell // land modal card under the land row. The server test sent the correct command, so it passed. The fix is webatrice `fix/mdfc-spell-front-row` (c1c0201f4). The `rules-e2e` fixtures are synthetic test cards (`test_bear`, `test_scry`, ...), so the browser suite could not have caught it either.
- **The e2e server binary is stale.** `cockatrice-e2e-server` is a detached checkout at b427e9a0f (#188); `commander-rules` is at #243 or later. Rebuilds are manual (`cockatrice-e2e-server-build.cmd`), and the Plan log has several "needs the e2e servatrice.exe rebuilt" fixmes.
- **Webatrice CI triggers only on `master`** (`.github/workflows/ci.yml` lines 4-7), and the fork has `origin/main` and no `origin/master`. This is probably why PRs say "CI didn't run" **(guess: I did not check the PRs' base branch or the Actions tab)**.

Other measurements: the e2e build directory is 3.6 GB (Debug, Ninja). 66 files in `tests/movecard_tests`, about 39,000 lines, each repeating roughly 150 lines of fixture setup. `issue_sweep_test.cpp` already reads real scripts from `FORGE_CARDSFOLDER` and skips when it is unset; it is the closest existing thing to L1. Disk: `df` reports C: at 54% used with 435 GB free, not 94% full; worth rechecking before planning around disk.

## 3. Options weighed

| Option | Cost | Flakiness | Sulu (server event) | Valakut (client placement) | Verdict |
|---|---|---|---|---|---|
| Scenario files replayed in-process (L1) | one extra target per worktree; seconds to run | none (no timing, fixed RNG) | yes | only the server half | **adopt, per server PR** |
| Same scenarios over the protobuf socket against `servatrice.exe` | needs a wire driver and process management | low to medium | yes | no | skip: adds login/room/serialization coverage that L3 already gives |
| Hand-written fake server for the web client | high, and it re-implements rules | low | no | yes, but drifts from the real server | reject |
| Client intent tests with real card data (L2) | minutes of vitest, no build | low | no | yes | **adopt, per webatrice PR** |
| Playwright against local servatrice (L3, exists) | app build + browser + server binary; 2 fixme/flake notes in the log | medium | yes, slowly | only with real card data loaded | keep as a thin smoke, not the gate |
| Golden snapshot of full event logs | cheap to write | high churn at ~50 PRs/day; diffs get rubber-stamped | yes | no | reject as a gate; write transcripts as a failure artifact only |
| One shared server binary | one 3.6 GB build instead of one per worktree | n/a | n/a | n/a | **adopt for L3 and for scenario-only work** |
| Forge card subset | none | n/a | n/a | n/a | **adopt:** load only the scripts a scenario names, by file |

## 4. Components

### 4.1 Scenario files (server repo, `tests/scenarios/*.json`)

JSON, because Qt and TypeScript both read it with no new dependency. Fields:

- `cards`: real card names. The runner loads only those script files from `FORGE_CARDSFOLDER` (and token scripts they reference).
- `setup`: per player zones, active player, phase. Setup may place cards directly, as the existing tests' `put()` helper does.
- `steps`: each has `by`, `do` (a protocol command: `move`, `declare_attacker`, `confirm_combat`, `set_attr`, `resolve`, `resolve_offer`, `answer_prompt`, `set_phase`, `activate`, `pay_cost`) and optional `ui` (the client gesture that must produce this command) and `expect`.
- `expect`: `zones`, `cards` (tapped, counters, face), `offers`, `prompt` (kind, min, max), `refused` (reason substring). Assertions are explicit; there is no golden file.

Rule that matters most: **setup may shortcut, steps may not.** A step must be a command webatrice really sends for that gesture. Otherwise the server half passes on a command no client sends, which is the Valakut failure again.

Cards are referenced by name (`"Forest#2"` for the second copy); the runner maps names to ids.

### 4.2 `scenario_runner` (server repo, one new target)

- Built on the fixture every `movecard_tests` file already copies: `FakeServer` with a `CardScriptLibrary`, two `QuietUserInterface` players, a fixed RNG, commands through `Server_Player::processGameCommand`.
- `scenario_runner --dir tests/scenarios --cards <cardsfolder> [--filter name] [--transcripts <dir>]`. Exit code non-zero on any failure; output is failures only.
- Registered once in ctest. Under bare ctest it skips when `FORGE_CARDSFOLDER` is unset (same as `issue_sweep_test`); under `verify.sh` a missing cards folder is a failure, so a skip can never be reported as a pass.
- On failure it writes the step's normalized event list (ids replaced by card names) to the transcripts directory, so the agent reads 20 lines instead of rebuilding with prints.
- **(guess)** `processGameCommand` is the same entry the socket handler uses with no rule logic above it. Check this in slice 1; if the socket layer does more, call that layer instead.

### 4.3 Path matrices (scenario files under `tests/scenarios/matrix/`)

The Sulu bug is one instance of "state X can change by N paths and only some emit the event". For each trigger mode, one matrix file lists every path and expects the same offer from a real card that triggers on it. First matrix, `taps.json`: tapped by hand (`set_attr`), by attacking, by paying a `T` cost, by a Tap effect, by tap-all. Later: zone changes (drag, resolve, effect, state-based death, sacrifice as cost), damage sources, draws. The path lists are written by hand; a new way to tap a permanent needs a new row.

### 4.4 Client intent tests (webatrice, `packages/webatrice/integration/src/features/game/scenarios/`)

- Reuse the integration suite as it is: real store, only the WebSocket constructor mocked, `command-capture.ts` to read outbound commands, `buildEventGameStateChanged` to seed a board.
- **Real card data slice:** `fixtures/carddb/<card>.json`, the card database record for each scenario card (type line, `tablerow`, faces), extracted by a script from the same card data the app imports. Never typed by hand: the Valakut bug lived in the difference between what one would type and what the importer produces.
- **Scenario steps with `ui`:** seed the store from the scenario's `setup`, perform the gesture, assert the captured command equals the step's `do`.
- **Shape by entry-path matrix:** for one real card of each shape (spell // land modal card, land // land modal card, split, adventure, transforming double-faced, saga, aura, equipment, planeswalker, creature land, plain land, instant) and each way to play from hand (menu Play, drag to stack, drag to battlefield, double-click), assert the target zone and face. Expected values are stated per shape in one table.
- Reading scenarios needs `tests/scenarios/` added to the `vendor/cockatrice` sparse-checkout (today it is `libcockatrice_protocol/` only).
- **(guess)** drag can be driven in jsdom the way `cardPlacement.moves.spec.tsx` does it. If not, test drag at the drop handler and leave real pointer drag to one Playwright spec.

### 4.5 Shared server binary and the browser suite

- Keep `cockatrice-e2e-server` as the one shared build. `verify.sh refresh-server` fetches, checks out `commander-rules` head detached, builds `servatrice` and `scenario_runner` through `build-slot.sh`, and writes `build/VERIFY_STAMP` with the commit.
- `rules-e2e/global-setup.ts` reads the stamp and fails fast when it is older than the vendored protocol commit, instead of producing fixmes.
- Real-card mode: `FORGE_CARDSFOLDER` already overrides the fixture folder; add loading the same card database slice into the browser so a spec can use Valakut Awakening itself.
- **(guess)** an incremental rebuild after a typical PR is a few minutes; a Release build would be much smaller than 3.6 GB. Neither measured.

## 5. Example scenarios

Field names are the proposal; card scripts were read from `forge-cards`.

### 5.1 Server event bug: Sulu explores when attacking taps him

```json
{
  "name": "sulu-attack-tap-explores",
  "origin": "live play: Taps trigger not offered when attacking tapped the creature",
  "automate": true,
  "cards": ["Lieutenant Hikaru Sulu", "Forest"],
  "setup": {
    "active": "A", "phase": "declare_attackers",
    "A": { "battlefield": [{ "name": "Lieutenant Hikaru Sulu", "sick": false }], "library_top": ["Forest"] },
    "B": {}
  },
  "steps": [
    { "by": "A", "ui": "board:declare-attacker", "do": "declare_attacker",
      "card": "Lieutenant Hikaru Sulu", "defender": { "player": "B" } },
    { "by": "A", "ui": "combat-bar:Confirm", "do": "confirm_combat",
      "expect": {
        "cards": [{ "name": "Lieutenant Hikaru Sulu", "tapped": true }],
        "offers": [{ "owner": "A", "source": "Lieutenant Hikaru Sulu", "mode": "Taps" }] } },
    { "by": "A", "ui": "stack:Resolve", "do": "resolve_offer", "source": "Lieutenant Hikaru Sulu",
      "expect": { "zones": { "A.hand": ["Forest"] } } }
  ]
}
```

Before 7b006d83f the second step fails with "expected 1 offer, got 0". A land on top keeps Explore free of prompts. The same card appears in `matrix/taps.json` once per tap path. **(guess)** how setup marks a creature as not summoning-sick depends on the SICK-STATE slice.

### 5.2 Client placement bug: Valakut Awakening is cast, not played as a land

```json
{
  "name": "valakut-awakening-cast-front-face",
  "origin": "live play: went to the battlefield as a land from drag-to-stack and from menu Play",
  "automate": true,
  "cards": ["Valakut Awakening", "Mountain", "Forest"],
  "setup": {
    "active": "A", "phase": "main1",
    "A": { "hand": ["Valakut Awakening", "Forest"],
           "battlefield": ["Mountain", "Mountain#2", "Mountain#3"],
           "library_top": ["Mountain#4", "Mountain#5"] },
    "B": {}
  },
  "steps": [
    { "by": "A", "ui": ["hand-menu:Play", "drag:hand->stack"], "do": "move",
      "card": "Valakut Awakening", "from": "hand", "to": "stack",
      "expect": { "zones": { "A.stack": ["Valakut Awakening"] },
                  "cards": [{ "name": "Valakut Awakening", "face": "Valakut Awakening" }] } },
    { "by": "A", "ui": "stack:Resolve", "do": "resolve", "card": "Valakut Awakening",
      "expect": { "prompt": { "kind": "PICK_CARDS", "min": 0, "max": 1 } } },
    { "by": "A", "do": "answer_prompt", "pick": ["Forest"],
      "expect": { "zones": { "A.graveyard": ["Valakut Awakening"],
                             "A.hand": ["Mountain#4", "Mountain#5"],
                             "A.battlefield": ["Mountain", "Mountain#2", "Mountain#3"] } } }
  ]
}
```

- L1 runs the steps and proves the server half, including the `valakut-prompt` fix (703fc9944: a land face on the stack resolves as the cast front face).
- L2 reads step 1: with the real card record loaded (`tablerow` 0, type line with `//`), each gesture in `ui` must send `move hand -> stack`. Before c1c0201f4 it sent a move to the table, so the test fails for both gestures.
- A sibling scenario covers the land face (I-006, #162) and expects `hand -> battlefield`, tapped. **(guess)** the menu label for that gesture, the exact deck-list name form for modal cards, and whether mana payment needs its own step.

## 6. How agents run it

One script, `cockatrice-plans/verify.sh`, output capped at 15 lines, failures only:

| Change | Command | Runs |
|---|---|---|
| Server PR | `verify.sh server <worktree>` | builds `scenario_runner` in that worktree through `build-slot.sh`, runs all scenarios against `forge-cards` |
| Scenario-only change | `verify.sh scenarios` | shared binary's `scenario_runner` against the working copy's `tests/scenarios`; no build |
| Webatrice PR | `npm run -w @cockatrice/webatrice test:scenarios` | L2 vitest, no server |
| Webatrice PR touching proto, prompts, drag, stack or combat UI | `verify.sh web <worktree> [spec...]` | refreshes the shared binary if the stamp is behind, then `rules-e2e` |

Each PR body carries the line the script prints, for example `verify: scenarios 14/14 @7b006d83f; intents 52/52; rules-e2e not required`. That replaces "not tested in a browser".

Process rule: a bug found in live play gets a scenario file first, shown failing on the commit before the fix, then the fix. This fits the existing rule that slices run only their own targets: `scenario_runner` is one small target that every slice adds.

## 7. Rollout

1. **S1, server:** `scenario_runner`, the format, `verify.sh`, the two scenarios above, `matrix/taps.json`. Done when the Sulu scenario fails on 7dcf9838b and passes on 7b006d83f.
2. **S2, webatrice:** card data slice and extract script, `test:scenarios` (scenario `ui` steps plus the shape by entry-path matrix), sparse-checkout of `tests/scenarios`, CI trigger on `main`. Done when reverting c1c0201f4 turns it red.
3. **S3, webatrice plus plans:** stamped shared binary, `verify.sh refresh-server` and `web`, stale-stamp fail-fast in `global-setup.ts`, real-card mode, one real-card Playwright spec (drag Valakut Awakening to the stack with a real pointer).
4. **S4, server, optional:** more matrices (zone-change, damage, dies, draw), then move the real-card cases of `issue_sweep_test.cpp` into scenario files. Only after S1 has caught at least one bug on its own.

S1 and S2 are independent and can run in parallel; S3 needs neither but is worth less without them.

## 8. Risks

- **The command vocabulary drifts from what the client sends.** L2 is the guard, so S1 without S2 leaves the Valakut class open. Do not ship S1 alone and call it done.
- **In-process skips the session, room and serialization layers.** Bugs there are left to L3. Acceptable, since neither example bug nor the Plan log's found bugs sit there.
- **Scenario JSON grows into a second test language.** Keep the verb list closed and small; anything that needs logic stays a gtest.
- **Real cards hit unsupported effects.** A scenario may then assert `refused` with a reason, which is still useful, but pick cards whose scripts the server fully automates.
- **Forge script drift.** Scenarios depend on the `forge-cards` checkout; record its commit in the `verify:` line. Vendoring the scripts into the repo would remove the dependency but raises a licence question (Forge is GPL) that I did not check.
- **Matrices are only as complete as their hand-written path lists.** A structural fix (one setter that every tap goes through and that emits the event) is stronger; whether the server code allows it was not checked.
- **jsdom is not a browser.** Hit-testing, overlap and real pointer drag stay in Playwright; keep one real-drag spec per gesture, not one per card.
- **Shared binary contention.** Two agents refreshing at once must serialise; `build-slot.sh` throttles compiles but does not lock a worktree, so `refresh-server` needs its own lock.
- **Stale stamp blocks webatrice PRs** when `commander-rules` does not build. Fall back to the last good stamp and say so in the `verify:` line.

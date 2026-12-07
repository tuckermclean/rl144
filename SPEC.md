# SPEC: rl144

## What this is
rl144 is a top-down roguelike in Rust whose shipped binary plus all its assets fit on a 3.5" floppy: at most
1,474,560 bytes, UPX-packed, per backend. It is being taken to 1.0 along the plan of record,
`docs/design/2026-07-26-road-to-1.0.md`: cast, then the ending as an exam, then polish, legibility and ship
(its finish line, a `SHIP.md` acceptance list gated by `make ship` plus a `make floppy` image, is not
written yet).

It is not: the post-1.0 work `CLAUDE.md` lists (Dest::World multiverse enrichment, scale/journey "B", ghost
playback, audio, sprites, wasm; `docs/design/monomyth.md` is deferred), none of which is built without a
re-prioritization by the owner; nor the permanent cuts (mod support, config files, localization). The 486
boot build lives in a separate factory project, not here (its scope note and target spec are in
`docs/design/486/`; the target spec is reference material, not wired into the gate).

Online multiplayer, the post-1.0 `net` item, is re-prioritized by the owner (issue #34): real-time
multiplayer as input relay over the deterministic replay core, server-clocked, with no world state on the
wire. It does not jump the road-to-1.0 queue (open decision **Multiplayer Q1**). The story canon's §9 lists
live multiplayer as not asked for and its §10 keeps rung three (the live extraction race) on the horizon;
the owner's issue is the explicit override, which the design doc (node D08) records inline.

## Principles
The rules in `CLAUDE.md` are the principles every node keeps (owner, answer Q4). In short:
- **The floppy budget** is the one hard constraint: UPX-packed binary at most 1,474,560 bytes per backend;
  every change that adds code or data reports the stripped and packed sizes with the delta and the toolchain
  that measured them.
- **Frozen dependencies**: `minifb` and `font8x8` only, behind the `backend-minifb` feature; no engines, no
  `serde`, `rand` or `image`; no asset files.
- **Core/crust**: the core makes zero platform calls and has zero `cfg` blocks (sole exception: the
  `games/mod.rs` wiring); backends only consume `render_cells`, `scene`, `Game::apply_input` and the
  headless entry points.
- **Cartridge doctrine**: the engine is generic and grep-clean of game nouns; every game fact lives on
  `GameDef` in `src/games/contractor.rs`.
- **Seed and save doctrine**: a change that diffs a golden map layout is a MAJOR bump that needs the owner's
  explicit sign-off, written in the node's spec before the node is built; `SAVE_VERSION` is bumped on
  input-vocabulary growth or a hashed-state-shape change, and old saves stay accepted.
- **Headless-first verification**: every system is observable through `--dump` or a headless flag;
  `make check` is the whole gate; window-path changes are flagged "needs interactive playtest", never
  reported as verified.
- **Instrument parity**: a node that adds a move to a route teaches the bot that models the route in the
  same node; a band-moving change says "the flip is expected to survive — measure it".
- **ASCII-only strings**, explicit-width integers in hashed state, MSRV 1.75.
- **Canon precedence**: on game content the human-locked story canon (`docs/story/STORY-COMPILE-v1.md`,
  `docs/story/FLAVOR-DRAFT-v0.md`) outranks this file, which outranks `docs/design/*.md`, which outrank
  plans and briefs. Each piece of game content is briefed from the story canon's own §9 entry when its turn
  comes, never guessed ahead. Open design questions go to the owner as one sign-off package of
  recommendations with defaults.

## State
Done (owner, answer Q3): batches 1 to 17 as `CLAUDE.md`'s history records them, including the mimic (cast
batch one) and its post-merge accept-damage 2→7 tuning; the flexible camera console of the terminal backend
(commit f33a80e; the "awaiting human approval" status line of
`docs/superpowers/specs/2026-08-04-flexible-camera-console-design.md` is stale).

Open owner step: **the mimic is not signed off.** It still needs the owner's playtest. That is an owner
step, not a node. It blocks cast batch two and the ending (the road-to-1.0 gate "Human plays the mimic", and
`CLAUDE.md`'s "Only after sign-off ... is cast batch two briefed"), not the nodes before them. It stays
listed here and in the plan until the owner signs it off (owner, answer Q3a).

Baseline: the gate passes on rustc 1.75 (no known red; see `docs/graph.yaml`).

Planned, in this order (owner, answer Q2 for items 1 and 3; item 2's place is an open decision):
1. **The gate first.** The gate pins the 1.75 toolchain (done in the gate command); then a CI workflow that
   runs the gate on every PR, on a runner with `upx` and rustup's 1.75 (without them `make size` skips the
   budget check and `make msrv` falls back to the ambient toolchain, and both still pass). The repository
   has no CI today. This is the first node, B04.
2. Later work found during adoption: moving the inline unit tests to `src/tests/*.rs` (via `#[path]`), so
   that a tester can write unit tests the guard allows (answer Q10), node M05; the
   `suspicious_runtime_symbol_definitions` lint (a warning on rustc 1.100 that the Makefile's `-D warnings`
   turns into an error) on the `read`/`write` FFI at `src/backend_term.rs:56-57`, a node, not a gate change
   (answer Q6), node P04.
3. Then the road-to-1.0 order, after the owner's mimic sign-off above: cast batch two (the coat with the
   first mid-run split-spawn, the lost guy, the tired ones, THE STAGE's dressing, the donkey rung-3
   companion, corpse/tombstone persistence; manifest
   `docs/superpowers/plans/2026-07-27-cast-npc-vault-major.md` §A), then the ending as an exam (§9-I), then
   polish, legibility and ship. Each is briefed from the story canon when its turn comes, so none of them is
   a node yet: their nodes are planned after the mimic sign-off, from the canon's own §9 entries.
4. Online multiplayer (issue #34), beside item 3 and never blocking it: the design doc and sign-off package
   first (D08); then the behaviour-neutral nodes, player extraction (E05), carrier identity (E06) and
   per-viewer presentation (P05); then, after the mimic sign-off, live levels (E07), the tick entry point
   (E08), the session log (S03), the `--sim-mp` gate (S04), the session rules (C03), the transport (P06)
   and join, reconnect and desync (P07). This order is the default of open decision **Multiplayer Q1**.
   Every one of them keeps single-player byte-identical: map and frame goldens, the four band files,
   `--sim-flip`, `xhash` and `tests/fixtures/ref.sav` do not move, `RL14` and `SAVE_VERSION` stay as they
   are, and no worldgen channel is touched, so none of them is a MAJOR.

## Architecture
One binary crate (`Cargo.toml`, edition 2021, `rust-version = "1.75"`). `src/rng.rs` holds the frozen hash
primitives and named channels; `src/content.rs` the content helpers and `PAL_*` palette; `src/gamedef.rs`
the `GameDef` data contract; `src/games/` the cartridge (`contractor.rs`, selected in `games/mod.rs`);
`src/game.rs` the engine core (tiles, entities, worldgen, turns, `apply_input`); `src/save.rs` the save
format, replay and `state_hash`; `src/headless.rs` the dump, solve, sim and world-hash tooling;
`src/render.rs` the 80×30 cell grid; `src/backend_minifb.rs` and `src/backend_term.rs` the two backends;
`src/main.rs` the argument parsing, backend dispatch and most unit tests (an inline `mod tests`). `tests/`
holds the map and frame goldens, the solver and sim band files and the replay fixture
`tests/fixtures/ref.sav`. `docs/` holds the design docs, the story canon and the batch plans. `Makefile`
encodes the gate (`make check`).

## The regime
The graph (`docs/graph.yaml`) holds the gate (the command, its failure pattern and the failures it already
had: none), the paths out of scope (`Cargo.lock`, the packed `rl144-*-upx` release artifacts, `LICENSE`)
and the nodes. The imported nodes (`status: imported`) own the files that existed at adoption and describe
what the code did then: E01 to E04 the engine core, C01 and C02 the cartridge, S01 and S02 save and
headless, P01 to P03 the presentation, M01 to M04 `src/main.rs` and `tests/`, B01 to B03 the build files
and `CLAUDE.md`, D01 to D07 the docs. Work on their code is a new planned node that depends on them. The
planned nodes are the work queue: the multiplayer nodes (State, item 4); B04, M05 and P04 are merged. New work comes from issues,
which triage turns into planned nodes.

## Node spec template
A node spec `nodes/<ID>-<name>.md` has the headings Purpose, Tests, Changes, Gate and Risks, a header row
`| Track | Deps | Unlocks | Size |`, an **Owns:** line, and criteria `- **<ID>-AC-<n>** — … *Verify:* …`. A
node whose change diffs a golden map layout names the owner's MAJOR sign-off in its Risks before it is
built; a node that moves a band names the band files it re-baselines and carries the flip sign-off line.

## Open decisions
- **AGENTS.md is a symlink to CLAUDE.md** (answer Q5): the "Building a node" section lives in `CLAUDE.md`.
  At a commit, `git show <rev>:AGENTS.md` yields the symlink's target, not the text, so the checkers read no
  **Spec files:** line from a commit and fall back to their default list (`SPEC.md`, `docs/graph.yaml`,
  `nodes/`), which is the same list. Default: keep the symlink, and keep the spec files list equal to that
  default; widening it needs AGENTS.md to become a real file first.
- **Who may write `CLAUDE.md`**: its done-rule 6 has a change update it in the same change, so
  `.noodlebot/roles.yaml` drops it (and `AGENTS.md`) from the guard's spec paths, and it belongs to the
  `project` area. Default: a node that makes a `CLAUDE.md` invariant false updates `CLAUDE.md` only when it
  owns it or depends on its owner, as the owns rule says; otherwise the change is a follow-up node.
- **Unit tests before the move**: the guard lets only the implementer write `src/*.rs`, where every unit
  test lives, so a tester can add no compiled unit test until the inline tests move to `src/tests/*.rs`.
  Default: the test move is the first node after the CI node, and a node before it takes its red target from
  a build or a headless mode (`--dump`, `--solve`, `--sim`), not from a new unit test.
- **Order of the adoption follow-ups** (planned item 2): the answers place the gate first and the
  road-to-1.0 work after it, but not the follow-ups found during adoption. Default: the test move, then the
  FFI lint node, both after the CI node and before cast batch two. The graph carries the default as deps:
  M05 depends on B04, P04 on M05.
- **Approval of the test move** (node M05's decision; settled by the owner on the plan's spec PR, 2026-11-24):
  the settled decision **Tests the imported criteria name** below has the test move need the owner's approval
  as a move of frozen tests. Decision: approved. It covers moving every inline unit test to `src/tests/`,
  the indentation change that comes with it, and the five `include_str!` paths of `golden_dumps` re-pointed to the
  same golden files from `src/tests/` (owner's answer Q1 (a) on issue #21, 2026-11-25), as long as every test keeps its name and its body (checked by
  the sorted `cargo test -- --list` output staying identical on both builds). It does not cover a change to
  any test's assertions or behaviour. The session that builds M05 does not stop to ask.
- **Golden and band re-baselines**: the goldens and band files under `tests/` are re-generated after an
  implementation, so the guard's tester-only paths are narrowed to `src/tests/**` and `tests/fixtures/**`.
  Default: an implementer re-baselines `tests/golden/*` or `tests/*-band.json` only when the node's spec
  says so (with the MAJOR sign-off for a map-layout change). For the files the imported criteria name, the
  settled entry below narrows this.
- **Tests the imported criteria name** (settled by the owner on PR 5, 2026-11-19): the criteria of E01 to E04
  name 186 unit tests in `src/main.rs` (the `main-tests` area) and, through `Makefile` targets, the map and
  frame goldens, the band files and `tests/fixtures/ref.sav`. The node skill freezes the tests an imported
  node's criteria name: a later node may add cases, and changes or removes one only with the owner's approval.
  Decision: the owner's MAJOR sign-off, or a band re-baseline that a node's spec names, is that approval for
  the files that spec names; any other change to a named golden, such as a frame golden re-baselined for a
  render change, needs the owner's approval too, so for these files this narrows **Golden and band
  re-baselines**. The test move keeps each named test's name and body, needs the owner's approval as a move
  of frozen tests, and is followed by a spec PR that points the *Verify:* lines at the new files.
- **Gate run time and CI evidence**: the whole gate takes about 35 minutes and there is no CI yet. Default:
  once the CI node (B04) lands, CI runs the gate on every PR and a session runs the quick gate locally; until then
  a node's PR records a local run of the gate command on its head commit as its evidence.
- **Online multiplayer sign-off package** (issue #34): the owner's open questions, one package of
  recommendations with defaults. The design doc (D08) records the owner's answers; each multiplayer node
  names in its `decisions` the questions its criteria rest on, and its criteria state the defaults: an answer
  that differs from a default is a spec PR on the nodes it touches before they are built.
  - **Multiplayer Q1: order against road-to-1.0.** Default: the design doc now; E05, E06 and P05 (behaviour-
    neutral) may be built alongside the cast work; E07 and every node after it waits for the owner's mimic
    sign-off (State) and never blocks a road-to-1.0 node.
  - **Multiplayer Q2: meaning of "real time".** Default: server-clocked ticks; a late input lands in the next
    tick and a missing input is no action. Rejected: a turn barrier where the world waits for every player.
  - **Multiplayer Q3: cadence.** Default, as dials on `BalanceDef`: 10 ticks a second, a player acts at most
    once every 2 ticks, monsters act once every 3.
  - **Multiplayer Q4: the light clock.** Default: light burns per player action, as today; idle ticks are
    free, so the solver's turn budget and `START_LIGHT` keep their meaning. Alternative: burn per tick, which
    needs a new derivation.
  - **Multiplayer Q5: player cap.** Default: 4.
  - **Multiplayer Q6: player versus player.** Default: players block each other; a bump is an attack with the
    existing combat math and the full violence tax and mood cost. Alternative: no player damage, a bump swaps
    places.
  - **Multiplayer Q7: death.** Default: a dead player drops held items on their tile and spectates until the
    session ends. Alternative: re-entry from the overworld, per canon §9-J's resurrection.
  - **Multiplayer Q8: win.** Default: the extraction race of canon §10, rung three: the first carrier to
    bring the objective to root D1's `<` wins, and the session ends for everyone.
  - **Multiplayer Q9: mercy scope.** Default: every mercy field is keyed by player, so a monster becalmed by
    one player is not becalmed toward another; a story brief settles it before the session rules (C03).
  - **Multiplayer Q10: transport and server.** Default: TCP through `std::net` with no-delay set; the server
    is a `--serve` mode of the `net` build of this crate, with its own size checkpoint outside the floppy
    budget.
  - **Multiplayer Q11: joining.** Default: a player may join at any time by replaying the session log, and
    enters on overworld screen 1.
  - **Multiplayer Q12: frozen tests and moved state** (raised by triage, not in issue #34): the unit tests
    the imported criteria name read the state E05, E06 and E07 move (`g.px`, `g.hp`, `g.monsters`, a
    monster's `calm` or `regard`, ...), so moving it breaks their compilation, and changing a frozen test
    needs the owner's approval (settled decision **Tests the imported criteria name**). Default: approve, for
    those three nodes only, a mechanical edit of the access paths in the frozen tests (for example `g.hp` to
    player 0's `hp`), with every test keeping its name, its assertions and its behaviour, checked by the
    sorted `cargo test -- --list` output staying identical on both builds and a recorded diff that changes
    access paths only. Alternative: `Game` dereferences to player 0 (and to player 0's level), so the frozen
    tests compile unchanged, at the cost of engine code that can silently mean "player 0".

## Conventions
Branches `node/<ID>-<name>` and `spec/<topic>`; sizes S (under a day), M (two or three days), L (more); a
node is done when its gate passes (in CI once the CI node lands; see the open decisions) and its PR is
merged. Commit messages and the `CLAUDE.md` status entries follow the repository's existing style.

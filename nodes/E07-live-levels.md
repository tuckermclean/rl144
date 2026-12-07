# E07 — live-levels

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | E05, E04, M05, P01, P02, P03, S01, S02 | E08 | L |

**Owns:** nothing new; it changes `src/game.rs` (E04), `src/save.rs` (S01), `src/headless.rs` (S02),
`src/render.rs` (P01), `src/backend_minifb.rs` (P02) and `src/backend_term.rs` (P03), and adds tests under
`src/tests/` (M05).
**Resolves:** #34

## Purpose
Only one level is live: `map`, `monsters`, `items` and `blocks` on `Game` are the current level, and the
others are parked in `saved` (`LevelState`) and `worlds`. Players on different depths, or in different
worlds, need each of their levels live at once. This node holds a live level for every (world, depth) a
player stands on, has each player act against their own level, and parks a level as today once no player
is on it. With one player it is exactly today's behaviour. It waits for the owner's mimic sign-off
(**Multiplayer Q1**): the open decision **Mimic sign-off** is in its `decisions`, and an answer to Q1
recorded in the design doc does not settle it.

## Tests
New unit tests in `src/tests/main.rs` with two players, driven through E05's acting function (stairs, a
portal). The frozen tests that read `g.map`, `g.monsters`, `g.items` or `g.blocks` change as the owner's
answer to **Multiplayer Q12** allows. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet live_levels`.

## Changes
1. `src/game.rs`: the live level state (map, monsters, items, blocks and the per-level fields that go with
   them) held per (world, depth), one entry for each level a player is on; each player's actions,
   `monsters_act()` and `compute_fov()` use the level of the player concerned.
2. `src/game.rs`: a level is parked into `saved`/`worlds` when its last player leaves, and restored from
   there when a player arrives, exactly as a stair transition does today; visited levels are never
   regenerated.
3. `src/save.rs`: `state_hash` covers every live level; a one-player game hashes as today.
4. `src/render.rs`, `src/headless.rs` and both backends: their reads of the current level read player 0's
   level.

## Gate
- **E07-AC-1** — Two players on different depths each have their level live: player 1 descending leaves player 0's level as it was and player 1 acts against the new level's map, monsters and items. *Verify:* unit test `live_levels_two_depths_at_once` in `src/tests/main.rs`.
- **E07-AC-2** — Two players on one level share it: a monster killed or an item picked up by player 0 is gone for player 1. *Verify:* unit test `live_levels_one_level_is_shared` in `src/tests/main.rs`.
- **E07-AC-3** — A level with no player parks, and comes back the same: after its last player leaves and a player returns, the level's state (and its part of `state_hash`) equals what it was when parked. *Verify:* unit test `live_levels_park_and_restore` in `src/tests/main.rs`.
- **E07-AC-4** — `state_hash` covers every live level, and a one-player game hashes as today: `--replay tests/fixtures/ref.sav` prints the same hash before and after. *Verify:* unit test `live_levels_state_hash_covers_every_level` and both `--replay` outputs, recorded in the PR.
- **E07-AC-5** — Single-player is byte-identical: the gate passes with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed, and `SAVE_VERSION` stays 11. *Verify:* the CI run (B04) on the PR's head commit and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures` (empty), recorded in the PR.
- **E07-AC-6** — The frozen tests change only as the owner's answer to Multiplayer Q12 allows: the sorted `cargo test -- --list` output is the same before and after on both builds, apart from the added `live_levels_*` tests, and the recorded diff of the existing tests changes access paths only. *Verify:* the lists, their `diff`s and the test diff, recorded in the PR.
- **E07-AC-7** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- Monsters never act on a level the player just arrived on (`CLAUDE.md`, the early returns after stair
  transitions). With several players, that rule holds per arriving player; E08 settles it under the tick.
- Portals and authored floors are keyed by `WorldId`; a live level is keyed by world and depth, not depth
  alone.
- Worldgen is untouched: levels are generated on the same channels in the same order on first visit, so no
  golden moves; a change here that diffs a map golden is a bug, not a MAJOR.

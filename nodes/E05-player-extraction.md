# E05 — player-extraction

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| now | D08, E04, M05, P01, P02, P03, S01, S02 | E06, E07, P05 | L |

**Owns:** nothing new; it changes `src/game.rs` (E04), `src/save.rs` (S01), `src/headless.rs` (S02),
`src/render.rs` (P01), `src/backend_minifb.rs` (P02), `src/backend_term.rs` (P03), and adds tests under
`src/tests/` (M05).
**Resolves:** #34

## Purpose
One player is baked into `Game` (`struct Game` at `src/game.rs:482` at 4d856ed, `px` at `:496`): `px`,
`py`, `hp`, `maxhp`, `atk`, `light`, `held`,
`has_objective`, `kills`, `spared`, `mood_sum`, `mood_count`, `dead`, `won`, `seen`, `vis` and `msgs` are
scalar fields, and so is the per-run `flavor_rng`. Online multiplayer (D08) needs each of them per player.
This node moves them, with the presentation-only per-player fields of the exclusion set (`killer`, `facing`,
`echo`, `fx_hit`, `mcguffin_last_line_turn` and the others the design doc lists), into a per-player state
held in a table on `Game` and indexed by a player id of explicit width. The acting half of `apply_input`
takes the acting player's id; `apply_input` passes player 0. A game made by `Game::new` or
`Game::new_overworld` has one player, and behaves, hashes and renders exactly as today. It is behaviour-
neutral, so it may be built alongside the cast work (SPEC.md, **Multiplayer Q1**).

## Tests
New unit tests in `src/tests/main.rs`: one player after `Game::new` and `Game::new_overworld`; a second
player added through the core function of Changes item 3 holds independent state; `state_hash` sees player
1's state; player 0's flavor stream is today's. The frozen tests that read the moved fields change their
access paths only, as the owner's answer to **Multiplayer Q12** allows (default: a mechanical edit, names,
assertions and behaviour kept). The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet player_table`.

## Changes
1. `src/game.rs`: a per-player state type holding the fields Purpose lists, a table of them on `Game`
   indexed by a player id (explicit-width integer), and every engine read and write of those fields going
   through the acting or viewed player.
2. `src/game.rs`: the acting half of `apply_input` takes the acting player's id; `apply_input(b)` acts as
   player 0, then runs `monsters_act()` and `compute_fov()` as today. Until the tick entry point (E08)
   brings the nearest-player rule, `monsters_act()` targets player 0 only: a monster chases and attacks
   player 0, and a second player is never its target.
3. `src/game.rs`: a core function that adds a player, placed at player 0's start position on player 0's
   level (the join rule of Q11 is E08's), up to the player cap of Q5 (a constant here; E08 makes it a
   `BalanceDef` dial).
4. `src/game.rs`: per-player `flavor_rng` and log; player 0's flavor stream is the channel it is today, and
   player k's (k > 0) a distinct named channel that includes k.
5. `src/save.rs`: `state_hash` covers every player, and a one-player game hashes exactly as today; its doc
   comment's exclusion set names the per-player presentation fields.
6. `src/render.rs`, `src/headless.rs` and both backends: their reads of the moved fields read player 0.

## Gate
- **E05-AC-1** — The fields Purpose lists live on a per-player state, one per player, in a table on `Game` indexed by an explicit-width player id; `Game` keeps none of them as a field of its own. *Verify:* the PR's diff of `struct Game` and the new type, and the unit test `player_table_holds_each_players_state` in `src/tests/main.rs`.
- **E05-AC-2** — `Game::new(seed)` and `Game::new_overworld(seed)` hold exactly one player, id 0. *Verify:* unit test `player_table_one_player_after_new` in `src/tests/main.rs`.
- **E05-AC-3** — A second player added through the core function holds independent state: changing player 1's position, `hp`, `light` or `held` changes none of player 0's, and an action taken as player 1 moves player 1 only. *Verify:* unit test `player_table_second_player_is_independent` in `src/tests/main.rs`.
- **E05-AC-4** — `state_hash` covers every player: two games that differ only in player 1's state hash differently, and a one-player game hashes as today, so `--replay tests/fixtures/ref.sav` prints the same hash before and after. *Verify:* unit test `player_table_state_hash_covers_every_player` in `src/tests/main.rs`, and both `--replay` outputs recorded in the PR.
- **E05-AC-5** — Each player has its own flavor stream and log; player 0's flavor stream draws what today's `flavor_rng` draws for the same seed. *Verify:* unit test `player_table_flavor_stream_per_player` in `src/tests/main.rs`.
- **E05-AC-6** — Single-player is byte-identical: the gate passes with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed, and `SAVE_VERSION` stays 11. *Verify:* the CI run (B04) on the PR's head commit, `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures` (empty) and `grep -n "SAVE_VERSION" src/save.rs`, recorded in the PR.
- **E05-AC-7** — The frozen tests change only as the owner's answer to Multiplayer Q12 allows: the sorted `cargo test -- --list` output is the same before and after on both builds, apart from the added `player_table_*` tests, and the recorded diff of the existing tests changes access paths only. *Verify:* the four lists and their `diff`s, and the test diff, recorded in the PR.
- **E05-AC-8** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- `src/game.rs` is 4,563 lines with 184 reads of these fields, and 409 test lines read them: an L node. The
  owner's answer to Q12 decides whether the frozen tests' access paths change; if it is the `Deref`
  alternative, E05-AC-7 is met with no test edit at all.
- `state_hash` must keep its byte order for one player, or `xhash` still passes (both backends agree) while
  every recorded hash changes: E05-AC-4's `--replay` comparison is the check.
- The overworld is exempt from light burn per player as today; nothing here changes the light clock (Q4 is
  E08's).
- Core hashed state stays explicit-width: the player id and the table's indices that feed `state_hash` are
  `u8`/`u32`, not `usize`.

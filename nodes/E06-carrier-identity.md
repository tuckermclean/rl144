# E06 — carrier-identity

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| now | E05, E04, M05, S01 | C03, E08 | M |

**Owns:** nothing new; it changes `src/game.rs` (E04) and `src/save.rs` (S01), and adds tests under
`src/tests/` (M05).
**Resolves:** #34

## Purpose
A monster's mercy state names "the player": `Monster::regard`, `calm`, `awe`, `yielded`, `struck_player`,
`dividend_paid` and `disarm_regard_paid` (and the other hashed mercy fields the design doc lists) have no
carrier. The story canon's §10, habit 2, asks for "Regard/becalm states keyed to a CARRIER IDENTITY field,
not 'the player.' Identical in single-player; decisive later." This node keys every one of them by the
player id E05 introduced, so that, by the default of **Multiplayer Q9**, a monster becalmed by one player is
not becalmed toward another. With one player it behaves and hashes exactly as today, so it may be built
alongside the cast work (**Multiplayer Q1**).

## Tests
New unit tests in `src/tests/main.rs` with two players (E05's core function), driving player 1 through the
acting function of E05. The frozen tests that read the moved fields change as the owner's answer to
**Multiplayer Q12** allows. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet carrier_identity`.

## Changes
1. `src/game.rs`: each mercy field of `Monster` is held per carrier (player id), read and written for the
   acting player; `receptivity()`, `resolve_awe`, `monsters_act_and_resolve_awe`, the dividend and the
   set-down-for-regard guard read the entry of the player concerned.
2. `src/game.rs`: a monster's decisions toward a player read that player's entry: the swap of places on a
   bump of a calm monster (`Game::try_move_player`; the `calm` doc comment, `src/game.rs:288-289` at
   4d856ed) reads the bumping player's entry, and `monsters_act()`'s attack reads its target's entry.
   Until E08 brings the nearest-player rule, `monsters_act()` targets player 0 only (E05), so a monster
   strikes only player 0.
3. `src/save.rs`: `state_hash` covers each carrier's entries; a one-player game hashes as today.

## Gate
- **E06-AC-1** — Each mercy field Purpose names is held per carrier: a monster becalmed by player 0 has player 1's entry untouched (not calm, regard unchanged). *Verify:* unit test `carrier_identity_becalm_is_per_player` in `src/tests/main.rs`.
- **E06-AC-2** — A monster's behaviour toward a player reads that player's entry: a monster calm toward player 0 swaps places with player 0 on player 0's bump, and player 1's bump attacks it; a monster calm toward player 1 only still attacks player 0, its target (E05); and a monster that strikes player 0 is marked as having struck player 0 only (`struck_player` for player 1 stays false). *Verify:* unit test `carrier_identity_behaviour_reads_the_carrier` in `src/tests/main.rs`.
- **E06-AC-3** — `state_hash` covers every carrier's entries, and a one-player game hashes as today: `--replay tests/fixtures/ref.sav` prints the same hash before and after. *Verify:* unit test `carrier_identity_state_hash_covers_every_carrier` in `src/tests/main.rs`, and both `--replay` outputs recorded in the PR.
- **E06-AC-4** — Single-player is byte-identical: the gate passes (the four `--sim` bands and `--sim-flip` included) with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed, and `SAVE_VERSION` stays 11. *Verify:* the CI run (B04) on the PR's head commit and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures` (empty), recorded in the PR.
- **E06-AC-5** — The frozen tests change only as the owner's answer to Multiplayer Q12 allows: the sorted `cargo test -- --list` output is the same before and after on both builds, apart from the added `carrier_identity_*` tests, and the recorded diff of the existing tests changes access paths only. *Verify:* the lists, their `diff`s and the test diff, recorded in the PR.
- **E06-AC-6** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The criteria state Q9's default (mercy per player). If the owner answers otherwise (D08-AC-5), a spec PR
  rewrites E06-AC-1 and E06-AC-2 before this node is built.
- Mercy is run-defining and hashed: an entry read for the wrong player is a silent bug with one player
  only if the id is wrong for player 0, which E06-AC-3 and E06-AC-4 catch; the two-player cases need the
  new tests.
- The awe reads keep the pre-chase snapshot discipline (`CLAUDE.md`); keying them by player must not move
  a read after the chase.
- The flip is expected to survive — measure it: no band may move, and the gate's `--sim-flip` shows it.

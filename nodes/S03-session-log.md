# S03 — session-log

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | E08, B02, B03, M01, M04, M05, S01 | P06, P07, S04 | M |

**Owns:** nothing new; it changes `src/save.rs` (S01), `src/main.rs` (M01), `Makefile` (B02) and
`CLAUDE.md` (B03), and adds a fixture under `tests/fixtures/` (M04) and tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
A save is one input stream (`RL14` | version | seed | input bytes, `src/save.rs:16`), and `replay()`
rebuilds a single-player run from it. A shared session is a seed plus per-tick frames with join and leave
events (E08), so it needs its own format. The session log is what a late joiner replays to catch up (P07),
what the server keeps as the session's result, and what `--replay` and `make xhash` check. `RL14` and
`SAVE_VERSION` are untouched. It waits for the owner's mimic sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
New unit tests in `src/tests/main.rs` (round trip, replay equals live), a session fixture in
`tests/fixtures/`, and `make xhash` replaying it. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet session_log`.

## Changes
1. `src/save.rs`: the session log format (a magic of its own, not `RL14`; a version byte; the seed as
   `u64` little-endian; then each tick's join and leave events and `(player id, byte)` entries, with runs of
   empty ticks encoded compactly), its builder and parser, and a session replay that steps E08's tick
   function and returns the `Game`.
2. `src/main.rs`: `--replay <file>` reads the magic and replays a session log as well as a save, printing
   the hash in the same form.
3. `tests/fixtures/`: a session log with at least two players, a join after tick 0, a leave, and players on
   two depths.
4. `Makefile`: `xhash` also replays the session fixture through both backends and requires the two hashes to
   match, printing `xhash: FAIL` on a mismatch.
5. `CLAUDE.md`: the save doctrine names the session log beside `RL14`.

## Gate
- **S03-AC-1** — A session log round-trips: parse after build gives back the seed, events and frames, and a truncated or wrong-magic file is rejected without a panic. *Verify:* unit test `session_log_round_trip` in `src/tests/main.rs`.
- **S03-AC-2** — Replay equals live play: a game ticked live through a list of frames and the replay of the log built from those frames have the same `state_hash`. *Verify:* unit test `session_log_replay_equals_live` in `src/tests/main.rs`.
- **S03-AC-3** — `--replay` takes a session log and prints its hash, and an `RL14` save replays as before: `--replay tests/fixtures/ref.sav` prints the same hash before and after. *Verify:* both commands' output, recorded in the PR.
- **S03-AC-4** — `make xhash` replays the session fixture through both backends and passes, and prints `xhash: FAIL` when the two hashes differ. *Verify:* `make xhash` output in the PR, and the Makefile diff.
- **S03-AC-5** — `RL14` and `SAVE_VERSION` are untouched and single-player is byte-identical: the gate passes with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* `grep -n "SAVE_VERSION\|RL14" src/save.rs` before and after, `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty) and the CI run (B04) on the PR's head commit, recorded in the PR.
- **S03-AC-6** — `CLAUDE.md` names the session log and its place in `xhash`. *Verify:* the PR's diff of `CLAUDE.md`.
- **S03-AC-7** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The fixture is made by the engine, not by hand: if a later node changes the session's outcome, the fixture
  is re-made only when that node's spec says so.
- Hashed state stays explicit-width in the format: player ids and tick numbers are fixed-width integers.
- The session log is not a save: it carries no `SAVE_VERSION`, and an old binary rejects it by its magic.

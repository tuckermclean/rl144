# P07 — join-desync

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | P06, C03, S03, M05 | none | M |

**Owns:** nothing new; it changes `src/net.rs` (P06) and adds tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
The transport (P06) runs a session whose players are there from the start. A real session has players who
join late, drop and come back, and clients whose state may diverge. By **Multiplayer Q11**'s default, a
player may join at any time: the joining client fetches the session log (S03) and replays it to the present,
as `replay()` rebuilds a run today, then follows the frames. A reconnecting player does the same. Clients
report `state_hash` every N ticks, and the server flags a mismatch as a desync. This node ends issue #34's
"Done when": two terminal clients on one machine finish a shared session through a local server, their
hashes agree at every check, and the saved session log replays to the same hash on both backends. It waits
for the owner's mimic sign-off (**Multiplayer Q1**).

## Tests
Unit tests over the in-memory transport (P06), with the `net` feature. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet --features net net_join`.

## Changes
1. `src/net.rs`: a joining or reconnecting client receives the session log so far, replays it, and then
   applies frames from the tick after the log's end; the server keeps a disconnected player's entry until it
   reconnects or the session ends.
2. `src/net.rs`: clients send `state_hash` every N ticks (N a constant of the crust); the server compares
   each with its own hash at that tick and logs a desync naming the player and the tick.

## Gate
- **P07-AC-1** — A client that joins at tick T catches up by replaying the session log and then has the server's `state_hash` at every later check. *Verify:* unit test `net_join_late_catches_up`, with `--features net`.
- **P07-AC-2** — A client that drops and reconnects catches up the same way, and its player keeps its state. *Verify:* unit test `net_join_reconnect_catches_up`, with `--features net`.
- **P07-AC-3** — A client whose state diverges is flagged: the server reports a desync naming the player and the tick of the first mismatched check, and no desync is reported in a session where nothing diverges. *Verify:* unit test `net_join_desync_is_flagged`, with `--features net`.
- **P07-AC-4** — Two terminal clients on one machine finish a shared session (a win, or every player dead) through a local `--serve`; the server reports no desync at any check; the saved session log replays to the server's final hash on both the window and the terminal build. *Verify:* a recorded run (commands, the server's output, the log, and `--replay` output on both builds) in the PR; needs interactive playtest.
- **P07-AC-5** — The gate passes on the PR's head commit with no golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* the CI run (B04) and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty), recorded in the PR.
- **P07-AC-6** — The stripped and packed sizes of the floppy builds are unchanged, and the `net` builds' sizes are recorded before and after with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The criteria state Q11's default. An answer that differs (D08-AC-5) is a spec PR on this node before it is
  built.
- Catch-up time grows with the session's length; a long session's join replays every tick. Snapshots would
  send world state, which the model forbids; if replay is too slow, that is a design question for the
  owner, not a fix here.
- The hash check proves divergence, not its cause; finding a desync's cause is later work.

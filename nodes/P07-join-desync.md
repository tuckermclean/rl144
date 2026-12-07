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
as `replay()` rebuilds a run today, then follows the frames. A reconnecting player does the same, and
proves who it is with a reconnect token the server issued to that player when it joined (D08's trust
model), so no one can reconnect as a dropped player whose token they do not hold. Clients
report `state_hash` every N ticks, and the server flags a mismatch as a desync. This node ends issue #34's
"Done when": two terminal clients on one machine finish a shared session through a local server, their
hashes agree at every check, and the saved session log replays to the same hash on both backends. It waits
for the owner's mimic sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
Unit tests over the in-memory transport (P06), in `src/tests/net.rs`, with the `net` feature, including a
hostile client that reconnects with a missing, wrong or stolen token. Like P06's, they advance ticks by
hand through the server's tick source, with no sleep and no clock read. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet --features net net_join`.

## Changes
1. `src/net.rs`: a joining or reconnecting client receives the session log so far, in messages each
   within P06's wire bound, replays it, and then applies frames from the tick after the log's end; the
   server keeps a disconnected player's entry until it reconnects or the session ends.
2. `src/net.rs`: clients send `state_hash` every N ticks (N a constant of the crust); the server compares
   each with its own hash at that tick and logs a desync naming the player and the tick.
3. `src/net.rs`: on a join the server issues the new player a reconnect token, drawn from an entropy
   source in the crust (never from the session's seed, which every client knows), and sends it to that
   client only; the token is in no frame, no session log and no `state_hash`. A reconnect is accepted only
   with the token of a disconnected player and takes that player's entry; one with a missing or wrong
   token, or with the token of a player still connected, is refused and changes nothing.

## Gate
- **P07-AC-1** — A client that joins at tick T catches up by replaying the session log, received in messages each within P06's wire bound (the test's log is longer than one bound), and then has the server's `state_hash` at every later check. *Verify:* unit test `net_join_late_catches_up`, with `--features net`.
- **P07-AC-2** — A client that drops and reconnects with its reconnect token catches up the same way, and its player keeps its state. *Verify:* unit test `net_join_reconnect_catches_up`, with `--features net`.
- **P07-AC-3** — A client whose state diverges is flagged: the server reports a desync naming the player and the tick of the first mismatched check, and no desync is reported in a session where nothing diverges. *Verify:* unit test `net_join_desync_is_flagged`, with `--features net`.
- **P07-AC-4** — Two terminal clients on one machine finish a shared session (a win, or every player dead) through a local `--serve`; the server reports no desync at any check; the saved session log replays to the server's final hash on both the window and the terminal build. *Verify:* a recorded run (commands, the server's output, the log, and `--replay` output on both builds) in the PR; needs interactive playtest.
- **P07-AC-5** — The gate passes on the PR's head commit with no golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* the CI run (B04) and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty), recorded in the PR.
- **P07-AC-6** — The stripped and packed sizes of the floppy builds are unchanged, and the `net` builds' sizes are recorded before and after with the delta and the toolchain. *Verify:* `make targets` output in the PR.
- **P07-AC-7** — A reconnect needs the token the server issued: a hostile client reconnecting with no token, a wrong token, or the token of a player still connected is refused and the session's frames and `state_hash` are unchanged by it; the dropped player's own token reconnects it; and no token appears in a frame, the session log or `state_hash`. *Verify:* unit test `net_join_reconnect_needs_token`, with `--features net`.
- **P07-AC-8** — No net test sleeps or reads the clock. *Verify:* `grep -nE "sleep|Instant|SystemTime" src/tests/net.rs` (empty), recorded in the PR.

## Risks
- The criteria state Q11's default. An answer that differs (D08-AC-5) is a spec PR on this node before it is
  built.
- The token's entropy is a platform read in the crust (`src/net.rs`), never in the core; it never feeds
  the core or the hash, so replay stays deterministic. `std` has no public random API; the keys of
  `std::collections::hash_map::RandomState` (random per process) are a std-only source, so no crate is
  needed.
- Catch-up time grows with the session's length; a long session's join replays every tick. Snapshots would
  send world state, which the model forbids; if replay is too slow, that is a design question for the
  owner, not a fix here.
- The hash check proves divergence, not its cause; finding a desync's cause is later work.

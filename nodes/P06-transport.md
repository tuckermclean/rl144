# P06 — transport

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | P05, S03, B01, B02, B03, M01, M05, P02, P03, S01 | P07 | L |

**Owns:** `src/net.rs`, the network crust: the TCP server and client loops behind the `net` feature. It
also changes `Cargo.toml` (B01), `Makefile` (B02), `CLAUDE.md` (B03), `src/main.rs` (M01),
`src/save.rs` (S01), `src/backend_minifb.rs` (P02) and `src/backend_term.rs` (P03), and adds tests under
`src/tests/` (M05).
**Resolves:** #34

## Purpose
The shared session so far runs in one process (S04). This node puts it on the wire, by the default of
**Multiplayer Q10**: TCP through `std::net` with no-delay set, a server that is a `--serve` mode of the
`net` build of this crate, and `--connect` in both backends. The server owns the tick clock, stamps each
client's input byte into the current tick, and broadcasts every tick's frame, empty or not. Clients apply
confirmed frames only (no prediction, no rollback) and draw their own player through the viewer variants
(P05), tweening between ticks. Only input bytes and frames cross the wire, never world state. The server
trusts a client with nothing but input bytes for the player it gave the client's connection (D08's trust
model), and this node tests each rule of that model with a hostile client over the in-memory transport.
Everything is behind a `net` feature, off by default, so the floppy builds do not grow by a byte; the
dependencies stay frozen (`std::net` only). It waits for the owner's mimic sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
The frame codec's unit tests, an in-memory transport test (a server and two clients over in-memory
channels, no socket) and the hostile-client tests, in `src/tests/net.rs` declared from `src/net.rs`, run
with the `net` feature. The tests drive the server loop with a hand-driven tick source: each tick is
advanced by the test, with no sleep and no clock read, so they take no wall time and no timing. The red
target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet --features net net_`.
The socket path needs an interactive playtest.

## Changes
1. `Cargo.toml`: a `net` feature, off by default, adding no dependency.
2. `src/save.rs`: the frame codec (a tick's frame to bytes and back), pure data in the core beside the
   session log, with no platform call.
3. `src/net.rs`: the server loop (accept clients, stamp inputs, broadcast frames, step its own `Game`,
   write the session log) and the client loop (send input bytes, receive frames, step the `Game`), over a
   transport trait with a TCP implementation (`TcpStream` with `set_nodelay(true)`) and an in-memory one for
   tests. The server loop takes its tick source as a parameter: `--serve` passes a clock at the
   `BalanceDef` rate, and the tests pass a source they advance by hand.
4. `src/main.rs`: `mod net` and the `--serve [addr]` and `--connect <addr>` flags, behind `cfg(feature =
   "net")`, which `CLAUDE.md` allows in `main.rs` dispatch. `--serve` with no address binds 127.0.0.1;
   another interface is bound only when its address is given.
5. `src/backend_minifb.rs` and `src/backend_term.rs`: a client mode that renders the local player through
   the viewer variants and tweens between ticks.
6. `Makefile`: `check` builds and tests the `net` feature for both backends; `make targets` reports the
   `net` builds' stripped and packed sizes as a checkpoint outside the floppy budget.
7. `CLAUDE.md`: the project shape names `src/net.rs` and the `net` feature (with the justification for the
   new module), and the core/crust section places sockets, clocks and threads in the crust.
8. `src/net.rs`: the trust model (D08). The server gives each connection its player id and puts a client's
   inputs in the frame under that id only; a client message never names a player id the server reads. It
   accepts as an action only a byte of the input vocabulary that the tick entry point (E08) acts on: 0 to
   4, 7 to 16, and the by-kind bytes below 17 plus twice the number of item kinds (the reconstruction bytes
   5 and 6 rebuild a run and are not actions in a session); any other byte is dropped. It refuses a connection
   past the player cap (**Multiplayer Q5**). Every length read from the wire, on the server and on the
   client, is checked against a constant bound of the crust before anything is allocated for it, and a
   length past the bound, a truncated message or a malformed one drops the connection without a panic. The
   server never blocks on a client: it queues each client's outbound frames up to a bound and drops a
   client whose queue is full.

## Gate
- **P06-AC-1** — The frame codec round-trips every frame shape (empty, joins and leaves, up to the cap's entries) and rejects malformed bytes without a panic. *Verify:* unit test `net_frame_codec_round_trip` (the red target's filter).
- **P06-AC-2** — Over the in-memory transport, a server and two clients run 1,000 ticks with inputs, the test advancing each tick by hand through the server's tick source, and both clients end with the server's `state_hash` and the same session log. *Verify:* unit test `net_in_memory_session_converges`, with `--features net`.
- **P06-AC-3** — The floppy builds do not grow: the stripped and packed sizes of the default window build and of the terminal build are the same before and after. *Verify:* `make targets` output before and after, with the toolchain, recorded in the PR.
- **P06-AC-4** — The dependencies stay frozen: `[dependencies]` in `Cargo.toml` is unchanged, and the `net` feature adds no crate: `cargo tree -e normal` prints the same with and without `--features net`, for the window build (default features) and for the terminal build (`--no-default-features --features backend-term`). *Verify:* the `Cargo.toml` diff and the four `cargo tree -e normal` outputs with their two `diff`s (both empty), recorded in the PR.
- **P06-AC-5** — The core stays clean: no `cfg`, socket, clock or thread is added to a core file (`rng`, `content`, `gamedef`, `games/`, `game`, `save`, `headless`, `render`). *Verify:* `git diff origin/main...HEAD -- src/rng.rs src/content.rs src/gamedef.rs src/games src/game.rs src/save.rs src/headless.rs src/render.rs | grep -nE "^\+.*(cfg|std::(net|time|thread))"` (empty), recorded in the PR.
- **P06-AC-6** — `make check` builds and tests the `net` feature on both backends, and `make targets` prints the `net` builds' sizes. *Verify:* the Makefile diff and the outputs, recorded in the PR.
- **P06-AC-7** — A local `--serve` and two terminal clients (`--connect 127.0.0.1:<port>`) play a session on one machine, and the server's session log replays to the server's final hash. *Verify:* a recorded run (commands, the log, `--replay` output) in the PR; needs interactive playtest.
- **P06-AC-8** — `CLAUDE.md` names `src/net.rs`, the `net` feature and where sockets, clocks and threads live. *Verify:* the PR's diff of `CLAUDE.md`.
- **P06-AC-9** — The gate passes on the PR's head commit with no golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* the CI run (B04) and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty), recorded in the PR.
- **P06-AC-10** — The server loop takes its tick source as a parameter, and no net test sleeps or reads the clock: every in-memory test advances its ticks by hand. *Verify:* the signature in `src/net.rs` and `grep -nE "sleep|Instant|SystemTime" src/tests/net.rs` (empty), recorded in the PR.
- **P06-AC-11** — `--serve` binds 127.0.0.1 unless given an address: the address it resolves with no argument is a loopback one, and an explicit address is used as given. *Verify:* unit test `net_serve_defaults_to_loopback`, with `--features net` (it checks the resolved address, with no socket).
- **P06-AC-12** — The server assigns each connection's player id and ignores any id a hostile client claims: a client whose messages carry another player's id (a forged frame entry or join event) puts its inputs in the frame under its own id only, and the other player's entries are unchanged. *Verify:* unit test `net_hostile_claimed_id_is_ignored`, with `--features net`.
- **P06-AC-13** — Only input-vocabulary bytes are accepted: a hostile client sending every byte value 0 to 255 gets into the frames exactly the bytes Changes item 8 accepts, and the session's `state_hash` equals that of a session sent only those bytes. *Verify:* unit test `net_hostile_bytes_outside_vocabulary_are_dropped`, with `--features net`.
- **P06-AC-14** — Connections stop at the player cap: with the cap's players connected, a further connection is refused before any session data is sent to it, and the frames and `state_hash` are unchanged by it. *Verify:* unit test `net_hostile_connections_stop_at_cap`, with `--features net`.
- **P06-AC-15** — Every length read from the wire is bounded: on the server and on the client, a length past the crust's bound is rejected having read only the length field (nothing allocated for it), and a truncated message or a stream of random bytes (from a fixed-seed `crate::rng` stream) drops the connection with no panic while the rest of the session goes on. *Verify:* unit test `net_hostile_lengths_are_bounded`, with `--features net`, and the review reads each wire read in `src/net.rs` for the bound check before any allocation.
- **P06-AC-16** — A slow client never stalls the tick: with one client that never reads, the server steps 1,000 ticks by hand, each step returns, the other client receives every frame and ends with the server's `state_hash`, and the slow client is dropped once its outbound queue passes the bound. *Verify:* unit test `net_hostile_slow_client_does_not_stall`, with `--features net`.

## Risks
- The trust rules are tested over the in-memory transport only; the socket path's behaviour under a real
  hostile peer (half-open connections, a peer that sends one byte a minute) needs interactive testing, and
  is reported, not claimed.
- The window backend's client mode can only be compile-checked headlessly: needs interactive playtest.
- The server's clock and threads are platform calls; they live in `src/net.rs` and `main.rs`, never in the
  core. The core takes ticks as plain data.
- A twelfth module goes against "keep this module count"; the design doc (D08) and `CLAUDE.md` carry the
  justification: the network crust has no place in a backend or in the core.
- The `net` builds have no floppy budget, but a `net` build that grows past 1 MB packed is reported, not
  ignored.

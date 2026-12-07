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
(P05), tweening between ticks. Only input bytes and frames cross the wire, never world state. Everything is
behind a `net` feature, off by default, so the floppy builds do not grow by a byte; the dependencies stay
frozen (`std::net` only). It waits for the owner's mimic sign-off (**Multiplayer Q1**).

## Tests
The frame codec's unit tests and an in-memory transport test (a server and two clients over in-memory
channels, no socket), in a test file under `src/tests/` declared from `src/net.rs`, run with the `net`
feature. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet --features net net_`.
The socket path needs an interactive playtest.

## Changes
1. `Cargo.toml`: a `net` feature, off by default, adding no dependency.
2. `src/save.rs`: the frame codec (a tick's frame to bytes and back), pure data in the core beside the
   session log, with no platform call.
3. `src/net.rs`: the server loop (accept clients, keep the tick clock at the `BalanceDef` rate, stamp inputs,
   broadcast frames, step its own `Game`, write the session log) and the client loop (send input bytes,
   receive frames, step the `Game`), over a transport trait with a TCP implementation (`TcpStream` with
   `set_nodelay(true)`) and an in-memory one for tests.
4. `src/main.rs`: `mod net` and the `--serve [addr]` and `--connect <addr>` flags, behind `cfg(feature =
   "net")`, which `CLAUDE.md` allows in `main.rs` dispatch.
5. `src/backend_minifb.rs` and `src/backend_term.rs`: a client mode that renders the local player through
   the viewer variants and tweens between ticks.
6. `Makefile`: `check` builds and tests the `net` feature for both backends; `make targets` reports the
   `net` builds' stripped and packed sizes as a checkpoint outside the floppy budget.
7. `CLAUDE.md`: the project shape names `src/net.rs` and the `net` feature (with the justification for the
   new module), and the core/crust section places sockets, clocks and threads in the crust.

## Gate
- **P06-AC-1** — The frame codec round-trips every frame shape (empty, joins and leaves, up to the cap's entries) and rejects malformed bytes without a panic. *Verify:* unit test `net_frame_codec_round_trip` (the red target's filter).
- **P06-AC-2** — Over the in-memory transport, a server and two clients run 1,000 ticks with inputs, and both clients end with the server's `state_hash` and the same session log. *Verify:* unit test `net_in_memory_session_converges`, with `--features net`.
- **P06-AC-3** — The floppy builds do not grow: the stripped and packed sizes of the default window build and of the terminal build are the same before and after. *Verify:* `make targets` output before and after, with the toolchain, recorded in the PR.
- **P06-AC-4** — The dependencies stay frozen: `[dependencies]` in `Cargo.toml` is unchanged and `cargo tree --features net` lists only `minifb` and `font8x8` (window build) or nothing (terminal build) beyond the crate. *Verify:* the `Cargo.toml` diff and both `cargo tree` outputs, recorded in the PR.
- **P06-AC-5** — The core stays clean: no `cfg`, socket, clock or thread is added to a core file (`rng`, `content`, `gamedef`, `games/`, `game`, `save`, `headless`, `render`). *Verify:* `git diff origin/main...HEAD -- src/rng.rs src/content.rs src/gamedef.rs src/games src/game.rs src/save.rs src/headless.rs src/render.rs | grep -nE "^\+.*(cfg|std::(net|time|thread))"` (empty), recorded in the PR.
- **P06-AC-6** — `make check` builds and tests the `net` feature on both backends, and `make targets` prints the `net` builds' sizes. *Verify:* the Makefile diff and the outputs, recorded in the PR.
- **P06-AC-7** — A local `--serve` and two terminal clients (`--connect 127.0.0.1:<port>`) play a session on one machine, and the server's session log replays to the server's final hash. *Verify:* a recorded run (commands, the log, `--replay` output) in the PR; needs interactive playtest.
- **P06-AC-8** — `CLAUDE.md` names `src/net.rs`, the `net` feature and where sockets, clocks and threads live. *Verify:* the PR's diff of `CLAUDE.md`.
- **P06-AC-9** — The gate passes on the PR's head commit with no golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* the CI run (B04) and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty), recorded in the PR.

## Risks
- The window backend's client mode can only be compile-checked headlessly: needs interactive playtest.
- The server's clock and threads are platform calls; they live in `src/net.rs` and `main.rs`, never in the
  core. The core takes ticks as plain data.
- A twelfth module goes against "keep this module count"; the design doc (D08) and `CLAUDE.md` carry the
  justification: the network crust has no place in a backend or in the core.
- The `net` builds have no floppy budget, but a `net` build that grows past 1 MB packed is reported, not
  ignored.

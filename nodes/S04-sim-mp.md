# S04 — sim-mp

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | S03, B02, B03, M01, M05, S02 | C03 | M |

**Owns:** nothing new; it changes `src/headless.rs` (S02), `src/main.rs` (M01), `Makefile` (B02) and
`CLAUDE.md` (B03), and adds tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
Every system is observable headlessly (SPEC.md, headless-first). The shared session needs a headless
instrument before it gets a transport: `--sim-mp` runs K bots, each on one of the four existing policies
(`greedy`, `pacifist`, `tactical`, `tactical-pacifist`), as players of one session under the tick clock
(E08), in process, with no socket and no window. It checks the two properties the network depends on:
two runs of one seed hash alike, and the session log the run records (S03) replays to the same hash. It
sets no balance band for multiplayer play (out of issue #34's scope). It waits for the owner's mimic
sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
A unit test in `src/tests/main.rs` over a few seeds, and the `--sim-mp` target in the gate. The red target
is `PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet sim_mp`.

## Changes
1. `src/headless.rs`: a multiplayer sim that, for each seed, joins K players (player k on policy k mod 4),
   has each bot choose its byte from its own player's view, stamps the bytes into ticks, steps the tick
   function to the session's end or a tick limit, records the session log, and replays it.
2. `src/headless.rs`: the four policies read the acting player's state, not player 0's; with K = 1 the
   existing `--sim` runs are unchanged.
3. `src/main.rs`: `--sim-mp N [--players K]` (K defaults to the player cap).
4. `Makefile`: a `sim-mp` target in `check`, printing `sim-mp: FAIL` (which `gate.fail_pattern` matches) on
   a hash mismatch or a log that replays to another hash.
5. `CLAUDE.md`: the verification section names `--sim-mp`.

## Gate
- **S04-AC-1** — `--sim-mp N --players K` runs N seeds with K bots and prints, per policy, how many players won, died or ran out of ticks. *Verify:* the command's output for N = 100 and K = 2 and K = 4, recorded in the PR.
- **S04-AC-2** — Two runs of one seed give the same final `state_hash`, and the recorded session log replays to that hash; either failure prints `sim-mp: FAIL` and exits non-zero. *Verify:* unit test `sim_mp_deterministic_and_replayable` in `src/tests/main.rs`, and the `make sim-mp` output in the PR.
- **S04-AC-3** — `make check` runs the `sim-mp` target, and its failure line matches `gate.fail_pattern`. *Verify:* the Makefile diff and `grep -n "sim-mp: FAIL" docs/graph.yaml`, recorded in the PR.
- **S04-AC-4** — The single-player instruments are unchanged: `--sim 5000` for all four policies and `--sim-flip` give the same numbers before and after, and no band file changes. *Verify:* `make sim flip` output before and after and `git diff --stat origin/main...HEAD -- tests/*-band.json` (empty), recorded in the PR.
- **S04-AC-5** — `CLAUDE.md`'s verification section names `--sim-mp`. *Verify:* the PR's diff of `CLAUDE.md`.
- **S04-AC-6** — The gate passes on the PR's head commit and its run time grows by at most five minutes. *Verify:* the CI run (B04) on the PR's head commit, with the `sim-mp` target's time, recorded in the PR.
- **S04-AC-7** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The bots were written for one player; a bot that bumps another player does whatever the session rules
  (C03) make of it. C03 teaches them its moves (instrument parity).
- No band: `--sim-mp` gates determinism and replay, not difficulty. A multiplayer band is later work.

# E08 — tick-entry

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | E06, E07, B03, C01, E03, E04, M05, S01 | C03, S03 | L |

**Owns:** nothing new; it changes `src/game.rs` (E04), `src/gamedef.rs` (E03), `src/games/contractor.rs`
(C01), `src/save.rs` (S01) and `CLAUDE.md` (B03), and adds tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
`apply_input(u8)` (`src/game.rs:4482` at 4d856ed) has no player and no clock: its turn is "player acts,
`monsters_act()`, `compute_fov()`". Real-time multiplayer (D08; **Multiplayer Q2**'s default: server-clocked
ticks, a late input lands in the next tick, a missing input is no action) needs a tick entry point that
takes one tick's frame: the join and leave events and the `(player id, input byte)` entries the server
stamped into that tick. It resolves them in player-id order, runs monsters on their own cadence on every
live level, and computes each player's FOV. The shared run streams (`combat`, `ai`, `parley`) are drawn in
player-id order within a tick; the flavor streams and logs are per player (E05). `apply_input` stays the
frozen single-player path, unchanged. It waits for the owner's mimic sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
New unit tests in `src/tests/main.rs` that build frames by hand and step them. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet tick_entry`.

## Changes
1. `src/game.rs`: a frame type (tick number, join and leave events, `(player id, byte)` entries; plain data,
   no clock) and a `Game` tick function that applies it: joins first, then entries in player-id order, then
   monsters on each live level whose cadence falls on this tick, then each player's FOV, then leaves.
2. `src/gamedef.rs` and `src/games/contractor.rs`: `BalanceDef` dials for the tick rate, the player action
   interval, the monster action interval and the player cap, with Q3's and Q5's settled values (defaults 10
   ticks a second, 2, 3 and 4).
3. `src/game.rs`: an entry for a player who acted within their action interval is ignored; light burns per
   player action as `apply_input` burns it, and an idle tick burns none (**Multiplayer Q4**'s default).
4. `src/game.rs`: with several players, a monster's target is the nearest player on its level by the
   engine's existing distance, ties to the lowest player id (the design doc may name another deterministic
   rule).
5. `src/game.rs`: a join event adds a player, up to the cap, on overworld screen 1 (**Multiplayer Q11**'s
   default); a join past the cap is ignored; a leave event stops the player acting.
6. `src/save.rs`: `state_hash` covers the tick counter and the per-player cadence state; a one-player game
   played through `apply_input` hashes as today.
7. `CLAUDE.md`: the core/crust surface names the tick entry point beside `apply_input`, and the turn
   structure describes the tick.

## Gate
- **E08-AC-1** — A tick applies its frame: entries resolve in player-id order whatever their order in the frame, and a player with no entry does nothing that tick. *Verify:* unit test `tick_entry_resolves_in_player_id_order` in `src/tests/main.rs` (two frames holding the same entries in different orders give the same `state_hash`).
- **E08-AC-2** — The cadence dials hold: a player's second entry inside their action interval is ignored, and monsters act only on ticks their interval falls on, on every live level. *Verify:* unit test `tick_entry_cadence` in `src/tests/main.rs`.
- **E08-AC-3** — Light burns per player action and not per tick: a run of empty ticks leaves every player's light unchanged, and one action burns what the same action burns through `apply_input`. *Verify:* unit test `tick_entry_light_per_action` in `src/tests/main.rs`.
- **E08-AC-4** — A monster with several players on its level targets the nearest one, ties to the lowest id. *Verify:* unit test `tick_entry_monster_target` in `src/tests/main.rs`.
- **E08-AC-5** — Determinism: the same seed and the same frames give the same `state_hash` on two runs, and the shared run streams draw in player-id order. The test puts players 0 and 1 each next to a monster and has both bump-attack in one tick, listing player 1's entry first in the frame; from a clone of `combat_rng` taken before the tick it computes the damage of the stream's first draw and of its second, and asserts that player 0's monster lost the first and player 1's the second. It then swaps which of the two positions each id holds and asserts again that id 0's attack took the first draw. *Verify:* unit test `tick_entry_deterministic` in `src/tests/main.rs`.
- **E08-AC-6** — After each tick every player's FOV is current for their own position and level. *Verify:* unit test `tick_entry_fov_per_player` in `src/tests/main.rs`.
- **E08-AC-7** — A join adds a player on overworld screen 1, a join past the cap is ignored, and a player who left takes no further action. *Verify:* unit test `tick_entry_join_and_leave` in `src/tests/main.rs`.
- **E08-AC-8** — `apply_input` and single-player are unchanged: the gate passes with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed, `--replay tests/fixtures/ref.sav` prints the same hash before and after, and `SAVE_VERSION` stays 11. *Verify:* the CI run (B04) on the PR's head commit, `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures` (empty) and both `--replay` outputs, recorded in the PR.
- **E08-AC-9** — The engine stays generic and the core clean: the new dials live on `BalanceDef` with their values in `contractor.rs`, and no `cfg`, platform call or game noun is added to an engine file. *Verify:* the repository's game-noun grep and `git diff origin/main...HEAD -- src/game.rs | grep -nE "^\+.*(cfg|std::(time|thread|net))"` (empty), recorded in the PR.
- **E08-AC-10** — `CLAUDE.md` names the tick entry point in the core's surface and describes the tick's order. *Verify:* the PR's diff of `CLAUDE.md`.
- **E08-AC-11** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The criteria state the defaults of Q2, Q3, Q4, Q5 and Q11. An answer that differs (D08-AC-5) is a spec
  PR on this node before it is built; Q4's alternative (burn per tick) also needs a new `START_LIGHT`
  derivation, which would be its own criterion.
- The tick rate is a dial the core never reads as time: the core takes ticks as plain data, and the clock
  lives in the crust (P06).
- "Monsters never act on a level the player just arrived on" holds per arriving player under the tick;
  the design doc settles how it reads when another player is already on that level.
- An L node: the tick touches the turn loop, FOV and the monster loop; split it into slices by criterion.

# C03 — session-rules

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| later | E06, E08, P05, S04, C01, E03, E04, M04, M05, S02 | P07 | M |

**Owns:** nothing new; it changes `src/game.rs` (E04), `src/gamedef.rs` (E03), `src/games/contractor.rs`
(C01) and `src/headless.rs` (S02), may re-make the session fixture under `tests/fixtures/` (M04), and
adds tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
A shared session needs rules a single-player run does not: what a bump on another player does, what happens
when a player dies, and when the session is won. The criteria below state the defaults of **Multiplayer Q6**
(players block each other; a bump is an attack with the existing combat math, the full violence tax and the
mood cost), **Q7** (a dead player drops held items on their tile and spectates until the session ends), **Q8**
(the extraction race of the story canon's §10, rung three: the first carrier to bring the objective to root
D1's `<` wins, and the session ends for everyone) and **Q9** (mercy per player, E06). The content is briefed
from the canon (§10's four habits; §9-J if Q7 takes the resurrection alternative) and the design doc's
answers (D08), never guessed ahead. It waits for the owner's mimic sign-off (**Multiplayer Q1**),
through its deps (E07 holds the open decision **Mimic sign-off**).

## Tests
New unit tests in `src/tests/main.rs` driving two or three players through frames (E08), and `--sim-mp`
(S04) runs. The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet session_rules`.

## Changes
1. `src/game.rs`: a player bumping another player attacks them with the combat math monsters face, paying
   the violence tax, the kill light penalty and the kill valence into the attacker's mood; players never
   share a tile.
2. `src/game.rs`: a dead player's held items, the objective included, drop on their tile; the player takes
   no further action and stays a viewer.
3. `src/game.rs`: the win fires for the first player to carry the objective onto root D1's `<`; it ends the
   session for every player and records the winner's id as the session's result.
4. `src/gamedef.rs` and `src/games/contractor.rs`: the lines these events log, on `StringsDef`, ASCII-only
   and carrier-agnostic (canon §10, habits 1 and 4).
5. `src/headless.rs`: the `--sim-mp` bots take the new moves their policy models (the violent policies bump
   other players, the pacifist ones do not), and `--sim-mp` reports PvP kills.

## Gate
- **C03-AC-1** — A bump on another player is an attack: it deals the existing combat damage, burns the violence tax from the attacker's light, and a kill applies the kill light penalty and kill valence to the attacker; two players never share a tile. *Verify:* unit test `session_rules_player_bump_is_an_attack` in `src/tests/main.rs`.
- **C03-AC-2** — A dead player's held items and the objective drop on their tile, where another player can pick them up, and the dead player's later entries do nothing while the viewer variants still render their view. *Verify:* unit test `session_rules_death_drops_and_spectates` in `src/tests/main.rs`.
- **C03-AC-3** — The first player to carry the objective onto root D1's `<` wins, the session ends for every player, and the winner's id is the session's result, which `--replay` of a session log prints. *Verify:* unit test `session_rules_first_carrier_wins` in `src/tests/main.rs`, and `--replay` of a won session's log, recorded in the PR.
- **C03-AC-4** — The new lines live on `StringsDef` in `contractor.rs`, are ASCII-only and name no player, and the engine stays grep-clean of game nouns. *Verify:* `grep -nP "[^\x00-\x7F]" src/games/contractor.rs` (empty) and the repository's game-noun grep on the engine files, recorded in the PR.
- **C03-AC-5** — Instrument parity: the `--sim-mp` bots use the new moves their policy models, and `--sim-mp` reports PvP kills, deaths and wins per policy and stays deterministic and replayable. *Verify:* `--sim-mp 100 --players 4` output and `make sim-mp`, recorded in the PR.
- **C03-AC-6** — Single-player is unchanged: the gate passes (the four `--sim` bands and `--sim-flip` included) with no map golden, frame golden, band file or `tests/fixtures/ref.sav` changed. *Verify:* the CI run (B04) on the PR's head commit and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures/ref.sav` (empty), recorded in the PR.
- **C03-AC-7** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The criteria state the defaults of Q6 to Q9. An answer that differs (D08-AC-5) is a spec PR on this node
  before it is built; Q7's resurrection alternative also pulls in canon §9-J's resurrection machinery, a
  larger node.
- The session fixture (S03) may end differently once the rules change its outcome: the node re-makes it, and
  `make xhash` checks the new one; `tests/fixtures/ref.sav` never changes.
- The flip is expected to survive — measure it: single-player bands must not move.
- Canon §10, habit 4: the collector's line stays carrier-agnostic; no new line learns whose hands the
  objective is in.

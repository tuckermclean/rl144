# P05 — per-viewer-presentation

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| now | E05, B03, E02, M05, P01, P02, P03 | C03, P06 | M |

**Owns:** nothing new; it changes `src/render.rs` (P01), `src/content.rs` (E02), `src/backend_minifb.rs`
(P02), `src/backend_term.rs` (P03) and `CLAUDE.md` (B03), and adds tests under `src/tests/` (M05).
**Resolves:** #34

## Purpose
`render_cells(&Game, Screen, &mut [Cell])` (`src/render.rs:416`) and `scene(&Game)` (`src/render.rs:355`)
have no viewer: they draw the one player. Online multiplayer (D08) needs each client to draw its own
player's view (that player's seen and visible tiles, light grading, status line and log) and to see the
other players. This node adds viewer-taking variants of both, and makes `scene()` emit the other players
the viewer can see. The existing signatures stay, and draw viewer 0, so the frozen render tests, the frame
goldens and both backends are unchanged. It is behaviour-neutral, so it may be built alongside the cast
work (**Multiplayer Q1**).

## Tests
New unit tests in `src/tests/render.rs` with two players (E05's core function). The red target is
`PATH="$HOME/.cargo/bin:$PATH" RUSTUP_TOOLCHAIN=1.75 cargo test --quiet per_viewer`.

## Changes
1. `src/render.rs`: `render_cells` and `scene` variants that take a viewer player id; the map band uses that
   player's seen, visible and light-grade state, the status line that player's state, the log band that
   player's log. The existing `render_cells` and `scene` call them with viewer 0.
2. `src/render.rs`: the viewer's `scene()` emits each other player the viewer can see as an entity of its
   own kind; the map band draws them with the player glyph in a colour per player id.
3. `src/content.rs`: the per-player colours as `PAL_*` consts (engine UI chrome, no game noun).
4. `CLAUDE.md`: the core/crust section names the viewer variants as part of the core's surface.

## Gate
- **P05-AC-1** — The viewer variant of `render_cells` draws the viewer's own state: with two players on one level, viewer 1's frame shows player 1's `hp` and light in the status line, player 1's log lines in the log band, and only tiles player 1 has seen in the map band. *Verify:* unit test `per_viewer_frame_is_the_viewers` in `src/tests/render.rs`.
- **P05-AC-2** — The viewer variant of `scene()` emits each other player the viewer can see, and not those it cannot; the map band draws a visible other player with the player glyph in that player's `PAL_*` colour. *Verify:* unit test `per_viewer_scene_shows_other_players` in `src/tests/render.rs`.
- **P05-AC-3** — Viewer 0 of a one-player game renders exactly as today: the frame goldens, `xhash` and the existing render and backend tests pass unchanged. *Verify:* `make frames`, `make xhash`, and `git diff origin/main...HEAD -- src/tests/render.rs` adding lines only, recorded in the PR.
- **P05-AC-4** — The core stays clean: no `cfg` and no game noun added to `src/render.rs` or `src/content.rs`. *Verify:* `git diff origin/main...HEAD -- src/render.rs src/content.rs | grep -nE "^\+.*cfg"` (empty) and the repository's game-noun grep, recorded in the PR.
- **P05-AC-5** — `CLAUDE.md`'s core/crust section names the viewer variants. *Verify:* the PR's diff of `CLAUDE.md`.
- **P05-AC-6** — The gate passes on the PR's head commit with no golden, band file or fixture changed. *Verify:* the CI run (B04) and `git diff --stat origin/main...HEAD -- tests/golden tests/*-band.json tests/fixtures` (empty), recorded in the PR.
- **P05-AC-7** — The stripped and packed sizes of both binaries are recorded before and after, with the delta and the toolchain. *Verify:* `make targets` output in the PR.

## Risks
- The 80×30 grid is engine API and does not scroll: each viewer sees the same map band of their level;
  a viewer on another level than another player does not see them (E07 makes several levels live).
- The backends keep calling the viewer-0 path until P06 gives them a viewer.
- Which glyph other players use is presentation, not a game fact; if the owner wants a cartridge glyph, it
  moves to `GameDef` in a later node.

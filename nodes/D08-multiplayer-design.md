# D08 — multiplayer-design

| Track | Deps | Unlocks | Size |
|---|---|---|---|
| now | B03, D03 | E05 | S |

**Owns:** nothing new; it adds `docs/design/2026-12-06-realtime-multiplayer.md` (D03's glob) and changes
`CLAUDE.md` (B03).
**Resolves:** #34

## Purpose
The owner re-prioritized the post-1.0 `net` item as real-time online multiplayer (issue #34; SPEC.md, "It
is not"): several players in one seeded world at once, the world advancing on a server clock, built as input
relay over the deterministic replay core, with no world state on the wire. The earlier design,
`docs/design/proposals/B-haunted-floppy.md` §4 ("a ghost with a socket", one parked `Game` per peer), was
killed in `docs/design/proposals/SYNTHESIS.md`: it proves convergence given ordered input and says nothing
about ordering, and it gives each peer a private world. A server clock removes the ordering problem: the
server stamps each input into the current tick, broadcasts every tick's frame (empty or not), and every
client and the server step the same core with the same frames.

This node writes the design doc that the nodes after it build from, and it is the sign-off package: the
owner answers Q1 to Q12 (SPEC.md, open decisions **Multiplayer Q1** to **Multiplayer Q12**) when it is
built, and the doc records the answers. It also takes `net` off `CLAUDE.md`'s post-1.0 list, which SPEC.md
now contradicts.

## Tests
No code and no test: the doc is checked by reading. The red target is
`grep -c "^### Multiplayer Q" docs/design/2026-12-06-realtime-multiplayer.md`, which fails today (no file)
and prints 12 after. The gate shows nothing else moved.

## Changes
1. `docs/design/2026-12-06-realtime-multiplayer.md`, with these sections: the model (server tick counter;
   clients send input bytes; the server stamps `(tick, player id, byte)`; it broadcasts every tick's frame;
   clients apply confirmed frames only, with no prediction and no rollback, and frontends tween between
   ticks; clients report `state_hash` every N ticks; the server's run is the session's result; a late joiner
   replays the session log); the prior design and why it is not enough (B-haunted-floppy §4 and SYNTHESIS.md's
   kill); what the core grows (the per-player fields, the mercy fields, the tick entry point, the live
   levels, the run streams, the viewer, the session log), each named with its `file:line` at the node's base
   commit; the invariants every multiplayer node keeps (SPEC.md, State item 4, and issue #34's list); the
   node map (D08, E05, E06, P05, E07, E08, S03, S04, C03, P06, P07, with their order); the canon override;
   the trust model (Changes item 3); and the sign-off, one `### Multiplayer Q<n>` subsection per question.
2. `CLAUDE.md`: the "Explicitly post-1.0" line no longer lists `net` and points at the design doc; the
   status section gets a dated entry for the re-prioritization.
3. The doc's trust model: the server trusts a client with nothing but input bytes for the player the
   server gave its connection. It states these rules, each with the P06 or P07 criterion that tests it:
   `--serve` binds 127.0.0.1 unless given an address; the server assigns each connection's player id and
   ignores any id a client claims; only input-vocabulary bytes are accepted as actions; connections stop at
   the player cap (**Multiplayer Q5**); every length read from the wire is bounded, with no panic and no
   unbounded allocation; a slow client never stalls the tick; a reconnect needs a token the server issued
   to that player. It also states the clock rule the tests rely on: the server loop takes its tick source as
   a parameter, so the in-memory tests advance ticks by hand, with no sleep and no clock read.

## Gate
- **D08-AC-1** — The design doc exists at `docs/design/2026-12-06-realtime-multiplayer.md` with the sections Changes item 1 names (model, prior design, core growth, invariants, node map, canon override, trust model, sign-off). *Verify:* `grep -n "^## " docs/design/2026-12-06-realtime-multiplayer.md`, recorded in the PR.
- **D08-AC-2** — Each of Multiplayer Q1 to Q12 has its own subsection holding the owner's answer and where it was given (a link to the comment and its date); an answer that takes a default says the owner said so. *Verify:* `grep -c "^### Multiplayer Q" docs/design/2026-12-06-realtime-multiplayer.md` prints 12 (the red target, before and after), and the review reads each answer against its link.
- **D08-AC-3** — The core-growth section names every `Game` field, `Monster` mercy field and entry point that issue #34's "What the core has to grow" lists, each with a `file:line` that holds it at the node's base commit. *Verify:* the review checks each `file:line` with `git show <base>:<file>`.
- **D08-AC-4** — The canon-override section quotes the story canon's §9 ("Explicitly NOT asked for: ... live multiplayer") and §10 ("Single-player is the game"), names issue #34 as the owner's explicit override, and keeps §10's four habits as constraints on the multiplayer nodes; the canon files are not changed. *Verify:* `grep -n "NOT asked for" docs/design/2026-12-06-realtime-multiplayer.md` and `git diff --stat <base> -- docs/story/` (empty), recorded in the PR.
- **D08-AC-5** — Where an answer differs from the default a node's criteria state, the sign-off section names each node and criterion the answer changes; where none does, it says so. *Verify:* that list in the doc and the PR, which the follow-up spec PR (if any) cites.
- **D08-AC-6** — `CLAUDE.md` no longer lists `net` as post-1.0 and points at the design doc. *Verify:* `grep -n "wasm/net" CLAUDE.md` (one line before, none after) and `grep -n "realtime-multiplayer" CLAUDE.md` (none before, at least one after), recorded in the PR.
- **D08-AC-7** — The node changes only the design doc and `CLAUDE.md`, and the gate passes on the PR's head commit. *Verify:* `git diff --stat origin/main...HEAD` and the CI run (B04) on the PR's head commit.
- **D08-AC-8** — The trust-model section states each rule of Changes item 3 and names, for each, the P06 or P07 criterion whose in-memory test checks it. *Verify:* `grep -n "^## Trust model" docs/design/2026-12-06-realtime-multiplayer.md` and the review reads each rule against P06-AC-10 to P06-AC-16 and P07-AC-7, recorded in the PR.

## Risks
- The answers may differ from the defaults the later specs state. Those specs are not changed by this node
  (it owns no spec); D08-AC-5 lists what changes, and a spec PR changes those criteria before the nodes are
  built.
- The doc's name carries a fixed date so D03's glob (`docs/design/2026-*.md`) owns it whenever it is built.
- The story canon is human-locked and outranks this doc on game content: the doc records the owner's
  override of §9's scope line, and does not settle game content (PvP, death, win, mercy scope) beyond the
  owner's answers; C03 is briefed from them.
- An answer to Multiplayer Q1 does not settle the open decision **Mimic sign-off** (SPEC.md): the doc
  records Q1's answer, and E07 still waits for the owner's recorded mimic sign-off.
- The sign-off is one package (`CLAUDE.md`, process discipline): the session asks all twelve questions at
  once, never one at a time.

<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_walk — a body walking through a built world

What a first-person body DOES, frame by frame, in a world of walls: stopped by them, stepping up what
a foot takes, eased into a doorway it is a little off, pushing door leaves open and shut and pulling
one with its hand, climbing ladders, and turning its head before its body.  `hex_body` answers where
a part is now; this answers what the body does next, and every door leaf is a `hex_body` rig — the
wall's way fixed, the leaf on its hinge — so its limits are its joint's.

**The measures are the feel.** Every number a player feels is a field of `Walker`; `walker_new` gives
the ones the tile-world house review settled on, played and approved by its owner (a body 0.2 wide
each way, a step of 0.45, a look 0.75 ahead for a doorway, an ease of a third of the pace, a hand
reaching 1.2, a leaf swinging 0.6 turns a second, a neck of 70 degrees).  A game changes a field; the
routines stay.

- **`Place`** (walls, leaves, ladders) and **`Body`** (where it stands, its feet, its yaw, its head's
  turn and pitch) — what a frame works on.
- **`walk_step`** — one frame's walk: a ladder climbed, else the ease, the walk swept in short steps,
  the leaves it walks into pushed, the body pushed out of every wall; the floor under a point is the
  caller's routine `floor(x, y, from)`.
- **`walk_floors`** / **`floor_heights`** / **`walk_floor`** — the floors from `hex_edge` faces: every
  face facing up (no steeper than 45°) is stood on, whatever it is — a floor, a wall's top, a doorway's
  sill, a step's tread — and nothing else, so no level is declared beside what is drawn; faces a hair
  apart (a seam, `FLOOR_SEAM` unless given: a world drawn at scale s walks with s times the seam and
  the cells) are one floor — the seam measured to a face's nearest edge, so it ends round a sharp
  corner; the feet take the highest a step up reaches, else the lowest.
- **`walk_ease`** — the doorway ease on its own: a stop within `wk_ahead` that a sidestep of at most
  `wk_nudge` frees, passage and not notch; a wall square across the way has none.
- **`walk_pull`** / **`leaves_swing`** — a pull sends the leaf in hand towards the body; every leaf
  swings on, stopping against the body until it stands clear.
- **`walk_look`** / **`look_way`** / **`look_ray`** — the head: past the neck the body turns with it;
  the way an eye, or a window pixel, looks.
- **`walk_stretches`** — walls from `hex_edge` faces: every face that stands up, steeper than a foot
  stands on, however low or thin (@FR-HW-Stand) — the walker's step and height say which stop it, so
  an arm or a rail at the chest does and a riser under a step does not, at any scale; an arc where a
  face is drawn flat for a circle (`hex_edge::quad_bend`), so a round wall is met round; **`stretch_near`** / **`stretch_dist`** —
  where and how far a line or an arc stretch is from a point (@FR-HW-Arc, `tests/04-arcs.loft`);
  **`leaf_of`** — a leaf from
  `hex_edge::feature_leaf`, its top level or, given (distance from its hinge, height) pairs, an
  arch's; **`leaves_quads`** — the leaves to draw where they stand, each in slices along its top with
  one picture laid over it that turns with it (`hex_edge::quads_lay`).

The frame is the plan's: x east, y north, z up, metres; yaw in degrees from north towards the east.

Every rule is a test with its expected values worked by hand: `tests/01-walk.loft` (walls, steps,
the doorway ease), `tests/02-doors-ladders-head.loft` (push, pull, swing, ladder, head, an arched
leaf's picture) and `tests/03-floors.loft` (the floors drawn faces make).  A guide:
[docs/01-getting-started.loft](docs/01-getting-started.loft).

<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_edge — collision as an edge set, and the analytic surfaces behind it

The **collision** axis of the `hex_*` family. A wall is stored as marked edges of
`hex_field`'s `EdgeSet`, and every marked edge carries the id of the **analytic surface**
it belongs to — a straight line or an arc — so the proxy is *derived from the geometry*
rather than authored beside it.

Beside `hex_field` (cell sets and their outlines), `hex_way` (centrelines) and `hex_roof`
(height profiles).

- `Surfaces` — straights and arcs, with exact `surf_distance` / `surf_normal`.
  ⚠ **id 0 is reserved for "no surface"**, so a fresh set already holds one slot.
- `Materials` — solidity, height, opacity, sound, permeability, bounce.  `sight_clear`
  reads opacity and height; **movement reads none of them** — `passable` and `sweep_path`
  stop at any marked edge, so a gate opens by clearing its mark, not by
  `material_set_solid`.
- `collide` / `passable` / `sweep_path` / `sweep_path_from` — queries over the marked edges.
- `edges_cut` / `edges_solid` / `edges_halfplane` — marking an edge set from a region or a
  half-plane.
- `edges_surface` — a wall's surface on the edge set over a range along it (@FR-HE-Edges-Surface):
  every edge between two cells either side of its line or circle, claimed by `edge_block_arb`, so a
  tower's ring closes and a curtain stops at its towers; an arc's range may start anywhere and run a
  turn.  `edge_block_arb`, `apply_features` and it take `unit`, the lattice's unit in the surfaces'
  measure (a game's metres), and `apply_features` a `foot`: the edge set is one level's plan, so a
  doorway a storey up opens nothing on the ground's.  Worked by hand in
  `tests/10-bends-and-edges.loft`.
- `wall_quads` / `feature_quads` — a wall as something drawn: its two faces round its openings,
  its top, its ends (square, or mitred into the next wall), the openings' reveals; an opening that
  reaches the top leaves the top open over it, so battlements are a parapet with crenels.  On a
  straight surface, or on an arc (@FR-HE-Wall-Arc): a round tower's ring, flat in `ARC_PIECES` pieces
  a turn, closed when it goes all the way round — worked by hand in `tests/09-round-walls.loft` — each face
  of its sides saying which circle it is drawn for (`quad_bend`, @FR-HE-Bend), so what meets the wall
  meets the circle; a door as a frame and a leaf turned open, a window as a frame, glazing
  bars, glass and two sills.  `Quads` names each quad's material and part (`PART_*`), never a
  picture.  Worked by hand in `tests/03-wall-quads.loft`.
- `quad_picture` — where a face's picture lies at its corners (@FR-HE-Picture): every face lies in
  one frame, its plane's own fixed to the world (metres across, level, and up the plane), so the
  pieces `quads_compose` cuts a face into, and faces in one plane, carry one picture across; a piece
  that turns (a door's leaf) lays its own over its faces with `quads_lay`, and its picture turns with
  it.  A face is added with `quad_add` and copied, picture and all, with `quad_copy`; how the frame is
  kept is the library's.  Worked by hand in `tests/07-pictures.loft`.
- `quads_place` — faces drawn round the origin moved into a frame (`frame_new`): their corners, the
  pictures laid on them and the circles they are drawn for go with them, so a thing drawn once stands
  anywhere, turned any way.  Worked by hand in `tests/12-place.loft`.
- `tile_add` — a drawing as a solid (@FR-HE-Tile): each pixel's cover pushed through a thickness, at
  any number of pixels and any size.  The drawing is a standard PNG as its designer saved it —
  `tile_cover_alpha` over its alpha (`imaging::png`, each pixel's `a`) — or, where a small machine
  ships a reduced picture, `tile_cover` from that picture's clear colour.  A whole pixel is its square, so hard pixel art keeps its steps;
  a pixel covered in part is cut by a straight line, so a soft, anti-aliased edge becomes the slope or
  curve it draws.  A ladder, a railing, a gable's outline or a wall with its openings is drawn, not
  coded.  Worked by hand in `tests/08-tiles.loft`.
- The vocabulary a building's details are built from (the design: `COMPOSITION.md` at the
  repository's root): a `Frame` (a detail's origin and way: `x` along, `y` to its left, `z` up);
  `run_add`, a section carried along a path, upright and mitred where it turns — a rail, a sill, a
  coping, a cornice, a gutter, a string course round a building; `prism_add`, a plan from its foot
  to its top, each corner's own — a post, a column, a chimney on a slope; `face_add`, any flat
  polygon, hollow ones too; `stations_along`, points evenly spaced along a path — posts, balusters,
  dentils.  Each closes its own solid, so `quads_compose` takes away the faces between two that
  touch, and `quads_overlaps` finds what still lies in one place.  Worked by hand in
  `tests/06-vocabulary.loft` and `tests/05-overlaps.loft`.
- Drawn at any scale (@FR-HE-Scale): a shape drawn s times its size gives the full-size shape's
  faces times s.  Every "none" a routine judges — a corner on a line or a polygon of no area in
  `face_add` (`SCALE_EPS`), two faces in one plane and what they share in `quads_overlaps` and
  `quads_compose` (`NEAR`, `LEAST`, `PIECE_NONE`) — is a part of the faces' own sizes, never a
  length, so a vehicle drawn small in a game is the one walked round full size, scaled.  Nor does
  float noise choose anything in `quads_compose`: a face loses the faces against it in the order they
  were drawn, a piece keeps only the corners that turn and starts at its least one.  Worked by hand in
  `tests/11-scale.loft`.

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

## Moving a body: thread the cell, do not re-derive it

**Use `sweep_path_from` in a movement loop**:

```
(t, cq, cr, d) = sweep_path_from(e, cq, cr, x0, y0, x1, y1);
```

carrying `cq, cr` from one step to the next. `sweep_path` is the same call with the
starting cell derived from the start point (`hex_field::cell_at_sub`), which is right for a
first step and wrong for the step after a stop.

**Why.** Stopping at a wall leaves the position exactly *on the bisector between two
cells* — the normal state, since it is where every blocked sweep ends. Naming its cell
there has to break a tie, and it does not toss a coin: on the six edges of cell (0, 0) it
is the **far** cell, every time. So the next call starts past the wall with the wall
behind it, sees nothing, and reports the whole segment clear. The symptom is "collision
does not work"; the truth is that it worked for exactly one step. The sweep already told
you the cell, so hand it back. The cell handed in is authoritative: a start on or beyond
one of its bisectors, moving toward it, crosses it at `t = 0`.

**Whole numbers.** The sweep, `sight_clear` and every other decision here are made on
`hex_field`'s sub-lattice (`SUB` = 768 steps a lattice unit, about a millimetre): the
positions are rounded to sub-steps once, at the door, and every comparison after that is
whole numbers — `sweep_sub` is the walk itself, for a caller that holds its positions in
sub-steps. So a 32-bit device, where a `float` is a single, answers as a 64-bit desktop
does, and a skin of **one sub-step** short of the wall keeps a body in its cell anywhere in
the world (when the sweep decided in floats, the smallest skin that worked grew with the
distance from the origin). Threading the cell needs no skin at all. Geometry given as free
floats — a surface's distance, a feature interval, a half-plane, a height — is compared in
whole 1/1024ths (`q1024`). Pinned in `@HXE-002`/`@HXE-003`.

**What this cannot fix.** A position accumulated in floats frame after frame has no single
twin: a desktop and a device add up different roundings and drift apart. A mover that must
agree between machines holds its position in sub-steps and calls `sweep_sub`.

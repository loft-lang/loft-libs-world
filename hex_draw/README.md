<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_draw — draw a model into the field, and read its wall surface back

The `draw` map: a `Plan` becomes floor cells, wall edges, openings and a roof height field. And
the inverse — a wall's **analytic surface** recovered as the exact average of its stored edges, so
a wall renders as **one flat quad** and a game emits it as a collision proxy derived from the
geometry itself.

Part of the `hex_*` family beside `hex_field` (cells, edges, labels, heights), `hex_form` (`Plan`
and the side runs), `hex_grid` (the lattice), `hex_edge` (collision), `hex_way` (linework) and
`hex_roof` (height profiles).

## Using it

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

Add the dependency, `use hex_draw;`, and call the maps below. `USAGE.md` is the map of the package,
with every claim pointed at a passing test in `tests/01-hex-draw.loft`.
The seven things a caller gets wrong — beginning with drawing a wall as the strip of edges it is
stored as — are worked one by one in `tests/02-worked-examples.loft` (`@HXD-001..007`), cited from
the functions they belong to.

## Architectural details

A building's details — a door, a window, a gable over a door, a chimney, and any a game writes (an arch
over a door, a pillar under a beam, stairs with rails) — are routines placed on a wall, a roof, the
ground or standing as items (`src/details.loft`).  A kind is a name, how far it reads, and two
routines: `dk_cut` answers what it takes from the meshes round it (a wall's opening as a `hex_edge`
feature, a roof's gap as a `hex_roof` detail, a floor's opening — a stair's well, a hatch — as a face
at that floor's height) and the anchors it offers; `dk_add` answers its faces.

`details_cut` asks every placed detail for its cuts, the caller draws its walls and roofs with them
(`out.do_features`, `out.do_roof`, and each floor less `out.do_holes` by `hex_roof::roof_plane_faces`), then `details_add` asks for the faces (`out.do_quads`).  No detail
edits another's mesh; it reads another only through the anchors in the context — a lamp hangs from a
door's `"head"`.  The surface under a point is the caller's routine, an argument of the composition passed
to every kind's routines, so it may capture the caller's ground and roofs, and an item adheres to
the ground, a roof or a floor alike.  The library's own kinds are `door_kind`, `window_kind`,
`gable_kind`, `chimney_kind`, `stair_kind` and `ladder_kind`; worked by hand, with a kind a game writes,
in `tests/04-details.loft`, `tests/05-stair.loft` and `tests/06-ladder.loft`.

**Writing a kind.**  A kind's routines place `hex_edge`'s vocabulary in a frame of their own —
runs, prisms, faces, stations — and no geometry of their own; the chimney is one prism, the coped
gable two runs and three prisms.  A kind names its parameters (`dk_params`: `param(name, default,
least, most)`) and its materials (`dk_mats`); a placed detail sets them by name (`detail_set`,
`detail_set_mat`), and its routines read every parameter in `pd_v`, a default where none was given,
each held to its range — the gable's coping is `cope_high`, `cope_out` and `kneeler`.
`details_check` runs placed details as the composition does and answers a line for each rule a kind
breaks: a face past its reach, a face of no area, two of its faces in one place once its own are
composed, a parameter past its range (@FR-HD-Check; `tests/09-check.loft`).  A game checks its own
kinds with it as the library checks its.

A stair (`stair_kind`) goes down through a floor: it cuts its well from that floor, and draws its steps,
the slab under them, and a balustrade along the well's open side and far end and down its steps.  Its steps are
whole (`stair_steps`: as near `STAIR_RISE` as whole steps come, adding up to its drop and its run
exactly), and every step's front edge lies on one slope from the floor at its top to the floor at its
foot.  That slope is where a walk stands (`stair_height_at`): never under a step's top and at most a
rise over it, so a first-person walk glides down the steps it sees.

A spiral stair is a `Spiral`: `spiral_add` draws its steps and its newel, `spiral_height_at` is where
a walk on it stands, `spiral_well` the well a floor it passes is opened by, and `spiral_landing` the
heading of the doorway a floor meets it at.  The wall round it is the caller's.

A ladder (`ladder_kind`) goes up through the floor over it, standing flat against a wall: it cuts that
floor's hatch, and draws its two rails (standing `LADDER_RAIL` over the hatch to hold on by), its rungs
`LADDER_RUNG` apart, and a balustrade round the hatch's open sides.  Its rails and rungs are
`PART_ITEM_CLIMB`: a walk passes them (`hex_walk::walk_stretches` is told to) and climbs instead.

A guard you can see through is a balustrade (`balustrade_quads`): from one point of the plan to
another, its foot and its top each a straight line, so it stands level by a floor's edge or rakes
along a stair.  It has a post at either end or both (`posts`), a handrail whose top is its top, a
rail on its foot, and upright balusters between them, evenly spaced at most `BAL_PITCH` apart — and
nothing over its top line.  Its sizes are the `BAL_*` constants; worked by hand in
`tests/08-balustrade.loft`.  A walk meets it as its line, as it would a wall, not baluster by baluster
(their corners push a body walking into them sideways along them): its faces are `PART_ITEM_GUARD`,
which `hex_walk::walk_stretches` is told to pass, and it answers its line (`Guard`) — a stair's and a
ladder's are in `DetailOut.do_guards`, for the caller to stop a walk at.

## A building's shell

`shell_of_cells(sf, cells, unit, thick)` stands a building's outer walls on the outline of its cells
(`cells_outlines`), their outer face on it and their thickness inside — the walls follow the outside of
the hexes; `shell_of(sf, xs, ys, thick)` does the same for any outline, and `shell_of_middle` for an
outline drawn down the walls' middle (half a wall each side of it).  A `Shell` holds each wall's
surface and outward normal, and each corner's outer, inner and middle points (the middle: the floors'
outline, so a floor's edge runs in the walls).  The details read its walls (`shell_walls`);
`shell_wall_quads` draws a wall with the openings they cut, its inside face a material of its own;
`shell_roof_tops` gives a wall's top under a `roof_ridge` roof, so it rises to the roof over it.
`slab_quads` lays a floor: a slab less the holes the details opened in it (`DetailOut.do_holes`).
The rooms are the caller's: lines it draws with `hex_edge::wall_quads`, on the hex edges or in metres.
Worked by hand in `tests/07-shell.loft`.

## Round walls

A `Ring` is a circle on the plan: a round tower's, a turret's, a rotor duct's.  `ring_corners` is its
polygon at the angles an arc's wall breaks at (a floor in it meets the wall exactly); `ring_seam`
puts a whole ring's seam (which no opening may cross) away from its doors.

A straight wall between rings runs only on the headings: a multiple of 30° (`ring_heading_ok`), or
of 15° where the caller asks for the twenty-four — never the angle two circles alone give.  So it
is a wall like any on the lattice, and its doors, windows and materials are placed as on any other.
To reach a ring it runs on along its own heading until each face meets the ring:
`ring_run(sf, a, b, deg, k, thick, in_less)` gives its surface and those ends, for
`hex_edge::wall_quads` with the openings on that surface — a curtain run into two towers (both faces
ending on the circle down the tower wall's middle, `in_less` 0), or a wall mitred to an arc wall as
thick (`in_less` its thickness).  `ring_crossing` is where a line meets a ring.

`shell_of_rings(sf, rings, sides, ins, thick)` is a building's shell round rings: an arc on each ring,
and from each ring to the next one heading (the line touching the nearer ring, the other standing out
past it) or two (meeting at a corner), each set its `ins` in from touching.  It is a `Shell`, so
`shell_wall_quads` draws its walls — an arc wall's inside face its own material too — the openings on
its surfaces are cut, and the details read it; `shell_outline` gives the outline on either face or
the middle, with an arc's corners at its breaks, for its floors.  `RingShell` adds, per ring, its
arc's wall and angles.  Worked by hand in `tests/11-rings.loft`.

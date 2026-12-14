<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_ground — the ground structures stand on, and the routines that shape it

The ground of one **place**, authored: a height and a surface kind per cell (`hex_field`'s
`Heights` and `Labels` over a window), and five ways to shape it — terraces made smooth, a round
hill, a structure seated, a structure dug in, and cliffs where a front must not slope.

It is not `hex_terrain`. That package *generates* land: an overland lattice, hydrology, rivers, a
surface sampled anywhere. This one shapes the ground of a town somebody drew.

Part of the `hex_*` family beside `hex_field` (the heights and labels it writes), `hex_draw` (the
straight sides a bank and a cliff run along) and `hex_place` (the seat).

## Using it

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

Add the dependency and `use hex_ground;`. [`USAGE.md`](USAGE.md) is the map of the surface, with
every claim a passing assertion in `tests/01-hex-ground.loft`.

**Units.** A ground carries its `step`: the distance between two neighbouring cell centres in your
unit, which is the unit heights are in too. `sqrt(3)` is the lattice's own world unit; `1.5` is a
ground in metres where a hex step is 1.5 m. Every distance you pass — a hill's radius, a bank's
width, a cliff area's box — is in that unit.

**Straight, not zigzag.** A bank and a cliff follow `hex_draw::cells_outlines` of the cells
concerned: the same straight lines a road's edge or a house's wall is drawn along. So a stream's
bank does not wobble with the cells, and a cliff stands where the terrace's edge is drawn.

Extracted from tile-world-game, whose town it was checked on: the whole place regenerates byte
for byte from these routines. Its rules for the ground (`HG-…` in its `formal/hex-houses.md`)
are cited by tag from the routines that keep them.

## Its normal

`ground_normal_at(g, x, y)` is the way up from the ground as it is drawn, of unit length, from its slope
half a step either way.  A view that lights each corner of a cell's fan by it gets one light where two
faces meet, so the ground reads as one surface and not as the triangles it is drawn in.  On a plane it is
the plane's normal exactly (`tests/02-normal.loft`).

## One structure's ground

For a building standing in the ground, given its outline (the outer faces of its walls, as x and y
lists):

- `ground_around(step, xs, ys, reach, z)` is flat ground at `z` over the window that holds the
  outline and `reach` round it, a cell to spare on every side — shape it (`ground_hill`), then seat
  the building;
- `ground_cells_under(g, xs, ys)` are the cells to seat it on (`ground_seat`): those inside the
  outline and those within half a step outside it.  The cells inside alone leave the outer half of
  its walls on ground that blends away, a step down at its door;
- `ground_triangles(g, xs, ys)` is the ground as it is drawn — each cell's six triangles — ending
  against the outline, the triangles it crosses cut along it (`hex_roof::roof_plane_faces`), so
  the ground meets the walls as a floor does inside; `ground_quads(q, tris, mat)` lays them into a
  `hex_edge::Quads` as tops, walked on and pointed at; `ground_cell_triangles(g, q, r)` is one
  cell's six and `ground_cell_corner(g, q, r, j)` one corner of it, for a caller that draws the
  ground cell by cell;
- `ground_lay(g, xs, ys, kind)` lays a surface kind on the cells whose centre lies inside an
  outline: a yard's paving, a field, a court.

An outline asked about at many points has its sides made once, `outline_sides(xs, ys)`;
`sides_inside(sides, x, y)` is whether a point lies inside them (the even-odd count, so a second
loop is a hole) and `sides_distance(sides, x, y)` how far it lies from the nearest, positive inside.

`tests/03-around.loft` works each through on a square, an L and a ring.

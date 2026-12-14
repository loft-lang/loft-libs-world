<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_roof — roof profiles as a height field, and the fit that recovers them

The **height** axis of the `hex_*` family. A roof is not a separate object: it is
`hex_field`'s `Heights` over a cell set. Seven profiles write it — `roof_cone`, `roof_ridge`
(a gable, or a hip with a shorter ridge), `vault_arc`, `roof_hip`, `dome`, `vault_groin`,
`vault_cloister` — and `roof_match` reads a height field back as a plane, a cone, a dome or
a ridge (`ROOF_UNKNOWN` when none fits), which `roof_eval` then draws exactly.

**A roof must drain.** `roof_ponds` counts cells with no downhill neighbour; a profile that
ponds is a roof that leaks, and it is the load-bearing property every profile is checked on.

⚠ `roof_match` takes a **tolerance** and is a genuine fit — it recovers a profile from a
height field nobody authored. That is licensed; it is not an `ε` smuggled into an exact
path.

`eave_spread` is the second check: a roof built from the wrong distance source still has an
apex and still drains, and only the spread of its eave heights shows it.

Six contracts a signature does not carry — a roof that passes every cheap check and fails
at the eave, a centre given in cells instead of world units, groin against cloister,
ponding on the boundary, and drawing the recovered surface rather than the cells — are
worked in `tests/02-worked-examples.loft` (`@HXR-001..006`), cited from the functions they
belong to.

Depends on `hex_field` for cells and heights and on `hex_way` for ridge and crown lines.

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

## A hipped roof

`roof_hip_fit(cx, cy, ux, uy, half_long, half_short, eaves, slope)` is the ordinary roof of a house on a
rectangle (`ROOF_HIP`): it rises at one slope from all four eaves, its height a slope times the distance to the
outline, so its hips run at 45 degrees on the plan and its ends are planes (`ROOF_RIDGE` rounds them as a cone
does).  `roof_eval` reads it anywhere; `roof_hip_faces(fit, eaves)` answers its two sides and two ends as faces,
with the eaves as low as the caller lets the roof run on past the walls.  Worked by hand in `tests/03-hip.loft`.

## A roof of ridges, as faces

`roof_ridge_faces(track, peak, slope, xs, ys)` answers the very surface `roof_ridge` draws —
`peak - slope x` the distance to the nearest segment of a track of ridges — as flat faces over an
outline, each with the segment and side it lies on.  A ridge running past both ends is a gable roof; a
second segment from it out past a wall is a gable over that wall, its valleys where the two distances
are equal and, in front of the wall, its roof the roof, so the main roof's eaves stop either side of it.
Straight segments whose ends lie outside the outline or on another segment.  Worked by hand in
`tests/04-ridge-faces.loft`.

## A roof with a thickness

`roof_thickness_faces(faces, thick)` answers what a roof `thick` thick adds to its faces: each face
again `thick` lower, facing down (`ROOF_UNDER`), and a band down from every edge no other face shares —
the eaves, a gable end's verge, the sides of a gap — facing out (`ROOF_EDGE`).  An edge is shared when
its middle lies on another face's edge, so faces cut at different places along one line close nothing
between them; given the roof's faces with its details' (`roof_ridge_faces`), a valley closes nothing
either.  Worked by hand in `tests/06-thickness.loft`.

## A floor, a stair's slope: a plane less its holes

`roof_plane_faces(fit, xs, ys, holes)` answers a plane's faces over an outline less every hole lying on
it — a floor with a stair's well and a hatch cut from it, a stair's slope, a roof of a single pitch.
`holes` are convex faces with their corners at the height of the plane they open (`hex_draw`'s details
answer them, `DetailOut.do_holes`); a hole at another height is another plane's.  A flat floor's fit is
`roof_level(z)`, and a plane with no hole takes `roof_faces_none()`.  An outline that turns
in — a deck round two ducts, a U — is first cut into a few convex pieces: its ears, merged while two
sharing a side make one convex piece, a corner that turns not at all dropped first.  Each hole is taken
from every piece it reaches side by side — the part beyond its first side, of the rest the part beyond
its second, and so on — so a hole of n sides (the circle a rotor turns in) cuts a piece into at most n
and leaves a piece it misses whole.  A face has a corner wherever its edge passes a hole's corner, so
`roof_thickness_faces` makes a slab of them, closed round the outline and every hole and nowhere
between two faces.  A convex outline with no hole answers itself, one face.  What either judges none —
a hole off the plane (`ROOF_FLAT`), a piece of no area or a corner that turns by none (`ROOF_NONE`), a
point on an edge or on a hole's side (`ROOF_NEAR`) — is a part of the outline's size, so a plane drawn at any scale is cut as at full size,
scaled.  Worked by hand in `tests/07-plane.loft`.

## A roof's architectural details

As a door or a window is placed on a wall and its shape follows from the wall round it, a roof's detail
is placed on a building and its shape follows from the roof and the wall round it (`RoofDetails`,
`roof_detail_add`).  Any number, anywhere on the roof:

- `DETAIL_GABLE` — a gable over an outer wall, a tile wide and half a tile high as the tile set draws one
  over a door: its front in the wall's plane, its ridge back to where the main roof stands as high, its
  valleys on the main roof, and in front of the wall the main roof's eaves stopping either side of it.
  Behind the wall the main roof leaves out what the gable stands over, from the wall's top at its sides
  along its valleys to its ridge's end: the gable's slopes cover it and its wall closes it, so with a
  thickness no edge band stands in the wall's plane.

`roof_ridge_faces` takes them and answers their faces with the roof's (or leaves them to `roof_detail_faces`,
for a caller adding each detail's faces itself, as `hex_draw`'s details do); a chimney is an item there,
adhering to the surface under it; `roof_ridge_profile` answers the
roof's height along a wall — a gable end, a wall rising over a door to its gable — as `hex_edge::wall_quads`
takes a top.  Worked by hand in `tests/05-details.loft`.

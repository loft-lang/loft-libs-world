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

`roof_hip(cx, cy, ux, uy, half_long, half_short, eaves, slope)` is the ordinary roof of a house on a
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

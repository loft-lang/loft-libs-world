<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# hex_terrain

The OVERLAND terrain layer of the `hex_*` family: a coarse overland hex lattice
(pointy-top, odd-r — the moros convention via `hex_grid`) is the terrain
authority; the fine, walked world derives from it by **pure functions**.

The same model serves crawler, moros and dryopea; `CONVERGENCE.md` at the repo
root says how the `hex_*` packages divide the work.

A guide: [docs/01-getting-started.loft](docs/01-getting-started.loft).

## Model

- **Cells** carry height / material / moisture / flow direction + accumulation
  / relief — the same record shape works at every scale (dryopea's
  `OverlandMap` is the sibling of this layout).
- **Seamless merge**: fields at a fine point are a smooth kernel blend of the
  overland cells around it — adjacent tiles merge by construction.
- **Terrain types are content**: per type TWO independent numbers — `tt_rise`
  (general lift taken from tile relief) and `tt_steep` (internal jaggedness,
  which also wins boundary contests: between any two types runs a crisp
  fractal LINE and the steeper type claims the contested band).
- **Relief**: max neighbor height delta, compounded by the COUNT of steep
  neighbors; water-flow cells contribute zero — rivers cut deep for free.
- **Rivers**: priority-flood hydrology for truth; geometry = canonical
  left/right edge bit per shared edge + hash-jittered interior control point
  (confluences) + fractal midpoint displacement that meanders harder on flat
  land near the sea; courses trim to attach exactly ON the sea/lake
  shorelines; every course carves an additive, slope-shaped valley and the
  carved mouth floods — the sea comes inland, proportional to river size.

## The invariant, and the half it does not cover

**Sampling is pure**: a sample is a function of `(terrain, types, params, rivers,
x, y)` and nothing else — no hidden state, no sequential RNG, no raster
propagation — so the fine world derives on demand, in any order, from any
viewport. That is what "window independence" names, and the tests hold it by
rebuilding the world from the same seed and asserting sampled equality.

**The record itself is NOT independent of the map's extent**, and the phrase
invites the opposite reading. Hydrology is a global pass and flow accumulation is
a catchment property, so widening the map raises accumulation everywhere, which
flips cells to water, zeroes their relief, and moves the fine surface through the
blend kernel. Measured on one authored ramp: a 5×5 window and an 8×8 window
differ at 24 of 27 interior sample points, by up to 15.1 m, and the smaller map
has no rivers at all where the bigger one has five. **Generate the overland map
once, at its full extent; a window is a unit of sampling, never a unit of
generation.**

## The worked examples

`tests/02-worked-examples.loft` works the ten things a caller gets wrong
(`@HXT-001..010`), cited from the functions they belong to: the overland lattice
is a THIRD lattice and is measured in metres (`@HXT-001`); sampling is pure but
the record is not extent-independent (`@HXT-002`); hydrology rewrites the heights
you authored and the passes have an order (`@HXT-003`); relief compounds by the
COUNT of steep neighbours and water takes none (`@HXT-004`); a cell's own centre
does not read its own height, because the kernel overlaps on purpose (`@HXT-005`);
outside the map is a plateau, never a refusal (`@HXT-006`); the shoreline and the
finished water are two different questions (`@HXT-007`); a type boundary is a
line, not a crossfade (`@HXT-008`); the distance to a river is true as far as a
river reaches and no further (`@HXT-009`); and a lake's surface is flat where its
cells are not (`@HXT-010`).

## Use

```loft
use hex_terrain::*;

p = terrain_params(seed, 500.0);          // 500 m overland tiles
t = terrain_new(48, 37);
// ... author cell heights/moisture/materials (content side) ...
terrain_hydrology(t, p, lake);            // flood-fill, flow, accumulation;
                                          //   `lake` = your lake type's index in `types`
// ... classify land materials (content side) ...
terrain_relief_pass(t, types, p);
rivers = terrain_rivers(t, types, p);
smp = terrain_sample(t, types, p, rivers, x, y);   // height/material/water/river distance
lakes = terrain_lakes(t, types, p);                // each lake's level, once
lvl = terrain_lake_level(t, p, lakes, x, y);       // the flat water at a point, or null
```

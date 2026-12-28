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

`tests/02-worked-examples.loft` works the things a caller gets wrong
(`@HXT-001..015`), cited from the functions they belong to: the overland lattice
is a THIRD lattice and is measured in metres (`@HXT-001`); sampling is pure but
the record is not extent-independent (`@HXT-002`); hydrology rewrites the heights
you authored and the passes have an order (`@HXT-003`); relief compounds by the
COUNT of steep neighbours and water takes none (`@HXT-004`); a cell's own centre
does not read its own height, because the kernel overlaps on purpose (`@HXT-005`);
outside the map is a plateau, never a refusal (`@HXT-006`); the shoreline and the
finished water are two different questions (`@HXT-007`); a type boundary is a
line, not a crossfade (`@HXT-008`); the distance to a river is true as far as a
river reaches and no further (`@HXT-009`); a lake's surface is flat where its
cells are not (`@HXT-010`); a seed gives a world of its own (`@HXT-011`), made with a
program's own routines where it has them (`@HXT-012`), of as many continents as it
names (`@HXT-013`), apart or joined (`@HXT-014`).

## A world from a seed

`terrain_world` makes the overland map itself. The seed says where land lifts and how
rough it is. Streams then wear it down, so valleys branch and join, and each continent's
heights are handed out by rank, so its numbers hold exactly and water still runs down.

```loft
p = terrain_world_params(seed, 1500.0);                // 1500 m cells
plan = TerrainPlan {
  pl_continents: [terrain_continent("asia",  TEMPERATE, 0.5, 0.3, 1.4),     // name, kind, place, size
                  terrain_continent("india", TEMPERATE, 0.6, 0.8, 0.7),
                  terrain_continent("south", FROZEN,    0.1, 0.95, 0.8)],
  pl_joins: [TerrainJoin { jo_a: 1, jo_b: 0, jo_land: 1.0, jo_rise: 1.0, jo_wide: 30000.0 }] };
w = terrain_world(220, 150, p, terrain_world_types(), plan, rules);
for l in w.tw_lands { println("{l.la_name}: {l.la_cells} cells of land, highest {l.la_top:.0} m"); }
rivers = terrain_rivers(w.tw_map, terrain_world_types(), p);  // and sample `w.tw_map` as below
```

The plan is plain records, so a program can keep it in a file. `terrain_mainland()`
is one land over the whole map. A kind is a number that means something to the program
only: the routines in `TerrainRules` are told it. Take `terrain_rules()` and set the ones
you want; each may be a closure over the program's own tables.

| Routine | Decides |
|---|---|
| `ru_shape` | a continent's numbers: share of sea and mountain, highest point, breadth of the ranges, how fast streams cut |
| `ru_lift` | where its land lifts |
| `ru_curve` | how its mountains share out their height |
| `ru_touch` | one cell's height, before water runs: an ice sheet, a level place to build on |
| `ru_ground` | what a cell is, from its height, valley or ridge, water, distance to the sea |
| `ru_lake` | what a lake is there: water, or the ice over it |

```loft
rules = terrain_rules();
rules.ru_shape = fn(kind: integer, seed: integer, across: float) -> TerrainShape {
  base = terrain_shape(seed, across);
  if kind == FROZEN { TerrainShape { sh_high: 0.7, sh_top: 4000.0, sh_wear: 0.2, ..base } } else { base }
};
rules.ru_ground = fn(c: const TerrainCell) -> integer {
  if c.ce_kind == FROZEN && c.ce_h > 0.0 { ICE } else { terrain_ground(c) }
};
```

Two continents have sea between them unless a `TerrainJoin` joins them (`@HXT-014`):
`jo_land` is how much of their border is land, from a narrow neck to all of it, and
`jo_rise` how hard they pushed into one another, from running on level (0) to the highest
mountains of both along the border (1). Over `jo_wide` metres the one becomes the other,
so a border is no cliff, and there is always a way by land across. A cell there is told
the other kind and how much of it (`ce_other`, `ce_mix`), so grounds can thin out over it.

On a large map, sample with `terrain_rivers_near(rivers, p, x0, y0, x1, y1)`: the same answers
inside that box, without walking along every river (`@HXT-015`).

Steep ground is a smooth slope until `terrain_crag_at` breaks it up (`@HXT-016`): crags of
ledges and upright faces on spurs and the steepest sides, loose stone at the foot of the
faces and in the hollows and chutes between them. It takes a height and how the ground lies
about it (`terrain_lie`, from twelve heights round it), and answers one point, so it needs
no map. Gentle ground is not touched. `TerrainCliffs` holds its numbers.

`w.tw_lands` tells what each became, and
`terrain_land_at` whose a place is. A cut world has no lakes unless `ru_touch` digs them
or its streams barely cut.

## Use

This is for a map the program authors itself.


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

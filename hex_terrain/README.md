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
names (`@HXT-013`), apart or joined (`@HXT-014`); water runs along mountains as well as
straight out of them (`@HXT-017`); a coast is smooth and has dunes (`@HXT-018`); great rivers
are wide, open to the tide and build land (`@HXT-019`); ways join places, cross each other and
never turn in a point (`@HXT-022..024`); pieces join at the sides (`@HXT-025`).

## A world from a seed

`terrain_world` makes the overland map itself, **the water before the mountains**. The seed
says where there is land. Every cell then gets a direction for its water, much like its
neighbours'; where water meets itself again, that circle is opened towards a random point
further away. Last, every cell is raised over the one its water runs to, by how hard the
ground was pushed there: along the borders where continents clash, along old, worn ranges
inside them, and hardly at all elsewhere. So most land is low, and mountains stand together.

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
| `ru_shape` | a continent's numbers: share of sea, highest point, how much is left of its old ranges and how far apart they are, how strongly valleys gather |
| `ru_lift` | where its land lifts |
| `ru_push` | how hard the ground was pushed at a place, 0 to 1; it is told how hard continents clash there |
| `ru_touch` | one cell's height, before water runs: an ice sheet, a level place to build on |
| `ru_ground` | what a cell is, from its height, valley or ridge, water, distance to the sea |
| `ru_lake` | what a lake is there: water, or the ice over it |

```loft
rules = terrain_rules();
rules.ru_shape = fn(kind: integer, seed: integer, across: float) -> TerrainShape {
  base = terrain_shape(seed, across);
  if kind == FROZEN { TerrainShape { sh_sea: 0.2, sh_top: 4000.0, sh_old: 0.8, ..base } } else { base }
};
rules.ru_ground = fn(c: const TerrainCell) -> integer {
  if c.ce_kind == FROZEN && c.ce_h > 0.0 { ICE } else { terrain_ground(c) }
};
```

Two continents have sea between them unless a `TerrainJoin` joins them (`@HXT-014`):
`jo_land` is how much of their border is land, from a narrow neck to all of it, and
`jo_rise` how hard they pushed into one another, from running on level (0) to the highest
mountains of the world along the border (1). `jo_field` is for a push that lasted: a whole
field of mountains that many metres into `jo_b`. Over `jo_wide` metres the one becomes the other,
so a border is no cliff, and there is always a way by land across. A cell there is told
the other kind and how much of it (`ce_other`, `ce_mix`), so grounds can thin out over it.

Coasts are made by `terrain_coast`, which `terrain_world` runs; run it yourself on a map of
your own. The outline is smooth, land gains a little on the sea all along it, and low coasts
have a beach with rows of dunes. A river grows nearly as fast as the water it gathers. At the
sea the tide wears its mouth to a funnel, hardly so where it comes down steeply, and a great
one builds land of mud out into the sea. A sample says how far inland it is (`ts_shore`), how
much of a dune (`ts_dune`) and how much of the ground is mud (`ts_mud`). Set `tp_river_least`
to the step you sample at, or the smallest rivers break up. `tp_dune` is how high the dunes
stand, 16 m unless you say; their rows and their belt grow with it.

On a large map, sample with `terrain_rivers_near(rivers, p, x0, y0, x1, y1)`: the same answers
inside that box, without walking along every river (`@HXT-015`).

Steep ground is a smooth slope until `terrain_crag_at` breaks it up (`@HXT-016`): crags of
ledges and upright faces on spurs and the steepest sides, loose stone at the foot of the
faces and in the hollows and chutes between them. It takes a height and how the ground lies
about it (`terrain_lie`, from twelve heights round it), and answers one point, so it needs
no map. Gentle ground is not touched. `TerrainCliffs` holds its numbers.

`w.tw_lands` tells what each became, and
`terrain_land_at` whose a place is. Lakes lie among hills and
mountains where rivers combine, `sh_lakes` of those places; most are small and a few run
far up their valleys. On flat land the same places are too well drained for one, and
`sh_moors` of them are moors: `ce_moor` tells `ru_ground` (`@HXT-020`). The one large water in low land is an inland
sea, which storms and the tide broke open behind the mouth of a huge river, in the land its silt made
(`@HXT-021`). `sh_inland` is how many km² that takes; as on Earth it takes a Rhine or a
Nile, so a small world has none. The dunes keep the old coast line before it, as a row of islands.

## Roads and railways over a map

`terrain_ways(t, types, p, rivers, rule)` looks at the land once for one kind of way. `rule`
holds how steep it may be and what climbing, a slope, wet ground, a river, a tunnel and a
high bridge cost, in metres of open way; a price of 0 for a tunnel or a bridge means it makes
none. `terrain_way_join` then joins two places by the cheapest course and answers its price,
or null when it would cost more than you allow. What is laid is cheap to use again, so many
joins make a network. A way goes round a ridge or under it, whichever is cheaper
(`@HXT-022`), and never turns back in a point (`@HXT-024`).

When all is joined, `terrain_ways_ease` draws the ways out straight and brings them down to the
land, and `terrain_way_lines` answers them as lines with a height of their own, each point on
the ground, in a tunnel or on a bridge. `terrain_lines_meet` gives a second kind of way level
crossings with the first, and `terrain_line_at` says how far a point is from the nearest line
(`@HXT-023`). Give it a `clear` height and lines further apart than that pass over each other instead.
What stands under or on a line is the program's.

## Pieces on the triangles

What fills a triangle can be drawn by hand, once: a `TerrainPiece` holds the ways that cross it, end in
it or leave one another. `terrain_pieces_lay` turns pieces onto every triangle `takes` names and joins
them. Each triangle draws its own as if it were alone; then each side pairs what reaches it from both,
and a pair meets on one spot in one direction. What is left over ends short of the side or past it. So
any piece may lie beside any other. A stroke ends before a place where `land` answers null and before a
stroke it does not belong to, and no strokes close a ring. `terrain_stroke_thick` says how thick one is
along its length (`@HXT-025`). Whether it is a tree, a wall or a river is the program's to say.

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

<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# loft-libs-world — hex-world data + addressing for loft

Multi-package chunk repo for **hex-grid world libraries** — data
models, addressing primitives, and authoring surfaces for games
built on a hexagonal world map.  Each subdirectory is an independent
loft package published to the registry under its own name.

Per the chunked-repo design in
[loft's lib_plans/12-library-extraction/](https://github.com/loft-lang/loft/blob/main/doc/claude/lib_plans/12-library-extraction/README.md)
§ Chunk grouping, and the 6-chunk topology in
[LAVITION.md](https://github.com/loft-lang/loft/blob/main/doc/claude/LAVITION.md)
§ Library model.

## Why this chunk exists

The `hex_*` packages are one family over one lattice, each a single axis of it:
`hex_grid` is the lattice's mathematics, `hex_field` the cells and their outlines,
`hex_edge` the walls and what they stop, `hex_roof` and `hex_ground` heights,
`hex_draw` a building as faces, `hex_world` and `hex_terrain` how a large world is
stored.  A program installs the ones it uses; each names what it needs of the others in
its `loft.toml`.  `tile_world` is a world on a square grid.

The chunk is **headless-usable** — no GPU or audio dependency.
Rendering helpers (e.g. hex-to-screen projection, mesh extrusion)
live in the [`loft-libs-graphics`](https://github.com/loft-lang/loft-libs-graphics)
chunk and consume hex_world types via dep.

## Packages

| Package | What it is |
|---|---|
| [`hex_grid`](hex_grid/) | Hex-grid geometry — pointy-top, ODD-R OFFSET coordinates: coordinate/pixel conversion, neighbours, distance, corners and canonical edges, plus a square local basis for right-angled structures placed on the hex world |
| [`hex_field`](hex_field/) | Exact-integer hex cell sets and their outlines — the base of the hex_* family |
| [`hex_form`](hex_form/) | The exact turtle form on the hex lattice, and its canonical text |
| [`hex_shape`](hex_shape/) | The line primitive, the box and the arc — the shape vocabulary of the hex_* family |
| [`hex_way`](hex_way/) | A way is an exact centreline plus offsets, never a rasterised band |
| [`hex_edge`](hex_edge/) | Collision as an edge set, and the analytic surfaces behind it |
| [`hex_roof`](hex_roof/) | Roof profiles as a height field, and the fit that recovers them |
| [`hex_ground`](hex_ground/) | The ground of one place: a height and a surface kind per cell, shaped into terraces, a hill, a seat, a cut and cliffs |
| [`hex_draw`](hex_draw/) | Draw a model into the field, and read its wall surface back |
| [`hex_place`](hex_place/) | Place, seat and combine — the operations a model survives |
| [`hex_recover`](hex_recover/) | Rebuild a model from the field — exactly, or with a reported residual |
| [`hex_fit`](hex_fit/) | The doorstep — refuse at authoring time what would not round-trip |
| [`hex_body`](hex_body/) | The moving body — rigs, revolute joints with computed limits, pure poses, and collision proxies. hexbody's own body model, part of the hex_* family |
| [`hex_walk`](hex_walk/) | A body walking through a built world: walls, steps, doorways it eases into, door leaves it pushes and pulls, ladders, and a head that turns before the body |
| [`hex_world`](hex_world/) | Sparse 32x32-chunk hex-grid world data model — Cell / Chunk / World with binary save/load |
| [`hex_terrain`](hex_terrain/) | The OVERLAND terrain layer of the `hex_*` family: a coarse overland hex lattice |
| [`tile_world`](tile_world/) | An unbounded, layered square-grid world, and the routines that answer questions about it: paths, sight and light |

Each package's version is the `version` in its `loft.toml`; the registry lists every
published one (`loft api --registry`).

## License

LGPL-3.0-or-later for every package in this chunk.  See `LICENSE`.

## hex_grid

The GEOMETRY axis: the canonical hex-grid math every other `hex_*` library builds on —
pointy-top, odd-r offset, `L = sqrt(3)` (the moros convention, executable): lattice<->world
conversions, neighbors, distance, corners, canonical edges, plus the 12-orientation square
(`cell_*`) local basis for right-angled structures placed ON the hex world. Pure functions,
no state, no deps. Extracted from the crawler roguelike.

Family convergence (one hex basis for crawler / dryopea / moros — the
coordinate-convention rule, the bridge, the hex_walls/hex_terrain merge plans):
**[CONVERGENCE.md](CONVERGENCE.md)**.

How a building's pieces come together — two pieces never take one place, the guard that checks
it, and the primitives that keep it as architectural details are added:
**[COMPOSITION.md](COMPOSITION.md)**.

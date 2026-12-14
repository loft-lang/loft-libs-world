<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# tile_world — an unbounded, layered square-grid world, and the routines that answer questions about it

```sh
loft install tile_world
```

The world model a 2-D (90-degree) game stands on.  It holds what is where, and answers:
- how far it is to walk somewhere (`shortest_path`);
- what can be seen from where (`line_of_sight`);
- how much light falls on each cell (`shades`).

What the pieces of a game do, such as pushing, climbing or picking up, is the game's: it
declares its kinds here and moves things with `place` and `take`.

## The memory model

- **Layers:** `z` is the floor level, unbounded both ways: negative below the ground,
  positive above.
- **Chunks:** each layer is an unbounded grid held in 32x32 chunks, which exist only where
  something was set.  They're found through a hash keyed on `(cx, cy, z)`; this is the
  hex_world and moros addressing, with floor division for negative coordinates.
- **Terrain:** two bytes a cell, a kind (0..15) and a tile number (0..4095, the picture), so a
  chunk is 2 KB.
- **Ground:** a layer can have a ground (`set_ground`): every cell of it nobody set reads as
  that terrain, so open land costs no memory.  A cell set to void is a pit even then; `clear`
  gives a cell back to the ground.
- **Edges and rise:** a cell holds its north and its west edge (the east and south ones are its
  neighbours'), so walls, fences, doors and windows can stand BETWEEN cells; and a rise, its own
  height in steps, for slopes.  They share one 32-bit word a cell, in an array a chunk gets only
  when one of its cells first has an edge or a rise.
- **Slant:** the same word holds a cell's 45-degree face, which corner its open half lies in, so
  a game can draw a wall or a rock face running at 45 degrees.  It is a picture only: walking,
  sight, light and standing on the cell read it as its kind, whole.
- **Ceiling:** the same word holds how far a cell's ceiling hangs below the floor of the layer
  above, in steps, so a renderer can lower, slope and vault ceilings as the rise does floors.  No
  routine reads it: sight, light, paths and the open sky stay with the layers.
- **Things:** numbers the game chooses, kept in a second sparse hash of per-cell stacks,
  bottom first.

## Kinds

The game declares each terrain kind and each thing; the routines read only what it declared.

```loft
use tile_world;

const FLOOR = 1;
const WALL  = 2;
const TABLE = 1;
const TORCH = 2;

fn main() {
  w = tile_world::world();
  tile_world::terrain_kind(w, FLOOR, true, false, false, ".");   // walk, opaque, light, glyph
  tile_world::terrain_kind(w, WALL, false, true, false, "#");
  tile_world::thing_kind(w, TABLE, 2, true, false, false, "T");  // height, blocks, opaque, light, glyph
  tile_world::thing_kind(w, TORCH, 0, false, false, true, "i");
}
```

- **Undeclared terrain:** a terrain kind nobody declared (other than void) is a wall: not
  walkable, and opaque.
- **Undeclared things:** a thing nobody declared is 1 high, blocks, and is not opaque.
- **Edges:** `edge_kind(w, kind, walk, opaque, glyph)`: a wall is neither walked across nor seen
  through, a door is crossed but blocks sight, a window and a fence are seen through but not
  crossed.  An undeclared edge kind is a wall.

## API

| Function | |
|---|---|
| `world()`, `terrain_kind`, `thing_kind`, `walkable_kind`, `thing_height` | a world, what its kinds are, whether a terrain kind is walkable, and how many height steps a thing adds |
| `VOID`, `set_terrain`, `fill`, `terrain`, `tile`, `open_sky`, `chunk_count`, `chunk_of`, `inside` | the grid (`VOID` = 0, an empty or pit cell) |
| `layers(w)`, `chunks(w, z)`, `stacks(w)` | what the world holds, in a fixed order: for saving it, or walking all of it |
| `set_ground(w, z, kind, tile)`, `ground`, `ground_tile`, `ground_layers`, `clear`, `is_set` | a layer's open land, and unset versus set-to-void |
| `edge_kind`, `set_edge(w, x, y, z, side, kind)`, `edge`, `crossable`, `see_through` | edges between cells (`NORTH`, `EAST`, `SOUTH`, `WEST`) |
| `set_rise(w, x, y, z, steps)`, `rise` | a cell's own height, 0..15 steps; `height` adds it under the things |
| `set_ceiling(w, x, y, z, steps)`, `ceiling` | how many steps (0..15) the ceiling over a cell hangs below the floor of the layer above — 0 its underside; for a renderer that draws ceilings, read by no routine |
| `set_slant(w, x, y, z, toward)`, `slant` | a 45-degree face: which corner (`NORTH_EAST`, `SOUTH_EAST`, `SOUTH_WEST`, `NORTH_WEST`; 0 none) the cell's open half lies in — a picture only, every routine reads the cell as its kind |
| `place`, `take`, `things`, `top`, `height` | the stacks |
| `passable`, `opaque`, `lit` | questions about one cell |
| `shortest_path(w, x0, y0, x1, y1, z, limit = 64) -> vector<(integer, integer)>` | breadth-first over passable cells and crossable edges; the goal may be a thing to walk up to |
| `line_of_sight(w, x0, y0, x1, y1, z) -> boolean` | no opaque cell or edge between (Bresenham; a diagonal step sees round either side of a corner); a wall itself is seen |
| `shades(w, x0, y0, x1, y1, z, lights = [], start = [], daylight = true) -> vector<integer>` | 0 at a light, one shade darker per step, up to `DARKEST` (7) and never black; the open sky is daylight, opaque cells are lit but pass no light on, `lights` adds what figures carry; `start[k]` is the shade the k-th of them starts at (0, full, when missing): a torch burning down reaches less far; `daylight` false is night — the open sky gives no light, lamps and `lights` still do |
| `reach(w, x, y, z, start = 0) -> vector<integer>` | the shades one light at (x, y) gives alone, spread as `shades` spreads it, over the square of `DARKEST` cells round it (row by row, `2 * DARKEST + 1` a side): what a GPU lights a torch by apart from the others.  `shades` with lights is, cell by cell, the brightest of `shades` without them and each reach — except where a light stands on an opaque cell another light reaches more brightly than it starts |
| `view(w, x0, y0, x1, y1, z, marks = [])` | a layer as text, from the declared glyphs |
| `region(w, x, y, z, limit) -> vector<(integer, integer)>` | the cells connected to (x, y) holding the same kind and tile, four ways and never across an edge, nearest first, at most `limit` (a ground has no end): what a fill paints |
| `block(w, x0, y0, x1, y1, z) -> vector<integer>` | a box of cells read at once, two numbers a cell — kind, rise, slant, ceiling and things or not; then the north and west edge — each cell's chunk looked up once (two numbers: a 32-bit integer holds 31 bits): what a renderer reading a box wants, where asking each question of each cell looks the chunk up every time |
| `changes(w) -> integer`, `changed_since(w, x0, y0, x1, y1, z0, z1, since) -> boolean` | every change counts one (a write that leaves a cell as it was, none); has the box changed after the count `since` in the same world (false when `w.changes <= since`; reset `since = 0` or check `changes(w) < since` when swapping worlds) — told by blocks of 8 x 8 cells on a layer, a layer's ground and a kind reaching everything: what a view that keeps something built from the world asks before building it again |
| `copy(w, x0, y0, x1, y1, z0, z1) -> World`, `paste(w, from, x, y, z)` | a stamp: a box of cells, rises, slants, ceilings, north/west edges and stacks, moved to (0, 0, 0), with the kinds; pasted, each cell the stamp holds anything at replaces the cell there |
| `turned(stamp, turn, flip) -> World`, `lay(w, from, x, y, z)` | a stamp mirrored east to west and turned clockwise a quarter at a time — the eight ways a part can lie — as a stamp again, its slants and edges turned with it; and a stamp LAID: only what it holds is written, so a cell it left unset keeps what is there and an edge it does not hold is left alone (where `paste` replaces every cell it holds anything at, whole) |
| `lay_cell(w, from, sx, sy, sz, x, y, z, turn, flip) -> boolean`, `lay_stack(w, from, sx, sy, sz, x, y, z)` | `lay`'s rule for one cell, its edges, slant and stack turned with it, and a cell's stack made the stamp's — for a game that lists a part's cells once and lays them where it likes: a part tried in many places, a part with a row repeated |
| `stamp_box(stamp)`, `stamp_size(stamp, turn)`, `stamp_spot(x0, y0, x1, y1, turn, flip, x, y)`, `turned_side(side, turn, flip)`, `turned_slant(way, turn, flip)` | a stamp's box (its set cells and its things) and its size once turned; where one of its cells lands, and what a side and a slant become — for what a game keeps beside its world (a figure, a lock on a door) to go where its cell goes |

## Tests

Seven suites cover the world model over a neutral set of kinds (floor, wall, window; box, lamp,
curtain), with hand-worked answers:
- `tests/world.loft` — addressing, sparse layers, stacks, `shortest_path`, `line_of_sight`, `shades`, `view`, and enumeration;
- `tests/edges.loft` — shared cell edges, ground layers, and cell rises;
- `tests/slants.loft` — 45-degree slanted cell faces;
- `tests/ceilings.loft` — lowered ceilings packed in the cell word;
- `tests/changes.loft` — `changes` and 8 x 8 block-granular `changed_since`;
- `tests/light.loft` — windowed `shades`, per-light `reach`, and `block`;
- `tests/stamps.loft` — `region`, `copy`, `paste`, `turned`, and `lay`.

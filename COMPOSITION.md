<!--
Copyright (c) 2026 Jurjen Stellingwerff
SPDX-License-Identifier: LGPL-3.0-or-later
-->

# COMPOSITION.md — how pieces of a building come together

How `hex_edge`, `hex_draw`, `hex_roof` and `hex_walk` build a house out of pieces — walls, floors,
frames, leaves, stairs, roofs — and the primitives that keep the whole correct as more architectural
details are added.  A design: the invariant first, then the ways the drawing breaks it today, then the
primitives, then where a shape comes from (§ Where a shape comes from — no fixed geometry), then the
order of work.  Status per primitive in § Order of work.

## The invariant

**Two pieces never take the same place** (owner: "in the real world two things cannot be in the same
place at all").  Every point of space belongs to at most one piece, and a face is drawn only where a
piece meets air — or a piece you can see through.  So:

- where two pieces **touch**, the faces between them are inside the whole and are not drawn;
- where one piece would **reach into** another, one is cut from the other — never moved by a hair,
  never drawn over it, never ordered behind it;
- a piece that **moves** (a leaf, a gate, a hatch) keeps a gap from everything round it, as a real door
  has play, so what is drawn round it does not depend on where it stands.

A face drawn where another is takes the same pixels; which one shows flickers from frame to frame and
from one eye to the next.  That flicker is the visible part of a broken invariant, not a rendering
problem: no depth offset or draw order fixes it, only drawing each place once.

## The guard

`hex_edge::quads_overlaps(q)` finds every pair of faces in one place: in one plane (within 2 mm, closer
than a depth buffer tells apart) and sharing area.  Each pair is either **back to back** (two pieces
touching, each drawing the face between them) or **over each other** (a piece reaching into another).
A composition is correct when it answers none.  The game's census (`TW_OVERLAPS=1 ./house.sh <house>`)
lists them by what the two faces are.

## What broke it — the census before composing

Before composing, the census read hundreds of pairs a house (counts in `COMPOSITION-history.md`).
Every kind comes from one of two mechanisms.

**1. Every routine draws its pieces closed, and puts them flush against their neighbours** (back to
back) — physically fine, things touch, but the faces between them are drawn:

| Touching | Where |
|---|---|
| a frame and the opening's reveals (the largest: 105 pairs in the second house) | `feature_quads` boxes against `wall_quads` reveals |
| a frame's own members: posts, head, sill rail, bars, sills | `feature_quads`, each member a closed box |
| a frame or a stair or a ladder standing on a floor | every detail on every slab |
| two pieces of one wall meeting end to end; footings likewise | `shell_wall_quads` called per height range and per wall |
| a wall's top under a ceiling, under the roof's underside | the shell and the slabs / the roof |
| inner walls against each other, against the outer wall, against a footing | the plan's walls |
| a leaf against its frame, two leaves against each other, a leaf on the floor | moving pieces with no play |

**2. Two producers both claim a place** (over each other) — physically impossible; a cut is missing:

| Reaching into | The cut owed |
|---|---|
| a floor slab over the walls' footing and top (it runs to the walls' middle line) | the slab stops at the walls' inner faces |
| the attic floor over the outer walls' tops | the same |
| a floor's edge over a footing's face | the same |
| a gable's roof over the main roof | the main roof's gap reaches under all of the gable's roof |
| inner walls crossing at a junction | one cut back to the other's face |

Under both: a piece is a set of FACES, so nothing knows it is a solid that touches or enters another.
Each routine would have to know its neighbours to leave their shared faces out — N sites, each silent
when it forgets.  That is why the count is in the hundreds, and why each new detail would add more.

## The primitives

### P1 — a piece is a solid

A routine places SOLIDS, not faces: a box, a beam (a box whose top and bottom slope: `beam_add`), a
prism (a profile drawn along a line: a rail, a coping, a gutter, a moulding), a wall (a prism with its
openings cut).  Every face of a solid carries what it is (part, material) and the frame its picture is
laid in (§ One frame a face), so a face cut into pieces keeps one picture across them.  A solid is
closed: each of its
faces bounds it against something.

### P2 — one step composes solids into faces

`compose` turns every solid of a building into the faces that are drawn — the one place that knows
about neighbours, so no routine has to:

- a face lying back to back on another solid's face loses the area they share, and so does that one
  (the general form of what `quads_overlaps` measures: per plane, a face less the faces against it —
  convex pieces less convex pieces, answered as convex pieces; `hex_edge::quads_compose` does this on
  faces today);
- a face lying over another solid's face, facing the same way, is a piece reaching into another: an
  error, reported with the two producers, and not drawn over — the cure is P3 at the producer;
- see-through faces (glass) take nothing away from what is behind them.

`quads_overlaps(compose(...))` is empty by construction, and every library's test of a composition
asserts it.  A second check follows from P1: two convex solids that intersect (not only touch) are in
one place even where no faces lie in one plane (a baluster running up into its rail) — a separating-
axis test over the solids, which faces alone cannot answer.

### P3 — where pieces are meant to meet, one is cut to the other

Who gives way is decided once, as a table, not by each routine: a wall runs through from its footing
to its top and a floor stops at its inner face; a roof stands on a wall's top; a gable's roof is cut
from the roof it stands on; an inner wall stops at the face of the wall it meets.  The cut routines that
exist do the cutting — `wall_quads` cuts openings from a wall, `hex_roof` cuts gaps from a roof,
`slab_quads` cuts holes from a floor — given the outline of what they give way to.

### P4 — a moving piece is a shape on a pose, with play

A leaf, a gate, a shutter, a hatch: its SHAPE is solids in its own frame — any shape, a plain leaf, an
arched one, a glazed one, a gate of bars — and its POSE is `hex_body`'s rig (a hinge, a turn, its
hand).  Its picture is its own, laid over it, and turns with it (§ One frame a face).  `hex_walk` moves the pose and meets the piece's line; drawing places the shape at the pose.
It keeps `LEAF_PLAY` (a few millimetres) from its frame, the floor and a second leaf, so the static
pieces round it compose once, whatever its pose.  The play is the drawing's, not the walk's: a body
cannot pass a gap of millimetres, so the walk meets the leaf's line on over its play — two leaves' lines
overlap, and a body walking into the pair never meets the round end of either, which would push it
sideways along them.  A leaf carries its top (`hex_walk::Leaf.lf_top`), level or an arch's, so
`hex_walk` draws a square leaf and the coach doors' arched ones alike.

### P5 — an opening is a profile

An opening is its span along the wall, its sill line and its head line, each a polyline along the
span: a square head, a segmental arch (`feature_set_arch`), a round or a pointed head are generators
of one.  `wall_quads` cuts any profile (its bands already run between every bend of a head, as the arch
showed), and whatever stands in the opening — a frame, leaves, glass, a stone ring over it — is fitted
to the same profile (`feature_head`).

### P6 — what a detail is given and gives back

- **Given:** its own parameters, named per kind, in place of the fixed `Placed` fields — today
  `pd_d` is a depth, a gable's overhang, an arch's rise, or (in the game) the number of the window an
  arch stands over, and a detail has two materials at most.
- **Gives back:** solids (P1) and moving pieces (P4) to compose, cuts (P3), anchors, and one list of
  what a walk meets — lines, ladders, moving pieces — in place of a channel per kind
  (`do_guards`, the game's own ladder and leaf gathering).
- **Parts** are registered once across the libraries (today `hex_edge` takes 1–9 and `hex_draw`
  20–25 by hand).

### One frame a face

Every face's picture lies in one frame (`hex_edge::quad_picture`, @FR-HE-Picture): its plane's own,
fixed to the world — across level and to the right seen from the side the face looks to, up along
the plane, in metres — unless the piece it belongs to laid its own over it (`quads_lay`).  One rule,
so nothing picks between ways of laying a picture:

- the pieces composing cuts a face into lie in its frame, so a floor cut round a doorway's threshold
  carries one picture across, as do faces in one plane drawn by different producers;
- a piece that moves lays its picture over itself and it turns with it: a leaf, a slice at a time
  for an arched one, is one picture of a door;
- a game reads where a face's picture lies and applies its own measure per material (how wide and
  high one picture is); it lays no frames of its own and keeps none.

How the frame is kept is the library's: `Quads` keeps it out of sight, a face added with
`quad_add` and copied with `quad_copy`.

## Hundreds of kinds — what one costs

The owner's aim: hundreds of different architectural details in games.  They come from the game's
writers more than from these libraries, so what matters is what ONE kind costs to write, and whether a
kind written carelessly can break the whole.  The invariant: **a kind says only what is particular to
it** — its parameters, its shape in its own frame, its cuts — and whatever every kind would otherwise
repeat is done once, by the library.

What every kind repeats today (the library's nine kinds and the game's four):

| Repeated | Where |
|---|---|
| turning its point and its way into axes along it, across it and up | every kind: `gable_coping`, `chimney_add`, `stair_point`, the game's arch and coach doors |
| laying a polygon as quads | three routines in `hex_draw` (`face_quads`, `roof_face_quads`, `polygon_quads`); the game's arch winds each quad and picks its normal |
| saying what a number means | `pd_d` is a depth, an overhang, an arch's rise or a window's number; two materials at most |
| keeping the invariant | each kind alone keeps within its reach and draws nothing twice, and nothing says when it does not |

**The vocabulary** (P1's solids, made concrete in `hex_edge`) — a kind builds from these and nothing else:

- **`Frame`** — a detail's origin and its way on the plan; a point in it is `t` along, `n` across (to
  the right) and `z` up.  A kind works in its frame; the library places the frame.
- **a run** (`run_add`) — a section, any polygon in (across, up), carried along a path in the frame,
  its sections upright and mitred where the path turns on the plan: a box, a beam, a rail, a sill, a
  coping, a cornice, a gutter, a string course round a building, a member along an arch.  `box_add`,
  `beam_add` and `arch_add` are runs of a rectangle.
- **a prism** (`prism_add`) — a polygon on the plan from its foot up to its top, each corner's foot its
  own (it follows a slope): a post, a pillar, a column, a chimney, a baluster, a downpipe.
- **a face** (`face_add`) — any flat polygon, a hollow one too (a moulding's section closing its run).
- **stations** (`stations_along`) — points evenly spaced along a path, as near a pitch apart as a whole
  number of them comes: balusters, posts, dentils, crenels, the cames of leaded glass.
- **a tile** (`tile_add`) — a drawing pushed through a thickness, what is clear in it open: a ladder,
  a railing, a gate, a gable's outline (a stepped one in hard pixels, a neck or bell gable's curves
  drawn soft), a wall with its windows.  Any number of pixels, any size, so a game's own art shapes
  its buildings and a designer with a pixel editor makes a new kind without writing code.

**The check** (`hex_draw::details_check`) — one call runs a kind, the library's or a game's, on a placed
detail and answers what it breaks: a face reaching past the kind's reach, a face of no area, and faces
in one place once composed.  A kind's test is that call; a game checks its own kinds with it.

**Parameters** (P6) — a kind names its parameters (with a default and a range) and its materials, and
a placed detail carries a value for each, so an editor can list them and a kind reads its own by name
instead of borrowing `pd_d`.

## Where a shape comes from — no fixed geometry

**No shape is code.**  A library or a game holds OPERATIONS — what turns a drawing into a solid, fits
it to what it stands on and composes it with the rest — and every shape is authored data.  So a
designer changes how the world looks by editing what was drawn, never by asking for code, and a
library carries no style of its own.

**Two sources, one system:**

| Source | For | What the designer edits |
|---|---|---|
| **A standard PNG** — the default | every shape a picture can carry: an outline, a section, a half-profile, a pattern | the PNG, in any editor: any size, true colour, its alpha the solid's edge (a soft edge a slope) |
| **Shaped in the engine** | what is truly 3D: parts assembled in their own frames (a cart, a leaf on its hinge), a piece seated on a slope or a curve (a chimney through a roof, a fence on a hill), doubly curved forms | the shape in the engine's editor, saved as data like a PNG |

The PNG is the source with every feature.  A format with less — 16 x 16 RGB565 pictures, a palette —
is made FROM it, only to ship to a machine that needs it (`scene3d::add_picture` takes that form,
`add_image` the PNG's), and is never what anyone edits.

**The operators** — everything a kind does to a drawing:

| Operator | A picture becomes | Examples | Where |
|---|---|---|---|
| extrude | a solid of a thickness, its clear pixels open | a gable's outline, a ladder, a railing, a leaf | `hex_edge::tile_add` |
| sweep | a run with the picture as its section | a coping, a frame, a rail, a gutter, a cornice | `run_add`, its section from a picture: owed |
| revolve | a solid turned round an axis from a half-profile | a wheel, a baluster, a chimney pot, a round tower | owed |
| repeat | copies along a path, a whole number of them | steps, rungs, balusters, posts, crenels | `stations_along` |

What places and moves a shape is not a shape and stays operations: the `Frame`, a seat (the surface a
piece meets), a pose (P4).

**How a picture fits** what it is placed on is part of the picture's data, because a seat is rarely
its size: it **stretches** (a facade over its wall), **repeats** (rungs and steps keep their pitch), or
**keeps its corners** and stretches or repeats its edges (a frame round an opening of any size).  Owed.

**One record, one path.**  A kind is a record — its pictures and engine shapes, the operator and fit
of each, its anchor, its parameters (P6) and materials — and whatever its source, it composes through
`quads_compose` with its pictures in world-fixed frames (§ One frame a face), so the engine never
knows where a shape came from and a seam between two sources shows nothing.  One kind may use both: a
window shaped in the engine (its recess, its seat, its hinged casement) with a PNG for its frame's
section and one for its glazing bars.

**The measure.**  Every shape still written as code is owed to a PNG or to the engine: the sizes
`BAL_*`, `COPE_*`, `STAIR_*`, `LADDER_*`, `FRAME_WIDTH` and the kinds built from them (balustrade,
coping, stair, ladder, chimney, a feature's frame members), and a game's own coded kinds.  The list is
what this reads, and it only shrinks:

```sh
grep -n "^ *\(pub \)\?const [A-Z_0-9]* = -\?[0-9]*\.[0-9]" \
     hex_draw/src/details.loft hex_draw/src/balustrade.loft hex_edge/src/hex_edge.loft
```

It reads the files kinds live in; `COVER_WHOLE` and `COVER_NONE` are thresholds of an operator, not
sizes of a shape.  A kind's own file joins the list when it is written.

**A coded shape leaves only when its form is locked in** (owner): the libraries' coded kinds stay
until the form that replaces each is built, tested and fixed as data, so the list shrinks one form at
a time and nothing is taken away before its replacement draws the same thing.  `ARC_PIECES` is an
operator's resolution, not a shape: it is not on the list.

**At the scale of a hex** the same holds one level up: crawler's stencils (STENCILS.md, FORMS.md)
write cell data only and one routine derives geometry and pictures from it; a cell names a kind, and
below a hex the kind's pictures and engine shapes carry the shape.  Crawler's PROPS.md generators are
kinds in this sense once their shapes leave the code.

## Order of work

Each step keeps every house's shots byte-identical except where the census said a face was drawn
twice, and the census of every house at zero for what the step covers.

1. **The guard** — `quads_overlaps` and the census.  *Done.*
2. **P3 for the over-each-other kinds** — cut at the producers: a floor is a slab over the walls'
   inner outline (the caller gives `slab_quads` `sh_inner`), a gable's coping stops at its kneeler and
   its saddle.  *Done for every kind the census finds in the 21 houses of Orbury and the second house.*
3. **P2 on faces** — `quads_compose`: every face less what it shares with a face back to back with it,
   glass exempt, an untouched face copied as it was.  A drawing composes its static pieces once and
   each moving piece on its own.  *Done; the census reads 0 on every house.*  P1 (solids, and the
   separating-axis check for pieces crossing out of one plane) waits for its first case.
4. **P4** — the play: `LEAF_PLAY` between a leaf and its frame, the floor and a second leaf, and the
   walk meets a leaf over its play (`hex_walk::Leaf.lf_play`), so a pair of leaves stops a body as one
   line.  *Done*, and a leaf carries its top, so an arched leaf is drawn as a square one is.  A shape of
   any kind on a pose (a glazed leaf, the fence's gate) waits.
5. **P5** — opening profiles; the leaded transom windows are its first user.
6. **The vocabulary** — `Frame`, runs, prisms, faces and stations in `hex_edge`; `hex_draw`'s three
   polygon routines are `face_add`.  *Done; the chimney and the coped gable are written in it (same
   faces: the shots byte-identical).*  The stair, the ladder and the balustrade wait.
7. **The check** — `details_check`.  *Done, over every kind of the library; it found the coped
   gable's four faces of no area.*  The game's kinds wait for the game to call it.
8. **P6** — named parameters and materials per kind.  *Done: `Param`, `detail_set`,
   `detail_set_mat`; the coping's sizes are the first parameters.*  One walk list and the parts
   registered once wait.
9. **One frame a face** — `quad_picture`, `quads_lay`, `quad_copy`.  *Done; the game's three ways of
   laying a picture (the wall grid, a face's own edges, a leaf's frame) are one.*
10. **No fixed geometry** (§ Where a shape comes from) — extrude (`tile_add`) and repeat are built,
    and a PNG stands in the game with its own picture (`scene3d` `add_image`).  Sweep from a picture,
    revolve, the fit of a picture, and the kind as a record wait; the first proof is a window that
    uses both sources.

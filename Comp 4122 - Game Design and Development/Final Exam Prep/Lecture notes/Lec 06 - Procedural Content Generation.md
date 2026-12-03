# Lec 06 — Procedural Content Generation

> **Built from:** all 73 slides of "Lecture 6 - Procedural Content Generation" (text and pictures), plus "Lab W6 - PCG" (42 pages, the Minecraft-style voxel lab) and "Lab W4 - Terrain Lab" (29 pages, Unity's hand-painted terrain).
> **Exam weight:** very high. PCG was a 10 to 13 mark long question in each of the last two papers: one asked for pseudo-code that builds a voxel chunk with rock, dirt and grass, plus trees and a cube whose lighting looks wrong; the later one asked for pseudo-code that moves and colours a 126×126 grid mesh into sand, grass, rock and ice, plus natural tree placement. The road-mesh question (vertices, triangles, normals, UVs from a Bezier curve) also draws on slides 6 to 14 and 22 to 24 of this lecture.

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A game world can be huge. No artist can build every hill, tree and room by hand. So we write a program that builds the content for us. This is called **PCG (procedural content generation)**: making content (data) with an algorithm instead of by hand. An algorithm is a list of steps a computer follows.

Think of a baker who has one recipe and makes 1,000 loaves. Each loaf is a little different, but the recipe is the same. In PCG the recipe is your code, and the loaves are hills, trees, roads or dungeons.

The exam asks you to write **pseudo-code** and explain it. Pseudo-code is a plan written like code, but not for a real computer. It is for a human reader. You do not need exact spelling. You need clear steps and short comments.

```
PCG
 ├─ build SHAPES by code ── mesh (vertices, triangles, normals, UVs)
 │      ├─ road along a curve
 │      └─ voxel cubes ── chunks ── texture atlas
 ├─ make natural HEIGHTS ── noise (random → value noise → Perlin)
 │      └─ layers: frequency, amplitude, seed, octaves, persistence, lacunarity
 │             └─ used for: terrain, dirt and grass layers, trees
 ├─ smooth 3D shapes ── marching cubes (caves)
 └─ make STRUCTURE ── Wave Function Collapse, grammars, L-systems
        (and AIGC is NOT PCG)
```

### 2. What you need before you start

- Game and 3D words (mesh, vertex, triangle, normal, texture): read `0a - Basics From Zero.md`, sections 1 and 12.
- Coordinates (x, y, z) and vectors: sections 2 and 3.
- Cross product (used for the road's "sideways" direction): section 6.
- Lerp, which means mixing two values: section 9.
- How to read pseudo-code, loops and `if`: section 11.

### 3. The ideas, one at a time

**Idea 1: Pseudo-code is a recipe, and you can read it**

Most students fear code. Pseudo-code is easier. It has only a few parts, and you can read them in plain words.

- `for x = 0 to 15:` means "do the lines under me 16 times. First x is 0, then 1, then 2, up to 15." This is a **loop**.
- A loop inside a loop means "for each x, do all the z values". Three loops visit every cell of a 3D box.
- `if a: ... else if b: ... else: ...` means "check a first. If it is false, check b. If both are false, do the last line."
- `//` starts a **comment**. A comment is a note for the reader. The computer ignores it.
- `x = 5` means "store 5 in the box named x". It does not mean "x equals 5" as in maths.
- `AddVoxel(x, y, z, "rock")` is a **function call**: run the helper named AddVoxel. You may assume helpers exist if the question says so.

In the exam: "Write pseudo-code that does X, then explain it." You write clean lines with comments, plus four or five sentences of text.
Full detail: Part 9 and "How this gets examined" below.

**Idea 2: A mesh is four lists, and winding order**

A 3D surface in a game is a **mesh**. A mesh is built from tiny flat triangles. You store it as four lists. The official words are:

- **Vertex** (plural vertices): a corner point with a position. `vertices[i]` is the position of point number i.
- **Triangle list**: whole numbers, three per triangle. Each number says "use vertex number i". The numbers are called indices.
- **UV**: two numbers from 0 to 1 for each vertex. They say which spot of a picture (a texture) this vertex shows.
- **Normal**: an arrow of length 1 that points straight out of the surface. Lighting needs it.

The lists run in parallel. Item 5 of each list belongs to vertex 5. So one vertex has only one normal and one UV.

Tiny example, a square (a **quad**) made of two triangles:

```
vertices  = [ (0,0,0), (0,1,0), (1,1,0), (1,0,0) ]
uv        = [ (0,0),   (0,1),   (1,1),   (1,0)   ]
triangles = [ 0,1,2,   0,2,3 ]
```

Read `triangles` as: triangle 1 uses vertices 0, 1, 2. Triangle 2 uses vertices 0, 2, 3.

A triangle also has a front and a back. The computer decides by the order you list its three corners. The official word is **winding order**. In Unity (a game engine), clockwise (as the viewer sees it) is the front. Bottom-left, top-left, top-right goes round like a clock, so it is front-facing. A triangle listed the other way is not drawn from the front (back-face culling). If the exam says "counter-clockwise", swap the last two indices of each triangle.

In the exam: "Give the vertices and triangles of this shape, clockwise."
Full detail: Part 2 below (sections 2.1 and 2.2).

**Idea 3: A road is a strip of quads along a curve, with UV by distance**

A curve is only a line. A road needs width. So we put two vertices at each point of the curve, one on the left and one on the right. Neighbouring pairs form a quad.

To find "left" and "right" we need three directions:

- **Tangent**: the direction you travel along the curve. It is the arrow along the road.
- **Normal**: the up direction of the road surface. For a flat road it is (0, 1, 0).
- **Binormal**: the sideways direction. The official formula is `binormal = normal × tangent`. The sign × is the cross product. It gives an arrow at right angles to both inputs.

Then: `left = p − w·binormal` and `right = p + w·binormal`. Here p is a point on the centre line, and w is half the road width.

Tiny example from the note: normal = (0, 1, 0) and tangent = (0, 0, 1).

```
binormal = normal × tangent
         = (1·1 − 0·0,  0·0 − 0·1,  0·0 − 1·0)
         = (1, 0, 0)
```

With p₀ = (0, 0, 0) and w = 1: v0 = (−1, 0, 0) and v1 = (1, 0, 0).

Along a Bezier curve (a smooth curve given by control points), take many sample points (t = 0, a small step, up to 1). At each sample find the tangent, the binormal, then the left and right vertices. Join neighbours with two triangles each. Neighbouring quads share two vertices, so n samples give 2n vertices and 2(n − 1) triangles.

If every quad used v from 0 to 1, long quads would stretch the texture. So we use **UV by distance**: `v = cumulative distance × ratio`. "Cumulative distance" is the total length walked so far. Slide example: segments of length 1.1 and ratio 0.5 give v = 0, 0.55, 1.1, 1.65.

In the exam: "Give the four vertices of one road segment", "give the UVs along the road", or "how many vertices and triangles for n samples?" Full steps are in section 4 below.
Full detail: Part 2 below (sections 2.2 to 2.4).

**Idea 4: Voxels, and why a cube needs 24 vertices**

A **voxel** is one cell of a 3D grid. We draw it as a cube. This is how Minecraft (a block-building game) works.

A cube has 8 corners. But it needs **24 vertices** for flat lighting. Why? A vertex holds one normal. Each corner touches three faces, and each face needs its own normal. So each corner must be split into three vertices: 8 × 3 = 24.

If you build the cube with only 8 shared vertices, Unity averages the three face normals at each corner. The corner (1, 1, 1) gets (0.577, 0.577, 0.577). This points in no face's direction. Lighting is then blended across the face. The cube looks like a soft blob. This is the "strange lighting" picture in the exam.

The fix: do not share vertices between faces. Give each face its own 4 vertices (24 in total).

Tiny example from the note: `cube.ply` (a saved 3D model file; flat shading) has 24 vertices. `cube_smooth.ply` has 14. `cube_smooth_no_uv.ply` has 8. With smooth normals, only UVs force copies. Remove the UVs and 8 corners are enough.

In the exam: "The cube's lighting looks wrong. Why, and how do you fix it?"
Full detail: Part 3 below (sections 3.2 and 3.3).

**Idea 5: The lab's voxel code, line by line**

The lab stores one cube as fixed data: 8 corner positions `verts`, and for each of 6 faces, 6 corner numbers `tris` (two triangles). Then `AddVoxel` turns it into mesh lists. This is the key code:

```
void AddVoxel(Vector3 pos):
    for f = 0 .. 5:                               // each face
        for i = 0 .. 5:                           // each of its 6 triangle corners
            vertIdx = Voxel.tris[f, i]            // which of the 8 cube corners
            verts.Add(Voxel.verts[vertIdx] + pos) // a NEW vertex, moved to the voxel's place
            uvs.Add(Voxel.uvs[i])                 // UV for this corner of the face
            tris.Add(verts.Count - 1)             // the triangle list just counts 0,1,2,3,...
```

Read it in plain words. The function takes `pos`, the place for the cube. The loops visit 6 faces and 6 triangle corners of each. `vertIdx` looks up one of the 8 stored corners. `verts.Add(... + pos)` makes a new vertex moved by `pos`. `uvs.Add` adds its UV. `tris.Add(verts.Count - 1)` adds the number of the vertex just made (`Count - 1` is the last item).

Nothing is shared. One voxel adds 6 × 6 = **36 vertices**. That is why `RecalculateNormals()` (a Unity function that rebuilds every normal from the triangles) then gives correct flat normals.

In the exam: "Explain what AddVoxel does", or you use it as an assumed helper.
Full detail: Part 3 below (section 3.4).

**Idea 6: Texture atlas and UV arithmetic**

Loading many textures is slow. So we put many small pictures into one big picture. This is a **texture atlas**. In 2D games it is called a sprite sheet. The lab's atlas is 4×4 tiles. Tiles are numbered from the bottom-left, left to right, then upward. Rock is 4, dirt is 13, grass top is 11, grass side is 14.

To point a face at a tile:

```
atlasSize     = 4
textureOffset = ( textureIdx % atlasSize ,  textureIdx / atlasSize )
uv            = Voxel.uvs[i] / atlasSize  +  textureOffset / atlasSize
```

In plain words: `%` is the remainder after division. It gives the **column**. `/` here is whole-number division (drop the decimals). It gives the **row**. Then shrink the face's UV by 4 and shift it by the column and row, also divided by 4.

Tiny example from the note, grass side, index 14: column = 14 % 4 = 2. Row = 14 / 4 = 3. Corner (0,0) goes to (0/4 + 2/4, 0/4 + 3/4) = (0.50, 0.75). Corner (1,1) goes to (0.75, 1.00).

Block types are data: each block has a top, bottom and side tile number. Face 2 is the top, face 3 is the bottom, and the other four faces are the sides. A grass block uses top 11, bottom 13, side 14.

In the exam: "Give the UVs of this vertex from the atlas."
Full detail: Part 4 below (sections 4.1 and 4.2).

**Idea 7: Chunks: the world in boxes**

The world is split: **World → Chunks → Voxels**. A **chunk** is a box of voxels (10×10×10 in the lab) with one mesh. Chunks are created only near the player. Changing one block rebuilds one chunk only.

To find the player's chunk, divide the position by the chunk size, then use floor. Floor means round down. Tiny example from the note: player at (23.4, 7.2, −3.5) and chunkSize 10. Divide: (2.34, 0.72, −0.35). Floor: chunk (2, 0, −1). Note that −0.35 floors to −1, not 0. The chunk's world position is (20, 0, −10).

In the exam: "Which chunk is the player in?" or "why use chunks?"
Full detail: Part 4 below (section 4.3).

**Idea 8: Random is not smooth. Value noise and Perlin noise**

To make terrain we need a function: give it x and z, get back a height. If we use plain random numbers, every point is independent. The terrain is a field of spikes. This is **white noise** (like TV static).

We need **coherent noise**: it looks random, but nearby points give nearby values. Two kinds:

- **Value noise**: put a random *height* on each point of a coarse grid. Between the points, mix the four corner values with **bilinear interpolation**. That means a lerp along x twice, then a lerp along y once.
- **Perlin noise**: put a random *arrow* (a **gradient vector**) on each grid point. For each corner, take the arrow from the corner to your point, and do a dot product (multiply matching parts and add) with the corner's arrow. Then mix the four results. Hills form between grid points, which hides the grid.

The note's name for the answer to "which noise is used for terrain in class?" is **Perlin noise**.

Tiny example, bilinear: corner values 2, 6, 4, 10 with tx = 0.25 and ty = 0.5. R1 = 0.75·2 + 0.25·6 = 3.0. R2 = 0.75·4 + 0.25·10 = 5.5. P = 0.5·3.0 + 0.5·5.5 = 4.25.

On a whole-number grid point Perlin noise is 0, so always multiply the coordinate by a small frequency such as 0.05. The result lies between −1 and 1. To map it into 0..1, multiply by 0.5 and add 0.5.

Value noise still looks blocky. A curve called **smoothstep**, `3t² − 2t³`, softens the creases.

In the exam: "Name the noise" (answer Perlin noise, 1 mark), or "why not use random numbers?" The Perlin code on slide 34 is low priority.
Full detail: Part 5 and Part 6 below.

**Idea 9: Tuning noise: frequency, amplitude, seed**

Raw noise gives values 0 to 1 with bumps of one size. Three knobs change that:

```
value = amplitude · noise(frequency · coordinate + seed)
```

- **Frequency** multiplies the input. Higher means bumps closer together.
- **Amplitude** multiplies the output. Higher means taller terrain.
- **Seed** is added to the input. The same seed gives the same world. A new seed gives a new world.

Tiny example: lab values frequency 0.05 and amplitude 10. Hills are about 20 blocks wide (1 / 0.05 = 20), and heights go up to 10.

In the exam: "What do frequency and amplitude do?" One mark each.
Full detail: Part 7 below (section 7.1).

**Idea 10: Stacking layers: octaves, persistence, lacunarity**

Real mountains have big shapes with small bumps on them. So we add several layers of noise. Each layer is an **octave**. For each next layer:

- **Persistence** is what the amplitude is multiplied by (usually 0.5, so each layer is weaker).
- **Lacunarity** is what the frequency is multiplied by (usually 2, so each layer is finer).

Memory hook: "**P**ersistence is about **p**ower (height). **L**acunarity is about **l**ines getting closer."

This is the key code, line by line:

```
for (int i = 0; i < octaveCount; i++)
{
    value += _amplitude * Mathf.PerlinNoise(x * _frequency + seedLoc.x, y * _frequency + seedLoc.y);
    _amplitude *= persistence;      // next layer is weaker
    _frequency *= lacunarity;       // next layer is finer
}
```

Read it as: repeat once per octave. Add one noise sample, scaled by the current amplitude, to `value`. Then multiply the amplitude by persistence and the frequency by lacunarity. `+=` means "add to". `*=` means "multiply by".

Tiny example from the note: amplitude 10, persistence 0.5, lacunarity 2, 3 octaves, samples 0.6, 0.4, 0.8. Octave 1: 10 · 0.6 = 6.0. Octave 2: 5 · 0.4 = 2.0. Octave 3: 2.5 · 0.8 = 2.0. Total 10.0. The largest possible value is 10 + 5 + 2.5 = 17.5.

In the exam: "Explain octaves, persistence and lacunarity", or "list each octave's amplitude and frequency".
Full detail: Part 7 below (section 7.2).

**Idea 11: The exam code: rock, dirt and grass, and trees**

This is the most likely long question. The plan: for each column (x, z), get a rock height and a dirt thickness from two noise lookups. Then for each y, compare y with the heights.

```
for x = 0 to SIZE-1:
    for z = 0 to SIZE-1:
        rockTop = 8 * Noise(x * FREQ,       z * FREQ)
        dirt    = 4 * Noise(x * FREQ + 100, z * FREQ + 100)
        for y = 0 to SIZE-1:
            if      y <= rockTop:             AddVoxel(x, y, z, "rock")
            else if y <= rockTop + dirt:      AddVoxel(x, y, z, "dirt")
            else if y <= rockTop + dirt + 1:  AddVoxel(x, y, z, "grass")
```

Line by line: the two outer loops visit every column. `rockTop` comes from noise on x and z only, because height belongs to a column, not to a voxel. `dirt` uses a `+ 100` offset to read a different part of the noise, so it is not a copy of the rock. The inner loop visits each y. Up to `rockTop` is rock. Above that, up to `rockTop + dirt`, is dirt. The next one block (`+ 1`) is grass. Higher is air (empty space), so add nothing. Use world position, not local position, so neighbouring chunks join up.

Trees: use a third noise map (another offset) as a **density map**. Place a tree on a grass block if `density > Random(0.75, 1.0)`. The smooth noise makes forests and clearings. The random threshold makes the edges soft. Give each tree a random scale and rotation. Tiny example: density 0.85 gives a chance of (0.85 − 0.75) / (1 − 0.75) = 0.4, which is 40 %.

In the exam: 8 marks for the chunk, 2 marks for trees, 2 marks for "make the trees natural".
Full detail: Part 8 (section 8.2), Part 9, and Model answers 2, 3 and 4 below.

**Idea 12: Smooth terrain coloured by height**

The second exam style: a flat grid of 126×126 vertices. Loop over every vertex. Get a noise value n from 0 to 1. Move the vertex up by `n * MAX_H`. Then choose a colour by thresholds: n below 0.25 is sand, below 0.55 grass, below 0.80 rock, otherwise ice. Check from the note: MAX_H = 20 and n = 0.90 give height 18, ice.

Here shared vertices are wanted. Averaged normals make hills look smooth. This is the opposite of the cube.

In the exam: 8 marks. Write the loop, noise with a frequency, move, thresholds and a text explanation.
Full detail: Part 14 (the hand-made version) and Model answer 6 below.

**Idea 13: Marching cubes: smooth shapes and caves**

Voxels are blocky. A height map has one height per (x, z), so it can never have a cave. The fix is a **density** value at every grid corner. The sign of the density says inside the ground or outside. The **isovalue** (surface level) is the density that counts as the surface, usually 0. This gives a 3D density field.

**Marching cubes** visits every cube of the grid. It checks which of the 8 corners are inside. Each pattern maps, via a lookup table (a stored list you read by number), to a few triangles. If all 8 corners are on the same side, the cube makes no triangles.

To place a vertex on an edge, use **inverse LERP**: `t = (value − a) / (b − a)`. Here a and b are the densities at the two ends, and value is the surface level.

Tiny example from the note: densities −2 and 3, level 0. t = (0 − (−2)) / (3 − (−2)) = 2 / 5 = 0.4. The surface is 40 % along the edge.

The note's density code starts with `voxel.density = -voxel.position.y;` (flat ground at y = 0). Then it adds layers of 3D noise.

In the exam: "How would you make smooth terrain with caves?" Or an inverse LERP calculation.
Full detail: Part 10 below.

**Idea 14: Wave Function Collapse (WFC)**

WFC fills a grid with tiles so that neighbours always fit. Think of a sudoku: each cell has a list of possible values, and placing one value removes options from the others.

- **States** are the tiles you can use. **Cells** are the grid slots. **Potential states** are the tiles that can still go in a cell.
- Step 1: pick a cell and choose one of its states at random.
- Step 2: update the neighbours. Remove tiles that no longer fit. If a neighbour changed, check its neighbours too.
- Step 3: pick the cell with the fewest potential states next.
- Step 4: repeat until all cells are filled.

Tiny example from the note: four cells with F (forest), G (grass), B (beach), S (sea). Collapse cell 3 to S. Then cell 2 allows only {B, S}, and cell 4 allows only {B, S}. Pick cell 2 and choose B, and so on. The result is G B S S.

In the exam: usually a short question: "which cell next, and why?" (the one with the fewest options, because it is closest to a dead end).
Full detail: Part 11 below.

**Idea 15: Grammars and L-systems**

A **grammar** is a set of replacement rules. `:=` means "replace with" and `|` means "or". A symbol with a rule is replaced again and again until only final symbols remain. The note's dungeon grammar:

```
<Dungeon>  := Entrance <Rooms> <Boss> <Treasure>
<Rooms>    := <Room> | <Room> <Rooms>
<Room>     := Enemy | Shop | Trap | Ambush
<Treasure> := Rare | Gold | null
<Boss>     := Dragon | Giant | null
```

`<Rooms>` refers to itself, so the dungeon can be any length. The grammar fixes the order (entrance first, at least one room). Only the details are random. Tiny example: "Entrance Dragon Gold" is not valid, because there is no room. "Entrance Shop" is valid.

**Graph rewriting** is the same idea, but a node is replaced by a small graph, so the dungeon can branch.

An **L-system** is a grammar where every symbol is rewritten in each step. The final string is read as drawing commands. It makes plants. Rule `F := F[+F]F[−F]F` turns 1 F into 5 F's, then 25.

In the exam: "Generate a dungeon", or "name a technique for vegetation".
Full detail: Part 12 and Part 13 below.

**Idea 16: PCG is not AIGC**

**AIGC** means content made by a model that learned from data. **PCG** is an algorithm designed by a technical artist. The slide says: "AI-generated content is NOT PCG". PCG can run on a personal computer and can be interactive. AIGC is generally more expensive.

In the exam: multiple choice, as in Check yourself question 1 in the note.
Full detail: Part 13 below (section 13.2).

**Smaller topics you should recognise**

- Where PCG is used (Part 1): vegetation, texture and terrain, dungeon, city. Memory hook: VTDC. *Tiny Glade* builds walls around what the player drags.
- A curve is not enough for a roller coaster loop (Part 2.5): on a loop the tangent can point straight up, and up × tangent is zero.
- Script execution order (Part 4.3): `Awake` runs before `Start` (both are Unity set-up functions), so a chunk that needs the generator must wait for `Start`.
- Hydraulic erosion (Part 8): simulate water particles that carve terrain. Plain noise cannot make branching valleys.
- Lab closing questions (Part 9.4): random seed gives a new terrain; change `blocks[x, y, z]` and rebuild the chunk to edit.
- Modules (Part 11): hand-made building pieces that WFC places.
- Graph rewriting layout (Part 12.3): scatter rooms, pull them together like springs inside safe boundaries, then place room models.
- Slide 72 (Part 13.3): the six additive methods are Tiles, Grammars, Distribution, Parametric, Interpretive, Simulations.
- Populating a room (Part 12.4): random, rule-based, template. Memory hook: R-R-T.
- Unity's Terrain tool (Part 14): the hand-made version of the same thing: raise and lower a height map, paint textures, scatter trees.
- Simplex noise (extra, Part 6): a later improvement by the same inventor; accepted as a variant answer.

### 4. How to answer the exam questions, step by step

**Recipe A: voxel chunk with rock, dirt and grass (Model answer 2)**

1. State your assumed helpers (`Noise(x, z)`, `AddVoxel(x, y, z, type)`).
2. Write two loops over x and z.
3. Make two noise lookups: rock height and dirt thickness. Put a frequency on the input and an amplitude on the output. Give the second lookup an offset.
4. Add an inner loop over y.
5. Compare y with the heights: rock, then dirt, then one block of grass, else air (add nothing).
6. Comment every key line.
7. Under the code write four or five sentences: loops, Perlin noise is smooth, frequency and amplitude, the offset, the comparison, air is skipped.

Worked example from the note: rockTop = 3.4 and dirt thickness 2.2. y 0 to 3 is rock (y ≤ 3.4). y 4 and 5 is dirt (y ≤ 5.6). y 6 is grass (y ≤ 6.6). y 7 and 8 is air.

**Recipe B: smooth terrain coloured by height (Model answer 6)**

1. Assume a grid and helpers `PerlinNoise`, `moveVertex`, `colorVertex`.
2. Loop over `i` and `j` for all 126 × 126 vertices.
3. Sample `n = PerlinNoise(i * FREQ, j * FREQ)`.
4. Move the vertex up by `n * MAX_H`.
5. Use `if / else if` thresholds on n for the colour (sand, grass, rock, ice).
6. Explain noise, frequency and thresholds in text.

Worked example from the note: MAX_H = 20. n = 0.40 gives height 8, grass. n = 0.70 gives height 14, rock.

**Recipe C: wrong lighting on the cube (Model answer 5)**

Frame: "The cube has only 8 vertices shared by all faces. A vertex has one normal, so each corner's normal is the average of its faces, (0.577, 0.577, 0.577). It points out of no face, so the shading blends and edges look soft. Fix: give each face its own 4 vertices (24 in total) with that face's normal."

**Recipe D: natural trees (Model answers 3 and 4)**

Frame: "I use a low-frequency noise map as tree density and place a tree only where noise is above a random threshold. Smooth noise makes forests with clearings. I add rules (only on grass, minimum distance) and random model, scale and rotation."

**Recipe E: road mesh from a Bezier curve (Model answer 7)**

1. Pick the segment and find the two centre points B(t).
2. Tangent at each point: B′(t) scaled to length 1.
3. Binormal = normal × tangent, with normal (0, 1, 0).
4. Left = point − binormal. Right = point + binormal (half-width 1).
5. Triangles clockwise: (v0, v2, v1) and (v1, v2, v3). Counter-clockwise: (v0, v1, v2) and (v1, v3, v2).
6. Normals (0, 1, 0). UVs from the atlas tile.

Worked example from the note: t = 0.25 gives B = (0.625, 0, 2.25), tangent (0.6, 0, 0.8), binormal (0.8, 0, −0.6). So left = (−0.175, 0, 2.85) and right = (1.425, 0, 1.65).

**Recipe F: "name the noise" and "compare" questions (Model answer 1)**

Frame: "<Method> is used for <purpose>. It works by <two steps>. Compared with <other method>, it <difference>." Model answer: "Perlin noise is used for terrain. It puts a random gradient vector at each grid point and mixes the dot products. Compared with value noise, which mixes random heights, it looks more natural." For AIGC: "AIGC learns from data; PCG is an algorithm designed by a technical artist."

### 5. Quick check

1. How many vertices does a flat-shaded cube need?
Answer: 24. Each of its 8 corners touches 3 faces and needs 3 different normals.

2. What is the road's sideways direction called, and what is its formula?
Answer: The binormal. `binormal = normal × tangent`.

3. 4×4 atlas, lab numbering, tile index 9. What are its column and row?
Answer: Column = 9 % 4 = 1. Row = 9 / 4 = 2. The tile's lower-left corner is at (0.25, 0.50).

4. Which noise does the lecture use for terrain, and what is its main idea?
Answer: Perlin noise. It puts a random gradient vector (a direction) at each grid point.

5. What is the difference between persistence and lacunarity?
Answer: Persistence multiplies the amplitude each octave (usually 0.5, below 1). Lacunarity multiplies the frequency (usually 2, above 1).

6. Amplitude 4, persistence 0.5, 3 octaves. What are the three amplitudes and the largest total?
Answer: 4, 2, 1. The largest total is 4 + 2 + 1 = 7.

7. In the rock, dirt and grass code, why does the dirt lookup have an offset?
Answer: To read a different part of the noise. Without it the dirt thickness would copy the rock height.

8. Marching cubes: densities −2 and 3 at the ends of an edge, level 0. Where is the surface?
Answer: t = (0 − (−2)) / (3 − (−2)) = 0.4, so 40 % of the way along from the −2 end.

9. In WFC, which cell is chosen next?
Answer: The cell with the fewest potential states.

### 6. Where to go next

1. Read the `★` Parts of this note first: Part 2, Part 3, Part 4, Part 5, Part 6, Part 7, and above all Part 9 (`★★`).
2. Read Part 10 (marching cubes) and Part 11 (WFC) for the short-answer questions. Read Part 12 and Part 13 for grammars, L-systems and AIGC against PCG.
3. Read "How this gets examined" and copy the shape of Model answer 2 and Model answer 6. Then do the note's own "Practice pseudo-code questions" (caves, river, dungeon layout) without looking at the answers.
4. Do Group E (PCG) in `5 - Calculation Drills.md`.
5. Do the section "Lecture 6 — Procedural Content Generation" in `6 - MC Question Bank.md`.
6. Study the worked past-paper questions in `2 - Past Papers Worked Solutions.md`: the voxel chunk, the 126×126 terrain, the road mesh and the cube lighting.
7. Finish with "Common mistakes" and "Check yourself" in this note.

---

## The lecture in one minute

- **PCG** means creating content (data) with an algorithm instead of by hand. It gives infinite worlds and more detail than human labour can produce (slide 3).
- A **mesh** is built in code from four lists: vertex positions, triangles (indices), UVs and normals. A road is a strip of quads laid along a curve; the sideways direction is the **binormal = normal × tangent** (slides 6–14).
- A **voxel** is a 3D point that we draw as a cube. A cube has 8 corners but needs **24 vertices** for correct flat lighting, because each corner needs a different normal for each of its 3 faces (slides 16–20).
- A **texture atlas** packs many small images into one texture. Each face gets UVs that point at its tile (slides 22–24).
- The world is split as **World → Chunks → Voxels** so that only nearby parts are built and shown (slide 25).
- Plain random numbers do not look natural. Interpolating random values on a grid gives **value noise**; randomising a *gradient vector* at each grid point gives **Perlin noise**, the noise used in class for terrain (slides 28–34).
- Noise is tuned with **frequency, amplitude, seed**; several layers are stacked with **octave count, persistence, lacunarity** (slide 35).
- **Marching cubes** turns a 3D density field into a smooth mesh, which allows caves and overhangs (slides 39–49).
- **Wave Function Collapse** fills a grid with modules under neighbour constraints; **grammars** and **graph rewriting** generate dungeons; **L-systems** generate plants (slides 50–69).
- **AIGC is not PCG**: AIGC learns from data, PCG is an algorithm designed by a technical artist (slide 71).

| Question the exam asks | Tool from this lecture |
|---|---|
| Name the noise used for terrain | Perlin noise (Part 6) |
| Pseudo-code for a voxel chunk with rock, dirt, grass | Triple loop + two noise heights + `AddVoxel` (Part 9, model answer 2) |
| Pseudo-code for a smooth terrain coloured by height | Loop over grid vertices, layered noise → move vertex, thresholds → colour (model answer 6) |
| How to generate trees / make them look natural | A separate noise map as tree density + random threshold + random scale and rotation (Part 9) |
| Why does the generated cube's lighting look strange | Shared vertices get averaged normals; split to 24 vertices (Part 3) |
| Generate a road mesh from a curve | Binormal offsets, quad per segment, clockwise triangles, UV by distance (Part 2) |
| UVs from a texture atlas | `uv = uv/atlasSize + offset/atlasSize` (Part 4) |
| Smooth terrain with caves | 3D density noise + marching cubes (Part 10) |
| Generate a dungeon / a tile map | Grammar or graph rewriting; Wave Function Collapse (Parts 11–12) |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| PCG | "create content (data) algorithmically" (s3) | A program makes the level, mesh or texture instead of an artist. |
| Mesh | "formed by two triangles linking four vertices" (s8, a quad) | A surface stored as vertex positions plus a list of triangles. |
| Vertex | (s16) "How many 'vertices' does it have?" | One record: position + normal + UV. Two records at the same position are two vertices. |
| Triangle list | `triangles[0] = 0; ...` (s21) | Integers, three per triangle, each an index into the vertex list. |
| Winding order | not named on the slides | The order (clockwise or counter-clockwise) in which a triangle's three vertices are listed. It decides which side is the front. Unity: clockwise = front. |
| Normal | "How do we get the normals?" (s16) | Unit vector pointing straight out of the surface. Lighting uses it. |
| Tangent | (s10) | Unit vector pointing along the curve, the direction of travel. |
| Binormal | "the 'right' direction ... perpendicular to both the normal and the tangent" (s10) | Sideways direction across the road. |
| UV | "put in the correct UVs" (s9) | 2D coordinate (0 to 1) that says which point of the texture a vertex shows. |
| Texture atlas | "an image that contains multiple smaller images" (s22) | One big texture holding many tiles. In 2D: "image sprite". |
| Voxel | "essentially a 3D point" (s16) | One cell of a 3D grid, drawn as a cube. |
| Chunk | "World → Chunks → Voxels" (s25) | A box of voxels (10×10×10 in the lab) with one mesh. |
| White noise | "directly use random values" (s28) | Every sample independent. Looks like TV static. |
| Coherent noise | "We need coherent noise" (Lab W6 p28) | Random-looking but smooth: nearby inputs give nearby outputs. |
| LERP | "two levels of LERP" (s30) | Linear interpolation: (1 − t)·a + t·b. |
| Bilinear interpolation | "How can we interpolate in 2D?" (s29) | LERP along x twice, then LERP along y once. |
| Value noise | "rescale the noise map and do bilinear interpolation" (s31) | Random values on a coarse grid, interpolated in between. |
| Perlin noise | "a gradient noise that uses gradient vector" (s32) | Random directions on a grid; smooth and natural-looking. |
| Frequency | parameter (s35) | Multiplier on the input coordinate. Higher = bumps closer together. |
| Amplitude | parameter (s35) | Multiplier on the output. Higher = taller. |
| Seed | parameter (s35) | Offset added to the input. Same seed = same world. |
| Octave | "Octave Count" (s35) | One layer of noise in a stack of layers. |
| Persistence | parameter (s35) | What the amplitude is multiplied by for each next octave (0.5 in the lab). |
| Lacunarity | parameter (s35) | What the frequency is multiplied by for each next octave (usually 2). |
| Height map | not named; "generate terrain height" (s37) | A 2D grid of heights: one height per (x, z). |
| Hydraulic erosion | "simulate with water particles" (s37) | Simulated rain carves the terrain. |
| Marching cubes | "different shapes for each voxel" (s41) | Replace each cube by small triangles that follow the surface. |
| Density | "For each vertex, it has a density value" (s43) | A number per grid corner; its sign says inside or outside the ground. |
| Isovalue / surface level | "where the surface is" (s43), "a cutoff" (s44) | The density value that counts as the surface. |
| Inverse LERP | "t = (value − a)/(b − a)" (s45) | Given a value between a and b, find how far along it is. |
| Module | "Modules as Blocks" (s53) | A reusable building piece (tile, wall, roof). |
| Wave Function Collapse (WFC) | "a constraint-solving algorithm that is used for PCG" (s55) | Fill a grid cell by cell so that neighbours always fit. |
| Cell / state | (s56) | A grid slot / one tile that could go in it. |
| Grammar | "randomize the content based on the set of rules" (s62) | Replacement rules: a symbol is rewritten into other symbols. |
| Graph rewriting | "use graph for recursive replacement" (s64) | Same idea, but a node is replaced by a small graph. |
| L-system | "For vegetations, you may use L-systems" (s69) | A grammar whose output string is drawn as branches. |
| AIGC | "AI-generate content" (s70) | Content made by a model trained on data. Not PCG. |

---

## Part 1 — What PCG is and where it is used (slides 2–5)

> **In plain words.** PCG means a program makes game content, so artists do not have to build it by hand. It is like one recipe that bakes many different loaves. The exam cares because every long question in this lecture is about a PCG method.
>
> **Words in this part.** *PCG* = making content with an algorithm instead of by hand. *Algorithm* = a list of steps a computer follows. *Vegetation* = plants and trees in a game. *Procedural texture* = a picture made by code. *Dungeon* = a set of connected rooms with enemies.

**Slide 3, "What is PCG?"** The three bullets are the definition to remember:

1. "It is difficult to manually create everything."
2. "So, we use procedural content generation (PCG) to create content (data) algorithmically."
3. It "allow[s] us to have infinite world, or more detail (because there is only so much human labor)."

The pictures are a Minecraft landscape and No Man's Sky. Both games have worlds far too large for artists to build by hand.

**Slide 4, "Where are PCG".** "A lot of places! Vegetations, texture, dungeon, city…" The pictures show branching trees (L-systems), a black-and-white cell pattern (a procedural texture), a wireframe terrain (noise height map), a city model, a procedural texturing tool and a dungeon map of connected rooms.

**Slide 5.** PCG can also "make the content more interactive". The picture is *Tiny Glade*: the player drags a wall and the game generates the bricks, windows and roof around it on the fly.

Memory hook for where PCG is used: **"VTDC"** = **V**egetation, **T**exture/terrain, **D**ungeon, **C**ity.

---

## Part 2 — Generating a mesh by code: the road example (slides 6–14) ★

> **In plain words.** This part shows how to build a 3D surface with code. A road is a strip of small squares laid along a curve. The exam asks for the vertices, triangles, normals and UVs of one road piece.
>
> **Words in this part.** *Mesh* = a surface made of many small triangles. *Vertex* = a corner point with a position. *Triangle list* = whole numbers, three per triangle, naming vertices. *Normal* = an arrow of length 1 pointing out of the surface. *UV* = two numbers (0 to 1) that point at a spot in a picture. *Quad* = a square made of two triangles. *Winding order* = the order you list a triangle's corners; clockwise is front in Unity. *Tangent* = the direction you travel along a curve. *Binormal* = the sideways direction, normal × tangent. *×* = cross product, an arrow at right angles to two arrows. *Bezier curve* = a smooth curve defined by control points. *t* = how far along the curve, from 0 to 1. *Δt* (say 'delta t') = a small step in t. *ε* (say 'epsilon') = a very small number. *B′(t)* = the curve's direction at t. *Cumulative length* = the total length walked so far. *Back-face culling* = the computer does not draw a triangle seen from behind. *Handedness* = whether the axes follow the left-hand or right-hand rule.

**Problem.** We know how to model a curve (Bezier, earlier lecture). A curve is only a line. A road or roller-coaster track needs a surface, so we must build a mesh along the curve (slide 7).

### 2.1 A quad (slides 8–9, 21)

"It is formed by two triangles linking four vertices" (slide 8). Then "put in the correct UVs" (slide 9) so the road texture covers it once.

```
  UV (0,1)  v1 ●───────────● v2  UV (1,1)
               │         ╱ │
               │  T1   ╱   │        T1 = (v0, v1, v2)
               │     ╱     │        T2 = (v0, v2, v3)
               │   ╱   T2  │        both clockwise when you look at the front
               │ ╱         │
  UV (0,0)  v0 ●───────────● v3  UV (1,0)
```

Slide 21 is the Unity code for exactly this quad. Read it as four steps:

```
Mesh mesh = new Mesh();
vertices  = [ (0,0,0), (0,1,0), (1,1,0), (1,0,0) ]      // v0 v1 v2 v3  (positions)
uv        = [ (0,0),   (0,1),   (1,1),   (1,0)   ]      // one UV per vertex, same order
triangles = [ 0,1,2,   0,2,3 ]                           // 6 integers = 2 triangles
mesh.vertices = vertices;  mesh.uv = uv;  mesh.triangles = triangles;
meshFilter.mesh = mesh;                                  // hand the mesh to the renderer
```

The slide then asks "how does unity store the vertex data?" Answer: as **parallel arrays**. `vertices[i]`, `uv[i]` and `normals[i]` together describe vertex `i`. The `triangles` array only holds indices. So one vertex can have only one normal and one UV. This fact is the key to Part 3.

Winding order: Unity treats a triangle as front-facing when its vertices appear **clockwise** to the viewer. Check T1: bottom-left → top-left → top-right is clockwise. If you list them the other way, the triangle faces away and is not drawn (back-face culling).

### 2.2 A road piece from a line (slide 10) ★

> **How to read this.** Goal: find the four corners of one road piece. First, find the tangent: take p₁ − p₀ and scale it to length 1. Second, take the normal, which is up (0, 1, 0) for a flat road. Third, compute binormal = normal × tangent; the × is the cross product and gives the sideways arrow. Fourth, with half-width w, left = p − w·binormal and right = p + w·binormal, at both ends. Fifth, list triangles clockwise: (v0, v2, v1) and (v1, v2, v3). Each of p₀, p₁ is a centre point, and w is half the road width.

Take a short straight piece of the centre line from point p₀ to point p₁. We need two vertices at each end, one on each side of the line.

Slide wording: "We first get the four vertices with the 'right' direction. This 'right' direction is called binormal, which is perpendicular to both the normal and the tangent."

```
binormal = normal × tangent          (slide 10)
```

- **tangent** = direction along the line = normalise(p₁ − p₀).
- **normal** = the up direction of the road surface. The slide asks "How do we get the normal?" For a flat road it is world up (0, 1, 0).
- **binormal** = the sideways ("right") direction.

The slide's greyed question "What handedness are we using?" matters because the cross product's direction depends on it. In Unity's left-handed system, up × forward = right:

```
normal  = (0, 1, 0)      tangent = (0, 0, 1)
binormal = normal × tangent
         = (1·1 − 0·0,  0·0 − 0·1,  0·0 − 1·0)
         = (1, 0, 0)          → +x, which is "right". Good.
```

The four vertices, with half-width w:

```
left₀  = p₀ − w·binormal        right₀ = p₀ + w·binormal
left₁  = p₁ − w·binormal        right₁ = p₁ + w·binormal
```

Top view (looking down on the road, forward is up the page):

```
          left₁  v2 ●──────p₁─────● v3  right₁
                    │ ╲    ↑      │
                    │   ╲  │  T2  │
                    │     ╲│      │          ↑ tangent (forward)
                    │      │╲     │          → binormal (right)
                    │  T1  │  ╲   │          ⊙ normal (up, out of the page)
                    │      │    ╲ │
          left₀  v0 ●──────p₀─────● v1  right₀
                    ←── w ──┼── w ──→

          T1 = (v0, v2, v1)        T2 = (v1, v2, v3)
```

The slide draws the other diagonal (v0 to v3). Either split is fine as long as both triangles are wound the same way.

**Worked example.** p₀ = (0, 0, 0), p₁ = (0, 0, 2), half-width w = 1.

```
tangent  = (0, 0, 1)      binormal = (1, 0, 0)
v0 = p₀ − b = (−1, 0, 0)        v1 = p₀ + b = (1, 0, 0)
v2 = p₁ − b = (−1, 0, 2)        v3 = p₁ + b = (1, 0, 2)

triangles (clockwise seen from above): (v0, v2, v1) and (v1, v2, v3)
check T1: (v2 − v0) × (v1 − v0) = (0,0,2) × (2,0,0) = (0, 4, 0)  → points up. Correct side.
normals: all four = (0, 1, 0)
UVs: v0 (0,0)   v1 (1,0)   v2 (0,1)   v3 (1,1)
```

If the exam states counter-clockwise winding, swap the last two indices of each triangle: (v0, v1, v2) and (v1, v3, v2).

### 2.3 Road pieces along a Bezier curve (slides 11–12)

> **How to read this.** Goal: build a road along a Bezier curve. B(t) is the point on the curve at t, and t runs from 0 to 1. First, take points at t = 0, Δt, 2Δt and so on. Second, at each point find the tangent: B′(t) scaled to length 1, or (B(t + ε) − B(t)) / ε for tiny ε. Third, binormal = up × tangent. Fourth, left = B − w·binormal and right = B + w·binormal. Fifth, join each pair of neighbours with two triangles. In the pseudo-code, `verts.add` adds a vertex, `2i` and `2i+1` are the left and right indices of sample i, and `dist` is the total length so far.

"We generate quad, segment by segment" (slide 12). The picture shows a curved strip of small quads following the blue Bezier curve.

Steps:

1. Sample the curve at t = 0, Δt, 2Δt, …, 1 to get points B(t).
2. At each sample get the tangent. Exactly: B′(t), normalised. Numerically: (B(t + ε) − B(t)) / ε, normalised, with a small ε such as 0.001.
3. binormal = normal × tangent at each sample.
4. Left and right vertices: B(t) ∓ w·binormal.
5. For each pair of neighbouring samples, connect their four vertices with two triangles.

Neighbouring quads **share** their two edge vertices, so a strip with n samples has 2n vertices and 2(n − 1) triangles.

```
function BuildRoad(curve, samples n, halfWidth w):
    for i = 0 .. n-1:
        t = i / (n-1)
        p = curve.Point(t)
        T = normalize(curve.Point(t + 0.001) - p)        // numerical tangent
        B = cross(UP, T)                                 // binormal = normal x tangent
        verts.add(p - w*B)                               // index 2i   (left)
        verts.add(p + w*B)                               // index 2i+1 (right)
        normals.add(UP); normals.add(UP)
        if i > 0: dist += length(p - prevP)              // cumulative length
        uvs.add((0, dist * ratio)); uvs.add((1, dist * ratio))
        prevP = p
    for i = 0 .. n-2:                                    // one quad per segment
        a = 2i; b = 2i+1; c = 2i+2; d = 2i+3             // a,b = this sample; c,d = next sample
        tris.add(a, c, b)                                // clockwise from above
        tris.add(b, c, d)
```

**Worked example** (cubic Bezier in the ground plane). P₀ = (0,0,0), P₁ = (0,0,4), P₂ = (4,0,4), P₃ = (4,0,0), half-width 1. Segment from t = 0.25 to t = 0.5.

```
B(t)  = (1−t)³P₀ + 3(1−t)²t P₁ + 3(1−t)t² P₂ + t³ P₃
B′(t) = 3(1−t)²(P₁−P₀) + 6(1−t)t(P₂−P₁) + 3t²(P₃−P₂)

t = 0.25:  B = (0.625, 0, 2.25)    B′ = (4.5, 0, 6)  → tangent (0.6, 0, 0.8)
           binormal = up × tangent = (0.8, 0, −0.6)
           left  = B − b = (−0.175, 0, 2.85)     right = B + b = (1.425, 0, 1.65)

t = 0.5:   B = (2, 0, 3)           B′ = (6, 0, 0)    → tangent (1, 0, 0)
           binormal = (0, 0, −1)
           left  = (2, 0, 4)                      right = (2, 0, 2)

numerical tangent at t = 0.5, ε = 0.001:
           (B(0.501) − B(0.5)) / 0.001 = (6.0000, 0, −0.0120) → normalised (1.0000, 0, −0.0020) ≈ (1, 0, 0)

segment vertices: v0 = (−0.175, 0, 2.85)  v1 = (1.425, 0, 1.65)  v2 = (2, 0, 4)  v3 = (2, 0, 2)
triangles (clockwise from above): (v0, v2, v1), (v1, v2, v3)     both normals come out as +y
segment length ≈ |B(0.5) − B(0.25)| = |(1.375, 0, 0.75)| = 1.5662
```

Useful identity: once you have tangent t and binormal b, the surface normal is n = t × b. (Check: (0.6, 0, 0.8) × (0.8, 0, −0.6) = (0, 1, 0).)

### 2.4 UV by distance (slide 13) ★

> **How to read this.** Goal: stop the road texture from stretching. v is the vertical UV value. First, measure the length of each segment. Second, add them up to get the cumulative distance. Third, multiply by a ratio: v = cumulative distance × ratio. Fourth, set u = 0 on the left edge and u = 1 on the right edge. Example: segments of 1.1 and ratio 0.5 give v = 0, 0.55, 1.1, 1.65.

Problem: if every quad used v from 0 to 1, long quads would stretch the texture and short quads would squash it.

Slide wording: "we can approximate the length of a Bezier curve. This means that we have the cumulative length for each segment. We can set a ratio between the y-component of UV and distance."

```
v = cumulative distance along the curve × ratio          u = 0 on the left edge, 1 on the right edge
```

The slide's numbers are (0, 0), (0, 0.55), (0, 1.1), (0, 1.65) on the left edge. Example that gives them: each segment is 1.1 units long and we want one copy of the texture every 2 units, so ratio = 0.5 and v = 0, 0.55, 1.1, 1.65. Values above 1 work because the texture repeats (wrap mode "repeat"; extra, beyond the slides).

```
      (0,1.65)●────●(1,1.65)
              │    │
      (0,1.1) ●────●(1,1.1)        v grows with distance travelled,
              │    │               so dashes on the road stay the same length
      (0,0.55)●────●(1,0.55)
              │    │
      (0,0)   ●────●(1,0)
```

If the road tile sits inside a **texture atlas** (Part 4), repeating does not work, because v > 1 would run into the next tile. Then map every quad onto the tile's own rectangle: uv_atlas = tileOrigin + uv_local × tileSize, with uv_local between 0 and 1.

### 2.5 "What about this?" (slide 14)

The picture is a roller coaster with loops. The point: on a loop the track turns upside down, so the normal cannot be the fixed world up. When the tangent itself points straight up, up × tangent is zero and the binormal is lost. (Extra, beyond the slides: carry the normal along the curve. Start with an up vector, then at each sample compute b = n_previous × t and n = t × b, so the frame rolls with the track.)

**Where games use this.** Cities: Skylines roads, Planet Coaster tracks, racing-game track editors, rivers, rails, pipes, fences.

---

## Part 3 — Voxels, cube data and normals (slides 15–21) ★

> **In plain words.** A voxel is one cell of a 3D grid, drawn as a cube. A cube has 8 corners but needs 24 vertices for flat lighting. If you share corners, the lighting looks soft and wrong, and the exam asks you to explain and fix this.
>
> **Words in this part.** *Voxel* = one cell of a 3D grid, drawn as a cube. *Vertex* = one full record: position, normal and UV. *Normal* = an arrow pointing straight out of a surface. *Flat shading* = each face has one even tone and edges look sharp. *Smooth shading* = tones blend across faces and edges look soft. *OBJ and PLY* = two file types that store 3D models. *v, vt, vn* = lines in an OBJ file for positions, UVs and normals. *RecalculateNormals()* = Unity function that averages normals of triangles at each vertex. *Interpolate* = blend smoothly between known values. *√3* (say 'square root of 3') = about 1.7321. *Static data* = fixed values stored once. *Clockwise* = turning like the hands of a clock.

### 3.1 What a voxel is (slide 16)

"This is a voxel, essentially a 3D point. We need to make a mesh for it." The voxel itself is only a grid position. To see it we draw a cube there. The slide then asks two questions that the next four slides answer:

- "How many 'vertices' does it have?"
- "How do we get the normals?"

### 3.2 The cube data files (slides 17–20) ★

Slide 17 shows a normal cube in Blender with crisp, flat faces. Slide 19 shows the "smoothed" cube: same shape, but the shading is a soft gradient that bleeds across the edges, so it looks like a blurry blob. **This is the "strange lighting" picture the exam uses.**

Slides 18 and 20 show the exported files. The counts are what matter:

| File | Counts in the file | What it tells you |
|---|---|---|
| `cube.obj` (flat) | 8 `v`, 14 `vt`, 6 `vn` | OBJ stores positions, UVs and normals as three separate lists. 8 corners, 6 face normals. |
| `cube.ply` (flat) | `element vertex 24` | PLY stores one full record per vertex (x y z nx ny nz s t). Each corner belongs to 3 faces with 3 different normals, so 8 × 3 = 24. |
| `cube_smooth.obj` | 8 `v`, 14 `vt`, 8 `vn` | Now one normal per corner. Each is (±0.5773, ±0.5773, ±0.5773). |
| `cube_smooth.ply` | `element vertex 14` | Normals are shared, but UVs still differ where the texture is cut, so some corners are still duplicated. |
| `cube_smooth_no_uv.ply` | `element vertex 8` | No UVs and one normal per corner: nothing forces a split. |

So the answer to "How many vertices does a cube have?" is: **8 corners, but 24 vertices** when each face must have its own flat normal. A vertex is the whole record (position + normal + UV). Two records that differ in any attribute are two vertices, even at the same position.

Answer to slide 20's question ("What is the difference between cube_smooth.ply and cube_smooth_no_uv.ply?"): 14 vertices against 8. With smooth normals the only reason left to duplicate a corner is that it needs different UVs on different faces. Remove the UVs and the 8 corners are enough.

Where 0.5773 comes from: the smooth normal at corner (1, 1, 1) is the average of its three face normals.

```
(1,0,0) + (0,1,0) + (0,0,1) = (1,1,1)     length = √3 = 1.7321
normalised = (0.5774, 0.5774, 0.5774)     (the slide prints 0.577349)
```

### 3.3 Why shared vertices make the lighting look strange ★

Lighting is computed from the normal. Across a triangle the normal (or the lit colour) is interpolated between its three vertices.

```
   FLAT cube (24 vertices)                 SMOOTH cube (8 vertices)
   each face has its own normals           one averaged normal per corner

        ↑   ↑                                  ↖       ↗
     ●──────────●                            ●──────────●
     │   top    │→                           │          │
     │          │→  side                     │          │
     ●──────────●                            ●──────────●
                                              ↙       ↘
   normals jump at the edge:               normals turn gradually across the face:
   crisp edge, each face one flat tone     the face is shaded like a curved surface,
                                           edges vanish, cube looks like a blob
```

How it happens in a generator: you build the cube with only 8 vertices, reuse them in all 12 triangles, and call `RecalculateNormals()`. Unity computes each vertex normal by averaging the normals of all triangles that use that vertex index. A corner used by three faces gets the diagonal normal (0.577, 0.577, 0.577), which is wrong for all three faces.

**Fix.** Do not share vertices between faces that should meet at a hard edge. Give each face its own 4 vertices (24 in total; or 6 per face = 36 as the lab does). Then every vertex belongs to one face only, and its normal is that face's normal.

The opposite also holds: for a **smooth** surface such as a hill, sharing vertices is what you want, because averaged normals hide the triangles.

### 3.4 The lab's voxel data (Lab W6 p6–8) ★

> **How to read this.** Goal: understand `AddVoxel`. `verts` holds the 8 corner positions of a unit cube. `tris[f]` holds, for face f, 6 corner numbers (two triangles). First, loop over the 6 faces. Second, loop over the 6 corners of that face. Third, look up the corner's position and add `pos`, which moves the cube to its place. Fourth, add the matching UV. Fifth, add the new vertex's number to the triangle list. Every corner becomes a new vertex, so one voxel adds 6 × 6 = 36 vertices.

The lab stores the cube once, as static data:

```
        7 ───────── 6
       ╱│          ╱│              y (up)
      ╱ │         ╱ │              │   z (forward)
     3 ───────── 2  │              │  ╱
     │  4 ───────│─ 5              │ ╱
     │ ╱         │ ╱               └────── x (right)
     │╱          │╱
     0 ───────── 1                 0 = (0,0,0) left-bottom-back
                                   6 = (1,1,1) right-top-forward
```

```
verts[8] = (0,0,0) (1,0,0) (1,1,0) (0,1,0) (0,0,1) (1,0,1) (1,1,1) (0,1,1)

tris[6][6] =                      // 6 faces, 6 corner indices each (2 triangles)
   {0, 3, 1,  1, 3, 2}   // back   (z = 0)
   {5, 6, 4,  4, 6, 7}   // front  (z = 1)
   {3, 7, 2,  2, 7, 6}   // top    (y = 1)   ← face index 2
   {1, 5, 0,  0, 5, 4}   // bottom (y = 0)   ← face index 3
   {4, 7, 0,  0, 7, 3}   // left   (x = 0)
   {1, 2, 5,  5, 2, 6}   // right  (x = 1)

uvs[6] = (0,0) (0,1) (1,0)  (1,0) (0,1) (1,1)    // same pattern for every face
```

Every face lists its corners as: bottom-left, top-left, bottom-right, then bottom-right, top-left, top-right. That is clockwise when you look at the face from outside, so all six faces point outward (checked: each face's cross product gives the outward axis).

`AddVoxel` turns this data into mesh lists:

```
void AddVoxel(Vector3 pos):
    for f = 0 .. 5:                               // each face
        for i = 0 .. 5:                           // each of its 6 triangle corners
            vertIdx = Voxel.tris[f, i]            // which of the 8 cube corners
            verts.Add(Voxel.verts[vertIdx] + pos) // a NEW vertex, moved to the voxel's place
            uvs.Add(Voxel.uvs[i])                 // UV for this corner of the face
            tris.Add(verts.Count - 1)             // the triangle list just counts 0,1,2,3,...
```

Things to notice:

- One voxel adds 6 × 6 = **36 vertices**. Nothing is shared, not even inside a face. That is why `RecalculateNormals()` gives correct flat normals here.
- `+ pos` places the cube. The cube's origin is its left-bottom-back corner, so a voxel at pos (2, 0, 5) covers x 2..3, y 0..1, z 5..6.
- The lines the lab leaves for you (p7): `m.vertices = verts.ToArray();`, `m.triangles = tris.ToArray();`, `mFilter.mesh = m;`. Then `m.RecalculateNormals()` computes the normals.

Hand trace of the back face (f = 0) at pos (0,0,0):

```
i   vertIdx   position    uv       tris
0   0         (0,0,0)     (0,0)    0
1   3         (0,1,0)     (0,1)    1
2   1         (1,0,0)     (1,0)    2
3   1         (1,0,0)     (1,0)    3
4   3         (0,1,0)     (0,1)    4
5   2         (1,1,0)     (1,1)    5
```

On this face the UV equals the (x, y) of the corner, so the texture sits upright.

**Where games use this.** Minecraft, Terraria-style 3D block games, any destructible block world.

---

## Part 4 — Texture atlas, UV mapping and chunks (slides 22–25) ★

> **In plain words.** A texture atlas puts many small pictures in one big picture, so a chunk can use one texture. You find a tile with a little arithmetic on UVs. The world is also split into chunks so only nearby parts are built.
>
> **Words in this part.** *Texture atlas* = one big picture holding many small tiles. *Sprite sheet* = the 2D name for a texture atlas. *UV mapping* = giving each vertex a spot in the picture. *Chunk* = a box of voxels with one mesh. *%* = the remainder after division; gives the column. */ (whole-number division)* = divide and drop the decimals; gives the row. *Floor* = round down to the whole number below. *Awake and Start* = Unity functions that run when an object begins. *Instantiate* = create a copy of a prefab in the game. *Prefab* = a saved template object. *Inspector* = the Unity panel where you set values. *Dictionary* = a list that finds items by a key. *Null* = nothing is stored yet.

### 4.1 Texture atlas (slides 22–23)

**Problem.** A block world has many block types, each with its own picture. Slide wording:

- "Loading a texture is an expensive operation (texture lookup)."
- "We do not want to load multiple texture, so we use a texture atlas."
- "A texture atlas is an image that contains multiple smaller images."
- "In 2D, it can be called image sprite."

With an atlas the whole chunk uses one material and one texture, so it can be drawn as one mesh. The pictures show building-part atlases, a material atlas, a sprite sheet of game characters, and the 4×4 Minecraft block atlas used in the lab.

### 4.2 UV for a tile in the atlas (slide 24, Lab W6 p22–25) ★

> **How to read this.** Goal: turn a face corner's UV (0 to 1) into a UV inside the atlas tile. `textureIdx` is the tile number and `atlasSize` is 4. First, column = textureIdx % atlasSize (the remainder). Second, row = textureIdx / atlasSize (drop the decimals). Third, divide the face UV by atlasSize to shrink it to one tile. Fourth, add column/atlasSize to u and row/atlasSize to v. Example: index 14 gives column 2, row 3, and corner (0,0) goes to (0.50, 0.75).

"We need to calculate a UV for a vertex for UV mapping to the texture." The lab's atlas is 4×4 tiles. Tiles are numbered from the **bottom-left**, left to right, then upward (Lab p25):

```
 v=1.00 ┌─────┬─────┬─────┬─────┐
        │ 12  │ 13  │ 14  │ 15  │      13 = dirt        14 = grass side
 v=0.75 ├─────┼─────┼─────┼─────┤
        │  8  │  9  │ 10  │ 11  │      11 = grass top
 v=0.50 ├─────┼─────┼─────┼─────┤
        │  4  │  5  │  6  │  7  │       4 = rock
 v=0.25 ├─────┼─────┼─────┼─────┤
        │  0  │  1  │  2  │  3  │
 v=0.00 └─────┴─────┴─────┴─────┘
       u=0   0.25  0.5   0.75   1
```

Formula from the lab's `AddVoxel` (p23):

```
atlasSize     = 4
textureOffset = ( textureIdx % atlasSize ,  textureIdx / atlasSize )     // (column, row); integer division
uv            = Voxel.uvs[i] / atlasSize  +  textureOffset / atlasSize
```

In words: shrink the face's 0..1 UV to the size of one tile (÷ 4), then shift it to the tile's column and row.

**Worked example: grass side, index 14.**

```
column = 14 % 4 = 2        row = 14 / 4 = 3
face corner uv (0,0) → (0/4 + 2/4, 0/4 + 3/4) = (0.50, 0.75)
face corner uv (1,0) → (0.75, 0.75)
face corner uv (0,1) → (0.50, 1.00)
face corner uv (1,1) → (0.75, 1.00)
```

These are exactly the four corners printed on slide 24 for the grass-side tile. Grass top, index 11: column 3, row 2, so u runs 0.75 to 1.0 and v runs 0.5 to 0.75, again matching the slide.

Slide 24 also marks the same cube corner twice, with UV (0.75, 1.0) for the side face and a different UV for the top face. One corner, two UVs: one more reason a cube corner must be several vertices.

**Block types are data (Lab p22, "Data-driven generation").** Each block type stores three tile indices, and the face index picks one:

```
class Block { int topTextureIdx; int bottomTextureIdx; int sideTextureIdx; }

if (f == 2)      textureIdx = block.topTextureIdx;      // face 2 = top
else if (f == 3) textureIdx = block.bottomTextureIdx;   // face 3 = bottom
else             textureIdx = block.sideTextureIdx;     // the 4 sides
```

Values set in the Inspector (Lab p37): block 0 rock = 4 / 4 / 4, block 1 dirt = 13 / 13 / 13, block 2 grass = top 11, bottom 13, side 14. A grass block is green on top, dirt underneath and "dirt with a green rim" on the sides.

### 4.3 Chunks (slide 25, Lab W6 p9–19) ★

> **How to read this.** Goal: find which chunk the player is in. `playerPos` is the player's position and `chunkSize` is the size of a chunk. First, divide the position by chunkSize. Second, floor the result, which means round down; −0.35 becomes −1. Third, the chunk's world position is the chunk number × chunkSize. Fourth, if the chunk is the same as last time, do nothing. Otherwise hide all chunks, then show or create the 5 × 5 × 5 chunks around the player.

Slide wording: "To better organize and improve efficiency, we need to use chunks. World → Chunks → Voxels."

```
 WORLD                              one CHUNK                      one VOXEL
 ┌────┬────┬────┬────┐              ┌─┬─┬─┬─┬─┐                    ┌───┐
 │    │    │    │    │              ├─┼─┼─┼─┼─┤                    │   │  = 1 cube
 ├────┼────┼────┼────┤   each       ├─┼─┼─┼─┼─┤   each cell        └───┘    (6 faces)
 │    │ ☺  │    │    │   box is     ├─┼─┼─┼─┼─┤   is a voxel
 ├────┼────┼────┼────┤   a chunk    ├─┼─┼─┼─┼─┤
 │    │    │    │    │              └─┴─┴─┴─┴─┘
 └────┴────┴────┴────┘              chunkSize × chunkSize × chunkSize
 only chunks near the player ☺ exist
```

Why chunks help (the first is the slide's reason, the rest spell out "efficiency"):

- **Organisation.** The world is a dictionary from chunk coordinate to chunk. Each chunk owns its block array and one mesh.
- **Infinite world.** "we want to generate an infinitely large world, not just one chunks" (Lab p16). Chunks are created only when the player comes near.
- **Fewer objects.** One mesh per chunk instead of one GameObject per cube.
- **Cheap edits.** Changing one block rebuilds one chunk's mesh, not the whole world.

The lab's chunk loop (p13) fills a 10×10×10 chunk. The missing line is `AddVoxel(new Vector3(x, y, z));`:

```
for x = 0 .. chunkSize-1
  for y = 0 .. chunkSize-1
    for z = 0 .. chunkSize-1
        AddVoxel(new Vector3(x, y, z))
```

That is 1,000 voxels × 36 = 36,000 vertices for a full chunk, most of them hidden inside. (Extra, beyond the slides: a real game only adds a face when the neighbouring block is air.)

**Loading chunks around the player (Lab p17).**

```
void UpdateChunk():
    playerChunkPos = floor(playerPos / chunkSize)            // which chunk the player stands in
    if playerChunkPos == lastPlayerChunkPos: return          // still in the same chunk: nothing to do
    for each chunk c in chunks: c.SetActive(false)           // hide everything
    for x, y, z = -2 .. 2:                                   // 5 x 5 x 5 = 125 chunks around the player
        chunkPos = playerChunkPos + (x, y, z)
        if chunks.ContainsKey(chunkPos): chunks[chunkPos].SetActive(true)      // reuse
        else:
            c = Instantiate(pfb_chunk)                                         // create
            c.position = chunkPos * chunkSize
    lastPlayerChunkPos = playerChunkPos
```

Worked example: player at (23.4, 7.2, −3.5), chunkSize 10. Divide: (2.34, 0.72, −0.35). Floor: chunk (2, 0, −1). That chunk's world position is (20, 0, −10). Note the floor: −0.35 goes to −1, not 0.

Watch out: the code printed on the lab slide never stores the new chunk in the dictionary. For the reuse branch to work it needs `chunks[chunkPos] = c;` after `Instantiate`.

**Script execution order (Lab p14, p24).** The lab asks "Both components start at Awake(). Problem! Why?" `Chunk.Awake()` reads `TerrainGenerator.instance`, which is only set inside `TerrainGenerator.Awake()`. If the chunk's `Awake` runs first, `instance` is still null and the game crashes. Two fixes appear in the lab:

1. Project Settings → Script Execution Order: TerrainGenerator (50) before Chunk (100).
2. Move the chunk's work into `Start()` (p24, "why do we separately need a start function?"). All `Awake` calls finish before any `Start`. Also, `Awake` runs inside `Instantiate`, before the generator has set the chunk's position. `Start` runs later, so `transform.position` is correct when the noise is sampled.

**Where games use this.** Minecraft (16×16 column chunks), No Man's Sky, any streaming open world.

---

## Part 5 — From random numbers to value noise (slides 26–31) ★

> **In plain words.** Random numbers make spiky, ugly terrain. We need smooth randomness, so we put random values on a coarse grid and blend between them. This gives value noise. The exam cares because you must say why plain random is not good.
>
> **Words in this part.** *White noise* = random values where each one is independent, like TV static. *Coherent noise* = random-looking but smooth; nearby inputs give nearby outputs. *Seed* = a start number; the same seed gives the same results. *Pseudo-random* = made by a fixed formula, but looks random. *Hash* = a formula that turns numbers into a repeatable random-looking number. *LERP* = linear interpolation, (1 − t)·a + t·b. *Bilinear interpolation* = a LERP along x twice, then along y once. *Value noise* = random values on a grid, blended in between. *Smoothstep* = the curve 3t² − 2t³ that eases in and out. *tx, ty* = how far across a cell in x and y, from 0 to 1. *Q11, Q21, Q12, Q22* = the four corners of a grid cell. *floor* = round down. *f(Q)* = the value stored at corner Q.

### 5.1 The goal (slide 27)

"To procedurally generate a terrain, we need to have some sort of function that can produce a natural looking landscape." We want a function height = f(x, z).

### 5.2 Why plain random fails (slide 28)

"Can we directly use random values? It will not look natural. We need to at least do linear interpolation and rescale the map." The picture is grey static (white noise): every pixel is independent of its neighbour. As a terrain it would be a field of random spikes.

```
white noise (each sample independent)        what terrain needs (neighbours are similar)

  █       █                                            ▄▄▄▄
  █   █   █     █                                  ▄▄██████▄▄              ▄▄
  █ █ █   █ █   █ █                             ▄▄████████████▄▄▄      ▄▄▄████
  █ █ █ █ █ █ █ █ █                          ▄████████████████████▄▄▄▄████████
```

**Random numbers and seeds (the slides list "Seed" on slide 35; the rest of this paragraph is extra).** A computer's random numbers are pseudo-random: a fixed formula started from a number called the seed. The same seed always gives the same sequence. For noise we need more: the random value at grid point (i, j) must be the same every time we ask, in any order. So noise uses a hash of (i, j, seed) rather than "the next random number". This is why the same seed rebuilds the same world, and why two chunks agree along their shared border.

"Rescale the map" means: stretch the random grid so that one random value covers many blocks, then fill the gaps by interpolation.

### 5.3 Bilinear interpolation (slides 29–30) ★

> **How to read this.** Goal: find the value inside a grid cell from its four corners. Q11, Q21, Q12, Q22 are the corners and f(Q) is the value at a corner. tx and ty say how far across the cell the point is, from 0 to 1. First, R1 = (1 − tx)·f(Q11) + tx·f(Q21) mixes the bottom edge. Second, R2 = (1 − tx)·f(Q12) + tx·f(Q22) mixes the top edge. Third, P = (1 − ty)·R1 + ty·R2 mixes R1 and R2. Example: corners 2, 6, 4, 10, tx = 0.25, ty = 0.5 give P = 4.25.

**Problem.** We know values at the four corners of a grid cell. What is the value at a point inside?

Slide 30: "simply made of two levels of LERP".

```
  y2 ── Q12 ●────────── R2 ──────────● Q22
            │            ┆            │
            │            ┆            │
   y ───────│─────────── P            │        tx = (x − x1) / (x2 − x1)
            │            ┆ ↑          │        ty = (y − y1) / (y2 − y1)
            │            ┆ ty         │
  y1 ── Q11 ●────────── R1 ──────────● Q21
            └── tx ──→
            x1           x            x2
```

```
R1 = (1 − tx)·f(Q11) + tx·f(Q21)          // LERP along the bottom edge
R2 = (1 − tx)·f(Q12) + tx·f(Q22)          // LERP along the top edge
P  = (1 − ty)·R1     + ty·R2              // LERP between the two results
```

Naming: in Q_ab the first digit is the x index and the second is the y index. Q21 is (x2, y1), the bottom-right corner. Slide 29 gives the same thing in the long form, with (x2 − x)/(x2 − x1) in place of (1 − tx).

**Worked example.** f(Q11) = 2, f(Q21) = 6, f(Q12) = 4, f(Q22) = 10, tx = 0.25, ty = 0.5.

```
R1 = 0.75·2 + 0.25·6  = 1.5 + 1.5 = 3.0
R2 = 0.75·4 + 0.25·10 = 3.0 + 2.5 = 5.5
P  = 0.5·3.0 + 0.5·5.5 = 4.25
```

### 5.4 Value noise (slide 31)

> **How to read this.** Goal: read the `ValueNoise` code. `floor(x)` gives the cell's lower-left corner. First, x − x0 is how far inside the cell you are. `smoothstep` reshapes that number so the creases soften. Second, `Rand(x0, y0)` and its three neighbours give the four random corner values. Third, the last line is a lerp along x twice, then a lerp along y. The result is a smooth value between the four random numbers.

"Once we rescale the noise map and do bilinear interpolation, we can get an okay result. This is called value noise. However, it still look blockish."

Steps:

1. Put a random **value** on every point of a coarse grid.
2. For any (x, y), find the cell it is in and its position (tx, ty) inside the cell.
3. Bilinear-interpolate the four corner values.

The slide compares two terrains, "Lerp" and "Smoothstep", with a small plot of the two weight curves. With plain LERP the slope changes suddenly at every grid line, so you see creases. Smoothstep reshapes t so that it starts and ends flat, which softens the creases.

```
smoothstep(t) = 3t² − 2t³            (standard formula; the slide shows only the curve)

weight
  1 │            ____          smoothstep: slow – fast – slow
    │         ╱‾
    │       ╱   ╱              linstep (plain t): straight line
    │     ╱  ╱
    │  __╱╱
  0 └──────────────── t
     0              1
```

Worked example, same corners as above with smoothstep: s(0.25) = 3·0.0625 − 2·0.015625 = 0.15625 and s(0.5) = 0.5.

```
R1 = 0.84375·2 + 0.15625·6  = 2.625
R2 = 0.84375·4 + 0.15625·10 = 4.9375
P  = 0.5·2.625 + 0.5·4.9375 = 3.78125      (plain LERP gave 4.25)
```

```
function ValueNoise(x, y):
    x0 = floor(x);  y0 = floor(y)                    // which grid cell
    tx = smoothstep(x - x0);  ty = smoothstep(y - y0) // where inside the cell
    a = Rand(x0, y0);    b = Rand(x0+1, y0)          // random VALUES at the 4 corners
    c = Rand(x0, y0+1);  d = Rand(x0+1, y0+1)        // Rand = hash of the corner and the seed
    return lerp( lerp(a, b, tx), lerp(c, d, tx), ty )
```

**Where games use this.** Cheap terrain and cloud textures. It is an accepted "variant" answer for the noise question, but Perlin is the one named in class.

---

## Part 6 — Perlin noise (slides 32–34, 36) ★

> **In plain words.** Perlin noise puts a random direction arrow on each grid point and blends the results. It looks natural and hides the grid. It is the noise named in class for terrain, and one exam mark asks for its name.
>
> **Words in this part.** *Perlin noise* = smooth noise built from random gradient arrows on a grid. *Gradient vector* = an arrow that gives a slope direction. *Dot product* = a number saying how much two arrows point the same way. *d · g* = the dot product of d and g. *Corner value* = the dot product at one grid corner. *Interpolate* = blend smoothly between values. *2D, 3D, 4D* = noise with two, three or four inputs. *Simplex noise* = a later, cheaper improvement of Perlin noise. *Mathf.PerlinNoise* = the Unity function for 2D Perlin noise. *Frequency* = a multiplier on the input coordinate. *Shadertoy* = a website that shows small graphics programs. *Artefact* = an unwanted visible pattern.

### 6.1 What it is (slide 32)

- "Perlin noise is commonly used for PCG."
- "It is a gradient noise that uses gradient vector."
- "It can be used in 2D, 3D, even 4D."

The pictures are a snowy mountain range ("Terrain generated with Perlin noise") and a red lava-like pattern ("Texture generated with Perlin noise").

### 6.2 The idea (slide 33)

"The idea is to randomized a gradient vector for each grid vertex." The left picture is a grid with a red arrow at every grid point, each pointing in a random direction. The right picture is one cell: an arrow at each of its four corners, and four lines from the corners to the "input point" inside.

Difference from value noise: value noise stores a random **height** at each grid point. Perlin noise stores a random **slope direction** at each grid point. The surface passes through the middle value at every grid point and tilts the way the arrow says. Hills and dips then form between grid points, not on them, which hides the grid.

### 6.3 Steps (slide 34 shows the code; it is marked "For your interest")

> **How to read this.** Goal: read the Perlin steps. g is a random arrow at a corner and d is the arrow from the corner to your point P. First, find the cell with floor. Second, get a random gradient at each of the four corners. Third, for each corner compute d · g, the dot product. Fourth, mix the four dot products with the weights sx and sy, like bilinear interpolation. Fifth, the result is from −1 to 1. Multiply by 0.5 and add 0.5 to get 0 to 1. This section is low priority.

Low priority: you will not be asked to write this code. Know the five steps and the phrase "random gradient vector at each grid vertex".

```
      g01 ↖                      ↗ g11
          ●──────────────────────●            g = random unit gradient at the corner
          │ ╲                  ╱ │            d = vector from the corner to P
          │   ╲ d01      d11 ╱   │
          │     ╲          ╱     │            corner value = d · g   (dot product)
          │       ╲      ╱       │
          │         P ●          │
          │       ╱      ╲       │
          │     ╱ d00  d10 ╲     │
          ●──────────────────────●
      g00 ↗                      ↘ g10
```

1. Find the cell: x0 = floor(x), x1 = x0 + 1, same for y.
2. Get the pseudo-random gradient at each of the four corners (`randomGradient(ix, iy)`, a hash, so no table is needed).
3. For each corner, take the vector from the corner to the point and dot it with the gradient (`dotGridGradient`).
4. Interpolate the four dot products with the weights sx = x − x0 and sy = y − y0 (bilinear; the code comment says a smoother S-curve could be used here).
5. The result is in −1..1. Slide comment: "To make it in range 0 to 1, multiply by 0.5 and add 0.5."

```
function Perlin(x, y):
    x0 = floor(x); x1 = x0 + 1;  y0 = floor(y); y1 = y0 + 1
    sx = x - x0;  sy = y - y0
    n00 = dot( Gradient(x0,y0), (x-x0, y-y0) )
    n10 = dot( Gradient(x1,y0), (x-x1, y-y0) )
    n01 = dot( Gradient(x0,y1), (x-x0, y-y1) )
    n11 = dot( Gradient(x1,y1), (x-x1, y-y1) )
    return lerp( lerp(n00, n10, sx), lerp(n01, n11, sx), sy )       // -1 .. 1
```

**Worked example by hand** (extra numbers, same method as the slide's code). Cell corners (0,0), (1,0), (0,1), (1,1). Gradients g00 = (1, 0), g10 = (0, 1), g01 = (0, −1), g11 = (−1, 0). Point P = (0.25, 0.5).

```
corner   d = P − corner     d · g
(0,0)    ( 0.25,  0.5)       0.25·1 + 0.5·0        = 0.25
(1,0)    (−0.75,  0.5)      −0.75·0 + 0.5·1        = 0.50
(0,1)    ( 0.25, −0.5)       0.25·0 + (−0.5)(−1)   = 0.50
(1,1)    (−0.75, −0.5)      (−0.75)(−1) + (−0.5)·0 = 0.75

bottom = lerp(0.25, 0.50, 0.25) = 0.3125
top    = lerp(0.50, 0.75, 0.25) = 0.5625
value  = lerp(0.3125, 0.5625, 0.5) = 0.4375          → mapped to 0..1:  0.4375·0.5 + 0.5 = 0.71875
```

A useful consequence: exactly on a grid point d = (0, 0), so the value is 0 (0.5 after mapping). Perlin noise at whole-number coordinates is always the same. This is why the lab multiplies the block coordinate by a small frequency (0.05) before calling `Mathf.PerlinNoise`.

In Unity: `Mathf.PerlinNoise(x, y)` is 2D and returns about 0..1. The lab uses it for everything. A 3D version is not built in, so exam answers may assume a helper such as `noise3D(p)`.

**Slide 36** shows a Shadertoy page, "Simple 2d perlin noise": a soft grey cloud pattern, bright and dark blobs with no visible grid. That is what a 2D slice of Perlin noise looks like as an image; read brightness as height and you have a terrain.

**Simplex noise (extra, beyond the slides).** Ken Perlin's later improvement. It uses triangles instead of squares, is cheaper in 3D and 4D and has fewer directional artefacts. The exam accepted "commonly used variants" for the noise name, so Perlin, simplex, value noise and layered (fractal) Perlin noise are all safe, with Perlin first.

**Where games use this.** Minecraft terrain and caves, cloud and fire textures, wind sway, camera shake.

---

## Part 7 — Noise parameters and layered noise (slide 35) ★

> **In plain words.** Frequency, amplitude and seed tune one layer of noise. Octaves stack several layers, each finer and weaker. This gives big mountains with small bumps. The exam asks what each word does.
>
> **Words in this part.** *Frequency* = multiplies the input; higher means bumps closer together. *Amplitude* = multiplies the output; higher means taller. *Seed* = added to the input; the same seed gives the same terrain. *Octave* = one layer in a stack of noise layers. *Octave count* = how many layers you add. *Persistence* = the number the amplitude is multiplied by each layer. *Lacunarity* = the number the frequency is multiplied by each layer. *Macro and micro features* = big shapes and small shapes. *Fractal noise or fBm* = another name for stacked octaves. *Normalised* = scaled to fit between 0 and 1. *+=* = add to the variable. **=* = multiply the variable by.

### 7.1 One layer

> **How to read this.** Goal: understand `value = amplitude · noise(frequency · coordinate + seed)`. First, multiply the coordinate by the frequency; this sets how close the bumps are. Second, add the seed; this slides to another part of the noise. Third, call the noise; it returns 0 to 1. Fourth, multiply by the amplitude; this sets how tall. Lab values: frequency 0.05, amplitude 10.

Slide wording: "Notice that a natural terrain has macro and micro feature. The height, obvious is not bound between 0 and 1." Raw noise gives 0..1 and bumps of one size. Three parameters fix that:

```
value = amplitude · noise(frequency · coordinate + seed)          (slide 35)
```

| Parameter | Where it acts | Effect | Lab value |
|---|---|---|---|
| Frequency | multiplies the input | Higher = bumps closer together. One noise cell spans 1/frequency blocks. | 0.05 → hills about 20 blocks wide |
| Amplitude | multiplies the output | Higher = taller terrain. | 10 |
| Seed | added to the input | Moves to another part of the endless noise field. Same seed, same terrain. | `seedStart` = (0, 0) |

### 7.2 Many layers (octaves)

> **How to read this.** Goal: read the octave loop. `value` starts at 0 and collects the sum. `_amplitude` and `_frequency` are the current layer's values. First, add one noise sample times `_amplitude`. Second, `_amplitude *= persistence` makes the next layer weaker. Third, `_frequency *= lacunarity` makes the next layer finer. Fourth, repeat `octaveCount` times. Example: amplitude 10, persistence 0.5, samples 0.6, 0.4, 0.8 give 6.0 + 2.0 + 2.0 = 10.0.

One layer gives smooth rolling hills only. Real terrain has big mountains (macro) with small bumps on them (micro). So we add several layers, each one finer and weaker than the last.

| Parameter | Meaning | Typical |
|---|---|---|
| Octave count | How many layers are added. | 4 |
| Persistence | Amplitude is multiplied by this for each next layer. | 0.5 |
| Lacunarity | Frequency is multiplied by this for each next layer. | 2 |

The slide's loop (identical to the lab's `GetLayeredPerlinNoise`):

```
for (int i = 0; i < octaveCount; i++)
{
    value += _amplitude * Mathf.PerlinNoise(x * _frequency + seedLoc.x, y * _frequency + seedLoc.y);
    _amplitude *= persistence;      // next layer is weaker
    _frequency *= lacunarity;       // next layer is finer
}
```

```
octave 1:  ╱‾‾‾‾‾‾╲______╱‾‾‾‾‾‾╲______        low frequency, big amplitude   (mountains)
octave 2:  ╱‾╲_╱‾╲_╱‾╲_╱‾╲_╱‾╲_╱‾╲_╱‾╲        2× frequency, ½ amplitude       (hills)
octave 3:  ∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿∿        4× frequency, ¼ amplitude       (bumps)
                      sum
result:    a mountain outline with hills on it and bumps on the hills
```

**Worked example.** Amplitude 10, persistence 0.5, lacunarity 2, 3 octaves. Suppose the three noise samples come out as 0.6, 0.4, 0.8.

```
octave 1: amplitude 10    → 10  · 0.6 = 6.0
octave 2: amplitude 5     →  5  · 0.4 = 2.0
octave 3: amplitude 2.5   → 2.5 · 0.8 = 2.0
value = 6.0 + 2.0 + 2.0 = 10.0

largest possible value = 10 + 5 + 2.5 = 17.5
normalised height      = 10.0 / 17.5 = 0.5714        (useful when thresholds are written as 0..1)
```

With the lab's settings (amplitude 10, 4 octaves, persistence 0.5) the largest value is 10 + 5 + 2.5 + 1.25 = 18.75.

Watch out: in the lab code `lacunarity = 1`. Then every octave samples the same point, and the sum is just 1.875 × amplitude × one Perlin value: taller, but no extra detail. Use lacunarity 2 in an exam answer and say why.

Memory hook: **F-A-S, then O-P-L**. Single layer: **F**requency, **A**mplitude, **S**eed. Multi-layer: **O**ctaves, **P**ersistence (amplitude shrinks), **L**acunarity (frequency grows). "**P**ersistence is about **p**ower (height); **l**acunarity is about **l**ines getting closer."

This sum of octaves is often called fractal noise or fBm (extra, beyond the slides).

---

## Part 8 — Erosion and stacking noise (slides 37–38)

> **In plain words.** Noise is not the only way to make terrain. You can also simulate rain that carves valleys. To place layers and trees, you stack several noise maps. The exam picture of a cut-open voxel block comes from here.
>
> **Words in this part.** *Hydraulic erosion* = simulated water that carves the terrain. *Particle* = a tiny simulated drop. *Height map* = a 2D grid with one height per (x, z). *Simulation* = a program that copies a real process step by step. *Macro and micro* = big and small features. *Noise map* = a grid of noise values. *Rock bed* = the solid rock layer at the bottom. *Evaporate* = lose water a little each step.

### 8.1 Simulation by hydraulic erosion (slide 37)

- "Instead of using noise to generate terrain height, we can also use an algorithm to simulate a 'history' of the terrain."
- "One of the most defining features of a terrain is its erosion."
- "So, we can simulate with water particles how the water moves to gradually change the terrain."

The picture is a mountain with branching valleys and ridges, the pattern that running water leaves. Plain noise cannot produce it.

How it works (the loop is extra, beyond the slides):

```
repeat many times:
    drop a water particle at a random place on the height map
    while the particle still has water:
        move it downhill (follow the slope)
        if it moves fast: pick up soil (lower the terrain here)
        if it slows down: drop soil (raise the terrain here)
        evaporate a little
```

Use: start from a noise terrain, then erode it for realism. It is a **simulation** method, in contrast to the noise **function**.

### 8.2 Stacking Perlin noise (slide 38) ★

The slide asks "How do we handle the trees and rockbed?" next to **the exam picture**: a voxel block cut open, with a grey-blue rock layer at the bottom, a brown dirt layer above it with a wavy boundary, a one-block green grass skin on top, and a few trees.

Answer: use more than one noise map and stack them.

- Noise map 1 gives the height of the rock surface.
- Noise map 2 (a different seed offset) gives the thickness of the dirt on top of it.
- One block of grass covers the dirt.
- Noise map 3 (another offset) decides where trees grow.

Part 9 turns this into code.

---

## Part 9 — The lab's terrain and trees (Lab W6 p27–40) ★★

> **In plain words.** This part has the lab code the exam pseudo-code is based on. For each column of the chunk, noise gives a rock height and a dirt thickness. Then each block's type comes from comparing y with those heights. Trees use a third noise map.
>
> **Words in this part.** *Block type* = a number: 0 rock, 1 dirt, 2 grass, −1 air. *Air* = empty space; no geometry is made. *Column* = all voxels with the same x and z. *World position* = a position in the whole world, not inside one chunk. *Local position* = a position inside one chunk. *Density map* = a noise map that says where something is crowded. *Threshold* = a cut-off number you compare against. *Offset* = a number added to move to a different place in the noise. *Vector2.one* = the pair (1, 1). *Random.Range(a, b)* = a random number between a and b. *treeProb* = the range of tree thresholds, 0.75 to 1. *SetActive* = show or hide an object. *SetParent* = make an object belong to another. *Normalize* = scale an arrow to length 1. *localScale* = the size of an object. *DirtyMesh()* = lab function that rebuilds a chunk's mesh.

Past pseudo-code questions are modelled on this code. Learn its shape.

### 9.1 The noise helper (p29)

```
float amplitude = 10;  float frequency = 0.05f;  int octaveCount = 4;
Vector2 seedStart;                                   // set to Vector2.zero in Awake

public float GetLayeredPerlinNoise(float x, float y, Vector2 seedOffset)
{
    float lacunarity = 1;  float persistence = 0.5f;
    float _amplitude = amplitude;  float _frequency = frequency;
    Vector2 seedLoc = seedStart + seedOffset;        // world seed + a per-layer offset
    float value = 0;
    for (int i = 0; i < octaveCount; i++)
    {
        value += _amplitude * Mathf.PerlinNoise(x * _frequency + seedLoc.x, y * _frequency + seedLoc.y);
        _amplitude *= persistence;
        _frequency *= lacunarity;
    }
    return value;                                    // 0 .. 18.75 with these settings
}
```

`GetSingleLayerPerlinNoise` is the same with one sample and amplitude 1, so it returns the raw 0..1 value. That makes it usable as a probability.

### 9.2 Deciding the block type (p30) ★

> **How to read this.** Goal: choose each voxel's block type. `realPos` is the voxel's world position. First, get `rockHeight` and `grassHeight` (really the dirt thickness) from noise using only x and z. Second, if y is at or below rockHeight, the block is rock (0). Third, else if y is at or below rockHeight + grassHeight, it is dirt (1). Fourth, else if y is at or below that plus 1, it is grass (2), one block thick. Fifth, otherwise it is air (−1).

```
void GenerateBlocks()
{
    blocks = new int[chunkSize, chunkSize, chunkSize];
    for x, y, z = 0 .. chunkSize-1:
        Vector3 realPos = transform.position + new Vector3(x, y, z);     // WORLD position of this voxel
        float rockHeight  = GetLayeredPerlinNoise(realPos.x, realPos.z, Vector2.zero);
        float grassHeight = GetLayeredPerlinNoise(realPos.x, realPos.z, Vector2.one * 100);   // why the offset?

        if      (realPos.y <= rockHeight)                    blocks[x, y, z] = 0;    // rock
        else if (realPos.y <= rockHeight + grassHeight)      blocks[x, y, z] = 1;    // dirt  (the line you write)
        else if (realPos.y <= rockHeight + grassHeight + 1)  blocks[x, y, z] = 2;    // grass, one block thick
        else                                                 blocks[x, y, z] = -1;   // air
}
```

`AddVoxel` starts with `if (blockType == -1) return;` so air adds no geometry. `DirtyMesh()` then loops over the array, calls `AddVoxel(new Vector3(x, y, z), blocks[x, y, z])` and uploads the lists to the mesh.

Points that earn marks:

- **The noise is sampled with x and z only.** Height is a property of the column, not of the voxel. y is what we compare against.
- **World position, not local position.** `realPos = transform.position + (x, y, z)`. Neighbouring chunks then sample one continuous noise field and their borders line up.
- **"Why we need the offset?"** `Vector2.one * 100` shifts the second lookup to another part of the noise field. Without it both calls return the same number, the dirt would be exactly as thick as the rock is high everywhere, and the two layers would not vary independently.
- **Despite its name, `grassHeight` is the dirt thickness.** Grass is the single block above rock + dirt.
- The lab recomputes the two heights for every y. They depend only on (x, z), so compute them once per column.

Cross-section of one column with rockHeight = 3.4 and dirt thickness 2.2:

```
 y
 8 │       air      y > 6.6
 7 │       air
 6 │ ░░░ grass ░░░  5.6 < y ≤ 6.6    (rock + dirt + 1)
 5 │ ▒▒▒ dirt  ▒▒▒  3.4 < y ≤ 5.6    (rock + dirt)
 4 │ ▒▒▒ dirt  ▒▒▒
 3 │ ███ rock  ███  y ≤ 3.4
 2 │ ███ rock  ███
 1 │ ███ rock  ███
 0 │ ███ rock  ███
```

### 9.3 Trees (p33–38) ★

The Tree prefab is an empty object with several tree models as children. Its script shows one of them at random and varies size and facing:

```
void Awake()
{
    int treeIdx = Random.Range(0, transform.childCount);                 // pick one model (line you write)
    for (int i = 0; i < transform.childCount; i++)
    {
        transform.GetChild(i).gameObject.SetActive(i == treeIdx);        // show only that one (line you write)
        transform.GetChild(i).localScale = Vector3.one * Random.Range(0.35f, 0.5f);
        transform.GetChild(i).forward = new Vector3(Random.Range(-1f, 1f), 0, Random.Range(-1f, 1f)).normalized;
    }
}
```

"Adjust their Positions to (0.5, 0, 0.5) ← why?" (p34). A voxel's origin is its left-bottom-back corner, and the tree object is placed at that corner. Shifting the models by half a block in x and z puts the trunk in the middle of the block's top face.

The placement test sits inside the grass branch of `GenerateBlocks` (p36):

```
else if (realPos.y <= rockHeight + grassHeight + 1)
{
    blocks[x, y, z] = 2;                                                              // grass
    if (GetSingleLayerPerlinNoise(realPos.x, realPos.z, Vector2.one * 10000)          // tree-density map, 0..1
            > Random.Range(treeProb.x, treeProb.y))                                   // random threshold 0.75 .. 1
    {
        Tree tree = Instantiate(pfb_tree);
        tree.transform.position = realPos + new Vector3(0, 1, 0);                     // on top of the grass block
        tree.transform.SetParent(transform);                                          // belongs to this chunk
    }
}
```

with `treeProb = (0.75, 1)` on the generator (p37).

Why this looks natural:

- A third noise map (offset 10000) acts as a **density map**. It is smooth, so high values form patches. Trees appear only in those patches: forests and clearings, not an even sprinkle.
- The threshold is random between 0.75 and 1, so the chance of a tree rises smoothly inside a patch instead of switching on at a hard line. With noise value n, the chance is (n − 0.75) / 0.25, clamped to 0..1. n = 0.80 gives 20 %, n = 0.90 gives 60 %, n ≤ 0.75 gives none.
- Each tree gets a random model, scale and facing, so no two look the same.
- Trees are placed only on grass blocks, one chance per column.

```
 uniform random            regular grid               noise density + random threshold
 . .  .   . .  .           .  .  .  .  .               . ..
  .  . .    .  .           .  .  .  .  .              .....  .            .
 .   .   .  .   .          .  .  .  .  .              ......              ..
   .  .  .    . .          .  .  .  .  .               ...             . ....
 .  .   .  .  .            .  .  .  .  .                                .....
 even "salt and pepper"    planted, man-made           clusters and clearings: reads as forest
```

### 9.4 The lab's closing questions (p40)

- "How can we generate a different terrain each time?" Randomise the seed: set `seedStart` to a random offset in `Awake` instead of `Vector2.zero`. Same seed, same world; new seed, new world.
- "How can we edit the terrain?" Change an entry of `blocks[x, y, z]` (−1 to dig, a type number to build), clear the vertex, UV and triangle lists, and rebuild that chunk's mesh with `DirtyMesh()`.
- The lab ends by pointing to marching cubes "to make the shape more natural" (Part 10).

---

## Part 10 — Marching cubes (slides 39–49)

> **In plain words.** Voxel blocks look rough. Marching cubes turns a 3D density field into a smooth mesh, and it can make caves. It checks the 8 corners of each cube and uses a lookup table to pick triangles.
>
> **Words in this part.** *Marching cubes* = replace each cube by small triangles that follow the surface. *Density* = a number at each grid corner; its sign says inside or outside. *Isovalue or surface level* = the density that counts as the surface. *Lookup table* = a list you read by index to get an answer. *Configuration* = one pattern of inside and outside corners. *Inverse LERP* = find how far along a value lies between a and b. *Density field* = a density value at every point in 3D. *Octave* = one layer of noise. *noise3D* = a helper giving 3D noise. *2⁸* (say 'two to the eighth') = 256 combinations. *Overhang* = ground sticking out over empty space.

### 10.1 The problem (slide 40)

"Obviously, voxels cannot be used to produce smooth terrain, like the one on the right." Left picture: blocky Minecraft. Right picture: a smooth rocky landscape with overhangs.

### 10.2 The idea (slides 41–42)

- "Instead of using a block for a voxel, we use different shapes for each voxel."
- "These different shapes (or configuration) is called marching cubes."
- "How do we determine which configuration we use? We check which vertices is within surface. And each combination of vertices is mapped to a lookup table that returns the triangles."

Slide 41 shows the basic shapes: cubes that each contain one to four small triangles cutting off some of their corners. Slide 42 labels a cube's corners v0 to v7. Corners v0, v6 and v7 are black (inside the ground). One triangle cuts off corner v0, and a quad made of two triangles cuts off the edge v6–v7.

(Extra, beyond the slides: 8 corners that are each inside or outside give 2⁸ = 256 combinations. Write them as an 8-bit number and use it as the table index. For the cube on slide 42: 2⁰ + 2⁶ + 2⁷ = 1 + 64 + 128 = 193.)

### 10.3 Density and isovalue (slides 43–44)

- "For each vertex, it has a density value."
- "The density value determines whether it is within or outside surface."
- "It also determines the isovalue (where the surface is)."
- "If all density values are all positive or negative, then the voxel has no triangles."
- "A surface level can be defined as a cutoff as to where it is within surface." (slide 44)

So the terrain is a function density(x, y, z). The surface is where the density equals the surface level (0 unless stated). A cube whose 8 corners are all on the same side does not touch the surface and produces nothing.

Slide 43's right picture shows the 2D version: a grid of dots, black inside and white outside, and a red polygon that crosses every grid edge joining a black dot to a white one. The polygon approximates a circle.

```
 ○ outside   ● inside   the surface crosses each edge that joins ● to ○

 ○─────○─────○─────○
 │     │     │     │
 │   ╱‾│‾‾‾‾‾│‾╲   │
 ○──╱──●─────●──╲──○
 │ │   │     │   │ │
 ○──╲──●─────●──╱──○
 │   ╲_│_____│_╱   │
 │     │     │     │
 ○─────○─────○─────○
```

Slide 44 shows a cube full of sample points shaded from −34 (black) to 16 (white), then the same cube with a surface level of −0.2: only the points above the cutoff remain, and they outline the solid shape.

### 10.4 Where exactly on the edge: inverse LERP (slide 45) ★

> **How to read this.** Goal: find where the surface crosses an edge. a and b are the densities at the two ends of the edge and value is the surface level. First, subtract: value − a. Second, divide by b − a. The answer t is from 0 to 1 and says how far along the edge the surface is. Third, the vertex is A + t·(B − A), where A and B are the corner positions. Example: densities −2 and 3, level 0 give t = 2 / 5 = 0.4.

"You can compute the isovalue by using the inverse of LERP."

```
t = (value − a) / (b − a)
```

a and b are the densities at the two ends of an edge, and value is the surface level. t says how far along the edge the surface lies. The vertex is then placed with a normal LERP of the two corner positions.

**Worked example (the slide's numbers).** One end has density −2, the other 3, surface level 0.

```
t = (0 − (−2)) / (3 − (−2)) = 2 / 5 = 0.4
```

The surface point is 40 % of the way from the −2 end to the 3 end. If those corners are at y = 0 and y = 1, the vertex is at y = 0.4. Without this step every vertex would sit at the edge midpoint and the surface would look faceted.

### 10.5 The algorithm

> **How to read this.** Goal: read the marching cubes loop. First, for each cube, check its 8 corners; if the density is above the level, add 2 to the power i to `index`. This builds a number from 0 to 255. Second, if index is 0 or 255, all corners are on one side, so skip. Third, look up `TRIANGLE_TABLE[index]` to get the triangles. Fourth, for each edge a triangle touches, use inverse LERP to place the vertex.

```
function MarchingCubes(grid, level):
    for each cube in grid:                                    // "march" through all cubes
        index = 0
        for i = 0 .. 7:                                       // the 8 corners
            d[i] = Density(corner[i])
            if d[i] > level: index = index + 2^i              // corner i is inside
        if index == 0 or index == 255: continue               // all out or all in: no triangles
        for each triangle in TRIANGLE_TABLE[index]:           // lookup table
            for each edge (a, b) the triangle touches:
                t = (level - d[a]) / (d[b] - d[a])            // inverse LERP
                vertex = corner[a] + t * (corner[b] - corner[a])
                AddVertex(vertex)
```

Slide 46 shows a result: a blue mesh of two overlapping egg shapes built from the small configurations.

### 10.6 Building terrain with a density function (slides 47–49)

Slide 47: "The below set any voxels below y=0 to have positive density."

```
voxel.density = -voxel.position.y;           // flat ground at y = 0 (picture: a flat plain)
```

Slide 48: add 3D noise, then several octaves.

```
voxel.density += noise3D(voxel.position);                      // gentle bumps

voxel.density += noise3D(voxel.position * 4.03) * 0.25;        // frequency ≈ 4, amplitude 0.25
voxel.density += noise3D(voxel.position * 1.96) * 0.5;         // frequency ≈ 2, amplitude 0.5
voxel.density += noise3D(voxel.position * 1.01);               // frequency ≈ 1, amplitude 1
```

Same octave idea as Part 7: each layer has about twice the frequency and half the amplitude of the next. (My reading of the odd numbers 4.03, 1.96, 1.01: they are deliberately not exact multiples, so the layers' grids do not line up.)

Slide 49: "You should get this result if you add more octaves of noise at progressively lower frequencies and higher amplitudes." The pictures show large rock formations, an arch and a cave mouth.

**Height map against density field.** A height map stores one height per (x, z), so there is never air under ground: no caves, no overhangs. A 3D density field has a value at every (x, y, z), so the noise can push the density negative in the middle of rock and open a cave.

**Where games use this.** Smooth terrain that the player can dig into or that has caves and overhangs (the Astroneer and No Man's Sky style of world uses this family of methods). The method comes from medical 3D scans.

---

## Part 11 — PCG with modules and Wave Function Collapse (slides 50–59)

> **In plain words.** Wave Function Collapse fills a grid with ready-made tiles so that neighbours always fit. Think of a sudoku: placing one value removes options from nearby cells. The exam asks which cell goes next.
>
> **Words in this part.** *Module* = a hand-made building piece, such as a tile or wall. *WFC (Wave Function Collapse)* = fill a grid cell by cell so neighbours always fit. *Constraint* = a rule that limits what may go in a cell. *State* = one tile that could go in a cell. *Cell* = one slot of the grid. *Potential states* = the tiles that can still go in a cell. *Propagate* = pass a change on to the neighbours. *Collapse* = choose one state for a cell. *Queue* = a line of items waiting, first in, first out. *Dequeue* = take the first item from the queue. *Contradiction* = a cell with no possible tile left. *Backtrack* = undo steps and try another choice.

### 11.1 Modules (slides 51–54)

- Slide 51: "The city in Zootopia is not manually created, it is also PCG."
- Slide 52 (pictures only): a kit of small building parts (domes, walls, towers, doors) and several different buildings assembled from the same kit.
- Slide 53, "Modules as Blocks" (pictures only): a city scene built from snapping blocks, and a row of 3D modules with marked connection faces.
- Slide 54: Wave Function Collapse is "an algorithm that can use modules to generate content." Pictures: a 2D top-down tile map and a 3D island town.

A **module** is a hand-made piece. The algorithm's job is to choose which module goes where so that neighbours fit.

### 11.2 The idea of WFC (slides 55–57)

- "Wave Function Collapse is a constraint-solving algorithm that is used for PCG."
- "The idea of the algorithm is to gradually update nearby cells until every cell is filled."

Slide 55 shows a **rule** as a strip of four tiles in a row, forest – grass – sand – water, and a generated map. In the map, forest only touches grass, grass touches sand, sand touches water. Read the strip as the rule "a tile may sit next to itself or to its neighbours in the strip" (my reading of the picture).

Slide 56 defines the three words:

- **States**: the tiles available (four pipe-like tiles on the slide).
- **Cells**: the empty grid (3×3).
- **Potential states for cells**: at the start every cell could still be any state.

Slide 57: "we need to fill the state according to some rule or constraint that limits the potential states." The middle cell is fixed to one tile. Its neighbours lose the tiles that do not connect to it. Then the next cell is fixed, and so on.

### 11.3 The procedure (slide 58) ★

> **How to read this.** Goal: follow the WFC pseudo-code. `c` is the current cell. First, `RandomChooseState(c)` picks one state for c. Second, the inner loop `N` is a queue of cells to check: take one, remove the states that no longer fit, and if it changed, add its neighbours to the queue. Third, when the queue is empty, `GetCellWithLeastPotentialStates()` picks the next cell. Fourth, stop when no cell is left, which is when `c` is null.

1. "For a cell, randomly choose a state"
2. "Update the set of potential states for all other cells"
3. "Choose the cell with the least number of potential state"
4. "Repeat from 1 until all cells are filled"

The slide's pseudo-code, with comments added:

```
c = RandomChooseCell()                      // start anywhere
while c is not null
    RandomChooseState(c)                    // step 1: collapse c to one of its potential states
    N = GetNeighbors(c)                     // queue of cells that may be affected
    while Length(N) > 0                     // step 2: propagate the constraint
        n = Dequeue(N)
        ps = GetPotentialState()            // potential states of n before the update
        ups = UpdatePotentialState(n)       // remove states that no longer fit n's neighbours
        if ps is not ups                    // if the potential states has changed
            nN = GetNeighbors(n)
            N += nN                         // its neighbours must be re-checked too
    end while
    c = GetCellWithLeastPotentialStates()   // step 3: most constrained cell next (null when all are filled)
end while
```

Why "least potential states" first: that cell is the closest to having no option left. Filling it early avoids dead ends.

Slide 59 shows a run with 15 states. Every cell prints how many states it still allows. Far from the filled corner the number is still 15. Next to the filled tiles it has dropped to small numbers such as 2, 4, 5 and 8, and those cells are filled next.

**Worked example by hand.** A row of 4 cells. States F (forest), G (grass), B (beach), S (sea). Rule: neighbours must be the same or adjacent in the order F–G–B–S.

```
start        {F,G,B,S}  {F,G,B,S}  {F,G,B,S}  {F,G,B,S}
collapse cell 3 → S
propagate    {G,B,S}    {B,S}      S          {B,S}        next to S only B or S fit;
                                                            next to {B,S} only G, B or S fit
least states: cell 2 or 4 (two each). Pick cell 2 → B
propagate    {G,B,S}    B          S          {B,S}        cell 1 unchanged
least states: cell 4 → pick S
least states: cell 1 → pick G
result        G          B          S          S           every neighbour pair obeys the rule
```

(Extra, beyond the slides: if a cell ends with zero potential states, the run has hit a contradiction and must restart or backtrack. The name comes from quantum physics: a cell holding many possible states "collapses" to one.)

**Where games use this.** Townscaper and Bad North (island towns), tile-map generators, Caves of Qud.

---

## Part 12 — Grammar PCG, graph rewriting and populating a room (slides 60–68)

> **In plain words.** A grammar is a set of replacement rules that builds a dungeon in a fixed order with random details. Graph rewriting does the same with branching maps. The exam may ask you to generate a dungeon or place objects in a room.
>
> **Words in this part.** *Grammar* = rules that replace a symbol with other symbols. *:=* = 'is replaced by'. *|* = 'or'; pick one option. *Symbol* = one item in a rule, such as a room type. *Recursion* = a rule that uses itself. *null* = nothing. *Graph* = nodes joined by links. *Node* = one point in a graph. *Graph rewriting* = replace a node by a small graph. *Spring layout* = links pull nodes together like springs. *Safe boundary* = a circle other rooms may not enter. *Template* = a hand-made room layout. *Rule-based placement* = place objects by rules, such as against a wall. *Roguelike* = a game with random dungeons.

### 12.1 The dungeon problem (slide 61)

"A dungeon has many different type of rooms. It also has boss and perhaps treasure at the end. How do we generate a random dungeon?" Pure random rooms would not guarantee the entrance first and the boss last. We need random content inside a fixed structure.

### 12.2 Grammar (slides 62–63) ★

> **How to read this.** Goal: read a grammar. `:=` means 'is replaced by' and `|` means 'or'. First, start with the first symbol. Second, replace any symbol that has a rule, choosing one option at random. Third, repeat until only plain words (no rule) are left. In the `Expand` code, a symbol with no rule is returned as it is. Otherwise pick an option and expand each part of it again. This is recursion.

"We can define a grammar and randomize the content based on the set of rules written by the grammar."

```
A := B C               // Given A, replace with B and C
B := D | B D           // Given B, replace with either D or B then D
C := E | F E           // Given C, replace with either E or F then E
```

`:=` means "replace with". `|` means "or" (pick one at random). A symbol with a rule is replaced again and again until only symbols without rules are left.

Worked derivation: A → B C → (B D) C → (D D) C → D D (F E). Result: D D F E. Every result is one or more D, then an optional F, then E.

The dungeon grammar (slide 63):

```
<Dungeon>  := Entrance <Rooms> <Boss> <Treasure>
<Rooms>    := <Room> | <Room> <Rooms>
<Room>     := Enemy | Shop | Trap | Ambush
<Treasure> := Rare | Gold | null
<Boss>     := Dragon | Giant | null
```

Symbols in < > get replaced. Plain words are final content. `null` means nothing. `<Rooms>` refers to itself, which is what makes the dungeon any length.

One possible run:

```
<Dungeon>
→ Entrance <Rooms> <Boss> <Treasure>
→ Entrance <Room> <Rooms> <Boss> <Treasure>            (chose the recursive option)
→ Entrance Enemy <Room> <Rooms> <Boss> <Treasure>
→ Entrance Enemy Trap <Room> <Boss> <Treasure>         (chose the single-room option: recursion ends)
→ Entrance Enemy Trap Shop Dragon Gold
```

```
function Expand(symbol):
    if symbol has no rule: return [symbol]              // final content, e.g. Enemy
    option = RandomChoice(rules[symbol])                // one of the alternatives separated by |
    result = []
    for each s in option: result += Expand(s)           // recursion
    return result

dungeon = Expand("<Dungeon>")
```

What the grammar guarantees: always exactly one entrance, at the start; at least one room; boss before treasure, both optional. What stays random: the number and types of rooms.

### 12.3 Graph rewriting (slides 64–65)

"Instead of using grammar, we can use graph for recursive replacement. Just a brief example!"

A string grammar gives a straight line of rooms. Real dungeons branch. So the symbols become **nodes** and a rule replaces a node by a small **graph**.

```
start graph:      (S) ───→ (R) ───→ (E)             S = start, E = end, R = room still to expand

rule for R:       (R)  :=   (R) ──→ (R)             a room becomes a room with two exits (a branch)
                              ╲
                               ──→ (R)
                       or   (r)                     or a finished room (lower-case r)

second rule:      (S)→(r)→(E)  :=  (S)→(R)→(E)      shown on the slide as a second replacement
```

The slide gives these pictures without explanation, so both readings are mine: the box for R holds a branching option and a finished-room option, and the second rule turns the shortest possible dungeon (start, one finished room, end) back into an expandable one so the result is never trivial.

Slide 65, turning the finished graph into a layout:

1. "Randomize location"
2. "Minimize their distance but constrained by a safe boundary (with physics like spring)"
3. "Place the dungeon room model"

The three pictures show the same graph three times: nodes scattered with long crossing links; nodes pulled together until their grey circles (the safe boundaries) touch; and finally brown room and corridor shapes drawn over the nodes. Each link acts like a spring pulling two rooms together, and each circle pushes other rooms out so they do not overlap.

Slide 66 is a link to a video, "Graph Based Dungeon Generation".

### 12.4 Populating a room (slides 67–68)

"But how can we populate a dungeon room?" The picture is a room with tables, benches and crates.

Three approaches (slide 68):

- **Random placement.**
- **Rule-based placement**: "Center of room? Against wall? Near door? Corners? Minimum distance with object?"
- **Template**: "Predefine a type of room."

Examples: a chest goes against a wall, a table in the centre, a torch near a door, barrels in corners, and nothing closer than one metre to another object. A template is a hand-made room layout picked at random.

Memory hook: **R-R-T**, from least to most control: **R**andom, **R**ules, **T**emplate.

**Where games use this.** Roguelikes (Hades, The Binding of Isaac, Spelunky templates), Diablo dungeons, Dungeon Architect (the tool linked on slide 64).

---

## Part 13 — L-systems, AIGC against PCG, references (slides 69–73)

> **In plain words.** An L-system is a grammar for plants. AIGC is content made by a model that learned from data, and the lecture says it is not PCG. The exam asks this as a multiple-choice question.
>
> **Words in this part.** *L-system* = a grammar that rewrites every symbol each step, drawn as branches. *F, +, −, [ , ]* = draw forward, turn left, turn right, remember spot, go back. *Self-similar* = each small part looks like the whole. *AIGC* = content made by a model trained on data. *Distribution* = the pattern of how data values spread out. *Technical artist* = a person who designs tools and algorithms for art. *Additive methods* = ways to build content by adding pieces. *Poisson disk sampling* = random points that stay a minimum distance apart. *GDC* = a yearly conference for game makers.

### 13.1 L-systems (slide 69)

"For vegetations, you may use L-systems." The slide has only a link and a picture of six different branching trees. Low priority, but know the one-line idea: an L-system is a grammar that rewrites **every** symbol of a string in each step, and the final string is read as drawing commands.

(Extra, beyond the slides, to make the idea concrete.)

```
symbols:  F = draw forward    + = turn left    − = turn right    [ = remember this spot    ] = go back to it
start:    F
rule:     F := F[+F]F[−F]F

step 0:   F
step 1:   F[+F]F[−F]F                                   (5 F's)
step 2:   each of those 5 F's is replaced again          (25 F's)

step 1 drawn:        │
                   ╲ │
                     │ ╱
                     │
```

A short rule applied a few times gives a detailed, self-similar plant. Changing the angle or the rule gives a new species.

### 13.2 AIGC against PCG (slides 70–71) ★ (MCQ material)

"AI-generate content can also create content" (slide 70: a text-to-3D tool turning a prompt into a fox character).

| | PCG | AIGC |
|---|---|---|
| What it is | "The algorithm of PCG is designed by a technical artist" | "AIGC uses data to learn a distribution of data to generate that data" |
| Cost | "can generally run on a personal computer" | "AIGC is generally more expensive" |
| Interactive | "PCG can be interactive" | usually not in real time |
| Same thing? | "AI-generated content is NOT PCG" | |

### 13.3 References (slide 72)

- Sebastian Lague, "2D Curve Editor (E06: road mesh)": the source of the road example.
- Ryan Geiss (Nvidia), "Generating Complex Procedural Terrains Using the GPU", GPU Gems 3: the source of the marching-cubes density code.
- A GDC 2017 talk marked "Must watch!". The screenshot shows its slide "Additive methods": **Tiles, Grammars, Distribution, Parametric, Interpretive, Simulations**.

These six words map well onto this lecture (the mapping is mine): Tiles = modules and WFC; Grammars = dungeon grammar and L-systems; Distribution = placing trees and room objects; Parametric = noise controlled by frequency and amplitude; Interpretive = turning data into another form, such as a curve into a road or density into a mesh; Simulations = hydraulic erosion.

---

## Part 14 — Unity's Terrain tool (Lab W4)

> **In plain words.** This is Unity's Terrain tool, where you paint hills and textures by hand. It shows what the code in the exam does automatically. Raising the ground becomes moving vertices by noise, and painting becomes colouring by height.
>
> **Words in this part.** *Terrain* = a Unity object that is a grid mesh driven by a height map. *Height map* = a grid with one height per (x, z). *Brush* = the tool shape that paints on the terrain. *Terrain layer* = one texture that can be painted on the terrain. *Set Height* = a tool that raises the whole terrain to one height. *Animation Clip* = a saved animation. *OnTriggerEnter* = Unity function called when an object enters a zone. *moveVertex, colorVertex* = assumed helpers that move or colour one vertex.

This lab builds a terrain **by hand**. It is the manual counterpart of PCG, and it shows what a smooth terrain is made of: a height map, texture layers, and scattered trees and grass.

| Step | What you do (lab pages) | What it is underneath |
|---|---|---|
| Create | GameObject → 3D Object → Terrain (p5) | A grid mesh driven by a height map. |
| Raise | Paint Terrain → "Raise or Lower Terrain", left-click drags up hills; choose a brush (p6–8) | Adds to the height map under the brush. |
| Lower | Hold Shift and click to dig valleys (p9) | Subtracts from the height map. |
| Paint texture | "Paint Texture" → Edit Terrain Layers → Add Layer (dirt first, then others) (p11–15) | Each layer is a texture; painting sets how much of each layer shows at each point. |
| Trees | Tree button → Edit Trees → Add Tree, then paint (p16–18) | Tree instances scattered under the brush. |
| Grass | Flower button → Edit Details → Add Grass Texture, then paint (p19–22) | Dense small details. |

Lab question (p9): "there seems to be a flat plane preventing you from going further downward. Why? How can we fix it?" The answer is not on the slide. Standard Unity behaviour: heights are stored from 0 upward and a new terrain is at 0 everywhere, so there is nothing to subtract. Fix: first raise the whole terrain with "Set Height", then dig.

The second half of the lab (p23–28) adds a character and a treasure chest with an **Animation Clip**: create a clip, add the `Animation` component, animate the rotation of the lid's anchor with curves, and play it in `OnTriggerEnter` when the object named "Link" touches the chest. That belongs to the animation lecture.

Link to the exam: the 126×126 question is this lab done by code. "Raise" becomes `moveVertex` with a noise height, and "Paint Texture" becomes `colorVertex` chosen by height.

---

## How this gets examined

The answer book wants three things for a pseudo-code question: **clean commented pseudo-code, a text explanation, and where it helps a small drawing.** State your assumed helpers at the top. The marking scheme is not published; the "likely marks" tables below are my estimate of where the marks sit, based on what the question asks for.

### Model answer 1 — Name the noise used in class for terrain generation (1 mark)

> **Perlin noise.**

It is a gradient noise: coherent, so nearby points get similar heights. Commonly used variants were accepted, so layered (fractal) Perlin noise, simplex noise and value noise are also safe. Do not write "random" or "white noise".

### Model answer 2 — Voxel chunk with rock, dirt and grass layers (8 marks) ★★

*Question in short: a picture shows a voxel terrain chunk with a rock layer at the bottom, a dirt layer above it and grass on top. Explain with pseudo-code how to generate it. Helpers that generate blocks or noise may be assumed, e.g. `AddVoxel(..., "grass")`.*

**Answer A (minimum that should get the marks).**

```
// Helpers assumed:
//   Noise(x, z)               smooth Perlin noise, returns 0..1
//   AddVoxel(x, y, z, type)   adds one cube of that type to the chunk's mesh

SIZE = 16                      // the chunk is SIZE x SIZE x SIZE voxels
FREQ = 0.05                    // small number = wide, gentle hills

for x = 0 to SIZE-1:
    for z = 0 to SIZE-1:
        // one lookup per column: the height depends on x and z, not on y
        rockTop = 8 * Noise(x * FREQ,       z * FREQ)           // top of the rock layer, 0..8
        dirt    = 4 * Noise(x * FREQ + 100, z * FREQ + 100)     // dirt thickness, 0..4 (offset = different pattern)

        for y = 0 to SIZE-1:
            if      y <= rockTop:             AddVoxel(x, y, z, "rock")
            else if y <= rockTop + dirt:      AddVoxel(x, y, z, "dirt")
            else if y <= rockTop + dirt + 1:  AddVoxel(x, y, z, "grass")     // one block of grass on top
            // otherwise the voxel is air: add nothing
```

**Explanation to write under it.**

1. The chunk is a 3D grid. I visit every column (x, z) and then every height y in that column.
2. For each column I sample Perlin noise with the column's x and z. Perlin noise is smooth, so neighbouring columns get similar heights and the terrain forms hills instead of random spikes.
3. Multiplying the coordinate by a small frequency stretches the hills. Multiplying the result by an amplitude turns 0..1 into a height in blocks.
4. A second noise lookup with an offset gives the dirt thickness. The offset makes it a different pattern, so the dirt layer is not just a copy of the rock shape.
5. Then each voxel's type follows from its height: at or below the rock top it is rock; above that, within the dirt thickness, it is dirt; the next single block is grass; everything higher is air and is skipped.

**Illustration (side view of the chunk).**

```
 y
 ↑        ░░░░                      ░░░░░░
 │    ░░░░▒▒▒▒░░░░              ░░░░▒▒▒▒▒▒░░░░        ░ grass : 1 block on top
 │ ░░░▒▒▒▒▒▒▒▒▒▒▒▒░░░░░░░░░░░░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░      ▒ dirt  : thickness from noise 2
 │ ▒▒▒▒▒▒████████▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒████████▒▒▒▒▒      █ rock  : height from noise 1
 │ ██████████████████▒▒▒▒▒▒▒▒██████████████████
 │ ████████████████████████████████████████████
 └────────────────────────────────────────────→ x
```

**Answer B (fuller: octaves, seed, world coordinates, two passes).**

```
function LayeredNoise(x, z, offset):                  // fractal Perlin noise, returns 0..1
    value = 0;  total = 0;  amp = 1;  freq = BASE_FREQ
    repeat OCTAVES times:                             // e.g. 4 layers
        value += amp * PerlinNoise(x * freq + SEED + offset, z * freq + SEED + offset)
        total += amp
        amp  *= 0.5                                   // persistence: next layer half as tall
        freq *= 2                                     // lacunarity: next layer twice as fine
    return value / total

function GenerateChunk(origin):                       // origin = world position of the chunk's corner
    for x = 0 to SIZE-1:
        for z = 0 to SIZE-1:
            wx = origin.x + x;  wz = origin.z + z     // world coordinates: neighbouring chunks join up
            rockTop = ROCK_MAX * LayeredNoise(wx, wz, 0)
            dirt    = DIRT_MAX * LayeredNoise(wx, wz, 100)
            for y = 0 to SIZE-1:
                wy = origin.y + y
                if      wy <= rockTop:             blocks[x][y][z] = ROCK
                else if wy <= rockTop + dirt:      blocks[x][y][z] = DIRT
                else if wy <= rockTop + dirt + 1:  blocks[x][y][z] = GRASS
                else:                              blocks[x][y][z] = AIR

    for each (x, y, z) in the chunk:                  // second pass: data → mesh
        if blocks[x][y][z] != AIR:
            AddVoxel(x, y, z, blocks[x][y][z])        // better: add only the faces that touch AIR
    RecalculateNormals()
```

Extra points this version shows: macro and micro detail from octaves; a seed so the world can be regenerated or changed; world coordinates so chunks tile without seams; block data kept apart from the mesh so the terrain can be edited later.

| Element of the answer | Likely marks |
|---|---|
| Loops over the chunk's x, z and y | 1 |
| Height from noise sampled with x and z (naming Perlin) | 2 |
| Frequency on the input, amplitude on the output | 1 |
| A second noise or offset for the dirt layer | 1 |
| Comparing y with the heights: rock below, dirt above it, grass as the top block | 2 |
| Air is skipped; clear explanation in words | 1 |

### Model answer 3 — How to generate trees on top of the terrain (2 marks)

```
// inside the column loop, at the moment the grass block at height y is added:
density = Noise(x * FREQ + 10000, z * FREQ + 10000)       // a separate noise map: where forests are
if density > Random(0.75, 1.0):                           // only in dense areas, with some randomness
    tree = Instantiate(treePrefab)
    tree.position = (x + 0.5, y + 1, z + 0.5)             // centred on top of the grass block
    tree.scale    = Random(0.35, 0.5)                     // vary the size
    tree.rotateY(Random(0, 360))                          // vary the facing
```

In words: trees are prefabs placed only on grass blocks, one block above the surface. A separate noise map compared with a random threshold decides which grass blocks get one.

### Model answer 4 — How to place trees so the distribution feels natural (2 marks)

Do not place trees with plain uniform random numbers (even "salt and pepper") or on a regular grid (looks planted). Instead:

1. Use a **low-frequency noise map as tree density** and place a tree only where `noise > random threshold`. Because the noise is smooth, trees gather into forests with clearings between them, and the random threshold gives the forest a soft, thinning edge.
2. Add **rules and variation**: only on grass (not on rock, ice or steep slopes), keep a minimum distance between trees, and give each tree a random model, scale and rotation.

```
 uniform random          noise density + random threshold
 .  .   . .  .            . ..
  .   .    .  .          .....   .           .
 .  .   .   .            ......              ..
   .  .   .   .           ...             . ....
```

(Extra, beyond the slides: "Poisson disk sampling" is the name for random points that are never closer than a minimum distance. Mentioning a minimum distance is enough.)

### Model answer 5 — The generated cube's lighting looks strange: why, and the fix (2 marks) ★

**Why.** The cube was built with only 8 vertices, shared by all six faces. A vertex can hold only one normal. So each corner's normal is the average of its three faces, the diagonal (0.577, 0.577, 0.577), which is not perpendicular to any face. Lighting is interpolated between these normals across each face, so the faces are shaded like a rounded surface: soft gradients, no crisp edges.

**Fix.** Do not share vertices across faces. Give each face its own 4 vertices (24 in total) and set each one's normal to that face's normal (or build it that way and recalculate normals). Then every face is lit evenly and the edges are sharp.

```
 shared corner (wrong)                    split corner (right)

          ↗ one averaged normal                    ↑
 ─────────●                               ─────────●    top-face vertex, normal up
          │                                        ●→   side-face vertex, normal sideways
          │                                        │
                                          two vertices at the same position
```

If the picture instead shows faces missing or see-through, the cause is the winding order (triangles listed counter-clockwise in Unity face inward); reverse the index order.

### Model answer 6 — Smooth terrain with sand, grass, rock and ice by height (8 marks) ★★

*Question in short: a picture shows a smooth terrain coloured in layers by height: sand lowest, then grass, rock, and ice on the peaks. Present pseudo-code that generates it, then explain it in text. You may assume a grid mesh of 126×126 vertices already exists and helpers that colour or move a vertex, e.g. `colorVertex(v, "green")`.*

**Answer A (minimum that should get the marks).**

```
// Given:   grid[i][j], a flat grid mesh of 126 x 126 vertices
// Helpers: PerlinNoise(x, y)  returns 0..1
//          moveVertex(v, offset)        colorVertex(v, colour)

MAX_H = 20            // height of the tallest peak
FREQ  = 0.03          // 126 * 0.03 ≈ 4 noise cells across the map: a few hills

for i = 0 to 125:
    for j = 0 to 125:
        v = grid[i][j]
        n = PerlinNoise(i * FREQ, j * FREQ)          // 0..1, smooth: neighbours get similar values
        moveVertex(v, (0, n * MAX_H, 0))              // raise the vertex along y

        if      n < 0.25:  colorVertex(v, "yellow")  // sand  (lowest)
        else if n < 0.55:  colorVertex(v, "green")   // grass
        else if n < 0.80:  colorVertex(v, "grey")    // rock
        else:              colorVertex(v, "white")   // ice   (highest)
```

**Explanation to write under it.**

1. I loop over all 126 × 126 vertices of the grid.
2. For each vertex I sample Perlin noise at its grid position. Perlin noise is coherent, so the heights change gradually and the surface is smooth.
3. The frequency controls how wide the hills are; MAX_H is the amplitude and turns the 0..1 value into a height. I move the vertex up by that height. The grid's triangles stay as they are, so the flat sheet becomes hills.
4. The same noise value is the vertex's relative height, so I compare it with three thresholds to pick the colour: below 0.25 sand, up to 0.55 grass, up to 0.80 rock, above that ice.

Check with MAX_H = 20: n = 0.15 → height 3, sand; n = 0.40 → 8, grass; n = 0.70 → 14, rock; n = 0.90 → 18, ice.

**Illustration (side view).**

```
 n (height)
 1.00 ┤                  ╱╲                         white   ICE     n ≥ 0.80
 0.80 ┤- - - - - - - - -╱- ╲- - - - - - - - - -
      │                ╱    ╲         ╱╲            grey    ROCK    0.55 ≤ n < 0.80
 0.55 ┤- - - - - - - -╱- - - ╲- - - -╱- ╲- - -
      │          ╱╲  ╱        ╲     ╱    ╲          green   GRASS   0.25 ≤ n < 0.55
 0.25 ┤- - - - -╱- ╲╱- - - - - ╲- -╱- - - ╲- -
      │   _____╱                ╲_╱        ╲__      yellow  SAND    n < 0.25
 0.00 └──────────────────────────────────────────→ x
```

**Answer B (fuller: octaves and softer biome borders).**

```
function Height01(x, z):                              // layered (fractal) Perlin noise, returns 0..1
    value = 0;  total = 0;  amp = 1;  freq = 0.02
    for o = 1 to 4:                                   // 4 octaves
        value += amp * PerlinNoise(x * freq + SEED, z * freq + SEED)
        total += amp
        amp  *= 0.5                                   // persistence
        freq *= 2                                     // lacunarity
    return value / total                              // divide by 1 + 0.5 + 0.25 + 0.125 = 1.875

for i = 0 to 125:
    for j = 0 to 125:
        v = grid[i][j]
        n = Height01(i, j)
        moveVertex(v, (0, n * MAX_H, 0))

        b = n + 0.05 * (PerlinNoise(i * 0.2 + 500, j * 0.2 + 500) - 0.5)    // wobble the borders slightly
        if      b < 0.25:  colorVertex(v, "yellow")  // sand
        else if b < 0.55:  colorVertex(v, "green")   // grass
        else if b < 0.80:  colorVertex(v, "grey")    // rock
        else:              colorVertex(v, "white")   // ice

recalculateNormals(mesh)                              // vertices are shared, so the shading is smooth
```

What the fuller version adds: octaves give large mountains with small bumps on them; the seed changes the map; the small extra noise on the thresholds stops the colour borders from being perfectly level lines; recalculating normals after moving vertices makes the lighting follow the new shape. Here shared vertices are wanted, the opposite of the cube case.

(Extra, beyond the slides: height thresholds are the simplest biome rule. A game can add a second low-frequency noise map, such as moisture or temperature, and choose the biome from height and that value together, for example desert where it is low and dry, forest where it is low and wet.)

| Element of the answer | Likely marks |
|---|---|
| Loop over every vertex of the 126×126 grid | 1 |
| Noise (Perlin) sampled from the vertex's grid position, with a frequency | 2 |
| Moving the vertex up by noise × maximum height | 1 |
| Height thresholds giving sand, grass, rock, ice in that order | 2 |
| Explanation in text: why noise is smooth, what each parameter does | 2 |

### Model answer 7 — Road mesh along a Bezier curve (part of the Cities: Skylines question)

*Question in short: the road follows a Bezier curve. Give the vertices of one segment, its triangles in a stated winding order, the normals, and UVs taken from a texture atlas.* The curve maths is in the curves lecture; the mesh steps are from this one. Layout to follow, using the worked numbers of Part 2.3 (segment t = 0.25 to 0.5, half-width 1):

```
1. Centre points:   A = B(0.25) = (0.625, 0, 2.25)        C = B(0.5) = (2, 0, 3)
2. Tangents:        T_A = (0.6, 0, 0.8)                   T_C = (1, 0, 0)        (B′(t) normalised, or numerically with ε = 0.001)
3. Binormals:       b = normal × tangent, normal = (0, 1, 0)
                    b_A = (0.8, 0, −0.6)                  b_C = (0, 0, −1)
4. Vertices:        v0 = A − b_A = (−0.175, 0, 2.85)      v1 = A + b_A = (1.425, 0, 1.65)
                    v2 = C − b_C = (2, 0, 4)              v3 = C + b_C = (2, 0, 2)
5. Triangles:       clockwise (Unity):       (v0, v2, v1), (v1, v2, v3)
                    counter-clockwise:       (v0, v1, v2), (v1, v3, v2)
6. Normals:         (0, 1, 0) for all four (flat road)
7. UVs in the atlas: say the road tile is index 6 of a 4×4 atlas → column 6 % 4 = 2, row 6 / 4 = 1
                    tile covers u 0.5..0.75, v 0.25..0.5
                    v0 (left, start)  → (0.50, 0.25)      v1 (right, start) → (0.75, 0.25)
                    v2 (left, end)    → (0.50, 0.50)      v3 (right, end)   → (0.75, 0.50)
```

Final line to write: the segment is one quad of two triangles; assign the atlas material and the road picture appears on it, running along the direction of travel.

### A note for the "name four techniques from a screenshot" question

That question rejects generic answers. This lecture gives specific names you can attach to things you see: Perlin-noise height map (hills), layered noise with octaves (mountain detail), voxel chunks with a texture atlas (block worlds), marching cubes (smooth caves), Wave Function Collapse (tile-built towns), grammar or graph rewriting (dungeon room order), noise-density placement (forests), mesh generation along a Bezier curve (roads, rails).

---

## Practice pseudo-code questions

### Practice 1 — Add caves to the voxel chunk (6 marks)

*The chunk from model answer 2 has no caves. Extend the pseudo-code so that caves appear under the ground, and explain why the original method cannot produce them. Assume `Noise3D(x, y, z)` returns 0..1.*

```
for x = 0 to SIZE-1:
    for z = 0 to SIZE-1:
        rockTop = 8 * Noise(x * FREQ, z * FREQ)
        dirt    = 4 * Noise(x * FREQ + 100, z * FREQ + 100)
        surface = rockTop + dirt + 1                              // top of this column

        for y = 0 to SIZE-1:
            if y > surface: continue                              // air above the ground

            // 3D noise: one value per voxel, changes with y as well
            c = Noise3D(x * 0.08, y * 0.08, z * 0.08)
            if c > 0.6 and y < surface - 2: continue              // carve a cave, but keep a 2-block roof

            if      y <= rockTop:         AddVoxel(x, y, z, "rock")
            else if y <= rockTop + dirt:  AddVoxel(x, y, z, "dirt")
            else:                         AddVoxel(x, y, z, "grass")
```

Explanation: 2D noise gives one height per column, so everything below that height is solid. A cave is air below the surface, which a height map cannot describe. 3D noise gives a value for every voxel. Where the value is above a threshold the voxel is left empty. Because the noise is smooth, those voxels form connected blobs and tunnels. A higher threshold gives fewer caves; a lower frequency gives bigger ones. The `y < surface − 2` test stops caves from breaking through the grass everywhere.

```
 side view                    ░░░░░░░░░░░░░░░░░░   grass
                              ▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒   dirt
                              ████   ███████████
                              ███      ████  ███   holes where Noise3D > 0.6
                              █████   ████    ██
                              ██████████████████   rock
```

### Practice 2 — Carve a river into the smooth terrain (6 marks)

*The 126×126 terrain from model answer 6 exists. A river follows a cubic Bezier curve with control points P0..P3 in the ground plane. Write pseudo-code that carves and colours the river. Assume `Bezier(P0, P1, P2, P3, t)` returns a point and the helpers `moveVertex` and `colorVertex`.*

```
RIVER_W = 3;  BANK_W = 1.5;  DEPTH = 2

samples = []                                             // 1. sample the centre line of the river
for k = 0 to 100:
    samples.add( Bezier(P0, P1, P2, P3, k / 100) )

for i = 0 to 125:                                        // 2. test every vertex against the line
    for j = 0 to 125:
        v = grid[i][j]
        d = INFINITY
        for each s in samples:
            d = min(d, distanceXZ(v.position, s))        // horizontal distance to the river line

        if d < RIVER_W:
            dig = DEPTH * (1 - d / RIVER_W)              // deepest in the middle, zero at the edge
            moveVertex(v, (0, -dig, 0))
            colorVertex(v, "blue")                       // water
        else if d < RIVER_W + BANK_W:
            colorVertex(v, "yellow")                     // sandy bank
```

Explanation: the curve is turned into 101 points. For each vertex I find its distance to the nearest of those points, ignoring height. Vertices closer than the river width are lowered, more in the middle than at the edge, which gives a rounded river bed, and coloured blue. A thin band outside is coloured sand. Cost: 15,876 vertices × 101 samples ≈ 1.6 million distance tests, done once at generation time. A road works the same way: instead of lowering, set each nearby vertex to the curve's own height (flatten) and colour it grey.

### Practice 3 — Generate a dungeon layout (6 marks)

*Using the grammar on slide 63, write pseudo-code that generates a dungeon and lays its rooms out on a grid so that no two rooms overlap and each room has a door to the previous one.*

```
rules = {
  "<Dungeon>":  [ ["Entrance", "<Rooms>", "<Boss>", "<Treasure>"] ],
  "<Rooms>":    [ ["<Room>"], ["<Room>", "<Rooms>"] ],
  "<Room>":     [ ["Enemy"], ["Shop"], ["Trap"], ["Ambush"] ],
  "<Treasure>": [ ["Rare"], ["Gold"], [] ],               // [] = null
  "<Boss>":     [ ["Dragon"], ["Giant"], [] ]
}

function Expand(symbol):                                  // 1. grammar → list of rooms
    if symbol not in rules: return [symbol]               // final content
    option = RandomChoice(rules[symbol])
    result = []
    for each s in option: result += Expand(s)
    return result

rooms = Expand("<Dungeon>")                               // e.g. Entrance, Enemy, Trap, Shop, Dragon, Gold

pos  = (0, 0)                                             // 2. lay the rooms out on a grid
used = { pos }
PlaceRoom(rooms[0], pos)
for k = 1 to length(rooms) - 1:
    free = [ pos + d  for d in (1,0), (-1,0), (0,1), (0,-1)  if pos + d not in used ]
    if free is empty: restart the layout                  // walked into a dead end
    next = RandomChoice(free)                             // a random free neighbour cell
    PlaceRoom(rooms[k], next)
    AddDoor(pos, next)                                    // connect to the previous room
    used.add(next)
    pos = next

for each room: populate it by rules                       // 3. e.g. chest against a wall, enemies away from the door
```

Explanation: the grammar fixes the structure (entrance first, at least one room, then boss, then treasure) and randomises the rest. The recursive rule `<Rooms> := <Room> <Rooms>` makes the length random. The layout step walks over a grid, always stepping to a free neighbouring cell, so rooms never overlap and consecutive rooms are joined by a door. For a branching dungeon, use graph rewriting and the spring layout from slide 65 instead.

---

## Common mistakes

1. **Using plain random numbers for height.** `Random()` per column gives spikes. Terrain needs coherent noise (Perlin).
2. **Sampling the height noise with y.** For a height map the noise input is (x, z). y is only compared with the result. (3D noise with y is for caves and density fields.)
3. **Feeding whole-number coordinates into Perlin noise.** Without a frequency such as 0.05 the result is the same everywhere and the terrain is flat.
4. **Using a chunk's local coordinates.** Every chunk would look identical and borders would not match. Add the chunk's world position first.
5. **The same noise lookup for two layers.** Without a different offset or seed the dirt thickness copies the rock height.
6. **Swapping persistence and lacunarity.** Persistence scales the **amplitude** (below 1). Lacunarity scales the **frequency** (above 1).
7. **"A cube has 8 vertices."** It has 8 corners. A flat-shaded cube needs 24 vertices. Sharing vertices across faces averages the normals and the lighting looks blobby.
8. **Wrong winding order.** In Unity a front face is clockwise. Counter-clockwise triangles are invisible from the front.
9. **Reversing the cross product.** The slide's formula is binormal = normal × tangent. Tangent × normal points the other way (left).
10. **UV by segment number instead of by distance.** Segments of different length then stretch the texture. Use cumulative length × ratio.
11. **Atlas errors.** Forgetting to divide by the atlas size, or counting tile rows from the top. The lab counts from the bottom-left, and row = index / 4 with integer division.
12. **Truncating instead of flooring chunk coordinates.** −0.35 must become chunk −1, not 0.
13. **Calling AIGC a type of PCG.** The slide says it is not.
14. **WFC without propagation or with a random next cell.** After fixing a cell you must update the neighbours' potential states, and the next cell is the one with the fewest left.
15. **Inverse LERP upside down.** It is t = (value − a) / (b − a), then position = A + t·(B − A).
16. **Grass as a thick layer.** In the lab grass is exactly one block: the `+ 1` in the third condition.
17. **Trees at the block's own height or scattered uniformly.** Place them one block above a grass block, and use a noise density map so they cluster.
18. **Pseudo-code with no comments and no text.** The question says "explain". Comment each line and add four or five sentences.
19. **Mixing up value noise and Perlin noise.** Value noise interpolates random values at grid points. Perlin noise interpolates dot products with random gradient vectors.

---

## Check yourself

**Questions**

1. (MCQ) According to the lecture, which statement is correct?
   A. AIGC is one kind of PCG. B. PCG learns a distribution from data. C. PCG is an algorithm designed by a technical artist and can run interactively on a personal computer. D. AIGC is generally cheaper than PCG.
2. (MCQ) A flat-shaded cube exported as a .ply file with normals and UVs has how many vertices? A. 6 B. 8 C. 14 D. 24
3. (Short) Why does `cube_smooth.ply` have 14 vertices while `cube_smooth_no_uv.ply` has 8?
4. (Calc) Normal = (0, 1, 0), tangent = (1, 0, 0). Compute the binormal with the slide's formula.
5. (Calc) A road strip is built from 11 samples along a curve. How many vertices and triangles does it have?
6. (Calc) Cumulative UV: three road segments have lengths 1.5, 2.0 and 1.0. The ratio is 0.4 per unit. Give v at the four cross-sections.
7. (Calc) 4×4 atlas, tile index 6, lab numbering. What UV does the face corner (1, 0) get?
8. (Short) How many vertices does the lab's `AddVoxel` add for one voxel, and why does `RecalculateNormals()` then give flat shading?
9. (Calc) The player is at (−12.5, 3, 47) and chunkSize is 10. Which chunk is the player in, and what is that chunk's world position?
10. (Calc) Bilinear interpolation: f(Q11) = 1, f(Q21) = 3, f(Q12) = 5, f(Q22) = 7, tx = 0.5, ty = 0.25. Find P.
11. (MCQ) Increasing the **frequency** of a noise layer makes the terrain: A. taller B. bumpier, with features closer together C. shift sideways D. smoother and wider
12. (Calc) Amplitude 8, frequency 0.1, persistence 0.5, lacunarity 2, 3 octaves. List the amplitude and frequency of each octave and the largest possible total.
13. (Short) In the lab, why is the second noise call given the offset `Vector2.one * 100`?
14. (Calc) The tree-density noise at a grass block is 0.85 and `treeProb` = (0.75, 1). What is the chance that a tree is placed?
15. (Calc) Marching cubes: an edge has densities −1 and 4 at its ends. Where is the surface for surface level 0? For surface level 1?
16. (MCQ) All 8 corners of a marching-cubes cell have positive density. The cell produces: A. 12 triangles B. a full cube C. no triangles D. one quad
17. (Short) In Wave Function Collapse, which cell is filled next, and why?
18. (Short) With the dungeon grammar on slide 63, is "Entrance Dragon Gold" a valid dungeon? Is "Entrance Shop"?
19. (Short) Name the three ways to populate a room from slide 68.
20. (Short) Why can a height-map terrain never contain a cave, and what does the lecture offer instead?

**Answers**

1. **C.** Slide 71: "AI-generated content is NOT PCG"; AIGC learns from data and "is generally more expensive"; PCG "can be interactive and can generally run on a personal computer".
2. **D, 24.** Each of the 8 corners needs 3 different normals, one per face it touches (slide 18, `element vertex 24`).
3. With smooth normals each corner has one normal, so normals no longer force duplicates. UVs still do: where the texture is cut, a corner needs different UVs on different faces, giving 14 records. Without UVs nothing differs, so the 8 corners are enough.
4. binormal = normal × tangent = (1·0 − 0·0, 0·1 − 0·0, 0·0 − 1·1) = **(0, 0, −1)**. Travelling along +x in Unity, right is −z.
5. 2 per sample = **22 vertices**; 10 segments × 2 = **20 triangles**.
6. Cumulative distances 0, 1.5, 3.5, 4.5 → **v = 0, 0.6, 1.4, 1.8**.
7. Column = 6 % 4 = 2, row = 6 / 4 = 1. uv = (1/4 + 2/4, 0/4 + 1/4) = **(0.75, 0.25)**.
8. **36** (6 faces × 6 triangle corners). No vertex is shared between triangles of different faces, so each vertex's normal is computed from its own face only and equals the face normal.
9. Divide by 10: (−1.25, 0.3, 4.7). Floor: **chunk (−2, 0, 4)**. World position = chunk × 10 = **(−20, 0, 40)**.
10. R1 = 0.5·1 + 0.5·3 = 2. R2 = 0.5·5 + 0.5·7 = 6. P = 0.75·2 + 0.25·6 = **3**.
11. **B.** Frequency multiplies the input, so the noise changes faster across space. Amplitude makes it taller; the seed shifts it.
12. Octave 1: amplitude 8, frequency 0.1. Octave 2: 4, 0.2. Octave 3: 2, 0.4. Largest total = 8 + 4 + 2 = **14**.
13. To read a different part of the noise field. Otherwise it would return the same value as the rock height, and the dirt thickness would not vary independently of the rock.
14. The threshold is uniform between 0.75 and 1. Chance = (0.85 − 0.75) / (1 − 0.75) = **0.4 = 40 %**.
15. Level 0: t = (0 − (−1)) / (4 − (−1)) = **0.2**, one fifth of the way from the −1 end. Level 1: t = (1 − (−1)) / 5 = **0.4**.
16. **C.** "If all density values are all positive or negative, then the voxel has no triangles" (slide 43). The cell is entirely inside the ground.
17. The cell with the least number of potential states (slide 58, step 3). It is the most constrained, so filling it first makes it least likely that some cell ends up with no valid state.
18. "Entrance Dragon Gold" is **not valid**: `<Rooms>` must produce at least one room. "Entrance Shop" **is valid**: one room, and both `<Boss>` and `<Treasure>` chose null.
19. Random placement; rule-based placement (centre, against wall, near door, corners, minimum distance); template (a predefined type of room).
20. A height map stores one height per (x, z), so everything below that height is solid. A cave needs air under ground. The lecture's answer is a 3D density field turned into a mesh with marching cubes (slides 43–49).

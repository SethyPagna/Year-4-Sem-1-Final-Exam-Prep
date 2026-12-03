# Mock Exam B

> Same format as the 2025-26 paper: 3 hours, Section A 10 multiple-choice questions (20%), Section B 8 long questions (80%). This mock deliberately uses the material **not yet examined** in Dr Sin's papers (Game AI, game physics, wave function collapse, the toon shader, a visibility failure on the y-axis), so that nothing on the day is new. All answers were checked with Python.
> **How to sit it:** 3 hours, closed book, calculator in degree mode. Mark yourself with Part 2.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

Conventions for the whole paper: left-handed coordinate system like Unity (x right, y up, z forward). The reference matrices S, T, Rx, Ry, Rz, the projection matrix P and the quaternion formulas are the same as printed at the top of Mock Exam A.

Also given:

```
B(t)  = (1 − t)³P0 + 3(1 − t)²t·P1 + 3(1 − t)t²·P2 + t³P3
B′(t) = 3(1 − t)²(P1 − P0) + 6(1 − t)t(P2 − P1) + 3t²(P3 − P2)
c = a × b = (a_y·b_z − a_z·b_y,  a_z·b_x − a_x·b_z,  a_x·b_y − a_y·b_x)
Δp = v·Δt + ½·a·Δt²        g = 9.8 m/s²
```

---

# Part 1 — Question paper

## Section A. Multiple choice (20%, 2 marks each)

**1.** Which pair is correct for the default triangle winding order?

- A. Unity clockwise, Unreal clockwise
- B. Unity clockwise, Unreal counter-clockwise
- C. Unity counter-clockwise, Unreal clockwise
- D. Both counter-clockwise

**2.** Compared with forward rendering, deferred rendering

- A. Uses less memory and handles transparent objects more easily
- B. Shades every fragment before the depth test
- C. Handles many lights better but needs more memory for extra buffers
- D. Cannot be used with rasterization

**3.** A blend shape stores, for each vertex,

- A. A weight for every joint of the skeleton
- B. The difference between a sculpted pose and the neutral mesh
- C. A UV coordinate in a texture atlas
- D. A signed distance to the surface

**4.** Which statement about noise is correct?

- A. Value noise assigns a random gradient vector to each grid vertex
- B. Perlin noise is a gradient noise and can be used in 2D, 3D and even 4D
- C. Raw random values per vertex give natural terrain without interpolation
- D. Lacunarity is the height of the first octave

**5.** To rotate a point p with a unit quaternion q, we compute

- A. p′ = q p
- B. p′ = q p q\*
- C. p′ = q\* q p
- D. p′ = p q

**6.** The A\* algorithm is guaranteed to return the shortest path when

- A. The heuristic cost is always higher than the actual remaining cost
- B. The heuristic cost is never higher than the actual remaining cost
- C. The map is a navigation mesh
- D. Diagonal moves are not allowed

**7.** In Unity, physics-related API calls should be placed in `FixedUpdate()` because

- A. It runs once per rendered frame, so it is the fastest
- B. The engine runs the physics in fixed, smaller time steps, which limits the error that accumulates in Euler-style integration
- C. It is the only function that can read input
- D. It disables collision detection

**8.** For a signed distance function, SDF(x) < 0 means that the point x is

- A. Outside the surface
- B. Exactly on the surface
- C. Inside the surface
- D. Behind the camera

**9.** According to the lecture, which prototype is most useful for exploring **gameplay** quickly?

- A. An evolutionary prototype
- B. A throwaway prototype
- C. The final design bible
- D. A lightmap bake

**10.** In Shovel Knight, "pay gold to skip a checkpoint" did not work, so the designers changed it to "skip a checkpoint and you are rewarded with gold". Which problem-solving method is this?

- A. Double or cut in half
- B. Identify the constraints
- C. Flipping the design
- D. Study player behaviours

## Section B. Long questions (80%)

### Question 11. Curves and mesh generation (14 marks)

A road in a city-building game follows a cubic Bezier curve on flat ground (the x-z plane) with control points Q0 = (0, 0, 0), Q1 = (0, 0, 4), Q2 = (4, 0, 4), Q3 = (8, 0, 4). The road is generated as **4 segments** and is **2 units wide**.

a) [3 marks] Calculate the centre point of the road at t = 0.25.

b) [5 marks] Calculate the four vertices of the **first** road segment (from t = 0 to t = 0.25). Use the derivative B′(t) for the tangent and the cross product for the sideways direction. State which vertex is on which side.

c) [3 marks] The cumulative lengths of the road at t = 0, 0.25, 0.5, 0.75, 1 are 0, 2.41, 4.58, 7.18 and 10.12. The road texture should repeat every 4 world units along the road. Give the UV coordinates of the left-edge and right-edge vertices at each of the five samples, and explain why v should not simply be t.

d) [3 marks] The same code is reused for a roller coaster with a vertical loop, and the track comes out twisted and flat in places. Explain why, and how to fix it.

### Question 12. Rotation about an arbitrary axis (8 marks)

a) [4 marks] Using a quaternion, rotate the point p = (2, 1, 0) by 180° about the line that passes through r_o = (1, 1, 0) with direction r_d = (0, 0, 1). Show the steps.

b) [4 marks] Describe the steps needed to rotate a point about an arbitrary line using only translation and the rotation matrices Rx, Ry, Rz. State one reason why the quaternion method is preferred.

### Question 13. Procedural content generation (10 marks)

a) [6 marks] Explain how **wave function collapse** generates content. Present the procedure as pseudo-code, then walk through a small example: a row of four cells, three tile types Sea (S), Coast (C) and Land (L), with the rule that Sea may only touch Sea or Coast, Land may only touch Land or Coast, and Coast may touch anything. The first step collapses the second cell to Land.

b) [2 marks] In marching cubes, what does the density value at each voxel corner decide, and when does a voxel produce no triangles?

c) [2 marks] Give two differences between procedural content generation (PCG) and AI-generated content (AIGC).

### Question 14. Rendering (17 marks)

A vertex v = (1, 2, 0.5) is in the virtual world. Transformations are applied in this order: (1) move by (0, 1, 2); (2) rotate clockwise about the x-axis by 40°; (3) scale by (1.5, 1.5, 1.5). A camera is rotated clockwise about the z-axis by 30° and moved by (1, −4, −3). The camera has a horizontal field of view of 60°, clipping planes at 0.5 and 40, and the screen is 1280 × 720.

Show the steps, using homogeneous matrices and vectors where applicable.

a) [4 marks] Calculate the vertex in world space v_w.
b) [4 marks] Calculate the vertex in view space v_e.
c) [5 marks] Calculate the NDC of the vertex v_NDC after projection.
d) [2 marks] Calculate the pixel coordinate p.
e) [2 marks] Explain whether the vertex is seeable. If not, how can it be made seeable without moving the vertex or the camera?

### Question 15. Shader (5 marks)

a) [3 marks] Explain how a toon (cel) shader produces (i) the black outline and (ii) the cartoon-style lighting.

b) [2 marks] Why can sorting transparent objects by distance not always give a correct image, and what does depth peeling do instead?

### Question 16. Game design analysis (10 marks)

a) [5 marks] In your own words, explain loss aversion and framing, and give one example of how each is used in game design.

b) [5 marks] A game has a hunger mechanic: a meter drops over time and the character dies unless the player finds food. Using the MDA framework, explain why this mechanic could be good in a zombie survival game and bad in a relaxing farming game.

### Question 17. Game AI (8 marks)

An enemy must walk from S to G on the grid below. It can move up, down, left or right (cost 1 per move). `#` cells are walls. Coordinates are (x, y) with S = (0, 0) and G = (3, 3).

```
 y
 3 | .  .  .  G
 2 | #  #  .  .
 1 | .  .  .  #
 0 | S  .  .  .
   +------------ x
     0  1  2  3
```

a) [6 marks] Run the A\* algorithm with the Manhattan distance as the heuristic. Show g, h and f for the nodes you add and the order in which nodes are expanded. Give the final path and its cost.

b) [2 marks] How would Dijkstra's algorithm behave differently on this map, and under what condition can A\* return a path that is not the shortest?

### Question 18. Game physics (8 marks)

a) [4 marks] In a 2D platformer a character runs off a ledge 5 m above the ground at 6 m/s without jumping. How far from the ledge does it land? If instead it jumps at the edge with an upward velocity of 4 m/s (same horizontal speed), how far does it land?

b) [2 marks] Box A has minimum corner (1, 2, 0) and maximum corner (4, 5, 3). Box B has minimum corner (3, 4, 2) and maximum corner (6, 7, 5). Box C has minimum corner (5, 0, 0) and maximum corner (7, 1, 1). Do A and B collide? Do A and C collide? Show the test.

c) [2 marks] Explain what tunnelling is and give two ways to prevent it.

---

# Part 2 — Solutions and marking guide

## Section A

| Q | Answer | Why |
|---|---|---|
| 1 | **B** | Unity uses clockwise winding, Unreal counter-clockwise. Lecture 3 slide 53. |
| 2 | **C** | Deferred finds the visible fragments first and shades once per pixel, so many lights are cheap; it needs more buffers and struggles with transparency. B describes forward. Lecture 3 slide 124. |
| 3 | **B** | D_i = P_i − N, and M = N + Σ w_i·D_i. A describes skinning weights. Lecture 2 slides 24 to 26. |
| 4 | **B** | Perlin is gradient noise in 2D, 3D, 4D. A describes Perlin, not value noise; raw random values look unnatural; lacunarity scales frequency. Lecture 6 slides 28 to 35. |
| 5 | **B** | The "sandwich": p′ = q p q\*. Lecture 8 slides 43 to 44. |
| 6 | **B** | A\* only guarantees the shortest path if the heuristic cost is always lower than (never above) the actual cost. Lecture 9 slide 76. |
| 7 | **B** | Smaller fixed steps reduce error creep; Unity runs several physics steps per frame. Lecture 10 slide 26. |
| 8 | **C** | Negative inside, zero on the surface, positive outside. Lecture 11 slide 76. |
| 9 | **B** | Throwaway is useful for gameplay, evolutionary for technical work. Lecture 1 slide 26. |
| 10 | **C** | The reward was flipped so novices keep their checkpoints and experts earn gold. Lecture 4 slides 79 to 80. |

## Question 11

### a) [3 marks]

```
t = 0.25:  weights (1−t)³ = 0.421875,  3(1−t)²t = 0.421875,  3(1−t)t² = 0.140625,  t³ = 0.015625   (1 mark)
x = 0.421875·0 + 0.421875·0 + 0.140625·4 + 0.015625·8 = 0.5625 + 0.125 = 0.6875
y = 0
z = 0.421875·0 + 0.421875·4 + 0.140625·4 + 0.015625·4 = 1.6875 + 0.5625 + 0.0625 = 2.3125        (1 mark)

B(0.25) = (0.6875, 0, 2.3125)                                                                     (1 mark)
```

### b) [5 marks]

Sideways direction, as in the lecture: binormal = normal × tangent with normal = (0, 1, 0). For a tangent (t_x, 0, t_z) this gives (t_z, 0, −t_x), which is the road's **right** side in Unity's left-handed system. Half the width is 1.

```
t = 0
  B(0)  = (0, 0, 0)
  B′(0) = 3(Q1 − Q0) = (0, 0, 12)        tangent = (0, 0, 1)
  binormal = (1, 0, 0)
  v0 (left)  = B − 1·binormal = (−1, 0, 0)
  v1 (right) = B + 1·binormal = ( 1, 0, 0)                                    (2 marks)

t = 0.25
  B(0.25)  = (0.6875, 0, 2.3125)
  B′(0.25) = 3(0.5625)(0, 0, 4) + 6(0.1875)(4, 0, 0) + 3(0.0625)(4, 0, 0)
           = (0, 0, 6.75) + (4.5, 0, 0) + (0.75, 0, 0) = (5.25, 0, 6.75)
  |B′| = √(5.25² + 6.75²) = 8.5513        tangent = (0.6139, 0, 0.7894)
  binormal = (0.7894, 0, −0.6139)
  v2 (left)  = (0.6875 − 0.7894, 0, 2.3125 + 0.6139) = (−0.1019, 0, 2.9264)
  v3 (right) = (0.6875 + 0.7894, 0, 2.3125 − 0.6139) = ( 1.4769, 0, 1.6986)  (3 marks)
```

```
 top view (x right, z up the page)

 z
 3 |   v2 ●
   |       ╲ ╲
 2 |        ╲  ● B(0.25)
   |    ╱    ╲   ╲
 1 |   │      ╲    ● v3            the road starts heading +z,
   |   │       │                   then bends towards +x
 0 +---●---●---●------ x
      v0  B(0)  v1
      −1   0    1
```

### c) [3 marks]

u goes across the road: 0 on the left edge, 1 on the right edge. v = cumulative length / 4 (the texture repeats every 4 units; the texture's wrap mode is set to repeat) (2 marks).

| t | cumulative length | left vertex UV | right vertex UV |
|---|---|---|---|
| 0 | 0 | (0, 0) | (1, 0) |
| 0.25 | 2.41 | (0, 0.603) | (1, 0.603) |
| 0.5 | 4.58 | (0, 1.145) | (1, 1.145) |
| 0.75 | 7.18 | (0, 1.795) | (1, 1.795) |
| 1 | 10.12 | (0, 2.530) | (1, 2.530) |

Why not v = t (1 mark): equal steps of t are not equal distances on a Bezier curve (here the segments are 2.41, 2.17, 2.60 and 2.94 long). With v = t every segment would get the same slice of texture, so the lane markings would be stretched on long segments and squashed on short ones. Using distance keeps the texture scale constant.

### d) [3 marks]

- **Why (1.5 marks):** the code assumes the road's normal is always the world up vector (0, 1, 0) and computes binormal = normal × tangent. On a vertical loop the tangent itself points up or down, so the cross product with (0, 1, 0) becomes very small or zero and flips direction when the track goes over the top. The left and right edges collapse or swap, which twists and flattens the mesh. The track's real "up" is not the world's up when it is upside down.
- **Fix (1.5 marks):** carry a full local frame (tangent, normal, binormal) along the curve instead of a fixed up vector. For example, store an up vector or roll angle at each control point and interpolate it along the curve, or start with a frame at t = 0 and rotate it a little at every sample to follow the new tangent. Then binormal = normal × tangent uses the track's own normal, and the same normal is used for the mesh normals so lighting is right. Work in 3D for the vertices: B(t) ± (w/2)·binormal.

## Question 12

### a) [4 marks]

Three steps (Lecture 8 slides 57 to 61): move the line's origin to the space origin, rotate with the quaternion, move back.

```
Step 1.  p − r_o = (2, 1, 0) − (1, 1, 0) = (1, 0, 0)  →  as a quaternion: i                (1 mark)

Step 2.  Axis (0, 0, 1), θ = 180°, half angle 90°: cos 90° = 0, sin 90° = 1
         q = 0 + 1·k = k        q* = −k                                                     (1 mark)
         q (p − r_o) q* = k · i · (−k)
                        = (ki)(−k) = j·(−k) = −(jk) = −i        →  (−1, 0, 0)               (1 mark)

Step 3.  Add the origin back: (−1, 0, 0) + (1, 1, 0) = (0, 1, 0)                            (1 mark)
```

**p′ = (0, 1, 0).** A half turn about a vertical-to-the-page axis through (1, 1) sends the point from one unit to its right to one unit to its left ✓.

### b) [4 marks]

Seven steps (Lecture 8 slides 14 to 22), 3 marks:

1. Translate so that a point on the line moves to the origin: T(−p).
2. Rotate about one coordinate axis (for example z by −α) to bring the line into a coordinate plane (the xz plane).
3. Rotate about another axis (y by β) to align the line with a coordinate axis (x).
4. Rotate about that axis by the wanted angle θ.
5. Undo step 3 (rotate about y by −β).
6. Undo step 2 (rotate about z by α).
7. Undo step 1: T(+p).

```
R_arb = T(p) · Rz(α) · Ry(−β) · Rx(θ) · Ry(β) · Rz(−α) · T(−p)
```

Why the quaternion is preferred (1 mark): one quaternion built directly from the axis and angle replaces the five rotation matrices and the angles α and β that must be worked out first; it also avoids gimbal lock and interpolates smoothly with SLERP.

## Question 13

### a) [6 marks]

Wave function collapse is a **constraint-solving** algorithm. The output is a grid of **cells**. Each cell starts able to be any **state** (tile). Adjacency **rules** say which states may be neighbours. The algorithm repeatedly fixes one cell and removes the states that the rules now forbid from the other cells, until every cell holds exactly one state (2 marks).

```
c = RandomChooseCell()
while c is not null:
    RandomChooseState(c)                    // collapse: this cell now has exactly one state
    N = GetNeighbors(c)                     // queue of cells whose options may have changed
    while Length(N) > 0:
        n   = Dequeue(N)
        ps  = GetPotentialStates(n)         // options before
        ups = UpdatePotentialStates(n)      // remove states that no neighbour's options allow
        if ps is not ups:                   // the options changed,
            N += GetNeighbors(n)            // so its neighbours must be re-checked too (propagation)
    c = GetCellWithLeastPotentialStates()   // next: the most constrained unfinished cell
                                            // (null when every cell is filled)
```

(2 marks for the procedure: collapse, propagate, pick the cell with the fewest options, repeat.)

Example (2 marks). Rules: S–S, S–C, C–C, C–L, L–L are allowed; S–L is not.

```
Start         [S C L] [S C L] [S C L] [S C L]        every cell can be anything

Collapse      [S C L] [  L  ] [S C L] [S C L]        cell 2 is chosen and set to Land
Propagate     [ C L ] [  L  ] [ C L ] [S C L]        neighbours of Land cannot be Sea;
                                                     cell 4 keeps all three, because cell 3 may still be Coast

Fewest left   cells 1 and 3 have two options. Choose cell 3 and collapse it, say to Coast
              [ C L ] [  L  ] [  C  ] [S C L]        Coast allows anything next to it, nothing more to remove

Next          cell 1 (two options) → say Coast;  then cell 4 → say Sea
Result        [  C  ] [  L  ] [  C  ] [  S  ]        every neighbouring pair obeys the rules
```

If cell 3 had collapsed to Land instead, propagation would have removed Sea from cell 4.

### b) [2 marks]

Each corner's density says whether that corner is **inside or outside the surface**, by comparing it with the surface level (isovalue). The pattern of inside/outside corners selects a triangle configuration from a lookup table, and the density values place the surface along each edge by inverse lerp (1 mark). A voxel produces **no triangles when all eight corners are on the same side**, that is, all densities positive or all negative, because the surface does not pass through it (1 mark).

### c) [2 marks]

Any two: PCG uses an **algorithm designed by a technical artist**, while AIGC **learns a distribution from data**; PCG can be **interactive** and runs in real time on a personal computer, while AIGC is generally **more expensive**; PCG is controllable through explicit parameters and seeds. The lecture's summary: AI-generated content is not PCG.

## Question 14

Assumption: left-handed system, the given matrices rotate clockwise for +θ. Both rotations are clockwise: θ = +40° for the model and θ = +30° for the camera.

### a) [4 marks] World space: v_w = S(1.5, 1.5, 1.5) · Rx(40°) · T(0, 1, 2) · v

```
Translate:  (1, 2 + 1, 0.5 + 2) = (1, 3, 2.5)
Rx(40°): cos = 0.7660, sin = 0.6428
   x' = 1
   y' = c·y − s·z = 0.7660·3 − 0.6428·2.5 = 2.2981 − 1.6070 = 0.6912
   z' = s·y + c·z = 0.6428·3 + 0.7660·2.5 = 1.9284 + 1.9151 = 3.8435
Scale by 1.5:  (1.5, 1.0367, 5.7652)

v_w = (1.5, 1.0367, 5.7652, 1)
```

### b) [4 marks] View space: C = T(1, −4, −3) · Rz(30°), so C⁻¹ = Rz(−30°) · T(−1, 4, 3)

```
Undo the move:  (1.5 − 1, 1.0367 + 4, 5.7652 + 3) = (0.5, 5.0367, 8.7652)
Rz(−30°): cos = 0.8660, sin = −0.5
   x' = c·x − s·y = 0.8660·0.5 + 0.5·5.0367  = 0.4330 + 2.5184 = 2.9514
   y' = s·x + c·y = −0.5·0.5 + 0.8660·5.0367 = −0.25 + 4.3619  = 4.1120
   z' = 8.7652

v_e = (2.9514, 4.1120, 8.7652, 1)
```

### c) [5 marks] NDC

```
r = 0.5·tan 30° = 0.5·0.5774 = 0.2887        aspect = 1280/720 = 1.7778        t = 0.1624
n/r = 1.7321     n/t = 3.0792     (f+n)/(f−n) = 40.5/39.5 = 1.0253     −2fn/(f−n) = −40/39.5 = −1.0127

x_c = 1.7321·2.9514             = 5.1120
y_c = 3.0792·4.1120             = 12.6615
z_c = 1.0253·8.7652 − 1.0127    = 7.9745
w_c = 8.7652

v_NDC = (5.1120, 12.6615, 7.9745) / 8.7652 = (0.5832, 1.4445, 0.9098)
```

### d) [2 marks] Pixel

```
p = ((0.5832 + 1)/2 · 1280,  (1.4445 + 1)/2 · 720) = (1013.3, 880.0)
```

### e) [2 marks]

**Not seeable.** x and z are inside [−1, 1], but y_NDC = 1.44 > 1, so the vertex is **above the top** of the viewing frustum (the pixel y = 880 is above the 720-pixel-high screen) (1 mark).

Without moving the vertex or the camera, **widen the field of view** (1 mark). We need y_NDC ≤ 1, that is t/n ≥ y_e/z_e = 4.1120/8.7652 = 0.4691. Since t = r/aspect, tan(HFOV/2) ≥ 0.4691 × 1.7778 = 0.834, so **HFOV ≥ about 80°**. With HFOV = 100° the vertex is at NDC (0.283, 0.700), inside. Making the screen's aspect ratio taller (smaller W/H, which increases t for the same horizontal FOV) also works. Changing the near or far plane does not help, since z is already inside.

## Question 15

### a) [3 marks]

- **Outline (1.5 marks):** draw the object a second time with an outline pass. In the vertex shader push each vertex outward along its **normal** by a small amount, so the copy is slightly larger. **Flip the faces** (render the back faces instead of the front faces) and output **black**. The enlarged black shell is hidden wherever the real object covers it, so only a thin rim around the silhouette remains visible.
- **Lighting (1.5 marks):** compute the usual diffuse term L·N, then **discretize** it into a few bands instead of a smooth gradient, for example: above 0.5 → full colour, otherwise → shadow colour (or look the value up in a stepped ramp). The result is flat areas of colour with hard edges between light and shadow, like a cartoon cel.

### b) [2 marks]

- Sorting works **per object**, back to front. It fails when transparent objects **intersect or overlap each other cyclically**: no single order is correct for every pixel, and one object can be in front in one part of the screen and behind in another. This is why per-pixel methods such as the z-buffer exist, but the z-buffer itself cannot blend several transparent layers (1 mark).
- **Depth peeling** works per pixel: pass 1 renders the transparent objects normally and keeps the nearest layer's colour and depth; pass 2 renders them again but rejects fragments at the depth already captured, revealing the second-nearest layer; and so on for a fixed number of layers (usually 4 to 8). The layers are then composited back to front with alpha blending, which gives correct transparency however the objects intersect (1 mark).

## Question 16

### a) [5 marks]

- **Loss aversion** (2 marks) is a cognitive bias: the psychological pain of a loss is felt more strongly than the pleasure of an equal gain. People take a sure gain rather than gamble (about 80% choose a certain HK$24,000 over an 80% chance of HK$32,000), but they gamble to avoid a sure loss (about 70% reject a certain loss of HK$24,000 for an 80% chance of losing HK$32,000). For design this means taking something away is very emotional, and giving something then taking it away is worse than never giving it. **Use:** in XCOM, players normally choose the safest moves; the Viper enemy grabs a soldier and will kill it in a few turns, which puts the player in a "loss situation", so they take much riskier actions to save the soldier. The designer creates strong emotion by threatening a loss.
- **Framing** (2 marks) is the way a situation is presented: as a gain or as a loss. The same outcome gets different choices under different framing (save 400 of 1200 people versus 800 people will die: identical, but people choose differently). **Use:** World of Warcraft wanted players to log off. "After your rested XP runs out you are unrested and earn 50% less" was hated. They kept the same numbers but said "you earn normal XP; rest by logging off and you get a 100% bonus", and players loved it.
- Link (1 mark): framing works *because of* loss aversion. The designer should present a mechanic as a bonus the player can gain rather than a penalty the player suffers, unless tension is the aim.

### b) [5 marks]

MDA: the same **mechanic** creates **dynamics** that produce different **aesthetics**, and whether it is good depends on the aesthetic the game is aiming for (1 mark for the framework stated).

**Zombie survival game: good** (2 marks).
- Mechanic: the hunger meter falls; food is scarce and found in dangerous places.
- Dynamics: the player cannot hide forever. Hunger forces trips into zombie-filled areas, risky choices (search one more house or return before dark?), and rationing.
- Aesthetics: tension, fear, challenge and relief when food is found. These are the target feelings of a survival game, so the mechanic supports the design.

**Relaxing farming game: bad** (2 marks).
- Mechanic: the same meter and the same death rule.
- Dynamics: a constant timer interrupts planting, decorating and chatting with villagers. The player must repeatedly stop what they enjoy to eat, and can lose progress by dying.
- Aesthetics: pressure, anxiety and frustration, which contradict the intended calm, expression and comfort. The mechanic works against the aesthetic.

A fix that follows MDA: start from the aesthetic. For the farming game, keep food but flip it into a bonus (eating gives extra energy) instead of a death timer.

## Question 17

### a) [6 marks]

Manhattan heuristic: h(x, y) = |3 − x| + |3 − y|. g = cost from the start. f = g + h. Always expand the open node with the smallest f (ties: smaller h, then the one added first).

(This question uses 4-direction moves with cost 1, as it states. The lecture's own grid uses 8 directions with costs 10 and 14 and breaks ties by "most recently added". For a trace with those rules, see drill I3 in `5 - Calculation Drills.md`. In the exam, follow whatever rules the question gives.)

| Step | Expand | g | h | f | Nodes added to the open list (g, h, f) |
|---|---|---|---|---|---|
| 1 | (0, 0) S | 0 | 6 | 6 | (1, 0): 1, 5, 6 · (0, 1): 1, 5, 6 |
| 2 | (1, 0) | 1 | 5 | 6 | (2, 0): 2, 4, 6 · (1, 1): 2, 4, 6 |
| 3 | (2, 0) | 2 | 4 | 6 | (3, 0): 3, 3, 6 · (2, 1): 3, 3, 6 |
| 4 | (3, 0) | 3 | 3 | 6 | none: (3, 1) is a wall, so this is a dead end |
| 5 | (2, 1) | 3 | 3 | 6 | (2, 2): 4, 2, 6 |
| 6 | (2, 2) | 4 | 2 | 6 | (3, 2): 5, 1, 6 · (2, 3): 5, 1, 6 |
| 7 | (3, 2) | 5 | 1 | 6 | (3, 3): 6, 0, 6 |
| 8 | (3, 3) G | 6 | 0 | 6 | goal reached, stop |

Follow the parent links back from G:

```
Path: (0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (3,3)        cost = 6

 3 | .  .  .  G
 2 | #  #  *  *
 1 | .  .  *  #
 0 | S  *  *  .
```

A\* expanded 8 nodes. Other tie-breaking rules give a different but equally short path (for example through (1, 1)); any path of cost 6 with a consistent trace earns full marks. Marks: heuristic and f = g + h stated (1); correct g, h, f values (2); expansion order by lowest f (1); path (1); cost (1).

### b) [2 marks]

- **Dijkstra** has no heuristic: it always expands the node with the smallest distance from the start, so the search spreads out evenly in all directions. Here it also visits (0, 1), (1, 1) and (2, 3) and expands 11 nodes instead of 8. It is slower but always returns the shortest path (1 mark).
- **A\*** is only guaranteed to be shortest when the heuristic cost is never higher than the actual remaining cost. If the heuristic **overestimates** (for example Manhattan distance multiplied by 3, or Manhattan distance on a map that allows cheap diagonal moves), A\* may stop with a longer path (1 mark).

## Question 18

### a) [4 marks]

Treat horizontal and vertical motion separately. Horizontal: no acceleration. Vertical: a = −9.8 m/s².

```
Running off (v0y = 0):
  Δy = v0y·t + ½·a·t²   →   −5 = 0 − 4.9·t²   →   t² = 1.0204   →   t = 1.010 s      (1 mark)
  Δx = vx·t = 6·1.010 = 6.06 m                                                        (1 mark)

Jumping (v0y = +4 m/s):
  −5 = 4t − 4.9t²   →   4.9t² − 4t − 5 = 0
  t = (4 + √(16 + 98)) / 9.8 = (4 + 10.677) / 9.8 = 1.498 s      (take the positive root)   (1 mark)
  Δx = 6·1.498 = 8.99 m                                                               (1 mark)
```

The character lands **6.06 m** from the ledge when running off and **8.99 m** when jumping.

### b) [2 marks]

Two AABBs collide only if their intervals overlap on **every** axis: min_A ≤ max_B and min_B ≤ max_A.

```
A vs B
  x: A [1, 4], B [3, 6]  →  overlap (3 ≤ 4)
  y: A [2, 5], B [4, 7]  →  overlap (4 ≤ 5)
  z: A [0, 3], B [2, 5]  →  overlap (2 ≤ 3)
  all three overlap  →  A and B collide                                   (1 mark)

A vs C
  x: A [1, 4], C [5, 7]  →  separated (4 < 5)
  one separated axis is enough  →  A and C do not collide                 (1 mark)
```

### c) [2 marks]

**Tunnelling** (1 mark): collision is only checked at discrete time steps. A small or fast object can be on one side of a thin obstacle at one step and on the other side at the next, so no overlap is ever detected and it passes through. In effect the game world exists only at those time steps.

**Prevention** (1 mark for two): naive fixes are to make the small object larger, make it slower, or use a shorter time step. The better fix is **swept shapes** (continuous collision detection): test the volume the object sweeps between the two time steps, so anything in its path is found (at the cost of some false positives). In Unity and Unreal this is a collision-detection setting on the rigid body.

---

## After both mocks

List every part where you lost marks, then find the matching type in `5 - Calculation Drills.md` and do three of that type without notes. For concept questions, re-read the lecture note's "How this gets examined" section and write the answer again from memory.

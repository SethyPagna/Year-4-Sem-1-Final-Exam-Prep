# Past Papers — Worked Solutions (2023-24, 2024-25, 2025-26)

> **Built from:** the three past papers in the course folder. Questions are restated in my own words with the original numbers. Every calculation was checked with Python (numpy).
> **How to use:** cover the solution, try the question on paper, then compare line by line. The rendering-pipeline question appears in all three papers with the same structure, so do all three until the steps are automatic.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

**What is missing from the scans.** The MCQ pages of 2024-25 and 2025-26 and all figure pages were removed from the released papers ("some pages may be intentionally omitted"). Where a question depends on a missing figure, the solution states the assumption.

---

## The one convention you must get right

Every paper says: *"We are using a left-handed coordinate system like Unity with x-right, y-up and z-forward"* and prints the standard matrices Rx, Ry, Rz.

The lecture (Lecture 1 slide 78, Lecture 3 slides 18 to 19) says these matrices rotate **clockwise** by θ in a **left-handed** system (and anti-clockwise in a right-handed one). So in the exam:

| The paper says | Put into the printed matrix |
|---|---|
| rotate **clockwise** by 20° | θ = **+20°** |
| rotate **counter-clockwise** by 10° | θ = **−10°** |

Useful facts: cos(−θ) = cos θ, sin(−θ) = −sin θ. So a counter-clockwise rotation just flips the sign of the two sine entries.

**Write your assumption as the first line of your answer**: "Left-handed system, so the given matrices rotate clockwise for positive θ; counter-clockwise uses −θ." If a marker uses the other sign, you still collect the method marks.

A sanity check supports this reading: with it, each year's vertex fails the visibility test on exactly one axis (too near in 2023-24, too far in 2024-25, too far right in 2025-26), which is what a designed question looks like.

---

## The pipeline recipe (used three times below)

```
1. World space    v_w = M · v            M = product of the model matrices,
                                         FIRST operation written on the RIGHT
2. View space     v_e = C⁻¹ · v_w        C = T_cam · R_cam   (camera rotated, then moved)
                                         C⁻¹ = R_cam⁻¹ · T_cam⁻¹
                                         T⁻¹: negate the translation.  R⁻¹: use −θ.
3. Projection     r = n · tan(HFOV / 2)
                  t = r / (W / H)
                  v_clip = P · v_e       x_c = (n/r)·x_e      y_c = (n/t)·y_e
                                         z_c = (f+n)/(f−n)·z_e − 2fn/(f−n)
                                         w_c = z_e
4. NDC            v_ndc = (x_c, y_c, z_c) / w_c        (perspective division)
5. Pixel          p = ( (x_ndc + 1)/2 · W ,  (y_ndc + 1)/2 · H )
6. Seeable?       yes only if −1 ≤ x_ndc, y_ndc, z_ndc ≤ 1
```

In practice, do not multiply 4×4 matrices together. Apply one operation at a time to the vector. It is faster and you make fewer mistakes.

Rotation applied to a vector (x, y, z), with c = cos θ and s = sin θ:

```
Rx:  x' = x              Ry:  x' =  c·x + s·z        Rz:  x' = c·x − s·y
     y' = c·y − s·z           y' =  y                     y' = s·x + c·y
     z' = s·y + c·z           z' = −s·x + c·z             z' = z
```

---

# 2025-26 paper (Dr Sin, 3 hours, 18 questions)

Section A: 10 MCQ, 20% (pages not released). Section B: 8 long questions, 80 marks.

| Q | Topic | Marks |
|---|---|---|
| 11 | Animation (lerp, blend shape, constant speed on a Bezier curve) | 14 |
| 12 | Gimbal lock | 8 |
| 13 | Procedural content generation | 10 |
| 14 | Rendering pipeline calculation | 17 |
| 15 | Visual effect (screen-space reflection, decal) | 3 |
| 16 | Game design analysis (MDA) | 10 |
| 17 | Quaternion SLERP | 8 |
| 18 | Ray (ray-sphere, ray tracing vs marching) | 10 |

## Q11 Animation

### (a) [3 marks] Colour at 0.2 s

Resting grey c0 = (0.3, 0.3, 0.3). Selected green c1 = (0.4, 0.9, 0.4). The transition is linear and takes 0.5 s.

**Step 1. Turn time into a 0-to-1 parameter.**

```
t = elapsed / duration = 0.2 / 0.5 = 0.4
```

**Step 2. Linear interpolation.**

```
c(t) = (1 − t)·c0 + t·c1
     = 0.6·(0.3, 0.3, 0.3) + 0.4·(0.4, 0.9, 0.4)
     = (0.18 + 0.16,  0.18 + 0.36,  0.18 + 0.16)
     = (0.34, 0.54, 0.34)
```

**Answer: (0.34, 0.54, 0.34).** The mark-losing mistake is using t = 0.2 instead of 0.4.

### (b) [1 mark] Name of this linear transition

**Lerp** (linear interpolation). In animation tools it is also called tweening with a linear easing function.

### (c) [4 marks] Let the user change a character's body and face

Use **blend shapes** (also called morph targets or shape keys).

1. Keep one **neutral** mesh N.
2. The artist sculpts extra **poses** Pᵢ of the *same* mesh (same vertices, same order), one per feature: "wide jaw", "long nose", "big belly", "smile".
3. Store each pose as a **difference** from the neutral mesh: Dᵢ = Pᵢ − N. Vertices the pose does not touch have difference 0, so each shape only affects its own region.
4. Give the user one **slider** per shape. The slider value is the weight wᵢ (0 to 1).
5. The displayed mesh is

```
M = N + Σ wᵢ · Dᵢ
```

Because the differences are added, shapes can be mixed freely (wide jaw 0.7 + long nose 0.3 + big belly 1.0), which is exactly what a character editor needs. Lecture 2 slide 28 shows this use.

For full marks add one line on the alternative: body proportions (height, limb length) can also be changed by **scaling the bones** of the skeleton, while fine facial shape is best done with blend shapes.

### (d) [6 marks] Car at constant speed on a Bezier curve: where is it after some seconds?

**Why this is not trivial.** The parameter t of a Bezier curve is not distance. Equal steps of t give unequal steps of distance, so B(speed × time / length) is wrong and the car would speed up and slow down. We need an **arc-length table**. (Lecture 2 slide 58 gives the length method; Lecture 10 slide 12 asks this exact question.)

**Steps.**

1. Distance the car has travelled: `s = speed × time`.
2. Sample the curve at N + 1 evenly spaced parameters tᵢ = i / N and compute the points B(tᵢ).
3. Build the cumulative length table: `L₀ = 0`, `Lᵢ = Lᵢ₋₁ + |B(tᵢ) − B(tᵢ₋₁)|`. The last entry is the approximate length of the curve. More samples give a better approximation.
4. Find the segment that contains s: the i with `Lᵢ ≤ s < Lᵢ₊₁`.
5. Find how far into that segment: `u = (s − Lᵢ) / (Lᵢ₊₁ − Lᵢ)`.
6. Convert back to a curve parameter: `t* = (i + u) / N`, and the car is at `B(t*)`. (Lerping between the two sampled points gives almost the same answer.)
7. The car's facing direction is the tangent: B′(t*) normalised, or numerically `B(t* + ε) − B(t*)` normalised with ε = 0.001.

**Dummy example.** Quadratic curve with P0 = (0, 0), P1 = (0, 4), P2 = (4, 4), so B(t) = (1−t)²P0 + 2(1−t)t·P1 + t²P2. Speed 2 units/s, time 1.5 s, N = 4.

```
s = 2 × 1.5 = 3

i   t     B(t)            segment length   cumulative L
0   0.00  (0.00, 0.00)    -                0.0000
1   0.25  (0.25, 1.75)    1.7678           1.7678
2   0.50  (1.00, 3.00)    1.4577           3.2255
3   0.75  (2.25, 3.75)    1.4577           4.6832
4   1.00  (4.00, 4.00)    1.7678           6.4510

s = 3 lies between L₁ = 1.7678 and L₂ = 3.2255  →  segment i = 1
u  = (3 − 1.7678) / (3.2255 − 1.7678) = 0.8453
t* = (1 + 0.8453) / 4 = 0.4613
B(0.4613) = (0.851, 2.839)
```

**Answer for the dummy case: the car is at about (0.85, 2.84).**

```
 y
 4 |        P1 ●------------------● P2          sketch for the answer book:
   |           ,--●--'                           mark the sample points ●,
 3 |        ● ← car (s = 3)                      write the cumulative length
   |       /                                     next to each, and show s
 2 |      ●                                      falling between two samples
   |     |
 1 |     |
   |     |
 0 +-----●--------------------- x
        P0
```

## Q12 Gimbal lock

### (a) [4 marks] Explain and illustrate gimbal lock

**Explanation** (Lecture 8 slides 6 to 8).

- Euler angles describe an orientation with three rotations about three axes (pitch, yaw, roll), applied **one after another**. A later rotation moves the axes of the earlier ones, like three nested rings (gimbals): outer, middle, inner.
- When the **middle** axis is rotated by **90°**, the **first and last axes become aligned** (they lie on the same line).
- Two of the three angles now produce the *same* rotation. **One degree of rotational freedom is lost.** The object can no longer rotate about one direction no matter how the angles change, and interpolated rotations take strange paths. This singularity is gimbal lock.

**Illustration** (draw two pictures: before and after).

```
 BEFORE (3 independent axes)            AFTER the middle ring turns 90°

        outer axis (yaw)                      outer axis
            |                                     |
            |    middle axis (pitch)              |   ← inner axis has swung
            |   /                                 |     up and now lies ON
            |  /                                  |     the outer axis
            | /                                   |
   ---------+---------  inner axis (roll)         +
                                                  |
   three rings, three different                   |
   rotation planes                       two rings in the same plane:
                                         turning either one does the same thing
                                         → only 2 degrees of freedom left
```

Label the picture with: "middle axis at 90°", "first and last axes aligned", "one DOF lost".

One sentence of maths if you want to be safe: with R = Ry·Rx·Rz and θx = 90°, the product depends only on (θy − θz), so changing θy or θz gives the same family of rotations.

### (b) [4 marks] Avoid gimbal lock in a **civilian** airplane game while still using Euler angles

Answer from Lecture 8 slides 10 to 11 (it is a "Question" slide).

- Gimbal lock only happens when the **middle** axis of the rotation order reaches 90°.
- A **civilian** airplane never points its nose straight down or straight up, so its **pitch never gets near ±90°**. Yaw, however, can be any heading from 0° to 360°.
- So **choose the rotation order so that pitch is the middle axis**: z (inner) → x (middle) → y (outer), where y is the highest-order parent. In flight terms: **yaw (outer), pitch (middle), roll (inner)**.
- Since the middle axis (pitch) stays well below 90° in normal flight, the first and last axes never align, so the lock never occurs. To be safe, also clamp pitch (for example to ±80°).
- The wrong choice is to put yaw in the middle: a plane turning to heading 90° would lock immediately.

```
   yaw ring  (outer, y axis)   ── free 0..360°, no problem as the parent
     └ pitch ring (middle, x)  ── civilian plane: stays within about ±30°, never 90°
         └ roll ring (inner, z) ── bank angle
```

A fighter jet can pitch to 90° in a loop, which is why the question says civilian. The complete fix for any vehicle is to use quaternions.

## Q13 Procedural content generation

### (a) [8 marks] Pseudo-code for a terrain with sand, grass, rock and ice layers

Given (allowed assumptions): a flat grid mesh of 126 × 126 vertices already exists; helpers such as `moveVertex` and `colorVertex(v, "green")` exist; a `PerlinNoise(x, z)` function returns a value between 0 and 1.

The figure is not in the released paper. The solution assumes the usual picture: a smooth, hilly terrain whose colour depends on height (sand lowest, then grass, then rock, with ice on the peaks).

```
// ---------- parameters the designer can tune ----------
SIZE        = 126          // vertices per side
amplitude   = 40           // tallest mountain, in world units
frequency   = 0.02         // how wide the hills are (small = wide)
octaves     = 4            // layers of noise: big hills + small bumps
persistence = 0.5          // each octave is half as tall as the one before
lacunarity  = 2.0          // each octave is twice as detailed
seed        = (1234, 5678) // offset into the noise, a new seed = a new world

// thresholds as a fraction of the maximum height
SAND_MAX  = 0.25
GRASS_MAX = 0.55
ROCK_MAX  = 0.80           // above this it is ice

// ---------- helper: layered (fractal) Perlin noise, returns 0..1 ----------
function layeredNoise(x, z):
    value = 0; amp = 1; freq = frequency; total = 0
    for i = 0 to octaves - 1:
        value += amp * PerlinNoise(x * freq + seed.x, z * freq + seed.y)
        total += amp
        amp   *= persistence
        freq  *= lacunarity
    return value / total                    // normalise back to 0..1

// ---------- main loop: one pass over every vertex ----------
for ix = 0 to SIZE - 1:
    for iz = 0 to SIZE - 1:
        v = grid.vertex[ix, iz]

        h = layeredNoise(v.x, v.z)          // 0..1, smooth and continuous

        moveVertex(v, y = h * amplitude)    // 1. displace the vertex upward

        if      h < SAND_MAX:  colorVertex(v, "yellow")   // sand: lowest, near water
        else if h < GRASS_MAX: colorVertex(v, "green")    // grass
        else if h < ROCK_MAX:  colorVertex(v, "grey")     // rock
        else:                  colorVertex(v, "white")    // ice on the peaks

recalculateNormals(grid)                    // heights changed, so lighting needs new normals
```

**Explanation in text** (the question asks for it explicitly).

1. **Why noise and not random numbers.** Independent random heights give spikes. Perlin noise is *coherent*: nearby inputs give nearby outputs, so neighbouring vertices get similar heights and the surface looks like hills.
2. **Height.** For every vertex I sample the noise at its (x, z) position and move the vertex up by `noise × amplitude`. Frequency controls how wide the hills are, amplitude how tall.
3. **Octaves.** One layer of noise looks too smooth. I add several layers: each has a higher frequency (lacunarity) and a smaller amplitude (persistence). The first layer makes mountains, the later ones add small bumps.
4. **Layers.** The layer is chosen by height bands: the lowest band is sand, then grass, then rock, and ice at the top. The thresholds are parameters, so the designer can move the snow line.
5. **Seed.** Adding a seed offset to the noise input gives a different terrain each run, and the same seed always rebuilds the same terrain.
6. **Normals** are recalculated at the end so the lighting matches the new shape.

Improvements worth one extra line each: use the **slope** (steep faces become rock even at low height); **blend** colours near a threshold with lerp so bands are not hard lines; add a little noise to the thresholds so the borders are irregular.

```
 height
 1.0 |            /\  ice (white)
 0.8 |- - - - - -/- \- - - - - - - - - - - -   ROCK_MAX
     |          /    \     rock (grey)
 0.55|- - - - -/- - - \- - - -/\- - - - - -   GRASS_MAX
     |    ____/        \_____/  \   grass (green)
 0.25|- -/- - - - - - - - - - - -\- - - - -   SAND_MAX
     |__/     sand (yellow)       \____
 0.0 +---------------------------------------- x
```

### (b) [2 marks] Trees with a natural-looking distribution

- Do **not** place trees at uniformly random positions (looks like static) or on a regular grid (looks planted).
- Use a **second noise map** with a different seed offset as a *tree density* map. For each grass vertex, sample this noise and place a tree only when the value is above a threshold, comparing against a random number so the edge of a forest is ragged: `if treeNoise(x, z) > Random(0.75, 1.0) → place tree`. Because the noise is coherent, trees come in **clusters (forests) with clearings between them**, which is how real vegetation looks. This is what the PCG lab does.
- Add rules: only on the grass layer, not on steep slopes, not below the sand line or above the rock line.
- Give each tree a random scale, a random rotation about y and a random model out of a few prefabs, so no two look the same.
- Optional: enforce a minimum distance between trees (Poisson-disk sampling) so they do not overlap.

## Q14 Rendering (17 marks)

**Data.** v = (1, 1, 1). Model transformations in this order: (1) scale by (1, 2, 2); (2) move by (2, 0.5, 0.5); (3) rotate counter-clockwise about z by 10°. Camera: rotated clockwise about x by 20°, then moved by (0, 2, 0). Horizontal FOV 70°, near 0.25, far 12, screen 1600 × 1000.

Assumption line: left-handed system, the given matrices rotate clockwise for +θ, so counter-clockwise 10° is θ = −10° and clockwise 20° is θ = +20°.

### (a) [4 marks] World space

Order of matrices (first operation on the right): `v_w = Rz(−10°) · T(2, 0.5, 0.5) · S(1, 2, 2) · v`.

```
Scale:      (1·1, 2·1, 2·1)              = (1, 2, 2)
Translate:  (1 + 2, 2 + 0.5, 2 + 0.5)    = (3, 2.5, 2.5)
Rotate z by −10°:  cos = 0.9848,  sin = −0.1736
    x' = c·x − s·y = 0.9848·3 − (−0.1736)·2.5 = 2.9544 + 0.4341 = 3.3885
    y' = s·x + c·y = −0.1736·3 + 0.9848·2.5  = −0.5209 + 2.4620 = 1.9411
    z' = 2.5
```

**v_w = (3.3885, 1.9411, 2.5, 1)**

In matrix form, as the question asks for homogeneous matrices:

```
        | 0.9848  0.1736  0  0 |   | 1 0 0 2   |   | 1 0 0 0 |   | 1 |
v_w  =  |−0.1736  0.9848  0  0 | · | 0 1 0 0.5 | · | 0 2 0 0 | · | 1 |
        | 0       0       1  0 |   | 0 0 1 0.5 |   | 0 0 2 0 |   | 1 |
        | 0       0       0  1 |   | 0 0 0 1   |   | 0 0 0 1 |   | 1 |
```

### (b) [4 marks] View space

Camera world matrix C = T(0, 2, 0) · Rx(+20°). View matrix C⁻¹ = Rx(−20°) · T(0, −2, 0).

```
Undo the camera move:   (3.3885, 1.9411 − 2, 2.5)        = (3.3885, −0.0589, 2.5)
Undo the camera rotation, Rx(−20°):  cos = 0.9397,  sin = −0.3420
    x' = 3.3885
    y' = c·y − s·z = 0.9397·(−0.0589) − (−0.3420)·2.5 = −0.0553 + 0.8551 = 0.7997
    z' = s·y + c·z = −0.3420·(−0.0589) + 0.9397·2.5   =  0.0201 + 2.3492 = 2.3694
```

**v_e = (3.3885, 0.7997, 2.3694, 1)**

### (c) [5 marks] NDC

```
r = n·tan(HFOV/2) = 0.25·tan(35°) = 0.25·0.7002 = 0.1751
aspect = 1600/1000 = 1.6        t = r/aspect = 0.1094
n/r = 1.4281        n/t = 2.2850
(f+n)/(f−n) = 12.25/11.75 = 1.0426        −2fn/(f−n) = −6/11.75 = −0.5106

x_c = 1.4281 · 3.3885            = 4.8393
y_c = 2.2850 · 0.7997            = 1.8273
z_c = 1.0426 · 2.3694 − 0.5106   = 1.9596
w_c = z_e                        = 2.3694

Perspective division by w_c:
v_ndc = (4.8393, 1.8273, 1.9596) / 2.3694 = (2.0424, 0.7712, 0.8270)
```

**v_NDC = (2.0424, 0.7712, 0.8270)**

### (d) [2 marks] Pixel coordinate

```
p_x = (2.0424 + 1)/2 · 1600 = 2434.0
p_y = (0.7712 + 1)/2 · 1000 =  885.6
```

**p ≈ (2434, 886)**, which is outside the 1600-pixel-wide screen.

### (e) [2 marks] Is it seeable? If not, how to make it seeable without moving the vertex or the camera?

**Not seeable.** A vertex is visible only if −1 ≤ x, y, z ≤ 1 in NDC. Here x_ndc = 2.04 > 1 (y and z are fine), so the vertex is outside the **right** side of the viewing frustum. The pixel x = 2434 > 1600 says the same thing.

To see it without moving anything, **widen the horizontal field of view**. We need x_ndc ≤ 1, that is tan(HFOV/2) ≥ x_e / z_e = 3.3885 / 2.3694 = 1.430, so **HFOV ≥ about 110°**. For example with HFOV = 120°, x_ndc = 0.826 and y_ndc = 0.312, both inside. (Rotating the camera towards the vertex also works if "moving" means only translation, but changing the FOV is the safe answer.) Changing the near or far plane does not help here because z is already inside.

## Q15 Visual effect

### (a) [2 marks] Screen-space (screen-based) reflection

Screen-space reflection (SSR) is a post-processing way to get real-time reflections of a **dynamic** scene using only what has already been rendered on the screen.

How it works (Lecture 7 slides 49 to 53):

1. After rendering, the engine has for every pixel its colour, its **depth** (z-buffer) and its **normal**.
2. For a reflective pixel, rebuild its position in view space from the depth, and compute the **reflection ray**: reflect the view direction about the normal.
3. **Ray march** along the reflection ray in small steps. At each step project the sample back to the screen and compare its depth with the depth buffer at that screen position.
4. When the ray goes *behind* the stored depth, it has hit a surface: take the **colour of that screen pixel** as the reflected colour and blend it into the reflective pixel.

Limitation: it can only reflect things that are visible on screen. Objects off-screen or hidden behind others cannot appear in the reflection. (Reflection probes are baked and cannot show changes; SSR handles a dynamic scene.)

### (b) [1 mark] Shader that projects a texture via a proxy cube

A **decal shader** (Lecture 7 slides 22 to 30, the "how can you model bullet holes?" question). The proxy cube marks the projection volume; for each pixel the shader reads the depth texture to find the surface point behind the cube, transforms it into the cube's local space (world-to-object), and uses the local x, z as the UV to paste the stamp.

## Q16 Game design analysis

### (a) [5 marks] Explain the MDA framework

MDA stands for **Mechanics, Dynamics, Aesthetics**. It is a framework made by academics and game designers for analysing and designing games (Lecture 4 slides 54 to 61).

Its starting idea: a game is a product made by the designer and consumed by the player, but unlike a film or a meal, **how it will be consumed is unpredictable**, because the player's actions shape it. MDA breaks the game into three linked layers so we can reason about it:

- **Mechanics**: the in-game components, the data and algorithms. The rules and the actions available. Example: weapons have durability and break.
- **Dynamics**: the run-time behaviour of the mechanics acting on the player's input and on each other. What actually happens during play. Example: a weapon may break in the middle of a fight, so players keep swapping and hoarding weapons.
- **Aesthetics**: the desirable emotional responses evoked in the player by the dynamics. Example: tension, surprise, a sense of challenge.

```
   Designer's view  ───────────────────────────►
        MECHANICS   ──►   DYNAMICS   ──►   AESTHETICS
        (rules)          (behaviour)        (feelings)
   ◄───────────────────────────  Player's view
```

- The **designer** builds mechanics, which create dynamics, which produce aesthetics. The **player** meets the game from the other side: they feel the aesthetics first, through the dynamics they experience.
- **How it helps.** MDA says the content of a game is its *behaviour*, not its media. So you design **backwards**: first decide the kind of fun (aesthetic) you want, then predict which dynamics create it, then design the mechanics that drive those dynamics. It also gives a finer vocabulary than "fun" (sensation, fantasy, narrative, challenge, fellowship, discovery, expression, submission) and lets you trace how a small rule change will change the player's feeling.

### (b) [5 marks] Horror game with chasing monsters: is a puzzle element good or bad?

The figure is not released; assume a first-person horror game where a monster hunts you while you search rooms for objects and combine them to open the way forward. Either conclusion earns the marks if it is argued through M → D → A. A strong answer shows both sides and concludes.

**Target aesthetic of a horror game:** fear, tension, vulnerability, with short moments of relief.

**Why the puzzle is good.**
- *Mechanics:* the player must search for objects and combine them, which takes time and attention, while the monster keeps chasing.
- *Dynamics:* the player has to **stay in a dangerous place** and split attention between the puzzle and the threat. They cannot simply run. Each puzzle becomes a risk decision: search one more drawer, or hide now? Solving it under pressure creates a tense-then-release rhythm.
- *Aesthetics:* this raises **tension and fear** (the target aesthetic) and adds **challenge** and **discovery**, with relief and pride when the door opens. The puzzle also varies the pace so the chase does not become repetitive.

**Why it can be bad.**
- *Mechanics:* if the puzzle is hard, purely logical or needs long reading and inventory menus,
- *Dynamics:* the player stands still thinking, or gets caught again and again and must redo the same search. Attention moves from the monster to the menu.
- *Aesthetics:* fear turns into **frustration and boredom**. Repeated deaths make the monster familiar, and a familiar monster is no longer scary. The aesthetic the game is aiming for is broken.

**Conclusion.** The puzzle element is good **when its mechanics are tuned to produce the horror aesthetic**: short and simple puzzles, solvable under time pressure, with the monster as a threat during the search rather than a punishment. Following MDA, the designer should start from "tension", then choose puzzle dynamics that build it, and only then fix the puzzle rules.

## Q17 Quaternion SLERP (8 marks)

**Data.** p = (1, 1.5, 2). Animation lasts 6 s. Start: 15° about r_A = (0.1961, 0, 0.9806). End: 30° about r_B = (0.4082, 0.8165, 0.4082). Both axes are unit vectors. Where is the point at second 2?

**Step 1. Build the two quaternions** with q = cos(θ/2) + sin(θ/2)(x i + y j + z k). Note the **half** angle.

```
q_A: θ/2 = 7.5°,  cos = 0.9914,  sin = 0.1305
     q_A = 0.9914 + (0.1305·0.1961) i + 0 j + (0.1305·0.9806) k
         = 0.9914 + 0.0256 i + 0 j + 0.1280 k

q_B: θ/2 = 15°,   cos = 0.9659,  sin = 0.2588
     q_B = 0.9659 + (0.2588·0.4082) i + (0.2588·0.8165) j + (0.2588·0.4082) k
         = 0.9659 + 0.1056 i + 0.2113 j + 0.1056 k
```

**Step 2. Angle between the quaternions** (dot product, not multiplication).

```
cos θ = 0.9914·0.9659 + 0.0256·0.1056 + 0·0.2113 + 0.1280·0.1056
      = 0.9576 + 0.0027 + 0 + 0.0135 = 0.9739
θ = arccos(0.9739) = 13.12°
```

**Step 3. Interpolation parameter.** t = 2 s / 6 s = 1/3.

**Step 4. SLERP weights.**

```
sin θ          = sin 13.12° = 0.2270
sin((1 − t)θ)  = sin 8.748° = 0.1521   →  weight of q_A = 0.1521 / 0.2270 = 0.6699
sin(tθ)        = sin 4.374° = 0.0763   →  weight of q_B = 0.0763 / 0.2270 = 0.3359
```

**Step 5. The interpolated quaternion.**

```
q_t = 0.6699·q_A + 0.3359·q_B
  w: 0.6699·0.9914 + 0.3359·0.9659 = 0.9887
  x: 0.6699·0.0256 + 0.3359·0.1056 = 0.0526
  y: 0.6699·0      + 0.3359·0.2113 = 0.0710
  z: 0.6699·0.1280 + 0.3359·0.1056 = 0.1212

q_t = 0.9887 + 0.0526 i + 0.0710 j + 0.1212 k        (length = 1.0000, so it is a valid rotation)
```

**Step 6. Rotate the point: p′ = q_t · p · q_t\*** with p = 1 i + 1.5 j + 2 k (real part 0) and q_t\* = 0.9887 − 0.0526 i − 0.0710 j − 0.1212 k.

Multiplying with the i, j, k rules is the same as this shortcut for two quaternions written as (scalar, vector):
`(s₁, v₁)(s₂, v₂) = (s₁s₂ − v₁·v₂ ,  s₁v₂ + s₂v₁ + v₁ × v₂)`.

```
First product  q_t · p,  with q_t = (0.9887, v),  v = (0.0526, 0.0710, 0.1212),  p = (0, (1, 1.5, 2)):
  scalar = −v·p = −(0.0526 + 0.1065 + 0.2424)                  = −0.4016
  v × p  = (0.0710·2 − 0.1212·1.5,  0.1212·1 − 0.0526·2,  0.0526·1.5 − 0.0710·1)
         = (−0.0398, 0.0160, 0.0079)
  vector = 0.9887·(1, 1.5, 2) + v × p                          = (0.9488, 1.4990, 1.9853)

Second product  (−0.4016, u) · q_t*,  with u = (0.9488, 1.4990, 1.9853),  q_t* = (0.9887, −v):
  scalar = −0.4016·0.9887 + u·v = −0.3971 + 0.3971             = 0     (always 0: a good check)
  u × v  = (0.0407, −0.0106, −0.0114)
  vector = 0.4016·v + 0.9887·u − u × v
         = (0.0211, 0.0285, 0.0487) + (0.9381, 1.4821, 1.9629) − (0.0407, −0.0106, −0.0114)
         = (0.9184, 1.5210, 2.0231)
```

**Answer: at second 2 the point is at about (0.918, 1.521, 2.023).**

Checks you can do in the exam: |p′| should equal |p| (√7.25 = 2.693; and √(0.918² + 1.521² + 2.023²) = 2.693 ✓). q_t corresponds to a rotation of about 17.3°, which lies between 15° and 30° ✓.

If you run out of time: Steps 1 to 5 carry most of the marks. Write step 6 as a formula and say what you would do.

## Q18 Ray

### (a) [8 marks] Does a ray hit a sphere, and where?

This is the geometric method from Lecture 11 slides 20 to 22. Use the lecture's symbols.

**Definitions.** Ray: `r(t) = O + t·D`, with origin O and **unit** direction D, t ≥ 0. Sphere: centre C, radius R.

```
                                     sphere, centre C, radius R
                                   .  -  ~  ~  -  .
                               , '                  ' ,
        |<-------- t_ca -------------->|
        |<---- t0 ---->|<--- t_hc ---->|<--- t_hc --->|
        O ━━━D━━━►━━━━━P0━━━━━━━━━━━━━━M━━━━━━━━━━━━━━P1━━━━━►  ray
         ╲             ,               |              ,
           ╲           ,               | d            ,
             ╲  L      ,               |              ,
               ╲        ,              |             ,
                 ╲━━━━━━━━━━━━━━━━━━━━━● C
                          ' ,                   , '
                              ' -  .  _  .  - '

   L    = C − O      vector from the ray origin to the centre
   t_ca = L · D      length of L projected onto the ray (O to M)
   d    = |CM|       shortest distance from the centre to the ray (right angle at M)
   t_hc = |P0M|      half of the chord inside the sphere
   P0, P1            entry and exit points;  radius R = |CP0| = |CP1|
```

**Step 1. Is the sphere in front of the ray?**

```
L = C − O
t_ca = L · D
if t_ca < 0  →  no hit: the ray points away from the sphere
```

**Step 2. Does the ray pass within the radius?** L, t_ca and d form a right-angled triangle, so by Pythagoras d² + t_ca² = |L|².

```
d = √( |L|² − t_ca² )
if d > R  →  no hit: the ray passes outside the sphere
(d = R: the ray just touches the sphere at one point)
```

**Step 3. Where does it hit?** Inside the sphere, d, t_hc and R form another right-angled triangle: d² + t_hc² = R².

```
t_hc = √( R² − d² )
t0 = t_ca − t_hc          (entry point, the nearer one)
t1 = t_ca + t_hc          (exit point)
```

**Step 4. The hit point** is the nearer intersection: `P = O + t0 · D`. (If the origin is inside the sphere, t0 is negative and the visible hit is t1.) The surface normal there is `N = (P − C) / |P − C|`.

**Numeric example.** O = (0, 0, 0), D = (0, 0, 1), C = (1, 0, 5), R = 2.

```
L = (1, 0, 5)       t_ca = L·D = 5  (≥ 0, in front)
|L|² = 26           d = √(26 − 25) = 1  (≤ 2, so it hits)
t_hc = √(4 − 1) = 1.732
t0 = 5 − 1.732 = 3.268       t1 = 6.732
P = O + 3.268·D = (0, 0, 3.268)
N = (P − C)/R = (−1, 0, −1.732)/2 = (−0.5, 0, −0.866)
```

### (b) [2 marks] Ray tracing vs ray marching

- **Ray tracing** shoots a ray, finds the hit with an **analytic ray-geometry intersection test** (ray-sphere, ray-triangle, ray-box), then **bounces** the ray (reflection, refraction, shadow rays) and repeats. It gives exact hit points on explicit geometry.
- **Ray marching** does **not** use intersection formulas. It **walks along the ray step by step** and asks at each step "are we inside something yet?" (for example by sampling a signed distance function, a height map or a density volume).
- Ray marching is less exact for plain geometry, but it can render things that have no simple intersection formula: volumetric clouds and fog, SDF shapes, parallax mapping, screen-space reflection.

Lecture 11 slide 9 in one line each: ray casting = shoot ray, check for intersection; ray tracing = shoot ray, bounce ray, repeat; ray marching = shoot ray, march until finish.

---

# 2024-25 paper (Dr Shiu and Dr Sin, 2 hours)

Section A: 15 MCQ, 30% (not released). Section B: 5 short questions, 4 marks each. Section C: long questions, 50%.

## Section B (short questions)

### Q16 [4] Component of p = 2i + 3j along q = i + j

The component (scalar projection) of p along q is p·q̂, where q̂ is the unit vector of q.

```
p · q = 2·1 + 3·1 = 5
|q|   = √(1² + 1²) = √2
component = (p · q) / |q| = 5 / √2 = 3.536
```

As a vector (if they want the vector projection): (p·q / |q|²)·q = (5/2)(1, 1) = 2.5i + 2.5j. **Answer: 5/√2 ≈ 3.54** (vector form 2.5i + 2.5j).

### Q17 [4] p = i + 2m j + m k and q = 4i − 2j + m k are perpendicular. Find m.

Perpendicular means the dot product is 0.

```
p · q = 1·4 + (2m)(−2) + m·m = 4 − 4m + m² = 0
(m − 2)² = 0
m = 2
```

Check: p = (1, 4, 2), q = (4, −2, 2), p·q = 4 − 8 + 4 = 0 ✓. **m = 2.**

### Q18 [4] a = 2i − 3j + k, b = 3i + j − 2k. Find cos θ.

```
a · b = 2·3 + (−3)·1 + 1·(−2) = 6 − 3 − 2 = 1
|a| = √(4 + 9 + 1) = √14        |b| = √(9 + 1 + 4) = √14
cos θ = (a · b) / (|a||b|) = 1 / 14 = 0.0714
```

**cos θ = 1/14** (θ ≈ 85.9°).

### Q19 [4] Area of the triangle (−2, 2), (1, 5), (6, −1)

Area = half the magnitude of the cross product of two edge vectors.

```
e1 = (1, 5) − (−2, 2) = (3, 3)
e2 = (6, −1) − (−2, 2) = (8, −3)
2D cross product: e1.x·e2.y − e1.y·e2.x = 3·(−3) − 3·8 = −9 − 24 = −33
Area = ½·|−33| = 16.5
```

**Area = 16.5 square units.** (Same result from the shoelace formula ½|x1(y2 − y3) + x2(y3 − y1) + x3(y1 − y2)| = ½|−12 − 3 − 18|.)

### Q20 [4] Multiply the quaternions (2 + i − 3k)(1 + 5j)

Expand term by term, keep the order, and use ij = k, kj = −i.

```
(2 + i − 3k)(1 + 5j)
= 2·1 + 2·5j + i·1 + i·5j + (−3k)·1 + (−3k)(5j)
= 2 + 10j + i + 5(ij) − 3k − 15(kj)
= 2 + 10j + i + 5k − 3k − 15(−i)
= 2 + 16i + 10j + 2k
```

**Answer: 2 + 16i + 10j + 2k.** Quaternion multiplication is not commutative: the other order gives 2 − 14i + 10j − 8k.

## Section C (long questions)

### Q21 Curve and animation

**(a) [3] Sample a point at t = 0.25 from four control points (1, −2, 0), (2, −1, 1), (3, 0, 2), (4, 1, 3).**

Five equations are offered. Four control points means a **cubic** Bezier curve, and we want a *point*, not a derivative, so the right one is

```
B(t) = (1 − t)³P0 + 3(1 − t)²t·P1 + 3(1 − t)t²·P2 + t³P3
```

(The others: (1−t)P0 + tP1 is linear with 2 points; (1−t)²P0 + 2(1−t)tP1 + t²P2 is quadratic with 3 points; the two with (P1 − P0) terms are the derivatives B′(t), which give velocity, not position.)

```
t = 0.25, 1 − t = 0.75
weights: 0.75³ = 0.421875     3·0.75²·0.25 = 0.421875
         3·0.75·0.25² = 0.140625     0.25³ = 0.015625     (they add up to 1 ✓)

x = 0.421875·1 + 0.421875·2 + 0.140625·3 + 0.015625·4      = 1.75
y = 0.421875·(−2) + 0.421875·(−1) + 0.140625·0 + 0.015625·1 = −1.25
z = 0.421875·0 + 0.421875·1 + 0.140625·2 + 0.015625·3      = 0.75
```

**B(0.25) = (1.75, −1.25, 0.75).** Quick check: the four points are evenly spaced on a straight line, so the curve is that line and B(t) = P0 + 3t·(1, 1, 1) = (1.75, −1.25, 0.75) ✓.

**(b) [4] Draw and explain how to generate a road like Cities: Skylines from a Bezier curve (mesh and texture).**

From Lecture 6 slides 7 to 13.

```
 top view                         one segment = one quad = two triangles

      left edge                       L(i) ●────────● L(i+1)      UV: u = 0 on the left edge,
   ●────●────●────●                        │ ╲      │                 u = 1 on the right edge,
   ·    ·    ·    ·   ← centre curve       │   ╲    │                 v = distance along the road
   ●────●────●────●      B(t) sampled      │     ╲  │
      right edge         at t = 0, 1/N,…  R(i) ●────● R(i+1)

      B(tᵢ) ±  (w/2)·binormal,   binormal = normal × tangent
```

1. **Sample the curve.** Split t from 0 to 1 into N segments and compute the centre points B(tᵢ).
2. **Tangent** at each sample: B′(tᵢ) normalised, or numerically (B(tᵢ + ε) − B(tᵢ)) normalised.
3. **Sideways direction.** binormal = normal × tangent, where the normal is the road's up vector (0, 1, 0) on flat ground.
4. **Vertices.** At each sample make two vertices: left = B(tᵢ) − (w/2)·binormal and right = B(tᵢ) + (w/2)·binormal, with w the road width.
5. **Triangles.** Each pair of neighbouring samples gives a quad made of two triangles. List the vertex indices in the engine's winding order (Unity is clockwise) so the face points up.
6. **Normals.** Every vertex normal is the up vector, so lighting works.
7. **Texture.** Give each vertex a UV: u = 0 on the left edge and 1 on the right edge. For v, do **not** use t (segments have different lengths, so the texture would stretch). Use the **cumulative distance along the curve** times a ratio, and let the texture repeat. Then assign the road material.

**(c) [2] How blend shape works.** Keep a neutral mesh N and a set of sculpted poses Pᵢ with the same vertices. Store the differences Dᵢ = Pᵢ − N. The displayed mesh is M = N + Σ wᵢDᵢ, where each weight wᵢ (0 to 1) is animated or set by a slider. A difference is 0 for vertices the pose does not use, so shapes act locally and can be mixed.

```
 neutral N        pose P1 "smile"       result with w1 = 0.5
   .---.              .---.                  .---.
  | o o |            | o o |                | o o |
  | --- |            | \_/ |                | ‿   |     each mouth vertex moved half-way:
   '---'              '---'                  '---'      M = N + 0.5·(P1 − N)
```

**(d) [2] One use each.** Blend shape: **facial expressions and lip-sync** (also a character-creator face editor, muscle bulges), where shapes are local and no bone structure fits. Skeletal deformation: **whole-body motion** such as walking, running, attacking, where limbs rotate about joints and animations can be shared between characters.

### Q22 Procedural content generation

**(a) [1] Noise used for terrain.** **Perlin noise** (accepted variants: layered or fractal Perlin noise, simplex noise).

**(b) [8] Pseudo-code for a voxel chunk with rock, dirt and grass layers.** This follows the PCG lab. Assume `AddVoxel(position, type)` adds one textured cube to the chunk mesh and `LayeredPerlinNoise(x, z, seedOffset)` returns a smooth height.

```
CHUNK_SIZE = 16                                   // voxels per side of the chunk

function GenerateChunk(chunkOrigin):
    for x = 0 to CHUNK_SIZE - 1:
        for z = 0 to CHUNK_SIZE - 1:

            // world position of this column, so neighbouring chunks line up seamlessly
            wx = chunkOrigin.x + x
            wz = chunkOrigin.z + z

            // 1. height of the rock surface: smooth hills from layered Perlin noise
            rockHeight = LayeredPerlinNoise(wx, wz, seedOffset = (0, 0))

            // 2. thickness of the dirt on top of the rock: a second noise sample with a
            //    different offset, so dirt thickness does not simply copy the rock shape
            dirtThickness = LayeredPerlinNoise(wx, wz, seedOffset = (100, 100))

            // 3. fill the column from the bottom up
            for y = 0 to CHUNK_SIZE - 1:
                wy = chunkOrigin.y + y

                if      wy <= rockHeight:                     AddVoxel((x, y, z), "rock")
                else if wy <= rockHeight + dirtThickness:     AddVoxel((x, y, z), "dirt")
                else if wy <= rockHeight + dirtThickness + 1: AddVoxel((x, y, z), "grass")  // one block of grass on top
                else:                                         continue                      // air: add nothing

    // 4. upload the lists built by AddVoxel to the mesh
    mesh.vertices  = verts
    mesh.uv        = uvs          // each face picks its tile from the texture atlas
    mesh.triangles = tris
    mesh.RecalculateNormals()

function LayeredPerlinNoise(x, z, seedOffset):
    value = 0; amp = amplitude; freq = frequency
    for i = 0 to octaveCount - 1:
        value += amp * PerlinNoise(x * freq + seedOffset.x, z * freq + seedOffset.y)
        amp  *= persistence        // each octave is smaller
        freq *= lacunarity         // and more detailed
    return value
```

```
 side view of one slice of the chunk          G = grass (1 block)
                                              D = dirt  (thickness from noise 2)
        G G                                   R = rock  (height from noise 1)
      G D D G G        G G
    G D D R D D G    G D D G
    D R R R R D D G G D R D
    R R R R R R R D D R R R
    R R R R R R R R R R R R
```

Marks are for: looping over the voxels of the chunk; using coherent (Perlin) noise sampled at world x, z for the surface height; comparing y with the height to choose rock / dirt / grass / air; using a second noise or offset for the dirt layer; calling the helper; a short explanation.

**(c) [2] Trees on top of the terrain.** When a column's top grass block is created, decide whether a tree stands there: sample another Perlin noise (different seed offset) at (wx, wz) and place a tree if it exceeds a threshold, with a random number in the comparison, e.g. `noise > Random(0.75, 1)`. Instantiate a tree prefab one block above the grass, with a random model, scale and rotation. The noise makes trees appear in clusters, like forests. (A tree can also be built from voxels: a trunk column plus a blob of leaf blocks.)

**(d) [2] Why does the lighting on the generated cube look strange, and how to fix it?**

The figure is not released; it is the "smoothed cube" case from Lecture 6 slides 17 to 20. The cube was built with only **8 shared vertices**, so each vertex has **one normal that is the average of the three faces** meeting there. Lighting is interpolated from those averaged normals, so each flat face shows a smooth gradient as if the cube were a ball, and the edges look soft and wrong.

Fix: **do not share vertices between faces**. Give every face its own 4 vertices (24 in total, or 36 if each triangle has its own 3), each with the **face normal**, then recalculate the normals. Now every face is lit flat with hard edges. (If normals were simply never set or calculated, the fix is to call RecalculateNormals or set them by hand.)

### Q23 Game analysis [4]

"Look at the game in the figure and list four techniques it uses and where. Generic answers such as 'C# coding' are not accepted." The figure is not released, so here is the method and a model answer for a typical open-world screenshot.

Method: scan the picture for **ground, character, enemies, water/sky, effects** and name one course technique for each, with where you see it.

1. **Terrain**: the hills are generated from a **height map / layered Perlin noise**, with **LOD or tessellation** for distant ground.
2. **Character**: the hero is animated with **skeletal deformation (linear blend skinning)** driven by an **animation state machine / blend tree**; the face uses **blend shapes**; feet are placed on slopes with **inverse kinematics**.
3. **Enemies**: they find their way with **A\* on a navigation mesh** and decide what to do with a **behaviour tree or FSM**, sensing the player with a **sight cone**.
4. **Water and effects**: the lake uses **screen-space reflection** and a **depth-texture** fade at the shore; bullet marks and dirt are **decals**; smoke is a **particle system of billboards**; the sky is a **skybox**.

Other strong picks: Bezier curves or splines for roads and rails, toon shading with outlines, baked lightmaps and light probes, capsule colliders with ray casts, flocking for birds.

### Q24 Rendering

**Data.** v = (−0.5, −1, 5). Model: (1) rotate counter-clockwise about z by 20°; (2) scale by (0.75, 6, 3); (3) move by (1, 1.5, 1.5). Camera: rotated clockwise about x by 25°, moved by (−1, 2, −1). HFOV 80°, near 0.5, far 10, screen 1600 × 900.

**(a) [4] World space.** v_w = T(1, 1.5, 1.5) · S(0.75, 6, 3) · Rz(−20°) · v.

```
Rz(−20°): cos = 0.9397, sin = −0.3420
    x' = 0.9397·(−0.5) − (−0.3420)(−1) = −0.4698 − 0.3420 = −0.8119
    y' = −0.3420·(−0.5) + 0.9397·(−1)  =  0.1710 − 0.9397 = −0.7687
    z' = 5
Scale:      (−0.8119·0.75, −0.7687·6, 5·3) = (−0.6089, −4.6121, 15)
Translate:  (−0.6089 + 1, −4.6121 + 1.5, 15 + 1.5)
```

**v_w = (0.3911, −3.1121, 16.5, 1)**

**(b) [4] View space.** C = T(−1, 2, −1) · Rx(+25°), so C⁻¹ = Rx(−25°) · T(1, −2, 1).

```
Undo the move:   (0.3911 + 1, −3.1121 − 2, 16.5 + 1) = (1.3911, −5.1121, 17.5)
Rx(−25°): cos = 0.9063, sin = −0.4226
    x' = 1.3911
    y' = 0.9063·(−5.1121) − (−0.4226)·17.5 = −4.6331 + 7.3958 = 2.7627
    z' = −0.4226·(−5.1121) + 0.9063·17.5   =  2.1605 + 15.8604 = 18.0209
```

**v_e = (1.3911, 2.7627, 18.0209, 1)**

**(c) [5] NDC.**

```
r = 0.5·tan 40° = 0.5·0.8391 = 0.4195        aspect = 1600/900 = 1.7778        t = 0.2360
n/r = 1.1918     n/t = 2.1187     (f+n)/(f−n) = 10.5/9.5 = 1.1053     −2fn/(f−n) = −10/9.5 = −1.0526

x_c = 1.1918·1.3911             = 1.6578
y_c = 2.1187·2.7627             = 5.8532
z_c = 1.1053·18.0209 − 1.0526   = 18.8652
w_c = 18.0209

v_ndc = (1.6578, 5.8532, 18.8652) / 18.0209 = (0.0920, 0.3248, 1.0469)
```

**v_NDC = (0.0920, 0.3248, 1.0469)**

**(d) [2] Pixel.** p = ((0.0920 + 1)/2·1600, (0.3248 + 1)/2·900) = **(873.6, 596.2)**.

**(e) [3] Seeable?** **No.** x and y are inside [−1, 1], but z_ndc = 1.0469 > 1. The vertex is **beyond the far clipping plane**: its view-space depth is 18.02 while far = 10. To make it seeable without moving the vertex, **increase the far plane** to more than 18.02 (for example f = 20 gives z_ndc = 0.994, inside). Moving the camera forward by at least 8.02 units along its view direction would also bring the vertex within range, since only the vertex must stay where it is.

**(f) [2] Object, world, view and NDC space.**

- **Object (local/model) space**: coordinates relative to the model's own origin, as made in the modelling tool. The artist only cares about the model.
- **World space**: one global frame for the whole scene. The model's world transform (TRS, through its parent chain) places every object relative to the others.
- **View space**: everything re-expressed from the camera's point of view (camera at the origin looking along +z), obtained with the inverse camera matrix, because we only care about what the camera sees.
- **NDC space**: after projection and perspective division, the viewing frustum becomes a cube from −1 to 1 on each axis. It is resolution-independent, makes clipping a simple range test, and maps easily to pixels.

Practical purpose: local space lets a model be built once and reused, moved, rotated and parented without editing its vertices; world space lets objects interact; view and NDC spaces make projection, clipping and depth testing simple.

**(g) [0.5] The other rendering method.** **Ray tracing.**

**(h) [1.5] Forward vs deferred rendering.**

- **Forward**: rasterize each object, **shade every fragment** as it is produced, then the z-buffer decides which survives. Fragments that end up hidden were shaded for nothing, and every object is shaded against every light.
- **Deferred**: first rasterize only the geometry information of the **visible** fragments (position/depth, normal, albedo) into buffers (the G-buffer); then shade **once per screen pixel** using those buffers.
- **Benefit of deferred**: lighting cost depends on the number of pixels, not on objects × lights, so it **handles many lights much better** and wastes no shading on hidden fragments. Costs: more memory for the buffers, and transparent objects are harder to handle. Unity defaults to forward, Unreal to deferred.

---

# 2023-24 paper (Dr Ng and Dr Sin, 2 hours)

Questions 1 to 3 were set by a co-lecturer who is not teaching this year, so their style is unlikely to return. Questions 4 and 5 are Dr Sin's and match the later papers closely.

## Q4 Rendering pipeline

**Data.** v = (7, −0.8, −2.2). Model: (1) rotate counter-clockwise about x by 10°; (2) scale by (0.5, 2, 0.5); (3) move by (3, 1, 4). Camera: rotated counter-clockwise about z by 15°, moved by (7, −2, 1). HFOV 75°, near 2.5, far 100, screen 1200 × 800.

**(a) [4] World space.** v_w = T(3, 1, 4) · S(0.5, 2, 0.5) · Rx(−10°) · v.

```
Rx(−10°): cos = 0.9848, sin = −0.1736
    x' = 7
    y' = 0.9848·(−0.8) − (−0.1736)(−2.2) = −0.7878 − 0.3820 = −1.1699
    z' = −0.1736·(−0.8) + 0.9848·(−2.2)  =  0.1389 − 2.1666 = −2.0277
Scale:      (3.5, −2.3397, −1.0138)
Translate:  (6.5, −1.3397, 2.9862)
```

**v_w = (6.5, −1.3397, 2.9862, 1)**

**(b) [4] View space.** C = T(7, −2, 1) · Rz(−15°), so C⁻¹ = Rz(+15°) · T(−7, 2, −1).

```
Undo the move:   (6.5 − 7, −1.3397 + 2, 2.9862 − 1) = (−0.5, 0.6603, 1.9862)
Rz(+15°): cos = 0.9659, sin = 0.2588
    x' = 0.9659·(−0.5) − 0.2588·0.6603 = −0.4830 − 0.1709 = −0.6538
    y' = 0.2588·(−0.5) + 0.9659·0.6603 = −0.1294 + 0.6378 =  0.5083
    z' = 1.9862
```

**v_e = (−0.6538, 0.5083, 1.9862, 1)**

**(c) [5] NDC.**

```
r = 2.5·tan 37.5° = 2.5·0.7673 = 1.9183       aspect = 1.5       t = 1.2789
n/r = 1.3032     n/t = 1.9548     (f+n)/(f−n) = 102.5/97.5 = 1.0513     −2fn/(f−n) = −500/97.5 = −5.1282

x_c = 1.3032·(−0.6538)          = −0.8521
y_c = 1.9548·0.5083             =  0.9937
z_c = 1.0513·1.9862 − 5.1282    = −3.0402
w_c = 1.9862

v_ndc = (−0.8521, 0.9937, −3.0402) / 1.9862 = (−0.4290, 0.5003, −1.5307)
```

**v_NDC = (−0.4290, 0.5003, −1.5307)**

**(d) [2] Pixel.** p = ((−0.4290 + 1)/2·1200, (0.5003 + 1)/2·800) = **(342.6, 600.1)**.

**(e) [3] Seeable?** **No.** z_ndc = −1.53 < −1: the vertex is **closer to the camera than the near plane** (view depth 1.99, near = 2.5), so it is clipped. Fix without moving the vertex: **reduce the near plane** below 1.99 (for example n = 1 gives z_ndc = 0.003, inside). Moving the camera backwards also works.

**(f) [2] Name the process, the other method, and the differences.** The process is **rasterization** (the rasterization pipeline). The other method from class is **ray tracing**.

| | Rasterization | Ray tracing |
|---|---|---|
| Idea | Project every triangle onto the screen, find which pixels it covers, resolve visibility with the z-buffer | Shoot a ray from the camera through every pixel, find what it hits, bounce it |
| Loop | For each object, which pixels? | For each pixel, which object? |
| Speed | Fast, the standard for real-time games | Slow, classically for offline rendering (Blender) |
| Light effects | Reflection, refraction, soft shadows and global illumination need tricks | They come naturally from bouncing rays, so the picture is more realistic |

The two can be mixed, as in Unreal's real-time ray tracing.

## Q5 Implementation

**(a) [0.5]** The road curvature is modelled with a **Bezier curve** (a spline of Bezier curves).

**(b) [0.5]** Three points (start, middle, end) means a **quadratic** Bezier curve: `B(t) = (1 − t)²P0 + 2(1 − t)t·P1 + t²P2`. The middle point is the control point that pulls the curve. (The linear form needs 2 points, the cubic needs 4, and the B′(t) forms are derivatives.)

**(c) [7] Vertices of the second road segment.** P0 = (1, 0, 2), P1 = (3.8, 0, 0.5), P2 = (7, 0, 4); 10 segments; width ≈ 1; ε = 0.001.

10 segments means samples at t = 0, 0.1, 0.2, …, 1. The **second** segment runs from **t = 0.1 to t = 0.2**.

```
Centre points
B(0.1) = 0.81·P0 + 0.18·P1 + 0.01·P2 = (0.81 + 0.684 + 0.07, 0, 1.62 + 0.09 + 0.04) = (1.564, 0, 1.75)
B(0.2) = 0.64·P0 + 0.32·P1 + 0.04·P2 = (0.64 + 1.216 + 0.28, 0, 1.28 + 0.16 + 0.16) = (2.136, 0, 1.60)

Tangents by numerical approximation, d = normalize( B(t + ε) − B(t) )
t = 0.1:  B(0.101) − B(0.1) = (0.005680, 0, −0.001995)   →  d = (0.9435, 0, −0.3314)
t = 0.2:  B(0.201) − B(0.2) = (0.005760, 0, −0.000995)   →  d = (0.9854, 0, −0.1702)

Sideways ("right") direction with the given cross product, binormal = normal × tangent, normal = (0, 1, 0):
(0, 1, 0) × (dx, 0, dz) = (dz, 0, −dx)
t = 0.1:  b = (−0.3314, 0, −0.9435)
t = 0.2:  b = (−0.1702, 0, −0.9854)

Vertices = centre ± (width / 2)·b = centre ± 0.5·b
v0 = B(0.1) − 0.5·b = (1.7297, 0, 2.2218)     left,  start of the segment
v1 = B(0.1) + 0.5·b = (1.3983, 0, 1.2782)     right, start
v2 = B(0.2) − 0.5·b = (2.2211, 0, 2.0927)     left,  end
v3 = B(0.2) + 0.5·b = (2.0509, 0, 1.1073)     right, end
```

```
 top view (x to the right, z up the page)

   z
 2.2 |  v0 ●━━━━━━━━━● v2
     |      ╲   →    ╲            → = travel direction
 1.7 |       ╲ B(0.1) ╲ B(0.2)
     |        ╲        ╲
 1.2 |      v1 ●━━━━━━━━● v3
     +-------------------------- x
         1.4   1.7   2.1  2.2
```

The exact derivative B′(t) = 2(1 − t)(P1 − P0) + 2t(P2 − P1) gives the same directions to three decimals, so either method is accepted. Which side you call "left" depends on the order of the cross product; state your choice.

**(d) [3] Data passed to the mesh for this segment** (anti-clockwise winding, lighting, textured).

```
Vertices:   [v0, v1, v2, v3]  as above

Triangles (anti-clockwise when seen from above, the side the normal points to):
            f0 = [v1, v3, v2]        f1 = [v1, v2, v0]
            as an index list: [1, 3, 2,  1, 2, 0]

Normals (needed because there is lighting): n0 = n1 = n2 = n3 = (0, 1, 0)

UVs (the road tile in the 1024 × 1024 atlas spans x: 0 to 256, y: 300 to 812):
            u from 0/1024 = 0 to 256/1024 = 0.25,   v from 300/1024 = 0.293 to 812/1024 = 0.793
            uv0 = (0,    0.293)    left,  start
            uv1 = (0.25, 0.293)    right, start
            uv2 = (0,    0.793)    left,  end
            uv3 = (0.25, 0.793)    right, end
```

The road tile's lane markings run vertically in the atlas, so v goes along the road and u across it.

**(e) [1] The shader code: what are `background_z` and `deltaDepth`?**

```
float3 ndc = (i.clipPos.xyz / i.clipPos.w);         // perspective division: this fragment in NDC
float my_z = i.clipPos.w;                           // w_clip equals view-space z: this fragment's own depth
float background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, ndc.xy));
float deltaDepth = (background_z - my_z);
return fixed4(deltaDepth, deltaDepth, deltaDepth, 1);
```

- `background_z` is the **depth of the scene already drawn behind this fragment**: the camera depth texture (a copy of the z-buffer) is sampled at this fragment's screen position, and `LinearEyeDepth` converts the stored non-linear value into a linear distance from the camera.
- `deltaDepth` is **how far the background surface lies behind this fragment**: background depth minus the fragment's own depth. On a water plane it is the amount of water between the surface and the bottom.
- The shader outputs it as grey: black where the object touches the scene behind it, brighter where the gap is larger. It is the base of depth fog in water, shoreline foam, intersection highlights and soft particles.

**(f) [5] Ray-sphere intersection, the hit point p, and the reflection.** Given r_o, r_d (unit), s_c, s_r.

Use the method of the 2025-26 Q18(a) answer with these symbols:

```
L    = s_c − r_o
t_ca = L · r_d                      if t_ca < 0: no intersection (sphere behind the ray)
d    = √(|L|² − t_ca²)              if d > s_r: no intersection (ray passes outside)
t_hc = √(s_r² − d²)
t0   = t_ca − t_hc                  (t1 = t_ca + t_hc is the exit point)
p    = r_o + t0·r_d                 the point of intersection
n    = (p − s_c) / s_r              unit normal at p
r    = r_d − 2(r_d · n)·n           reflected direction (r_d and n are unit vectors)
```

The reflected ray starts at p and travels along r. Draw the figure from Q18(a) and add n at p and the outgoing ray r, with equal angles on both sides of n.

```
        incoming r_d ╲     n     ╱ reflected r
                      ╲    ↑    ╱
                       ╲ θ | θ ╱          angle in = angle out
                        ╲  |  ╱
            ─ ─ ─ ─ ─ ─ ─ ●p ─ ─ ─ ─ ─ ─  sphere surface
```

Using the earlier numbers (p = (0, 0, 3.268), n = (−0.5, 0, −0.866), r_d = (0, 0, 1)): r_d·n = −0.866, so r = (0, 0, 1) − 2(−0.866)(−0.5, 0, −0.866) = (−0.866, 0, −0.5).

**(g) [2] Four techniques in a screenshot.** Same method and model answer as 2024-25 Q23 above. Use the sentence pattern the paper gives: "it used *technique* for *purpose* for *what you see*".

**(h) [1] MDA.** MDA = Mechanics (rules and components), Dynamics (run-time behaviour when the player interacts), Aesthetics (the emotions evoked). It helps because the designer can decide the target feeling first and work backwards to the dynamics and mechanics that produce it, and can analyse why an existing game feels the way it does.

## Q1 to Q3 in brief (co-lecturer's questions)

These are opinion-style essays. Outline answers:

- **Q1(a) Safety for a Squid Game bridge scene.** VR: a clear play boundary (guardian), padded floor, no real height, harness or seated option for the fall, comfort settings against motion sickness, session limits, a way to stop instantly. Physical: low platforms over foam pits or nets, harnesses, staff supervision, health screening.
- **Q1(b) Full-body motion capture input.** Optical markers with infrared cameras, inertial (IMU) trackers on limbs, headset and controller tracking with inverse kinematics to fill in the body, camera-based AI pose estimation, haptic vests. They map the real body to the avatar, which raises presence and lets gestures (walking, balancing, dodging) be the game input.
- **Q1(c) IP crossovers and society.** They pull fans of one property into another community, create shared events and social talk, drive spending through limited-time items (fear of missing out), and shape identity and behaviour through recognisable characters.
- **Q2(a) Collider for an action RPG character.** A **capsule collider**: it is cheap to test, its round bottom slides over steps and slopes without snagging, it has no corners to catch on walls, and it stays stable when the character turns. Weapons use small box or sphere hit boxes; the static world uses mesh or box colliders.
- **Q2(b) Why the normal is (0, 1, 0).** The capsule is aligned with the world up axis and the character stands on ground whose contact normal points up. Up is (0, 1, 0) in a y-up engine, and the character controller keeps the capsule upright, so slope angle is measured against that vector.
- **Q2(c) "Ascend" feature.** Ray cast upwards from the character; if it hits a ceiling within range, read the hit normal n and test `dot(n, (0, −1, 0))` close to 1 (a fairly flat ceiling). Ray cast from above downwards to find the top surface and check there is free standing space with an upward-facing normal. If all tests pass, move the character up through the geometry along (0, 1, 0) to the top point; otherwise refuse.
- **Q3(a) Genetic algorithm for breeding.** Chromosome = the creature's trait genes; crossover mixes the two parents' genes, mutation flips a gene with small probability, selection keeps offspring with high fitness. Fitness example: `w1·rarity + w2·trait diversity + w3·market demand − w4·similarity to parents`.
- **Q3(b), (c).** Marketplaces mix both: random outcomes and speculation resemble gambling, while pricing and supply-demand teach investing. Cross-game NFT assets need shared standards and each game must agree to honour them; they promise persistent ownership but raise balance, art-style and business-model problems.

---

## What the three papers have in common

| Topic | 2023-24 | 2024-25 | 2025-26 |
|---|---|---|---|
| Rendering pipeline calculation | Q4 (20) | Q24 (20) | Q14 (17) |
| Why the vertex is not seeable | too near (z < −1) | too far (z > 1) | outside the side (x > 1) |
| Bezier curve / road / animation | Q5a–d (11) | Q21 (11) | Q11 (14) |
| PCG pseudo-code | (road mesh) | Q22 (13) | Q13 (10) |
| Ray-sphere | Q5f (5) | | Q18 (10) |
| MDA / game analysis | Q5g, h (3) | Q23 (4+) | Q16 (10) |
| Rotation / quaternion | | Q20 (4) | Q12, Q17 (16) |
| Shader (depth, SSR, decal) | Q5e (1) | | Q15 (3) |
| Vector maths | | Q16–19 (16) | inside other questions |

The visibility part has used three of the possible failure cases. The ones not yet used are **outside the top or bottom (|y| > 1)**, **behind the camera (w ≤ 0)**, and **actually visible**. Be ready to explain each.

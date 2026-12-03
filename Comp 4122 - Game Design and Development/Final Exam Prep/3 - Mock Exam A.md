# Mock Exam A

> Written in the format of the 2025-26 paper: 3 hours, Section A 10 multiple-choice questions (20%), Section B 8 long questions (80%). This mock stays close to the topics the past papers used, with new numbers and the variants most likely to appear next. All answers were checked with Python.
> **How to sit it:** 3 hours, closed book, scientific calculator in degree mode. Write full working. Then mark yourself with the solutions in Part 2.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

Conventions for the whole paper: left-handed coordinate system like Unity (x right, y up, z forward); the matrices below are used for all questions.

```
S = | a11 0   0   0 |   T = | 1 0 0 t41 |   P = | n/r 0   0            0          |
    | 0   a22 0   0 |       | 0 1 0 t42 |       | 0   n/t 0            0          |
    | 0   0   a33 0 |       | 0 0 1 t43 |       | 0   0   (f+n)/(f−n)  −2fn/(f−n) |
    | 0   0   0   1 |       | 0 0 0 1   |       | 0   0   1            0          |

Rx = | 1 0     0    0 |   Ry = |  cos θ 0 sin θ 0 |   Rz = | cos θ −sin θ 0 0 |
     | 0 cos θ −sin θ 0 |      |  0     1 0     0 |        | sin θ  cos θ 0 0 |
     | 0 sin θ  cos θ 0 |      | −sin θ 0 cos θ 0 |        | 0      0     1 0 |
     | 0 0     0    1 |        |  0     0 0     1 |        | 0      0     0 1 |

q = cos(θ/2) + sin(θ/2)(x i + y j + z k)
SLERP(t; qA, qB) = sin((1−t)θ)/sin(θ) · qA + sin(tθ)/sin(θ) · qB,  θ = arccos(qA · qB)
i² = j² = k² = ijk = −1, ij = k, jk = i, ki = j, ji = −k, kj = −i, ik = −j
```

---

# Part 1 — Question paper

## Section A. Multiple choice (20%, 2 marks each)

**1.** In Unity's Transform component, the local matrix of an object is built as

- A. L = S · R · T
- B. L = T · R · S
- C. L = R · T · S
- D. L = T · S · R

**2.** Two large planes are placed almost on top of each other. They flicker when the camera is far away but look fine close up. The best explanation is

- A. The anti-aliasing sample count is too low
- B. The triangles have the wrong winding order
- C. Depth-buffer precision is lower far from the near plane, so the depth test cannot decide which plane is in front
- D. The planes use different materials

**3.** Which statement about anti-aliasing is correct?

- A. FXAA renders the scene at a higher resolution and downsamples it
- B. SSAA detects edges in the final image and blurs them
- C. MSAA takes several samples per pixel and blends colours by how many samples a triangle covers
- D. MSAA is more expensive than SSAA

**4.** A cubic Bezier curve has control points P0, P1, P2, P3. Its velocity (derivative) at t = 0 is

- A. P1 − P0
- B. 2(P1 − P0)
- C. 3(P1 − P0)
- D. 3(P3 − P0)

**5.** In layered Perlin noise, **persistence** controls

- A. How much the frequency grows from one octave to the next
- B. How much the amplitude shrinks from one octave to the next
- C. The number of octaves
- D. The random seed offset

**6.** With Euler angles applied in the order z, then x, then y, gimbal lock occurs when

- A. The rotation about z is 90°
- B. The rotation about x is 90°
- C. The rotation about y is 90°
- D. Any two angles are equal

**7.** In a behaviour tree, a **selector** (fallback) node

- A. Runs all of its children in order and fails if any child fails
- B. Runs its children in order and succeeds as soon as one child succeeds
- C. Picks a child at random
- D. Runs all children in parallel

**8.** A small, very fast bullet passes straight through a thin wall without a collision being reported. This problem is called

- A. Error creep
- B. Z-fighting
- C. Tunnelling
- D. Gimbal lock

**9.** In the MDA framework, "the weapon may break in the middle of a fight, so players keep switching weapons" is an example of

- A. Mechanics
- B. Dynamics
- C. Aesthetics
- D. Agency

**10.** World of Warcraft changed "play too long and you get a 50% XP penalty" into "rest and you get a 100% XP bonus". The numbers behind both systems are the same. Players hated the first and loved the second because of

- A. Flow
- B. Ludonarrative dissonance
- C. Framing (with loss aversion)
- D. Play equity

## Section B. Long questions (80%)

### Question 11. Animation (14 marks)

a) [3 marks] A UI panel slides from position (100, 50) to (400, 250) in 0.8 s with a linear transition. Where is the panel 0.2 s after the transition starts?

b) [2 marks] The designer says the linear transition "feels robotic". Name the kind of function that fixes this, and the principle of animation it follows.

c) [5 marks] A cubic Bezier curve has control points P0 = (0, 0), P1 = (1, 3), P2 = (4, 3), P3 = (5, 0). Using the de Casteljau algorithm, find the point at t = 0.5. Show every intermediate point. Then give the direction of travel at that point.

d) [4 marks] A second cubic Bezier curve is attached at P3 to form a spline. Explain, with an illustration, the three common ways of connecting them (broken, aligned, mirrored) and the continuity each gives. Where must the first handle Q1 of the second curve be placed for a mirrored connection?

### Question 12. Quaternion rotation (8 marks)

a) [5 marks] Using a quaternion, rotate the point p = (0, 1, 0) by 90° about the x-axis. Show the quaternion, its conjugate and the multiplication steps.

b) [3 marks] Give two advantages of quaternions over Euler angles and one advantage of Euler angles over quaternions. Then explain what goes wrong when the Euler angles (0, 280, 0) are linearly interpolated to (0, 20, 0).

### Question 13. Procedural content generation (10 marks)

a) [8 marks] You are making a Minecraft-like world. **Present your solution with pseudo-code** for generating one chunk that has: a layer of bedrock at the very bottom (y = 0), stone above it, a layer of dirt on the stone, one block of grass on top, and **water** filling every empty block below a fixed sea level. Then **explain** how your code works. You may assume helper functions such as `AddVoxel(position, "stone")` and a Perlin noise function. Illustrations are welcome.

b) [2 marks] Your terrain looks like smooth rolling hills with no small detail. Which noise parameters would you change, and what does each one do?

### Question 14. Rendering (17 marks)

A vertex v = (2, 1, −1) is in the virtual world. Transformations are applied to it in this order: (1) rotate clockwise about the y-axis by 30°; (2) scale by (2, 1, 2); (3) move by (−1.5, 0.5, 6). A camera is rotated counter-clockwise about the y-axis by 15° and moved by (0, 1, −2). The camera has a horizontal field of view of 90°, clipping planes at 1 and 50, and the screen is 1920 × 1080.

Show the steps, using homogeneous matrices and vectors where applicable.

a) [4 marks] Calculate the vertex in world space v_w.
b) [4 marks] Calculate the vertex in view space v_e.
c) [5 marks] Calculate the NDC of the vertex v_NDC after projection.
d) [2 marks] Calculate the pixel coordinate p.
e) [2 marks] Explain whether the vertex is seeable. If the far plane were changed to 3, would it still be seeable? Why?

### Question 15. Visual effect (3 marks)

a) [2 marks] A semi-transparent object with colour (1.0, 0.5, 0.0) and alpha 0.25 is drawn over a background of colour (0.2, 0.4, 0.6). Calculate the blended colour with standard alpha blending.

b) [1 mark] A terrain made by marching cubes has no UV coordinates. Name the technique that textures it by projecting a texture along the three axes and mixing by the surface normal.

### Question 16. Game design analysis (10 marks)

a) [5 marks] In your own words, explain flow theory and the flow channel, with a diagram, and what it means for the difficulty of a game.

b) [5 marks] In a kart racing game, the player in first place can be hit by a special item (a "blue shell") that only targets the leader. Many players say they hate it. Using game design theory from the course, explain why the designers keep it in the game.

### Question 17. Quaternion SLERP (8 marks)

A point p = (2, 0, 1) is animated by rotation for 4 seconds. The animation starts with a 20° rotation about the axis r_A = (0, 1, 0) and ends with a 60° rotation about the axis r_B = (0.6, 0, 0.8). Both axes are normalized. Using SLERP, where is the point at second 1?

### Question 18. Ray (10 marks)

a) [8 marks] Explain and illustrate (with a figure) how to check whether a ray has hit an **axis-aligned box**, and if it has, where. Show the mathematical steps. Then apply your method in 2D to the ray with origin O = (0, 0) and direction D = (1, 0.5) and the box with minimum corner (2, 1) and maximum corner (4, 3).

b) [2 marks] A scene is described by two signed distance functions, SDF_A and SDF_B. Write the SDF of their union, and explain in one or two sentences how sphere tracing uses an SDF to find a hit.

---

# Part 2 — Solutions and marking guide

## Section A

| Q | Answer | Why |
|---|---|---|
| 1 | **B** | Unity uses a TRS matrix, L = T·R·S: scale first, then rotate, then translate (the rightmost matrix acts first). Lecture 1 slide 88. |
| 2 | **C** | Z-fighting. The z-buffer is more accurate near the near plane; far away two close depths map to the same stored value. Lecture 3 slides 57 to 60. |
| 3 | **C** | A describes SSAA, B describes FXAA, and MSAA is cheaper than SSAA. Lecture 3 slides 67 to 70. |
| 4 | **C** | For a cubic the end velocity is 3(P1 − P0); for a quadratic it is 2(P1 − P0). Lecture 2 slides 51 to 52. |
| 5 | **B** | `amplitude *= persistence`. Lacunarity multiplies the frequency. Lecture 6 slide 35. |
| 6 | **B** | The lock happens when the **middle** axis of the order is at 90°: the first and last axes align. Lecture 8 slide 8. |
| 7 | **B** | Selector = first successful child. A describes a sequence node. Lecture 9 slide 26. |
| 8 | **C** | Tunnelling: the collision never exists at any sampled time step. Lecture 10 slides 64 to 67. |
| 9 | **B** | It is behaviour that emerges at run time from the durability rule (the mechanic). The feeling it causes is the aesthetic. Lecture 4 slide 63. |
| 10 | **C** | The same system framed as a loss is hated and framed as a gain is loved. Lecture 12 slides 20 to 23. |

## Question 11

### a) [3 marks]

```
t = 0.2 / 0.8 = 0.25                                             (1 mark)
P = (1 − t)·P0 + t·P1 = 0.75·(100, 50) + 0.25·(400, 250)         (1 mark)
  = (75 + 100, 37.5 + 62.5) = (175, 100)                         (1 mark)
```

### b) [2 marks]

Use an **easing function** (ease-in / ease-out, or a user-defined curve) on t before the lerp (1 mark). It follows the principle **slow in and slow out**: real objects need time to accelerate and to slow down (1 mark).

### c) [5 marks]

de Casteljau: lerp neighbouring points with the same t, repeatedly.

```
Level 1 (t = 0.5):
  A0 = lerp(P0, P1) = (0.5, 1.5)
  A1 = lerp(P1, P2) = (2.5, 3.0)
  A2 = lerp(P2, P3) = (4.5, 1.5)                    (2 marks)
Level 2:
  B0 = lerp(A0, A1) = (1.5, 2.25)
  B1 = lerp(A1, A2) = (3.5, 2.25)                   (1 mark)
Level 3:
  B(0.5) = lerp(B0, B1) = (2.5, 2.25)               (1 mark)
```

Direction of travel: the last segment B0→B1 is tangent to the curve, B1 − B0 = (2, 0), so the direction is **(1, 0)**, straight along +x (1 mark). Check with the derivative: B′(0.5) = 3(0.25)(1, 3) + 6(0.25)(3, 0) + 3(0.25)(1, −3) = (6, 0) ✓.

```
 y
 3 |     P1 ●─────A1─────● P2
   |        ╱  B0──●──B1  ╲              ● = B(0.5) = (2.5, 2.25)
 2 |      ╱    ╱        ╲   ╲
   |    A0                  A2
 1 |   ╱                      ╲
 0 +--●--------------------------●---- x
     P0                          P3
```

### d) [4 marks]

```
  broken (C0)               aligned (G1)                 mirrored (C1)

   P2 ○                      P2 ○                         P2 ○
        ╲                         ╲                            ╲
         ● P3 ──○ Q1               ● P3                         ● P3
                                    ╲                            ╲
   handles point anywhere            ○ Q1  (same line,            ○ Q1  (same line,
                                           any length)                  SAME length)
```

- **Broken:** the two curves only share the point P3. The handles are independent. Continuity **C0** (position only): the curve can have a sharp corner (1 mark).
- **Aligned:** the handle of the second curve lies on the same line as the handle of the first, on the opposite side, but may have a different length. The tangent *direction* is continuous, **G1**, though the speed can jump (1 mark).
- **Mirrored:** the second handle is the exact mirror image of the first about P3. Direction and speed both match, so velocity is continuous, **C1** (1 mark).
- Mirror condition: Q1 − P3 = P3 − P2, so **Q1 = 2·P3 − P2 = 2(5, 0) − (4, 3) = (6, −3)** (1 mark).

## Question 12

### a) [5 marks]

```
Axis r = (1, 0, 0), θ = 90°, half angle 45°: cos 45° = sin 45° = 0.7071
q  = 0.7071 + 0.7071 i                                         (1 mark)
q* = 0.7071 − 0.7071 i                                         (1 mark)
p  = 0 + 0 i + 1 j + 0 k = j

p′ = q p q*
First  q·p = (0.7071 + 0.7071 i)(j) = 0.7071 j + 0.7071 (ij) = 0.7071 j + 0.7071 k        (1 mark)
Then   (0.7071 j + 0.7071 k)(0.7071 − 0.7071 i)
     = 0.5 j − 0.5 (ji) + 0.5 k − 0.5 (ki)
     = 0.5 j − 0.5(−k) + 0.5 k − 0.5 (j)
     = 0.5 j + 0.5 k + 0.5 k − 0.5 j
     = 1 k                                                      (1 mark)
p′ = (0, 0, 1)                                                  (1 mark)
```

The point on the y-axis moves to the z-axis, which is what a quarter turn about x should do.

### b) [3 marks]

- Quaternion advantages (any two, 1 mark): no gimbal lock; each quaternion represents a rotation uniquely; smooth interpolation with SLERP; SLERP takes the shortest rotational path.
- Euler advantage (1 mark): human-readable (also: can express rotations over 180°).
- The interpolation (1 mark): lerp treats each angle as an independent number, so y goes 280 → 150 → 20, a 260° turn the long way round, passing through 180°. The intended motion is the short 100° turn through 0°/360°. SLERP between the two quaternions takes that shortest path at constant angular speed.

## Question 13

### a) [8 marks]

```
CHUNK_SIZE = 16
SEA_LEVEL  = 6                     // world height of the water surface

function GenerateChunk(chunkOrigin):
    for x = 0 to CHUNK_SIZE - 1:
        for z = 0 to CHUNK_SIZE - 1:

            wx = chunkOrigin.x + x          // world coordinates, so chunks join seamlessly
            wz = chunkOrigin.z + z

            // top of the stone, from layered Perlin noise (smooth hills)
            stoneHeight = LayeredNoise(wx, wz, offset = (0, 0))

            // thickness of dirt above the stone, a second noise with another offset
            dirtDepth   = LayeredNoise(wx, wz, offset = (100, 100)) * 0.3

            surface = stoneHeight + dirtDepth       // where the solid ground ends

            for y = 0 to CHUNK_SIZE - 1:
                wy  = chunkOrigin.y + y
                pos = (x, y, z)

                if      wy == 0:              AddVoxel(pos, "bedrock")   // unbreakable floor
                else if wy <= stoneHeight:    AddVoxel(pos, "stone")
                else if wy <= surface:        AddVoxel(pos, "dirt")
                else if wy <= surface + 1:    AddVoxel(pos, "grass")     // one block on top
                else if wy <= SEA_LEVEL:      AddVoxel(pos, "water")     // empty and below sea level
                else:                         continue                    // air

    BuildMesh()      // vertices, UVs (texture atlas), triangles, RecalculateNormals

function LayeredNoise(x, z, offset):
    value = 0; amp = amplitude; freq = frequency
    for i = 0 to octaves - 1:
        value += amp * PerlinNoise(x * freq + offset.x, z * freq + offset.y)
        amp  *= persistence
        freq *= lacunarity
    return value
```

Explanation: for each (x, z) column of the chunk I ask Perlin noise for the height of the stone, and a second, offset noise for how thick the dirt is. Perlin noise is coherent, so neighbouring columns have similar heights and the ground forms hills instead of spikes. I then walk up the column: the bottom block is bedrock, blocks up to the stone height are stone, the next ones up to the surface are dirt, and one grass block caps the column. Any block that is still empty but lies at or below sea level becomes water, so valleys turn into lakes with a flat surface. Everything above is air and gets no voxel. Sampling the noise at world coordinates makes neighbouring chunks line up.

```
 sea level 6 ─ ─ ─ ─ ~ ~ ~ ~ ─ ─ ─ ─ ─ ─        G grass   D dirt   S stone
             G G     ~ ~ ~ ~     G G G           B bedrock ~ water
           G D D G   ~ ~ ~ ~   G D D D
           D S S D G ~ ~ ~ G G D S S S
           S S S S D G D G D D S S S S
 y = 0     B B B B B B B B B B B B B B
```

Marks: loops over the chunk (1); coherent noise for the height, sampled at world x, z (2); correct layer tests in order, bedrock, stone, dirt, grass (2); water rule using sea level only where the block is empty (1); helper use and mesh build (1); clear text explanation (1).

### b) [2 marks]

Add detail with more **octaves** (more layers of noise summed). **Lacunarity** (> 1) multiplies the frequency each octave, so later layers have finer features. **Persistence** (< 1) multiplies the amplitude each octave, so those fine features are smaller than the hills. Raising the base **frequency** makes hills narrower; raising **amplitude** makes them taller. (Any two parameters correctly explained: 2 marks.)

## Question 14

Assumption: left-handed system, the given matrices rotate clockwise for +θ. Clockwise 30° → θ = +30°. Counter-clockwise 15° → θ = −15°.

### a) [4 marks] World space: v_w = T(−1.5, 0.5, 6) · S(2, 1, 2) · Ry(30°) · v

```
Ry(30°): cos = 0.8660, sin = 0.5
   x' =  c·x + s·z = 0.8660·2 + 0.5·(−1)   = 1.2321
   y' =  1
   z' = −s·x + c·z = −0.5·2 + 0.8660·(−1)  = −1.8660
Scale (2, 1, 2):      (2.4641, 1, −3.7321)
Translate:            (2.4641 − 1.5, 1 + 0.5, −3.7321 + 6)

v_w = (0.9641, 1.5, 2.2679, 1)
```

### b) [4 marks] View space: C = T(0, 1, −2) · Ry(−15°), so C⁻¹ = Ry(+15°) · T(0, −1, 2)

```
Undo the move:  (0.9641, 1.5 − 1, 2.2679 + 2) = (0.9641, 0.5, 4.2679)
Ry(+15°): cos = 0.9659, sin = 0.2588
   x' =  0.9659·0.9641 + 0.2588·4.2679 = 0.9312 + 1.1046 = 2.0359
   y' =  0.5
   z' = −0.2588·0.9641 + 0.9659·4.2679 = −0.2495 + 4.1225 = 3.8730

v_e = (2.0359, 0.5, 3.8730, 1)
```

### c) [5 marks] NDC

```
r = n·tan(45°) = 1·1 = 1          aspect = 1920/1080 = 1.7778          t = 1/1.7778 = 0.5625
n/r = 1      n/t = 1.7778      (f+n)/(f−n) = 51/49 = 1.0408      −2fn/(f−n) = −100/49 = −2.0408

x_c = 1·2.0359               = 2.0359
y_c = 1.7778·0.5             = 0.8889
z_c = 1.0408·3.8730 − 2.0408 = 1.9903
w_c = 3.8730

v_NDC = (2.0359, 0.8889, 1.9903) / 3.8730 = (0.5257, 0.2295, 0.5139)
```

### d) [2 marks] Pixel

```
p = ((0.5257 + 1)/2 · 1920,  (0.2295 + 1)/2 · 1080) = (1464.6, 663.9)
```

### e) [2 marks]

**Seeable**: all three NDC components are between −1 and 1, and the pixel (1465, 664) is inside the 1920 × 1080 screen (1 mark). With far = 3 it would **not** be seeable: the vertex's view-space depth is 3.873, which is beyond a far plane at 3, so z_NDC would exceed 1 and the vertex would be clipped (1 mark). (Check: z_NDC = (4/2·3.873 − 6/2)/3.873 = 1.225.)

## Question 15

### a) [2 marks]

```
c_out = α_s·c_s + (1 − α_s)·c_d
      = 0.25·(1.0, 0.5, 0.0) + 0.75·(0.2, 0.4, 0.6)
      = (0.25 + 0.15,  0.125 + 0.30,  0 + 0.45)
      = (0.40, 0.425, 0.45)
```

### b) [1 mark]

**Triplanar projection (triplanar mapping).**

## Question 16

### a) [5 marks]

- **Flow** is a psychological state of complete immersion and focus in which the player is effortlessly engaged in the activity ("in the zone"). Time seems to pass differently, self-consciousness fades, and the activity feels rewarding in itself (1 mark).
- It appears when **challenge matches skill**, with clear focus and a sense of control (1 mark).
- **Flow channel** (diagram, 1 mark):

```
 challenge
    ^                      ANXIETY            /
    |                  (too hard,          /  ←  flow channel
    |                   give up)        /   /
    |                          A3 ●  /   /
    |                             /  ● A4
    |                          /   /
    |                       /   /        BOREDOM
    |               A1 ● /   /   ● A2    (too easy, give up)
    |                 /   /
    +------------------------------------------> skill
```

  A1: a new player, low skill and low challenge, in flow. A2: skill has grown but the challenge has not, so the player is bored. A3: the challenge is far above the player's skill, so the player is anxious. A4: challenge and skill match again at a higher level, back in flow.
- **Meaning for difficulty** (2 marks): start with a low challenge that matches a beginner; raise the challenge gradually as skill grows, fast enough to prevent boredom but not so fast that it causes frustration; let the player reach the goal. The best curve is not a straight line but a wave inside the channel: tense and release. Hard peaks (boss fights) are followed by easier stretches (bonus levels, new resource-rich areas) where the player enjoys new power. Introduce skills one at a time and let each be mastered.

### b) [5 marks]

A full answer names the theory, applies it, and admits the cost.

- **Play equity** (2 marks): people hate losing all the time, even when it is expected. In Panksepp's rat study, the bigger rat has to let the smaller one win at least about 30% of the time or the smaller rat stops inviting it to play. A racing game in which the best player always wins loses the weaker players. The blue shell is a designed item that occasionally defeats the best player, so everyone keeps a chance and keeps playing.
- **Flow** (1 mark): without it the leader drives alone far ahead (challenge below skill → boredom) while those behind have no hope (challenge above skill → anxiety). The item pulls the pack together and puts both groups back in the flow channel.
- **Why it is hated: loss aversion** (1 mark): losing first place hurts more than gaining it pleased. Taking something away is very emotional, so the leader's reaction is strong. That strong emotion is part of the intended experience: tension up to the final second.
- **MDA summary** (1 mark): mechanic = an item that targets only the leader; dynamic = the leader is never safe and positions change late in the race; aesthetic = excitement, hope and drama for the whole group in a party game. The designers accept one player's short frustration for the fun of all the others.

## Question 17 (8 marks)

```
Step 1. Quaternions (half angles)                                             (2 marks)
q_A: 10°: cos = 0.9848, sin = 0.1736
     q_A = 0.9848 + 0 i + 0.1736 j + 0 k
q_B: 30°: cos = 0.8660, sin = 0.5
     q_B = 0.8660 + (0.5·0.6) i + 0 j + (0.5·0.8) k = 0.8660 + 0.3 i + 0 j + 0.4 k

Step 2. Angle between them                                                    (1 mark)
cos θ = 0.9848·0.8660 + 0·0.3 + 0.1736·0 + 0·0.4 = 0.8529
θ = arccos(0.8529) = 31.47°

Step 3. t = 1 s / 4 s = 0.25                                                  (1 mark)
sin θ = 0.5221      sin(0.75·θ) = sin 23.61° = 0.4004      sin(0.25·θ) = sin 7.87° = 0.1369
weight of q_A = 0.4004/0.5221 = 0.7670        weight of q_B = 0.1369/0.5221 = 0.2622

Step 4. Interpolated quaternion                                               (2 marks)
w: 0.7670·0.9848 + 0.2622·0.8660 = 0.9824
x: 0.7670·0      + 0.2622·0.3    = 0.0787
y: 0.7670·0.1736 + 0.2622·0      = 0.1332
z: 0.7670·0      + 0.2622·0.4    = 0.1049
q_t = 0.9824 + 0.0787 i + 0.1332 j + 0.1049 k            (length 1.0000 ✓)

Step 5. Rotate the point, p′ = q_t p q_t*, with p = 2i + 0j + 1k              (2 marks)
Using (s1, v1)(s2, v2) = (s1·s2 − v1·v2, s1·v2 + s2·v1 + v1 × v2), v = (0.0787, 0.1332, 0.1049):

q_t·p:  scalar = −v·p = −(0.1574 + 0 + 0.1049) = −0.2622
        v × p  = (0.1332·1 − 0.1049·0, 0.1049·2 − 0.0787·1, 0.0787·0 − 0.1332·2) = (0.1332, 0.1311, −0.2664)
        vector = 0.9824·(2, 0, 1) + v × p = (2.0979, 0.1311, 0.7160)

(…)·q_t*, with u = (2.0979, 0.1311, 0.7160):
        scalar = −0.2622·0.9824 + u·v = −0.2576 + 0.2576 = 0 ✓
        u × v  = (−0.0816, −0.1637, 0.2691)
        vector = 0.2622·v + 0.9824·u − u × v
               = (0.0206, 0.0349, 0.0275) + (2.0610, 0.1288, 0.7034) − (−0.0816, −0.1637, 0.2691)
               = (2.1632, 0.3274, 0.4618)
```

**At second 1 the point is at about (2.163, 0.327, 0.462).** Check: |p| = √5 = 2.236 and |p′| = 2.236 ✓.

## Question 18

### a) [8 marks] Ray versus axis-aligned box (the slab method)

**Figure (2 marks).**

```
   y
   |          b_x0        b_x1
   |           |           |
 3 |-----------+===========+--------  b_y1
   |           ‖           ‖      ↗ ray
   |           ‖       ●━━━●━━━━━━          ● = entry and exit points
 2 |           ‖    ╱      ‖  t_x1
   |           ‖ ╱         ‖
 1 |-----------●===========+--------  b_y0
   |        ╱  t_x0 and t_y0 (here they coincide at the corner)
   |     ╱
 0 +--●-----------------------------  x
      O        2           4
```

**Method (3 marks).**

1. Ray: r(t) = O + t·D. An axis-aligned box is described by its minimum corner B_min and maximum corner B_max, which give two bounding lines (planes in 3D) per axis: b_x0, b_x1, b_y0, b_y1.
2. The ray meets the line x = b at the t where O_x + t·D_x = b, so

```
t_x0 = (b_x0 − O_x)/D_x      t_x1 = (b_x1 − O_x)/D_x
t_y0 = (b_y0 − O_y)/D_y      t_y1 = (b_y1 − O_y)/D_y
```

3. If the ray comes from the other side, t_0 > t_1 on that axis: **swap** them so t_0 is always the entry and t_1 the exit of that slab.
4. **Miss test:** the ray misses the box when it leaves one slab before it enters the other: `t_x0 > t_y1` or `t_y0 > t_x1`.
5. Otherwise it hits. The entry is the **later** of the two entries, t_enter = max(t_x0, t_y0), and the exit is the **earlier** of the two exits, t_exit = min(t_x1, t_y1). The hit point is P = O + t_enter·D. If t_exit < 0 the box is behind the ray.
6. In 3D, repeat with z: compute t_z0 and t_z1, test `t_enter > t_z1` or `t_z0 > t_exit` for a miss, then update t_enter and t_exit the same way. For an oriented box (OBB), first transform the ray into the box's local space and then do the same test.

**Numbers (3 marks).** O = (0, 0), D = (1, 0.5), box from (2, 1) to (4, 3).

```
t_x0 = (2 − 0)/1   = 2        t_x1 = (4 − 0)/1   = 4
t_y0 = (1 − 0)/0.5 = 2        t_y1 = (3 − 0)/0.5 = 6
No swap needed (t_0 < t_1 on both axes).
Miss test:  t_x0 > t_y1 ?  2 > 6 no.     t_y0 > t_x1 ?  2 > 4 no.     →  the ray hits the box
t_enter = max(2, 2) = 2        t_exit = min(4, 6) = 4
Entry point = O + 2·D = (2, 1)         Exit point = O + 4·D = (4, 2)
```

The ray enters exactly at the corner (2, 1) and leaves through the right side at (4, 2).

### b) [2 marks]

Union: **SDF(x) = min(SDF_A(x), SDF_B(x))** (1 mark). Sphere tracing (1 mark): start at the ray origin; evaluate the SDF there, which is the distance to the nearest surface, so the ray can safely advance by exactly that distance without passing through anything; repeat from the new point. Stop with a hit when the SDF value is nearly 0, or with a miss when the travelled distance exceeds a limit.

---

## Marking yourself

| Score (out of 100) | Reading |
|---|---|
| 85+ | Ready. Do Mock B for the less familiar topics |
| 70–84 | Solid. Re-do every calculation you lost marks on, from a blank page |
| 50–69 | Re-read the lecture notes for the two weakest questions, then repeat this mock in three days |
| below 50 | Go back to the pipeline (Lec 03) and curves (Lec 02) first: together they are about 30 marks |

# Calculation Drills

> About 70 short calculations, grouped by topic, each with full working. The long questions in the exam are built from these small steps. If you can do every drill here without looking, the calculation marks in the exam are yours.
> All answers were checked with Python.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

**How to use this file.** Each group lists the questions first and the worked solutions directly after. Cover the solutions, do the group on paper with your calculator in **degree mode**, then check. Redo the ones you got wrong the next day. Keep 4 decimal places while working and round at the end.

**Priority order if time is short:** C (rendering pipeline) → D (curves) → F (quaternions) → G (rays) → B (transforms) → E (PCG) → A, H, I, J.

## Conventions used in every drill

```
Left-handed coordinates like Unity: x right, y up, z forward.

Rotation matrices as printed in the exam (only the 3×3 part matters for a point):

  Rx(θ):  x' = x                    Ry(θ):  x' =  x cos θ + z sin θ      Rz(θ):  x' = x cos θ − y sin θ
          y' = y cos θ − z sin θ            y' =  y                              y' = x sin θ + y cos θ
          z' = y sin θ + z cos θ            z' = −x sin θ + z cos θ              z' = z

The question says "clockwise by A°"          →  put θ = +A in these matrices.
The question says "counter-clockwise by A°"  →  put θ = −A.     (cos(−A) = cos A, sin(−A) = −sin A)

Order: the operation done FIRST is written on the RIGHT.   v' = (last … second · first) v
```

---

# A. Vectors

## Questions

**A1.** a = (3, −2, 6). Find |a| and the unit vector in the direction of a.

**A2.** a = (1, 2, 2), b = (4, 0, −3). Find a · b and the angle between a and b. Is the angle acute or obtuse?

**A3.** a = (3, 4, 5), b = (2, 2, 1). Find the scalar projection (component) of a along b and the vector projection of a onto b.

**A4.** Find k so that (k, 3, −2) is perpendicular to (2, k, 5).

**A5.** Compute (1, 2, 3) × (4, 5, 6). Check your answer with a dot product.

**A6.** A triangle has corners P0 = (1, 0, 0), P1 = (0, 2, 0), P2 = (0, 0, 3). Find a unit normal and the area.

**A7.** Find the area of the 2D triangle with corners (1, 1), (5, 2), (3, 6).

**A8.** A guard stands at G = (1, 0, 2) and faces f = (1, 0, 0). Its field of view is 120° (so 60° to each side) and its view distance is 12. Which of these players can it see, ignoring walls? P1 = (7, 0, 10), P2 = (4, 0, 8), P3 = (13, 0, 7).

**A9.** A plane passes through Q = (1, 1, 1) and has unit normal n = (2, −1, 2)/3. How far is the point P = (4, 3, 1) from the plane, and on which side is it?

## Solutions

**A1.**

```
|a| = √(3² + (−2)² + 6²) = √(9 + 4 + 36) = √49 = 7
â   = a / |a| = (3/7, −2/7, 6/7) = (0.4286, −0.2857, 0.8571)
```

**A2.**

```
a · b = 1·4 + 2·0 + 2·(−3) = 4 + 0 − 6 = −2
|a| = √(1 + 4 + 4) = 3        |b| = √(16 + 0 + 9) = 5
cos θ = (a · b) / (|a||b|) = −2 / 15 = −0.1333
θ = cos⁻¹(−0.1333) = 97.66°
```

The dot product is negative, so the angle is obtuse (more than 90°). Positive means acute, zero means perpendicular.

**A3.**

```
a · b = 3·2 + 4·2 + 5·1 = 19          |b| = √(4 + 4 + 1) = 3
scalar projection = (a · b) / |b| = 19 / 3 = 6.3333
vector projection = ((a · b) / |b|²) b = (19 / 9)(2, 2, 1) = (4.2222, 4.2222, 2.1111)
```

**A4.** Perpendicular means the dot product is zero.

```
(k, 3, −2) · (2, k, 5) = 2k + 3k − 10 = 5k − 10 = 0      →  k = 2
```

**A5.**

```
a × b = (a_y b_z − a_z b_y,  a_z b_x − a_x b_z,  a_x b_y − a_y b_x)
      = (2·6 − 3·5,  3·4 − 1·6,  1·5 − 2·4)
      = (−3, 6, −3)

Check: (−3, 6, −3) · (1, 2, 3) = −3 + 12 − 9 = 0  ✓     (the cross product is perpendicular to both inputs)
       (−3, 6, −3) · (4, 5, 6) = −12 + 30 − 18 = 0 ✓
```

**A6.**

```
e1 = P1 − P0 = (−1, 2, 0)          e2 = P2 − P0 = (−1, 0, 3)
e1 × e2 = (2·3 − 0·0,  0·(−1) − (−1)·3,  (−1)·0 − 2·(−1)) = (6, 3, 2)
|e1 × e2| = √(36 + 9 + 4) = 7
unit normal = (6/7, 3/7, 2/7) = (0.8571, 0.4286, 0.2857)
area = ½ |e1 × e2| = 3.5
```

The opposite vector (−0.8571, −0.4286, −0.2857) is also a unit normal. Which one is the "front" depends on the winding order of the triangle.

**A7.** Treat the 2D edges as 3D vectors with z = 0. Only the z part of the cross product survives.

```
e1 = (5−1, 2−1) = (4, 1)          e2 = (3−1, 6−1) = (2, 5)
e1 × e2 (z part) = 4·5 − 1·2 = 18
area = ½ · |18| = 9
```

**A8.** Two tests: distance ≤ 12, and f · d̂ ≥ cos(60°) = 0.5, where d̂ is the unit vector from the guard to the player.

```
P1: d = (6, 0, 8)    |d| = 10       ≤ 12 ✓     d̂ = (0.6, 0, 0.8)        f · d̂ = 0.6     ≥ 0.5 ✓   SEEN  (angle 53.13°)
P2: d = (3, 0, 6)    |d| = 6.7082   ≤ 12 ✓     d̂ = (0.4472, 0, 0.8944)  f · d̂ = 0.4472  < 0.5 ✗   not seen (angle 63.43°)
P3: d = (12, 0, 5)   |d| = 13       > 12 ✗                                                         not seen (too far, although the angle is only 22.62°)
```

No inverse cosine is needed: comparing cosines is enough. In a real game a ray cast would follow, to check that no wall is in between.

**A9.** Signed distance = (P − Q) · n.

```
P − Q = (3, 2, 0)
distance = (3·2 + 2·(−1) + 0·2) / 3 = 4 / 3 = 1.3333
```

Positive, so P is on the side the normal points to (in front of the plane), 1.3333 units away.

---

# B. Transformations

## Questions

**B1.** p = (1, 0, 0). (a) Rotate p counter-clockwise by 90° about the z-axis, then translate by (2, 0, 0). (b) Translate first, then rotate. Why are the answers different?

**B2.** An object has scale 2 (uniform), rotation 90° clockwise about y, and position (1, 0, 5). Write its local-to-world matrix M = T·R·S and find the world position of the local point (1, 0, 0).

**B3.** For the object in B2, write the inverse matrix as a product and use it to bring the world point (1, 0, 3) back to local space.

**B4.** A parent object has position (3, 0, 0) and rotation 90° clockwise about y (scale 1). A child has local position (0, 0, 2). Where is the child in world space?

**B5.** In B4 the child also holds a vertex at child-local (1, 0, 0), and the child has no rotation or scale of its own. Where is the vertex in world space?

## Solutions

**B1.** Counter-clockwise by 90° → θ = −90°: cos θ = 0, sin θ = −1.

```
(a) rotate:    x' = 1·0 − 0·(−1) = 0     y' = 1·(−1) + 0·0 = −1      → (0, −1, 0)
    translate: (0 + 2, −1, 0)                                         → (2, −1, 0)
    as matrices: p' = T(2,0,0) · Rz(−90°) · p

(b) translate: (3, 0, 0)
    rotate:    x' = 3·0 − 0 = 0          y' = 3·(−1) + 0 = −3        → (0, −3, 0)
    as matrices: p' = Rz(−90°) · T(2,0,0) · p
```

Matrix multiplication is not commutative. A rotation always turns the point around the origin, so translating first moves the point away from the origin and the rotation then swings it on a bigger circle.

**B2.** Clockwise by 90° → θ = +90°: cos θ = 0, sin θ = 1.

```
S = diag(2, 2, 2, 1)

Ry(90°) = |  0 0 1 0 |        T = | 1 0 0 1 |        M = T · Ry · S = |  0 0 2 1 |
          |  0 1 0 0 |            | 0 1 0 0 |                         |  0 2 0 0 |
          | −1 0 0 0 |            | 0 0 1 5 |                         | −2 0 0 5 |
          |  0 0 0 1 |            | 0 0 0 1 |                         |  0 0 0 1 |

Step by step on (1, 0, 0):
  scale:     (2, 0, 0)
  rotate:    x' = 2·0 + 0·1 = 0,   z' = −2·1 + 0·0 = −2     → (0, 0, −2)
  translate: (0 + 1, 0, −2 + 5)                              → (1, 0, 3)

With the matrix: M · (1, 0, 0, 1) = (0 + 1, 0, −2 + 5, 1) = (1, 0, 3) ✓
```

**B3.** The inverse of a product is the product of the inverses in the reverse order.

```
M⁻¹ = (T · R · S)⁻¹ = S⁻¹ · R⁻¹ · T⁻¹ = S(½, ½, ½) · Ry(−90°) · T(−1, 0, −5)

On (1, 0, 3):
  T⁻¹:   (1 − 1, 0, 3 − 5) = (0, 0, −2)
  R⁻¹:   θ = −90°: cos = 0, sin = −1
         x' = 0·0 + (−2)(−1) = 2,   z' = −0·(−1) + (−2)·0 = 0     → (2, 0, 0)
  S⁻¹:   (1, 0, 0) ✓
```

This is the same idea as the view matrix: the camera's matrix is C = T·R, so the view matrix is C⁻¹ = R⁻¹·T⁻¹ (undo the move first, then undo the turn).

**B4.** World position of the child = parent matrix × child local position.

```
P = T(3, 0, 0) · Ry(90°)
rotate (0, 0, 2):    x' = 0·0 + 2·1 = 2,   z' = −0·1 + 2·0 = 0     → (2, 0, 0)
translate:           (2 + 3, 0, 0)                                   → (5, 0, 0)
```

**B5.** The vertex goes through the child's matrix first, then the parent's: world = P · C · v.

```
child matrix C = T(0, 0, 2):    (1, 0, 0) → (1, 0, 2)
parent rotate:                  x' = 1·0 + 2·1 = 2,   z' = −1·1 + 2·0 = −1     → (2, 0, −1)
parent translate:                                                              → (5, 0, −1)
```

---

# C. Rendering pipeline

The recipe (every past paper, 17 to 20 marks):

```
1. World:  v_w = M · v                    M = product of the object's operations, first operation on the right
2. View:   v_e = C⁻¹ · v_w                C = T_cam · R_cam   →   C⁻¹ = R_cam(−θ) · T_cam(−move)
3. Clip:   r = n · tan(HFOV / 2),   t = r / (W / H)
           x_c = (n/r) x_e      y_c = (n/t) y_e      z_c = A z_e + B      w_c = z_e
           A = (f + n) / (f − n)        B = −2fn / (f − n)
4. NDC:    (x_c, y_c, z_c) / w_c
5. Pixel:  ((x_ndc + 1) / 2 · W,  (y_ndc + 1) / 2 · H)
6. Seeable only if −1 ≤ x_ndc, y_ndc, z_ndc ≤ 1.   Say which test fails.
```

## Questions

**C1 (full question, with a vertical field of view).** A vertex is at v = (0, 1, 2) in local space. Its object is scaled by 2 on all axes, then rotated counter-clockwise by 60° about the y-axis, then translated by (1, 0, 3). The camera is rotated clockwise by 20° about the y-axis and moved by (0, 1, −4). The **vertical** field of view is 60°, near = 0.3, far = 100, and the screen is 1920 × 1080. Find the world, view, clip and NDC coordinates and the pixel, and say whether the vertex is seeable.

**C2 (behind the camera).** A vertex has view-space position v_e = (0, 0, −3). The horizontal field of view is 90°, the screen is square, n = 1, f = 10. Find the clip and NDC coordinates. Is it seeable?

**C3 (far plane).** v_e = (1.2, −0.4, 6), horizontal field of view 40°, square screen, n = 1, f = 5. Find the NDC coordinates. Is it seeable? If not, suggest a fix.

**C4 (classify).** The screen is 1280 × 720. For each NDC point say whether it is seeable, give the reason if it is not, and give the pixel if it is: (a) (0.25, −0.5, 0.3); (b) (−1.2, 0.1, 0.5); (c) (0.9, 0.99, −1.01); (d) (1, −1, 1).

**C5 (depth precision).** With n = 1 and f = 100, compute z_ndc for z_e = 1, 2, 10, 50 and 100. What does the result tell you about z-fighting?

## Solutions

**C1.**

World. Operations in order: scale, rotate, translate, so M = T(1, 0, 3) · Ry(−60°) · S(2, 2, 2). Counter-clockwise 60° → θ = −60°: cos = 0.5, sin = −0.8660.

```
scale:      (0, 2, 4)
rotate:     x' = 0·0.5 + 4·(−0.8660) = −3.4641
            z' = −0·(−0.8660) + 4·0.5 = 2                  → (−3.4641, 2, 2)
translate:  (−3.4641 + 1, 2, 2 + 3)                         → v_w = (−2.4641, 2, 5)
```

View. Camera matrix C = T(0, 1, −4) · Ry(20°), so C⁻¹ = Ry(−20°) · T(0, −1, 4). cos(−20°) = 0.9397, sin(−20°) = −0.3420.

```
undo the move:  (−2.4641, 2 − 1, 5 + 4) = (−2.4641, 1, 9)
undo the turn:  x' = −2.4641·0.9397 + 9·(−0.3420) = −2.3155 − 3.0782 = −5.3937
                z' = −(−2.4641)(−0.3420) + 9·0.9397 = −0.8428 + 8.4572 = 7.6145
v_e = (−5.3937, 1, 7.6145)
```

Projection. The field of view is **vertical**, so find t first and get r from the aspect ratio.

```
t = n · tan(VFOV / 2) = 0.3 · tan 30° = 0.3 · 0.5774 = 0.1732
r = t · (W / H) = 0.1732 · 1.7778 = 0.3079
n/r = 0.9743          n/t = 1.7321
A = (f + n)/(f − n) = 100.3 / 99.7 = 1.0060          B = −2fn/(f − n) = −60 / 99.7 = −0.6018

x_c = 0.9743 · (−5.3937) = −5.2549
y_c = 1.7321 · 1         =  1.7321
z_c = 1.0060 · 7.6145 − 0.6018 = 7.0585
w_c = 7.6145
clip = (−5.2549, 1.7321, 7.0585, 7.6145)
```

NDC and pixel.

```
NDC   = (−5.2549, 1.7321, 7.0585) / 7.6145 = (−0.6901, 0.2275, 0.9270)
pixel = ((−0.6901 + 1)/2 · 1920,  (0.2275 + 1)/2 · 1080) = (297.5, 662.8)
```

**Seeable:** yes. All three NDC values are between −1 and 1. The vertex appears on the left side of the screen, a little above the middle.

(If the question had said the 60° was horizontal, you would compute r = n·tan 30° first and t = r ÷ (W/H). Read the question for the word "horizontal" or "vertical". The past papers used horizontal.)

**C2.** Square screen and HFOV 90° → r = t = n · tan 45° = 1, so n/r = n/t = 1.

```
A = 11 / 9 = 1.2222          B = −20 / 9 = −2.2222
x_c = 0      y_c = 0      z_c = 1.2222·(−3) − 2.2222 = −5.8889      w_c = −3
NDC = (0, 0, −5.8889 / −3) = (0, 0, 1.9630)
```

**Not seeable.** z_ndc = 1.963 > 1. The vertex is behind the camera: z_e = −3 is negative, so w_c is negative. Notice that x_ndc and y_ndc are both 0, which looks like the centre of the screen. This is why the z test matters: x and y alone would draw things that are behind you.

**C3.**

```
r = t = 1 · tan 20° = 0.3640          n/r = n/t = 2.7475
A = 6 / 4 = 1.5          B = −10 / 4 = −2.5
x_c = 2.7475 · 1.2 = 3.2970      y_c = 2.7475 · (−0.4) = −1.0990      z_c = 1.5·6 − 2.5 = 6.5      w_c = 6
NDC = (0.5495, −0.1832, 1.0833)
```

**Not seeable.** x and y pass, but z_ndc = 1.0833 > 1: the vertex is beyond the far plane (z_e = 6, far = 5). Fix: increase the far plane to at least 6, or move the camera (or the object) at least 1 unit closer.

**C4.** Pixel = ((x + 1)/2 · 1280, (y + 1)/2 · 720).

```
(a) all inside        → seeable, pixel = (1.25/2 · 1280, 0.5/2 · 720) = (800, 180)
(b) x = −1.2 < −1     → not seeable: off the left edge of the screen
(c) z = −1.01 < −1    → not seeable: closer than the near plane
(d) all exactly on the limits → seeable (the test is ≤), pixel = (1280, 0): the bottom-right corner, on the far plane
```

**C5.** z_ndc = z_c / w_c = (A z_e + B) / z_e = A + B / z_e, with A = 101/99 = 1.0202, B = −200/99 = −2.0202.

```
z_e      1        2        10       50       100
z_ndc   −1.0000   0.0101   0.8182   0.9798   1.0000
```

Half of the whole NDC depth range (−1 to 0) is used up between z_e = 1 and z_e = 2. Everything from 50 to 100 has to share the last 2% (0.98 to 1). Depth is stored with limited precision, so two surfaces far from the camera can get the same stored depth and flicker: **z-fighting**. This is why z-fighting shows up far away, and why a tiny near plane makes it worse.

---

# D. Animation and curves

```
Lerp(A, B, t) = (1 − t) A + t B                          t = (time − start) / (end − start)
Quadratic Bezier:  B(t) = (1−t)² P0 + 2(1−t)t P1 + t² P2
Cubic Bezier:      B(t) = (1−t)³ P0 + 3(1−t)² t P1 + 3(1−t) t² P2 + t³ P3
Cubic tangent:     B'(t) = 3(1−t)² (P1−P0) + 6(1−t)t (P2−P1) + 3t² (P3−P2)
Blend shape:       M = N + Σ w_i (P_i − N)
```

## Questions

**D1.** (a) A light fades from red (1, 0, 0) to green (0, 1, 0). What colour is it 30% of the way through? (b) An object is at x = 2 at time 1 s and at x = 10 at time 5 s, moving by linear interpolation. Where is it at 2.5 s?

**D2.** A quadratic Bezier curve has control points (0, 0), (5, 10), (10, 0). Find the point at t = 0.4, once with the equation and once with de Casteljau's construction.

**D3.** A cubic Bezier curve has control points (0, 0, 0), (0, 4, 0), (4, 4, 0), (4, 0, 0). Find the point at t = 0.75.

**D4.** For the curve in D3, find the tangent at t = 0.75 and the unit direction of travel.

**D5.** A vertex of the neutral face is N = (1, 2, 0). In the "smile" shape it is at P1 = (1.2, 2.5, 0) and in the "blink" shape at P2 = (0.8, 1.6, 0.1). Where is it with smile weight 0.5 and blink weight 0.25?

**D6.** A quadratic curve has control points (0, 0), (0, 4), (4, 4). An arc-length table sampled at t = 0, 0.25, 0.5, 0.75, 1 gives cumulative lengths 0, 1.7678, 3.2255, 4.6832, 6.4510. (a) Verify the second entry. (b) An object moves along the curve at constant speed and has travelled a distance of 4.5. Find its parameter t and its position.

**D7.** A two-link arm has its base at the origin, L1 = 3 and L2 = 2. Find the joint angles θ1 and θ2 that put the end of the arm at (4, 0). Check with forward kinematics.

**D8.** A 2D vertex is at p = (2, 0). It is skinned to two bones with weights 0.5 and 0.5. Bone A does not move. Bone B rotates the vertex by 90° (taking (1, 0) to (0, 1)) about its joint at (1, 0). Where does linear blend skinning put the vertex?

## Solutions

**D1.**

```
(a) (1 − 0.3)(1, 0, 0) + 0.3 (0, 1, 0) = (0.7, 0.3, 0)

(b) t = (2.5 − 1) / (5 − 1) = 0.375
    x = (1 − 0.375)·2 + 0.375·10 = 1.25 + 3.75 = 5
```

The step people forget in (b) is turning the clock time into t between 0 and 1.

**D2.**

```
Equation:  (1−t)² = 0.36      2(1−t)t = 0.48      t² = 0.16
           B = 0.36 (0, 0) + 0.48 (5, 10) + 0.16 (10, 0) = (2.4 + 1.6, 4.8 + 0) = (4, 4.8)

de Casteljau (lerp, then lerp the results):
           A = Lerp(P0, P1, 0.4) = (2, 4)
           B = Lerp(P1, P2, 0.4) = (7, 6)
           point = Lerp(A, B, 0.4) = (2 + 0.4·5, 4 + 0.4·2) = (4, 4.8) ✓
```

**D3.**

```
t = 0.75, 1 − t = 0.25
(1−t)³ = 0.015625      3(1−t)² t = 0.140625      3(1−t) t² = 0.421875      t³ = 0.421875      (they add up to 1 ✓)

x = 0.421875·4 + 0.421875·4 = 3.375          (only P2 and P3 have x)
y = 0.140625·4 + 0.421875·4 = 2.25           (only P1 and P2 have y)
B(0.75) = (3.375, 2.25, 0)
```

Always check that your four weights add up to 1. It catches most arithmetic slips.

**D4.**

```
P1 − P0 = (0, 4, 0)      P2 − P1 = (4, 0, 0)      P3 − P2 = (0, −4, 0)
3(1−t)²  = 0.1875        6(1−t)t = 1.125          3t² = 1.6875

B'(0.75) = 0.1875 (0, 4, 0) + 1.125 (4, 0, 0) + 1.6875 (0, −4, 0)
         = (0, 0.75, 0) + (4.5, 0, 0) + (0, −6.75, 0) = (4.5, −6, 0)
|B'| = √(20.25 + 36) = 7.5
unit direction = (0.6, −0.8, 0)
```

The tangent is the velocity if t is time: the object is moving right and down, at speed 7.5 units per unit of t.

**D5.**

```
D1 = P1 − N = (0.2, 0.5, 0)          D2 = P2 − N = (−0.2, −0.4, 0.1)
M = N + 0.5 D1 + 0.25 D2
  = (1, 2, 0) + (0.1, 0.25, 0) + (−0.05, −0.1, 0.025)
  = (1.05, 2.15, 0.025)
```

**D6.**

```
(a) B(0.25) = 2·0.75·0.25 (0, 4) + 0.0625 (4, 4) = (0, 1.5) + (0.25, 0.25) = (0.25, 1.75)
    distance from B(0) = (0, 0):  √(0.25² + 1.75²) = √3.125 = 1.7678 ✓

(b) 4.5 lies between 3.2255 (t = 0.5) and 4.6832 (t = 0.75).
    fraction u = (4.5 − 3.2255) / (4.6832 − 3.2255) = 1.2745 / 1.4577 = 0.8743
    t = 0.5 + 0.8743 · 0.25 = 0.7186
    B(0.7186) = 2·0.2814·0.7186 (0, 4) + 0.7186² (4, 4)
              = (0, 1.6177) + (2.0654, 2.0654) = (2.065, 3.683)
```

Why bother: equal steps in t do not give equal distances on a Bezier curve, so moving with t = time makes the object speed up and slow down. The table converts "distance travelled" into the right t.

**D7.**

```
d  = √(4² + 0²) = 4                    θt = tan⁻¹(0 / 4) = 0°
elbow:  cos(180° − θ2) = (L1² + L2² − d²) / (2 L1 L2) = (9 + 4 − 16) / 12 = −0.25
        180° − θ2 = 104.48°     →  θ2 = 75.52°
base:   cos(θ1 − θt) = (L1² + d² − L2²) / (2 L1 d) = (9 + 16 − 4) / 24 = 0.875
        θ1 − θt = 28.96°        →  θ1 = 28.96°

Check:  elbow = (3 cos 28.96°, 3 sin 28.96°) = (2.625, 1.452)
        second link points at 28.96° − 75.52° = −46.57°
        end = (2.625 + 2 cos(−46.57°), 1.452 + 2 sin(−46.57°)) = (2.625 + 1.375, 1.452 − 1.452) = (4, 0) ✓
```

The mirror-image answer (elbow below the line, θ1 = −28.96°, bending the other way) also reaches the target. A two-link arm usually has two solutions.

**D8.**

```
Bone A (no movement):   p_A = (2, 0)
Bone B: move the joint to the origin, rotate, move back
        (2, 0) − (1, 0) = (1, 0)   →  rotate 90°  →  (0, 1)   →  + (1, 0)  =  (1, 1)
Blend:  p' = 0.5 (2, 0) + 0.5 (1, 1) = (1.5, 0.5)
```

The blended point is 0.707 from the joint, although the original was 1 away. Averaging positions shrinks the mesh near a bent joint. This is the known weakness of linear blend skinning (the "candy wrapper" or collapsing elbow).

---

# E. Procedural content generation

## Questions

**E1.** Value noise. The four corner values of a cell are f(0,0) = 2, f(1,0) = 6, f(0,1) = 4, f(1,1) = 10. Find the bilinear interpolation at tx = 0.25, ty = 0.5.

**E2.** Layered noise with 3 octaves. Starting amplitude 8 and frequency 0.1, persistence 0.5, lacunarity 2. The noise samples of the three octaves at this position are 0.6, 0.4 and 0.9. Give the frequency and amplitude of each octave and the final height.

**E3.** A texture atlas is a 4 × 4 grid of tiles. Find the UV rectangle of tile index 6 (indices start at 0, counted left to right, row by row from the bottom, as in the lab).

**E4.** Using the lab's `GenerateBlocks()` rules, a column has rockHeight = 4.3 and grassHeight (the dirt layer thickness) = 2.1. What block is at each y from 0 to 9?

**E5.** Marching cubes. Along one cube edge the density is −0.2 at y = 3 and +0.6 at y = 4. Where does the surface (density 0) cross this edge?

**E6.** A road mesh is built along a Bezier curve with 20 segments, two vertices per sample. How many vertices, triangles and index entries does it have?

**E7.** Chunks are 16 × 16 × 16 blocks. Which chunk holds the block at world position (37, 5, −3), and what is the block's local position inside that chunk?

## Solutions

**E1.** Interpolate along x on both rows, then along y.

```
bottom row:  R1 = Lerp(2, 6, 0.25)  = 2 + 0.25·4 = 3
top row:     R2 = Lerp(4, 10, 0.25) = 4 + 0.25·6 = 5.5
result:      Lerp(R1, R2, 0.5) = 3 + 0.5·2.5 = 4.25
```

**E2.** Each octave: frequency × lacunarity, amplitude × persistence.

```
octave   frequency   amplitude   sample   contribution
  1        0.1          8         0.6        4.8
  2        0.2          4         0.4        1.6
  3        0.4          2         0.9        1.8
                                  height  =  8.2
```

Low octaves give the big hills, high octaves add small bumps. Persistence below 1 makes each new layer weaker. Lacunarity above 1 makes each new layer finer.

**E3.**

```
column = 6 % 4 = 2          row = 6 / 4 = 1  (integer division)
each tile is 1/4 = 0.25 wide and tall
offset = (2 · 0.25, 1 · 0.25) = (0.5, 0.25)
UV rectangle: u from 0.5 to 0.75, v from 0.25 to 0.5
corners: (0.5, 0.25), (0.75, 0.25), (0.5, 0.5), (0.75, 0.5)
```

Lab formula: `uv = uv / 4 + offset / 4` with `offset = (idx % 4, idx / 4)`.

**E4.** The rules: rock if y ≤ rockHeight; else dirt if y ≤ rockHeight + grassHeight; else grass if y ≤ rockHeight + grassHeight + 1; else air.

```
y ≤ 4.3          → y = 0, 1, 2, 3, 4    rock
y ≤ 4.3 + 2.1 = 6.4    → y = 5, 6       dirt
y ≤ 7.4          → y = 7                grass   (exactly one layer on top)
otherwise        → y = 8, 9             air
```

**E5.** Inverse lerp: find t where the density is zero.

```
t = (0 − d0) / (d1 − d0) = (0 − (−0.2)) / (0.6 − (−0.2)) = 0.2 / 0.8 = 0.25
y = 3 + 0.25 · (4 − 3) = 3.25
```

Placing the vertex at 3.25 instead of the midpoint 3.5 is what makes marching-cubes terrain smooth instead of blocky.

**E6.**

```
samples along the curve = segments + 1 = 21
vertices  = 2 × 21 = 42
triangles = 2 × 20 = 40          (each segment is a quad = 2 triangles)
indices   = 3 × 40 = 120
```

**E7.**

```
chunk = (floor(37/16), floor(5/16), floor(−3/16)) = (2, 0, −1)
local = world − 16 × chunk = (37 − 32, 5 − 0, −3 + 16) = (5, 5, 13)
```

Use floor, not truncation: −3/16 truncates to 0, which would put the block in the wrong chunk.

---

# F. Quaternions

```
Rotation by θ about a unit axis (x, y, z):    q = cos(θ/2) + sin(θ/2)(x i + y j + z k)
Rotate a point:   write p = (px, py, pz) as p = px i + py j + pz k,   then p' = q p q*
Conjugate:        q* = same scalar, vector part negated
Products:         i² = j² = k² = −1,   ij = k, jk = i, ki = j,   ji = −k, kj = −i, ik = −j
Combine:          "first A, then B"  →  q = qB · qA     (first rotation on the right, like matrices)
SLERP:            q_t = [sin((1−t)θ) / sin θ] qA + [sin(tθ) / sin θ] qB,     θ = cos⁻¹(qA · qB)
```

## Questions

**F1.** Write the quaternion for a rotation of 120° about the axis (1, 1, 1)/√3.

**F2.** Use the quaternion from F1 to rotate the point (1, 0, 0).

**F3.** Multiply (1 + 2i)(3 − j + k).

**F4.** Rotation A is 90° about the z-axis. Rotation B is 90° about the x-axis. (a) Find the single quaternion for "A first, then B". (b) Use it to rotate (1, 0, 0). (c) What do you get if you multiply in the wrong order?

**F5.** An object starts with no rotation and must end at 90° about the z-axis after 10 seconds, using SLERP. Find its rotation quaternion at 4 seconds, and where the point p = (0, 2, 0) is at that moment.

**F6.** Normalise q = 1 + 2i − 2j + 4k.

**F7.** A unit quaternion is q = 0.8660 + 0.3i + 0.4k. What rotation (angle and axis) does it represent?

## Solutions

**F1.** Half angle = 60°: cos 60° = 0.5, sin 60° = 0.8660. Each axis component is 1/√3 = 0.5774.

```
q = 0.5 + 0.8660 · 0.5774 (i + j + k) = 0.5 + 0.5i + 0.5j + 0.5k
check: |q|² = 4 × 0.25 = 1 ✓
```

**F2.** p = i. Do the product in two steps.

```
Step 1:  q p = (0.5 + 0.5i + 0.5j + 0.5k) i
             = 0.5i + 0.5 i² + 0.5 ji + 0.5 ki
             = 0.5i − 0.5 − 0.5k + 0.5j
             = −0.5 + 0.5i + 0.5j − 0.5k

Step 2:  (q p) q* = (−0.5 + 0.5i + 0.5j − 0.5k)(0.5 − 0.5i − 0.5j − 0.5k)

  A quick way to multiply two quaternions (a1, v1)(a2, v2):
      scalar = a1 a2 − v1 · v2
      vector = a1 v2 + a2 v1 + v1 × v2

  a1 = −0.5, v1 = (0.5, 0.5, −0.5)          a2 = 0.5, v2 = (−0.5, −0.5, −0.5)
  scalar  = −0.25 − (−0.25 − 0.25 + 0.25) = −0.25 + 0.25 = 0              (always 0 for a rotated point ✓)
  a1 v2   = (0.25, 0.25, 0.25)
  a2 v1   = (0.25, 0.25, −0.25)
  v1 × v2 = (0.5·(−0.5) − (−0.5)(−0.5),  (−0.5)(−0.5) − 0.5·(−0.5),  0.5·(−0.5) − 0.5·(−0.5)) = (−0.5, 0.5, 0)
  vector  = (0.25 + 0.25 − 0.5,  0.25 + 0.25 + 0.5,  0.25 − 0.25 + 0) = (0, 1, 0)

p' = (0, 1, 0)
```

It makes sense: turning 120° about the cube diagonal sends the x-axis to the y-axis, y to z and z to x.

**F3.**

```
(1 + 2i)(3 − j + k) = 3 − j + k + 6i − 2ij + 2ik
                    = 3 + 6i − j + k − 2k − 2j              (ij = k, ik = −j)
                    = 3 + 6i − 3j − k
```

**F4.** Half angle 45°: cos = sin = 0.7071.

```
qA = 0.7071 + 0.7071k          qB = 0.7071 + 0.7071i

(a) q = qB · qA = (0.7071 + 0.7071i)(0.7071 + 0.7071k)
      = 0.5 + 0.5k + 0.5i + 0.5 ik
      = 0.5 + 0.5i − 0.5j + 0.5k                             (ik = −j)

(b) Easiest check, one rotation at a time:
      A (90° about z) sends (1, 0, 0) to (0, 1, 0)
      B (90° about x) sends (0, 1, 0) to (0, 0, 1)
    and q p q* with the q from (a) gives the same:  p' = (0, 0, 1)

(c) qA · qB = (0.7071 + 0.7071k)(0.7071 + 0.7071i) = 0.5 + 0.5i + 0.5 ki + 0.5k = 0.5 + 0.5i + 0.5j + 0.5k
    This is "B first, then A". It sends (1, 0, 0) to (0, 1, 0), a different answer.
```

Quaternion multiplication is not commutative, exactly like matrices. The quaternion in (c) is the one from F1.

**F5.**

```
qA = 1 (no rotation) = (1, 0, 0, 0)
qB = cos 45° + sin 45° k = (0.7071, 0, 0, 0.7071)

qA · qB = 0.7071     →  θ = 45°          t = 4 / 10 = 0.4
weight of qA = sin(0.6 · 45°) / sin 45° = sin 27° / 0.7071 = 0.4540 / 0.7071 = 0.6420
weight of qB = sin(0.4 · 45°) / sin 45° = sin 18° / 0.7071 = 0.3090 / 0.7071 = 0.4370

q_t = 0.6420 (1) + 0.4370 (0.7071 + 0.7071k) = 0.9511 + 0.3090k
check: 0.9511² + 0.3090² = 1 ✓      (this is cos 18° + sin 18° k: a 36° turn about z, which is 40% of 90° ✓)

Rotate p = 2j:
  q_t p        = (0.9511 + 0.3090k)(2j) = 1.9021j + 0.6180 kj = −0.6180i + 1.9021j           (kj = −i)
  (q_t p) q_t* = (−0.6180i + 1.9021j)(0.9511 − 0.3090k)
               = −0.5878i + 0.1910 ik + 1.8090j − 0.5878 jk
               = −0.5878i − 0.1910j + 1.8090j − 0.5878i                                       (ik = −j, jk = i)
               = −1.1756i + 1.6180j

p' = (−1.1756, 1.6180, 0)          check: length = √(1.382 + 2.618) = 2 ✓  (a rotation keeps the length)
```

Common slip: the θ in SLERP is the angle between the two quaternions (45° here), not the rotation angle (90°).

**F6.**

```
|q| = √(1 + 4 + 4 + 16) = √25 = 5
q / |q| = 0.2 + 0.4i − 0.4j + 0.8k
```

Only unit quaternions are rotations. Normalise before using one.

**F7.**

```
cos(θ/2) = 0.8660   →  θ/2 = 30°   →  θ = 60°
sin(θ/2) = 0.5
axis = (0.3, 0, 0.4) / 0.5 = (0.6, 0, 0.8)          (unit length ✓)
```

A rotation of 60° about the axis (0.6, 0, 0.8).

---

# G. Ray tracing

```
Ray:              P(t) = O + t D,  D unit length
Ray-sphere (the geometric method from the lecture), sphere centre C, radius R:
   L = C − O        t_ca = L · D            (if t_ca < 0 the sphere is behind the ray: miss)
   d = √(|L|² − t_ca²)                      (if d > R: miss)
   t_hc = √(R² − d²)        t0 = t_ca − t_hc  (first hit)        t1 = t_ca + t_hc  (exit)
   P = O + t0 D             N = (P − C) / R
Reflection:       r = v − 2 (v · n) n
Ray-box (slab):   per axis t = (box side − O) / D;   enter = largest of the "near" values,
                  exit = smallest of the "far" values;   hit if enter ≤ exit and exit ≥ 0
SDF of a sphere:  |p − c| − r.      union = min,   intersection = max,   A minus B = max(A, −B)
```

## Questions

**G1.** A ray starts at O = (1, 2, 0) with direction D = (0, 0, 1). A sphere has centre C = (2, 2, 6) and radius 3. Find (a) whether the ray hits, (b) both intersection distances and the first hit point, (c) the normal there, (d) the direction of the reflected ray.

**G2.** O = (0, 0, 0), D = (0.6, 0.8, 0). Sphere: C = (5, 0, 0), R = 2. Hit or miss?

**G3.** O = (0, 0, 0), D = (0, 0, 1). Sphere: C = (0, 1, −5), R = 2. Hit or miss?

**G4.** Find the reflected direction: (a) v = (0.7071, −0.7071, 0) hitting a floor with n = (0, 1, 0); (b) v = (0, −1, 0) hitting a slope with n = (0.6, 0.8, 0).

**G5.** In 2D, a box has min corner (1, 0) and max corner (3, 2). (a) A ray starts at O = (−2, 1) with direction D = (1, 0.25). Find where it enters and leaves the box. (b) Repeat with D = (1, 1).

**G6.** Sphere A has centre (0, 0, 5) and radius 2. Sphere B has centre (3, 0, 5) and radius 1. At the point p = (1.5, 0, 5), find the signed distance to A, to B, to their union, to their intersection, and to "A minus B". Is p inside each shape?

**G7.** Sphere tracing. A ray starts at the origin with direction (0, 0, 1). The scene is one sphere with centre (1, 0, 5) and radius 2. Do the marching steps until the distance is below 0.01.

**G8.** A triangle has corners a = (0, 0, 0), b = (0, 0, 6), c = (6, 0, 0). A ray starts at O = (2, 5, 3) with direction D = (0, −1, 0). (a) Where does the ray meet the plane of the triangle? (b) Is that point inside the triangle? (c) Repeat (b) for a ray from (4, 5, 4) in the same direction.

## Solutions

**G1.**

```
(a) L = C − O = (1, 0, 6)
    t_ca = L · D = 6                          positive: the sphere is in front
    |L|² = 1 + 0 + 36 = 37
    d = √(37 − 36) = 1                        1 ≤ 3: the ray HITS

(b) t_hc = √(R² − d²) = √(9 − 1) = 2.8284
    t0 = 6 − 2.8284 = 3.1716                  t1 = 6 + 2.8284 = 8.8284
    P = O + t0 D = (1, 2, 3.1716)

(c) N = (P − C) / R = (−1, 0, −2.8284) / 3 = (−0.3333, 0, −0.9428)

(d) D · N = −0.9428
    r = D − 2 (D · N) N = (0, 0, 1) + 1.8856 (−0.3333, 0, −0.9428) = (−0.6285, 0, −0.7778)
    check: |r| = √(0.395 + 0.605) = 1 ✓
```

```
 view from above (z to the right, x up the page)

                      . - ' ' - .
                    '      C      '        d = 1 is the closest the ray gets to C
                   |       ●       |       t_ca = 6 is how far along the ray that happens
                    .      ┆ d    .        t_hc = 2.83 is half the length of the ray inside the sphere
   O ●━━━━━━━━━━━━━━━●━━━━━┿━━━━━●━━━━━━►
                     t0   t_ca   t1
```

**G2.**

```
L = (5, 0, 0)        t_ca = 5·0.6 = 3        |L|² = 25
d = √(25 − 9) = 4        4 > R = 2   →   MISS
```

The sphere is in front, but the ray passes 4 units from its centre.

**G3.**

```
L = (0, 1, −5)        t_ca = L · D = −5 < 0   →   MISS
```

The sphere is behind the origin of the ray (and the origin is outside the sphere, because |L| = 5.10 > 2). A ray only goes forward.

**G4.**

```
(a) v · n = −0.7071
    r = v − 2(−0.7071)(0, 1, 0) = (0.7071, −0.7071 + 1.4142, 0) = (0.7071, 0.7071, 0)
    The ray comes down at 45° and bounces up at 45°: only the part along the normal flips.

(b) v · n = −0.8
    r = (0, −1, 0) + 1.6 (0.6, 0.8, 0) = (0.96, 0.28, 0)
    check: |r| = √(0.9216 + 0.0784) = 1 ✓
```

**G5.**

```
(a) x slab:  t = (1 − (−2)) / 1 = 3      and   t = (3 − (−2)) / 1 = 5          near 3, far 5
    y slab:  t = (0 − 1) / 0.25 = −4     and   t = (2 − 1) / 0.25 = 4          near −4, far 4
    enter = max(3, −4) = 3          exit = min(5, 4) = 4          3 ≤ 4  →  HIT
    entry point = (−2 + 3, 1 + 0.75) = (1, 1.75)        on the left face
    exit point  = (−2 + 4, 1 + 1)    = (2, 2)           on the top face

(b) x slab:  near 3, far 5 (unchanged)
    y slab:  t = (0 − 1) / 1 = −1   and   t = (2 − 1) / 1 = 1                  near −1, far 1
    enter = max(3, −1) = 3          exit = min(5, 1) = 1          3 > 1  →  MISS
```

In (b) the ray has already risen above the box (at t = 1) before it reaches the x range of the box (at t = 3).

**G6.**

```
d_A = |p − c_A| − r_A = 1.5 − 2 = −0.5          inside A (negative)
d_B = |p − c_B| − r_B = 1.5 − 1 = +0.5          outside B (positive)
union        = min(−0.5, 0.5)   = −0.5          inside  (in at least one)
intersection = max(−0.5, 0.5)   = +0.5          outside (not in both)
A minus B    = max(−0.5, −0.5)  = −0.5          inside  (in A and not in B)
```

**G7.** At each step, evaluate the SDF at the current point and move forward by exactly that distance. It is safe because nothing is closer than that distance in any direction.

```
step   t        point            distance = |p − c| − 2
 1     0        (0, 0, 0)        √(1 + 25) − 2      = 3.0990
 2     3.0990   (0, 0, 3.0990)   √(1 + 1.9010²) − 2 = 0.1480
 3     3.2470   (0, 0, 3.2470)   √(1 + 1.7530²) − 2 = 0.0182
 4     3.2652   (0, 0, 3.2652)                        0.0024   < 0.01  →  stop: HIT at t ≈ 3.265
```

Exact answer with the method of G1: t_ca = 5, d = 1, t_hc = √3, t0 = 5 − 1.7321 = 3.2679. Sphere tracing got there in four evaluations.

**G8.**

```
(a) n = (b − a) × (c − a) = (0, 0, 6) × (6, 0, 0) = (0·0 − 6·0,  6·6 − 0·0,  0·0 − 0·6) = (0, 36, 0)   →   n = (0, 1, 0)
    The plane is y = 0. The ray goes straight down from y = 5, so t = 5 and P = (2, 0, 3).
    (General formula: t = ((a − O) · n) / (D · n) = (−5) / (−1) = 5.)

(b) Inside test from the lecture: all three must be positive.
    (b − a) × (P − a) · n = (0, 0, 6) × (2, 0, 3) · n   = (0, 12, 0) · (0, 1, 0) = 12 > 0 ✓
    (c − b) × (P − b) · n = (6, 0, −6) × (2, 0, −3) · n = (0, 6, 0) · (0, 1, 0)  =  6 > 0 ✓
    (a − c) × (P − a) · n = (−6, 0, 0) × (2, 0, 3) · n  = (0, 18, 0) · (0, 1, 0) = 18 > 0 ✓
    All positive: the ray HITS the triangle at (2, 0, 3).

(c) P = (4, 0, 4):
    first  = (0, 0, 6) × (4, 0, 4) · n   = (0, 24, 0) · n  =  24 > 0 ✓
    second = (6, 0, −6) × (4, 0, −2) · n = (0, −12, 0) · n = −12 < 0 ✗      →  MISS
```

Quick sense check for (c): the triangle is the region x ≥ 0, z ≥ 0, x + z ≤ 6, and 4 + 4 = 8 is outside.

---

# H. Shaders

## Questions

**H1.** A fragment with colour (0.2, 0.8, 0.2) and alpha 0.5 is drawn over a background of (0.9, 0.1, 0.1) with standard alpha blending. What is the result?

**H2.** Behind everything is an opaque blue wall (0, 0, 1). In front of it is a red glass pane (1, 0, 0), and in front of that a green glass pane (0, 1, 0). Both panes have alpha 0.5. (a) Find the final colour when the panes are drawn in the correct order. (b) Find it when they are drawn in the wrong order. What does this show?

**H3.** Porter-Duff "A over B" with non-premultiplied colours: A = red (1, 0, 0) with alpha 0.6, B = blue (0, 0, 1) with alpha 0.5. Find the output alpha and colour.

**H4.** Tone-map the HDR values 0.5, 3 and 19 with the Reinhard operator x / (1 + x).

**H5.** In the force-field shader from the lab, `_DepthEffect = 0.5` and `_EffectPow = 2.5`. At one pixel the shield fragment has `my_z = 4.0` and the depth texture gives `background_z = 4.2`. Find `deltaDepth` and the final `effect`. Repeat for `background_z = 6.5`.

**H6.** A toon shader uses `lightIntensity = NdotL > 0 ? 1 : 0`. The direction to the light is (0.6, 0.8, 0). Find the ordinary diffuse value max(0, N·L) and the toon value for the normals (0, 1, 0), (1, 0, 0) and (−0.8, 0.6, 0).

**H7.** Linear depth fog starts at depth 10 and is complete at depth 50. A surface with colour (0.2, 0.6, 0.2) is at depth 30. The fog colour is (0.7, 0.7, 0.8). Find the final colour.

**H8.** Find the triplanar blend weights for a surface with normal (−0.5, 0.5, 0.7071).

## Solutions

**H1.** result = α · source + (1 − α) · destination.

```
0.5 (0.2, 0.8, 0.2) + 0.5 (0.9, 0.1, 0.1) = (0.55, 0.45, 0.15)
```

**H2.** Transparent objects must be drawn from the farthest to the nearest.

```
(a) back to front: red, then green
    red over blue:    0.5 (1, 0, 0) + 0.5 (0, 0, 1)     = (0.5, 0, 0.5)
    green over that:  0.5 (0, 1, 0) + 0.5 (0.5, 0, 0.5) = (0.25, 0.5, 0.25)

(b) wrong order: green, then red
    green over blue:  0.5 (0, 1, 0) + 0.5 (0, 0, 1)     = (0, 0.5, 0.5)
    red over that:    0.5 (1, 0, 0) + 0.5 (0, 0.5, 0.5) = (0.5, 0.25, 0.25)
```

The results differ: (a) looks mostly green (the nearest pane), (b) looks mostly red. Alpha blending depends on order, so transparent objects are sorted back to front and drawn after the opaque ones. When sorting cannot work (objects that pass through each other), use depth peeling or another order-independent method.

**H3.**

```
α_out = α_A + α_B (1 − α_A) = 0.6 + 0.5 · 0.4 = 0.8
C_out = [C_A α_A + C_B α_B (1 − α_A)] / α_out
      = [(1, 0, 0)·0.6 + (0, 0, 1)·0.2] / 0.8
      = (0.6, 0, 0.2) / 0.8 = (0.75, 0, 0.25)
```

**H4.**

```
0.5 → 0.5 / 1.5 = 0.333          3 → 3 / 4 = 0.75          19 → 19 / 20 = 0.95
```

Every value lands below 1, so it can be shown on a normal screen. Dark values barely change. Bright values are squeezed together but keep their order (3 is still darker than 19), so detail in bright areas is not clipped to flat white.

**H5.**

```
background_z = 4.2:
   deltaDepth = background_z − my_z = 4.2 − 4.0 = 0.2          (the scenery is 0.2 behind the shield here)
   deltaDepth / _DepthEffect = 0.2 / 0.5 = 0.4
   reverse = 1 − 0.4 = 0.6          max(0, 0.6) = 0.6
   effect = 0.6^2.5 = 0.2789        (a fairly dim glow)

background_z = 6.5:
   deltaDepth = 2.5          2.5 / 0.5 = 5          1 − 5 = −4          max(0, −4) = 0          effect = 0
```

The glow is strongest (1) where the shield touches the scenery and fades to nothing 0.5 units away. That is the bright line where the force field meets the ground.

**H6.**

```
normal             N · L                         diffuse max(0, N·L)     toon
(0, 1, 0)          0.8                           0.8                     1
(1, 0, 0)          0.6                           0.6                     1
(−0.8, 0.6, 0)     −0.48 + 0.48 = 0              0                       0     (0 is not > 0)
```

Smooth shading gives a different value for every normal. Toon shading gives only two flat bands with a hard edge between them.

**H7.** (The slides say "use the depth to tint the colour". The linear formula below is the standard way to do it.)

```
fog amount = (depth − start) / (end − start) = (30 − 10) / (50 − 10) = 0.5          (clamped to 0..1)
colour = lerp(surface, fog colour, 0.5) = 0.5 (0.2, 0.6, 0.2) + 0.5 (0.7, 0.7, 0.8) = (0.45, 0.65, 0.5)
```

**H8.** weights = |normal| divided by the sum of its parts.

```
|n| = (0.5, 0.5, 0.7071)          sum = 1.7071
weights = (0.2929, 0.2929, 0.4142)          (they add up to 1 ✓)
```

The z projection gets the most weight because the surface faces mostly along z. The absolute value makes a face pointing along −x use the x projection just like one pointing along +x.

---

# I. Game AI

## Questions

**I1.** A Sim has three possible tasks. Each score is (how much the object satisfies the need) × (how urgent the need is): Eat 8 × 0.9, Sleep 10 × 0.5, Play 6 × 0.3. (a) Which task is picked by "highest score"? (b) If the scores are used as probabilities, what is the chance of each task?

**I2.** In an RTS, one map cell has my influence 0.7 and the opponent has 0.4 there. Another cell has mine 0.2 and the opponent 0.9. Find the influence, tension and vulnerability values of both cells with the formulas from the lecture. What would the AI do with each cell?

**I3.** Run A\* from A to B on this grid with the rules used in the lecture: a straight step costs 10, a diagonal step costs 14, a diagonal step may not cut the corner of a wall, the heuristic is the Manhattan distance (10 per cell), and ties go to the most recently added cell. Give the order of expansion, the path and its cost.

```
       col   1   2   3   4   5
     row 1   .   .   .   .   .
     row 2   .   #   #   .   B
     row 3   A   .   #   .   .
     row 4   .   .   .   .   .
```

**I4.** For A = (1, 2) and B = (6, 5) on an empty grid (cell size 10), find the Manhattan and Euclidean heuristics. If diagonal steps cost 14, what is the true cheapest cost, and which heuristic is safe for A\*?

**I5.** A guard uses this behaviour tree. The player is visible but not in attack range. Which nodes run, and what does the guard do?

```
Selector
├── Sequence:  [See player?]  →  [In attack range?]  →  Attack
├── Sequence:  [See player?]  →  Chase
└── Patrol
```

**I6.** Run the Dijkstra algorithm from A to E on this graph: A–B 4, A–C 1, C–B 2, B–D 1, C–D 5, D–E 3.

## Solutions

**I1.**

```
Eat = 7.2          Sleep = 5.0          Play = 1.8          sum = 14.0
(a) highest score: Eat
(b) P(Eat) = 7.2 / 14 = 0.514        P(Sleep) = 5.0 / 14 = 0.357        P(Play) = 1.8 / 14 = 0.129
```

Using the score as a probability keeps the Sims from all doing the same thing at the same moment.

**I2.**

```
influence     I_Δ = mine − the opponent
tension       T   = mine + the opponent
vulnerability V   = T − I_Δ                    (as written on the lecture slide)

Cell 1:  I_Δ = 0.7 − 0.4 = 0.3      T = 1.1      V = 1.1 − 0.3   = 0.8
Cell 2:  I_Δ = 0.2 − 0.9 = −0.7     T = 1.1      V = 1.1 − (−0.7) = 1.8
```

Both cells are equally contested (same tension), but I control cell 1 (positive influence) and the opponent controls cell 2. Cell 2 is far more vulnerable for me: do not put workers there, and build defences or send soldiers there. (Some textbooks define vulnerability as T − |I_Δ|, which gives 0.8 and 0.4. Use the formula from the lecture unless the question gives another.)

**I3.** h = 10 × (columns to B + rows to B). A = (1, 3), B = (5, 2), so h(A) = 10 × (4 + 1) = 50. Cells are written (column, row).

| Step | Expand (lowest f) | Cells generated: g, h, f | Open list after the step (f) |
|---|---|---|---|
| 1 | A (g 0, f 50) | (1,2): 10, 40, **50**; (2,3): 10, 40, **50**; (2,4): 14, 50, 64; (1,4): 10, 60, 70. (2,2) is a wall | (1,2) 50; (2,3) 50; (2,4) 64; (1,4) 70 |
| 2 | (2,3) (f 50, tie) | Walls to the right and above. Down-right to (3,4) would cut the corner of wall (3,3). (2,4) through here would be g = 20, worse than 14. **Nothing new** | (1,2) 50; (2,4) 64; (1,4) 70 |
| 3 | (1,2) (f 50) | (1,1): 20, 50, 70. Up-right to (2,1) would cut the corner of wall (2,2) | (2,4) 64; (1,4) 70; (1,1) 70 |
| 4 | (2,4) (f 64) | (3,4): g = 14 + 10 = 24, h 40, f **64** | (3,4) 64; (1,4) 70; (1,1) 70 |
| 5 | (3,4) (f 64) | (4,4): 34, 30, **64**. Up-right to (4,3) would cut the corner of wall (3,3) | (4,4) 64; (1,4) 70; (1,1) 70 |
| 6 | (4,4) (f 64) | (5,3): g = 34 + 14 = 48, h 10, f **58**; (4,3): 44, 20, 64; (5,4): 44, 20, 64 | (5,3) 58; (4,3) 64; (5,4) 64; (1,4) 70; (1,1) 70 |
| 7 | (5,3) (f 58) | **B (5,2): g = 48 + 10 = 58, h 0, f 58**; (4,2): 62, 10, 72 | B 58; (4,3) 64; (5,4) 64; … |
| 8 | B (f 58) | B is the target: **stop** | – |

```
       col   1   2   3   4   5
     row 1   .   .   .   .   .
     row 2   .   #   #   .   B          path: A → (2,4) → (3,4) → (4,4) → (5,3) → B
     row 3   A   .   #   .   *          cost = 14 + 10 + 10 + 14 + 10 = 58
     row 4   .   *   *   *   .
```

A\* expanded 7 cells before reaching B. Dijkstra on the same grid finds the same cost (58) but expands 15 cells, because it spreads out in every direction. (In steps 2 and 3 the two cells tie at f = 50. Either order gives the same result.)

**I4.**

```
dx = 5, dy = 3
Manhattan = 10 × (5 + 3) = 80
Euclidean = 10 × √(25 + 9) = 58.31
True cheapest with diagonals: 3 diagonal steps + 2 straight steps = 3·14 + 2·10 = 62
```

Manhattan (80) is more than the true cost (62): it **overestimates**, so A\* is no longer guaranteed to find the shortest path. Euclidean (58.31) is below 62, so it is safe. Rule from the lecture: A\* only guarantees the shortest path if the heuristic is never higher than the real cost.

**I5.** A selector tries its children from left to right and stops at the first that succeeds. A sequence runs its children from left to right and stops at the first that fails.

```
Selector
  child 1 (Sequence):  See player? ✓   In attack range? ✗   →  the sequence FAILS, Attack is never reached
  child 2 (Sequence):  See player? ✓   Chase runs            →  the sequence SUCCEEDS (or reports "running")
  child 3 (Patrol):    not evaluated, because child 2 already succeeded
```

The guard chases. Priority is simply the left-to-right order: attack if possible, otherwise chase, otherwise patrol.

**I6.** D = shortest known distance from A. Each step visits the unvisited node with the smallest D and updates its neighbours.

| Step | Visit | Updates | D after the step: B, C, D, E |
|---|---|---|---|
| 1 | A (0) | B = 4 (via A), C = 1 (via A) | 4, 1, ∞, ∞ |
| 2 | C (1) | B = min(4, 1 + 2) = **3** (via C); D = 1 + 5 = 6 (via C) | 3, 1, 6, ∞ |
| 3 | B (3) | D = min(6, 3 + 1) = **4** (via B) | 3, 1, 4, ∞ |
| 4 | D (4) | E = 4 + 3 = 7 (via D) | 3, 1, 4, 7 |
| 5 | E (7) | target reached: stop | |

Follow the "via" notes back from E: E ← D ← B ← C ← A. **Shortest path A → C → B → D → E, cost 1 + 2 + 1 + 3 = 7.** The direct edge A–B (4) is never used, because going through C costs only 3.

---

# J. Physics

```
Constant acceleration:  v = v0 + a t          p = p0 + v0 t + ½ a t²
Newton:                 F = m a               impulse J = F Δt = m Δv
Spring with damping:    F = −k x − c v
Euler method:           p(i+1) = p(i) + h v(i)          v(i+1) = v(i) + h a(i)
Use g = 9.8 m/s² downward.
```

## Questions

**J1.** A character runs off a platform 12 m high at a horizontal speed of 8 m/s. How long is it in the air, and how far from the platform does it land?

**J2.** A ball is launched from the ground at 10 m/s at 45°. Find the time of flight, the range and the maximum height.

**J3.** A ball is dropped from p = 10 m with v = 0. (a) Do two Euler steps with h = 0.5 s. (b) Compare the position at t = 1 s with the exact value. (c) What is the Euler result at t = 1 s with h = 0.25 s and with h = 0.1 s? What pattern do you see?

**J4.** A 2 kg mass is on a spring with stiffness k = 50 N/m and damping c = 2 N·s/m. It is 0.2 m past the rest position and moving away at 1.5 m/s. Find the force and the acceleration.

**J5.** Sphere A has centre (0, 0, 0) and radius 1.5. Sphere B has centre (2, 1, 2). (a) Do they collide if the radius of B is 1.2? (b) If the radius of B is 2, find the penetration depth, the contact normal and the contact point (the "good" contact point from the lecture).

**J6.** A plane passes through r0 = (0, 1, 0) with normal n = (0, 1, 0). A sphere has centre c = (2, 2.5, 1) and radius 2. Does it collide with the plane? If so, give the penetration depth and the contact point.

**J7.** A scene has 50 moving objects. How many pair tests does a brute-force collision check need each frame? What does a broad phase do about it?

**J8.** (a) A force of 20 N pushes a 4 kg box for 0.5 s. Find the change in velocity. (b) The same box is hit with an impulse of 10 N·s. Find the change in velocity. What is the difference in a game?

**J9.** Axis-aligned boxes: A has min (0, 0, 0) and max (2, 2, 2). B has min (1.5, −1, 0.5) and max (3, 1, 1.5). C has min (2.5, 0, 0) and max (4, 1, 1). Does A overlap B? Does A overlap C?

**J10.** Separating axis test in 2D. Box A has corners (0, 0), (1, 0), (1, 1), (0, 1). Box B has corners (2, 1), (4, 1), (4, 2), (2, 2). Project both onto the axis n = (0.6, 0.8). Is n a separating axis?

**J11.** A bullet travels at 300 m/s. The physics step is 0.02 s. The wall is 0.2 m thick. Why might the bullet pass through the wall, and what are the fixes?

## Solutions

**J1.** Vertical and horizontal motion are independent.

```
vertical:    12 = ½ · 9.8 · t²     →   t = √(24 / 9.8) = 1.565 s
horizontal:  x = 8 · 1.565 = 12.52 m
```

**J2.**

```
v_x = 10 cos 45° = 7.071 m/s          v_y = 10 sin 45° = 7.071 m/s
time of flight = 2 v_y / g = 14.142 / 9.8 = 1.443 s          (up and down take the same time)
range          = v_x · time = 7.071 · 1.443 = 10.20 m
maximum height = v_y² / (2g) = 50 / 19.6 = 2.551 m
```

**J3.**

```
(a) h = 0.5, a = −9.8
    step 1:  p1 = 10 + 0.5 · 0      = 10          v1 = 0 + 0.5 · (−9.8)    = −4.9
    step 2:  p2 = 10 + 0.5 · (−4.9) = 7.55        v2 = −4.9 + 0.5 · (−9.8) = −9.8

(b) exact at t = 1 s:  p = 10 − ½ · 9.8 · 1² = 5.1 m          Euler: 7.55 m          error = 2.45 m

(c) h = 0.25 (4 steps):  p = 6.325 m          error = 1.225 m
    h = 0.1 (10 steps):  p = 5.59 m           error = 0.49 m
```

Halving the step halves the error (error = 4.9 × h here). The error is always in the same direction: each step uses the old, too-small speed, so the ball lags behind. These errors add up over time: **error creep**. This is why physics runs in a small fixed time step (FixedUpdate), often with several sub-steps per frame, and not once per rendered frame.

**J4.**

```
F = −k x − c v = −50 · 0.2 − 2 · 1.5 = −10 − 3 = −13 N          (pulling back toward the rest position)
a = F / m = −13 / 2 = −6.5 m/s²
```

The spring term depends on position, the damping term on velocity. Damping removes energy so that the mass stops bouncing.

**J5.**

```
c_B − c_A = (2, 1, 2)          d = √(4 + 1 + 4) = 3

(a) r_A + r_B = 1.5 + 1.2 = 2.7 < 3          →   no collision (gap 0.3)

(b) r_A + r_B = 1.5 + 2 = 3.5 ≥ 3            →   collision
    penetration depth = 3.5 − 3 = 0.5
    normal = (2, 1, 2) / 3 = (0.667, 0.333, 0.667)          from A toward B
    contact point = c_A + [r_A / (r_A + r_B)] (c_B − c_A) = (1.5 / 3.5)(2, 1, 2) = (0.857, 0.429, 0.857)
```

A faster form of the test compares squared values and avoids the square root: d² = 9 ≤ 3.5² = 12.25.

**J6.**

```
k = (c − r0) · n = (2, 1.5, 1) · (0, 1, 0) = 1.5          (height of the centre above the plane)
k = 1.5 < r = 2          →   collision
penetration depth = r − k = 0.5
contact point = c − k n = (2, 2.5 − 1.5, 1) = (2, 1, 1)          contact normal = the plane normal (0, 1, 0)
```

**J7.**

```
pairs = n (n − 1) / 2 = 50 · 49 / 2 = 1225 tests per frame
```

The count grows with n², so 500 objects would need 124,750 tests. The **broad phase** uses something cheap (a grid, a bounding volume hierarchy, sweep and prune) to throw away pairs that cannot possibly touch. Only the few remaining pairs go to the exact and expensive **narrow phase** test.

**J8.**

```
(a) a = F / m = 20 / 4 = 5 m/s²          Δv = a · t = 5 · 0.5 = 2.5 m/s          (builds up over the 0.5 s)
(b) Δv = J / m = 10 / 4 = 2.5 m/s        (all at once)
```

The totals are equal because 20 N × 0.5 s = 10 N·s. A force acts over time (engine thrust, gravity, wind). An impulse changes velocity in one instant (a jump, an explosion, a bullet hit, a collision response).

**J9.** Two boxes overlap only if their intervals overlap on **every** axis: A.min ≤ B.max and B.min ≤ A.max.

```
A and B:   x: 0 ≤ 3 and 1.5 ≤ 2 ✓       y: 0 ≤ 1 and −1 ≤ 2 ✓       z: 0 ≤ 1.5 and 0.5 ≤ 2 ✓       →   overlap
A and C:   x: 0 ≤ 4 but 2.5 ≤ 2 ✗                                                                 →   no overlap (stop at the first failed axis)
```

**J10.** Projection of a corner onto the axis = corner · n = 0.6x + 0.8y.

```
A corners:  (0,0) → 0      (1,0) → 0.6      (1,1) → 1.4      (0,1) → 0.8          interval [0, 1.4]
B corners:  (2,1) → 2.0    (4,1) → 3.2      (4,2) → 4.0      (2,2) → 2.8          interval [2.0, 4.0]
1.4 < 2.0: the intervals do not overlap (gap 0.6)
```

Yes, n is a separating axis, so the boxes do **not** collide. One separating axis is enough to say "no collision". To say "collision", the intervals must overlap on **all** the candidate axes (for two boxes in 2D: the edge normals of both boxes).

**J11.**

```
distance per step = 300 × 0.02 = 6 m          wall thickness = 0.2 m
```

Collision is only tested at the end of each step. In one step the bullet jumps 6 m, so it can be in front of the wall on one step and behind it on the next, with no overlap ever seen: **tunnelling**. Fixes from the lecture: make the small object larger, make it go slower, or use a shorter time step. Better: test the whole movement, with a swept shape or a ray cast from the old position to the new one (continuous collision detection). Bullets in most games are ray casts for this reason.

---

# After the drills

If any group took more than a few minutes per question, read the matching lecture note again and then redo the group:

| Group | Lecture note |
|---|---|
| A, B | Lec 01 - Introduction and Basics |
| C | Lec 03 - Rendering |
| D | Lec 02 - Animation |
| E | Lec 06 - Procedural Content Generation, and the Labs note |
| F | Lec 08 - Rotation |
| G | Lec 11 - Ray Tracing |
| H | Lec 07 - Shader |
| I | Lec 09 - Game AI |
| J | Lec 10 - Game Physics |

Then sit Mock Exam A and Mock Exam B under exam conditions.

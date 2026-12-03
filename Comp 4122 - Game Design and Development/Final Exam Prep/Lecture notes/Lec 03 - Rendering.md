# Lec 03 — Rendering

> **Built from:** all 140 slides of "Lecture 3 - Rendering-1.pdf" (text and pictures), plus question 5 of "Lecture 6 - Exercise_Math Tutorial.pdf".
> **Exam weight:** very high. A 17 to 20 mark rendering-pipeline calculation (world space, view space, NDC, pixel, then "is the vertex seeable?") has appeared in all three past papers, each time with short follow-ups on the spaces, on rasterization vs ray tracing, and on forward vs deferred rendering. One paper also asked why a generated cube is lit strangely (vertex normals, slide 93).

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A game stores a 3D world as lists of numbers. Your screen is flat and made of coloured dots. **Rendering** is the work of turning those numbers into one flat picture, about 60 times every second.

Think of a photo studio. You place a statue on the floor. You stand the camera somewhere and point it. Then you press the button and get a flat photo. A game engine does the same three jobs with maths: place, look, press.

This is the most important lecture. A 17 to 20 mark question on it has been in every past paper: follow one point through world space, view space, NDC and pixel, then say if the camera can see it. Colour, lights, textures and speed tricks give the shorter questions.

```
numbers (model)  --move/turn/resize-->  world  --camera view-->  view
      --lens squeeze-->  NDC (cube -1..1)  --stretch-->  pixels
                                  |
                  triangles -> fragments -> z-buffer -> shading -> picture
```

### 2. What you need before you start

- Coordinates (x, y, z), vectors, dot and cross product: `0a - Basics From Zero.md`, sections 2, 3, 5 and 6.
- Angles, sin, cos, tan and your calculator in degree mode: section 4.
- Matrices, and moving, turning and resizing with them: sections 7 and 8.
- Mixing values with weights (for barycentric weights): section 9. Greek letters such as θ: section 10. Mesh, vertex, normal, texture, shader: section 12.

### 3. The ideas, one at a time

**Idea 1: Two ways to draw a 3D world**

First way: take each triangle and ask "which pixels does it cover?" The official word is **rasterization**. It is fast, so game engines such as Unity use it (real-time rendering). Second way: take each pixel and ask "what does a light ray through it hit?" The official word is **ray tracing**. It gives better reflections and shadows but is slow, so tools such as Blender use it (offline rendering). The two can be mixed, as in Unreal's real-time ray tracing. This lecture teaches rasterization.

Tiny example: a game needs 60 pictures every second, so it uses rasterization. A film frame that may take one hour can use ray tracing.

In the exam: "Name this process. What is the other method? How do they differ?" (2 marks).
Full detail: Part 1 below.

**Idea 2: A point gets a fourth number, so one matrix does everything**

A **mesh** is the shape of a model, built from triangles. A **vertex** is a corner of a triangle, stored as (x, y, z). We move, turn and resize vertices with **matrices**. A 3×3 matrix cannot move a point, because moving is an addition. The fix: add a fourth number that is always 1, giving (x, y, z, 1). This is the **homogeneous form**, and the matrix is a **4×4 matrix**. Now moving is also a multiplication.

- **Scale** S: multiplies each coordinate by its own factor. S = diag(sx, sy, sz, 1) (diag: these numbers on the diagonal, zeros elsewhere).
- **Translation** T: moves the point. The offsets tx, ty, tz sit in the last column.
- **Rotation** R: turns the point about an axis. Rx, Ry, Rz are in Part 2.

Tiny example: move the point (8, 10.2, 15.1) by (−2, 0, −2). Each matrix row gives one output number: multiply the row with x, y, z, 1 and add. The 1 picks up the last column. The result is (6, 10.2, 13.1).

Hook for rotation: the axis you turn about keeps a plain 1 in its own row and column. **Ry is the odd one**: its minus sign is at the bottom-left, not the top-right.

In the exam: you build these matrices inside the long calculation.
Full detail: Part 2 below.

**Idea 3: Which way is "clockwise"? The sign of θ**

The letter θ (say "theta") is the angle you put into the rotation matrix. This lecture uses a **left-handed** system, like Unity: x right, y up, z forward into the screen. In it, Rx, Ry, Rz turn **clockwise** when θ is positive. So:

- "rotate clockwise by α" means θ = +α.
- "rotate counter-clockwise (anti-clockwise) by α" means θ = −α.

Tiny example: "counter-clockwise 10° about z" gives θ = −10°, so cos θ = 0.9848 and sin θ = −0.1736.

In the exam: a wrong sign ruins every later number. Write the rule at the top of your answer.
Full detail: Part 2 below.

**Idea 4: Order matters (TRS)**

In a chain of matrices, the one on the **far right** is applied first. Unity's Transform is a **TRS** matrix: L = T·R·S. Scale first, rotate second, translate last. Scaling and rotating happen about the origin, so moving must come last.

Tiny example: v = (1, 0, 0), scale by 2, rotate 90° about z, move by (1, 0, 0). The steps give (2, 0, 0), then (0, 2, 0), then (1, 2, 0). The opposite order (S·R·T) gives (0, 4, 0).

In the exam: use the order the question states. "Rotate, then scale, then move" is T·S·R, not T·R·S.
Full detail: Part 2 and Part 3 below.

**Idea 5: A child sits inside its parent (local and world transform)**

An object can be a child of another object. Its **local transform** L is its place measured from its parent. This is what the Unity Inspector shows. Its **world transform** W is its place measured from the world origin. Multiply the local transforms from the root down to the object: W = L(parent) · L(child). The object's own L is on the right, because the vertex goes through it first.

Tiny example: parent T(5, 0, 0)·S(2, 2, 2), child T(0, 3, 0), child vertex (1, 0, 0). Child first: (1, 3, 0). Parent scale: (2, 6, 0). Parent move: (7, 6, 0). The offset 3 became 6, because the parent's scale also applies.

In the exam: skeleton joints are chains of parents. Short questions ask why we need local and world space.
Full detail: Part 3 below.

**Idea 6: Undoing a transform (inverse)**

The **inverse** of a matrix undoes it. Translation: negate the offsets. Scale: use 1/s. Rotation: flip the sign of θ (or transpose, which means swap rows and columns; R⁻¹ = Rᵀ). For a chain, invert each matrix **and reverse the order**: (A·B)⁻¹ = B⁻¹·A⁻¹. Hook: you put on socks, then shoes; to undo, shoes come off first.

Tiny example: M = T(1, 2, 3)·Rz(90°) turns, then moves. So M⁻¹ = Rz(−90°)·T(−1, −2, −3) moves back, then turns back.

In the exam: you need this for the view matrix.
Full detail: Part 4 below.

**Idea 7: Model space, world space, view space (the photo studio)**

A **space** is a way of measuring positions: from which origin, along which axes. The same statue has different numbers in different spaces.

- **Model space** (local or object space): the sculptor measures the statue from its own base. These are the numbers stored in the mesh.
- **World space**: you put the statue on the studio floor. Now every position is measured from one mark on the floor, shared by all objects, lights and the camera. v_world = W·v_local.
- **View space**: you stand the camera. Now everything is measured from the lens: camera at the origin, looking along +z, +x to its right, +y above.

The **view matrix** takes world to view. It is the inverse of the camera matrix: v_view = C⁻¹·v_world. C is the camera's world transform. Why the inverse? If the camera moves 3 to the right, the world looks 3 to the left. So you undo the camera's own placement.

A camera has a position and a rotation, no scale. For "rotated, then moved": C = T_c·R_c, so C⁻¹ = R_c⁻¹·T_c⁻¹. In words: **subtract the camera position first, then rotate back by the opposite angle.**

In the exam: "Calculate the view space coordinate", and "difference between object, world, view and NDC space".
Full detail: Part 5 below.

**Idea 8: The camera has a seeing box (frustum, near, far, FOV)**

A camera sees a pyramid with the top cut off. The official word is **viewing frustum**. The letters:

- **n**: the near plane, the closest depth drawn. **f**: the far plane, the farthest depth drawn.
- **FOV**: field of view, the opening angle. **HFOV** is horizontal, **VFOV** vertical. A bigger angle sees more.
- **r**: distance from the centre to the right edge on the near plane. **t**: distance to the top edge. The box is symmetric, so the left edge is −r and the bottom is −t.
- **W**, **H**: screen width and height in pixels. The aspect ratio is W/H.

```
r = n · tan(HFOV / 2)
t = r / (W / H)
(with a vertical FOV instead:  t = n · tan(VFOV / 2),  r = t · (W / H))
```

Halve the angle first. Keep the calculator in degree mode.

Tiny example: HFOV = 90°, n = 0.5, screen 1600 × 900. r = 0.5 · tan(45°) = 0.5. Aspect ratio = 1600 / 900 = 1.7778. t = 0.5 / 1.7778 = 0.28125.

*Orthographic* projection keeps far objects the same size (a box, not a frustum). Games use *perspective*, where far objects look smaller.

In the exam: you compute r and t at the start of the projection step.
Full detail: Part 6 below.

**Idea 9: Squeeze the box into a cube (clip, NDC, pixel, seeable)**

The lens squeezes the frustum into a standard cube in three steps.

1. **Clip space.** v_clip = P · v_view, with four numbers (x, y, z, w). The fourth, w_clip, equals z_view, the depth.

```
P = [ n/r  0    0             0          ]
    [ 0    n/t  0             0          ]
    [ 0    0    (f+n)/(f−n)  −2fn/(f−n)  ]
    [ 0    0    1             0          ]
```

2. **NDC (normalized device coordinates).** Divide x, y, z by w. The official word is **perspective division**. The result is a cube from −1 to +1 on every axis, the same for every camera: x = −1 left edge, +1 right edge; y = −1 bottom, +1 top; z = −1 near plane, +1 far plane.
3. **Pixel.** The **viewport transform** stretches the cube to the screen: ((x_NDC + 1)/2 · W, (y_NDC + 1)/2 · H).

A vertex is **seeable** only if **−1 ≤ x_NDC, y_NDC, z_NDC ≤ 1**. All three must pass.

Tiny example (new numbers): n = 1, f = 11, r = 1, t = 1, screen 100 × 100, view coordinate (1, 0, 2). x_clip = 1, y_clip = 0, z_clip = (12/10)·2 − 22/10 = 0.2, w_clip = 2. NDC = (0.5, 0, 0.1), all inside −1…1, so seeable. Pixel = (75, 50).

In the exam: this ends the big calculation, followed by "is it seeable?".
Full detail: Part 7 below, and the section "The pipeline calculation, step by step".

**Idea 10: From triangles to pixels (fragments and the z-buffer)**

Each projected triangle covers some pixels. Each covered piece is a **fragment**, a "potential pixel". The **edge function** is a sign test for which side of a triangle edge a point lies on. If all three tests are positive, the point is inside. The corner order is the **winding order**: Unity clockwise, Unreal counter-clockwise.

Many fragments land on one pixel. The **z-buffer** keeps, per pixel, the depth of the nearest fragment so far. A new fragment replaces it only if it is closer. Object order does not matter.

Tiny example: depths 0.6, 0.2, 0.4 arrive (smaller is closer). The buffer holds 0.6, then 0.2, and 0.4 is thrown away.

**Z-fighting** is flicker where two surfaces have almost the same depth. Stored depth has limited precision, and z_NDC depends on 1/z, so precision is poor far away. Reduce it by making the distance between n and f smaller, mainly by pushing the near plane out.

In the exam: "What causes z-fighting and how do you reduce it?"
Full detail: Part 8 below.

**Idea 11: Smoothing jagged edges (anti-aliasing)**

One sample per pixel gives all-or-nothing edges that look like stairs. **Anti-aliasing** smooths them by sampling more.

- **SSAA** (super-sampling): draw a bigger image, then shrink it. Best, most expensive. Hook: Size.
- **MSAA** (multisample): several sample points per pixel, averaged: C_final = (1/N)·ΣC_i (Σ means add up all N sample colours C_i). Medium cost. Hook: Many points.
- **FXAA** (fast approximate): find edges in the finished picture and blur them. Cheapest. Hook: Filter afterwards.

Tiny example: 4 samples, a red triangle (1, 0, 0) covers 2, white (1, 1, 1) covers 2. The average is (4, 2, 2)/4 = (1, 0.5, 0.5), a pink.

In the exam: "Name the types of anti-aliasing and how they differ."
Full detail: Part 10 below.

**Idea 12: Colour from light (shading and illumination)**

**Shading** means working out a surface colour, usually from light. The **normal** N is the unit vector the surface faces. L is the unit vector toward the light.

- **Lambert** (matt): final colour = k_d · (L · N) · I. k_d is the surface colour (**albedo**), I the light strength, L · N the cosine of the angle between L and N.
- **Phong** adds a highlight: I = k_a·I_a + k_d·(L·N)·I_d + k_s·(R·V)ⁿ·I_s. R is the reflection vector, V the view direction. Parts: ambient (constant glow), diffuse (Lambert), specular (highlight).
- **Blinn-Phong** swaps (R·V) for (N·H), with H = (L + V)/‖L + V‖, the half-way vector (‖ ‖ means length).
- **PBR** simulates real light (parameters: metallic, smoothness). **Toon shading** snaps light to a few fixed levels.

Tiny example (Lambert): N = (0, 1, 0), L = (0.7071, 0.7071, 0), k_d = (1, 0.2, 0.2), I = 1. L · N = 0.7071, so the colour is (0.7071, 0.1414, 0.1414).

**Local illumination** is direct light only: cheap, less realistic. **Global illumination** adds bounced light: realistic, expensive. A **lightmap** is bounced light computed in advance ("baked") into a texture for static scenery. Moving objects are not in it, so we also bake **light probes**, stored as **spherical harmonics**.

In the exam: MCQ (multiple-choice question) on the shading formulas, lights and lightmaps.
Full detail: Part 11 and Part 12 below.

**Idea 13: Material, shader, texture, UV and normals (and the cube problem)**

A **shader** is the program that computes position and colour. A **material** is one shader plus one set of values. A **texture** is an image used as one of those values. Think: recipe, one dish, one ingredient. Tiny example: ten crates share one material, a gold statue has another, both use the Standard shader: 1 shader, 2 materials.

A **UV coordinate** (u, v) says which point of the image belongs to a vertex, both from 0 to 1. A **vertex normal** is the normal stored at a vertex.

The cube problem (a past question): with 8 shared vertices each corner holds one averaged normal, so lighting blends across faces like a blurry ball. Fix: 4 own vertices per face, so **24 vertices**, each with its face normal.

In the exam: "Why does the lighting of my generated cube look strange?" and "material vs shader vs texture".
Full detail: Part 13 below.

**Idea 14: Shaders, barycentric weights and fake detail**

The **vertex shader** runs once per vertex and decides its position. The **fragment shader** (pixel shader) runs once per fragment and decides its colour. Vertex values are **interpolated**: blended between the three corners.

The blend uses **barycentric coordinates**: three weights (u, v, w) that sum to 1, one per corner. Each is the share of the triangle's area opposite its corner.

Tiny example: corners (0,0), (4,0), (0,4), point P = (1, 1). The weights are (0.5, 0.25, 0.25). Check: 0.5·(0,0) + 0.25·(4,0) + 0.25·(0,4) = (1, 1).

A **normal map** is a texture of small fake normals: it changes the lighting, not the shape. It needs **tangent space** (a small frame T, B, N on the surface): n_final = n_map.x·T + n_map.y·B + n_map.z·N. A **displacement map** really moves vertices along their normals. A **parallax map** shifts the texture look-up.

In the exam: shader code is a reading question; barycentric weights are a short calculation.
Full detail: Part 14 and Part 15 below.

**Idea 15: Fewer triangles when you can (LOD, tessellation, Nanite)**

Far objects cover few pixels, so thousands of triangles are a waste.

- **LOD** (level of detail): the artist makes several meshes; the engine swaps to a simpler one when far.
- **Tessellation**: the GPU (graphics chip) adds triangles to a coarse mesh where detail is needed.
- **Geometry shader**: an optional stage that turns a primitive (a point, line or triangle) into a new set, for example spikes.
- **Nanite** (Unreal): from the most detailed model, the engine builds a hierarchy of triangle clusters and picks the right level per cluster. It is not LOD modelling and not tessellation.

Hook: LOD is many models by hand. Tessellation is coarse in, detail out. Nanite is detail in, right amount out.

In the exam: "purpose of LOD and tessellation", and an MCQ comparing the three.
Full detail: Part 16 and Part 18 below.

**Idea 16: When to compute colour (forward vs deferred)**

**Forward**: rasterize, shade every fragment, then z-buffer. Hidden fragments are shaded for nothing. **Deferred**: first find the seeable fragments and store position, normal, albedo and specular in a **G-buffer**; then light each visible pixel once. Deferred handles many lights better, but needs more memory and is worse with transparent objects. Unity uses forward by default, Unreal deferred.

In the exam: "Difference between forward and deferred? Benefit of deferred?" (1.5 marks).
Full detail: Part 17 below.

**Smaller topics you should recognise**

- Orthographic matrix: no division by depth, so size stays the same (Part 6).
- OpenGL is right-handed (camera looks along −z); DirectX is left-handed. The exam uses the left-handed matrix with +1 in the bottom row (Part 9). OpenGL, DirectX and Vulkan are the graphics libraries engines call (Part 9).
- Sorting problem: objects that overlap in a cycle have no correct order, so the z-buffer works per fragment (Part 8).
- Skeleton: a joint's world transform is a chain of its parents' local transforms (Part 3).
- Vertex attributes: position, normal, UV, colour, bone weights, bone indices, tangent (Part 13).
- Lights: directional (sun), point and spot (local), ambient (even background) (Part 11).
- Shader languages (the languages shaders are written in): Cg, HLSL, GLSL, ShaderLab, node editors (Part 16).
- Slides 11 to 13 are motivation only (Part 1). The lecturer's recap list is in Part 19.

### 4. How to answer the exam questions, step by step

**Question type 1: The pipeline calculation (17 to 20 marks)**

Write one labelled block per step, so you keep marks for method even after a slip in arithmetic. Keep four decimals until the end.

Steps in small pieces:

1. Write the givens: v, the object's operations in order, the camera's operations in order, HFOV, n, f, W, H.
2. Write: "Left-handed system, column vectors." Turn each rotation into a signed θ: clockwise α is +α, counter-clockwise α is −α.
3. **World.** One 4×4 matrix per operation. The first operation goes on the far right, next to v. Apply them one by one from right to left and write the vector after each.
4. **View.** Build C (for "rotated, then moved": C = T_c·R_c). Invert: C⁻¹ = R_c⁻¹·T_c⁻¹. Subtract the camera position from v_world, then rotate by the opposite angle.
5. **Letters.** r = n·tan(HFOV/2), t = r/(W/H). Then n/r, n/t, (f+n)/(f−n) and −2fn/(f−n).
6. **Clip.** x_clip = (n/r)·x_view, y_clip = (n/t)·y_view, z_clip = ((f+n)/(f−n))·z_view − 2fn/(f−n), w_clip = z_view.
7. **NDC.** Divide x_clip, y_clip, z_clip by w_clip.
8. **Pixel.** ((x_NDC + 1)/2·W, (y_NDC + 1)/2·H).
9. **Seeable?** Check all three NDC numbers against −1 and 1. Name the one that fails and give a fix.

Worked example, copied from the note (Math Tutorial question 5). v = (1, 2, 7). Order for the object: (1) rotate clockwise about y by 45°; (2) scale by (0.5, 1, 0.5); (3) move by (5, 8, 3). The camera has HFOV 90°, n = 0.5, f = 50. It is rotated counter-clockwise about z by 10°, then moved by (1, 1, −1). Screen 1600 × 900.

```
Signs:   object: clockwise 45° about y      → θ = +45°   (cos 45° = sin 45° = 0.7071)
         camera: counter-clockwise 10° about z → θ = −10°   (cos 10° = 0.9848, sin 10° = 0.1736)

World:   v_world = T·S·R·v   (rotate first, so R is on the right)
         R·v:      (5.6569, 2, 4.2426, 1)
         S·(R·v):  (2.8284, 2, 2.1213, 1)
         T·(S·R·v):(7.8284, 10, 5.1213, 1)
         v_world = (7.8284, 10, 5.1213)

View:    C = T_c · Rz(−10°),   C⁻¹ = Rz(+10°) · T(−1, −1, +1)
         T_c⁻¹·v_world = (6.8284, 9, 6.1213, 1)
         x = 0.9848·6.8284 − 0.1736·9 = 5.1619
         y = 0.1736·6.8284 + 0.9848·9 = 10.0490
         z = 6.1213
         v_view = (5.1619, 10.0490, 6.1213)

Letters: r = 0.5·tan(45°) = 0.5          t = 0.5 / 1.7778 = 0.28125
         n/r = 1   n/t = 1.7778   (f+n)/(f−n) = 1.0202   −2fn/(f−n) = −1.0101

Clip:    x_clip = 5.1619
         y_clip = 1.7778 · 10.0490 = 17.8649
         z_clip = 1.0202 · 6.1213 − 1.0101 = 5.2349
         w_clip = 6.1213
NDC:     (0.8433, 2.9185, 0.8552)
Pixel:   x = (0.8433 + 1)/2 · 1600 = 1474.61    y = (2.9185 + 1)/2 · 900 = 1763.31
Seeable? y_NDC = 2.9185 > 1 → NOT seeable (above the top of the screen).
```

Self-check: w_clip must equal z_view.

How to make it seeable without moving the vertex or the camera position:

- x or y outside −1…1: increase the FOV, or rotate the camera toward the vertex.
- z_NDC > 1 (beyond far): increase f. z_NDC < −1 (before near): decrease n.
- w_clip ≤ 0 (behind the camera): rotate the camera to face the vertex. No FOV can fix it.

For the example above, tan(HFOV/2) must be at least 2.9185, so HFOV ≥ 142.2°. Changing n or f would not help, because the failing number is y, not z.

**Question type 2: "Difference between object, world, view and NDC space" (2 marks)**

Frame: "Object space is measured from ___. World space from ___. View space from ___. NDC space is ___."

Model answer: Object space uses the object's own origin. World space uses one global origin shared by all objects, lights and the camera. View space uses the camera as origin, looking along +z. NDC space is a cube from −1 to 1, the same for every camera, used to decide visibility.

**Question type 3: Rasterization vs ray tracing (2 marks)**

Frame: "The process is ___. It starts from ___ and is used for ___. The other method is ___. It starts from ___."

Model answer: Projecting triangles to the screen and filling the pixels they cover is rasterization. It starts from triangles, is fast, and is used for real-time games. The other method is ray tracing. It starts from pixels: a ray goes through each one. It is more realistic but slower, so it is used offline.

**Question type 4: Forward vs deferred (1.5 marks)**

Frame: "Forward ___. Deferred ___. Benefit ___. Cost ___."

Model answer: Forward shades every fragment, then the z-buffer keeps the nearest, so hidden fragments are shaded for nothing. Deferred first finds the visible fragments (stored in a G-buffer), then lights each visible pixel once. Benefit: many lights are affordable. Cost: more memory and trouble with transparent objects.

**Question type 5: The strange cube, and z-fighting (short questions)**

Cube frame: "Each vertex stores ___ normal. With 8 shared vertices ___. Fix: ___."

Model answer: Each vertex stores one normal. With 8 shared vertices each corner normal is the average of three faces, so lighting blends across faces like a ball. Fix: 4 own vertices per face (24 in total), each with its face normal.

Z-fighting answer: two surfaces have almost the same depth, and the depth buffer has limited precision, worst far away because z_NDC depends on 1/z. Reduce it by making the distance between near and far smaller, mainly by pushing the near plane out.

### 5. Quick check

1. In the left-handed system, what θ do you use for "rotate counter-clockwise by 30°"?
Answer: θ = −30°.

2. What is the matrix order for "rotate, then scale, then move"?
Answer: T·S·R. The first operation, rotate, is on the right.

3. A camera is rotated, then moved. Write the view matrix.
Answer: C⁻¹ = R_c⁻¹·T_c⁻¹. Subtract the camera position first, then rotate back.

4. HFOV = 90° and n = 0.5. What is r?
Answer: r = 0.5·tan(45°) = 0.5.

5. A vertex has NDC (0.3, −0.2, 1.4). Is it seeable? What do you change?
Answer: No. z_NDC = 1.4 is more than 1, beyond the far plane. Increase f.

6. NDC (0, 0.5) on an 800 × 600 screen. Which pixel?
Answer: ((0 + 1)/2·800, (0.5 + 1)/2·600) = (400, 450).

7. Why is object order irrelevant for the z-buffer?
Answer: It works per fragment and keeps the nearest depth per pixel, in any order.

8. How many vertices should a cube have, and why?
Answer: 24, four per face, so each face has its own normal.

### 6. Where to go next

1. Read these ★ Parts first, in this order: Part 2 (matrices and the sign of θ), Part 3 (TRS and world transform), Part 4 (inverses), Part 5 (view space), Part 6 and Part 7 (projection, NDC, pixel), then the section "The pipeline calculation, step by step".
2. Read the ★ items of Part 8, Part 10, Part 13 and Part 17 next, then the rest of the Parts.
3. Practice: do Group B (Transformations) and Group C (Rendering pipeline) in `5 - Calculation Drills.md`.
4. Practice: do the section "Lecture 3 — Rendering" in `6 - MC Question Bank.md`.
5. Check your method on the three past pipeline questions solved in `2 - Past Papers Worked Solutions.md`. Use the worked example above to learn the method first.

---

## The lecture in one minute

- Rendering turns numbers that describe a 3D scene into a 2D picture made of coloured pixels. There are two ways: **rasterization** (real-time, game engines) and **ray tracing** (offline, 3D modelling tools). This lecture is about rasterization.
- Every move, turn and resize is a **4×4 homogeneous matrix**. A point is written (x, y, z, 1). Transforms are chained by multiplying, and the one applied first sits on the right.
- Unity's Transform is a **TRS matrix**, L = T·R·S. An object's **world transform** is the product of its own local transform and those of all its parents.
- An **inverse** matrix undoes a transform: T⁻¹ negates the offsets, S⁻¹ uses 1/s, R⁻¹ = Rᵀ = R(−θ), and (A·B)⁻¹ = B⁻¹·A⁻¹.
- The pipeline is a chain of spaces: **model → world → view → clip → NDC → screen**. World = W·v. View = C⁻¹·world. Clip = P·view. NDC = clip ÷ w. Pixel = ((x+1)/2·W, (y+1)/2·H).
- A vertex is visible only if **−1 ≤ x, y, z ≤ 1 in NDC**.
- Triangles become **fragments** through the edge function. The **z-buffer** keeps the nearest fragment per pixel. **Z-fighting** appears when two surfaces have almost the same depth.
- **Anti-aliasing** (SSAA, MSAA, FXAA) smooths jagged edges. **Shading** colours the fragments: Lambert, Phong, Blinn-Phong, PBR, toon.
- A **material** is a shader plus one set of parameter values. A **texture** is one kind of parameter. A cube needs separate vertices per face so that each face has its own normal.
- **Forward** rendering shades every fragment and then depth-tests. **Deferred** rendering finds the visible fragments first and shades only those. **Nanite** picks the right number of triangles from a hierarchy of triangle clusters.

| Question the exam asks | Tool from this lecture |
|---|---|
| "Calculate the world space coordinate of v" | Build S, R, T as 4×4 matrices and multiply in the stated order, first operation on the right (Parts 2, 3) |
| "Calculate the view space coordinate" | v_view = C⁻¹·v_world, C⁻¹ = R⁻¹·T⁻¹ (Parts 4, 5) |
| "Calculate the NDC" | r = n·tan(HFOV/2), t = r/(W/H), clip = P·v_view, divide by w (Parts 6, 7) |
| "Calculate the pixel coordinate" | Viewport transform (Part 7) |
| "Is the vertex seeable? How to make it seeable without moving it?" | The −1 to 1 test, then widen the FOV, change near/far or rotate the camera (the recipe section) |
| "Difference between object, world, view and NDC space" | Parts 5 to 7 and the model answer |
| "Name this process and the other one from class" | Rasterization vs ray tracing (Part 1) |
| "Forward vs deferred rendering" | Part 17 |
| "Why does the lighting of my generated cube look strange?" | Vertex normals (Part 13) |
| "What causes z-fighting and how to reduce it?" | Part 8 |
| MCQ on winding order, AA types, lights, material vs shader vs texture, LOD vs tessellation vs Nanite | Parts 8, 10, 11, 13, 16, 18 |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Mesh | "The geometry of the 3D model is called a mesh" | The shape of a model, built from triangles |
| Vertex | "A triangle is formed by three vertices" | A corner point, stored as (x, y, z) |
| Rendering | "project 3D objects onto the 2D screen" | Turning scene numbers into a picture |
| Rasterization | "the process of projecting 3D objects onto a 2D screen" | Project each triangle to the screen, then fill the pixels it covers |
| Ray tracing | "commonly used for offline rendering" | Shoot a ray through each pixel and see what it hits |
| Homogeneous form | "a 4-by-4 matrix"; v = (x, y, z, 1) | Add a fourth number so that moving is also a matrix |
| Transformation matrix | "can include translation, scaling, rotation or more" | One matrix that moves, turns and resizes |
| TRS matrix | L = T·R·S | Scale first, rotate second, translate last |
| Local transform | "defines it relative to its parent object" | Where the object is, measured from its parent |
| World transform | W, "the resulting transformation" | Where the object is, measured from the world origin |
| Model (local) space | "All vertices are located in local space of the model" | Coordinates as the artist modelled them |
| World space | "a global frame of reference" | One shared coordinate system for the whole scene |
| View space | "reorientate everything from the perspective of the camera" | Coordinates measured from the camera |
| View matrix | "the inverse of camera matrix" | C⁻¹, takes world to view |
| Viewing frustum | "The volume where the camera can 'see' things" | A pyramid with the tip cut off |
| Near, far plane | n and f, "the near and far clipping plane" | Nearest and farthest depth that is drawn |
| FOV | "determines how much we can see" | The opening angle of the camera |
| Clip space | "where we clip away unnecessary vertices" | The 4D result of the projection matrix |
| Perspective division | "The division by w-component" | Divide x, y, z by w |
| NDC | Normalized device coordinate | A cube from −1 to 1 on every axis |
| Viewport transform | "get the pixel coordinate" | NDC to pixels |
| Winding order | "the vertex order matters" | Clockwise or counter-clockwise listing of a triangle's corners |
| Fragment | "potential pixels" | A pixel-sized piece of a triangle, not yet final |
| Edge function | "If all three edge functions return a positive value... inside the triangle" | A sign test for which side of an edge a point is on |
| Z-buffer | "determine whether a fragment will be ultimately used" | Per-pixel memory of the nearest depth so far |
| Z-fighting | "the depth test may be unable to determine which one goes first" | Two surfaces flicker through each other |
| Anti-aliasing | "fix the artefacts by smoothing them" | Remove jagged edges |
| Shading | "the process of coloring an object" | Working out the colour, usually from light |
| Albedo | "the material color" | Base colour of the surface |
| Material | "an artist's encapsulation of the surface's visual appearance" | A shader plus one set of values |
| Shader | "It is implemented by a shader" | The program that computes position and colour |
| Texture | "A texture can be a parameter for a material" | An image used as input data |
| UV coordinate | "map the 3D surface onto a 2D image" | Which point of the image belongs to this vertex |
| Vertex normal | "Each vertex has its own normal" | The direction the surface faces at that vertex |
| Barycentric coordinate | "interpolating the fragments' information from the vertices" | Three weights (u, v, w) that sum to 1 |
| Normal map | "provide local normal details" | A texture of fake small-scale normals |
| Tangent space, TBN | "a flat space viewed from a point on a surface" | A small local frame glued to the surface |
| Displacement map | "provides displacement information to the vertex shader" | A texture that really moves vertices |
| LOD | "Closer the object, the more detail" | Swap in simpler meshes at distance |
| Tessellation | "generate new vertices (primitives)" | The GPU subdivides triangles |
| Geometry shader | "take in a set of vertices... generate a new set" | Optional stage that makes new primitives |
| Forward rendering | "We rasterize, we shade the fragments, we z-buffer them" | Shade everything, then keep the nearest |
| Deferred rendering | "First, we find the seeable fragments. Then, we render the color" | Find what is visible, then shade only that |
| Local, global illumination | "direct lighting only" / "both direct and indirect lighting" | Without or with bounced light |
| Lightmap | "we use baking to get a lightmap" | Lighting computed in advance and stored in a texture |

---

## Part 1 — What rendering is; rasterization vs ray tracing (slides 1–13)

> **In plain words.** This part says what rendering is: turning numbers that describe a 3D scene into a flat picture of coloured pixels. There are two ways to do it. Rasterization starts from the triangles and is fast. Ray tracing starts from the pixels and is slow but realistic. The exam asks you to name the process and the other method, and say how they differ.
>
> **Words in this part.** *rendering* = turning scene numbers into a picture. *mesh* = the shape of a model, made of triangles. *vertex* = a corner point of a triangle, stored as (x, y, z). *rasterization* = project each triangle to the screen, then fill the pixels it covers. *ray tracing* = send a ray through each pixel and see what it hits. *real-time rendering* = drawing fast enough to play a game. *offline rendering* = drawing slowly, ahead of time, for films. *pixel* = one coloured dot of the screen. *shadow ray* = a ray from a hit point toward the light.

**Recall (slides 3–4).** A 3D model stands for a "physical" object. Its geometry is a **mesh**, and a mesh is made of triangles. A triangle has three **vertices**. Each vertex position is a 3D vector (x, y, z). The slide draws a dolphin mesh and one triangle with v0 = (8, 10.2, 15.1), another corner (4, −0.2, 9.3) and a third (12.5, 0.1, 17.8).

**The problem (slide 5).** "How does a computer produce images? Especially since we begin with only numbers." Answer: "It uses a rendering pipeline that project 3D objects onto the 2D screen." Input: numbers representing a 3D scene. Output: a 2D plane with coloured pixels.

### ★ Two main approaches (slides 6–9)

| | Rasterization | Ray tracing |
|---|---|---|
| Idea | Take each triangle, project it onto the screen, find the pixels it covers | From the camera, send a ray through each pixel, find what it hits, then send more rays (shadow ray to the light, reflection rays) |
| Loop runs over *(extra)* | Objects (triangles) | Pixels (rays) |
| Use (slide 8) | "commonly used for **real-time rendering** for game engines" (Unity) | "commonly used for **offline rendering** with 3D modelling tools" (Blender) |
| Result (slide 7: "Notice the rendering result is different") | Fast, but reflections, shadows and bounced light need extra tricks *(extra)* | Slower, but reflections and shadows come out naturally *(extra)*. The slide shows the same teapot twice: the ray-traced one has real reflections |

Slide 9: "they can be mixed together, like Unreal's Real-Time Ray Tracing". Its picture compares screen-space reflections with ray-traced reflections on the same scene.

Draw this if asked to illustrate the difference:

```
RASTERIZATION                            RAY TRACING
(start from the triangle)                (start from the pixel)

  triangle in 3D                                           * light
      /\                                                  /
     /  \    project                                     /  shadow ray
    /____\   ------->  +--+--+--+       image           /
                       |  |##|  |       plane          /
                       +--+--+--+   eye   |           /
                       |##|##|##|    o----+----------X   hit point on the object
                       +--+--+--+         |  view ray
                                      (one pixel)
   "which pixels does this            "what does this pixel's ray hit,
    triangle cover?"                    and can the hit point see the light?"
```

**Slide 10** fixes the scope: "This rendering lecture focus on rendering with the rasterization pipeline, which is typically used for real-time game engines." Its picture is the whole pipeline in one line:

```
3D mesh --[Vertex processing]--> triangles in screen space --[Rasterization]--> fragments
        --[Raster operations + texture filtering]--> fragments with colours
        --[Fragment processing]--> image output
```

**Slides 11–13, "Why learning graphics?"** The slides claim "graphics (or the technical art) is actually regressing" and show newer games looking worse than older ones (a 2015 vs 2026 comparison, Assassin's Creed Unity vs Shadows, a video on dynamic lighting). This is motivation only; low priority.

---

## Part 2 — Homogeneous matrices: scale, translate, rotate (slides 14–20)

> **In plain words.** This part shows how to move, resize and turn a point using one kind of grid of numbers, the 4×4 matrix. A fourth number, always 1, lets moving work as a multiplication too. It also fixes the sign rule for rotation in the left-handed system. Every long exam calculation starts with these matrices.
>
> **Words in this part.** *homogeneous form* = a point written with a fourth number, always 1. *matrix* = a grid of numbers that changes a point when multiplied. *S* = the scale matrix, which resizes. *T* = the translation matrix, which moves. *R* = the rotation matrix, which turns. *tx, ty, tz* = how far to move along x, y and z. *sx, sy, sz* = the scale factors for x, y and z. *θ* (say 'theta') = an angle. *cos, sin* = functions that give the numbers in a turn. *left-handed system* = x right, y up, z forward into the screen. *right-handed system* = same, but z points toward you. *clockwise* = the way clock hands turn. *Rx, Ry, Rz* = turns about the x, y and z axes.

### Why 4×4 (slide 15)

A 3×3 matrix can scale and rotate a point, but it cannot move it: moving is an addition, not a multiplication. Adding a fourth coordinate that is always 1 turns the addition into a multiplication. Then one kind of object, the 4×4 matrix, does everything, and several steps can be merged into one matrix.

Slide wording: "we want to use matrix no matter we are doing translation, scaling or rotation. This matrix that can include translation, scaling, rotation or more is called transformation matrix, and it is in a homogenous form that is a 4-by-4 matrix."

```
A point in homogeneous form:   v = [ x ]
                                   [ y ]
                                   [ z ]
                                   [ 1 ]

      Translation               Rotation                 Scaling
T = [ 1 0 0 tx ]         R = [ R00 R01 R02 0 ]     S = [ sx 0  0  0 ]
    [ 0 1 0 ty ]             [ R10 R11 R12 0 ]         [ 0  sy 0  0 ]
    [ 0 0 1 tz ]             [ R20 R21 R22 0 ]         [ 0  0  sz 0 ]
    [ 0 0 0 1  ]             [ 0   0   0   1 ]         [ 0  0  0  1 ]
```

How to multiply a 4×4 matrix by a point: each row of the matrix gives one output number. Multiply the row's four entries with x, y, z, 1 and add.

### ★ Scaling (slide 16)

Scaling multiplies each coordinate by its own factor. Slide example:

```
[ 0.5 0 0   0 ]   [ 1.1 ]   [ 0.5·1.1 ]   [ 0.55 ]
[ 0   2 0   0 ] · [ 7.2 ] = [ 2·7.2   ] = [ 14.4 ]
[ 0   0 0.5 0 ]   [ 1.3 ]   [ 0.5·1.3 ]   [ 0.65 ]
[ 0   0 0   1 ]   [ 1   ]   [ 1       ]   [ 1    ]
```

The other two corners go from (6.05, 0, 0) to (3.025, 0, 0) and from (−0.3, 0, −6.3) to (−0.15, 0, −3.15). The slide text says "halve the size of the triangle (resize it by 0.5)", but the matrix on the slide halves x and z and **doubles y**, as the numbers show. Scaling is always measured from the origin: a point far from the origin also moves when scaled.

### ★ Translation (slide 17)

"We can use a 4-by-4 matrix to move a triangle, instead of using vector addition." Slide example, move by (−2, 0, −2):

```
[ 1 0 0 −2 ]   [ 8    ]   [ 8 + (−2)·1    ]   [ 6    ]
[ 0 1 0  0 ] · [ 10.2 ] = [ 10.2 + 0      ] = [ 10.2 ]
[ 0 0 1 −2 ]   [ 15.1 ]   [ 15.1 + (−2)·1 ]   [ 13.1 ]
[ 0 0 0  1 ]   [ 1    ]   [ 1             ]   [ 1    ]
```

The 1 in the fourth slot of the point is what picks up the last column of T. That is the whole trick.

### ★ Rotation (slide 18)

> **How to read this.** This gives the three turn matrices. Pick the axis you turn about. That axis keeps a plain 1 in its row and column. The other two axes share the block cos θ, −sin θ, sin θ, cos θ. Ry is the odd one: its minus sign is at the bottom-left. Put in θ, using +α for clockwise and −α for counter-clockwise in the left-handed system. Then multiply each row with (x, y, z, 1).

```
Rx(θ) = [ 1  0     0     0 ]   Ry(θ) = [  cosθ 0 sinθ 0 ]   Rz(θ) = [ cosθ −sinθ 0 0 ]
        [ 0  cosθ −sinθ  0 ]           [  0    1 0    0 ]           [ sinθ  cosθ 0 0 ]
        [ 0  sinθ  cosθ  0 ]           [ −sinθ 0 cosθ 0 ]           [ 0     0    1 0 ]
        [ 0  0     0     1 ]           [  0    0 0    1 ]           [ 0     0    0 1 ]
```

Memory hook: the axis you turn about keeps a plain 1 in its own row and column (that coordinate does not change). The other two axes share the block cos, −sin, sin, cos. **Ry is the odd one**: its minus sign sits at the bottom-left instead of the top-right.

Slide example, "rotate by y axis with −60 degrees in left-handed coordinate system". cos(−60°) = 0.5, sin(−60°) = −0.8660.

```
Ry(−60°) = [ 0.5    0 −0.8660 0 ]
           [ 0      1  0      0 ]
           [ 0.8660 0  0.5    0 ]
           [ 0      0  0      1 ]

v0 = (1.1, 7.2, 1.3):
x' = 0.5·1.1 + (−0.8660)·1.3 = 0.55 − 1.1258 = −0.576
y' = 7.2
z' = 0.8660·1.1 + 0.5·1.3    = 0.9526 + 0.65 = 1.603
```

The slide gives (−0.576, 7.2, 1.603), and the other corners become (3.025, 0, 5.239) and (5.306, 0, −3.410). The y value never changes because the turn is about the y-axis.

### ★ Left-handed vs right-handed, and the sign of θ (slides 18–19)

The lecture uses a **left-handed** system like Unity: x right, y up, z forward (into the screen).

```
        y (up)
        |
        |      z (forward, into the screen)
        |    /
        |  /
        |/________ x (right)
```

Slide 19: "typically, a **right-handed coordinate system** is used for illustrating rotation matrices. The same matrices in the previous slide are used but for rotating **anti-clockwise** by x, y and z axis by θ degrees in **right-handed coordinate system**." Lecture 1 slide 78 states the other half: the same matrices rotate **clockwise** by θ in the left-handed system.

Slide 19 asks "What are the differences?" The numbers are identical on both slides, (−0.576, 7.2, 1.603). What differs is the picture: the z-axis is drawn the other way, so the same numbers look like a turn in the opposite direction. The matrix does not change; the meaning of "clockwise" does.

**Rule to use in the exam (left-handed system, the lecture's matrices):**

| The question says | Put into the matrix |
|---|---|
| rotate **clockwise** by α | θ = **+α** |
| rotate **counter-clockwise** (anti-clockwise) by α | θ = **−α** |

In a right-handed system it would be the other way round. "Clockwise" is judged while looking from the positive end of the axis back toward the origin. A hand check: point your **left** thumb along the positive axis; your fingers curl in the direction of positive θ.

### Combining rotations: Unity's order (slide 20)

"Different applications may use different conventions! Unity uses the following order to rotate: Z axis, X axis and Y axis."

```
R = Ry · Rx · Rz          (Rz is applied first, so it is on the right)

    [ cy·cz + sy·sx·sz    −cy·sz + sy·sx·cz    sy·cx ]
  = [ cx·sz                cx·cz               −sx   ]
    [ −sy·cz + cy·sx·sz    sy·sz + cy·sx·cz    cy·cx ]

where cx = cos θx, sx = sin θx, and the same for y and z.
```

You do not need to memorise the expanded form. Remember the order **Z, X, Y** and that it is written **Ry·Rx·Rz**.

---

## Part 3 — TRS, local transform, world transform (slides 21–27)

> **In plain words.** This part joins scale, rotate and move into one matrix, L = T·R·S, and shows how a child object follows its parent. The local transform is the place measured from the parent. The world transform is the place measured from the world origin. The exam asks for the right matrix order and for why local space exists.
>
> **Words in this part.** *TRS* = move, turn, resize, in the matrix product T·R·S. *local transform (L)* = an object's place measured from its parent. *world transform (W)* = an object's place measured from the world origin. *parent, child* = an object that carries another, and the one it carries. *origin* = the point (0, 0, 0). *skeleton* = a tree of joints in a character. *joint* = a bone connection that can turn. *T-pose* = the arms-out rest pose of a character. *Inspector* = the Unity panel that shows Position, Rotation, Scale. *product* = the result of multiplying matrices.

### ★ The TRS matrix (slides 21–22)

> **How to read this.** L = T·R·S has three parts. S resizes about the origin. R turns about the origin. T moves. Read from right to left: scale first, rotate second, translate last. To use it, write S, R and T as 4×4 matrices and multiply the point by S, then R, then T. If the question names another order, use that order instead.

"Recall the Transform component in Unity? What is the order of transformation? It is using a TRS matrix, it is aggregated from translation, rotation and scale matrix."

```
L = T · R · S

    [ r11·sx  r12·sy  r13·sz  tx ]       [           |    ]
  = [ r21·sx  r22·sy  r23·sz  ty ]   =   [   R · S   | T  ]
    [ r31·sx  r32·sy  r33·sz  tz ]       [           |    ]
    [ 0       0       0       1  ]       [ 0   0   0 | 1  ]
```

Read T·R·S from right to left: **scale first, rotate second, translate last**. This order matters because scaling and rotating always happen about the origin. If the object were moved first, the later rotation would swing it around the origin in a big arc.

(Slide 21 also writes the matrix out with every sine and cosine. That expansion has typing slips, such as "x_y" where s_y is meant, and signs that do not match slide 20. Learn the general form on slide 22, shown above.)

Worked example. v = (1, 0, 0), scale by 2 on every axis, rotate about z with θ = +90°, move by (1, 0, 0).

```
S·v          = (2, 0, 0)
Rz(90°)·that = (cos90·2 − sin90·0, sin90·2 + cos90·0, 0) = (0, 2, 0)
T·that       = (0 + 1, 2 + 0, 0 + 0) = (1, 2, 0)          <- T·R·S order

Same three matrices in the opposite order (S·R·T):
T·v = (2, 0, 0);  Rz(90°)·that = (0, 2, 0);  S·that = (0, 4, 0)   <- different answer
```

So the order changes the result. **In the exam, use the order the question states**, not TRS by habit. "Scale, then rotate, then move" is T·R·S. "Rotate, then scale, then move" is T·S·R.

### Local transformation (slide 23)

"Local transformation L defines it relative to its **parent object** (which can be the world). Again, in games and most 3D software, each L is a TRS matrix." The picture shows a cube 3 units above its parent's origin, and the Unity Inspector with Position (0, 3, 0), Rotation (0, 0, 0), Scale (1, 1, 1). The Inspector numbers are the local transform.

### ★ World transformation (slides 24–26)

> **How to read this.** W = L(K−1) · … · L1 · L0. Each L is one local transform in the line of parents. L0 is the object itself, on the far right. The root is on the far left. To use it, find the parents up to the root, write their L matrices with the root on the left, and multiply the vertex by the product. Then v_world = W·v_local.

"World space uses a global frame of reference to determine the **absolute** coordinate." "Local space uses a local frame of reference (within a global frame of reference) to determine the **relative** coordinate." "Ultimately, everything is related to each other in world space. Notice that each object can have its own local space."

```
W = L(K−1) · L(K−2) · … · L1 · L0          v_world = W · v_local

"where the target object with vertex v has a parental lineage that goes K generations."
```

W is the **world transform**. Each L is a **local transform**.

Which matrix goes where? The matrix on the far right touches the vertex first. A vertex must first go through its own object's local transform, then its parent's, then its grandparent's, up to the root. So the object's own L is on the far right and the root's L is on the far left. The skeleton slide writes it exactly this way. (The small sketch on slides 25–26 numbers its arrows L0, L1, L2 starting from the world origin, which reads the other way round. Follow the skeleton slide: **parent on the left, child on the right**.)

Worked example. A parent has L_parent = T(5, 0, 0)·S(2, 2, 2). Its child has L_child = T(0, 3, 0). A vertex of the child is at (1, 0, 0) in the child's local space.

```
W = L_parent · L_child

L_child · v   = (1, 0 + 3, 0)       = (1, 3, 0)      <- position in the parent's space
S(2,2,2)·that = (2, 6, 0)
T(5,0,0)·that = (7, 6, 0)                             <- v_world

W = [ 2 0 0 5 ]
    [ 0 2 0 6 ]        check: W·(1,0,0,1) = (2+5, 0+6, 0, 1) = (7, 6, 0, 1)
    [ 0 0 2 0 ]
    [ 0 0 0 1 ]
```

The child's offset of 3 became 6 in the world because the parent's scale also applies to it. That is what "relative to its parent" means.

### An example: skeleton (slide 27)

"The skeleton is organized hierarchically. The position and rotation of each joint depends on its parent."

```
B_BigLUpperArm = L_BipRoot · L_BipSpine · L_BipSpine1 · L_BipSpine2 · L_BipSpine3
                 · L_BigLClavicle · L_BigLUpperArm
```

"where B is the world transformation for a skeleton joint **during T-pose**", and each L is the local transformation of one joint. The chain runs root, spine, spine1, spine2, spine3, left clavicle, left upper arm. Rotating the spine changes one L in the middle, and every joint after it moves with it. The picture is a yellow stick skeleton with joints named BipRoot, BipSpine, BipNeck, BipHead, BipLThigh and so on.

---

## Part 4 — Inverse transforms (slides 28–32)

> **In plain words.** This part shows how to undo a transform. The inverse of a move negates the offsets. The inverse of a resize uses 1/s. The inverse of a turn flips the sign of θ. For a chain you invert every part and reverse the order. You need this to build the view matrix.
>
> **Words in this part.** *inverse (M⁻¹)* = the matrix that undoes M. *identity matrix (I)* = the matrix that changes nothing. *transpose (Rᵀ)* = a matrix with rows and columns swapped. *determinant (det)* = one number computed from a square matrix. *adjugate (adj)* = a helper matrix used in the general inverse formula. *diag* = a matrix with numbers only on its main diagonal. *chain* = several matrices multiplied together.

### Inverse transform and local space (slide 28)

W takes local to world. Its inverse takes world back to local:

```
v_local = W⁻¹ · v_world
```

"An inverse transformation matrix will undo the effect of the original transformation matrix." "Not to be confused with local transformation." "Notice once we applied the inverse world transform, the entire scene (objects) are mapped into the target object's local space." The picture shows the chain L0, L1, L2 before, and after W⁻¹ the target object sits at the origin with everything else arranged around it. This is exactly what the camera will do in Part 5.

### Inverse matrix in general (slide 29)

"The inverse of a matrix can cancel out the matrix such that an identity matrix is returned."

```
M⁻¹ · M = I          M⁻¹ = (1 / det(M)) · adj(M)
```

The general formula (determinant and adjugate) is slow by hand. For T, R and S you never need it, because their inverses are obvious.

### ★ Simple inverses (slides 30 and 32)

> **How to read this.** For each basic matrix there is an easy inverse. T⁻¹: change the sign of tx, ty, tz. S⁻¹: replace each factor s by 1/s. R⁻¹: change θ to −θ, or swap rows and columns (transpose). Do not use the long determinant formula for these. Apply the rule to each matrix in the chain.

```
T = [ 1 0 0 tx ]   T⁻¹ = [ 1 0 0 −tx ]      move back by the same amount
    [ 0 1 0 ty ]         [ 0 1 0 −ty ]
    [ 0 0 1 tz ]         [ 0 0 1 −tz ]
    [ 0 0 0 1  ]         [ 0 0 0  1  ]

S = diag(sx, sy, sz, 1)        S⁻¹ = diag(1/sx, 1/sy, 1/sz, 1)      shrink by the same factor

Ry(θ) = [  cosθ 0 sinθ 0 ]     Ry⁻¹ = Ry(−θ) = [ cosθ 0 −sinθ 0 ]   turn back by the same angle
        [  0    1 0    0 ]                     [ 0    1  0    0 ]
        [ −sinθ 0 cosθ 0 ]                     [ sinθ 0  cosθ 0 ]
        [  0    0 0    1 ]                     [ 0    0  0    1 ]
```

Slide 32: **R⁻¹ = Rᵀ**. The inverse of a rotation is its transpose (swap rows and columns). Look at Ry above: swapping rows and columns just moves the minus sign to the other sine, which is the same as replacing θ by −θ, since cos(−θ) = cosθ and sin(−θ) = −sinθ. So you have two equal ways to invert a rotation: **flip the sign of θ**, or **transpose**.

### ★ Inverse of a chain (slide 31)

> **How to read this.** (A·B)⁻¹ = B⁻¹·A⁻¹. First invert every matrix on its own. Second, write them in the reverse order. Memory: socks and shoes. You put on socks then shoes, so you take off shoes then socks. Example: M = T·R becomes M⁻¹ = R⁻¹·T⁻¹, so you move back first, then turn back.

```
(A · B)⁻¹ = B⁻¹ · A⁻¹
(A1 · A2 · … · Ak)⁻¹ = Ak⁻¹ · … · A2⁻¹ · A1⁻¹
```

Invert each matrix **and reverse the order**. Memory hook: socks and shoes. You put on socks, then shoes. To undo, you take off shoes first, then socks. The slide's picture is a square that is moved up and then turned into a diamond; to bring it back you first un-turn it, then move it down.

Worked example. M = T(1, 2, 3)·Rz(90°), which means rotate first, then move. Then M⁻¹ = Rz(−90°)·T(−1, −2, −3), which means move back first, then rotate back.

```
Forward:  v = (1, 0, 0)
          Rz(90°)·v  = (0, 1, 0)
          T·that     = (1, 3, 3)

Backward: T(−1,−2,−3)·(1, 3, 3) = (0, 1, 0)
          Rz(−90°)·(0, 1, 0)    = (cos(−90)·0 − sin(−90)·1, sin(−90)·0 + cos(−90)·1, 0) = (1, 0, 0)   back to the start

Wrong order T⁻¹·R⁻¹ gives (2, −3, 0), which is not the start.
```

---

## Part 5 — From model space to view space (slides 33–40)

> **In plain words.** This part follows a vertex from model space to world space to view space. View space measures everything from the camera. You get there with the view matrix, the inverse of the camera's world transform. The exam asks for the view space coordinate and for the difference between the spaces.
>
> **Words in this part.** *model (local, object) space* = coordinates as the artist modelled them. *world space* = one shared coordinate system for the scene. *view space* = coordinates measured from the camera. *camera matrix (C)* = the camera's world transform. *view matrix (C⁻¹)* = the inverse of C; it takes world to view. *viewing frustum* = the pyramid with the tip cut off that the camera sees. *pipeline* = the chain of steps from numbers to picture. *vertex program* = a program that runs on each vertex. *T_c, R_c* = the camera's move and turn matrices. *normal* = the direction a surface faces.

**Why learn this (slide 34).** "You need to understand the rasterization pipeline, its different space to write shaders. You need to have clarity in the different 3D space in order to manipulate the 3D space well." The slide shows a water shader that needs depth "relative to the screen", and Unity's `Transform.TransformPoint` (local to world) and `Transform.InverseTransformPoint` (world to local).

**Where a camera can see (slide 35).** "A human has a field of vision, which, in theory, extends to infinity. A camera has a **viewing frustum**, which does not extend to infinity." The picture shows the human vision cone next to a camera's cut-off pyramid.

**Pipeline (slide 36).** "Given a camera, we can render what it is seeing onto the screen. Recall that our goal is to project all 3D objects onto a 2D plane." Its diagram: Application → Vertex Program → Geometry Program → Clipping and Rasterization → Fragment Program → Framebuffer Operations. The data changes name as it flows: vertices → transformed vertices → emitted primitives → fragments → shaded fragments → pixels.

### ★ The three spaces before projection

| Space | Slide wording | Origin and axes belong to | You get there by |
|---|---|---|---|
| **Model (local, object) space** (slide 37) | "When we use 3D modeling software (e.g. Blender), we only care about the model. All vertices are located in local space of the model, or **model space**" | The model itself | It is how the mesh is stored |
| **World space** (slide 38) | "When we put different objects in Unity, they are in world space. All objects use a global frame of reference to orient and position themselves" | The scene | v_world = W·v_local |
| **View space** (slides 39–40) | "We somehow use the camera's origin to orientate everything else" | The camera | v_view = C⁻¹·v_world |

### ★ The view matrix (slide 40)

> **How to read this.** v_view = C⁻¹·v_world. C is the camera's world transform. For a camera that is rotated, then moved, C = T_c·R_c and C⁻¹ = R_c⁻¹·T_c⁻¹. First subtract the camera position from v_world. Second rotate by the opposite angle. The result is the point measured from the camera.

"Before rendering, we need to reorientate everything from the perspective of the camera, because we only care what the camera is seeing. We project all vertices into the view space with the inverse of camera matrix (a.k.a. **view matrix**)."

```
v_view = C⁻¹ · v_world        where C is the world transform of the camera
```

Why the inverse? C says where the camera is in the world. To see the world from the camera, undo the camera's own placement for everything else. If the camera moved 3 to the right, the world appears 3 to the left. If the camera turned 10° one way, the world appears turned 10° the other way.

A camera has a position and a rotation but no scale, so C = T_c·R_c when it is "rotated, then moved". By the chain rule of Part 4:

```
C = T_c · R_c      →      C⁻¹ = R_c⁻¹ · T_c⁻¹
```

In words: **subtract the camera position first, then rotate back by the opposite angle.**

```
WORLD SPACE (top view)                    VIEW SPACE (top view)

  z                                         z_view = where the camera looks
  |        * P                              |
  |                                         |    * P
  |    \  camera, turned                    |
  |     o                                   |
  +-------------- x                         o------------ x_view
  world origin                              camera at the origin
```

After the view transform the camera is at (0, 0, 0), looks along +z, has +x on its right and +y above it (left-handed, as in Unity).

The slide asks in brackets "(What about normals?)". A normal is a direction, not a position. It must turn with the object but must not be translated. *(Extra, beyond the slides: give a direction the fourth coordinate 0 instead of 1, so the translation column has no effect. If the object has uneven scale, normals need the inverse-transpose of the matrix.)*

---

## Part 6 — Projection: orthographic, perspective, frustum, FOV (slides 41–48)

> **In plain words.** This part explains how the camera's view is projected onto a flat plane. The frustum is set by the near plane, the far plane and the field of view. The FOV gives the edge sizes r and t. The exam asks you to compute r and t, and the perspective matrix P uses them.
>
> **Words in this part.** *projection* = squeezing 3D positions onto a flat plane. *orthographic projection* = projection where far objects keep their size. *perspective projection* = projection where far objects look smaller. *near plane (n)* = the closest depth that is drawn. *far plane (f)* = the farthest depth that is drawn. *l, r, t, b* = left, right, top and bottom edges of the near plane. *FOV* = field of view, the opening angle of the camera. *HFOV, VFOV* = horizontal and vertical field of view. *tan* = a function that links an angle to a ratio of sides. *aspect ratio* = screen width divided by screen height. *W, H* = screen width and height in pixels. *vanishing point* = the spot where parallel lines seem to meet.

### Orthographic vs perspective (slide 41)

"We can use orthographic or perspective projection. Orthographic projection is not something that occur naturally; it is useful for visualization." The picture shows a row of cubes: in orthographic view they all stay the same size, in perspective view the far ones shrink.

| | Orthographic | Perspective |
|---|---|---|
| Far objects | Same size as near ones | Smaller |
| Parallel lines | Stay parallel | Meet at a vanishing point |
| Viewing volume | A box | A frustum |
| Used for | Visualization, plans, 2D and isometric games | Normal 3D games; how eyes and cameras see |

### Orthographic matrix (slide 42)

"Orthographic projection is very simple." The viewing volume is a box from (l, b, n) to (r, t, f).

```
P_ortho = [ 2/(r−l)  0        0        −(r+l)/(r−l) ]
          [ 0        2/(t−b)  0        −(t+b)/(t−b) ]
          [ 0        0        2/(f−n)  −(f+n)/(f−n) ]
          [ 0        0        0         1           ]

"But usually, it is symmetric, so"

P_ortho = [ 1/r  0    0        0 ]
          [ 0    1/t  0        0 ]
          [ 0    0    1/(f−n)  0 ]
          [ 0    0    0        1 ]
```

There is no division by depth here (the bottom row is 0 0 0 1, so w stays 1). That is why size does not change with distance. (The z entry of the slide's short form is a simplification of the full matrix above; the x and y entries are exact.)

### Projection and the viewing frustum (slides 43–44)

"Now in view space, we can begin work to do **rasterization**, the process of projecting 3D objects onto a 2D screen. The goal is to convert the content of the viewing frustum into something more manageable." The picture shows the frustum on the left and a cube with corners (−1, −1, −1) to (1, 1, 1) on the right, joined by an arrow "Project".

★ Frustum parameters (slide 44):

- "The volume where the camera can 'see' things is called the viewing frustum."
- "**n** and **f** is the near and far clipping plane respectively."
- "**l, r, t, b** are the left, right, top and bottom boundary" (measured on the near plane).
- "Usually, l and r, t and b are symmetrical such that **l = −r** and **t = −b**."

```
side view (y up, z forward)

                                         __--|  top
                                 __--""      |
                         __--|""             |
                 __--""      | t             |
  eye  o - - - - - - - - - - + - - - - - - - + - - - -> z
  (camera)       ""--__      | b = −t        |
                         ""--|__             |
                       near plane ""--__     |
                         z = n          ""--|  bottom
                                        far plane, z = f

the near-plane rectangle, seen from the camera

  (l, t, n) +-----------+ (r, t, n)
            |           |
            |     +     |   height t − b = 2t
            |           |
  (l, b, n) +-----------+ (r, b, n)
             width r − l = 2r
```

Only what lies between the near plane and the far plane, and between the four slanted side planes, is drawn.

Memory hook for the six numbers: **"near, far, left, right, top, bottom"**. With symmetry only four are left: n, f, r, t.

### ★ The perspective projection matrix (slides 45–46)

> **How to read this.** Matrix P has four rows. Row 1 scales x by n/r. Row 2 scales y by n/t. Row 3 maps depth so that z = n becomes −1 and z = f becomes +1. Row 4 is (0, 0, 1, 0): it copies z_view into w. Use the symmetric form with l = −r and b = −t. Put in your numbers for n, f, r and t, then multiply by (x_view, y_view, z_view, 1).

Slide 45, "a generalized form for an OpenGL projection matrix for left-handed coordinate system":

```
P = [ 2n/(r−l)  0         (r+l)/(r−l)   0           ]
    [ 0         2n/(t−b)  (t+b)/(t−b)   0           ]
    [ 0         0         (f+n)/(f−n)  −2fn/(f−n)   ]
    [ 0         0         1             0           ]
```

Slide 46, the same matrix "given that the viewing volume is symmetric such that l = −r and b = −t". Then r + l = 0, t + b = 0, r − l = 2r and t − b = 2t:

```
P = [ n/r  0    0             0          ]
    [ 0    n/t  0             0          ]      <- memorise this one
    [ 0    0    (f+n)/(f−n)  −2fn/(f−n)  ]
    [ 0    0    1             0          ]
```

What each row does (extra, beyond the slides, to make it stick):

- Row 4 is (0, 0, 1, 0). It copies z_view into w. The later division by w is then a division by depth, which is what makes far things small.
- Row 1 gives x_clip = (n/r)·x_view. After dividing by w = z_view, x_NDC = (n/r)·x_view/z_view. By similar triangles x_view·n/z_view is where the point lands on the near plane; dividing by r makes the right edge equal to 1.
- Row 2 does the same for y with t.
- Row 3 is built so that depth n becomes −1 and depth f becomes +1. Check: at z = n, z_clip = n(f+n)/(f−n) − 2fn/(f−n) = −n, and w = n, so z_NDC = −1. At z = f, z_clip = f and w = f, so z_NDC = +1.

### ★ Getting r and t from the field of view (slides 47–48)

> **How to read this.** First halve the angle: HFOV/2. Second compute r = n·tan(HFOV/2), with the calculator in degree mode. Third compute t = r/(W/H), where W/H is the aspect ratio. If you get a vertical FOV, compute t = n·tan(VFOV/2) first, then r = t·(W/H).

"Field of view (FOV) determines how much we can see. There are two types, horizontal and vertical field of views." The picture compares FOV 60, 90 and 120 in a game: a larger FOV shows more of the scene and everything looks smaller. A second drawing marks a **VFOV** (vertical field of view): the angle between the top and bottom edges of the image plane.

"The near n and far f clipping plane is set based on development needs. The boundary r and t depends on the field of view. Here, we show using a **horizontal** field of view to compute them."

```
top view (x right, z forward)

      \------------------+------------------/   far plane, z = f
       \                 |                 /
        \                |                /
         \---------------+---------------/      near plane, z = n
          \              |      r       /
           \             | n           /
            \        θ/2 | θ/2        /
             \           |           /
                        eye

tan(θ/2) = r / n       →     r = n · tan(θ/2)        θ = horizontal FOV
AspectRatio = W / H    →     t = r / AspectRatio     W, H = width and height of the screen
```

**"What if we use vertical field of view?"** (the slide's question). Then the angle opens between top and bottom, so it gives t directly, and r follows from the aspect ratio:

```
t = n · tan(VFOV/2)          r = t · AspectRatio
```

Worked examples (checked with Python):

```
HFOV = 90°, n = 0.5, screen 1600 × 900:
  r = 0.5 · tan(45°) = 0.5 · 1 = 0.5
  AspectRatio = 1600 / 900 = 1.7778
  t = 0.5 / 1.7778 = 0.28125

HFOV = 60°, n = 1, screen 1920 × 1080:
  r = 1 · tan(30°) = 0.5774        t = 0.5774 / 1.7778 = 0.3248

VFOV = 60°, n = 1, screen 1920 × 1080:
  t = 1 · tan(30°) = 0.5774        r = 0.5774 · 1.7778 = 1.0264
```

Halve the angle before taking the tangent, and keep the calculator in degree mode.

---

## Part 7 — Clip space, NDC, screen space, pipeline overview (slides 49–52)

> **In plain words.** This part finishes the maths of the pipeline. The projection matrix gives clip space. Dividing by w gives NDC, a cube from −1 to 1. The viewport formula turns NDC into pixels. A vertex is seeable only if all three NDC numbers are between −1 and 1.
>
> **Words in this part.** *clip space* = the four-number result of the projection matrix. *v_clip* = the vertex in clip space. *w, w_clip* = the fourth number; it equals z_view. *perspective division* = dividing x, y and z by w. *NDC* = normalized device coordinates, a cube from −1 to 1 on each axis. *viewport transform* = the formula that turns NDC into pixels. *screen space* = coordinates in pixels. *clipping* = cutting away what lies outside the view. *P* = the perspective projection matrix.

### ★ Clip space (slide 49)

> **How to read this.** v_clip = P·v_view. Read the four rows one by one. x_clip = (n/r)·x_view. y_clip = (n/t)·y_view. z_clip = ((f+n)/(f−n))·z_view − 2fn/(f−n). w_clip = z_view. A vertex is inside the frustum if −w_clip ≤ x_clip, y_clip, z_clip ≤ w_clip. This is the NDC test written before the division.

"After the projection matrix, we will get the clip coordinate. It's called a clip space because it is where we clip away unnecessary vertices."

```
v_clip = P · v_view

[ x_clip ]   [ n/r  0    0             0          ]   [ x_view ]
[ y_clip ] = [ 0    n/t  0             0          ] · [ y_view ]
[ z_clip ]   [ 0    0    (f+n)/(f−n)  −2fn/(f−n)  ]   [ z_view ]
[ w_clip ]   [ 0    0    1             0          ]   [ 1      ]

Row by row:
x_clip = (n/r) · x_view
y_clip = (n/t) · y_view
z_clip = ((f+n)/(f−n)) · z_view − 2fn/(f−n)
w_clip = z_view
```

A primitive is inside the frustum if

```
−w_clip ≤ x_clip, y_clip, z_clip ≤ w_clip
```

**"Why? What is the implication?"** (the slide's question).

- Why: the next step divides by w. The visible range after dividing is −1 to 1. The statement −1 ≤ x/w ≤ 1 is the same as −w ≤ x ≤ w when w is positive. So this is the NDC test written **before** the division.
- Why test before dividing: w_clip equals z_view. For a point at the camera or behind it, w is zero or negative, and dividing would blow up or flip signs. Testing with −w ≤ … ≤ w needs no division. It also lets the GPU cut a triangle that is half inside and half outside (clipping) while the maths is still linear.
- Implication: anything outside is clipped away and never rasterized, which saves work. Only what is inside the frustum reaches the screen.

### ★ Normalized device coordinates (slide 50)

> **How to read this.** Divide x_clip, y_clip and z_clip by w_clip. This is the perspective division. The three results are x_NDC, y_NDC, z_NDC. The vertex is seeable only if each lies between −1 and 1. If one is outside, name it and say what it means: x is left or right, y is above or below, z is before near or beyond far.

"After clip coordinate, we can convert them into NDC with the following equation. The division by w-component is called **perspective division**."

```
[ x_NDC ]
[ y_NDC ] = v_clip / w_clip = ( x_clip / w_clip,  y_clip / w_clip,  z_clip / w_clip )
[ z_NDC ]
```

"A vertex will only be visible if **−1 ≤ x_NDC, y_NDC, z_NDC ≤ 1**. Why? What is the implication?"

- Why: the projection squeezed the whole frustum into a cube from (−1, −1, −1) to (1, 1, 1). x = −1 is the left edge of the screen and x = +1 the right edge. y = −1 is the bottom and y = +1 the top. z = −1 is the near plane and z = +1 the far plane.
- Implication: every camera, whatever its FOV, near and far, ends up with the same cube. "Normalized" means the numbers no longer depend on the camera settings or the screen size. One simple test works for everything, and the last step to pixels is a plain stretch.

### ★ Screen space and the viewport transform (slide 51)

> **How to read this.** Take x_NDC and y_NDC. Add 1, so the range −1…1 becomes 0…2. Halve it, so the range is 0…1. Multiply x by W and y by H. The result p = ((x_NDC + 1)/2·W, (y_NDC + 1)/2·H) is the pixel. With this formula pixel (0, 0) is the bottom-left corner.

"With NDC, it is easy to get the coordinate in screen space. The following is called **viewport transform**."

```
p = ( (x_NDC + 1)/2 · W ,  (y_NDC + 1)/2 · H )
```

Adding 1 shifts the range −1…1 to 0…2. Halving gives 0…1. Multiplying by the width or height gives pixels. Example on a 1600 × 900 screen: NDC (0, 0) → (800, 450), the centre. NDC (−1, −1) → (0, 0). NDC (1, 1) → (1600, 900). NDC (0.5, −0.5) → (1200, 225). With this formula pixel (0, 0) is the bottom-left corner.

### ★ Pipeline overview (slide 52): draw this

```
+---------------+  world       +-------------+  inverse camera   +------------+
| Local (model) | -----------> | World space | ----------------> | View space |
|     space     |  transform   |             |  transform        |            |
+---------------+  (W)         +-------------+  (view transform, +------------+
                                                 C⁻¹)                   |
                                                                        | projection (P)
                                                                        | + perspective division (÷ w)
                                                                        v
                               +--------------+   viewport       +------------+
                               | Screen space | <--------------- | NDC space  |
                               |   (pixels)   |   transform      |            |
                               +--------------+                  +------------+
```

Memory hook for the order of spaces: **"My World View Can Not Stop"** = Model, World, View, Clip, NDC, Screen. The matrices between them: W, C⁻¹, P, then ÷w, then the viewport formula.

---

## The pipeline calculation, step by step

> **In plain words.** This is the fixed recipe for the 17 to 20 mark question. You go from the vertex to world, view, clip, NDC and pixel, then say if the vertex is seeable. Write one labelled block per step, so you keep marks for method even if one number is wrong. The worked example with numbers is Math Tutorial question 5.
>
> **Words in this part.** *seeable* = inside the camera's view, so it can be drawn. *column vector* = a point written as a column of numbers. *signed angle* = an angle with a plus or minus sign. *clockwise = +θ* = the sign rule in the left-handed system. *counter-clockwise = −θ* = the opposite sign rule. *v_world, v_view, v_clip, v_NDC* = the vertex in each space. *x_NDC, y_NDC, z_NDC* = the three NDC numbers. *C⁻¹* = the view matrix. *n/r, n/t* = the scale factors in the projection matrix. *HFOV* = horizontal field of view.

This is the fixed recipe for the 17 to 20 mark question. Write one labelled block per step so that marks for method survive an arithmetic slip.

### The recipe

> **How to read this.** Follow Steps 0 to 7 in order. Step 0: write the givens and fix the signs. Step 1: world, with the first operation on the right. Step 2: view, using C⁻¹. Step 3: r and t. Step 4: clip. Step 5: divide by w. Step 6: pixel. Step 7: check the three NDC numbers against −1 and 1 and give the fix. Write one labelled block per step.

**Step 0. Write down the givens and fix the signs.**

List v, the object's operations in order, the camera's operations in order, FOV, n, f, W, H. Then state: "Left-handed system, column vectors, v' = M·v."

Turn every rotation into a signed angle. In the left-handed system with the lecture's Rx, Ry, Rz:

```
clockwise by α            →  θ = +α
counter-clockwise by α    →  θ = −α
```

**Step 1. World space.**

Build one 4×4 matrix per operation (S, R, T from Part 2). Order them so that **the first operation is on the far right**, next to v:

```
"scale, then rotate, then move"   →  v_world = T · R · S · v
"rotate, then scale, then move"   →  v_world = T · S · R · v
```

Apply them one at a time, right to left, writing the vector after each one.

**Step 2. View space.**

Build the camera's world transform C the same way. For "rotated, then moved": C = T_c·R_c. Invert it by inverting each part and reversing the order:

```
C⁻¹ = R_c⁻¹ · T_c⁻¹
R_c⁻¹ = the same rotation matrix with the sign of θ flipped (or the transpose)
T_c⁻¹ = the translation with every offset negated

v_view = R_c⁻¹ · ( T_c⁻¹ · v_world )
```

So: subtract the camera position from v_world, then rotate by the opposite angle. (If a question says "moved, then rotated", then C = R_c·T_c and C⁻¹ = T_c⁻¹·R_c⁻¹.)

**Step 3. Projection parameters.**

```
r = n · tan(HFOV / 2)
t = r / (W / H)
(if a vertical FOV is given instead:  t = n · tan(VFOV / 2),  r = t · (W / H))
```

**Step 4. Clip space.**

Write the symmetric matrix P with numbers in it, then

```
x_clip = (n/r) · x_view
y_clip = (n/t) · y_view
z_clip = ((f+n)/(f−n)) · z_view − 2fn/(f−n)
w_clip = z_view
```

**Step 5. NDC.** Divide x_clip, y_clip, z_clip by w_clip.

**Step 6. Pixel.** p = ((x_NDC + 1)/2·W, (y_NDC + 1)/2·H).

**Step 7. Is it seeable?** It is seeable only if all three of x_NDC, y_NDC, z_NDC lie between −1 and 1. Name the coordinate that fails and say what that means:

| What fails | Meaning | How to make it seeable without moving the vertex or the camera position |
|---|---|---|
| x_NDC > 1 or < −1 | Off the right or left edge | Increase the FOV. Or rotate the camera about its y-axis toward the vertex |
| y_NDC > 1 or < −1 | Above the top or below the bottom edge | Increase the FOV (t grows together with r). Or rotate the camera about its x-axis toward the vertex |
| z_NDC > 1 with z_view > f | Beyond the far plane | Increase f |
| z_NDC < −1 | Closer than the near plane | Decrease n |
| w_clip ≤ 0 (z_view ≤ 0) | Behind the camera | Rotate the camera to face the vertex. No FOV can fix this |

"Without moving its position" rules out translating the vertex or the camera. Rotating the camera, changing the FOV and changing the near and far planes are all allowed, because none of them changes a position. Changing n or f does not change x_NDC or y_NDC (r and t scale with n, so n/r and n/t stay the same); it only fixes a z problem.

**Quick self-checks while you work**

- w_clip must equal z_view.
- If HFOV = 90°, then tan(45°) = 1, r = n and n/r = 1, so x_clip = x_view.
- If n ≤ z_view ≤ f, z_NDC must come out between −1 and 1. A z_view below 0 always gives z_NDC above 1.
- A rotation about an axis never changes that axis's coordinate.
- Keep at least 4 decimals in the middle and round only at the end.

### Worked example: Math Tutorial Q5, solved completely

> **How to read this.** Read it as a template. Each step shows the matrices, then the vector after each multiplication. Copy that layout in the exam. The answer is not seeable, because y_NDC = 2.9185 is above 1. The fix is a wider FOV or a camera tilted up.

**Question (in short).** Using 4×4 homogeneous matrices, transform v = (1, 2, 7) in this order: (1) rotate clockwise around the y-axis by 45°; (2) scale by (0.5, 1, 0.5); (3) move by (5, 8, 3). The camera has horizontal FOV 90°, near plane 0.5, far plane 50. It is rotated anti-clockwise around the z-axis by 10° and then moved by (1, 1, −1). Left-handed system like Unity. Screen 1600 × 900. Calculate the world space, view space, clip space, NDC and pixel coordinate of v.

**Step 0. Signs.** Left-handed, column vectors.

```
object: clockwise 45° about y        →  θ = +45°   (cos 45° = sin 45° = 0.7071)
camera: anti-clockwise 10° about z   →  θ = −10°   (cos 10° = 0.9848, sin 10° = 0.1736)
```

All numbers below were computed at full precision (checked with numpy) and are shown rounded to 4 decimals. If you round the sines and cosines first, your last digit can differ by 1 or 2; that is fine.

**Step 1. World space.** Order: rotate, scale, move. So v_world = T·S·R·v.

```
R = Ry(45°) = [  0.7071  0  0.7071  0 ]     S = [ 0.5 0 0   0 ]     T = [ 1 0 0 5 ]
              [  0       1  0       0 ]         [ 0   1 0   0 ]         [ 0 1 0 8 ]
              [ −0.7071  0  0.7071  0 ]         [ 0   0 0.5 0 ]         [ 0 0 1 3 ]
              [  0       0  0       1 ]         [ 0   0 0   1 ]         [ 0 0 0 1 ]

R·v:  x = 0.7071·1 + 0.7071·7 = 5.6569
      y = 2
      z = −0.7071·1 + 0.7071·7 = 4.2426                →  (5.6569, 2, 4.2426, 1)

S·(R·v):  (0.5·5.6569, 1·2, 0.5·4.2426)                →  (2.8284, 2, 2.1213, 1)

T·(S·R·v):  (2.8284 + 5, 2 + 8, 2.1213 + 3)            →  (7.8284, 10, 5.1213, 1)
```

As one matrix (optional check):

```
M = T·S·R = [  0.3536  0  0.3536  5 ]      M·v = ( 0.3536·1 + 0.3536·7 + 5,  2 + 8,  −0.3536·1 + 0.3536·7 + 3 )
            [  0       1  0       8 ]          = ( 7.8284, 10, 5.1213 )
            [ −0.3536  0  0.3536  3 ]
            [  0       0  0       1 ]
```

**v_world = (7.8284, 10, 5.1213)**

**Step 2. View space.** The camera is rotated, then moved: C = T_c·R_c with R_c = Rz(−10°) and T_c = T(1, 1, −1).

```
C = T_c · Rz(−10°) = [  0.9848  0.1736  0   1 ]
                     [ −0.1736  0.9848  0   1 ]
                     [  0       0       1  −1 ]
                     [  0       0       0   1 ]

C⁻¹ = R_c⁻¹ · T_c⁻¹ = Rz(+10°) · T(−1, −1, +1)

Rz(10°) = [ 0.9848  −0.1736  0  0 ]      T_c⁻¹ = [ 1 0 0 −1 ]
          [ 0.1736   0.9848  0  0 ]              [ 0 1 0 −1 ]
          [ 0        0       1  0 ]              [ 0 0 1  1 ]
          [ 0        0       0  1 ]              [ 0 0 0  1 ]

T_c⁻¹·v_world = (7.8284 − 1, 10 − 1, 5.1213 + 1) = (6.8284, 9, 6.1213, 1)

Rz(10°)·that:
x = 0.9848·6.8284 − 0.1736·9 = 6.7247 − 1.5628 = 5.1619
y = 0.1736·6.8284 + 0.9848·9 = 1.1857 + 8.8633 = 10.0490
z = 6.1213
```

As one matrix (optional check):

```
C⁻¹ = [ 0.9848  −0.1736  0  −0.8112 ]     last column = Rz(10°)·(−1, −1, 1):
      [ 0.1736   0.9848  0  −1.1585 ]       x = −0.9848 + 0.1736 = −0.8112
      [ 0        0       1   1      ]       y = −0.1736 − 0.9848 = −1.1585
      [ 0        0       0   1      ]       z = 1
```

**v_view = (5.1619, 10.0490, 6.1213)**

**Step 3. Projection parameters.**

```
r = n · tan(HFOV/2) = 0.5 · tan(45°) = 0.5
AspectRatio = 1600 / 900 = 1.7778
t = r / AspectRatio = 0.5 / 1.7778 = 0.28125

n/r = 0.5 / 0.5 = 1
n/t = 0.5 / 0.28125 = 1.7778
(f+n)/(f−n) = 50.5 / 49.5 = 1.0202
−2fn/(f−n)  = −(2·50·0.5) / 49.5 = −50 / 49.5 = −1.0101
```

**Step 4. Clip space.**

```
P = [ 1  0       0        0      ]
    [ 0  1.7778  0        0      ]
    [ 0  0       1.0202  −1.0101 ]
    [ 0  0       1        0      ]

x_clip = 1 · 5.1619                        = 5.1619
y_clip = 1.7778 · 10.0490                  = 17.8649
z_clip = 1.0202 · 6.1213 − 1.0101 = 6.2450 − 1.0101 = 5.2349
w_clip = z_view                            = 6.1213
```

**v_clip = (5.1619, 17.8649, 5.2349, 6.1213)**

**Step 5. NDC.** Divide by w_clip = 6.1213.

```
x_NDC = 5.1619 / 6.1213  = 0.8433
y_NDC = 17.8649 / 6.1213 = 2.9185
z_NDC = 5.2349 / 6.1213  = 0.8552
```

**v_NDC = (0.8433, 2.9185, 0.8552)**

**Step 6. Pixel.**

```
x_pixel = (0.8433 + 1)/2 · 1600 = 0.92163 · 1600 = 1474.61
y_pixel = (2.9185 + 1)/2 · 900  = 1.95924 · 900  = 1763.31
```

**pixel = (1474.6, 1763.3)**

**Step 7. Seeable? (the tutorial stops at the pixel, but the exam always asks this.)** x_NDC = 0.8433 and z_NDC = 0.8552 are inside −1…1, but **y_NDC = 2.9185 > 1**. The vertex is above the top edge of the screen: its pixel y of 1763 is larger than the screen height of 900. It is **not seeable**. In clip-space terms, y_clip = 17.86 is larger than w_clip = 6.12.

How to make it seeable without moving it (either one is a full answer):

```
(a) Increase the FOV.
    y_NDC is proportional to n/t = AspectRatio / tan(HFOV/2). Now tan(HFOV/2) = 1 gives 2.9185,
    so we need tan(HFOV/2) ≥ 2.9185, that is HFOV ≥ 2·atan(2.9185) = 142.2°.
    Check with HFOV = 150°: r = 0.5·tan(75°) = 1.8660, t = 1.0496, n/r = 0.2679, n/t = 0.4764
      clip = (1.3831, 4.7869, 5.2349, 6.1213)
      NDC  = (0.2259, 0.7820, 0.8552)   all inside −1…1  →  seeable, pixel (980.8, 801.9)

(b) Rotate the camera upward (about its own x-axis), keeping its position.
    The vertex is atan(y_view / z_view) = atan(10.0490 / 6.1213) = 58.65° above the camera's forward axis.
    The camera sees only atan(t/n) = atan(0.5625) = 29.36° above forward.
    So tilt up by at least 58.65° − 29.36° = 29.3°. Tilting up is anti-clockwise about x, θ = −angle.
    Check with a 45° tilt: C = T_c·Rz(−10°)·Rx(−45°), so C⁻¹ = Rx(45°)·Rz(10°)·T_c⁻¹
      v_view = (5.1619, 2.7773, 11.4342)
      NDC    = (0.4514, 0.4318, 0.9319)   all inside −1…1  →  seeable, pixel (1161.2, 644.3)
```

Changing only the near or far plane would not help here, because the failing coordinate is y, not z.

A side note on this question: the scale (0.5, 1, 0.5) is the same on x and z, so here T·S·R and T·R·S happen to give the same world position. That is a coincidence of these numbers. Always multiply in the order the question states.

**The three past-paper versions of this calculation are solved in the separate file "2 - Past Papers Worked Solutions.md".** Use Q5 above to learn the method, then test yourself on those.

---

## Part 8 — Triangles, fragments, z-buffer, z-fighting (slides 53–60)

> **In plain words.** This part shows how triangles become pixels. The edge function finds the fragments inside a triangle. The z-buffer keeps the nearest fragment per pixel, so object order does not matter. Z-fighting is the flicker that appears when two surfaces have almost the same depth.
>
> **Words in this part.** *triangle* = three corner points joined by edges. *winding order* = whether a triangle's corners are listed clockwise or counter-clockwise. *index list* = numbers that name which vertices form each triangle. *face-vertex mesh* = a mesh stored as a vertex list plus a face list. *fragment* = a pixel-sized piece of a triangle, not yet final. *edge function* = a sign test for which side of an edge a point is on. *2D cross product* = Ax·By − Ay·Bx for two flat vectors. *occlusion* = one object hiding another. *z-buffer (depth buffer)* = per-pixel memory of the nearest depth so far. *depth test* = comparing a new depth with the stored one. *object-agnostic* = not caring which object a fragment came from. *z-fighting* = two surfaces flickering through each other. *back-face culling* = not drawing the back side of a triangle.

### ★ Triangles and winding order (slide 53)

"To form a triangle, we need three vertices. With meshes, we often provide a list of indices to indicate triangles. Note that the vertex order matters, **Unity uses clockwise winding order while Unreal uses counter-clockwise winding order**."

The picture is a "face-vertex mesh": a **vertex list** (v0 = (0,0,0), v1 = (1,0,0), v2 = (1,1,0), … v9 = (.5,.5,1)) and a **face list** in which each face is three vertex indices (f0 = v0 v4 v5, f1 = v0 v5 v1, …). Vertices are stored once and reused by several triangles. The caption says "This is an example of a clockwise winding order".

Why the order matters *(extra, beyond the slides)*: the winding tells the renderer which side of the triangle is the front. The back side is normally not drawn (back-face culling), and the face normal points out of the front. List a triangle the wrong way round and it disappears or is lit from the wrong side.

```
A quad seen from the front, split into two clockwise triangles (Unity):

   1 -------- 2
   |        / |          triangle A: 0, 1, 2   (up, right, back down: clockwise)
   |     /    |          triangle B: 0, 2, 3   (up-right, down, left: clockwise)
   |  /       |
   0 -------- 3          index list: 0, 1, 2, 0, 2, 3
```

For Unreal's counter-clockwise order the same triangles are written 0, 2, 1 and 0, 3, 2.

### ★ Fragments and the edge function (slide 54)

> **How to read this.** E01(P) = (P.x − V0.x)·(V1.y − V0.y) − (P.y − V0.y)·(V1.x − V0.x). P is the pixel centre. V0 and V1 are two corners of the triangle. First subtract V0 from P and from V1. Then multiply crosswise and subtract. The sign tells the side of the edge. Do this for the three edges. If all three are positive, make a fragment.

"With triangles, we can find **fragments (potential pixels)** with the **edge function**. If all three edge functions return a positive value, we know that the point is inside the triangle."

```
2D cross product:   A × B = Ax·By − Ay·Bx

E01(P) = (P.x − V0.x)·(V1.y − V0.y) − (P.y − V0.y)·(V1.x − V0.x)
```

E01 is the 2D cross product of (P − V0) with the edge (V1 − V0). Its sign says on which side of the edge V0→V1 the point P lies. Do it for the three edges V0→V1, V1→V2, V2→V0. The slide's left picture shows a pixel grid with a dot at each pixel centre; the pixels whose centre passes all three tests are filled green. The right picture shows the three edges, each with a + side and a − side; only the middle is + for all three.

Worked example. V0 = (0, 0), V1 = (0, 4), V2 = (4, 0), which is clockwise with y up.

```
P = (1, 1):
E01 = (1−0)·(4−0) − (1−0)·(0−0) = 4
E12 = (1−0)·(0−4) − (1−4)·(4−0) = −4 + 12 = 8
E20 = (1−4)·(0−0) − (1−0)·(0−4) = 0 + 4 = 4          all positive  →  inside, make a fragment

P = (3, 3):
E01 = 3·4 − 3·0 = 12
E12 = (3−0)·(0−4) − (3−4)·(4−0) = −12 + 4 = −8        one negative  →  outside, no fragment
```

A fragment is only a candidate. It still has to win the depth test below before it becomes a pixel.

### The sorting problem (slide 55)

"The object can be rasterized in any order. We can sort by object distance, but this will only work for simpler case. How can we make sure their occlusion are properly handled?"

The picture has two cases. Left: a yellow bar lying over a blue bar. Drawing far-to-near works. Right: three bars (blue, red, yellow) that overlap in a cycle, each one in front of the next. There is **no** order of whole objects that draws this correctly.

```
simple: sort works            cyclic overlap: no object order is right

   +------+                        A is over B
   | far  |--+                     B is over C
   +------+  | near                C is over A
      +------+
```

### ★ The z-buffer algorithm (slide 56)

- "Z-buffer algorithm is **object-agnostic**, because it operates with **fragments**."
- "The object order does not matter."
- "Recall that we calculate the z_NDC, it is the z-value that helps us determine what will actually be seen."
- "The z-buffer algorithm uses a z-buffer to determine whether a fragment will be ultimately used in the raster image."

The z-buffer (depth buffer) is an image the same size as the screen that stores one depth per pixel.

```
set every depth[x, y] to "farthest" and every colour[x, y] to the background
for each triangle, in any order:
    for each fragment (x, y) of the triangle, with depth z:
        if z is closer than depth[x, y]:
            depth[x, y]  = z
            colour[x, y] = the fragment's colour
        else:
            throw the fragment away
```

Worked example for one pixel. Fragments arrive as blue (z = 0.6), red (z = 0.2), green (z = 0.4), with smaller meaning closer.

```
start:  depth = 1.0 (far)   colour = background
blue :  0.6 < 1.0  → keep   depth = 0.6, colour = blue
red  :  0.2 < 0.6  → keep   depth = 0.2, colour = red
green:  0.4 < 0.2? no → discard
result: red. Any other arrival order also ends with red.
```

The slide's picture runs the same idea on a small grid with three shapes S1, S2, S3. In that picture a larger stored number means closer (0 is empty, then 10, 5 and 15 are written and 15 wins). With this lecture's z_NDC, −1 is nearest and +1 is farthest. The rule is the same either way: keep the closest. The right-hand picture shows a scene of spheres next to its depth buffer drawn as a grey image.

### ★ Z-fighting (slides 57–60)

**What it is (slide 57).** "When two primitives (e.g. triangles) have similar distance (i.e. z-value) from the camera, the depth test may be unable to determine which one goes first." The picture shows a blue and a red plane with a noisy, striped mix where they overlap.

**Mitigation on the slide.** "One way to mitigate is to **decrease the distance between near n and far f clipping plane**."

**Accuracy of the z-buffer (slide 58).** "The choice of near plane matters. We can see here that when it is close to the near plane, we have more accuracy. It is also the case that object close to the camera origin will always be more accurate." The graph plots z_NDC against distance for near = 1, 5, 10 and 50. With near = 1 the curve jumps almost to the top at once and then lies flat. With near = 50 it rises gently. The caption: "As the near plane becomes closer to the origin, points nearer the far plane use a smaller range of the NDC depth space. This has the effect of making the z-buffer less accurate at greater distances."

**The experiment (slides 59–60).** Two planes are placed very close to each other in Unity. "You will see that the planes will have z-fighting when it is far away. **Why only when it is far away?**"

Answer. From the projection matrix,

```
z_NDC = z_clip / w_clip = (f+n)/(f−n) − 2fn / ((f−n) · z_view)
```

z_NDC depends on **1/z**, not on z. Close to the camera a small change in z changes z_NDC a lot. Far away the curve is almost flat, so two different depths get almost the same z_NDC. The depth buffer stores z_NDC with a limited number of bits, so far away the two surfaces round to the same stored value. Which one wins then flips from pixel to pixel and from frame to frame. That flicker is z-fighting.

Numbers (extra, beyond the slides, checked with Python) for n = 0.5, f = 50:

```
z_view :  0.5     0.99    1       2       5       10      25      50
z_NDC  : −1.000   0.000   0.010   0.515   0.818   0.919   0.980   1.000
```

Half of the whole −1…1 range is used up in the first 0.49 units behind the near plane. The last 1% of the range (0.980 to 1.000) has to cover everything from z = 25 to z = 50. Two planes 0.01 apart differ by 0.0100 in z_NDC at z = 1 but only by 0.0000063 at z = 40. A 16-bit depth buffer has steps of 2/65536 = 0.0000305, so at z = 40 both planes fall into the same step.

**How to reduce z-fighting**

- Decrease the distance between n and f (slide 57). Most of all, **push the near plane out** as far as the game allows (slide 58).
- *(Extra, beyond the slides)* move the two surfaces further apart or delete the hidden one; use a depth buffer with more bits; add a small depth offset to decals.

---

## Part 9 — Conventions and graphics libraries (slides 61–64)

> **In plain words.** This part shows that other engines and libraries use other conventions. OpenGL is right-handed and looks along −z. DirectX is left-handed with its own matrix. For the exam calculation always use the left-handed matrix with +1 in the bottom row.
>
> **Words in this part.** *OpenGL, DirectX, Vulkan* = graphics libraries that engines call to draw. *graphics library (API)* = a set of drawing commands for the GPU. *right-handed system* = a coordinate system where z points toward you. *left-handed system* = a coordinate system where z points away from you. *Y-up, Z-up* = which axis points up in an engine. *Zn, Zf* = DirectX names for near and far plane. *Sw, Sh* = width and height of the near-plane window. *GPU* = the graphics chip.

**OpenGL (slide 61).** "OpenGL uses a **right-handed** coordinate system where: X-right, Y-up, Z-backward." The camera looks along −z, so the near-plane corners are labelled (l, t, −n) and so on, and two signs change in the matrix:

```
P_OpenGL = [ 2n/(r−l)  0         (r+l)/(r−l)    0          ]
           [ 0         2n/(t−b)  (t+b)/(t−b)    0          ]
           [ 0         0        −(f+n)/(f−n)   −2fn/(f−n)  ]
           [ 0         0        −1              0          ]
```

Compare with slide 45: the third-column entries of rows 3 and 4 are negated, because depth is now −z.

**DirectX (slide 62).** "DirectX uses a left-handed coordinate system which is: X-right, Y-forward, Z-down. Its projection matrix, subsequently is different." (Axes quoted exactly as the slide writes them.) The slide shows

```
M_proj = [ 2·Zn/Sw  0        0               0 ]
         [ 0        2·Zn/Sh  0               0 ]
         [ 0        0        Zf/(Zf−Zn)      1 ]
         [ 0        0       −Zf·Zn/(Zf−Zn)   0 ]
```

*(Extra, beyond the slides: Sw and Sh are the width and height of the near-plane window, so Sw = 2r and Sh = 2t. This matrix is laid out for row vectors, which is why the 1 sits in the last column, and it maps depth to 0…1 instead of −1…1.)* For the exam calculation always use the slide 46 matrix.

**Left-handed vs right-handed (slide 63).** "In Unity, we are accustomed to the idea that a coordinate system is X-right, Y-up and Z-forward. This is just one convention, there are others." The chart on the slide:

| | Y-up | Z-up |
|---|---|---|
| **Right-handed** | Godot, Maya, Houdini, Substance Painter, Marmoset Toolbag, Modo | CryEngine, Source, Blender, 3ds Max, AutoCAD, SketchUp |
| **Left-handed** | **Unity**, LightWave, Cinema 4D, ZBrush | **Unreal Engine** |

Hand check from the slide's drawing: thumb = x, index finger = y, middle finger = z. With the left hand (thumb right, index up) the middle finger points away from you: z forward. With the right hand it points toward you: z backward.

**Graphics library (slide 64).** "Applications such as Unity and Unreal uses a graphics library (or graphical APIs) for APIs to render. Examples: **OpenGL, DirectX and Vulkan**."

```
Application (e.g. Unity) --drawing commands--> Graphics library (e.g. OpenGL) --> screen
```

---

## Part 10 — Anti-aliasing (slides 65–71)

> **In plain words.** This part is about jagged edges. A pixel with one sample is all or nothing, so edges look like stairs. Anti-aliasing smooths them by sampling more. SSAA draws bigger, MSAA uses several samples per pixel, FXAA blurs edges afterwards.
>
> **Words in this part.** *aliasing* = jagged, staircase edges. *anti-aliasing* = removing jagged edges by smoothing. *sample* = one place inside a pixel where colour is measured. *SSAA* = super-sampling: draw a larger image, then shrink it. *MSAA* = multisample: several sample points per pixel, averaged. *FXAA* = fast approximate: find edges in the final picture and blend them. *N* = the number of samples in a pixel. *C_i* = the colour of sample number i. *Σ* (say 'sigma') = add up all the terms. *post-process* = a step applied to the finished image. *Quincunx* = a pattern for placing sample points.

### What the problem is (slides 65–66)

"Rasterization produces pixels, which can look jagged. The purpose of anti-aliasing is to fix the artefacts by smoothing them. Essentially, they work by sampling nearby information (e.g. color) to compute a blended result."

"Real-world scenes are continuous, with smooth edges and fine details. While an image display has limited resolution and discretizes the continuous signal. To solve it, the basic strategy is to **sample more** to smooth out the artifact."

Slide 66's picture shows why one sample per pixel fails. Left: the triangle covers a large part of the pixel but misses the centre, so "we decided that nothing is to render". Right: the triangle covers the centre, so the pixel gets the full triangle colour although the triangle covers only the majority of it. All or nothing gives staircase edges.

```
one sample at the centre (•)

  +---------+        +---------+
  |####     |        |#######  |
  |###  •   | → empty|#####•   | → fully red
  |##       |        |####     |
  +---------+        +---------+
```

### ★ The three methods

| Method | Slide wording | How it works | Cost |
|---|---|---|---|
| **SSAA**, super-sampling (slide 67) | "You render a larger image. Then you sample from this large image to get a smaller image. Clearly, this is expensive." | Render at, say, 3840×2160 and average blocks of pixels down to 1920×1080 | Highest: every extra sample is fully shaded |
| **MSAA**, multisample (slide 68) | "MSAA is more efficient than SSAA." It samples at several places inside the pixel "instead of just using the center of a pixel", and "we blend the color of the fragment and the background based on how many samples they are covering" | Several sample points inside each pixel; the pixel colour is the average of the sample colours | Medium. It mainly smooths triangle edges |
| **FXAA**, fast approximate (slide 70) | "FXAA works differently. It first detects the edges, and then conducts blending." | A post-process on the finished image: **edge detect**, then **blend** along those edges | Lowest; can look slightly blurry |

MSAA formula (slide 68):

```
C_final = (1/N) · Σ (i = 1 to N) C_i

N   = the MSAA sample count (e.g. 2, 4, 8)
C_i = the colour stored at sample index i
```

Worked example, matching the slide's picture: 4 samples in the pixel, a red triangle (1, 0, 0) covers 2 of them, and the other 2 keep the white background (1, 1, 1).

```
C_final = ( (1,0,0) + (1,0,0) + (1,1,1) + (1,1,1) ) / 4 = (4, 2, 2) / 4 = (1, 0.5, 0.5)   pink
with 3 of 4 samples covered: (1, 0.25, 0.25), a stronger red
```

*(Extra, beyond the slides: MSAA is cheaper than SSAA because the triangle's colour is computed once per pixel and only the coverage and depth are tested at every sample.)*

**Sampling strategy (slide 69).** "There are different ways to sample." The picture lists patterns for placing the sample points: 1 sample, 1×2, 2×1, Quincunx, 2×2 grid, 2×2 RGSS (rotated grid), 4×4 checker, 8 rooks, 4×4 grid, 8×8 checker, 8×8 grid, each with the edge quality it gives. More samples and better-spread patterns give smoother edges.

**Comparison (slide 71).** "Which is better? You need to test it out." The pictures compare No AA, FXAA, 4X MSAA and 8X SSAA on the same scene.

Memory hook: **S**SAA = **S**ize (render bigger). **M**SAA = **M**any sample points per pixel. **F**XAA = **F**ilter afterwards (find edges, blur them).

---

## Part 11 — Shading and lights (slides 72–80)

> **In plain words.** This part is about how a surface gets its colour from light. Lambert gives a matt look using the angle between light and surface. Phong and Blinn-Phong add a shiny highlight. The exam asks for the formulas and for which vector each one uses.
>
> **Words in this part.** *shading* = working out the colour of a surface. *Lambert shading* = matt colour from the angle between light and surface. *Phong shading* = Lambert plus a shiny highlight. *Blinn-Phong* = Phong with a half-way vector instead of the reflection vector. *PBR* = physically-based rendering, shading that copies real light. *toon shader* = shading with a few hard colour levels. *albedo (k_d)* = the base colour of the surface. *L* = unit vector from the surface toward the light. *N* = the surface normal, a unit vector. *V* = unit vector toward the eye. *R* = the light's mirror reflection direction. *H* = the half-way vector between L and V. *I* = light intensity. *k_a, k_d, k_s* = ambient, diffuse and specular reflection strengths. *n (exponent)* = how sharp the highlight is. *ambient* = constant background light. *diffuse* = light scattered evenly by a matt surface. *specular* = the shiny highlight. *dot product* = a number that gives the cosine of the angle between unit vectors. *directional, point, spot light* = sun-like light, light from a spot, cone of light. *discretize* = snap to a few fixed values.

**Shading (slide 73).** "Shading is the process of coloring an object. It is very often based on the lighting condition." The picture shows a flat grey disc next to a shaded sphere, and a flat grey hexagon next to a shaded cube. Without lighting you cannot tell that the shape is 3D.

### ★ Lambert shading (slide 74)

> **How to read this.** final color = k_d·(L·N)·I. First compute the dot product L·N of two unit vectors. This is cos θ: 1 for light straight on, 0 for grazing. Multiply it by the surface colour k_d and the light strength I. Use max(0, L·N) if it is negative.

Problem it solves: how bright is a matt surface, given where the light is? A surface facing the light is bright; a surface tilted away is darker.

```
L · N = cos(θ)
final color = k_d · (L · N) · I

k_d = the material color (or albedo)
L   = the light direction (unit vector from the surface toward the light)
N   = the surface normal (unit vector)
I   = the light intensity
θ   = the angle between L and N
```

The dot product of two unit vectors is the cosine of the angle between them: 1 when the light hits straight on, 0 when it only grazes the surface. *(Extra: if L·N is negative the surface faces away from the light, so use max(0, L·N).)*

Worked example. N = (0, 1, 0). The light is up and to the right, L = (1, 1, 0)/√2 = (0.7071, 0.7071, 0). k_d = (1, 0.2, 0.2), I = 1.

```
L · N = 0.7071·0 + 0.7071·1 + 0·0 = 0.7071      (θ = 45°)
final color = (1, 0.2, 0.2) · 0.7071 · 1 = (0.7071, 0.1414, 0.1414)
```

### ★ Phong shading (slide 75)

"But Lambert shading is not 'shiny', because it does not model how light is reflected to the eye. Phong shading tries to model reflection."

```
I = I_ambient + I_diffuse + I_specular
I = k_a·I_a + k_d·(L · N)·I_d + k_s·(R · V)ⁿ·I_s

k_a, k_d, k_s = the material reflection coefficients for ambient, diffuse and specular
L = the light direction             N = the surface normal
V = the view direction (toward the eye)
R = the reflection vector of the light off the surface
I_a, I_d, I_s = the lighting intensity of each part
n = the specular shininess exponent
```

- **Ambient** k_a·I_a: a constant, so that shadowed sides are not pure black.
- **Diffuse** k_d·(L·N)·I_d: exactly Lambert.
- **Specular** k_s·(R·V)ⁿ·I_s: the highlight. It is strongest when the eye sits exactly on the mirror direction R. A larger n makes the highlight smaller and sharper.

The slide's picture adds three images: Ambient + Diffuse + Specular = Phong Reflection.

```
           N
     L     |     R
      \    |    /     V
       \   |   /   . '
        \  |  / . '
  _______\_|_/'____________ surface
   light comes in along L, bounces out along R; the eye looks along V
```

### ★ Blinn-Phong shading (slide 76)

> **How to read this.** I = k_a·I_a + k_d·(L·N)·I_d + k_s·(N·H)ⁿ·I_s. First compute H = (L + V)/‖L + V‖: add L and V, then divide by the length. Then compute N·H and raise it to the power n. Add the ambient, diffuse and specular parts. Phong is the same, but uses R·V.

"An improvement over Phong shading is Blinn-Phong Shading. Instead of using the reflection vector, it uses a **half-way vector**. Handle wide viewing angles more 'realistically'."

```
I = k_a·I_a + k_d·(L · N)·I_d + k_s·(N · H)ⁿ·I_s

H = (L + V) / ‖L + V‖        the unit vector half-way between the light and the view direction
```

Only the specular term changes: (R·V) becomes (N·H). When H lines up with N, the eye is on the mirror direction. The slide's picture puts three spheres side by side: Lambert has no highlight, Blinn has a wide soft one, Phong has a small tight one.

Worked example for both (checked with Python). N = (0, 1, 0), L = (0.6, 0.8, 0), V = (0, 1, 0), n = 10, k_a = 0.1, k_d = 0.7, k_s = 0.5, all intensities 1.

```
L · N = 0.8

Phong:        R = 2(N·L)N − L = (−0.6, 0.8, 0)       (extra: the usual reflection formula)
              R · V = 0.8         (R · V)¹⁰ = 0.1074
              I = 0.1 + 0.7·0.8 + 0.5·0.1074 = 0.7137

Blinn-Phong:  L + V = (0.6, 1.8, 0),  ‖L + V‖ = 1.8974,  H = (0.3162, 0.9487, 0)
              N · H = 0.9487      (N · H)¹⁰ = 0.5905
              I = 0.1 + 0.7·0.8 + 0.5·0.5905 = 0.9552
```

With the same exponent the Blinn-Phong highlight is wider and brighter, which matches the spheres on the slide.

### Lights (slide 77)

"Typically in games, we only use the following types of light":

| Light | Slide wording | Picture |
|---|---|---|
| **Directional light** | "a global light condition (e.g. Sun, ceiling light in a room)" | Parallel rays, the same direction everywhere |
| **Point light / Spot light** | "for a local light source" | Point: rays in all directions from one spot. Spot: a cone with an inner and an outer cone |
| **Ambient light** | "for imitating a subtle 'global illumination'" | Light arriving evenly from all around |

### Physically-based rendering (slide 78)

"An umbrella term for shading that attempts to simulate how it works in real life. In Unity, you can control the PBR material via the material parameters. It uses the **Cook-Torrance microfacet specular BRDF**." The picture is Unity's calibration chart for albedo, metallic and smoothness values. Know the term, the two typical parameters (metallic, smoothness) and the name Cook-Torrance; no formula is given.

### Toon shader (slides 79–80)

"Toon shading: a cartoonish shading method. How can we do it?" Slide 79 compares a standard lit character with two toon versions (The Wind Waker style). Slide 80: "For the lighting, one way to do it is to **discretize** it."

```
float lightIntensity = NdotL > 0 ? 1 : 0;
...
return _Color * sample * lightIntensity;
```

Instead of a smooth gradient from L·N, the light is snapped to a few fixed levels: here fully lit when N·L > 0, fully dark otherwise. The three spheres on the slide show (1) normal smooth Lambert, (2) the hard two-tone result of the code above, and (3) a nicer toon look with a lighter shadow tone and a small highlight dot, next to a graph of a smooth-step curve that softens the edge between the tones.

---

## Part 12 — Local vs global illumination (slides 81–87)

> **In plain words.** This part compares local and global illumination. Global illumination includes bounced light, so it looks better but costs more. A lightmap stores that light in advance. Moving objects need light probes, because they are not in the lightmap.
>
> **Words in this part.** *local illumination* = direct light only. *global illumination* = direct and bounced light. *direct light* = light that goes from the lamp straight to the surface. *indirect light* = light that bounced off another surface first. *baking* = computing light in advance and saving it. *lightmap* = a texture that stores baked light. *light probe* = a point that stores baked light from all directions. *spherical harmonics* = a compact way to store light from every direction. *cubemap* = six images that store the view from one point. *Lumen* = Unreal's real-time global illumination. *colour bleeding* = a coloured wall tinting nearby objects.

### ★ The two kinds (slide 82)

| | Local illumination | Global illumination |
|---|---|---|
| Computes | "direct lighting only" | "both direct and indirect lighting" |
| Look | "Less realistic" | "More realistic" |
| Cost | "Lower computational resources demand" | "Higher computational resources demand" |

Direct light travels light → surface → camera. Indirect light bounces off other surfaces first. The slide's box pictures show it: with global illumination the red and green walls tint the nearby objects (colour bleeding) and shadows are soft. Slide 83 shows a small house interior with and without global illumination; without it the room is flat and its corners are dark.

### Baking a lightmap (slide 84)

"How can we produce global illumination?" "We can use an efficient method (e.g. Unreal's **Lumen**). Classically, we use **baking** to get a **lightmap**."

Baking means computing the expensive bounced light once, before the game runs, and storing the result in a texture (the lightmap) that is simply pasted onto the static scenery at run time. It costs almost nothing while playing, but it is fixed.

### ★ The problem with moving objects (slide 85)

"Will there be a problem using baking? What about moving objects? **Looks weird because moving objects are using direct lighting while the room is using both local and global lighting.**" A lightmap belongs to surfaces that never move. A character walking through the room is not in it, so it does not match the room.

### Baking for moving objects (slides 86–87)

"We can fix this by doing **more baking**. With **spherical harmonics**, we can record the lighting of a position." The picture shows the room filled with small yellow spheres. These are the sample positions (Unity calls them **light probes**). At each one the baked light arriving from all directions is stored. A moving object looks up the probes near it and is lit by a blend of them.

Slide 87: "Previously, we discussed that we can capture reflection with a cubemap. It's memory intensive. Instead, we can use a spherical function to store lighting information. What we can consider to use is spherical harmonic." A cubemap stores six full images per position. Spherical harmonics store the same "light from every direction" as a handful of numbers, which is blurry but good enough for soft indirect light. The picture shows two sample points in a red and green room: the one near the red wall stores a reddish ball, the one near the green wall a greenish ball.

Chain to remember: **global illumination is expensive → bake a lightmap → moving objects do not match → bake light probes, stored as spherical harmonics**.

---

## Part 13 — Material, texture, UV, vertex normals, vertex attributes (slides 88–94)

> **In plain words.** This part is about what a surface is made of. A shader is a program, a material is a shader with chosen values, a texture is an image used as a value. UVs map a flat image onto a 3D shape. Vertex normals explain the past exam question about a cube that is lit strangely.
>
> **Words in this part.** *material* = a shader plus one set of values. *shader* = a program that computes position and colour. *texture* = an image used as input data. *UV coordinate* = which point of the image belongs to a vertex. *UV mapping* = giving each vertex a UV so an image wraps the shape. *vertex normal* = the surface direction stored at a vertex. *interpolate* = blend smoothly between known values. *vertex attribute* = a piece of data stored in a vertex. *bone weights, bone indices* = data for animating a skinned character. *tangent* = a direction along the surface, used for normal maps. *voxel* = a small cube building block, as in Minecraft. *Standard shader* = Unity's default shader.

### ★ Material vs shader vs texture (slide 89)

- "**Material** is an artist's encapsulation of the surface's visual appearance."
- "It is implemented by a **shader**."
- "As a shader can be tuned by variables, each set of material parameter can manifest as different materials."
- "A **texture** can be a parameter for a material."

| | What it is | Analogy |
|---|---|---|
| Shader | The program that computes the colour | A recipe |
| Material | The shader plus one set of values for its variables | One dish cooked from the recipe with chosen ingredients |
| Texture | An image passed in as one of those values | One of the ingredients |

The picture shows a mud ball, a chrome ball and a grid of spheres. They can all come from the same shader with different parameter values.

### Material parameters (slide 90): the three questions answered

The slide shows four Unity Inspector panels, each with a sphere preview, and asks "How many materials? How many textures? How many shaders?"

Reading the panels: the two on the left are a material named **PBR**, the two on the right a material named **Wood_Floor_A**. All four say **Shader: Standard**. Within each pair the only difference is the Albedo colour tint (red in one, white in the other).

- **Shaders: 1.** Every panel uses the Standard shader.
- **Materials: 4.** There are four different sets of parameter values and four different-looking spheres (two named materials, each shown with two colour settings). By slide 89, each set of parameters is a different material.
- **Textures:** the PBR material has **2** texture slots filled (Albedo and Normal Map). Wood_Floor_A has **5** filled (Albedo, Metallic, Normal Map, Height Map, Occlusion). The red and white versions reuse the same textures; only the colour changes.

The point of the slide: one shader gives many materials, a material can use several textures, and changing one value (the colour) gives a new look without a new shader or a new texture.

### UV coordinates and UV mapping (slides 91–92)

- "For each vertex of a mesh, we can define a UV coordinate for **UV mapping**."
- "The UVs help map the 3D surface onto a 2D image (i.e. texture)."
- "The mapped texture can be sampled and rendered on the mesh."

A UV is a pair (u, v) that says "this vertex sits at this spot of the image". u runs across the image and v runs up it, both from 0 to 1. The pictures: a sphere p = (x, y, z) next to a flat grid p = (u, v); a globe next to a flat world map; a character next to its unwrapped skin, face and clothes laid out flat; a drinks can and its label.

Slide 92: "each vertex is given a UV coordinate". A 3D shape with vertices u0 to u6 is drawn next to the unit square in which the same seven points are laid flat.

```
3D quad                      texture (UV space)
                             v
 B ------- C                 1 +-----------+       A → (0, 0)
 |         |                   |           |       B → (0, 1)
 |         |                   |   image   |       C → (1, 1)
 A ------- D                   |           |       D → (1, 0)
                             0 +-----------+ u
                               0           1
```

Inside a triangle the UV of each fragment is interpolated from the three corner UVs (Part 14), and the texture is read at that spot.

### ★ Vertex normals and the Minecraft cube (slide 93)

- "Each vertex has its own normal."
- "It can be calculated according to the normal of the connected triangles."
- "Think about the case of MineCraft voxels."

The picture is a low-polygon ball with a short red line (the normal) sticking out of every vertex.

A vertex normal is usually the average of the normals of the triangles that meet at that vertex. On a round object this is what you want: the normals change gradually, lighting is interpolated between them, and the facets look smooth.

On a cube it goes wrong, and this was a past exam question ("why does the lighting of the generated cube look strange and how to fix it?"):

- If the cube is built from only **8 vertices**, each corner vertex is shared by three faces. It can hold only one normal, so it gets the average of three face normals, which points diagonally out of the corner.
- Across each flat face the normal is then interpolated between four diagonal normals. The lighting becomes a smooth gradient, as if the cube were a blurry ball. Faces are not flat-lit and the edges are not crisp. It "looks strange".
- **Fix:** do not share vertices between faces. Give each face its own 4 vertices (so **24 vertices** for a cube, with repeated positions), and give all 4 the normal of that face, for example (0, 1, 0) for the top. Each face is then lit evenly and the edges are sharp. Separate vertices are also needed so that each face can have its own UVs.

```
shared corner vertex (8-vertex cube)        separate vertices per face (24-vertex cube)

        averaged normal                         top normal (0,1,0)
           \                                        ^
            \                                       |
             +------------  top                     +------------  top
             |                                      +--> side normal (1,0,0)
             |  side                                |  side
             |                                      |
   one vertex, one diagonal normal:         two vertices at the same position,
   faces shade like a rounded blob          one normal each: flat faces, hard edge
```

### Vertex attributes (slide 94)

A vertex carries more than a position. The slide lists the data in a Unity `appdata` struct (the picture is titled "Anatomy of a 3D vertex: attribute breakdown"):

| Attribute | Declaration on the slide | Slide comment |
|---|---|---|
| Position (X, Y, Z) | `float4 vertex : POSITION;` | "Spatial coordinates in object space" |
| Normal (Nx, Ny, Nz) | `float3 normal : NORMAL;` | "Surface orientation for lighting/smoothing" |
| UV (U, V) | `float2 uv : TEXCOORD0;` | "Texture layout mapping on a 2D map" |
| Colour (R, G, B, A) | `float4 color : COLOR;` | "Vertex color blending and alpha transparency" |
| Bone weights (W0…W3) | `float4 boneWeights : BLENDWEIGHT;` | "Skeletal animation influence" |
| Bone indices (I0…I3) | `uint4 boneIndices : BLENDINDICES;` | "Identifies which bones affect the vertex" |
| Tangent | `float4 tangent : TANGENT;` | "Used alongside normals for Normal Mapping (Tangent Space)" |

Memory hook: **P**lease **N**ever **U**se **C**old **B**oiled **B**eans **T**wice = Position, Normal, UV, Colour, Bone weights, Bone indices, Tangent.

---

## Part 14 — Vertex shader, fragment shader, barycentric interpolation (slides 95–101)

> **In plain words.** This part shows the two shaders that run on every frame. The vertex shader runs once per vertex and sets its position. The fragment shader runs once per fragment and sets its colour. Barycentric weights blend vertex values inside the triangle.
>
> **Words in this part.** *vertex shader* = a program that runs once per vertex. *fragment (pixel) shader* = a program that runs once per fragment. *appdata* = the per-vertex input data in Unity. *v2f* = vertex-to-fragment data passed on. *interpolated* = blended between the three corners. *barycentric coordinates* = three weights (u, v, w) that sum to 1. *semantics* = labels such as POSITION that say what a field is. *sampler* = the object used to read a texture. *tex2D* = the function that reads a texture at a UV. *normalize* = make a vector length 1. *dot* = the dot product. *per-vertex, per-fragment lighting* = light computed at corners, or at every fragment. *clip space* = the four-number position after projection.

### ★ Vertex vs fragment shader (slide 95)

- "As far as shading itself is concerned, the major actors are usually: **vertex shader** and **fragment shader**."
- "The input of the vertex shader is defined by the programmer."
- "In general, the output of the vertex shader is the input of the fragment shader."
- "The output of the fragment shader is the color of the fragment."
- "Note that the inputs v1, v2, and v3 are **interpolated** for each fragment."

| | Vertex shader | Fragment (pixel) shader |
|---|---|---|
| Runs once per | Vertex | Fragment |
| Main job | Decide the vertex position (output in clip space) | Decide the fragment colour |
| Input | `appdata`: per-vertex data chosen by the programmer | `v2f`: the vertex shader's outputs, interpolated |
| Output | `v2f`: position plus anything to pass on (UV, normal…) | One colour |

The picture shows a triangle whose three vertices are green, red and blue; after the fragment shader the inside is a smooth blend of the three. A second picture compares **per-vertex lighting** (lighting computed at vertices only, so the highlight looks blocky) with **per-fragment lighting** (computed for every fragment, smooth highlight).

The slides also show a strip of pipeline stages with the current stage circled:

```
Vertex Shader → [Tessellation] → [Geometry Shader] → Clipping → Screen Mapping
             → Triangle Setup & Traversal → Pixel Shader → Merger

[ ] = drawn with a dashed border on the slide: an optional stage
```

*(Extra: the strip comes from the Real-Time Rendering textbook, where green boxes are programmable stages. The green ones are Vertex Shader, Tessellation, Geometry Shader and Pixel Shader. Those four are the "types of shader" on the recap slide. "Pixel shader" and "fragment shader" are two names for the same stage.)*

### ★ Vertex shader code, line by line (slide 96)

"The vertex shader controls the position of the vertices. It also controls the information that is going to be interpolated to the fragment shader. *appdata* is the per-vertex data passed to the vertex shader."

```
v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.vertex.x += sin(o.vertex.y);
    o.uv = TRANSFORM_TEX(v.uv, _MainTex);
    UNITY_TRANSFER_FOG(o,o.vertex);
    o.normal = v.normal;
    return o;
}
```

| Line | Meaning |
|---|---|
| `v2f vert (appdata v)` | A function called `vert`. It receives one vertex's data `v` and returns a `v2f` ("vertex to fragment") |
| `v2f o;` | The output being filled in |
| `o.vertex = UnityObjectToClipPos(v.vertex);` | Takes the position from object (model) space all the way to **clip space**. This one call is the chain of Parts 5 to 7: world transform, view matrix, projection matrix |
| `o.vertex.x += sin(o.vertex.y);` | Pushes each vertex sideways by the sine of its height. The slide's picture shows the result: a straight capsule becomes a bent, wavy one. This is the "controls the position" part |
| `o.uv = TRANSFORM_TEX(v.uv, _MainTex);` | Passes the UV on, after applying the texture's tiling and offset (kept in `_MainTex_ST`) |
| `UNITY_TRANSFER_FOG(o,o.vertex);` | A Unity helper that prepares fog data for this vertex |
| `o.normal = v.normal;` | Passes the normal on so that the fragment shader can light with it |
| `return o;` | Hands the result to the rasterizer, which interpolates it for every fragment |

### ★ Barycentric coordinates (slides 97–98)

> **How to read this.** P = u·P_A + v·P_B + w·P_C, with u + v + w = 1. u is the area of the small triangle (P, P_B, P_C) divided by the area of the whole triangle. Compute each area with ½·|(A) × (B)|, using the 2D cross product Ax·By − Ay·Bx. Do the same for v and w. Then blend any vertex value with the same weights.

Problem it solves: the vertex shader gives values (UV, normal, colour) only at the three corners. A fragment lies somewhere inside. What value does it get?

"The Barycentric coordinate is important for interpolating the fragments' information from the vertices."

```
P = u·P_A + v·P_B + w·P_C          where u + v + w = 1

u = Area(P, P_B, P_C) / Area(P_A, P_B, P_C)

Area(P, P_B, P_C) = ½ · |(P_B − P) × (P_C − P)|
```

u, v, w are three weights, one per corner. u is the share of the triangle's area that lies **opposite** P_A (the small triangle P, P_B, P_C). The closer P is to P_A, the bigger that opposite triangle, so the bigger u. v and w work the same way for P_B and P_C. At the corner P_A itself, (u, v, w) = (1, 0, 0). At the centre, each weight is 1/3.

```
                P_B
               /|\
              / | \
             /  |  \           the three inner triangles:
            / w | u \            u = the one opposite P_A (touches P_B, P_C)
           /   .P.   \           v = the one opposite P_B (touches P_A, P_C)
          / .'  v  '. \          w = the one opposite P_C (touches P_A, P_B)
      P_A ------------- P_C
```

Any per-vertex value is interpolated with the same weights: value(P) = u·value_A + v·value_B + w·value_C.

Worked example. P_A = (0, 0), P_B = (4, 0), P_C = (0, 4), P = (1, 1). Use the 2D cross product A × B = Ax·By − Ay·Bx.

```
Area(P_A, P_B, P_C) = ½·|(4, 0) × (0, 4)|    = ½·|16 − 0|  = 8
Area(P, P_B, P_C)   = ½·|(3, −1) × (−1, 3)|  = ½·|9 − 1|   = 4     →  u = 4/8 = 0.5
Area(P, P_C, P_A)   = ½·|(−1, 3) × (−1, −1)| = ½·|1 + 3|   = 2     →  v = 2/8 = 0.25
Area(P, P_A, P_B)   = ½·|(−1, −1) × (3, −1)| = ½·|1 + 3|   = 2     →  w = 2/8 = 0.25

Check: u + v + w = 1, and 0.5·(0,0) + 0.25·(4,0) + 0.25·(0,4) = (1, 1) = P.
If the corners are red, green and blue, the fragment colour is (0.5, 0.25, 0.25).
```

Slide 98: "Here, the 'middle' point is the location for each pixel." The picture is the pixel grid again: every pixel centre inside the triangle gets its own (u, v, w).

### ★ Fragment shader code (slide 99)

"Fragments will be generated with interpolation with Barycentric coordinate. The fragment shader controls the coloring of a fragment. *v2f* is the per-fragment data passed to the fragment shader."

```
fixed4 frag (v2f i) : SV_Target            fixed4 frag (v2f i) : SV_Target
{                                          {
    fixed4 col = fixed4(1, 0, 0, 1);           // sample the texture
    return col;                                fixed4 col = tex2D(_MainTex, i.uv);
}                                              return col;
                                           }
```

| Line | Meaning |
|---|---|
| `fixed4 frag (v2f i) : SV_Target` | A function called `frag`. It receives the interpolated data `i` and returns a 4-number colour (R, G, B, A). `SV_Target` means "write it to the screen's colour buffer" |
| `fixed4 col = fixed4(1, 0, 0, 1);` | Left version: every fragment is opaque red. The picture is a flat red capsule |
| `fixed4 col = tex2D(_MainTex, i.uv);` | Right version: look up the texture `_MainTex` at this fragment's interpolated UV. The picture is the capsule covered by a numbered, coloured checker texture |
| `return col;` | The colour of the fragment |

### ★ Vertex + fragment shader together: Lambert lighting (slides 100–101)

"Here, we briefly show how the vertex shader passes interpolated information to the fragment shader for lambert lighting." "Notice that the UV and normal output from the vertex shader is given to the fragment shader to manipulate."

```
struct appdata                         // per-vertex input
{
    float4 vertex : POSITION;
    float3 normal : NORMAL;
    float2 uv : TEXCOORD0;
};

struct v2f                             // vertex-to-fragment data
{
    float2 uv : TEXCOORD0;
    float3 normal : TEXCOORD1;
    UNITY_FOG_COORDS(1)
    float4 vertex : SV_POSITION;
};

sampler2D _MainTex;                    // the texture
float4 _MainTex_ST;                    // its tiling and offset

v2f vert (appdata v)
{
    v2f o;
    o.vertex = UnityObjectToClipPos(v.vertex);
    o.uv = TRANSFORM_TEX(v.uv, _MainTex);
    o.normal = v.normal;
    UNITY_TRANSFER_FOG(o,o.vertex);
    return o;
}

fixed4 frag (v2f i) : SV_Target
{
    // sample the texture
    fixed4 col = tex2D(_MainTex, i.uv);
    float3 lightDirection = normalize(_WorldSpaceLightPos0.xyz);
    col.xyz = col.xyz * dot(i.normal, lightDirection);
    return col;
}
```

The three lines of the fragment shader are the Lambert formula of Part 11:

| Code | Lambert symbol |
|---|---|
| `tex2D(_MainTex, i.uv)` | k_d, the albedo, read from the texture |
| `normalize(_WorldSpaceLightPos0.xyz)` | L, the direction to the main light, made unit length |
| `i.normal` | N, the interpolated normal |
| `dot(i.normal, lightDirection)` | L · N = cos θ |
| `col.xyz = col.xyz * dot(...)` | final colour = k_d · (L · N), with I = 1 |

The words after the colons (`POSITION`, `NORMAL`, `TEXCOORD0`, `SV_POSITION`) are **semantics**: labels that tell the GPU what each field is. The picture shows the checker-textured capsule, now darker on the side away from the light.

*(Extra, beyond the slides: `v.normal` is in object space while the light direction is in world space, so this short version is only right for an object that is not rotated. Real shaders convert the normal to world space first.)*

---

## Part 15 — Texture maps: albedo, normal, tangent space, displacement, parallax (slides 102–110)

> **In plain words.** This part shows three ways to fake fine detail without many triangles. A normal map changes only the lighting. A displacement map really moves vertices. A parallax map shifts the texture look-up. Normal maps need tangent space.
>
> **Words in this part.** *albedo texture* = an image that gives the base colour. *normal map* = a texture of small fake normals. *tangent space* = a small coordinate frame on the surface. *TBN* = tangent, bitangent, normal: the three axes of tangent space. *bitangent (B)* = the surface direction along V. *texel* = one pixel of a texture. *displacement map* = a texture that moves vertices. *height map* = a displacement map used for terrain. *parallax map* = a trick that shifts the texture look-up to fake depth. *ray march* = step along a ray in small steps. *bake* = compute detail in advance and store it. *RGB* = red, green, blue colour numbers.

**Albedo texture (slide 102).** "Albedo texture simply provides the coloring of the mesh." It is the k_d of the lighting formulas, stored per texel.

### ★ Normal texture (slide 103)

- "Recall that shading requires the interaction between light and surface to work."
- "It is impractical to use vertices to describe fine geometrical detail."
- "We use **normal map** to provide local normal details."
- "We bake the fine normal detail into the RGB channel of the normal texture."

Lighting depends on the normal (L·N). So if you change the normal per fragment, the surface **looks** bumpy although the mesh is still flat. A normal map stores one normal per texel as a colour: R, G, B hold x, y, z. The picture shows a stone wall with and without the map, and the map itself, which looks purple-blue. *(Extra: it is bluish because most normals point straight out of the surface, (0, 0, 1), which is stored as the colour (0.5, 0.5, 1). To decode a texel: n = 2·rgb − 1.)*

### ★ Tangent space and the TBN matrix (slides 104–107)

> **How to read this.** n_final = n_map.x·T + n_map.y·B + n_map.z·N. n_map is the normal read from the normal map. First decode the texel colour: n_map = 2·rgb − 1. Then multiply its three numbers by the surface vectors T, B and N and add. The result is the real normal for lighting.

"In order to apply the normal map, we need to use the **tangent space**. You can view tangent space as a flat space viewed from a point on a surface. More formally, tangent space is a flat, linear space that best approximates a curved surface or manifold right at a specific point."

Why it is needed: the normals in the map are written relative to the surface ("straight out", "leaning a little along U"). The same map must work on any part of a curved model. So each point of the surface needs its own small coordinate frame to turn the stored normal into a real direction. The slide draws a sphere and a torus, each with a small three-arrow frame sitting on the surface.

"We apply the normal map by utilizing the **TBN matrix**. The TBN matrix defines the basis vectors (a coordinate frame) that orient the tangent space."

- "**T** stands for tangent, which follows the U coordinate."
- "**B** stands for bitangent, which follows the V coordinate."
- "**N** is the normal."

```
            [ Tx  Bx  Nx ]
n_final  =  [ Ty  By  Ny ]  ·  n_map
            [ Tz  Bz  Nz ]

n_map   = the vector sampled from the normal map
n_final = the final normal

Written out:  n_final = n_map.x · T  +  n_map.y · B  +  n_map.z · N
```

Worked example. The surface is a floor: N = (0, 1, 0), T = (1, 0, 0), B = (0, 0, 1). A texel has colour (0.8, 0.5, 0.9), so n_map = 2·(0.8, 0.5, 0.9) − 1 = (0.6, 0, 0.8).

```
n_final = 0.6·(1, 0, 0) + 0·(0, 0, 1) + 0.8·(0, 1, 0) = (0.6, 0.8, 0)
```

The lit normal leans toward +x instead of pointing straight up, so this spot is shaded like a small slope. A flat texel (0.5, 0.5, 1) decodes to (0, 0, 1) and gives n_final = N, no change.

Slide 106 shows a mesh with a small T, B, N frame drawn at every vertex. Slide 107, "Effect of incorrect tangent space mapping": the same tool model twice. On the left "model and normal map tangent spaces matched correctly". On the right "false dents, ridges, pinching due to mismatched tangent spaces".

**Preparing the normal texture (slide 108).** Two ways: "Use specialized software to paint normal", or "Prepare a more complicated model, then bake into the more simple geometry". The picture shows a detailed barrel baked onto a plain one, and the resulting normal map.

### Displacement map (slide 109)

- "Usually, displacement map refers to a texture that provides displacement information to the **vertex shader**."
- "The vertex shader usually moves the vertex along its **vertex normal** with the displacement map."
- "Can be used to generate terrain, which is often referred to as **height map**."

Formula in words: new position = old position + normal × (value read from the map) × strength. The pictures: a flat mesh plus a map with the letters "ABC" gives a mesh with raised letters; a flat plane plus a grey height map gives mountains.

### Parallax map (slide 110)

"Parallax mapping is a method that **ray march** with a texture to enhance the visual displacement. We may discuss this further in a later lecture." The picture compares a flat stone texture with the parallax version, where the stones seem to have depth.

### Compare the three "fake detail" maps

| | Normal map | Displacement (height) map | Parallax map |
|---|---|---|---|
| Changes | The normal used for lighting | The real vertex positions | Which texel is looked up |
| Works in | Fragment shader | Vertex shader | Fragment shader (ray marching) |
| Real geometry moved? | No | Yes | No |
| Outline of the object | Stays flat | Really changes | Stays flat |
| Needs | Tangent space (TBN) | Enough vertices to move | A height texture |

---

## Part 16 — LOD, tessellation, geometry shader, shader languages (slides 111–119)

> **In plain words.** This part is about saving triangles. LOD swaps in simpler meshes when an object is far. Tessellation adds triangles to a coarse mesh. A geometry shader makes new shapes from old ones. Know all three and the names of the shader languages.
>
> **Words in this part.** *LOD* = level of detail: simpler meshes at greater distance. *tessellation* = the GPU splitting triangles into more triangles. *primitive* = a basic shape such as a point, line or triangle. *geometry shader* = an optional stage that makes new primitives. *patch* = a coarse triangle given to tessellation. *Cg, HLSL, GLSL* = shader programming languages. *ShaderLab* = Unity's wrapper around shader code. *node-based editor* = a tool where you build shaders by joining boxes. *polygon* = a flat shape with straight edges, here a triangle.

### ★ Level of detail (slides 111–112)

"We used level of detail (LOD) to control the details of the world. **Closer the object, the more detail, and vice versa.**" "We can either prepare multiple LOD copies, or use an automatic way to generate the copies" (Unity's LOD system, Unreal's automatic LOD generation).

The pictures: one character at five sizes, from LOD 1 with about 4,000 polygons close up to LOD 5 with about 100 far away; and three trees named _LOD0, _LOD1, _LOD2. Purpose: a far object covers only a few pixels, so drawing thousands of triangles for it wastes time. Swap in a simpler mesh and nobody notices.

### ★ Tessellation (slides 113–116)

"Or, you can use tessellation, which **generates new vertices (primitives) based on some assumed surface**." The pictures: a head at three mesh densities, and one triangle being split into four. In the stage strip Tessellation comes right after the vertex shader and is optional.

- **Phong tessellation (slide 114).** A figure from a research paper: the new vertices are pushed out toward a curved surface defined by the vertex normals, so a blocky head gets a round outline. For interest; low priority.
- **Terrain tessellation (slide 115).** A rocky hillside with the caption "No additional objects used in this shot. This is just textures on a terrain mesh." Tessellation plus a displacement map gives real bumps.
- **Model tessellation (slide 116).** "Use barycentric coordinate to interpolate information. Use position, normal, texture coordinate and other vertex information to guide the tessellation." Model from Metro 2033.

Purpose: start from a coarse mesh and let the GPU add triangles where they are needed.

### Geometry shader (slides 117–118)

"We have actually skipped an (optional) shader stage, geometry shader. It can take in a set of vertices (from a primitive) and generate a new set of vertices (as primitives)."

Slide 117's picture: the vertex shader outputs a line P1–P2; the geometry shader turns it into a quad with texture coordinates (0,0), (0,1), (1,0), (1,1); the fragment shader colours it. Slide 118: a smooth sphere becomes a spiky ball, because each triangle is turned into a small pyramid.

| | Tessellation | Geometry shader |
|---|---|---|
| Input | A patch (coarse triangle) | One whole primitive (point, line or triangle) |
| Output | Many smaller triangles of the same surface | A new set of primitives, possibly a different kind |
| Typical use | Add smooth detail, terrain | Spikes, grass blades, turning lines or points into quads |

### Writing shaders (slide 119)

- "Shader languages: **Cg, HLSL, GLSL**…"
- "Unity uses **ShaderLab** which is a wrapper for HLSL/Cg."
- "It is also common to write shader in a **node-based editor**. You will find it in Unity (URP) and Blender." The picture is a node graph.

---

## Part 17 — Forward vs deferred rendering (slides 120–124)

> **In plain words.** This part compares when colour is computed. Forward rendering shades every fragment, then z-buffers. Deferred rendering finds the visible fragments first, then shades only those. The exam asks for the difference and the benefit of deferred.
>
> **Words in this part.** *forward rendering* = shade every fragment, then keep the nearest. *deferred rendering (deferred shading)* = find visible fragments first, then shade them. *G-buffer* = screen-sized images that store position, normal, albedo and specular. *MRT* = multiple render targets: writing several images at once. *geometry pass* = the first pass that fills the G-buffer. *lighting pass* = the second pass that computes colour. *specular* = the shiny highlight data. *transparent object* = an object you can see through.

The section title is "Deferred Rendering: changing the timing to shade". The two methods differ in **when** the colour is computed.

### ★ Forward rendering (slides 121–122)

"In the older days, we just talk about forward rendering. **We rasterize, we shade the fragments, we z-buffer them.**"

The picture has a red cube, a blue cube, and both together, each with its grey depth image below. Every object is rasterized and every one of its fragments is shaded. Afterwards the z-buffer decides which fragments survive. The fragments of the blue cube that are hidden behind the red cube were shaded for nothing.

### ★ Deferred rendering (slide 123)

- "Also referred to as **deferred shading**."
- "Deferred rendering **defers** the rendering later."
- "**First, we find the seeable fragments.**"
- "**Then, we render the color.**"

The picture: GEOMETRY → (MRT) → **G-BUFFER** → LIGHTING. The G-buffer is a set of screen-sized images, here **position, normals, albedo and specular**. MRT means multiple render targets: the geometry pass writes all of them at once. The lighting pass then reads the G-buffer and computes the colour once for each pixel.

```
FORWARD                                     DEFERRED

for each object:                            pass 1 (geometry): for each object:
    rasterize                                   rasterize
    for each fragment:                          z-test, and store position, normal, albedo,
        SHADE it with the lights                specular of the nearest fragment in the G-buffer
        z-test, keep the nearest                (no lighting yet)

                                            pass 2 (lighting): for each screen pixel:
                                                SHADE once, using the G-buffer and the lights

shading work ≈ all fragments × lights       shading work ≈ visible pixels × lights
(hidden fragments are shaded too)           (hidden fragments are never shaded)
```

### ★ Forward vs deferred: full comparison (slide 124)

"So, why choose one over the other?" The six bullets of the slide are the first six rows.

| | Forward | Deferred |
|---|---|---|
| Computation | "could be more expensive for computational power as **each fragment is shaded**" | Shades only the fragments that are seen |
| Memory | Needs only the colour and depth buffers | "more **memory intensive** as it requires more buffer" (the G-buffer) |
| Default in Unity | "By default, **Unity** uses forward rendering" | |
| Default in Unreal | | "By default, **Unreal** uses deferred rendering" |
| Many lights | Cost grows quickly, because hidden fragments are lit as well | "**better at handling more lighting**" |
| Transparent objects | Handled naturally | "**more difficult** to deal with transparent objects" |
| Order of work | Rasterize → shade → z-buffer | Rasterize → find visible fragments (G-buffer) → shade |
| Why transparency is hard *(extra)* | | The G-buffer keeps one surface per pixel, but a see-through pixel needs two or more |

The slide's drawing says the same thing: under "Forward" many stacked layers are all coloured; under "Deferred" only one flat front layer is coloured.

**Benefit of deferred in one sentence:** lighting is computed only for the fragments that end up visible, so no shading is wasted on hidden surfaces and scenes with many lights stay affordable.

---

## Part 18 — Nanite (slides 125–136)

> **In plain words.** This part explains Nanite, an Unreal feature. It keeps a hierarchy of triangle clusters made from the most detailed model. At run time each cluster picks the right level. The slides say Nanite is not LOD modelling and not tessellation.
>
> **Words in this part.** *Nanite* = Unreal's system that picks the right number of triangles. *cluster* = a small group of triangles. *hierarchy* = levels from fine to coarse, like a tree. *culling* = skipping things that cannot be seen. *frustum cull, occlusion cull* = skipping clusters outside the view, or hidden. *merge and simplify* = join clusters, then reduce their triangles. *error threshold* = the largest allowed visible difference. *fidelity* = how close the picture is to the real detail. *displacement maps* = textures that push vertices in and out.

"Nanite: an **Unreal** feature to optimize fidelity and speed." The slides borrow from the SIGGRAPH 2021 talk "Nanite: A Deep Dive". Slide 127 shows the Unreal editor with a rock surface painted in many small coloured patches. Each patch is one **cluster** of triangles.

The slides explain Nanite by saying what it is **not**:

| Slide | Question | Answer on the slide |
|---|---|---|
| 128 | "Is it LOD 3D Modeling?" | "No" |
| 129 | "Is it Tessellation?" | "The answer is no, btw. Because **tessellation can not hide details**" (tessellation only adds triangles to a coarse mesh; it cannot take detail away) |
| 130 | "Displacement Maps?" | "It can only 'tune' the mesh, can't do things like the right side. And there are other concerns" (the right side shows a chain with holes: pushing vertices in and out cannot make holes) |

How it works, slide by slide:

1. **Start from the most detailed model (slide 131, Quixel Megascans).** "They create/capture the most detail 3D model first." The photo shows a person scanning a real rock.
2. **The goal (slide 132).** "The whole point of nanite is to find the **correct number of triangles** to optimally represent the scene. Not more triangles the better, or less triangles the better. The correct number." The borrowed slide, "Triangle cluster culling", says: group triangles into clusters, build bounding data for each cluster, and cull clusters by their bounds (frustum cull, occlusion cull).
3. **Build a hierarchy (slides 133–134).** "Based on the cluster, create a hierarchy of triangles of different levels." "Create a hierarchy of clustered triangles." The borrowed "Build operations" slide: pick a group of N clusters, **merge and simplify** them, then **split** into N/2 clusters, keeping the outer boundary unchanged. Repeating this gives a tree-like graph: fine clusters at the bottom, coarse ones at the top. Because groups keep their boundary, neighbouring clusters at different levels still fit together without cracks.
4. **Choose the level at run time (slide 135).** "How can we find the correct number of triangles? **Compare different level, if 'estimated' error is over threshold, change 'resolution'.**" The borrowed "LOD selection" slide shows two versions of the same patch, 16 triangles and 8 triangles, with the same boundary; the choice is made from the error as it would appear on screen.

So each small part of an object picks its own level. The near side of a big rock can use fine clusters while its far side uses coarse ones, all inside one mesh.

### ★ LOD vs tessellation vs Nanite (slide 136)

| | What the artist provides | What happens |
|---|---|---|
| **LOD 3D modeling** | "Manually provide all LOD" | The engine swaps the whole mesh by distance |
| **Tessellation** | "Provide a coarse version, generate detail" | The GPU adds triangles to the coarse mesh |
| **Nanite** | "Provide the most detailed 3D model, generate a hierarchy of clustered triangles, which is used for localized LOD triangle clusters" | Detail is chosen cluster by cluster, automatically |

Memory hook: LOD = **many models by hand**. Tessellation = **coarse in, detail out**. Nanite = **detail in, right amount out**.

---

## Part 19 — Recap and references (slides 137–140)

> **In plain words.** This part is the lecturer's recap list. It tells you which topics can be examined. Use it as a checklist. The slide also gives two reference books.
>
> **Words in this part.** *recap* = a short summary of what was taught. *rendering pipeline* = the chain of steps from scene numbers to picture. *sprite sheet* = one image that holds many animation pictures. *IO* = reading and writing data. *references* = books or pages you can read for more.

The lecturer's own list of "We have learned…" (slide 138). Treat it as the list of what can be examined:

| Recap line | Where in this note |
|---|---|
| "What is rasterization" | Parts 1, 6 |
| "What is rendering pipeline with rasterization" | Parts 5–8 |
| "How to go from local space to screen space, and how to compute it" | The pipeline calculation section |
| "What is the cause of z-fighting" | Part 8 |
| "What is anti-aliasing, and what type there are" | Part 10 |
| "What is the purpose of LOD and Tessellation" | Part 16 |
| "The difference between texture, shader and material" | Part 13 |
| "Types of shader" | Parts 14, 16 (vertex, tessellation, geometry, fragment) |

The slide also carries one stray line about sprite sheets ("we store all the animation onto the same sprite sheet to reduce IO operation"), which belongs to the animation lecture.

References (slide 139): *Real-Time Rendering*, Fourth Edition, and Scratchapixel's "Rasterization: a Practical Implementation", which the slide marks "Must read!". Slide 140 is the closing slide.

---

## How this gets examined

### 1. The pipeline calculation (every paper, about 17 to 20 marks)

**The question.** A vertex v is given. It is transformed in a stated order (for example scale, rotate about an axis by some angle clockwise or counter-clockwise, move). A camera is rotated and then moved. You get the horizontal FOV, the near and far planes and the screen size. Compute the world space, view space, NDC and pixel coordinates, say whether the vertex is seeable, and say how to make it seeable without moving it.

**How to answer.** Follow the seven blocks of "The pipeline calculation, step by step" exactly, one labelled block per sub-question, with every matrix written out and the vector shown after each multiplication. Tutorial Q5 above is the model layout. The three real past-paper versions are worked in "2 - Past Papers Worked Solutions.md".

Skeleton to reproduce in the answer book:

```
Conventions: left-handed, column vectors, clockwise = +θ, counter-clockwise = −θ.
(a) World:  v_world = [last op] · … · [first op] · v            = ( , , )
(b) View:   C = T_c·R_c,  C⁻¹ = R_c⁻¹·T_c⁻¹,  v_view = C⁻¹·v_world = ( , , )
(c) NDC:    r = n·tan(HFOV/2) = …,  t = r/(W/H) = …
            P = [n/r 0 0 0; 0 n/t 0 0; 0 0 (f+n)/(f−n) −2fn/(f−n); 0 0 1 0]
            v_clip = P·v_view = ( , , , w),   v_NDC = v_clip / w = ( , , )
(d) Pixel:  p = ((x_NDC+1)/2·W, (y_NDC+1)/2·H) = ( , )
(e) Seeable? Compare each of x_NDC, y_NDC, z_NDC with −1 and 1. Conclusion + fix.
```

### 2. "What is the difference between object, world, view and NDC space?" or "Why do we distinguish local space from world space?" (2 marks)

**Model answer (the four spaces).**

- **Object (model, local) space**: coordinates measured from the object's own origin, as the artist modelled it. They do not change when the object is placed or moved in a scene.
- **World space**: coordinates measured from one global origin shared by every object, light and camera. v_world = W·v_local, where W is the object's world transform.
- **View space**: coordinates measured from the camera. The camera is at the origin looking along +z. v_view = C⁻¹·v_world, where C is the camera's world transform.
- **NDC space**: what is left after the projection matrix and the perspective division by w. The visible volume is a cube from −1 to 1 on x, y and z, the same for every camera and screen. It is used to decide visibility and is then stretched to pixels by the viewport transform.

**Model answer (why local vs world).** Local space stores a vertex relative to its own object (or parent), so a model is authored once and can be reused, moved, rotated and scaled just by changing a matrix, without touching its vertices; children also follow their parent automatically, as in a skeleton. World space puts every object into one global frame, which is needed to relate different objects, lights and the camera to each other. The world transform W = (parents' L)·…·(own L) converts between them.

### 3. "Name this rendering process. What is the other method taught in class? How do they differ?" (2 marks)

**Model answer.** The process (projecting the 3D vertices through world, view and NDC space onto the 2D screen and filling the pixels each triangle covers) is **rasterization**. The other method is **ray tracing**.

- Rasterization starts from the objects: each triangle is projected onto the screen and turned into fragments, and a z-buffer keeps the nearest one. It is fast, so it is used for **real-time** rendering in game engines such as Unity. Effects such as reflections, shadows and global illumination are not automatic and need extra techniques.
- Ray tracing starts from the pixels: a ray is sent from the camera through each pixel, the nearest hit is found, and further rays go toward the lights and reflections. It gives more realistic reflections and shadows but costs much more, so it is mainly used for **offline** rendering in tools such as Blender. The two can be mixed, as in Unreal's real-time ray tracing.

### 4. "What is the difference between forward and deferred rendering? What is the benefit of deferred rendering?" (1.5 marks)

**Model answer.** In **forward** rendering every object is rasterized and each of its fragments is shaded straight away; the z-buffer then keeps the nearest, so hidden fragments were shaded for nothing. In **deferred** rendering (deferred shading) the shading is postponed: a first pass finds the seeable fragments and stores their position, normal, albedo and specular data in a G-buffer; a second pass computes the lighting once for each visible pixel. **Benefit:** no shading is wasted on hidden fragments, so deferred rendering handles many lights much better. Its costs are more memory for the extra buffers and difficulty with transparent objects. Unity uses forward by default and Unreal uses deferred.

### 5. "Is the vertex seeable by the camera? If not, how can you make it seeable without moving its position?" (2 to 3 marks)

**Model answer (the method).** A vertex is seeable only if it lies inside the viewing frustum. After projection this means −w_clip ≤ x_clip, y_clip, z_clip ≤ w_clip, which after the perspective division is **−1 ≤ x_NDC, y_NDC, z_NDC ≤ 1**. I compare my three NDC values with this range. x outside means it is left or right of the screen, y outside means above or below, z outside means in front of the near plane or beyond the far plane. An equivalent check: the pixel must lie between 0 and W, and 0 and H, and z_view must lie between n and f.

**Model answer (the fix).** Because the position may not be moved, I change the camera's view instead:

- if x or y is out of range: **increase the field of view** so that the frustum is wider (r and t become larger and x_NDC, y_NDC shrink), or **rotate the camera** toward the vertex (rotating does not move it);
- if z_NDC > 1: **increase the far plane f**; if z_NDC < −1: **decrease the near plane n**;
- if the vertex is behind the camera (w_clip ≤ 0): rotate the camera to face it.

Give numbers when you can. Example from Q5: y_NDC = 2.9185 > 1, so the vertex is above the screen; raising the horizontal FOV from 90° to at least 2·atan(2.9185) = 142.2° brings y_NDC down to 1 or less.

### 6. "Why does the lighting of the generated cube look strange, and how do you fix it?" (asked in the procedural generation question; the answer is slide 93)

**Model answer.** Each vertex stores only one normal, and lighting is interpolated between vertex normals. If the cube is generated with 8 shared vertices, each corner's normal is the average of its three faces and points diagonally outward. The normal then changes smoothly across each flat face, so the faces show gradients and the edges look soft, like a rounded shape, instead of flat faces with sharp edges. (Missing or wrongly directed normals, or a wrong winding order, also give dark or inside-out faces.) **Fix:** do not share vertices between faces. Create 4 separate vertices for each face (24 for a cube) and give them that face's own normal; or recalculate the normals after building the mesh with separate vertices per face. This is what a Minecraft-style voxel mesh does.

```
8 shared vertices: normals diagonal           24 vertices: one normal per face

      \   |   /                                    ^         ^
       +-----+                                     |         |
       |     |    shading blends                   +---------+ -->
       |     |    across the faces                 |         |      each face evenly lit
       +-----+                                     +---------+ -->
      /       \
```

### 7. "Look at this screenshot and name four specific techniques the game probably uses, and where"

Generic answers are rejected, so name a technique and point at a place. This lecture gives you this vocabulary:

| What you see in the screenshot | Technique to name |
|---|---|
| Brick, rock or cloth that looks bumpy on a flat wall | Normal mapping (tangent-space normal map, TBN) |
| Soft bounced light and colour bleeding in a static room | Baked lightmap (global illumination) |
| A character that matches the room's lighting while moving | Light probes with spherical harmonics |
| Distant trees and buildings that look simpler | LOD meshes |
| Detailed terrain or rocks close to the camera | Tessellation with a displacement (height) map, or Nanite in Unreal |
| Shiny highlights on metal or wet ground | Blinn-Phong specular, or PBR materials (metallic, smoothness) |
| Flat colour bands and cartoon look | Toon shading (discretized lighting) |
| Smooth object edges with no staircase | Anti-aliasing (MSAA or FXAA) |
| Dozens of small lights at night | Deferred rendering |
| Grass blades or spikes generated on a surface | Geometry shader |

### 8. Not asked yet, but on the lecturer's recap list (likely MCQ or 1 to 2 mark shorts)

- **Cause of z-fighting.** Two surfaces have nearly the same depth, and the depth buffer has limited precision. Because z_NDC depends on 1/z, precision is worst far from the camera, so the depth test cannot decide which surface is in front and the result flickers. Reduce it by shrinking the distance between the near and far planes (push the near plane out) or by separating the surfaces.
- **Types of anti-aliasing.** SSAA renders a larger image and downsamples (best, most expensive). MSAA takes several samples per pixel and blends by coverage, C_final = (1/N)·ΣC_i (cheaper). FXAA detects edges in the finished image and blends them (cheapest).
- **Texture vs shader vs material.** A shader is the program that computes the appearance. A material is a shader with one set of parameter values. A texture is an image that can be one of those parameters.
- **Purpose of LOD and tessellation.** Both control how many triangles are drawn. LOD swaps to simpler pre-made meshes when the object is far away, to save work. Tessellation generates extra vertices on a coarse mesh when more detail is needed.
- **Types of shader.** Vertex shader (positions and data to interpolate), tessellation (optional, adds vertices), geometry shader (optional, makes new primitives), fragment or pixel shader (colour).

---

## Common mistakes

1. **Wrong sign of θ.** In the left-handed system, clockwise is +θ and counter-clockwise is −θ. Write the rule at the top of the answer.
2. **Matrices in reading order.** "Rotate, then move" is T·R, not R·T. The first operation sits next to the vector.
3. **Using T·R·S by habit.** Use the order the question states. T·R·S is only for "scale, rotate, move".
4. **Using C instead of C⁻¹** for view space, or inverting the parts without reversing their order. For C = T·R, C⁻¹ = R⁻¹·T⁻¹: subtract the camera position first, then rotate back.
5. **Flipping only half of the camera.** Both parts invert: offsets are negated **and** the angle changes sign.
6. **tan(FOV) instead of tan(FOV/2)**, or a calculator in radian mode.
7. **t = r × aspect.** With a horizontal FOV, t = r ÷ (W/H). With a vertical FOV it is the other way: r = t × (W/H).
8. **Forgetting the perspective division**, or dividing by z_clip. Divide by w_clip, which equals z_view.
9. **Using the OpenGL right-handed matrix** (with −1 in the bottom row). The exam uses the left-handed one with +1.
10. **Checking only x and y.** z_NDC must also be between −1 and 1.
11. **Calling a vertex seeable because a pixel number came out.** The formula gives a number even off-screen. Compare with the screen size.
12. **Proposing to move the vertex or the camera** when the question forbids it. Use FOV, near/far or camera rotation.
13. **Misplacing the minus sign in Ry.** It is at the bottom-left; Rx and Rz have it at the top-right of their 2×2 block.
14. **Rounding too early.** Keep 4 or more decimals until the final line.
15. **World-transform chain backwards.** Root on the left, the object's own transform on the right.
16. **Winding order swapped.** Unity clockwise, Unreal counter-clockwise.
17. **"The z-buffer sorts the objects."** It does not sort anything. It compares depth per fragment, so object order does not matter.
18. **Mixing up SSAA, MSAA and FXAA**, or Phong (R·V) and Blinn-Phong (N·H).
19. **"A normal map moves the surface."** It only changes the lighting normal. A displacement map moves vertices.
20. **"Deferred is simply better."** It needs more memory and struggles with transparency.
21. **"Nanite is tessellation" or "Nanite is LOD modelling".** The slides say no to both.
22. **A cube with 8 vertices.** It needs 24 so that each face has its own normals.

---

## Check yourself

**Questions**

1. (MCQ) In the left-handed system with the lecture's matrices, "rotate counter-clockwise by 30° about the x-axis" means: (A) θ = +30° (B) θ = −30° (C) θ = +60° (D) θ = +150°.
2. (MCQ) "Scale, then rotate, then translate" as one matrix is: (A) S·R·T (B) T·R·S (C) R·S·T (D) T·S·R.
3. (Calculation) Apply M = T(3, 0, −1)·Ry(90°)·S(2, 2, 2) to v = (1, 1, 0). Show each step.
4. (Short) Write the inverse of M = T(2, −1, 4)·Rx(30°)·S(2, 2, 2) as a product of three simple matrices.
5. (Calculation) A camera is rotated clockwise by 90° about the y-axis and then moved by (2, 0, 0). Find the view-space coordinate of the world point (2, 0, 5). Can the camera see it?
6. (Calculation) HFOV = 60°, n = 1, f = 100, screen 1280 × 720. A vertex has view-space coordinate (1, 0.5, 4). Find r, t, the clip coordinate, the NDC and the pixel. Is it seeable?
7. (Short) A vertex has NDC (0.3, −0.2, 1.4). Is it seeable? What single camera setting would you change?
8. (Short) You are given a vertical FOV instead of a horizontal one. How do you get r and t?
9. (MCQ) Which pair is correct? (A) Unity counter-clockwise, Unreal clockwise (B) both clockwise (C) Unity clockwise, Unreal counter-clockwise (D) both counter-clockwise.
10. (Short) Why does the z-buffer make the drawing order of objects irrelevant?
11. (Short) Two planes are 1 cm apart. They look fine near the camera but flicker far away. Explain, and give one way to reduce it.
12. (MCQ) Which anti-aliasing method works on the finished image by detecting edges and blending? (A) SSAA (B) MSAA (C) FXAA (D) Quincunx.
13. (Calculation) 4× MSAA. A blue fragment (0, 0, 1) covers 1 of the 4 samples; the rest stay black (0, 0, 0). Final pixel colour?
14. (Calculation) Lambert: N = (0, 0, 1), L = (0, 0.6, 0.8), k_d = (0.5, 0.5, 1), I = 2. Final colour?
15. (Short) What is the one difference between the Phong and the Blinn-Phong formula? Write the half-way vector.
16. (Short) Ten crates share one material and a gold statue has another. Both materials use the Standard shader. How many shaders and how many materials are there?
17. (Short) A script builds a cube from 8 vertices and 12 triangles. The lighting looks like a blurry ball. Why, and how many vertices should it use?
18. (Calculation) P_A = (0, 0), P_B = (8, 0), P_C = (0, 8) with UVs (0, 0), (1, 0), (0, 1). Find the barycentric coordinates and the UV of P = (4, 2).
19. (MCQ) Which statement about deferred rendering is true? (A) It uses less memory than forward (B) It shades every fragment before the depth test (C) It handles many lights better (D) It is Unity's default.
20. (Short) For LOD modelling, tessellation and Nanite, say what the artist must provide.

**Answers**

1. **(B)**. Left-handed: clockwise is +θ, counter-clockwise is −θ.
2. **(B)** T·R·S. The first operation (scale) is on the right, next to the vector.
3. S·v = (2, 2, 0). Ry(90°): x' = cos90·2 + sin90·0 = 0, y' = 2, z' = −sin90·2 + cos90·0 = −2, giving (0, 2, −2). T: (0 + 3, 2 + 0, −2 − 1) = **(3, 2, −3)**.
4. **M⁻¹ = S(0.5, 0.5, 0.5)·Rx(−30°)·T(−2, 1, −4)**. Invert each part and reverse the order.
5. θ = +90°. C = T(2, 0, 0)·Ry(90°), so C⁻¹ = Ry(−90°)·T(−2, 0, 0). T⁻¹·p = (0, 0, 5). Ry(−90°) has cos = 0, sin = −1: x' = 0·0 + (−1)·5 = −5, y' = 0, z' = −(−1)·0 + 0·5 = 0. **v_view = (−5, 0, 0)**. z_view = 0, so the point is exactly beside the camera (5 units to its left), not in front of it. w_clip = 0 and the point is **not seeable**. (Sense check: after the turn the camera looks along world +x, so a point at world +z is on its left.)
6. r = 1·tan(30°) = 0.5774. t = 0.5774 / (1280/720) = 0.3248. n/r = 1.7321, n/t = 3.0792, (f+n)/(f−n) = 101/99 = 1.0202, −2fn/(f−n) = −200/99 = −2.0202. Clip: x = 1.7321·1 = 1.7321, y = 3.0792·0.5 = 1.5396, z = 1.0202·4 − 2.0202 = 2.0606, w = 4. **NDC = (0.4330, 0.3849, 0.5152)**. Pixel = ((1.4330)/2·1280, (1.3849)/2·720) = **(917.1, 498.6)**. All three NDC values are within −1…1, so it is **seeable**.
7. Not seeable: z_NDC = 1.4 > 1, so it lies beyond the far plane. **Increase the far plane f** (x and y are fine, so the FOV is not the problem).
8. t = n·tan(VFOV/2), then r = t·(W/H).
9. **(C)**.
10. It works per fragment, not per object. For each pixel it remembers the nearest depth so far and keeps a new fragment only if it is closer. Whatever the order, the nearest fragment ends up stored.
11. z_NDC = (f+n)/(f−n) − 2fn/((f−n)·z) depends on 1/z, so depth precision is high near the camera and very low far away. Far away the two planes round to the same stored depth and the depth test cannot decide between them, which gives flicker (z-fighting). Reduce it by decreasing the distance between near and far, mainly by pushing the near plane out, or by moving the planes further apart.
12. **(C)** FXAA. (Quincunx is a sample pattern, not a method.)
13. C_final = ((0,0,1) + 3·(0,0,0)) / 4 = **(0, 0, 0.25)**.
14. L·N = 0·0 + 0.6·0 + 0.8·1 = 0.8. Colour = (0.5, 0.5, 1)·0.8·2 = **(0.8, 0.8, 1.6)** (the blue channel would be clamped to 1 on screen).
15. The specular term: Phong uses (R·V)ⁿ with the reflection vector R; Blinn-Phong uses (N·H)ⁿ with the half-way vector **H = (L + V)/‖L + V‖**.
16. **1 shader, 2 materials.** A material is a shader plus one set of parameters; how many objects use it does not matter.
17. With 8 shared vertices each corner has one averaged, diagonal normal, so lighting is interpolated smoothly across the flat faces. Use **24 vertices**: 4 per face, each with that face's normal.
18. Total area = ½·|8·8 − 0·0| = 32. Area(P, P_B, P_C) = ½·|(4, −2) × (−4, 6)| = ½·|24 − 8| = 8, so u = 0.25. Area(P, P_C, P_A) = ½·|(−4, 6) × (−4, −2)| = ½·|8 + 24| = 16, so v = 0.5. Area(P, P_A, P_B) = ½·|(−4, −2) × (4, −2)| = ½·|8 + 8| = 8, so w = 0.25. **(u, v, w) = (0.25, 0.5, 0.25)**. UV = 0.25·(0,0) + 0.5·(1,0) + 0.25·(0,1) = **(0.5, 0.25)**. Check: 0.5·(8,0) + 0.25·(0,8) = (4, 2).
19. **(C)**. It uses more memory (G-buffer), shades after finding the visible fragments, and is Unreal's default.
20. LOD modelling: all the LOD versions, made by hand (or auto-generated copies). Tessellation: a coarse mesh; detail is generated. Nanite: the most detailed model; a hierarchy of triangle clusters is generated and the right level is picked per cluster.

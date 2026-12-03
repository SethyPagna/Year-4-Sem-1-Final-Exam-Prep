# COMP4122 — Cheat Sheet

> Everything you must be able to write from memory, in exam order of importance. Details and worked examples are in the lecture notes. ★ = asked in a past paper.
> **This sheet is for revision, not for first learning.** Learn each topic first from the easy lesson at the top of its lecture note.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

---

## 1. Rendering pipeline calculation ★★★ (every year, 17 to 20 marks)

**Convention line to write first:** "Left-handed system (x right, y up, z forward). The given matrices rotate clockwise for +θ, so counter-clockwise uses −θ."

```
Clockwise by A°          →  θ = +A
Counter-clockwise by A°  →  θ = −A        cos(−A) = cos A,   sin(−A) = −sin A
```

```
S = | sx 0  0  0 |   T = | 1 0 0 tx |   Rx = | 1 0  0 0 |   Ry = |  c 0 s 0 |   Rz = | c −s 0 0 |
    | 0  sy 0  0 |       | 0 1 0 ty |        | 0 c −s 0 |        |  0 1 0 0 |        | s  c 0 0 |
    | 0  0  sz 0 |       | 0 0 1 tz |        | 0 s  c 0 |        | −s 0 c 0 |        | 0  0 1 0 |
    | 0  0  0  1 |       | 0 0 0 1  |        | 0 0  0 1 |        |  0 0 0 1 |        | 0  0 0 1 |
```

Applied to (x, y, z):

```
Rx: (x, c·y − s·z, s·y + c·z)     Ry: (c·x + s·z, y, −s·x + c·z)     Rz: (c·x − s·y, s·x + c·y, z)
```

| Step | Formula | Notes |
|---|---|---|
| 1 World | v_w = M·v | First operation on the **right**: "scale, move, rotate" → M = R·T·S. Apply one at a time to the vector |
| 2 View | v_e = C⁻¹·v_w, C = T_cam·R_cam | C⁻¹ = R_cam(−θ)·T_cam(−t): **subtract the camera position first, then rotate by −θ** |
| 3 Clip | r = n·tan(HFOV/2), t = r/(W/H) | x_c = (n/r)x_e, y_c = (n/t)y_e, z_c = (f+n)/(f−n)·z_e − 2fn/(f−n), **w_c = z_e** |
| 4 NDC | v_ndc = (x_c, y_c, z_c)/w_c | perspective division |
| 5 Pixel | p = ((x_ndc+1)/2·W, (y_ndc+1)/2·H) | viewport transform |
| 6 Seeable | −1 ≤ x_ndc, y_ndc, z_ndc ≤ 1 | in clip space: −w ≤ x, y, z ≤ w |

Vertical FOV instead: t = n·tan(VFOV/2), r = t·(W/H).

**Not seeable? Read the failing axis and fix without moving the vertex:**

| NDC result | Meaning | Fix |
|---|---|---|
| z < −1 | nearer than the near plane (z_e < n) | make n smaller than z_e ★ 2023-24 |
| z > 1 | beyond the far plane (z_e > f) | make f larger than z_e ★ 2024-25 |
| \|x\| > 1 | outside left/right | widen HFOV: tan(HFOV/2) ≥ \|x_e\|/z_e ★ 2025-26 |
| \|y\| > 1 | outside top/bottom | widen the FOV or change the aspect ratio: need t/n ≥ \|y_e\|/z_e |
| w = z_e ≤ 0 | behind the camera | rotate the camera to face it (FOV and planes cannot help) |

**Spaces ★:** object/local (relative to the model's own origin) → world (one global frame; W = L_parent···L_child) → view (relative to the camera, via the inverse camera matrix) → clip → NDC (cube −1..1 after perspective division) → screen (pixels).

**Inverses:** T⁻¹ negates the translation; S⁻¹ uses 1/s; R⁻¹ = Rᵀ = R(−θ); (A·B)⁻¹ = B⁻¹·A⁻¹. Unity: TRS, L = T·R·S; Euler order Z then X then Y (R = Ry·Rx·Rz).

---

## 2. Vector maths ★

```
|v| = √(x² + y² + z²)              unit vector  v̂ = v / |v|
a · b = ax·bx + ay·by + az·bz = |a||b|cos θ          cos θ = (a · b) / (|a||b|)
perpendicular  ⇔  a · b = 0
component of a along b = (a · b)/|b|        vector projection = ((a · b)/|b|²)·b
a × b = (ay·bz − az·by,  az·bx − ax·bz,  ax·by − ay·bx)        |a × b| = |a||b|sin θ
triangle normal = normalize((v1 − v0) × (v2 − v0))        triangle area = ½|(v1 − v0) × (v2 − v0)|
2D triangle area = ½|e1x·e2y − e1y·e2x|
```

Dot product sign: 1 same direction, 0 perpendicular, −1 opposite. **Enemy sees player** if dot(forward̂, toPlayer̂) > cos(half view angle) and the distance is within range. Matrix multiplication is **not commutative** (T·R ≠ R·T).

---

## 3. Animation and curves ★★

```
Lerp:  P(t) = (1 − t)·P0 + t·P1         t = elapsed / duration           ★
Blend shape:  D_i = P_i − N,    M = N + Σ w_i·D_i                         ★
Linear blend skinning:  p(t) = Σ w_i · B_i(t) · B_i⁻¹ · p
   B_i⁻¹ takes the rest-pose vertex into joint i's local space, B_i(t) brings it back posed, w_i = skin weight
Animation layer:  B_blended = (1 − α)·B_base + α·B_layer        (α = layer mask)
```

**Bezier curves** (order n has n + 1 control points):

```
Linear     B(t) = (1−t)P0 + tP1
Quadratic  B(t) = (1−t)²P0 + 2(1−t)t·P1 + t²P2                 B′(t) = 2(1−t)(P1−P0) + 2t(P2−P1)
Cubic      B(t) = (1−t)³P0 + 3(1−t)²t·P1 + 3(1−t)t²·P2 + t³P3   ★
           B′(t) = 3(1−t)²(P1−P0) + 6(1−t)t(P2−P1) + 3t²(P3−P2)
Bernstein  B(t) = Σ C(n,i)·(1−t)^(n−i)·t^i·P_i
End velocities of a cubic: 3(P1 − P0) and 3(P3 − P2).  Tangent = normalised velocity.
```

- **de Casteljau:** lerp neighbouring control points with the same t, repeat on the results until one point is left.
- One big curve is bad: every control point has global influence and the cost rises. Use a **spline** of cubic pieces. Quadratic pieces are too "pointy".
- **Continuity at a joint:** broken = C0 (positions meet); aligned = G1 (same tangent direction); mirrored = C1 (same velocity).
- **Hermite spline:** defined by end points and end velocities (P0, v0, P1, v1), so C1 is easy. **B-spline:** local control.
- **Length:** sample points, sum the distances. **Constant speed ★:** s = v·time → find s in the cumulative-length table → interpolate t → B(t).
- **Direction:** normalize(B(t + ε) − B(t)), ε = 0.001 ★.
- Deformation: grid (bilinear, sudden changes) → FFD / lattice (smooth, Bernstein) → cage-based (weights to cage vertices; MVC, harmonic coordinates).
- **FK:** joint angles → end position. **IK:** end position → joint angles (analytic for few joints, numeric for many). Two-link: cosine rule.
- Motion capture tracks reflective markers with infrared cameras (or AI pose estimation). **Motion matching:** search a motion database by features (feet positions and velocities, hip velocity, future trajectory) and blend to the best match.
- State machine picks the clip; **blend tree** blends clips in sync; **animation layer** blends part of the body.
- 12 principles (Disney, 1981): squash and stretch, anticipation, staging, straight ahead and pose to pose, follow through and overlapping action, slow in and slow out, arc, secondary action, timing, exaggeration, solid drawing, appeal.

**When to use ★:** blend shapes for faces, lip-sync, character editors; skeletal deformation for whole-body motion.

---

## 4. Procedural content generation ★★

**Road from a Bezier curve ★:** sample B(tᵢ) → tangent → **binormal = normal × tangent** (normal = up) → left/right vertices = B ± (w/2)·binormal → two triangles per quad (engine winding order) → normals = up → UV: u across (0..1), v = cumulative distance × ratio.

**Voxel cube:** 8 corners but **24 (or 36) mesh vertices** so every face has its own normal. Shared 8 vertices → averaged normals → the cube is lit like a ball ★. Mesh data = vertices, triangles (indices), UVs, normals.

**Texture atlas:** many tiles in one image to avoid extra texture loads. Tile (col, row) in an N×N atlas: uv = localUV/N + (col, row)/N.

**Noise:**

```
Bilinear:  R1 = (1−tx)·f(Q11) + tx·f(Q21);  R2 = (1−tx)·f(Q12) + tx·f(Q22);  P = (1−ty)·R1 + ty·R2
Value noise = random values on a grid + interpolation (blocky; smoothstep helps)
Perlin noise ★ = gradient noise: a random gradient vector at each grid vertex (2D, 3D, 4D)
value = amplitude · noise(frequency · coordinate + seed)

for i in 0..octaveCount-1:                    // layered (fractal) noise
    value += amp * PerlinNoise(x*freq + seed.x, z*freq + seed.y)
    amp  *= persistence                       // < 1: each octave smaller
    freq *= lacunarity                        // > 1: each octave finer
```

**Voxel chunk ★** (World → Chunks → Voxels):

```
rock = Noise(wx, wz, offset 0);  dirt = Noise(wx, wz, offset 100)
if      y <= rock:            AddVoxel(pos, "rock")
else if y <= rock + dirt:     AddVoxel(pos, "dirt")
else if y <= rock + dirt + 1: AddVoxel(pos, "grass")
else:                         air
```

**Smooth terrain ★:** for each grid vertex h = layeredNoise(x, z); move y = h·amplitude; colour by height band (sand < grass < rock < ice); recalculate normals.

**Trees ★:** a separate noise as a density mask, `noise > Random(0.75, 1)`, on grass only, random model, scale and rotation → natural clusters.

**Marching cubes:** each voxel corner has a density; corners inside/outside the surface index a lookup table of triangles; the exact surface point on an edge comes from inverse lerp to the isovalue. `density = −y + noise3D(pos) + …`. All corners the same sign → no triangles.

**Wave function collapse** (constraint solving): pick a cell, choose a state at random → update the possible states of neighbours (propagate while anything changes) → pick the cell with the **fewest** possible states → repeat until all are filled.

**Grammar:** `<Dungeon> := Entrance <Rooms> <Boss> <Treasure>`, `<Rooms> := <Room> | <Room> <Rooms>` … expand rules at random. Graph rewriting does the same on graphs; then randomise positions, relax with spring-like physics, place room models. Room filling: random, rule-based (centre, wall, door, corner, minimum distance), template. **L-systems** for vegetation. Hydraulic erosion simulates water particles.

**PCG vs AIGC:** PCG is an algorithm designed by a technical artist, can be interactive, runs on a PC. AIGC learns a data distribution and is more expensive. AIGC is not PCG.

---

## 5. Rotation ★★

- **Euler angles:** three angles applied in sequence (pitch = elevation, yaw = bearing, roll = bank). Human-readable, can exceed 180°, several triples give the same orientation.
- **Gimbal lock ★:** when the **middle** axis is at 90°, the first and last axes **align** and one degree of freedom is lost. Unity and Unreal show Euler angles, so they can lock, but store quaternions.
- **Civilian airplane ★:** pitch never nears 90°, so make pitch the middle axis: **z (inner), x (middle), y (outer)**.
- **Rotation about an arbitrary axis, matrices (7 steps):** T(−p) → rotate the line into a coordinate plane → rotate it onto a coordinate axis → rotate by θ → undo step 3 → undo step 2 → T(+p). `R = T(p)·Rz(α)·Ry(−β)·Rx(θ)·Ry(β)·Rz(−α)·T(−p)`.
- **With a quaternion (3 steps):** p′ = q(p − r_o)q\* + r_o.

```
q = w + xi + yj + zk = [w, r]        i² = j² = k² = ijk = −1
ij = k, jk = i, ki = j,   ji = −k, kj = −i, ik = −j            not commutative
(s1, v1)(s2, v2) = (s1·s2 − v1·v2,  s1·v2 + s2·v1 + v1 × v2)   same thing, faster by hand
From axis r (unit) and angle θ:  q = cos(θ/2) + sin(θ/2)(x i + y j + z k)     HALF angle ★
Conjugate q* = w − xi − yj − zk      |q| = √(w² + x² + y² + z²) = 1 for a rotation
Rotate a point:  p′ = q p q*,  p = (0, px, py, pz)           ★
Two rotations (A first, then B):  q = q_B·q_A,   (q_B q_A)* = q_A* q_B*
Identity (no rotation): 1 + 0i + 0j + 0k
```

**SLERP ★** (constant angular speed along the shortest path on the unit hypersphere):

```
cos θ = q_A · q_B = wA·wB + xA·xB + yA·yB + zA·zB        (dot product, not multiplication)
q_t = sin((1−t)θ)/sin θ · q_A + sin(tθ)/sin θ · q_B        t = time / duration
then p′ = q_t p q_t*
```

Slide example: q_A = 0.7071 + 0.7071j, q_B = 0.5 + 0.5i + 0.5j + 0.5k → θ = 45°, t = 0.5 → 0.6533 + 0.2706i + 0.6533j + 0.2706k.

| Euler angles | Quaternion |
|---|---|
| Human-readable | No gimbal lock |
| Can handle rotation over 180° | Each quaternion uniquely represents a rotation |
| Multiple Euler angles can represent the same thing | Smooth rotation and shortest path with SLERP; cannot handle rotation over 180° |

Lerping Euler angles treats the angles as independent scalars: the motion looks off and may go the long way (280° → 20°). Quaternions are converted to matrices for the GPU. **LookAt:** build the rotation from right, up, forward vectors (as columns); the classic LookAt is a view matrix (its transpose/inverse). **Axis between two directions:** r = F_A × F_B, cos θ = F_A·F_B.

---

## 6. Rays ★★

```
Ray:  r(t) = O + t·D      (D unit).  Camera ray: camCoord = (ndc.x·aspect·tan(vfov/2), ndc.y·tan(vfov/2), 1), normalised
```

Family: **ray casting** (shoot, check intersection) · **ray tracing** (shoot, bounce, repeat) · **ray marching** (shoot, march until finish).

**Ray-sphere ★** (centre C, radius R):

```
L = C − O
t_ca = L · D                 if t_ca < 0 → miss (pointing away)
d = √(|L|² − t_ca²)          if d > R    → miss (passes outside)
t_hc = √(R² − d²)
t0 = t_ca − t_hc,  t1 = t_ca + t_hc
P = O + t0·D                 N = (P − C)/|P − C|            colour = colour·(L_light · N)·I
```

**Reflection ★:** r = v − 2(v·n)n (unit vectors, v = incoming direction).

**Ray-AABB (slab method):** per axis t0 = (b_min − O)/D, t1 = (b_max − O)/D; swap if t0 > t1; t_enter = max of the t0s, t_exit = min of the t1s; **miss if t_x0 > t_y1 or t_y0 > t_x1** (i.e. t_enter > t_exit); extend to z the same way. **OBB:** transform the ray into the box's local space, then do the AABB test.

**Ray-triangle:** find the hit point p on the triangle's plane, then p is inside if it is on the inner side of all three edges: `((b−a)×(p−a))·n > 0`, `((c−b)×(p−b))·n > 0`, `((a−c)×(p−c))·n > 0` (slide 41 writes the point as o). Möller–Trumbore also gives where on the triangle. **BVH** cuts the number of tests.

**Whitted algorithm**, three cases: (1) opaque diffuse → shade with a lighting model + shadow rays to each light; (2) mirror → trace a reflection ray; (3) transparent → trace reflection and refraction rays. C_out = C_t·k_t + C_r·k_r, coefficients from the **Fresnel** equations (grazing angles look mirror-like). The recursion makes a **tree of rays**. Rendering equation: sum light from all directions on the hemisphere; too costly, so sample few rays and **denoise** (e.g. DLSS).

**Ray marching ★:** no intersection formulas; step along the ray and test each sample. Needed for things that are not simple geometry: **parallax mapping** (march against a height map; refine by lerp or binary search), **volumetric** clouds/light (accumulate density and colour per step), SDFs, screen-space reflection.

**SDF** (distance to the surface: > 0 outside, 0 on it, < 0 inside):

```
sphere:  SDF(x) = |x − c| − r
segment: n = clamp(((x − pA)·(pB − pA)) / |pB − pA|², 0, 1);   d = |x − (pA + n(pB − pA))| − r
union = min(A, B)     intersection = max(A, B)     subtraction = max(A, −B)
interpolation = (1−t)·A + t·B        smooth union = −k·log(exp(−A/k) + exp(−B/k))
```

**Sphere tracing:** step forward by the SDF value at the current point (the largest safe step); stop when it is nearly 0 (hit) or the distance is too large (miss). **SDF normal:** sample six nearby points (±x, ±y, ±z) and normalise the differences. Complex shapes: **bake** the SDF into a 3D texture. CSG = Boolean operations. Metaballs = SDF spheres smoothly merged. Unreal: mesh distance fields.

3D reconstruction: 3D scanning (point cloud → triangulation; structured light, laser) vs photogrammetry (many photos; features such as SIFT → match → optimise; COLMAP). NeRF = a network as the 3D function for volumetric rendering (slow); 3D Gaussian splatting = Gaussians coloured by spherical harmonics.

---

## 7. Rendering facts (Lecture 3)

- **Rasterization** projects triangles to pixels (real time). **Ray tracing** shoots rays (classically offline). They can be mixed ★.
- Triangles: index lists; **Unity clockwise, Unreal counter-clockwise** winding. Fragment = potential pixel; inside test = three **edge functions** positive.
- **Z-buffer:** per-pixel depth test, object order does not matter. **Z-fighting:** two surfaces at nearly the same depth; precision is best near the near plane, so it shows far away; mitigate by shrinking the near–far range (push the near plane out).
- **Anti-aliasing:** SSAA (render larger, downsample, expensive), MSAA (several samples per pixel, blend by coverage), FXAA (detect edges, blend).
- **Shading:** Lambert = k_d·(L·N)·I. Phong = ambient + diffuse + k_s·(R·V)ⁿ. Blinn-Phong uses H = normalize(L + V) and (N·H)ⁿ. PBR = Cook-Torrance microfacet BRDF. Toon = discretised lighting.
- **Lights:** directional (sun), point/spot (local), ambient (fake global).
- **Local illumination** = direct light only (cheap). **Global** = direct + indirect (realistic, costly). **Bake a lightmap** for static objects; **light probes with spherical harmonics** for moving objects.
- **Material** = shader + parameter values; a **texture** is a parameter. UV maps mesh to image. **Vertex shader** moves vertices and passes data; values are interpolated with **barycentric coordinates**; **fragment shader** outputs the colour.
- Maps: albedo (colour), **normal map** (fine normals, applied in **tangent space** with the TBN matrix), displacement/height (moves vertices), parallax (ray marched).
- **LOD** (hand-made copies) vs **tessellation** (generates vertices from a coarse mesh) vs **Nanite** (most detailed model → hierarchy of triangle clusters → the right number of triangles). Geometry shader: optional stage, primitives in → primitives out.
- **Forward ★:** shade every fragment, then depth test. **Deferred ★:** find visible fragments first (G-buffer), then shade. Deferred handles many lights better; uses more memory; transparency is harder. Unity default forward, Unreal deferred.
- OpenGL: right-handed, z backward. Graphics APIs: OpenGL, DirectX, Vulkan.

---

## 8. Shader and visual effects (Lecture 7) ★

```
Alpha blending:  c_out = α_s·c_s + (1 − α_s)·c_d
  background (0.1, 0.1, 0.9), object (0.9, 0.2, 0.1, α 0.6) → (0.58, 0.16, 0.42)
Porter-Duff, general:    α_o = α_A·F_A + α_B·F_B;   C_o = C_A·F_A + C_B·F_B     (A = new object, B = already drawn)
  "A over B":  α_o = α_A + α_B(1 − α_A);   C_o = (C_A·α_A + C_B·α_B(1 − α_A)) / α_o
  "A atop B":  α_o = α_B;                  C_o = (C_A·α_A·α_B + C_B·α_B(1 − α_A)) / α_B = C_A·α_A + C_B(1 − α_A)
Reinhard tone mapping:  C = C_hdr / (1 + C_hdr)        extended: C = C_hdr(1 + C_hdr/C_white²) / (1 + C_hdr)
```

Slide 7 prints the "A over B" colour with (1 − α_B); the standard operator, and the one consistent with its own alpha line, uses (1 − α_A). Plain alpha blending discards the transparency information; Porter-Duff keeps it (twelve classic operators).

- Transparency fights the z-buffer → sort and draw back to front; intersecting objects need **depth peeling** (peel the nearest layer each pass using the previous pass's depth, then composite back to front).
- **Depth texture ★:** `background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, uv))`; `my_z = clipPos.w`; `deltaDepth = background_z − my_z` → water fog, foam, soft particles.
- **Fog:** tint the colour by depth. **Grass:** move vertices in the vertex shader (sin of time and position).
- **Toon:** outline = second pass, vertices pushed along normals, faces flipped, black; lighting = discretised L·N.
- **Decal ★** (bullet holes): proxy cube; depth texture → world position of the surface behind → world-to-object into the cube's local space → use local xz as UV; discard outside the cube.
- **Triplanar:** sample the texture on three planes, weights = |normal| normalised to sum 1.
- **Fur:** shells, several passes pushed outward. **HDR** values above 1; **tone mapping** brings them to 0..1; **bloom** = glow around bright areas (post-process).
- **Reflection:** duplicate mirrored world → mirror camera to a render texture (expensive) → **reflection probe** (baked cubemap, static) → **screen-space reflection ★** (depth + normals, reflect, ray march against the depth buffer, reuse screen colour; only what is on screen).

---

## 9. Game design (Lectures 1, 4, 12) ★★

**MDA ★:** **Mechanics** (in-game components: data and algorithms, the rules) → **Dynamics** (run-time behaviour of mechanics acting on player input and each other) → **Aesthetics** (emotional responses evoked). Designer sees M→D→A, player feels A→D→M. Design backwards: pick the aesthetic, predict the dynamics, design the mechanics. Zelda BotW: weapons break (M) → may break mid-fight (D) → intense, challenging (A). Flower: control the wind → calm, relaxed.

**Seven problem-solving methods (case → fix):**

| Method | Case |
|---|---|
| Quick iterations | Diablo potion spam → weaker potions ✗ → auto-heal unless sensed ✗ → heal after 3 s ✗ → **enemies drop health globes** ✓ |
| Identify the constraints | Halo 3 sniper: keep range, damage, accuracy, headshots; change clip size, reload, zoom time, time between shots, max ammo |
| Double or cut in half | Civilization: halve the map (Sid Meier) |
| Flipping the design | Shovel Knight: reward for **skipping** a checkpoint |
| Solve the problem elsewhere | The Last of Us: upgrades moved from the UI to a workbench |
| Solve multiple problems at once | New Super Mario Bros. Wii: the bubble |
| Study player behaviours | Gears of War reload: last bullets do extra damage |

**Why we play:** natural funativity (fun = practising survival skills): physical, mental, social fun. **Maslow:** MMORPG → belonging; strategy → esteem; sandbox → self-actualisation. **Audiences:** hardcore vs casual; 80/20 rule. **Bartle:** Killer, Achiever, Socializer, Explorer. **Game vs film:** agency in a possibility space, plus **feedback** (short, mid, long term). No rules = no value structure.

**Process:** game design = deciding what a game should be; people lack perfect imagination → **prototype** and iterate (**spiral**, not waterfall). Throwaway (gameplay) vs evolutionary (technical); digital (close to final, slow) vs physical (fast, focuses on mechanics). **Verbs** = the actions; a minimum set avoids **feature creep**. **GDD:** design bible (definitive, but does not scale, nobody reads it), wiki (easy to update, hides relationships), **one-page** (concise, shows relationships; hard to detail).

**Theory (Lecture 12):**

- **GEQ** = game experience questionnaire (core, social presence, post-game, in-game modules).
- **Cognitive dissonance:** discomfort from conflicting beliefs; resolved by changing behaviour, changing belief, or rationalising. **Ludonarrative dissonance** (Clint Hocking, 2007): gameplay conflicts with story.
- **Risk aversion:** prefer a sure gain to a gamble with higher expected value. **Loss aversion:** a loss hurts more than an equal gain pleases; people gamble to avoid a sure loss (XCOM's viper). **Framing:** the same choice presented as gain or loss changes behaviour (WoW: "unrested −50%" hated, "rested +100%" loved; the same system flipped).
- **Immersion** = quality of the system; **presence** = the user's feeling of being there.
- **Flow:** skill matches challenge. Too hard → anxiety; too easy → boredom. Raise difficulty in waves: tense and release. Conditions include optimal challenge, focus, control; effects include lost sense of time.
- **Reinforcement:** rewards → more of the behaviour.
- **Information processing:** sensory memory (3–7 units, 0.5–3 s) → working memory (7–9 units, 5–15 s without rehearsal) → long-term. Attention is limited → attention map, nested tooltips. Five cognitive domains: planning and strategy; calculation and problem solving; concentration; speed and accuracy; remembering.
- **Choices:** meaningful = perceived consequences. **Convexity:** one → many → one. Good choices are weighted, orthogonal, tied to player goals.
- **Play equity:** the small rat must win about 30% of the time. Matchmaking by skill; the blue shell in kart games.
- History: Tennis for Two (1958); Space Invaders (1978), Pac-Man (1980); Atari VCS (1977); 1983 crash and the E.T. burial; Nintendo NES and the Seal of Quality; cartridge (fast, 64 MB, costly) vs disc (650 MB, about US$1); blue ocean strategy (Wii, DS); PS2 sold as a cheap DVD player.

**Screenshot question ★:** name four **specific** techniques and where: Bezier/spline roads, Perlin height-map terrain, skeletal animation + blend tree, blend-shape faces, IK feet, navmesh + A\*, behaviour tree/FSM, flocking, billboards and particles, skybox, normal maps, toon outline, decals, SSR water, depth fog, baked lightmaps, LOD, capsule colliders, cloth.

---

## 10. Game AI (Lecture 9)

- Game AI should **look intelligent and support gameplay**, be **designable** and affordable, not always win.
- **Sense → Think → Act.** Sensing: sight cone, hearing.
- **Rule-based:** if-then in priority order. **FSM:** states + transition conditions (gets cluttered). **Hierarchical FSM.** **Decision tree:** test attributes, leaf = action. **Behaviour tree:** **selector** (fallback; first child that succeeds), **sequence** (children in order), conditions, actions; modular. **Utility system:** score every task from needs × personality, pick the highest (or use scores as probabilities), as in The Sims.
- **Pathfinding** (map → cells → graph):

```
Dijkstra:  D(s) = 0, others ∞.  Take the unvisited node with the smallest D.  If it is the target, stop.
           For each neighbour b: D(b) = D(c) + e; keep the cheaper value.  Repeat.
A*:        same, but pick by F(b) = D(c) + e + H(b)     (g = D + e, h = heuristic)
Heuristic: Euclidean distance or Manhattan distance |dx| + |dy|
Lecture's grid: straight step = 10, diagonal step = 14, h = Manhattan × 10 (walls ignored),
                each cell shows f, g, h; on a tie in f take the most recently added cell.
```

Dijkstra: slower, always shortest. **A\*:** faster, shortest only if the heuristic never overestimates the real cost. Hierarchical pathfinding groups cells. **GOAP:** goal, actions with preconditions and effects, plan found by A\* over world states (backwards). **Navigation mesh:** convex walkable polygons; nodes = centres (or corners, edge midpoints); then **path smoothing** removes redundant points. Unity: NavMesh, NavMeshAgent, NavMeshObstacle, OffMeshLink. Big agents: test a larger shape. **Flow field:** flood fill (Dijkstra) outward from the target; every cell stores the direction to go.
- **Influence map:** I⁺ = all influence from my objects, I⁻ = from the opponent's. **Influence map** I_Δ = I⁺ − I⁻. **Tension map** T = I⁺ + I⁻. **Vulnerability map** = T − I_Δ (as the slide writes it). Uses: put vulnerable objects where my vulnerability is lowest; build defences where it is highest; send soldiers where tension is highest; expand where tension is lowest and I have a slight influence advantage.
- Reinforcement learning can train agents; LLMs are too costly per call.

---

## 11. Game physics (Lecture 10)

```
Kinematics (constant a):   v = v0 + a·Δt        Δp = v0·Δt + ½·a·Δt²        v² − v0² = 2·a·Δp
Projectile: horizontal ax = 0, Δx = vx·t;  vertical ay = −9.8, Δy = v0y·t − 4.9·t²
  Run off an 8 m platform at 10 m/s:  −8 = −4.9t² → t = 1.28 s → Δx = 12.8 m
  Launched at 30° up:  vx = 8.66, v0y = 5 → t = 1.89 s → Δx = 16.36 m
Dynamics:  F = m·a        spring F_s = −k·x        damping F_d = −c·v
Euler's method:  y(i+1) = y(i) + h·F(t_i)       (step h; error accumulates = error creep)
```

- Fix error creep with a smaller step: n sub-steps per frame, Δt = h/n. Unity: physics in **FixedUpdate()**.
- **Force** = push over time (gravity). **Impulse** = instant push in one frame (bullets). **Rigid body:** the whole object moves as one, represented by its centre of mass. Kinematics ignores mass and force; dynamics is the real physics.
- **Steering:** desired velocity − current velocity; pursue, evade, wander, obstacle avoidance, path following, queuing, weighted mix.
- **Collision shapes:** primitives (sphere, box, capsule), convex hull; split concave shapes into convex parts. **AABB** (axis-aligned, cheap, loose) vs **OBB** (oriented, tighter, costlier).

```
AABB overlap: on EVERY axis the intervals [b, e] overlap:  b_i ≤ e_j  and  b_j ≤ e_i
              separated on an axis when  e_i < b_j  or  e_j < b_i   (one separated axis → no collision)
Sphere-sphere: |c_A − c_B| ≤ r_A + r_B.   Contact point p on the line of centres with |p − c_A| / |p − c_B| = r_A / r_B  (not the midpoint)
Plane: n · (r − r0) = 0.    Sphere-plane: k = n · (c − r0);  k ≥ r → no contact;  k < r → contact, depth r − k, normal n
SAT: two convex shapes are separate ⇔ some axis exists on which their projections do not overlap (test the face normals)
```

- n objects → n(n−1)/2 pairs (20 objects = 190). **Broad phase:** cheap pruning with spatial structures (grid, **BVH**). **Narrow phase:** exact test. BVH top-down: global AABB → split along the longest axis into two halves → recurse.
- **Tunnelling:** a small or fast object passes through between two time steps. Naive: bigger object, slower, smaller time step. Better: **swept shapes** / continuous collision detection (may give false positives).
- **Fracture:** Voronoi cells (every point is nearest to its own seed; cells are convex, good for physics). Build via **Delaunay triangulation (Bowyer-Watson):** super triangle → add a seed → delete triangles whose circumcircle contains it → reconnect the hole to the seed → repeat → remove the super triangle. Voronoi vertices = circumcentres.
- **Compute shader:** GPU for general parallel work (particles, water).

---

## 12. Lecture 1 extras

Game elements: 3D models and textures, animation and rigging, terrain, billboards, skybox, UI, particle effects, lighting and shadow, colliders. Human factors: modeling, focus, empathy, imagination, motivation, judgement; deduction, subconscious, association. **Loop of interaction:** give continuous feedback (Swiffer vs dustpan). Tools: Blender/Maya (models), Unity/Unreal/Godot (engines); AI tools: "use but do not rely". Marking: project 45%, mid-term programming 10%, exam 45%.

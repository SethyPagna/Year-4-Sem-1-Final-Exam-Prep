# Lec 11 — Ray Tracing

> **Built from:** all 131 slides of "Lecture 11 - Ray Tracing.pdf" (text and pictures, including the Shadertoy code screenshots).
> **Exam weight:** very high. 2025-26 had a 10-mark long question from this lecture (ray-sphere intersection with a figure and the mathematical steps, 8 marks; ray tracing vs ray marching, 2 marks). 2023-24 had a 5-mark question (ray-sphere intersection, the hit point p, and how the ray reflects at p). The yearly rendering-pipeline question also asks for "the other rendering process" and its differences (rasterization vs ray tracing).

---

## The lecture in one minute

- There are two main ways to render: **rasterization** (project triangles onto pixels) and **ray tracing** (shoot a ray through every pixel and see what it hits). Ray tracing "is better at handling reflection".
- The **family of ray tracing** has three members: **ray casting** ("shoot ray, check for intersection"), **ray tracing as a method** ("shoot ray, bounce ray, repeat") and **ray marching** ("shoot ray, march until finish").
- A **ray** is `r(t) = o + t·d`: an origin, a unit direction, and a distance t. Every pixel gets its own direction: pixel → NDC → `camCoord = (NDC_x · aspectRatio · tan(α/2), NDC_y · tan(α/2), 1)` → normalise.
- ★ **Ray-sphere intersection** (the slides' geometric method): `L = C − O`, `t_ca = L·D`, `d = √(|L|² − t_ca²)`, `t_hc = √(radius² − d²)`, `t_0 = t_ca − t_hc`, `t_1 = t_ca + t_hc`, hit point `P = O + t_0·D`, normal `N = normalize(P − C)`.
- **Ray-box (AABB)**: per axis `t = (b − o)/d`, swap so t_0 ≤ t_1, miss when `t_x0 > t_y1` or `t_y0 > t_x1`. An **OBB** is the same test after moving the ray into the box's local space. **Ray-triangle**: three cross-product sign tests, or the Möller–Trumbore algorithm. A **BVH** cuts the number of tests.
- ★ **Reflection vector**: `r = v − 2(v·n)n`. **Shadow**: shoot a shadow ray from the hit point to the light. The **Whitted algorithm** handles three surface cases and builds a **tree of rays**. Reflected and refracted colours are mixed with `C_out = C_t·k_t + C_r·k_r`; the coefficients come from the **Fresnel equations**.
- Physically, light arrives from every direction of the hemisphere (the **rendering equation**). More sampled rays means less noise; **DLSS** denoises when few rays are used.
- ★ **Ray marching** "does not use ray-geometry intersection checking"; it walks "step by step to check if we hit something". On plain geometry "the result is worse", but it can "render something other than simply geometries": **parallax mapping** (height map) and **volumetric rendering** (clouds, light shafts).
- A **signed distance field (SDF)** gives, for any point, the distance to the nearest surface, negative inside. Sphere: `SDF(x) = |x − c| − r`. Combine shapes with **min** (union), **max** (intersection), **max(A, −B)** (subtraction). **Sphere tracing** marches by the SDF value. The normal is approximated by sampling six nearby points.
- **3D reconstruction** has two main approaches: **3D scanning** and **photogrammetry**. **NeRF** and **3D Gaussian splatting** are "for your interest only".

| Question the exam asks | Tool from this lecture |
|---|---|
| "Explain and illustrate how to check whether a ray hits a sphere, and where" (8 marks, 2025-26) | Part 4: the five-step geometric method and its figure |
| "Find the intersection point p and show how the ray is reflected" (5 marks, 2023-24) | Part 4 (hit point, normal) + Part 7.2 (reflection formula) |
| "Difference between ray tracing and ray marching" (2 marks, 2025-26) | Part 9.1 comparison table |
| "Name the other rendering process and the differences" | Part 1.2: rasterization vs ray tracing |
| "What is screen-space reflection and how does it work?" | Part 9.4: ray marching against the depth buffer (details in the Lec 07 note) |
| "How does the ray for a pixel get its direction?" | Part 3: NDC, aspect ratio, tan(α/2), normalise |
| "Does this ray hit this box?" | Part 5: slab test |
| "Why is there a shadow here / how do you get shadows with rays?" | Part 7.3: shadow ray |
| "Give the SDF of a sphere / combine two shapes" | Parts 11 and 12 |
| "Name four techniques in this screenshot" | Ray-traced reflection, volumetric lighting, volumetric cloud, parallax mapping, metaballs, photogrammetry assets |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Rasterization | one of the "two main approaches" (s. 5) | Project each triangle onto the screen and fill the pixels it covers. |
| Ray tracing | "We do not rasterize anything here. Instead, we shoot rays and see if they hit something" (s. 8) | For each pixel, follow a line of sight into the scene and find what it meets. |
| Ray | "origin O + distance t * direction D" (s. 12) | A half-line: a start point and a direction. |
| t | "distance t" (s. 12) | How far along the ray a point is. With a unit direction, t is a true distance. |
| Primary ray / view ray | labels on s. 5, 8, 9 | The first ray, from the camera through a pixel. |
| Shadow ray | label on s. 5, 8, 9 | A ray from a hit point towards a light, to test whether the light is blocked. |
| Ray casting | "Shoot ray, check for intersection" (s. 9) | One ray per pixel, no bounces. |
| Ray tracing (as a method) | "Shoot ray, bounce ray, repeat" (s. 9) | After a hit, spawn more rays (reflection, refraction, shadow). |
| Ray marching | "Shoot ray, march until finish" (s. 9) | Move along the ray in steps and test at each step. |
| Shadertoy | "Experiment Platform" (s. 10) | A website where a fragment shader runs once per pixel; the lecture's code runs there. |
| Raster space | "raster ((0, 0), (W, H))" (s. 13) | Pixel coordinates. |
| NDC space | "NDC space ((-1, -1), (1, 1))" (s. 13) | The screen rescaled so both axes run from −1 to 1. |
| Aspect ratio | "Image aspect ratio = 7/5" (s. 13) | Width divided by height. |
| FOV, VFOV | "Field of view determines how much we can see"; "vertical field of view" (s. 14) | The opening angle of the camera, here measured top to bottom. |
| camCoord | s. 15–17 | The point on the image plane (at z = 1) that the ray passes through, in camera space. |
| L | `L = C − O` (s. 20) | Vector from the ray origin to the sphere centre. |
| t_ca | `t_ca = L·D` (s. 20) | Distance along the ray to the point closest to the centre. |
| d | s. 21 | Shortest distance from the sphere centre to the ray. |
| t_hc | s. 22 | Half the length of the chord the ray cuts through the sphere. |
| t_0, t_1 | s. 22 | Distances to the entry point and the exit point. |
| Normal N | "N = ‖P − C‖" (s. 24) | Unit vector pointing straight out of the surface at the hit point. |
| AABB | "axis-aligned bounding cube, or AABB" (s. 36) | A box whose faces are parallel to the axes, stored as B_min and B_max. |
| OBB | "oriented bounding box" (s. 38) | A rotated box. |
| Möller–Trumbore | s. 42 | A fast ray-triangle test that also says where on the triangle the hit is. |
| BVH | "bounding volume hierarchy (BVH) to reduce the number of checking" (s. 43) | A tree of boxes. If a ray misses a box, skip everything inside it. |
| Reflection vector | `r = v − 2(v·n)n` (s. 48) | The direction a ray leaves a mirror. |
| Whitted algorithm | "defines the rules for the generation of rays and coloring of pixels" (s. 50) | The classic recursive ray tracer: diffuse, mirror and transparent cases. |
| Refraction / transmission ray | "transmitted beam" (s. 54) | The ray that passes into a transparent object, bent at the surface. |
| Tree of rays | "the recursive nature of ray tracing will create a tree of rays" (s. 52) | Each hit can spawn two more rays, so rays branch like a tree. |
| Fresnel equations | "produce the reflection and transmission coefficient based on the angle of incidence" (s. 54) | Physics that says how much light reflects and how much passes through. |
| Microgeometry | s. 57 | Tiny bumps on a surface, too small to see, that decide how shiny it looks. |
| Specular / diffuse | s. 60 | Specular = mirror-like bounce in one direction. Diffuse = scattered in all directions. |
| Rendering equation | s. 61 | Outgoing light = emitted light + sum of incoming light from the whole hemisphere. |
| spp | "16 spp", "512 spp" (s. 62) | Samples (rays) per pixel. |
| DLSS | "denoising solution like DLSS" (s. 63) | Nvidia's neural network that cleans up and upscales a noisy image. |
| Parallax mapping | "relies on ray marching"; "use a height map to find where the intersection is" (s. 67–68) | Makes a flat surface look bumpy by marching the view ray through a height map. |
| Volumetric rendering | "Particles instead of triangles" (s. 70) | Rendering fog, cloud or smoke by adding up density along the ray. |
| SDF | "a field (2D, 3D, …) where each point is representing a distance to a surface" (s. 76) | A function: give it a point, it returns the distance to the nearest surface (negative inside). |
| CSG | "Constructive Solid Geometry … Consists of Boolean operations" (s. 92; the slide title abbreviates it "CSD") | Building shapes by union, intersection and subtraction. |
| Sphere tracing | "we use sphere tracing to move in a SDF field" (s. 100) | Ray marching where each step length is the SDF value. |
| Metaball | "SDF spheres to represent something" (s. 106) | Blobs that merge smoothly when close. |
| Mesh Distance Field | Unreal feature (s. 109) | A baked SDF of a mesh, used for collision and shadowing. |
| Point cloud | "Use sensor to capture point cloud" (s. 114) | A set of 3D points measured on a real object. |
| Photogrammetry | "Take a lot of pictures to provide different angles" (s. 116) | Rebuilding 3D shape from many photos. |
| NeRF | "use a network as the sampling 3D function" (s. 121) | A neural network that stores a scene as density and colour. |
| 3D Gaussian splatting | "A recent advancement in neural rendering" (s. 125) | A scene stored as many fuzzy coloured 3D blobs. |

---

## Part 1 — Why ray tracing (slides 1–6)

### 1.1 The opening screenshots (slides 2–4)

Slide 2 asks "Why we need ray tracing?". Slides 3 and 4 are titled "Analysis" and show two game screenshots with no text: a bright stylised scene with a character running through a sunlit golden field, and a dark forest where sunlight breaks through fog in visible shafts around a silhouetted man. The point to take away: the look of a game depends on how light behaves (glow, soft shadow, reflection, light shafts through fog), and the rest of the lecture is about ways to compute that with rays.

### 1.2 ★ Rasterization vs ray tracing (slides 5–6)

Slide 5, "Rendering: Two main approaches", shows two pictures.

- **Rasterization picture:** a triangle in the world is projected onto the pixel grid. The pixels the projected triangle covers are filled.
- **Ray tracing picture:** a camera, an image grid, a **view ray** from the camera through a pixel to an object, and a **shadow ray** from the hit point to the light source.

Slide 6: "Recall that ray tracing is better at handling reflection". The picture (from the Unreal Engine documentation) is one shiny object split down the middle. The left half is labelled "Screen Space Reflections", the right half "Ray Traced Reflections". The ray-traced half shows objects in the reflection that the screen-space half cannot show, because screen-space reflection can only reuse what is already on screen.

```
 RASTERIZATION (object order)                RAY TRACING (image order)

   for each triangle:                          for each pixel:
     project it to the screen                    shoot a ray into the scene
     fill the pixels it covers                   find the nearest thing it hits
     (z-buffer keeps the nearest)                bounce / shadow rays, then shade

      triangle ----> pixels                       pixel ----> ray ----> objects
```

| | Rasterization | Ray tracing |
|---|---|---|
| Basic question | "Which pixels does this triangle cover?" | "What does the ray through this pixel hit?" |
| Slide wording | the left picture on s. 5 | "We do not rasterize anything here. Instead, we shoot rays and see if they hit something" (s. 8) |
| Reflection, refraction, shadows | Need extra tricks (shadow maps, reflection probes, screen-space reflection) | Come naturally by shooting more rays; "better at handling reflection" (s. 6) |
| Cost | Fast; what GPUs were built for (extra, beyond the slides) | Expensive: each ray must be tested against the scene, so a BVH is needed (s. 43), and few samples give noise (s. 62) |
| Visibility | z-buffer (extra, beyond the slides) | Nearest intersection along the ray |

Where games use it: almost every game rasterizes. Ray tracing is added for reflections, shadows and global lighting on hardware that supports it, and many effects in a rasterized game (screen-space reflection, parallax mapping, volumetric fog) are small ray marchers inside a shader.

---

## Part 2 — The ray-tracing family and what a ray is (slides 7–12)

### 2.1 Shooting rays (slide 8)

Slide 8's picture: a camera with its pixel grid, a **primary ray** going from the camera through one pixel to a sphere, and a **shadow ray** going from the hit point to the sun. The two captions are the definition of ray tracing for this course:

> "We do not rasterize anything here" / "Instead, we shoot rays and see if they hit something"

### 2.2 ★ The family of ray tracing (slide 9)

| Member | Slide caption | Picture on the slide | What it gives |
|---|---|---|---|
| **Ray casting** | "Shoot ray, check for intersection" | Primary ray hits a flat-coloured sphere | Visibility only: which object each pixel sees |
| **Ray tracing (as a method)** | "Shoot ray, bounce ray, repeat" | Primary ray hits a shaded sphere, then a shadow ray goes to the sun | Reflection, refraction, shadows |
| **Ray marching** | "Shoot ray, march until finish" | Dots along the primary ray and along the shadow ray | Things that have no simple intersection formula: volumes, height maps, SDFs |

```
 RAY CASTING                    RAY TRACING                     RAY MARCHING

                                   * sun                           * sun
                                    \                               o
                                     \  shadow ray                   o
   (    )<----------- cam       (    )<----------- cam          (    )o---o---o---o--- cam
   sphere  primary ray          sphere  primary ray             sphere  steps along the ray

   hit or no hit                hit, then more rays             step, test, step, test ...
```

Memory hook: **C-T-M = Check, Then bounce, or March.** Casting checks once. Tracing bounces. Marching walks.

### 2.3 Shadertoy and the first goal (slides 10–11)

Slide 10 names the "Experiment Platform: Shadertoy". Shadertoy runs a function `mainImage(out vec4 fragColor, in vec2 fragCoord)` once for every pixel. `fragCoord` is the pixel position and `fragColor` is the colour you return. All code in this lecture is that one function.

Slide 11: "Our goal: Shoot a ray and intersection with a sphere" and "We will start with implementing ray casting".

### 2.4 ★ Defining a ray (slide 12)

A ray needs a formula so that "a point somewhere along the line of sight" can be computed.

> "We can define a ray as origin **O** + distance **t** * direction **D**"

```
P = O + t·D            (slide form)
r(t) = o + t·d         ("The following notation is very common")
```

- `O` (or `o`): the **origin**, the point the ray starts from. For camera rays it is the camera position.
- `D` (or `d`): the **direction**, a **normalized** (length 1) vector. The slide's picture labels it "ray direction D (normalized)".
- `t`: a number ≥ 0, the **distance** travelled from O. Because |D| = 1, t is measured in world units.
- `P` (or `r(t)`): "a point along the ray".

```
      O                                  P = O + t·D
      o=====>-----------------------------•------------------->
        D (length 1)
      |<---------------- t ---------------->|
```

Two more captions on the slide: "All our rays has the same origin **O**" and "But each pixel has a different direction **D** for its ray."

**Worked example.** O = (1, 2, 0), D = (0, 0.6, 0.8), t = 5.

```
|D| = √(0² + 0.6² + 0.8²) = √1 = 1        (unit, good)
P = O + t·D = (1, 2, 0) + 5·(0, 0.6, 0.8) = (1, 2 + 3, 0 + 4) = (1, 5, 4)
```

A negative t would give a point behind the origin. A ray only goes forward, so hits with t < 0 are rejected.

---

## Part 3 — One ray per pixel: NDC, field of view, camera ray (slides 13–18)

The problem: a pixel is a pair of integers such as (720, 405). The ray needs a 3D direction. Three small steps convert one to the other.

### 3.1 Raster space to NDC space (slide 13)

> "Convert from raster ((0, 0), (W, H)) to NDC space ((-1, -1), (1, 1))"

Divide by the resolution to get 0…1, then stretch to −1…1:

```
uv  = pixel / (W, H)          each component in 0 … 1
NDC = uv · 2 − 1              each component in −1 … 1
```

The slide's picture maps raster point (4.5, 2.5) on a 6 × 6 grid to NDC (0.5, 0.16). Check: x = 4.5/6·2 − 1 = 0.5. In that picture the raster y axis points down, so y is flipped: y = 1 − 2.5/6·2 = 0.1667. In Shadertoy `fragCoord` already has y pointing up, so the code needs no flip.

> "Consider aspect ratio to morph the NDC to consider the vertical and horizontal difference"

NDC is a square (2 units by 2 units), but the screen is a rectangle. The slide's picture uses an image of 7 × 5 pixels. If both sides span 2 units, each pixel is a non-square rectangle and the picture would be stretched. Multiply x by the **aspect ratio** 7/5, so the width becomes 2·7/5 = 2.8 units and the pixels are square.

### 3.2 Field of view (slide 14)

> "Field of view determines how much we can see" / "This is a VFOV (vertical field of view)"

The slide shows the same scene at FOV 60, 90 and 120: the larger the angle, the more of the world fits on screen (and the smaller each object looks). The side-view diagram puts the camera at the origin and the **image plane** one unit in front of it. The top of the image is at height tan(α/2), where α is the full vertical angle.

### 3.3 ★ Getting the ray from the FOV (slides 15–17)

```
camCoord_y = NDC_y · tan(α/2)                        (slide 15)
camCoord_x = NDC_x · aspectRatio · tan(α/2)          (slide 15, "For x-component")
camCoord   = (camCoord_x, camCoord_y, 1)             (slide 17)
camRayDir  = camCoord / |camCoord|                   (slide 17)
```

- `α`: the vertical field of view.
- `NDC_x`, `NDC_y`: the pixel in −1…1.
- `aspectRatio`: W / H.
- `camCoord`: the point on the image plane, which sits at z = 1 in front of the camera. z forward is the left-handed, Unity-style convention.
- `camRayDir`: that point turned into a unit direction. Since the camera is at the origin, the direction to a point is the point itself, normalised.

Why tan(α/2): look at the camera from the side. The top edge of the screen (NDC_y = 1) is seen at angle α/2 above the forward axis. At distance 1, its height is tan(α/2). Any other pixel is at the fraction NDC_y of that height.

```
        y ^                              image plane (screen) at z = 1
          |                             |
          |                          .--+  NDC_y = +1    height = tan(α/2)
          |                      .--'   |
          |                  .--'       |
          |              .--'   ray  .--*  this pixel:   height = NDC_y · tan(α/2)
          |          .--'      .----'   |
          |      .--'    .----'         |
          |  .--' .-----'  ) α/2        |
        O +-----------------------------+--------------------> z (forward)
          |  '--.                       |
          |      '--.                   |
          |          '--.               |
          |              '--.           |
          |                  '--.       |
          |                      '--.   |
          |                          '--+  NDC_y = −1
          |<------ camCoord_z = 1 ----->|
```

Slide 16 ("For your interest") derives the same formula with similar triangles and ends at `camCoord_y = NDC_y · tan(α/2)` after setting NDC′_y = 1 and camCoord_z = 1. Low priority.

**Worked example.** Screen 960 × 540, vertical FOV 90°, pixel (720, 405).

```
uv          = (720/960, 405/540) = (0.75, 0.75)
NDC         = uv·2 − 1 = (0.5, 0.5)
aspectRatio = 960/540 = 1.7778
tan(α/2)    = tan(45°) = 1
camCoord    = (0.5 · 1.7778 · 1,  0.5 · 1,  1) = (0.8889, 0.5, 1)
|camCoord|  = √(0.8889² + 0.5² + 1²) = √2.0401 = 1.4283
camRayDir   = (0.8889, 0.5, 1) / 1.4283 = (0.6223, 0.3501, 0.7001)
```

The centre pixel (480, 270) gives NDC (0, 0), camCoord (0, 0, 1) and direction (0, 0, 1): straight ahead.

### 3.4 The code (slide 18)

```glsl
void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    // Normalized device coordinates (from -1 to 1)
    vec2 uv = fragCoord/iResolution.xy;
    vec2 ndc = uv * 2. - 1.;

    float aspRt = iResolution.x / iResolution.y;
    float vfov = radians(90.);

    vec3 camCoord = vec3(ndc.x * aspRt * tan(vfov * 0.5),
                         ndc.y * tan(vfov * 0.5), 1);
    camCoord = normalize(camCoord);

    vec3 col = camCoord;
    fragColor = vec4(col,1.0);     // Output to screen
}
```

> "To remind ourselves the existence of the ray, we use ray normal for color"

The colour of each pixel is its ray direction: x → red, y → green, z → blue. That is why the slide's picture is reddish on the right (large x), greenish at the top (large y), blue in the middle (mostly z) and dark at the bottom left (negative x and y clamp to 0).

Pseudo-code for the whole of Part 3:

```
function CameraRay(pixel, W, H, vfov):
    uv  = pixel / (W, H)
    ndc = uv * 2 - 1
    x   = ndc.x * (W / H) * tan(vfov / 2)
    y   = ndc.y * tan(vfov / 2)
    return Ray(origin = (0,0,0), direction = normalize((x, y, 1)))
```

Where games use it: the same computation turns a mouse click into a world ray (Unity's `Camera.ScreenPointToRay`) for picking units, aiming and placing objects.

---

## Part 4 — ★★ Ray-sphere intersection (slides 19–25)

This Part is the 8-mark question. The slides use the **geometric method** only (project onto the ray, then two right-angled triangles). They do not show the quadratic-equation method, so the answer should follow the geometric steps below.

### 4.1 The sphere (slide 19)

> "A sphere has a center **C** and a radius" / "We now need to figure out how to intersect with it"

A point X is on the sphere when its distance to C equals the radius: |X − C| = radius.

### 4.2 The figure to draw

```
                                         ***********
                                      ****         ****
                                    ***               ***
                                   **                   **
                                  **                     **
                                  *                       *
                                  * . . . . . C           *
                    L   . . . . . *         / |           *
               . . . .            ** rad  /   | d        **
        . . .                      **  /     _|         **
   o==>------------------------------X--------M--------X------------------>  ray
   O  D                           P0  ****         ****  P1
                                         ***********
                                     |<-t_hc->|<-t_hc->|
   |<------------- t_0 ------------->|
   |<----------------- t_ca ----------------->|
   |<---------------------- t_1 ---------------------->|
```

- `O`, `D`: ray origin and unit direction.
- `C`, `rad`: sphere centre and radius.
- `L`: the vector from O to C (dotted).
- `M`: the point on the ray closest to C. The line C–M meets the ray at a right angle.
- `d`: the length of C–M.
- `P0`, `P1`: where the ray enters and leaves the sphere.

### 4.3 Step 1: is the ray looking towards the sphere? (slide 20)

> "First, we tell if the ray is looking at the general direction of the sphere"

```
L    = C − O
t_ca = L · D
if (t_ca < 0)  →  no intersection, because the ray is pointing at an opposite direction
```

Why it works: the dot product of L with a **unit** vector D is the length of L's shadow on the ray (the projection). So t_ca is the distance from O to M. If it is negative, the centre is behind the origin.

### 4.4 Step 2: does the ray pass close enough? (slide 21)

> "Then, we tell whether the ray has intersected with the sphere with **d**"

Triangle O–M–C has a right angle at M. Its sides are t_ca (along the ray), d (from M to C) and |L| (the hypotenuse). Pythagoras:

```
d² + t_ca² = |L|²
d = √(|L|² − t_ca²)
if (d > radius)  →  no intersection, because the ray is outside of the radius
```

### 4.5 Step 3: where does it hit? (slide 22)

> "Finally, we can calculate where we hit the sphere with this"

Triangle P0–M–C also has a right angle at M. Its hypotenuse is a radius (C to P0), and its sides are d and t_hc:

```
d² + t_hc² = radius²
t_hc = √(radius² − d²)
t_0  = t_ca − t_hc          (entry: the near hit)
t_1  = t_ca + t_hc          (exit: the far hit)
```

The hit point is found by putting t_0 back into the ray (slide 25 code: `P_0 = rayOri + rayDir * t_0`):

```
P = O + t_0 · D
```

### 4.6 The cases

| Condition | Meaning | Result |
|---|---|---|
| t_ca < 0 | Centre is behind the origin | Miss (slide 20) |
| d > radius | The ray passes beside the sphere | Miss (slide 21) |
| d = radius | t_hc = 0, so t_0 = t_1 = t_ca | Tangent: the ray touches at one point |
| d < radius | t_hc > 0, so t_0 < t_1 | Two hits; the visible one is the smaller positive t |
| Origin inside the sphere (length of L < radius) | t_0 < 0 < t_1 | The hit in front is t_1 (extra, beyond the slides) |

(extra, beyond the slides) The slide's early exit `t_ca < 0` is correct when the origin is outside the sphere. If the origin is inside the sphere and the centre is behind it, t_ca is negative but the ray still hits the inside wall at t_1. A robust version rejects only when `t_ca < 0` **and** `|L| > radius`, then picks the smallest non-negative of t_0 and t_1.

### 4.7 Worked example

O = (0, 0, 0), D = (0, 0, 1), C = (0, 1, 5), radius = 2.

```
L     = C − O = (0, 1, 5)
t_ca  = L·D = 0·0 + 1·0 + 5·1 = 5               5 ≥ 0, keep going
|L|²  = 0² + 1² + 5² = 26
d     = √(26 − 5²) = √1 = 1                     1 ≤ 2, the ray hits
t_hc  = √(2² − 1²) = √3 = 1.7321
t_0   = 5 − 1.7321 = 3.2679
t_1   = 5 + 1.7321 = 6.7321
P     = O + t_0·D = (0, 0, 3.2679)
check : |P − C| = |(0, −1, −1.7321)| = √(1 + 3) = 2 = radius   ✓
```

### 4.8 (extra, beyond the slides) The quadratic method as a cross-check

Put the ray into the sphere equation: |O + tD − C|² = radius². With L = C − O and |D| = 1 this becomes

```
t² − 2(L·D)t + (|L|² − radius²) = 0
t = (L·D) ± √((L·D)² − |L|² + radius²) = t_ca ± √(radius² − d²) = t_ca ± t_hc
```

It is the same answer. The discriminant radius² − d² is negative for a miss, zero for a tangent and positive for two hits. For the example above the roots are 3.2679 and 6.7321. The lecture emphasises the geometric method; use the quadratic only as a check.

### 4.9 The code (slide 23)

```glsl
bool sphereIntersect(vec3 center, float radius, vec3 rayOri, vec3 rayDir){
    vec3 L = center - rayOri;
    float t_ca = dot(L, rayDir);

    if(t_ca < 0.) return false; // ray not pointing at the sphere

    float L_mag = length(L);
    float d = sqrt(L_mag * L_mag - t_ca * t_ca);

    if(d > radius) return false; // ray not pointing at the sphere

    float t_hc = sqrt(radius * radius - d * d);
    float t_0 = t_ca - t_hc;

    return true;
}
```

In `mainImage` the slide calls `sphereIntersect(vec3(2.5, 0.7, 5.), 1., rayOri, rayDir)` with `rayOri = vec3(0, 0, 0)`. A hit paints the pixel white (`col = vec3(1, 1, 1)`); a miss shows the ray-direction colour. The picture is a flat white disc: ray casting tells you **that** you hit, with no shading yet.

### 4.10 The normal at the hit point and simple lighting (slides 24–25)

To shade the sphere (and later to reflect the ray) you need the **normal**: the unit vector pointing straight out of the surface. On a sphere it points from the centre through the hit point.

```
N = ‖P − C‖                       slide 24's notation; it means normalize(P − C)
N = (P − C) / |P − C| = (P − C) / radius
```

Slide 25's code confirms it: `hitNor = normalize(hitPt - center);`.

Then a simple diffuse light (slide 24):

```
L · N = cos(θ)
final color = color · (L · N) · I
```

- `L` here is the unit direction **from the surface to the light** (a different L from the one in the intersection test).
- `θ` is the angle between the normal and the light direction.
- `I` is the light intensity.

A surface facing the light (θ = 0) gets full brightness; a surface edge-on (θ = 90°) gets none. Slide 25's code stores the direction the light travels, `dirLight = normalize(vec3(0.2, -1, 0.3))`, so it flips it: `intensity = dot(-dirLight, hitNor); col = vec3(1, 1, 1) * intensity;`. The picture is now a sphere that is bright on top and dark below.

**Worked example (continuing 4.7).**

```
N = (P − C)/radius = ((0, 0, 3.2679) − (0, 1, 5)) / 2 = (0, −1, −1.7321)/2 = (0, −0.5, −0.8660)
light shining along +z, so direction to the light = (0, 0, −1)
L·N = 0·0 + 0·(−0.5) + (−1)(−0.8660) = 0.8660
final color = white · 0.8660 · 1 = (0.866, 0.866, 0.866)
```

### 4.11 Pseudo-code

```
function RaySphere(O, D, C, radius):          // D must be unit length
    L    = C - O
    t_ca = dot(L, D)
    if t_ca < 0:        return MISS           // sphere behind the ray
    d2   = dot(L, L) - t_ca * t_ca            // d squared
    if d2 > radius^2:   return MISS           // passes beside the sphere
    t_hc = sqrt(radius^2 - d2)
    t_0  = t_ca - t_hc
    t_1  = t_ca + t_hc
    P    = O + t_0 * D
    N    = (P - C) / radius
    return HIT(t_0, P, N)
```

Where games use it: bullet and line-of-sight tests against sphere colliders, picking, bounding spheres that quickly reject objects before a costly triangle test, and every "ray-traced spheres" demo.

---

## Part 5 — Ray-box intersection: square, AABB, OBB (slides 26–38)

Section title: "Ray-Cube Intersection — How to find the intersection".

### 5.1 Recall: line intersection (slide 27)

> "We know that a line is: y = mx + b"

The slide's red line is y = (1)x + (−1) = x − 1. Its intersection with the horizontal line y = 2:

```
2 = x − 1   →   x = 3
```

So to find where a slanted line meets an axis-aligned line, put the known coordinate in and solve for the unknown. The ray version of this is the next formula.

### 5.2 ★ The slab formula (slides 28–30)

> "We use axis alignment to help us find intersection" / "If the primitive is axis-aligned, we can use a minimum B_min and maximum bounding point B_max to represent"

A 2D square is bounded by four axis-aligned lines ("four bounding axis"): x = b_x0, x = b_x1, y = b_y0, y = b_y1. B_min = (b_x0, b_y0) is the bottom-left corner and B_max = (b_x1, b_y1) the top-right.

For the ray r(t) = O + t·D, the x coordinate at distance t is O_x + t·D_x. Set it equal to a boundary b and solve for t:

```
t_b = (b − o) / d                 (slide 28: one component at a time)

t_x0 = (b_x0 − O_x) / D_x         t_x1 = (b_x1 − O_x) / D_x
t_y0 = (b_y0 − O_y) / D_y         t_y1 = (b_y1 − O_y) / D_y        (slide 30)
```

- `t_x0`: distance along the ray to the line x = b_x0, and so on for the other three.

Slide 29's example: b_x0 = 2, D_x = 1, O_x = −1 gives t_x0 = (2 − (−1))/1 = **3**. (The small label in that slide's figure says "t_x0 = 2", which does not match its own formula; 3 is the computed value.) The slide then asks "Have we seen the above somewhere before?" The answer is slide 27: it is the same solve-for-the-unknown step as 2 = x − 1.

```
              b_x0            b_x1
               |               |
               |               |        .>  ray
   b_y1 -------+---------------+------X'-------
               |               |   .'   t_y1
               |    square     | .'
               |               X'   t_x1
               |            .' |
               |         .'    |
   b_y0 -------+------X'-------+---------------
               |   .'   t_y0   |
               | .'            |
               X'   t_x0       |
            .' |               |
          O    |               |
```

The ray meets all four lines, in the order t_x0, t_y0, t_x1, t_y1. Meeting the lines is not the same as hitting the square.

### 5.3 ★ Hit or miss (slides 31–33)

> "Now, how can we determine if a ray has actually intersected with the square?" / "They are not intersecting when t_x0 > t_y1 [or] t_y0 > t_x1"

The idea: the ray is between the two vertical lines for t in [t_x0, t_x1], and between the two horizontal lines for t in [t_y0, t_y1]. It is inside the square only while it is inside both strips at once. That needs the two intervals to overlap. They fail to overlap when one starts after the other has ended.

```
                 b_x0          b_x1
                  | .>          |
                  X'  t_x0      |          Miss: the ray leaves the y strip (t_y1)
                .'|             |          before it enters the x strip (t_x0),
   b_y1 -----X'---+-------------+-----     so t_x0 > t_y1.
          .'  t_y1|             |
        .'        |   square    |
                  |             |
   b_y0 ----------+-------------+-----
```

Slide 33's code:

```
t_x0 = (b_x0 - ox) / dx                 t_x1 = (b_x1 - ox) / dx
t_y0 = (b_y0 - oy) / dy                 t_y1 = (b_y1 - oy) / dy
t_0 = t_x0 > t_y0 ? t_x0 : t_y0         t_1 = t_x1 < t_y1 ? t_x1 : t_y1

if (t_x0 > t_y1 || t_y0 > t_x1) return false;
```

- `t_0` = the **larger** of the two entry values = where the ray enters the square.
- `t_1` = the **smaller** of the two exit values = where it leaves.

### 5.4 Rays from the other side: swap first (slides 34–35)

> "The example in the previous slide assumes a specific direction of the ray. If the ray come from another angle such that t_0 > t_1 we need to swap them."

If the ray travels in the negative x direction, it reaches b_x1 before b_x0, so t_x0 > t_x1. Slide 35's picture shows such a ray, with the note "Notice that t_y0 > t_x1, but we are intersecting". The fix: "make the values make sense first before conducting the checking".

```
if (t_x0 > t_x1) swap(t_x0, t_x1);
if (t_y0 > t_y1) swap(t_y0, t_y1);
// code from the last slide
```

### 5.5 3D: the AABB (slides 36–37)

> "We can expand what we have learned from 2D to 3D. Specifically, it is called axis-aligned bounding cube, or AABB"

Add the same pair for z, then compare with the interval found so far:

```
t_z0 = (b_z0 - oz) / dz
t_z1 = (b_z1 - oz) / dz
if (t_0 > t_z1 || t_z0 > t_1)
     return false
t_0 = t_z0 > t_0 ? t_z0 : t_0
```

The slide updates only t_0 (the entry distance, the one you usually want). The matching update for the exit is `t_1 = t_z1 < t_1 ? t_z1 : t_1`.

### 5.6 Worked examples

**Hit.** Square B_min = (2, 1), B_max = (4, 3). Ray O = (0, 0), D = (1, 0.6). (The slab formula does not need a unit D; t is then in units of D.)

```
t_x0 = (2 − 0)/1   = 2          t_x1 = (4 − 0)/1   = 4
t_y0 = (1 − 0)/0.6 = 1.6667     t_y1 = (3 − 0)/0.6 = 5
swap? t_x0 ≤ t_x1 and t_y0 ≤ t_y1, no swap
miss? t_x0 > t_y1 → 2 > 5 no;   t_y0 > t_x1 → 1.6667 > 4 no   →  HIT
t_0 = max(2, 1.6667) = 2        entry point = O + 2·D = (2, 1.2)
t_1 = min(4, 5) = 4             exit point  = O + 4·D = (4, 2.4)
```

**Miss.** Same square, D = (1, 2).

```
t_x0 = 2, t_x1 = 4, t_y0 = 1/2 = 0.5, t_y1 = 3/2 = 1.5
t_x0 > t_y1 → 2 > 1.5 yes   →  MISS  (the ray is already above the square when it reaches x = 2)
```

**Reversed ray.** O = (6, 4), D = (−1, −0.6).

```
t_x0 = (2 − 6)/(−1) = 4,  t_x1 = (4 − 6)/(−1) = 2      → swap → t_x0 = 2, t_x1 = 4
t_y0 = (1 − 4)/(−0.6) = 5, t_y1 = (3 − 4)/(−0.6) = 1.6667 → swap → t_y0 = 1.6667, t_y1 = 5
after the swap the test is the same as the first example: HIT, t_0 = 2, entry = (6 − 2, 4 − 1.2) = (4, 2.8)
```

### 5.7 Oriented box: OBB (slide 38)

> "What about oriented cube? We call it oriented bounding box. You simply need to orient the ray according to the local space of the cube. Then repeat the process we just shown"

The picture shows a tilted box and a ray on the left, an arrow labelled "Local Space", and the same box drawn upright on the right with the ray redrawn. In the box's own (local) space the box **is** axis-aligned. So transform the ray's origin and direction by the inverse of the box's transform, then run the AABB test.

```
function RayOBB(ray, box):
    o_local = box.worldToLocal * ray.origin         // as a point
    d_local = box.worldToLocal * ray.direction      // as a direction (no translation)
    return RayAABB(o_local, d_local, box.min, box.max)
```

Pseudo-code for the full AABB test:

```
function RayAABB(O, D, Bmin, Bmax):
    t_0 = -infinity;  t_1 = +infinity
    for axis in (x, y, z):
        t_a = (Bmin[axis] - O[axis]) / D[axis]
        t_b = (Bmax[axis] - O[axis]) / D[axis]
        if t_a > t_b: swap(t_a, t_b)
        if t_a > t_1 or t_0 > t_b: return MISS
        t_0 = max(t_0, t_a)
        t_1 = min(t_1, t_b)
    return HIT(t_0, t_1)
```

Where games use it: box colliders and triggers, block picking in voxel games, and above all the boxes of a BVH (Part 6.3).

---

## Part 6 — Ray-triangle intersection and BVH (slides 39–43)

Meshes are made of triangles, so a ray tracer for real models needs a ray-triangle test.

### 6.1 The inside test (slides 39–41)

Slide 39 draws a ray r from origin o passing through a triangle with corners a, b, c. Slide 40 shows three pictures. In each, one edge of the triangle is extended to a full line, and the side of that line that contains the triangle is shaded. The triangle is exactly the region shaded all three times.

Slide 41: "With the following conditions are true, there is an intersection."

```
(b − a) × (o − a) · n > 0
(c − b) × (o − b) · n > 0
(a − c) × (o − a) · n > 0
```

- `a`, `b`, `c`: the triangle's corners, in order.
- `n`: the triangle's normal, n = (b − a) × (c − a), normalised.
- `o`: the point being tested. It must lie in the triangle's plane, so in practice it is the point where the ray meets that plane.
- `×` is the cross product and `·` the dot product.

Why it works: (b − a) × (o − a) points along +n when o is on the triangle's side of edge a→b and along −n when it is on the other side. The dot product with n turns that into a sign. If the point is on the inner side of all three edges, it is inside.

(extra, beyond the slides) To get the point on the plane, intersect the ray with the plane first: `t = ((a − O)·n) / (D·n)`, then `P = O + t·D`. If D·n = 0 the ray is parallel to the plane and there is no hit.

```
                    c
                    /\
                   /  \
                  /    \          P is inside when it is on the same side
                 /   P  \         (the inner side) of all three edges:
                /    •   \        a→b, b→c and c→a
               /__________\
              a            b
```

**Worked example.** a = (0, 0, 0), b = (4, 0, 0), c = (0, 4, 0), so n = (0, 0, 1).

```
Test P = (1, 1, 0):
  (b − a)×(P − a)·n = (4,0,0)×(1,1,0)·n   = (0,0,4)·(0,0,1) =  4  > 0 ✓
  (c − b)×(P − b)·n = (−4,4,0)×(−3,1,0)·n = (0,0,8)·(0,0,1) =  8  > 0 ✓
  (a − c)×(P − a)·n = (0,−4,0)×(1,1,0)·n  = (0,0,4)·(0,0,1) =  4  > 0 ✓      inside

Test P = (3, 3, 0):
  first  = (4,0,0)×(3,3,0)·n   = 12 > 0 ✓
  second = (−4,4,0)×(−1,3,0)·n = −8 < 0 ✗                                    outside
```

### 6.2 Möller–Trumbore (slide 42)

> "It is important to find which part of the triangle is actually hit by the ray. We can use Möller–Trumbore algorithm."

The slide only names it and links to scratchapixel. Its picture shows the triangle V0, V1, V2 being translated by O − V0 and reshaped into a unit triangle with axes u, v and t. (extra, beyond the slides) The algorithm returns the distance t and two numbers (u, v) that say where inside the triangle the hit is. Those are used to blend the UVs and normals of the three corners at the hit point. Know the name and its purpose; the formula is not on the slides.

### 6.3 ★ BVH (slide 43)

> "Clearly, checking a ray against each triangle is expensive. Thus, we most often construct a **bounding volume hierarchy (BVH)** to reduce the number of checking."

Pictures on the slide: a big box containing smaller boxes containing triangles, drawn as a tree, with one branch crossed out in red (the ray missed that box, so everything under it is skipped); the Stanford bunny wrapped in many nested boxes; and a kitchen scene with its BVH boxes drawn (from Meister et al., "A survey on bounding volume hierarchies for ray tracing", 2021).

```
                         [ root box: whole scene ]
                           /                  \
                  [ box A ]  hit            [ box B ]  miss  ✗  → skip all of B
                   /      \                   /     \
            [ A1 ] miss ✗  [ A2 ] hit       ...     ...
                           /  |  \
                         tri tri tri   ← only these triangles are tested
```

How it is used:

```
function Traverse(node, ray):
    if not RayAABB(ray, node.box): return NO_HIT        // cheap test, prunes the subtree
    if node is leaf:
        return nearest hit among node.triangles         // ray-triangle tests
    return nearer of Traverse(node.left, ray), Traverse(node.right, ray)
```

(extra, beyond the slides) With n triangles, a good BVH needs about log₂(n) box tests per ray, compared with n triangle tests without one. A million triangles become about 20 steps.

Where games use it: every real-time ray-traced game builds a BVH of the scene; physics engines use the same structure for collision queries and raycasts.

---

## Part 7 — Bouncing light: reflection, shadows, Whitted (slides 44–56)

Section title: "Ray Tracing — Physics of Light". Parts 4 to 6 were ray casting. From here the rays bounce, which is "ray tracing as a method".

### 7.1 Reflection by bouncing (slides 45–47)

> "To model reflection, we simply need to keep bouncing the ray until we reach a light source."

Slide 45's picture: a camera, a floor, a blue square, a red ball and a sun. Rays leave the camera, bounce off the floor and the square, and some reach the sun. Slides 46–47 build it up: a camera ray hits a blue sphere, bounces to a green box, and bounces again towards the sky. The render on slide 47 shows a green and a blue sphere that mirror each other, with no shadows yet.

### 7.2 ★ Calculating the reflection vector (slide 48)

> "To calculate the reflection vector, we can use the following. Note r, n and v are unit vectors"

```
r = −v + 2((−v·n)n − (−v))
  = v − 2(v·n)n
```

- `v`: the incoming direction, pointing **from the camera towards the surface**.
- `n`: the unit normal at the hit point.
- `r`: the reflected direction, pointing away from the surface.

```
                              n
                              ^
       from camera            |               ^   r = v − 2(v·n)n
                \             |             /
                  \           |           /
                    \  v      |         /
                      \    θ  |  θ    /
                        \     |     /
                          \   |   /
                            v | /
        ----------------------P-----------------------  surface (tangent plane at P)

        angle of incidence = angle of reflection
```

How the slide derives it. −v is the arrow from the hit point back towards the camera. (−v·n)n is the part of −v that lies along the normal. The difference (−v·n)n − (−v) is the sideways arrow (green on the slide) from the tip of −v to the normal line. Starting from −v and moving twice along that sideways arrow lands on the mirror image of −v on the other side of the normal, which is r. Expanding: −v + 2(−v·n)n + 2v = v − 2(v·n)n.

In plain words: split v into a part along the normal and a part along the surface. Reflection keeps the surface part and flips the normal part. (v·n)n is the normal part, so subtracting it twice flips it.

**Worked example.** v = (0, −1, 0) (straight down), n = (0.6, 0.8, 0) (a slope).

```
v·n = 0·0.6 + (−1)·0.8 + 0·0 = −0.8
r   = v − 2(v·n)n = (0, −1, 0) − 2(−0.8)(0.6, 0.8, 0)
    = (0, −1, 0) + (0.96, 1.28, 0) = (0.96, 0.28, 0)
|r| = √(0.9216 + 0.0784) = 1                                       ✓ still a unit vector
angle in  = acos(−v·n) = acos(0.8) = 36.87°
angle out = acos(r·n)  = acos(0.576 + 0.224) = acos(0.8) = 36.87°  ✓ equal
```

Easy check: on a flat floor n = (0, 1, 0), a ray v = (0.6, −0.8, 0) reflects to (0.6, 0.8, 0). Only the y sign flips.

### 7.3 ★ Shadow (slide 49)

The slide has no text. Its picture adds yellow lines from the sun to each point the camera rays hit, and the render now shows black shadows on the ground and on one sphere where the other blocks the sun.

The rule (the shadow ray of slides 5, 8 and 9): from the hit point P, shoot a **shadow ray** towards the light. If it hits anything before reaching the light, P is in shadow and gets no direct light from that source.

```
         light *                                    light *
                \                                          :
                 \  shadow ray                              :
                  \  reaches the light                    ( X )  blocker: the shadow ray stops here
                   \                                          \
                    \                                          \
   cam ------------->P  lit                   cam ------------->P  in shadow
   ======================== surface           ======================== surface
```

```
function InShadow(P, N, light):
    dir  = normalize(light.position - P)
    ray  = Ray(P + N * 0.001, dir)            // tiny offset so the ray does not re-hit its own surface (extra)
    hit  = Trace(ray)
    return hit exists and hit.t < distance(P, light.position)
```

### 7.4 ★ The Whitted algorithm (slides 50–52)

> "We now know that one of the keys for ray tracing is multi-bounce modeling of light. **Whitted Algorithm** is one of the most classical method. It defines the rules for the generation of rays and coloring of pixels"

"It handles 3 cases":

| Case | Surface | What to do (slide wording) |
|---|---|---|
| 1 | "Opaque, diffuse surface" | "Compute the color using an illumination model, such as Phong, and cast shadow rays toward each light to check for shadows." |
| 2 | "Mirror-like surface" | "Trace a reflection ray from the intersection point." |
| 3 | "Transparent surface" | "Trace both reflection and refraction rays from the intersection point." |

Memory hook: **D-M-T = Diffuse → shade + shadow rays; Mirror → reflect; Transparent → reflect + refract.**

The slide's diagram: an eye looks at a glass ball. At the ball the ray splits into a reflection ray (R) and a transmission ray (T) that goes through the glass. Those rays hit two mirrors and a green diffuse wall. At the diffuse wall, shadow rays (S) go to the sun. N marks the normals.

Slide 51, "Reflection vs Refraction", shows two small scenes: an eye looking **through** a glass ball at a diffuse ball behind it (refraction), and an eye seeing a diffuse ball **in** two mirrors (reflection).

Slide 52: "the recursive nature of ray tracing will create a **tree of rays**".

```
                      Primary ray                 Depth 0
                           |
                     (hits the glass)
                      /          \
                    T              R              Depth 1
                  /   \          /   \
                T       R      T       R          Depth 2
               / \                    / \
              T   R                                Depth 3
```

Each transparent hit doubles the number of rays, so the recursion must stop at a maximum depth (slide 55 calls the limit `maxBounce`).

```
function Trace(ray, depth):
    hit = NearestIntersection(ray)                 // sphere / box / triangle tests, via the BVH
    if no hit: return backgroundColour
    if depth >= maxDepth: return black

    if hit.material is DIFFUSE:                    // case 1
        colour = 0
        for each light:
            if not InShadow(hit.P, hit.N, light):
                colour += Phong(hit, light)
        return colour
    if hit.material is MIRROR:                     // case 2
        r = ray.D - 2 * dot(ray.D, hit.N) * hit.N
        return Trace(Ray(hit.P, r), depth + 1)
    if hit.material is TRANSPARENT:                // case 3
        C_r = Trace(reflectionRay, depth + 1)
        C_t = Trace(refractionRay, depth + 1)
        return C_t * k_t + C_r * k_r               // slide 53
```

### 7.5 Mixing reflection and refraction; Fresnel (slides 53–54)

> "Note that the color retrieved by the reflected and refracted ray needs to be combined."

```
C_out = C_t · k_t + C_r · k_r
```

"where C is color, k_t and k_r are the coefficients for transmission and reflection, respectively".

**Worked example.** The refracted ray returns C_t = (0.2, 0.6, 0.8), the reflected ray returns C_r = (1, 1, 1), with k_t = 0.9 and k_r = 0.1:

```
C_out = 0.9·(0.2, 0.6, 0.8) + 0.1·(1, 1, 1) = (0.18 + 0.1, 0.54 + 0.1, 0.72 + 0.1) = (0.28, 0.64, 0.82)
```

"How can we find the coefficient?" Slide 54: "we need to use **Fresnel equation**". "If the light goes into the other medium, we called it transmitted beam." The equations "produce the reflection and transmission coefficient based on the angle of incidence (θ_i)". "The equations are out of scope". One fact to remember from the slide:

> "At near-grazing incidence, interfaces between media appear mirror-like, even when they are otherwise poor reflectors."

The slide's photo is a corridor whose floor looks like a mirror far away, where you see it at a shallow angle. A lake does the same: look straight down and you see the bottom; look across it and you see the sky.

(extra, beyond the slides) The direction of the refracted ray follows Snell's law, n₁·sin θ₁ = n₂·sin θ₂, where n₁ and n₂ are the refractive indices of the two materials. From air (1.0) into glass (1.5) at 45°: sin θ₂ = sin 45°/1.5 = 0.4714, so θ₂ = 28.13°. The ray bends towards the normal. The slides do not give this formula.

### 7.6 Energy conservation (slides 55–56, "For your interest")

Low priority. A loop version of the bouncing, where each bounce carries less energy:

```
result := (0,0,0)
ray = Ray(origin, direction)
for r := 1 to maxBounce do
    hit := Trace(ray)
    result := result + ray.energy * Shade(hit)
    ray.energy := UpdateEnergy(hit)
    ray.origin := UpdatePosition(hit)
    ray.direction := UpdateDirection(hit)
end for
```

Each bounce adds its shaded colour, weighted by the energy the ray still has. Slide 56 shows the result: a pile of shiny balls with reflections of reflections that get dimmer each bounce.

Where games use it: ray-traced reflections on water, glass, metal and wet roads; ray-traced shadows; mirrors and scopes.

---

## Part 8 — Physics of light: microgeometry, the rendering equation, samples, DLSS (slides 57–63)

### 8.1 One ray is not enough (slide 57)

> "We have been assuming that a single ray dominates the coloring. In reality, there are infinite light ray. We also need to consider the **microgeometry**. As shown below, how specular a surface is depends on how effectively the rays are reflected to the same direction"

Picture: two close-ups of a black ball. On the smooth one, parallel incoming rays leave parallel, and the reflection is sharp. On the rough one, the tiny bumps send the rays in many directions, and the reflection is blurred.

```
   smooth surface: sharp reflection            rough surface: blurry reflection

    \  \  \      /  /  /                        \  \  \      /   |  _/
     \  \  \    /  /  /                          \  \  \    /    | /
   ---v--v--v--------------                    ~~~v~~v~~v~~~~~~~~~~~~~~~
```

### 8.2 The macro view (slides 58–60)

> "However, actually modeling the microgeometry is computationally prohibitive. Thus, we model it macroscopically. Light are either reflected or refracted (transmitted)" (s. 58)

> "If a light is refracted, it either is **absorbed** or reflected back" (s. 59, for an opaque object)

> "Thus, a light that has entered a point in surface will either become specular reflection or diffuse reflection. Again, the absorption of light may also occur" (s. 60)

| What happens to the light | Result you see |
|---|---|
| Bounces off the surface directly | **Specular** reflection (a highlight or mirror image) |
| Enters, scatters around inside, and comes back out | **Diffuse** reflection (the object's own colour, same from every direction) |
| Enters and never comes out | **Absorbed** (darkens the object) |

### 8.3 The rendering equation (slide 61)

> "From a physics perspective, we need to consider how rays from all directions (on the hemisphere) to consider how it contribute to the output ray. This is modeled by the rendering equation, the math is out of scope."

```
L_o(x, ω_o) = L_e(x, ω_o) + ∫_Ω L_i(x, ω_i) · f_r(x, ω_i, ω_o) · (N · ω_i) dω_i
```

Symbols, in words (the maths is out of scope, the meaning is worth knowing):

- `x`: the point on the surface.
- `ω_o`: the outgoing direction (towards the eye). `ω_i`: an incoming direction.
- `L_o`: light leaving x towards ω_o. This is the pixel colour.
- `L_e`: light x emits by itself (zero unless x is a lamp).
- `Ω`: the hemisphere of all directions above the surface at x.
- `L_i`: light arriving at x from direction ω_i.
- `f_r`: how much of the light from ω_i the material sends towards ω_o. (extra, beyond the slides: this function is called the BRDF.)
- `N · ω_i`: the cosine factor; light arriving at a shallow angle counts for less (the same L·N as slide 24).

```
                    ω_o  (out, to the eye)          ω_i  (in, from every direction)
                       \                              /   /
                        \            N              /   /
                 .-------\-----------^------------/---/-------.
              .-'         \          |          /   /          '-.       Ω = hemisphere
            .'             \         |        /   /               '.         above x
        ---+----------------\--------x------/---/-------------------+---  surface
```

### 8.4 Samples and noise (slide 62)

> "Tracing all the rays on the hemisphere will be prohibitively expensive. The more ray is sampled, the better result, and less noisy it is."

The picture compares the same box scene at **16 spp** (speckled, grainy) and **512 spp** (smooth). spp = samples per pixel.

(extra, beyond the slides) Picking random directions on the hemisphere and averaging the results is called Monte Carlo sampling. A ray tracer that does this at every bounce is called a path tracer, and the indirect light it captures (light that bounced off other objects first) is global illumination. Ambient occlusion is the cheap cousin: shoot short rays over the hemisphere and darken the point by the fraction that are blocked. Hardware ray tracing (for example Nvidia RTX cards) and engine systems such as Unreal's Lumen bring these to real time. None of these names is on the slides.

### 8.5 DLSS (slide 63)

> "To reduce the noise created by smaller number of rays, denoising solution like DLSS can be used."

The picture is Nvidia's "DLSS 3.5 — AI-powered Ray Reconstruction" diagram: a neural network takes the noisy low-sample image plus extra data (materials and geometry, motion vectors, earlier frames) and outputs a clean high-quality image. The trade: shoot few rays (fast, noisy), then let the network remove the noise.

Where games use it: any game with a "ray tracing" graphics option pairs it with a denoiser or DLSS-style reconstruction, because real time allows only one or a few rays per pixel.

---

## Part 9 — Ray marching and parallax mapping (slides 64–69)

Section title: "Ray Marching — A Road Example". The joke is a child on a road trip asking "Are we there yet?" every few minutes.

### 9.1 ★ What ray marching is, and how it differs from ray tracing (slides 65–66)

Slide 65's three captions:

> "Does not use ray-geometry intersection checking" / "Walk step by step to check if we hit something" / "You should be able to figure out how to tell if a step is inside the sphere ☺"

The picture: dots at regular spacing along two rays. On the ray that reaches the sphere, the early dots say "Are we there yet? No" and the dot inside the sphere says "Are we there yet? Yes!". The other ray never gets a yes.

```
                         no    no    no    no    no    YES
   camera  o------------- • --- • --- • --- • --- • --- (•)======  sphere
                          |<--->|
                          stepSize                 the first step that lands inside = the hit

   camera  o------------- • --- • --- • --- • --- • --- • --- • ---   ... maxStep reached: miss
```

The answer to the slide's question: a step position p is inside the sphere when `|p − C| ≤ radius` (the slide code tests `length(pt - center) > radius` for "outside").

| | Ray tracing (ray casting with intersection) | Ray marching |
|---|---|---|
| How the hit is found | Solve a formula for t (ray-geometry intersection checking, Parts 4–6) | No intersection formula. "Walk step by step" and test each position |
| Accuracy | Exact hit point | Approximate; depends on the step size. "The result is worse!" (s. 66) |
| What it needs | A shape with an intersection formula (sphere, box, triangle) | Only a test or a value at a point: "inside?", a height, a density, a distance |
| What it is good for | Hard surfaces, reflection, refraction, shadows | "something other than simply geometries" (s. 66): clouds, fog, light shafts, height maps, SDFs |
| Cost | One formula per object (cut down by a BVH) | One test per step, many steps per ray |

Slide 66's three captions, in order: "The result is worse!", "Why do we use this?", "Because we need to render something other than simply geometries".

### 9.2 The fixed-step code (slide 66)

```glsl
bool sphereCheck(vec3 center, float radius, vec3 pt, out vec3 hitNor){
    hitNor = vec3(0, 0, 0);
    if(length(pt - center) > radius)
        return false;
    hitNor = normalize(pt - center);
    return true;
}

// inside mainImage, after rayOri and rayDir are known:
float stepSize = 0.1;
vec3 stepPos = rayOri;
vec3 col = rayDir;

// ray marching
int step = 0;
int maxStep = 100;
while (step < maxStep) {
    stepPos += rayDir * stepSize;
    vec3 hitNor;
    if(sphereCheck(vec3(2.5, 0.7, 5.), 1., stepPos, hitNor)){
        float intensity = dot(-dirLight, hitNor);
        col = vec3(1, 1, 1) * intensity;
        break;
    }
    step++;
}
```

- `stepSize`: how far to move each step. Smaller is more accurate and slower.
- `maxStep`: a limit so that rays that hit nothing stop. Here the ray gives up after 100 · 0.1 = 10 units.

**Worked example.** Sphere C = (0, 0, 5), radius 1. Ray O = (0, 0, 0), D = (0, 0, 1). The true hit is at t = 4.

```
stepSize = 0.3:  positions t = 0.3, 0.6, ... , 3.9, 4.2
                 at t = 3.9: |p − C| = 1.1 > 1   → no
                 at t = 4.2: |p − C| = 0.8 ≤ 1   → YES, at step 14
                 reported hit t = 4.2, error 0.2 (the march overshoots by up to one step)
stepSize = 0.5:  first yes at step 8, t = 4.0 (exact here only by luck)
```

Because the reported point is slightly inside the sphere, `normalize(pt - center)` is slightly off too. That is why the marched sphere on slide 66 looks rougher than the ray-cast one on slide 25.

### 9.3 ★ Parallax mapping (slides 67–69)

> "Parallax mapping relies on ray marching" (s. 67)

The picture: a rocky ground that looks deeply 3D, next to its **height map** (a grey image where white is high and black is low). The ground is really a flat polygon. The depth is faked per pixel.

> "The key idea is to use a height map to find where the intersection is. It is important to march a reasonable number of samples." (s. 68)

How it works: for each pixel, the view ray enters the flat surface and is marched downwards through an imaginary slab. At each sample, compare the ray's height with the height map's value at that spot. The first sample where the ray is **below** the height map is the hit. The texture is then read at that shifted position (the "found offset") and not at the original one, so bumps appear to hide what is behind them.

```
        view ray
            \
   ----------o-----------------------------------------   top plane (the real, flat polygon)
              \
               o            sample is above the height map: keep going
                \                     _________
                 o                   /         \
                  \          _______/           \______   height map (the fake bumpy surface)
                   o        /
       _____________\______/
                     (•)       first sample BELOW the height map: this is the hit
   ----------------------------------------------------   bottom plane
             |<------>|
            found offset
```

With too few samples the ray can step right over a thin peak. The slide's right-hand picture labels this "missed intersection" and the resulting "offset error".

> "We can improve the approximation with linear interpolation. Or, we can also do so with binary search" (s. 69)

- **Linear interpolation:** take the last sample above the surface and the first sample below it. Draw a straight line between the two height-map values and intersect it with the ray. That lands much closer to the true crossing.
- **Binary search:** between those same two samples, repeatedly halve the interval, keeping the half that contains the crossing.

```
function ParallaxUV(uv, viewDir, heightMap, numSteps):
    stepHeight = 1.0 / numSteps
    uvStep     = viewDir.xy / viewDir.z * scale / numSteps
    rayHeight  = 1.0
    while rayHeight > heightMap(uv):          // still above the surface: "are we there yet?"
        uv        -= uvStep
        rayHeight -= stepHeight
    // optional: refine between the last two samples (linear interpolation or binary search)
    return uv                                  // sample the colour and normal textures here
```

Where games use it: brick walls, cobblestones, rocky ground, bullet holes and cracks that look deep without extra polygons.

### 9.4 Other ray marchers you already know

(extra, beyond the slides) Screen-space reflection, examined in 2025-26, is a ray marcher: reflect the view ray at the pixel, then march it in view space and compare each step against the depth buffer until the ray goes behind what is on screen. The Lec 07 note has the full answer. It is the left half of slide 6's picture.

---

## Part 10 — Volumetric rendering (slides 70–74)

Section title: "Volumetric Rendering — Particles instead of triangles".

### 10.1 The idea (slide 71)

> "Use Ray Marching to gather the particles from the 3D function/texture"

Fog, smoke, clouds and medical scans have no surface to hit. They are a cloud of tiny particles with a **density** at every point. The density is stored in a **3D texture** (the slide shows a 64 × 64 × 64 teapot volume with axes W, H, D) or computed by a function. The other picture on the slide is a CT scan of a tooth: each data value is mapped to a colour and an opacity, then composited.

### 10.2 ★ The equation (slide 72)

> "When we march each step, we can **sample from a 3D texture or function** (recall our sphere function before)" / "We use the **equation below** to aggregate the particles to **compute the color of a pixel**"

```
Ĉ(r) = Σ (i = 1 … N)  T_i · (1 − exp(−σ_i·δ_i)) · c_i

where   T_i = exp( − Σ (j = 1 … i−1)  σ_j·δ_j )
```

- `r`: the ray. `Ĉ(r)`: the colour it returns.
- `N`: the number of samples (steps) along the ray.
- `σ_i`: "density of the i-th particle" (sample).
- `c_i`: "color of the i-th particle".
- `δ_i`: the distance between sample i and the next one (the step length). The slide uses the symbol without naming it.
- `1 − exp(−σ_i·δ_i)`: the opacity of sample i. Zero density gives 0; high density gives nearly 1.
- `T_i`: the **transmittance**: the fraction of light that survived all the samples in front of sample i. The first sample has T_1 = 1.

In words: walk along the ray; each sample adds its colour, weighted by how opaque it is and by how much light can still get through what is in front of it.

**Worked example.** Three samples, δ = 1 each. σ = (0.5, 1.0, 2.0). Colours: red (1,0,0), green (0,1,0), blue (0,0,1).

```
i = 1:  T_1 = 1                          opacity = 1 − e^(−0.5) = 0.3935   weight = 1·0.3935      = 0.3935
i = 2:  T_2 = e^(−0.5)       = 0.6065    opacity = 1 − e^(−1.0) = 0.6321   weight = 0.6065·0.6321 = 0.3834
i = 3:  T_3 = e^(−(0.5+1.0)) = 0.2231    opacity = 1 − e^(−2.0) = 0.8647   weight = 0.2231·0.8647 = 0.1929

Ĉ = 0.3935·red + 0.3834·green + 0.1929·blue = (0.3935, 0.3834, 0.1929)
```

The blue sample is the densest, but it contributes least because the two samples in front already blocked most of the light. The weights sum to 0.9698; the remaining 0.0302 = e^(−3.5) is the light that passes through everything (the background shows through by that much).

```
function MarchVolume(ray, numSteps, stepLen):
    colour = (0,0,0);  T = 1
    for i in 1 .. numSteps:
        p     = ray.origin + ray.direction * (i * stepLen)
        sigma = Density(p)                      // 3D texture or function
        alpha = 1 - exp(-sigma * stepLen)
        colour += T * alpha * Colour(p)
        T      *= exp(-sigma * stepLen)
        if T < 0.01: break                      // nothing behind is visible (extra)
    return colour
```

### 10.3 Two examples (slides 73–74)

- **Volumetric Cloud** (s. 73): a Shadertoy (shadertoy.com/view/3sffzj) that renders a fluffy cloud by ray marching a density function.
- **Volumetric Lighting** (s. 74): a Unity URP project. The picture shows a character standing in front of the sun with visible light shafts in the haze. This is the effect in slide 4's forest screenshot.

Where games use it: clouds, fog, smoke, explosions, god rays (light shafts), and the "tooth" style medical viewers.

---

## Part 11 — Signed distance fields: single shapes (slides 75–91)

Section title: "Signed Distance Field — An implicit method to represent shapes". "Implicit" means the shape is not stored as a list of triangles. It is described by a function, and the surface is wherever that function equals zero.

### 11.1 ★ Definition (slide 76)

> "Also commonly called Signed Distance Function, which has Signed Distance Field. Signed Distance Field (SDF), is a field (2D, 3D, …) where each point is representing a distance to a surface d"

> "It is 'signed' because it can represent whether the point is inside or outside the surface"

```
SDF(x) = d

SDF(x) > 0     if outside
SDF(x) = 0     if on surface
SDF(x) < 0     if inside
```

The slide's picture is a 2D shape drawn as a colour map: red and orange inside, blue outside, with contour rings at equal distance, and a point x with its distance d to the outline.

```
             x •                     SDF(x) > 0   (outside; d = distance to the nearest surface point)
                \  d
                 \
            ******\******
         ***              ***        on the outline: SDF = 0
        *     SDF < 0       *
        *     (inside)      *
         ***              ***
            *************
```

### 11.2 ★ SDF for a sphere (slides 77–79)

> "How can we tell the SDF for a point given a sphere?"

Slide 78 draws the line from x to the centre c and asks whether SDF(x) = d_c (the distance to the centre). Slide 79 gives the answer: the surface is r closer than the centre.

```
d_c    = |x − c|
SDF(x) = d_c − r = |x − c| − r
```

- `x`: the query point. `c`: the centre. `r`: the radius. `d_c`: distance from x to the centre.

**Worked example.** c = (2, 0, 0), r = 1.

```
x = (5, 4, 0):    d_c = |(3, 4, 0)| = 5        SDF = 5 − 1 = 4          outside, 4 units away
x = (2, 0.5, 0):  d_c = 0.5                    SDF = 0.5 − 1 = −0.5     inside, 0.5 below the surface
x = (3, 0, 0):    d_c = 1                      SDF = 0                  on the surface
```

Code (slide 103): `float sphereSDF(vec3 center, float radius, vec3 pt){ return length(pt - center) - radius; }`

### 11.3 SDF for a line segment (slides 80–83)

> "How can we tell the SDF for a point given a line?" / "Separate into three zones" (s. 81)

The segment runs from p_A to p_B. Where x is decides which part of the segment is nearest.

```
         zone 0          :          zone 1           :        zone 2
      (before p_A)       :    (beside the segment)   :      (past p_B)
                         :                           :
          x              :            x              :              x
           '.            :            |              :            .'
             '. d_0      :            | d_1          :      d_2 .'
               '.        :            |              :        .'
                 p_A ====:===========(q)=============:=== p_B
                       n = 0                       n = 1
```

```
d_0 = |x − p_A|                                     (zone 0: nearest point is the end p_A)
d_2 = |x − p_B|                                     (zone 2: nearest point is the end p_B)

n   = (x − p_A)·(p_B − p_A) / |p_B − p_A|²          (how far along the segment x projects, 0 … 1)
d_1 = |x − (p_A + n(p_B − p_A))|                    (zone 1: nearest point is q on the segment)
```

Slide 81 gets n in two steps: the projection length (x − p_A)·(p_B − p_A)/|p_B − p_A|, divided once more by |p_B − p_A| to turn a length into a fraction of the segment.

> "Unify the three equations into one via clamping. Fortunately, the three equations for d_0, d_2 and d_1 share similarity" (s. 82)

If n is clamped to the range 0…1, then p_A + n(p_B − p_A) becomes p_A in zone 0 and p_B in zone 2 automatically:

```
n = min(1, max(0, (x − p_A)·(p_B − p_A) / |p_B − p_A|²))
d = |x − (p_A + n(p_B − p_A))|                      (slide 82: a line with no thickness)
d = |x − (p_A + n(p_B − p_A))| − r                  (slide 83: a line with thickness r, a capsule)
```

**Worked example.** p_A = (0, 0), p_B = (4, 0), r = 0.5. |p_B − p_A|² = 16.

```
x = (1, 2):   n = (1·4 + 2·0)/16 = 0.25           q = (1, 0)   d = |(0, 2)| − 0.5 = 1.5
x = (6, 1):   n = 24/16 = 1.5 → clamp to 1        q = (4, 0)   d = |(2, 1)| − 0.5 = 2.2361 − 0.5 = 1.7361
x = (−3, 0):  n = −12/16 = −0.75 → clamp to 0     q = (0, 0)   d = 3 − 0.5 = 2.5
x = (2, 0.2): n = 0.5                             q = (2, 0)   d = 0.2 − 0.5 = −0.3   (inside the capsule)
```

Code (slide 103):

```glsl
float lineSDF(vec3 start, vec3 end, float radius, vec3 pt){
    float n = min(1., max(0., dot(pt - start, end - start) / pow(length(end - start), 2.)));
    return length(pt - (start + n * (end - start))) - radius;
}
```

### 11.4 SDF for a cube (slides 84–87, "For your interest")

Low priority. The box has centre c and half-size b. First fold the point into one corner region with p = |x − c| (absolute value of each component). Then:

```
beside the box:   d_0 = p_x − b_x
above the box:    d_2 = p_y − b_y
off a corner:     d_1 = √((p_x − b_x)² + (p_y − b_y)²)
outside, unified: d   = √( max(p_x − b_x, 0)² + max(p_y − b_y, 0)² )
inside:           d_3 = max(p_x − b_x, p_y − b_y)          (a negative number)
everything:       d   = √( max(p_x − b_x, 0)² + max(p_y − b_y, 0)² ) + min(max(p_x − b_x, p_y − b_y), 0)
```

"What about 3D?" Add the z component the same way (slide 103: `length(max(delta, vec3(0, 0, 0))) + min(max(max(delta.x, delta.y), delta.z), 0.)`). Example with c = (0, 0), b = (2, 1): x = (3, 3) gives √(1² + 2²) + 0 = 2.2361; x = (1, 0.5) gives 0 + max(−1, −0.5) = −0.5.

Slide 87, "Smooth SDF Cube": `d_s = d − r`. Subtracting r from any SDF grows the shape by r and rounds its corners.

### 11.5 SDF for an arbitrary model: bake it (slides 88–89)

> "What is the magic word for real-time graphics?" → "**Bake it!** For each voxel, baked an SDF value in it. The volume is a 3D texture"

A rabbit has no neat formula. So compute the distance once, offline, for every cell (voxel) of a 3D grid around the model, and store the grid as a 3D texture. At run time the SDF is a texture lookup. The slide shows Unity's "SDF Bake Tool" and several models inside their bake boxes.

### 11.6 DeepSDF (slides 90–91, "For your interest")

Low priority. "Or use machine learning the learn the field": a neural network with weights θ takes a point (x, y, z) and outputs the SDF value, written SDF(x; θ). With an extra shape code c as input, SDF(x, c; θ), one network can represent many shapes, and "with a learned SDF, we can get novel shapes" (the slide shows rows of generated chairs and cars).

---

## Part 12 — Combining SDFs, sphere tracing, normals, applications (slides 92–111)

### 12.1 Constructive solid geometry (slide 92)

> "A technique for solid modeling. Consists of Boolean operations. Useful for procedural modeling"

The picture is the classic CSG tree: a cube ∩ a sphere gives a rounded cube; three cylinders are joined with ∪; subtracting the cylinders from the rounded cube gives a rounded cube with holes through it. (The slide title writes the abbreviation as "CSD"; the usual abbreviation is CSG.)

### 12.2 ★ SDF Boolean operations (slides 93–97)

> "How can we tell the SDF given multiple objects?" (s. 93) / "Shapes can be combined with SDF Boolean operations" (s. 94)

| Operation | Formula (slide) | Slide wording | Why |
|---|---|---|---|
| **Union** (s. 95) | `SDF(x) = min(SDF_A(x), SDF_B(x))` | "the most basic operation. You need this to 'combine' multiple shapes" | The nearest surface of the pair is whichever is closer |
| **Intersection** (s. 96) | `SDF(x) = max(SDF_A(x), SDF_B(x))` | "If we wanted the shared space of SDF objects" | You are inside only if inside both, so both must be negative |
| **Subtraction** (s. 97) | `SDF(x) = max(SDF_A(x), −SDF_B(x))` | "If we want to use a shape to crop another shape" | −SDF_B is "everything outside B"; intersect A with that |

```
   A and B                 UNION                   INTERSECTION            SUBTRACTION (A minus B)
                           min(A, B)               max(A, B)               max(A, −B)

   +-------+               +-------+                                       +-------+
   |   A   |               |#######|                                       |#######|
   |   +---+---+           |#######+---+               +---+               |###+---+
   |   |   |   |           |###########|               |###|               |###|
   +---+---+   |           +---+#######|               +---+               +---+
       |   B   |               |#######|
       +-------+               +-------+

                           both shapes             only the overlap        A with B cut out
```

(Drawn with boxes because they are easy to copy; the slides draw the same three results with two overlapping circles.)

**Worked example.** At some point x, SDF_A = 0.3 and SDF_B = −0.2 (outside A, inside B).

```
union        = min(0.3, −0.2)    = −0.2    inside   (x is in B)
intersection = max(0.3, −0.2)    =  0.3    outside  (x is not in both)
subtraction  = max(0.3, −(−0.2)) = max(0.3, 0.2) = 0.3    outside  (x is not in A at all)
```

At another point, SDF_A = −0.4 and SDF_B = 0.5 (inside A, outside B): union = −0.4 (inside), intersection = 0.5 (outside), subtraction = max(−0.4, −0.5) = −0.4 (inside: in A and not cut away by B).

Memory hook: **min joins, max keeps the overlap, max with a minus cuts.**

### 12.3 SDF interpolation (slide 98)

> "We can also use SDF for animation"

```
SDF(x, t) = (1 − t)·SDF_A(x) + t·SDF_B(x)
```

This is a lerp between two fields. As t goes from 0 to 1, shape A morphs into shape B. Example: SDF_A = 0.8, SDF_B = −0.4, t = 0.25 gives 0.75·0.8 + 0.25·(−0.4) = 0.5.

### 12.4 Smoothing SDFs (slide 99)

> "Multiple SDFs can be smoothed with the following"

The picture is a head built from SDF parts: with plain union the eyes, nose and cheeks meet in hard creases; with the smooth version they melt into each other. The working formula, as written in the slide 103 code (`r = exp(-sdf_A/k) + exp(-sdf_B/k); return -k*log(r);`):

```
SDF(x) = −k · log( exp(−SDF_A(x)/k) + exp(−SDF_B(x)/k) )
```

- `k`: the blend width. Small k is close to a plain min. Large k gives a wider, softer join.

(The formula typeset on slide 99 places the "−x/k" inside SDF_A( ) and SDF_B( ); the code on slide 103 is the version that runs.)

**Worked example.** k = 0.1.

```
A = 0.3, B = 0.4:  −0.1·ln(e^(−3) + e^(−4)) = −0.1·ln(0.04979 + 0.01832)
                   = −0.1·ln(0.06811) = 0.2687          (plain min would be 0.3)
A = 0.3, B = 0.3:  0.3 − 0.1·ln 2 = 0.2307              (largest pull: k·ln 2 = 0.0693)
A = 0.3, B = 2.0:  0.3000                               (far apart: same as min)
```

The smooth value is a little smaller than the plain min where the two shapes are about equally near, so the surface bulges outward there and fills the crease.

### 12.5 ★ Sphere tracing (slides 100, 102)

> "Remember that we use sphere tracing to move in a SDF field"

Fixed-step marching (Part 9.2) wastes steps in empty space and can overshoot. With an SDF there is a better step length. SDF(p) is the distance to the nearest surface in **any** direction, so a sphere of that radius around p is guaranteed empty. Moving that far along the ray can never pass through a surface.

```
  o ----------------•-----------•------•----•--•-•|   surface
  |<---- d_0 ------>|<-- d_1 -->|<-d_2>|
  step length = SDF at the current point: large steps in open space, tiny steps near a surface
```

The slide's picture is exactly this: circles centred on the ray, each touching the nearest surface, shrinking as the ray nears a wall.

Slide 102 asks "How can we evaluate for the following case?" and shows a point x with both a square and a circle. Answer: the scene's SDF is the union, `min(SDF_square(x), SDF_circle(x))`, and the ray steps by that.

The loop (slide 104):

```glsl
vec3 stepPos = rayOri;
int maxStep = 100;
int stepCnt = 0;
vec3 col = rayDir;
float dist = 1000000.;
float eps = 0.00001;

// sphere tracing
while(dist > eps && stepCnt < maxStep){
    dist = sdf(stepPos);
    stepPos += rayDir * dist;
    stepCnt += 1;
}

if(dist < eps){
    float intensity = dot(-dirLight, sdfNormal(stepPos));
    intensity = max(intensity, 0.1);
    col = vec3(1, 1, 1) * intensity;
}
```

- `eps`: the "close enough" distance. When the SDF drops below it, the ray counts as having hit.
- `maxStep`: stops rays that never get close to anything.

**Worked example.** One sphere, c = (0, 1.5, 6), r = 2. Ray O = (0, 0, 0), D = (0, 0, 1). Stop when SDF < 0.01.

| Step | t (distance so far) | Point | SDF = \|p − c\| − 2 | Action |
|---|---|---|---|---|
| 0 | 0 | (0, 0, 0) | √(1.5² + 6²) − 2 = 4.1847 | move 4.1847 |
| 1 | 4.1847 | (0, 0, 4.1847) | √(1.5² + 1.8153²) − 2 = 0.3549 | move 0.3549 |
| 2 | 4.5395 | (0, 0, 4.5395) | 0.0935 | move 0.0935 |
| 3 | 4.6331 | (0, 0, 4.6331) | 0.0294 | move 0.0294 |
| 4 | 4.6625 | (0, 0, 4.6625) | 0.0097 < 0.01 | **hit** |

(Values are computed without rounding in between, so adding the rounded numbers can differ in the last digit.) The exact answer from Part 4's method is t_0 = 6 − √(2² − 1.5²) = 6 − 1.3229 = 4.6771. Sphere tracing reached it to within 0.015 in five evaluations; the 0.1 fixed step would need 47.

### 12.6 ★ SDF normal (slide 101)

> "Approximate it! For 3D, sample six points and then normalize it."

An SDF has no stored normals. But the SDF grows fastest in the direction straight away from the surface, which is the normal. So measure how the SDF changes along each axis: sample one point a tiny bit to each side of x on the x, y and z axes (2 points per axis, 6 in total; the slide's 2D picture shows 4 blue crosses around x), subtract, and normalise.

```
N = normalize( SDF(x + (ε,0,0)) − SDF(x − (ε,0,0)),
               SDF(x + (0,ε,0)) − SDF(x − (0,ε,0)),
               SDF(x + (0,0,ε)) − SDF(x − (0,0,ε)) )
```

Code (slide 103, eps = 0.0001):

```glsl
vec3 sdfNormal(vec3 pt){
    float eps = 0.0001;
    return normalize(vec3(
        sdf(pt + vec3(1, 0, 0) * eps) - sdf(pt + vec3(-1, 0, 0) * eps),
        sdf(pt + vec3(0, 1, 0) * eps) - sdf(pt + vec3(0, -1, 0) * eps),
        sdf(pt + vec3(0, 0, 1) * eps) - sdf(pt + vec3(0, 0, -1) * eps)
    ));
}
```

**Worked example.** Unit sphere at the origin, SDF(p) = |p| − 1, at x = (0.6, 0.8, 0), ε = 0.0001.

```
x axis:  SDF(0.6001, 0.8, 0) − SDF(0.5999, 0.8, 0) = 0.00012
y axis:  SDF(0.6, 0.8001, 0) − SDF(0.6, 0.7999, 0) = 0.00016
z axis:  SDF(0.6, 0.8, 0.0001) − SDF(0.6, 0.8, −0.0001) = 0
normalize(0.00012, 0.00016, 0) = (0.6, 0.8, 0)        ✓ matches (x − c)/r
```

This is the same numerical-difference idea as the "tangent with ε = 0.001" question in the curves lecture.

### 12.7 The slide's SDF scene (slides 103–104)

```glsl
float smoothUnion(float sdf_A, float sdf_B, float k){
    float r = exp(-sdf_A/k) + exp(-sdf_B/k);
    return -k*log(r);
}
float sdfUnion(float sdf_A, float sdf_B){     return min(sdf_A, sdf_B); }
float sdfIntersect(float sdf_A, float sdf_B){ return max(sdf_A, sdf_B); }

float sdf(vec3 pt){
    float sdf_A = sphereSDF(vec3(2.5, 0.7, 5.), 1., pt);
    float sdf_B = lineSDF(vec3(-1.5, -0.5, 3.), vec3(2.5, 0.7, 5.), 0.5, pt);
    return smoothUnion(sdf_A, sdf_B, 0.5);
    //return sdfIntersect(sdf_A, sdf_B);
}
```

The picture ("SDF Playground") is a sphere smoothly joined to a capsule that ends at the sphere's centre, like a lollipop. The whole scene is the one function `sdf(pt)`; sphere tracing and `sdfNormal` only ever call that function. Changing the shape means changing one line.

### 12.8 Applications (slides 105–111)

| Slide | Application | What the slide says or shows |
|---|---|---|
| 105 | "Some SDF Applications" | Unity particle effects driven by "Dynamic Signed Distance Fields" (particles forming a human figure and a sphere) |
| 106 | **Metaball** | "When we want to use SDF spheres to represent something, we call them metaball". Picture: blobs merging smoothly |
| 107 | **Water simulation** | "Combine with shading, you can use it for real-time water simulation" |
| 108 | **Compute shader** | "you need to use a shader (e.g. computer shader) to simulate the water". The code shown computes particle density and pressure |
| 109 | **Mesh Distance Field** | "Unreal has a feature called Mesh Distance Field which provides a distance field for collision, shadowing". Picture: a street scene drawn as a grey distance-field view |
| 110 | **SDF to Mesh** | "SDF is a form of representation, so is mesh. They have their own pros and cons". Tools convert between them (IsoMesh for Unity, a Blender SDF modelling add-on) |
| 111 | **UE Geometry Scripting** | "Boolean operation": a rock mesh with a chunk carved out |

(extra, beyond the slides) Typical pros and cons: an SDF makes blending, Boolean operations, morphing and "how far is the nearest wall" queries trivial, but must be ray marched or converted before a normal GPU can draw it. A mesh rasterizes fast and is what art tools produce, but Booleans and smooth blends on meshes are hard.

Where games use it: metaball liquids and slime, soft shadows and ambient occlusion from distance fields, particle collision, font rendering, destructible or sculptable terrain.

---

## Part 13 — 3D reconstruction (slides 112–118)

Section title: "3D Reconstruction — Turning reality into virtual reality". This is about getting real objects into a game.

### 13.1 Two main approaches (slide 113)

| | 3D scanning | Photogrammetry |
|---|---|---|
| How (s. 114, 116) | "Use sensor to capture point cloud. Then from point cloud, (commonly) perform triangulation to get mesh" | "Take a lot of pictures to provide different angles. Use the pictures for optimizing a reconstruction" |
| Methods / tools (s. 115, 116) | "Structured light scanning", "Laser scanning" | "A popular software is called COLMAP" |
| Pros and cons (s. 115) | "Cost of the device"; "Accuracy of the device (depends on cost)" | "In contrast, Photogrammetry has opensource software" (only a camera is needed) |
| Phone app (s. 118) | "3D Scanner App: Uses LIDAR for iPhone and iPad which has it" | "Qlone: Uses Photogrammetry" |

Slide 114's pictures: a handheld scanner pointed at a small bust on a turntable, then the bust as a cloud of dots (the point cloud), then as a triangle mesh.

### 13.2 Photogrammetry steps (slide 117)

1. "Compute image feature (e.g. SIFT) for each image"
2. "Match images based on image feature"
3. "Optimize a projection that geometrically match different images"
4. "Triangulation for more feature, repeat"

In plain words: find recognisable dots in every photo, find the same dots across photos, work out where each camera must have stood for those dots to line up, then compute the 3D position of each dot from two or more views. The slide's diagram (the COLMAP pipeline) reads Images → Correspondence Search (feature extraction, matching, geometric verification) → Incremental Reconstruction (initialization, image registration, triangulation, bundle adjustment, outlier filtering) → Reconstruction.

Memory hook: **F-M-O-T = Features, Match, Optimize, Triangulate.**

Where games use it: scanned rocks, cliffs, buildings, food and actors' faces in realistic games.

---

## Part 14 — Neural rendering: NeRF and 3D Gaussian splatting (slides 119–129, "For your interest only")

Low priority; the section title slide carries the "For your interest only" badge. Know one sentence for each.

- **Recall** (s. 120): the volumetric rendering equation of Part 10.2.
- **NeRF** (s. 121): "The key idea of NeRF is to **use a network as the sampling 3D function**". The network takes a position and a view direction (a "5D input") and returns colour and density. Rays are marched through it with the volumetric equation, and the network is trained so the renders match the input photos.
- **NeRF for a room** (s. 122): "We can recreate a room with NeRF. Notice reflective light is modeled. But NeRF is slow (< 1FPS)".
- **Multi-res Hash Encoding NeRF** (s. 123): "Rendering of a room in interactive framerate (> 60FPS)".
- Slide 124: a picture of an office that looks like a photo, captioned "This is a rendering, NOT a video!".
- **3D Gaussian Splatting** (s. 125): "A recent advancement in neural rendering. You can already use it in Unity/Unreal".
- **Extraction** (s. 126): "You can extract objects with 3D Gaussian".
- **3D Gaussian** (s. 127): "3D Gaussian is a Gaussian that is 3D. The color of the 3D Gaussian is determined by spherical harmonics". Each Gaussian is a soft ellipsoid blob; spherical harmonics let its colour change with the viewing direction.
- **Pipeline** (s. 128): SfM points (the sparse point cloud from photogrammetry) → Initialization → 3D Gaussians → Projection → Differentiable Tile Rasterizer → Image, with Adaptive Density Control feeding back.
- **Densification** (s. 129): where the scene is under-reconstructed, a Gaussian is **cloned**; where one large Gaussian covers too much (over-reconstruction), it is **split**.

Slides 130–131 are the references (Catlike Coding "Rendering 20 Parallax", scratchapixel's ray-tracing lessons, "GPU Ray Tracing in Unity" by Three Eyed Games) and the thank-you page.

---

## How this gets examined

The exam gives the ray as origin **r_o** and unit direction **r_d**, and the sphere as centre **s_c** and radius **s_r**. "Everything else must be defined by the student", so define every symbol you introduce. Mapping to the slides: r_o = O, r_d = D, s_c = C, s_r = radius.

### Model answer 1 (8 marks, 2025-26): explain and illustrate how to check whether a ray has hit a sphere, and if it has, where. Show the mathematical steps.

**Figure.**

```
                                         ***********
                                      ****         ****
                                    ***               ***
                                   **                   **
                                  **                     **
                                  *                       *
                                  * . . . . . s_c         *
                    L   . . . . . *         / |           *
               . . . .            ** s_r  /   | d        **
        . . .                      **  /     _|         **
   o==>------------------------------X--------M--------X------------------>  ray
 r_o  r_d                         P0  ****         ****  P1
                                         ***********
                                     |<-t_hc->|<-t_hc->|
   |<------------- t_0 ------------->|
   |<----------------- t_ca ----------------->|
   |<---------------------- t_1 ---------------------->|
```

**Definitions.**

- The ray is r(t) = r_o + t·r_d, where r_o is the origin, r_d is the unit direction (|r_d| = 1; normalise it first if it is not) and t ≥ 0 is the distance along the ray.
- The sphere has centre s_c and radius s_r. A point x is on it when |x − s_c| = s_r.
- L = s_c − r_o is the vector from the ray origin to the sphere centre.
- M is the point on the ray closest to s_c; the line from s_c to M is perpendicular to the ray.
- t_ca is the distance from r_o to M. d is the distance from s_c to M. t_hc is the distance from M to either hit point (half the chord).
- P0 and P1 are the entry and exit points, at distances t_0 and t_1.

**Steps.**

```
Step 1.  L = s_c − r_o

Step 2.  t_ca = L · r_d                    (projection of L onto the ray)
         if t_ca < 0  →  no hit: the sphere is behind the ray

Step 3.  d² = |L|² − t_ca²                 (Pythagoras in triangle r_o – M – s_c)
         d  = √(|L|² − t_ca²)
         if d > s_r   →  no hit: the ray passes outside the sphere

Step 4.  t_hc = √(s_r² − d²)               (Pythagoras in triangle P0 – M – s_c)

Step 5.  t_0 = t_ca − t_hc                 (near hit)
         t_1 = t_ca + t_hc                 (far hit)

Step 6.  hit point  p = r_o + t_0 · r_d    (the exit point is r_o + t_1 · r_d)
```

**Cases.**

```
     MISS  (d > s_r)              TANGENT  (d = s_r)              TWO HITS  (d < s_r)

        .-----.                       .-----.                         .-----.
       /       \                     /       \                       /       \
      |   s_c   |                   |   s_c   |                     |   s_c   |
       \       /                     \       /                   ----X-------X------>
        '-----'                  -----'--X--'------>                  '-----'
                                                                   t_0     t_1
   ------------------>
        no point                  one point: t_0 = t_1            two points: p uses t_0
```

- d > s_r: miss. d = s_r: the ray touches the sphere at one point (t_0 = t_1 = t_ca). d < s_r: two intersections; the visible one is the smaller t.
- Behind the ray: t_ca < 0 with the origin outside the sphere means both t values are negative. A ray only goes forward, so there is no hit.
- Origin inside the sphere (|L| < s_r): t_0 is negative and t_1 is positive, so the hit in front is p = r_o + t_1·r_d. In this case the t_ca < 0 early exit must not be applied.

**Numeric example.** r_o = (1, 2, −1), r_d = (0.6, 0, 0.8), s_c = (5, 2, 2), s_r = 1.75.

```
|r_d| = √(0.36 + 0 + 0.64) = 1                               unit, good
L     = s_c − r_o = (5 − 1, 2 − 2, 2 − (−1)) = (4, 0, 3)
t_ca  = L·r_d = 4·0.6 + 0·0 + 3·0.8 = 2.4 + 2.4 = 4.8        ≥ 0, continue
|L|²  = 16 + 0 + 9 = 25
d²    = 25 − 4.8² = 25 − 23.04 = 1.96      d = 1.4           1.4 < 1.75, the ray hits (two points)
t_hc  = √(1.75² − 1.96) = √(3.0625 − 1.96) = √1.1025 = 1.05
t_0   = 4.8 − 1.05 = 3.75
t_1   = 4.8 + 1.05 = 5.85
p     = r_o + 3.75·r_d = (1 + 2.25, 2 + 0, −1 + 3) = (3.25, 2, 2)
exit  = r_o + 5.85·r_d = (1 + 3.51, 2, −1 + 4.68) = (4.51, 2, 3.68)
check : |p − s_c| = |(−1.75, 0, 0)| = 1.75 = s_r             ✓
```

**Final line.** The ray hits the sphere when t_ca ≥ 0 and d ≤ s_r, and the hit point is p = r_o + (t_ca − √(s_r² − d²))·r_d. Here p = (3.25, 2, 2) at distance 3.75.

### Model answer 2 (5 marks, 2023-24): illustrate and explain how to check for ray-sphere intersection, find the intersection point p, and, given p, how the ray is reflected.

**Figure.** (Draw the figure of Model answer 1 for the intersection, small, and this one for the reflection.)

```
                              n = (p − s_c) / s_r   (unit normal)
                              ^
            r_o o             |               ^   r = r_d − 2(r_d·n)n
                  \           |             /
                    \   r_d   |           /
                      \       |         /
                        \  θ  |  θ    /
                          \   |     /
                            \ |   /
                             v| /
    --------------------------p--------------------------- tangent plane at p
                       ****   |   ****
                     ***      | s_r  ***
                    **        |        **
                    *         |         *
                    *        s_c        *
                    *                   *
                    **                 **
                     ***             ***
                       ****       ****
                          *********
```

**Intersection check.** Let L = s_c − r_o and t_ca = L·r_d (r_d is a unit vector). If t_ca < 0 the sphere is behind the ray: no intersection. Let d = √(|L|² − t_ca²), the shortest distance from the centre to the ray. If d > s_r the ray passes beside the sphere: no intersection. Otherwise it intersects.

**Intersection point.** t_hc = √(s_r² − d²), t_0 = t_ca − t_hc, and

```
p = r_o + t_0 · r_d
```

**Reflection.** The unit normal at p points from the centre through p:

```
n = (p − s_c) / s_r
```

The reflected direction keeps the part of r_d along the surface and flips the part along the normal:

```
r = r_d − 2(r_d · n)n
```

The reflected ray starts at p: r_reflect(t) = p + t·r. The angle between r_d and n equals the angle between r and n.

**Numeric example.** r_o = (0, 0, 0), r_d = (0, 0, 1), s_c = (0, 1, 5), s_r = 2.

```
L = (0, 1, 5)     t_ca = 5 ≥ 0     |L|² = 26     d = √(26 − 25) = 1 ≤ 2    → hit
t_hc = √(4 − 1) = 1.7321           t_0 = 5 − 1.7321 = 3.2679
p    = (0, 0, 3.2679)
n    = (p − s_c)/s_r = (0, −1, −1.7321)/2 = (0, −0.5, −0.8660)
r_d·n = 0·0 + 0·(−0.5) + 1·(−0.8660) = −0.8660
r    = r_d − 2(r_d·n)n = (0, 0, 1) + 1.7321·(0, −0.5, −0.8660)
     = (0, −0.8660, 1 − 1.5) = (0, −0.8660, −0.5)
check: |r| = √(0.75 + 0.25) = 1 ✓;  angle of incidence = acos(0.8660) = 30° = angle of reflection (r·n = 0.8660) ✓
```

### Model answer 3 (2 marks, 2025-26): explain the difference between ray tracing and ray marching.

**Ray tracing** finds where a ray meets an object by **ray-geometry intersection checking**: it solves a formula (for example the ray-sphere steps) for the exact distance t, then bounces new rays from that point for reflection, refraction and shadow ("shoot ray, bounce ray, repeat"). It needs geometry that has an intersection formula.

**Ray marching** does **not** use an intersection formula. It **walks along the ray step by step** and at each step checks whether it has hit something ("shoot ray, march until finish"). The hit is approximate and depends on the step size, but it can render things that are not simple geometry: volumes such as clouds and fog, height maps (parallax mapping), and signed distance fields (sphere tracing).

### Model answer 4 (2 marks, rendering-pipeline follow-up): what is the other rendering process, and how does it differ from rasterization?

The other process is **ray tracing**.

- **Rasterization** goes triangle by triangle: each triangle is projected onto the screen and the pixels it covers are filled. It is fast, but each triangle is drawn on its own, so reflections, refraction and shadows need extra tricks.
- **Ray tracing** goes pixel by pixel: nothing is rasterized; a ray is shot through each pixel and tested for what it hits, then bounced. Reflection, refraction and shadows come naturally ("better at handling reflection"), but it costs much more: every ray must be tested against the scene (hence a BVH), and with few rays the image is noisy (hence denoising such as DLSS).

### Practice 1: ray-sphere, a hit (direction not given as a unit vector)

A ray starts at r_o = (0, 0, 0) and points along (0, 3, 4). The sphere has s_c = (0, 5, 5) and s_r = 2. Find the hit point and the normal there.

```
normalise:  |(0, 3, 4)| = 5      r_d = (0, 0.6, 0.8)
L     = (0, 5, 5)
t_ca  = 5·0.6 + 5·0.8 = 3 + 4 = 7            ≥ 0
|L|²  = 50      d² = 50 − 49 = 1      d = 1  < 2   → hit
t_hc  = √(4 − 1) = 1.7321
t_0   = 7 − 1.7321 = 5.2679          t_1 = 8.7321
p     = 5.2679·(0, 0.6, 0.8) = (0, 3.1608, 4.2144)
n     = (p − s_c)/2 = (0, −1.8392, −0.7856)/2 = (0, −0.9196, −0.3928)
check : |n| = √(0.8457 + 0.1543) = 1 ✓
```

If you forget to normalise, t_ca comes out as 5·3 + 5·4 = 35 and d² = 50 − 1225 is negative. A negative number under the square root is the sign that r_d was not a unit vector.

### Practice 2: ray-sphere, misses

Ray r_o = (0, 0, 0), r_d = (0, 0, 1).

(a) Sphere s_c = (3, 0, 5), s_r = 2.

```
L = (3, 0, 5)    t_ca = 5 ≥ 0    |L|² = 34    d = √(34 − 25) = 3 > 2   → MISS (passes 1 unit outside the surface)
```

(b) Sphere s_c = (0, 0, −5), s_r = 2.

```
L = (0, 0, −5)   t_ca = −5 < 0   → MISS (the sphere is behind the ray; the line would meet it at t = −7 and −3)
```

(c) What radius would make sphere (a) just touch the ray? d = s_r, so s_r = 3. Then t_hc = 0, t_0 = t_1 = 5 and the touch point is (0, 0, 5).

### Practice 3: ray-plane

A ray starts at O = (0, 2, 0) with D = (0, −0.6, 0.8).

(a) Where does it hit the ground plane y = 0? Use the slab formula of slide 28 on the y component:

```
t = (b − O_y)/D_y = (0 − 2)/(−0.6) = 3.3333
P = O + t·D = (0, 2 − 2, 0 + 2.6667) = (0, 0, 2.6667)
```

(b) (extra, beyond the slides) Where does it hit the tilted plane through p_0 = (0, 0, 5) with unit normal n = (0, 0.6, −0.8)? A point P is on the plane when (P − p_0)·n = 0. Put P = O + tD in and solve:

```
t   = ((p_0 − O)·n) / (D·n)
D·n = 0 + (−0.6)(0.6) + (0.8)(−0.8) = −0.36 − 0.64 = −1
(p_0 − O)·n = (0, −2, 5)·(0, 0.6, −0.8) = −1.2 − 4 = −5.2
t   = −5.2 / −1 = 5.2
P   = (0, 2 − 3.12, 0 + 4.16) = (0, −1.12, 4.16)
check: (P − p_0)·n = (0, −1.12, −0.84)·(0, 0.6, −0.8) = −0.672 + 0.672 = 0 ✓
```

(c) A ray with D = (0.8, 0, 0.6) and the ground plane: D_y = 0, so the division is by zero. The ray is parallel to the plane and never hits it.

### Practice 4: reflection vector

A ray travelling along v = (0.8, −0.6, 0) hits a surface whose unit normal is n = (−0.6, 0.8, 0). Find the reflected direction.

```
v·n = 0.8·(−0.6) + (−0.6)·0.8 + 0 = −0.48 − 0.48 = −0.96
r   = v − 2(v·n)n = (0.8, −0.6, 0) + 1.92·(−0.6, 0.8, 0)
    = (0.8 − 1.152, −0.6 + 1.536, 0) = (−0.352, 0.936, 0)
check: |r| = √(0.1239 + 0.8761) = 1 ✓
       r·n = 0.2112 + 0.7488 = 0.96 = −v·n ✓   (both angles are acos(0.96) = 16.26°)
```

### Practice 5: sphere tracing walk-through

A scene is the union of two spheres: A with centre (0, 1.5, 6) and radius 2, and B with centre (1, 0, 3) and radius 0.5. A ray starts at (0, 0, 0) with direction (0, 0, 1). Sphere trace it with a hit threshold of 0.01. Which sphere is hit, and at what distance?

```
SDF_A(p) = |p − (0, 1.5, 6)| − 2
SDF_B(p) = |p − (1, 0, 3)| − 0.5
SDF(p)   = min(SDF_A(p), SDF_B(p))            (union)
each step: t ← t + SDF(p),  p = (0, 0, t)
```

| Step | t | SDF_A | SDF_B | SDF = min | Action |
|---|---|---|---|---|---|
| 0 | 0 | 4.1847 | 2.6623 | 2.6623 | move 2.6623 |
| 1 | 2.6623 | 1.6593 | 0.5555 | 0.5555 | move 0.5555 |
| 2 | 3.2178 | 1.1608 | 0.5234 | 0.5234 | move 0.5234 |
| 3 | 3.7412 | 0.7115 | 0.7447 | 0.7115 | move 0.7115 |
| 4 | 4.4527 | 0.1550 | 1.2636 | 0.1550 | move 0.1550 |
| 5 | 4.6077 | 0.0466 | 1.3934 | 0.0466 | move 0.0466 |
| 6 | 4.6543 | 0.0152 | 1.4330 | 0.0152 | move 0.0152 |
| 7 | 4.6695 | 0.0051 | 1.4461 | 0.0051 < 0.01 | **hit** |

Sample row: at step 1, p = (0, 0, 2.6623). SDF_A = √(1.5² + 3.3377²) − 2 = 3.6593 − 2 = 1.6593. SDF_B = √(1² + 0.3377²) − 0.5 = 1.0555 − 0.5 = 0.5555.

Answer: the ray hits **sphere A** (SDF_A is the small one at the end) at t ≈ 4.67. The exact value is 6 − √(4 − 2.25) = 4.6771. The ray never touches B: it passes B's centre at distance 1, so SDF_B never drops below 0.5. But B was the nearest surface for steps 0 to 2, so it forced smaller steps. Passing close to an object costs steps even without a hit.

### Practice 6: explain and illustrate how a ray tracer decides whether a point is in shadow, and why a BVH is needed.

**Shadow.** After the primary ray finds the hit point P, shoot a second ray, the **shadow ray**, from P towards the light. If the shadow ray hits any object before it reaches the light, the light is blocked and P is in shadow (it receives no direct light from that source). If nothing is in the way, P is lit and is shaded normally.

```
                 light  *  (0, 10, 0)
                       /:
                      / :
                     /  :
                    /  .-.
       shadow ray  /  (   )  blocker: centre (0, 5, 0), radius 1
       from B     /    '-'
                 /      |  the shadow ray from A is stopped by the blocker
                /       |
   ============B========A===========  ground (y = 0)
             lit     in shadow
        B = (4, 0, 0)   A = (0, 0, 0)
```

Numbers. From A, the shadow ray direction is (0, 1, 0) and the light is 10 away. Ray-sphere test: L = (0, 5, 0), t_ca = 5, d = 0 ≤ 1, t_0 = 5 − 1 = 4. Since 0 < 4 < 10, the blocker is between A and the light: A is in shadow. From B, the direction is (−4, 10, 0)/10.7703 = (−0.3714, 0.9285, 0). L = (−4, 5, 0), t_ca = (−4)(−0.3714) + 5·0.9285 = 6.128, d = √(41 − 6.128²) = √3.448 = 1.857 > 1: miss, so B is lit.

**BVH.** Every primary, shadow, reflection and refraction ray must find what it hits. Testing each ray against every triangle is too expensive. A bounding volume hierarchy wraps groups of triangles in boxes, and boxes in bigger boxes. A ray is first tested against a box (the cheap AABB test). If it misses the box, everything inside is skipped. Only the triangles in the few boxes the ray does enter are tested.

```
              [ scene box ]
               /         \
        [ box A ] hit   [ box B ] miss ✗  (all its triangles skipped)
         /     \
   [ A1 ] ✗   [ A2 ] hit → test its triangles only
```

---

## Common mistakes

- **Using a direction that is not unit length.** t_ca = L·r_d is a distance only when |r_d| = 1. Normalise first. A negative value under the square root in step 3 is the warning sign.
- **Computing L backwards.** L = s_c − r_o (centre minus origin). With the sign flipped, t_ca changes sign and every hit becomes a "behind the ray" miss.
- **Mixing up the two right-angled triangles.** d comes from |L| and t_ca. t_hc comes from s_r and d. Both use the same d.
- **Taking the far hit.** The visible hit is t_0 = t_ca − t_hc (minus). t_1 is where the ray leaves the sphere.
- **Stopping at t.** The question asks "where": finish with p = r_o + t_0·r_d.
- **Forgetting to normalise the normal.** n = (p − s_c)/s_r. Using p − s_c without dividing makes the reflection formula wrong by a factor of s_r².
- **Wrong sign or direction in the reflection formula.** With v pointing **towards** the surface, r = v − 2(v·n)n. Check that |r| = 1 and that r·n is positive.
- **Saying ray marching is "ray tracing with small steps".** State the real difference: no intersection formula, step and test, approximate, used for non-geometry.
- **Mixing up ray casting and ray tracing.** Casting stops at the first hit. Tracing bounces.
- **AABB without the swap.** For rays travelling in a negative direction, t_x0 > t_x1. Swap before comparing.
- **AABB entry and exit.** Entry is the **largest** of the near values, exit the **smallest** of the far values.
- **Union and intersection the wrong way round.** Union is **min**, intersection is **max**. Subtraction is max(A, −B), with the minus on the shape being removed.
- **Sign of an SDF.** Negative is inside, positive outside, zero on the surface.
- **Sphere SDF without the radius.** |x − c| is the distance to the centre. The SDF is |x − c| − r.
- **Calling Fresnel or the rendering equation a calculation topic.** Both are marked out of scope for the maths. Know what they are for.

---

## Check yourself

1. (MCQ) "Shoot ray, bounce ray, repeat" describes: (a) ray casting (b) ray tracing as a method (c) ray marching (d) rasterization.
2. (MCQ) In r(t) = o + t·d with a normalised d, t is: (a) a time in seconds (b) an angle (c) the distance from the origin to the point (d) the pixel index.
3. (Calculation) Screen aspect ratio 2, vertical FOV 60°, a pixel with NDC (−0.5, 0.25). Find the unit ray direction.
4. (Short) Why does the x component of camCoord get multiplied by the aspect ratio but the y component does not?
5. (Calculation) Ray O = (0, 0, 0), D = (1, 0, 0). Sphere C = (5, 3, 0), radius 3. Hit, miss or tangent? Give the point.
6. (MCQ) In the ray-sphere test, t_ca < 0 means: (a) the ray is tangent (b) the sphere centre is behind the ray origin (c) the origin is on the surface (d) the ray is not normalised.
7. (Short) In which right-angled triangle does `d² + t_hc² = radius²` hold? Name its three corners.
8. (Calculation) A ray hits a sphere with centre (2, 1, 6) and radius 2 at P = (2, 3, 6). The ray direction was v = (0.6, −0.8, 0). Find the normal and the reflected direction.
9. (Calculation) 2D box B_min = (1, 2), B_max = (3, 4). Ray O = (0, 0), D = (1, 1). Does it hit? Give the entry and exit points.
10. (MCQ) A BVH is built in order to: (a) remove noise (b) reduce the number of ray-geometry checks (c) compute the Fresnel coefficients (d) store the depth buffer.
11. (Short) List the three cases of the Whitted algorithm and what is done in each.
12. (MCQ) The coefficients k_t and k_r in C_out = C_t·k_t + C_r·k_r come from: (a) the rendering equation (b) the Fresnel equations (c) the Phong model (d) the BVH.
13. (Short) An image rendered at 16 spp looks grainy. Give two ways the lecture offers to fix it.
14. (Short) "The result is worse!" So why is ray marching used? Name two things from the lecture that are rendered with it.
15. (Short) In parallax mapping, what is marched against, and what are the two ways to improve the approximation?
16. (Calculation) Sphere SDF with c = (1, 2, 2), r = 2. Evaluate at x = (4, 6, 2) and at the origin. Is each point inside or outside?
17. (Calculation) At a point, SDF_A = −0.1 and SDF_B = 0.4. Give the union, intersection and "A minus B" values and say inside or outside for each.
18. (Short) Why can a sphere-tracing step never pass through a surface?
19. (Short) How is the normal obtained from an SDF in 3D?
20. (MCQ) Which approach to 3D reconstruction "takes a lot of pictures" and can use the open-source software COLMAP? (a) structured light scanning (b) laser scanning (c) photogrammetry (d) DeepSDF.

### Answers

1. **(b).** Slide 9: ray casting is "shoot ray, check for intersection"; ray marching is "shoot ray, march until finish".
2. **(c).** With |d| = 1, moving t along d covers a distance t.
3. tan(30°) = 0.5774. camCoord = (−0.5·2·0.5774, 0.25·0.5774, 1) = (−0.5774, 0.1443, 1). Length = √(0.3333 + 0.0208 + 1) = 1.1637. Direction = **(−0.4961, 0.1240, 0.8593)**.
4. NDC squeezes a wide rectangle into a 2 × 2 square. The screen is wider than it is tall by the aspect ratio, so x must be stretched back by that factor for pixels to be square. The vertical FOV already describes the y extent, so y needs no correction.
5. L = (5, 3, 0), t_ca = 5, |L|² = 34, d = √(34 − 25) = 3 = radius. **Tangent.** t_hc = 0, t = 5, point **(5, 0, 0)**.
6. **(b).** "No intersection, because the ray is pointing at an opposite direction" (slide 20).
7. The triangle with corners P0 (the hit point), M (the point on the ray closest to the centre) and C (the centre). The right angle is at M and the hypotenuse C–P0 is a radius.
8. N = (P − C)/2 = (0, 2, 0)/2 = **(0, 1, 0)**. v·N = −0.8. r = v − 2(−0.8)N = (0.6, −0.8, 0) + (0, 1.6, 0) = **(0.6, 0.8, 0)**.
9. t_x0 = 1, t_x1 = 3, t_y0 = 2, t_y1 = 4. No swap needed. t_x0 > t_y1? 1 > 4 no. t_y0 > t_x1? 2 > 3 no. **Hit.** t_0 = max(1, 2) = 2 → entry **(2, 2)**. t_1 = min(3, 4) = 3 → exit **(3, 3)**.
10. **(b).** "to reduce the number of checking" (slide 43).
11. Case 1, opaque diffuse: compute the colour with an illumination model such as Phong and cast shadow rays towards each light. Case 2, mirror-like: trace a reflection ray. Case 3, transparent: trace both a reflection ray and a refraction ray.
12. **(b).** Slide 54.
13. Sample more rays per pixel ("the more ray is sampled, the better result, and less noisy it is"), or keep the low sample count and apply a denoiser such as DLSS.
14. "Because we need to render something other than simply geometries." Examples: parallax mapping (a height map), volumetric clouds and volumetric lighting (density in a 3D texture or function), signed distance fields via sphere tracing.
15. The view ray is marched against a **height map**. Improve with **linear interpolation** between the last sample above and the first sample below, or with a **binary search** between them. (Also: march "a reasonable number of samples".)
16. x = (4, 6, 2): |(3, 4, 0)| − 2 = 5 − 2 = **3**, outside. Origin: |(−1, −2, −2)| − 2 = 3 − 2 = **1**, outside.
17. Union = min(−0.1, 0.4) = **−0.1**, inside. Intersection = max(−0.1, 0.4) = **0.4**, outside. A minus B = max(−0.1, −0.4) = **−0.1**, inside (the point is in A and not in B).
18. The SDF value is the distance to the **nearest** surface in any direction. A sphere of that radius around the current point contains no surface, and the step stays inside that sphere.
19. "Approximate it": sample the SDF at six points, one a small ε to each side of the point along x, y and z; take the three differences as a vector; normalise it.
20. **(c).** Slides 115–116. Structured light and laser scanning are 3D-scanner methods; DeepSDF is a learned SDF.

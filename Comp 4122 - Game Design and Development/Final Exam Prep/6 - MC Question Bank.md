# MC Question Bank

> 188 multiple-choice questions, grouped by lecture, each with the answer and a one-line reason.
> Section A of the 2025-26 paper was 10 multiple-choice questions worth 20% (2 marks each). The multiple-choice pages of the past papers were not released, so these questions are predictions. They are built from what the slides define, compare or count, and from the "Question" slides the lecturer put in his lectures.
> **New to a word or a symbol?** Look it up in `0b - Glossary.md`. For the maths basics, read `0a - Basics From Zero.md`.

**How to use this file.** Read a lecture note, then do that lecture's set here with the answers covered. Mark yourself. Under 80%: reread the parts of the note you missed and redo the set the next day. In the last two days, do the whole bank once from top to bottom.

**Technique for the real paper.** Two marks each, so about 3 minutes per question at most. Cross out the options that are clearly wrong first. Watch for the words NOT, always, only and never. If a question needs a calculation, write it out: the wrong options are usually the results of common slips (wrong order, forgotten half angle, forgotten division).

---

## Lecture 1 — Introduction and Basics

**1.1** In the lecture's diagram of the four elements of a game, which element is the most visible to the player?

- A. Technology
- B. Mechanics
- C. Story
- D. Aesthetics

**1.2** Why is game development described as a spiral (iterative) process and not a waterfall?

- A. Game engines are updated every year
- B. People do not have perfect imagination, so a design has to be tried as a prototype and then improved
- C. Publishers require a release every month
- D. Programmers and artists cannot work at the same time

**1.3** In game design, "verbs" are

- A. The lines of dialogue spoken by characters
- B. Commands in the scripting language
- C. The actions the player can take
- D. The names of the levels

**1.4** Defining a minimum set of verbs first, and deepening it later, mainly helps a team avoid

- A. Feature creep
- B. Z-fighting
- C. Gimbal lock
- D. Tunnelling

**1.5** The lecture compares a broom and dustpan with a Swiffer sweeper. The design lesson is that a good design

- A. Is as cheap as possible
- B. Hides its results until the task is finished
- C. Has as many features as possible
- D. Gives the user continuous feedback while they act

**1.6** A mesh is built from ___, and each of those is defined by three ___.

- A. quads; edges
- B. triangles; vertices
- C. voxels; normals
- D. vertices; triangles

**1.7** Unity uses which coordinate system?

- A. Right-handed: x right, y up, z toward the viewer
- B. Left-handed: z up, x forward, y right
- C. Left-handed: x right, y up, z forward
- D. Right-handed: z up, y forward, x right

**1.8** Unity builds a local matrix as L = T·R·S. Applied to a vertex, the operations happen in the order

- A. translate, rotate, scale
- B. rotate, scale, translate
- C. scale, translate, rotate
- D. scale, rotate, translate

**1.9** Unity applies its three Euler rotations in the order

- A. X, Y, Z
- B. Z, X, Y
- C. Y, X, Z
- D. Z, Y, X

**1.10** Why are 4×4 matrices (homogeneous form) used for 3D transformations?

- A. So that translation can also be written as a matrix and combined with rotation and scale by multiplication
- B. They are faster to multiply than 3×3 matrices
- C. GPUs cannot store 3×3 matrices
- D. The fourth row stores the colour of the vertex

**1.11** Two unit vectors have a dot product of 0.5. The angle between them is

- A. 30°
- B. 45°
- C. 60°
- D. 90°

**1.12** The length of the cross product a × b equals

- A. The area of the triangle with sides a and b
- B. The cosine of the angle between a and b
- C. The area of the parallelogram with sides a and b
- D. The projection of a onto b

**1.13** The dot product of a guard's forward vector and the unit direction to the player is −0.3. The player is

- A. Directly in front of the guard
- B. In front, a little to one side
- C. Exactly to the side
- D. Behind the guard

**1.14** T is a translation matrix and R is a rotation matrix. In general T·R ≠ R·T because

- A. Rotation matrices cannot be inverted
- B. Matrix multiplication is not commutative: rotating after moving swings the object around the origin
- C. Translation matrices are not square
- D. Unity stores them in different formats

### Answers — Lecture 1

| Q | Answer | Why |
|---|---|---|
| 1.1 | D | Aesthetics is the most visible, technology the least. Mechanics and story are in between. |
| 1.2 | B | Nobody can imagine a whole game perfectly, so decisions are made by looking at prototypes, round after round. |
| 1.3 | C | Verbs = what the player can do (jump, shoot, talk). |
| 1.4 | A | A small verb set that is deepened stops the design from growing without control. |
| 1.5 | D | With the Swiffer you see the cloth getting dirty as you clean: continuous feedback. |
| 1.6 | B | Mesh → triangles → three vertices each; a vertex is a vector. |
| 1.7 | C | Unity is left-handed: x right, y up, z forward. |
| 1.8 | D | The matrix nearest the vertex acts first: S, then R, then T. |
| 1.9 | B | Unity rotates about Z, then X, then Y. |
| 1.10 | A | A 3×3 matrix cannot translate. In 4×4 form, T, R and S all multiply into one matrix. |
| 1.11 | C | cos θ = 0.5, so θ = 60°. |
| 1.12 | C | \|a × b\| = \|a\|\|b\| sin θ = parallelogram area. The triangle is half of that. |
| 1.13 | D | A negative dot product means the angle is more than 90°: behind. |
| 1.14 | B | Order matters. T·R rotates first and then moves; R·T moves first and then rotates about the origin. |

---

## Lecture 2 — Animation

**2.1** Lerp(A, B, t) with A = 10, B = 30 and t = 0.25 is

- A. 12.5
- B. 15
- C. 20
- D. 25

**2.2** An easing function is used to

- A. Compress the animation file
- B. Convert Euler angles to quaternions
- C. Reshape t so that the motion accelerates or decelerates instead of moving at a constant rate
- D. Remove foot sliding

**2.3** Why are all the frames of a 2D animation stored on one sprite sheet?

- A. To reduce IO operations: one image is loaded instead of many
- B. To give each frame a higher resolution
- C. Because a GPU cannot draw separate images
- D. To allow skeletal animation

**2.4** In the blend-shape formula M = N + Σ wᵢDᵢ, the term Dᵢ is

- A. The neutral model
- B. The final morphed mesh
- C. The weight of pose i
- D. The difference between pose i and the neutral model

**2.5** Which technique fits facial expressions best?

- A. Sprite sheets
- B. Blend shapes
- C. Flow fields
- D. Swept shapes

**2.6** "Skinning" (binding) means

- A. Applying a texture to a mesh
- B. Baking the lighting into a texture
- C. Working out the skeletal weights: how much each joint affects each vertex
- D. Removing the faces the camera cannot see

**2.7** In linear blend skinning, a deformed vertex is

- A. Moved by its nearest joint only
- B. Looked up from a blend shape
- C. Found by casting a ray from the joint
- D. The weighted average of where each influencing joint would carry it

**2.8** A Bezier curve of order n = 3 has how many control points?

- A. 2
- B. 3
- C. 4
- D. 5

**2.9** A cubic Bezier curve is guaranteed to pass through

- A. All four control points
- B. Only the first and the last control point
- C. Only the two middle control points
- D. None of its control points

**2.10** Two Bezier pieces meet at a joint. The two handles at the joint point in exactly opposite directions but have different lengths. In the lecture's terms the joint is

- A. Broken (C0)
- B. Mirror (C1)
- C. Aligned (G1)
- D. Not continuous at all

**2.11** The de Casteljau algorithm finds a point on a Bezier curve by

- A. Repeated linear interpolation between neighbouring points
- B. Solving a cubic equation
- C. Sampling a noise function
- D. Integrating the velocity

**2.12** The tangent of a Bezier curve at parameter t is

- A. B(t) scaled to length 1
- B. The second derivative of B(t)
- C. P3 − P0
- D. The velocity B′(t) scaled to length 1

**2.13** An object is moved along a Bezier curve with t = time and visibly speeds up and slows down. The fix is

- A. More control points
- B. An arc-length table that turns distance travelled into t
- C. A higher frame rate
- D. A quaternion

**2.14** Compared with one long Bezier curve, a B-spline offers

- A. Localized control: moving one control point changes only a nearby part of the curve
- B. A curve that passes through every control point
- C. No need for a parameter t
- D. Fewer calculations per point in every case

**2.15** Inverse kinematics computes

- A. The end-effector position from given joint angles
- B. The skinning weights of a mesh
- C. The joint angles that put the end effector at a given position
- D. The blend-shape weights of a face

**2.16** A character must keep running with its legs while its upper body plays a waving animation. The right tool is

- A. A sprite sheet
- B. An easing function
- C. A lattice
- D. An animation layer with a mask

**2.17** Motion matching

- A. Records a real actor with infrared cameras
- B. Keeps searching a motion database for the pose that best continues the current motion
- C. Is another name for inverse kinematics
- D. Blends two key frames linearly

### Answers — Lecture 2

| Q | Answer | Why |
|---|---|---|
| 2.1 | B | (1 − 0.25)·10 + 0.25·30 = 7.5 + 7.5 = 15. |
| 2.2 | C | Easing replaces the straight-line t by a curve (ease in, ease out). |
| 2.3 | A | The slide's reason: one file, fewer IO operations. |
| 2.4 | D | Dᵢ = Pᵢ − N, the offsets of pose i from the neutral mesh. |
| 2.5 | B | Faces need many small local changes; blend shapes store them per vertex. Skeletons suit limbs. |
| 2.6 | C | Skinning = finding the joint weights for every vertex. |
| 2.7 | D | LBS: v′ = Σ wᵢ · (joint i's transform applied to v). |
| 2.8 | C | Order n has n + 1 control points. Cubic: 4. |
| 2.9 | B | It starts at P0 and ends at P3. P1 and P2 only pull the curve. |
| 2.10 | C | Same direction, different length = aligned = G1. Same direction and same length = mirror = C1. Free handles = broken = C0. |
| 2.11 | A | Lerp neighbouring points, then lerp the results, until one point is left. |
| 2.12 | D | "Tangent is simply the normalized velocity." |
| 2.13 | B | Equal steps in t are not equal distances. The table converts distance to t. |
| 2.14 | A | The slide's wording: "provide localized control". |
| 2.15 | C | FK: angles in, position out. IK: position in, angles out. |
| 2.16 | D | A layer plays a second animation on only the masked joints. |
| 2.17 | B | A is motion capture. Motion matching picks, moment by moment, the best next piece of recorded motion. |

---

## Lecture 3 — Rendering

**3.1** Which is the correct order of spaces in the rendering pipeline?

- A. local → view → world → clip → NDC → screen
- B. local → world → view → clip → NDC → screen
- C. world → local → view → NDC → clip → screen
- D. local → world → clip → view → NDC → screen

**3.2** The view matrix is

- A. The camera's own transformation matrix
- B. The projection matrix multiplied by the model matrix
- C. The inverse of the camera's transformation matrix
- D. The transpose of the projection matrix

**3.3** "Perspective division" means

- A. Dividing the screen into tiles
- B. Dividing x, y and z of the clip coordinate by its w
- C. Dividing the field of view by the aspect ratio
- D. Dividing the far plane distance by the near plane distance

**3.4** With the projection matrix used in this course (last row 0 0 1 0), the w of the clip coordinate equals

- A. The view-space depth z_e
- B. 1
- C. The near plane distance
- D. The NDC depth

**3.5** A vertex has NDC (0.2, −1.3, 0.5). It is

- A. Visible
- B. Not visible: beyond the far plane
- C. Not visible: closer than the near plane
- D. Not visible: below the bottom edge of the screen

**3.6** The camera's field of view is increased while everything else stays the same. On screen

- A. More of the scene is visible and objects look smaller
- B. Less of the scene is visible and objects look bigger
- C. Nothing changes except the depth precision
- D. Objects are clipped by the near plane sooner

**3.7** Back-face culling decides which triangles to skip by using

- A. The z-buffer
- B. The texture's alpha
- C. The winding order of the triangle's vertices on screen
- D. The distance to the far plane

**3.8** In rasterization, a "fragment" is

- A. A broken triangle
- B. A potential pixel produced when a triangle is rasterized
- C. A vertex that lies outside the frustum
- D. A piece of a texture atlas

**3.9** The z-buffer stores, for each pixel,

- A. The colour of the last triangle drawn
- B. The number of triangles covering it
- C. The normal of the surface
- D. The depth of the nearest fragment drawn so far

**3.10** Which change reduces z-fighting between distant surfaces?

- A. Moving the near plane farther from the camera
- B. Moving the near plane closer to the camera
- C. Moving the far plane much farther away
- D. Turning on back-face culling

**3.11** Which anti-aliasing method is a post-process that finds edges in the finished image and smooths them?

- A. SSAA
- B. MSAA
- C. FXAA
- D. LOD

**3.12** SSAA works by

- A. Blurring the depth buffer
- B. Rendering at a higher resolution and then downsampling
- C. Sampling the texture several times
- D. Drawing every triangle twice

**3.13** Barycentric coordinates (u, v, w) of a point inside a triangle

- A. Are the x, y, z of the point in world space
- B. Always sum to 0
- C. Are three weights that sum to 1, used to interpolate the vertices' data across the triangle
- D. Are the three edge lengths

**3.14** A normal map

- A. Moves vertices along their normals
- B. Stores per-pixel normals so that a flat surface is lit as if it had small bumps
- C. Stores the baked lighting of the scene
- D. Is the list of the vertex normals of a mesh

**3.15** How does a displacement map differ from a normal map?

- A. It really moves the geometry, while a normal map only changes the lighting
- B. It only works on transparent objects
- C. It is applied in the fragment shader, a normal map in the vertex shader
- D. It stores colours instead of vectors

**3.16** Deferred rendering

- A. Shades every fragment first and discards the hidden ones afterwards
- B. Skips the z-buffer completely
- C. Can only draw transparent objects
- D. First finds the visible fragments, then computes colour only for those

**3.17** According to the lecture, the default rendering paths are

- A. Unity deferred, Unreal forward
- B. Unity forward, Unreal deferred
- C. Both forward
- D. Both deferred

**3.18** Global illumination differs from local illumination because it also includes

- A. Textures
- B. Shadows from the main light only
- C. Indirect light that has bounced off other surfaces
- D. Anti-aliasing

**3.19** A lightmap is

- A. Lighting computed in advance (baked) and stored in a texture
- B. A map of where the lights are placed in the editor
- C. A depth image rendered from the light
- D. A list of the brightest pixels on screen

**3.20** On a screen 1920 pixels wide, an NDC x of 0.5 maps to pixel x

- A. 480
- B. 960
- C. 1440
- D. 1920

**3.21** Level of detail (LOD) means

- A. Drawing far objects with more triangles
- B. Swapping in simpler meshes as an object gets farther from the camera
- C. Storing several textures in one atlas
- D. Raising the resolution near the centre of the screen

**3.22** Which statement about the two main ways of rendering is correct?

- A. Ray tracing projects each triangle onto the screen and fills its pixels
- B. Rasterization cannot use a z-buffer
- C. Rasterization shoots a ray through each pixel
- D. Rasterization projects triangles onto the screen; ray tracing shoots rays through pixels and is the common choice for offline rendering

### Answers — Lecture 3

| Q | Answer | Why |
|---|---|---|
| 3.1 | B | Model matrix → view matrix → projection → divide by w → viewport. |
| 3.2 | C | The camera matrix places the camera in the world; its inverse brings the world into the camera's space. |
| 3.3 | B | NDC = (x_c, y_c, z_c) / w_c. |
| 3.4 | A | The last row copies z_e into w. Dividing by it makes far things small. |
| 3.5 | D | y = −1.3 is below −1. x and z are fine. |
| 3.6 | A | A wider angle squeezes more of the world onto the same screen. |
| 3.7 | C | Clockwise or counter-clockwise on screen tells front from back. (Unity: clockwise is the front.) |
| 3.8 | B | The slides call fragments "potential pixels": they still have to pass the depth test. |
| 3.9 | D | A new fragment is kept only if it is nearer than the stored depth. |
| 3.10 | A | Depth precision is spent near the near plane. Pushing the near plane out (or pulling the far plane in) leaves more precision for the distance. |
| 3.11 | C | FXAA works on the final image. SSAA and MSAA take extra samples while rendering. |
| 3.12 | B | Supersampling: render big, average down. Best quality, highest cost. |
| 3.13 | C | Colour, UV, normal and depth are interpolated with these weights. |
| 3.14 | B | The geometry stays flat; only the normal used for lighting changes. |
| 3.15 | A | Displacement feeds the vertex shader and changes the silhouette. A normal map does not. |
| 3.16 | D | "First, we find the seeable fragments. Then, we render the color." Good with many lights. |
| 3.17 | B | Unity: forward. Unreal: deferred. |
| 3.18 | C | Local = direct light only. Global = direct + indirect. |
| 3.19 | A | Baking moves the lighting cost from run time to build time. Only for static objects. |
| 3.20 | C | (0.5 + 1) / 2 × 1920 = 1440. |
| 3.21 | B | "Closer the object, the more detail." |
| 3.22 | D | A and C are swapped. Rasterization is the real-time standard. |

---

## Lecture 4 — Game Design Process

**4.1** MDA stands for

- A. Models, Design, Animation
- B. Mechanics, Dynamics, Aesthetics
- C. Motivation, Decision, Action
- D. Mechanics, Difficulty, Audience

**4.2** In the MDA framework, the player experiences a game starting from

- A. Mechanics
- B. Dynamics
- C. Aesthetics
- D. The source code

**4.3** In MDA, "dynamics" are

- A. The rules and data the designer writes
- B. The behaviour that appears at run time when the mechanics meet the player's inputs
- C. The emotions the player feels
- D. The physics engine

**4.4** "Backpropagating the design" in MDA means

- A. Starting from the code and hoping a good feeling appears
- B. Copying the mechanics of a successful game
- C. Testing the game backwards from the last level
- D. Deciding the target aesthetics first, then finding the dynamics and mechanics that produce them

**4.5** In Bartle's player types, the player who wants "points, higher levels, badges and equipment" is the

- A. Achiever
- B. Killer
- C. Socializer
- D. Explorer

**4.6** According to the lecture's figures for Bartle's types, the largest group of players is the

- A. Killers
- B. Achievers
- C. Explorers
- D. Socializers

**4.7** Natural Funativity Theory says that fun comes from

- A. Winning against other people
- B. Practising survival and social skills in a safe setting
- C. High-quality graphics
- D. Random rewards

**4.8** What mainly separates a game from a film or a book?

- A. Agency: the player's choices change what happens
- B. A longer running time
- C. Better graphics
- D. A story

**4.9** A "design bible" is

- A. A one-page drawing of the whole design
- B. A Wikipedia-like site edited by the team
- C. A massive, text-heavy design document that can run past 100 pages
- D. The list of the game's verbs

**4.10** The one-page design was proposed by

- A. Richard Bartle
- B. Stone Librande
- C. Clint Hocking
- D. Hiroshi Yamauchi

**4.11** Which pairing of problem-solving method and example game is correct?

- A. Double or cut in half — Shovel Knight
- B. Flipping the design — Civilization
- C. Solve the problem elsewhere — Halo 3
- D. Study player behaviors — Gears of War

**4.12** "Double or cut in half" advises a designer to

- A. Change a value by a large amount, so that the effect of the change is obvious
- B. Double the size of the team when the project is late
- C. Cut half of the features before release
- D. Tune values in steps of 1%

**4.13** In the Zelda: Breath of the Wild case study, guiding players only with the big towers made the open world feel

- A. Too difficult
- B. Linear, because everyone followed the same routes from tower to tower
- C. Too dark
- D. Too small

**4.14** In level prototyping (the blockout), the first pass uses

- A. Final meshes and lighting
- B. Concept art only
- C. Simple grey boxes to test layout and scale
- D. Motion-captured animation

### Answers — Lecture 4

| Q | Answer | Why |
|---|---|---|
| 4.1 | B | Mechanics → Dynamics → Aesthetics. |
| 4.2 | C | The player feels the aesthetics first. The designer builds from the mechanics. The two look at the game from opposite ends. |
| 4.3 | B | Mechanics = rules. Dynamics = what happens in play. Aesthetics = the feeling. |
| 4.4 | D | The designer can only change mechanics, so work backwards from the feeling you want. |
| 4.5 | A | Achievers collect progress. Killers want to beat others, socializers to meet people, explorers to discover the world. |
| 4.6 | D | Socializers about 80%, achievers and explorers about 10% each, killers under 1%. |
| 4.7 | B | Three overlapping kinds of fun follow from it: physical, mental and social. |
| 4.8 | A | Agency and the possibility space. A game also needs rules and feedback. |
| 4.9 | C | The other two formats are the design wiki (B) and the one-page design (A). |
| 4.10 | B | Stone Librande. |
| 4.11 | D | Correct pairs: quick iterations — Diablo; identify the constraints — Halo 3; double or cut in half — Civilization; flipping the design — Shovel Knight; solve the problem elsewhere — The Last of Us; solving multiple problems at once — New Super Mario Bros. Wii; study player behaviors — Gears of War. |
| 4.12 | A | Small changes are hard to feel. A big change shows at once whether the direction is right. |
| 4.13 | B | The fix: many small landmarks, the triangle rule for terrain, strong enemies and weather. |
| 4.14 | C | Lab W5 order: prototype (grey boxes), meshing, lighting, polish. |

---

## Lecture 6 — Procedural Content Generation

**6.1** Procedural content generation (PCG) means

- A. Content drawn by hand by an artist
- B. Content created by an algorithm
- C. Content downloaded from an asset store
- D. Content produced by a model trained on data

**6.2** A cube has 8 corners. How many vertices does it need for correct flat shading, and why?

- A. 8, because each corner is one vertex
- B. 12, one per edge
- C. 6, one per face
- D. 24, because each corner needs a different normal (and UV) for each of the 3 faces it touches

**6.3** For the road mesh, the sideways ("right") direction at a point on the curve is found from

- A. The cross product of the normal and the tangent
- B. The dot product of the normal and the tangent
- C. The sum of the normal and the tangent
- D. The derivative of the tangent

**6.4** A texture atlas is

- A. A map of the level
- B. A texture that stores depth
- C. One image that contains many smaller images
- D. A list of all the materials in the scene

**6.5** Why is white noise a poor choice for terrain height?

- A. It is too slow to compute
- B. Every sample is independent, so neighbouring heights are unrelated and the terrain is spiky
- C. It always returns the same value
- D. It only works in 1D

**6.6** Value noise is made by

- A. Random gradient vectors on a grid
- B. Summing sine waves
- C. Simulating water drops
- D. Random values on a coarse grid, with bilinear interpolation in between

**6.7** Perlin noise is a

- A. Gradient noise: it stores a random gradient vector at each grid point
- B. White noise
- C. Value noise with a bigger grid
- D. Constraint-solving algorithm

**6.8** In layered noise, lacunarity is

- A. The number of layers
- B. The offset added to the input
- C. The factor the frequency is multiplied by for each next octave
- D. The factor the amplitude is multiplied by for each next octave

**6.9** Two players enter the same seed in a procedurally generated game. They get

- A. The same world, because the seed fixes the random input
- B. Different worlds, because the generator is random
- C. The same terrain but different textures
- D. An error

**6.10** Why is a voxel world split into chunks?

- A. Because a mesh cannot hold more than 8 cubes
- B. So that only the nearby parts need to be generated and only a changed chunk needs its mesh rebuilt
- C. To make each cube a separate object
- D. To avoid using noise

**6.11** In marching cubes, the position of a surface vertex along a cube edge is found by

- A. Always taking the edge's midpoint
- B. Picking a random point on the edge
- C. Using the corner with the larger density
- D. Inverse linear interpolation of the two corner densities to the surface level

**6.12** Wave Function Collapse is

- A. A noise function
- B. A physics simulation of water
- C. A constraint-solving algorithm: cells are fixed one at a time and the options of their neighbours are reduced so that neighbours always fit
- D. A method for compressing meshes

**6.13** In Wave Function Collapse, the next cell to collapse is normally

- A. The cell with the fewest remaining possible states
- B. The cell with the most remaining possible states
- C. The top-left cell
- D. A random cell

**6.14** For generating plants and trees, the lecture suggests

- A. Marching cubes
- B. L-systems
- C. Hydraulic erosion
- D. Texture atlases

**6.15** Which statement about PCG and AIGC is correct?

- A. They are two names for the same thing
- B. PCG needs a large training set
- C. AIGC always gives the same output for the same input
- D. PCG follows rules written by a developer; AIGC comes from a model trained on data

**6.16** In the lab's voxel terrain, `grassHeight` is sampled from the noise with an offset of (100, 100) so that

- A. The grass is 100 blocks above the rock
- B. The terrain is 100 times larger
- C. It reads a different part of the noise from `rockHeight`, so the two heights are not identical
- D. The noise repeats every 100 blocks

### Answers — Lecture 6

| Q | Answer | Why |
|---|---|---|
| 6.1 | B | "Create content (data) algorithmically." D describes AIGC. |
| 6.2 | D | A vertex is position + normal + UV. Sharing a corner between faces averages the normals and the lighting looks wrong. (The lab's `AddVoxel` goes further and adds 36: 6 faces × 2 triangles × 3.) |
| 6.3 | A | Binormal = normal × tangent: perpendicular to both. |
| 6.4 | C | Each block face picks its tile with a UV offset. |
| 6.5 | B | Terrain needs coherent noise: nearby inputs give nearby outputs. |
| 6.6 | D | A is Perlin noise. |
| 6.7 | A | "A gradient noise that uses gradient vector." |
| 6.8 | C | Lacunarity scales frequency (usually 2). Persistence scales amplitude (D, usually 0.5). |
| 6.9 | A | A generator is deterministic for a given seed. That is how worlds can be shared. |
| 6.10 | B | World → chunks → voxels. One mesh per chunk. |
| 6.11 | D | t = (surface − a) / (b − a). It gives smooth terrain instead of steps. |
| 6.12 | C | The slide calls it "a constraint-solving algorithm that is used for PCG". |
| 6.13 | A | Start where there is least freedom; that makes contradictions less likely. |
| 6.14 | B | An L-system is a grammar whose output is drawn as branches. |
| 6.15 | D | The lecture keeps the two apart: PCG is rules, AIGC is a trained model. |
| 6.16 | C | Without the offset both layers would use the same numbers. |

---

## Lecture 7 — Shader

**7.1** Standard alpha blending computes the new colour as

- A. α·c_source + (1 − α)·c_destination
- B. c_source + c_destination
- C. α·c_source × c_destination
- D. (1 − α)·c_source + α·c_destination

**7.2** Why are transparent objects a problem for the z-buffer algorithm?

- A. They have no depth
- B. The z-buffer keeps only the nearest surface per pixel, but a transparent surface must be blended with what is behind it, so drawing order matters
- C. They use too many triangles
- D. They cannot have textures

**7.3** Classically, how many Porter-Duff compositing operators are there?

- A. 4
- B. 8
- C. 12
- D. 16

**7.4** Depth peeling handles transparency by

- A. Sorting the triangles on the CPU
- B. Making every object opaque
- C. Turning the z-buffer off
- D. Rendering the scene several times and extracting the layers one by one

**7.5** The depth texture that a shader reads comes from

- A. The z-buffer
- B. The normal map
- C. The light map
- D. The texture atlas

**7.6** The outline of a toon shader is commonly made by

- A. Drawing the mesh with a bloom effect
- B. Lowering the texture resolution
- C. Drawing a second copy of the mesh pushed out along its normals, with the faces flipped, in black
- D. Increasing the alpha at the edges of the screen

**7.7** The lighting of a toon shader differs from normal diffuse lighting because

- A. It ignores the light direction
- B. N·L is turned into a few flat steps instead of a smooth gradient
- C. It uses ray tracing
- D. It needs HDR

**7.8** A shader that projects a texture onto whatever surface lies inside a proxy cube (bullet holes, blood, paint) is a

- A. Triplanar shader
- B. Fur shader
- C. Toon shader
- D. Decal shader

**7.9** In the decal shader, the depth texture is needed in order to

- A. Rebuild the position of the surface behind the proxy cube's pixel, so it can be moved into the cube's object space and used as the texture coordinate
- B. Sort the decals from back to front
- C. Make the decal glow
- D. Compute the decal's shadow

**7.10** Triplanar projection is useful when

- A. A mesh has very good UVs already
- B. The object is transparent
- C. A surface is procedurally generated or has no usable UVs, such as terrain or caves
- D. The scene has more than three lights

**7.11** In the lecture, fur is rendered with

- A. One very dense mesh of hairs
- B. Shells: the same mesh drawn in several passes, each a little larger
- C. A normal map only
- D. A decal

**7.12** HDR differs from LDR because

- A. It uses more pixels
- B. It needs no lighting
- C. It stores colours as integers
- D. Its colour values can exceed 1

**7.13** Tone mapping

- A. Maps HDR values into the 0 to 1 range that a screen can show
- B. Adds a glow around bright areas
- C. Converts a colour image to greyscale
- D. Maps a texture onto three planes

**7.14** Compared with a reflection probe, screen-based (screen-space) reflection

- A. Is baked in advance
- B. Reflects objects that are behind the camera
- C. Handles a dynamic scene, but can only reflect what is visible on the screen
- D. Needs a second camera for every mirror

**7.15** A reflection probe

- A. Traces a ray for every pixel
- B. Bakes the surrounding environment into a cube map
- C. Renders the scene mirrored below the floor
- D. Blurs the bright pixels of the screen

**7.16** In the lab's force-field shader, `my_z = i.screenPos.w` gives

- A. The alpha of the shield
- B. The depth stored in the depth texture
- C. The height of the fragment above the ground
- D. The eye depth of the shield fragment itself

**7.17** Grass that sways in the wind is animated most cheaply by

- A. Moving the vertices in the vertex shader with a function of time
- B. A skeleton with a bone for each blade
- C. A physics simulation of each blade
- D. A blend shape for each blade

### Answers — Lecture 7

| Q | Answer | Why |
|---|---|---|
| 7.1 | A | Source = the new fragment, destination = what is already in the frame buffer. |
| 7.2 | B | So transparent objects are drawn after the opaque ones, sorted from back to front. |
| 7.3 | C | "Classically, there are twelve rules." |
| 7.4 | D | "We get the layers one by one", then blend them in the correct order. |
| 7.5 | A | "Secretly from the z-buffer." In Unity it is `_CameraDepthTexture`. |
| 7.6 | C | The enlarged black shell shows only around the silhouette. |
| 7.7 | B | The slide's code: `NdotL > 0 ? 1 : 0`. |
| 7.8 | D | Asked in the 2025-26 paper. "Typically, it is done by a proxy object (e.g. cube)." |
| 7.9 | A | Depth → position of the real surface → world-to-object (w2o) of the cube → use its local coordinates as UV. |
| 7.10 | C | It textures by world position along the three axes and blends by the normal. |
| 7.11 | B | "We use something called shell, and perform multiple passes with the shader." |
| 7.12 | D | LDR is clamped to 0..1. HDR can represent the sun being far brighter than a lamp. |
| 7.13 | A | B is bloom. |
| 7.14 | C | SSR ray-marches the depth buffer. Anything off screen or hidden cannot appear in the reflection. |
| 7.15 | B | Cheap at run time, but a changed environment is not reflected. |
| 7.16 | D | The projection copies view depth into w. `background_z` (from the depth texture) minus `my_z` is `deltaDepth`. |
| 7.17 | A | Vertex movement in the vertex shader costs almost nothing and needs no skeleton. |

---

## Lecture 8 — Rotation

**8.1** Gimbal lock is

- A. A rounding error in the rotation matrix
- B. Two of the three rotation axes becoming aligned, so that one degree of rotational freedom is lost
- C. The camera clipping through a wall
- D. A quaternion that is not normalised

**8.2** With three Euler rotations applied in a fixed order, gimbal lock happens when

- A. The first rotation reaches 180°
- B. The last rotation reaches 90°
- C. All three rotations are equal
- D. The middle rotation reaches 90°

**8.3** A civilian airplane simulator must keep using Euler angles. Which arrangement avoids gimbal lock in normal flight?

- A. Roll (z) inner, pitch (x) middle, yaw (y) outer, because the plane's pitch never gets near 90°
- B. Pitch (x) inner, yaw (y) middle, roll (z) outer, because the plane rarely yaws
- C. Yaw (y) inner, roll (z) middle, pitch (x) outer, because the plane never rolls
- D. Any order works for an airplane

**8.4** A quaternion has

- A. Three real parts and one imaginary part
- B. Two real parts and two imaginary parts
- C. One real part and three imaginary parts
- D. Four imaginary parts

**8.5** The quaternion for a rotation of 90° about the y-axis is

- A. 0 + 1j
- B. 0.7071 + 0.7071j
- C. 0.5 + 0.8660j
- D. 0.7071 + 0.7071i

**8.6** A point p is rotated by a unit quaternion q with

- A. p′ = q p
- B. p′ = p q
- C. p′ = q* p q*
- D. p′ = q p q*

**8.7** Which product is correct?

- A. ij = −k
- B. ji = −k
- C. jk = −i
- D. i² = 1

**8.8** The identity quaternion ("no rotation") is

- A. 1 + 0i + 0j + 0k
- B. 0 + 0i + 0j + 0k
- C. 0 + 1i + 1j + 1k
- D. 1 + 1i + 1j + 1k

**8.9** The conjugate of q = 0.5 + 0.5i − 0.5j + 0.5k is

- A. −0.5 + 0.5i − 0.5j + 0.5k
- B. −0.5 − 0.5i + 0.5j − 0.5k
- C. 0.5 − 0.5i + 0.5j − 0.5k
- D. 0.5 + 0.5i + 0.5j + 0.5k

**8.10** Compared with a plain LERP of two rotation quaternions, SLERP

- A. Is cheaper to compute
- B. Moves along the arc of the unit sphere at a constant angular speed
- C. Needs Euler angles
- D. Only works for rotations about the same axis

**8.11** In the SLERP formula, θ is

- A. The rotation angle of the first quaternion
- B. Half the rotation angle of the second quaternion
- C. The time that has passed
- D. The angle between the two quaternions, from cos θ = qA · qB

**8.12** Which is an advantage of Euler angles over quaternions?

- A. They never suffer from gimbal lock
- B. They interpolate smoothly along the shortest path
- C. They are intuitive: three angles a person can read and edit
- D. They need fewer multiplications to combine

**8.13** A LookAt rotation matrix is built directly from

- A. The object's Right, Up and Forward vectors
- B. Three Euler angles
- C. A quaternion and its conjugate
- D. The projection matrix

### Answers — Lecture 8

| Q | Answer | Why |
|---|---|---|
| 8.1 | B | Two rings line up, the system has only two independent turns left. |
| 8.2 | D | At 90° the middle rotation swings the inner axis onto the outer axis. |
| 8.3 | A | Put the angle that never reaches 90° in the middle. A civilian plane does not fly straight up or straight down. Asked in the 2025-26 paper. |
| 8.4 | C | q = w + xi + yj + zk. |
| 8.5 | B | Half angle: cos 45° + sin 45° j. A is 180°. C is 120°. D is 90° about x. |
| 8.6 | D | The "sandwich" product. |
| 8.7 | B | ij = k, jk = i, ki = j; reversing the order flips the sign. i² = −1. |
| 8.8 | A | cos 0° = 1 and no vector part. |
| 8.9 | C | Keep the scalar, negate i, j and k. |
| 8.10 | B | LERP cuts straight through the sphere: the result must be renormalised and the speed is uneven. |
| 8.11 | D | A common slip is to put the rotation angle there. |
| 8.12 | C | A and B are advantages of quaternions. |
| 8.13 | A | The three direction vectors are the columns of the rotation. Traditionally used as a view matrix. |

---

## Lecture 9 — Game AI

**9.1** The basic loop of a game agent is

- A. Plan, Render, Collide
- B. Sense, Think, Act
- C. Load, Update, Draw
- D. Search, Sort, Select

**9.2** Compared with academic AI, the main aim of game AI is to

- A. Always find the optimal move
- B. Use as much computation as possible
- C. Learn from large data sets
- D. Be fun and believable at a low computing cost

**9.3** The main weakness of a finite state machine as an AI grows is

- A. State explosion: the number of states and transitions becomes hard to manage
- B. It cannot have more than four states
- C. It needs a neural network
- D. It cannot react to the player

**9.4** In a behaviour tree, a Selector node

- A. Runs all its children at the same time
- B. Succeeds only if every child succeeds
- C. Tries its children in order and succeeds as soon as one child succeeds
- D. Picks a random child

**9.5** In a behaviour tree, a Sequence node

- A. Succeeds as soon as one child succeeds
- B. Runs its children in order and fails as soon as one child fails
- C. Never fails
- D. Runs only its last child

**9.6** The Sims chooses what a character does next mainly with

- A. A flow field
- B. A navigation mesh
- C. A decision tree with one branch per task
- D. A utility system: every possible task gets a score

**9.7** In a utility system, why might the score be used as a probability instead of always picking the highest score?

- A. So that agents with similar needs do not all do the same thing at the same time
- B. To make the code shorter
- C. To guarantee the best choice
- D. To avoid computing the scores

**9.8** Dijkstra's algorithm expands next the unvisited node with

- A. The smallest heuristic H
- B. The largest distance D
- C. The smallest known distance D from the start
- D. The most neighbours

**9.9** In the lecture's A\*, the estimated cost of a neighbour b reached from the current node c is

- A. F(b) = H(b)
- B. F(b) = D(c) + e + H(b)
- C. F(b) = D(c) − H(b)
- D. F(b) = e × H(b)

**9.10** According to the lecture, A\* is guaranteed to return the shortest path only if

- A. The grid is square
- B. Diagonal moves are forbidden
- C. The start and the target are in the same room
- D. The heuristic cost is never higher than the actual cost

**9.11** With a cell size of 10, the Manhattan distance between two cells that are 3 columns and 2 rows apart is

- A. 50
- B. 36.06
- C. 30
- D. 60

**9.12** If the heuristic of A\* is 0 for every node, A\* behaves like

- A. Depth-first search
- B. A random walk
- C. Dijkstra's algorithm
- D. A flow field

**9.13** A navigation mesh

- A. Is the mesh used to draw the level
- B. Describes the walkable area with polygons, and path finding runs on the graph of those polygons
- C. Stores one direction per grid cell
- D. Is only used for flying enemies

**9.14** Why are the polygons of a navigation mesh convex?

- A. Convex polygons render faster
- B. Concave polygons cannot be stored
- C. Convex polygons have fewer vertices
- D. Inside a convex polygon an agent can walk in a straight line between any two points without leaving it

**9.15** Hundreds of units must all move to the same target. The technique that computes the path information once for all of them is

- A. A flow field
- B. One A\* search per unit
- C. A behaviour tree
- D. An influence map

**9.16** In Goal-Oriented Action Planning (GOAP), the developer provides

- A. The exact order of actions
- B. A trained neural network
- C. A goal and a set of actions with preconditions and effects; a planner finds the sequence
- D. A state machine for each enemy

**9.17** In the lecture's influence maps, the tension map is

- A. My influence minus the opponent's influence
- B. My influence plus the opponent's influence
- C. The opponent's influence only
- D. The number of units in the cell

**9.18** According to the lecture, an RTS AI should send its soldiers to where

- A. Its vulnerability is lowest
- B. The tension is lowest
- C. Its own influence is highest
- D. The tension is highest

### Answers — Lecture 9

| Q | Answer | Why |
|---|---|---|
| 9.1 | B | Sense the world, decide, then act. |
| 9.2 | D | Games need AI that looks intelligent and is cheap and controllable, not AI that is optimal. |
| 9.3 | A | Every new behaviour adds transitions to many states. Hierarchical FSMs and behaviour trees help. |
| 9.4 | C | Selector = "or": the first child that works. |
| 9.5 | B | Sequence = "and": all steps must work, in order. |
| 9.6 | D | "Actions are driven by utility. Utility is measured by a score." |
| 9.7 | A | Weighted random choice keeps behaviour sensible but varied. |
| 9.8 | C | It has no idea where the target is, so it spreads out evenly. |
| 9.9 | B | D(c) = cost so far, e = cost of the step, H(b) = heuristic estimate to the target. |
| 9.10 | D | Slide wording: "only guarantees if the heuristic cost is always lower than the actual cost". |
| 9.11 | A | 10 × (3 + 2) = 50. B is the Euclidean distance. |
| 9.12 | C | With no heuristic, the lowest F is just the lowest D. |
| 9.13 | B | Fewer nodes than a grid, and it follows the real shape of the walkable area. |
| 9.14 | D | So a path only needs to be planned from polygon to polygon. |
| 9.15 | A | Each cell stores the direction toward the target; every unit just reads its cell. |
| 9.16 | C | "We convert the logic of the AI as a path finding problem." |
| 9.17 | B | Influence = mine − theirs. Tension = mine + theirs. Vulnerability = tension − influence. |
| 9.18 | D | Slide 102: soldiers to the highest tension; defences where vulnerability is highest; vulnerable objects where it is lowest; expand where tension is lowest. |

---

## Lecture 10 — Game Physics

**10.1** Kinematics differs from dynamics because kinematics

- A. Uses forces and mass
- B. Describes motion (position, velocity, acceleration) without considering forces
- C. Only applies to rotating objects
- D. Needs a collision mesh

**10.2** Movement code writes `position += velocity * Time.deltaTime`. Multiplying by `Time.deltaTime`

- A. Smooths the player's input
- B. Converts degrees to radians
- C. Applies gravity
- D. Makes the speed independent of the frame rate

**10.3** In Unity, physics code belongs in

- A. `FixedUpdate()`, which is called at regular fixed intervals
- B. `Update()`, which is called once per rendered frame
- C. `Start()`
- D. `OnGUI()`

**10.4** Euler's method estimates the next state by

- A. Solving the equations of motion exactly
- B. Averaging the previous two states
- C. Following the tangent (current rate of change) for one time step
- D. Looking the answer up in a table

**10.5** "Error creep" in a physics simulation is

- A. A bug in the collision mesh
- B. The accumulation of the small error made at every time step
- C. A character moving slowly
- D. The delay between input and display

**10.6** Which change reduces the error of Euler's method?

- A. A larger time step
- B. A higher screen resolution
- C. More objects in the scene
- D. A smaller time step (or several sub-steps per frame)

**10.7** An impulse differs from a force because an impulse

- A. Changes the velocity instantly, in one frame
- B. Acts continuously over many frames
- C. Does not depend on mass
- D. Only acts downward

**10.8** In the spring force F = −kx, the minus sign means that

- A. The spring gets weaker over time
- B. The spring has negative mass
- C. The force points back toward the rest position
- D. Energy is being lost

**10.9** Why do physics engines prefer convex collision shapes?

- A. Convex shapes look better
- B. Collision detection is much more efficient for convex shapes than for concave ones
- C. Concave shapes cannot be drawn
- D. Convex shapes have no normals

**10.10** An AABB is

- A. A box that rotates with the object
- B. A sphere around the object
- C. The convex hull of the object
- D. A box that fully contains the object and whose sides stay parallel to the x, y and z axes

**10.11** Compared with an AABB, an OBB

- A. Fits a rotated object more tightly but is more expensive to test
- B. Is always larger
- C. Is cheaper to test
- D. Cannot be used in 3D

**10.12** The separating axis theorem says that two convex shapes do NOT collide if

- A. Their projections overlap on every axis
- B. Their centres are different
- C. There is at least one axis on which their projections do not overlap
- D. They have different numbers of vertices

**10.13** In collision detection, the broad phase

- A. Computes the exact contact point and normal
- B. Cheaply removes the pairs of objects that cannot possibly collide
- C. Resolves the collision by pushing the objects apart
- D. Runs only for the player

**10.14** Tunnelling happens because

- A. The mesh has a hole
- B. The object has no collider
- C. Gravity is too strong
- D. Collision is only checked at discrete time steps, so a fast or small object can jump over a thin obstacle between two steps

**10.15** Which is NOT one of the fixes for tunnelling?

- A. Make the small object larger
- B. Use a shorter time step
- C. Make the object move faster
- D. Use a swept shape (test the whole path of the movement)

**10.16** In the lecture, a Voronoi diagram (built with the help of the Bowyer-Watson algorithm for Delaunay triangulation) is used for

- A. Breaking an object into pieces (fracture)
- B. Anti-aliasing
- C. Path smoothing
- D. Tone mapping

### Answers — Lecture 10

| Q | Answer | Why |
|---|---|---|
| 10.1 | B | Kinematics: "move for move sake". Dynamics: motion that comes from forces and mass. |
| 10.2 | D | speed × time of the last frame = distance for this frame, whatever the frame rate. |
| 10.3 | A | Default every 0.02 s. A fixed step keeps the simulation stable and repeatable. |
| 10.4 | C | next = current + h × current slope. |
| 10.5 | B | Each step is slightly wrong and the errors pile up. |
| 10.6 | D | The error per step grows with the step size. |
| 10.7 | A | "Instantaneous push … to be applied in one frame": a jump, an explosion, a hit. |
| 10.8 | C | A restoring force. Energy loss (D) is the job of the damping term. |
| 10.9 | B | Tests such as the separating axis theorem only work for convex shapes. Concave meshes are split into convex parts. |
| 10.10 | D | Stored as a min corner and a max corner. A is an OBB. |
| 10.11 | A | The usual trade: tighter fit, more work per test. |
| 10.12 | C | One separating axis is enough to rule a collision out. |
| 10.13 | B | Broad phase: "maybe" or "definitely not". Narrow phase: the definitive answer. |
| 10.14 | D | "If a collision does not occur at the specific time step, it did not happen at all." |
| 10.15 | C | Faster makes it worse. The slide's fixes: larger object, slower object, shorter time step; and swept shapes. |
| 10.16 | A | Voronoi cells become the fragments of the broken object. |

---

## Lecture 11 — Ray Tracing

**11.1** A ray is written as

- A. P = O × D
- B. P = O + t·D
- C. P = t·O + D
- D. P = O − D

**11.2** Match the lecture's three descriptions: "Shoot ray, check for intersection" / "Shoot ray, bounce ray, repeat" / "Shoot ray, march until finish".

- A. Ray tracing / ray marching / ray casting
- B. Ray marching / ray casting / ray tracing
- C. Ray casting / ray marching / ray tracing
- D. Ray casting / ray tracing / ray marching

**11.3** A shadow ray is shot from

- A. The hit point toward a light, to test whether the light is blocked
- B. The light toward the camera
- C. The camera through the pixel
- D. The hit point along the mirror direction

**11.4** In the geometric ray-sphere test, t_ca = L · D is negative (and the ray starts outside the sphere). This means

- A. The ray hits the sphere twice
- B. The ray touches the sphere at one point
- C. The sphere is behind the ray's origin, so the ray misses
- D. The ray starts at the centre of the sphere

**11.5** In the same test, d is the shortest distance from the sphere's centre to the ray and R is the radius. The ray misses when

- A. d < R
- B. d > R
- C. d = 0
- D. d = R/2

**11.6** The reflected direction of a ray with direction v at a surface with unit normal n is

- A. r = v + 2(v · n) n
- B. r = 2(v · n) n
- C. r = n − v
- D. r = v − 2(v · n) n

**11.7** A ray starts at the origin with direction (0, 0, 1). A sphere has its centre at (0, 0, 10) and radius 2. The first hit is at t =

- A. 8
- B. 10
- C. 12
- D. 2

**11.8** The Whitted algorithm is

- A. A method for building a BVH
- B. A denoiser
- C. The classic recursive ray tracer: at each hit it may spawn reflection, refraction and shadow rays
- D. A ray-triangle intersection test

**11.9** A bounding volume hierarchy (BVH) speeds up ray tracing because

- A. If a ray misses a box, everything inside that box can be skipped
- B. It removes the need for normals
- C. It makes every object a sphere
- D. It lowers the screen resolution

**11.10** Which describes the main loops of the two rendering approaches correctly?

- A. Both loop over triangles first
- B. Rasterization: for each triangle, find the pixels it covers. Ray tracing: for each pixel, find the objects its ray hits
- C. Rasterization: for each pixel, find the objects. Ray tracing: for each triangle, find the pixels
- D. Both loop over lights first

**11.11** A signed distance function returns, for a point,

- A. The colour of the nearest surface
- B. The number of surfaces around it
- C. The distance to the camera
- D. The distance to the nearest surface, negative when the point is inside the shape

**11.12** With signed distance functions, the union of two shapes is

- A. min(d1, d2)
- B. max(d1, d2)
- C. d1 + d2
- D. max(d1, −d2)

**11.13** In sphere tracing, the length of each step along the ray is

- A. A fixed small constant
- B. Half the previous step
- C. The value of the signed distance function at the current point
- D. The distance to the far plane

**11.14** A path-traced image rendered with very few samples per pixel (spp) looks

- A. Blurry
- B. Noisy (grainy), so a denoiser such as DLSS is used to clean it
- C. Too dark everywhere
- D. Exactly the same as with many samples

**11.15** Parallax mapping makes a flat surface look deep by

- A. Adding real triangles
- B. Using a second camera
- C. Baking shadows into the texture
- D. Marching the view ray through a height map to find where it would hit

**11.16** Which technique stores a scene as a large number of fuzzy coloured 3D blobs?

- A. 3D Gaussian splatting
- B. Photogrammetry
- C. A point cloud from a sensor
- D. Marching cubes

### Answers — Lecture 11

| Q | Answer | Why |
|---|---|---|
| 11.1 | B | Origin plus distance times direction. |
| 11.2 | D | The slide's "family" of ray methods, in that order. |
| 11.3 | A | If something is hit before the light, the point is in shadow. |
| 11.4 | C | t_ca is how far along the ray the closest approach is. Negative = behind. |
| 11.5 | B | The ray passes farther from the centre than the radius. d = R is a graze, d < R is two hits. |
| 11.6 | D | Subtract twice the part of v that goes into the surface. |
| 11.7 | A | t_ca = 10, d = 0, t_hc = 2, t0 = 10 − 2 = 8. (12 is the exit.) |
| 11.8 | C | It "defines the rules for the generation of rays and coloring of pixels" and creates a tree of rays. |
| 11.9 | A | It cuts the number of intersection tests from "every triangle" to a few boxes and a few triangles. |
| 11.10 | B | This is the basic difference between the two. |
| 11.11 | D | Zero on the surface, positive outside, negative inside. |
| 11.12 | A | Union = min. Intersection = max (B). Subtraction A − B = max(dA, −dB) (D). |
| 11.13 | C | Nothing is closer than that distance, so the step can never pass through a surface. |
| 11.14 | B | Too few random samples give noise. More samples or a denoiser fix it. |
| 11.15 | D | "Use a height map to find where the intersection is." No new geometry. |
| 11.16 | A | Photogrammetry rebuilds shape from many photos. NeRF stores the scene in a neural network. |

---

## Lecture 12 — Game Design Theory

**12.1** The Game Experience Questionnaire (GEQ) is

- A. A test of the player's reaction time
- B. A survey used to evaluate a game scientifically, with core, social presence, post-game and in-game modules
- C. A list of bugs
- D. A sales forecast

**12.2** Ludonarrative dissonance is

- A. A sound bug
- B. A conflict between two players
- C. A contradiction between what the gameplay makes the player do and what the story says
- D. A level that is too hard

**12.3** Loss aversion means that

- A. Players never accept any loss
- B. A gain feels stronger than an equal loss
- C. Players avoid difficult games
- D. A loss hurts more than an equal gain pleases

**12.4** According to the lecture, people are

- A. Risk-averse for gains and risk-seeking for losses
- B. Risk-seeking for gains and risk-averse for losses
- C. Risk-averse in every situation
- D. Risk-seeking in every situation

**12.5** World of Warcraft changed its rested-XP system from "a 50% penalty when unrested" to "a 100% bonus when rested". Players went from hating it to loving it because

- A. The new system gave much more XP
- B. The numbers were the same, but a penalty was reframed as a bonus
- C. The feature was removed
- D. The game became shorter

**12.6** In the lecture's terms, immersion belongs to ___ and presence belongs to ___.

- A. the user; the system
- B. the story; the graphics
- C. the system; the user
- D. the designer; the publisher

**12.7** A player whose skill is high while the challenge is low will feel

- A. Anxiety
- B. Flow
- C. Presence
- D. Boredom

**12.8** The ideal difficulty curve inside the flow channel is

- A. Wavy: tension rises and is released, while the overall level climbs
- B. A flat horizontal line
- C. A straight line going up steeply
- D. A line going down

**12.9** In the information processing model, what lets information pass from sensory memory into working memory?

- A. Rehearsal
- B. Reinforcement
- C. Attention
- D. Long-term memory

**12.10** A "meaningful choice" is one that

- A. Has many options
- B. Is perceived by the player to have significant consequences
- C. Is hidden from the player
- D. Always changes the ending

**12.11** "Convexity" in a branching story means

- A. Every choice doubles the number of story lines to the end
- B. There are no choices
- C. Only the last choice matters
- D. The story opens from one path into many and then narrows back to one

**12.12** Which is a weak kind of choice?

- A. Dramatic
- B. Weighted
- C. Hollow
- D. Orthogonal

**12.13** Mario Kart's blue shell is an example of

- A. Play equity: helping players who are behind so that nobody loses all the time
- B. Ludonarrative dissonance
- C. Loss aversion
- D. Cognitive overload

**12.14** Which game is "generally credited as the first video game" in the lecture?

- A. Pong
- B. Space Invaders
- C. Pac-Man
- D. Tennis for Two (1958)

**12.15** A main cause of the 1983 video game crash was

- A. Home consoles being too expensive to build
- B. A flood of rushed, poor-quality games that destroyed players' trust
- C. A shortage of arcade machines
- D. The arrival of the PlayStation

**12.16** Nintendo's "Blue Ocean" strategy (Wii and DS) meant

- A. Competing for hardcore players with the most powerful hardware
- B. Selling only in Japan
- C. Creating new demand among people who did not usually play games, instead of fighting rivals for the same players
- D. Leaving the console business

### Answers — Lecture 12

| Q | Answer | Why |
|---|---|---|
| 12.1 | B | Four modules: core, social presence, post-game, in-game. |
| 12.2 | C | A special case of cognitive dissonance. The term comes from Clint Hocking (2007). |
| 12.3 | D | So penalties feel worse than their real size. |
| 12.4 | A | People take the sure gain, but gamble to avoid a sure loss. |
| 12.5 | B | Both versions give a rested player twice the XP of a tired one. "They flipped the design." |
| 12.6 | C | Immersion is what the system offers. Presence is what the user feels. |
| 12.7 | D | Too easy = boredom. Too hard = anxiety. Matched = flow. |
| 12.8 | A | Rapid increases (bosses) followed by slower stretches (bonus levels). |
| 12.9 | C | Attention is the gate. Rehearsal (A) keeps things in working memory. |
| 12.10 | B | What matters is what the player perceives. |
| 12.11 | D | One → many → one keeps the amount of content affordable. |
| 12.12 | C | Weak: hollow, obvious, uninformed. Strong: dramatic, weighted, immediate, long-term, orthogonal. |
| 12.13 | A | The other tool for play equity is matchmaking. |
| 12.14 | D | By William Higinbotham, shown on an oscilloscope. |
| 12.15 | B | Nintendo's answer was quality control and selling the NES as an "entertainment system". |
| 12.16 | C | Reach people outside the usual audience. Linked with Satoru Iwata. |

---

## Labs

**L.1** In Unity, which makes a private field show in the Inspector?

- A. `public static`
- B. `GetComponent`
- C. `[SerializeField]`
- D. `Instantiate`

**L.2** `transform.forward` differs from `Vector3.forward` because

- A. `transform.forward` is the object's own forward (z) axis in world space and changes when the object rotates; `Vector3.forward` is always (0, 0, 1)
- B. They are always equal
- C. `Vector3.forward` changes with the camera
- D. `transform.forward` is always (0, 1, 0)

**L.3** A change made to one instance of a prefab reaches every other instance when you

- A. Bake
- B. Apply the change to the prefab
- C. Compile
- D. Instantiate again

**L.4** The four level-building passes of the Unreal level prototyping lab, in order, are

- A. Lighting, Meshing, Prototype, Polish
- B. Polish, Prototype, Lighting, Meshing
- C. Meshing, Prototype, Polish, Lighting
- D. Prototype, Meshing, Lighting, Polish

**L.5** Unity's Blend Tree corresponds to which feature in Unreal?

- A. Blackboard
- B. Blend Space
- C. Level Blueprint
- D. Nav Mesh Bounds Volume

**L.6** In the Unreal simple-AI lab, the enemy's logic is built from

- A. A C# script only
- B. A flow field
- C. A Behavior Tree with a Blackboard, run by an AI Controller
- D. A utility system

**L.7** Which is NOT part of making the lab's force-field shader transparent?

- A. `"Queue" = "Transparent"`
- B. `ZWrite Off`
- C. `Blend SrcAlpha OneMinusSrcAlpha`
- D. `RecalculateNormals()`

**L.8** In the Godot lab, MCP is

- A. The protocol through which the AI assistant calls the editor's tools
- B. A renderer
- C. A physics body
- D. A path-finding algorithm

**L.9** The lecturer's advice on AI tools in that lab is

- A. Never use them
- B. Rely on them for everything
- C. They replace game designers
- D. "Use but DO NOT rely": it is very easy to do something and very difficult to do something well

### Answers — Labs

| Q | Answer | Why |
|---|---|---|
| L.1 | C | It keeps the field private in code but editable in the editor. |
| L.2 | A | Use `transform.forward` to move an object the way it is facing. |
| L.3 | B | Applying an override writes it back to the prefab asset. |
| L.4 | D | Grey boxes first, art last. |
| L.5 | B | Both blend animations by parameter values. |
| L.6 | C | The Blackboard is the tree's memory (for example the target the enemy has seen). |
| L.7 | D | `RecalculateNormals()` belongs to mesh generation. The other three are the transparency settings: draw late, do not write depth, alpha blend. |
| L.8 | A | The assistant builds the game by calling editor tools through it. |
| L.9 | D | His two lines on AI tools. |

---

# Score sheet

| Set | Questions | Your score | Redo? |
|---|---|---|---|
| Lecture 1 | 14 | | |
| Lecture 2 | 17 | | |
| Lecture 3 | 22 | | |
| Lecture 4 | 14 | | |
| Lecture 6 | 16 | | |
| Lecture 7 | 17 | | |
| Lecture 8 | 13 | | |
| Lecture 9 | 18 | | |
| Lecture 10 | 16 | | |
| Lecture 11 | 16 | | |
| Lecture 12 | 16 | | |
| Labs | 9 | | |
| **Total** | **188** | | |

Aim for 150 or more out of 188 before the exam. The sets with the lowest scores tell you which lecture notes to read again.

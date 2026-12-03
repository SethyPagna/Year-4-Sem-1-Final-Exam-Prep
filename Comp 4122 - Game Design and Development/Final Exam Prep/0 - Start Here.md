# COMP4122 Game Design and Development — Start Here

> Personal study notes built from the 11 lecture decks, the lab sheets, the two tutorials and the three past papers (2023-24, 2024-25, 2025-26). Not official course material.
> Lecturer and examiner: Dr Zackary P. T. Sin. The final exam is 45% of the grade.

---

## 1. How to use this pack: from zero to exam-ready

You do not need to know anything before you start. Follow these four steps in order.

| Step | Goal | What to open | Time |
|---|---|---|---|
| **1. Basics** | Understand the maths and the game words that every lecture uses | `0a - Basics From Zero.md` | 1 to 1.5 hours |
| **2. Learn** | Understand each lecture | The note for that lecture in `Lecture notes/`. Read the **Easy lesson** at the top first, then the detailed Parts | 2 to 3 hours per lecture |
| **3. Practise** | Do the questions yourself | The group for that lecture in `5 - Calculation Drills.md`, the section for that lecture in `6 - MC Question Bank.md`, then `2 - Past Papers Worked Solutions.md` | 30 to 60 minutes per lecture |
| **4. Test and revise** | Reach exam speed | `3 - Mock Exam A.md` and `4 - Mock Exam B.md`, timed. `1 - Cheat Sheet.md` every day | 3 hours per mock exam |

**Stuck on a word?** Open `0b - Glossary.md`. It explains every term of the course in plain words, from A to Z.

### How every lecture note is built

Each note has the same four layers. Read them from top to bottom.

| Layer | What it is | When to read it |
|---|---|---|
| **Easy lesson — read this first** | The whole lecture in simple words: the big picture, the ideas one at a time with tiny examples, step-by-step recipes for the exam questions, and a quick check | First, always (20 to 30 minutes) |
| The lecture in one minute, Words you need | A short summary and a table of terms | After the easy lesson, as a recap |
| Part 1, Part 2, ... | The full detail, in the order of the slides. Each Part starts with **In plain words** and **Words in this part**. The Parts marked ★ are the ones the exam asks most | For full marks |
| How this gets examined, Common mistakes, Check yourself | Model answers and self-test questions | Last |

**Short of time?** Read only the easy lessons of all twelve notes first. That is about five hours, and it gives you the main ideas of the whole course. Then go back for the detailed Parts, the ★ ones first.

### The order to study the lectures

The order follows the marks: the topics that appear in every past paper come first.

| Order | Note in `Lecture notes/` | Why this position | Practice |
|---|---|---|---|
| 1 | `Lec 01 - Introduction and Basics.md` (the maths half, Parts 8 to 13) | Vectors and matrices are used everywhere | Drills groups A and B |
| 2 | `Lec 03 - Rendering.md` | The pipeline calculation, 17 to 20 marks, in every paper | Drills groups B and C |
| 3 | `Lec 02 - Animation.md` | Curves and animation, in every paper | Drills group D |
| 4 | `Lec 06 - Procedural Content Generation.md` | The pseudo-code question | Drills group E |
| 5 | `Lec 08 - Rotation.md` | 16 marks in the last paper | Drills group F |
| 6 | `Lec 11 - Ray Tracing.md` | The intersection question | Drills group G |
| 7 | `Lec 04 - Game Design Process.md` and `Lec 12 - Game Design Theory.md` | The 10-mark design analysis; no maths | Multiple-choice sections 4 and 12 |
| 8 | `Lec 07 - Shader.md` | Short "what is this effect" questions | Drills group H |
| 9 | `Lec 09 - Game AI.md` | Likely new long question | Drills group I |
| 10 | `Lec 10 - Game Physics.md` | Likely new long question | Drills group J |
| 11 | `Labs - What the labs add for the exam.md` and the first half of Lec 01 | Lab code comes back as pseudo-code | Multiple-choice section "Labs" |

### All files in this folder

| File | What it is |
|---|---|
| `0 - Start Here.md` | This page: how to study, exam facts, what the past papers show, predicted questions, study plans |
| `0a - Basics From Zero.md` | The maths and the words you need before lecture 1, each with a tiny example and a "Try it" |
| `0b - Glossary.md` | Every term of the course in plain words, A to Z, with a tiny example and the lecture it belongs to |
| `Lecture notes/` | Eleven lecture notes and one labs note. Each starts with an easy lesson |
| `1 - Cheat Sheet.md` | Every formula, recipe and list on a few pages. For revision, not for first learning |
| `2 - Past Papers Worked Solutions.md` | The three past papers solved step by step |
| `3 - Mock Exam A.md`, `4 - Mock Exam B.md` | Two full 3-hour papers in the 2025-26 format with marked solutions |
| `5 - Calculation Drills.md` | About 70 short calculations in 10 groups (vectors, transforms, pipeline, curves, PCG, quaternions, rays, shaders, AI, physics), with full working |
| `6 - MC Question Bank.md` | 188 multiple-choice questions by lecture, each with the answer and the reason |

---

## 2. Exam facts

The paper for this year is not published, so this is the 2025-26 format, which was the first paper Dr Sin set alone and is the best guide.

| | 2025-26 paper |
|---|---|
| Length | **3 hours** |
| Section A | **10 multiple-choice questions, 20%**, answered on the question paper |
| Section B | **8 long/short questions, 80%**, answered in the answer book |
| Rule | Answer **all** questions |
| Style | "Show the steps", "explain and illustrate", "present your solution with a pseudo-code", "in your own words" |

Earlier papers were 2 hours: 2024-25 had 15 MCQ (30%), 5 short maths questions (20%) and long questions (50%); 2023-24 had 5 long questions.

**Check before the day:** the exam date and venue, whether the format is unchanged, and which calculator is allowed. The pipeline and SLERP questions need sin, cos, tan, arccos and square roots, so bring an approved scientific calculator **set to degrees**.

**Time budget for a 3-hour, 100-mark paper:** about 1.8 minutes per mark. MCQ 20 to 25 minutes; the 17-mark pipeline question 30 minutes; a 10-mark question 18 minutes; keep 15 minutes to check signs and arithmetic.

---

## 3. What the past papers show

| Topic | 2023-24 | 2024-25 | 2025-26 | Lecture |
|---|---|---|---|---|
| **Rendering pipeline calculation** (world, view, NDC, pixel, seeable?) | 20 marks | 20 marks | 17 marks | 3 |
| **Bezier curves / animation** (lerp, blend shapes, road mesh, constant speed) | 11 | 11 | 14 | 2, 6 |
| **PCG** (noise, terrain pseudo-code, trees, cube normals) | (road mesh) | 13 | 10 | 6 + PCG lab |
| **Ray-sphere intersection**, reflection, ray tracing vs marching | 5 | | 10 | 11 |
| **Game design analysis** (MDA, name four techniques in a screenshot) | 3 | 4+ | 10 | 4, 12 |
| **Rotation** (gimbal lock, quaternion product, SLERP) | | 4 | 16 | 8 |
| **Shader / visual effects** (depth texture, SSR, decal) | 1 | | 3 | 7 + shader lab |
| **Vector maths** (projection, perpendicular, angle, triangle area) | | 16 | inside others | 1 |
| Colliders, VR, genetic algorithm, social impact (co-lecturer) | 60 | | | 10 |

Five things to take from this:

1. **The pipeline calculation is certain.** Same wording, same matrices, new numbers, every year. It is the largest single question. Learn it first and practise it until it takes 25 minutes.
2. **The lecturer asks what he flagged in class.** Three of last year's questions are literally "Question" slides: the civilian-airplane gimbal lock (Lecture 8 slide 10), "how can you model bullet holes?" which is the decal shader (Lecture 7 slide 22), and "an object walking on a Bezier curve with velocity v, where am I at time t?" (Lecture 10 slide 12). Section 5 lists every such slide.
3. **Lab code comes back as pseudo-code.** The voxel chunk with rock, dirt and grass is the PCG lab's `GenerateBlocks()`. The depth-texture shader is from the shader lab.
4. **"Explain and illustrate" means draw.** Marks are given for the figure. Every lecture note has ASCII drawings you can copy by hand.
5. **Each year the "is it seeable?" part fails for a different reason**: nearer than the near plane, beyond the far plane, outside the right edge. Not yet used: outside the top or bottom, behind the camera, or actually visible.

---

## 4. Predicted questions for this year

These are estimates from the pattern above, the slide emphasis and what has not been asked yet. Treat the percentages as rough odds, not promises.

Many words in these tables will be new on your first day. That is normal. Come back to this section after you have read the easy lessons. Every term here is explained in the lecture note for its topic and in `0b - Glossary.md`.

### Section B, long questions

| # | Topic | Odds | Most likely form this year | New variants to prepare |
|---|---|---|---|---|
| 1 | **Rendering pipeline** | ~100% | v_w, v_e, v_NDC, pixel, seeable and fix (17 to 20 marks) | A rotation about **y** (never used so far); a different failure (\|y\| > 1 or behind the camera); vertical FOV; a parent-child transform chain; follow-ups on spaces, z-fighting, forward vs deferred, anti-aliasing |
| 2 | **Curves and animation** | ~95% | Bezier sampling or de Casteljau; blend shape vs skeletal; lerp | **Roller-coaster track mesh** (Lecture 6 slide 14 "Question"); Bezier spline continuity C0 / C1 / G1; linear blend skinning formula; two-joint inverse kinematics; blend tree and animation layers |
| 3 | **PCG** | ~90% | Pseudo-code plus explanation (8 marks) and a short follow-up | **Marching cubes** density function; **wave function collapse** procedure; grammar-based dungeon; texture-atlas UV calculation; noise parameters (octaves, persistence, lacunarity); PCG vs AIGC |
| 4 | **Rotation** | ~85% | Quaternion calculation (rotate a point or SLERP) and one concept | Rotating a point with q p q\*; two rotations combined (q_B q_A); rotation about an arbitrary axis (7 matrix steps vs 3 quaternion steps); Euler vs quaternion table; finding the axis and angle between two directions |
| 5 | **Rays** | ~85% | Intersection test with figure and maths (8 marks) + a short concept | **Ray-AABB box (slab method)**, heavily covered on slides and not yet asked; ray-triangle; reflection vector; Whitted's three cases; **SDF** of a sphere and union / intersection / subtraction; sphere tracing |
| 6 | **Game design analysis** | ~90% | Explain a framework, then apply it to a game in a figure (10 marks) | MDA again, or **flow channel**, **loss aversion and framing** (the World of Warcraft rested-XP case), the **seven problem-solving methods**, convexity of choices, play equity, Bartle player types, ludonarrative dissonance |
| 7 | **Shader / visual effects** | ~75% | 3 to 8 marks of "what is this effect and how does it work" | **Alpha blending calculation**; depth peeling; toon shader (outline + stepped lighting); triplanar mapping; fur shells; HDR, tone mapping (Reinhard) and bloom; the four reflection methods |
| 8 | **Game AI** | ~50% | Not yet a long question in his papers, so a strong candidate | Trace **A\*** or Dijkstra on a small grid; FSM vs behaviour tree for an enemy; utility system; navigation mesh and path smoothing; **influence, tension and vulnerability maps** (a calculation); the third-person-shooter case study (Lecture 9 slide 108) |
| 9 | **Game physics** | ~45% | Same reasoning as AI | **Projectile calculation** (the 8 m platform example); Euler's method and error creep; AABB overlap test; sphere-plane test; broad vs narrow phase and BVH; **tunnelling** and swept shapes; force vs impulse; Voronoi fracture |
| 10 | **Vector maths** | ~60% as parts | Inside other questions or MCQ | Projection, perpendicular test, angle, triangle normal and area, "has the enemy seen the player" with the dot product |

If the paper again has 8 long questions, expect numbers 1 to 6 almost surely, plus two from 7 to 9.

### Section A, multiple choice (10 questions)

The MCQ pages were never released. They most likely test one fact from each lecture. High-value facts:

- Unity winds triangles **clockwise**, Unreal **counter-clockwise**. Unity's default path is **forward**, Unreal's is **deferred**.
- Unity's Euler order is **Z, then X, then Y**; its transform is **TRS** (L = T·R·S).
- Rasterization is for real time; ray tracing is classically offline. Visible NDC range is −1 to 1.
- Z-fighting: two surfaces at nearly the same depth; worse far from the camera; reduce the near-far range.
- SSAA renders bigger and downsamples; MSAA takes several samples per pixel; FXAA detects edges and blurs.
- Lambert = diffuse only; Phong adds a specular term with the reflection vector; Blinn-Phong uses the half-way vector.
- LOD = hand-made copies; tessellation = generates detail from a coarse mesh; Nanite = hierarchy of triangle clusters from the most detailed model.
- Quadratic Bezier has 3 control points, cubic has 4; order n has n + 1 points. Derivative at the start of a cubic is 3(P1 − P0).
- Gimbal lock: the **middle** axis at 90° aligns the first and last axes. Quaternions avoid it. The identity quaternion is 1 + 0i + 0j + 0k.
- Perlin noise is **gradient** noise; value noise interpolates random values. Persistence scales amplitude, lacunarity scales frequency.
- PCG is an algorithm designed by a technical artist; AIGC learns a data distribution.
- A\* is faster than Dijkstra and optimal only when the heuristic never overestimates.
- A selector node picks the first child that succeeds; a sequence node runs children in order.
- Broad phase prunes pairs cheaply; narrow phase gives the definitive answer. Tunnelling hits small and fast objects.
- Physics calls belong in `FixedUpdate()`. Force is applied over time; impulse is instantaneous.
- MDA = Mechanics, Dynamics, Aesthetics. Bartle types = Killer, Achiever, Socializer, Explorer.
- Throwaway prototypes suit gameplay; evolutionary prototypes suit technical work. Game development is a **spiral**, not a waterfall.
- Loss aversion: a loss hurts more than an equal gain pleases. People take a sure gain but gamble to avoid a loss.

---

## 5. The lecturer's own "Question" slides

Slides where he stops and asks something. Each is answered in the lecture note for that lecture.

| Lecture, slide | Question on the slide | Answer in one line |
|---|---|---|
| 1, s82 | Can we visualise why T·Rx ≠ Rx·T? | Rotating then moving is not moving then rotating: in the second case the offset itself is rotated around the origin |
| 1, s85 | How to check if the enemy has discovered the player? | Dot product of the enemy's unit forward vector with the unit direction to the player; seen if it exceeds cos(half the view angle) and the distance is in range |
| 1, s87 | How to calculate the normal of a triangle? | Cross product of two edges, then normalise |
| 2, s50, s58 | How to construct a spline? Its length? Animate a character walking on it? | Join cubic Bezier curves sharing end points; sum the distances between sampled points; arc-length table for constant speed |
| 3, s48 | What if we use vertical FOV? | t = n·tan(VFOV/2), then r = t × aspect ratio |
| 3, s49–50 | Why is the test −w ≤ x, y, z ≤ w, and −1 to 1 in NDC? | Dividing by w maps the frustum to the cube [−1, 1]; anything outside is outside the frustum and is clipped |
| 3, s60 | Why does z-fighting appear only far away? | Depth precision is concentrated near the near plane; far away two different depths round to the same stored value |
| 3, s90 | How many materials, textures, shaders? | One shader can back many materials (different parameter sets); a texture is one of those parameters |
| 6, s10 | How do we get the normal? Which handedness? | On flat ground the normal is up (0, 1, 0); binormal = normal × tangent gives "right" in Unity's left-handed system |
| 6, s14 | What about this (a roller coaster)? | The track twists, so "up" is no longer (0, 1, 0): carry a frame (tangent, normal, binormal) along the curve, with the normal stored or interpolated per control point |
| 6, s16 | How many vertices does a voxel have? How do we get the normals? | 8 corners, but 24 (or 36) vertices in the mesh so each face has its own normal |
| 6, s28 | Can we directly use random values for terrain? | No, it looks like spikes; interpolate and rescale (value noise) or use Perlin noise |
| 6, s38 | How do we handle the trees and the rockbed? | Stack noise layers: one for rock height, another (offset seed) for dirt thickness, a third as a tree-density mask |
| 7, s9 | Can object ordering handle intersecting transparent objects? | No; use depth peeling (per-pixel layers) |
| 7, s13, s18 | How to do fog in water? Toon shading? | Tint by the depth texture; outline by pushing a flipped black shell along normals plus stepped lighting |
| 7, s22 | How can you model bullet holes? | Decal shader projected through a proxy cube using the depth texture |
| 7, s31 | How to texture marching-cubes terrain? | Triplanar projection weighted by the normal |
| 8, s10 | Prevent gimbal lock in a civilian airplane with Euler angles? | Order the axes so pitch is the middle one: z inner, x middle, y outer |
| 8, s80 | Who is rotating toward whom? | With r = F_A × F_B and θ from the dot product, the quaternion rotates A towards B |
| 9, s7 | How can we make the AI more fun? | Game AI should look intelligent and support gameplay, be designable and beatable, not always win |
| 9, s87 | What problem do we have here (navmesh path)? | The path through cell centres zig-zags; apply path smoothing by removing redundant points |
| 9, s108 | How can we make the AI for a third-person shooter? | Sense (sight cone, hearing) → think (behaviour tree or FSM, utility) → act (navmesh + A\*, cover via influence map) |
| 10, s12 | Object with velocity v on a Bezier curve, where at time t? | Distance = v·t, then look it up in an arc-length table |
| 11, s65 | How to tell if a ray-marching step is inside the sphere? | Inside when \|x − c\| < r, i.e. the sphere SDF \|x − c\| − r is negative |
| 11, s88 | The magic word for real-time graphics? | Bake it (precompute, e.g. an SDF into a 3D texture) |
| 12, s43 | Should we make as many choices as possible? | No; use convexity: one choice widens to many then narrows back to one |

---

## 6. Study plan

Adjust the days to the time you have. Priority order never changes: pipeline → curves → PCG → rotation → rays → design → shader → AI → physics.

For every lecture in the plans below, read its easy lesson first, then the ★ Parts, then do the practice.

### If you have 7 days

| Day | Do | Check |
|---|---|---|
| 1 | `0a - Basics From Zero.md`, then Lec 01 (maths part) and Lec 03. Work the pipeline example in the Lec 03 note, then the 2025-26 Q14 solution | Solve 2024-25 Q24 alone and match all five answers |
| 2 | Lec 02 and the road-mesh part of Lec 06. Past questions: 2025-26 Q11, 2024-25 Q21, 2023-24 Q5a–d | Sample a cubic Bezier by hand; explain the arc-length table aloud |
| 3 | Lec 06 with the PCG lab code, then Lec 08 | Write the rock-dirt-grass pseudo-code from memory; do one SLERP end to end |
| 4 | Lec 11 and Lec 07 with the shader lab | Draw ray-sphere and ray-box from memory; explain decal, SSR, depth fog, toon |
| 5 | Lec 04 and Lec 12 (design), then Lec 09 and Lec 10 | Write the MDA answer in 8 minutes; trace A\* on a grid; one projectile calculation |
| 6 | Mock Exam A, timed, 3 hours. Mark it. Re-read the notes for every lost mark. MC bank | Score and list of weak topics |
| 7 | Mock Exam B, timed. Calculation drills for weak types. Cheat sheet twice | Pipeline under 25 minutes |

### If you have 2 days

Read the easy lessons only, plus the recipes in `1 - Cheat Sheet.md`. Day 1: sections 3 to 8 of `0a - Basics From Zero.md`; the pipeline recipe and all three past pipeline questions; Bezier and blend shapes; PCG pseudo-code; SLERP; ray-sphere. Day 2: MDA and the design theories; decal, SSR and depth; gimbal lock; A\* and FSM vs behaviour tree; projectile and AABB; then one mock exam and the cheat sheet.

---

## 7. How to write answers in this exam

- **Calculation:** write the formula, substitute, then the number. Keep 4 decimals. State your convention in the first line ("left-handed, given matrices rotate clockwise for +θ"). Box each final answer. A wrong number with a correct method still earns most of the marks.
- **Explain and illustrate:** draw a labelled figure first, then 3 to 5 numbered sentences that refer to the labels.
- **Pseudo-code:** parameters at the top, loops indented, one comment per line saying *why*, then a short text explanation. State your assumptions (helper functions, grid size).
- **Analysis:** name the framework, define its parts, apply each part to the game in the figure, and finish with a clear judgement. Use course terms. "It uses C# scripts" earns nothing; "it uses A\* on a navigation mesh for the villagers' pathfinding" earns the mark.
- **"In your own words":** do not recite the slide. Define, give one concrete game example, say why it matters.

# Lec 10 — Game Physics

> **Built from:** all 89 slides of "Lecture 10 - Game Physics.pdf" (text and pictures). Slide numbers below are PDF page numbers. Pages 1 to 58 match the number printed in the slide corner; from page 59 on, the printed number is 2 higher (page 59 is printed "61").
> **Exam weight:** medium to high. The 2023-24 co-taught paper had a 20-mark action-RPG collider question (collider choice, the (0, 1, 0) normal, an "ascend" feature). Dr Sin's own 2025-26 paper had no physics long question yet, so a new one (a hand calculation or an "explain and illustrate") is a real possibility, and the lecture feeds the MCQ section. Slide 12 also points straight at the "object at constant speed on a Bezier curve" question that has been examined.

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A game world is a list of numbers that the computer changes many times each second. Physics decides how those numbers change. It makes a ball fall, a crate slide and a wall break. It also decides when two objects touch, so a character stands on the floor and does not fall through it.

This lecture has two halves. The first half is about **motion**: how an object moves, and how the computer moves it in small time steps. The second half is about **touching**: how the computer finds out that two objects touch, quickly and without missing a hit.

Daily-life comparison: think of a flip book. Each page is one moment. Physics is the rule for how the next page differs from this one. Collision detection checks that two drawn things do not overlap.

```
Motion                                   Touching
position -> velocity -> acceleration     shapes (sphere, box, capsule)
     ^                       ^                |
     |                       |                v
  force = mass x acceleration         broad phase -> narrow phase
     |                                        |
Euler steps (error grows)             tunnelling -> swept shapes
                                              |
                                      fracture (Voronoi), GPU (compute shader)
```

### 2. What you need before you start

- Vectors (a number with a direction, such as a velocity): `0a - Basics From Zero.md`, section 3.
- Coordinates and axes (x, y, z; y is up in Unity): section 2.
- Sin and cos for splitting a launch speed into two parts: section 4.
- Dot product (one number that tells how much two directions agree): section 5.
- Reading maths symbols and pseudo-code: sections 10 and 11.

### 3. The ideas, one at a time

**Idea 1: Position, velocity and acceleration**

Think of walking along a road. Your **position** is where you are. Your **velocity** is how fast your position changes, with a direction. Your **acceleration** is how fast your velocity changes. Pressing the pedal of a car gives acceleration. Holding a steady speed gives zero acceleration.

The official words are **displacement** (Δp, the change of position), **velocity** (v, metres per second) and **acceleration** (a, metres per second per second). **Kinematics** means the maths of motion only. It does not ask what pushes the object.

Tiny example: walk at 2 m/s for 3 s. Δp = 2 × 3 = 6 m. A car goes from 0 to 20 m/s in 4 s. a = 20 / 4 = 5 m/s².

Constant velocity: Δp = v·Δt. Constant acceleration: Δp = v·Δt + ½·a·(Δt)². The Δt after v must not be dropped. The equations only work when v or a stays constant.

In the exam: pick the equation that contains exactly the letters you are given and the letter you want.
Full detail: Part 1 below (1.2 to 1.4).

**Idea 2: Move by the real frame time**

A frame is one picture. Frames do not all take the same time. If you move the object by a fixed amount per frame, a fast computer moves it faster. So you multiply by the time the last frame took. In Unity this is `Time.deltaTime`.

Tiny example from the note: 15 m/s with frames of 0.02 s, 0.023 s and 0.019 s gives 0.300 m, 0.345 m and 0.285 m, a total of 0.930 m. The official word is **frame-rate independent**: the speed in metres per second is the same on every machine.

In the exam: "What is the benefit of multiplying by deltaTime?" Answer: frame-rate independence.
Full detail: Part 1 below (1.3).

**Idea 3: A throw is two simple problems (the projectile recipe)**

Gravity pulls only down. Sideways motion is not changed by it. So split a jump into a horizontal problem and a vertical problem. They share one number: the time in the air. Memory hook: vertical gives the time, horizontal uses the time.

Recipe, using the ledge example from the note: a player runs off an 8 m high platform at 10 m/s, with no jump.
1. Vertical first: Δy = −8 (up is positive), start vertical speed 0, a = −9.8.
2. −8 = ½ × (−9.8) × t², so t² = 8 / 4.9 = 1.633 and t = 1.28 s.
3. Horizontal: Δx = v_x × t = 10 × 1.28 = 12.8 m.

If the player jumps at 30° at 10 m/s, split the speed first: v_x = 10·cos 30° = 8.66 m/s and v_iy = 10·sin 30° = 5 m/s. Then v_fy² = 25 + 156.8 = 181.8, so v_fy = −13.48 m/s (negative: moving down). Then t = 1.89 s and Δx = 8.66 × 1.89 ≈ 16.4 m (the slide prints 16.36 m; with no rounding it is 16.33 m).

In the exam: "Where does it land?" Write a given and find table, solve vertical, then horizontal.
Full detail: Part 1 below (1.5 and 1.6).

**Idea 4: Speed along a curve is not the curve parameter**

A car drives along a Bezier curve (a smooth curve drawn from control points) at constant speed. After t seconds it has covered s = v·t metres. The curve parameter u (a number from 0 to 1) is not distance. Equal steps of u give unequal distances.

Recipe: (1) s = v·t. (2) Sample the curve at many u values and add the straight-line lengths to get a table of u against total length. (3) Find the two rows that s lies between and interpolate to get u. (4) Put that u into the Bezier formula.

Note example: s = 2 × 1.5 = 3 m lies between 2.3352 (u = 0.25) and 3.9014 (u = 0.5). The fraction is 0.4245, so u = 0.3561.

In the exam: "Where is the object on the curve after t seconds at speed v?"
Full detail: Part 1 below (1.7).

**Idea 5: Force, mass and the world of dynamics**

Push an empty shopping trolley and it speeds up fast. Push a full one with the same push and it speeds up slowly. The push is the **force** (F, in newtons). The heavy-or-light part is the **mass** (m, in kilograms). The rule is F = m·a, so a = F / m.

The official word is **dynamics**: motion worked out from forces. Kinematics needs someone to give the velocity. Dynamics works it out. With many forces, add them all (as vectors) to get the net force, then divide by mass.

Tiny example from the note: F = 10 N, m = 2 kg, Δt = 0.02 s. Δa = 10 / 2 = 5 m/s². Δv = 10 × 0.02 / 2 = 0.1 m/s. Car example: driving 3000 N forward, friction 600 N and air 400 N backward, mass 1000 kg. F_net = 3000 − 600 − 400 = 2000 N, so a = 2 m/s².

In the exam: "Find the acceleration from these forces." Add the forces, divide by mass.
Full detail: Part 2 below (2.1 and 2.2).

**Idea 6: Springs, damping, cloth and rigid bodies**

A spring pulls back when stretched. The official formula is **F_s = −k·x**. The letter k is the **spring constant** (how stiff). The letter x is how far you stretched it. The minus sign means "pull back". **Damping** F_d = −c·v is a force against the velocity. It models friction and air, so motion dies out.

Tiny example from the note: k = 50, x = 0.2, c = 2, v = 3, m = 2. F_s = −10 N and F_d = −6 N. The total is −16 N, so a = −8 m/s².

Cloth is a grid of masses joined by springs. **Structural** springs join direct neighbours and stop stretching. **Shear** springs join diagonals and stop skewing. **Bend** springs join masses two steps apart and stop folding.

A **rigid body** never bends. You treat the whole object as one point, the **centre of mass**. A crate or a sword is rigid. Cloth and water are not.

In the exam: "Name the three kinds of cloth springs" or "work out the spring force".
Full detail: Part 2 below (2.3 to 2.6).

**Idea 7: The computer moves in steps (Euler's method)**

You cannot walk a smooth curve in one jump. A computer takes small straight steps. **Euler's method** says: new value = old value + step × slope now. For a moving object it is applied twice:

```
p(i+1) = p(i) + h · v(i)      (h = the time step)
v(i+1) = v(i) + h · a
```

The recipe, for the falling ball in the note: start y = 10 m, v = 0, a = −9.8, h = 0.1 s.
1. Step 1: y1 = 10 + 0.1 × 0 = 10.000. v1 = 0 + 0.1 × (−9.8) = −0.98.
2. Step 2: y2 = 10 + 0.1 × (−0.98) = 9.902. v2 = −0.98 − 0.98 = −1.96.
3. Exact answer: 10 − ½ × 9.8 × 0.2² = 9.804. The error is 0.098 m.

The position lags because each step uses the old speed. Say that you use explicit Euler (position first, with the old velocity).

In the exam: "Do two Euler steps by hand and compare with the exact answer."
Full detail: Part 3 below (3.1 to 3.3).

**Idea 8: Error creep and FixedUpdate**

Each Euler step is slightly wrong. The next step starts from the wrong place, so the errors add up. The official word is **error creep**. In the note's orbit check, the radius grows by a factor 1.118 each step with h = 0.5. A smaller step gives less creep: with h = 0.125 it is only 13% too big after 2 seconds.

The cure is a smaller step. Cut a physics frame h into n sub-steps: **Δt = h / n**. Example: h = 0.02 s and n = 4 give Δt = 0.005 s. Unity keeps the step fixed with **FixedUpdate()**. The default is 0.02 s, which is 50 calls per second. All physics calls (such as AddForce, which pushes a rigid body) belong there.

Why fixed? The step is the same every time, so the result repeats on every machine. A slow frame cannot cause one huge step.

In the exam: "Why does the simulation drift and how do you fix it?"
Full detail: Part 3 below (3.4 and 3.5).

**Idea 9: Force against impulse, and the four ForceModes**

A **force** is a push that lasts for some time, like a rocket engine. An **impulse** is a sudden push in one frame, like a kick. Unity has four **ForceModes**. Two questions sort them: does it use mass, and does it use time (dt)?

```
                  with dt (continuous)     no dt (instant)
uses mass         Force: v += f·dt/m       Impulse: v += f/m
ignores mass      Acceleration: v += f·dt  VelocityChange: v += f
```

Tiny example from the note: f = 10, m = 2 kg, dt = 0.02 s. Force gives 0.1 m/s. Acceleration gives 0.2 m/s. Impulse gives 5 m/s. VelocityChange gives 10 m/s.

Use Force for gravity-like pulls and engines. Use Impulse for bullets, cannons and kicks.

In the exam: "Which ForceMode fits and why?"
Full detail: Part 4 below (4.1 to 4.3).

**Idea 10: Kinematic against dynamic objects**

A moving platform that follows a path you wrote is **kinematic**: you set its position yourself. It ignores mass and forces. A crate that tumbles is **dynamic**: forces decide. Kinematic is simple and cheap. Dynamic is the real physics and also works for non-rigid things.

In the exam: "Compare kinematics and dynamics." Give two points each.
Full detail: Part 4 below (4.4) and Part 12 (12.2).

**Idea 11: Collision shapes: sphere, AABB, OBB, capsule**

Comparing exact models of two cars would be very slow. So the computer uses simple shapes. A **bounding volume** is a simple shape that completely contains an object. If two bounding volumes do not touch, the objects inside cannot touch either.

- **Sphere**: a centre and a radius. The cheapest test. Poor fit for long, thin things.
- **AABB** (axis-aligned bounding box): a box that never turns. Stored as a min corner and a max corner. Min = Position − Size/2 and Max = Position + Size/2. Example: Position (2, 1, 0) and Size (4, 2, 2) give Min (0, 0, −1) and Max (4, 2, 1).
- **OBB** (oriented bounding box): a box that turns with the object. Tighter fit, costlier test.
- **Capsule**: a cylinder with round ends. The standard shape for a game character. Its round bottom slides over steps and its round side slides along walls.
- **Convex hull**: the tightest convex shape around a mesh. **Convex** means no dents: a straight line between any two points stays inside. **Concave** means it has a dent. Convex shapes have cheap tests, so a concave object is split into convex parts.

Going from sphere to AABB to OBB to convex hull, the fit gets tighter ("better culling", meaning more useless pairs are thrown away) but the test gets slower and uses more memory. Hook: "Some Animals Often Dig Caves" = Sphere, AABB, OBB, DOP, Convex hull.

In the exam: "Which collider and why?" For an action RPG character, answer capsule, with the reasons in Idea 11 and Part 12.
Full detail: Part 6 and Part 12 (12.1) below.

**Idea 12: The three intersection tests**

Each test is a short recipe. Stop as soon as one check fails.

**AABB against AABB.** Check each axis (x, y, z) alone. On one axis, each box is an interval from begin to end. They overlap if b_i ≤ e_j and b_j ≤ e_i. The boxes collide only if all three axes overlap. One gap means no collision.
Example from the note: A min (1, 1, 0), max (4, 3, 2) and B min (3, 2, 1), max (6, 5, 4). x: [1, 4] and [3, 6] overlap. y: [1, 3] and [2, 5] overlap. z: [0, 2] and [1, 4] overlap. They collide. Box C with min (5, 0, 0): on x, A ends at 4 and C begins at 5, so there is a gap and no collision.

**Sphere against sphere.** Find the distance d between the centres. They collide if d ≤ r_A + r_B. To avoid a square root, compare d² with (r_A + r_B)².
Example from the note: c_A = (1, 2, 0), r_A = 2, c_B = (4, 6, 0), r_B = 3.5. c_B − c_A = (3, 4, 0). d² = 25 and (5.5)² = 30.25. So 25 ≤ 30.25 and they collide. d = 5, penetration depth = 5.5 − 5 = 0.5, normal = (3, 4, 0)/5 = (0.6, 0.8, 0).

**Sphere against plane.** A plane is described by a point r₀ on it and a unit normal n (a direction perpendicular to it). The height of the sphere centre above the plane is k = n · (c − r₀). If k ≥ r, no collision. If k < r, collision, with depth r − k and contact point c − k·n.
Example from the note: ground y = 0, n = (0, 1, 0), c = (2, 0.7, 1), r = 1. k = 0.7 and 0.7 < 1, so collision. Depth = 0.3. Contact point = (2, 0, 1).

In the exam: "Do these two boxes or spheres collide? Show steps."
Full detail: Part 7 below (7.1 to 7.4).

**Idea 13: Shadows and the separating axis theorem**

Hold two objects in front of a lamp. If their shadows on a wall do not overlap, the objects are apart. The **separating axis theorem (SAT)** says the same: two convex shapes are apart if some direction exists where their shadows do not overlap. A shadow on an axis is found with the dot product: project each corner onto the axis, keep the smallest and largest number.

Recipe: for each edge normal of both shapes, get both shadows. If one pair has a gap, stop: not colliding. If every axis overlaps, colliding. SAT works for convex shapes only. The AABB test is SAT with axes x, y and z.

Example from the note: square A with corners (0, 0), (2, 0), (2, 2), (0, 2) and a diamond B. On axis (1, 1), A gives [0, 4] and B gives [4.6, 7.0]. Since 4 < 4.6, there is a gap, so no collision.

In the exam: "Explain and illustrate the separating axis theorem."
Full detail: Part 7 below (7.5 and 7.6).

**Idea 14: Broad phase, narrow phase and the BVH**

Checking every pair is slow. Pairs = n(n − 1)/2. For 20 objects that is 20 × 19 / 2 = 190. For 50 objects it is 1225. For 1000 it is 499 500.

So the work has two steps. The **broad phase** uses cheap bounding volumes to throw away pairs that cannot touch. Its answer is "maybe" or "definitely not". It may give false alarms, never a missed hit. The **narrow phase** runs the exact test on the pairs that are left. It gives yes or no, plus the contact point, normal and depth. Broad phase does not change the worst-case complexity. It eases the workload.

A **BVH** (bounding volume hierarchy) is a tree of boxes inside boxes. To query it, start at the root. If the query box does not overlap a node, skip the whole subtree (a node and everything below it). Build it by top-down splitting: find one box around everything, split along the longest axis into two halves, and repeat. Note example: objects O1 [0, 1], O2 [2, 3], O3 [6, 7], O4 [8, 9] give a root [0..9], then [0..3] and [6..9], then the four leaves. A query box at x 6.5..6.8 skips O1 and O2 together.

In the exam: "Explain broad and narrow phase. Why are both needed?"
Full detail: Part 8 below.

**Idea 15: Tunnelling and swept shapes**

The game checks for collisions only at each time step. A small or fast object can be in front of a thin wall at one step and behind it at the next. No check ever sees an overlap, so it passes through. The official word is **tunnelling**.

The safe condition (from the note): v·Δt ≤ w + 2r, where w is the wall thickness and r is the ball radius. Example: r = 0.1 m, w = 0.2 m, Δt = 0.02 s. The zone is 0.2 + 2 × 0.1 = 0.4 m. The safe speed is 0.4 / 0.02 = 20 m/s. A 50 m/s ball moves 1 m per step, so it can skip the wall.

Naive fixes: make the object bigger, make it slower, or shorten the time step. They change the game or cost time, and give no guarantee. The better fix is a **swept shape**: the union of the shape at the old and new positions. A swept sphere is a capsule. Swept shapes can still give false positives. In Unity, use continuous collision detection (tests that cover the whole path) or a ray cast (a line shot out that reports the first thing it hits).

In the exam: "Explain and illustrate tunnelling and its fixes."
Full detail: Part 9 below.

**Idea 16: Breaking things with Voronoi diagrams**

Smashing a wall into believable pieces needs an automatic rule. Scatter points called **seeds** in the object. Each point of space belongs to its nearest seed. The area owned by one seed is a **Voronoi cell**, and each cell becomes a piece.

To build it, first make a **Delaunay triangulation** (a net of triangles over the seeds in which no seed lies inside any triangle's circumcircle) with the **Bowyer-Watson algorithm**: (1) draw a super triangle around all seeds; (2) for each seed, delete every triangle whose **circumcircle** (the circle through its three corners) contains that seed; (3) join the seed to the edges of the hole; (4) at the end, delete the super triangle. Then the circumcentres of the triangles are the corners of the Voronoi cells. Join circumcentres of neighbouring triangles.

Note example: triangle (0, 0), (4, 0), (0, 4) has circumcentre (2, 2) and radius 2.828. Seed (3, 3) is 1.414 away, so inside, and the triangle is deleted. Seed (5, 5) is 4.243 away, so outside, and the triangle stays.

Every cell is convex, so each piece is cheap to simulate. Put more seeds near the impact for small shards there.

In the exam: "How do you break a wall into pieces?"
Full detail: Part 10 below.

**Smaller topics you should recognise**

- **Steering** (Part 5): an agent computes a desired velocity and nudges its velocity toward it. Seek, flee, pursue, evade, wander. Hook: "PEW, OW, QC".
- **Position-Based Dynamics** (2.4): a newer method for cloth that moves points directly to meet rules.
- **Water simulation** (2.5) and **Newton's three laws** (2.1): fluids are forces with many particles; every force has an equal opposite force.
- **Other integrators** (3.6): semi-implicit Euler (velocity first), Verlet and RK4. Names only.
- **8-DOP and k-DOP** (6.2): a box with its corners cut off.
- **Other broad-phase structures** (8.7): uniform grid, quadtree and octree, KD-tree, sweep and prune.
- **Fortune's algorithm** (10.3): builds 2D Voronoi diagrams only. Name and limit only.
- **Compute shader** (Part 11): a GPU program that does the same small calculation for thousands of particles in parallel. The shader on slide 87 uses a spring-and-dashpot (a damper) **penalty force** and `max(0, ...)` so a contact only pushes.
- **Baked physics** (11.3): run the simulation once and play back the saved result.
- **Triggers, ray casts and collision response** (Part 12): a trigger lets things pass but reports it. A ray cast shoots a line and returns the first hit and its normal. Response uses an impulse j (the instant push) = −(1 + e)·v_n / (1/m_A + 1/m_B), where e is the bounciness (0 no bounce, 1 perfect bounce) and v_n is the closing speed along the normal. The note works Q8 fully.
- **Contact normal** (12.3): n · up = 1 for flat floor, about 0 for a wall, −1 for a ceiling seen from below.

### 4. How to answer the exam questions, step by step

**Recipe A: Projectile or ledge ("where does it land?")**
1. Write a table: horizontal given and find, vertical given and find.
2. Vertical first: use Δy = v_iy·t + ½·a_y·t² (or v_fy² = v_iy² + 2·a·Δy) to get the time.
3. Horizontal second: Δx = v_x × t.
4. Check the signs: up is positive, a_y = −9.8, falling 8 m is Δy = −8.

Worked: see Idea 3 (t = 1.28 s, Δx = 12.8 m).

**Recipe B: Euler by hand**
1. Write h, p₀, v₀ and a = F / m.
2. Each step: p_new = p_old + h × v_old, then v_new = v_old + h × a. Use the old velocity for the position.
3. Compute the exact answer with the kinematic equation.
4. Say "error creep" and give two fixes: smaller step (Δt = h/n) and FixedUpdate.

Worked (Q4 of the note): 2 kg crate, a = (2, −9.8, 0), h = 0.02. After step 2: p2 = (0.1208, 4.99608, 0) and v2 = (3.08, −0.392, 0). Exact position: (0.1216, 4.99216, 0). The error is (−0.0008, 0.00392, 0).

**Recipe C: Do two shapes collide?**
1. Pick the right test: AABB (intervals), sphere-sphere (distance), sphere-plane (k).
2. Write the numbers for each axis or each distance.
3. Compare with ≤ and state the answer.
4. If asked, give the depth, the normal and the contact point.

Worked (Q5 (a) of the note): P min (−1, 0, −1), max (1, 2, 1). Q min (0.5, 1.5, 1.2), max (2.5, 3, 3). x and y overlap. On z, e_P = 1 < b_Q = 1.2, so they are separated. No collision.

**Recipe D: Force or impulse, which ForceMode?**
1. Ask: continuous push or instant push?
2. Ask: should mass matter?
3. Pick from the 2 × 2 table and add the formula.

Model answer frame: "A jetpack pushes every frame and mass matters, so use **Force**. A cannon is an instant push that depends on mass, so use **Impulse**."

**Recipe E: "Explain broad and narrow phase" or "tunnelling"**
Frame: "X is ... It is needed because ... Example: ... Fix or result: ..."

Model answer, broad phase: "Testing every pair needs n(n−1)/2 tests (20 objects give 190). Most pairs are far apart. The broad phase uses cheap boxes to keep only pairs that might touch. The narrow phase tests those pairs exactly. The broad phase gives no missed hits but may give false alarms, and the narrow phase removes them."

Model answer, tunnelling: "Collision is tested only at time steps. A fast, small object can jump through a thin wall between two steps. A ball is safe only if v·Δt ≤ w + 2r. Naive fixes are a bigger object, a lower speed or a shorter step. The better fix is a swept shape."

**Recipe F: "Which collider?" (action RPG)**
Frame: "Use a capsule for the character because it (1) fits a tall body, (2) slides over steps and walls, (3) does not change when the character turns, and (4) is cheap. Use boxes or capsules as triggers for weapons. Use mesh colliders only for static scenery."

**Recipe G: Collision response of two spheres (Q8)**
1. Detect: d < r_A + r_B. Normal n = (c_B − c_A)/d.
2. Closing speed v_n = (v_B − v_A)·n. If it is positive, they are already separating.
3. j = −(1 + e)·v_n / (1/m_A + 1/m_B).
4. v_A' = v_A − (j/m_A)·n and v_B' = v_B + (j/m_B)·n.

Worked: d = 1.8 < 2, n = (1, 0, 0), v_n = −4, j = 6 / 1.5 = 4, v_A' = 3 − 2 = 1 and v_B' = −1 + 4 = 3. Check: momentum (mass × velocity, added up) is 5 before and 5 after.

### 5. Quick check

1. What is acceleration in one sentence?
Answer: how fast the velocity changes (change of velocity per second).

2. A player runs off a ledge at 10 m/s and the fall takes 1.28 s. How far does he land from the edge?
Answer: Δx = 10 × 1.28 = 12.8 m. Horizontal uses the time from the vertical part.

3. Which equation do you use for the new position with constant acceleration?
Answer: Δp = v·Δt + ½·a·(Δt)². Do not drop the Δt.

4. F = 10 N and m = 2 kg. What is a?
Answer: a = F / m = 5 m/s².

5. Why is physics code put in FixedUpdate()?
Answer: the time step is fixed (0.02 s by default), so error creep is steady and a slow frame cannot cause one huge step.

6. Which ForceMode adds f to the velocity and ignores mass and time?
Answer: VelocityChange (v += f).

7. How many pairs are there among 20 objects?
Answer: 20 × 19 / 2 = 190.

8. Do two AABBs collide if they overlap on the x axis only?
Answer: no. They must overlap on every axis (x, y and z).

9. A sphere has k = 0.7 above a plane and r = 1. Collision? Depth?
Answer: yes, since 0.7 < 1. Depth = 1 − 0.7 = 0.3.

10. A ball of radius 0.1 m hits a 0.2 m wall with Δt = 0.02 s. What is the largest safe speed?
Answer: 0.4 / 0.02 = 20 m/s.

### 6. Where to go next

1. Read the `★` Parts of this note in order: Part 1 (1.2, 1.3, 1.5, 1.6, 1.7), Part 2 (2.1, 2.3, 2.4, 2.6), Part 3 (3.2, 3.4, 3.5), Part 4 (4.1, 4.2, 4.4), Part 6 (6.1, 6.2, 6.3, 6.5), Part 7 (7.1, 7.2, 7.4, 7.6), Part 8, Part 9, Part 10 (10.2, 10.4 to 10.6), Part 11 (11.1, 11.2) and Part 12 (12.1, 12.3, 12.5).
2. Do Group J (Physics) in `5 - Calculation Drills.md`.
3. Do the section "Lecture 10 — Game Physics" in `6 - MC Question Bank.md`.
4. Try the physics questions in `3 - Mock Exam A.md` and `4 - Mock Exam B.md`.
5. Study the three real past-paper questions in this note's "How this gets examined" section: Q1 (collider choice), Q2 (the (0, 1, 0) normal) and Q3 (the "ascend" feature). Then work Q4 to Q10 by hand and check your answers against the model answers.
6. Finish with "Common mistakes" and "Check yourself" at the end of this note.

---

## The lecture in one minute

- **Kinematics** describes motion without asking what causes it. With constant velocity, Δp = v·Δt. With constant acceleration, Δp = v·Δt + ½·a·(Δt)². A 2D throw is solved as two separate 1D problems (horizontal and vertical) that share the same time t.
- **Dynamics** gets motion from **force**: F = m·a. Add up all forces, divide by mass to get acceleration, then update velocity and position. Springs (F = −k·x) and damping (F = −c·v) build cloth. A **rigid body** treats the whole object as one thing at its centre of mass.
- A game engine runs a **time-stepped** simulation. **Euler's method** steps along the tangent: y(i+1) = y(i) + h·F(t(i)). Each step adds a little error; the build-up is **error creep**. The cure is a smaller time step (Δt = h/n). Unity runs physics in **FixedUpdate()** (default 0.02 s, 50 calls per second).
- **Force** is a push over time; **impulse** is an instant push in one frame. Unity's four ForceModes are a 2×2 table: uses mass or not, uses dt or not.
- **Steering** moves an agent by computing a desired velocity and nudging the current velocity toward it (seek, flee, pursue, evade, wander and so on).
- **Collision detection** uses simple shapes instead of the render mesh: primitives, convex hulls and **bounding volumes** (sphere, AABB, OBB, 8-DOP, convex hull). Tighter volumes cull better; simpler volumes test faster and use less memory.
- The tests: **AABB** compares intervals on each axis; **sphere-sphere** compares centre distance with the sum of the radii; **sphere-plane** compares the distance k to the plane with the radius r; **OBB** and any convex shape use projection onto axes (**separating axis theorem**).
- n objects make n(n−1)/2 pairs (20 objects = 190 pairs). **Broad phase** cheaply throws away pairs that cannot touch; **narrow phase** gives the definitive answer for the rest. A **BVH** (tree of bounding volumes) is the main broad-phase structure.
- **Tunnelling**: a small or fast object jumps through a thin wall between two time steps, so no collision is ever seen. Naive fixes: bigger object, slower object, shorter time step. Better fix: **swept shapes** (include the motion in the shape).
- **Fracture** uses **Voronoi diagrams** (built from a Delaunay triangulation by the **Bowyer-Watson algorithm**); the cells are convex so they are cheap to simulate. **Compute shaders** run physics for thousands of particles on the GPU.

| Question the exam asks | Tool from this lecture |
|---|---|
| "How far does it travel / where does it land?" | Kinematic equations, split into horizontal and vertical (slides 4 to 11) |
| "Where is the object on the Bezier curve after t seconds at speed v?" | distance = v·t, then arc-length lookup (slide 12) |
| "Do one or two simulation steps by hand" | Euler's method, y(i+1) = y(i) + h·F(t(i)) (slide 23) |
| "Why does the simulation drift? How to fix?" | Error creep, Δt = h/n, FixedUpdate (slides 25, 26) |
| "Force or impulse? Which ForceMode?" | Slides 27 to 30 |
| "Which collider / bounding volume and why?" | Slides 36 to 40 plus Part 12 |
| "Do these two boxes / spheres collide? Show steps" | AABB interval test, sphere-sphere test, sphere-plane test (slides 41 to 44) |
| "Explain and illustrate the separating axis theorem" | Slides 45, 46 |
| "Broad phase vs narrow phase" | Slides 47 to 54 |
| "Explain and illustrate tunnelling and its fixes" | Slides 64 to 70 |
| "How do you break an object into pieces?" | Voronoi diagram, Bowyer-Watson (slides 71 to 84) |
| "Why run physics in a compute shader?" | Slides 85 to 87 |

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Kinematics | "Move for move sake"; "determine an object's position p at time t" | Maths of motion only. No mass, no force. |
| Dynamics | "Simulating Real Physics"; "The real, complex physics" | Motion worked out from forces and mass. |
| Displacement Δp | "Δp = p(t + Δt) − p(t) = vΔt" | Change of position. A vector in 3D. |
| Velocity v | — | Change of position per second (m/s), with direction. |
| Acceleration a | "Deceleration if a is negative" | Change of velocity per second (m/s²). |
| Time.deltaTime | "The interval in seconds from the last frame to the current one" | How long the last frame took. |
| Force F | "force F, is related to an object's mass m and acceleration a" | A push or pull, in newtons. F = m·a. |
| Spring constant k | "the spring constant (stiffness)" | How hard the spring pulls back per metre of stretch. |
| Damping | "simulate the energy loss over time due to friction and air resistance" | A force against the velocity, so motion dies out. |
| Rigid body | "when you move one point in a rigid body, you move all the points" | An object that never bends or stretches. |
| Centre of mass (centroid) | "represented by its center of mass (centroid)" | The single point that stands for the whole object. |
| Time-stepped simulation | "physics simulation in game engine is a time-stepped simulation" | The world jumps forward in small steps of time. |
| Euler's method | "Use the tangent at the current point to estimate the next point" | Next value = current value + step × current slope. |
| Error creep | "The accumulation of error is called error creep" | Small per-step errors pile up over time. |
| FixedUpdate() | "Update called at regular, fixed intervals as part of Unity's physics update loop" | Where Unity physics code goes. Default every 0.02 s. |
| Impulse | "Instantaneous push ... To be applied in one frame" | A sudden change of momentum. |
| Steering | "localized path finding" | Moving an agent by adjusting its velocity each step. |
| Collision primitive | "(e.g. sphere, cube)" | A simple maths shape used for collision instead of the mesh. |
| Convex / concave | "Convex is much more efficient for collision detection compared to concave shape" | Convex = no dents. Concave = has a dent or hole. |
| Convex hull | — | The tightest convex shape wrapped around a mesh. |
| Bounding volume (BV) | "several types of bounding volumes (BV)" | A simple shape that fully contains an object. |
| AABB | "A rectangular box that fully encapsulate an object with all sides paralleling the canonical axes (x, y, z)" | A box that never rotates. Stored as min and max corner. |
| OBB | "A bounding box that does not aligned with the canonical axes" | A box that rotates with the object. |
| 8-DOP | (picture, slide 37) | A box with its corners cut off (8 slab directions in 2D). |
| Separating axis | "If the two shapes are separated, there must exists a hyperplane (line in 2D) to separate them" | A direction on which the two shadows do not overlap. |
| Broad phase | "Check if there is any possibility of collision" | Cheap filter. Removes most pairs. |
| Narrow phase | "Provide definitive answer" | Exact test on the pairs that are left. |
| BVH | "Each node is a bounding volume (typically AABB)" | A tree of boxes inside boxes. |
| Tunnelling | "If a collision does not occur at the specific time step, it did not happen at all" | A fast or small object passes through a wall between steps. |
| Swept shape | "the union of the shapes at different timestamp" | The shape smeared along its movement. |
| Voronoi diagram | "For every seed pᵢ of a cell Vᵢ, any point in the cell will be closest to it" | Space divided into "nearest seed" regions. |
| Delaunay triangulation | "Bowyer-Watson Algorithm does Delaunay triangulation" | Triangles over the seeds where no seed lies inside any triangle's circumcircle. |
| Circumcircle | — | The circle through the three corners of a triangle. |
| Compute shader | "instruct GPU for general task that involves parallelism" | A GPU program that computes data instead of pixels. |

---

## Part 1 — Kinematics (slides 2–12)

> **In plain words.** This part is about where an object is at a given time, using only position, velocity and acceleration. It never asks what pushes the object. Think of reading a car's trip log, not looking under the bonnet. The exam asks for a ledge or projectile calculation and the Bezier-curve question.
>
> **Words in this part.** *kinematics* = the maths of motion, without forces. *position p* = where an object is. *velocity v* = how fast position changes, with a direction. *acceleration a* = how fast velocity changes. *Δ (delta)* = a change in something. *Δt* = a length of time. *Δp* = displacement, the change of position. *m/s* = metres per second. *m/s²* = metres per second, each second. *Time.deltaTime* = how long the last frame took. *frame-rate independent* = same speed on fast and slow machines. *component* = one part of a velocity, such as horizontal. *cos, sin* = functions that split a slanted speed into two parts. *Bezier curve* = a smooth curve drawn from control points. *parameter u* = a number from 0 to 1 along a curve. *arc length* = the distance measured along a curve. *inverse kinematics* = finding joint angles that put a hand at a goal.

### 1.1 What kinematics is (slides 2, 3)

Slide 2 titles the section "Kinematics — Move for move sake". Kinematics answers "where is the object at time t?" using only position, velocity and acceleration. It does not ask why the object moves, so there is no mass and no force.

Slide 3 is a recall of **inverse kinematics** from the animation lecture: "given the desire position of the end effector, calculate all the angles needed", drawn as a 2D arm with a base, three joint angles θ₁, θ₂, θ₃ and a red end effector, with the formula θ = f⁻¹(x). The point of the recall is the word: in both places "kinematics" means the geometry of motion with no forces.

### 1.2 The equations ★ (slide 4)

> **How to read this.** Each letter is a quantity: p position, v velocity, a acceleration, t time. Δt is a time span and Δp is the change of position. Step 1: write what you are given and what you want. Step 2: pick the one equation that contains exactly those letters. Step 3: put the numbers in. Use Δp = v·Δt when speed is constant. Use Δp = v·Δt + ½·a·(Δt)² when acceleration is constant. Do not drop the Δt after v. Use v_f² = v_i² + 2·a·Δp when you do not know the time (i means start, f means end).

Slide wording: "**Goal**: determine an object's position p at time t. **Assumption**: the velocity v or acceleration a is constant."

Symbols: p = position (m), v = velocity (m/s), a = acceleration (m/s²), t = time (s), Δt = a length of time, Δp = displacement (change of position).

```
Obviously:                       Δp = p(t + Δt) − p(t) = v·Δt

The three equations for motion:  v(t + Δt) = v(t) + a·Δt
                                 Δp = v(t)·Δt + ½·a·(Δt)²
                                 v(t + Δt)² − v(t)² = 2·a·Δp

More commonly used:              Δp = v·Δt                     (constant velocity)
                                 Δp = v(t)·Δt + ½·a·(Δt)²      (constant acceleration)
```

The slide prints the second equation as "Δp = v(t) + ½a(Δt)²" with the Δt after v(t) missing. The slide-7 version (Δy = v_iy·t + ½·a_y·t²) is the correct one, so write it with the Δt.

How to pick an equation: list what is given and what is wanted, then choose the equation that contains exactly those letters.

| Given and wanted | Use |
|---|---|
| v, Δt → Δp (no acceleration) | Δp = v·Δt |
| v, a, Δt → new v | v(t + Δt) = v(t) + a·Δt |
| v, a, Δt → Δp | Δp = v·Δt + ½·a·(Δt)² |
| v, a, Δp → new v (time unknown) | v_f² = v_i² + 2·a·Δp |

### 1.3 Displacement per second and per frame ★ (slide 5)

"Displacement = velocity * time (Δp = v * t) for any constant velocity v."

Between time, at 15 m/s: after 1 s, 15 m; after 2 s, 30 m; after 3 s, 45 m.

Between frames, at 15 m/s, with frames that take 0.02 s, 0.023 s and 0.019 s (the slide asks the question and leaves the working to you):

```
frame 1: Δp = 15 × 0.020 = 0.300 m      total 0.300 m
frame 2: Δp = 15 × 0.023 = 0.345 m      total 0.645 m
frame 3: Δp = 15 × 0.019 = 0.285 m      total 0.930 m   (in 0.062 s; 15 × 0.062 = 0.93, consistent)
```

In Unity this is `transform.position += velocity * Time.deltaTime;`. The slide shows the Unity manual: Time.deltaTime is "The interval in seconds from the last frame to the current one", and inside FixedUpdate it returns Time.fixedDeltaTime.

The slide asks: "What is an added benefit of using this instead of assuming FPS?" Answer: the movement becomes **frame-rate independent**. Frames never take exactly the same time, and different machines run at different FPS. If you add a fixed amount per frame, a 120 FPS machine moves the object twice as fast as a 60 FPS machine. Multiplying by the real frame time gives the same metres per second everywhere, and it stays correct when the frame time jumps.

### 1.4 Acceleration (slide 6)

Acceleration is the change of velocity divided by the time it took:

```
a = Δv / Δt = (v_f − v_i) / (t_f − t_i)        i = initial, f = final
```

Slide example: a car goes 40 mi/hr and "5 seconds later is going 50mi/hr. What is its acceleration in mi/hr²?"

```
a = (50 − 40 mi/hr) / 5 s = 10 mi/hr / 5 s
5 s = 5/3600 hr = 0.00139 hr
a = 10 mi/hr / 0.00139 hr = 7200 mi/hr²
```

The trap is the unit: the time must be converted to hours because the answer is asked in mi/hr².

"Deceleration if a is negative": from 50 to 10 mi/hr in 3 s, a = (10 − 50)/3 s = −40 mi/hr / 3 s (the slide stops here; converted, it is −40 / (3/3600) = −48 000 mi/hr²).

### 1.5 2D motion: running off a ledge ★ (slides 7–9)

> **How to read this.** Split the motion into two separate problems. Gravity acts only down, so a_y = −9.8 and a_x = 0. Step 1: write a table of what is given and what you want for horizontal and for vertical. Step 2: solve vertical first to get the time t in the air. Here Δy = −8 because the player ends 8 m lower, and up is positive. Step 3: use that t in the horizontal part, Δx = v_x × t. The letter i in v_iy means initial (at the start).

Problem solved: where does a jumping or falling object land? The trick is that horizontal and vertical motion are independent. Gravity only acts vertically.

```
Vertical                       Horizontal
a_y = −9.8 m/s²                a_x = 0 m/s²
v_fy = v_iy + a·t              v_x = Δx / t
Δy = v_iy·t + ½·a_y·t²
```

Slide question: "One platform is 8 meters above the ground. If the player runs off the ledge at 10m/s without jumping, how far away from the edge will he land on the ground?"

```
     v_i = 10 m/s
  ━━━━━━━━━━━━→ - - - .
       ↑               ` .
       |                   ` .
      8 m                     ` .
       |                         `.
       ↓                           ↓
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
              |←────── Δx = ? ─────→|
```

Step 1, write the given and find table (slide 8):

| Horizontal given | Horizontal find | Vertical given | Vertical find |
|---|---|---|---|
| v_x = 10 m/s, a_x = 0 m/s² | Δx = ? | v_iy = 0 m/s, a_y = −9.8 m/s², Δy = −8 m | t = ? |

Step 2, vertical first, to get the time in the air (slide 9):

```
Δy = v_iy·t + ½·a_y·t²
−8 = (0)·t + ½·(−9.8)·t²
−8 = −4.9·t²
t² = 1.633 s²
t  = 1.28 s
```

Step 3, horizontal, using that time:

```
v_x = Δx / t   →   Δx = v_x · t = 10 × 1.28 = 12.8 m
```

(Unrounded: t = 1.2778 s, Δx = 12.78 m.) Δy is negative because the player ends lower than he starts and up is positive.

### 1.6 2D motion: jumping at an angle ★ (slides 10, 11)

> **How to read this.** The launch speed is slanted, so first split it. The horizontal part is speed × cos θ. The vertical part is speed × sin θ. The letter θ (say 'theta') is the launch angle. Step 1: split the speed. Step 2: find the final vertical speed with v_fy² = v_iy² + 2·a·Δy, and take the negative root because the player moves down at landing. Step 3: get the time from v_fy = v_iy + a_y·t. Step 4: Δx = v_x × t. Remember: vertical gives the time, horizontal uses the time.

Same ledge, but now the player leaves at 10 m/s at 30° above the horizontal. First split the launch velocity into components:

```
v_x  = 10·cos 30° = 8.66 m/s
v_iy = 10·sin 30° = 5 m/s
```

Vertical. The slide avoids a quadratic by finding the final vertical speed first:

```
v_fy² = v_iy² + 2·a·Δy
v_fy² = (5)² + 2·(−9.8)·(−8) = 25 + 156.8 = 181.8
v_fy  = −13.48 m/s            (take the negative root: the player is moving down at landing)

v_fy = v_iy + a_y·t
−13.48 = 5 + (−9.8)·t
t = 1.89 s
```

Horizontal:

```
Δx = v_x · t = 8.66 × 1.89 = 16.36 m      (slide answer)
```

(Unrounded: t = 1.886 s, Δx = 16.33 m. The slide's 16.36 m comes from rounding t to 1.89 s first. In the exam, keep 3 or 4 significant figures in the working and either value is fine.)

Memory hook for both problems: **"vertical gives the time, horizontal uses the time."**

### 1.7 The Bezier question ★ (slide 12)

> **How to read this.** The curve parameter u is not distance. Step 1: distance travelled is s = v·t (speed times time). Step 2: sample the curve at many u values, and add straight-line lengths to build a table of u and total length. Step 3: find the two table rows that s lies between and interpolate (mix linearly) to get u. Step 4: put that u into the Bezier formula B(u) to get the position. P₀ to P₃ are the four control points.

Slide wording: "Given a Bezier curve, and that I have an object walking on it with velocity v, how do I know where I would be given time t?" The picture is a cubic Bezier with control points P₀, P₁, P₂, P₃. The slide gives no answer; it is asked in class. The same idea has been a past-paper question (a car at constant speed on a Bezier curve).

The link to this lecture is kinematics: at constant speed the **distance travelled along the curve** is s = v·t. The catch is that the Bezier parameter u is not distance. Equal steps of u give unequal steps of distance, because the point moves faster where the control points are far apart. So (standard method; see the curves note for the lecture's own wording):

1. Distance travelled: s = v·t.
2. Sample the curve at many values of u and add up the straight-line lengths between neighbouring samples. This gives a table of (u, cumulative length).
3. Find the two table rows that s lies between and interpolate linearly to get u.
4. Evaluate the Bezier at that u. That is the position.

Small worked example. P₀ = (0, 0), P₁ = (0, 4), P₂ = (4, 4), P₃ = (4, 0), speed v = 2 m/s, time t = 1.5 s, table with 4 segments.

```
s = v·t = 2 × 1.5 = 3 m

u      B(u)              segment length     cumulative length
0      (0, 0)                                0
0.25   (0.625, 2.25)     2.3352              2.3352
0.5    (2, 3)            1.5662              3.9014
0.75   (3.375, 2.25)     1.5662              5.4677
1      (4, 0)            2.3352              7.8029

s = 3 lies between 2.3352 (u = 0.25) and 3.9014 (u = 0.5)
fraction = (3 − 2.3352) / (3.9014 − 2.3352) = 0.4245
u = 0.25 + 0.4245 × 0.25 = 0.3561
position = B(0.3561) = (1.161, 2.752)
```

Note that u = 0.3561 while the object has covered 3/7.80 = 38% of the length; u and distance differ. A finer table gives a better answer (the true length of this curve is 8.000).

---

## Part 2 — Dynamics: force, springs, cloth, water, rigid bodies (slides 13–20)

> **In plain words.** Dynamics works out motion from forces. A heavy trolley and a light trolley with the same push speed up differently, because mass matters. The exam asks for F = m·a, a spring force, the three kinds of cloth springs and what a rigid body is.
>
> **Words in this part.** *dynamics* = motion worked out from forces and mass. *force F* = a push or pull, measured in newtons (N). *mass m* = how much matter an object has, in kilograms. *net force* = all forces added together as vectors. *spring constant k* = how stiff a spring is, in N/m. *x* = how far a spring is stretched from rest. *restoring force* = a force that pulls back to the rest position. *damping* = a force against velocity that makes motion die out. *c* = the damping coefficient, how strong the damping is. *structural spring* = joins direct neighbours, stops stretching. *shear spring* = joins diagonal neighbours, stops skewing. *bend spring* = joins masses two steps apart, stops folding. *Position-Based Dynamics (PBD)* = cloth method that moves points to meet rules. *rigid body* = an object that never bends or stretches. *centre of mass (centroid)* = the one point that stands for the whole object. *torque τ* = a turning force. *angular velocity ω* = how fast something spins. *moment of inertia I* = how hard an object is to spin.

### 2.1 Force ★ (slide 14)

> **How to read this.** F = m·a: force equals mass times acceleration, so a = F / m. For one time step Δt: Δa = F / m is the acceleration, Δv = F·Δt / m is the change of velocity, and Δp = F·(Δt)² / m is the change of position. Step 1: divide force by mass. Step 2: multiply by Δt to get the new speed change. Step 3: multiply again by Δt for the move. Example from the note: F = 10 N, m = 2 kg, Δt = 0.02 s give 5 m/s², 0.1 m/s and 0.002 m.

Section title (slide 13): "Dynamics — Simulating Real Physics". Kinematics needed someone to hand us the velocity or the acceleration. Dynamics works the acceleration out from forces.

"We know that force F, is related to an object's mass m and acceleration a":

```
F = m·a          F = force (newtons, N), m = mass (kg), a = acceleration (m/s²)
```

"Force can be used to simulate various behaviors: spring, joints, connections; gravity, repulsion, pressure." The pictures show a spring being stretched (Δf = k·Δx), a ball with a velocity arrow v being bent by a force arrow F, and a blue ball pushing outward in all directions (repulsion or pressure).

The slide's formulas for what a force does during one time step Δt:

```
Δa = F / m
Δv = F·Δt / m
Δp = F·(Δt)² / m
```

These are one simulation step: get the acceleration, add a·Δt to the velocity, then move by the new velocity times Δt (Δp = Δv·Δt). Worked example: F = 10 N, m = 2 kg, Δt = 0.02 s.

```
Δa = 10 / 2            = 5 m/s²
Δv = 10 × 0.02 / 2     = 0.1 m/s
Δp = 10 × 0.02² / 2    = 0.002 m
```

(Extra, beyond the slides: the exact kinematic displacement from rest is ½·a·(Δt)² = 0.001 m. The slide's Δp has no ½ because it is the step-by-step version, where the position uses the already-updated velocity.)

(Extra, beyond the slides.) Newton's three laws, which F = m·a sits inside:
1. No net force means no change of velocity (an object keeps moving in a straight line or stays still).
2. F = m·a.
3. Every force has an equal and opposite force (when A pushes B, B pushes A back). This is why both objects change velocity in a collision.

### 2.2 Adding up all forces (slide 15)

"Naturally, we can consider all forces and compute the acceleration." The picture is a car with five coloured arrows: **weight** (green, down), **reaction force** (blue, up from the road on each wheel), **driving force** (yellow, forward), **friction** (red, backward at the wheels) and **air resistance** (purple, backward).

Method: add all force vectors to get the net force, then a = F_net / m.

```
            air resistance
        ←━━━━━━
         ______________
        /    driving   \
       |   ━━━━━━━→     |___
       |____________________|
        (o)   ↓weight    (o)
       ↑  ←friction      ↑  ←friction
    reaction          reaction
```

Worked example (my numbers): driving force 3000 N forward, friction 600 N and air resistance 400 N backward, mass 1000 kg. Weight and reaction cancel vertically. F_net = 3000 − 600 − 400 = 2000 N, so a = 2000 / 1000 = 2 m/s² forward.

### 2.3 Spring-mass system ★ (slide 16)

> **How to read this.** Two forces act on the mass. Spring force F_s = −k·x: k is the stiffness and x is the stretch. The minus sign means it points back to rest. Damping force F_d = −c·v: c is the damping strength and v is the speed. Step 1: compute F_s. Step 2: compute F_d. Step 3: add them to get F. Step 4: a = F / m. Example: k = 50, x = 0.2, c = 2, v = 3, m = 2 give −10, −6, −16 and a = −8 m/s².

Problem solved: make things bounce back to a rest shape (ropes, hair, cloth, soft bodies, car suspension).

"We model a spring force (F_s), the force a spring exerts that is proportional to how far it has been stretched or compressed from its resting length."

```
F_s = −k · x        k = spring constant (stiffness, N/m)
                    x = displacement from the resting position (m)
```

The minus sign means the force points back toward the rest position (a restoring force).

"We also model damping (F_d), which simulate the energy loss over time due to friction and air resistance":

```
F_d = −c · v        c = damping coefficient
                    v = relative velocity between the two connected masses
```

Without damping a spring would bounce forever (and with Euler's method it would even gain energy and explode).

```
 wall
  █                     equilibrium
  █                      position
  █                         ┆  displacement x
  █                         ┆ ━━━━━━━━━━→
  █/\/\/\/\/\/\/\/\/\/\/\/\/┆/\/\/\[ mass m ]
  █     spring constant k   ┆ ←━━━━━━━━
  █                         ┆  restoring force F_s = −k·x
```

Worked example: k = 50 N/m, the mass is pulled x = +0.2 m and is moving at v = +3 m/s, c = 2, m = 2 kg.

```
F_s = −50 × 0.2 = −10 N
F_d = −2 × 3    = −6 N
F   = −16 N           →   a = F/m = −16 / 2 = −8 m/s²   (back toward the rest position)
```

### 2.4 Cloth simulation ★ (slides 17, 18)

Slide 17: "Thus, simulation is just the application of force, with unique equations from different domain." Pictures: a cloth mesh hanging from its corners, and a flat plane turning into a draped tablecloth in Blender.

Slide 18: "We can use spring-mass system for cloth simulation. Though more advanced techniques like Position-Based Dynamics are used nowadays."

The cloth is a grid of point **masses** joined by three kinds of springs (the slide's diagram):

```
  ●━━━━●━━━━●━━━━●      ━━  structural springs: each mass to its direct
  ┃ ╲╱ ┃ ╲╱ ┃ ╲╱ ┃          neighbour (left/right, up/down). Stop stretching.
  ┃ ╱╲ ┃ ╱╲ ┃ ╱╲ ┃      ╲╱  shear springs: each mass to its diagonal
  ●━━━━●━━━━●━━━━●          neighbour. Stop the squares collapsing sideways.
  ┃ ╲╱ ┃ ╲╱ ┃ ╲╱ ┃      bend springs: each mass to the mass TWO steps away
  ┃ ╱╲ ┃ ╱╲ ┃ ╱╲ ┃          (skipping one). Resist folding.
  ●━━━━●━━━━●━━━━●
   ╰────────╯  bend spring (skips the middle mass)
```

Each step: for every mass, add gravity + all spring forces + damping, then a = F/m and integrate. Memory hook: **"S-S-B: Structural stops Stretch, Shear stops Skew, Bend stops Bend."**

(Extra, beyond the slides.) **Position-Based Dynamics (PBD)** skips forces for the constraints. It moves each point with its velocity, then directly shifts positions until every constraint (for example "these two points stay 0.1 m apart") holds, then recomputes velocity from the position change. It does not blow up with stiff cloth, which is why it replaced plain springs.

### 2.5 Water simulation (slide 19)

Same sentence again: simulation is the application of force with domain-specific equations. Pictures: a ball splashing into a pool, and oil poured over a toy figure. No formula is given. Low priority; know only that fluids are simulated by forces too (pressure, viscosity, gravity), usually with many particles, and that "Water simulation" is listed again under "Other topics" on slide 88.

### 2.6 Rigid body ★ (slide 20)

"However, in many cases we don't need to simulate the local parts of an object. We just treat the whole object as a singular object, represented by its center of mass (centroid). When force is applied not to a local part of an object, but to the entire object as a singular object, it is called a **rigid body**. In other words, when you move one point in a rigid body, you move all the points."

Pictures: a blue blob labelled "Body" with a red dot at its centre of mass, next to a red point-and-edge frame whose points keep fixed distances.

Contrast: cloth and water are **non-rigid** (every part moves on its own, many small masses). A crate, a car body or a sword is rigid (one mass, one position, one rotation). In Unity this is the Rigidbody component.

(Extra, beyond the slides.) A rigid body can also spin. The rotation versions of the linear quantities are: **angular velocity** ω (how fast it spins, rad/s) instead of v; **torque** τ = r × F (a force applied away from the centre of mass, r is the vector from the centre to the point of push) instead of F; **moment of inertia** I (how hard it is to spin, depends on how the mass is spread out) instead of m; and τ = I·α instead of F = m·a. A push through the centre of mass only moves the body; a push off-centre also spins it.

---

## Part 3 — Simulating over time: Euler's method and error creep (slides 21–26)

> **In plain words.** A computer cannot follow a smooth path. It jumps forward in small steps, like pressing "next" on a flip book. Each jump is a little wrong, and the errors add up. The exam asks you to do Euler steps by hand and to explain error creep and its fix.
>
> **Words in this part.** *vector field* = an arrow at every place showing the push there. *tangent* = a straight line that touches a curve and shows its slope. *time-stepped simulation* = the world moves forward in small time jumps. *Euler's method* = new value = old value + step × slope now. *h* = the step size, the time of one step. *y(i)* = the value at step number i. *F(t(i))* = the slope (rate of change) at step i. *error creep* = small step errors that pile up over time. *FixedUpdate()* = the Unity function for physics code, run at fixed intervals. *Δt = h/n* = cut a step h into n smaller steps. *deterministic* = gives the same result every run. *integrator* = a method that steps a simulation forward. *semi-implicit Euler* = update velocity first, then position. *Verlet, RK4* = other, more accurate stepping methods.

### 3.1 The world as a vector field (slides 21, 22)

"How can we predict long-term behavior given force? Or rather, can we be sure that our physics simulator is correct?"

Slide 21 asks you to "imagine that this world is a vector field of Force": a grid of little arrows, one per position, showing which way the object is pushed there. Slide 22 changes the word to a vector field of "movement" and draws a smooth blue curve that follows the arrows. "If the simulation is perfect, it should follow the field's direction. But note that physics simulation in game engine is a **time-stepped simulation**."

So the true path is a smooth curve, but the computer can only take straight jumps of one time step. The question is how to make the jumps.

### 3.2 Euler's method ★ (slide 23)

> **How to read this.** In y(i+1) = y(i) + h·F(t(i)), y is the value you track, i is the step number, h is the step size, and F is the slope now. Say it as: new = old + step × slope. For a moving object do it twice. Step 1: p(i+1) = p(i) + h·v(i), the position moves with the old velocity. Step 2: v(i+1) = v(i) + h·a, the velocity changes with the acceleration a = F/m. Repeat for each step. Then compare with the exact answer to see the error.

"Use the tangent at the current point to estimate the next point."

```
y(i+1) = y(i) + h · F(t(i))          h = the step
```

y is the quantity being tracked (a position or a velocity), F is its rate of change (the slope of the curve, that is, the tangent) at the current point, and h is the step size. The hand-drawn picture on the slide writes the same thing as dy/dx = F(x, y), y(x₀) = y₀, yₙ = yₙ₋₁ + h·F(xₙ₋₁, yₙ₋₁).

In words: new value = old value + step × slope now. It assumes the slope stays the same for the whole step, which is only true for a straight line.

```
 y
 │                               . true curve (bends up)
 │                           . '
 │                       . '          ● y3
 │                   . '         ●━━━━   Euler follows the tangent at each
 │               . '        ●━━━━        point, so it lags behind a curve
 │          . '        ━━━━ y2           that keeps bending
 │   ●━━━━●━━━━ y1
 │   y0
 └───┼────┼────┼────┼────┼───── t
     t0   t1   t2   t3
       h    h    h
```

For a moving object there are two quantities, so Euler is applied twice per step:

```
p(i+1) = p(i) + h · v(i)        position changes at the rate "velocity"
v(i+1) = v(i) + h · a(i)        velocity changes at the rate "acceleration", a = F/m
```

**Worked example: two Euler steps of a falling ball.** A ball is dropped from y = 10 m with v = 0. Gravity a = −9.8 m/s². Step h = 0.1 s.

```
Step 1 (t = 0 → 0.1):
  y1 = y0 + h·v0 = 10 + 0.1 × 0        = 10.000 m
  v1 = v0 + h·a  = 0 + 0.1 × (−9.8)    = −0.98 m/s

Step 2 (t = 0.1 → 0.2):
  y2 = y1 + h·v1 = 10 + 0.1 × (−0.98)  = 9.902 m
  v2 = v1 + h·a  = −0.98 + 0.1 × (−9.8) = −1.96 m/s

Exact answer at t = 0.2 s:  y = 10 − ½ × 9.8 × 0.2² = 9.804 m,  v = −1.96 m/s
Error in y after two steps: 9.902 − 9.804 = 0.098 m
```

The velocity is exact (the acceleration really is constant), but the position lags because each step used the old, too-small speed.

### 3.3 The simulator (slide 24)

The slide links an online Euler simulator (teaching.smp.uq.edu.au) and shows a screenshot: slope function f(x, y) = 2xy, start x₀ = −1, y₀ = 1, step h = 0.17. The purple curve is the true solution; the blue dots are Euler's points, which sit below it. The table can be reproduced by hand:

```
n=1: y1 = 1      + 0.17 × 2 × (−1)    × 1      = 0.66      x1 = −0.83
n=2: y2 = 0.66   + 0.17 × 2 × (−0.83) × 0.66   = 0.4737    x2 = −0.66
n=3: y3 = 0.4737 + 0.17 × 2 × (−0.66) × 0.4737 = 0.3674    x3 = −0.49
```

The true values are 0.733, 0.569 and 0.468, so the gap grows every step. That growing gap is the next slide.

### 3.4 Error creep ★ (slide 25)

> **How to read this.** Each Euler step goes straight along the tangent, so it lands a little outside the true curved path. The next step starts from that wrong place, so the error grows each step. In the orbit check, the radius grows by a factor √(1 + h²) each step. Here √ means square root and h is the step size. A smaller step means less creep.

"Here, let us assume there is a Force field that will keep the object in orbit. If the step is too large, the object will gradually leave the orbit. Error accumulates the degree of which depends on the step size. The accumulation of error is called **error creep**."

```
            x0 ━━━━━→ x1
        , - ~ - ,       ╲
     ,'           ',      ╲→ x2
    ,               ,       ╲
    ,    true       ,        ↓ x3      each step goes straight along the
    ,    orbit      ,        ┃         tangent, so it always lands OUTSIDE
     ,             ,         ↓ x4      the circle; the next step starts from
       ' - , _ , -'         ╱          the wrong place, so the error adds up
                           ↙
```

Worked check (my numbers). A point at (1, 0) with velocity (0, 1) and acceleration a = −position should circle at radius 1 forever. Euler with h = 0.5:

```
step 1: p = (1, 0) + 0.5·(0, 1)      = (1, 0.5)       v = (0, 1) + 0.5·(−1, 0)     = (−0.5, 1)     radius 1.118
step 2: p = (1, 0.5) + 0.5·(−0.5, 1) = (0.75, 1)      v = (−0.5, 1) + 0.5·(−1, −0.5) = (−1, 0.75)   radius 1.25
step 3:                                                                                            radius 1.398
step 4:                                                                                            radius 1.563
```

The radius grows by a factor √(1 + h²) = 1.118 every step. After 2 seconds the orbit is 56% too big. With h = 0.125 (16 steps for the same 2 seconds) the radius is 1.132, only 13% too big. Smaller step, less creep.

### 3.5 Mitigating error creep ★ (slide 26)

- "Reduce the step size, that is the time step Δt." "Increase the framerate (just for the physics?)". Rendering faster only to make physics accurate is wasteful.
- "Instead, we can have multiple Euler step given a time frame. For each time frame h, perform n number of steps. So, **Δt = h/n**. h is a parameter i[n] the game engine."
- "Unity uses this solution, therefore, **all physics related API call should be placed under FixedUpdate()**."

The Unity manual text on the slide: FixedUpdate is "called at regular, fixed intervals as part of Unity's physics update loop. The interval between calls is determined by the value of Time.fixedDeltaTime ... **The default is 0.02 seconds (50 calls per second).**" The code sample applies `m_Rigidbody.AddForce(transform.up * m_Thrust);` inside FixedUpdate.

Worked example: a physics frame of h = 0.02 s cut into n = 4 sub-steps gives Δt = 0.02 / 4 = 0.005 s.

Why a fixed step and not Time.deltaTime for physics:
- The step size is the same every time, so the error per step is the same and the result is repeatable (deterministic) on every machine.
- A slow frame (a big deltaTime) would mean one huge Euler step, which is exactly when the simulation creeps or explodes.

How the two loops fit together (extra, beyond the slides):

```
every rendered frame:
    accumulator += Time.deltaTime
    while accumulator >= fixedDeltaTime:      // 0, 1 or several physics steps per frame
        FixedUpdate()                         // forces, integration, collision
        accumulator -= fixedDeltaTime
    Update()                                  // input, game logic
    render
```

### 3.6 Other integrators (extra, beyond the slides; low priority)

The slides teach only Euler's method. These names can appear as MCQ distractors.

| Method | Update order | Property |
|---|---|---|
| Explicit (forward) Euler | p += h·v(old); v += h·a | Simplest. Gains energy, can explode with springs. |
| Semi-implicit (symplectic) Euler | v += h·a; then p += h·v(new) | Same cost, much more stable. What most game engines use. |
| Verlet | p(new) = 2·p − p(old) + a·h² | No stored velocity. Stable, popular for cloth and ragdolls. |
| RK4 (Runge-Kutta 4) | Samples the slope 4 times per step and averages | Very accurate, 4× the cost. Rare in games. |

The falling ball again with semi-implicit Euler (velocity first): v₁ = −0.98, y₁ = 10 + 0.1 × (−0.98) = 9.902; v₂ = −1.96, y₂ = 9.902 + 0.1 × (−1.96) = 9.706. Explicit Euler gave 9.902 (too high); semi-implicit gives 9.706 (too low); the exact value 9.804 is in between.

---

## Part 4 — Force vs impulse, kinematics vs dynamics (slides 27–31)

> **In plain words.** A force is a push that lasts. An impulse is a sudden hit in one frame, like a kick. Unity gives four ForceModes that sort pushes by mass and time. The exam asks which mode fits a situation, and how kinematic and dynamic objects differ.
>
> **Words in this part.** *impulse* = an instant push that changes velocity at once. *momentum* = mass times velocity, the "amount of motion". *ForceMode* = the Unity setting that says how a push is applied. *AddForce* = the Unity call that pushes a rigid body. *time dependent* = uses dt, so it acts over time. *mass dependent* = divides by mass, so heavy things change less. *kinematic* = an object you move yourself, ignoring forces. *dynamic* = an object moved by forces and collisions. *dt* = the time step. *non-rigid body* = an object that can bend, such as cloth. *calculus* = advanced maths about change.

### 4.1 Force vs impulse ★ (slide 27)

| Force | Impulse |
|---|---|
| "Push with duration" | "Instantaneous push" |
| "Applied over time" | "To be applied in one frame" |
| "Gradually accelerates" | "Quickly accelerates" |
| "Momentum if sustained" | "Immediate momentum" |

The graph on the slide plots force F (N) against time t (ms) for a collision: zero until "Contact begins" at about 30 ms, a sharp hill up to about 800 N at the "Point of maximum compression", back to zero at "Contact ends" at about 70 ms. The shaded **area under the curve is the impulse**, and its width is the duration Δt.

```
 F (N)
 800 ┤            ╭─╮  ← point of maximum compression
 600 ┤           ╱   ╲
 400 ┤          ╱ ███ ╲        shaded area = impulse J
 200 ┤         ╱ █████ ╲
   0 ┼━━━━━━━━╯━━━━━━━━━╰━━━━━━━━━ t (ms)
     0   20   40    60   80  100
           contact      contact
           begins        ends
             |← duration Δt →|
```

(Extra, beyond the slides, for the formula.) Impulse J = F·Δt = m·Δv, so Δv = J / m. A game does not simulate the 40 ms hill; it applies the whole area in one frame.

### 4.2 Unity ForceMode ★ (slides 27, 28)

> **How to read this.** Four modes, f is the number you pass in, v is the velocity, m is mass and dt is the time step. Force: v += f·dt/m. Acceleration: v += f·dt. Impulse: v += f/m. VelocityChange: v += f. Ask two questions. Is it continuous? Then use dt. Does mass matter? Then divide by m. With f = 10, m = 2, dt = 0.02 the results are 0.1, 0.2, 5 and 10.

"Choose the right ForceMode when using Unity." The Unity table on both slides:

| ForceMode | Unity description | Same as |
|---|---|---|
| Force | "Add a continuous force to the rigidbody, using its mass." | v += f·dt / m |
| Acceleration | "Add a continuous acceleration to the rigidbody, ignoring its mass." | v += f·dt |
| Impulse | "Add an instant force impulse to the rigidbody, using its mass." | v += f / m |
| VelocityChange | "Add an instant velocity change to the rigidbody, ignoring its mass." | v += f |

Slide 28 arranges them as a 2×2 grid:

```
                     time dependent          time independent
                     (continuous, × dt)      (instant, no dt)
 mass dependent      Force                   Impulse
 (÷ m)               v += f·dt/m             v += f/m
 mass independent    Acceleration            VelocityChange
 (no m)              v += f·dt               v += f
```

The notes around the grid say: use the time-dependent pair "when you want to apply a force continuously, each frame, like a rocket engine, jetpack, magnet"; use the time-independent pair for "an instantaneous force, such as on collision response, shooting a bullet, kicking a ball"; use the mass-dependent row when the result should depend on mass (the same gunpowder fires a small bullet fast and a big one slowly); use the mass-independent row when mass should not matter (gravity accelerates all objects equally).

Worked example: f = 10, m = 2 kg, dt = 0.02 s.

```
Force:           Δv = 10 × 0.02 / 2 = 0.1 m/s
Acceleration:    Δv = 10 × 0.02     = 0.2 m/s
Impulse:         Δv = 10 / 2        = 5 m/s
VelocityChange:  Δv = 10            = 10 m/s
```

### 4.3 Where each is used (slides 29, 30)

- Slide 29: "We use **Force** for gravity simulation." Pictures from Super Mario Galaxy: Mario is pulled toward each small planet continuously.
- Slide 30: "We use **Impulse** for bullets/cannons." Pictures: a siege machine firing in Besiege, and a cannon model.

### 4.4 Kinematics vs dynamics ★ (slide 31)

| Kinematics | Dynamics |
|---|---|
| "Simple to use" | "The real, complex physics" |
| "Non-calculus math" | "Can be used for non-rigid bodies" |
| "Can only be used for rigid bodies" | |
| "Ignore the mass" | |

In games: a moving platform, a scripted door or a simple character controller is kinematic (you set the position or velocity yourself). A crate that tumbles, a ragdoll, cloth or water is dynamic (forces decide).

---

## Part 5 — Steering (slides 32–34)

> **In plain words.** Steering moves a character by changing its velocity a little each step, instead of planning the whole route. It is like a driver who only turns the wheel toward the goal. The exam can ask for the behaviour names or one seek calculation.
>
> **Words in this part.** *steering* = moving an agent by adjusting its velocity each step. *agent* = a computer-controlled character. *localized path finding* = choosing a direction from what is nearby only. *seek* = move toward a target. *flee* = move away from a target. *pursue, evade* = chase or run from a moving target. *wander* = drift around smoothly at random. *desired velocity* = the velocity the agent wants right now. *normalize* = change a vector to length 1. *truncate* = cut a vector down to a maximum length. *max_speed, max_force* = limits on speed and on turning push. *A\** = a method that plans a whole route.

"Playing with velocity and force is also another way to enable '**localized path finding**'." Instead of planning a whole route (as A* does), the agent only decides, each step, how to change its velocity based on what is near it.

The behaviours listed on slide 32 (memory hook: **"PEW, OW, QC"**):
- **P**ursue (chase a moving target)
- **E**vade (run from a moving target)
- **W**ander (drift around randomly but smoothly)
- **O**bstacle avoidance
- **W**all / path following
- **Q**ueuing (line up at a doorway instead of pushing)
- **C**ombine behaviours with weights

The picture on slide 32 shows two red agents with a grey "feeler" box in front of them hitting green obstacles; the blue arrow is the sideways steering force that turns them away. Slide 33 shows crowds of small agents at a road crossing and following an S-shaped path.

Slide 34: "Simply compute a desired velocity (seeking, fleeing) and change the current velocity."

```
desired_velocity = normalize(target − position) * max_speed      // seek
steering         = desired_velocity − velocity

steering_force = truncate(steering, max_force)
acceleration   = steering_force / mass
velocity       = truncate(velocity + acceleration, max_speed)
position       = position + velocity
```

The slide prints the first line as `normalize(position − target)`. That vector points away from the target, which is the **flee** direction; for **seek** the vector is target − position, as written above. `truncate(v, max)` shortens a vector to length max if it is longer. `max_force` limits how sharply the agent can turn; `mass` makes heavy agents turn slowly.

```
                    current velocity
                  ↗
                ╱   ╲  seek steering = desired − current
              ╱       ╲
   agent  ▷ ━━━━━━━━━━━━→ desired velocity (seek) ━━━━━━ ⊕ target
          ╱
   ←━━━━━   desired velocity (flee) points the opposite way
```

Worked example (seek): position (0, 0), target (3, 4), velocity (5, 0), max_speed 5, max_force 2, mass 1.

```
target − position = (3, 4), length 5      →  desired_velocity = (3, 4)/5 × 5 = (3, 4)
steering          = (3, 4) − (5, 0)       = (−2, 4), length 4.472
steering_force    = (−2, 4)/4.472 × 2     = (−0.894, 1.789)     (cut down to max_force)
acceleration      = (−0.894, 1.789) / 1   = (−0.894, 1.789)
velocity          = (5, 0) + (−0.894, 1.789) = (4.106, 1.789), length 4.478 < 5, so kept
position          = (0, 0) + (4.106, 1.789)  = (4.106, 1.789)
```

The agent does not snap to face the target; it curves toward it over several steps, which looks natural.

---

## Part 6 — Collision shapes and bounding volumes (slides 35–40)

> **In plain words.** To check touching quickly, the game replaces a detailed model with a simple shape. Like checking two parcels instead of the toys inside. The exam asks which shape to choose and why, and how the shapes compare.
>
> **Words in this part.** *collision detection* = finding out whether objects overlap. *collision primitive* = a simple shape such as a sphere or box. *convex* = no dents, so any line between two points stays inside. *concave* = has a dent or hole. *convex hull* = the tightest convex shape around a mesh. *bounding volume (BV)* = a simple shape that contains an object fully. *culling* = throwing away what is not needed. *sphere* = a ball shape, stored as centre and radius. *AABB* = axis-aligned bounding box, a box that never turns. *OBB* = oriented bounding box, a box that turns with the object. *8-DOP* = a box with its corners cut off. *canonical axes* = the x, y and z directions. *min, max* = the smallest and largest corner of a box. *half-length* = half the size of a box along one direction.

Section title (slide 35): "Collision Detection — Checking for Collision". The question is simple: do two objects overlap right now? The hard part is doing it fast.

### 6.1 Shapes for collision detection ★ (slide 36)

- "Typically, for collision detection, we can use Collision primitives (e.g. sphere, cube)."
- "We can also use convex hull."
- "Convex is much more efficient for collision detection compared to concave shape."
- "If the shape is concave, turn it into convex by breaking it into convex shapes."

The four pictures show an off-road truck: the real model; one blue convex hull wrapped around it (labelled "Convex"); the truck built from red primitives (two boxes for the body, two round shapes for the wheels); and a red outline that follows the truck closely, labelled "Concave", with a yellow line drawn across the hollow under the body between the wheels.

The yellow line is the test for convexity: **a shape is convex if the straight line between any two points of the shape stays inside the shape.** If some line leaves the shape, it is concave.

```
   convex                         concave
    ________                      ┌──┐      ┌──┐
   /        \                     │ a│━━━━━━│b │   the line a–b crosses the gap,
  /  a━━━━b  \                    │  └──────┘  │   so it leaves the shape
  \__________/                    └────────────┘
```

Why convex is cheaper: for convex shapes there are fast exact tests (the separating axis theorem in Part 7), and two convex shapes touch in one region only. A concave shape needs a triangle-by-triangle test. So the truck is split into a few convex parts (body boxes and wheels, as in the third picture), and a table into a top + four legs.

### 6.2 Bounding volumes ★ (slide 37)

"There are several types of bounding volumes (BV) you can consider to use." A bounding volume is a simple shape that completely contains the object. If two bounding volumes do not overlap, the objects inside cannot overlap either, so the expensive test is skipped.

The slide's figure (from Ericson 2004) shows the same rocket inside five volumes, with two arrows above:

```
        ━━━━━━━━━━ BETTER BOUND, BETTER CULLING ━━━━━━━━━━→
        ←━━━━━━━━━━ FASTER TEST, LESS MEMORY ━━━━━━━━━━━━━━

          ___         ┌─────┐        ╱╲          ╱‾‾╲        ╱‾╲
        ╱     ╲       │     │      ╱    ╲       │    │      ╱   │
       │   ◊   │      │  ◊  │      ╲  ◊  ╲      │ ◊  │     │ ◊  ╱
        ╲ ___ ╱       └─────┘        ╲  ╱        ╲__╱       ╲_╱
        SPHERE         AABB          OBB        8-DOP    CONVEX HULL
```

Reading the arrows: going right, the volume hugs the object more tightly, so fewer false alarms ("better culling"). Going left, the test is cheaper and the volume needs fewer numbers to store.

| BV | Stored as | Fit | Test cost |
|---|---|---|---|
| Sphere | centre + radius (4 numbers) | Poor for long thin objects | Cheapest: one distance check. Rotation changes nothing. |
| AABB | min corner + max corner (6 numbers) | Loose when the object is tilted | Very cheap: compare intervals on x, y, z. Must be rebuilt when the object rotates. |
| OBB | centre + 3 axes + 3 half-lengths | Tight, rotates with the object | Costlier: projection on several axes. |
| 8-DOP | min and max along 4 fixed directions | Tighter than AABB (corners cut off) | More comparisons than AABB. |
| Convex hull | list of vertices / faces | Tightest convex shape | Most expensive, most memory. |

Memory hook, left to right: **"Some Animals Often Dig Caves"** = Sphere, AABB, OBB, DOP, Convex hull.

(Extra, beyond the slides: "k-DOP" means discrete oriented polytope with k faces. An AABB is a 4-DOP in 2D and a 6-DOP in 3D.)

### 6.3 Axis-aligned bounding box, AABB ★ (slide 38)

> **How to read this.** An AABB can be stored two ways: Min and Max corners, or centre Position and Size. To convert: Min = Position − Size/2 and Max = Position + Size/2. Step 1: halve each size. Step 2: subtract and add to the centre on each axis. Example: Position (2, 1, 0), Size (4, 2, 2) give Min (0, 0, −1) and Max (4, 2, 1). To build one from a mesh, take the smallest and largest x, y and z of all vertices.

"A rectangular box that fully encapsulate an object with all sides paralleling the canonical axes (x, y, z)."

The picture labels the two ways to store it: the corners **Min** and **Max**, or the centre **Position** plus **Size.x, Size.y, Size.z**.

```
              ┌────────────────────● Max
             ╱│                   ╱│
            ╱ │       Size.y     ╱ │
           ┌──┼────────│────────┐  │
           │  │   Position●─────│──│─ Size.x
           │  └ ─ ─ ─ ─╱─ ─ ─ ─ │─ ┘
           │ ╱     Size.z       │ ╱
       Min ●────────────────────┘
```

Converting: Min = Position − Size/2, Max = Position + Size/2. Example: Position (2, 1, 0), Size (4, 2, 2) gives Min (0, 0, −1) and Max (4, 2, 1). To build an AABB from a mesh, take the smallest and largest x, y and z over all vertices.

### 6.4 Oriented bounding box, OBB (slide 39)

"A bounding box that does not aligned with the canonical axes." The picture is a tilted box with centre **C**, its own three axes **u, v, w**, and half-lengths **h_u, h_v, h_w** along them. So an OBB is stored as centre + orientation + half-sizes.

### 6.5 AABB vs OBB ★ (slide 40)

Picture only: a wireframe robot. Upright, its AABB fits well. Rotated, the AABB must grow to stay axis-aligned and now contains a lot of empty space. The OBB (yellow) rotates with the robot and still fits tightly.

| | AABB | OBB |
|---|---|---|
| Follows rotation | No, it is recomputed and gets bigger | Yes |
| Fit | Loose for rotated objects | Tight |
| Overlap test | 3 interval comparisons | Projection on up to 15 axes in 3D |
| Typical use | Broad phase, BVH nodes, static level geometry | Narrow phase for box-like objects (crates, vehicles) |

---

## Part 7 — The intersection tests (slides 41–46)

> **In plain words.** These are the exact recipes to decide whether two shapes touch. Each one turns the question into a few numbers to compare. The exam asks you to run them by hand and show the steps.
>
> **Words in this part.** *interval* = a range from a start number to an end number. *b, e* = begin and end of an interval. *centre c* = the middle point of a sphere. *radius r* = distance from the centre to the surface. *d* = the distance between two centres. *penetration depth* = how far two shapes overlap. *contact normal n* = a direction pointing from one shape to the other. *contact point* = the place where they touch. *plane* = a flat surface that goes on forever. *r₀* = a known point on the plane. *normal n* = a unit direction perpendicular to a plane. *signed distance k* = distance to a plane, positive in front, negative behind. *dot product ·* = one number showing how much two directions agree. *projection* = the shadow of a shape on an axis. *separating axis* = a direction where two shadows do not overlap. *SAT* = short for separating axis theorem. *hyperplane* = a line in 2D, a flat sheet in 3D. *GJK* = another test for convex shapes. *Minkowski difference* = a shape built from two shapes, used by GJK.

### 7.1 AABB against AABB ★ (slide 41)

> **How to read this.** On one axis, each box is an interval from b (begin, its min) to e (end, its max). Two intervals overlap when b_i ≤ e_j and b_j ≤ e_i. Step 1: check x. Step 2: check y. Step 3: check z. If any axis shows a gap, stop: no collision. The boxes collide only if all three axes overlap. The letters i and j just name the two boxes.

"Simply check for each dimension." Project both boxes onto one axis. Each box becomes an interval from b (begin, the min) to e (end, the max). The slide draws the four possible cases for box i and box j:

```
 separated:      i ├────┤                       j ├────┤
                         j ├────┤     or                  i ├────┤
              ──┼────┼────┼────┼──→ axis      ──┼────┼────┼────┼──→ axis
                bi   ei   bj   ej               bj   ej   bi   ei
                (ei < bj)                       (ej < bi)

 overlapping:        i ├──────┤                 i ├──────┤
                 j ├──────┤           or              j ├──────┤
              ──┼───┼───┼────┼──→ axis        ──┼───┼───┼────┼──→ axis
                bj  bi  ej   ei                 bi  bj  ei   ej
                (bj < bi < ej)                  (bi < bj < ei)
```

Slide wording: "If box i and box j overlap along the axis, then we must have bj < bi < ej or bi < bj < ei. If they are separated, then we must have ei < bj or ej < bi. Exactly one of these four conditions is always true the other three are always false. If two AABBs overlap, then their interval along some coordinate axes must overlap."

The practical rule:

```
overlap on one axis   ⇔   b_i ≤ e_j   AND   b_j ≤ e_i
boxes collide         ⇔   overlap on x  AND  overlap on y  AND  overlap on z
```

The boxes collide only if the intervals overlap on **every** axis (the slide says "some"). One axis with a gap is enough to say "no collision" and stop early.

**Worked example.** Box A: min (1, 1, 0), max (4, 3, 2). Box B: min (3, 2, 1), max (6, 5, 4).

```
x:  A [1, 4]   B [3, 6]    1 ≤ 6 and 3 ≤ 4   → overlap
y:  A [1, 3]   B [2, 5]    1 ≤ 5 and 2 ≤ 3   → overlap
z:  A [0, 2]   B [1, 4]    0 ≤ 4 and 1 ≤ 2   → overlap
All three overlap  →  A and B collide (shared region x 3..4, y 2..3, z 1..2).
```

Box C: min (5, 0, 0), max (7, 2, 2) against A:

```
x:  A [1, 4]   C [5, 7]    e_A = 4 < b_C = 5  → separated on x  →  no collision. Stop.
```

### 7.2 Sphere against sphere ★ (slide 42)

> **How to read this.** c_A and c_B are the two centres, r_A and r_B the radii. Step 1: find d, the distance between centres, d = |c_B − c_A|. The bars mean "length of". Step 2: they collide if d ≤ r_A + r_B. Or compare d² with (r_A + r_B)² to avoid a square root. Step 3: depth = r_A + r_B − d. Step 4: normal n = (c_B − c_A)/d. The good contact point splits the centre line in the ratio of the radii.

The three bullets printed on this slide ("Make small objects larger / Make objects go slower / Shorter time step") are a copy of slide 67 and do not belong to the test. The content is in the picture: two circles with centres c_A, c_B and radii r_A, r_B, drawn apart (top) and overlapping (bottom).

The test (not written on the slide, but it is what the picture shows): two spheres overlap when their centres are closer than the two radii added together.

```
d = |c_B − c_A|                       distance between centres
collide          ⇔   d ≤ r_A + r_B
faster form      ⇔   d² ≤ (r_A + r_B)²        (no square root needed)
penetration depth = r_A + r_B − d
contact normal n  = (c_B − c_A) / d            (unit vector from A to B)
```

```
        not colliding                         colliding
     ╭───╮          ╭─────╮               ╭───╮╭─────╮
    │ cA●━━━━━━━━━━━━━●cB  │             │ cA●━━╳━━●cB  │
     ╰───╯          ╰─────╯               ╰───╯╰─────╯
      rA    d > rA+rB   rB                   d < rA + rB
```

The lower picture marks two candidates for the **contact point**:
- magenta, "(c_B − c_A)/2 **(bad)**": the midpoint between the centres. With different radii it is not in the middle of the overlap and can even lie outside one sphere.
- green, "|p − c_A| / |p − c_B| = r_A / r_B **(good)**": the point on the centre line that divides it in the ratio of the radii, p = c_A + (r_A / (r_A + r_B))·(c_B − c_A).

**Worked example.** c_A = (1, 2, 0), r_A = 2. c_B = (4, 6, 0), r_B = 3.5.

```
c_B − c_A = (3, 4, 0)
d² = 3² + 4² + 0² = 25              (r_A + r_B)² = 5.5² = 30.25
25 ≤ 30.25  →  the spheres collide

d = 5        penetration depth = 5.5 − 5 = 0.5
normal n = (3, 4, 0)/5 = (0.6, 0.8, 0)
good contact point p = (1, 2, 0) + (2/5.5)·(3, 4, 0) = (2.091, 3.455, 0)
   check: |p − c_A| = 1.818, |p − c_B| = 3.182, ratio 0.571 = 2/3.5
bad point (midpoint) = (2.5, 4, 0), which is 2.5 from c_A, outside sphere A (r_A = 2)
```

A third sphere c_C = (8, 2, 0), r_C = 1 against A: d² = 7² = 49 > (2 + 1)² = 9, so no collision.

### 7.3 The plane (slide 43)

A plane is described by one point on it and its normal. "Vector form for a plane":

```
n · (r − r₀) = 0        n  = (a, b, c), the normal (perpendicular to the plane)
                        r₀ = (x₀, y₀, z₀), a known point on the plane
                        r  = (x, y, z), any point on the plane
```

It says: the vector from r₀ to any point of the plane is perpendicular to n. For a point q that is not on the plane, with |n| = 1, the same expression gives the **signed distance** k = n · (q − r₀): positive on the side the normal points to, negative behind. (The slide's figure is a maths-book drawing with z up; in Unity up is y.)

### 7.4 Sphere against plane ★ (slide 44)

> **How to read this.** The plane has a point r₀ and a unit normal n. The sphere has centre c and radius r. Step 1: k = n · (c − r₀), the height of the centre above the plane. Step 2: if k ≥ r, there is no collision. Step 3: if k < r, there is a collision. Depth = r − k, contact point = c − k·n, and the normal is n. The normal must have length 1, or k is not a distance.

"Draw a line between r₀ and c" (c = sphere centre, r = radius). The height of the centre above the plane is

```
k = n · (c − r₀)            with n a unit normal
```

- "Quick rejection test: k (normal pointing to center c) is greater than or equal to r" → no collision.
- "Contact point and penetration depth, normal equal to plane normal (k is less than r)" → collision.

```
   no collision (k ≥ r)                   collision (k < r)

         ╭─────╮
        │   c   │   r                         ╭─────╮
         ╰──┆──╯            normal           │   c   │  r        normal
            ┆ k               ↑        ━━━━━━━╰──┆──╯━━━━━━━       ↑
  ━━━━━━━━━━┷━━━━━━━━━━━━━━━━━┷━━             k ┆ (shorter than r)
                                           the sphere pokes below the plane
```

```
penetration depth = r − k
contact point     = c − k·n          (the centre dropped straight onto the plane)
contact normal    = n                (the plane's normal)
```

**Worked example 1** (flat ground). Plane y = 0: n = (0, 1, 0), r₀ = (0, 0, 0). Sphere c = (2, 0.7, 1), r = 1.

```
k = (0, 1, 0) · (2, 0.7, 1) = 0.7        0.7 < 1  →  collision
penetration depth = 1 − 0.7 = 0.3
contact point = (2, 0.7, 1) − 0.7·(0, 1, 0) = (2, 0, 1)        normal = (0, 1, 0)
```

**Worked example 2** (tilted plane). n = (0, 0.6, 0.8), r₀ = (0, 0, 5). Sphere c = (1, 3, 6), r = 1: c − r₀ = (1, 3, 1), k = 0.6×3 + 0.8×1 = 2.6 ≥ 1, so no collision. Sphere c = (1, 1, 5), r = 1: c − r₀ = (1, 1, 0), k = 0.6 < 1, so collision with depth 0.4 and contact point (1, 1, 5) − 0.6·(0, 0.6, 0.8) = (1, 0.64, 4.52).

### 7.5 OBB check (slide 45)

"What if we have an OBB? We can project the points on to an axis and check similarly as before."

Projecting a point p onto an axis with direction a gives one number, p · a (the position of its shadow on that axis). Project every corner of a box, keep the smallest and largest number, and the box becomes an interval, just like in the AABB test. The slide shows a tilted blue box and an upright cyan box projected on a slanted axis twice: once the two shadow intervals overlap ("overlap", red), once there is a gap ("separation", green).

### 7.6 Separating axis theorem, SAT ★ (slide 46)

> **How to read this.** SAT works for convex shapes only. Step 1: list the axes, which are the edge normals of both shapes. Step 2: for each axis, compute vertex · axis for every corner of each shape, and keep the smallest and largest number. That gives two intervals (shadows). Step 3: if the intervals have a gap (maxA < minB or maxB < minA), stop: no collision. Step 4: if no axis shows a gap, the shapes collide.

- "If the two shapes are separated, there must exists a hyperplane (line in 2D) to separate them."
- "Check the normals for all faces (edges in 2D) for the separating axis."

Left picture: a pink polygon and a blue blob with a black **separating line** between them, and a green **separating axis** perpendicular to that line. The shadows of the two shapes on the green axis do not overlap. Right picture: a triangle and a pentagon with thin arrows sticking out of the triangle's edges; those edge normals are the candidate axes.

```
          separating line
               ╲
     ┌─────┐    ╲     ╱╲
     │  A  │     ╲   ╱ B ╲
     └─────┘      ╲  ╲  ╱
        ┆    ┆     ╲  ┆ ╲╱┆
  ━━━━━━┿━━━━┿━━━━━━━━┿━━━┿━━━━→ separating axis (⊥ to the line)
        [ A's ]  gap  [ B's ]
         shadow        shadow
```

The algorithm (for **convex** shapes only):

```
for each axis a in (edge normals of A) + (edge normals of B):
    [minA, maxA] = smallest and largest of (vertex · a) over A's vertices
    [minB, maxB] = smallest and largest of (vertex · a) over B's vertices
    if maxA < minB or maxB < minA:
        return NOT COLLIDING        // a is a separating axis: stop early
return COLLIDING                    // every axis showed overlap
```

One gap proves separation. To prove a collision, every axis must show overlap. The AABB test is the special case where the axes are x, y and z. (Extra, beyond the slides: for two boxes in 3D the full list is 3 face normals of A + 3 of B + 9 edge-cross-edge directions = 15 axes.)

**Worked example (2D).** A is the square with corners (0, 0), (2, 0), (2, 2), (0, 2). B is a diamond with corners (1.7, 2.9), (4.1, 2.9), (2.9, 1.7), (2.9, 4.1). A's edge normals are (1, 0) and (0, 1); B's are (1, 1) and (1, −1). (For a yes/no answer the axes need not be unit length.)

```
axis (1, 0):   A → x values 0..2          B → 1.7..4.1         overlap
axis (0, 1):   A → y values 0..2          B → 1.7..4.1         overlap
axis (1, 1):   A → x+y = 0, 2, 4, 2  → [0, 4]
               B → x+y = 4.6, 7.0, 4.6, 7.0 → [4.6, 7.0]       4 < 4.6: GAP
(1, 1) is a separating axis  →  the shapes do NOT collide.
```

Note that an AABB-only test (the first two axes) would have reported a collision. The extra axis from the tilted shape is what catches the gap near the corner.

(Extra, beyond the slides.) **GJK** is the other standard narrow-phase test for convex shapes. It uses the Minkowski difference of the two shapes: they overlap exactly when that difference contains the origin. Name recognition only.

---

## Part 8 — Broad phase, narrow phase and the BVH (slides 47–63)

> **In plain words.** Testing every pair of objects is far too slow. So the game first throws away pairs that are clearly far apart, then tests only the rest carefully. Like checking a few suspects, not the whole town. The exam asks you to explain both phases and why both are needed.
>
> **Words in this part.** *pair* = two objects tested against each other. *n(n−1)/2* = the number of pairs among n objects. *O(n²)* = work that grows with the square of the object count. *broad phase* = a cheap filter that removes pairs that cannot touch. *narrow phase* = the exact test on the pairs that are left. *false positive* = a "maybe" that turns out to be no. *false negative* = a real hit that was missed. *spatial data structure* = a way to store objects by where they are. *BVH* = bounding volume hierarchy, a tree of boxes inside boxes. *node* = one box in the tree. *leaf* = a node with no children. *subtree* = a node and everything below it. *space partitioning* = cutting space into regions. *KD-tree, quadtree, octree, R-tree* = other tree ways to sort space. *top-down splitting* = building the tree by splitting one big box. *collision response* = what happens after a hit: push apart and change speed. *humanoid* = a human-shaped character.

### 8.1 Why testing everything is too slow ★ (slide 47)

- "It is computational very expensive to test two arbitrary objects for collision and determining their contact regions."
- "20 objects = 190 pairs."
- "We would like to quickly get rid of unnecessary tests."
- "The worst-case scenario for doing collision detection is O(n²) pair tests, but it is rare that all objects are in contact with each other. On average we can expect to do better than O(n²)."
- "Broad phase collision detection does not change the time complexity, but it does ease the work-load."
- "Point location techniques and Range search, e.g., KD-Trees, Quad-Trees, R-Trees..etc"

(The picture is a detailed doll model: a reminder that one exact mesh-against-mesh test is already costly.)

The number of pairs among n objects:

```
pairs = n·(n − 1) / 2
n = 20    →  20 × 19 / 2     = 190
n = 100   →  100 × 99 / 2    = 4 950
n = 1000  →  1000 × 999 / 2  = 499 500
```

### 8.2 The two phases ★ (slide 48)

| | Broad phase | Narrow phase |
|---|---|---|
| Slide wording | "Check if there is any possibility of collision"; "Significantly reduce the number of candidate collisions"; "Use spatial data structures to improve efficiency" | "Use the previously discussed strategy to check for collision"; "Provide definitive answer" |
| Input | All objects | Only the candidate pairs from the broad phase |
| Shapes used | Bounding volumes (sphere, AABB) | The real collision shapes (convex hulls, OBBs, meshes) |
| Answer | "maybe" or "definitely not" | "yes" or "no", plus contact point, normal, depth |
| Cost per test | Very low | High |
| Mistakes allowed | False positives are fine, false negatives are not | None |

### 8.3 The pipeline in pictures ★ (slides 49–53)

All five slides show the same flow chart with one box highlighted, and the same scene: three large objects A, B, C and several small ones.

```
 ┌──────────┐    ┌───── Collision Detection Module ─────┐    ┌────────────┐
 │ Geometry │ ─→ │  Broad Phase   ─→   Narrow Phase     │ ─→ │ Collision  │
 └──────────┘    └──────────────────────────────────────┘    │ Response   │
                                                             └────────────┘
```

- Slide 49, **Geometry**: the objects as detailed triangle meshes. B and C are close together.
- Slide 50, **Broad phase** with bounding **spheres**: every mesh is replaced by a circle. Only the circles of B and C overlap (a spark is drawn there). A and all the small objects are dropped.
- Slide 51, **Broad phase** with **AABBs**: the same, with boxes. Again only B and C overlap.
- Slide 52, **Broad phase** with **space partitioning**: vertical red lines cut the world into strips. Only objects that share a strip can touch, so only they are compared.
- Slide 53, **Narrow phase**: only the meshes of B and C are left. The exact test finds the real contact (drawn in red).

After the narrow phase comes **collision response**: pushing the objects apart and changing their velocities (Part 12).

```
 broad phase (cheap boxes)                 narrow phase (exact shapes)

  ┌──┐        ┌───────┐                          ____
  │  │   ┌────┼──┐    │   ┌─┐                   ╱ B  ╲___
  └──┘   │ B  │▒▒│ C  │   └─┘       →          ╱    ╱╳   ╲      only this pair
  ┌────┐ └────┼──┘    │                        ╲___╱  C   ╱     is tested exactly
  │ A  │      └───────┘                             ╲____╱
  └────┘  only the B–C boxes overlap
```

### 8.4 Bounding volume hierarchy, BVH ★ (slide 54)

- "Bounding Volume Hierarchies are spatial data structure."
- "Each node is a bounding volume (typically AABB)."
- "Check for collision node by node, if there is collision, we can ship the whole subtree." (Read this as: if there is **no** collision with a node's volume, we can **skip** its whole subtree.)

The figure: a big box A contains box B and box C. B contains a spiral, a circle, a star and a cube; C contains a starburst and a triangle. Below it is the same thing as a tree.

```
  ┌─A───────────────────────────┐                 A
  │ ┌─B──────────────┐ ┌─C────┐ │               ╱   ╲
  │ │ ┌────┐ ┌─────┐ │ │  ✸   │ │              B     C
  │ │ │ @  │ │ ▰   │ │ │      │ │            ╱   ╲   ╱ ╲
  │ │ │ ○  │ │ ☆   │ │ │  △   │ │           □     □ ✸   △
  │ │ └────┘ └─────┘ │ └──────┘ │          ╱ ╲   ╱ ╲
  │ └────────────────┘          │         @   ○ ☆   ▰
  └─────────────────────────────┘
```

How a query works (for example "what does this bullet's box touch?"):

```
function Query(node, box):
    if not Overlap(node.volume, box): return        // skip the whole subtree
    if node is a leaf: report node.object           // goes to the narrow phase
    else: Query(node.left, box); Query(node.right, box)
```

If the bullet's box does not touch C, the starburst and the triangle are never looked at. With 1024 objects in a balanced tree (10 levels) a query costs about 20 box tests instead of 1024.

### 8.5 Building the BVH ★ (slides 55–59)

> **How to read this.** Top-down splitting builds the tree from the outside in. Step 1: make one box around everything (the global AABB). Step 2: find its longest axis. Step 3: split the box in the middle of that axis into two halves. Step 4: repeat inside each half until each node holds one object. For a query, start at the root and skip any node the query box does not overlap.

"**Top Down Splitting**: A simple way to build the BVH":
1. "(Optional) Create an AABB for each object"
2. "Find a global AABB to fill in all the geometry"
3. "Split the BV into (approximately) two equal sized AABB"
4. "Choose the longest axis to split"

Then repeat steps 2 to 4 inside each half until every node holds one object (or a few).

The picture sequence: slide 56 "Suppose you have some shapes" (six blue shapes: triangle, diamond, hexagon, tall triangle, pentagon, square). Slide 57 "First, you can provide them with AABB" (a thin box around each). Slide 58 "We find the global AABB" (one green box around all six). Slide 59 is a video ("BVH Demo") that shows the splitting continuing; the page is black in the PDF.

**Worked example.** Four objects with AABBs on the x axis (all have y from 0 to 1): O1 [0, 1], O2 [2, 3], O3 [6, 7], O4 [8, 9].

```
global AABB: x 0..9, y 0..1      longest axis = x (length 9 against 1)
split at the middle, x = 4.5:    left = {O1, O2}        right = {O3, O4}
left AABB  x 0..3  → split at 1.5 → leaves O1 | O2
right AABB x 6..9  → split at 7.5 → leaves O3 | O4

                 [0..9]
                ╱      ╲
           [0..3]      [6..9]
           ╱    ╲      ╱    ╲
         O1     O2   O3     O4

Query box x 6.5..6.8:  root overlaps → [0..3] no (O1 and O2 skipped together)
                       → [6..9] yes → O3 yes (candidate) → O4 no
```

### 8.6 BVH inside one complex object (slides 60–63)

"You can also use BVH for a complex object (e.g. humanoid)." A BVH is not only for a whole scene; one detailed object can have its own tree.

- Slide 60: a character whose limbs each have a box; the truck again as a set of boxes; and a bunny shown as mesh → bounding volumes → tree → resulting BVH.
- Slide 61: "Simple 2D stick object" made of six sticks s₁..s₆, then "Approximating by a circle" (one big circle a₁ around everything).
- Slide 62: "More detail approximation by partitioning": three circles b₁, b₂, b₃, each around two sticks; then six circles c₁..c₆, one per stick.
- Slide 63: all levels drawn on top of each other, with the tree a₁ → b₁, b₂, b₃ → c₁..c₆ → s₁..s₆, and the rule: "**A BV at level i encloses the geometry of all its children at level i − 1.**"

```
                    a1                    level 3: one circle for the whole figure
              ╱      │      ╲
            b1       b2       b3          level 2: one circle per body part
           ╱ ╲      ╱ ╲      ╱ ╲
         c1   c2  c3   c4  c5   c6        level 1: one circle per stick
          │    │   │    │   │    │
         s1   s2  s3   s4  s5   s6        the real geometry
```

In games: a sword swing is first tested against the enemy's single big volume; only if that hits are the head, torso and limb volumes tested (this is how hit boxes for head shots work).

### 8.7 Other broad-phase structures (extra, beyond the slides except for the names)

Slide 47 names "KD-Trees, Quad-Trees, R-Trees"; slide 52 draws strips; the code on slide 87 mentions a "uniform spatial grid". One line each:

| Structure | Idea | Good for |
|---|---|---|
| Uniform grid (spatial hash) | Cut space into equal cells; test only objects in the same or neighbouring cells | Many objects of similar size (particles) |
| Quadtree (2D) / octree (3D) | Split a cell into 4 / 8 children when it holds too many objects | Unevenly spread objects |
| KD-tree | Split space with one axis-aligned plane at a time | Static scenes, nearest-neighbour search |
| BVH / R-tree | Tree of boxes around objects (boxes may overlap) | Moving objects, ray casts |
| Sweep and prune | Sort the AABB ends along one axis; only boxes whose intervals overlap on it are pairs | Scenes that change little between frames |

---

## Part 9 — Tunnelling and swept shapes (slides 64–70)

> **In plain words.** The game looks at the world only at each time step, like photos taken at fixed times. A fast ball can be on one side of a thin wall in one photo and on the other side in the next, so the hit is never seen. The exam asks you to explain this and its fixes.
>
> **Words in this part.** *tunnelling* = an object passes through a wall between two time steps. *time step* = the time between two physics updates. *snapshot* = the world at one moment. *swept shape* = a shape smeared along its movement. *union* = everything covered by two shapes together. *w* = wall thickness. *r* = radius of the moving ball. *v·Δt* = the distance moved in one step. *false positive* = a reported hit that did not really happen. *time of impact* = the moment two objects first touch. *continuous collision detection (CCD)* = tests that cover the whole path of motion. *ray cast* = shooting a line to find the first thing it hits. *capsule* = a cylinder with round ends.

### 9.1 What tunnelling is ★ (slide 64)

- "A problem with collision checking is that it also depends on the time step."
- "In a way, the game world exists only in the specific time step."
- "If a collision does not occur at the specific time step, it did not happen at all."

Three pictures: a ball that is left of a thin wall in one step and right of it in the next; a square moving diagonally whose snapshots straddle a wall; and a bouncing ball over a floor with the caption "We never actually see a snapshot of the ball hitting the ground!".

```
   t0         t1         t2    ┃wall┃    t3
    ○          ○          ○    ┃    ┃     ●
                               ┃    ┃
   tested     tested    tested          tested
   no hit     no hit    no hit          no hit   → the ball is through the wall
```

The collision test only runs at the sampled moments. Between t2 and t3 the ball crossed the wall, but neither snapshot overlaps the wall, so for the engine nothing happened. This is **tunnelling**.

### 9.2 What makes it worse ★ (slides 65, 66)

> **How to read this.** A ball of radius r overlaps a wall of thickness w while its centre is inside a zone of length w + 2r. It moves v·Δt each step (v speed, Δt step time). If v·Δt is larger than the zone, a step can jump over it. So the safe condition is v·Δt ≤ w + 2r. Step 1: compute w + 2r. Step 2: divide by Δt to get the largest safe speed. Example: w = 0.2, r = 0.1 give 0.4, and 0.4 / 0.02 = 20 m/s.

- Slide 65: "It is easier for **small** objects to tunnel." Four rows of balls with the same step length but growing size: the three smaller ones jump over the wall, the largest one overlaps it.
- Slide 66: "It is easier for **faster** (with respect to the FPS) objects to tunnel." Four rows of equal balls with shrinking step length: the fast rows skip the wall, the slowest row hits it.

Put as a formula (my derivation): a ball of radius r moving straight at a wall of thickness w overlaps the wall while its centre is inside a zone of length w + 2r. It moves v·Δt per step. A snapshot is guaranteed to land in the zone only if

```
v · Δt  ≤  w + 2r
```

**Worked example.** Ball radius 0.1 m, wall from x = 2.0 to 2.2 (w = 0.2 m), Δt = 0.02 s, speed 50 m/s, start at x = 0.5.

```
distance per step = 50 × 0.02 = 1.0 m         zone length = 0.2 + 2 × 0.1 = 0.4 m
positions: 0.5 → 1.5 → 2.5
at 1.5 the ball covers 1.4..1.6 (in front of the wall); at 2.5 it covers 2.4..2.6 (behind it)
→ no overlap is ever tested: the ball tunnels.
largest safe speed = 0.4 / 0.02 = 20 m/s
```

### 9.3 Naive solutions ★ (slide 67)

"Naïve Solution to Tunneling":
- "Make small objects larger" (bigger r)
- "Make objects go slower" (smaller v)
- "Shorter time step (faster FPS)" (smaller Δt)

Each one shrinks one side of v·Δt ≤ w + 2r. They are called naive because they change the game (a bullet as big as a football, a slow bullet) or cost CPU time (more physics steps), and none of them gives a guarantee for every speed.

### 9.4 Swept shapes ★ (slides 68, 69)

- "Instead, we can include the motion into the shape."
- "Swept shapes is the union of the shapes at different timestamp."
- "If the shape is convex, swept shape is also convex."

Picture: a small convex shape at its old position and its new position with an arrow between them; then the two joined; then the result, one long convex shape covering everything the object passed through.

```
   position at t        position at t+Δt         swept shape
       ╭─╮                   ╭─╮              ╭───────────────╮
       │ │  ━━━━━━━━━━━━━→   │ │       =      │               │
       ╰─╯                   ╰─╯              ╰───────────────╯
                     ┃wall┃                         ┃wall┃
   the two snapshots miss the wall,       the swept shape overlaps the wall
```

Test the swept shape instead of the snapshot and the wall can no longer be skipped. A sphere swept along a straight line is a capsule, which is one reason capsule tests are so common.

Slide 69: "However, it can still have **false positives**." Picture: a red shape moving up and to the left and a blue shape moving to the right, with grey copies along their paths; the two swept shapes cross, but the objects were at the crossing place at different times and never touched. So a swept overlap means "maybe"; a real engine then works out the time of impact for the pair.

### 9.5 Fixing it in the engine (slide 70, marked "Practical")

"You can fix this relatively easy in Unity/Unreal." The slide shows a video thumbnail ("Passing Through?", one cube "IGNORED", one "COLLIDES") and a link. (Extra, beyond the slides: in Unity the setting is the Rigidbody's **Collision Detection** mode. "Discrete" is the default and can tunnel; "Continuous" and "Continuous Dynamic" use swept tests for fast objects. This is called continuous collision detection, CCD. Another common fix for bullets is a ray cast from the previous position to the new one.)

---

## Part 10 — Voronoi diagrams for fracture (slides 71–84)

> **In plain words.** To break a wall into believable pieces, scatter points in it. Each point owns the area nearest to it, like each shop owning its nearest customers. Each area becomes one piece. The exam asks how to build the pieces and why they suit physics.
>
> **Words in this part.** *fracture* = breaking an object into pieces. *seed* = a point that owns one cell. *Voronoi diagram* = space divided into regions, each nearest to one seed. *cell Vᵢ* = the region owned by seed pᵢ. *perpendicular bisector* = the line halfway between two points, at right angles. *Delaunay triangulation* = triangles over the seeds with no seed inside any triangle's circumcircle. *circumcircle* = the circle through a triangle's three corners. *circumcentre* = the centre of that circle. *super triangle* = a huge starting triangle that holds all seeds. *Bowyer-Watson algorithm* = a method that builds a Delaunay triangulation. *cavity* = the hole left when triangles are deleted. *tetrahedron* = a 3D shape with four triangle faces. *Fortune's algorithm* = a 2D-only method for Voronoi diagrams. *convex* = no dents.

### 10.1 The goal (slides 71, 72)

Section title: "Voronoi Diagrams — For fracture objects". Slide 72 asks "How can we get an effect like the following?" and shows two videos: a wall shattering into chunks when a ball hits it in Unreal, and a destruction demo (NVIDIA Blast, Project Borealis). The problem: cut one solid object into believable pieces automatically.

### 10.2 Voronoi diagram ★ (slide 73)

"The fractured pieces are formed commonly by Voronoi Diagrams." The picture is a square cut into coloured polygons, each with one black dot (its **seed**).

"For every seed pᵢ of a cell Vᵢ, any point in the cell will be closest to it":

```
Vᵢ = { x ∈ ℝ³ : ‖x − pᵢ‖ ≤ ‖x − pⱼ‖  for all j ≠ i }
```

Reading it: the cell Vᵢ is the set of all points x whose distance to seed pᵢ is not larger than the distance to any other seed pⱼ. So space is divided by the rule "which seed is nearest?". The border between two cells lies on the perpendicular bisector of their two seeds.

```
 ┌──────────┬────────────────┐
 │   •      │        •       │      • = seed
 │         ╱ ╲               │      every point of a cell is nearer to
 ├────────╯   ╲──────┬───────┤      its own seed than to any other seed
 │   •        │  •   │   •   │
 └────────────┴──────┴───────┘
```

Worked example: seeds p₁ = (0, 0), p₂ = (4, 0), p₃ = (0, 4). Which cell holds x = (1.5, 1)? Distances: 1.803, 2.693, 3.354. The smallest is to p₁, so x is in V₁.

### 10.3 Fortune's algorithm (slide 74, "For your interest", low priority)

"To get the 2D Voronoi Diagrams from random seeds, we can use Fortune's algorithm. It is efficient, but only works in 2D." The picture shows a vertical sweep line moving across the seeds. Know the name and the 2D limit only.

### 10.4 Bowyer-Watson algorithm ★ (slides 75–81)

> **How to read this.** It builds triangles over the seeds. Step 1: make a super triangle around all seeds. Step 2: add one seed s at a time. Step 3: find every triangle whose circumcircle contains s, and delete them (this leaves a hole). Step 4: join s to every edge of the hole to make new triangles. Step 5: after the last seed, delete every triangle that uses a corner of the super triangle. To test a circle: find the circumcentre and radius, then compare the seed's distance to the centre with the radius.

"To get the 3D Voronoi Diagrams from random seeds, we can use Bowyer-Watson Algorithm. Bowyer-Watson Algorithm does **Delaunay triangulation**. We will learn Bowyer-Watson Algorithm in 2D form for brevity."

A Delaunay triangulation joins the seeds into triangles so that **no seed lies inside the circumcircle of any triangle** (the circumcircle is the circle through a triangle's three corners). The procedure on slide 75:

1. "Create a super triangle that contains all seeds"
2. "Select a random seed s"
3. "Generate (or reuse) circumcircles for all triangles"
4. "If a circumcircle contains s, delete the triangle (carving a cavity) and form new triangles with s"
5. "Repeat step 2 until all seeds are done"

"Note that in 3D, we perform Delaunay tetrahedralization, and the sphere should connect all points of the tetrahedra." (3D uses tetrahedra and circumspheres in place of triangles and circumcircles.)

The picture sequence with three seeds (slides 76–80):

| Slide | What happens |
|---|---|
| 76 | "Generate random seeds" (1, 2, 3). "Generate super triangle": one big triangle around all of them. |
| 77 | "Generate a circumcircle" of the super triangle. "Select seed 1." "Create new triangles because the circumcircle will obviously fail": seed 1 is inside, so the super triangle is deleted and seed 1 is joined to its three corners (3 triangles). |
| 78 | "Based on the new triangle, generate new circumcircles. Select seed 2. Two circumcircles failed" (seed 2 lies inside two of them). |
| 79 | "Again, delete triangles": the two failed triangles are removed, leaving a four-sided hole. "Create new triangles by connecting to seed 2": seed 2 is joined to each edge of the hole. |
| 80 | "Repeat until done" for seed 3. "Delete super triangle at the end": every triangle that uses a corner of the super triangle is removed. One triangle 1-2-3 remains. |
| 81 | "A more complicated example": a few hundred seeds triangulated into a dense white mesh. |

```
 1. super triangle     2. add seed 1         3. add seed 2: two           4. join seed 2 to the
    around all seeds      → 3 triangles         circumcircles contain it,    edges of the hole
                                                delete those triangles
        ╱╲                    ╱│╲                    ╱ ╲                        ╱│╲
       ╱  ╲                  ╱ │ ╲                  ╱   ╲                      ╱ │ ╲
      ╱ •1 ╲                ╱  1  ╲                ╱  1  ╲                    ╱  1──2
     ╱  •2  ╲              ╱ ╱   ╲ ╲              ╱ ╱  •2  ╲                 ╱ ╱    ╲╲
    ╱________╲            ╱╱_______╲╲            ╱╱_________╲               ╱╱______╲╲
```

As pseudo-code:

```
function BowyerWatson(seeds):
    triangles = { superTriangle }                       // contains every seed
    for each seed s:
        bad = triangles whose circumcircle contains s
        hole = edges of bad triangles that belong to only one bad triangle
        remove bad from triangles                       // carve the cavity
        for each edge (a, b) in hole:
            add triangle (a, b, s)                      // re-fill the cavity around s
    remove every triangle that uses a superTriangle corner
    return triangles                                    // the Delaunay triangulation
```

The one calculation inside it is the circumcircle test. Worked example: triangle (0, 0), (4, 0), (0, 4). It is right-angled, so the circumcentre is the midpoint of the longest side: (2, 2), and the radius is the distance to a corner, √8 = 2.828.

```
seed (3, 3): distance to (2, 2) = 1.414 < 2.828  → inside  → this triangle is deleted
seed (5, 5): distance to (2, 2) = 4.243 > 2.828  → outside → this triangle stays
```

### 10.5 From Delaunay triangulation to Voronoi diagram ★ (slide 82)

- "Notice that the seeds are currently on the triangles" (they are the triangle corners, not cell centres).
- "The **circumcenters of Delaunay triangles are the vertices of the Voronoi diagram**."
- "So, we simply connect circumcenters based on Delaunay triangles' neighbors."

Picture: left, the black triangulation with every circumcircle drawn and its centre as a red dot; right, the red dots joined by red lines wherever two triangles share an edge. The red lines are the Voronoi cell borders.

Worked example: triangles T₁ = (0, 0), (4, 0), (0, 4) and T₂ = (4, 0), (0, 4), (5, 5) share the edge (4, 0)–(0, 4). Their circumcentres are (2, 2) and (2.833, 2.833). Joining them gives one Voronoi edge. It lies on the line y = x, which is the perpendicular bisector of the seeds (4, 0) and (0, 4), exactly as the definition requires.

Memory hook for the whole pipeline: **"Seeds → Super triangle → Delaunay → Centres → Cells"**.

### 10.6 Voronoi and physics ★ (slides 83, 84)

Slide 83: "Because a Voronoi cell is **convex**, it is easy to perform physics simulation." This ties back to slide 36: convex pieces can use the cheap convex tests, and each piece becomes its own rigid body when the object breaks. (The slide links a Unity "Fracture Objects" video of a crate exploding.)

Slide 84, "Fracture Realism?": "Now that we have learned Voronoi Diagram, how can we get an effect like this?" The picture is glass hit by a bullet: tiny shards around the hole and long cracks running outward. The slide gives no answer. The expected idea: the pattern is controlled by **where the seeds are placed**. Uniform random seeds give equal-sized chunks. Put many seeds close to the impact point and few far away, and the cells are small at the hit and large further out, which is what real glass does.

---

## Part 11 — Compute shaders for physics (slides 85–88)

> **In plain words.** A GPU can do the same small job for thousands of items at once. Physics on many particles is exactly this kind of job. The exam asks why physics runs in a compute shader and what the shader code does.
>
> **Words in this part.** *shader* = a small program that runs on the GPU. *compute shader* = a GPU program that computes data, not pixels. *GPU* = the graphics chip, good at doing many tasks at once. *parallelism* = many calculations at the same time. *buffer* = a block of memory shared by CPU and GPU. *kernel* = the function that runs once per item. *thread* = one worker on the GPU. *particle* = one small point with position and velocity. *penalty force* = a spring push proportional to the overlap. *dashpot* = a damper that removes energy. *stiffness* = how strongly the spring pushes. *penetration* = how far two things overlap. *relVel* = relative velocity, the speed of A compared with B. *max(0, ...)* = the larger of 0 and the value, so never negative. *bodyIndex* = which rigid body a particle belongs to. *baked physics* = a simulation run once and saved as an animation.

### 11.1 What a compute shader is ★ (slide 86)

- "Shaders are not only for shading, you can also use it to instruct GPU for general task that involves parallelism."
- "Compute shader can use data buffer to communicate between CPU and GPU for processing."

Pictures: the Unity manual page on compute shaders, and a video frame of thousands of coloured balls piled in a box. Physics on many particles is the same small calculation repeated for every particle, which is exactly what a GPU does well. The CPU fills a buffer with particle data, the GPU runs the function (called a **kernel**) once per particle in parallel, and the result comes back in a buffer.

### 11.2 The code ★ (slide 87)

> **How to read this.** The kernel runs once for each particle A. Step 1: loop over every other particle B and find the distance dist. Step 2: if dist is less than twice the radius, they overlap, so penetration = minDistance − dist. Step 3: the spring force is stiffness × penetration, and the damping force uses the speed along the normal. Step 4: forceMagnitude = max(0, spring − damping), so contacts only push. Step 5: add normal × forceMagnitude to the total. Then check the ground plane the same way, with normal (0, 1, 0).

The kernel is titled "Narrow-Phase Collision & Penalty Forces". It reuses three ideas from earlier parts. Shortened, with the logic kept (the lines that only load pA, pB, stateA and stateB from the buffers are left out; the comments in capitals and the ones naming slides are added, the rest are the slide's own):

```
[numthreads(256, 1, 1)]                                // 256 GPU threads per group
void ComputeCollisions (uint3 id : SV_DispatchThreadID) {
  if (id.x >= _ParticleCount) return;                  // id.x = index of "my" particle A
  ...
  float3 totalForce = float3(0,0,0);
  float minDistance = _ParticleRadius * 2.0;           // r_A + r_B for equal spheres

  // NOTE: In production, this O(N^2) loop is replaced by querying a sorted
  // uniform spatial grid (broad-phase hashing) to only check neighboring cells.
  for (uint i = 0; i < _ParticleCount; i++) {
    if (i == id.x) continue;                           // not against myself
    if (pA.bodyIndex == pB.bodyIndex) continue;        // skip self-body collisions
    float3 diff = stateA.worldPosition - stateB.worldPosition;
    float dist = length(diff);
    if (dist < minDistance && dist > 0.0001) {         // SPHERE-SPHERE TEST (slide 42)
      float penetration = minDistance - dist;
      float3 normal = diff / dist;                     // unit vector from B to A
      float3 relVel = stateA.worldVelocity - stateB.worldVelocity;
      // Spring-and-dashpot calculation
      float springForce  = _SpringStiffness * penetration;        // F = k·x  (slide 16)
      float dampingForce = dot(relVel, normal) * _Damping;        // F = c·v  (slide 16)
      float forceMagnitude = max(0.0, springForce - dampingForce); // Push only
      totalForce += normal * forceMagnitude;
    }
  }
  // Ground plane collision constraint (y = 0)         // SPHERE-PLANE TEST (slide 44)
  if (stateA.worldPosition.y < _ParticleRadius) {
    float penetration = _ParticleRadius - stateA.worldPosition.y;
    float springForce = _SpringStiffness * penetration;
    float dampingForce = stateA.worldVelocity.y * _Damping;
    float forceMagnitude = max(0.0, springForce - dampingForce);
    totalForce += float3(0, 1, 0) * forceMagnitude;    // ground normal is (0, 1, 0)
  }
  _ParticleStates[id.x].accumulatedForce = totalForce; // integrated in another kernel
}
```

What to be able to say about it:

- **Sphere-sphere test:** `dist < minDistance` is d < r_A + r_B with both radii equal. `dist > 0.0001` avoids dividing by zero when computing the normal.
- **Penalty force (spring-and-dashpot):** the collision response is not an impulse. The deeper two spheres overlap, the harder a spring pushes them apart (F = k × penetration). A dashpot is a damper: it removes energy using the speed along the normal, so the pile settles and does not bounce forever.
- **`max(0.0, …)`, "Push only":** a contact may push objects apart but must never pull them together. Without it, two particles that are separating fast would get a negative (sticky) force.
- **Ground:** the plane y = 0 has normal (0, 1, 0), the centre's height is k = y, and the particle touches when y < radius. The same normal reappears in the past-paper question on (0, 1, 0).
- **`bodyIndex`:** each rigid body is built from several particles; particles of the same body do not collide with each other.
- **Broad phase:** the loop over all particles is O(N²). The comment says a real version uses a sorted uniform spatial grid so each particle only checks neighbouring cells.

**Worked example.** Radius 0.5, so minDistance = 1.0. Stiffness 100, damping 5. A at (0, 0, 0) moving (2, 0, 0); B at (0.8, 0, 0) at rest.

```
diff = A − B = (−0.8, 0, 0)       dist = 0.8 < 1.0  → overlapping
penetration = 1.0 − 0.8 = 0.2     normal = (−1, 0, 0)
relVel = (2, 0, 0)                dot(relVel, normal) = −2      (negative = approaching)
springForce  = 100 × 0.2 = 20
dampingForce = −2 × 5 = −10
forceMagnitude = max(0, 20 − (−10)) = 30
force on A = (−1, 0, 0) × 30 = (−30, 0, 0)      A is pushed back, away from B
```

If A were instead moving away at (−6, 0, 0): dot = +6, dampingForce = 30, forceMagnitude = max(0, 20 − 30) = 0. No pull.

### 11.3 Other topics (slide 88)

"The following are some topics you can further investigate: Water simulation, Baked physics." Not taught. (Extra: baked physics means running the simulation once in the editor and saving the result as an animation that is simply played back in the game, for example a tower collapse in a cutscene. It costs almost nothing at run time but cannot react to the player.)

---

## Part 12 — Colliders, normals, ray casts and collision response in a game engine (extra, beyond the slides)

> **In plain words.** This part is not on the slides but the real past paper asked about it. It covers which collider to use, what a surface normal is, how a ray cast works and how two balls bounce. The exam asks it as a design question and as a calculation.
>
> **Words in this part.** *collider* = the collision shape attached to a game object. *capsule collider* = a cylinder with round ends, used for characters. *mesh collider* = a collider that follows every triangle. *trigger* = a collider that reports contact but does not block. *hit box* = a collider that detects attacks. *static* = never moves. *kinematic* = moved by script, pushes others. *dynamic* = moved by forces. *normal* = a length-1 direction at right angles to a surface. *up* = the world up direction (0, 1, 0). *ray cast* = a line shot into the world that returns the first hit. *hit normal* = the surface direction at the hit point. *impulse j* = the instant push in a collision. *coefficient of restitution e* = bounciness, 0 for no bounce and 1 for perfect bounce. *closing speed v_n* = how fast two objects approach along the normal. *μ (say 'mu')* = the friction coefficient. *joint* = a rule that limits how two bodies move together. *ragdoll* = a body of rigid parts joined by joints. *soft body* = a squashable body of masses and springs.

Nothing in this Part is printed on the slides. It is here because the 2023-24 paper asked about colliders, normal vectors and ray casts in an action RPG, and because "Collision Response" is the last box of the slide-49 pipeline with no slide of its own.

### 12.1 Collider types and what to use them for ★

A **collider** is the collision shape attached to a game object. Unity's main ones:

| Collider | Shape | Cost | Best for | Weak point |
|---|---|---|---|---|
| Sphere | centre + radius | Cheapest | Balls, projectiles, rough range checks | Bad fit for tall or long things |
| Capsule | a line segment + radius (cylinder with round ends) | Cheap (distance to a segment) | **Characters**, limbs, swept spheres | Bad fit for boxy things |
| Box | an OBB | Cheap | Crates, walls, doors, platforms, hit boxes | Corners catch on edges |
| Convex mesh | convex hull of the model | Medium | Rocks, props, vehicles that must move | Dents are filled in |
| Mesh (non-convex) | the real triangles | Expensive | **Static** level geometry, terrain, buildings | Too slow, and not allowed, on moving physics bodies |

```
   sphere        capsule          box            mesh collider
     ╭─╮          ╭─╮          ┌──────┐          ╱╲___╱‾╲
    │   │         │ │          │      │         ╱        ╲__
     ╰─╯          │ │          └──────┘        ╱____________╲
                  ╰─╯                          follows every triangle
```

For an action RPG:
- **Player and enemies (movement):** one upright capsule. It matches a standing human, its round bottom slides over small steps and up slopes, its round side slides along walls without catching on corners, it looks the same from every horizontal direction so turning never pushes the character into a wall, and it is almost as cheap as a sphere.
- **Weapons and attacks (hit boxes):** small box or capsule **triggers** fixed to the weapon or the hand bone, switched on only during the attack frames. Enemies carry hurt boxes (capsules per limb, a sphere for the head) organised as a small hierarchy (slides 60–63). Fast swings need swept tests or ray casts between frames, or they tunnel (Part 9).
- **Environment:** static mesh colliders or a terrain collider for the ground and buildings (they never move, so the cost is acceptable), simple boxes or convex hulls for props, and invisible box walls at the edge of the map.

### 12.2 Colliders, triggers and body types

| | Collider | Trigger |
|---|---|---|
| Blocks movement | Yes | No, things pass through |
| Physics response | Yes | None |
| Unity callback | OnCollisionEnter | OnTriggerEnter |
| Used for | Floors, walls, crates | Pick-ups, door sensors, damage zones, hit boxes, checkpoints |

Body types: **static** (a collider with no Rigidbody; never moves), **kinematic** (moved by script or animation; pushes others but is not pushed; this is slide 31's "kinematics"), **dynamic** (moved by forces and collisions; slide 31's "dynamics").

### 12.3 The contact normal ★

The **normal** of a surface is the unit vector perpendicular to it, pointing out of it. With y up:

```
        (0, 1, 0)                 (0.5, 0.866, 0)
            ↑                          ↗                    wall: (−1, 0, 0) ←┃
   ━━━━━━━━━┷━━━━━━━━━          ━━━━━━╱ 30° slope                             ┃
      flat ground                                      ceiling underside:
                                                       ━━━━━┯━━━━━
                                                            ↓ (0, −1, 0)
```

The dot product with up = (0, 1, 0) classifies a surface with one multiplication, because n · up = cos(angle between the surface and flat ground):

| n · up | Surface |
|---|---|
| 1 | Flat floor |
| between cos(slope limit) and 1, e.g. ≥ 0.707 for 45° | Walkable slope |
| about 0 | Wall |
| −1 | Flat ceiling seen from below |

### 12.4 Ray casts and shape queries

A **ray cast** shoots a ray p(t) = origin + t·direction into the collision world and returns the first hit: the hit point, the **hit normal**, the distance and the collider. In Unity: `Physics.Raycast(origin, direction, out hit, maxDistance)`, then `hit.point`, `hit.normal`, `hit.distance`. Uses: bullets that hit instantly, ground checks under the feet, line of sight for AI, clicking on objects, and stopping fast objects from tunnelling.

Related queries: **SphereCast / CapsuleCast** sweep a whole shape along the ray (a swept shape, slide 68); **CheckCapsule / OverlapSphere** ask "is this space empty?".

### 12.5 Collision response between two spheres ★

> **How to read this.** Symbols: m is mass, v velocity, n the unit normal from A to B, e the bounciness, j the impulse. Step 1: detect with d < r_A + r_B and find n and the depth. Step 2: move the spheres apart along n, the lighter one more. Step 3: closing speed v_n = (v_B − v_A)·n. If it is positive, stop: they already separate. Step 4: j = −(1 + e)·v_n / (1/m_A + 1/m_B). Step 5: v_A' = v_A − (j/m_A)·n and v_B' = v_B + (j/m_B)·n. The mark ' (prime) means "after".

Detection says that two objects overlap. Response decides what happens next: stop the overlap and change the velocities.

```
  before                         at contact                      after
   vA →        ← vB               ╭───╮╭───╮                 ← vA'      vB' →
  ╭───╮        ╭───╮              │ A ●┿● B │      n         ╭───╮      ╭───╮
  │ A │        │ B │              ╰───╯╰───╯   ━━━→          │ A │      │ B │
  ╰───╯        ╰───╯             overlap depth              ╰───╯      ╰───╯
                              impulse −j·n on A, +j·n on B
```

1. **Detect** (slide 42): d = |c_B − c_A| < r_A + r_B. Normal n = (c_B − c_A)/d. Depth = r_A + r_B − d.
2. **Remove the penetration:** move the spheres apart along n by the depth, the lighter one more: A moves −n·depth·(1/m_A)/(1/m_A + 1/m_B), B moves +n·depth·(1/m_B)/(1/m_A + 1/m_B).
3. **Closing speed:** v_n = (v_B − v_A) · n. If v_n > 0 they are already moving apart: do nothing more.
4. **Impulse size:**

```
j = −(1 + e) · v_n / (1/m_A + 1/m_B)
```

   e is the **coefficient of restitution** (bounciness): e = 0 means no bounce (they move on together along n), e = 1 means a perfect bounce with no energy lost.
5. **Apply it** (equal and opposite, Newton's third law; an impulse changes velocity by j/m, slide 28):

```
v_A' = v_A − (j / m_A) · n          v_B' = v_B + (j / m_B) · n
```

6. **Friction** (optional): a second, smaller impulse along the surface, against the sliding direction, at most μ·j (μ = friction coefficient).

**Worked example.** A: m = 2 kg, centre (0, 0, 0), r = 1, v = (3, 0, 0). B: m = 1 kg, centre (1.8, 0, 0), r = 1, v = (−1, 0, 0). e = 0.5.

```
d = 1.8 < 2  → collision          n = (1, 0, 0)          depth = 0.2
push apart: A by 0.2 × 0.5/1.5 = 0.067 (to −x),  B by 0.2 × 1/1.5 = 0.133 (to +x)
v_n = ((−1) − 3) × 1 = −4          (negative: approaching)
j = −(1 + 0.5) × (−4) / (1/2 + 1/1) = 6 / 1.5 = 4
v_A' = 3 − 4/2 = 1  → (1, 0, 0)        v_B' = −1 + 4/1 = 3  → (3, 0, 0)

checks: momentum before 2×3 + 1×(−1) = 5, after 2×1 + 1×3 = 5  ✓
        separating speed 3 − 1 = 2 = e × closing speed 4       ✓
```

A sphere hitting a fixed floor is the same formula with an infinitely heavy B (1/m_B = 0): v' = v − (1 + e)(v · n)n. Example: v = (3, −5, 0), n = (0, 1, 0), e = 0.8 gives v' = (3, 4, 0).

The two styles of response: **impulse-based** (above; instant velocity change; used by rigid-body engines) and **penalty-based** (slide 87; a spring force proportional to the overlap; simple and parallel, but needs small time steps).

### 12.6 Joints, ragdolls, soft bodies, particles (brief)

- **Joint / constraint:** a rule that limits how two rigid bodies move relative to each other (slide 14 lists "Spring, joints, connections" as things forces can simulate). Hinge = door or elbow, ball-and-socket = shoulder, fixed = glued, spring = suspension.
- **Ragdoll:** a character's bones turned into rigid bodies (capsules and boxes) linked by joints with angle limits. Switched on when the character dies, so the body falls by physics.
- **Soft body:** a volume of masses and springs (or PBD constraints) that can squash, as cloth is a sheet of them.
- **Particle system:** very many tiny points with simple forces (gravity, wind) and usually no collisions between them; used for sparks, smoke and rain.

---

## How this gets examined

Q1 to Q3 are the real questions from the 2023-24 co-taught paper (one 20-mark question in three parts). Q4 to Q10 are new questions in the style of Dr Sin's papers: calculate with steps, explain and illustrate, write pseudo-code.

### Q1 (2023-24, 5 marks). In an action RPG, what type of collider should be used for effective and realistic interaction with the environment? Justify.

**Model answer.**

Use a **capsule collider** for the player character and the enemies, with simpler extra colliders for weapons and the level.

```
      ╭───╮  ← round top
      │   │
      │ ☺ │     upright capsule = a vertical line segment + a radius
      │   │
      ╰───╯  ← round bottom slides over steps and slopes
  ━━━━━━━━━━━━━━━━ ground
```

Why a capsule for the character:
1. **Fit.** A standing humanoid is tall and narrow. A capsule (a cylinder with round ends) wraps it closely. A sphere wide enough to cover the head would be far too fat.
2. **Smooth movement.** The round bottom glides over small bumps, stair edges and slopes, and the round side slides along walls and around corners. A box would catch its corners and edges and the character would get stuck.
3. **Rotation does not matter.** Seen from above a capsule is a circle, so turning the character never changes the collision shape and never pushes it into a wall.
4. **Cheap.** The test is "distance to a line segment ≤ radius", nearly as cheap as a sphere. A mesh collider that follows the character model would be far more expensive, would change with every animation frame, and a non-convex mesh cannot be used on a moving physics body.

For realistic interaction, the rest of the game uses:
- **Weapons / attacks:** small box or capsule colliders set as triggers on the weapon (hit boxes), active only during the attack animation; per-limb capsules on enemies (hurt boxes) so a head hit differs from a leg hit.
- **Environment:** static mesh colliders or a terrain collider for the ground and buildings (static, so the cost is fine); boxes and convex hulls for crates and props.

Final line: capsule for characters because it is the best balance of fit, smooth sliding and speed; primitives for weapons; mesh colliders only for static scenery.

### Q2 (2023-24, 5 marks). Why is the normal vector of such colliders typically (0, 1, 0) in a 3D ARPG environment?

**Model answer.**

A normal is a unit vector perpendicular to a surface. In a Unity-style world y is up, so (0, 1, 0) is the **world up direction**.

```
          ↑ n = (0, 1, 0)          y
        ╭─┴─╮                      │
        │   │  capsule axis        └── x
        ╰─┬─╯  also (0, 1, 0)     ╱
  ━━━━━━━━┷━━━━━━━━  flat ground  z
          ↓ gravity (0, −9.8, 0)
```

1. **The ground is mostly horizontal.** An ARPG character spends almost all its time standing or running on floors and terrain. The contact normal between the capsule's bottom and flat ground is perpendicular to the ground, which is straight up: (0, 1, 0).
2. **The capsule is kept upright.** Its long axis is the y axis (its rotation about x and z is frozen so the character cannot tip over), so the collider's own "up" is also (0, 1, 0).
3. **It opposes gravity.** Gravity pulls along (0, −1, 0). The collision response pushes the character out of the ground along the contact normal (0, 1, 0), which exactly cancels gravity, so the character rests on the ground without sliding.
4. **It is what game code checks.** "Is the character grounded?" is the test n · (0, 1, 0) ≥ cos(slope limit). On flat ground the dot product is 1.

It is "typically" and not "always": on a 30° slope the normal tilts to (0.5, 0.866, 0), and a wall gives a horizontal normal such as (1, 0, 0). The dot product with (0, 1, 0) tells these cases apart.

Final line: flat ground + upright capsule + y-up world means the contact normal is the up vector (0, 1, 0).

### Q3 (2023-24, 10 marks). How can an "ascend" feature (the character rises through the ceiling above and climbs out on top) be implemented, focusing on using normal vectors to decide feasibility and direction?

**Model answer.**

Idea: use ray casts to find the ceiling above and the surface on top of it, use the **hit normals with a dot product** to decide whether the move is allowed, and move the character along the up direction.

```
                 free space? (capsule check)
                    ╭───╮
                    │   │ ← exit position
   n2 = (0,1,0) ↑   ╰───╯
  ━━━━━━━━━━━━━━┷━━━━━━━━━━━━━━━━  top surface      ↑
  ░░░░░░░░░░░ ceiling / rock ░░░░░░                 │ thickness
  ━━━━━━━━━━━━━━┯━━━━━━━━━━━━━━━━  underside        ↓
   n1 = (0,−1,0) ↓      ↑
                        ┆  ray 1: straight up, direction (0, 1, 0)
                      ╭───╮
                      │ ☺ │ character
                      ╰───╯
  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━  floor
```

Steps:
1. **Find the ceiling.** Cast a ray from the top of the character's capsule in the direction up = (0, 1, 0), with a maximum range (say 10 m). No hit: there is nothing to ascend through, not feasible.
2. **Check the ceiling normal.** The ray returns the hit normal n₁. The underside of a real ceiling faces down, so n₁ ≈ (0, −1, 0) and n₁ · up ≈ −1. Accept only if n₁ · up ≤ −cos(θ_max), for example ≤ −0.7. If the dot product is near 0 the ray hit a wall-like or steeply slanted surface: not feasible.
3. **Find the exit surface.** From a point above the hit (hit point + up × maximum thickness), cast a second ray straight **down**. Its first hit is the top surface above the ceiling. Thickness = exit height − ceiling height; if nothing is found or the rock is too thick, not feasible.
4. **Check the exit normal.** The top surface must be ground the character can stand on: n₂ · up ≥ cos(slope limit), for example ≥ 0.7 (45°). Flat ground gives n₂ = (0, 1, 0) and a dot product of 1.
5. **Check free space.** Place the character's capsule just above the exit point and run an overlap test (CheckCapsule). If something is there (another ceiling too close), not feasible.
6. **Direction and movement.** The travel direction is up, which is −n₁ (into the ceiling, against its normal) and +n₂ (out of the top surface). Turn off the character's collision with the level and gravity, move the position from start to exit point at constant speed (Δp = v·Δt each frame), then turn collision and gravity back on.

```
function TryAscend(character):
    up = (0, 1, 0)
    head = character.position + up * character.height
    if not Raycast(head, up, out hit1, MAX_RANGE):        return false      // no ceiling
    if dot(hit1.normal, up) > -0.7:                        return false      // not a downward-facing ceiling
    top = hit1.point + up * MAX_THICKNESS
    if not Raycast(top, -up, out hit2, MAX_THICKNESS):     return false      // no top surface
    if dot(hit2.normal, up) < 0.7:                         return false      // top too steep to stand on
    exit = hit2.point + up * 0.05
    if CheckCapsule(exit, exit + up * character.height, character.radius):
                                                           return false      // no room on top
    character.collisionEnabled = false; character.useGravity = false
    move character from character.position to exit along up, speed v
    character.collisionEnabled = true;  character.useGravity = true
    return true
```

Worked check of the normal test: a ceiling tilted a little has n₁ = (0.3, −0.954, 0); n₁ · up = −0.954 ≤ −0.7, so it is accepted. A wall has n = (1, 0, 0); n · up = 0, rejected.

Final line: two ray casts give two normals; dot products with (0, 1, 0) decide feasibility (ceiling faces down, top faces up, space is free); the character then moves along up, opposite to the ceiling normal.

### Q4 (new, about 8 marks). Integration by hand.

*A 2 kg crate is at position (0, 5, 0) with velocity (3, 0, 0) m/s. Two forces act on it: gravity (0, −19.6, 0) N and a constant wind (4, 0, 0) N. Using Euler's method with Unity's default fixed time step, compute the position and velocity after two physics steps. Compare with the exact answer, name the effect, and give two ways to reduce it.*

**Model answer.**

```
h = 0.02 s (Unity default fixed time step, 50 steps per second)
F = (0, −19.6, 0) + (4, 0, 0) = (4, −19.6, 0) N
a = F/m = (4, −19.6, 0)/2 = (2, −9.8, 0) m/s²

Euler: p(i+1) = p(i) + h·v(i)       v(i+1) = v(i) + h·a

Step 1:  p1 = (0, 5, 0) + 0.02·(3, 0, 0)          = (0.06, 5, 0)
         v1 = (3, 0, 0) + 0.02·(2, −9.8, 0)       = (3.04, −0.196, 0)

Step 2:  p2 = (0.06, 5, 0) + 0.02·(3.04, −0.196, 0) = (0.1208, 4.99608, 0)
         v2 = (3.04, −0.196, 0) + 0.02·(2, −9.8, 0) = (3.08, −0.392, 0)

Exact (t = 0.04 s):  p = p0 + v0·t + ½·a·t²
                       = (0, 5, 0) + (0.12, 0, 0) + ½·(2, −9.8, 0)·0.0016
                       = (0.1216, 4.99216, 0)
                     v = v0 + a·t = (3.08, −0.392, 0)

Error in position = (0.1208 − 0.1216, 4.99608 − 4.99216, 0) = (−0.0008, 0.00392, 0)
```

The velocity is exact because the acceleration is constant. The position is slightly behind because each step uses the velocity from the start of the step. The error grows with every step: this is **error creep**. To reduce it: (1) use a smaller time step, by splitting each frame h into n sub-steps, Δt = h/n; (2) keep physics in FixedUpdate so the step is fixed and never becomes large on a slow frame. (A better integrator, such as semi-implicit Euler, also helps.)

### Q5 (new, about 8 marks). Collision detection by hand.

*(a) AABB P has centre (0, 1, 0) and size (2, 2, 2). AABB Q has min (0.5, 1.5, 1.2) and max (2.5, 3, 3). Do they collide? (b) Sphere S₁ has centre (2, 1, 2) and radius 1.5; sphere S₂ has centre (4, 3, 1) and radius 1.7. Do they collide? If so give the contact normal, penetration depth and a contact point. (c) Does S₁ touch the ground plane y = 0?*

**Model answer.**

```
(a) P: min = centre − size/2 = (−1, 0, −1),  max = centre + size/2 = (1, 2, 1)
    x:  P [−1, 1]   Q [0.5, 2.5]    −1 ≤ 2.5 and 0.5 ≤ 1    → overlap
    y:  P [0, 2]    Q [1.5, 3]       0 ≤ 3  and 1.5 ≤ 2     → overlap
    z:  P [−1, 1]   Q [1.2, 3]       e_P = 1 < b_Q = 1.2    → separated
    One axis is separated, so P and Q do NOT collide.

(b) c2 − c1 = (2, 2, −1)        d² = 4 + 4 + 1 = 9        (r1 + r2)² = 3.2² = 10.24
    9 ≤ 10.24  → the spheres collide
    d = 3      penetration depth = 3.2 − 3 = 0.2
    normal n = (2, 2, −1)/3 = (0.667, 0.667, −0.333)      (from S1 to S2)
    contact point p = c1 + (r1/(r1 + r2))·(c2 − c1)
                    = (2, 1, 2) + (1.5/3.2)·(2, 2, −1) = (2.938, 1.938, 1.531)

(c) plane y = 0: n = (0, 1, 0), r0 = (0, 0, 0)
    k = n · (c1 − r0) = 1          r1 = 1.5          k < r → collision
    penetration depth = 1.5 − 1 = 0.5,  contact point = c1 − k·n = (2, 0, 2),  normal (0, 1, 0)
```

```
  (a) on the z axis:      P ├───────┤        Q ├─────────┤
                    ──────┼───────┼──┼─────────┼──────→ z
                         −1       1  1.2       3
                                   gap → no collision
```

### Q6 (new, about 6 marks). Explain and illustrate tunnelling and how to prevent it.

**Model answer.**

A game simulates physics in discrete time steps, and collision is only tested at those moments: "if a collision does not occur at the specific time step, it did not happen at all". **Tunnelling** is when an object is in front of an obstacle at one step and already behind it at the next, so no test ever sees an overlap and the object passes through.

```
  step n            step n+1
     ○   ━━━━━━━━━━━━━→  ○            the bullet moves v·Δt per step;
              ┃wall┃                   the wall is thinner than that jump
```

It is more likely when the object is **small**, when it is **fast** relative to the time step, and when the obstacle is thin. A ball of radius r is safe against a wall of thickness w only if v·Δt ≤ w + 2r. Example: r = 0.1 m, w = 0.2 m, Δt = 0.02 s gives a safe speed of 0.4/0.02 = 20 m/s; a 50 m/s ball moves 1 m per step and can skip the wall.

Prevention:
1. Naive: make the object larger, make it slower, or shorten the time step. These change the game or cost CPU and give no guarantee.
2. **Swept shapes** (continuous collision detection): test the union of the shape at the start and the end of the step, so the whole path is covered. A swept convex shape stays convex; a swept sphere is a capsule. It can give false positives when two moving objects cross the same place at different times, so a hit is then confirmed by a finer test.

```
     ╭────────────────────╮
     │○      swept       ○│     the swept shape overlaps the wall
     ╰────────────────────╯
              ┃wall┃
```

3. In practice: set the Rigidbody to continuous collision detection in Unity, or cast a ray from the previous position to the new position for bullets.

### Q7 (new, about 6 marks). Explain broad phase and narrow phase collision detection. Why are both needed?

**Model answer.**

Testing every object against every other needs n(n − 1)/2 pair tests (20 objects = 190 pairs, 1000 objects = 499 500 pairs), and an exact test between two detailed shapes is expensive. Most pairs are far apart, so the work is split in two.

```
 Geometry → [ Broad phase → Narrow phase ] → Collision response
              all objects     few pairs       contact data
```

| | Broad phase | Narrow phase |
|---|---|---|
| Question | Is there any possibility of collision? | Do they really collide, and where? |
| Uses | Bounding volumes (sphere, AABB) and spatial data structures (BVH, grid, quadtree, KD-tree) | The real collision shapes: sphere-sphere, SAT on OBBs and convex hulls, mesh tests |
| Result | A short list of candidate pairs | Definitive answer + contact point, normal, penetration depth |
| Cost per test | Very low | High |

Example: with the BVH, a query starts at the root box; if the query does not overlap a node's box the whole subtree is skipped. Only objects in overlapping leaves reach the narrow phase.

The broad phase does not change the worst-case complexity (if everything touches everything it is still O(n²)), but in a normal scene it removes almost all pairs, which is what makes real-time physics possible. It may give false positives (boxes overlap but shapes do not) and never false negatives; the narrow phase removes the false positives.

### Q8 (new, about 8 marks). Explain and illustrate collision response between two spheres. Ball A (2 kg) moves at (3, 0, 0) and ball B (1 kg) at (−1, 0, 0); both have radius 1, with centres at (0, 0, 0) and (1.8, 0, 0). The coefficient of restitution is 0.5. Find the velocities after the collision.

**Model answer.**

Collision response makes two overlapping objects separate and changes their velocities so they bounce.

```
        vA = (3,0,0) →      ← vB = (−1,0,0)
           ╭─────╮╭─────╮
           │  A  ●┿●  B  │        n = (cB − cA)/d = (1, 0, 0)
           ╰─────╯╰─────╯        overlap depth = rA + rB − d
        ←━ −j·n      +j·n ━→     equal and opposite impulses
```

```
1. Detect:      d = 1.8 < rA + rB = 2  → colliding.   n = (1, 0, 0).   depth = 0.2
2. Separate:    move along n in proportion to 1/m:
                A: 0.2 × (1/2)/(1/2 + 1) = 0.067 toward −x      B: 0.2 × 1/(1.5) = 0.133 toward +x
3. Closing speed along the normal:
                v_n = (vB − vA) · n = (−4, 0, 0) · (1, 0, 0) = −4      (negative → approaching)
4. Impulse:     j = −(1 + e)·v_n / (1/mA + 1/mB) = −(1.5)(−4) / (0.5 + 1) = 4 N·s
5. New velocities:
                vA' = vA − (j/mA)·n = (3, 0, 0) − 2·(1, 0, 0)  = (1, 0, 0)
                vB' = vB + (j/mB)·n = (−1, 0, 0) + 4·(1, 0, 0) = (3, 0, 0)
Check:          momentum 2×3 + 1×(−1) = 5 before, 2×1 + 1×3 = 5 after.
                separating speed 2 = 0.5 × closing speed 4.
```

The lighter ball B changes velocity more (Δv = j/m). With e = 1 the bounce would keep all the energy; with e = 0 both would leave at the same speed (1.667 m/s) and not bounce apart. An impulse is used, not a force, because the contact is treated as instantaneous (one frame); in Unity this is ForceMode.Impulse.

### Q9 (new, about 4 marks). Force or impulse?

*For each, say which Unity ForceMode fits and why: (i) a jetpack; (ii) a cannon firing shells of different mass; (iii) a planet's gravity that pulls every object equally; (iv) a jump that must reach the same height for every character.*

**Model answer.** (i) **Force**: a continuous push applied every FixedUpdate, heavier characters accelerate less (v += f·dt/m). (ii) **Impulse**: an instant push in one frame that depends on mass, so a heavy shell leaves slower (v += f/m). (iii) **Acceleration**: continuous but mass-independent, as gravity accelerates all objects equally (v += f·dt). (iv) **VelocityChange**: an instant change of velocity that ignores mass (v += f). All of these calls belong in FixedUpdate().

### Q10 (new, about 6 marks). Describe how to break a wall into pieces when it is hit, and why the method suits physics.

**Model answer.** Scatter seed points inside the wall (more of them near the impact point for small shards there). Build the **Voronoi diagram** of the seeds: cell Vᵢ holds every point that is nearer to seed pᵢ than to any other seed. To compute it, run the **Bowyer-Watson algorithm** to get the Delaunay triangulation (super triangle; for each seed delete the triangles whose circumcircle contains it and join the seed to the edges of the hole; remove the super triangle at the end), then take the **circumcentres** of the triangles as Voronoi vertices and connect the circumcentres of neighbouring triangles. In 3D use tetrahedra and circumspheres. Cut the wall mesh by the cells; when the wall is hit, replace it with the pieces, each as its own rigid body, and apply an impulse away from the hit point. It suits physics because every Voronoi cell is **convex**, so the pieces can use cheap convex collision tests.

```
   seeds            Delaunay triangles        Voronoi cells = pieces
   •    •              •────•                  ┌────┬─────┐
     •        →        │╲  ╱│         →        │    ╱╲    │
   •    •              •─•──•                  ├───╱  ╲───┤
                                               └──┴────┴──┘
```

Also possible from this lecture: in a "name four techniques in this screenshot" question, physics gives specific answers such as cloth simulation with a spring-mass system on a cape, ragdoll rigid bodies on defeated enemies, Voronoi fracture on a breaking wall, capsule colliders on characters, and continuous collision detection on projectiles.

---

## Common mistakes

1. **Dropping the Δt** in Δp = v·Δt + ½·a·(Δt)². Slide 4 prints it without the Δt; the correct form has it.
2. **Mixing units.** In the car example the 5 s must become hours before dividing (answer in mi/hr²).
3. **Wrong sign for gravity or Δy.** Up is positive: a_y = −9.8 and falling 8 m is Δy = −8. At landing, take the negative root for v_fy.
4. **Using the horizontal speed in the vertical equation.** Split the launch velocity into v·cos θ (horizontal) and v·sin θ (vertical) first.
5. **Treating the Bezier parameter as distance.** At constant speed, compute s = v·t and look the parameter up by arc length.
6. **Euler order.** In explicit Euler the position uses the old velocity. Updating velocity first is semi-implicit Euler and gives different numbers. State which one you use.
7. **Putting physics calls in Update().** Slide 26: physics API calls go in FixedUpdate().
8. **Force vs Impulse.** Force is multiplied by dt (continuous); Impulse is not (instant). Both divide by mass; Acceleration and VelocityChange do not.
9. **"AABBs collide if they overlap on one axis."** They must overlap on all three. One separated axis means no collision.
10. **Comparing d² with r_A + r_B.** Compare like with like: d ≤ r_A + r_B, or d² ≤ (r_A + r_B)².
11. **Forgetting to normalise the plane normal** before computing k = n · (c − r₀). With a non-unit n, k is not a distance.
12. **Using SAT on concave shapes**, or stopping after finding one overlapping axis. One gap proves separation; overlap must hold on every axis to prove a collision.
13. **Saying the broad phase lowers the complexity.** The slide says it "does not change the time complexity, but it does ease the work-load".
14. **Saying the broad phase gives the final answer.** It only gives candidates; the narrow phase "provide[s] definitive answer".
15. **Reading slide 54 literally.** You skip a subtree when there is no overlap with its bounding volume.
16. **Thinking swept shapes are exact.** They "can still have false positives".
17. **Confusing Delaunay and Voronoi.** Seeds are the corners of Delaunay triangles; the circumcentres of those triangles are the corners of Voronoi cells.
18. **Forgetting to delete the super triangle** at the end of Bowyer-Watson.
19. **Dropping max(0, …) in the penalty force.** Contacts push only.
20. **Choosing a mesh collider for a character.** Capsule for characters; mesh colliders for static scenery.

---

## Check yourself

1. (MCQ) The kinematic equations on slide 4 assume that: (a) mass is constant (b) velocity or acceleration is constant (c) the frame rate is constant (d) the object is convex.
2. An object moves at 12 m/s. Two frames take 0.016 s and 0.020 s. How far does it move in each, and in total?
3. A player runs off a 5 m high ledge at 6 m/s without jumping. How far from the edge does he land?
4. A spring with k = 80 N/m is compressed so that x = −0.05 m. What is the spring force?
5. p = 1, v = 2, constant a = −3, h = 0.5. Do two explicit Euler steps.
6. (MCQ) In Unity, a call to AddForce should be placed in: (a) Start() (b) Update() (c) FixedUpdate() (d) OnGUI().
7. (MCQ) Which ForceMode gives an instant change that ignores mass? (a) Force (b) Impulse (c) Acceleration (d) VelocityChange.
8. With f = 20, m = 4 kg and dt = 0.02 s, give Δv for ForceMode.Force and ForceMode.Impulse.
9. How many pairs must be tested among 50 objects with no broad phase?
10. AABB A: min (0, 0, 0), max (2, 2, 2). AABB B: min (1, 1, 2.5), max (3, 3, 4). Do they collide?
11. Sphere 1: centre (0, 0, 0), r = 1. Sphere 2: centre (1, 1, 1), r = 0.8. Do they collide? Penetration depth?
12. A plane passes through (0, 2, 0) with normal (0, 1, 0). A sphere has centre (5, 2.4, 1) and r = 0.5. Collision? Depth and contact point?
13. (True/False) The broad phase reduces the worst-case time complexity of collision detection.
14. (MCQ) Going from sphere → AABB → OBB → convex hull, the bounding volume: (a) fits worse and tests faster (b) fits better and tests slower (c) fits better and tests faster (d) uses less memory.
15. A bullet of radius 0.05 m, a wall 0.3 m thick, Δt = 0.02 s. What is the largest speed that cannot tunnel? Does a 100 m/s bullet risk tunnelling?
16. Triangle (0, 0), (6, 0), (0, 8). Bowyer-Watson inserts seed (5, 7). Is the triangle deleted?
17. Why are Voronoi cells convenient for physics simulation?
18. In the compute shader, what is `max(0.0, springForce - dampingForce)` for?
19. Ball A (1 kg) at (4, 0, 0) m/s hits ball B (3 kg) at rest, head-on along n = (1, 0, 0), with e = 1. Find both velocities afterwards.
20. Name the three kinds of springs in a cloth mesh and what each resists.

### Answers

1. **(b)**. Slide 4: "Assumption: the velocity v or acceleration a is constant."
2. 12 × 0.016 = 0.192 m and 12 × 0.020 = 0.240 m; total 0.432 m.
3. Vertical: −5 = ½(−9.8)t², t² = 1.0204, t = 1.010 s. Horizontal: Δx = 6 × 1.010 = 6.06 m.
4. F_s = −k·x = −80 × (−0.05) = +4 N (it pushes back toward the rest position).
5. Step 1: p = 1 + 0.5×2 = 2, v = 2 + 0.5×(−3) = 0.5. Step 2: p = 2 + 0.5×0.5 = 2.25, v = 0.5 − 1.5 = −1.
6. **(c)**. "all physics related API call should be placed under FixedUpdate()".
7. **(d)** VelocityChange (v += f).
8. Force: 20 × 0.02 / 4 = 0.1 m/s. Impulse: 20 / 4 = 5 m/s.
9. 50 × 49 / 2 = 1225.
10. x: [0, 2] and [1, 3] overlap; y the same; z: [0, 2] and [2.5, 4]: 2 < 2.5, separated. No collision.
11. d² = 3, (1.8)² = 3.24, 3 ≤ 3.24 so yes. d = 1.732, depth = 1.8 − 1.732 = 0.068.
12. k = (0, 1, 0) · (5, 0.4, 1) = 0.4 < 0.5, collision. Depth 0.1. Contact point (5, 2, 1). Normal (0, 1, 0).
13. **False**. It "does not change the time complexity, but it does ease the work-load".
14. **(b)**. "Better bound, better culling" to the right; "faster test, less memory" to the left.
15. v·Δt ≤ w + 2r → v ≤ (0.3 + 0.1)/0.02 = 20 m/s. At 100 m/s it moves 2 m per step, far more than 0.4 m, so it can tunnel.
16. Right-angled triangle: circumcentre = midpoint of the hypotenuse = (3, 4), radius 5. Distance from (3, 4) to (5, 7) = √13 = 3.606 < 5, so the seed is inside the circumcircle and the triangle is deleted.
17. Each cell is convex, and convex shapes have cheap, simple collision tests (slides 36, 83).
18. It clamps the contact force to "push only": particles that are separating fast never get pulled back together.
19. v_n = (0 − 4) = −4. j = −(1 + 1)(−4)/(1/1 + 1/3) = 8/1.333 = 6. v_A' = 4 − 6/1 = −2 → (−2, 0, 0). v_B' = 0 + 6/3 = 2 → (2, 0, 0). Momentum: 4 before, −2 + 6 = 4 after.
20. Structural (direct neighbours; resist stretching), shear (diagonal neighbours; resist skewing), bend (two steps away; resist folding).


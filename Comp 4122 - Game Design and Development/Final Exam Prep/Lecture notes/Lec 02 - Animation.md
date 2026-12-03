# Lec 02 — Animation

> **Built from:** all 93 slides of "Lecture 2 - Animation.pdf" (text and pictures), plus all 51 pages of "Lab W3 - Animation.pdf", checked against the animation questions in the 2023-24, 2024-25 and 2025-26 papers.
> **Exam weight:** very high. Examined in every past paper: 2023-24 Q5 a–d (road built from a Bezier curve, 11 marks), 2024-25 Q21 "Curve and Animation" (11 marks), 2025-26 Q11 "Animation" (14 marks). Expect one long question with a calculation, a drawing and an explanation.

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

A game shows things that move: a walking hero, a bending road, a smiling face. Nobody can draw every frame by hand. So we store a few important values and let the computer fill in the rest.

This lecture has one idea behind it. Tie a point to a few **control points** with **weights**. Then move the control points, or change the weights, and the point moves. Think of a puppet: the strings are control points, and the puppet follows when you pull a string.

```
key frames ─► lerp ─► easing
        weights tie a point to control points
   blend shapes (faces)   skeleton + skinning (bodies)   Bezier curves ─► splines (roads)
   state machine, blend tree, layers                     length, constant speed
   inverse kinematics: reach a target with a limb
```

Curves and animation appear in every past paper (11 to 14 marks). Learn them well.

### 2. What you need before you start

- Vectors (a point as a list of numbers): `0a - Basics From Zero.md`, section 3.
- Lerp (mixing two values): section 9. This lesson also teaches it.
- Angles, sin, cos, tan and the calculator buttons cos⁻¹ and tan⁻¹: section 4. You need them for inverse kinematics.
- Cross product (a vector at right angles to two others): section 6. You need it for the road.
- Matrices (one table of numbers that moves, turns or resizes): sections 7 and 8. You need them for skeletons.

### 3. The ideas, one at a time

**Idea 1: Key frames and in-betweens**

Drawing every picture of a film is too much work. The animator sets only the important poses and the computer makes the pictures between them. The official words are **key frame** (a pose set by hand) and **interpolation** (computing the in-between frames; also called tweening). Any number can be key-framed: a position, a colour, a camera setting.

For 2D games the old way is a **sprite sheet**: one image file that holds all the frames in a grid. One file means one disk read instead of many, which reduces IO (input and output). The **12 Principles of Animation** are rules that make motion look alive. Four links: Pose to Pose is key framing, Follow Through is IK, Slow In and Slow Out is easing, Arc is interpolation.

In the exam: multiple-choice questions on sprite sheets and the principles.
Full detail: Part 1 below.

**Idea 2: Lerp, the mixing tool**

Mix two paint colours: more of one means less of the other. **Lerp** (linear interpolation) does this with numbers.

```
P(t) = (1 − t)·P_A + t·P_B          t is between 0 and 1
```

P_A is the start, P_B is the end, and t says how far you have gone. At t = 0 you get P_A. At t = 1 you get P_B. At t = 0.5 you get the middle. The start gets (1 − t) and the end gets t. The two weights always add to 1. Check by putting t = 0: the answer must be the start.

In a game you know time, not t: `t = elapsed time ÷ total duration`. Lerp works on every component (x, y, z, or red, green, blue) separately.

Tiny example, P_A = (2, 1), P_B = (10, 5), t = 0.25:

```
P(0.25) = 0.75·(2, 1) + 0.25·(10, 5)
        = (1.5, 0.75) + (2.5, 1.25) = (4, 2)
```

In the exam: "What is the colour 0.2 s into a 0.5 s linear fade? Name the technique." Answer: lerp.
Full detail: Part 2 below.

**Idea 3: Easing, changing the speed**

Plain lerp moves at a steady speed, like a robot. Real things start slowly and stop slowly. An **easing function** f(t) bends t before the lerp: the value is (1 − f(t))·A + f(t)·B, with f(0) = 0 and f(1) = 1. Ease-in (f = t²) starts slow and ends fast. Ease-out (f = 1 − (1 − t)²) starts fast and ends slow. Ease-in-out (f = 3t² − 2t³) is slow, fast, slow.

Tiny example: a panel slides from x = 0 to x = 100 in 1 s. At 0.4 s, linear gives 40. Ease-in gives f = 0.4² = 0.16, so x = 16.

In the exam: multiple choice (which principle is ease-in, ease-out) or a short calculation.
Full detail: Part 1 below (section 1.5).

**Idea 4: Weights tie, control points move**

This is the common theme. A point is described by weights on some control points. Lerp: two control points, weights (1 − t) and t. **Barycentric coordinates**: three corners of a triangle with weights u, v, w that add to 1. The point is u·P_A + v·P_B + w·P_C. Each weight is the area of the small triangle opposite its corner divided by the whole area.

Tiny example: corners (0, 0), (4, 0), (0, 4) and point (1, 1) give (u, v, w) = (0.5, 0.25, 0.25). Check: 0.5·(0, 0) + 0.25·(4, 0) + 0.25·(0, 4) = (1, 1).

The same pattern is behind blend shapes, skinning, Bezier curves, lattices and cages. You can animate in two ways: change the weights, or move the control points.

In the exam: name the weights and control points in a technique.
Full detail: Part 2 below.

**Idea 5: Blend shapes (for faces)**

A smile moves only a few vertices. One matrix cannot do this. The artist sculpts the same mesh (the shape built from triangles) in several poses. The official words are **neutral model N**, **pose Pᵢ** and **difference pose Dᵢ = Pᵢ − N** (one offset vector per vertex, a vertex being a corner point of the mesh). A **blend shape** (also morph target or shape key) is stored as these offsets. The result is:

```
M = N + Σ wᵢ·Dᵢ
```

M is the final mesh. Σ means "add up over all shapes". wᵢ is the slider value of shape i: 0 is off, 1 is fully on. The weights need not add to 1. Vertices that a shape does not use have offset 0, so shapes can be mixed.

Tiny example: mouth corners at (0, 0) and (3, 0). Smile offsets are (0, 1) at both corners. With w₁ = 0.6, the corner (0, 0) moves to (0, 0) + 0.6·(0, 1) = (0, 0.6).

The same idea gives a character editor: one slider per feature, one weight per slider, and only the weights are saved.

In the exam: "How does a blend shape work?" and "How can the player change face and body?"
Full detail: Part 3 below.

**Idea 6: A skeleton inside the mesh**

For large moves (walking, jumping) we put a **skeleton** of **joints** (bones) inside the mesh. Moving a joint moves nearby vertices. Characters are built in a **T-pose**: standing with arms straight out. Joints form a tree. Each joint stores only a **local transformation** L: its place and turn relative to its parent. The **world transformation** B is all the L matrices multiplied from the root (the top joint) down.

Tiny example (note's numbers): root moves (0, 1), spine (0, 0.5), arm (0.3, 0). The arm joint rests at (0.3, 1.5). Turn only the spine by 90°. The arm joint becomes (0, 1.5) + (0, 0.3) = (0, 1.8). The arm moved because its parent turned.

In the exam: explain the hierarchy and why a child follows its parent.
Full detail: Part 4 below (section 4.2).

**Idea 7: Skinning, gluing the mesh to the bones**

**Skinning** (also **binding**) means working out how much each joint affects each vertex. The result is the **skin weights** wᵢ. An artist paints the weights, or an algorithm finds them. **Rigging** is something else: building the skeleton. **Linear Blend Skinning (LBS)** moves the vertex:

```
p(t) = Σ wᵢ · Bᵢ(t) · Bᵢ⁻¹ · p
```

Read it from the right. p is the vertex in the T-pose. Bᵢ⁻¹ turns p into "where I am as seen from joint i" (it never changes). Bᵢ(t) carries that to where joint i is now. That gives where the vertex would be if glued to joint i alone. wᵢ and Σ then take the weighted average.

Tiny example (note's numbers). Shoulder at the origin, elbow at (2, 0), vertex p = (3, 0), weights 0.25 (shoulder) and 0.75 (elbow). Bend the elbow 90°.

```
Shoulder does not move:  (3, 0)
Elbow: p seen from elbow = (3, 0) − (2, 0) = (1, 0)
       turn 90°: (0, 1);  add the elbow position: (2, 1)
p(t) = 0.25·(3, 0) + 0.75·(2, 1) = (2.25, 0.75)
```

In the exam: explain the LBS terms.
Full detail: Part 4 below.

**Idea 8: Blend shape or skeleton? And which clip plays?**

Use blend shapes for local, small changes: faces, lip-sync (mouth shapes that match speech), editor sliders. Use skeletal deformation for large jointed motion: walking, running, a sword swing. Real characters use both.

Three Unity tools decide what plays:

- **Animation state machine**: states hold clips, arrows (transitions) have conditions such as "speed > 2.5".
- **Blend Tree**: mixes whole-body clips by a parameter. Pose = (1 − a)·pose_A + a·pose_B.
- **Animation layer with a mask α**: B_blended = (1 − α)·B_base + α·B_layer. α is set per joint: α = 0 keeps the base, α = 1 takes the layer.

Tiny example: walking at 2, running at 5, speed 3. a = (3 − 2) ÷ (5 − 2) = 1/3, so pose = 2/3 walking + 1/3 running. Run and slash together: legs α = 0, arms α = 1.

In the exam: pick the tool for a situation (state machine, blend tree, or layer plus mask).
Full detail: Part 4 (section 4.6), Part 5 and Part 11 below.

**Idea 9: Bezier curves, the position formula**

A **Bezier curve** is a smooth curve made from control points and a number t from 0 to 1. Each t gives one point B(t). Count the control points to pick the formula: 2 is linear, 3 is quadratic, 4 is cubic. The official word **order n** means n + 1 control points.

```
Quadratic: B(t) = (1 − t)²·P0 + 2(1 − t)t·P1 + t²·P2
Cubic:     B(t) = (1 − t)³·P0 + 3(1 − t)²t·P1 + 3(1 − t)t²·P2 + t³·P3
```

The four cubic weights are the **Bernstein basis polynomials**. They add to 1. The curve starts at the first point and ends at the last. It does **not** pass through the middle points; they pull the curve.

Tiny example, quadratic with P0 = (0, 0), P1 = (2, 4), P2 = (4, 0), t = 0.5:

```
weights: (1 − 0.5)² = 0.25,  2·0.5·0.5 = 0.5,  0.5² = 0.25
B = 0.25·(0, 0) + 0.5·(2, 4) + 0.25·(4, 0)
  = (0 + 1 + 1, 0 + 2 + 0) = (2, 2)
```

The top of the curve is (2, 2), lower than the control point (2, 4). The cubic also has a matrix form (section 6.5) with the same four weights.

In the exam: "Which equation fits 3 (or 4) control points, and why?" Count the points. B(t) is a position; B′(t) is a velocity.
Full detail: Part 6 below.

**Idea 10: de Casteljau, building a point with lerps**

The **de Casteljau algorithm** finds B(t) with no formula. Lerp each pair of neighbours with the same t. You get one point fewer. Repeat until one point is left.

Tiny example, same quadratic, t = 0.5:

```
Level 1:  Q0 = lerp(P0, P1) = 0.5·(0, 0) + 0.5·(2, 4) = (1, 2)
          Q1 = lerp(P1, P2) = 0.5·(2, 4) + 0.5·(4, 0) = (3, 2)
Level 2:  B  = lerp(Q0, Q1) = 0.5·(1, 2) + 0.5·(3, 2) = (2, 2)
```

Same answer as the formula. Now the cubic from the note, P0 = (0, 0), P1 = (0, 4), P2 = (4, 4), P3 = (4, 0), t = 0.25. Each lerp is 0.75·first + 0.25·second.

```
Level 1: (0, 1)   (1, 4)   (4, 3)
Level 2: 0.75·(0, 1) + 0.25·(1, 4) = (0.25, 1.75)
         0.75·(1, 4) + 0.25·(4, 3) = (1.75, 3.75)
Level 3: 0.75·(0.25, 1.75) + 0.25·(1.75, 3.75) = (0.625, 2.25)
```

B(0.25) = (0.625, 2.25).

In the exam: show every level, or sample with the formula.
Full detail: Part 6 below (section 6.4).

**Idea 11: Velocity, tangent and direction**

**Velocity** is B′(t): which way the point moves and how fast. The **tangent** is the velocity scaled to length 1. The cubic velocity at the start is 3(P1 − P0), so the handle next to an end point sets the direction there.

Often you only need the direction of the road. The shortcut: take a tiny step **ε** (epsilon, say 0.001) and compute d = B(t + ε) − B(t). Then divide d by its length (normalise). The two points are so close that the line through them is almost the tangent.

Tiny example (note's numbers): for the cubic above at t = 0.25, B(0.25) = (0.625, 2.25) and B(0.251) = (0.629506, 2.255988). So d = (0.004506, 0.005988), length 0.007494, direction (0.6013, 0.7990). The exact tangent is (0.6, 0.8).

In the exam: road vertices use this direction, then the cross product with the up vector (0, 1, 0) gives the sideways direction (Recipe E in section 4).
Full detail: Part 7 (section 7.3) and Part 8 (section 8.3) below.

**Idea 12: Splines and how pieces join**

One Bezier curve with many control points is bad. Every control point changes the whole curve, and the cost grows fast. So a long path is a **spline**: several cubic Bezier curves joined end to end. Blue points on the curve are **anchors**. The two middle points of each piece are **handles**. An open spline of m cubic pieces needs 3m + 1 control points (5 pieces: 16). A closed loop needs 3m.

How a joint behaves depends on the handles:

- **Broken (C0)**: handles point anywhere. Only the position matches. Corners are possible.
- **Aligned (G1)**: handles on one straight line. The direction matches, but the speed jumps.
- **Mirrored (C1)**: same line and same length. Direction and speed both match.

Tiny example: piece A ends with P2 = (3, 2) and P3 = (4, 0). For a mirrored joint, Q1 = 2·P3 − P2 = (8, 0) − (3, 2) = (5, −2).

Cubic is used because its two handles set the start and end directions separately. A **Hermite spline** uses two end points and the velocity at each, so it is C1 by design. A **B-spline** gives local control but usually passes through none of its control points.

In the exam: name C0, G1 or C1 for a joint; give two reasons against one huge curve.
Full detail: Part 7 below.

**Idea 13: Grids, lattices and cages**

To bend a whole object, wrap it in simple control points. **Grid deformation**: each vertex gets a local position (u, v) inside a grid cell, and is rebuilt with three lerps after the grid moves. Neighbouring cells give sudden changes. **FFD (freeform deformation, lattice)** uses a 3D box of control points with smooth Bernstein weights, so the result is smooth. **Cage-based deformation** uses a closed coarse shape around the object; each vertex has weights on the cage vertices.

Tiny example: square cage (0, 0), (4, 0), (4, 4), (0, 4). Weights 0.5, 0.25, 0.25, 0 give v = (2, 1). Move the second corner to (6, 0): v = (2.5, 1).

In the exam: multiple choice (FFD is also called lattice deformation).
Full detail: Part 9 below.

**Idea 14: Curve length and constant speed**

A curve has no simple length formula. So sample points, measure the straight distance between neighbours and add them up. This gives a table of total distance s at each t. The trap: equal steps of t are not equal steps of distance. Use the table backwards, from distance to t.

Tiny example (note's numbers): quadratic P0 = (0, 0), P1 = (4, 0), P2 = (4, 4), where B(t) = (8t − 4t², 4t²). Table with 4 pieces:

```
t      0    0.25    0.5     0.75    1
s      0    1.7678  3.2255  4.6832  6.4510
```

Speed 2 for 1.2 s means s = 2.4. It lies between 1.7678 and 3.2255. f = (2.4 − 1.7678) ÷ (3.2255 − 1.7678) = 0.4337. t = 0.25 + 0.4337·0.25 = 0.3584. B(0.3584) ≈ (2.35, 0.51).

In the exam: the car-on-a-curve question (6 marks). Never use t = s ÷ length.
Full detail: Part 8 below.

**Idea 15: Forward and inverse kinematics**

**Forward kinematics (FK)**: joint angles in, hand position out. **Inverse kinematics (IK)**: wanted hand position in, joint angles out. IK is harder: a target can be out of reach, and a two-link arm usually has two answers (elbow up or down). The tip of the chain is the **end effector**. A **revolute** joint turns; a **prismatic** joint slides. **Analytic IK** solves with trigonometry (few joints). **Numeric IK** nudges the joints step by step (many joints, like a tail).

Two-link IK with the cosine rule. Lengths L1 and L2, target (X, Y). The angles are: θ1 for the first link above the horizontal, θ2 for the bend of the second link. The inside angle at the elbow is 180° − θ2.

```
1. d  = √(X² + Y²)                      distance to the target
2. θt = tan⁻¹(Y ÷ X)                    direction to the target
3. cos(180° − θ2) = (L1² + L2² − d²) ÷ (2·L1·L2)    gives θ2
4. cos(θ1 − θt)   = (L1² + d² − L2²) ÷ (2·L1·d)     gives θ1 = θt + that angle
```

Tiny example: L1 = 4, L2 = 3, target (4, 3).

```
d = √(16 + 9) = 5          θt = tan⁻¹(3/4) = 36.87°
cos(180° − θ2) = (16 + 9 − 25) ÷ 24 = 0   →  180° − θ2 = 90°, θ2 = 90°
cos(θ1 − θt) = (16 + 25 − 9) ÷ 40 = 0.8   →  36.87°, θ1 = 73.74°
```

Check with FK: elbow = (4·cos 73.74°, 4·sin 73.74°) = (1.12, 3.84). The second link points at 73.74° − 90° = −16.26°. Tip = (1.12 + 2.88, 3.84 − 0.84) = (4, 3). A solution exists only if |L1 − L2| ≤ d ≤ L1 + L2.

In the exam: IK in multiple choice (FK against IK, analytic against numeric).
Full detail: Part 10 below (sections 10.2 to 10.6).

**Idea 16: Procedural animation, motion capture, motion matching**

**Procedural animation** is made by code while the game runs. IK is one tool. **Motion capture** (mocap) records a real actor wearing reflective markers and puts the movement on a skeleton. **Motion matching** keeps a database of captured frames, each described by features (feet positions, feet velocities, hip velocity, future trajectory). Many times per second it searches for the frame that best fits the situation and blends into it.

In the exam: multiple choice on features or on Unity terms from the lab (Parts 5 and 11: Animator, parameters, Blend Tree, AnimationCurve for the moving platform).
Full detail: Part 10 and Part 11 below.

**Smaller topics you should recognise**

- LeanTween: a Unity library for quick tweening.
- Mean value coordinates and harmonic coordinates: two ways to compute cage weights (low priority).
- Blend shape limits: large rotations shrink, and each shape costs memory.
- The Unity lab: Avatar, Apply Root Motion, Loop Time, Trigger, Has Exit Time, 2D Freeform Cartesian blend tree (Pos X is movementHorizontal, Pos Y is speed).
- Moving platform: a Bezier curve gives the path and an AnimationCurve gives the timing.
- Animation Clip for the chest; Animation Rigging; cloth is not covered.

### 4. How to answer the exam questions, step by step

**Recipe A: Linear transition (2025-26 Q11a, b).**

1. Find t = elapsed ÷ duration.
2. Write c = (1 − t)·c0 + t·c1.
3. Do each colour component alone.
4. Name the technique: linear interpolation (lerp).

Example: grey (0.3, 0.3, 0.3) to green (0.4, 0.9, 0.4) in 0.5 s, at 0.2 s. t = 0.2 ÷ 0.5 = 0.4. c = 0.6·(0.3, 0.3, 0.3) + 0.4·(0.4, 0.9, 0.4) = (0.18, 0.18, 0.18) + (0.16, 0.36, 0.16) = (0.34, 0.54, 0.34).

**Recipe B: "How can the user change face and body?" (explain).** Frame: "Use blend shapes: neutral N, one pose Pᵢ per feature, Dᵢ = Pᵢ − N, one slider per weight wᵢ, M = N + Σ wᵢ·Dᵢ."

Model answer: "Use blend shapes. The artist models a neutral character and one pose for each feature, such as a wider jaw or longer nose. The game stores the offsets from the neutral mesh. One slider sets one weight. The shown mesh is the neutral mesh plus all offsets times their weights. Shapes touch different vertices, so they work together. Only the weights are saved."

**Recipe C: Sample a curve at t (2024-25 Q21a).**

1. Count the control points: 4 is cubic, 3 is quadratic.
2. Choose the position equation B(t), not the derivative (derivatives contain differences like P1 − P0).
3. Find the weights for your t.
4. Multiply each weight by its point, one coordinate at a time, and add.
5. Check that the weights add to 1.

Example: points (1, −2, 0), (2, −1, 1), (3, 0, 2), (4, 1, 3), t = 0.25. Weights 0.421875, 0.421875, 0.140625, 0.015625. x = 0.421875 + 0.84375 + 0.421875 + 0.0625 = 1.75. Doing y and z the same way gives (1.75, −1.25, 0.75).

**Recipe D: Car at constant speed (2025-26 Q11d).** Steps: (1) s = speed × time. (2) Sample t_i = i/N and compute B(t_i). (3) Add the straight distances to get the table of s_i. (4) Find the row with s_i ≤ s < s_(i+1). (5) t = t_i + (s − s_i) ÷ (s_(i+1) − s_i) × (t_(i+1) − t_i). (6) Position is B(t). Say: "t is not distance, so I use a table." Use the worked example in Idea 14 as your dummy case.

**Recipe E: Road vertices (2023-24 Q5c) and mesh data (Q5d).**

1. Name the curve: three points mean a quadratic Bezier curve; the middle point only guides.
2. Segment k covers t from (k − 1)/N to k/N. For N = 10 the second segment is 0.1 to 0.2.
3. Find the centre point B(t) at both ends.
4. Find the direction d = B(t + ε) − B(t) and normalise it.
5. Sideways vector c = d × up. With up = (0, 1, 0) this gives (−d_z, 0, d_x).
6. Left vertex = B + 0.5·c, right vertex = B − 0.5·c (half the width).
7. Mesh data: two triangles in the right winding order (the order of a triangle's corners, which decides which side is the front), normals (0, 1, 0) (the direction a surface faces: straight up), UVs (positions on the texture image) = pixel position ÷ atlas size (an atlas is one big image holding several textures). To draw the road: samples, left and right vertices, quads split in two, then u across and v along.

Worked numbers are in the note, section "How this gets examined", Q7.

**Recipe F: Describe or compare (blend shape or skeleton).** Frame: "Blend shapes suit ___ because ___. Skeletal deformation suits ___ because ___." Model answer: "Blend shapes suit a smile or blink, because these are small local changes with no natural bone. Skeletal deformation suits walking or a sword swing, because limbs turn about joints and each vertex follows the joints through its skin weights."

### 5. Quick check

1. In P(t) = (1 − t)·P_A + t·P_B, which point gets the weight (1 − t)?
Answer: The start point P_A. Test: t = 0 must give P_A.

2. In M = N + Σ wᵢ·Dᵢ, what is Dᵢ?
Answer: The difference pose Pᵢ − N: one offset vector per vertex.

3. Four control points: which Bezier formula? Does the curve pass through all four?
Answer: The cubic. No: only the first and the last.

4. Quadratic P0 = (0, 0), P1 = (2, 4), P2 = (4, 0). Find B(0.5) with de Casteljau.
Answer: Level 1 gives (1, 2) and (3, 2). Level 2 gives (2, 2).

5. Handles at a joint are on one line but have different lengths. Which continuity?
Answer: G1. Mirrored (same length) gives C1. Broken gives C0.

6. A spline has 3 cubic pieces (open). How many control points?
Answer: 3m + 1 = 10.

7. Why is B(0.5) not half-way along a curve?
Answer: Equal steps of t do not give equal steps of distance. Use the arc-length table.

8. What does inverse kinematics compute?
Answer: The joint angles that put the end effector at a wanted position.

### 6. Where to go next

1. Read the `★★★` Parts first: section 3.2 (blend shapes), 6.2 (the Bezier formulas), 8.2 (arc-length table) and 8.3 (direction by ε). Then the `★★` sections: 2.1, 2.5, 3.3, 4.3, 4.6, 6.4, 7.1 to 7.5, 8.1, 10.2 and 10.6.
2. Do Group D (Animation) in `5 - Calculation Drills.md`.
3. Do the section "Lecture 2 — Animation" in `6 - MC Question Bank.md`.
4. Study the worked past-paper questions in `2 - Past Papers Worked Solutions.md`: 2023-24 Q5 a–d (road from a Bezier curve), 2024-25 Q21 "Curve and Animation", and 2025-26 Q11 "Animation".
5. Finish with the "Check yourself" questions at the end of this note and the "Common mistakes" list.

---

## The lecture in one minute

- An animation is made of **key frames** (important poses set by hand) plus **interpolated frames** (in-betweens that the computer fills in).
- The basic interpolation is **lerp**: P(t) = (1 − t)·P_A + t·P_B with 0 ≤ t ≤ 1. It works on positions, colours, rotations, anything made of numbers. An **easing function** bends t so the motion speeds up and slows down.
- The **common theme** of the whole lecture: tie a point to a few **control points** with **weights**, then animate by moving the control points or by changing the weights. Lerp, barycentric coordinates, blend shapes, skinning, Bezier curves, lattices and cages are all this one idea.
- A character is animated with **blend shapes** (M = N + Σ wᵢ·Dᵢ, for local changes such as faces and body sliders) and with **skeletal deformation** (linear blend skinning, p(t) = Σ wᵢ·Bᵢ(t)·Bᵢ⁻¹·p, for limbs and whole-body motion).
- An **animation state machine** decides which clip plays. Clips are mixed by **blending** (a **Blend Tree** in Unity). An **animation layer** with a **mask** blends only part of the body.
- A **Bezier curve** turns control points into a smooth curve: linear (2 points), quadratic (3), cubic (4). It is built from repeated lerps (**de Casteljau**). Its derivative is the velocity; the normalised velocity is the tangent.
- A long path is a **spline**: several cubic Bezier curves joined end to end. A joint is **broken (C0)**, **aligned (G1)** or **mirrored (C1)**. **Hermite splines** and **B-splines** are alternatives.
- Curve **length** has no simple formula, so sample points and add the distances. The same table of distances lets an object move at **constant speed**. The **direction** at a point is d = B(t + ε) − B(t), normalised.
- Shapes can also be deformed by a **grid**, a **lattice (FFD)** or a **cage**.
- **Procedural animation** is generated at run time: **forward kinematics** (angles → end position), **inverse kinematics** (end position → angles), plus **motion capture** and **motion matching** as sources of motion.

| Question the exam asks | Tool from this lecture |
|---|---|
| Colour (or position) part-way through a linear transition; name the technique | Lerp with t = elapsed ÷ duration (Part 2) |
| Let the user change a character's face and body | Blend shapes driven by sliders (Part 3) |
| How blend shapes work; where to use blend shapes and where skeletal deformation | M = N + Σ wᵢ·Dᵢ; faces vs limbs (Parts 3, 4) |
| Sample a curve with 4 control points at t = 0.25, pick the right equation | Cubic Bezier position formula B(t) (Part 6) |
| Which equation models a road from 3 picked points, and why | Quadratic Bezier: 3 control points (Part 6) |
| Where is a car after some seconds at constant speed on a Bezier curve | Arc-length table, then lerp back to t (Part 8) |
| Vertices of a road segment, with ε = 0.001 | B(t), ε-step direction, cross product with up, ± half width (Parts 8 and "How this gets examined") |
| Mesh data for a road segment: triangles, normals, UVs | Winding order, normal (0, 1, 0), atlas pixels ÷ atlas size ("How this gets examined") |
| Draw how a Cities: Skylines road is generated | Sample curve → left/right vertices → quads → UVs ("How this gets examined") |
| MCQ on principles, sprite sheets, continuity, IK, Unity terms | Parts 1, 7, 10, 11 |

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Key frame | "use key frames and interpolated frames to form an animation" | A pose (or value) the animator sets by hand at a chosen time. |
| Interpolation | "Interpolation requires us to find the in-between" | Computing the frames between two key frames. Also called in-betweening or tweening. |
| Sprite sheet | "we store all the animation onto the same sprite sheet to reduce IO operation" | One image that holds every frame of a 2D animation in a grid. |
| Easing function | "a linear interpolation may not be fancy… We may use easing function" | A function that reshapes t so the motion accelerates or decelerates. |
| Lerp | "Linear interpolation (Lerp)" | Straight-line mix of two values: (1 − t)·A + t·B. |
| Barycentric coordinate | "We can use weights, which is (u, v, w) here, to define a point" | Three weights that sum to 1 and place a point inside a triangle. |
| Control point | "Use control points to animate said point(s)" | A point you move by hand; other points follow it through weights. |
| Weight | "Calculate weights to establish a relationship" | A number saying how strongly one control point affects a point. |
| Blend shape | "create blend shapes to describe local/partial changes" | A stored set of per-vertex offsets from the neutral mesh. Also called morph target or shape key. |
| N, Pᵢ, Dᵢ, M | "M is the morphed result, N is the neutral model, Dᵢ is the difference pose and Pᵢ is the pose" | Neutral mesh, sculpted pose i, offsets of pose i (Pᵢ − N), final mesh. |
| Skeleton, joint | "We can use a skeleton to control a mesh" | A tree of joints (bones) inside the mesh. Moving a joint moves nearby vertices. |
| T-pose | "we usually prefer the mesh in T-pose" | Standing with arms straight out. The rest pose in which the skeleton is fitted. |
| Skinning (binding) | "Getting the skeletal weight for a mesh is called binding or more specifically skinning" | Working out, for every vertex, how much each joint affects it. |
| Linear Blend Skinning (LBS) | "the deformed vertex can be computed by Linear Blend Skinning" | Weighted average of where each joint would carry the vertex. |
| Animation state machine | "organize the animations and transitions between them (and their condition)" | States = clips, arrows = allowed changes, conditions decide when to change. |
| Blend Tree | "We render multiple animation in sync, and blend the result together… In Unity, this is called Blend Tree" | A node that mixes several clips according to parameter values. |
| Animation layer, mask | "You use animation layer to blend partially"; "α is the (layer) mask" | A second animation applied only to chosen joints. |
| Bezier curve | "use control points to generate a curve" | A smooth curve defined by 2 or more control points and a parameter t from 0 to 1. |
| Order n | "A Bézier curve with order n has n + 1 control points (e.g. n = 3 means cubic)" | Degree of the polynomial. Count the control points and subtract 1. |
| Bernstein basis polynomial | "b below is the Bernstein basis polynomial" | The weight of control point i at parameter t. |
| de Casteljau algorithm | "a recursive method that can easily show how a Bézier curve is constructed" | Lerp neighbouring points again and again until one point is left. |
| Velocity, tangent | "tangent is simply the normalized velocity" | Velocity = derivative B′(t). Tangent = velocity scaled to length 1. |
| Spline | "We can create a spline with multiple Bezier curves" | Several curve pieces joined into one long curve. |
| C0, G1, C1 | "Broken, Aligned, Mirror" | Join matches in position only; in direction; in direction and speed. |
| Hermite spline | "Hermite spline is a convenient alternative" | A cubic defined by two end points and the velocities at them. |
| B-spline | "Kind of like Bezier curve, but provide localized control" | A spline where each control point affects only a short part of the curve. |
| ε (epsilon) | "set ε to be very small (e.g. 0.001)" | A tiny step in t used to estimate the direction numerically. |
| FFD, lattice | "It is also know as lattice deformation" | Freeform deformation: a 3D grid of control points that bends whatever is inside. |
| Cage | "we can also use a closed cage to control the mesh" | A coarse closed mesh around the object; each vertex is weighted to the cage vertices. |
| Procedural animation | "Automatically generate animation in real-time without the need of predefining the (entire) animation" | Motion computed by code while the game runs. |
| DOF | "individual DOF values" | Degree of freedom: one number a joint can change (one angle or one slide). |
| End effector | "specified end effectors position" | The tip of the chain: the hand, the foot, the robot gripper. |
| Forward kinematics (FK) | "Compute configuration (pose) given individual DOF values" | Angles in, tip position out. |
| Inverse kinematics (IK) | "Compute individual DOF values that result in specified end effectors position" | Tip position in, angles out. |
| Motion capture | "track the reflective balls, usually infrared cameras" | Recording a real actor's movement and putting it on a skeleton. |
| Motion matching | "match the best motion to continue the animation" | Searching a motion database every moment for the frame that best fits now. |

---

## Part 1 — Preliminaries: key frames, principles, sprite sheets, easing (slides 1–13)

> **In plain words.** This part is about how animation starts. The animator sets a few important poses, and the computer fills in the frames between them. It also covers one image that holds all 2D frames, and easing, which makes motion speed up and slow down. The exam asks multiple-choice questions on these.
>
> **Words in this part.** *key frame* = a pose or value the animator sets by hand. *interpolation* = computing the frames between two key frames. *tweening* = another word for interpolation; short for in-betweening. *sprite* = one small 2D picture, used as one animation frame. *sprite sheet* = one image file that holds all frames in a grid. *IO* = input and output; reading from or writing to a disk. *easing function* = a function that bends t so motion speeds up or slows down. *ease-in* = starts slowly and ends fast. *ease-out* = starts fast and ends slowly. *smoothstep* = a slow, fast, slow easing: 3t² − 2t³. *f(t)* = the eased version of t. *IK* = inverse kinematics; finding joint angles that reach a target. *Blender* = a free 3D modelling program. *Unity, Unreal* = two popular game engines. *LeanTween* = a free Unity code library for quick eased animations.

### 1.1 Map of the lecture (slide 2)

The agenda slide is a mind map with "Animation" in the centre and five branches:

```
Interpolation
Animating a Character ── Blend Shapes
Deformation ── Skeletal Deformation, FFD, Cage-based Deformation
Curves ── Bezier Curves, Splines, Hermite Splines, Continuity
Procedural Animation ── Inverse Kinematics, Motion Matching
```

### 1.2 Animation with key frames ★ (slides 4, 8, 9)

A film or game shows many still pictures per second. Drawing or posing every one by hand is too much work. So the animator sets only the important poses, the **key frames**, and the computer computes the frames between them.

Slide 4: "Perhaps, the most typical way is to use key frames and interpolated frames to form an animation". The slide shows a walking man with four key frames and one red "interpolated" pose between key frame 2 and key frame 3, and a bouncing ball drawn twice: once with a few balls (key frames only) and once with many balls ("w/ interpolated frames").

```
Key frames only:            With interpolated frames:

  O                           O o
       O                         o O o
                                      o
            O      --->                O o
                                          o
 ___________O___            ______________O___
 K1   K2    K3  K4          K1 . . K2 . . K3 . K4      (. = in-between)
```

Slide 8 adds two facts:

- "You can do key framing in 3D modeling tools (e.g. Blender) or in the game engine (e.g. Unreal / Unity)".
- "It doesn't need to be position+rotation only, it can be color, camera focal length etc". Any number that can change over time can be key-framed.

Slide 9: "Interpolation requires us to find the in-between".

### 1.3 The 12 Principles of Animation ★ (slides 5–6)

"Introduced by the Disney animators Ollie Johnston and Frank Thomas in their 1981 book The Illusion of Life: Disney Animation." They are rules of thumb that make motion look alive. The slide gives a note for the first seven and only names the last five. The words in brackets after four of them are the slide's own links to techniques in this course.

| # | Principle | Slide note | Meaning (the plain-words column is extra, beyond the slides, where the slide gives no note) |
|---|---|---|---|
| 1 | Squash & stretch | "objects have rigidity/mass" | A ball flattens when it hits the ground and stretches when it flies. This shows weight and softness. |
| 2 | Anticipation | "prepare the audience for an action" | Crouch before the jump, pull the arm back before the punch. |
| 3 | Staging | "direct the audience's attention" | Pose and camera make the important thing clear. |
| 4 | Straight Ahead Action and Pose to Pose **(Keyframing)** | "'Straight ahead action' means drawing out a scene frame by frame from beginning to end, while 'pose to pose' involves starting with drawing a few key frames, and then filling in the intervals later." | Pose to pose is exactly key framing. |
| 5 | Follow Through and Overlapping Action **(IK)** | "general heading for two closely related" techniques | Hair, tail and arms keep moving after the body stops, and parts move at different rates. |
| 6 | Slow In and Slow Out **(Ease-in, ease-out motion)** | "needs time to accelerate and slow down" | Motion starts slowly, speeds up, ends slowly. This is easing. |
| 7 | Arc **(Interpolation)** | "moving along a parabolic trajectory" | Natural motion follows curved paths, not straight lines. |
| 8 | Secondary Action | none | A smaller action that supports the main one (whistling while walking). |
| 9 | Timing | none | The number of frames an action takes sets its speed and mood. |
| 10 | Exaggeration | none | Push poses and motion beyond real life so they read clearly. |
| 11 | Solid drawing | none | Characters should feel three-dimensional, with volume and balance. |
| 12 | Appeal | none | The character is interesting to look at. |

Memory hook, first letters in order: "**S**ome **A**nimators **S**tage **S**traight **F**ollow-through, **S**lowly **A**rcing; **S**econdary **T**iming **E**xaggerates **S**olid **A**ppeal."

Four links to remember for MCQ: principle 4 ↔ key framing, principle 5 ↔ IK, principle 6 ↔ easing, principle 7 ↔ interpolation along curves.

### 1.4 Animation sprite sheet ★ (slide 7)

"The classical 2D ways is to draw the animation out." Every frame is a small picture (a sprite). Playing them one after another gives the animation.

"Note that we store all the animation onto the same sprite sheet to reduce IO operation." All frames of all actions sit in one image file. The slide shows a sheet with one row per action (Idle, Walk, Run, Push, Jump, Hurt) and a Mega Man sheet with dozens of poses.

```
+------+------+------+------+
| Idle1| Idle2| Idle3| Idle4|     one image file
+------+------+------+------+     the game shows one cell at a time
| Walk1| Walk2| Walk3| Walk4|
+------+------+------+------+
| Jump1| Jump2| Jump3| Jump4|
+------+------+------+------+
```

Why one sheet: reading a file from disk is slow (IO = input/output). One file means one read instead of one read per frame. (Extra, beyond the slides: it also keeps everything in a single texture on the graphics card, so the renderer does not have to switch textures.)

### 1.5 Nonlinear interpolation and easing ★ (slides 10–11)

Slide 10 "Nonlinear Interpolation" shows an old hand-drawn head turning from left to right. Three of the drawn heads are bunched close together and the last one is far away. A timing chart under the heads has tick marks that are not evenly spaced. The point: in-betweens do not have to be spread evenly. Close spacing means slow motion, wide spacing means fast motion.

Slide 11:

- "But a linear interpolation may not be fancy"
- "We may use easing function"
- "We may also use user-defined curves, which we will discuss later" (Bezier curves, and Unity's AnimationCurve in the lab)
- Reference: easings.net. The slide shows its chart of curves: easeInSine, easeOutSine, easeInOutSine, then the same three for Quad, Cubic, Quart, Quint, Expo, Circ and Back.

How easing works. Linear motion feeds t straight into the lerp. Easing first passes t through a function f, then lerps with f(t):

```
value = (1 − f(t))·A + f(t)·B        f(0) = 0, f(1) = 1
```

Three common choices (formulas are extra, beyond the slides; the names are from the slide's chart):

| Name | f(t) | Behaviour |
|---|---|---|
| Ease-in (quad) | t² | Starts slow, ends fast |
| Ease-out (quad) | 1 − (1 − t)² | Starts fast, ends slow |
| Ease-in-out (smoothstep) | 3t² − 2t³ | Slow, fast, slow |

```
 f(t) against t, both from 0 to 1

 linear             ease-in            ease-out           ease-in-out
1|        ╱        1|         │       1|    .──'         1|       .─'
 |      ╱           |        ╱         |  ╱               |      ╱
 |    ╱             |      ╱           | ╱                |    ╱
 |  ╱               |   .─'            |╱                 |  ╱
0|╱______          0|.─'_____         0|│______          0|.'______
  steady             slow start         slow end           slow at both ends
```

Worked example. A panel slides from x = 0 to x = 100 pixels in 1 second. Where is it at 0.4 s?

```
t = 0.4
linear:      f = 0.4                         x = 40
ease-in:     f = 0.4² = 0.16                 x = 16
ease-out:    f = 1 − 0.6² = 1 − 0.36 = 0.64  x = 64
smoothstep:  f = 3·0.16 − 2·0.064 = 0.352    x = 35.2
```

### 1.6 Practical notes (slides 12–13)

- Slide 12: "The lab notes show you one example of using key frames to make an animation." This is the treasure chest Animation Clip (Part 11).
- Slide 13: "In Unity, you can also use LeanTween for quick tweening". LeanTween is a free code library. One line starts an eased animation, for example `LeanTween.scale(obj, new Vector3(1.7f, 1.7f, 1.7f), 5f).setEase(LeanTweenType.easeOutBounce);`. "Tween" is short for in-between.

---

## Part 2 — Lerp, barycentric coordinates and the common theme (slides 14–21)

> **In plain words.** Lerp mixes two values, like mixing two paint colours. Barycentric coordinates do the same for three points inside a triangle. The "common theme" says that every technique later in the lecture ties a point to control points with weights. The exam asks for lerp almost every year.
>
> **Words in this part.** *lerp* = linear interpolation; a straight-line mix of two values. *t* = how far along, from 0 (start) to 1 (end). *P_A, P_B, P_C* = the start point, end point and third point. *P(t)* = the point you get for a given t. *weight* = a number saying how strongly one point counts. *control point* = a point you move by hand; others follow it. *barycentric coordinates* = three weights (u, v, w) that place a point in a triangle. *u, v, w* = the three weights; they add up to 1. *cross product* = a vector rule; in 2D it gives one number: a·d − b·c. *fragment* = a pixel-sized piece of a triangle during drawing. *UV* = a texture position on a surface. *Σ* (say 'sigma') = add up all the terms. *frame* = one still picture shown on screen.

### 2.1 Linear interpolation (lerp) ★★ (slide 14)

> **How to read this.** The formula P(t) = (1 − t)·P_A + t·P_B has four symbols. P_A is the start value and P_B is the end value. t is how far you have gone, from 0 to 1. P(t) is the answer. First find t (elapsed time ÷ total duration). Second, work out the two weights (1 − t) and t. Third, multiply the start by (1 − t) and the end by t. Fourth, add them. Do this for every component (x, y, z, or red, green, blue) separately. Test with t = 0: you must get the start.

Problem it solves: you know a start value and an end value and want the value part of the way between them.

```
P(t) = LERP(P_A, P_B, t) = (1 − t)·P_A + t·P_B          usually 0 ≤ t ≤ 1
```

Slide 14 draws a line from P_A to P_B with a cross at P(t). The distance from P_A to the cross is t of the whole line and the remaining distance to P_B is (1 − t).

```
 P_A ●────────────✕───────────────────────● P_B
     |<--- t ---->|<------- (1 − t) ------>|
                 P(t)
```

Reading the formula:

- t = 0 gives P_A. t = 1 gives P_B. t = 0.5 gives the midpoint.
- The two weights (1 − t) and t always add up to 1.
- The start point gets the weight (1 − t), not t. When t is small the point is near P_A, so P_A must have the big weight.
- Same thing written another way: P(t) = P_A + t·(P_B − P_A). Start at A and walk a fraction t of the way to B.

"Lerp is very commonly used." "The points are not necessarily positions, you can imagine it as a representation of other stuff (e.g. rotation, color)."

Worked example (position). P_A = (2, 1), P_B = (10, 5), t = 0.25.

```
P(0.25) = 0.75·(2, 1) + 0.25·(10, 5)
        = (1.5, 0.75) + (2.5, 1.25)
        = (4, 2)
```

Turning time into t. In a game you know the elapsed time, not t:

```
t = elapsed time ÷ total duration        (then keep t between 0 and 1)
```

Worked example (colour). A light fades from red (1, 0, 0) to blue (0, 0, 1) in 2 s. Colour at 0.5 s?

```
t = 0.5 ÷ 2 = 0.25
c = 0.75·(1, 0, 0) + 0.25·(0, 0, 1) = (0.75, 0, 0.25)
```

Lerp each component (R, G, B) separately. The exam version of this question is answered in "How this gets examined".

### 2.2 Two ways to animate with lerp (slides 15–16)

Way 1, change the weight (slide 15). "If we are at P0 and we want to take 10 steps to go to P1 …" compute P(0.1), P(0.2), …, P(0.9), P(1). "We can animate by moving along the line."

```
 P_A ●──✕───────────✕───────────✕──● P_B
       P(0.1)  ...  P(0.5)  ... P(0.9)
```

Way 2, move the control points (slide 16). Keep t fixed at 0.5 and move P_B. The midpoint P(0.5) follows. "We can also animate a point by moving the control points."

```
                              ○ P_B (before)
                     ·  ´     ┆
               ○ ·  ´         ┆  P_B is moved down
         ·  ´  ┆              ▼
 P_A ●─────────✕──────────────● P_B (after)
             P(0.5)

 the midpoint (○ before, ✕ after) moves only because P_B moved; t stays 0.5
```

Numbers: P_A = (0, 0), P_B = (10, 5) gives P(0.5) = (5, 2.5). Move P_B to (10, 1) and P(0.5) becomes (5, 0.5).

### 2.3 Barycentric coordinates ★ (slides 17–18)

> **How to read this.** P(u, v, w) = u·P_A + v·P_B + w·P_C is a weighted sum of three corner points. The weights u, v, w add up to 1. To find them for a point P, first draw lines from P to the three corners. Second, compute the area of each small triangle opposite a corner. Third, divide each area by the area of the whole triangle. The area of a triangle with corners P, Q, R is ½·|(Q − P) × (R − P)|, and for 2D points (a, b) × (c, d) = a·d − b·c. If u, v and w are all between 0 and 1, the point is inside the triangle.

Problem it solves: lerp places a point between two points. Barycentric coordinates place a point between three points, inside a triangle.

```
P(u, v, w) = u·P_A + v·P_B + w·P_C          where u + v + w = 1
```

"We can use weights, which is (u, v, w) here, to define a point."

Slide 18 joins P to the three corners. This cuts the triangle into three small triangles. Each weight is the area of the small triangle opposite its corner, divided by the whole area:

```
                 P_B
                 ╱│╲
               ╱  │  ╲              u = Area(P, P_B, P_C) ÷ Area(P_A, P_B, P_C)
             ╱ w  │    ╲            v = Area(P_A, P, P_C) ÷ Area(P_A, P_B, P_C)
           ╱     ╱P╲  u  ╲          w = Area(P_A, P_B, P) ÷ Area(P_A, P_B, P_C)
         ╱   ╱         ╲   ╲
       ╱ ╱       v        ╲  ╲      area of a triangle with corners P, Q, R:
 P_A ●─────────────────────────● P_C    ½·|(Q − P) × (R − P)|
```

The slide prints "u = Area(P, P_B, P_C) / Area(P_A, P_B, P_C) = ½|(P_B − P) × (P_C − P)|". The last expression is the area of the small triangle (the top of the fraction), not u itself. Divide by the area of the big triangle to get u.

Why the opposite triangle: when P slides toward P_A, the small triangle opposite P_A grows until it fills the whole triangle, so u grows to 1.

"The Barycentric coordinate is important for interpolating the fragments' information from the vertices." A fragment is a pixel-sized piece of a triangle during rasterisation. Its colour, UV, normal and depth are the weighted mix of the values at the three vertices, using (u, v, w). "We will talk more about Barycentric coordinate in the future" (rendering lecture).

Worked example. P_A = (0, 0), P_B = (4, 0), P_C = (0, 4), P = (1, 1). For 2D points the cross product gives one number: (a, b) × (c, d) = a·d − b·c.

```
Whole:    ½·|(4, 0) × (0, 4)|                 = ½·|16 − 0|  = 8
u (opp. A): ½·|(P_B − P) × (P_C − P)|
          = ½·|(3, −1) × (−1, 3)|             = ½·|9 − 1|   = 4     u = 4/8 = 0.5
v (opp. B): ½·|(P − P_A) × (P_C − P_A)|
          = ½·|(1, 1) × (0, 4)|               = ½·|4 − 0|   = 2     v = 2/8 = 0.25
w (opp. C): ½·|(P_B − P_A) × (P − P_A)|
          = ½·|(4, 0) × (1, 1)|               = ½·|4 − 0|   = 2     w = 2/8 = 0.25

Check: u + v + w = 1
       0.5·(0, 0) + 0.25·(4, 0) + 0.25·(0, 4) = (1, 1)   correct
```

If the corners are coloured red, green and blue, the fragment at P gets 0.5·red + 0.25·green + 0.25·blue = (0.5, 0.25, 0.25).

The point is inside the triangle exactly when u, v and w are all between 0 and 1.

### 2.4 Animating with barycentric coordinates (slide 19)

"Like previously, we can animate a point by moving the control points." Keep (u, v, w) fixed and move the corners. The slide shows a grey triangle, the same triangle with its corners moved (black), and the cross following it.

"The idea to convey here is that, weights can be used to associate a point with controlling points for animation."

### 2.5 The common theme in animation ★★ (slides 20–21)

"So, given a point (or points) we want to animate, how can we do so?"

1. "Calculate weights to establish a relationship"
2. "Use control points to animate said point(s)"
3. "Or, use the weights to animate"

Every technique in the rest of the lecture fits this pattern. This table is the fastest way to remember them together.

| Technique | Control points | Weights | What you change to animate |
|---|---|---|---|
| Lerp | P_A, P_B | (1 − t), t | t, or the end points |
| Barycentric | Triangle corners | u, v, w | The corners |
| Blend shape | Difference poses Dᵢ | Slider values wᵢ | The weights |
| Skeletal (LBS) | Joint transforms Bᵢ(t) | Skin weights wᵢ (fixed) | The joints |
| Bezier curve | P0 … Pn | Bernstein polynomials of t | t (move along it), or the control points (reshape it) |
| Grid / FFD | Grid or lattice points | Local coordinates of the vertex | The lattice points |
| Cage | Cage vertices | Cage coordinates (MVC, harmonic) | The cage vertices |

Memory hook: "**weights tie, control points move**".

---

## Part 3 — Animating a character: blend shapes (slides 22–28)

> **In plain words.** A blend shape stores a change to a mesh, such as a smile, as offsets from a neutral face. Sliders then decide how much of each change to add. Think of an equaliser with one slider per feature. The exam asks you to explain this and to use it for a character editor.
>
> **Words in this part.** *transformation matrix* = a table of numbers that moves, turns or resizes points. *homogeneous coordinate* = an extra 1 added to a point so a matrix can move it. *blend shape* = stored per-vertex offsets from the neutral mesh. *morph target, shape key* = other names for a blend shape. *mesh* = a 3D surface made of triangles. *vertex* = a corner point of a mesh. *N* = the neutral model. *Pᵢ* = pose number i, a sculpted version of the same mesh. *Dᵢ* = the difference pose Pᵢ − N; one offset per vertex. *M* = the final morphed mesh. *wᵢ* = the weight (slider value) of shape i. *Σ* (say 'sigma') = add up over all shapes. *k* = the number of blend shapes. *neutral model* = the mesh in its resting shape. *difference pose* = the list of changes from the neutral mesh.

### 3.1 Recap: one matrix moves the whole object (slide 23)

"Recall that we can use a so call transformation matrix to move a point or points in space."

```
A′ = T · A

[A′ B′ C′] = T · [A B C]

| A′x B′x C′x |       | Ax Bx Cx |
| A′y B′y C′y | = T · | Ay By Cy |
| A′z B′z C′z |       | Az Bz Cz |
|  1   1   1  |       | 1  1  1  |
```

The picture is a triangle ABC carried to A′B′C′ by T. Every vertex gets the same T, so the object moves as a whole (the 1 in the last row is the homogeneous coordinate). The slide's matrix has a small typo: the z-row entry for B is printed as B_x. A single matrix cannot make a face smile, because a smile moves a few vertices and leaves the rest alone. That is the job of blend shapes.

### 3.2 The blend shape formula ★★★ (slides 24–26)

> **How to read this.** M = N + Σ wᵢ·Dᵢ builds the final mesh. First, for each shape i, compute Dᵢ = Pᵢ − N, vertex by vertex. Second, multiply every offset of Dᵢ by the slider value wᵢ. Third, add all those scaled offsets to the neutral mesh N, vertex by vertex. A weight of 0 switches the shape off. A weight of 1 gives the full pose. The weights do not need to add up to 1. Vertices that a shape does not touch have offset 0, which lets different shapes work together.

"Instead of animating as a whole, we can create blend shapes to describe local/partial changes."

Problem it solves: change part of a mesh (mouth corners, eyebrows, belly size) smoothly and by any amount, without bones.

An artist sculpts the same mesh in several poses. One is the neutral model N. Each other pose Pᵢ (smiling, eyes closed, big nose …) is stored as its difference from the neutral model:

```
Dᵢ = Pᵢ − N                      (difference pose: one offset vector per vertex)

M = N + Σ (i = 1 to k) wᵢ·Dᵢ     (morphed result)
```

"where M is the morphed result, N is the neutral model, Dᵢ is the difference pose and Pᵢ is the pose". k is the number of blend shapes and wᵢ is the weight (slider value) of shape i.

The slide's picture, which is the one to draw in the exam:

```
      N                Pᵢ                 Dᵢ
   ._______.        ._______.         . _ _ _ .
  ╱  ^   ^  ╲      ╱  ^   ^  ╲       ╱         ╲      faint face:
 │     ┴     │    │     ┴     │     │           │     nothing moves here
 │   ─────   │    │  ╲_____╱  │     │  ↑     ↑  │     arrows only at the
  ╲_________╱      ╲_________╱       ╲ _ _ _ _ ╱      mouth corners
    neutral          smiling        difference vectors
      │                │                 ▲
      └──────────────►(−)────────────────┘        Dᵢ = Pᵢ − N
```

Reading the formula:

- wᵢ = 0: shape i is off. All weights 0 gives M = N.
- wᵢ = 1: shape i fully on. With only that shape, M = N + Dᵢ = Pᵢ.
- wᵢ = 0.5: half a smile.
- Animate by changing the weights over time, for example lerp w from 0 to 1 in 0.3 s.
- The weights do not have to add up to 1. Each one is an independent slider.

Slide 25 writes the model and a difference pose as arrays:

```
N  = [ N_A   N_B   N_C   N_D   … ]
Dᵢ = [ D_iA   0     0    D_iD  … ]
```

"Note that inside the array, they are vectors." Each entry belongs to one vertex (A, B, C, D …) and is a 3D vector. Every pose has the same vertices in the same order as N.

"Why are some of them 0s?" Slide 26 answers: "Because those vectors (points) are not used for that particular shape. Therefore, we can mix different shapes together."

In plain words: a smile moves only the vertices around the mouth. For every other vertex the pose equals the neutral model, so Pᵢ − N = 0 there. Because each shape only touches its own region, a smile and a raised eyebrow can be added without disturbing each other. Where two shapes do touch the same vertex, their offsets simply add.

Worked example. A mouth made of 4 vertices in 2D.

```
N  = [ (0, 0),  (1, 0),     (2, 0),     (3, 0) ]          flat mouth

P₁ = [ (0, 1),  (1, 0),     (2, 0),     (3, 1) ]          smile: corners up
D₁ = P₁ − N = [ (0, 1),  0,  0,  (0, 1) ]

P₂ = [ (0, 0),  (1, −0.5),  (2, −0.5),  (3, 0) ]          open: middle down
D₂ = P₂ − N = [ 0,  (0, −0.5),  (0, −0.5),  0 ]

Sliders: w₁ = 0.6, w₂ = 0.5

M = N + 0.6·D₁ + 0.5·D₂
vertex A: (0, 0) + 0.6·(0, 1)    + 0             = (0, 0.6)
vertex B: (1, 0) + 0             + 0.5·(0, −0.5) = (1, −0.25)
vertex C: (2, 0) + 0             + 0.5·(0, −0.5) = (2, −0.25)
vertex D: (3, 0) + 0.6·(0, 1)    + 0             = (3, 0.6)

M = [ (0, 0.6), (1, −0.25), (2, −0.25), (3, 0.6) ]        a 60 % smile with the mouth half open
```

### 3.3 Mixing shapes and the character editor ★★ (slides 27–28)

Slide 27: "Notice that the blend shape feature can work independently or together." The pictures are a Blender face with shape-key sliders: one slider changes the mouth, another the eyebrows, and they can be used alone or at the same time. A second pair shows an elf head reshaped by sliders.

Slide 28: "It may even be useful for character editor!" The pictures are the head-and-ears sliders of a life-simulation game's character creator and a green character with sliders labelled Face Shape 0 to 3.

This is the answer to "how can the user change a character's bodily and facial appearance" (2025-26 Q11c):

1. The artist makes a neutral body and face N, and one sculpted pose per feature: wider jaw, longer nose, bigger eyes, fatter belly, broader shoulders.
2. The game stores the difference poses Dᵢ = Pᵢ − N.
3. Each slider in the editor sets one weight wᵢ.
4. The game shows M = N + Σ wᵢ·Dᵢ, updated while the player drags.
5. Only the list of weights needs to be saved for each player's character.

### 3.4 Strengths and limits (extra, beyond the slides)

- Other names: morph targets, shape keys (Blender), BlendShapes (Unity).
- Good at: small local shape changes with no natural bone, such as facial expressions, lip-sync, muscle bulges and editor sliders.
- Weak at: large rotations. Each vertex moves in a straight line from N to Pᵢ, so an arm "bent" by a blend shape would shrink half-way. Each shape also stores an offset for every vertex, which costs memory.

---

## Part 4 — Skeletal deformation and skinning (slides 29–33)

> **In plain words.** For big moves such as walking, we put a skeleton of joints inside the mesh and move the joints. Every vertex follows the joints through weights. Think of a glove puppet: your hand moves, and the cloth follows. The exam asks you to read the skinning formula and to choose between a skeleton and blend shapes.
>
> **Words in this part.** *skeleton* = a tree of joints (bones) inside a mesh. *joint* = a point where bones meet and can turn. *T-pose* = standing with arms straight out; the rest pose. *hierarchy* = a tree where each joint has one parent. *parent, child* = a joint, and the joint attached below it. *local transformation L* = a joint's place and turn relative to its parent. *world transformation B* = a joint's place and turn in the whole scene. *skinning, binding* = working out how strongly each joint affects each vertex. *skin weight wᵢ* = how much a vertex follows joint i. *Linear Blend Skinning (LBS)* = a weighted average of where each joint would carry a vertex. *B⁻¹* = the inverse of B; it undoes the T-pose placement. *Bᵢ(t)* = joint i's world transformation at frame t. *rigging* = building the skeleton for a mesh. *weight painting* = colouring weights by hand, red for 1 and blue for 0. *voxel* = a small cube used to split a space into cells. *Mixamo* = a website with ready-made humanoid animations and auto-rigging. *candy-wrapper artefact* = a mesh losing volume when a joint twists strongly.

### 4.1 A skeleton controls the mesh (slide 29)

"We can use a skeleton to control a mesh." The animator moves a few joints. The thousands of mesh vertices follow.

"For humanoid, we usually prefer the mesh in T-pose, and apply the skeleton." The slide shows a wireframe character standing with arms straight out (front and back views), and a Blender view of a skeleton inside a body. (Extra: in T-pose the arms and legs are far apart, so it is clear which vertices belong to which bone.)

### 4.2 Hierarchical representation ★ (slide 30)

> **How to read this.** Each joint stores only L, its place and turn relative to its parent. The world transformation B of a joint is the product of the L matrices from the root down to it, for example B_arm = L_root · L_spine · L_arm. Read it from left to right: first the root places everything, then the spine, then the arm. If you turn a joint, its L changes, and every joint below it moves too, because that L is in their product.

"The skeleton is organized hierarchically." "The position and rotation of each joint depends on its parent."

The slide shows a biped skeleton with named joints: BipRoot at the hips, then BipSpine, BipSpine1, BipSpine2, BipSpine3, BipNeck, BipHead; from the upper spine BipLClavicle, BipLUpperArm, BipLForearm, BipLHand and the fingers; from the root BipLThigh, BipLCalf, BipLFoot, BipLToe; and the same on the right side.

```
BipRoot
 ├─ BipSpine ─ BipSpine1 ─ BipSpine2 ─ BipSpine3
 │                                      ├─ BipNeck ─ BipHead
 │                                      ├─ BipLClavicle ─ BipLUpperArm ─ BipLForearm ─ BipLHand ─ fingers
 │                                      └─ BipRClavicle ─ BipRUpperArm ─ …
 ├─ BipLThigh ─ BipLCalf ─ BipLFoot ─ BipLToe
 └─ BipRThigh ─ BipRCalf ─ BipRFoot ─ BipRToe
```

Each joint stores only a **local transformation** L: its position and rotation relative to its parent. The **world transformation** B of a joint is the product of all local transformations on the path from the root down to it:

```
B_BipLUpperArm = L_BipRoot · L_BipSpine · L_BipSpine1 · L_BipSpine2
                 · L_BipSpine3 · L_BipLClavicle · L_BipLUpperArm
```

"where B is the world transformation for a skeleton joint during T-pose, T is the local transformation for a skeleton joint". (The sentence says T but the formula uses L for the local transformation. The slide also misprints "Bip" as "Big" in two subscripts.)

Why this is useful: rotate one joint and everything below it follows, because its L appears in the product of every descendant.

Worked example (2D, 3 joints). Local transforms at rest: root = move by (0, 1), spine = move by (0, 0.5), arm = move by (0.3, 0).

```
Rest:   arm joint position = (0, 1) + (0, 0.5) + (0.3, 0) = (0.3, 1.5)

Now rotate the spine by 90° (2D rotation matrix [cos θ  −sin θ; sin θ  cos θ],
which turns (1, 0) into (0, 1)). The arm's own local transform is unchanged.

B_arm = L_root · L_spine · L_arm = T(0, 1) · T(0, 0.5)·R(90°) · T(0.3, 0)
arm joint position = (0, 1) + (0, 0.5) + R(90°)·(0.3, 0)
                   = (0, 1.5) + (0, 0.3) = (0, 1.8)
```

The arm moved although only the spine was rotated.

### 4.3 Linear Blend Skinning (LBS) ★★ (slide 31)

> **How to read this.** In p(t) = Σ wᵢ · Bᵢ(t) · Bᵢ⁻¹ · p, work from the right. p is the vertex in the T-pose. Bᵢ⁻¹ · p gives the vertex as seen from joint i; this never changes. Bᵢ(t) · (that) moves it to where joint i is now, so the result is where the vertex would be if glued to joint i. Do this for every joint i. Then multiply each result by the skin weight wᵢ and add them with Σ. In the T-pose, Bᵢ(t) = Bᵢ, so the vertex does not move.

"Each vertex of the mesh is affected by the joints of the skeleton differently." "This is determined by the skinned weights." "So, during animation, the deformed vertex can be computed by Linear Blend Skinning (LBS)":

```
p(t) = Σ (i = 0 to k−1)  wᵢ · Bᵢ(t) · Bᵢ⁻¹ · p
```

"where B(t) is the world transformation for a skeleton joint for frame t, B⁻¹ projects a point to the joint's local space, w is the weight of a joint on the vertex and there are K number of joints."

Read it from right to left, one term at a time:

| Term | What it is | What it does |
|---|---|---|
| p | The vertex position in the rest mesh (T-pose) | Starting point |
| Bᵢ⁻¹ | Inverse of joint i's world transformation in T-pose | Re-expresses the vertex relative to joint i: "where am I as seen from this bone". It never changes during the animation. |
| Bᵢ(t) | Joint i's world transformation in the current frame t | Carries that local position to where the bone is now. Bᵢ(t)·Bᵢ⁻¹·p is where the vertex would be if it were rigidly glued to joint i. |
| wᵢ | Skin weight of joint i on this vertex. (Extra, beyond the slides: the weights of one vertex add up to 1.) | How much the vertex listens to joint i |
| Σ | Sum over the k joints | Weighted average of the "glued" positions. That is why it is called linear blend. |

Check: in T-pose, Bᵢ(t) = Bᵢ, so Bᵢ(t)·Bᵢ⁻¹ is the identity and p(t) = p. The mesh is not deformed.

This is the common theme again: joints are the control points, skin weights tie each vertex to them, and the joints are what the animation moves.

Worked example (2D arm). Joint 0 is the shoulder at the origin. Joint 1 is the elbow at (2, 0). The vertex p = (3, 0) lies on the forearm near the elbow, with weights w₀ = 0.25 and w₁ = 0.75. The elbow bends by 90°; the shoulder does not move.

```
Joint 0:  B₀(t) = B₀, so B₀(t)·B₀⁻¹·p = p = (3, 0)

Joint 1:  B₁ = T(2, 0)                      (T-pose: sits at the elbow)
          B₁⁻¹·p = (3, 0) − (2, 0) = (1, 0)  (vertex is 1 unit along the forearm)
          B₁(t) = T(2, 0)·R(90°)             (same place, now rotated)
          R(90°)·(1, 0) = (0, 1)
          B₁(t)·B₁⁻¹·p = (2, 0) + (0, 1) = (2, 1)

p(t) = 0.25·(3, 0) + 0.75·(2, 1) = (0.75 + 1.5, 0 + 0.75) = (2.25, 0.75)
```

```
 before (T-pose)                          after (elbow bent 90°)

                                                   ▲ forearm now points up
                                            (2,1)  ○
                                                   │   ● p(t) = (2.25, 0.75)
 S───────────E──────p─────►                S───────E      ◌ (3,0)
(0,0)      (2,0)  (3,0)                  (0,0)   (2,0)

 ○ = where joint 1 alone would carry p        ◌ = where joint 0 alone would keep p
 ● = the blend: 25 % of ◌ plus 75 % of ○
```

A vertex with w₁ = 1 would land exactly at (2, 1). A vertex with weights 0.5 and 0.5 would land at (2.5, 0.5). Vertices near the joint get mixed weights so the skin bends smoothly instead of cracking.

The slide's pictures: a leg whose knee region is highlighted while the knee bends, and a cartoon character going from T-pose to a running pose in Blender.

(Extra, beyond the slides: because LBS averages positions in straight lines, a strongly twisted or bent joint loses volume. This is the "candy-wrapper" artefact.)

### 4.4 Skinning: where the weights come from ★ (slide 32)

- "Problem now is, where does the weight come from?"
- "Getting the skeletal weight for a mesh is called binding or more specifically skinning"
- "It can be done manually, or"
- "it can be automatically done via algorithm (e.g. geodesic voxel binding)"

Manual skinning is called weight painting. The slide shows Blender's "WEIGHT PAINT" mode: with one bone selected, the body is coloured from blue (weight 0) through green and yellow to red (weight 1). The slide's arrow says "This is called heatmap gradient". A second picture shows a jacket being turned into small cubes (voxels), weights being computed through the cubes, and the weights put back on the jacket: that is geodesic voxel binding.

Terms that get mixed up:

| Term | Meaning |
|---|---|
| Rigging | Building the skeleton for a mesh (the lab: Mixamo "helps you automatically rig a humanoid character") |
| Skinning / binding | Computing the weights between vertices and joints |
| Skeletal animation | Moving the joints over time; LBS then moves the mesh |

### 4.5 Animating humanoid characters (slide 33)

"Once you paired a skeleton with the mesh, you can animate the skeleton." The slide shows Mixamo's library of ready-made humanoid clips and a Blender scene with start, middle and end key frames. A clip stores joint transformations per key frame, not vertex positions, so one skeleton can play many clips.

### 4.6 Blend shape or skeleton? ★★

| | Blend shapes | Skeletal deformation |
|---|---|---|
| Stored data | Neutral mesh + one offset per vertex per shape | Skeleton + skin weights + joint transformations per key frame |
| Animated by | Changing weights wᵢ | Moving joints |
| Best for | Local, subtle shape change: facial expressions, lip-sync, character-editor sliders | Large jointed motion: walking, running, jumping, swinging a sword, a tail |
| Weak at | Rotation and large motion | Fine surface detail such as a face (it would need very many bones) |

Real characters use both: the skeleton for the body and blend shapes for the face.

---

## Part 5 — Choosing and mixing animations (slides 34–39)

> **In plain words.** A game has many clips such as idle, walk and run. A state machine decides which clip plays. A blend tree mixes clips by a number such as speed, and a layer with a mask plays a second clip on part of the body. The exam asks which tool fits which situation.
>
> **Words in this part.** *animation clip* = one stored animation, for example a walk cycle. *state machine* = boxes (states) joined by arrows (transitions) with conditions. *state* = one box that plays one clip or blend tree. *transition* = an arrow that moves from one state to another. *condition* = a test on an arrow, such as speed > 2.5. *parameter* = a number or flag the game sets, such as speed. *Blend Tree* = a Unity node that mixes clips by parameter values. *blending* = mixing two poses with lerp. *cross-fade* = blending from one clip to the next over time. *animation layer* = a second animation applied on top of the first. *mask, α* (say 'alpha') = per-joint number: 0 keeps the base, 1 takes the layer. *B_base, B_layer* = a joint's transformation from the base clip and from the layer. *in sync* = playing at matching moments, so feet do not slide. *Unreal* = a game engine with its own state machines.

### 5.1 Animation state machine ★ (slide 34)

"How can we tell which animation to play? We commonly use a state machine to organize the animations and transitions between them (and their condition)."

- A **state** holds one animation (or one blend tree).
- A **transition** is an arrow from one state to another.
- A **condition** on the arrow says when to take it. It tests a parameter such as speed or onGround.

The slide shows a flow chart (Start Animation → Idle State → "Is player moving along the ground?" → Movement State; "Is player moving upward?" → Upward State; "Is player moving downward?" → Falling State → "Has player landed?" → Landing State → back to Idle), an Unreal state machine (Entry → Idle ⇄ Movement, Idle → UpInitial → Fall → Land → Idle) and a Unity Animator (Entry → Idle ⇄ Running, both ⇄ Airborne).

```
            speed > 0.1                 speed > 2.5
  ┌──────┐ ───────────► ┌─────────┐ ───────────► ┌─────────┐
  │ Idle │              │ Walking │              │ Running │
  └──────┘ ◄─────────── └─────────┘ ◄─────────── └─────────┘
     ▲      speed < 0.1      │       speed < 2.5
     │ landed                │ jump and not on ground
  ┌─────────┐            ┌─────────┐
  │ Landing │ ◄───────── │ Falling │
  └─────────┘  on ground └─────────┘
```

(The speed conditions in this drawing are the ones used in the lab. The jump part is simplified.)

### 5.2 Blending animations and the Blend Tree ★ (slides 35–37)

"But how can we transition from one animation to another?" Slide 35 shows three separate clips: Walking, Left Strafe Walking, Running. Jumping straight from one clip to another makes the character pop. Slide 36 shows a "1D animation blend tree" video: one character going smoothly from a walk through a jog to a run.

Slide 37:

- "We render multiple animation in sync, and blend the result together."
- "For humanoid animation, we animate the skeletons (from different animation) and blend them together"
- "In Unity, this is called Blend Tree."

Blending is lerp applied to poses. For each joint:

```
pose_blended = (1 − a)·pose_A + a·pose_B
```

Two uses of the same formula:

| Use | Where a comes from |
|---|---|
| Cross-fade during a transition between two states | Time: a goes from 0 to 1 over the transition duration |
| Blend Tree | A game parameter such as speed or direction, every frame |

"In sync" matters: the clips are played at matching phases (left foot down at the same moment), otherwise the feet slide.

The slide's pictures: a Unity Blend Tree node with a "Direction" slider feeding RunLeft, Run and RunRight; a 2D blend tree inspector; and an annotated diagram of the 2D blend space with these labels: "Position (x, y) of current parameter values" (a red dot), "The circles around the nearby motions indicate the influence (weight) of those motions at the current parameter values", "Currently selected motion", and "The blue field around the selected motion indicates the influence (weight) of that motion for each point in the blending space". The axes are the ranges of the first and second parameters.

Worked example (1D blend tree, thresholds from the lab: idle at speed 0, walking at 2, running at 5). The character's speed is 3.

```
3 lies between walking (2) and running (5)
a = (3 − 2) ÷ (5 − 2) = 1/3
pose = 2/3 · walking pose + 1/3 · running pose
```

### 5.3 Animation layers and the mask formula ★ (slides 38–39)

> **How to read this.** B_blended(t) = (1 − α)·B_base(t) + α·B_layer(t) is a lerp for one joint. B_base is that joint's value from the main clip, and B_layer is its value from the second clip. α is the mask for that joint, from 0 to 1. First set α for each joint (legs 0, arms 1). Second, apply the formula joint by joint. Third, feed the result into the skinning formula in place of Bᵢ(t).

"Instead of blending the animation as a whole, you can also do so partially." "You use animation layer to blend partially."

Slide 38 shows a Unity avatar mask (a body outline with some parts switched on and others off), then a walking character plus a waving character giving a character that walks and waves at once.

Slide 39 recalls the LBS formula and then gives the blend:

```
p(t) = Σ (i = 0 to k−1)  wᵢ · Bᵢ(t) · Bᵢ⁻¹ · p

B_blended(t) = (1 − α)·B_base(t) + α·B_layer(t)        where α is the (layer) mask
```

(The slide's sentence introducing the second formula is left unfinished: it just says "The".)

How to read it:

- B_base(t) is a joint's transformation from the base animation (running).
- B_layer(t) is the same joint's transformation from the layer's animation (slashing).
- α is set per joint. α = 0: the joint follows the base. α = 1: the joint follows the layer. In between: a mix.
- The blended B goes into the LBS formula in place of Bᵢ(t).

Example: run and slash at the same time.

| Joints | α | Result |
|---|---|---|
| Spine, arms, head | 1 | Follow the slash animation |
| Hips, legs | 0 | Keep running |

For a single joint value: base = 20°, layer = 150°. With α = 1 the result is 150°. With α = 0.5 it is 0.5·20° + 0.5·150° = 85°. With α = 0 it stays 20°.

The picture on slide 39 (from Blender's manual) has three captions: "Base animation."; "With an override layer applied, all channels in the action reset to their setup values."; "Lower half of the body selected with the override layer masking only the selected joints. This makes the underlying animation of the arms reappear."

Do not confuse the three tools:

| Tool | Question it answers |
|---|---|
| State machine | Which animation plays now, and when does it change? |
| Blend Tree | How do I mix several whole-body clips by a parameter? |
| Layer + mask | How do I play a different animation on part of the body? |

---

## Part 6 — Bezier curves (slides 40–48)

> **In plain words.** A Bezier curve is a smooth curve shaped by a few control points. You choose how many points you give it: 2, 3 or 4. The exam asks you to pick the right equation and to compute a point on the curve.
>
> **Words in this part.** *Bezier curve* = a smooth curve defined by control points and a parameter t. *control point* = a point that shapes the curve; only the first and last lie on it. *B(t)* = the point on the curve at parameter t. *P0, P1, P2, P3* = the control points, numbered from the start. *linear, quadratic, cubic* = curves with 2, 3 and 4 control points. *order n* = the degree of the curve; it has n + 1 control points. *Bernstein basis polynomial* = the weight of one control point at parameter t. *b_i,n(t)* = the Bernstein weight of control point i for order n. *C(n, k)* = the binomial coefficient; how many ways to choose k from n. *n!* = n factorial; 1·2·3·…·n. *de Casteljau algorithm* = lerp neighbouring points again and again until one remains. *Pascal's triangle* = a triangle of numbers (1 3 3 1) that gives the cubic's multipliers. *derivative* = a rate of change; here, the velocity. *Σ* (say 'sigma') = add up over all control points.

### 6.1 What curves are for (slides 41–43)

Slide 41 shows three uses: a roller-coaster track laid out as curves, homing missiles flying along curved paths, and an animation tool ("curveboard") in which curves control how a character's values change over time. So curves model **paths** (roads, tracks, missiles, cameras, moving platforms) and **timing** (how a value changes with time).

Slide 42, "Curves that you have seen in math class": y = ax + b, y = ax² + bx + c, y = ax³ + bx² + cx + d. "They are curves, but may not be particularly useful for animation or curve modeling." (Extra: with y as a function of x the curve can never turn back or go straight up, and the numbers a, b, c tell a designer nothing about the shape.)

Slide 43, lerp again: "Remember that lerp helps us to go from one point to another linearly. We can use two line or more to make it turn. But of course, this is not good enough." The picture is three straight pieces with sharp corners.

### 6.2 The idea and the three formulas ★★★ (slides 44–45)

> **How to read this.** First count the control points: 2 is linear, 3 is quadratic, 4 is cubic. Second, write the weights for your t. In the quadratic they are (1 − t)², 2(1 − t)t and t². In the cubic they are (1 − t)³, 3(1 − t)²t, 3(1 − t)t² and t³. Third, multiply each weight by its control point, one coordinate at a time. Fourth, add the results. The weights always add up to 1. The numbers 1 2 1 and 1 3 3 1 in front come from Pascal's triangle. B(t) is a position, so do not pick a formula with differences like (P1 − P0): that one is a velocity.

"The idea of Bezier curve is to use control points to generate a curve." "Bézier curve can have any number of control points." "The sample point at time t of a Bezier curve is B(t)."

t runs from 0 (start of the curve) to 1 (end). Each value of t gives one point B(t).

```
Linear (2 control points):
    B(t) = P0 + t·(P1 − P0) = (1 − t)·P0 + t·P1

Quadratic (3 control points):
    B(t) = (1 − t)²·P0 + 2(1 − t)t·P1 + t²·P2
    rewritten:  B(t) = P1 + (1 − t)²·(P0 − P1) + t²·(P2 − P1)

Cubic (4 control points):
    B(t) = (1 − t)³·P0 + 3(1 − t)²t·P1 + 3(1 − t)t²·P2 + t³·P3

Quartic (5 control points): "Getting complicated…"

all with 0 ≤ t ≤ 1
```

The linear Bezier curve is exactly lerp.

```
 Quadratic                         Cubic

        P1                          P1 ●─ ─ ─ ─ ─ ─● P2
        ●                             ╱              ╲
      ╱   ╲                          ╱   .─''''─.     ╲
     ╱ .─'─.╲                       ╱ .'          '.   ╲
    ╱.'     '.╲                    ╱.'              '.  ╲
 P0 ●         ● P2              P0 ●                  ● P3
```

Facts to know:

- The curve starts at the first control point and ends at the last. It does **not** pass through the middle control points. They pull the curve toward themselves.
- It leaves P0 heading toward P1 and arrives at the last point coming from the second-last one.
- At every t the weights add up to 1.
- Choosing the formula: count the control points. 2 → linear, 3 → quadratic, 4 → cubic. The numbers in front (1 1, 1 2 1, 1 3 3 1) are the rows of Pascal's triangle, and the powers of (1 − t) fall while the powers of t rise.

Weights of the cubic at common values of t:

| t | (1 − t)³ | 3(1 − t)²t | 3(1 − t)t² | t³ |
|---|---|---|---|---|
| 0.25 | 0.421875 | 0.421875 | 0.140625 | 0.015625 |
| 0.5 | 0.125 | 0.375 | 0.375 | 0.125 |
| 0.75 | 0.015625 | 0.140625 | 0.421875 | 0.421875 |

Worked example (quadratic). P0 = (0, 0), P1 = (2, 4), P2 = (4, 0).

```
t = 0.5:   weights 0.25, 0.5, 0.25
           B = 0.25·(0, 0) + 0.5·(2, 4) + 0.25·(4, 0) = (1 + 1, 2 + 0) = (2, 2)

t = 0.25:  weights 0.75² = 0.5625,  2·0.75·0.25 = 0.375,  0.25² = 0.0625
           B = 0.5625·(0, 0) + 0.375·(2, 4) + 0.0625·(4, 0)
             = (0.75 + 0.25, 1.5 + 0) = (1, 1.5)
```

The top of the curve is at (2, 2), only half as high as the control point (2, 4).

### 6.3 Bernstein form ★ (slide 46)

> **How to read this.** This one formula covers every order n. B(t) = Σ b_i,n(t)·Pᵢ adds up all n + 1 control points Pᵢ, each times its weight. The weight is b_i,n(t) = C(n, i)·(1 − t)^(n−i)·t^i. For each i from 0 to n: first compute the coefficient C(n, i) = n! ÷ (i!·(n − i)!). Second, raise (1 − t) to the power n − i. Third, raise t to the power i. Fourth, multiply the three. For n = 3 the four weights are (1 − t)³, 3(1 − t)²t, 3(1 − t)t² and t³.

One formula that covers every order.

- "Bézier curve can have any number of control points (any above 2, of course)" (the minimum is 2, the linear case).
- "A Bézier curve with order n has n + 1 control points (e.g. n = 3 means cubic)".

```
B(t) = Σ (i = 0 to n)  b_i,n(t) · Pᵢ

b_i,n(t) = C(n, i) · (1 − t)^(n−i) · t^i          Bernstein basis polynomial

C(n, k) = n! ÷ ( k! · (n − k)! )                   binomial coefficient
```

b_i,n(t) is the weight of control point i. Worked example for n = 3:

```
i = 0:  C(3,0) = 1   b = (1 − t)³
i = 1:  C(3,1) = 3   b = 3(1 − t)²t
i = 2:  C(3,2) = 3   b = 3(1 − t)t²
i = 3:  C(3,3) = 1   b = t³
```

These are the four weights of the cubic formula. They sum to ((1 − t) + t)³ = 1.

### 6.4 de Casteljau algorithm ★★ (slide 47)

> **How to read this.** This method needs only lerp. First, lerp every pair of neighbouring control points using the same t: (1 − t)·first + t·second. You now have one point fewer. Second, repeat on the new list. Third, stop when one point is left. That point is B(t). With 4 control points you do 3, then 2, then 1 lerps. The slide names the points P5 to P9 and BZ; they are the new points made at each level.

"de Casteljau Algorithm is a recursive method that can easily show how a Bézier curve is constructed." "You can use it as a basis of implementing a program for Bézier curve that handle arbitrary number of control points."

The method: lerp every pair of neighbouring control points with the same t. That gives one point fewer. Repeat until one point is left. That point is B(t).

The slide labels the four control points P1 to P4 and writes:

```
P5 = (1 − t)P1 + tP2        P8 = (1 − t)P5 + tP6
P6 = (1 − t)P2 + tP3        P9 = (1 − t)P6 + tP7        BZ = (1 − t)P8 + tP9
P7 = (1 − t)P3 + tP4
```

Numeric walk-through. P0 = (0, 0), P1 = (0, 4), P2 = (4, 4), P3 = (4, 0), t = 0.25. Each lerp is 0.75·first + 0.25·second.

```
Level 1 (3 lerps on the control points):
  Q0 = lerp(P0, P1) = 0.75·(0, 0) + 0.25·(0, 4) = (0, 1)
  Q1 = lerp(P1, P2) = 0.75·(0, 4) + 0.25·(4, 4) = (1, 4)
  Q2 = lerp(P2, P3) = 0.75·(4, 4) + 0.25·(4, 0) = (4, 3)

Level 2 (2 lerps):
  R0 = lerp(Q0, Q1) = 0.75·(0, 1) + 0.25·(1, 4) = (0.25, 1.75)
  R1 = lerp(Q1, Q2) = 0.75·(1, 4) + 0.25·(4, 3) = (1.75, 3.75)

Level 3 (1 lerp):
  B(0.25) = lerp(R0, R1) = 0.75·(0.25, 1.75) + 0.25·(1.75, 3.75) = (0.625, 2.25)

Check with the cubic formula:
  x = 0.421875·0 + 0.421875·0 + 0.140625·4 + 0.015625·4 = 0.625
  y = 0.421875·0 + 0.421875·4 + 0.140625·4 + 0.015625·0 = 2.25
```

```
 y
 4 | P1 ●─────○─Q1──────────────● P2
   |    │    ·    ◆·R1·         │          ● control points
   |    │   ··  ::     ·······  │          ○ level 1: Q0, Q1, Q2 are 25 % along
 3 |    │   ·  ::             ··○ Q2          P0P1, P1P2, P2P3
   |    │  ·· :                 │          ◆ level 2: R0, R1 are 25 % along
   |    │  ·✕:B(0.25)           │             Q0Q1 and Q1Q2 (dotted lines)
 2 |    │ ·::                   │          ✕ level 3: B is 25 % along R0R1
   |    │·◆ R0                  │             (the line of colons)
   |    │·                      │
 1 | Q0 ○                       │
   |    │                       │
   |    │                       │
 0 | P0 ●                       ● P3
   +----0-----1-----2-----3-----4--- x
```

Why it equals the formula: expand two levels for three points.
(1 − t)·[(1 − t)P0 + tP1] + t·[(1 − t)P1 + tP2] = (1 − t)²P0 + 2(1 − t)tP1 + t²P2.

Pseudo-code for any number of control points:

```
function Bezier(points, t):
    while points has more than 1 element:
        next = empty list
        for i from 0 to length(points) − 2:
            next.add( (1 − t)·points[i] + t·points[i+1] )
        points = next
    return points[0]
```

### 6.5 Matrix form of the cubic ★ (slide 48)

> **How to read this.** The row [1 t t² t³] holds powers of t. The 4×4 table of numbers is fixed. The column on the right holds the control points P0 to P3. First multiply the row by the table, column by column. This gives the four weights of the cubic, for example 1 − 3t + 3t² − t³ = (1 − t)³ for P0. Second, multiply each weight by its control point and add. The answer is the same as the normal cubic formula.

```
                          |  1   0   0   0 |   | P0 |
B(t) = [ 1  t  t²  t³ ] · | −3   3   0   0 | · | P1 |
                          |  3  −6   3   0 |   | P2 |
                          | −1   3  −3   1 |   | P3 |
```

"which is equivalent to the form we have seen before". Multiply the row of powers by the matrix, column by column, to see it:

```
weight of P0:  1 − 3t + 3t² − t³ = (1 − t)³
weight of P1:  3t − 6t² + 3t³    = 3(1 − t)²t
weight of P2:  3t² − 3t³         = 3(1 − t)t²
weight of P3:  t³
```

Numeric check at t = 0.25, where [1 t t² t³] = [1, 0.25, 0.0625, 0.015625]:

```
P0:  1 − 0.75 + 0.1875 − 0.015625 = 0.421875
P1:  0.75 − 0.375 + 0.046875     = 0.421875
P2:  0.1875 − 0.046875           = 0.140625
P3:  0.015625
```

The same weights as before. (Extra: the matrix form is handy because Hermite splines and B-splines use the same layout with a different matrix.)

---

## Part 7 — Splines, tangents and continuity (slides 49–57)

> **In plain words.** One curve with many control points is hard to control, so a long road is made from several cubic Bezier curves joined end to end. This part also shows how smooth each join is, and two other kinds of spline. The exam asks for C0, G1 and C1 and for reasons against one huge curve.
>
> **Words in this part.** *spline* = several curve pieces joined into one long curve. *segment* = one piece of a spline. *anchor* = a point on the curve where two pieces meet. *handle* = a middle control point that sets the direction at an anchor. *global influence* = a point that changes the whole curve when moved. *local control* = a point that changes only a short part of the curve. *derivative B′(t)* = the rate of change; here, the velocity. *velocity* = the direction and speed of the moving point. *tangent* = the velocity scaled to length 1; a pure direction. *normalise* = scale a vector so its length is 1. *C0, G1, C1* = joins matching in position; direction; direction and speed. *broken, aligned, mirrored* = handles that are free; on one line; on one line with equal length. *continuity* = how smoothly two curve pieces join. *Hermite spline* = a cubic defined by two end points and their velocities. *B-spline* = a spline where each point affects only a short part. *Pᵢ, Qᵢ* = control points of the first and second segment. *k* = a positive number that scales a handle. *Freya Holmér* = the author of a recommended video about spline continuity.

### 7.1 Why not one huge Bezier curve? ★★ (slide 49)

"We can make a complex Bezier curve with many control points. Is it a good idea?" The slide shows a web tool with about 14 control points driving one curve. The slide's two reasons against it:

1. "Every control point has global influence (Bad!)". Each Bernstein weight is non-zero for every t strictly between 0 and 1. So moving one control point changes the whole curve. You cannot fix one bend of a road without disturbing all the others.
2. "Rising computational complexity, many lerps (Bad!)". de Casteljau on n + 1 points needs n + (n − 1) + … + 1 = n(n + 1)/2 lerps per sample. 4 points: 6 lerps. 14 points: 91 lerps.

### 7.2 Bezier spline ★★ (slide 50)

"We can create a spline with multiple Bezier curves." "How can you construct the following spline?" The picture is a closed pink loop with 4 blue points on the curve and 8 green points off it. Slide 51 numbers them P0 to P11.

Answer: four cubic Bezier curves, each sharing its end point with the start of the next.

```
segment 1: P0  P1  P2  P3
segment 2: P3  P4  P5  P6
segment 3: P6  P7  P8  P9
segment 4: P9  P10 P11 P0      (closes the loop)
```

- Blue points (P0, P3, P6, P9) are **anchors**: the curve passes through them.
- Green points are **handles**: the two middle control points of each segment. Each anchor has one handle on each side.
- An open spline of m cubic segments needs 3m + 1 control points. A closed loop needs 3m.
- Each control point affects at most the two segments it belongs to. This gives local control and keeps every piece cheap (6 lerps).

To sample the whole spline with one parameter u from 0 to m: segment number = whole part of u, local t = fractional part of u.

### 7.3 Tangent and derivative (velocity) ★★ (slides 51–52)

> **How to read this.** B′(t) is the velocity of the point on the curve. For the quadratic, B′(t) = 2(1 − t)·(P1 − P0) + 2t·(P2 − P1). For the cubic, B′(t) = 3(1 − t)²·(P1 − P0) + 6(1 − t)t·(P2 − P1) + 3t²·(P3 − P2). Each bracket (P1 − P0) is the step from one control point to the next. First compute those steps. Second, multiply each by its weight for your t. Third, add them. To get the tangent, fourth, divide the result by its length |B′|. At t = 0 the cubic velocity is 3(P1 − P0). At t = 1 it is 3(P3 − P2).

"We can visualize the tangent (velocity) of Bezier curves." "It is crucial in designing Bezier spline." The left picture on slide 51 is a curve with a green arrow at many points, each arrow showing the velocity there.

"More formally, the tangent can be computed with the derivative."

```
Quadratic:  B′(t) = 2(1 − t)·(P1 − P0) + 2t·(P2 − P1)

Cubic:      B′(t) = 3(1 − t)²·(P1 − P0) + 6(1 − t)t·(P2 − P1) + 3t²·(P3 − P2)
```

"Note that tangent is simply the normalized velocity."

- B′(t) is the **velocity**: the direction in which the point moves as t grows, and how fast.
- tangent = B′(t) ÷ |B′(t)|, a direction of length 1.
- B(t) gives a position. B′(t) gives a direction. The exam prints both kinds in one list and you must pick the right one.

At the ends the formulas become very simple, and the slide marks these on its pictures:

| | Start (t = 0) | End (t = 1) |
|---|---|---|
| Quadratic | v = 2(P1 − P0) | v = 2(P2 − P1) |
| Cubic | v = 3(P1 − P0) | v = 3(P3 − P2) |

So the handle next to an anchor sets the direction and speed there.

Worked example. Cubic with P0 = (0, 0), P1 = (0, 4), P2 = (4, 4), P3 = (4, 0) at t = 0.25.

```
P1 − P0 = (0, 4)     P2 − P1 = (4, 0)     P3 − P2 = (0, −4)

B′(0.25) = 3·0.75²·(0, 4) + 6·0.75·0.25·(4, 0) + 3·0.25²·(0, −4)
         = 1.6875·(0, 4) + 1.125·(4, 0) + 0.1875·(0, −4)
         = (0, 6.75) + (4.5, 0) + (0, −0.75)
         = (4.5, 6)

|B′| = √(4.5² + 6²) = √56.25 = 7.5
tangent = (4.5, 6) ÷ 7.5 = (0.6, 0.8)
```

(Extra: this equals 3·(R1 − R0) from the de Casteljau walk-through, 3·(1.5, 2) = (4.5, 6). The last line drawn by de Casteljau points along the tangent.)

The right picture on slide 51 uses the end values at a joint of the loop:

```
v0 = 3(P1 − P0)                       velocity leaving P0
v1 = 3(P6 − P5)                       velocity arriving at P6 (end of segment 2)
v2 = 3(P7 − P6)                       velocity leaving P6 (start of segment 3)
"Because they are mirrored, v1 = v2"
```

If the handles P5 and P7 are mirror images of each other through the anchor P6, then P6 − P5 = P7 − P6, the two velocities are equal, and the point crosses the joint without any jump in direction or speed.

### 7.4 Broken, aligned, mirrored: C0, G1, C1 ★★ (slide 53)

> **How to read this.** Segment A has control points P0 to P3 and segment B has Q0 to Q3. The shared anchor is P3 = Q0. For C0 (broken) nothing else is required. For G1 (aligned), the first handle of B, Q1 − Q0, must be k times (P3 − P2) with k > 0: same direction, any length. For C1 (mirrored), the handle must have the same length too, so Q1 = 2·P3 − P2. First set Q0 = P3. Second, choose Q1 by the rule for the joint you want. Every C1 joint is also G1 and C0.

"There are three common configurations when connecting the Bezier curves to a spline. They will result in different properties."

```
     Broken (C0)                Aligned (G1)               Mirrored (C1)

      h1                        h1                         h1
        ╲                         ╲                          ╲
         ╲                         ╲                          ╲
 ~~~~~~~~~●~~~~~~~~~       ~~~~~~~~~●~~~~~~~~~        ~~~~~~~~~●~~~~~~~~~
          │                          ╲                          ╲
          │                           ╲                          ╲
          h2                           ╲                          h2
                                        h2

 h1 and h2 point in          one straight line,          one straight line,
 unrelated directions        different lengths           equal lengths

 ● = anchor (shared end point of two segments)     h1, h2 = its two handles     ~ = the curve
```

| Configuration | Handles at the anchor | Continuity | What matches at the joint | Result |
|---|---|---|---|---|
| Broken | Independent | C0 | Position only | A sharp corner is possible |
| Aligned | On one straight line through the anchor, lengths may differ | G1 | Position and tangent direction | Smooth shape, but the speed jumps |
| Mirrored | On one straight line, equal length, opposite sides | C1 | Position and velocity (direction and speed) | Smooth shape and smooth motion |

In formulas, for segment A (control points P0 … P3) followed by segment B (Q0 … Q3):

```
C0:  Q0 = P3
G1:  Q0 = P3  and  (Q1 − Q0) = k·(P3 − P2) for some k > 0
C1:  Q0 = P3  and  (Q1 − Q0) = (P3 − P2),  that is  Q1 = 2·P3 − P2
```

C means continuity of the parametric curve (derivatives match). G means geometric continuity (only the shape is smooth). Every C1 joint is also G1, and every G1 joint is also C0. (Extra: C2 would also match acceleration. The slide's reference list marks Freya Holmér's video "The Continuity of Splines" as "Must watch!".)

Worked example. Segment A ends with P2 = (3, 2), P3 = (4, 0).

```
Mirrored (C1):  Q1 = 2·(4, 0) − (3, 2) = (5, −2)
Aligned (G1):   Q1 = P3 + k·(P3 − P2), e.g. k = 0.5:  (4, 0) + 0.5·(1, −2) = (4.5, −1)
Broken (C0):    Q1 = anything, e.g. (4, 3)
```

Memory hook: "**B**roken = **b**arely joined (C0). **A**ligned = same **a**ngle (G1). **M**irrored = same **m**otion (C1)."

### 7.5 Why cubic rather than quadratic? ★★ (slide 54)

- "Often, we use cubic Bezier curves to form the Bezier spline"
- "If we can use multiple of Bezier curve to create a spline, why not use the quadratic Bezier curves?"
- "Quadratic Bezier curves are too 'pointy'"

The picture puts a quadratic arch (one control point at the top, like a tent) beside a cubic arch (two control points, like a table). The cubic arch is rounder.

The reason behind "pointy" (extra, beyond the slides): a quadratic has one middle control point, and that single point fixes the direction at both ends. A cubic has two middle control points, one handle for each end. So with a cubic you can set the start direction and the end direction independently, make S-shapes, and choose broken, aligned or mirrored at every joint. It is the lowest order that allows this, so it is also cheap.

### 7.6 Hermite spline ★ (slide 55)

> **How to read this.** A Hermite piece is defined by P0 (start point), v0 (start velocity), P1 (end point) and v1 (end velocity). In this formula P1 is the end point, not a handle. First compute the four weights for your t: 1 − 3t² + 2t³, t − 2t² + t³, 3t² − 2t³ and −t² + t³. Second, multiply them by P0, v0, P1 and v1. Third, add. Neighbouring pieces that share the point and the velocity join with C1 automatically. The matching Bezier handles are P0 + v0/3 and P1 − v1/3.

"Bezier curves requires additional step to ensure C1 continuity." (You must keep the handles mirrored.) "Hermite spline is a convenient alternative."

A Hermite segment is defined by its two end points and the velocity at each of them: P0, v0, P1, v1. There are no handles.

```
                          |  1   0   0   0 |   | P0 |
B(t) = [ 1  t  t²  t³ ] · |  0   1   0   0 | · | v0 |
                          | −3  −2   3  −1 |   | P1 |
                          |  2   1  −2   1 |   | v1 |

expanded:
B(t) = (1 − 3t² + 2t³)·P0 + (t − 2t² + t³)·v0 + (3t² − 2t³)·P1 + (−t² + t³)·v1
```

```
        v1
         ↖
           ● P1
          ╱
        ╱            the curve leaves P0 with velocity v0
 P0 ●─'              and arrives at P1 with velocity v1
      ↘
        v0
```

Careful: here P1 is the **end point**, not a handle.

Why convenient: neighbouring segments share the point and its velocity, so the spline is C1 automatically.

Link to Bezier: v0 = 3(P1ᵇ − P0ᵇ) and v1 = 3(P3ᵇ − P2ᵇ). So the Bezier handles are P0 + v0/3 and P1 − v1/3.

Worked example. P0 = (0, 0), P1 = (4, 0), v0 = (0, 12), v1 = (0, −12), t = 0.5.

```
weights: 1 − 0.75 + 0.25 = 0.5     0.5 − 0.5 + 0.125 = 0.125
         0.75 − 0.25 = 0.5         −0.25 + 0.125 = −0.125

B(0.5) = 0.5·(0, 0) + 0.125·(0, 12) + 0.5·(4, 0) − 0.125·(0, −12)
       = (0, 0) + (0, 1.5) + (2, 0) + (0, 1.5) = (2, 3)
```

The matching Bezier handles are (0, 0) + (0, 12)/3 = (0, 4) and (4, 0) − (0, −12)/3 = (4, 4): the same curve as in 6.4, whose point at t = 0.5 is also (2, 3).

### 7.7 B-spline ★ (slide 56)

"Kind of like Bezier curve, but provide localized control."

```
                          |  1   4   1   0 |   | P0 |
B(t) = [ 1  t  t²  t³ ] · | −3   0   3   0 | · | P1 |
                          |  3  −6   3   0 |   | P2 |
                          | −1   3  −3   1 |   | P3 |
```

(Extra, beyond the slides: the standard uniform cubic B-spline has a factor 1/6 in front of this matrix. The slide leaves it out. Without it the weights add up to 6 instead of 1.)

The slide's picture: five control points joined by a zig-zag polygon, and two short curve pieces (green, then red) that follow the polygon loosely without touching the control points.

- Each piece uses 4 neighbouring control points: piece 1 uses P0–P3, piece 2 uses P1–P4, and so on (a sliding window).
- Moving one control point changes only the few pieces that use it: local control.
- The curve generally passes through **none** of the control points, not even the first and last of a piece.
- (Extra: the pieces join smoothly on their own, with C2 continuity.)

Worked example with the 1/6 factor. At t = 0 the weights are (1, 4, 1, 0)/6 and at t = 1 they are (0, 1, 4, 1)/6. For P0 = (0, 0), P1 = (0, 4), P2 = (4, 4), P3 = (4, 0):

```
B(0) = (P0 + 4·P1 + P2)/6 = (0 + 0 + 4, 0 + 16 + 4)/6 = (0.667, 3.333)
B(1) = (P1 + 4·P2 + P3)/6 = (0 + 16 + 4, 4 + 16 + 0)/6 = (3.333, 3.333)
```

The piece only covers the stretch near P1 and P2.

| | Bezier spline | Hermite spline | B-spline |
|---|---|---|---|
| Defined by | End points + 2 handles per segment | End points + velocity at each | A row of control points, 4 per piece |
| Passes through | The anchors | The end points | Usually none |
| Smooth joints | Only if you align or mirror the handles | C1 by construction | Automatic |
| Control | Local to a segment | Local | Local |

### 7.8 Curves in the engines (slide 57)

The slide shows Unity's ProBuilder "Bezier Shape" tool and a free Asset Store package "Bezier Path Creator". "Unreal already provides an in-engine spline API."

---

## Part 8 — Using a curve: length, constant speed, direction (slides 58–59)

> **In plain words.** A curve has no easy length formula, so we measure it by joining sample points with short straight lines. The same table lets an object move at constant speed. A tiny step in t also gives the direction of the curve. The exam uses these for the car and road questions.
>
> **Words in this part.** *sample* = compute one point on the curve for one value of t. *arc length* = the length measured along the curve. *numerical approximation* = a close answer found by many small calculations. *arc-length table* = a list of t values with the total distance at each. *s* = the distance travelled along the curve. *N* = the number of pieces used to measure the curve. *f* = the fraction of the way through one table row. *ε* (say 'epsilon') = a tiny step in t, such as 0.001. *d* = the small vector B(t + ε) − B(t). *normalise* = scale a vector so its length is 1. *constant speed* = covering the same distance every second. *cross product* = a rule that gives a vector at right angles to two others. *up vector* = the direction pointing up, (0, 1, 0).

### 8.1 Length of a curve by sampling ★★ (slide 58)

"To get the length of a Bezier curve, we need to numerically approximate it":

1. "Sample a reasonable number of points on the curve"
2. "Compute the distances between the sampled points"
3. "The sum of distance is the approximated length of the curve"

There is no simple exact formula for the length of a Bezier curve, so it is replaced by a chain of short straight lines.

```
        ●──●──●
     ●╱         ╲●              sample B(0), B(1/N), B(2/N), …, B(1)
   ●╱             ╲●            length ≈ sum of the straight pieces
  ●                 ●
 P0                 P3
```

Worked example. Quadratic with P0 = (0, 0), P1 = (4, 0), P2 = (4, 4). Then B(t) = 2(1 − t)t·(4, 0) + t²·(4, 4) = (8t − 4t², 4t²). Use N = 4 pieces.

| i | t | B(t) | Distance from previous sample | Total distance s |
|---|---|---|---|---|
| 0 | 0 | (0, 0) | – | 0 |
| 1 | 0.25 | (1.75, 0.25) | √(1.75² + 0.25²) = 1.7678 | 1.7678 |
| 2 | 0.5 | (3, 1) | √(1.25² + 0.75²) = 1.4577 | 3.2255 |
| 3 | 0.75 | (3.75, 2.25) | √(0.75² + 1.25²) = 1.4577 | 4.6832 |
| 4 | 1 | (4, 4) | √(0.25² + 1.75²) = 1.7678 | 6.4510 |

Length ≈ 6.451. With 16 pieces the sum is 6.490 and with 100 pieces 6.493. More samples give a better answer, and the estimate always comes out slightly short because straight pieces cut the corners.

The slide's two follow-up questions:

- "How to compute the length of a Bezier spline?" Do the same for every segment and add the results.
- "How to animate a character walking on this curve?" See 8.2.

### 8.2 Moving at constant speed: the arc-length table ★★★

> **How to read this.** Equal steps in t are not equal steps in distance, so we turn distance into t with the table. First, build a table: for each t_i = i/N, store the total distance s_i from the start. Second, compute the distance travelled: s = speed × time. Third, find the row where s_i ≤ s < s_(i+1). Fourth, compute the fraction in that row: f = (s − s_i) ÷ (s_(i+1) − s_i). Fifth, find t = t_i + f·(t_(i+1) − t_i). Sixth, the position is B(t). Do not use t = s ÷ length; that is the wrong shortcut.

The trap: equal steps in t are not equal steps in distance. In the table above, t going from 0 to 0.25 covers 1.7678 units but t going from 0.25 to 0.5 covers only 1.4577. The speed |B′(t)| of this curve is 8 at t = 0, about 5.66 at t = 0.5 and 8 again at t = 1. If you feed t = time ÷ duration straight into B(t), the object rushes at the ends and crawls in the middle.

The fix is the table from 8.1, read backwards: from distance to t.

```
1. Build the table: for t_i = i/N store the total distance s_i from the start.
2. Distance the object has travelled:  s = speed × time.
   (If s ≥ total length it has reached the end.)
3. Find the row where  s_i ≤ s < s_(i+1).
4. Fraction inside that row:  f = (s − s_i) ÷ (s_(i+1) − s_i).
   Lerp t:  t = t_i + f·(t_(i+1) − t_i).
5. Position = B(t).   Facing direction: 8.3.
```

Worked example. Same curve and table. Speed 2 units/s, time 1.2 s.

```
s = 2 × 1.2 = 2.4
Row: 1.7678 ≤ 2.4 < 3.2255, so between t = 0.25 and t = 0.5
f = (2.4 − 1.7678) ÷ (3.2255 − 1.7678) = 0.6322 ÷ 1.4577 = 0.4337
t = 0.25 + 0.4337 × 0.25 = 0.3584
B(0.3584) = (8·0.3584 − 4·0.3584², 4·0.3584²) = (2.8672 − 0.5138, 0.5138) ≈ (2.35, 0.51)
```

With a very fine table the answer is t ≈ 0.3525 and (2.32, 0.50), so even 4 pieces give a close result. The wrong shortcut t = s ÷ length = 2.4 ÷ 6.451 = 0.372 puts the object at (2.42, 0.55), too far along.

### 8.3 Direction by a small step ε ★★★ (slide 59)

> **How to read this.** The direction of the curve at B(t) is found without any derivative. First compute B(t) and B(t + ε) with a tiny ε such as 0.001. Second, subtract: d = B(t + ε) − B(t). Third, divide d by its length |d|. The result has length 1 and points along the curve. At t = 1 there is no point ahead, so use d = B(1) − B(1 − ε) instead.

- "To get the direction at a point on the curve, you can compute the tangent"
- "Or, to make it 'quicker', you can also do numerical approximation"
- "For a point B(t), sample a nearby point B(t + ε), set ε to be very small (e.g. 0.001)"
- "Then, get the vector d = B(t + ε) − B(t) and normalize it"

```
d = B(t + ε) − B(t)             direction = d ÷ |d|
```

```
              B(t)   B(t+ε)
          . ─ ─●──►●─ ─ .           the two samples are so close that the line
       .'        d        '.        through them is almost the tangent
     .'                     '.
```

Worked example. The cubic from 6.4 at t = 0.25, ε = 0.001.

```
B(0.25)  = (0.625000, 2.250000)
B(0.251) = (0.629506, 2.255988)
d = (0.004506, 0.005988)        |d| = 0.007494
direction = (0.6013, 0.7990)
```

The exact tangent from 7.3 is (0.6, 0.8). The numerical answer is right to two decimals and needs no derivative formula. It works for any curve you can sample.

Uses: turn a car or character to face along the path, and get the sideways direction of a road (cross product of the direction with the up vector). (Extra: at t = 1 there is no point ahead, so step backwards: d = B(1) − B(1 − ε).)

---

## Part 9 — Deforming with cages: grid, FFD, cage-based (slides 60–71)

> **In plain words.** To bend a whole object, wrap it in a simple shape of control points, tie each vertex to them with weights, and move the control points. Think of a figure inside a rubber box that you squeeze. The exam asks only short multiple-choice questions here.
>
> **Words in this part.** *grid deformation* = bending an object by moving the corners of grid cells around it. *local coordinates (u, v)* = a vertex's position inside one cell, from 0 to 1. *bilinear interpolation* = three lerps that find a point inside a cell. *FFD* = freeform deformation; bending an object with a 3D box of control points. *lattice* = the 3D box of control points used by FFD. *trivariate Bernstein polynomial* = a weight made from three variables, one for each direction. *cage* = a coarse closed shape around an object. *cage vertex* = a corner of the cage. *wᵢⱼ* = the raw weight between mesh vertex i and cage vertex j. *ŵᵢⱼ* = the weight after dividing so the weights sum to 1. *mean value coordinates (MVC)* = a formula for cage weights using angles. *harmonic coordinates* = another way to compute cage weights. *binding* = working out the weights between vertices and the cage. *C0* = a join where only the position matches.

The common theme once more: put simple control points around a complicated object, tie every vertex of the object to them with weights, then move the control points.

### 9.1 Grid deformation ★ (slides 61–63)

The four steps on slide 61:

- "Overlay 2D grid on top of object"
- "Map object vertices to grid cells (create local coordinate system)"
- "User distorts 2D grid vertices"
- "Object vertices are remapped to local coordinate system of 2D grid"

Slide 62, for each vertex: "Identify cell" and find its "Local u,v coordinate". u is how far across the cell the vertex is (0 to 1) and v is how far up. In the slide's picture the vertex sits at u = 0.5, v = 0.8 of a green cell. After the user distorts the cell, the vertex is rebuilt from the new corner positions with the same u and v:

```
Pu0 = (1 − u)·P00 + u·P10         point on the bottom edge
Pu1 = (1 − u)·P01 + u·P11         point on the top edge
Puv = (1 − v)·Pu0 + v·Pu1         point between them
```

P00 is the bottom-left corner, P10 bottom-right, P01 top-left, P11 top-right. (The slide prints the third line with "P0u" and "P1u"; it means the two points just computed.) This is three lerps, known as bilinear interpolation.

```
 P01 ●────────Pu1────────● P11
     │         │         │
     │         ● Puv     │  v = 0.8
     │         │         │
     │         │         │
 P00 ●────────Pu0────────● P10
            u = 0.5
```

Worked example. Distorted corners P00 = (0, 0), P10 = (4, 1), P01 = (1, 3), P11 = (5, 5); u = 0.5, v = 0.8.

```
Pu0 = 0.5·(0, 0) + 0.5·(4, 1) = (2, 0.5)
Pu1 = 0.5·(1, 3) + 0.5·(5, 5) = (3, 4)
Puv = 0.2·(2, 0.5) + 0.8·(3, 4) = (0.4 + 2.4, 0.1 + 3.2) = (2.8, 3.3)
```

Slide 63: "Notice that the deformed shape has sudden changes". The picture is a small house drawn inside a grid; after the grid is distorted, the lines of the house bend sharply where they cross from one cell to the next. Each cell is deformed smoothly inside, but neighbouring cells only agree in position along their shared edge (C0), so there are kinks.

### 9.2 Freeform deformation (FFD) ★ (slides 64–67)

- "Notice that the deformation is smoother than grid deformation"
- "Uses three-dimensional analogs of parametric curves like Bezier curve and B-splines"
- "Classically, it uses trivariate Bernstein polynomial."
- "It is also know as lattice deformation."

The object is placed inside a 3D box of control points (a lattice). Each vertex gets local coordinates (s, t, u) inside the box. Its new position is a Bezier-style weighted sum of **all** the lattice points, using Bernstein weights in the three directions ("trivariate" = three variables). Because the weights are smooth polynomials across the whole lattice instead of separate lerps per cell, there are no kinks.

The slide's pictures: a sphere in a lattice squashed into an egg; a green blob bent by moving lattice points; a face stretched; a toy caterpillar bent upward by its lattice.

| | Grid deformation | FFD (lattice) |
|---|---|---|
| Weights | Linear inside one cell (lerps) | Bernstein polynomials over the whole lattice |
| Result | Sudden changes at cell borders | Smooth |
| Dimension on the slides | 2D grid | 3D lattice |

- Slide 65 ("For your interest", low priority): the original FFD paper by Sederberg and Parry.
- Slide 66: "You can move the lattice to achieve animation as well." Key-frame the lattice points and the object inside squashes, bends and wobbles.
- Slide 67: "As example from Unity": a rubber duck in a box lattice is squeezed toward a pipe by a lattice modifier.

### 9.3 Cage-based deformation ★ (slides 68–69)

"Alternatively, we can also use a closed cage to control the mesh." "By moving the cage vertices, we can animate the target." The picture is a detailed horse inside a coarse, closed wire cage that follows its shape; moving the cage makes the horse rear, stretch out and lengthen its neck.

Two steps (slide 69):

1. Binding: "bind the mesh to the cage such that for each vertex v, it has weight w with each cage vertex c."
2. Deforming: "use the binded weights to compute the deformed vertices".

```
vᵢ = Σ (over cage vertices cⱼ)  ŵᵢⱼ · cⱼ

ŵᵢⱼ = wᵢⱼ ÷ Σ (over cage vertices) wᵢⱼ          normalised weight: the ŵ of one vertex sum to 1
```

vᵢ is mesh vertex i, cⱼ is cage vertex j, wᵢⱼ is the raw weight between them.

Worked example. A square cage c₁ = (0, 0), c₂ = (4, 0), c₃ = (4, 4), c₄ = (0, 4). A vertex has raw weights 2, 1, 1, 0.

```
sum = 4, so ŵ = 0.5, 0.25, 0.25, 0
v = 0.5·(0, 0) + 0.25·(4, 0) + 0.25·(4, 4) + 0·(0, 4) = (2, 1)

Move c₂ to (6, 0):
v = 0.5·(0, 0) + 0.25·(6, 0) + 0.25·(4, 4) = (2.5, 1)
```

A cage differs from a lattice: a lattice is a regular box, while a cage is any closed low-polygon shape that hugs the object, so there are fewer control points and they sit where they are useful.

### 9.4 Mean value coordinates and harmonic coordinates (slides 70–71, "For your interest", low priority)

These are two ways to compute the cage weights wᵢⱼ. Know the names and one line each.

- **Mean Value Coordinates (MVC).** A closed formula. In 2D: wᵢⱼ = (tan(αⱼ/2) + tan(αⱼ₋₁/2)) ÷ ‖cⱼ − vᵢ‖, "where αⱼ is the angle of the triangle {vᵢ, cⱼ, cⱼ₊₁} at vᵢ". Near cage vertices get large weights. The slide also shows the 3D version.
- **Harmonic coordinates.** "There is, however, issues with mean value coordinates. You can check out harmonic coordinates for more." The slide compares a baby character bound with both: with mean value coordinates, moving the cage of one leg also drags the other leg; with harmonic coordinates each leg follows only its own part of the cage.

---

## Part 10 — Procedural animation: kinematics, motion capture, motion matching (slides 72–93)

> **In plain words.** Procedural animation is motion made by code while the game runs, so no animator has to draw every case. This part covers moving a limb to a target, recording real actors, and searching recorded motion for the best next frame. The exam asks for forward against inverse kinematics and may ask a two-link calculation.
>
> **Words in this part.** *procedural animation* = animation computed by code while the game runs. *kinematics* = the geometry of chains of joints. *DOF* = degree of freedom; one number a joint can change. *end effector* = the tip of the chain, such as a hand or foot. *forward kinematics (FK)* = joint angles in, tip position out. *inverse kinematics (IK)* = tip position in, joint angles out. *θ* (say 'theta') = an angle. *f, f⁻¹* = a function, and the function that undoes it. *revolute joint* = a joint that rotates, like a hinge. *prismatic joint* = a joint that slides, like a piston. *link* = the rigid piece between two joints. *analytic IK* = solving with formulas in one step. *numeric IK* = nudging the joints little by little toward the goal. *cosine rule* = a triangle rule linking three sides and one angle. *cos⁻¹, tan⁻¹* = calculator buttons that turn a ratio back into an angle. *motion capture* = recording a real actor's movement with markers and cameras. *marker* = a small reflective ball worn by the actor. *motion matching* = searching a database for the frame that best fits now. *feature vector* = a list of numbers describing one frame of motion. *motion database* = all the captured frames with their features. *trajectory* = the path something is going to follow.

### 10.1 What procedural animation is ★ (slides 73–74)

Slide 73 asks "How can we do something like this?" over a sword-fighting game in which the hero's sword arm follows the player's motion controller. No animator could prepare a clip for every possible arm position.

Slide 74: procedural animation is to "Automatically generate animation in real-time without the need of predefining the (entire) animation". The picture is a video title, "Procedural animation in 10 steps", with a spider-like robot whose legs place themselves on the ground.

### 10.2 Forward vs inverse kinematics ★★ (slides 75–79)

Kinematics is the geometry of chains of joints: arms, legs, robot arms.

| | Forward kinematics (FK) | Inverse kinematics (IK) |
|---|---|---|
| Slide wording | "Compute configuration (pose) given individual DOF values, and the angles of rotation" | "Compute individual DOF values that result in specified end effectors position" |
| Given | All joint angles θ | The wanted position x of the end effector |
| Find | Where the end effector is | The joint angles |
| Slide formula | x = f(θ) | θ = f⁻¹(x) |
| Difficulty | Easy: multiply the transforms down the chain | "Can be difficult for analytical solution"; "Approximate / satisfying solution is good enough" |

```
 Forward kinematics                        Inverse kinematics

            ●                                        ●
          ╱ θ2╲         ? end effector             ╱ ? ╲         ● end effector (given)
        ╱       ╲      ●                         ╱       ╲      ╱
 base ●θ1        ●───╱                    base ● ?        ●───╱
     ▔▔▔         θ3                           ▔▔▔         ?
 angles known → find the tip               tip known → find the angles
```

Slides 76–79 draw this for a three-joint 2D arm: a base, angles θ1, θ2, θ3, links L1, L2, L3, an end effector and a Target. Slide 77 shows a red arm standing straight, then bent with its three angles marked.

FK worked example (extra, beyond the slides). Two links, L1 = 2 and L2 = 1. θ1 = 30° from the x axis, and the second link turns a further 45° from the first.

```
elbow = (2·cos 30°, 2·sin 30°) = (1.7321, 1)
tip   = elbow + (1·cos 75°, 1·sin 75°) = (1.7321 + 0.2588, 1 + 0.9659) = (1.9909, 1.9659)
```

Why IK is harder: the target may be out of reach (no solution), a two-link arm usually has two solutions (elbow up or elbow down), and long chains have infinitely many.

Where games use IK: planting feet on uneven ground, reaching for a door handle, making the head look at an object, driving an arm from a motion controller. It is also the technique the slides attach to the principle "Follow Through and Overlapping Action".

### 10.3 Components: joints and links ★ (slide 80)

- **Joint**
  - **Revolute**: rotates about an axis, like a hinge or an elbow. Its DOF is an angle.
  - **Prismatic**: slides along an axis, like a telescope or a piston. Its DOF is a length.
- **Links**: the rigid pieces between joints (the bones).

Memory hook: "**r**evolute **r**otates, **p**rismatic **p**ushes".

### 10.4 Analytic vs numeric IK ★★ (slide 81)

"Set goal configuration of end effector and calculate joint angles."

| | Analytic approach | Numeric approach |
|---|---|---|
| For | "simple linkage (a few angles)" | "complex linkages (many angles)" |
| How | "directly calculate joint angles in configuration that satisfies goal"; "constraints satisfactory techniques (search algorithms involved)" | "At each time slice, determine joint movements that take you in direction of goal position (and orientation)" |
| In plain words | Solve with trigonometry in one step | Nudge the joints a little each step until the tip is close enough |
| Typical case | A two-bone arm or leg | A spine, a tail, a tentacle, a robot arm with many joints |

(Extra: common numeric methods are CCD, FABRIK and Jacobian-based solvers.)

### 10.5 Analytic example 1: the triangle (slides 82–83)

"Say we want have a robot arm with two 2D joints." "We draw a triangle." "C is our end effector, we want to solve α and β such that we know how to rotate the robot arm."

A is the base joint, B is the elbow, C is the end effector. Side a = |BC| (second segment), c = |AB| (first segment), b = |AC| (base to target). The cosine rule gives the inside angles:

```
α = cos⁻¹( (b² + c² − a²) ÷ (2bc) )        inside angle at A
β = cos⁻¹( (a² + c² − b²) ÷ (2ac) )        inside angle at B

A′ = tan⁻¹( (C_Y − A_Y) ÷ (C_X − A_X) )    angle of the line from A to C
A = α − A′                                 rotation of the first segment from its resting angle
B = π − β                                  rotation of the second segment from its resting angle
```

The signs of A and A′ follow the directions drawn on the slide. The version on slide 84 is easier to reproduce.

### 10.6 Analytic example 2: two links with the cosine rule ★★ (slide 84)

> **How to read this.** The arm has two links of lengths L1 and L2. The target is (X, Y). The angle θ1 is the first link above the horizontal. The angle θ2 is how far the second link bends from the extension of the first. The inside angle at the elbow is 180° − θ2. First, d = √(X² + Y²), the distance to the target. Second, θt = tan⁻¹(Y ÷ X), the direction to the target. Third, cos(180° − θ2) = (L1² + L2² − d²) ÷ (2·L1·L2) gives θ2. Fourth, cos(θ1 − θt) = (L1² + d² − L2²) ÷ (2·L1·d) gives θ1 = θt + that angle. Use the calculator in degrees. A solution exists only if |L1 − L2| ≤ d ≤ L1 + L2.

"A simple case with two angles, given X, Y, find θ1 and θ2."

```
                         . ' (extension of L1)
                    . '
                 ●'  θ2
            L1 ╱   ╲  L2          θ1 = angle of L1 above the horizontal
             ╱ 180°−θ2 ╲          θt = angle of the dotted line to the target
           ╱   . . . . . ● (X, Y)  θ2 = bend of L2 away from the extension of L1
         ╱ . '  d        ┆         180° − θ2 = inside angle of the triangle at the elbow
 base  ● θt ─ ─ ─ ─ ─ ─ ─┘ Y       d = √(X² + Y²)
                X
```

Steps:

```
1. d  = √(X² + Y²)                              distance from base to target
2. θt = tan⁻¹(Y ÷ X)                             direction to the target
3. Cosine rule at the elbow:
     d² = L1² + L2² − 2·L1·L2·cos(180° − θ2)
     cos(180° − θ2) = (L1² + L2² − d²) ÷ (2·L1·L2)        → θ2
4. Cosine rule at the base:
     cos(θ1 − θt) = (L1² + d² − L2²) ÷ (2·L1·d)           → θ1 = θt + that angle
```

Worked example. L1 = 4, L2 = 3, target (X, Y) = (4, 3).

```
1. d = √(16 + 9) = 5
2. θt = tan⁻¹(3/4) = 36.87°
3. cos(180° − θ2) = (16 + 9 − 25) ÷ (2·4·3) = 0 ÷ 24 = 0
   180° − θ2 = 90°, so θ2 = 90°
4. cos(θ1 − θt) = (16 + 25 − 9) ÷ (2·4·5) = 32 ÷ 40 = 0.8
   θ1 − θt = 36.87°, so θ1 = 73.74°

Check with forward kinematics:
   elbow = (4·cos 73.74°, 4·sin 73.74°) = (1.12, 3.84)
   L2 points at 73.74° − 90° = −16.26°
   tip = (1.12 + 3·cos(−16.26°), 3.84 + 3·sin(−16.26°)) = (1.12 + 2.88, 3.84 − 0.84) = (4, 3)   correct
```

Reach test: a solution exists only if |L1 − L2| ≤ d ≤ L1 + L2. Outside that range the cosine comes out above 1 or below −1.

### 10.7 Motion capture ★ (slides 85–86)

"The essence of motion capture is to track the reflective balls, usually infrared cameras." An actor wears small reflective markers. Many infrared cameras around the room see the markers, the system works out each marker's 3D position, and the positions are turned into joint rotations of a skeleton. The slide shows an actor in a marker suit → a cloud of dots → a skeleton → a finished character, a stage with a ring of cameras overhead, a camera, and a dog with markers.

Slide 86: "More recently, you can also try AI solutions. They utilize models that can do 3D human pose estimation." An ordinary video of a person goes in and a 3D animation comes out, with no markers or special cameras.

### 10.8 Motion matching ★ (slides 87–90)

The problem (slide 87):

- "It is difficult to have animations that can directly cater to every situation"
- "We may also have inverse kinematics (e.g. walking on uneven terrain, climbing) and physics (collision)"
- "Instead of playing animation based on user input directly, we can match the best motion to continue the animation"

How it works (slide 88): "To match motion, we first define some features. Examples of features are: feet positions, feet velocities, hip velocity and future trajectory position and directions". The picture shows frames of captured motion being turned into feature vectors and stored in a **Motion Database**.

```
Offline:   lots of motion capture ──► every frame gets a feature vector ──► motion database

Runtime, every few frames:
   1. build the query: current feet positions and velocities, hip velocity,
      and the future trajectory the player is asking for with the stick
   2. search the database for the frame whose features are closest to the query
   3. continue playing from that frame
   4. blend from the current pose to the new one so the switch is not visible
```

- Slide 89: "In Unity, you need to buy an asset… But Unreal provides a system for you to do motion matching".
- Slide 90: "To weave the matched motion, we simply blend the animation frames together".

Compared with a state machine, nobody has to draw states and transitions by hand. The data and the search decide what plays next.

Memory hook for the features: "**feet** (position, velocity), **hip** (velocity), **future** (trajectory position and direction)".

### 10.9 What the lecture leaves out (slides 91–93)

"Have we covered everything on animation? No! What about cloth? What about environment animation?" The pictures are a character's cloak and a field of grass moving in the wind. Slide 92 lists the references: Real-Time Rendering (4th edition), "The Continuity of Splines" by Freya Holmér (marked "Must watch!"), and "Introducing Learned Motion Matching" by Ubisoft La Forge.

---

## Part 11 — From the lab: Unity terms (Lab W3, 51 pages)

> **In plain words.** The lab builds a small game demo in Unity with a moving hero, a platform on a curve and an opening chest. It names the Unity tools that match the lecture ideas. The exam may ask for these terms in multiple-choice questions.
>
> **Words in this part.** *Avatar* = a map from a model's bones to Unity's humanoid skeleton. *Animator* = the Unity component that plays animations on a character. *Animator Controller* = the asset that holds the state machine. *Apply Root Motion* = a setting that lets the clip, not the script, move the character. *Loop Time* = a setting that makes a clip repeat. *parameter* = a variable such as speed that the state machine tests. *Float, Bool* = a decimal number, and a true-or-false flag. *Trigger* = a parameter that fires once and resets itself. *Has Exit Time* = the transition waits until the current clip ends. *Blend Tree* = a node that mixes clips by parameter values. *2D Freeform Cartesian* = a blend tree with two parameters placing clips on a plane. *Pos X, Pos Y* = where a clip sits on the blend tree plane. *AnimationCurve* = a curve drawn in Unity that sets timing. *Rigidbody* = a Unity component that lets the physics engine move an object. *FixedUpdate* = a Unity function that runs at fixed time steps. *Gizmo* = a helper line drawn in the editor, not in the game. *coroutine* = a function that can pause and continue later. *Mixamo* = a website with ready-made humanoid animations. *Animation Rigging* = a Unity tool for IK on top of a clip. *dot product* = a number that says how much two directions agree.

The lab builds a small action-RPG demo with three animations: a humanoid that moves, jumps and fights; a platform that moves along a Bezier curve; a chest that opens.

### 11.1 Where animations come from (lab pages 4–6)

- "It is possible to make animation yourself" (Blender).
- "Sketchfab is a great place to find 3D models, sometime they are animated".
- "For humanoids, you should really consider getting access to Mixamo". "Perhaps more importantly, Mixamo helps you automatically rig a humanoid character".

### 11.2 Animator, state machine, parameters ★ (lab pages 7–16)

| Unity term | Meaning in the lab |
|---|---|
| Avatar | Created from the Idle fbx file. It maps the model's bones to Unity's humanoid skeleton. |
| Animator (component) | Sits on the character and plays the animations. |
| Animator Controller | An asset (Create → Animator Controller) that holds the state machine. It is assigned to the Animator's Controller field. |
| Apply Root Motion | Unchecked in the lab, so the script moves the character, not the clip. |
| Loop Time | Checked for idle, walking, running and strafing so the clip repeats. |
| Parameters | Variables the state machine tests. Lab: Float `speed`, `movementHorizontal`; Bool `onGround`, `inArms`; Trigger `jump`, `slash`. |
| Trigger | A parameter that fires once and then resets itself. |
| State | A box in the Animator window holding one clip or one blend tree. |
| Layer Default State | The state entered first (Idle, shown in orange). |
| Transition | An arrow between states (right-click a state → Make Transition). |
| Conditions | Tests on a transition. Lab: Idle → Walking: speed Greater 0.1; Walking → Running: speed Greater 2.5; Walking → Idle: speed Less 0.1; Running → Walking: speed Less 2.5. |
| Has Exit Time | The transition waits until the current clip has finished. |

The script sets the parameters: `animator.SetFloat("speed", _speed)`, `animator.SetBool("onGround", _onGround)`, `animator.SetTrigger("jump")`. The sideways parameter is a dot product: `animator.SetFloat("movementHorizontal", Vector3.Dot(transform.right, _movementDirection))`, the part of the movement that points to the character's right.

The lab asks "Do we have any problems with the current design?" With plain transitions there are only three fixed clips. The character snaps from walking to running at speed 2.5, nothing fits the speeds in between, and strafing is not handled.

### 11.3 Blend Tree ★ (lab pages 17–23)

Created with Create State → From New Blend Tree.

- **1D** blend type: one parameter (`speed`). Motions and thresholds: idle 0, walking 2, running 5. Any speed in between plays a mix (worked in 5.2). This answers the lab's "What is the difference with using transition?": a continuous mix instead of a switch.
- **2D Freeform Cartesian**: two parameters, `movementHorizontal` and `speed`. Each motion is placed at a point (Pos X, Pos Y):

| Motion | Pos X | Pos Y |
|---|---|---|
| idle | 0 | 0 |
| walking | 0 | 2 |
| running | 0 | 5 |
| Left Strafe Walking | −1 | 2 |
| Left Strafe | −1 | 5 |
| Right Strafe Walking | 1 | 2 |
| Right Strafe | 1 | 5 |
| walking (again) | 0 | −2 |
| Left Strafe Walking (again) | −1 | −2 |
| Right Strafe Walking (again) | 1 | −2 |

The lab asks "What is Pos X? Why walking repeats twice?" and leaves the answers to the student. From the table: Pos X is the value of `movementHorizontal` (−1 = moving left, 0 = straight, 1 = moving right) and Pos Y is `speed`. Walking appears a second time at Pos Y = −2, which gives the tree motions to blend when the speed value is negative.

### 11.4 Jumping and the in-arms set (lab pages 24–35)

- States Falling and Falling To Landing are added. Transitions: Movement 2D Blend Tree → Falling when (1) `jump` and (2) `onGround` = false; Falling → Falling To Landing when `onGround` = true; Falling To Landing → Movement 2D Blend Tree with (1) Has Exit Time and (2) speed Greater 0.1.
- "Which one to check Loop Time?" Falling, because the character may fall for any length of time. The landing clip plays once.
- The jump script fires the trigger and gives the body an upward impulse of √(2·|g|·jumpHeight), which comes from v² = 2gh.
- A second blend tree (Movement in Arms) holds the sword-and-shield versions of the clips. Movement → Movement in Arms when `inArms` = true and back when false. Movement in Arms → Slash on the trigger `slash`; Slash → Movement in Arms with Has Exit Time. A coroutine freezes movement for 1.3 s while slashing.

### 11.5 Moving platform on a Bezier curve ★★ (lab pages 36–42)

Three empty objects startPt, midPt, endPt are the control points of a **quadratic** Bezier curve:

```csharp
Vector3 SamplePoint(float t)
{
    return (1 - t) * (1 - t) * controlPoints[0].position
         + 2 * (1 - t) * t   * controlPoints[1].position
         + t * t             * controlPoints[2].position;
}
```

- `OnDrawGizmos` draws the curve by sampling 16 points and joining neighbours with straight lines. This is the same "sample and connect" idea as the length approximation in 8.1.
- `Update` turns time into t: `t = Time.time / timeInterval − cycleCnt`, and on every odd cycle `t = 1 − t`, so the platform goes forward, then back.
- "Is it easy to get on the platform?" No. With the Bezier curve alone it never rests at the ends.
- The fix is an **AnimationCurve** (`moveAnimCurve`), a user-defined easing curve drawn in the inspector: position = `SamplePoint(moveAnimCurve.Evaluate(t))`. "Make sure there is a flat area at the start and at the end of the curve". Flat means the output stays at 0 (or 1) for a while, so the platform waits at each end, and the S-shape in between is an ease-in-out.
- The final version runs in `FixedUpdate` and moves the platform's Rigidbody with `MovePosition`, so the physics engine handles the player standing on it.

Two different curves are at work here: the Bezier curve gives the **path** in space, and the AnimationCurve gives the **timing** along it.

### 11.6 Animation Clip for the chest (lab pages 43–47)

- Create an Animation Clip "TreasureChest" and assign it to an **Animation** component on the chest.
- Add an "anchor" object at the hinge "as the rotational joint of the chest", so the lid turns about the hinge.
- In the Animation window: Add Property → anchor → Transform → rotation, then set key frames or edit the Curves. Unity interpolates between the key frames.
- Script: in `OnTriggerEnter`, if the other object is named "Link", call `GetComponent<Animation>().Play()`.

### 11.7 Bonus pages (lab pages 48–50)

- LeanTween: "a faster way to use code to create quick animation".
- Animation Rigging: the character can "look at a nearby object of interest while maintaining other animation (e.g. idle / walking)". This is procedural animation with IK on top of a clip.

---

## How this gets examined

### Q1. Colour transition (2025-26 Q11a, 3 marks; Q11b, 1 mark)

A UI element rests at grey c0 = (0.3, 0.3, 0.3). When selected it turns green c1 = (0.4, 0.9, 0.4) within 0.5 s. The transition is linear. (a) What is the colour 0.2 s after selection? (b) What is this kind of linear transition commonly called in game development?

**Model answer (a).**

```
Fraction of the transition completed:
    t = elapsed time ÷ duration = 0.2 ÷ 0.5 = 0.4

Linear interpolation:
    c(t) = (1 − t)·c0 + t·c1
         = 0.6·(0.3, 0.3, 0.3) + 0.4·(0.4, 0.9, 0.4)
         = (0.18, 0.18, 0.18) + (0.16, 0.36, 0.16)
         = (0.34, 0.54, 0.34)
```

The colour at 0.2 s is (0.34, 0.54, 0.34).

**Model answer (b).** Linear interpolation, usually shortened to **lerp**. (Animating a value between two key values this way is also called tweening.)

### Q2. Character editor (2025-26 Q11c, 4 marks)

A feature should let the user change the bodily and facial appearance of a character. How can it be done?

**Model answer.** Use **blend shapes** (morph targets).

1. The artist models a neutral character N. For every feature the user may change (wider jaw, longer nose, bigger eyes, fatter belly, broader shoulders) the artist sculpts a pose Pᵢ of the same mesh, with the same vertices.
2. The game stores each feature as a difference pose Dᵢ = Pᵢ − N: one offset vector per vertex. Vertices that the feature does not use have offset 0, so each shape changes only its own part of the body or face.
3. The editor shows one slider per feature. The slider value is the weight wᵢ (0 = neutral, 1 = full pose).
4. The displayed mesh is M = N + Σ wᵢ·Dᵢ, recomputed as the sliders move. Because the shapes are local, they work independently or together, so nose, jaw and belly can all be changed at once.
5. Only the weights need to be saved for the player's character. The skeleton and its animations still work on the morphed mesh.

```
 sliders in the editor = weights

   nose length   ├────●─────┤   w₁ = 0.4
   jaw width     ├────────●─┤   w₂ = 0.9
   belly         ●──────────┤   w₃ = 0

 N (neutral)  +  0.4 × D₁ (nose offsets)  +  0.9 × D₂ (jaw offsets)  +  0 × D₃  =  M (the edited character)
```

### Q3. Car at constant speed on a Bezier curve (2025-26 Q11d, 6 marks)

A car is on the first control point of a 2D Bezier curve and moves along the curve at constant speed. Given the control points, the speed and the time that has passed, where is the car (assuming it is still on the curve)? Illustrate and answer step by step. A dummy case may be used.

**Model answer.**

Key idea: the Bezier parameter t is not distance. Equal steps of t cover unequal lengths of curve. So first find how far the car has driven, then find which t lies at that distance, using a table of sampled lengths.

Steps:

1. Distance driven: s = speed × time.
2. Sample the curve at t_i = i/N for i = 0 … N with the Bezier formula for the given control points (quadratic for 3 points, cubic for 4): points B(t_i).
3. Add up the straight-line distances between neighbouring samples. Store the running total s_i for each t_i (s_0 = 0, s_N ≈ length of the curve).
4. Find the two rows with s_i ≤ s < s_(i+1).
5. Interpolate t linearly inside that row: t = t_i + (s − s_i) ÷ (s_(i+1) − s_i) × (t_(i+1) − t_i).
6. The car is at B(t). (Its heading is B(t + ε) − B(t), normalised.) More samples give a more accurate answer.

Dummy case: control points P0 = (0, 0), P1 = (4, 0), P2 = (4, 4) (quadratic), speed 2 units/s, time 1.2 s, N = 4.

```
B(t) = (1 − t)²·P0 + 2(1 − t)t·P1 + t²·P2 = (8t − 4t², 4t²)

Step 1:  s = 2 × 1.2 = 2.4

Steps 2–3:
   t      B(t)            piece length                 total s
   0      (0, 0)          –                            0
   0.25   (1.75, 0.25)    √(1.75² + 0.25²) = 1.7678    1.7678
   0.5    (3, 1)          √(1.25² + 0.75²) = 1.4577    3.2255
   0.75   (3.75, 2.25)    √(0.75² + 1.25²) = 1.4577    4.6832
   1      (4, 4)          √(0.25² + 1.75²) = 1.7678    6.4510

Step 4:  1.7678 ≤ 2.4 < 3.2255, so the car is between t = 0.25 and t = 0.5

Step 5:  t = 0.25 + (2.4 − 1.7678) ÷ (3.2255 − 1.7678) × 0.25
           = 0.25 + 0.4337 × 0.25 = 0.3584

Step 6:  B(0.3584) = (8·0.3584 − 4·0.3584², 4·0.3584²) ≈ (2.35, 0.51)
```

```
 y
 4 |                                  ● P2 = B(1)       s = 6.451
   |                                  ·
   |                                 ·
 3 |                                 ·
   |                                ··
   |                        B(0.75) ●                   s = 4.683
 2 |                              ··
   |                            ···
   |                           ··
 1 |                   B(0.5)·●                         s = 3.226
   |                 car·✕···                           s = 2.4  ← the car
   |        B(0.25)·●··                                 s = 1.768
 0 |  ●·······                        ○ P1
   +--0-------1-------2-------3-------4--- x
     P0 = B(0)

 ● samples of the curve, joined by short straight pieces     ○ P1, the control point off the curve
```

The car is at about (2.35, 0.51). (Using t = s ÷ length = 0.372 directly would be wrong, because the car would not then move at constant speed.)

### Q4. Sample a curve with four control points (2024-25 Q21a, 3 marks)

Four control points (1, −2, 0), (2, −1, 1), (3, 0, 2), (4, 1, 3). Sample the curve at t = 0.25. Five equations are provided: the linear, quadratic and cubic B(t), and the quadratic and cubic derivatives. (In that paper all five were printed as "B(t) = …", including the two derivatives, and all four points were labelled c0. Recognise the equations by their shape.)

**Model answer.**

Four control points means a cubic Bezier curve (order 3 has 3 + 1 = 4 control points). A point on the curve is wanted, not a velocity, so use the position equation:

```
B(t) = (1 − t)³·P0 + 3(1 − t)²t·P1 + 3(1 − t)t²·P2 + t³·P3

t = 0.25, 1 − t = 0.75

(1 − t)³    = 0.75³           = 0.421875
3(1 − t)²t  = 3·0.5625·0.25   = 0.421875
3(1 − t)t²  = 3·0.75·0.0625   = 0.140625
t³          = 0.25³           = 0.015625        (sum = 1)

x = 0.421875·1    + 0.421875·2    + 0.140625·3 + 0.015625·4 = 0.421875 + 0.84375 + 0.421875 + 0.0625 = 1.75
y = 0.421875·(−2) + 0.421875·(−1) + 0.140625·0 + 0.015625·1 = −0.84375 − 0.421875 + 0 + 0.015625   = −1.25
z = 0.421875·0    + 0.421875·1    + 0.140625·2 + 0.015625·3 = 0 + 0.421875 + 0.28125 + 0.046875     = 0.75
```

B(0.25) = (1.75, −1.25, 0.75).

Quick check: the four points are equally spaced on a straight line, so the curve is that line and B(t) = P0 + t·(P3 − P0) = (1, −2, 0) + 0.25·(3, 3, 3) = (1.75, −1.25, 0.75).

### Q5. Draw how to generate a road like Cities: Skylines (2024-25 Q21b, 4 marks)

Given a controllable Bezier curve, draw and explain how to generate the road: how to build the mesh and how to apply the texture.

**Model answer.**

```
 Top view. The player drags the control points P0 … P3 of a Bezier curve; ○ are samples of the curve.

        L0         L1         L2         L3
        ●──────────●──────────●──────────●       left edge:   L_i = B(t_i) + (w/2)·c_i
        │        ╱ │        ╱ │        ╱ │
 P0 ─ ─ ○ ─ ─ ─ ─ ─○─ ─ ─ ─ ─ ○ ─ ─ ─ ─ ─○ ─ ► d  centre line: B(t_i), t_i = i/N
        │    ╱     │    ╱     │    ╱     │
        ●──────────●──────────●──────────●       right edge:  R_i = B(t_i) − (w/2)·c_i
        R0         R1         R2         R3
                                                 (the real road bends with the curve;
   u = 0 along the left edge, u = 1 along the     it is drawn straight here)
   right edge; v increases along the road
```

1. **Curve.** The road's centre line is a Bezier curve B(t) defined by the control points the player moves (a spline of several curves for a long road).
2. **Sample.** Choose N segments and compute the centre points B(t_i) for t_i = i/N.
3. **Direction and side.** At each sample find the direction d_i (normalised derivative, or B(t_i + ε) − B(t_i) normalised). The sideways vector is the cross product of the direction and the up vector, c_i = d_i × up, normalised.
4. **Vertices.** With road width w, create two vertices per sample: L_i = B(t_i) + (w/2)·c_i and R_i = B(t_i) − (w/2)·c_i.
5. **Triangles.** Each pair of neighbouring samples gives a quad (L_i, R_i, L_(i+1), R_(i+1)), split into two triangles, for example [L_i, R_i, L_(i+1)] and [R_i, R_(i+1), L_(i+1)]. List the vertices of every triangle in the winding order the engine expects so the top face is visible.
6. **Normals.** Give every vertex the up normal (0, 1, 0) (or c × d on a slope) so the road is lit.
7. **Texture.** Give every vertex a UV: u = 0 on the left edge and u = 1 on the right edge, v increasing along the road (for example the distance along the curve divided by the length of one texture tile, with the texture set to repeat). Assign the road texture as the mesh's material; the renderer interpolates the UVs across each triangle and looks up the texture.

### Q6. Blend shapes (2024-25 Q21c, 2 marks; Q21d, 2 marks)

(c) Describe how blend shape works. (d) Give one example where you would use blend shape and one where you would use skeletal deformation.

**Model answer (c).** A blend shape describes a local change of a mesh. Besides the neutral model N, the artist sculpts poses Pᵢ of the same mesh (for example a smile). Each is stored as difference vectors Dᵢ = Pᵢ − N, one per vertex; vertices the pose does not use have 0. The shown mesh is

```
M = N + Σ wᵢ·Dᵢ
```

where wᵢ is the weight of shape i (0 = off, 1 = full pose). Changing the weights over time animates the mesh, and several shapes can be mixed.

```
   N (neutral)       Pᵢ (smiling)       Dᵢ = Pᵢ − N            M = N + 0.5·Dᵢ
    ( o o )            ( o o )           (     )                 ( o o )
     ╲___╱              ╲╲_╱╱             ↑   ↑                   ╲._.╱     half smile
                                       mouth corners only
```

**Model answer (d).**

- Blend shape: facial animation, such as a smile, a blink or lip-sync (also the face and body sliders of a character creator). These are small, local changes of the surface where bones do not fit well.
- Skeletal deformation: whole-body motion of a humanoid, such as walking, running, jumping or swinging a sword. The limbs rotate about joints, and each mesh vertex follows the joints through its skinning weights.

### Q7. Road system (2023-24 Q5 a–d, 0.5 + 0.5 + 7 + 3 marks)

Context: a road-editing game like Cities: Skylines 2. The player picks three points on the flat x-z plane. "The first and third points will be where the road starts and ends, while the second point will guide the curvature of the road." The points are (1, 0, 2), (3.8, 0, 0.5) and (7, 0, 4). The paper provides the same five equations as in Q4, the cross product

```
c = a × b = ( a_y·b_z − a_z·b_y,   a_z·b_x − a_x·b_z,   a_x·b_y − a_y·b_x )
```

with a sketch (b pointing up, a and the result lying flat), and a 1024 × 1024 texture atlas whose bottom-left UV is (0, 0) and top-right is (1, 1). The road tile covers 0 to 256 pixels horizontally and 300 to 812 pixels vertically, measured from the bottom-left corner, with its lane marks running up the tile.

**(a) [0.5] Which technique models the curvature of the road?**

A Bezier curve (several joined into a Bezier spline for a long road). The start and end points lie on the road and the point in between is a control point that pulls the curve.

**(b) [0.5] Which of the equations fits, and why?**

B(t) = (1 − t)²·P0 + 2(1 − t)t·P1 + t²·P2, the quadratic Bezier curve. The player gives exactly three points, and an order-2 curve has 2 + 1 = 3 control points: P0 (start) and P2 (end) are on the curve and P1 guides the curvature without lying on the road. The linear equation takes only two points and cannot bend, the cubic needs four points, and the two B′ equations give velocity, not position.

**(c) [7] The road has 10 segments (each a 4-sided polygon) and its width is about 1. Calculate the four vertices v0, v1, v2, v3 of the second segment. Use ε = 0.001 for numerical approximation.**

Assumptions (state them):

- Left-handed coordinates as in Unity: x right, y up, z forward (the same paper says so in its rendering question).
- The 10 segments split t evenly. Segment 1 is t from 0 to 0.1, so the **second segment is t from 0.1 to 0.2**.
- In c = a × b, a is the road's direction and b is the up vector (0, 1, 0), as in the paper's sketch. In the left-handed system c then points to the **left** of the driving direction.
- v0 and v1 are at the start of the segment (t = 0.1), v2 and v3 at its end (t = 0.2). v0 and v2 are on the left edge, v1 and v3 on the right edge. The half width is 0.5.

```
 top view (looking down the y axis; x to the right, z up the page)

   z
   ^        v0 ●───────────────● v2        left edge  = centre + 0.5·c
   |           │  f0        ╱  │
   |    B(0.1) ○ ─ ─ ─ ╱ ─ ─ ► ○ B(0.2)    centre line (Bezier curve), direction d
   |           │  ╱        f1  │
   |        v1 ●───────────────● v3        right edge = centre − 0.5·c
   +------------------------------> x

   the diagonal v1–v2 splits the quad into the two triangles f0 and f1 used in part (d)
```

Step 1. Centre points, with P0 = (1, 0, 2), P1 = (3.8, 0, 0.5), P2 = (7, 0, 4).

```
t = 0.1:  weights 0.9² = 0.81,  2·0.9·0.1 = 0.18,  0.1² = 0.01
  x = 0.81·1 + 0.18·3.8 + 0.01·7 = 0.81 + 0.684 + 0.07 = 1.564
  z = 0.81·2 + 0.18·0.5 + 0.01·4 = 1.62 + 0.09 + 0.04  = 1.75
  B(0.1) = (1.564, 0, 1.75)

t = 0.2:  weights 0.8² = 0.64,  2·0.8·0.2 = 0.32,  0.2² = 0.04
  x = 0.64·1 + 0.32·3.8 + 0.04·7 = 0.64 + 1.216 + 0.28 = 2.136
  z = 0.64·2 + 0.32·0.5 + 0.04·4 = 1.28 + 0.16 + 0.16  = 1.6
  B(0.2) = (2.136, 0, 1.6)
```

Step 2. Direction of the road at each end, by a small step ε = 0.001: d = B(t + ε) − B(t), then normalise.

```
t = 0.101:  weights 0.899² = 0.808201,  2·0.899·0.101 = 0.181598,  0.101² = 0.010201
  x = 0.808201 + 0.181598·3.8 + 0.010201·7 = 0.808201 + 0.690072 + 0.071407 = 1.569680
  z = 1.616402 + 0.090799 + 0.040804 = 1.748005
  d = B(0.101) − B(0.1) = (0.005680, 0, −0.001995)
  |d| = √(0.005680² + 0.001995²) = 0.006020
  d̂(0.1) = (0.9435, 0, −0.3314)

t = 0.201:  weights 0.799² = 0.638401,  2·0.799·0.201 = 0.321198,  0.201² = 0.040401
  x = 0.638401 + 0.321198·3.8 + 0.040401·7 = 0.638401 + 1.220552 + 0.282807 = 2.141760
  z = 1.276802 + 0.160599 + 0.161604 = 1.599005
  d = B(0.201) − B(0.2) = (0.005760, 0, −0.000995)
  |d| = √(0.005760² + 0.000995²) = 0.005845
  d̂(0.2) = (0.9854, 0, −0.1702)
```

Step 3. Sideways direction with the given cross product, a = d̂ and b = (0, 1, 0):

```
c = ( a_y·b_z − a_z·b_y,  a_z·b_x − a_x·b_z,  a_x·b_y − a_y·b_x )
  = ( 0·0 − a_z·1,        a_z·0 − a_x·0,      a_x·1 − 0·0 )
  = ( −a_z, 0, a_x )

c(0.1) = (0.3314, 0, 0.9435)
c(0.2) = (0.1702, 0, 0.9854)
```

Both already have length 1, because a and b are unit vectors at right angles.

Step 4. Move half the width (0.5) to each side.

```
v0 = B(0.1) + 0.5·c(0.1) = (1.564 + 0.1657, 0, 1.75 + 0.4718) = (1.7297, 0, 2.2218)
v1 = B(0.1) − 0.5·c(0.1) = (1.564 − 0.1657, 0, 1.75 − 0.4718) = (1.3983, 0, 1.2782)
v2 = B(0.2) + 0.5·c(0.2) = (2.136 + 0.0851, 0, 1.6 + 0.4927)  = (2.2211, 0, 2.0927)
v3 = B(0.2) − 0.5·c(0.2) = (2.136 − 0.0851, 0, 1.6 − 0.4927)  = (2.0509, 0, 1.1073)
```

Check: |v0 − v1| = |v2 − v3| = 1, the road width. (The width is only "approximately" 1 in between, because the two ends are not exactly parallel.)

Cross-check with the exact derivative from the equation list: B′(0.1) = 2·0.9·(P1 − P0) + 2·0.1·(P2 − P1) = 1.8·(2.8, 0, −1.5) + 0.2·(3.2, 0, 3.5) = (5.68, 0, −2), which normalises to (0.9432, 0, −0.3321). It agrees with the ε-step to three decimals, and the vertices move by less than 0.001.

**(d) [3] The engine assumes anti-clockwise winding, there is lighting, the road is textured, and each segment is its own mesh using the whole road texture. What data is passed to the mesh for the second segment? Give exact values.**

A mesh needs vertex positions, triangles (which three vertices form each face, in winding order), and per-vertex information: normals because there is lighting, and UV coordinates because there is a texture.

```
Vertex positions (from c):
  v0 = (1.7297, 0, 2.2218)     v1 = (1.3983, 0, 1.2782)
  v2 = (2.2211, 0, 2.0927)     v3 = (2.0509, 0, 1.1073)

Triangles (anti-clockwise when seen from above, see the top view in c):
  f0 = [v0, v1, v2]            index list [0, 1, 2]
  f1 = [v1, v3, v2]            index list [1, 3, 2]

Normals (the road is flat on the x-z plane and faces up):
  n0 = n1 = n2 = n3 = (0, 1, 0)

UV coordinates (tile corners in pixels ÷ atlas size 1024):
  u: 0 ÷ 1024 = 0          to   256 ÷ 1024 = 0.25
  v: 300 ÷ 1024 = 0.2930   to   812 ÷ 1024 = 0.7930

  uv0 = (0,    0.2930)     left edge,  start of segment
  uv1 = (0.25, 0.2930)     right edge, start of segment
  uv2 = (0,    0.7930)     left edge,  end of segment
  uv3 = (0.25, 0.7930)     right edge, end of segment
```

Explanations to write with it:

- Winding: in the top view, f0 goes v0 (top-left) → v1 (bottom-left) → v2 (top-right), which is anti-clockwise, and f1 goes v1 → v3 → v2, also anti-clockwise. The engine treats that side as the front, so the road is visible from above and not culled.
- Normals: lighting needs the surface direction. All four are (0, 1, 0).
- UVs: the lane marks run up the tile, so the tile's vertical direction (v) runs along the road and its horizontal direction (u) runs across it. Each segment uses the whole tile, so every segment gets these same four UVs.

Assumptions to state: the pixel positions are measured from the bottom-left corner as drawn in the paper; the view for the winding order is from above. (If the marker's convention has the top view mirrored, as in a right-handed system, each triangle is listed the other way round: [v0, v2, v1] and [v1, v2, v3]. Drawing the top view and labelling the vertices makes the order checkable either way.)

---

## Common mistakes

1. **Swapping the lerp weights.** The start value takes (1 − t) and the end value takes t. Test with t = 0: the answer must be the start.
2. **Using seconds as t.** t = elapsed ÷ duration. At 0.2 s of a 0.5 s transition, t is 0.4, not 0.2.
3. **Picking the wrong Bezier equation.** Count the control points: 3 → quadratic, 4 → cubic. B(t) is a position, B′(t) is a velocity. A paper may print a derivative with the label "B(t)"; a derivative contains differences such as (P1 − P0).
4. **Believing the curve passes through all control points.** Only the first and last. The middle ones pull.
5. **Treating t as distance.** B(0.5) is generally not half-way along the curve. Constant speed needs the arc-length table.
6. **Forgetting to normalise.** The ε-step vector is tiny (length about 0.006 in Q7). Normalise it before the cross product or before offsetting by the half width.
7. **Using the full width.** Each edge of the road is half the width from the centre line.
8. **Second segment = t from 0.1 to 0.2**, not 0.2 to 0.3, when there are 10 segments.
9. **Blend shape formula with the pose instead of the difference.** M = N + Σ wᵢ·Dᵢ with Dᵢ = Pᵢ − N. Adding Pᵢ itself would double the mesh. The weights do not need to sum to 1.
10. **Mixing up rigging, skinning and animating.** Rigging builds the skeleton, skinning (binding) computes the weights, animating moves the joints.
11. **Reading LBS backwards.** Bᵢ⁻¹ is the fixed inverse of the T-pose transformation; Bᵢ(t) is the current frame's transformation.
12. **Mixing up C1 and G1.** Aligned handles give G1 (same direction). Only mirrored handles (same direction and same length) give C1. Broken is C0.
13. **Hermite and B-spline details.** In the Hermite matrix the inputs are P0, v0, P1, v1, and P1 is the end point. A B-spline does not pass through its control points.
14. **FK and IK reversed.** Forward: angles → position. Inverse: position → angles.
15. **IK angle confusion.** In slide 84 the cosine rule gives the inside angle 180° − θ2, not θ2. Keep the calculator in degrees if the answer is in degrees.
16. **UV errors.** Divide pixel positions by the atlas size, and measure from the corner whose UV is (0, 0). 300 pixels up in a 1024 atlas is v = 0.293, not 300.
17. **Leaving out mesh data.** With lighting, a mesh needs normals. With a texture, it needs UVs. With the wrong winding order the face is invisible.
18. **State machine, blend tree and layer.** Which clip plays; how whole-body clips are mixed by a parameter; how part of the body plays something else.
19. **Generic answers.** "Use animation" earns nothing. Name the technique (blend shapes, Bezier curve, lerp, IK) and say where it is used.

---

## Check yourself

1. (MCQ) Which of the 12 principles of animation is linked on the slides to ease-in, ease-out motion? A. Anticipation  B. Slow In and Slow Out  C. Arc  D. Staging
2. (MCQ) Why are all the frames of a 2D character stored on one sprite sheet? A. To make the frames bigger  B. To reduce IO operations  C. To allow rotation  D. To avoid key frames
3. (Calc) An object moves linearly from (2, 4, 0) to (10, 0, 8) in 4 s. Where is it after 3 s?
4. (Calc) A panel slides from x = 0 to x = 200 pixels in 1 s with the ease-in function f(t) = t². Where is it at 0.5 s? Where would it be with linear motion?
5. (Calc) Triangle P_A = (0, 0), P_B = (6, 0), P_C = (0, 3). Find the barycentric coordinates (u, v, w) of P = (2, 1).
6. (Calc) One vertex of a face is at (1, 2, 0) in the neutral model, at (1, 3, 0) in pose 1 and at (2, 2, 0) in pose 2. Where is it for w₁ = 0.5, w₂ = 0.2?
7. (Short) In Dᵢ = [D_iA, 0, 0, D_iD, …], why are some entries 0, and what does that allow?
8. (Calc) A vertex p = (4, 1) has weight 0.4 to joint A and 0.6 to joint B. Joint A does not move. Joint B's T-pose transformation is a translation by (3, 0) and in the current frame it is a translation by (3, 2), with no rotation. Find p(t) with linear blend skinning.
9. (MCQ) Computing the weights that tie mesh vertices to skeleton joints is called A. Key framing  B. Tweening  C. Skinning (binding)  D. Motion matching
10. (Short) A character must keep running while slashing with a sword. Which tool do you use, and what is the mask value α for the leg joints and for the arm joints in B_blended = (1 − α)·B_base + α·B_layer, if running is the base?
11. (Calc) Quadratic Bezier with P0 = (0, 0), P1 = (2, 4), P2 = (6, 0). Find B(0.5) and the tangent at t = 0.5.
12. (Calc) Use de Casteljau to find B(0.5) for the cubic P0 = (0, 0), P1 = (4, 0), P2 = (4, 4), P3 = (8, 4). Show every level.
13. (MCQ) An open Bezier spline made of 5 cubic segments has how many control points? A. 15  B. 16  C. 20  D. 21
14. (Calc) A cubic segment ends with P2 = (2, 3), P3 = (5, 5). Where must the next segment's first handle Q1 be for a mirrored (C1) joint? What continuity do "aligned" and "broken" give?
15. (Short) Give the two reasons from the slides against modelling a long road with one Bezier curve that has many control points.
16. (Calc) An arc-length table reads: t = 0, 0.25, 0.5, 0.75, 1 with total distances 0, 3, 5, 8, 12. An object starts at t = 0 and moves at 2 units/s. What is t after 3.25 s?
17. (Calc) Two-link arm as on slide 84 with L1 = L2 = 5 and target (X, Y) = (6, 0). Find θ2 and θ1.
18. (MCQ) Which statement is true? A. A B-spline passes through all its control points  B. FFD is also known as lattice deformation  C. Grid deformation is smoother than FFD  D. A Hermite segment is defined by four points on the curve
19. (Short) State the difference between forward and inverse kinematics, and say which IK approach suits a 20-joint tail.
20. (Short) Name three of the features used to match motions in motion matching. In the lab's 2D blend tree, what do Pos X and Pos Y stand for?

### Answers

1. **B.** Slide 6: "Slow In and Slow Out (Ease-in, ease-out motion): needs time to accelerate and slow down".
2. **B.** Slide 7: "we store all the animation onto the same sprite sheet to reduce IO operation".
3. t = 3 ÷ 4 = 0.75. P = 0.25·(2, 4, 0) + 0.75·(10, 0, 8) = (0.5 + 7.5, 1 + 0, 0 + 6) = **(8, 1, 6)**.
4. f(0.5) = 0.25, so x = 0.25·200 = **50 pixels**. Linear: 0.5·200 = 100 pixels. Ease-in starts slowly, so it is behind.
5. Whole area = ½·6·3 = 9. Area(P, P_B, P_C) = ½·|(4, −1) × (−2, 2)| = ½·|8 − 2| = 3, so u = 1/3. Area(P_A, P, P_C) = ½·|(2, 1) × (0, 3)| = ½·6 = 3, so v = 1/3. Area(P_A, P_B, P) = ½·|(6, 0) × (2, 1)| = ½·6 = 3, so w = 1/3. **(1/3, 1/3, 1/3)**: P is the centroid. Check: (0 + 6 + 0)/3 = 2, (0 + 0 + 3)/3 = 1.
6. D₁ = (0, 1, 0), D₂ = (1, 0, 0). M = (1, 2, 0) + 0.5·(0, 1, 0) + 0.2·(1, 0, 0) = **(1.2, 2.5, 0)**.
7. Those vertices are not used by that shape: they are in the same place in the pose as in the neutral model, so Pᵢ − N = 0. Because each shape changes only its own vertices, different shapes can be mixed together.
8. Joint A: stays (4, 1). Joint B: B⁻¹·p = (4, 1) − (3, 0) = (1, 1); B(t) moves it to (1, 1) + (3, 2) = (4, 3). p(t) = 0.4·(4, 1) + 0.6·(4, 3) = (4, 0.4 + 1.8) = **(4, 2.2)**.
9. **C.** Slide 32: "Getting the skeletal weight for a mesh is called binding or more specifically skinning".
10. An animation layer with a mask. Legs: α = 0 (keep the base, running). Arms and upper body: α = 1 (take the layer, slashing).
11. B(0.5) = 0.25·(0, 0) + 0.5·(2, 4) + 0.25·(6, 0) = **(2.5, 2)**. B′(0.5) = 2·0.5·(2, 4) + 2·0.5·(4, −4) = (2, 4) + (4, −4) = (6, 0). Tangent = **(1, 0)**.
12. Level 1: Q0 = (2, 0), Q1 = (4, 2), Q2 = (6, 4). Level 2: R0 = (3, 1), R1 = (5, 3). Level 3: **B(0.5) = (4, 2)**.
13. **B.** 3m + 1 = 3·5 + 1 = 16, because neighbouring segments share an end point.
14. Q1 = 2·P3 − P2 = (10, 10) − (2, 3) = **(8, 7)**. Aligned gives G1 (tangent direction continuous). Broken gives C0 (position only).
15. "Every control point has global influence": moving one point changes the whole curve. "Rising computational complexity, many lerps": the cost per sample grows quickly with the number of control points.
16. s = 2 × 3.25 = 6.5, between 5 (t = 0.5) and 8 (t = 0.75). f = (6.5 − 5) ÷ (8 − 5) = 0.5. t = 0.5 + 0.5·0.25 = **0.625**.
17. d = 6, θt = 0°. cos(180° − θ2) = (25 + 25 − 36) ÷ 50 = 0.28, so 180° − θ2 = 73.74° and **θ2 = 106.26°**. cos(θ1 − θt) = (25 + 36 − 25) ÷ (2·5·6) = 0.6, so **θ1 = 53.13°**. Check: elbow = (3, 4); the second link points at 53.13° − 106.26° = −53.13°, so tip = (3 + 3, 4 − 4) = (6, 0).
18. **B.** Slide 64. A is false (a B-spline usually passes through none), C is reversed, and a Hermite segment uses two points and two velocities.
19. Forward kinematics: given the joint angles, compute the end effector's position. Inverse kinematics: given the wanted end effector position, compute the joint angles. A 20-joint tail is a complex linkage with many angles, so use the numeric approach: at each time step move the joints a little toward the goal.
20. Any three of: feet positions, feet velocities, hip velocity, future trajectory positions and directions. Pos X is the parameter movementHorizontal (−1 left, 0 straight, 1 right) and Pos Y is the parameter speed.


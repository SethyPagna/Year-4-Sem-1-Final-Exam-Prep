# COMP4122 — Glossary: every word in plain words

> Look a word up here whenever a note uses a term you do not know.
> Each entry has a plain meaning, a tiny example, and the place where it is taught ("Basics" means `0a - Basics From Zero.md`; "Lec 03" means the note for lecture 3 in `Lecture notes/`).
> Personal study notes. Not official course material.

There are 783 entries, in A to Z order. Short forms such as NDC, FOV and SLERP are listed under their letters. On a computer, press Ctrl + F and type the word to jump to it.

**Jump to:** [0-9 and symbols](#0-9-and-symbols) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w) · [X](#x) · [Y](#y) · [Z](#z)

---

## 0-9 and symbols

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **12 Principles of Animation** | A list of rules, from two Disney animators, that make motion look alive. | Squash and stretch makes a ball look soft. | Lec 02 |
| **3D Gaussian splatting** | Storing a scene as many soft, coloured 3D blobs. | For interest only; can run in Unity or Unreal. | Lec 11 |
| **8-DOP** | A box with its corners cut off. It fits tighter than an AABB but needs more comparisons. | A box with trimmed corners. | Lec 10 |
| **80/20 rule** | The rule that 20% of users give 80% of the sales. | Of 40,000 players, 8,000 give 80% of the sales. | Lec 04 |

---

## A

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **A*** | Short for A star. Dijkstra plus a heuristic. It expands the smallest f = g + h. | Searches toward the target. | Lec 09, Labs |
| **A atop B** | A Porter-Duff rule: A is painted on B but clipped to B's shape. The output alpha is B's alpha. | A scorch mark painted on a sprite, not spilling outside it. | Lec 07 |
| **A over B** | A Porter-Duff rule: A in front, and B shows where A does not cover it. Output alpha is α_A + α_B·(1 − α_A). | The normal way to draw glass in front of something. | Lec 07 |
| **AABB** | Short for axis-aligned bounding box. A box that never rotates, stored as a min corner and a max corner. | Min (0, 0, −1) and Max (4, 2, 1). | Lec 10, Lec 11 |
| **Acceleration (a)** | How fast velocity changes, in metres per second each second. Acceleration against the direction of motion slows an object. | A car from 0 to 20 m/s in 4 s: a = 5 m/s². | Lec 10 |
| **Achiever** | Bartle type that acts on the world: wants points, levels, badges and equipment. | Collecting every badge. | Lec 04 |
| **Action (tree node)** | A behaviour tree node that does something. | One Hand Grasp. | Lec 09 |
| **Actor** | In Unreal, any object that can be interacted with. | A door in the dungeon is an Actor. | Labs |
| **Actor, Pawn, GameMode (Unreal)** | Actor: anything placed in a level. Pawn: an Actor a player or AI controls. GameMode: the rules of the level. | GameMode picks which Pawn the player starts as. | Lec 04 |
| **AddVoxel** | The helper that adds one cube to a mesh. It adds 36 vertices. | Six faces times six corners. | Labs |
| **Admissible** | A heuristic that never guesses more than the true remaining cost. | Needed for A* to be shortest. | Lec 09 |
| **Aesthetics** | The feelings and experience the game causes in the player. The most visible of the four elements. | The excitement of speed in a racing game. | Lec 01 |
| **Aesthetics (MDA)** | The feelings the game aims to give the player. It does not mean graphics. | Shock, calm, fear. | Lec 04, Lec 12 |
| **Agency** | The player's power to make choices that change what happens. | In a game you decide Sonic's moves. In a film you only watch. | Lec 04, Lec 12 |
| **Agent** | A character that the computer controls. | An enemy guard. | Lec 09 |
| **Aggregated rotation** | Two or more turns combined into one quaternion. | q_W = q_B q_A. | Lec 08 |
| **AI** | Short for artificial intelligence. Here it means the computer controls characters. | Other racing cars that drive themselves. | Lec 01 |
| **AIGC** | Short for AI-generated content. Content made by a model that learned from data. It is not PCG. | A tool that turns a text prompt into a 3D fox. | Lec 06 |
| **Albedo** | The base colour of a surface. | Written k_d in the lighting formulas. | Lec 03, Lec 07 |
| **Algorithm** | A list of exact steps that solves a problem. | The steps of A* for finding a path. | Basics, Lec 06 |
| **Alpha (α)** | Opacity of a colour. 1 is solid and 0 is invisible. | Alpha 0.5 is half see-through glass. | Lec 07 |
| **Alpha blending** | Mixing the new colour and the old colour by the new object's alpha: c_out = α_s·c_s + (1 − α_s)·c_d. | Red at alpha 0.5 over blue gives (0.5, 0, 0.5). | Lec 07 |
| **Amplitude** | A multiplier on the output. Higher means taller terrain. | Amplitude 10 turns noise 0..1 into heights 0..10. | Lec 06 |
| **Analytic IK** | Solving joint angles with formulas in one step. It suits a few joints. | A two-bone arm with the cosine rule. | Lec 02 |
| **Anchor** | A point on a spline where two pieces meet; the curve passes through it. | The blue points on the slide's loop. | Lec 02 |
| **Animation Blueprint** | The Unreal asset that decides which pose a character shows. | It holds an EventGraph and an AnimGraph. | Labs |
| **Animation clip** | One stored animation, such as a walk cycle. | A 1-second running loop. | Lec 02 |
| **Animation layer** | A second animation applied on top of the first, often on part of the body only. | Slashing arms over running legs. | Lec 02 |
| **Animation state machine** | Boxes (states) joined by arrows (transitions) with conditions that decide which clip plays. | Idle changes to Walking when speed is above 0.1. | Lec 02 |
| **AnimationCurve** | A curve drawn in Unity's inspector that sets timing; flat ends make a platform wait. | Ease-in-out for a moving platform. | Lec 02, Labs |
| **Animator Controller** | The Unity asset that holds the state machine for a character. | It is assigned to the Animator component. | Lec 02, Labs |
| **Anti-aliasing** | Smoothing jagged staircase edges by sampling more information around each pixel. | Blend an edge pixel with its background. | Lec 03 |
| **Anti-clockwise** | Turning the opposite way to a clock. In this course it is a negative angle. | Rotate anti-clockwise by 10° means θ = −10°. | Lec 01 |
| **Anxiety zone** | The area above the flow channel, where challenge is too high for your skill. | Point A3: a boss that is far too hard. | Lec 12 |
| **Arbitrary axis** | Any line in space, not only x, y or z. | A line through (1, 0, 0) parallel to z. | Lec 08 |
| **Arc length** | The length of a curve measured along the curve. | Found by adding short straight pieces between samples. | Lec 02 |
| **Arc-length table** | A list of t values with the total distance from the start at each. | t = 0.5 may match distance 3.2255. | Lec 02 |
| **arccos** | The opposite of cos. It gives the angle back. On a calculator it is the key cos⁻¹. | arccos(0.5) = 60°. | Basics, Lec 01, Lec 08 |
| **Area3D** | A Godot trigger volume. It detects bodies and blocks nothing. | A pellet detects the player. | Labs |
| **Array** | A row of boxes with one name. Each box has a number called its index, starting at 0. | heights = [4, 7, 5], so heights[0] is 4. | Basics |
| **Aspect ratio** | The screen width divided by the screen height. | 1600 / 900 = 1.7778. | Lec 03, Lec 11 |
| **Association** | The mind joins two things that are shown next to each other. | A child's face next to a burger looks hungry. | Lec 01 |
| **Atari crash (1983)** | The collapse of the video game market after too many poor games. Revenue fell 97% by 1985. | E.T. was made in about five weeks. | Lec 12 |
| **Attention** | The gate that decides which information moves on to working memory. | You do not notice a string of letters at the screen's corner. | Lec 12 |
| **Attention map** | A list of everything on screen that asks for the player's attention at one time. | Eight labels on a strategy-game screen. | Lec 12 |
| **Attribute** | One current fact the AI looks at. | Low health. | Lec 09 |
| **Autotelic experience** | An activity that is its own reward. | You play a song for the joy of playing it. | Lec 12 |
| **Avatar** | A Unity map from a model's bones to Unity's humanoid skeleton. | Made from the Idle file in the lab. | Lec 02 |
| **Axis** | One of the directions used to measure position: x, y or z. The plural is axes. | In Unity, x is right, y is up and z is forward. | Basics |
| **Axis-angle** | A turn described by a line to turn about and an angle to turn by. | 90° about the z axis. | Lec 08 |

---

## B

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **B-spline** | A spline where each control point affects only a short part and the curve usually misses the points. | Moving one point changes only nearby pieces. | Lec 02 |
| **Back-face culling** | The computer does not draw a triangle when you see its back side. | A triangle listed the wrong way vanishes when viewed from the front. | Lec 06 |
| **Back-propagate (design)** | Decide the target feeling first, then plan dynamics, then design mechanics. | Choose "fear then relief" before writing puzzle rules. | Lec 12 |
| **background_z** | The eye depth of the solid scene behind the shield. It comes from the depth texture. | 4.3 units for the ground behind a shield at 4.0. | Lec 07, Labs |
| **Backpropagate the design** | Design backwards: choose the feeling first, then the behaviour, then the rules. | Want Fellowship, so make revives need a teammate. | Lec 04 |
| **Bake** | Build the NavMesh from the level before the game runs. | Press Bake in Unity. | Lec 09, Lec 11 |
| **Baked** | Calculated once in advance, not while the game runs. | A probe's reflection does not show objects moved later. | Lec 07 |
| **Baked physics** | A simulation run once and saved as an animation that is simply played back. | A tower collapse in a cutscene. | Lec 10 |
| **Bank angle** | How far the wings are tilted from level. | A plane leaning into a turn. | Lec 08 |
| **Bartle's player types** | Four motives for playing: Killer, Achiever, Socializer, Explorer. Based on acting or interacting, players or world. | A guild chat fan is a Socializer. | Lec 04 |
| **Barycentric coordinate** | Three weights (u, v, w) that sum to 1 and show how much each triangle corner counts at a point. | P = (1, 1) in the example gives (0.5, 0.25, 0.25). | Lec 03 |
| **Barycentric coordinates** | Three weights (u, v, w) that add to 1 and place a point inside a triangle. | The centre of a triangle has (1/3, 1/3, 1/3). | Lec 02 |
| **Bearing** | The compass direction the nose points to. | Heading north is 0°, east is 90°. | Lec 08 |
| **Behavior Tree** | The AI's decision logic, drawn as a tree. | The slime roams or pursues the player. | Labs |
| **Behaviour tree** | A tree of tasks run from the root, left to right, that sets the order of tasks. | Fetch object: know where, then grasp. | Lec 09 |
| **Belonging-Love need** | Having friends, family and a group. It is the middle layer. | Joining a guild. | Lec 04 |
| **Bend spring** | A cloth spring joining each mass to the mass two steps away. It resists folding. | It skips the middle mass. | Lec 10 |
| **Bernstein basis polynomial** | The weight of one control point at parameter t, for example 3(1 − t)²t. | The four cubic weights always add to 1. | Lec 02 |
| **Bezier curve** | A smooth curve defined by control points and a parameter t from 0 to 1. | A road drawn from three picked points. | Lec 02, Lec 06 |
| **BFS** | Short for breadth-first search. It explores in rings of equal steps. | All cells 1 step away, then 2 steps. | Lec 09, Labs |
| **Bilinear interpolation** | A LERP along x twice, then a LERP along y once, to find a value inside a grid cell. | Corners 2, 6, 4, 10 with tx 0.25 and ty 0.5 give 4.25. | Lec 06 |
| **Billboard** | A flat picture placed in the 3D world, normally turned to face the camera. It is cheap to draw. | A flat tree picture far from the road. | Lec 01 |
| **Binormal** | The sideways arrow across a road, found as normal × tangent. | Normal (0,1,0) and tangent (0,0,1) give binormal (1,0,0), which is right. | Lec 06 |
| **Blackboard** | The tree's memory: a table of facts that nodes read and write. | SeeingPlayer = true. | Lec 09, Labs |
| **Blend shape** | A stored list of offsets, one per vertex, from the neutral mesh. Also called morph target or shape key. | A smile stored as upward offsets at the mouth corners. | Lec 02 |
| **Blend Space** | Unreal's version of a blend tree. | Axes HorSpeed and Speed. | Labs |
| **Blend Tree** | A node in Unity that mixes several clips by the values of parameters. | Speed 3 mixes walking and running. | Lec 02, Labs |
| **Blinn-Phong shading** | Phong with the half-way vector H in place of R: the highlight uses N·H. | H = (L + V)/‖L + V‖. | Lec 03 |
| **Blockout (greybox)** | A level built from plain boxes to test layout before any art is made. | Boxes for rooms, with a mannequin for scale. | Lec 04 |
| **Bloom** | A soft glow around bright regions of an image. | Light strips in a corridor glow when bloom is on. | Lec 07 |
| **Blue Ocean Strategy** | Find new customers instead of fighting rivals on the same ground. | Wii and DS aimed at non-gamers. | Lec 12 |
| **Blue shell** | A Mario Kart item that hits the player in first place. It is a designed catch-up tool. | The leader is knocked over, so others can catch up. | Lec 12 |
| **Blueprint** | Node-based scripting in Unreal. It is also a reusable class. | The RoomDoor Blueprint loads a room. | Labs |
| **Boid** | One bird-like agent in a flock. | One fish in a school. | Lec 09 |
| **Boredom zone** | The area below the flow channel, where challenge is too low for your skill. | Point A2: you improved but the game stayed easy. | Lec 12 |
| **Boss** | A strong enemy at the end of a section. It gives a rapid difficulty increase. | A big monster at the end of a dungeon. | Lec 12 |
| **Bounding volume (BV)** | A simple shape that completely contains an object. If two do not overlap, the objects inside do not touch. | A box around a character. | Lec 10 |
| **Bowyer-Watson algorithm** | A method that adds seeds one by one, deleting triangles whose circumcircle holds the seed, to build a Delaunay triangulation. | Super triangle, add seeds, delete super triangle. | Lec 10 |
| **Broad phase** | A cheap first step that removes pairs of objects that cannot touch. | Compare boxes, not detailed meshes. | Lec 10 |
| **Broken, aligned, mirrored** | Handles that are free (C0), on one line (G1), or on one line with equal length (C1). | Mirrored: Q1 = 2·P3 − P2. | Lec 02 |
| **BVH** | Short for bounding volume hierarchy. A tree of boxes inside boxes. Skip a subtree if its box is not hit. | Box A holds box B and box C. | Lec 10, Lec 11 |

---

## C

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **C0, G1, C1** | Joins that match in position only (C0), in direction too (G1), or in direction and speed (C1). | Mirrored handles give C1. | Lec 02 |
| **Cage** | A coarse closed shape around an object. Each vertex has weights on the cage vertices. | A rough wire frame around a horse. | Lec 02 |
| **camCoord** | The point on the image plane, one unit in front of the camera, that the ray goes through. | (0.8889, 0.5, 1) for pixel (720, 405). | Lec 11 |
| **Camera matrix (C)** | The camera's world transform: where it stands and how it is turned. | For rotated then moved, C = T_c·R_c. | Lec 03 |
| **Capsule** | A cylinder with round ends. It is the usual collider for a game character. | A standing player with a round head and feet. | Lec 10, Lec 11 |
| **Cartridge** | A plastic game card that plugs into a console. It reads fast but holds little. | An N64 cartridge holds 64 MB. | Lec 12 |
| **Casual gamer** | Any player who is not hardcore. Plays short sessions and wants simple controls. | A one-minute puzzle level on a phone. | Lec 04 |
| **CCD** | Short for continuous collision detection. Tests that cover the whole motion, not only snapshots. | Unity Continuous mode for fast bullets. | Lec 10 |
| **Cell** | One small square of a map grid. | Cell (3, 3). | Lec 09 |
| **Centre (C)** | The middle point of a sphere. | C = (0, 1, 5) in the main example. | Lec 11 |
| **Centre of mass (centroid)** | The one point that stands for the whole object in a rigid body simulation. | A hammer balances at its centre of mass. | Lec 10 |
| **Chain of convexities** | Many diamonds in a row. Narrow points are fixed, and wide parts give freedom. | A story with free exploration between key scenes. | Lec 12 |
| **Challenge** | MDA aesthetic: overcoming difficulty and mastering a skill. "Game as obstacle course". | A hard boss fight. | Lec 04 |
| **Character editor** | A screen with sliders where the player reshapes a character. Each slider sets one blend shape weight. | A nose-length slider set to 0.4. | Lec 02 |
| **CharacterBody3D** | A Godot body moved by code with move_and_slide(). | The yellow Pac-Man player. | Labs |
| **Chunk** | A box of voxels (10×10×10 in the lab) that has one mesh. World → Chunks → Voxels. | The game builds only the chunks near the player. | Lec 06, Labs |
| **Circumcircle** | The circle that passes through all three corners of a triangle. | Triangle (0, 0), (4, 0), (0, 4): centre (2, 2), radius 2.828. | Lec 10 |
| **Civilian airplane** | A passenger plane. Its nose never points straight up or down. | It keeps pitch small, so pitch can be the middle axis. | Lec 08 |
| **Clamp** | Force a number to stay inside a range. | Keep pitch between −89° and +89°. | Lec 08 |
| **Clip space** | The four-number result of the projection matrix, v_clip = P·v_view, where clipping happens. | w_clip equals z_view. | Lec 03, Lec 07 |
| **Clockwise** | Turning the same way as the hands of a clock. In this course it is a positive angle. | Rotate clockwise by 20° means θ = +20°. | Lec 01 |
| **Coefficient of restitution (e)** | How bouncy a collision is. 0 means no bounce and 1 means a perfect bounce. | e = 0.5 loses part of the speed. | Lec 10 |
| **Cognitive dissonance** | The bad feeling when what you believe and what you do do not match. | You think smoking is unhealthy, but you smoke. | Lec 12 |
| **Cognitive domains (five)** | Five kinds of thinking games use: planning, calculation, concentration, speed and accuracy, remembering. | Shooters need speed. Puzzles need calculation. | Lec 12 |
| **Cognitive overload** | More things to track than working memory can hold. | Twelve button commands shown for four seconds. | Lec 12 |
| **Coherent noise** | Random-looking values that are smooth: nearby inputs give nearby outputs. | Hills where neighbouring points have similar heights. | Lec 06 |
| **Collider** | A simple invisible shape used to check when objects touch. | A box collider around a crate. | Basics, Lec 01, Labs |
| **Collision primitive** | A simple maths shape, such as a sphere or box, used for collision instead of the full mesh. | A box around a crate. | Lec 10 |
| **Commutative** | An operation where the order does not change the result. Matrix multiplication is not commutative. | 2 + 3 = 3 + 2, but T·R is not R·T. | Lec 01 |
| **Complex number** | A number a + bi with a real part a and an imaginary part b. Multiplying by one can turn a 2D point. | (3 + 2i)(1 + 4i) = −5 + 14i. | Lec 08 |
| **Complex plane** | A flat picture where a + bi is the point (a, b). | 3 + 4i is the point (3, 4). | Lec 08 |
| **Component** | A part you attach to an object to give it an ability. | A Collider component gives an object a solid shape. | Basics, Labs |
| **Component (projection)** | How much of one vector goes along another vector. | How fast a car moves along the road. | Lec 01 |
| **Compute shader** | A GPU program that does general calculations for many items at once, not pixels. | Physics for thousands of balls. | Lec 10 |
| **Concave** | A shape with a dent or hole. Some lines between two points leave the shape. | A truck with a hollow under its body. | Lec 10 |
| **Concept art** | Early drawings that show how the game should look and feel. | Three sketches of one city before building. | Lec 04 |
| **Condition** | A yes-or-no test written on an arrow. | see true. | Lec 09 |
| **Conjugate** | The same number with the sign of every i, j, k part flipped. Written q* or z*. | The conjugate of 3 + 4i is 3 − 4i. | Lec 08 |
| **Constant angular velocity** | Turning at the same speed all the time. | SLERP steps cover equal angles. | Lec 08 |
| **Constant speed** | Covering the same distance in every second. On a Bezier curve it needs the arc-length table. | A car that never speeds up on a bend. | Lec 02 |
| **Contact point** | The place where two shapes touch. | The centre dropped onto the plane, c − k·n. | Lec 10 |
| **Continuous feedback** | Feedback that keeps coming while the player acts, not only at the end. | A Swiffer cloth gets dirty while you clean. | Lec 01 |
| **Control point** | A point you move by hand; other points follow it through weights. | The middle point that bends a road. | Lec 02 |
| **Convex** | A shape with no dents: any two inside points join by a line that stays inside. | A square is convex. A crescent is not. | Lec 09, Lec 10 |
| **Convex hull** | The tightest convex shape wrapped around a mesh. | Like shrink wrap around a rock. | Lec 10 |
| **Convexity** | A diamond shape: one choice, then many choices, then one choice again. | FTL's map of sectors. | Lec 12 |
| **Coordinate** | A number that says how far along one direction a point is. | In (2, 3, 5) the three coordinates are 2, 3 and 5. | Basics |
| **Core loop (extra)** | The short cycle of actions the player repeats all game. | Hunt, gather, craft in Monster Hunter. | Lec 12 |
| **Core module (GEQ)** | The GEQ question set about how you felt while playing. You fill it in after play. | "I felt skilful" or "I felt challenged". | Lec 12 |
| **Corner cutting** | A diagonal step past the corner of a blocked cell. The lecture does not allow it. | No diagonal past a river cell. | Lec 09 |
| **cos θ** | The cosine of an angle. A number between −1 and 1 that is 1 at 0° and 0 at 90°. | cos 60° = 0.5. | Lec 01 |
| **Cosine rule** | A triangle rule: c² = a² + b² − 2ab·cos(angle between a and b). | Gives the elbow angle from three side lengths. | Lec 02 |
| **CPU** | The computer's general "brain" chip. It runs the rules of the game. | The CPU runs your scripts every frame. | Basics |
| **Cross product** | An operation on two vectors that gives a new vector at a right angle to both. | (1, 0, 0) × (0, 1, 0) = (0, 0, 1). | Basics, Lec 01, Lec 06, Lec 08, Lec 11 |
| **CSG** | Short for constructive solid geometry: building shapes by union, intersection and subtraction. | Drill holes in a cube by subtracting cylinders. | Lec 11 |
| **Cube map** | Six square images that form the inside of a cube. It is looked up by a direction. | A sky picture all around the viewer. | Lec 07 |
| **Cubic Bezier** | A Bezier curve with 4 control points. It has two handles that set both end directions. | The pieces of a spline. | Lec 02 |
| **Cumulative length** | The total length walked so far along a curve, adding each segment. | Segments of 1.5, 2.0, 1.0 give 0, 1.5, 3.5, 4.5. | Lec 06 |

---

## D

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **d** | The shortest distance from the sphere centre to the ray. | d = 1 means the ray passes 1 unit from the centre. | Lec 11 |
| **D(n)** | The cheapest known cost from the start to node n. | D(A) = 0 at the start. | Lec 09 |
| **Damping** | A force against the velocity (F = −c·v) that removes energy, so motion dies out. | A swing slows because of air. | Lec 10 |
| **de Casteljau algorithm** | A method that lerps neighbouring control points again and again until one point is left. | Four points give 3, then 2, then 1 lerps. | Lec 02 |
| **Decal shader** | A shader that projects a texture onto a surface through a hidden box. | Bullet holes on a wall. | Lec 07 |
| **Decision node** | A box in a decision tree that asks one question. | Is health low? | Lec 09 |
| **Decision tree** | A flowchart of questions that ends in an action. It has no memory. | Dead? Enemy seen? Low health? Then Retreat. | Lec 09 |
| **Decorator** | A gate on a branch that lets it run only if a fact is true. | Run only if SeeingPlayer is set. | Lec 09, Labs |
| **Deduction** | Reaching a conclusion by logic, such as guessing the next item in a pattern. | Circle, triangle, circle, triangle, circle: next is a triangle. | Lec 01 |
| **Deferred rendering** | Find the seeable fragments first, then compute the colour only for those. | Better with many lights; needs more memory. | Lec 03 |
| **Degree** | A unit for angles. A full turn is 360 degrees. | A quarter turn is 90°. | Basics |
| **Degree of freedom** | One independent way to move or turn. A free 3D turn has three. | Pitch, yaw and roll are three. | Lec 08 |
| **Delaunay triangulation** | Triangles joining the seeds so that no seed lies inside any triangle's circumcircle. | Output of Bowyer-Watson. | Lec 10 |
| **Delta time (Δt)** | The time that passed since the last frame. | Speed 10 metres per second and Δt = 0.02 gives 0.2 metres this frame. | Basics |
| **deltaDepth** | The lab's gap value: background_z minus my_z. It is the distance from the shield to the solid scene behind. | 0 where the dome touches the ground. | Lec 07, Labs |
| **Density** | A number at each grid corner. Its sign says if the corner is inside or outside the ground. | Positive means ground and negative means air in the note's code. | Lec 06, Lec 11 |
| **Depth peeling** | Drawing see-through layers one at a time, rejecting layers already captured, then blending them back to front. | Four see-through surfaces on one pixel become four layers. | Lec 07 |
| **Depth texture** | The z-buffer given to a shader as a picture it can read. In Unity it is _CameraDepthTexture. | A grey image: dark for near surfaces, light for far ones. | Lec 07, Labs |
| **Design bible** | One huge text document, 100 or more pages. Definitive but hard to update and search. | The GTA 1 design document. | Lec 04 |
| **Design wiki** | A website of many small linked pages that the team edits. It hides design relationships. | The Spore design wiki. | Lec 04 |
| **Designable** | A designer can tune the behaviour and predict what it will do. | "Notice the player after two seconds" is easy to set. | Lec 09 |
| **Destination** | In blending, the colour already in the frame buffer before the new object arrives. | The wall behind the glass pane. | Lec 07 |
| **DFS** | Short for depth-first search. It continues from the newest cell, so success is luck. | It runs up the map away from B. | Lec 09 |
| **Diablo health globe** | A ball dropped by a monster that heals the player. It was the fourth fix for potion spamming. | Kill a monster, walk to the globe, heal. | Lec 01 |
| **Diagonal step** | A step across the corner of a cell. It costs 14. A straight step costs 10. | Up-right costs 14. | Lec 09 |
| **Difference pose Dᵢ** | The offsets Pᵢ − N of pose i from the neutral mesh. Vertices the pose does not use have 0. | Only mouth vertices have non-zero offsets in a smile. | Lec 02 |
| **Diffuse** | Light scattering from a surface in all directions. | Chalk or matt paper. | Lec 11 |
| **Digital prototype** | A prototype that runs on a computer. Closer to the final game but slower to build. | A grey-box level in Unreal. | Lec 04 |
| **Dijkstra** | A path search that expands the node with the lowest cost so far, in all directions. | It visits more nodes than A*. | Labs |
| **Dijkstra's algorithm** | Always expand the unvisited node with the smallest cost D from the start. It finds the shortest path. | Spreads like a growing circle. | Lec 09 |
| **Direction (D)** | The way a ray points, written as an arrow of length 1. | D = (0, 0, 1) points straight ahead. | Lec 11 |
| **Discovery** | MDA aesthetic: finding new places, secrets and rules. "Game as uncharted territory". | Finding a hidden shrine. | Lec 04 |
| **Discretize** | To cut a smooth value into a few flat steps. | NdotL > 0 ? 1 : 0 makes only two light levels. | Lec 07 |
| **Displacement (Δp)** | The change of position between two moments. In 3D it is a vector, so it has a direction. | Walk from 2 m to 8 m: Δp = 6 m. | Lec 10 |
| **Displacement map** | A texture that really moves vertices, usually along their normals. | A grey height map becomes mountains. | Lec 03 |
| **DLSS** | Short for Deep Learning Super Sampling: Nvidia's neural network that cleans noisy, low-ray images. | Few rays, then the network removes the grain. | Lec 11 |
| **DOF** | Short for degree of freedom: one number that a joint can change, an angle or a slide. | An elbow has one angle. | Lec 02 |
| **Dot product** | Multiply two vectors part by part and add. The result is one number that shows how much they point the same way. | (1, 2, 3) · (4, −5, 6) = 4 − 10 + 18 = 12. | Basics, Lec 01, Lec 06, Lec 08, Lec 09, Lec 10, Lec 11 |
| **Double or cut in half** | Problem method: change a number by a lot so the effect is clear. Example: Civilization. | Test 500 HP, not 950 HP. | Lec 04 |
| **Dramatic choice** | A choice that strongly connects to feelings. | Save your companion or the village. | Lec 12 |
| **Duplicate world** | A reflection method: build a flipped copy of the room behind a mirror. | The mirror room in Super Mario 64. | Lec 07 |
| **Dynamic difficulty adjustment (extra)** | The game changes its difficulty while you play, based on how you are doing. | Left 4 Dead alternates hordes and quiet stretches. | Lec 12 |
| **Dynamic object** | An object moved by forces and collisions. | A tumbling crate. | Lec 10 |
| **Dynamics** | Motion worked out from forces and mass. It is the full, more complex physics. | A crate that tumbles when you push it. | Lec 10 |
| **Dynamics (MDA)** | What actually happens during play when the mechanics react to the player and to each other. | Your sword breaks in a fight. | Lec 04, Lec 12 |

---

## E

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Ease-in, ease-out** | Ease-in starts slowly and ends fast. Ease-out starts fast and ends slowly. | A car leaving a stop is ease-in. | Lec 02 |
| **Easing function** | A function that reshapes t so motion speeds up or slows down instead of staying steady. | A menu slides in fast and stops gently. | Lec 02 |
| **Edge** | A line joining two nodes. It can have a cost. | A step between two neighbouring cells. | Lec 09 |
| **Edge function** | A sign test that tells on which side of a triangle edge a point lies. | All three tests positive means the point is inside. | Lec 03 |
| **Effect** | What an action changes in the world state. | Reload makes weaponLoaded true. | Lec 09 |
| **Eight kinds of fun** | Sensation, fantasy, narrative, challenge, fellowship, discovery, expression, submission. | Challenge fits Dark Souls. Discovery fits Breath of the Wild. | Lec 12 |
| **Elevation** | How high the nose points above the level line. | A plane climbing with its nose 10° up. | Lec 08 |
| **Emissive** | A material that glows. It should not be the main light source. | Add a point light of the same colour. | Labs |
| **Empathy** | The ability to feel what another person or character feels. | You feel sad for a sad-looking dog in a picture. | Lec 01 |
| **End effector** | The tip of a chain of joints, such as the hand, foot or gripper. | The hand that reaches a door handle. | Lec 02 |
| **Entry point** | An opening between two neighbouring blocks, used as a node. | A door between clusters. | Lec 09 |
| **eps** | A tiny number meaning close enough: below it, the ray counts as a hit. | Stop when SDF < 0.01. | Lec 11 |
| **ε (epsilon)** | A tiny step in t, such as 0.001, used to estimate direction. | Direction = (B(t + ε) − B(t)) normalised. | Lec 02 |
| **Error creep** | Small errors from each step that add up as the simulation runs. | An orbit that slowly grows bigger. | Lec 10 |
| **Escapism** | Stepping out of everyday life into a game. The lecture says it is not negative. | A tired worker relaxes on a farm game. | Lec 04 |
| **Euclidean distance** | The straight-line distance: 10 × √(dx² + dy²). | 3 and 2 gives 36.06. | Lec 09 |
| **Euler angles** | Three angles, one turn about each axis, applied one after another. They describe which way an object faces. | Nod, shake, tilt your head: three turns, three numbers. | Lec 08 |
| **Euler's method** | Next value = current value + step × current slope. It is used to move a simulation forward. | y(i+1) = y(i) + h·F(t(i)). | Lec 10 |
| **eulerAngles** | A rotation written as three angles in degrees. | Only y changes, so the cannon turns left or right. | Labs |
| **Evolutionary prototype** | A trial version that is kept and grown step by step into the real product. Good for technical systems. | A first working save system that is improved each week. | Lec 01, Lec 04 |
| **Expected value (EV)** | The average result if you repeat a choice many times. Add up chance × result for each outcome. | 80% of 32,000 plus 20% of 0 gives 25,600. | Lec 12 |
| **Explorer** | Bartle type that interacts with the world: wants to discover new areas. | Searching for hidden caves. | Lec 04 |
| **Expression** | MDA aesthetic: creating things and showing who you are. "Game as self-discovery". | Building a house in Minecraft. | Lec 04 |
| **Eye depth** | The distance from the camera to a point, measured along the camera's forward direction, in world units. | A tree 4 units in front of the camera has eye depth 4. | Lec 07 |

---

## F

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **f** | g + h, the estimated cost of the whole trip through this cell. | 38 + 30 = 68. | Lec 09 |
| **False positive** | A "maybe hit" that turns out not to be a real hit. | Two boxes overlap but the shapes inside do not. | Lec 10 |
| **Fantasy** | MDA aesthetic: pretending to be someone or somewhere else. "Game as make-believe". | Playing a dragon hunter. | Lec 04 |
| **Feature (motion matching)** | A number describing a frame, such as feet position, feet velocity, hip velocity or future trajectory. | Used to compare the current pose with the database. | Lec 02 |
| **Feature creep** | Adding more and more features that the game does not need. | Adding fishing and a card game to a racing game. | Lec 01 |
| **Feedback** | What the game shows or plays so the player knows what their action did. | A health bar drops when you are hit. | Lec 01, Lec 04 |
| **Fellowship** | MDA aesthetic: being and working with other people. "Game as social framework". | Talking and voting in Among Us. | Lec 04 |
| **FFD, lattice** | Short for freeform deformation: a 3D box of control points with smooth weights that bends what is inside. | A rubber duck squeezed by a box. | Lec 02 |
| **Finite state machine** | A set of states with rules to switch between them. | PLAYING, WON and LOST. | Labs |
| **Fitness function** | One number that scores how well a candidate did. | Distance travelled plus a bonus for finishing. | Lec 09 |
| **FixedUpdate()** | The Unity function for physics code. It runs at fixed intervals, 0.02 s by default. | 50 calls per second. | Lec 10, Labs |
| **Flat shading** | Each face has one even tone, so edges look sharp. | A dice with crisp edges. | Lec 06 |
| **Flip the design** | Keep the rules and numbers but change the wording from a loss to a gain. | WoW changed a 50% penalty into a 100% bonus. | Lec 12 |
| **Flipping the design** | Problem method: turn a cost into a reward. Example: Shovel Knight. | Skipping a checkpoint gives gold. | Lec 04 |
| **Flood fill** | Spread outward from the target, step by step, writing distances. | The target is 0, its neighbours 1. | Lec 09 |
| **Floor** | Round a number down to the whole number below it. | floor(−0.35) = −1 and floor(2.34) = 2. | Lec 06 |
| **Flow** | A state of full focus where you are effortlessly engaged. Also called being in the zone. | You play a level and lose track of time. | Lec 12 |
| **Flow channel** | The band on the challenge and skill graph where challenge matches skill. | A game that gets harder as you improve. | Lec 12 |
| **Flow field** | A grid where every cell holds the direction to step toward the target. Also called a Dijkstra map. | Arrows pointing to the castle. | Lec 09 |
| **Fog** | An effect that tints a pixel towards a fog colour, more strongly as depth grows. | Far objects in a pool look hazy and blue. | Lec 07 |
| **Force (F)** | A push or pull, measured in newtons. It follows F = m·a. | 10 N on a 2 kg crate gives a = 5 m/s². | Lec 10 |
| **ForceMode** | The Unity setting that chooses how a push is applied: Force, Acceleration, Impulse or VelocityChange. | Choose by mass use and time use. | Lec 10 |
| **Fortune's algorithm** | A fast method for Voronoi diagrams that works only in 2D. | A sweep line moving across the seeds. | Lec 10 |
| **Forward kinematics (FK)** | Joint angles in, end effector position out. | Angles 30° and 45° give a hand position. | Lec 02 |
| **Forward rendering** | Shade every fragment, then use the z-buffer to keep the nearest. | Hidden fragments are shaded for nothing. | Lec 03 |
| **FOV** | Short for field of view. The full opening angle of what can be seen. | An enemy with FOV 90° sees 45° each side. | Lec 01, Lec 09, Lec 11 |
| **FOV (field of view)** | The opening angle of the camera. A bigger angle shows more of the scene. | FOV 120 shows more than FOV 60. | Lec 03 |
| **FPS** | Short for frames per second. How many pictures the game draws each second. | 50 FPS means one frame lasts 1 ÷ 50 = 0.02 seconds. | Basics |
| **Fractal noise (fBm)** | Another name for noise made by adding several octaves. | Layered Perlin noise is a safe answer for terrain. | Lec 06 |
| **Fragment** | A pixel-sized piece of a triangle during drawing. Its colour is mixed from the corners with barycentric weights. | One pixel inside a red-green-blue triangle. | Lec 02, Lec 03, Lec 07 |
| **Fragment shader** | A program that runs once per fragment and decides its colour. It is also called the pixel shader. | Returns red for every fragment. | Lec 03, Lec 07, Labs |
| **Frame** | One complete picture. A game shows many each second, like a flip book. | At 60 frames each second, one frame lasts 0.0167 seconds. | Basics, Lec 09 |
| **Frame buffer** | The image being built for the screen, one colour per pixel. | The canvas on which each frame is painted. | Lec 07 |
| **Frame-rate independent** | Behaves the same on fast and slow machines, because movement is multiplied by the real frame time. | 15 m/s gives 15 m after 1 s at 30 or 120 frames. | Lec 10 |
| **Framing** | Wording the same facts as a gain or as a loss. This changes what people choose. | "Save 400" against "800 will die". | Lec 12 |
| **Frequency** | A multiplier on the input coordinate. Higher means bumps closer together. | Frequency 0.05 gives hills about 20 blocks wide. | Lec 06 |
| **Fresnel equations** | Physics that say how much light is reflected and how much passes through, by angle. | A lake looks like a mirror at a shallow angle. | Lec 11 |
| **FSM** | Short for finite state machine. The agent is in one state; conditions move it to another. | Ghost states: Roam, Chase, Evade. | Lec 09 |
| **Fullerton's player types** | A list of ten player types, not complete, from the book Game Design Workshop. | Competitor, Collector, Artist, Craftsman and more. | Lec 04 |
| **Fun** | The feeling of enjoying yourself. It is the goal of a game but too vague to design with. | "Make it fun" does not say what to build. | Lec 04 |
| **Function** | A named set of steps. It takes inputs and can give back a result. | area(3, 4) returns 12. | Basics |
| **FXAA** | Short for fast approximate anti-aliasing: find edges in the finished picture and blend them. Cheapest. | Can look a little blurry. | Lec 03 |

---

## G

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **g** | The exact cost from the start to this cell. | g = 24 + 14 = 38. | Lec 09 |
| **G-buffer** | Screen-sized images that store position, normal, albedo and specular for the deferred lighting pass. | Written by the first pass, read by the second. | Lec 03 |
| **Game AI** | Code that makes game characters look smart enough to be fun, not to always win. | A guard that notices you after two seconds. | Lec 09 |
| **Game design** | Making the many decisions about how a game looks, plays and feels. | Deciding how high a character jumps is a design decision. | Lec 01 |
| **Game engine** | A large ready-made program for building games. It can already draw, play sound and check collisions. | Unity, Unreal and Godot are the engines of this course. | Basics, Labs |
| **Game loop** | The steps the engine repeats every frame: read the input, update the world, draw the picture. | It runs 60 times each second at 60 FPS. | Basics |
| **Game references** | Known games that a designer studies before designing. "Game Design 101". | Study three farming games before making a fourth. | Lec 04 |
| **Game space** | The possibility spaces of all games put together. Designers search it for new fun regions. | Chess and checkers are known regions. | Lec 04 |
| **GameMode** | The Unreal object that governs the rules of the game. | Its Default Pawn Class sets the starting character. | Labs |
| **GameObject** | Unity's word for one thing in the scene. Unreal calls it an Actor. | A player, a tree, a light and a camera are all GameObjects. | Basics, Labs |
| **GDD** | Short for Game Design Document. The written description of the game. | One place where the team reads the decisions. | Lec 04 |
| **Generalist** | A person who can do many different kinds of work. | A small game team where each person does art and code. | Lec 01 |
| **Genetic algorithm** | Keep the best candidates, copy them with small random changes, and repeat. | Avatars improve over many generations. | Lec 09 |
| **Geodesic** | The shortest path on a sphere: an arc of a great circle. | A flight route curved on a globe. | Lec 08 |
| **Geometry shader** | An optional stage that takes a primitive and creates a new set of primitives. | Turns each triangle into a small pyramid. | Lec 03 |
| **GEQ** | Short for Game Experience Questionnaire. A standard survey where players rate how they felt, from 0 to 4. | "I felt bored": 0 means not at all, 4 means extremely. | Lec 12 |
| **Gimbal** | A ring that can spin about one axis. Three nested rings model three Euler angles. | A gyroscope holds rings inside rings. | Lec 08 |
| **Gimbal lock** | When the middle turn is 90°, two axes line up and one kind of turn is lost. | Pitch 90°: yaw and roll turn the same line. | Lec 08 |
| **Global illumination** | Lighting that adds light bounced off other surfaces. | Red walls tint nearby objects. | Lec 03 |
| **Global influence** | A control point that changes the whole curve when moved. One huge Bezier curve has this problem. | Moving one of 14 points bends everything. | Lec 02 |
| **Goal** | The world state the NPC wants to reach. | Enemy dead. | Lec 09 |
| **GOAP** | Short for goal-oriented action planning. The AI plans its action sequence with A*. | Draw weapon, reload, attack. | Lec 09 |
| **GPU** | The chip made for drawing. It does a huge number of small calculations at the same time. | Shaders run on the GPU. | Basics, Lec 08 |
| **Gradient vector** | An arrow that gives a slope direction. Perlin noise puts a random one on each grid point. | A red arrow pointing in a random direction at a grid corner. | Lec 06 |
| **Grammar** | Replacement rules: a symbol is rewritten into other symbols until only final ones remain. | <Dungeon> := Entrance <Rooms> <Boss> <Treasure>. | Lec 06 |
| **Graph** | A set of dots (nodes) joined by lines (edges). | A map where each cell is a dot. | Lec 09 |
| **Graph rewriting** | Like a grammar, but a node is replaced by a small graph, so the result can branch. | A room node becomes a room with two exits. | Lec 06 |
| **Grid deformation** | Bending an object by moving the corners of grid cells laid over it. | A house drawing bends when the grid bends. | Lec 02 |

---

## H

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **h** | The guessed cost from this cell to the target. | h = 10 × (2 + 1) = 30. | Lec 09 |
| **Half angle** | The quaternion uses half the turning angle, θ/2, in its cos and sin. | A 30° turn uses cos 15° and sin 15°. | Lec 08 |
| **Hamilton** | Irish mathematician who first described quaternions in 1843. | He carved i² = j² = k² = ijk = −1 on a bridge. | Lec 08 |
| **Handle** | A middle control point of a piece. It sets the direction at the nearby anchor. | Each anchor has one handle on each side. | Lec 02 |
| **Hardcore gamer** | A heavy player who plays long sessions and accepts difficulty. | Retrying a hard boss many times. | Lec 04 |
| **Harmonic coordinates** | A different way to compute cage weights that avoids dragging unrelated parts. | One leg moves without the other leg. | Lec 02 |
| **Has Exit Time** | A transition setting: wait until the current clip has finished before moving on. | The landing clip plays fully. | Lec 02 |
| **Hash** | A formula that turns numbers into a repeatable random-looking number. | Rand(i, j) gives the same value for a grid point every time. | Lec 06 |
| **HCI** | Short for human-computer interaction. A game is technology that must work on a human mind. | A button press must feel quick to the player. | Lec 04 |
| **HDR** | Short for high dynamic range. Colour values can go above 1. | The sun can be 9 while a lamp is 1. | Lec 07 |
| **Heat map** | A map that shows where players spent time. | Thick lines between towers showed a linear path. | Lec 04 |
| **Heavy users** | A small group of users who bring most of the sales. | Few players give most of the money. | Lec 04 |
| **Height map** | A 2D grid that stores one height for each (x, z). It cannot hold caves. | Terrain whose ground is solid below each column's height. | Lec 06, Lec 11 |
| **Heightmap** | A grey image where bright pixels become high ground and dark pixels low ground. | A white spot in the image becomes a hill. | Lec 01 |
| **Hemisphere** | Half a sphere: every direction above a surface. | All the sky seen from the ground. | Lec 11 |
| **Hermite spline** | A cubic piece defined by two end points and the velocity at each one. | Neighbouring pieces share a point and velocity, so they are C1. | Lec 02 |
| **Heuristic** | A quick guess of the cost still to go. It is not exact. | Heading toward the building. | Lec 09, Labs |
| **HFOV and VFOV** | Short for horizontal and vertical field of view: the opening angle across, and the opening angle up and down. | HFOV = 90° gives tan(45°) = 1. | Lec 03 |
| **Hierarchical FSM** | A state machine in which one big state holds its own small machine. | Wander contains Pick-up and Turn Right. | Lec 09 |
| **Hierarchical pathfinding** | Search big blocks first, then search cells inside each block. | Country, then city, then street. | Lec 09 |
| **Hollow choice** | A choice lacking consequence. | Two dialogue lines that get the same reply. | Lec 12 |
| **Homogeneous coordinates** | Writing a point with a fourth number, 1, so that a 4 × 4 matrix can also move it. | (1, 2, 3) is written (1, 2, 3, 1). | Basics |
| **Homogeneous form** | Adding a fourth number, 1, to each position so that moving can also be a matrix. | (2, 1, 0) becomes (2, 1, 0, 1). | Lec 01, Lec 03 |
| **Homogeneous matrix** | A 4×4 matrix with one extra row and column so that it can also move points. | The turn sits in the top-left 3×3 block. | Lec 08 |
| **Human-readable** | A person can picture the values at once. | (0°, 90°, 0°) is easy to picture. | Lec 08 |
| **Hydraulic erosion** | A simulation where water particles move downhill and carve the terrain. | Rain that cuts branching valleys into a noise mountain. | Lec 06 |

---

## I

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **i, j, k rules** | ij = k, jk = i, ki = j. Going against the cycle gives a minus. The same letter twice gives −1. | ji = −k, kj = −i, ik = −j. | Lec 08 |
| **Identify the constraints** | Problem method: list what must stay the same, then change something else. Example: Halo 3. | Keep sniper range, change time between shots. | Lec 04 |
| **Identity matrix** | The matrix that changes nothing. It has 1s on the diagonal and 0s elsewhere. | Like multiplying a number by 1. | Basics |
| **Identity quaternion** | The quaternion 1 + 0i + 0j + 0k. It means no turn. | Angle 0 gives cos 0 = 1 and sin 0 = 0. | Lec 08 |
| **Image plane** | The imaginary screen standing one unit in front of the camera. | The glass pane you look through. | Lec 11 |
| **Imaginary part** | The part that carries i (or j, k). | In 3 + 4i, the imaginary part is 4. | Lec 08 |
| **Imaginary unit i** | A special number with i × i = −1. | 2i × 3i = 6 × (−1) = −6. | Lec 08 |
| **Immersion** | How well the system surrounds the player's senses. It refers to the system. | A wide screen and 3D sound. | Lec 12 |
| **Impulse** | A sudden push applied in one frame that changes velocity at once. | Kicking a ball. | Lec 10, Labs |
| **In-game module (GEQ)** | A short GEQ set of 14 items, answered during play at intervals. It is the only one used mid-play. | A pop-up asks "I felt frustrated" halfway through a level. | Lec 12 |
| **Index** | A whole number that says which item of a list to use. | vertices[2] is the third vertex, because counting starts at 0. | Lec 06 |
| **Influence** | The number an object adds to nearby cells, smaller with distance. | A unit of strength 3 gives 3, 2, 1. | Lec 09 |
| **Influence map** | A grid of numbers: my influence minus the opponent's influence. | Positive means I control the cell. | Lec 09 |
| **Information processing model** | A picture of the mind as stores through which information moves. | Stimuli, sensory memory, working memory, long-term memory. | Lec 12 |
| **Initial state** | The state the machine starts in. | Roam for the ghost. | Lec 09 |
| **Input Manager** | A table of named input axes. "Horizontal" and "Vertical" give values from −1 to 1. | Arrow keys or WASD move the cannon. | Labs |
| **Instantiate** | Unity function that creates a copy of a saved template object in the game. | Instantiate(pfb_tree) puts a new tree in the scene. | Lec 06, Labs |
| **Interpolation** | Filling in the values between two known values. | Halfway between 10 and 20 is 15. | Basics, Lec 02, Lec 03, Lec 08 |
| **Intersection** | Only the space inside both shapes. For SDFs: max(SDF_A, SDF_B). | max(0.3, −0.2) = 0.3. | Lec 11 |
| **Inverse (matrix or quaternion)** | The thing that undoes another one. Applying both gives no change. | Ry(−β) undoes Ry(β). | Lec 08 |
| **Inverse kinematics (IK)** | Wanted end effector position in, joint angles out. Harder than FK. | Find the angles that put the foot on the ground. | Lec 02 |
| **Inverse LERP** | Finds how far along an edge a value lies: t = (value − a) / (b − a). | Densities −2 and 3, level 0 give t = 0.4. | Lec 06 |
| **Inverse matrix** | The matrix that undoes another matrix. M⁻¹·M gives the identity, which changes nothing. | The inverse of a move by +3 is a move by −3. | Lec 03 |
| **Inverse matrix (M⁻¹)** | The matrix that undoes another matrix. | If M moves a point 3 to the right, M⁻¹ moves it 3 to the left. | Basics |
| **Inverse of a chain** | Invert every matrix and write them in reverse order: (A·B)⁻¹ = B⁻¹·A⁻¹. | Socks then shoes; to undo, shoes come off first. | Lec 03 |
| **IO** | Short for input and output: reading or writing data on a disk. | One file read is faster than twenty small reads. | Lec 02 |
| **Isovalue (surface level)** | The density value that counts as the surface, usually 0. | A cutoff: corners above it are inside the ground. | Lec 06 |
| **Iterative** | Repeating a cycle many times, improving a little each time. | Diablo tried four fixes before one worked. | Lec 01 |

---

## J

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Joint** | A point in a skeleton where bones meet and can turn. | An elbow. | Lec 02 |

---

## K

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **K/D** | Short for kill/death ratio. Kills divided by deaths, used as a skill score. | 10 kills and 5 deaths gives K/D 2. | Lec 12 |
| **Key frame** | A pose or value that the animator sets by hand at a chosen time. | A hero's arm at its highest point in a jump. | Lec 02 |
| **Killer** | Bartle type that acts on players: wants to win and defeat others. | A player who loves duels. | Lec 04 |
| **Kinematic object** | An object you move yourself by script or animation. Forces do not move it. | A moving platform. | Lec 10 |
| **Kinematics** | The maths of motion only. It does not ask what pushes the object, so there is no mass and no force. | A platform that follows a path you wrote. | Lec 10 |

---

## L

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **L** | The arrow from the ray origin to the sphere centre, L = C − O. | O = (0,0,0), C = (0,1,5) gives L = (0,1,5). | Lec 11 |
| **L-system** | A grammar that rewrites every symbol each step. The final string is drawn as branches. | F := F[+F]F[−F]F turns one F into five. | Lec 06 |
| **Lab** | A hands-on class where students built a small thing in an engine. | The W2 lab built a cannon in Unity. | Labs |
| **Lacunarity** | The number the frequency is multiplied by for each next octave. Usually 2. | Frequencies 0.1, 0.2, 0.4 for lacunarity 2. | Lec 06 |
| **Lambert shading** | Matt colour from the angle between light and surface: k_d·(L·N)·I. | L·N = 0.7071 gives 70.71% of the light. | Lec 03 |
| **Landmark / lure** | A visible object that pulls the player toward it. | A tall tower on the horizon. | Lec 04 |
| **LDR** | Short for low dynamic range. Colour values stop at 1. | The sun and a lamp both end at about 1. | Lec 07 |
| **Leaf node** | An end box that holds the answer or action. | Attack. | Lec 09 |
| **Left-handed coordinate system** | With x to the right and y up, z points away from you. Unity and this course use it. | Left hand: thumb right, first finger up, middle finger forward. | Basics |
| **Left-handed system** | A set of axes that matches the thumb, index and middle finger of the left hand. Used by Unity. | X right, Y up, Z forward. | Lec 01, Lec 03, Lec 08 |
| **Length** | How long a vector is. Written \|v\|. | The length of (3, 4) is 5. | Lec 01 |
| **Length (magnitude, norm)** | How long a vector is. Square each part, add them, take the square root. | The length of (3, 4, 0) is √(9 + 16 + 0) = 5. | Basics |
| **Lens** | One viewpoint for judging a game design. No single viewpoint is complete. | Judging a racing game by its player type is one lens. | Lec 04 |
| **Lerp** | Short for linear interpolation: the straight-line mix (1 − t)·A + t·B of two values. | From 0 to 10 at t = 0.3 gives 3. | Lec 02, Lec 06, Lec 08 |
| **Lerp (linear interpolation)** | Mixing two values in a straight line. a + t × (b − a), with t from 0 to 1. | lerp(10, 20, 0.25) = 12.5. | Basics |
| **Light probe** | A sample point that stores baked light arriving from all directions, so moving objects can be lit. | A character reads nearby probes as it walks. | Lec 03 |
| **Lightmap** | Bounced light computed in advance ("baked") and stored in a texture for static scenery. | Costs almost nothing while playing, but is fixed. | Lec 03 |
| **Linear Blend Skinning (LBS)** | A weighted average of where each joint would carry a vertex: p(t) = Σ wᵢ·Bᵢ(t)·Bᵢ⁻¹·p. | A vertex halfway between two bones moves halfway between them. | Lec 02 |
| **Linear entertainment** | Entertainment with one fixed order of events that the audience cannot change. | A film plays the same every time. | Lec 04 |
| **LinearEyeDepth** | A function that changes the raw 0 to 1 depth value from the depth texture into eye depth. | Needed before subtracting it from my_z. | Lec 07 |
| **Local control** | A control point that changes only a short part of the curve. | Splines let you fix one bend of a road. | Lec 02 |
| **Local illumination** | Lighting that uses only direct light from the lamps. | Cheaper but less realistic. | Lec 03 |
| **Local transform** | Where an object is, measured from its parent object. | The numbers in the Unity Inspector. | Lec 03 |
| **Local transformation L** | A joint's place and turn measured relative to its parent joint. | The elbow turned 30° relative to the upper arm. | Lec 02 |
| **LOD (level of detail)** | Short for level of detail: swap in simpler meshes for objects that are far away. | A tree has _LOD0, _LOD1 and _LOD2 meshes. | Lec 03 |
| **Long-term memory** | The store that lasts a long time. Rehearsed items are encoded into it. | You remember how to jump in Mario. | Lec 12 |
| **LookAt** | Turn an object or camera so that it faces a target. | A camera turning to face the player. | Lec 08 |
| **Lookup table** | A list you read by an index to get a stored answer. | index 193 gives the triangles for one corner pattern. | Lec 06 |
| **Loop** | Lines of a program that repeat, often while counting. | "for i from 1 to 4" runs its lines four times. | Basics |
| **Loss aversion** | A loss hurts more than an equal gain pleases. | Losing 100 dollars feels worse than finding 100 feels good. | Lec 12 |
| **Ludic** | About play and gameplay. It comes from a Latin word for play. | What you do with the controller is the ludic side. | Lec 12 |
| **Ludonarrative dissonance** | Gameplay and story contradict each other. Coined by Clint Hocking in 2007. | A kind hero in the story who shoots hundreds in play. | Lec 12 |

---

## M

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Manhattan distance** | Columns plus rows to the target, with no diagonals. The lecture multiplies by 10. | 3 columns and 2 rows gives 50. | Lec 09 |
| **Marching cubes** | A method that turns a 3D density field into a smooth mesh by using a lookup table for each cube. | Used to make caves and overhangs. | Lec 06, Lec 07 |
| **Mask (α)** | A number per joint, from 0 to 1, that says how much a layer replaces the base animation. | Legs α = 0, arms α = 1. | Lec 02 |
| **Maslow's hierarchy** | A ladder of five human needs. Lower needs come first. | From the bottom: Physiological, Safety, Belonging-Love, Self-Esteem, Self-Actualization. | Lec 01 |
| **Maslow's hierarchy of needs** | A pyramid of five human needs. A game should know which layer it serves. | Guilds in an MMORPG give friends and a group. | Lec 04 |
| **Mass (m)** | How much matter an object has, in kilograms. Heavier objects change velocity less for the same force. | A full trolley is harder to push than an empty one. | Lec 10 |
| **Matchmaking** | Pairing players of similar skill with a matching algorithm. | Apex Legends pairs you with players near your level. | Lec 12 |
| **Material** | The look of a surface: one shader plus one set of settings for it. | A red shiny material and a blue dull material can use the same shader. | Basics, Lec 03, Lec 07, Labs |
| **Matrix** | A grid of numbers in rows and columns. Multiplying a point by it changes the point. | A 4 × 4 matrix can move, turn and resize a point. | Basics, Lec 01, Lec 08 |
| **MCP** | Short for Model Context Protocol. It lets an AI assistant call tools offered by another program. | Cline calls Godot editor tools. | Labs |
| **MDA** | Short for Mechanics, Dynamics, Aesthetics. A framework that splits a game into rules, behaviour and feelings. | Rule: weapons break. Behaviour: sword breaks. Feeling: shock. | Lec 04, Lec 12, Labs |
| **Mean value coordinates (MVC)** | A closed formula for cage weights that uses angles. Low priority. | Near cage vertices get large weights. | Lec 02 |
| **Meaningful choice** | A choice the player perceives as having a significant consequence for the game goal. | A dialogue line the player believes will matter later. | Lec 12 |
| **Mechanics** | The rules of the game and the moves the player may make. | You may jump, but you may not fly. | Lec 01 |
| **Mechanics (MDA)** | The rules, numbers and actions the designer builds. The only layer the designer changes directly. | Weapon durability. | Lec 04, Lec 12 |
| **Mental fun** | Fun from thinking: spotting patterns, planning, sorting what you collected. | Solving a puzzle in Monument Valley. | Lec 04 |
| **Mesh** | The whole shape of a 3D model, built from triangles. | A character's body is one mesh with thousands of triangles. | Basics, Lec 01, Lec 03, Lec 06 |
| **Mesh Distance Field** | An Unreal Engine feature: a baked SDF of a mesh used for collision and shadows. | A street scene drawn as a distance view. | Lec 11 |
| **Metaball** | A blob made from SDF spheres that merges smoothly when close. | Slime or liquid drops joining. | Lec 11 |
| **Microgeometry** | Tiny surface bumps, too small to see, that decide how shiny a surface looks. | A rough surface gives a blurry reflection. | Lec 11 |
| **Mirror camera** | A reflection method: a second camera draws the mirrored view into a render texture. | The bathroom mirror in Hitman. | Lec 07 |
| **Model (local) space** | Coordinates measured from the object's own origin, as the artist modelled it. | The sculptor measures a statue from its base. | Lec 03 |
| **Module** | A hand-made building piece, such as a wall or tile, that an algorithm places. | A kit of domes, walls and towers for a city. | Lec 06 |
| **Modulo (%)** | The remainder after division. Used to find the column of an atlas tile. | 14 % 4 = 2 because 14 = 3×4 + 2. | Lec 06 |
| **Momentum** | Mass times velocity. It is the amount of motion an object has. | A heavy truck has more than a bike at the same speed. | Lec 10 |
| **MonoBehaviour** | The base class that every Unity script extends. | A Cannon script extends MonoBehaviour. | Labs |
| **Monster Hunter** | A game with a loop: hunt, gather, craft, then hunt harder monsters. | Hunting is tension. Crafting is release. | Lec 12 |
| **Montage** | A clip that you trigger, such as an attack. | A slash plays on an upper-body slot. | Labs |
| **Morphed result M** | The final mesh: N + Σ wᵢ·Dᵢ, the neutral mesh plus every offset times its weight. | A 60 % smile with a half-open mouth. | Lec 02 |
| **Motion capture** | Recording a real actor's movement with markers and cameras, then putting it on a skeleton. | An actor in a suit with reflective balls. | Lec 02 |
| **Motion matching** | Each moment, search a database of captured motion for the frame that best fits the situation. | Pick the frame whose feet and hip movement match. | Lec 02 |
| **Möller–Trumbore** | A fast ray-triangle test that also gives where on the triangle the ray hits. | It returns t and two numbers u and v. | Lec 11 |
| **MSAA** | Short for multisample anti-aliasing: several sample points per pixel, averaged by coverage. Medium cost. | 2 of 4 samples red gives a pink pixel. | Lec 03 |
| **Multipurpose fun** | One activity that mixes physical, mental and social fun. Such games tend to be very popular. | A team hunt in Monster Hunter. | Lec 04 |
| **my_z** | The eye depth of the shield's own fragment. It is the w value of its screen position. | 4.0 units from the camera. | Lec 07 |

---

## N

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Nanite** | An Unreal feature that builds a hierarchy of triangle clusters and picks the right level for each cluster. | Not LOD modelling and not tessellation. | Lec 03 |
| **Narrative** | MDA aesthetic: a story that unfolds. "Game as drama". | The Last of Us. | Lec 04, Lec 12 |
| **Narrow phase** | The exact test on the pairs left after the broad phase. It also gives contact data. | Test only the B and C pair. | Lec 10 |
| **Natural Funativity Theory** | The idea that all fun comes from practising survival and social skills. | A kitten chases a ball to practise hunting safely. | Lec 04 |
| **Navigation mesh** | The walkable floor cut into a few convex polygons. Also called NavMesh. | One polygon replaces hundreds of cells. | Lec 09 |
| **NavMesh** | A map of the walkable areas. | Blue shows where the agent can walk. | Labs |
| **NavMesh Link** | A connection that joins two walkable parts across a gap. | A higher Cost Modifier makes the agent walk round. | Labs |
| **NavMeshAgent** | The Unity component that finds a path and walks it. | The player cylinder. | Lec 09, Labs |
| **NavMeshObstacle** | A Unity component for a moving object that agents must avoid. | A sliding crate. | Lec 09 |
| **NDC** | Short for normalised device coordinates. Clip x, y, z divided by w, so x and y run from −1 to 1. | Clip (2, −1, 3.5, 4) gives NDC (0.5, −0.25, 0.875). | Lec 07, Lec 11 |
| **NDC (normalized device coordinates)** | Short for normalized device coordinates: a cube from −1 to 1 on every axis, the same for every camera. | Visible only if all three numbers are in −1…1. | Lec 03 |
| **NdotL** | The dot product of the surface normal and the light direction. It says how much the surface faces the light. | N·L = 0.8 means fairly bright. | Lec 07 |
| **Near plane (n) and far plane (f)** | The closest and the farthest depth that the camera draws. | n = 0.5 and f = 50 in the worked example. | Lec 03 |
| **Negative feedback loop (extra)** | A system that helps whoever is behind, so gaps shrink. | The blue shell. | Lec 12 |
| **NeRF** | A neural network that stores a scene as colour and density. | For interest only; the render looks like a photo. | Lec 11 |
| **Nested tooltip** | A pop-up box that opens a second pop-up box when you hover over a word inside it. | Hover on "Texas", then hover on "Taxation". | Lec 12 |
| **Net force** | All the forces on an object added together as vectors. | Drive 3000 N, friction 600 N, air 400 N: net 2000 N. | Lec 10 |
| **Neutral model N** | The mesh in its resting shape, before any blend shape is added. | A face with a flat mouth. | Lec 02 |
| **NLERP** | Short for normalised LERP. Do LERP, then divide by the length. | It is unit length but speed is not even. | Lec 08 |
| **Node** | One dot in a graph, such as a cell, a state or a polygon. | One cell of a map grid. | Lec 09, Labs |
| **Noise** | Random grain in an image that comes from using too few rays. | A speckled picture at 16 spp. | Lec 11 |
| **Non-commutative** | Swapping the two factors changes the answer. | ij = k but ji = −k. | Lec 08 |
| **Norm** | The length of a number: square root of the sum of squared parts. | The norm of 3 + 4i is 5. | Lec 08 |
| **Normal** | An arrow of length 1 that points straight out of a surface. Lighting uses it. | The normal of flat ground is up: (0, 1, 0). | Basics, Lec 01, Lec 03, Lec 06, Lec 10, Labs |
| **Normal (N)** | A length-1 arrow pointing straight out of a surface. | On a sphere: (P − C) / radius. | Lec 11 |
| **Normal map** | A texture of fake small-scale normals that changes the lighting but not the shape. | A flat wall that looks like bumpy bricks. | Lec 03 |
| **Normalise** | Make a vector have length 1 by dividing it by its own length. | (3, 4, 0) ÷ 5 = (0.6, 0.8, 0). | Basics, Lec 01, Lec 02, Lec 08 |
| **NPC** | Short for non-player character. A character that the computer controls. | A shopkeeper or an enemy guard. | Basics, Lec 09, Lec 12 |
| **Numeric IK** | Moving the joints a little each step toward the goal. It suits many joints. | A 20-joint tail. | Lec 02 |

---

## O

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **OBB** | Short for oriented bounding box. A box that turns with the object, so it fits tightly. | A tilted box around a tilted robot. | Lec 10, Lec 11 |
| **Obvious choice** | A choice that leaves no choice to be made. | A sword with +10 damage against one with +2. | Lec 12 |
| **Octave** | One layer of noise in a stack of layers added together. | Layer 1 makes mountains, layer 2 hills, layer 3 small bumps. | Lec 06, Labs |
| **Offline rendering** | Making a picture slowly, with no time limit. Used for films, not for play. | One film frame can take minutes or hours. | Basics |
| **OffMeshLink** | A link joining two separate pieces of NavMesh, such as a jump. | A jump across a gap. | Lec 09 |
| **Offset** | A shift that reads another part of the noise. | Offset (100, 100) makes grassHeight differ from rockHeight. | Labs |
| **One-page design** | The whole design drawn on one labelled page. It highlights relationships. Proposed by Stone Librande. | A map in the centre with notes around it. | Lec 04 |
| **Order n** | The degree of a Bezier curve. It has n + 1 control points. | Order 3 is cubic with 4 points. | Lec 02 |
| **Orientation** | Which way an object is facing in space. | A plane pointing north with wings level. | Lec 08 |
| **Origin** | The starting place where every coordinate is 0. | (0, 0, 0) | Basics, Lec 01, Lec 11 |
| **Orthogonal** | At 90° to each other. Same as perpendicular. | The cross product is orthogonal to both inputs. | Lec 01, Lec 08 |
| **Orthogonal choice** | Options that differ in kind, not only in amount. | Stealth build, mage build, tank build. | Lec 12 |
| **Orthographic projection** | A projection where far objects keep their size, so the viewing volume is a box. | Used for plans and 2D or isometric games. | Lec 03 |

---

## P

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Parallax map** | A trick that shifts the texture look-up to make a flat surface look deep. | Flat stones seem to have depth. | Lec 03 |
| **Parallax mapping** | Making a flat surface look bumpy by marching the view ray through a height map. | Cobblestones that look deep on a flat polygon. | Lec 11 |
| **Parallel** | Pointing the same way and never meeting. | Two rails of a train track. | Basics |
| **Parameter** | An input value of a function, or a setting you can change. | In area(width, height), width and height are parameters. | Basics |
| **Parent** | The node you came from. Follow parents back to read the path. | B came from (3, 3). | Lec 09 |
| **Pareto distribution** | A pattern where a few people give most of the result. | The 80/20 rule is one version. | Lec 04 |
| **Particle effect** | Many small flat pictures that together look like smoke, snow or fire. | Snowflakes falling in a racing game. | Lec 01 |
| **Path smoothing** | Delete waypoints you can skip in a straight line. | A zig-zag path becomes two straight lines. | Lec 09 |
| **Pathfinding** | Finding a route from A to B around obstacles. | A soldier walking round a river. | Lec 09 |
| **Pawn** | In Unreal, an Actor that a player or AI can control. | The player character is a Pawn. | Labs |
| **PBD (Position-Based Dynamics)** | Short for Position-Based Dynamics. A newer cloth method that moves points directly until every rule holds. | Keep two points 0.1 m apart by shifting them. | Lec 10 |
| **PBR** | Short for physically-based rendering: shading that tries to copy how light works in real life. | Unity uses metallic and smoothness values. | Lec 03 |
| **PCG** | Short for procedural content generation. Making content (data) with an algorithm instead of by hand. | A program builds a whole forest so artists do not place each tree. | Lec 06, Labs |
| **Penalty force** | A collision push like a spring: the deeper the overlap, the bigger the push. | F = stiffness × penetration. | Lec 10 |
| **Penetration depth** | How far two shapes overlap. | Spheres with d = 5 and radii 2 and 3.5: depth 0.5. | Lec 10 |
| **Perlin noise** | Smooth natural noise built from random gradient vectors on a grid. The noise named in class for terrain. | Mathf.PerlinNoise(x, y) in Unity returns about 0 to 1. | Lec 06, Labs |
| **Perpendicular** | At exactly 90° to each other. Same as orthogonal. | (1, 2) and (2, −1) have dot product 0. | Lec 01 |
| **Perpendicular (orthogonal)** | At a right angle (90°) to each other. | Two vectors are perpendicular when their dot product is 0. | Basics |
| **Persistence** | The number the amplitude is multiplied by for each next octave. Usually 0.5. | Amplitudes 10, 5, 2.5 for persistence 0.5. | Lec 06 |
| **Perspective divide** | Dividing clip x, y and z by w. It makes far things look smaller. | Divide (2, −1, 3.5) by w = 4. | Lec 07 |
| **Perspective division** | Dividing x, y and z of the clip coordinate by its fourth number w. | (5.1619, 17.8649, 5.2349) ÷ 6.1213. | Lec 03 |
| **Perspective projection** | A projection where far objects look smaller, so the viewing volume is a frustum. | How eyes and normal 3D games see. | Lec 03 |
| **Phong shading** | Lambert plus a shiny highlight that uses the reflection vector R and the view direction V. | I = ambient + diffuse + specular. | Lec 03 |
| **Photogrammetry** | Rebuilding a 3D shape from many photos taken from different angles. | Tool: COLMAP. | Lec 11 |
| **Physical fun** | Fun from training the body: moving, aiming, timing, using tools, exploring. | Hitting a ball in a tennis game. | Lec 04 |
| **Physical prototype** | A prototype made of paper, cards or tokens. Fast to make and focuses on the mechanic. | A hand-drawn board with small tokens. | Lec 04 |
| **Physiological need** | The bottom layer of the pyramid: needs of the body such as food, water, shelter and warmth. | A survival game simulates hunger. | Lec 04 |
| **Ping-pong** | Moving to the end of a path and then back again. | With timeInterval = 5, t at 7 s is 0.6. | Labs |
| **Pitch** | The turn that tips the nose up or down. | Nodding your head "yes". | Lec 08 |
| **Pixel** | One tiny square of colour on the screen. The screen is a grid of them. | A 1920 × 1080 screen has 1920 pixels across and 1080 down. | Basics |
| **Plan** | The chain of actions that reaches the goal. | Draw, reload, attack. | Lec 09 |
| **Plane** | A flat surface that goes on forever, described by a point and a normal. | The flat ground y = 0. | Lec 10 |
| **Plane of rotation** | The flat sheet a ring turns in. It is at right angles to the axis. | A flat ring stands for the vertical axis. | Lec 08 |
| **Play equity** | Everyone should win often enough to keep playing. People hate losing all the time. | A big rat lets a small rat win 30% of the time. | Lec 12 |
| **Playtest** | Letting real players try a game so you can measure how they feel. | Twenty players try two versions of a level. | Lec 12 |
| **Point cloud** | A set of 3D points measured on a real object. | A bust drawn as many dots. | Lec 11 |
| **Porter-Duff compositing operators** | Twelve rules to combine two images that also say what the output alpha is. | A over B and A atop B are two of the twelve. | Lec 07 |
| **Positive feedback loop (extra)** | A system that helps whoever is ahead, so gaps grow. | The leader in Monopoly gets stronger. | Lec 12 |
| **Possibility space** | The set of everything that can happen in a game under its rules. | All the chess games that the rules allow. | Lec 04 |
| **Post Process Volume** | A region where screen effects such as Exposure Compensation apply. | Brighten only the dungeon interior. | Labs |
| **Post-game module (GEQ)** | The GEQ question set about how you felt after you stopped playing. | "I found it hard to get back to reality". | Lec 12 |
| **Post-processing** | An effect applied to the finished image of the whole screen, not to one object. | Bloom and tone mapping. | Lec 07 |
| **Potential states** | The tiles that can still go in a cell without breaking a rule. | At the start every cell could still be any tile. | Lec 06 |
| **Precondition** | What must be true before an action can run. | Attack needs a loaded weapon. | Lec 09 |
| **Prefab** | A saved template object that you can copy many times. | One tree prefab used for every tree in the world. | Lec 06, Labs |
| **Presence** | The player's feeling of really being in the virtual place. It refers to the user. | You duck when something flies at you. | Lec 12 |
| **Primary ray / view ray** | The first ray, from the camera through a pixel. | One primary ray per pixel. | Lec 11 |
| **Primitive** | A built-in simple shape such as a Plane, Cube, Sphere or Cylinder. | The cannon barrel is a Cylinder. | Labs |
| **Procedural** | Made by rules in code instead of by hand. | Noise makes endless terrain from a few settings. | Labs |
| **Procedural animation** | Motion computed by code while the game runs, not stored in advance. | A spider robot placing its feet on bumpy ground. | Lec 02 |
| **Projection** | The shadow of a point or shape on an axis, found with the dot product. | Corner · axis gives one number. | Lec 10 |
| **Projection (of a vector)** | How far one vector reaches along the direction of another. Like its shadow. | (3, 4, 0) reaches 3 units along the x direction. | Basics |
| **Propagate** | Pass a change on to the neighbours so they remove tiles that no longer fit. | After fixing one cell, update the cells around it. | Lec 06 |
| **Prototype** | A quick trial version of a game, built to test an idea. | A paper board used to test whether a rule is fun. | Lec 01, Lec 04 |
| **Prototype pass** | The first rough level stage made of plain blocks. The four passes are Prototype, Meshing, Lighting, Polish. | Hook: P-M-L-P. | Labs |
| **Proxy object** | A hidden stand-in mesh that is not seen. It only marks where an effect applies. | The invisible cube of a decal. | Lec 07 |
| **Pseudo-code** | The steps of a program written in simple half-English lines, with no strict language rules. | "for x from 0 to 9: if x is even: count = count + 1" | Basics, Lec 06 |
| **Pseudo-random** | Numbers made by a fixed formula that look random. The same start number gives the same numbers. | The same seed always rebuilds the same world. | Lec 06 |
| **Punishment** | Something unpleasant that makes a behaviour happen less. | −5 points for hurting an innocent person. | Lec 12 |

---

## Q

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Quad** | A four-corner square made of two triangles that share an edge. | A road piece is one quad of two triangles. | Lec 06 |
| **Quadratic Bezier** | A Bezier curve with 3 control points. B(t) = (1 − t)²·P0 + 2(1 − t)t·P1 + t²·P2. | Start, guide and end point of a road. | Lec 02, Labs |
| **Quaternion** | Four numbers w + xi + yj + zk. A unit one stores a 3D turn. | 90° about z is 0.7071 + 0.7071k. | Lec 08 |
| **Quick iterations** | Problem method: try a fix, test it, discard it if it fails, try the next. Example: Diablo. | Four tries to stop potion spam. | Lec 04 |

---

## R

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **r and t** | The distances from the centre to the right edge and to the top edge of the near plane. | r = n·tan(HFOV/2) and t = r/(W/H). | Lec 03 |
| **Radian** | Another unit for angles. Half a turn (180°) is π radians, about 3.1416. | 90° = 1.5708 radians. | Basics |
| **Radius** | The distance from the centre of a sphere to its surface. | radius = 2. | Lec 11 |
| **Raster space** | The pixel numbers of the screen. | A pixel at (720, 405). | Lec 11 |
| **Rasterization** | Draw by taking each triangle, projecting it onto the screen, and filling the pixels it covers. | Fast, so Unity uses it for real-time games. | Lec 03, Lec 11 |
| **Rasterizer** | Fixed graphics-card hardware that finds which pixels each triangle covers and passes values to them. | The worker between the vertex and fragment shaders. | Lec 07 |
| **Rationalise** | Find an excuse so that an action feels acceptable, instead of changing it. | "I only smoke a few a day." | Lec 12 |
| **Ray** | A start point plus a direction, going on forever one way. | A laser pointer beam. | Lec 11 |
| **Ray cast** | An invisible line from a point that reports the first object it hits. | A laser from the guard to the player. | Lec 09, Lec 10 |
| **Ray casting** | Shoot one ray per pixel and only check what it hits first. | Gives flat-coloured shapes with no bounces. | Lec 11 |
| **Ray marching** | Stepping along a ray in small steps and testing at each step. | Moving along the reflection ray until it passes behind stored depth. | Lec 07, Lec 11 |
| **Ray tracing** | Draw by sending a ray from the camera through each pixel and seeing what it hits. | Slow but realistic reflections; Blender uses it offline. | Lec 03, Lec 11 |
| **Ray tracing (as a method)** | After a hit, send more rays for reflection, refraction and shadow. | "Shoot ray, bounce ray, repeat." | Lec 11 |
| **Real part** | The plain-number part of a complex number or quaternion. | In 3 + 4i, the real part is 3. | Lec 08 |
| **Real-time** | Fast enough to make every picture while the player plays. | A game must finish each frame in a small part of a second. | Basics |
| **RecalculateNormals** | Unity function that averages the normals of all triangles using each vertex. | Shared cube corners get a diagonal normal, which makes lighting look wrong. | Lec 06 |
| **Recursion** | A rule that uses itself, so a structure can be any length. | <Rooms> := <Room> <Rooms> makes a dungeon of any size. | Lec 06 |
| **Reflection probe** | A point that takes a 360-degree picture of its surroundings once, in advance, for use as the reflection. | A chrome ball in a static room. | Lec 07 |
| **Reflection ray** | The bounced ray found with R = V − 2(V·N)N. | V = (0, −0.6, 0.8), N = (0, 1, 0) gives R = (0, 0.6, 0.8). | Lec 07 |
| **Reflection vector** | The direction a ray leaves a mirror, r = v − 2(v·n)n. | v = (0.6, −0.8, 0) on a floor gives (0.6, 0.8, 0). | Lec 11 |
| **Refraction** | A ray bending as it goes into a clear material such as glass. | A straw looks bent in a glass of water. | Lec 11 |
| **Rehearsal** | Repeating or practising something so it stays in mind. | Using one new skill five times. | Lec 12 |
| **Reinforcement** | Giving something a person likes so a behaviour happens more. | A dog gets a bone each time it sits. | Lec 12 |
| **Reinforcement learning** | A network learns by trying actions and getting rewards. | A kart learns to drive. | Lec 09 |
| **Reinhard tone mapping** | The classic tone-mapping curve: C_mapped = C_HDR / (1 + C_HDR). | C = 1 gives 0.5. C = 9 gives 0.9. | Lec 07 |
| **Render queue** | The group that sets when an object is drawn. Transparent objects are drawn after solid ones. | "Queue" = "Transparent" puts the shield after the ground. | Lec 07 |
| **Render texture** | A picture that a camera draws into, which can then be used as a texture. | The mirror camera's view shown on a mirror. | Lec 07 |
| **Rendering** | Making the picture on the screen from the numbers that describe the game world. | The engine renders the scene again for every frame. | Basics, Lec 03 |
| **Rendering equation** | Outgoing light equals emitted light plus the sum of incoming light from the whole hemisphere. | Maths is out of scope; know the meaning. | Lec 11 |
| **Rendering pipeline** | The chain of steps that turns the 3D numbers of a scene into coloured pixels. | Model space, world space, view space, clip space, NDC, screen. | Basics, Lec 01 |
| **Resolution** | How many pixels the screen has, across and down. | 1600 × 900 means 1600 across and 900 down. | Basics |
| **Rested XP (WoW)** | A World of Warcraft rule that gives more experience to players who log off and rest. | 100 XP when rested, 50 XP when not. | Lec 12 |
| **Restoring force** | A force that points back toward the rest position, shown by the minus sign in −k·x. | A stretched rubber band pulls back. | Lec 10 |
| **Resultant action** | A plan or result the player builds by using the verbs together. | In checkers, sacrificing a piece to trick the opponent. | Lec 01 |
| **Revolute, prismatic joint** | A revolute joint rotates like a hinge. A prismatic joint slides like a piston. | Elbow is revolute; a telescope is prismatic. | Lec 02 |
| **Rigging** | Putting a skeleton of bones inside a mesh so it can be animated. | Moving the arm bone moves the arm mesh. | Lec 01, Lec 02 |
| **Right angle** | An angle of 90°, like the corner of a page. | The x axis and the y axis meet at a right angle. | Basics |
| **Right, Up, Forward** | The three directions an object faces, written as unit vectors. | For no turn: (1,0,0), (0,1,0), (0,0,1). | Lec 08 |
| **Right-handed coordinate system** | With x to the right and y up, z points towards you. Most maths books use it. | The same rotation matrix turns the other way than in a left-handed system. | Basics |
| **Right-handed system** | A set of axes that matches the thumb, index and middle finger of the right hand. | Blender and Maya use it. | Lec 01, Lec 03 |
| **Right-to-left rule** | With several turns, the right-most one acts first. | q_B q_A means A first, then B. | Lec 08 |
| **Rigid body** | An object that never bends or stretches. Moving one point moves all points. | A crate, a car body or a sword. | Lec 10 |
| **Rigidbody** | The component that makes an object obey physics such as gravity and pushes. | A ball with a Rigidbody falls and bounces. | Basics, Labs |
| **Rim lighting** | A glow at the outline of an object, where the surface is side-on to the camera. Also called Fresnel effect. | The force field's glowing border. | Lec 07 |
| **Risk aversion** | Preferring a sure result over a risky one, even when the risky one has a higher average. | Taking 24,000 HKD for certain over a gamble worth 25,600. | Lec 12 |
| **Risk-seeking** | Choosing a gamble even when it is worse or equal on average. | Gambling to avoid a sure loss of 24,000 HKD. | Lec 12 |
| **Roll** | The turn that tilts the wings to one side. | Tilting your head to your shoulder. | Lec 08 |
| **Root motion** | Movement that is stored inside an animation clip. | The lab turns it off, so the script moves the character. | Labs |
| **Rotation** | Turning a point or object around an axis by an angle. | (1, 0, 0) turned 90° about the z axis is (0, 1, 0). | Basics |
| **Rotation matrix** | A grid of sin and cos values that turns a vector about an axis. | Rz turns a point about the z axis. | Lec 01 |
| **Rotation matrix (R)** | A matrix that turns a point about the x, y or z axis by an angle θ. | Ry(−60°) turns a point about the y axis. | Lec 03 |
| **Rule (tree node)** | A behaviour tree node that checks a fact and changes nothing. | Object grasped? | Lec 09 |
| **Rule-based AI** | A list of if-then rules checked from the top. The first true rule wins. | If see enemy then chase, else wander. | Lec 09 |
| **Rx, Ry, Rz** | The matrices that turn a point about the x, y or z axis by an angle θ. | Ry(−60°) turns about the y axis. | Lec 08 |

---

## S

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Safety need** | Feeling secure and free from fear. It is the second layer. | A game where you guard a camp gate. | Lec 04 |
| **Sample quaternion q_t** | The quaternion that SLERP gives at time t. Use it to turn the point. | p′ = q_t p q_t*. | Lec 08 |
| **Sandwich** | The product q p q*, which turns the point p. The point sits between q and its conjugate. | p′ = q p q* with p = (1, 0, 0). | Lec 08 |
| **SAT** | Short for separating axis theorem. Two convex shapes are apart if some axis shows a gap between their shadows. | Check each edge normal until one shows a gap. | Lec 10 |
| **Saturate** | A function that clamps a number so it stays between 0 and 1. | saturate(1.4) gives 1. saturate(−0.2) gives 0. | Lec 07 |
| **Scalar** | One plain number. It has a size but no direction. | 5, or 0.25. | Basics, Lec 01 |
| **Scalar part and vector part** | The real part w, and the three amounts (x, y, z) in front of i, j, k. | In [w, r], w is the scalar part and r is the vector part. | Lec 08 |
| **Scale matrix (S)** | A matrix that multiplies each coordinate by its own factor, measured from the origin. | S = diag(0.5, 1, 0.5, 1) halves x and z. | Lec 03 |
| **Scaling** | Resizing. Multiply each coordinate by a factor. | (1, 2, 3) scaled by 2 is (2, 4, 6). | Basics, Lec 01 |
| **Scene** | One game world or room with everything in it. Unreal calls it a level. | The main menu and level 1 are two scenes. | Basics |
| **Scene tree** | The tree that Godot nodes form. | The Maze scene sits under the Main scene. | Labs |
| **Screen UV** | A 0 to 1 address across the screen. It is NDC x and y times 0.5, plus 0.5. | NDC (0.5, −0.25) gives screen UV (0.75, 0.375). | Lec 07 |
| **Screen-based reflection** | Also called screen-space reflection (SSR). It finds a reflection by searching the image already drawn. | A wet floor reflecting only what is on screen. | Lec 07 |
| **Script** | A small program you write that tells an object what to do. | A script that moves the player when a key is pressed. | Basics |
| **Script Execution Order** | A Unity setting that picks which script runs first. | Fixes two Awake calls that run in the wrong order. | Labs |
| **SDF** | Short for signed distance field: a function that gives the signed distance from a point to the nearest surface. | Sphere: \|x − c\| − r. | Lec 11 |
| **Seeable** | A vertex is seeable if −1 ≤ x_NDC, y_NDC, z_NDC ≤ 1, so it lies inside the view. | y_NDC = 2.9185 is above 1, so not seeable. | Lec 03 |
| **Seed** | A number added to the noise input. The same seed gives the same world. | A new random seed gives a new terrain each run. | Lec 06, Lec 10, Labs |
| **Selector** | A behavior tree node that tries children left to right and runs the first that succeeds. | Roaming first, then PursuingPlayer. | Labs |
| **Selector node** | Tries children in order. Succeeds at the first success. Also called fallback. Like OR. | Plan A, else plan B. | Lec 09 |
| **Self-Actualization need** | The top layer: using your talent and creativity fully. | Building a big world in a sandbox game. | Lec 04 |
| **Self-Esteem need** | Feeling skilled and respected, through achievement and mastery. It is the fourth layer. | Winning a strategy game by skill. | Lec 04 |
| **Semantic** | A tag after a colon in shader code that tells the graphics card what a field means. | SV_POSITION marks the clip-space position output. | Lec 07 |
| **Semi-implicit Euler** | A stepping method that updates velocity first, then position with the new velocity. It is more stable. | v += h·a, then p += h·v. | Lec 10 |
| **Sensation** | MDA aesthetic: pleasure from sights, sounds, touch and rhythm. "Game as sense-pleasure". | Beat Saber. | Lec 04 |
| **Sense-Think-Act** | The loop every agent repeats: read the world, choose, then do. | See the player, decide to chase, run. | Lec 09 |
| **Sensory memory** | A very short store for what you sensed a moment ago. It holds 3–7 units for 0.5–3 seconds. | You see a pop-up for one second. | Lec 12 |
| **Separating axis** | A direction on which the shadows of two shapes do not overlap. | One gap on one axis proves no collision. | Lec 10 |
| **Sequence** | A behavior tree node that runs its children in order. | Move to the player, then attack. | Labs |
| **Sequence node** | Runs children in order. Fails at the first failure. Like AND. | A checklist: all steps must pass. | Lec 09 |
| **[SerializeField]** | A tag that shows a private variable in the Inspector panel. | Tune the fire force without editing code. | Labs |
| **Seven-matrix method** | Move, tilt, tilt, turn, untilt, untilt, move back. It turns about any line with matrices. | R_arb = T2·Rz(α)·Ry(−β)·Rx(θ)·Ry(β)·Rz(−α)·T1. | Lec 08 |
| **Shader** | A small program on the GPU that works out where each vertex goes and what colour each pixel gets. | A toon shader makes a model look like a cartoon. | Basics, Lec 03, Lec 07 |
| **Shader Graph** | A node-based editor for shaders. You wire boxes instead of typing code. | The DragDeform graph. | Lec 07, Labs |
| **Shadertoy** | A website that runs a small program once for every pixel. | All the lecture's code runs there. | Lec 11 |
| **Shading** | Working out the colour of a surface, usually from the light that reaches it. | A shaded ball looks round; a flat grey disc does not. | Lec 03 |
| **Shadow ray** | A ray from a hit point towards a light, to see if something blocks it. | If a tree blocks the line to the sun, you are in shade. | Lec 11 |
| **Shear spring** | A cloth spring joining each mass to its diagonal neighbour. It stops squares collapsing sideways. | The cross links inside each square. | Lec 10 |
| **Shell (fur)** | A slightly larger copy of the mesh drawn on top of it. Stacked shells fake hair. | FURSTEP 0.00, 0.05 and 0.10 are three shells. | Lec 07 |
| **Short-term, mid-term, long-term feedback** | Feedback within seconds, minutes and hours. The slide examples: I can move, I survive, I beat the boss. | Tetris: a piece drops, a line clears, the level rises. | Lec 04 |
| **Sight cone** | A wedge in front of the eyes. Targets inside it, with a clear line, are seen. | A torch beam from the guard. | Lec 09 |
| **Σ (sigma)** | A symbol meaning add up all the terms that follow it. | Σ wᵢ·Dᵢ adds every shape's scaled offsets. | Lec 02, Lec 12 |
| **Signal** | An event that a Godot node sends. | A pellet sends "collected". | Labs |
| **Signed** | Carrying a plus or minus sign: positive outside, negative inside, zero on the surface. | −0.5 means 0.5 units inside. | Lec 11 |
| **Signed distance (k)** | The distance from a point to a plane. Positive in front, negative behind. | k = 0.7 means 0.7 above the ground. | Lec 10 |
| **Simplex noise** | A later, cheaper improvement of Perlin noise. Accepted as a variant answer. | A safe answer to "name a noise for terrain" after Perlin. | Lec 06 |
| **sin θ** | The sine of an angle. A number between −1 and 1 that is 0 at 0° and 1 at 90°. | sin 30° = 0.5. | Lec 01 |
| **sin, cos, tan** | Three calculator functions that link an angle to the side lengths of a triangle with a right angle. | cos 60° = 0.5, sin 60° = 0.866, tan 45° = 1. | Basics |
| **Singularity** | A special pose where the angle maths fails: many angle triples give one pose, one turn is missing. | Gimbal lock is a singularity. | Lec 08 |
| **Skeleton** | A tree of joints (bones) inside a mesh. Moving a joint moves nearby vertices. | Hip, spine, arm and hand joints of a hero. | Lec 02, Lec 03 |
| **Skin weight** | The number that says how much one vertex follows one joint. | A vertex on the forearm follows the elbow with 0.75. | Lec 02 |
| **Skinning (binding)** | Working out how strongly each joint affects each vertex. | A knee vertex gets 0.5 from thigh and 0.5 from calf. | Lec 02 |
| **Skybox** | The far background image wrapped around the whole scene. | Distant clouds and mountains drawn as a picture. | Lec 01 |
| **Slab method** | Test a ray against a box by finding where it crosses each pair of parallel faces. | Overlap of the x range and y range means a hit. | Lec 11 |
| **Sleeping Dogs** | A game where you are an undercover cop. It scores both cop and triad behaviour so rules match the story. | "−5 INNOCENT HURT" on the cop score. | Lec 12 |
| **SLERP** | Short for spherical linear interpolation. A blend along a sphere arc at constant turning speed by the shortest way. | The curved path between two quaternions. | Lec 08 |
| **Smooth shading** | Tones blend across faces, so edges look soft. | A cube with shared corner normals looks like a soft blob. | Lec 06 |
| **Smooth union** | A blend of two SDFs that melts two shapes together without a sharp crease. | −k·log(exp(−A/k) + exp(−B/k)). | Lec 11 |
| **Smoothstep** | An easing function 3t² − 2t³ that is slow at both ends and fast in the middle. | At t = 0.4 it gives 0.352. | Lec 02, Lec 06 |
| **Social fun** | Fun from living in a group: stories, chat, teamwork, showing off. | A team raid with chat windows open. | Lec 04 |
| **Social Presence module (GEQ)** | The GEQ question set about your feelings toward other players. You fill it in after playing with others. | "I felt connected to the other(s)". | Lec 12 |
| **Socializer** | Bartle type that interacts with players: wants to play with other people. | Playing mainly to chat with friends. | Lec 04 |
| **Socket** | A named attach point on a bone. | The sword attaches to a hand socket. | Labs |
| **Solve the problem elsewhere** | Problem method: fix it in a different part of the game. Example: The Last of Us. | Move an ignored menu to a workbench in the level. | Lec 04 |
| **Solving multiple problems at once** | Problem method: find one mechanic that fixes several problems. Example: New Super Mario Bros. Wii. | A rescue bubble fixes waiting and skill gaps. | Lec 04 |
| **Source** | In blending, the new object being drawn now. | A new glass pane drawn over a wall. | Lec 07 |
| **Space (coordinate space)** | One way of measuring where points are, from one chosen starting place. | Model space measures from the model's centre. World space measures from the scene's centre. | Basics |
| **Specular** | Light bouncing off a surface in one clear direction, like a mirror. | A bright highlight on a metal ball. | Lec 11 |
| **Sphere** | All points at one fixed distance from a centre point. | A ball. | Lec 11 |
| **Sphere tracing** | Ray marching where each step length equals the SDF value at the current point. | Large steps in open space, tiny steps near a wall. | Lec 11 |
| **Spherical harmonics** | A compact way to store light from every direction as a few numbers. | Used by light probes instead of memory-heavy cubemaps. | Lec 03 |
| **Spiral development model** | A process that repeats plan, build a prototype, test and improve. | Many small test rounds. | Lec 04 |
| **Spiral process** | A way of working where you design, build, test and evaluate, then go round again. | Test a prototype, learn, change the design, test again. | Lec 01 |
| **Spline** | Several curve pieces joined end to end into one long curve. | A race track made of four cubic pieces. | Lec 02 |
| **spp** | Short for samples per pixel: how many rays are shot for each pixel. | 16 spp is grainy; 512 spp is smooth. | Lec 11 |
| **Spring constant (k)** | How stiff a spring is: how hard it pulls back for each metre of stretch, in N/m. | k = 50 and x = 0.2 gives a pull of 10 N. | Lec 10 |
| **Sprite** | A small flat picture drawn in a game. | One snowflake in a particle effect. | Lec 01 |
| **Sprite sheet** | One image file that holds every frame of a 2D animation in a grid. | One image with rows for idle, walk and jump. | Lec 02, Lec 06 |
| **Square-root statement** | The slide says about the square root of N people in a group give 50% of the result. | N = 10,000 gives 100 people. | Lec 04 |
| **SSAA** | Short for super-sampling anti-aliasing: draw a larger image, then shrink it. Best quality, highest cost. | Draw 3840×2160, shrink to 1920×1080. | Lec 03 |
| **SSR** | Short for screen-space reflection. See screen-based reflection. | Used for water and polished floors. | Lec 07 |
| **State** | What the agent is doing now. | Chase. | Lec 09 |
| **State explosion** | The number of states and arrows grows very fast as features are added. | One extra yes-or-no feature doubles the states. | Lec 09 |
| **State space search** | Treat a problem as a graph of situations and search it for a path to the goal. | Board positions joined by legal moves. | Lec 09 |
| **StaticBody3D** | A Godot solid body that does not move. | Walls and floor. | Labs |
| **Steering** | Moving an agent by changing its velocity a little each step. | Seek, flee, pursue, evade, wander. | Lec 10 |
| **Steering behaviour** | A rule that pushes an agent's velocity toward or away from something. | Seek, flee, arrive. | Lec 09 |
| **Structural spring** | A cloth spring joining each mass to its direct neighbour. It stops stretching. | Left, right, up and down links in a cloth grid. | Lec 10 |
| **Study player behaviors** | Problem method: watch what real players do, then design for it. Example: Gears of War. | Last bullets deal extra damage, which helps novices. | Lec 04 |
| **Sublevel** | A part of a level that loads on demand. The Persistent Level is always loaded. | A room loads when the player reaches its door. | Labs |
| **Submission** | MDA aesthetic: relaxing and switching off. "Game as pastime". | A calm puzzle game. | Lec 04 |
| **Subtraction** | Shape A with shape B cut out. For SDFs: max(SDF_A, −SDF_B). | max(0.3, 0.2) = 0.3. | Lec 11 |
| **Swept shape** | The union of a shape at its old and new positions, so it covers the whole path. | A swept sphere is a capsule. | Lec 10 |

---

## T

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **t** | A number from 0 to 1 that says how far you are between a start and an end. | Elapsed 0.2 s of 0.5 s gives t = 0.4. | Lec 02, Lec 11 |
| **T, R, S** | The move (translation), turn (rotation) and resize (scale) matrices. | T moves, R turns, S resizes. | Lec 01 |
| **T-pose** | The rest pose with arms straight out, in which the skeleton is fitted to the mesh. | A character standing like the letter T. | Lec 02 |
| **t_0, t_1** | The distances from the ray origin to where the ray enters and leaves the sphere. | t_0 = 3.2679 and t_1 = 6.7321. | Lec 11 |
| **t_ca** | The distance along the ray from the origin to the point nearest the sphere centre. | t_ca = L·D = 5 in the main example. | Lec 11 |
| **t_hc** | Half the length of the ray's path inside the sphere. | t_hc = √(radius² − d²). | Lec 11 |
| **Tangent** | The velocity scaled to length 1. It gives only a direction. | (4.5, 6) becomes (0.6, 0.8). | Lec 02, Lec 06, Lec 10, Lec 11 |
| **Tangent space (TBN)** | A small coordinate frame on the surface with axes T (tangent), B (bitangent) and N (normal). | n_final = n_map.x·T + n_map.y·B + n_map.z·N. | Lec 03 |
| **Target audience** | The group of people the game is made for. | A family game is made for parents and children. | Lec 04 |
| **Technical artist** | A person who designs the tools and algorithms that make art content. | Designs the PCG algorithm for a game. | Lec 06 |
| **Technology** | The code and tools behind the game, such as graphics, physics and AI. The least visible element. | The physics that makes a car slide on snow. | Lec 01 |
| **Template (room)** | A hand-made room layout that is picked at random. | A prepared room with a table in the middle. | Lec 06 |
| **Tennis for Two** | Generally credited as the first video game, made in 1958 by William Higinbotham. | It ran on an oscilloscope screen. | Lec 12 |
| **Tension map** | My influence plus opponent influence. It shows where much force from both sides meets. | 5 + 3 = 8. | Lec 09 |
| **Terrain** | A Unity ground object that you edit with brushes. | Raise heights, then paint textures and trees. | Labs |
| **Terrain Layer** | A ground texture painted onto the terrain. | Sand, grass, rock and ice layers. | Labs |
| **Tessellation** | The GPU splits triangles of a coarse mesh into many smaller ones to add detail. | One triangle becomes four. | Lec 03 |
| **Texture** | An image that is wrapped onto a 3D model. | A brick picture on a wall. | Basics, Lec 01, Lec 03, Lec 06 |
| **Texture atlas** | One big texture that holds many small tile pictures. In 2D it is called a sprite sheet. | A 4×4 sheet of 16 block pictures for a Minecraft-style world. | Lec 06, Labs |
| **Theta (θ)** | A Greek letter used as the name of an angle. | cos θ with θ = 60° is 0.5. | Basics |
| **θ (theta)** | A Greek letter used for an angle. | θ = 90° is a right angle. | Lec 01, Lec 03 |
| **Throwaway prototype** | A trial version built fast, used to answer one question, then thrown away. Good for testing gameplay. | A rough level built in one day, then deleted. | Lec 01, Lec 04 |
| **Tick** | One update step of the AI or of a tree. | Each tick the ghost checks its conditions. | Lec 09 |
| **Tie-break** | The rule for equal f values: take the most recently added cell. | Steps 8 to 10 all have f = 74. | Lec 09 |
| **Time fraction t** | How far through the animation we are, from 0 to 1. | 1 second of 3 gives t = 1/3. | Lec 08 |
| **Time-stepped simulation** | A simulation where the world jumps forward in small steps of time. | Physics runs 50 times each second in Unity. | Lec 10 |
| **Time.deltaTime** | The Unity value for how long the last frame took, in seconds. | Multiply speed by it to move the same distance on any machine. | Lec 10, Labs |
| **Tone mapping** | A curve that squeezes HDR values into 0 to 1 so a screen can show them. | Reinhard maps 4 to 0.8. | Lec 07 |
| **Toon shading** | A cartoon look made by snapping the light to a few fixed levels. | Lit if N·L > 0, otherwise dark. | Lec 03, Lec 07 |
| **Top-down splitting** | Building a BVH by making one box around everything and splitting it along its longest axis, again and again. | Split x 0..9 at 4.5. | Lec 10 |
| **Torque** | A turning force, made when you push away from the centre of mass. | Pushing a door far from its hinge. | Lec 10 |
| **Trace** | The sum of the diagonal numbers of a matrix. | For a matrix with diagonal 0, 0, 1 the trace is 1. | Lec 08 |
| **Transform** | The position, rotation and scale of an object. | Position (1, 0, 3), rotation 90° about y, scale (2, 2, 2). | Basics, Labs |
| **Transform.rotation** | The Unity property that stores an object's turn as a quaternion. | Unity stores quaternions, not Euler angles. | Lec 08 |
| **Transformation** | Any change of position, direction or size of an object. | Moving, turning and resizing are the three basic ones. | Basics |
| **Transformation matrix** | One 4×4 matrix that does a whole change, such as scale, rotate and move. | A matrix that resizes, turns and moves a car. | Lec 01, Lec 03 |
| **Transition** | An arrow between two states with a condition that decides when to switch. | Idle to Walking when speed is Greater than 0.1. | Labs |
| **Translate** | Move a point without turning it. | T1(−px, −py, −pz) moves a point to the origin. | Lec 08 |
| **Translation** | Moving a point or object without turning it. Add an offset to each coordinate. | (1, 2, 3) moved by (5, 0, −1) is (6, 2, 2). | Basics, Lec 01 |
| **Translation matrix (T)** | A matrix that moves a point by fixed offsets, kept in its last column. | Move by (−2, 0, −2): the offsets sit in the last column. | Lec 03 |
| **Transmittance** | The share of light that gets through all the samples in front. | The first sample has T = 1. | Lec 11 |
| **Transparency settings** | Three shader settings: Queue Transparent, ZWrite Off and Blend SrcAlpha OneMinusSrcAlpha. | Hook: Queue, ZWrite, Blend. | Labs |
| **Transpose** | A matrix with its rows and columns swapped. For a rotation it equals the inverse. | Rᵀ = R⁻¹. | Lec 03, Lec 08 |
| **Transpose (Mᵀ)** | The same matrix with its rows and columns swapped. | Row 1 becomes column 1. | Basics |
| **Tree of rays** | The branching of rays when each hit makes two new rays. | A glass ball makes a reflection ray and a refraction ray. | Lec 11 |
| **Triangle** | A flat face with three corners. The building block of 3D models. | A square is drawn as two triangles. | Basics |
| **Triangle list** | Whole numbers, three per triangle, each naming a vertex by its place in the vertex list. | triangles = [0,1,2, 0,2,3] makes two triangles from four vertices. | Lec 06 |
| **Triangle rule** | Terrain made of triangle hills that hide what is behind them and reveal it as you move. | Walk around a hill to see a camp. | Lec 04 |
| **Trigger** | A parameter that fires once and then resets itself. | The jump trigger fires when you press jump. | Lec 02, Lec 10, Labs |
| **Triplanar projection** | Texturing by world position along x, y and z, then blending the three results by the normal. | Grass on top of a cave, rock on its walls. | Lec 07 |
| **TRS matrix** | Unity's Transform as one matrix, L = T·R·S. Scale first, then rotate, then move. | A vertex is scaled, then turned, then carried to its place. | Lec 01, Lec 03 |
| **Tunnelling** | A small or fast object passes through a thin wall between two time steps, so no hit is seen. | A bullet that skips a thin wall. | Lec 10 |
| **Tweening** | Short for in-betweening. Another word for interpolation: computing the frames between key frames. | LeanTween makes a button grow smoothly. | Lec 02 |

---

## U

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **UI** | Short for user interface. Flat 2D items drawn on top of the 3D picture. | A minimap and health bars. | Lec 01 |
| **Uninformed choice** | An arbitrary decision with no clue to help. | "Left door or right door?" | Lec 12 |
| **Unintended exploration** | Finding a fun design by accident and following it. | Maxis turned a city tool into SimCity. | Lec 04 |
| **Union** | Both shapes together. For SDFs: min(SDF_A, SDF_B). | min(0.3, −0.2) = −0.2. | Lec 11 |
| **Unit hypersphere** | The set of all unit quaternions: a sphere in four dimensions. | Every turn quaternion is a point on it. | Lec 08 |
| **Unit quaternion** | A quaternion with length 1. Only these are pure rotations. Also called a proper rotation quaternion. | 0.7071 + 0.7071k has length 1. | Lec 08 |
| **Unit vector** | A vector with length 1. It keeps only the direction. | (0.6, 0.8, 0) | Basics, Lec 01, Lec 11 |
| **Update()** | A function that runs once every frame. | Read the keys and move the cannon in Update(). | Labs |
| **URP** | Short for Universal Render Pipeline, one of Unity's render pipelines. Only URP has Shader Graph here. | The lab says to use URP. | Lec 07 |
| **Utility** | A score saying how much the NPC wants a task right now. | Toilet 9, shower 7. | Lec 09 |
| **Utility system** | Give each task a score, then pick the highest or use scores as chances. | A Sim picks what to do next. | Lec 09 |
| **UV** | Two numbers from 0 to 1 that say which point of a texture a vertex shows. | UV (1, 0) is the bottom-right corner of the picture. | Lec 06, Labs |
| **UV coordinate** | A pair (u, v), each from 0 to 1, saying which point of the image belongs to a vertex. | Corner A maps to (0, 0). | Lec 03, Lec 07 |
| **UV coordinates** | Two numbers (u, v) from 0 to 1 on a vertex. They say which point of the image belongs there. | (0, 0) is one corner of the image and (1, 1) is the opposite corner. | Basics |
| **UV scrolling** | Adding a growing number to the UV so a texture slides across a surface. | animatedUV.x += _Time * _AnimSpeed. | Lec 07 |
| **UX** | Short for user experience. How using the product feels to the person. | A clear menu gives good UX. | Lec 04 |

---

## V

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Value noise** | Random values on a coarse grid, blended in between with bilinear interpolation. | A cheap cloud or terrain pattern that can look blocky. | Lec 06 |
| **Value structure** | Rules that say which outcomes are good and which are bad. | Checkmate is good. Losing your queen is bad. | Lec 04 |
| **Variable** | A named box in a program that holds a value. | speed = 5 | Basics |
| **Vector** | A list of numbers that means "go this far in this direction". Draw it as an arrow. | (3, 4) means 3 to the right and 4 up. | Basics, Lec 01 |
| **Vector form of a line** | A line written as r(t) = r_o + r_d·t, a start point plus a direction. | r_o = (1, 0, 0), r_d = (0, 0, 1). | Lec 08 |
| **Velocity (B′(t))** | The derivative of the curve: which way the point moves and how fast. | At the start of a cubic it is 3(P1 − P0). | Lec 02 |
| **Velocity (v)** | How fast position changes, in metres per second, together with a direction. | A car at 20 m/s going north. | Lec 10 |
| **Verb** | One action the player can take in the game. | Move, jump and shoot are verbs. | Lec 01, Lec 04 |
| **Vertex** | A corner point of a 3D model, stored as (x, y, z). The plural is vertices. | A triangle has three vertices. | Basics, Lec 01, Lec 03, Lec 06 |
| **Vertex normal** | The surface direction stored at a vertex, usually the average of the faces that meet there. | A cube needs 24 vertices so each face keeps its own normal. | Lec 03, Lec 07 |
| **Vertex shader** | A program that runs once per vertex and decides its position and the data passed on. | Moves each vertex to clip space. | Lec 03, Lec 07, Labs |
| **VFOV** | Short for vertical field of view: the opening angle measured from the top to the bottom of the screen. | The lecture uses 90 degrees. | Lec 11 |
| **View matrix** | The inverse of the camera matrix, C⁻¹. It takes world coordinates to view coordinates. | Camera moves 3 right, so the world shifts 3 left. | Lec 03, Lec 08 |
| **View space** | Coordinates measured from the camera: camera at the origin, looking along +z. | Measuring everything from the camera lens. | Lec 03 |
| **Viewing frustum** | The pyramid with the tip cut off that holds everything the camera can see. | Only things inside it are drawn. | Lec 03 |
| **Viewport transform** | The formula that stretches NDC to pixels: ((x+1)/2·W, (y+1)/2·H). | NDC (0, 0) on 1600 × 900 gives pixel (800, 450). | Lec 03 |
| **Volumetric rendering** | Drawing fog, cloud or smoke by adding up samples along a ray. | Light shafts in a dusty forest. | Lec 11 |
| **Voronoi diagram** | Space divided into regions, where each region holds the points nearest to one seed. | Each shop owns its nearest customers. | Lec 10 |
| **Voxel** | A small cube in a 3D grid. The 3D version of a pixel. | A Minecraft block. | Basics, Lec 06, Lec 11, Labs |
| **Vulnerability map** | Tension minus influence. It shows tension that I do not control. | 8 − 2 = 6. | Lec 09 |

---

## W

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **w2o transform** | Short for world-to-object transform. A matrix that moves a world position into an object's local space. | Turns a wall point into the decal cube's local point. | Lec 07 |
| **Waterfall** | A way of working where each stage is done once, in a fixed order. | Design, then build, then finish, with no going back. | Lec 01 |
| **Wavy difficulty curve** | A difficulty line that rises in waves of tension and release, and stays in the flow channel. | A boss, then a bonus level, then a harder boss. | Lec 12 |
| **Weight** | A number that says how strongly one control point or one shape counts. | Weight 0.75 means three quarters of the effect. | Lec 02 |
| **Weight painting** | Colouring skin weights by hand on a mesh, red for weight 1 and blue for 0. | Painting the elbow area red for the forearm bone. | Lec 02 |
| **Weighted choice** | A choice with good and bad in every option. | Heavy armour: more defence, slower rolling. | Lec 12 |
| **Weighted sum** | A mix of several values where each has a weight and the weights add up to 1. | 0.7 × red + 0.3 × blue. | Basics |
| **WFC (Wave Function Collapse)** | A method that fills a grid cell by cell so neighbours always fit the rules. | Used for tile maps and island towns. | Lec 06 |
| **White noise** | Random values where each one is independent of its neighbours. Looks like TV static. | As terrain it would be a field of random spikes. | Lec 06 |
| **Whitted algorithm** | The classic ray tracer that handles diffuse, mirror and transparent surfaces. | Memory hook: D-M-T. | Lec 11 |
| **Winding order** | Whether a triangle's corners are listed clockwise or counter-clockwise. Unity is clockwise, Unreal counter-clockwise. | Index list 0, 1, 2 for a clockwise triangle. | Lec 03, Lec 06 |
| **Working memory** | The small, short store where you think. It holds 7–9 units for 5–15 seconds without rehearsal. | Holding a phone number while you dial. | Lec 12 |
| **World space** | One shared coordinate system for every object, light and camera in the scene. | Measuring everything from one mark on the studio floor. | Lec 03 |
| **World state** | A list of facts about the world. | weaponDrawn = false. | Lec 09 |
| **World transform** | Where an object is, measured from the world origin; the product of the parents' and the object's local transforms. | W = L(parent)·L(child). | Lec 03 |
| **World transformation B** | A joint's place and turn in the whole scene: the product of all local transformations from the root. | Where the hand is in the level. | Lec 02 |
| **Wrap Mode (Repeat)** | A texture setting: addresses past 1 wrap back to the start. | u = 1.3 reads the same spot as u = 0.3. | Lec 07 |

---

## X

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **XCOM** | A turn-based strategy game full of hit chances. It has a Viper enemy that creates a loss situation. | The Viper grabs a soldier, so players take risks. | Lec 12 |
| **XP** | Short for experience points. Points that raise a character's level. | Killing a monster gives 50 XP. | Lec 12 |

---

## Y

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Yaw** | The turn that swings the nose left or right. | Shaking your head "no". | Lec 08 |

---

## Z

| Term | Plain meaning | Tiny example | Where |
|---|---|---|---|
| **Z-buffer** | A screen-sized memory that stores the nearest depth seen so far for each pixel. | Depths 0.6, 0.2, 0.4 arrive; 0.2 wins. | Lec 03, Lec 07 |
| **Z-fighting** | Flicker where two surfaces have almost the same depth, so the depth test cannot choose. | Two planes very close together, seen from far away. | Lec 03 |
| **ZWrite** | A setting: whether this object saves its depth into the z-buffer. | ZWrite Off keeps the shield out of the depth texture. | Lec 07 |

# Labs — What the labs add for the exam

> **Built from:** every page (text and pictures) of the lab handouts: W2 Unity Basics (29 pages), W3 Animation (51), W4 Terrain (29), W5 Unreal Level Prototyping (59), W6 PCG (42), W7 Godot MCP 3D Game (27) with its Lab 0 handout (3), W10 Shader (43), W11 Navigation (52), W12 Unreal Animation and Simple AI Part I (26) and Part II (95).
> **Exam weight:** medium and indirect. No question says "in the lab", but past papers used code that is written out in the labs (AddVoxel in W6, the depth-texture shader in W10), and the labs supply the specific techniques the screenshot question asks for.

---

## Why the labs matter for a written exam

The exam is on paper, so nobody asks you to click a menu. The labs matter for three reasons.

1. **Lab code has been examined.** The 2024-25 paper asked for pseudo-code that generates a voxel chunk with rock, dirt and grass layers, and allowed a helper such as `AddVoxel(..., "grass")`. That helper and the layered loop are written out in the W6 lab. A past paper also showed a fragment shader and asked what `background_z` and `deltaDepth` are. Those names are from W10 slide 18.
2. **Labs give the vocabulary for "explain how you would build it".** Blend tree, state machine, NavMesh, behavior tree, prefab, collider, chunk and texture atlas are all things you set up by hand in a lab.
3. **Labs give specific answers for the screenshot question.** The paper rejects "C# coding for writing logic". A lab-level answer is "the enemy walks on a NavMesh and is driven by a behavior tree with a roam branch and a chase branch".

| Lab | Kind of question it could feed |
|---|---|
| W2 Unity Basics | MCQ on engine terms; why multiply by delta time; local vs world |
| W3 Animation | Blend tree vs transitions; sample a quadratic Bezier; easing |
| W4 Terrain | Hand-made vs procedural terrain |
| W5 Unreal Prototyping | Why prototype first; level streaming; lighting terms |
| W6 PCG | ★ Voxel chunk pseudo-code, natural tree placement, atlas UVs, cube normals |
| W7 Godot MCP | The lecturer's view of AI tools; BFS chase; trigger vs solid collider |
| W10 Shader | ★ `background_z` and `deltaDepth`; transparency settings |
| W11 Navigation | NavMesh settings; A* vs Dijkstra |
| W12 Unreal Animation and AI | State machine; behavior tree with Selector and Sequence |

The decal shader (a texture projected through a proxy cube, asked in 2025-26) is Lecture 7 material. It uses the same camera depth read as the W10 force field.

---

## Lab-by-lab

Where a handout asks a question and gives no answer, the answer here is mine.

### Lab W2 — Unity Basics

**What you built.** A cannon on a plane, in a Unity project with the 3D built-in pipeline. The barrel is a Cylinder, the details are Spheres and Cubes, and the wheel rim is an imported `Torus.fbx`. The wheel is made a prefab and used on both sides. A `Cannon` script drives the cannon, spins the wheels and fires cannonballs.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| GameObject | Any object in a scene. The empty "Cannon" holds only a Transform and is the parent of the parts. | The "object" in object space (L3) |
| Component | A block of data or behaviour on a GameObject: Transform, Mesh Renderer, Collider, Rigidbody, a script. | Every Unity lab |
| Transform | Position, rotation and scale. A child's values are relative to its parent. | TRS matrix L = T·R·S (L1, L3) |
| Local / Global | Scene-view toggle. Slide 9: "Local pivot will localize the transform", so the handles follow the object's own axes. | Object vs world space (L3) |
| Primitive | Built-in mesh (Plane, Cube, Sphere, Cylinder). Slide 8: "Typically, we use 3D modeling tools". | Meshes (L3) |
| Prefab | A reusable asset made by dragging a GameObject into Assets. Scene copies are instances. Applying a change updates "all prefab instants" (slide 14). | Chunk and tree prefabs (W6) |
| Material | An asset that says how a surface is shaded. You drag it onto a mesh. | Shading (L3), shaders (L7) |
| MonoBehaviour | Base class of a script. `Start()` runs once before the first frame, `Update()` once per frame. | — |
| Input Manager | Table of named axes. "Horizontal" and "Vertical" return −1 to 1 from the arrow keys or WASD. | — |
| `[SerializeField]` | Shows a private field in the Inspector, so it can be tuned without editing code. | — |
| Rigidbody | Puts the object under physics: mass, gravity, forces. | Game Physics (L10) |
| Collider | The shape used for collision tests. | L1; the 2023-24 collider question |

**Key code, explained**

```csharp
transform.position    += transform.forward * verticalInput * movementSpeed * Time.deltaTime;
transform.eulerAngles += new Vector3(0, horizontalInput * rotationSpeed * Time.deltaTime, 0);
```

- `transform.forward` is the object's own +z axis written in world space, so the cannon moves the way it faces. `Vector3.forward` is always world (0, 0, 1).
- `Time.deltaTime` is the seconds since the last frame. With `movementSpeed = 10`, one frame at 60 fps moves 10 × 1/60 = 0.1667 units, and one frame at 30 fps moves 0.3333. Both are 10 units per second. Without it a faster PC moves the cannon faster.
- `eulerAngles` is the rotation as three angles in degrees. Only y changes, so the cannon yaws at 45° per second.

```csharp
float forwardSpeed = verticalInput * movementSpeed * Time.deltaTime;   // distance this frame
w.Rotate(forwardSpeed / (2 * Mathf.PI * radius) * 360, 0, 0, Space.Self);   // radius = 0.565
```

Slide 23: "PROBLEM: the wheel is static". The wheels follow the parent but do not turn. A rolling wheel turns one full circle per circumference travelled:

```
circumference = 2·π·0.565                = 3.5500
turns         = 0.1667 / 3.5500          = 0.04695
degrees       = 0.04695 × 360            = 16.90° per frame (60 fps, full speed)
```

`Space.Self` turns the wheel about its own x axis (the axle), not the world x axis.

```csharp
GameObject cannonBall = Instantiate(pfb_CannonBall, muzzle.position, muzzle.rotation);
cannonBall.GetComponent<Rigidbody>().AddForce(muzzle.forward * fireForce, ForceMode.Impulse);
```

- `Input.GetKeyDown(KeyCode.Space)` is true only on the frame the key goes down, so one press fires one ball.
- `Instantiate` copies the prefab at run time. `muzzle` is an empty child at the barrel mouth that gives the position and direction.
- `ForceMode.Impulse` is one instant push. (Extra, beyond the slides: an impulse changes velocity by impulse / mass. Gravity then bends the path into an arc.)

**Exam-style questions this lab could feed**

1. *Why multiply by `Time.deltaTime`?* It turns a speed per second into a distance per frame, so motion is the same at any frame rate.
2. *What is a prefab, and why make the wheel one?* A reusable template asset. Both wheels are instances, so one edit plus Apply updates both.
3. *A wheel of radius 0.5 rolls 2 units. How far does it turn?* 2 / (2π × 0.5) × 360 = 229.2°.
4. *Name four techniques in a cannon-game screenshot.* Rigid-body physics with an impulse for the shot; a collider on each ball; prefab instantiation; a parent-child transform hierarchy for the wheels.

### Lab W3 — Animation

**What you built.** An action-RPG demo in Unity: a Mixamo-rigged character ("Link") that idles, walks, runs, strafes, jumps and slashes through an Animator Controller; a platform that moves along a Bezier curve; a treasure chest opened by an Animation Clip.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Animator Controller | A state machine asset. Each state plays a clip. | Animation state machine (L2 slide 34) |
| Parameters | Values the script sets and transitions read: Float `speed`, `movementHorizontal`; Bool `onGround`, `inArms`; Trigger `jump`, `slash`. | — |
| Transition | An arrow with a condition, e.g. Idle → Walking when `speed` Greater 0.1, Walking → Running when Greater 2.5. "Has Exit Time" waits for the clip to end. | FSM (L9) |
| Blend tree | One state that mixes clips by parameter values. | L2 slide 37: "In Unity, this is called Blend Tree" |
| Root motion | Movement stored in the clip. The lab turns it off, so the script and Rigidbody move the character. | — |
| AnimationCurve | A hand-drawn curve that remaps t. Used for easing. | Easing (L2) |
| Animation Clip | Keyframes made in Unity, here the rotation of the chest lid's anchor. | Keyframes (L2) |

**Key code and settings, explained**

- **Blend tree** (slide 21): type "2D Freeform Cartesian", Pos X = `movementHorizontal`, Pos Y = `speed`. Idle (0, 0), walking (0, 2), running (0, 5), strafes at x = ±1. Walking and the two strafe-walks appear again at y = −2 with time scale −1. That answers "Why walking repeats twice?": the same clips play backwards for walking backwards.
- `animator.SetFloat("movementHorizontal", Vector3.Dot(transform.right, _movementDirection))`. The dot product is the part of the movement along the character's right: +1 strafing right, −1 left, 0 straight.
- **Jump**: `velocity = Mathf.Sqrt(2f * Mathf.Abs(Physics.gravity.y) * jumpHeight)`, which is v = √(2·g·h). With g = 9.81 and h = 1.5 (example), v = 5.425.
- **Platform**: `SamplePoint(t) = (1−t)²·P0 + 2(1−t)t·P1 + t²·P2`, the quadratic Bezier. Ping-pong with `timeInterval = 5`: at 7 s, 7 / 5 = 1.4, so the cycle count is 1 (odd) and t = 1 − 0.4 = 0.6, on the way back.
- Slide 39 asks "Is it easy to get on the platform?" Slide 40 moves the code to `FixedUpdate` with `Rigidbody.MovePosition`, so physics knows the platform moves. Slide 41 gives the AnimationCurve flat ends, so the platform waits at each end.

**Exam-style questions this lab could feed**

1. *Transitions or a blend tree for walk-to-run?* A transition switches clips when a condition is met. A blend tree mixes clips continuously, so speed 3.5 shows a pose between walk and run. Use the tree for locomotion and transitions for actions such as jump.
2. *Sample the curve at t = 0.25 for P0 = (0, 0, 0), P1 = (2, 4, 0), P2 = (6, 0, 0).* Weights 0.5625, 0.375, 0.0625. Point = (1.125, 1.5, 0).

### Lab W4 — Terrain Lab

**What you built.** A hand-sculpted Unity Terrain using two Asset Store packs: heights painted with a brush, ground textures painted as layers, then trees and grass. Slides 23 to 28 repeat the W3 treasure chest.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Terrain | A ground object edited with brushes (GameObject → 3D Object → Terrain). | Terrain generation (L6) |
| Raise or Lower Terrain | Left click raises, Shift + click lowers. | Height from noise (L6) |
| Terrain Layer | A ground texture painted on with "Paint Texture". | Sand, grass, rock and ice layers (2025-26 paper) |
| Paint Trees, Paint Details | Brush trees and grass onto the ground. | Tree placement (L6) |

**Slide questions.** Slide 9: a "flat plane" stops you digging down. (Extra, beyond the slides: a new terrain sits at its lowest height, 0. Raise the whole terrain first, then dig.)

**Exam-style question.** *Hand-made or procedural terrain?* Painting gives full control but costs time per area and gives one fixed world. Noise-based generation (W6) gives endless terrain from a few parameters with less direct control.

### Lab W5 — Unreal Level Prototyping

**What you built.** In Unreal 5.6: swapped the player character through the GameMode, blocked out a dungeon with CubeGrid, split rooms into sublevels that load at a door, and lit the dungeon.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Object, Actor, Pawn | Slide 5: "Everything is an Object"; "Actor is any object that can be interacted with"; "Pawn is an Actor that can be controlled by the player or AI". | Engine overview (L1) |
| GameMode | "governs the rule of the game". Its Default Pawn Class sets the starting character. | — |
| Blueprint | Node-based scripting and a reusable class. Must be compiled. | — |
| Prototype pass | A rough level of plain blocks. Slide 10: Prototype Pass → Meshing Pass → Lighting Pass → Polish Pass (hook: P-M-L-P). | Prototyping (L4 slides 37, 38) |
| Sublevel | A part of the level loaded on demand. The Persistent Level is always loaded. "For optimization". | Chunks (L6) |
| Post Process Volume | A region where screen effects such as Exposure Compensation apply. | Post-processing (L7) |
| Emissive material | A glowing surface. "The emissive color range can go outside 1". | L7 |

**Key settings, explained**

- A mannequin is placed first "as a size reference". CubeGrid: select cells, Push (Q) or Pull (E).
- **Streaming door.** The `RoomDoor` Blueprint has two Box Collisions. `OnComponentBeginOverlap` on one runs `Load Stream Level (by Name)`, on the other `Unload Stream Level (by Name)`. The room name is a public Name variable.
- Slide 26 asks "Why so many games have these kind of cinematics?" over a character squeezing through a gap. The slow passage hides loading of the next area.
- **Lighting.** Roof first to block light, a Directional Light through the windows, ExponentialHeightFog with Volumetric Fog for god rays, and Exposure Compensation 6 inside the dungeon's volume only.
- Slide 50: "Emissive material, in general, should not be used as a main source of lighting". Add a point light of the same colour.

**Exam-style questions this lab could feed**

1. *Why block out a level before making art?* Blocks are cheap to change, so layout and scale are tested early. Lecture 4: "People do NOT have perfect imagination. We make design decision based on the prototype".
2. *How can a large level avoid loading screens?* Split it into sublevels, load the next one when the player enters a trigger, unload the one behind, and hide the wait in a corridor.

### Lab W6 — PCG (voxel terrain)

**What you built.** "A very simple Minecraft terrain generator": a cube mesh built in code, chunks of 10 × 10 × 10 voxels around the player, block types textured from a 4 × 4 atlas, heights from layered Perlin noise, and tree prefabs.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Voxel | Slide 4: "essentially a 3D point", drawn as a unit cube. | L6 |
| Mesh data | `m.vertices`, `m.triangles`, `m.uv`, then `m.RecalculateNormals()`. | L3 slide 53, L6 slide 21 |
| Chunk | "World → Chunks → Voxels". One mesh for many voxels. | L6 slide 25 |
| Block type | Data record with top, bottom and side texture indices. "Data-driven generation". | — |
| Texture atlas | One image holding many tiles. | L6 slides 22 to 24 |
| Perlin noise | Coherent noise. Parameters: amplitude, frequency, seed, octave count, persistence, lacunarity. | L6 slides 32 to 35 |

**Key code, explained**

- `AddVoxel(pos, blockType)` loops over 6 faces × 6 corners and adds 36 vertices, each with a UV and a triangle index. It returns at once for type −1 (air). Faces do not share vertices, so each face gets its own normal and shades flat. With 8 shared vertices the normals are averaged and the cube looks wrongly smooth (the 2024-25 "strange lighting" question).
- **Atlas UV**: `offset = (idx % 4, idx / 4)`, `uv = uv / 4 + offset / 4`. Tile 6 has offset (2, 1), so its corners run from (0.5, 0.25) to (0.75, 0.5).

```
GenerateBlocks():                                        // one chunk
    for x, y, z in 0 .. chunkSize-1:
        realPos     = chunk position + (x, y, z)
        rockHeight  = LayeredPerlin(realPos.x, realPos.z, offset (0, 0))
        grassHeight = LayeredPerlin(realPos.x, realPos.z, offset (100, 100))
        if      realPos.y <= rockHeight:                   block = 0   // rock
        else if realPos.y <= rockHeight + grassHeight:     block = 1   // dirt
        else if realPos.y <= rockHeight + grassHeight + 1: block = 2   // grass
        else:                                              block = -1  // air
```

- "Why we need the offset?" Without it both calls return the same value. The offset reads another part of the noise, so dirt thickness varies on its own.
- **Trees**: on a grass block, plant when a third noise (offset 10000) is greater than `Random.Range(0.75, 1)`. Noise gives patches of forest, the random threshold roughens their edges, and each tree gets a random model, scale and facing.
- **Endless world**: `playerChunkPos = floor(playerPos / chunkSize)`. When it changes, the 5 × 5 × 5 chunks around the player are shown or created.

**Slide questions.** Slide 14, "Both components start at Awake(). Problem!": `Chunk.Awake` may run before `TerrainGenerator.Awake` sets `instance`. Fix it with Script Execution Order (slide 14), or do the work in `Start()` (slide 24). Slide 40, a different terrain each time: randomise the seed.

**Exam-style questions this lab could feed**

1. ★ *Pseudo-code for a chunk with rock, dirt and grass.* The loop above, then `AddVoxel((x, y, z), block)` for every cell.
2. ★ *How to place trees naturally?* A separate noise against a random threshold, plus random model, scale and rotation.

### Lab W7 — Godot MCP: a 3D Pac-Man built by prompting

**What you built.** Lab 0 connects an AI coding assistant to the Godot editor and proves the link with a red cube. The main lab builds a 3D Pac-Man in ten prompts: a 13 × 13 maze, a yellow player, white pellets, one pink ghost, win and lose rules, a timer and end screens.

**What MCP is, and how the lab uses it**

MCP stands for Model Context Protocol. (Extra, beyond the slides: it is an open standard that lets an AI assistant call tools offered by another program. The assistant side is the client and the program offering tools is the server.) The handout names the parts:

```
you type a prompt
      |
Cline (VS Code extension: "AI assistant and MCP client"; uses a model through an API key)
      |  MCP tool calls, e.g. read_scene, set_mesh, set_material
godot-mcp-bridge (the MCP server, listed under "mcpServers" in Cline)
      |
addon in the running Godot editor (addons/godot_mcp; the editor shows "MCP Connected")
      |
scenes, nodes and project files change
```

The AI edits the real project step by step, and you can open every scene it made.

**How the lab tells you to work with the agent**

- Lab 0 starts with a read-only check ("Do not modify any files"). If the agent creates files anyway, that is a failure to follow the instruction.
- "Copy and Paste one prompt at a time" and "Wait until each step finishes".
- Each prompt gives exact names and numbers, says what not to do ("Do not add power-ups, levels, sound"), and ends with "Save … Stop".
- Check the result yourself: "Inspect Godot and use read_scene; do not rely only on AI's summary."

**The lecturer's stance on AI tools.** Lecture 1 slide 94: "AI tools can speed up game development", "Use but DO NOT rely", "Very easy to do something. Very difficult to do something well". The labs repeat it. W7 ends: "This is just the beginning! Try refining and improving the game design yourself!" W12 Part II: "Vague prompts gave wrong graphs. Always check the result yourself" and "you must understand every node to check them". For an exam answer: AI speeds up production, but the developer must still understand, check and design.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Node, scene tree | Godot's building block. Nodes form a tree. | Same role as GameObject or Actor |
| Scene (`.tscn`) | A saved node tree that can be instanced in another scene (Maze under Main). | Same role as a prefab |
| MeshInstance3D | Draws a mesh (BoxMesh) with a material (StandardMaterial3D). | Mesh and material (L3) |
| StaticBody3D + CollisionShape3D | A solid, unmoving collider: walls and floor. | Colliders (L1, L10) |
| CharacterBody3D | A body moved by code. `move_and_slide()` moves it and slides along obstacles. | 2023-24 collider question |
| Area3D | A trigger volume. It detects bodies (`body_entered`) and blocks nothing. | Same idea as `OnTriggerEnter` (W3) |
| Signal, group | A signal is an event a node emits (`collected`, `player_caught`). A group is a tag ("player"). | — |
| `_physics_process(delta)` | Runs at the fixed physics rate. `delta` is the step time. | `FixedUpdate`, delta time (W2, W3) |
| CanvasLayer, Control | UI nodes drawn over the 3D view. | — |

**Game logic worth knowing**

- **Grid to world.** The maze is text: `#` wall, `.` corridor, `S` player start, `H` ghost start, `E` exit. It lies on the XZ plane with y up, each cell is 2 units, columns grow toward +X, rows toward +Z, and the grid is centred. One way to write that for 13 × 13: x = (col − 6) × 2, z = (row − 6) × 2. Cell (col 10, row 3) is at x = 8, z = −6.
- **BFS, twice.** At design time: "Run ONE four-direction BFS from S to verify every walkable cell is reachable". At run time the ghost runs a BFS toward the player's cell every 0.5 s and moves to the next cell centre, with "no navmesh or advanced AI". BFS (breadth-first search) visits cells in rings of equal step count, so it finds a shortest path when every step costs the same.

```
every 0.5 s:
    queue = [ghost cell];  cameFrom[ghost cell] = none
    while queue not empty:
        c = queue.pop_front()
        if c == player cell: break
        for n in the 4 neighbours of c:
            if n is not '#' and n not in cameFrom:
                cameFrom[n] = c;  queue.push_back(n)
    walk back from the player cell through cameFrom to get the first step
```

- **Speeds.** Player 4 units per second, ghost 2.5. Diagonal input is normalised. Without that, two keys give a vector of length √2 and a speed of 4 × 1.414 = 5.657.
- **States.** `PLAYING`, `WON`, `LOST` form a small finite state machine. The timer adds `delta` only while `PLAYING`. A win needs `collected_pellets == total_pellets` and the player inside an Area3D placed outside the wall. R reloads the scene.

**Exam-style questions this lab could feed**

1. *(MCQ) Which line matches the lecturer's view of AI tools?* "Use but DO NOT rely."
2. *What does MCP do in this lab?* It is the protocol through which the assistant (Cline, the client) calls editor tools exposed by the Godot bridge (the server), so prompts become real scene edits.
3. *Why is a pellet an Area3D and a wall a StaticBody3D?* A pellet must detect the player without stopping it. A wall must stop movement.
4. *Use MDA on this game.* Mechanics: collect all pellets, a slower ghost, one exit, a timer. Dynamics: you outrun the ghost on straights but dead ends trap you, and the timer pushes risk. Aesthetics: tension and challenge.

### Lab W10 — Shader (force field and deform)

**What you built.** In a URP project: a hand-written "ForceField" shader on a sphere that glows where it touches other objects and at its outline, is see-through, scrolls a texture and shows click hits. Then a "DragDeform" vertex effect in Shader Graph.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Vertex shader (`vert`) | Runs per vertex. Outputs the clip-space position. | Pipeline (L3); grass movement (L7 slide 17) |
| Fragment shader (`frag`) | Runs per covered pixel. Returns its colour. | Fragments (L3) |
| `appdata`, `v2f` | Vertex input struct, and the struct interpolated from vertex to fragment. | — |
| Depth texture | `_CameraDepthTexture`: depth of the opaque scene at each pixel. | L7 slide 14; decal shader |
| Queue, ZWrite, Blend | The settings that make a shader transparent. | Alpha blending (L7) |
| Shader Graph | Node-based editor. Slide 4: "Only URP has the node-based editor". | — |

**Key code, explained** ★ (fragment shader, slides 18 to 25, condensed)

```
my_z         = i.screenPos.w
background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenPos.xy))
deltaDepth   = background_z - my_z
effect       = pow(max(0, 1 - deltaDepth / _DepthEffect), _EffectPow)
effect      += pow(max(1 - dot(i.normal, i.viewDir), 0), _EffectPow)      // border
return fixed4(_Color.xyz, min(effect, 1))
```

- `UnityObjectToClipPos(v.vertex)` ("what is this function for?") applies the model, view and projection matrices: object space to clip space.
- `my_z` is the eye depth of the shield pixel. "Why use w component?" The projection matrix's last row is [0 0 1 0], so clip w equals view-space z.
- `background_z` is the eye depth of the opaque surface behind this pixel. `LinearEyeDepth` turns the raw non-linear depth into a distance.
- `deltaDepth` is the gap between the shield and what is behind it. The next line flips it, so a small gap gives a strong effect. With `_DepthEffect = 0.5` and `_EffectPow = 2.5`, a gap of 0.1 gives 1 − 0.1 / 0.5 = 0.8 and 0.8^2.5 = 0.5724. A gap of 0.5 or more gives 0.
- The border term is near 0 where the surface faces the camera and near 1 at the outline.

```
camera o--------->|shield pixel            |wall behind
       |<- my_z ->|<----- deltaDepth ----->|
       |<----------- background_z -------->|
```

- **Transparency** (slide 25): `"Queue" = "Transparent"` so it draws after opaque objects, `ZWrite Off` so it does not hide what is behind, `Blend SrcAlpha OneMinusSrcAlpha`. Hook: Queue, ZWrite, Blend.
- **Animation**: `animatedUV.x += _Time * _AnimSpeed`, with texture Wrap Mode set to Repeat.
- **Hit effect**: C# raycasts from the mouse and sends hit points with `mat.SetVectorArray`. The shader colours pixels within `_HitRadius * hitProgress` of a hit.
- **DragDeform**: a weight falls off with distance from the grabbed point, and the vertex is lerped toward position + drag offset.

**Exam-style questions this lab could feed**

1. ★ *Explain `background_z` and `deltaDepth`.* `background_z` is the linear eye depth of the scene behind the pixel, read from the camera depth texture at the pixel's screen position. `deltaDepth` is that minus the pixel's own depth. It is small where the surface meets other geometry, which is what gets highlighted.
2. *Which space is each value in?* `v.vertex` object; `o.vertex` clip; `worldPos`, `normal`, `viewDir` world; `screenPos.xy / w` screen (0 to 1); `my_z` view-space depth.

### Lab W11 — Navigation (NavMesh and A*)

**What you built.** A cube maze with a baked NavMesh, an agent that walks to where you click, staircases, a gap bridged by a NavMesh Link and a moving obstacle. Then a 10 × 10 grid of pillars with a hand-written A*.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| NavMesh | L9 slide 86: "just a representation of walkable areas". NavMesh Surface → Bake. Blue is walkable. | L9 slides 84 to 87 |
| NavMeshAgent | Walks on the NavMesh: `agent.SetDestination(point)`. | L9 slide 92 |
| Agent settings | Slide 12: Radius 0.25, Height 1.75, Step Height 0.15, Max Slope 45. | — |
| NavMesh Link | Joins two parts across a gap. Has a Cost Modifier. | "OffMeshLink" (L9 slide 92) |
| NavMeshObstacle | A moving blocker that agents avoid. | L9 slide 92 |
| Raycast | A ray from the camera through the mouse. The hit point is the destination. | Rays (L11) |

**Slide questions**

- Gaps between the blue area and walls (slide 14) are the agent radius. Lower the Radius to shrink them.
- Only one staircase is passable (slide 20) because the taller steps exceed Step Height.
- A higher link Cost Modifier (slide 23) makes the agent walk round instead of crossing.
- Re-baking with `BuildNavMesh()` for one removed path: "Is it a good approach with this exercise? Actually no". It rebuilds everything for a small change, but "is suitable for procedurally generated map".

**Key code, explained**

- `computeDistance = flatDist + heightDifference × heightCostMultiplier`, or infinity above `maxHeightDifference = 0.5`. With multiplier 2, a 0.3 step between neighbours costs 1 + 0.6 = 1.6.
- `heuristicCost = nbrDist + straight-line distance to the target`. That is F = g + h, and the open set is sorted by it.
- Each node stores `from`. The path is read backwards from the target and reversed.
- The lab code is "a quick prototype for learning only" and sets `nbr.distance` even when the new path is worse. In an exam, update only when the new cost is lower.

**Exam-style questions this lab could feed**

1. *A* versus Dijkstra?* Dijkstra expands the node with the lowest cost so far and spreads in all directions. A* adds a heuristic for the remaining cost, so it heads toward the goal and visits fewer nodes.
2. *"NavMesh, A*: what are their differences? Can we mix them together?"* (slide 47). The NavMesh is the map. A* is the search. L9 slide 86: "There are multiple ways to apply A* on it".

### Lab W12 — Unreal Animation and Simple AI (Parts I and II)

**What you built.** Part I (Unreal 5.8.1): imported the Mixamo "Link", made a 2D Blend Space and an Animation Blueprint, and added run on Left Shift. Part II: each step is done by hand or by a prompt to Cline, which drives the Unreal editor through an MCP plugin. Steps: jump state machine, sword and shield on bone sockets, an armed animation set, an upper-body slash and combo, then a slime enemy with a behavior tree, damage, an HP bar and respawn.

**Concepts and engine terms**

| Term | What it is | Where it shows up in lectures |
|---|---|---|
| Blend Space | Unreal's blend tree. Axes HorSpeed (−300 to 300) and Speed (−300 to 800). | Blending (L2) |
| Animation Blueprint | EventGraph computes variables each frame; AnimGraph outputs the pose. | State machine (L2) |
| State machine | "outputs one pose at a time and switches on rules". | L2 slide 34, FSM (L9) |
| Montage, Slot | "A montage is a clip you trigger, such as an attack". It plays through a Slot node. | — |
| Layered blend per bone | Blends the slot onto the bones from Spine up, so the legs keep walking. | Animation Layer (L2 slide 38) |
| Socket | A named attach point on a bone. | Skeleton (L2) |
| Behavior Tree, Blackboard | "Behavior Tree = the AI's decision logic. Blackboard = its memory." | L9 slides 23 to 28 |
| Selector, Sequence | "Selector: try children left to right; the first that succeeds runs. Sequence: run children in order." | L9 slide 26 |
| Decorator | A condition on a branch, here on the Blackboard key SeeingPlayer. | — |
| AI Controller, Nav Mesh Bounds Volume | The controller runs the tree. The volume marks where a NavMesh is built (press P: green). | NavMesh (L9) |

**Key settings, explained**

- **Blend-space inputs** (Part I, PDF page 18): HorSpeed = velocity · actor right vector. Speed = length of velocity, negated when velocity · forward is below 0.
- **Jump** (slide 16): states Locomotion, Fall Loop, Land. Locomotion → Fall Loop on IsFalling; Fall Loop → Land on NOT IsFalling; Land → Locomotion automatically near the clip's end with a 0.2 s blend. "No separate 'Jump' state: falling covers it."
- **Equipping** is re-attaching: Left Ctrl flips AtArms and moves the sword and shield between carrying anchors (Spine) and holding anchors (hand, forearm). "Blend Poses by bool" picks the armed blend space.
- **Slime tree**: ROOT → Selector → Roaming (random reachable point within 2500 → AI Move To → Wait 5 ± 1 s) | PursuingPlayer (AI Move To the player, then attack).
- **Decorators**: Roaming runs only if SeeingPlayer "Is Not Set", PursuingPlayer only if "Is Set". Observer Aborts = Self on Roaming stops the roam the moment the player is seen. Without it, the slime finishes its roam and wait first.
- **Combat**: the sword needs a collision box ("No shape, no overlap, no hit"). On overlap during a montage it calls OnHit(25) on a slime with 100 Hp. HP bar Percent = Hp / OriHp, e.g. 75 / 100 = 0.75. Event Tick turns the bar toward the camera, otherwise it is seen edge-on from the side.
- Slide 57: the top of the slime's 1D blend space equals Max Walk Speed (600), so full speed plays the full walk clip.

**Exam-style questions this lab could feed**

1. *Draw and explain a behavior tree for an enemy that roams and chases.* The slime tree above, naming Selector, Sequence, the Blackboard key and the two decorators.
2. *How can a character attack while walking?* Play the attack as a montage on an upper-body slot and blend it per bone from the spine over the locomotion pose.
3. *One swing hits two or three times. How to allow one hit per swing?* Record that this swing has already hit the target and ignore further overlaps until the next swing starts.

---

## Engine vocabulary: Unity vs Unreal vs Godot

Entries marked (extra) are not in the labs or slides.

| Idea | Unity | Unreal | Godot |
|---|---|---|---|
| Thing in the world | GameObject | Actor (Pawn, Character) | Node |
| Part attached to it | Component | Component (Scene, Static Mesh, Box Collision) | Child node |
| Reusable template | Prefab | Blueprint class | Scene (`.tscn`) instanced in another scene |
| Level file | Scene | Level, with sublevels | Scene (Main.tscn) |
| Scripting | C# script (MonoBehaviour) | Blueprint; C++ (extra) | GDScript (extra; the handout says .NET is not required) |
| Per-frame hook | `Update()`; `FixedUpdate()` for physics | Event Tick; Event Blueprint Update Animation | `_process(delta)` (extra); `_physics_process(delta)` for physics |
| Start hook | `Awake()`, `Start()` | Event BeginPlay | `_ready()` (extra) |
| Transform | Transform: position, eulerAngles, scale | Location, Rotation (Roll, Pitch, Yaw), Scale | Node3D transform |
| Rigid body | Rigidbody | Simulate Physics on a component (extra) | RigidBody3D (extra) |
| Solid collider | Box, Sphere, Capsule, Mesh Collider | Capsule, Box Collision, simplified collision on a mesh | StaticBody3D + CollisionShape3D |
| Trigger | `OnTriggerEnter` | Generate Overlap Events + On Component Begin Overlap | Area3D + `body_entered` |
| Walking character | Rigidbody + Capsule Collider (W3) or NavMeshAgent (W11) | Character with Character Movement | CharacterBody3D + `move_and_slide()` |
| Animation logic | Animator + Animator Controller | Animation Blueprint | AnimationTree (extra) |
| Parameter blending | Blend Tree | Blend Space | — |
| Navigation | NavMesh Surface, NavMeshAgent, NavMesh Link, NavMeshObstacle | Nav Mesh Bounds Volume, AI Move To | Grid BFS in the lab |
| AI logic | Scripts | Behavior Tree + Blackboard + AI Controller | Script with states |
| Material and shader tools | Material; shader code; Shader Graph (URP) | Material graph; Material Instance | StandardMaterial3D |
| Axes and handedness | Left-handed, x right, y up, z forward (L1 slide 89) | Left-hand rule "like Unity and Unreal" (L1 slide 86); z up (lab offsets); x forward (extra) | Y up (W7); right-handed, −z forward (extra) |
| Length unit | Speeds of 2 and 5 in W3; 1 unit = 1 m (extra) | cm: "Max Walk Speed 800 cm/s" | Cells of 2 units; 1 unit = 1 m (extra) |
| Winding order | Clockwise (L3 slide 53) | Counter-clockwise (L3 slide 53) | Clockwise (extra) |
| Default rendering path | Forward (L3 slide 124) | Deferred (L3 slide 124) | Compatibility renderer chosen in W7; forward (extra) |
| Run and stop | Play button | Play; F8 in W5 (detaches from the character, extra) | F5 run, F8 stop |

---

## Check yourself

1. (MCQ) `Time.deltaTime` is used in movement code to: (a) smooth the input, (b) make speed independent of frame rate, (c) convert degrees to radians, (d) apply gravity.
2. The W2 wheel (radius 0.565) rolls 1 unit. How many degrees does it turn?
3. (MCQ) Which shows a private field in the Inspector? (a) `public static`, (b) `[SerializeField]`, (c) `GetComponent`, (d) `Instantiate`.
4. What is the difference between `transform.forward` and `Vector3.forward`?
5. (MCQ) A change to a prefab reaches every instance when you: (a) Bake, (b) Compile, (c) Apply, (d) Instantiate.
6. In the W3 2D blend tree, what are Pos X and Pos Y, and why is walking listed twice?
7. Jump height 2, g = 9.81. What launch speed does the W3 formula give?
8. The moving platform has `timeInterval = 5`. What is t at 12 s, and which way is it moving?
9. Give the four level-building passes from W5 in order.
10. (MCQ) According to Lecture 3, the default rendering paths are: (a) Unity deferred, Unreal forward; (b) both forward; (c) Unity forward, Unreal deferred; (d) both deferred.
11. Why does `AddVoxel` add 36 vertices for one cube and not 8?
12. Atlas 4 × 4, texture index 9, corner UV (1, 0). What is the final UV?
13. Why is `grassHeight` sampled with an offset of (100, 100)?
14. (MCQ) In the Godot lab, MCP is: (a) a renderer, (b) a physics body, (c) the protocol through which the AI assistant calls editor tools, (d) a pathfinding algorithm.
15. Quote the lecturer's two lines on AI tools.
16. (MCQ) The Pac-Man ghost finds its route with: (a) a NavMesh, (b) A*, (c) a grid BFS every 0.5 s, (d) random turns.
17. In the force-field shader, what is `deltaDepth`, and where is it smallest?
18. (MCQ) Which is NOT part of making the shader transparent? (a) `"Queue" = "Transparent"`, (b) `ZWrite Off`, (c) `Blend SrcAlpha OneMinusSrcAlpha`, (d) `RecalculateNormals()`.
19. In the W11 A* lab, two neighbouring nodes are 1 apart with a height difference of 0.4 (multiplier 2, maximum 0.5). What is the cost? What if the difference is 0.7?
20. In the slime's behavior tree, what do the Selector, the Blackboard and "Observer Aborts = Self" each do?

**Answers**

1. (b). Speed × deltaTime is the distance for this frame.
2. 1 / (2π × 0.565) × 360 = 1 / 3.55 × 360 = 101.4°.
3. (b).
4. `transform.forward` is the object's own z axis in world space and changes when it rotates. `Vector3.forward` is always (0, 0, 1).
5. (c).
6. Pos X is `movementHorizontal` (sideways part of the movement) and Pos Y is `speed`. Walking is listed again at y = −2 with time scale −1, so it plays in reverse for backward movement.
7. √(2 × 9.81 × 2) = √39.24 = 6.264.
8. 12 / 5 = 2.4, cycle count 2 (even), so t = 0.4 and it is moving from start to end.
9. Prototype, Meshing, Lighting, Polish.
10. (c).
11. Each face has its own vertices, so each face has its own normal and UVs. Shared vertices would average the normals and the lighting would look wrong.
12. Offset = (9 % 4, 9 / 4) = (1, 2). UV = (1/4 + 1/4, 0 + 2/4) = (0.5, 0.5).
13. So it reads a different part of the noise from `rockHeight`. Otherwise the two heights would be identical.
14. (c).
15. "Use but DO NOT rely." "Very easy to do something. Very difficult to do something well."
16. (c).
17. The depth of the scene behind the pixel minus the pixel's own depth. It is smallest where the force field meets other geometry.
18. (d). That is a mesh function from the PCG lab.
19. 1 + 0.4 × 2 = 1.8. With 0.7 the difference is over the maximum, so the cost is infinite and the step is impassable.
20. The Selector tries Roaming then PursuingPlayer and runs the first that succeeds. The Blackboard stores the key SeeingPlayer. Observer Aborts = Self stops the Roaming branch as soon as the key is set, without waiting for the roam and wait to finish.

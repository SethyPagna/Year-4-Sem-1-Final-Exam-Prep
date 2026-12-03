# Lec 07 — Shader

> **Built from:** all 54 slides of "Lecture 7 - Shader.pdf" (text and pictures), plus all 43 pages of "Lab W10 - Shader.pdf" (force field shader, hit effect, Shader Graph deform).
> **Exam weight:** high. The 2025-26 paper had three shader questions taken straight from this material: explain `background_z` and `deltaDepth` in the lab's depth-texture fragment shader (1 mark), explain screen-space reflection (2 marks), and name the shader that projects a texture through a proxy cube (1 mark). The "name four techniques in this screenshot" question also draws on this lecture (decal, toon, bloom, fog, reflection).

---

## Easy lesson — read this first

> **How to use this note.** Read this easy lesson first (about 20 to 30 minutes). It explains the whole lecture in simple words. Then read the detailed Parts below it. If a word is new, look it up in `0b - Glossary.md`. If the maths is new, read `0a - Basics From Zero.md` first.

### 1. The big picture

For every picture, the graphics card must decide where each corner of each object goes and what colour each pixel gets. A **shader** is the small program that makes these decisions. This lecture uses shaders to make glass, fog, cartoon looks, bullet holes, fur, glow and mirrors.

Think of a shader as a recipe card given to a kitchen with thousands of cooks. Each cook follows the same card on a different pixel.

```
 shader = vertex shader (place the corners) + fragment shader (colour the pixels)
        |
        +-- depth texture (how far is each pixel?) --> fog, force-field glow, decals, reflection
        +-- blending (mix new colour with old)       --> glass, fur, force field
        +-- moving vertices                          --> grass sway, toon outline, fur shells
        +-- whole-image tricks                       --> HDR, tone mapping, bloom, reflection
```

### 2. What you need before you start

- **3D model words** (mesh, vertex, triangle, normal, texture, shader): read `0a - Basics From Zero.md`, section 12.
- **Vectors and the dot product** (used for lighting and reflection): sections 3 and 5.
- **Matrices as "moving between spaces"** (object space to world space and back): sections 7 and 8.
- **Lerp, mixing two values**: section 9. The alpha formula is a lerp.
- **Reading pseudo-code**: section 11. The shader code in this note is short and uses simple maths.

### 3. The ideas, one at a time

**Idea 1: A shader is a small program with two jobs**

A 3D object is a mesh: a list of corner points joined into triangles. To draw it, the graphics card runs two small programs that you write. The first program runs once for every corner. The second runs once for every pixel the triangle covers. Between them, fixed hardware works out which pixels each triangle covers.

The official words are:

- **Vertex shader** means the program that runs once per vertex (corner). It decides where the vertex lands on the screen. It can also move the vertex.
- **Fragment shader** means the program that runs once per fragment. A **fragment** is one pixel that a triangle covers. It returns one colour.
- **Rasterizer** means the fixed hardware between the two. It is not your code.

Tiny example: a triangle has 3 vertices, so the vertex shader runs 3 times. If it covers 5,000 pixels, the fragment shader runs 5,000 times.

In the exam: "Which shader runs per vertex and which runs per pixel?" Do not say the vertex shader runs per pixel.
Full detail: Part 1 below (1.1).

**Idea 2: The depth texture is a picture of distances**

The graphics card keeps a **z-buffer**. It holds one number per pixel: the depth of the nearest surface drawn there so far. If a new surface is farther, the card throws it away. This is how solid objects hide each other.

The official word is **depth texture**. It means the z-buffer given to your shader as a picture. A shader can read it. In Unity it is called `_CameraDepthTexture`. Picture a grey image: dark for near, light for far.

Two facts matter. The depth texture holds the **solid** scene only. And its stored number is **not** a real distance: `LinearEyeDepth` changes it into **eye depth**, the distance in front of the camera in world units.

In the exam: "What is the depth texture and how do you read it?" Say: the z-buffer as a texture; sample it at the pixel's screen position; use `LinearEyeDepth` to get a distance.
Full detail: Part 1 below (1.3 and 1.4).

**Idea 3: Where is this pixel on the screen? (clip space, w, screen UV)**

The vertex shader must output a position in **clip space**. This has four numbers: x, y, z, w. The last number, **w**, equals how far the point is in front of the camera. That is its eye depth.

The graphics card divides x and y by w. This is the **perspective divide**. The results are called **NDC** (normalised device coordinates), and x and y run from −1 to 1. Then `× 0.5 + 0.5` gives the **screen UV**, which runs from 0 to 1 across the screen. You use the screen UV as an address into a screen-sized picture such as the depth texture.

Tiny example from the note: clip position (2, −1, 3.5, 4) gives NDC (0.5, −0.25, 0.875), screen UV (0.75, 0.375) and eye depth 4.

In the exam: "Why use the w component as the eye depth?" Answer: the projection matrix copies the view-space depth into w.
Full detail: Part 1 below (1.4).

**Idea 4: Alpha blending, mixing new colour with old colour**

Glass lets you see what is behind it. When a see-through pixel lands on a pixel that already has a colour, you must mix the two. The official word is **alpha blending**. **Alpha (α)** means opacity: 1 is solid, 0 is invisible.

```
c_out = α_s · c_s + (1 − α_s) · c_d
```

- `c_s` is the colour of the **source**: the new object being drawn.
- `α_s` is the alpha of the source.
- `c_d` is the colour of the **destination**: what is already in the frame buffer (the image being built for the screen).

It is a lerp from the old colour to the new colour. A new example: a red source (1, 0, 0) with α_s = 0.5 over a blue destination (0, 0, 1).

```
c_out = 0.5·(1, 0, 0) + 0.5·(0, 0, 1) = (0.5, 0, 0.5)
```

The note's slide example gives (0.58, 0.16, 0.42). The alpha belongs to the new object, not the background.

In the exam: "Blend this colour over that background." Use the formula, show each step.
Full detail: Part 2 below (2.2).

**Idea 5: Porter-Duff operators keep the alpha too**

Alpha blending gives only three numbers. It does not say how see-through the result is. That matters when you combine two see-through layers into a new layer. The official words are **Porter-Duff compositing operators**. There are twelve rules. Each one chooses two weights, F_A and F_B:

```
α_o = α_A·F_A + α_B·F_B
C_o = C_A·F_A + C_B·F_B
```

A is the source (new) and B is the destination (already drawn). Two rules to know well:

- **A over B**: A in front, B shows where A does not cover. Output alpha: `α_o = α_A + α_B·(1 − α_A)`.
- **A atop B**: A is painted onto B but clipped to B's shape. Output alpha: `α_o = α_B`.

Tiny example from the note: A = (0.9, 0.2, 0.1) with α_A = 0.6, and B = (0.1, 0.1, 0.9) with α_B = 0.5. A over B gives α_o = 0.6 + 0.5·(1 − 0.6) = 0.8. A atop B gives α_o = 0.5.

Memory hook for five rules: **O**ver, **I**n, **O**ut, **A**top, **X**or. Slide 7 has a typo in the *over* colour formula. Write (1 − α_A), not (1 − α_B).

In the exam: "Give the alpha and colour of A over B or A atop B."
Full detail: Part 2 below (2.3).

**Idea 6: Drawing order, and why it fails (depth peeling)**

The z-buffer keeps one surface per pixel, so it cannot handle glass well. The common fix is to draw solid objects first. Then draw see-through objects from far to near. The setting is `"Queue" = "Transparent"`.

Sorting fails when objects interlock. Three bars can be in a cycle: blue in front of yellow, yellow in front of red, red in front of blue. No object can go first.

The official word for the fix is **depth peeling**. You sort per pixel instead of per object:

Pass 1 draws the nearest see-through surface (layer 0). Pass 2 draws again but rejects pixels that match layer 0, which reveals layer 1. Repeat for 4 to 8 layers. Then blend the layers **back to front** (farthest first) with the *over* operator.

The cost is large: 4 to 8 layers means drawing the see-through geometry 4 to 8 times.

In the exam: "Why can't we sort transparent objects?" Name interlocking objects and depth peeling. Remember back to front.
Full detail: Part 2 below (2.1, 2.4 and 2.5).

**Idea 7: Fog, tint by depth**

What you see: a pool where far objects look foggier and deep objects almost vanish. How it is made: read the depth texture, then tint each pixel towards a fog colour. The tint is stronger when the depth is larger.

```
fog = saturate((d - _FogStart) / (_FogEnd - _FogStart))
col.rgb = lerp(col.rgb, _FogColor.rgb, fog)
```

`d` is the depth, and `saturate` clamps to 0..1. Tiny example (checked): d = 15, start = 10, end = 20 gives fog = 0.5. With col (0.8, 0.8, 0.8) and fog colour (0.4, 0.5, 0.6) the result is (0.6, 0.65, 0.7). For water, the useful depth is the gap from the surface to the bottom: the lab's `deltaDepth`.

In the exam: "How would you make fog?" Say: depth texture, then tint the colour by depth.
Full detail: Part 3 below (3.1).

**Idea 8: Grass sway, move the vertices**

What you see: grass blades waving in the wind. How it is made: the **vertex shader** pushes each vertex sideways. The push comes from a sine wave or a scrolling noise picture. The roots should move least. The move happens before the transform to clip space. The mesh file never changes. Tiny example: a tip vertex (uv.y = 1) moves by the full sway and a root vertex (uv.y = 0) by 0.


In the exam: "How would you animate grass?" Say: apply vertex movement in the vertex shader.
Full detail: Part 3 below (3.2) and Part 7 (7.3).

**Idea 9: Toon shading, outline plus flat light**

What you see: a cartoon look, like *The Wind Waker*. The official words are **toon shading** or **cel shading**. It uses two tricks.

**The outline** has three steps:

Draw the object again in an extra pass (one more drawing of the mesh by the shader). Push every vertex outward along its **vertex normal** and colour the copy black. **Flip the faces**: draw only faces pointing away from the camera (`Cull Front`, which skips faces that point at the camera). The copy then hides behind the real object and shows only as a ring around the edge.

**The lighting** is cut into steps. Normal diffuse light is `NdotL`, which changes smoothly. Toon light uses `float lightIntensity = NdotL > 0 ? 1 : 0;`. This means: lit or unlit, nothing between. The result is two flat bands.

Tiny example (checked): a surface with N·L = 0.8 gets light 0.8 in normal shading and 1 in toon shading. A surface with N·L = −0.8 gets 0 in both.

In the exam: "How would you make a cartoon look?" Give both tricks and the key lines.
Full detail: Part 3 below (3.3), and P5 in the practice questions.

**Idea 10: Decals, stickers projected through a hidden box**

What you see: bullet holes on a wall. You cannot cut the wall for every shot. The official word is **decal shader**. It projects a texture onto a surface through a **proxy object**: a hidden box (cube) that marks where the sticker goes.

The cube's own fragment is called the "Faker". It pretends to be the point further away on the real surface. Steps:

1. Read the **depth texture** at this pixel to find the real surface behind the cube.
2. Rebuild that point's **world position**.
3. Multiply by the cube's **world-to-object (w2o)** matrix to get its local space.
4. If any local coordinate is outside −0.5..0.5, discard the pixel. Otherwise `UV = local.xy + 0.5`. Sample the sticker.

Tiny example from the note: local point (0.1, −0.1, −0.5) is inside, and UV = (0.1 + 0.5, −0.1 + 0.5) = (0.6, 0.4).

In the exam: "What is this shader called?" Answer: decal shader. Do not say the texture is drawn on the cube.
Full detail: Part 3 below (3.4), and Q3.

**Idea 11: Triplanar mapping, texture without UVs**

A terrain made by the computer (marching cubes) has no hand-made UVs. So `tex2D` (the call that reads a colour from a texture at a UV) has nothing to read. The official word is **triplanar projection**: projection from three planes. Use the world position as the UV three times, along x, y and z. Then blend the three by the normal.

```
float3 triW = abs(parameters.normal);
triW = triW / (triW.x + triW.y + triW.z);
surface.albedo = albedoX * triW.x + albedoY * triW.y + albedoZ * triW.z;
```

`abs` drops the sign. Dividing by the sum makes the weights add up to 1. Tiny example from the note: normal (0.6, 0.8, 0) has sum 1.4, so the weights are (0.4286, 0.5714, 0): 43 % x and 57 % y.

In the exam: "Texture a generated cave." Say: triplanar, sample three times, weight by the absolute normal, divide by the sum.
Full detail: Part 3 below (3.5), and P6.

**Idea 12: Fur, many shells of the same mesh**

What you see: a fuzzy ball. The official word is **shell**. You draw the same mesh many times. Each copy is slightly bigger and shows only dots where hairs are. Stacked dots look like hairs. The key line is:

```
float3 P = v.vertex.xyz + v.normal * _FurLength * FURSTEP;
```

Each pass has a larger `FURSTEP` (0.00, 0.05, 0.10 ...). The shells are alpha-blended. Outer shells have fewer, fainter dots, so hairs taper. N shells means the mesh is drawn N times.

In the exam: "Which line makes each shell bigger?" The line above. `FURSTEP` changes from pass to pass.
Full detail: Part 3 below (3.6).

**Idea 13: Post-processing, HDR, tone mapping and bloom**

A **post-processing** effect works on the finished image of the whole screen. These ideas go together:

- **LDR** (low dynamic range): colour values stop at 1, so the sun and a lamp look equally bright.
- **HDR** (high dynamic range): values above 1 are allowed.
- **Tone mapping** squeezes HDR values into 0..1, because a screen shows only 0 to 1. Basic **Reinhard** is `C_mapped = C_HDR / (1 + C_HDR)`.
- **Bloom** adds a soft glow around bright regions.

Tiny example from the note: C_HDR = 1 gives 0.5. C_HDR = 4 gives 0.8. Basic Reinhard never reaches 1. The extended form `C_HDR · (1 + C_HDR / C_white²) / (1 + C_HDR)` maps C_white to exactly 1.

Memory hook: **HDR stores it, bloom spreads it, tone mapping squeezes it.**

In the exam: "Calculate the tone-mapped value." Use the formula and show each step.
Full detail: Part 4 below.

**Idea 14: Four ways to make a reflection**

What you see: a shiny floor or a mirror. The lecture shows four ways (**D-M-P-S**):

1. **Duplicate world**: build a flipped copy of the room behind a window. Old and exact, but everything is drawn twice.
2. **Mirror camera**: a second camera behind the mirror draws into a **render texture**, which is shown on the mirror. Costly: the scene is drawn again per mirror.
3. **Reflection probe**: render the surroundings once into a **cube map** (six square pictures forming a cube). Cheap, but baked. Moved objects are not shown.
4. **Screen-based reflection** (SSR): search the image already drawn.

Full detail: Part 5 below (5.1 to 5.3).

**Idea 15: Screen-space reflection, step by step**

SSR is a post-processing trick. It finds what a shiny pixel reflects by searching the image the camera has already drawn. It uses four maps: Scene Color, Scene Normal, Reflection Mask (which pixels are reflective) and Scene Depth.

1. Draw the scene and keep the four maps.
2. For each reflective pixel, rebuild its view-space position. Read its normal N.
3. V is the ray from the camera to that point. Reflect it: `R = V − 2(V·N)N`.
4. **Ray march**: step along R. At each step read the depth stored at that screen position.
5. When the step is **behind** the stored depth, the ray has hit. Copy the scene colour there.
6. If the ray leaves the screen, fall back to a probe or sky.

Tiny example from the note: V = (0, −0.6, 0.8) and N = (0, 1, 0). V·N = −0.6. R = (0, −0.6, 0.8) − 2·(−0.6)·(0, 1, 0) = (0, 0.6, 0.8). The ray bounces up and keeps going forward.

Limit: it reflects only what is on screen.

In the exam (2 marks): "What is SSR and how does it work?" Define it, list the steps, add one limitation.
Full detail: Part 5 below (5.4), and Q2.

**Idea 16: The lab's force field, built in eight steps**

The lab builds a blue see-through dome. Memory hook: **T**exture, **L**ight, **D**epth, **D**elta, **F**lip, **B**order, **T**ransparent, **A**nimate.

1. **Texture**: `tex2D(_MainTex, i.uv)` reads the hexagon texture at this pixel's UV.
2. **Light**: `max(0, dot(lightDirection, i.normal)) * col`. The dot product says how much the surface faces the light. Example: N·L = 0.8 multiplies the colour by 0.8.
3. **Depth**: `ComputeScreenPos` gives the screen address. The fragment shader divides by w, then reads the depth texture there.
4. **Delta** (the key step): `my_z = i.screenPos.w` is the shield's own eye depth. `background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenPos.xy))` is the eye depth of the solid thing behind it. `deltaDepth = (background_z - my_z)` is the gap. It is 0 where the dome touches something.
5. **Flip**: we want bright where the gap is small. Divide by `_DepthEffect`, then `1 - deltaDepth`, then `max(0, ...)`, then `pow(effect, _EffectPow)`. From the note: gap 0.1 gives 0.5724. `_DepthEffect` is the glow width and `_EffectPow` is its sharpness.
6. **Border**: `effect += pow(max(1-dot(i.normal, i.viewDir), 0), _EffectPow);`. `viewDir` points from the surface to the camera. The glow is about 0 in the middle of the dome and about 1 at the outline. At 60° it is 0.5^2.5 = 0.1768.
7. **Transparent**: `"Queue" = "Transparent"` draws after solid objects. `ZWrite Off` does not save the shield's depth. `Blend SrcAlpha OneMinusSrcAlpha` is alpha blending. `return fixed4(_Color.xyz, effect)` uses `effect` as alpha.
8. **Animate**: `animatedUV.x += _Time * _AnimSpeed;` slides the texture and needs **Wrap Mode = Repeat** (addresses past 1 wrap back to the start). `effect * texColor.r` makes the glow show only on hexagon cells.

Two traps: use `LinearEyeDepth` before you subtract, and keep the shield out of the depth texture, or `deltaDepth` would be 0 everywhere.

In the exam: "Explain `background_z` and `deltaDepth`" (1 mark). Also "explain each line" of the flip, border and transparency code.
Full detail: Part 6 below (6.1 to 6.9), and Q1, P1, P2, P3.

**Idea 17: Talking to a shader from C#, the hit ripple**

A script can feed numbers to a shader every frame with `mat.SetInt`, `mat.SetFloat`, `mat.SetVector` and `mat.SetVectorArray`. In the lab, a click casts a ray with `Physics.Raycast` to find the hit point. The script keeps a list: world position in xyz and a **progress** value in w that rises from 0 to 1 over one second. In the shader, a fragment is inside a ripple if `length(hitPos - i.worldPos) < _HitRadius * hitProgress`. The circle grows with time, and the hit colour fades back with `lerp`.

Tiny example from the note: progress 0.4 gives radius 0.25·0.4 = 0.1, so a fragment 0.08 away is inside.

In the exam: "Explain what this loop draws and how the C# script drives it." See P4.
Full detail: Part 6 below (6.10), and P4.

**Idea 18: Shader Graph and the drag-deform shader**

**Shader Graph** is a node-based editor: you wire boxes (nodes) instead of typing code. It works with URP (the Universal Render Pipeline). The graph ends in a **Vertex** block (Position) and a **Fragment** block (Base Color and more).

The DragDeform graph pulls vertices near a grabbed point. Each vertex measures its distance `d` to the grab point. Its weight is `Maximum((1 − d) / EffectSize, 0)`, so close vertices get a high weight and follow the drag vector (EndDrag − StartDrag). `DragEffect` is the final Lerp amount: 1 is deformed, 0 is original. The result goes from world space back to object space because the Vertex block expects object space.

Tiny example from the note: EffectSize = 2, d = 0 gives weight 0.5. d = 0.5 gives 0.25. d = 1 gives 0.

In the exam: "What does `DragEffect` do, and why is there a World to Object node?"
Full detail: Part 7 below.

**Smaller topics you should recognise**

- **Semantics** (`POSITION`, `NORMAL`, `TEXCOORD0`, `SV_POSITION`, `SV_Target`): tags that tell the graphics card what each field means.
- **ShaderLab, Properties and structs** (`appdata`, `v2f`): a property needs a variable of the same name in the code. A **material** is a shader plus its input values.
- **`UnityObjectToClipPos`** moves a vertex to clip space. **`TRANSFORM_TEX`** applies tiling and offset. **Swizzling** picks parts such as `.xyz`.
- **Render queue and `IgnoreProjector`**: the queue sets draw order. `IgnoreProjector` stops Projector components affecting the object.
- **Porter-Duff list**: over, clear, source, in, out, atop, dest, dest.over, dest.in, dest.out, dest.atop, xor.
- **Rim lighting or Fresnel effect** *(extra)*: the usual name for the force-field border glow.
- **Soft particles and shoreline foam** *(extra)*: other uses of `deltaDepth`.
- **Unity's decal shader** (Decal Projector, slide 30) and **bloom in the lab ("Boom!")**: values above 1 with bloom on blow the view out to white.
- **Code versus graph**: ForceField is typed code. DragDeform is a Shader Graph.

### 4. How to answer the exam questions, step by step

**Type A: "Explain `background_z` and `deltaDepth`" (read this code)**

Frame: "`my_z` is ... because ... . `background_z` is ... found by ... . `deltaDepth` is ... so it is about 0 where ... ."

Model answer: `my_z = i.clipPos.w` is the eye depth of the fragment being drawn, because w of a clip-space position holds the view-space depth. `background_z` is the eye depth of the solid scene behind this pixel. It comes from sampling `_CameraDepthTexture` at the pixel's screen position, then `LinearEyeDepth` turns the raw value into a distance. `deltaDepth = background_z − my_z` is the gap between this surface and what lies behind it. It is about 0 where the object touches other geometry and large where only empty space is behind.

**Type B: "What is screen-space reflection and how does it work?" (2 marks)**

Frame: "SSR is a ... technique that uses only ... . Steps: 1 ..., 2 ..., 3 ... . Its limit is ... ."

Model answer: SSR is a post-processing technique that finds reflections using only what is already drawn on screen: colour, depth and normals. Unlike a probe, it copes with moving objects. For each reflective pixel, rebuild its view-space position and read its normal N. Reflect the camera ray V with R = V − 2(V·N)N. Ray march along R and compare each step with the depth buffer. When the ray goes behind the stored depth, copy the scene colour there. The limit: it cannot show anything off-screen or hidden.

**Type C: "What is this shader called?" and "How would you make this effect?"**

Frame: "I would use ... . The idea is ... . The steps are ... . The key line is ... ."

Model answer for a decal: A decal shader. A hidden proxy cube covers the surface. For each pixel, read the depth texture, rebuild the surface point's world position, and use the world-to-object matrix to get local space. If it is inside −0.5..0.5, local xy + 0.5 is the UV. Example: local (0.1, −0.1) gives UV (0.6, 0.4).

For "name four techniques in this screenshot", name the technique and the object: "decal shader for the bullet holes on the wall", "screen-space reflection on the wet floor", "bloom around the neon sign", "toon shading with outline on the characters".

**Type D: Blending and number questions**

Steps for blending: write the formula, name the source (new) and destination (old), multiply the source by α_s, multiply the destination by (1 − α_s), then add number by number.

Worked example from the note (check question 3): colour (0.2, 0.8, 0.4), alpha 0.25, over (0.6, 0.4, 0.0).

```
c_out = 0.25·(0.2, 0.8, 0.4) + 0.75·(0.6, 0.4, 0.0) = (0.05, 0.2, 0.1) + (0.45, 0.3, 0) = (0.5, 0.5, 0.1)
```

For the force-field flip (P1) with `_DepthEffect = 0.5`, `_EffectPow = 2.5`, gap 0.1: 0.1/0.5 = 0.2, 1 − 0.2 = 0.8, max(0, 0.8) = 0.8, 0.8^2.5 = 0.5724. For triplanar (check question 15): normal (0, 0.6, −0.8) gives weights (0, 0.4286, 0.5714). For tone mapping (check question 16): C_HDR = 3 gives 0.75 (basic) and 1.0 (extended, C_white = 3).

### 5. Quick check

1. Which shader runs once per vertex, and which runs once per pixel?
Answer: The vertex shader runs once per vertex. The fragment shader runs once per fragment (pixel).

2. Blend red (1, 0, 0) with alpha 0.5 over blue (0, 0, 1).
Answer: 0.5·(1, 0, 0) + 0.5·(0, 0, 1) = (0.5, 0, 0.5).

3. In depth peeling, in which order are the layers blended?
Answer: Back to front (farthest layer first).

4. What does `LinearEyeDepth` do?
Answer: It turns the raw 0..1 depth value into a distance in front of the camera, in world units.

5. `my_z = 3.2`, `background_z = 3.5`, `_DepthEffect = 0.5`, `_EffectPow = 2`. What is `effect`?
Answer: deltaDepth = 0.3. 0.3/0.5 = 0.6. 1 − 0.6 = 0.4. 0.4² = 0.16.

6. What stops the black outline copy from hiding the whole object?
Answer: The faces are flipped (only back faces are drawn), so the copy sits behind the object and shows only around the edge.

7. A decal cube point has local position (0.2, 0.7, 0). Is it inside?
Answer: No. y = 0.7 is more than 0.5, so the pixel is discarded.

8. Which reflection method cannot show an object that moved after set-up?
Answer: The reflection probe, because its cube map is baked in advance.

### 6. Where to go next

1. Read these `★` Parts first: 2.2 (alpha blending), 2.3 (Porter-Duff), 2.5 (depth peeling), 3.3 (toon), 3.4 (decal), 4.2 (tone mapping), 5.4 (screen-based reflection), 6.5 (`deltaDepth`) and 6.8 (transparency). Then read Parts 1.3 and 1.4, and Part 6 in order.
2. Do Group H (Shaders) in `5 - Calculation Drills.md`.
3. Do the section "Lecture 7 — Shader" in `6 - MC Question Bank.md`.
4. Study the worked past-paper questions the note names, solved in `2 - Past Papers Worked Solutions.md`: Q1 (`background_z` and `deltaDepth`), Q2 (screen-space reflection) and Q3 (the proxy-cube shader). Then try practice questions P1 to P6 in the note.
5. Finish with "Common mistakes" and "Check yourself" at the end of the note.

---

## The lecture in one minute

- A **shader** is a small program that runs on the graphics card. The **vertex shader** runs once per vertex and decides where the vertex lands on screen. The **fragment shader** runs once per covered pixel and decides its colour.
- **Semi-transparency** is hard because the z-buffer keeps only one surface per pixel. Colours are mixed with **alpha blending**: `c_out = α_s·c_s + (1 − α_s)·c_d`. **Porter-Duff operators** (twelve rules, e.g. *A over B*, *A atop B*) also keep the alpha of the result. Sorting objects fails when they interlock, so **depth peeling** extracts the transparent layers one by one and composites them back to front.
- The **depth texture** is the z-buffer handed to the shader as a picture. Many effects come from it: **fog** (tint by depth), the lab's **force-field intersection highlight** (`deltaDepth`), **decals** and **screen-space reflection**.
- **Grass animation** is vertex movement in the vertex shader. The lab's Shader Graph deform is the same idea.
- **Toon (cel) shading** = a black **outline** (push the mesh out along vertex normals, flip the faces, paint black) + **discretized lighting** (`NdotL > 0 ? 1 : 0`).
- A **decal shader** projects a texture onto a surface through a proxy cube: depth texture → world position of the surface → world-to-object transform → position inside the cube → UV.
- **Triplanar projection** textures large or generated surfaces by projecting from three planes and weighting by the normal. **Fur** is drawn with **shells**: the same mesh drawn in several passes.
- **Post-processing**: **HDR** allows colour values above 1, **tone mapping** (Reinhard `C/(1+C)`) squeezes them back to 0–1, **bloom** makes bright regions glow.
- **Reflection**, four ways: duplicate mirrored world, mirror camera + render texture, reflection probe (baked cube map), **screen-based reflection** (ray march in the depth buffer; dynamic, but only reflects what is on screen).
- The **lab** builds a transparent force field: texture → simple lighting → read depth texture → `deltaDepth` → flip and sharpen → rim (border) → transparency → scrolling texture → hit ripples driven from C#.

| Question the exam asks | Tool from this lecture |
|---|---|
| "What are `background_z` and `deltaDepth` in this fragment shader?" | Part 6.5: depth texture, `LinearEyeDepth`, `w` = eye depth |
| "What is screen-space reflection and how does it work?" | Part 5.4: colour, normal and depth maps; reflect the view ray; ray march against the depth buffer |
| "This shader projects a texture via a proxy cube. What is it called?" | Part 3.4: **decal shader** |
| "Blend this colour over that background" | Part 2.2: alpha blending formula |
| "Give the alpha and colour of A over B / A atop B" | Part 2.3: Porter-Duff |
| "Why can't we just sort transparent objects?" | Part 2.4–2.5: interlocking objects, depth peeling |
| "How would you make fog / swaying grass / a cartoon look / bullet holes / fur / a glowing light?" | Parts 3 and 4, one recipe each |
| "Name four techniques used in this screenshot" | Any named effect here, attached to a specific object in the picture |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Shader | "programs/shaders" (lab p. 3) | A program run by the GPU to place vertices and colour pixels. |
| Vertex shader | "apply vertex movement in the vertex shader" (s. 17) | The part that runs once per vertex. It can move vertices. |
| Fragment shader | `fixed4 frag (v2f i) : SV_Target` (lab) | The part that runs once per pixel a triangle covers. It returns a colour. |
| Alpha (α) | "Color blending with alpha values" (s. 2) | Opacity. 1 = solid, 0 = invisible. |
| Source / destination | "c_s is the color of the source object … c_d is the color before blending (sometime referred to as destination)" (s. 4) | Source = the new thing being drawn. Destination = what is already in the frame buffer. |
| Alpha blending | "we need to use a blending function" (s. 4) | Mix new and old colour by the new object's alpha. |
| Porter-Duff compositing operators | "To preserve the transparency information … Classically, there are twelve rules." (s. 5) | A family of rules for combining two RGBA images that also says what the output alpha is. |
| z-buffer | "they don't work well with the z-buffer algorithm" (s. 3) | Per-pixel record of the nearest depth drawn so far. |
| Depth texture | "First we get the depth texture (secretly from the z-buffer)" (s. 14) | The z-buffer exposed as a texture a shader can read. In Unity: `_CameraDepthTexture`. |
| Eye depth | "the eye depth of the shield" (lab p. 18) | Distance from the camera to a point, measured along the camera's forward axis, in world units. |
| Depth peeling | "we get the layers one by one" (s. 10) | Render the transparent objects several times, each time skipping the layers already captured. |
| Fog | "the further away the object, the foggier it is" (s. 13) | Tint the colour more as depth grows. |
| Toon / cel shading | "A cartoonish shading method" (s. 18) | Flat bands of light and dark plus a dark outline. |
| Decal shader | "It projects a texture onto a surface. Typically, it is done by a proxy object (e.g. cube)" (s. 23) | A sticker (bullet hole, blood, paint) drawn on whatever surface lies inside a box. |
| Proxy object | "a proxy object (e.g. cube)" (s. 23) | A stand-in mesh that is not what you see; it only marks where the effect applies. |
| w2o transform | label on s. 27 | World-to-object matrix, the inverse of the object's world transform. |
| Triplanar projection | "A fancy way of saying projection from three planes" (s. 32) | Texture by world position along x, y and z, then blend the three by the normal. |
| Shell (fur) | "We use something called shell, and perform multiple passes with the shader" (s. 36) | Copies of the mesh, each a little bigger, stacked to fake hair. |
| LDR / HDR | "color value is bounded by 0 to 1 … Low Dynamic Range"; "HDR can model color values exceeding 1" (s. 40) | LDR clamps brightness at 1. HDR lets the sun be far brighter than a lamp. |
| Tone mapping | "map the HDR values … to the 0 to 1 range" (s. 42) | A curve that compresses HDR colours to what a screen can show. |
| Bloom | "adds a soft glow around bright regions of an image" (s. 43) | Bright pixels bleed light onto their neighbours. |
| Reflection probe | "define a volume for 'baking the environment' … projected into a cube map" (s. 47) | A pre-rendered 360° picture of the surroundings used as the reflection. |
| Cube map | s. 47 | Six square images forming the inside of a cube, looked up by a direction. |
| Screen-based reflection | "can handle a dynamic scene … the reflection must come from what can be seen on the screen" (s. 49) | Screen-space reflection (SSR): find the reflected colour by searching the image already rendered. |
| Ray marching | "re-project them into view space for ray marching" (s. 52) | Step along a ray in small steps and test at each step. |
| Shader Graph | "a node-based shader editor for Unity" (lab p. 3) | Build a shader by wiring boxes instead of typing code. |
| URP | "Only URP has the node-based editor" (lab p. 4) | Universal Render Pipeline, one of Unity's render pipelines. |

---

## Part 1 — Shader basics you need before the slides (recap; lab pp. 9–14)

> **In plain words.** This part explains what a shader is, using the lab's code. A shader is a small program with two jobs: the vertex shader places corners and the fragment shader colours pixels. Think of one worker who moves the corners and many workers who each paint one pixel. The exam cares because later questions quote this code.
>
> **Words in this part.** *shader* = small program that runs on the graphics card. *vertex* = a corner point of a mesh. *vertex shader* = runs once per vertex and places it on screen. *fragment* = one pixel that a triangle covers. *fragment shader* = runs once per fragment and returns a colour. *rasterizer* = fixed hardware that finds which pixels a triangle covers. *clip space* = four-number position the vertex shader outputs. *NDC* = clip x, y, z divided by w; x and y run −1 to 1. *w* = the fourth clip number; here it equals eye depth. *perspective divide* = dividing by w. *UV* = a 2D address into a texture, from 0 to 1. *sampling* = reading the colour of an image at an address. *z-buffer* = per-pixel record of the nearest depth so far. *depth texture* = the z-buffer given to a shader as a picture. *eye depth* = distance in front of the camera, in world units. *ZTest* = compare a new depth with the stored one. *ZWrite* = save the new depth into the z-buffer. *material* = a shader plus the values for its inputs. *ShaderLab* = Unity's wrapper language for shader files. *Properties* = inputs you can edit on the material. *semantic* = tag after a colon that says what a field means. *swizzling* = picking parts such as .xyz or .w. *fixed4* = low-precision four-number type, used for colours. *sampler2D* = a texture variable in shader code. *TEXCOORD0* = general data slot, often the UV. *SV_POSITION* = the clip-space position output. *SV_Target* = marks the colour that the fragment shader returns. *lerp* = mix two values: lerp(a, b, t) = a + (b − a)·t.

The lecture slides assume you already know what a shader is. The lab teaches it by example. This Part collects the basics in one place. The Rendering note covers the full pipeline and its matrices.

### 1.1 What a shader is

A mesh is a list of vertices joined into triangles. To draw it, the GPU runs two small programs that you write:

1. **Vertex shader**: runs **once per vertex**. Input: the vertex's position, normal and UV as stored in the mesh (object space). Its one compulsory job is to output the vertex position in **clip space**. It may also move the vertex (grass sway, deformation) and pass extra data down.
2. **Fragment shader** (also called pixel shader): runs **once per fragment**. A fragment is one pixel that a triangle covers. Input: the values the vertex shader output, **interpolated** across the triangle. Output: one RGBA colour.

Between the two, the **rasterizer** (fixed hardware, not your code) works out which pixels each triangle covers and interpolates the vertex outputs for each of them.

```
 mesh vertex (object space: position, normal, uv)
      │
      │  VERTEX SHADER        runs once per vertex
      │  o.vertex = UnityObjectToClipPos(v.vertex);
      ▼
 clip space (x, y, z, w)      w = how far in front of the camera (eye depth)
      │  GPU divides by w
      ▼
 NDC  x, y in −1..1  ── ×0.5 + 0.5 ──►  screen UV 0..1  ── ×(W, H) ──►  pixel
      │
      │  RASTERIZER           fills each triangle, interpolates the vertex outputs
      ▼
 fragment (one per covered pixel)
      │
      │  FRAGMENT SHADER      runs once per fragment
      │  return colour;
      ▼
 depth test against the z-buffer  →  blend with what is there  →  frame buffer
```

A **material** is a shader plus the values for its inputs (which texture, which colour, which numbers). The lab: "Create shader and material named 'ForceField'. Assign the material with the shader to the sphere" (lab p. 7).

### 1.2 Texture sample

A texture is an image. A **UV coordinate** is a 2D address into it: u runs left to right and v bottom to top, both from 0 to 1. **Sampling** means "give me the colour of the image at this address":

```
fixed4 texColor = tex2D(_MainTex, i.uv);   // lab p. 9
```

`tex2D(texture, uv)` returns four numbers (r, g, b, a). If the texture's **Wrap Mode is Repeat** (the lab sets this on p. 8), an address outside 0..1 wraps around, so u = 1.3 reads the same texel as u = 0.3. That is what makes UV scrolling (Part 6.9) work.

### 1.3 Depth buffer and depth texture ★

- The **depth buffer** (z-buffer) holds one number per pixel: the depth of the nearest surface drawn there so far. When a new fragment arrives, the GPU compares depths (**ZTest**). If the new fragment is farther, it is thrown away. If it is nearer, its colour is kept and its depth is written (**ZWrite**). This is how opaque objects hide each other without sorting.
- The **depth texture** is that same information given to your shader as a texture. Slide 14: "First we get the depth texture (secretly from the z-buffer)". The slide shows where to get it in each engine: Unity's `_CameraDepthTexture` shader variable and an Unreal material node, `PixelDepth`. The picture on slide 14 shows a construction-site scene on the left and its depth texture on the right: a grey image, dark where surfaces are near and light where they are far.
- It holds the depth of the **opaque** scene only. Transparent objects do not write depth (`ZWrite Off`), so they are not in it. This is why a transparent shield can ask "how far is the solid thing behind me?".
- The stored value is a **non-linear** number between 0 and 1, not a distance. `LinearEyeDepth(...)` converts it to **eye depth**: the distance in front of the camera in world units.

### 1.4 Clip space, NDC and screen UV inside a shader ★

> **How to read this.** Start with the clip position, four numbers (x, y, z, w). Step 1: divide x, y and z by w to get NDC. Step 2: take NDC x and y, multiply by 0.5, then add 0.5. This gives the screen UV, a 0 to 1 address. Step 3: multiply the UV by the screen width and height to get the pixel. The number w on its own is the eye depth, the distance in front of the camera. `ComputeScreenPos` prepares these numbers in the vertex shader, but the divide by w is done in the fragment shader.

- **Clip space** is what the vertex shader outputs: `UnityObjectToClipPos(v.vertex)` applies the model, view and projection matrices in one call. The result has four components (x, y, z, w). With the course's projection matrix the last row is [0 0 1 0], so **w = the view-space z of the point = its eye depth**. (extra, beyond the slides: Unity's own view space looks down −z, so there w = −z_view. Either way w is the positive distance in front of the camera.)
- **NDC** (normalised device coordinates) = clip.xyz ÷ clip.w. x and y run from −1 to 1 across the screen. The division by w is the **perspective divide**.
- **Screen UV** runs 0 to 1 across the screen: (0, 0) is one corner and (1, 1) the opposite corner. uv = ndc.xy × 0.5 + 0.5. It is the address you use to sample a screen-sized texture such as the depth texture.
- `ComputeScreenPos(clipPos)` prepares this. It returns a 4-component value whose **xy ÷ w is already the 0..1 screen UV** and whose **w is still the clip w**. The division by w is done **in the fragment shader**, per pixel. Dividing in the vertex shader and letting the GPU interpolate the result gives wrong screen positions inside large triangles.

Worked example. A vertex has clip position (2, −1, 3.5, 4).

```
NDC        = (2/4, −1/4, 3.5/4)      = (0.5, −0.25, 0.875)
screen UV  = (0.5·0.5+0.5, −0.25·0.5+0.5) = (0.75, 0.375)
eye depth  = w = 4 units in front of the camera
on a 1920×1080 screen: pixel = (0.75·1920, 0.375·1080) = (1440, 405)
```

### 1.5 ShaderLab structure (lab pp. 9–13, 21, 25)

Unity shader files are written in **ShaderLab**, a wrapper language, with the actual vertex and fragment code inside it. The lab starts from Unity's unlit shader and only shows the parts that change. The whole file looks like this. Lines marked `(template)` are from Unity's template and are not printed on the lab slides.

```
Shader "Unlit/ForceField"                          // name shown in the material's shader menu
{
    Properties                                     // inputs you can edit on the material
    {
        _MainTex ("Texture", 2D) = "white" {}
        _DepthEffect("Depth effect", float) = 0.5
        _EffectPow("Effect power", float) = 2.5
    }
    SubShader
    {
        Tags { "RenderType"="Opaque" }             // when and how to draw (changed on lab p. 25)
        LOD 100

        Pass                                       // (template) one draw of the mesh
        {
            CGPROGRAM                              // (template) start of the shader code
            #pragma vertex vert                    // (template) "the vertex shader is the function vert"
            #pragma fragment frag                  // (template) "the fragment shader is the function frag"
            #include "UnityCG.cginc"               // (template) Unity's helper functions and macros

            struct appdata { ... };                // mesh  → vertex shader
            struct v2f     { ... };                // vertex shader → fragment shader
            sampler2D _MainTex;                    // one variable per property, same name
            float4 _MainTex_ST;

            v2f vert (appdata v) { ... }           // vertex shader
            fixed4 frag (v2f i) : SV_Target { ... }// fragment shader
            ENDCG
        }
    }
}
```

**Properties.** Each line is `_Name ("Label in Inspector", Type) = default`. Types used in the lab: `2D` (a texture), `float`, `Vector` (four numbers; the lab uses it for colours). A property does nothing until the code declares a variable with the **same name** (`sampler2D _MainTex;`, `float _DepthEffect;`, `float4 _Color;`). Lab p. 21 labels this step "Add input for the shader". C# scripts set the same names with `mat.SetFloat`, `mat.SetVector`, `mat.SetInt`, `mat.SetVectorArray` (lab pp. 30, 36).

**The two structs and their semantics.** A **semantic** is the tag after the colon. It tells the GPU what a field means.

```
struct appdata                     // what the mesh gives the vertex shader
{
    float4 vertex : POSITION;      // vertex position, object space
    float3 normal : NORMAL;        // vertex normal, object space
    float2 uv     : TEXCOORD0;     // first UV set
};
struct v2f                         // "vertex to fragment"
{
    float2 uv      : TEXCOORD0;
    UNITY_FOG_COORDS(1)            // template: room for Unity's built-in fog value
    float4 vertex  : SV_POSITION;  // clip-space position (compulsory)
    float3 normal  : TEXCOORD1;    // world-space normal
    float4 screenPos : TEXCOORD2;  // added on lab p. 16
    float3 worldPos  : TEXCOORD3;  // added on lab p. 23
    float3 viewDir   : TEXCOORD4;  // added on lab p. 23
};
```

| Semantic | Meaning |
|---|---|
| `POSITION` | Input vertex position from the mesh (object space). |
| `NORMAL` | Input vertex normal from the mesh. |
| `TEXCOORD0` (input) | The mesh's UV. |
| `SV_POSITION` | Output clip-space position. The rasterizer needs it. |
| `TEXCOORD0…n` (in `v2f`) | General-purpose slots. Anything put here is interpolated across the triangle. The name says "texture coordinate" but it can carry normals, positions, anything. |
| `SV_Target` | On the fragment function: "the return value is the colour for the render target". |

**Built-in functions, variables and macros used in the lab** (lab p. 12 points to Unity's Shader Reference, p. 13 to "Shaders also have built-in variables"):

| Name | What it gives you |
|---|---|
| `UnityObjectToClipPos(v.vertex)` | Object space → clip space (model, view, projection in one step). The lab keeps asking "what is this function for?": this is the answer. |
| `unity_ObjectToWorld` | The object's model (local-to-world) matrix. `mul(unity_ObjectToWorld, v.vertex)` = world position. |
| `mul(M, v)` | Matrix × vector. |
| `TRANSFORM_TEX(v.uv, _MainTex)` | Applies the material's Tiling and Offset: `uv * _MainTex_ST.xy + _MainTex_ST.zw`. |
| `_MainTex_ST` | (tiling x, tiling y, offset x, offset y) of `_MainTex`. The lab material uses tiling 10 × 10. |
| `tex2D(_MainTex, uv)` | Sample a texture at a UV. |
| `_WorldSpaceLightPos0` | The main light. For a directional light, `.xyz` is the direction towards the light in world space. |
| `UnityWorldSpaceViewDir(worldPos)` | Vector from the surface point to the camera (camera position − worldPos), not normalised. |
| `ComputeScreenPos(clipPos)` | Clip position → value whose xy ÷ w is the 0..1 screen UV; w unchanged. |
| `_CameraDepthTexture` | The camera's depth texture (opaque scene). Declared as `sampler2D _CameraDepthTexture;`. |
| `SAMPLE_DEPTH_TEXTURE(tex, uv)` | Reads the raw depth value stored at that UV (non-linear, 0..1). |
| `LinearEyeDepth(d)` | Raw depth → eye depth in world units. |
| `_Time` | Time since the level loaded, as four numbers (t/20, t, 2t, 3t). |
| `UNITY_FOG_COORDS`, `UNITY_TRANSFER_FOG`, `UNITY_APPLY_FOG` | Unity's own built-in distance fog, left over from the template. They play no part in the force-field effect. |
| `normalize`, `dot`, `length`, `max`, `min`, `pow`, `lerp` | Standard maths. `lerp(a, b, t) = a + (b − a)·t`. GLSL calls it `mix` (lecture slide 8). |

Types: `float`, `float2/3/4` (vectors), `fixed4` (a low-precision 4-vector, used for colours), `sampler2D` (a texture). **Swizzling** picks components: `.xyz`, `.xy`, `.w`, `.r` (r, g, b, a are the same slots as x, y, z, w).

---

## Part 2 — Semi-transparency (slides 2–11)

> **In plain words.** This part is about see-through objects such as glass. The z-buffer keeps one surface per pixel, so it handles glass badly. The part teaches how to mix colours (alpha blending), how to keep the output alpha (Porter-Duff), and how to handle layers (depth peeling). The exam asks for blending calculations and for why sorting fails.
>
> **Words in this part.** *semi-transparency* = see-through, so some light passes through. *alpha (α)* = opacity: 1 is solid, 0 is invisible. *source* = the new object being drawn. *destination* = the colour already in the frame buffer. *frame buffer* = the image being built for the screen. *alpha blending* = mixing new and old colour by the new alpha. *Porter-Duff operators* = twelve rules to combine two images and their alphas. *over, in, out, atop, xor* = five of the rules; each keeps different regions. *F_A, F_B* = the two weights that choose which rule it is. *RGBA* = red, green, blue and alpha. *render order* = the order in which objects are drawn. *interlock* = objects that overlap each other in a cycle. *depth peeling* = draw the see-through layers one at a time. *layer* = one see-through surface in front of another. *render target* = a hidden image the GPU draws into. *GLSL* = a shader language; its `mix` is the same as lerp. *Render Queue* = the group that sets draw order.

Section title: "Semi-transparency: Color blending with alpha values".

### 2.1 Why transparent objects are a problem (slide 3)

The picture is a glass table with balls on it and under it. The slide says:

- "You don't see this a lot in games because they are difficult to deal with"
- "And that is because they don't work well with the z-buffer algorithm"
- "To make them work, the most common strategy is to manipulate the rendering order to control which object is render first"

Why the z-buffer fails here: it stores **one** depth per pixel and assumes the nearest surface completely hides everything behind it. Glass does not hide what is behind it. If the glass is drawn first and writes its depth, the ball behind it fails the depth test and is never drawn, so there is nothing to see through the glass. The result now depends on draw order, which the z-buffer was supposed to make irrelevant.

The common fix (the slide's "manipulate the rendering order"): draw all opaque objects first, then draw the transparent objects from **far to near**, each one blended on top of what is already there. The lab does exactly this with `"Queue" = "Transparent"`, `ZWrite Off` and `Blend SrcAlpha OneMinusSrcAlpha` (Part 6.8).

### 2.2 Alpha blending ★ (slide 4)

> **How to read this.** The formula is `c_out = α_s · c_s + (1 − α_s) · c_d`. Here c_s is the colour of the new object, α_s is its alpha, and c_d is the colour already there. Step 1: multiply the new colour by α_s, for each of r, g and b. Step 2: multiply the old colour by (1 − α_s). Step 3: add the two results. The alpha belongs to the new object only. The answer has three numbers and no alpha.

Problem it solves: a new see-through fragment lands on a pixel that already has a colour. What is the final colour?

```
c_out = α_s · c_s + (1 − α_s) · c_d
```

- `c_s` = colour of the **source** (the object being drawn now)
- `α_s` = alpha of the source
- `c_d` = colour **before** blending (the **destination**, already in the frame buffer)

It is a lerp from the old colour to the new colour by α_s.

Slide example. Background = (0.1, 0.1, 0.9). Object = (0.9, 0.2, 0.1, 0.6), so α_s = 0.6.

```
c_out = 0.6·(0.9, 0.2, 0.1) + (1 − 0.6)·(0.1, 0.1, 0.9)
      = (0.54, 0.12, 0.06) + (0.04, 0.04, 0.36)
      = (0.58, 0.16, 0.42)
```

Slide: "But notice that this removes the transparency information." The answer has only three numbers. The formula does not say what the alpha of the result is. That is fine when the destination is a solid screen, but not when you are combining two see-through layers into a new layer that will itself be put over something later.

### 2.3 Porter-Duff compositing operators ★ (slides 5–8)

> **How to read this.** A is the new object and B is the object already drawn. Each rule uses α_o = α_A·F_A + α_B·F_B and C_o = C_A·F_A + C_B·F_B. The letters F_A and F_B are weights, and each rule picks different ones. For *A over B*, first find α_o = α_A + α_B·(1 − α_A). Then add C_A·α_A and C_B·α_B·(1 − α_A), and divide by α_o. For *A atop B*, the output alpha is B's alpha. Use (1 − α_A) in the over formula, not (1 − α_B).

Slide 5: "To preserve the transparency information. We can use Porter-Duff compositing operators. Classically, there are twelve rules."

The slide-5 picture is a 3 × 4 grid of small images, each combining a red square (destination) and a blue square (source) by one rule. The twelve labels are: **over, clear, source, in, out, atop, dest, dest.over, dest.in, dest.out, dest.atop, xor**.

Slide 6 names A = the **source** (new object) and B = the **destination** (already drawn), and gives the general form. Each operator is only a different choice of two weights F_A and F_B:

```
α_o = α_A·F_A + α_B·F_B
C_o = C_A·F_A + C_B·F_B
```

"α_o, α_A, α_B are the alpha values of output, source (new object) and destination (already drawn). C_o, C_A, C_B are color of output, source, destination. F_A, F_B are the weights, which is different for different operators."

Slide 6 illustrates five of them (A is a blue square, B an orange circle), each for opaque shapes, half-transparent shapes and a "conceptual sub-pixel overlay". Read the overlay as one pixel split into four regions: a fraction α_A is covered by A, a fraction α_B by B.

```
            ◄─ α_A ─►
          ┌─────────┬─────────┐ ▲
          │ A and B │ B only  │ α_B
          ├─────────┼─────────┤ ▼
          │ A only  │ neither │
          └─────────┴─────────┘
```

| Operator | What is kept | "A and B" | "A only" | "B only" |
|---|---|---|---|---|
| A over B | A in front, B wherever A does not cover it | A | A | B |
| A in B | A only where B exists | A | – | – |
| A out B | A only where B does not exist | – | A | – |
| A atop B | B's shape, with A painted on top inside it | A | – | B |
| A xor B | Each where the other is absent | – | A | B |

(extra, beyond the slides: the weights are over F_A = 1, F_B = 1 − α_A; in F_A = α_B, F_B = 0; out F_A = 1 − α_B, F_B = 0; atop F_A = α_B, F_B = 1 − α_A; xor F_A = 1 − α_B, F_B = 1 − α_A. In the slide-6 general form, C stands for colour already multiplied by its own alpha. Slide 7 writes the alphas out explicitly and divides by the output alpha at the end.)

**Slide 7: the two operators written out.**

A over B (ordinary "draw A in front of B"):

```
α_o = α_A + α_B·(1 − α_A)

      C_A·α_A + C_B·α_B·(1 − α_A)
C_o = ───────────────────────────
                 α_o
```

> Slide check: slide 7 prints the last bracket of the *over* colour formula as (1 − α_B). The standard formula, and the one consistent with slide 6 and with the slide's own alpha line, uses **(1 − α_A)**: B shows through the part of the pixel that A does **not** cover. If the exam hands you the formula, use what is printed on the paper. If you must recall it, write (1 − α_A).

A atop B (A painted onto B, clipped to B's shape):

```
α_o = α_A·α_B + α_B − α_A·α_B      ( = α_B )

      C_A·α_A·α_B + C_B·α_B·(1 − α_A)
C_o = ───────────────────────────────      ( = C_A·α_A + C_B·(1 − α_A) )
                   α_B
```

Worked example. A = (0.9, 0.2, 0.1) with α_A = 0.6. B = (0.1, 0.1, 0.9) with α_B = 0.5.

```
A over B
  α_o = 0.6 + 0.5·(1 − 0.6) = 0.6 + 0.2 = 0.8
  numerator = 0.6·(0.9, 0.2, 0.1) + 0.5·0.4·(0.1, 0.1, 0.9)
            = (0.54, 0.12, 0.06) + (0.02, 0.02, 0.18) = (0.56, 0.14, 0.24)
  C_o = (0.56, 0.14, 0.24) / 0.8 = (0.7, 0.175, 0.3)        result RGBA = (0.7, 0.175, 0.3, 0.8)

A atop B
  α_o = 0.6·0.5 + 0.5 − 0.6·0.5 = 0.5                        (B's alpha, unchanged)
  C_o = 0.6·(0.9, 0.2, 0.1) + 0.4·(0.1, 0.1, 0.9) = (0.58, 0.16, 0.42)
                                                             result RGBA = (0.58, 0.16, 0.42, 0.5)
```

Check: if B is opaque (α_B = 1), *over* gives α_o = 1 and C_o = 0.6·A + 0.4·B = (0.58, 0.16, 0.42). That is slide 4's alpha blending. Alpha blending is "A over an opaque B".

**Slide 8: A atop B as code** (GLSL, where `mix` is the lerp):

```
vec4 compositeAAtopB(vec4 colorA, vec4 colorB) {
    // 1. Where B is completely invisible, result is invisible
    if (colorB.a <= 0.0) {
        return vec4(0.0);
    }
    // 2. Blend RGB: A is layered on top of B based on A's opacity
    vec3 outRGB = mix(colorB.rgb, colorA.rgb, colorA.a);
    // 3. Final alpha is entirely defined by B's alpha
    float outA = colorB.a;
    return vec4(outRGB, outA);
}
```

- Step 1: atop only exists where B exists. No B, no output. It also avoids dividing by α_B = 0.
- Step 2: `mix(B, A, α_A)` = B·(1 − α_A) + A·α_A. This is the simplified colour formula above.
- Step 3: α_o = α_B.

Where games use atop: painting something onto an existing shape without spilling outside it (a scorch mark on a sprite, UI masks). *Over* is the everyday transparency blend.

Memory hook for the five: **O**ver **I**n **O**ut **A**top **X**or. *In* and *out* keep only A. *Atop* keeps B's outline. *Xor* keeps everything except the overlap.

### 2.4 Issues with per-object ordering (slide 9)

Slide: "Will ordering the object able to handle the following case? Recall that ordering objects have many limitations! That is why we use the z-buffering algorithm."

Pictures: a see-through car with its seats, engine and wheels all visible inside each other, and a call-back to an earlier lecture slide ("Sorting – a problem": "The object can be rasterized in any order. We can sort by object distance, but this will only work for simpler case"). That inset shows two crossing bars (sortable) and three bars that overlap in a cycle:

```
 Simple case: sorting works              Cyclic case: sorting fails

      ┌──────┐                             blue   is in front of yellow
      │yellow│   yellow is in front        yellow is in front of red
   ┌──┤      ├──┐  of blue everywhere.     red    is in front of blue
   │  └──────┘  │  Draw blue, then yellow.
   │    blue    │                              blue ──over──► yellow
   └────────────┘                                ▲               │
                                                 └─ red ◄──over──┘
                                           No object can be drawn "first".
```

Sorting gives **one** order per object. But the correct order can differ from pixel to pixel: objects can interlock, pass through each other, or sit inside each other (the car). Then no per-object order is correct everywhere.

### 2.5 Depth peeling ★ (slides 10–11)

> **How to read this.** Read the pseudo-code in three blocks. Block 1 draws the nearest layer into layer 0. Block 2 loops over layers 1 and up. Each pass gives the shader the depth of the previous layer, and the shader throws away pixels that are not behind it. Block 3 loops from the farthest layer to the nearest and blends each one with the *over* operator. Remember: peel front to back, blend back to front.

Slide 10: "The solution is to use depth peeling, in which we get the layers one by one."

Idea in one sentence: do the sorting **per pixel** instead of per object, by rendering the transparent objects several times and capturing the nearest remaining surface each time.

Steps (slide 10 wording):

- "**Pass 1 (Layer 0):** The engine renders all transparent objects normally, using a standard depth test. This pass captures the absolute closest transparent surface to the camera. The color is saved, and the depth values are written to a depth texture."
- "**Pass 2 (Layer 1):** The engine renders the transparent objects *again*. This time, the shader compares the new pixel depths against the depth texture from Pass 1. It intentionally **rejects** any pixels that match the depth of Layer 0. This reveals the *second* closest transparent surface."
- "**Pass N (Layer N):** This process repeats. Pass 3 rejects pixels from Passes 1 and 2, revealing the third layer, and so on."
- "**Compositing:** Once a set number of layers is collected (usually 4 to 8), the engine composites them together from back to front, resulting in perfectly blended transparency regardless of how the objects intersect."

The picture shows a teapot: Layer 0 (its outside front), Layer 1 (the surfaces just behind), Layer 2, Layer 3 (almost empty), then the blended see-through teapot.

One pixel's view ray crossing four transparent surfaces:

```
 camera ──────►   A        B         C        D
                  │        │         │        │
 pass 1  keep the nearest ............ A            → layer 0
 pass 2  reject A, nearest of the rest  B           → layer 1
 pass 3  reject A and B ............... C           → layer 2
 pass 4  reject A, B and C ............ D           → layer 3

 composite back to front:  D, then C over it, then B over it, then A over it
```

Slide 11 pseudo-code (copy this shape if asked for pseudo-code):

```
function RenderDepthPeeling(transparentObjects, numLayers):
    // Arrays to hold the intermediate render targets for each layer
    ColorTexture[] colorLayers = new ColorTexture[numLayers]
    DepthTexture[] depthLayers = new DepthTexture[numLayers]

    // --- LAYER 0: The closest surface ---
    BindRenderTarget(colorLayers[0], depthLayers[0])
    ClearTargets()
    EnableStandardDepthTest()            // Normal ZTest (LessEqual)
    Draw(transparentObjects)

    // --- LAYERS 1 to N: Peeling away the front surfaces ---
    for layer = 1 to numLayers - 1:
        BindRenderTarget(colorLayers[layer], depthLayers[layer])
        ClearTargets()
        // Give the shader access to the depth buffer from the PREVIOUS pass
        SetGlobalShaderTexture("_PreviousDepthMap", depthLayers[layer - 1])
        // Draw the objects using the special peeling shader
        DrawWithPeelingShader(transparentObjects)

    // --- COMPOSITING: Blend everything back to front ---
    BindMainCameraTarget()
    // Iterate backwards (from furthest layer to closest layer)
    for layer = numLayers - 1 down to 0:
        AlphaBlendOver(colorLayers[layer])
```

Reading it:

- Each layer has its own colour texture and depth texture (render targets).
- The "peeling shader" samples `_PreviousDepthMap` at the fragment's own screen position and throws the fragment away if it is not behind the previous layer. The ordinary depth test then keeps the nearest of what is left. (extra, beyond the slides: in code this is a `discard` when the fragment's depth ≤ the previous layer's depth plus a tiny bias.)
- The last loop runs from the farthest layer to the nearest and uses the *over* operator each time.

Cost (extra, beyond the slides): the transparent geometry is drawn once per layer, so 4 to 8 layers means 4 to 8 times the work. That is why most games still sort and accept small errors.

Where games use it: any view where correct layered transparency matters, such as the X-ray car or glass inside glass.

---

## Part 3 — Shader case studies (slides 12–38)

> **In plain words.** This part shows six effects: fog, grass, toon, decals, triplanar mapping and fur. For each effect you learn what it looks like, then the trick that makes it. The tricks are reading the depth texture, moving vertices, and drawing the mesh again. The exam asks "how would you make this effect?" and "name the technique in this picture".
>
> **Words in this part.** *fog* = tint pixels more as depth grows. *saturate* = clamp a number to 0..1. *depth texture* = z-buffer as a picture the shader can read. *toon (cel) shading* = flat bands of light plus a black outline. *vertex normal* = arrow at a vertex pointing straight out. *Cull Front* = skip faces that point at the camera. *discretize* = cut a smooth value into steps. *NdotL* = dot product of normal and light direction: how much a surface faces the light. *decal* = a sticker drawn on a surface. *proxy object* = a hidden stand-in mesh that marks where an effect applies. *w2o* = world-to-object matrix. *local space* = coordinates measured inside an object. *triplanar projection* = texture from three planes, blended by the normal. *marching cubes* = a method that builds a mesh from data, with no UVs. *albedo* = the base colour of a surface. *shell* = a slightly larger copy of the mesh, used for fur. *pass* = one drawing of the mesh by a shader. *alpha* = opacity.

Section title: "Advanced Shader: Shader Case Studies". Six effects. For each one, learn the one-line idea and the steps. The slides give little code for these, so short sketches marked *(extra)* are added to show how the idea becomes a shader.

### 3.1 Fog (slides 13–15)

**Looks like.** Slide 13 shows a pool seen from above with sticks, a ramp and balls in the water. "Notice that in the water, the further away the object, the foggier it is. How can we do that?"

**Idea.** Tint each pixel towards a fog colour, more strongly the greater its depth.

**Steps.**

1. "First we get the depth texture (secretly from the z-buffer)" (slide 14).
2. "Simply, get the depth texture, also get the current RGB rendering" (slide 15). The slide shows the two inputs: a greyscale image of the water area made from the depth texture, and the pool rendered with clear water.
3. "Use the depth to tint the color." The output picture is the pool with blue, murky water. Objects deep down are almost hidden and objects near the surface stay clear.

**Code sketch** *(extra, beyond the slides)*:

```
float d   = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenUV)); // how far is the solid scene
float fog = saturate((d - _FogStart) / (_FogEnd - _FogStart));                   // 0 = no fog, 1 = full fog
col.rgb   = lerp(col.rgb, _FogColor.rgb, fog);                                   // tint by depth
```

`saturate` clamps to 0..1. For **water**, the useful depth is not the distance from the camera but the distance from the water surface to the bottom behind it. That is exactly the lab's `deltaDepth = background_z − my_z` (Part 6.5).

**Where games use it.** Distance fog that hides the far edge of the world, underwater murk, mist and atmosphere in horror games.

### 3.2 Grass animation (slides 16–17)

**Looks like.** Blades of grass swaying in the wind (slide 16 is a close-up photo-like render of grass against the sky).

**Idea.** Slide 17: "You simply need to apply vertex movement in the vertex shader".

**How.** The left picture on slide 17 shows a grass texture on a flat mesh with a 3 × 4 grid of vertices (red dots). The right picture lays the same vertices over a cloudy noise image, and each vertex has an arrow pointing left or right. The noise value under a vertex decides how far and which way it is pushed. Scroll the noise over time and the pushes change smoothly, so the grass waves.

```
 vertices of the grass card             same vertices, each pushed sideways
 ●────●────●                             ●→   ●→   ←●
 │    │    │                             
 ●────●────●                             ●→   ←●   ←●      push amount read from
 │    │    │                             
 ●────●────●                             ←●   ●→   ●→      a scrolling noise texture
 │    │    │
 ●────●────●   ← roots                   (roots should move least)
```

**Code sketch** *(extra, beyond the slides)*:

```
v2f vert (appdata v)
{
    v2f o;
    float sway = sin(_Time.y * _Speed + v.vertex.x) * _Amount;  // or a sample of a scrolling noise texture
    v.vertex.x += sway * v.uv.y;       // uv.y is 0 at the root and 1 at the tip, so the root stays planted
    o.vertex = UnityObjectToClipPos(v.vertex);                  // then transform as usual
    ...
}
```

The key point: the vertex is moved **before** `UnityObjectToClipPos`. The mesh asset is not changed and no CPU animation runs. The GPU moves the vertices every frame.

**Where games use it.** Grass, leaves, flags, cloth banners, water waves. The lab's last slide (p. 42) says after the Shader Graph deform exercise: "Yes! You now have the ability to do grass animation."

### 3.3 Toon shader ★ (slides 18–21)

> **How to read this.** Toon shading has two separate parts. Outline: draw the mesh again, push each vertex out along its normal by `_OutlineWidth`, colour it black, and use `Cull Front` so only the far side is drawn. Lighting: `NdotL > 0 ? 1 : 0` means "if the surface faces the light, light is 1, else 0". Then `_Color * sample * lightIntensity` multiplies the material colour, the texture colour and that step light.

**Looks like.** "Toon shading or cel shading. A cartoonish shading method." Slide 18 shows Link from *The Wind Waker* three times: "Standard UE4 lit shading model" (smooth, realistic shading), then two "toon shading model" recreations with flat colour bands. Slide 19 shows cartoon rockets and an anime character with toon materials.

**Idea.** Two separate tricks: a **black outline** and **lighting cut into a few flat steps**.

**(a) Outline (slide 20).** "For the outline, a classical way to do it is… Use a shader to push an outline, render the color as black. The face needs to be flipped." The picture shows a blue spiky star, then the same star with a thick black border, with an arrow labelled "vertex normal".

Steps:

1. Draw the object a second time in an extra pass.
2. In that pass's vertex shader, move every vertex outwards along its **vertex normal** by the outline width. The copy is now slightly fatter than the object.
3. Colour the copy black.
4. **Flip the faces**: draw only the faces that point away from the camera (cull the front faces). Then the fat black copy cannot cover the front of the object. Its far side sits behind the real object, so black only shows where the copy sticks out past the object's edge. That rim is the outline.

```
 cross-section, camera on the left                      what the camera sees

              ┌─────────────┐  black copy, pushed          ████████████
              │ ┌─────────┐ │  out along the normals       ██        ██
 camera ●──►  │ │ object  │ │                              ██  blue  ██
              │ └─────────┘ │                              ██        ██
              └─────────────┘                              ████████████
   near half of the black copy: not drawn (faces flipped)   black ring = outline
   far half: drawn, but hidden behind the object,
   except the ring that sticks out past the object's edge
```

Code sketch *(extra, beyond the slides)*:

```
Pass
{
    Cull Front                                      // "the face needs to be flipped"
    ...
    v.vertex.xyz += v.normal * _OutlineWidth;       // "push an outline" along the vertex normal
    o.vertex = UnityObjectToClipPos(v.vertex);
    ...
    return fixed4(0, 0, 0, 1);                      // "render the color as black"
}
```

**(b) Lighting (slide 21).** "For the lighting, one way to do it is to discretize it." Ordinary diffuse light is `NdotL = dot(normal, lightDirection)`, which changes smoothly from 1 (facing the light) to 0 (edge-on). The first sphere on the slide shows that smooth gradient. Toon lighting turns it into steps. The slide's code:

```
// Below the NdotL declaration.
float lightIntensity = NdotL > 0 ? 1 : 0;
…
return _Color * sample * lightIntensity;
```

- `NdotL > 0 ? 1 : 0`: if the surface faces the light at all, full light. Otherwise none. Two flat bands with a hard edge (second sphere: one flat light-blue area and one black area).
- `_Color * sample * lightIntensity`: material colour × texture sample × the stepped light.

The third sphere looks nicer: the dark side is a darker blue instead of black, the edge between bands is slightly soft, and there is a small white highlight dot. The inset graph compares an S-shaped curve with a straight line. (extra, beyond the slides: this is `smoothstep`, used to soften the step, plus an ambient term and a specular highlight that is thresholded the same way.)

Compare with the lab's ordinary lighting line (Part 6.3): `col = max(0, dot(lightDirection, i.normal)) * col;`. Toon lighting is that line with the dot product passed through a step.

**Where games use it.** The slides show *The Wind Waker* and anime-style characters. Any cel-shaded game uses these two tricks.

### 3.4 Decal shader ★★ (slides 22–30)

> **How to read this.** Follow the six steps in order. Step 1: find the screen UV of this pixel and sample the depth texture. Step 2: use that depth to find the real surface point in world space. Step 3: multiply by the world-to-object matrix to get the cube's local position. Step 4: if any coordinate is outside −0.5..0.5, discard. Step 5: take local x and y, add 0.5 to each, and use that as the UV. The cube is only a marker. The sticker lands on the surface behind it.

**The question (slide 22).** "How can you model bullet holes?" over a picture of a soldier firing at a metal wall covered in holes. You cannot cut the wall mesh for every shot, and you cannot repaint the wall's texture at run time for every hit.

**Answer (slide 23).** "We need to use decal shader. It projects a texture onto a surface. Typically, it is done by a proxy object (e.g. cube)."

**Looks like.** Slides 23–24 show stickers (a pink gem, dice, a small character) lying flat on a wall and a floor. Each sticker has a wireframe box around it. The box is the proxy cube. The box itself is not visible in the final image: only the sticker on the surface inside it is.

**Idea in one sentence.** For every pixel the cube covers, find the real surface point behind that pixel using the depth texture, convert that point into the cube's local space, and use its local position as the UV into the sticker texture.

**The cube's local space (slide 25).** A unit cube runs from (−0.5, −0.5, −0.5) to (0.5, 0.5, 0.5) in its own local coordinates. The slide marks a surface point at local position (0.1, −0.1, −0.5), labelled "Inside", with "UV Position: (0.6, 0.4)".

```
inside test:  every coordinate is between −0.5 and 0.5  →  (0.1, −0.1, −0.5) is inside
UV = local.xy + 0.5 = (0.1 + 0.5, −0.1 + 0.5) = (0.6, 0.4)
```

So two of the local axes become the texture address (shifted from −0.5..0.5 to 0..1). The third axis is the projection direction: the sticker is pushed along it until it meets the surface. Slide 26 shows the result of the inside test: in a depth view of the scene, the patch of floor inside the cube is coloured solid pink.

**The path through the spaces (slide 27).** The slide shows the usual chain

```
Local (model) space → [World transform] → World space → [view] → View space
        → [Projection + Perspective division] → NDC space → [Viewport transform] → Screen space
```

with two red arrows going **backwards**:

```
Screen space ──"Depth texture"──► World space ──"w2o transform"──► Local (model) space
```

A normal shader goes forwards from local to screen. The decal shader starts at a screen pixel and goes backwards to the cube's local space.

**The trick (slides 28–29).** ★ This is the drawing to reproduce if asked to illustrate.

```
 camera ●
         \
          \   view ray through one pixel of the screen
           \
        ┌───■──────────────────┐     ■ "Faker": the fragment of the proxy cube
        │    \                 │        that the GPU is actually drawing
        │     \                │
 ~~~~~~~~~~~~~~■~~~~~~~~~~~~~~~~~~~~~  surface (wall or floor) passing through the cube
        │      "The real point"│        found with the depth texture
        └──────────────────────┘
          Stamp (the proxy cube)

 The faker is "pretending to be" the real point: it takes the real point's position,
 converts it to the cube's local space, and uses that as the UV into the stamp texture.
```

- The GPU is drawing a fragment of the **cube** (the "Faker"). That is the only reason the fragment shader runs at this pixel.
- Slide 28: "The trick is to have the point on the stamp pretending to be the point further away on the surface." The fragment does not shade itself. It looks along the same view ray to the scene surface behind it ("The real point").
- Slide 29: "With the depth texture, we can tell where the surface point is in world space. We then use the inverse transformation to go back to local space, which allow us to paste the stamp content." The slide draws the stamp image as a red line on one face of the box and an arrow "Paste" dropping it onto the curved surface.

**Steps to write in an exam.**

1. Place a proxy cube so that the target surface passes through it. Give the cube the decal material.
2. In the fragment shader, get this pixel's screen UV and sample the **depth texture**. This is the depth of the opaque surface behind the cube's fragment.
3. From the screen position and that depth, rebuild the **world-space position** of the real surface point.
4. Multiply by the cube's **world-to-object (w2o) matrix** to get the point in the cube's **local space**.
5. If the local point is outside −0.5..0.5 on any axis, the surface there is not inside the cube: draw nothing (discard).
6. Otherwise use two local coordinates + 0.5 as the **UV**, sample the decal texture, and blend it over the surface.

Code sketch *(extra, beyond the slides)*:

```
float2 uv      = i.screenPos.xy / i.screenPos.w;                              // where am I on screen
float  depth   = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, uv)); // the real surface behind me
float3 worldPos = _WorldSpaceCameraPos + i.viewRay * depth;                   // real point in world space
float3 localPos = mul(unity_WorldToObject, float4(worldPos, 1)).xyz;          // the "w2o transform"
clip(0.5 - abs(localPos));                                                    // outside the cube → discard
fixed4 col = tex2D(_DecalTex, localPos.xy + 0.5);                             // (0.1, −0.1) → UV (0.6, 0.4)
return col;                                                                   // alpha-blended onto the surface
```

(`i.viewRay` is the ray from the camera through this pixel, scaled so that multiplying by the eye depth lands on the surface. `clip(x)` discards the fragment if any component of x is negative.)

**Why it is good.** The wall's mesh and texture are untouched. It works on any shape, including curved surfaces and corners, because it uses the actual depth of whatever is there. Decals can be spawned at run time wherever a bullet hits.

**Slide 30.** "Unity has decal shader, only these few recent years!" The screenshot is the URP manual page for *Decal Shader Graph* (used with the Decal Projector component).

**Where games use it.** Bullet holes, blood, scorch marks, tyre tracks, footprints, graffiti, puddles, road markings.

### 3.5 Mixing texture: triplanar projection (slides 31–35)

> **How to read this.** Step 1: sample the texture three times, with UVs from (y, z), (x, z) and (x, y) of the world position. Step 2: take abs of each normal component, so up and down count the same. Step 3: divide each by the sum of the three, so the weights add to 1. Step 4: multiply each sample by its weight and add. A wall facing x uses mostly the x projection.

**The problem (slide 31).** "Notice that the following terrain, the 'orientation' of the surface determines the texture. How can we dynamically texture a marching cubes (or large surface in general)?" The pictures show a cave terrain twice: once in debug colours (green where the surface faces up, red and purple on the walls) and once textured (grass on top, rock on the walls). A mesh generated by marching cubes has no hand-made UVs, so there is nothing to feed `tex2D`.

**Answer (slide 32).** "Use triplanar projection. A fancy way of saying projection from three planes." The picture is a cube with a grass texture on its top face and a rock texture on its side.

**Idea.** Use the **world position** as the UV, once along each axis, and blend the three results by how much the surface faces each axis.

**Step 1: one projection (slide 33).** "Let us first paste one texture":

```
surface.albedo = tex2D(_MainTex, parameters.position.xz);
```

The UV is the point's x and z. This projects the texture straight down the y axis. The picture shows cubes and a sphere with a numbered checker texture: the **top faces look right**, but the **side faces are smeared into vertical stripes**, because along a vertical wall x and z do not change while y does.

**Step 2: three projections, averaged (slide 34).**

```
TriplanarUV triUV = GetTriplanarUV(parameters);

float3 albedoX = tex2D(_MainTex, triUV.x).rgb;
float3 albedoY = tex2D(_MainTex, triUV.y).rgb;
float3 albedoZ = tex2D(_MainTex, triUV.z).rgb;

surface.albedo = (albedoX + albedoY + albedoZ) / 3;
```

Three samples: projected along x (UV from the other two coordinates), along y and along z. "We can average the result. Of course, it looks bad": every face gets one good projection mixed with two striped ones.

**Step 3: weight by the normal (slide 35, titled "Trilinear Projection").** "We use the normal (or dot product with an axis) to determine the weight of a texture":

```
float3 triW = abs(parameters.normal);
triW = triW / (triW.x + triW.y + triW.z);
surface.albedo = albedoX * triW.x + albedoY * triW.y + albedoZ * triW.z;
```

- `abs(normal)`: a face pointing down (−y) should use the y projection just like one pointing up, so the sign is dropped.
- Divide by the sum so the three weights add up to 1. Otherwise the result gets brighter or darker.
- Each projection contributes in proportion to how much the surface faces that axis.

Worked examples:

```
flat ground, normal (0, 1, 0):      triW = (0, 1, 0)            → only the y projection
slope, normal (0.6, 0.8, 0):        abs = (0.6, 0.8, 0), sum 1.4
                                    triW = (0.4286, 0.5714, 0)  → 43 % x projection + 57 % y projection
```

The picture now shows clean checker texture on every face, with a soft blend where the sphere curves from one axis to the next.

To get slide 32's "grass on top, rock on the sides", use a grass texture for the y sample and a rock texture for the x and z samples.

**Where games use it.** Terrain, caves, cliffs, voxel and marching-cubes worlds (the PCG lecture), and any large surface where authoring UVs is impractical.

### 3.6 Fur shader (slides 36–38)

**Looks like.** Slide 36 shows five giraffe-patterned balls, from "Only texture / No fur" through "Basic fur", "Fur attributes", "Force" to "Rim color", each fuzzier and more hair-like than the last. "How can we get this fur effect? We use something called shell, and perform multiple passes with the shader."

**Idea.** Draw the same mesh many times, each copy (a **shell**) a little larger than the last, and on each shell draw only dots where hairs are. The stacked dots look like strands.

**The diagram on slide 37** (worth being able to sketch):

```
 Fur model                 Layer approximation model                    On the mesh: shells
 (each hair is a spike)    (slice the spikes into flat layers)          (each layer is the mesh pushed out)

    ▲                      ── ·  ──────────────  top: few, faint dots     ╭───────────╮  shell 3
    █      ▲               ── ▪ ──── ▪ ────────                           │╭─────────╮│  shell 2
    █  ▲   █               ── ▪ ──── ▪ ── ▪ ───                           ││╭───────╮││  shell 1
    █  █   █               ── ■ ──── ■ ── ■ ───  bottom: many, solid dots │││ mesh  │││
```

Slide annotations: "Density is reduced so that we have different length hairs", "Spike effect is created by reducing the alpha value towards the peak", "Use normal maps, or mesh normals for directional fur/hair", "Small bias is added to each layer to give a force/swaying reaction - gravity, wind etc".

**Slide 38: "Note that the shader is called several times."** The slide shows the code of an open-source Unity fur shader. The shader file has one `Pass` after another, each identical except for one number:

```
Tags { "RenderType" = "Transparent" "IgnoreProjector" = "True" "Queue" = "Transparent" }
Cull Off
ZWrite On
Blend SrcAlpha OneMinusSrcAlpha

Pass { ... #pragma vertex vert_surface  #pragma fragment frag_surface  #define FURSTEP 0.00 ... }
Pass { ... #pragma vertex vert_base     #pragma fragment frag_base     #define FURSTEP 0.05 ... }
Pass { ... #pragma vertex vert_base     #pragma fragment frag_base     #define FURSTEP 0.10 ... }
...
```

and the vertex function used by the shell passes contains the key line:

```
float3 P = v.vertex.xyz + v.normal * _FurLength * FURSTEP;
o.pos = UnityObjectToClipPos(float4(P, 1.0));
```

**Steps.**

1. The first pass (`FURSTEP 0.00`) draws the skin normally.
2. Each later pass pushes every vertex out along its normal by `_FurLength × FURSTEP`. A bigger FURSTEP gives a bigger shell.
3. In each shell the fragment shader reads a noise "fur texture" that marks where hairs are. Between hairs the pixel is transparent. Outer shells keep fewer and fainter dots, so hairs taper to a point.
4. The shells are alpha-blended (`Blend SrcAlpha OneMinusSrcAlpha`, the slide-4 formula).
5. Shifting the outer shells sideways a little makes the fur lean with gravity or wind.

Notice the family resemblance: the toon outline, the fur shells and the lab's deform all **move vertices along something in the vertex shader**.

**Cost.** N shells means the mesh is drawn N times.

**Where games use it.** Animal fur, fuzzy creatures, short grass and moss.

---

## Part 4 — Post-processing effects (slides 39–43)

> **In plain words.** A post-processing effect changes the finished picture of the whole screen. This part covers HDR (brightness above 1), tone mapping (squeezing it back to 0..1) and bloom (glow around bright parts). Think of a photographer who records a very wide brightness range, then prints it on paper with a smaller range. The exam asks for the Reinhard calculation and for which effect does what.
>
> **Words in this part.** *post-processing* = an effect applied to the finished screen image. *LDR* = low dynamic range: colours stop at 1. *HDR* = high dynamic range: colours can exceed 1. *histogram* = a chart counting how many pixels have each brightness. *tone mapping* = squeezing HDR values into 0..1. *Reinhard* = the classic tone-mapping curve C/(1 + C). *C_HDR* = the input brightness value. *C_mapped* = the output value after tone mapping. *C_white* = the brightness that becomes pure white. *luminance* = overall brightness of a pixel. *per-channel* = applied to r, g and b separately. *bloom* = soft glow around bright regions. *emissive* = a surface that gives out light itself. *threshold* = the cut-off brightness level.

Section title: "Post-processing Effect: Tricks used in games". A post-processing effect works on the **finished image** of the whole screen, after the scene has been drawn, instead of on one object. Slide 43 calls bloom "a screen space post processing effect".

### 4.1 LDR vs HDR (slides 40–41)

- "Typically, the color value is bounded by 0 to 1. This is called Low Dynamic Range (LDR)."
- "This is problematic because we model the light intensity of sun and light bulb as a value close to 1." In LDR the sun and a desk lamp both end up at about 1, so they look equally bright.
- "To model light as an intensity that have much greater range, we can use High Dynamic Range (HDR). HDR can model color values exceeding 1."

Slide 40 shows one landscape twice with a brightness histogram under each. The LDR histogram is squashed between 0 and 1 and the sky is washed out. The HDR histogram runs from 0 to about 9 and the sky keeps its detail.

Slide 41: "We can see that with HDR, the color range is much more diverse. This happens because it enables us to model brighter highlights. While also enable us to model areas that is very dark."

### 4.2 Tone mapping ★ (slide 42)

> **How to read this.** Basic Reinhard: take the HDR value C, add 1 to get the bottom, and divide C by that. Example: C = 4 gives 4/(1 + 4) = 0.8. The extended form is `C_HDR · (1 + C_HDR / C_white²) / (1 + C_HDR)`. Step 1: square C_white. Step 2: divide C_HDR by it and add 1. Step 3: multiply by C_HDR. Step 4: divide by (1 + C_HDR). A value equal to C_white gives exactly 1. If the answer is above 1, clamp it to 1.

Problem: "However, a screen can only show color between 0 to 1. Thus, we use tone mapping to map the HDR values … to the 0 to 1 range."

"Reinhard tone mapping is the classical approach … The basic idea is to use a nonlinear curve to map the values":

```
               C_HDR
C_mapped = ─────────────
             1 + C_HDR
```

"Alternatively, you can use the following extended operator":

```
             C_HDR · (1 + C_HDR / C_white²)
C_mapped = ──────────────────────────────────
                     1 + C_HDR
```

"where C_mapped is the mapped value, C_HDR is the HDR value, C_white is a threshold that determine when a color become pure white." "You use can it per-channel, or aggregated as luminance" (apply it to r, g and b separately, or to the overall brightness).

Worked numbers:

```
Basic Reinhard                       Extended, C_white = 4
C_HDR = 0.5 → 0.5/1.5  = 0.3333      C_HDR = 1 → 1·(1 + 1/16)/2  = 0.5312
C_HDR = 1   → 1/2      = 0.5         C_HDR = 2 → 2·(1 + 2/16)/3  = 0.75
C_HDR = 4   → 4/5      = 0.8         C_HDR = 4 → 4·(1 + 4/16)/5  = 1.0   ← pure white exactly at C_white
C_HDR = 9   → 9/10     = 0.9         C_HDR = 9 → 9·(1 + 9/16)/10 = 1.4062 → clamped to 1
C_HDR = 100 → 100/101  = 0.9901
```

What to notice: basic Reinhard never reaches 1, however bright the input, so nothing ever becomes pure white. Small values are barely changed and big values are squeezed hard. The extended version lets you choose the brightness (C_white) that maps to exactly 1.

### 4.3 Bloom (slide 43)

"Bloom adds a soft glow around bright regions of an image. It is a screen space post processing effect that can make emissive objects, lights, and magical effects appear more luminous."

Pictures: small coloured cubes "Off" (sharp squares) and "On" (each surrounded by a halo), and a corridor "Bloom OFF" / "Bloom ON" where the light strips glow.

How it works (extra, beyond the slides): (1) keep only the pixels brighter than a threshold, (2) blur that image, (3) add the blurred image back on top of the original.

The lab runs into bloom by accident (lab p. 19, titled "Boom!"): "You may get the following effect if you are using URP" (the whole view blown out to white). "This is very likely related to Boom, which utilize values > 1 to create a glow effect. Shut it off (temporarily)". ("Boom" on that slide means Bloom.) The lab shader returns `deltaDepth` as a colour, and for distant background that number is far above 1, so bloom treats it as a very bright light.

Memory hook for Part 4: **HDR stores it, bloom spreads it, tone mapping squeezes it.**

---

## Part 5 — Real-time reflection (slides 44–53)

> **In plain words.** This part compares four ways to make a reflection in a game. The four are a duplicate world, a mirror camera, a reflection probe and screen-based reflection. Each trades cost against quality. The exam asks you to explain screen-space reflection (2 marks) and to compare the methods.
>
> **Words in this part.** *reflection* = showing the surroundings on a shiny surface. *duplicate world* = a flipped copy of the room behind a mirror. *render texture* = a picture drawn into by a camera, used as a texture. *reflection probe* = a point that takes a 360-degree picture of the surroundings in advance. *baked* = calculated once in advance, not at run time. *cube map* = six square pictures forming the inside of a cube. *screen-space reflection (SSR)* = reflection found by searching the image already drawn. *Scene Color, Scene Normal, Reflection Mask, Scene Depth* = four per-pixel maps SSR uses. *view space* = positions measured from the camera. *ray* = a line from a point in a direction. *ray marching* = stepping along a ray in small steps. *reflection ray* = the bounced ray, R = V − 2(V·N)N. *N* = the surface normal. *V* = the ray from camera to the point. *deferred rendering* = drawing scene data to maps first, then lighting. *ray traced* = following true light rays through the whole scene.

Section title: "Real-time Reflection: Tricks used in games". Slide 45: "How can we do reflection in games? Classically, there are two ways to do it." The lecture then shows four ways in total.

### 5.1 Duplicate world (slide 45)

"First, you can create a duplicate world which is mirrored. That is a very old way of doing things."

The picture is the mirror room in *Super Mario 64*. The diagram shows a solid box "World", a line "Mirror", and a dashed box "Mirrored World", each with the same mushroom walking the same way.

```
        World            │Mirror│        Mirrored World
   ┌───────────────┐     │      │     ┌ ─ ─ ─ ─ ─ ─ ─ ┐
   │   character   │     │      │     │   its copy    │
   │      ↓        │     │      │     │      ↓        │
   └───────────────┘     │      │     └ ─ ─ ─ ─ ─ ─ ─ ┘
```

The "mirror" is really a window. Behind it the developers built a flipped copy of the room, with a copy of the character that mirrors every move. Simple and exact, but everything is built and drawn twice, and it only works for a flat mirror with empty space behind it.

### 5.2 Mirror camera (slide 46)

"A better way to do it, is to use a camera to render the mirror. But we can't do this all the time because it is expensive."

The picture is a bathroom mirror in *Hitman*. The diagram: a second camera sits behind the mirror looking into the world, its picture goes into a "Render Texture", and the render texture is shown on the mirror surface.

```
        World                  Mirror                    Render Texture
   ┌───────────────┐             ┃  ◄── shown on the ────── ┌──────┐
   │               │             ┃      mirror surface      └──▲───┘
   │               │ ◄── looks into the world ── [camera] ─────┘ renders into
   │               │             ┃
   └───────────────┘
```

The second camera is placed where the main camera would be if reflected in the mirror plane. Reflections are correct and fully dynamic. Cost: the scene is rendered a second time for every mirror, every frame.

### 5.3 Reflection probe (slides 47–48)

"Another way to do it is to use reflection probe (name in Unity). We can define a volume for 'baking the environment'. The environment will be projected into a cube map."

Pictures: a chrome ball between a blue and a red cube, with Unity's material settings (Metallic 1, Smoothness raised); a box-shaped probe volume around the objects in the editor; a cube reflecting a sky-and-sea cube map.

How: once, in advance ("baked"), the surroundings are rendered in six directions from the probe's position and stored as a **cube map**. At run time a shiny surface works out the reflection direction and looks up the colour in the cube map. Very cheap at run time.

Slide 48: "Because the reflection is baked, if the environment has changed, it will not be reflected to the target." The two pictures show the cubes moved to new places while the chrome ball still shows them where they used to be.

### 5.4 Screen-based reflection ★★ (slides 49–53)

> **How to read this.** Work for one reflective pixel. Step 1: rebuild its 3D position from its depth. Step 2: read its normal N. Step 3: V is the ray from the camera to the point; compute `R = V − 2(V·N)N`. V·N is the dot product, and the answer is one number. Step 4: move along R in small steps. At each step, read the stored depth at that screen position. Step 5: the first step behind the stored depth is the hit. Step 6: copy the scene colour there. Example: V = (0, −0.6, 0.8), N = (0, 1, 0) gives R = (0, 0.6, 0.8).

Also called **screen-space reflection (SSR)**. This is the 2-mark exam question.

**What it is (slide 49).** "Unlike reflection probe, screen-based reflection can handle a dynamic scene. Although the reflection must come from what can be seen on the screen."

In one sentence: a post-processing technique that finds what each shiny pixel reflects by searching the **image the camera has already rendered** (its colour and depth), instead of rendering the scene again.

Slide 49's pictures: a stylised windmill scene with the buildings reflected in the water, and a split image of two metal vases, the left half labelled "Screen Space Reflections" and the right half "Ray Traced Reflections". The ray-traced half shows reflections of things that SSR cannot see. Slide 50 is a demo scene: temples, pillars and a ball mirrored in a glossy floor.

**Inputs (slide 51).** "Different maps are used to render the reflection":

| Map | What it stores per pixel | Used for |
|---|---|---|
| Scene Color | The rendered image | The colour to copy into the reflection |
| Scene Normal | The surface normal | The direction to reflect about |
| Reflection Mask | White = reflective, black = not | Which pixels get a reflection at all (the floor is white, the temples black) |
| Scene Depth | The depth buffer | Rebuilding positions and testing for hits |

**How it works (slides 52–53).** Slide 52: "As we have the z-buffer (depth) and that the fragments also have normal, we can re-project them into view space for ray marching." Slide 53: "On the right, we provide a 2D example."

Slide 53's 2D picture, simplified. On the slide the scene is drawn as blue bars of different heights, one bar per depth-buffer sample. Here it is a floor and a wall:

```
                                                ┌────────┐
                                                │        │  the scene as stored in the
                              Intersection ──► ✕│        │  depth buffer ("Depth of each
 Camera ■                                   ·   │        │  sample in the scene depth
           ·                             ·      │        │  buffer")
              ·                       ·         │ wall   │
  Camera to      ·                 ·            │        │
  Sample Ray        ·           ·   Reflection  │        │
                       ·     ·      Ray         │        │
──────────────────────────▲─────────────────────┴────────┴──
                   Current Sample (a pixel on the reflective floor)
```

Each dot on the reflection ray is one march step. ✕ is the first step whose depth is at or behind the depth stored for that screen position.

Steps:

1. Render the scene as usual and keep the four maps.
2. For each pixel marked reflective (the **current sample**), use its screen position and depth to rebuild its 3D position in **view space**. Read its normal N.
3. The **camera-to-sample ray** V runs from the camera to that point. Reflect it about the normal to get the **reflection ray**: R = V − 2(V·N)N.
4. **Ray march**: move along R in small steps. At every step, project the 3D step point back onto the screen and read the scene depth stored at that screen position.
5. Compare. If the step point is still in front of the stored depth, the ray is in empty space: keep going. The first time the step point is **behind** the stored depth, the ray has entered a surface: that is the **intersection**.
6. Read **Scene Color** at the intersection's screen position. That colour is the reflection. Blend it onto the current pixel.
7. If the ray leaves the screen or runs out of steps, there is no answer. Fall back to something else (a reflection probe or the sky) and fade the reflection out.

Worked example of step 3. V = (0, −0.6, 0.8) (looking forward and down), floor normal N = (0, 1, 0).

```
V·N = −0.6
R   = V − 2(V·N)N = (0, −0.6, 0.8) − 2·(−0.6)·(0, 1, 0) = (0, 0.6, 0.8)     (bounces up, keeps going forward)
```

**Limitations.** ★

- It can only reflect **what is on screen**. Anything off-screen, behind the camera, or hidden behind another object has no colour to copy. A wet floor cannot reflect the underside of a table (the camera never saw it), and a puddle loses the sky's reflection when the sky is above the top of the screen.
- Reflections disappear or fade near the **screen edges** and change as the camera turns.
- The depth buffer stores only the front surface per pixel, so the march can report false hits behind thin objects or miss objects between steps.
- Many steps per pixel make it costly. Fewer steps cause banding or missed hits.
- It needs depth and normals for the whole screen, so it suits deferred rendering. Transparent objects are not in the depth buffer.

**Comparison of the four methods** (a likely "compare" question):

| Method | Dynamic objects? | Cost | Main limit | Typical use |
|---|---|---|---|---|
| Duplicate world | Yes (they are duplicated) | Draw everything twice | Flat mirrors only, "very old way" | One mirror room in an old game (the slide's *Super Mario 64*) |
| Mirror camera + render texture | Yes | Render the scene again per mirror | "expensive" | A few important mirrors (the slide's *Hitman* bathroom) |
| Reflection probe (baked cube map) | **No** | Very cheap at run time | "if the environment has changed, it will not be reflected" | Shiny props in a static room |
| Screen-based reflection | **Yes** | One screen pass with ray marching | Only "what can be seen on the screen" | Wet floors, water, polished surfaces |

Memory hook: **D-M-P-S** = **D**uplicate, **M**irror camera, **P**robe, **S**creen, in slide order.

---

## Part 6 — Lab: the force field shader, built step by step (lab pp. 2–32) ★★

> **In plain words.** The lab builds a see-through blue dome that glows at its edge and where it touches other objects. It does this in eight steps, then adds a click ripple. Think of building a recipe by adding one ingredient at a time. The exam quotes this code and asks what each line does.
>
> **Words in this part.** *force field* = the see-through glowing dome in the lab. *intersection highlight* = the glow where the dome meets other objects. *my_z* = eye depth of the shield's own fragment. *background_z* = eye depth of the solid thing behind the shield. *deltaDepth* = background_z minus my_z, the gap behind the shield. *diffuse (Lambert) lighting* = brightness from the angle between normal and light. *N·L* = dot product of normal and light direction. *viewDir* = unit vector from a surface point to the camera. *rim lighting* = glow at the outline of an object. *Fresnel effect* = surfaces glow more at grazing angles. *pow* = raise a number to a power. *max, min* = pick the larger or smaller number. *normalize* = make a vector length 1. *dot* = dot product of two vectors. *length* = size of a vector. *render queue* = group that sets draw order. *Blend SrcAlpha OneMinusSrcAlpha* = the alpha-blending setting. *LOD* = level of detail value in the shader template. *IgnoreProjector* = tag that stops Projector components affecting this object. *UV scrolling* = adding a growing number to the UV so a texture slides. *Wrap Mode Repeat* = addresses past 1 wrap back to the start. *_Time* = time since the level loaded. *tiling and offset* = how many times and where a texture repeats. *Raycast* = send a line and find what it hits. *coroutine* = a C# function that continues over many frames. *hit progress* = a number from 0 to 1 over a ripple's life. *SetVectorArray* = C# call that sends a list of vectors to the shader. *world space* = shared coordinates for the whole scene.

The lab writes one shader in eight small steps, then adds a hit effect. Past exam questions quote this code, so know what every line does and what the picture looks like after each step.

Memory hook for the eight steps: **T**exture, **L**ight, **D**epth, **D**elta, **F**lip, **B**order, **T**ransparent, **A**nimate ("**T**he **L**ab **D**oes **D**epth **F**irst, **B**lending **T**hen **A**nimation").

### 6.1 Setup (lab pp. 3–8)

- The lab's aims (p. 3): "write two programs/shaders, one for force field and one for deformation", "learn the basis for vertex and fragment shader", and "play with Shader Graph, a node-based shader editor for Unity".
- p. 4: "Note that we will be using URP this time!! Only URP has the node-based editor, but note that you can use the shader code for Unity built-in."
- Scene (p. 7): a flat plane, a sphere half sunk into it (so it looks like a dome) and an orange cube poking through the dome wall. "Create shader and material named 'ForceField'. Assign the material with the shader to the sphere."
- Texture (p. 8): a honeycomb of white hexagon cells with dark gaps. "For the texture, SET Wrap Mode as Repeat." The material's Inspector on the slide shows Shader `Unlit/ForceField`, Tiling 10 × 10, Offset 0, and **Render Queue: Transparent (3000)**. The queue matters: the dome is drawn after the opaque objects and is not part of the depth texture.

### 6.2 Step 1: show the texture (p. 9)

```
fixed4 frag (v2f i) : SV_Target
{
    // sample the texture
    fixed4 texColor = tex2D(_MainTex, i.uv);
    return texColor;
}
```

Read the texture at this fragment's UV and output it. Result: a dome covered in hexagons, unlit (the same brightness everywhere).

### 6.3 Step 2: simple lighting (pp. 10–11)

New lines (the slide marks them with arrows):

```
// appdata and v2f each gain a normal
float3 normal : NORMAL;                                        // appdata: normal from the mesh
float3 normal : TEXCOORD1;                                     // v2f: normal passed to the fragment shader

// vertex shader
o.vertex = UnityObjectToClipPos(v.vertex);                     // object space → clip space
o.uv     = TRANSFORM_TEX(v.uv, _MainTex);                      // apply the material's tiling (10 × 10) and offset
o.normal = mul(unity_ObjectToWorld, v.normal);                 // normal: object space → world space

// fragment shader
fixed4 col = tex2D(_MainTex, i.uv);
float3 lightDirection = normalize(_WorldSpaceLightPos0.xyz);   // unit vector towards the sun, world space
col = max(0, dot(lightDirection, i.normal)) * col;             // brightness = N·L, never below 0
return col;
```

The lighting line is **diffuse (Lambert) lighting**. For unit vectors, `dot(L, N)` is the cosine of the angle between the light direction and the normal: 1 when the surface faces the light, 0 when edge-on, negative when facing away. `max(0, …)` stops the back side from getting negative light.

Worked example: N = (0, 1, 0), L = (0.6, 0.8, 0). N·L = 0·0.6 + 1·0.8 + 0·0 = 0.8, so the texture colour is multiplied by 0.8.

Both vectors must be in the **same space**. The light direction is given in world space, so the normal is moved to world space first.

### 6.4 Step 3: read the depth texture (pp. 14–16)

p. 14: "Later, we will be using the environment (object near the force field) for shading. We can do so with depth texture."

New lines:

```
float4 screenPos : TEXCOORD2;                                      // v2f
sampler2D _CameraDepthTexture;                                     // declare Unity's depth texture

o.screenPos = ComputeScreenPos(o.vertex);                          // vertex shader: clip pos → screen-pos form

float3 screenPos = (i.screenPos.xyz / i.screenPos.w);              // fragment: perspective divide; xy = screen UV 0..1
return SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenPos.xy);    // raw depth of the scene behind this pixel
```

- `ComputeScreenPos` is called in the vertex shader. The divide by w is done in the fragment shader.
- `screenPos.xy` answers "where on the screen is this fragment?". Sampling the depth texture there gives the depth of the **opaque thing behind this exact pixel** (the ground or the cube).
- The result is shown directly as a colour. On p. 15 the dome is almost black, with the part of the cube behind the dome wall a slightly lighter grey. (extra, beyond the slides: the raw value is non-linear and very small for anything more than a few units away, which is why it looks black. It has to be converted before it is useful.)

### 6.5 Step 4: compare depths, `deltaDepth` ★★ (pp. 17–18)

> **How to read this.** Three lines matter. First, `my_z = i.screenPos.w` is the eye depth of the shield itself, because w holds the view depth. Second, `background_z` reads the depth texture at this pixel, then `LinearEyeDepth` changes the raw value into world units. Third, `deltaDepth = background_z − my_z` subtracts the two. The answer is how far behind the shield the scenery is. It is 0 where they touch. Example: shield at 4.0 and ground at 4.3 gives 0.3.

p. 17: "To get the intended effect, we need to compare the depth of the shield and the environment behind." p. 18 adds the question "Can you tell the different spaces and coordinates?"

```
float3 screenPos = (i.screenPos.xyz / i.screenPos.w);

float my_z = i.screenPos.w;   // the eye depth of the shield, why use w component?
float background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, screenPos.xy)); // sample from depth texture and convert it to eye depth
float deltaDepth = (background_z - my_z);

return deltaDepth;
```

(The comments are the lab's own.)

- `my_z = i.screenPos.w`: the **eye depth of the shield fragment itself**. "Why use w component?" Because the projection matrix copies the view-space depth into w (its last row is [0 0 1 0]), and `ComputeScreenPos` leaves w untouched. So w is the fragment's distance in front of the camera in world units. The z component is not used because after projection z is non-linear.
- `background_z`: sample the depth texture at this pixel (raw value), then `LinearEyeDepth` turns it into the **eye depth of the opaque surface behind the shield**, in the same units as `my_z`.
- `deltaDepth = background_z − my_z`: **how far behind the shield the scenery is, at this pixel**.

```
 side view

 camera ●───────────────────────────────────────────►  view direction
        │◄────────── my_z ──────────►│ shield fragment
        │◄──────────────── background_z ─────────────────►│ opaque surface behind
                                     │◄─── deltaDepth ───►│
```

Worked numbers:

```
shield fragment 4.0 units away, ground behind it 4.3 units away:  deltaDepth = 0.3  → dark grey
shield fragment 4.0, cube face behind it at 6.0:                  deltaDepth = 2.0  → white (colour clamps at 1)
shield fragment 4.0, nothing behind but sky (far plane 1000):     deltaDepth = 996  → white, and far above 1
exactly where the dome meets the ground:                          deltaDepth = 0    → black
```

Result (p. 17): the dome is white or light grey, darkening where something solid is close behind it: along its base where it meets the ground, and in a patch where the cube passes through.

The huge values over empty background are what set off bloom on p. 19 (Part 4.3).

The lab's "spaces and coordinates" question, answered:

| Variable | Space |
|---|---|
| `v.vertex`, `v.normal` | Object (local) space |
| `o.vertex` | Clip space |
| `o.screenPos` | Clip-like homogeneous screen coordinates (before the divide) |
| `screenPos.xy` (fragment) | Screen UV, 0..1 |
| `i.uv` | Texture UV |
| `o.normal`, `_WorldSpaceLightPos0`, `worldPos`, `viewDir` | World space |
| `my_z`, `background_z`, `deltaDepth` | View (eye) space depth, world units |

### 6.6 Step 5: flip the value (pp. 20–21)

> **How to read this.** Start with `deltaDepth`, the gap. Step 1: divide by `_DepthEffect`, so the glow band width becomes 1. Step 2: compute `1 − that`, so touching gives 1. Step 3: use `max(0, ...)` to remove negatives. Step 4: raise to `_EffectPow` to sharpen. Example with 0.5 and 2.5: gap 0.1 gives 0.2, then 0.8, then 0.8, then 0.5724. `_DepthEffect` is the band width and `_EffectPow` is the sharpness.

p. 20: "We need to highlight environment that is close to the force field." `deltaDepth` is small near contact, but we want **bright** near contact. So flip it.

Two new inputs: `_DepthEffect("Depth effect", float) = 0.5` and `_EffectPow("Effect power", float) = 2.5`, plus `float _DepthEffect; float _EffectPow;` in the code. The vertex shader also now normalises the normal: `o.normal = normalize(mul(unity_ObjectToWorld, v.normal));`.

```
deltaDepth = deltaDepth / _DepthEffect;       // rescale: _DepthEffect is the width of the glow band in world units
float reverse_delta = 1 - deltaDepth;         // flip: touching → 1, at the band's edge → 0, beyond → negative
float effect = max(0, reverse_delta);         // no negative values
effect = pow(effect, _EffectPow);             // make the fall-off sharper
return effect;
```

Worked numbers with `_DepthEffect = 0.5` and `_EffectPow = 2.5`:

```
deltaDepth   ÷0.5    1 − …    max(0, …)   ^2.5
   0          0       1         1         1.0      ← touching: full white
   0.1        0.2     0.8       0.8       0.5724
   0.3        0.6     0.4       0.4       0.1012
   0.5        1.0     0         0         0        ← band ends here
   2.0        4.0    −3         0         0        ← far background: black
```

Result (p. 20): a black dome with a thin white line where it meets the ground and where the cube cuts through it. This is the **intersection highlight**.

### 6.7 Step 6: the border (pp. 22–23)

> **How to read this.** N is the surface normal and V is the unit vector from the surface to the camera. `dot(N, V)` is the cosine of the angle between them. Step 1: compute 1 − N·V. It is 0 where the surface faces you and 1 at the outline. Step 2: use `max(..., 0)` to remove negatives. Step 3: raise to `_EffectPow` to narrow the band. Step 4: add it with `+=`. At 60°, N·V = 0.5, so the glow is 0.5^2.5 = 0.1768.

p. 22: "We also need the border of the force field. How can we do that?" The outline of the dome should glow too.

```
float3 worldPos : TEXCOORD3;                                       // v2f
float3 viewDir  : TEXCOORD4;                                       // v2f

o.worldPos = mul(unity_ObjectToWorld, v.vertex);                   // vertex position in world space
o.viewDir  = normalize(UnityWorldSpaceViewDir(o.worldPos));        // unit vector from that point to the camera

effect += pow(max(1-dot(i.normal, i.viewDir), 0), _EffectPow);     // fragment: add the border glow
return effect;
```

`dot(i.normal, i.viewDir)` is the cosine of the angle between the surface normal N and the direction to the camera V.

```
 top view (looking down on the sphere), camera at the bottom
 V = unit vector from a surface point to the camera

     N ◄──── ╭─────────╮ ────► N      side points:  N is at 90° to V     N·V = 0    1 − N·V = 1  (bright)
             │ sphere  │
             ╰────┬────╯
                  │ N                 front point:  N points at camera   N·V = 1    1 − N·V = 0  (dark)
                  ▼
                camera
```

- In the middle of the dome the surface faces the camera: N·V ≈ 1, so 1 − N·V ≈ 0.
- At the silhouette the surface is side-on to the camera: N·V ≈ 0, so 1 − N·V ≈ 1.
- `pow(…, _EffectPow)` narrows the bright band. With power 2.5: at 60° from the view direction, N·V = 0.5 and the glow is 0.5^2.5 = 0.1768. At 80°, N·V = 0.1736 and the glow is 0.8264^2.5 = 0.6207.
- `+=` adds it to the intersection highlight, so both show.

(extra, beyond the slides: this is usually called **rim lighting** or a **Fresnel effect**. The lab only calls it "getting the border".)

Result (p. 22): a dome that is black in the middle with a soft white glow around its outline and along its base.

### 6.8 Step 7: transparency ★ (pp. 24–25)

> **How to read this.** Read the lines as settings. `"Queue" = "Transparent"` means draw after solid objects. `ZWrite Off` means do not save this object's depth. `Blend SrcAlpha OneMinusSrcAlpha` means use the alpha-blending formula, with the source weighted by its alpha. `effect = min(effect, 1)` caps the alpha at 1. `return fixed4(_Color.xyz, effect)` gives a blue colour whose alpha is `effect`. Example: effect 0.8 blends 0.8 of the shield with 0.2 of the ground.

p. 24: "Of course, we want to see through the force field. We are going to turn the shader to a transparent shader. This will require setting the rendering method via the shader."

```
Properties
{
    ...
    _Color("Color", Vector) = (0.25, 0.25, 1, 1)
}
SubShader
{
    Tags {"Queue" = "Transparent" "IgnoreProjector" = "True" "RenderType" = "Transparent"}
    LOD 100
    ZWrite Off
    Blend SrcAlpha OneMinusSrcAlpha
    …
    float4 _Color;
    …
    effect = min(effect, 1);
    return fixed4(_Color.xyz, effect);
```

| Line | Meaning |
|---|---|
| `"Queue" = "Transparent"` | **Render queue**: draw this object in the transparent group, after all opaque geometry. This is lecture slide 3's "manipulate the rendering order". (extra: queue numbers are Background 1000, Geometry 2000, AlphaTest 2450, Transparent 3000, Overlay 4000.) |
| `"RenderType" = "Transparent"` | A label telling Unity what kind of shader this is. |
| `"IgnoreProjector" = "True"` | Unity's Projector components do not affect this object. |
| `LOD 100` | Shader level-of-detail value from the template. |
| `ZWrite Off` | Do **not** write this object's depth into the z-buffer. Otherwise the shield would hide other transparent things behind it that are drawn later. It is still depth-**tested**, so walls in front of it hide it. |
| `Blend SrcAlpha OneMinusSrcAlpha` | The blend function: `out = src·α_src + dst·(1 − α_src)`. This is exactly lecture slide 4's alpha blending. |
| `effect = min(effect, 1)` | The sum of the two glows can pass 1. Cap it, since it is about to be used as an alpha. |
| `return fixed4(_Color.xyz, effect)` | Colour = the shield colour everywhere. **Alpha = effect.** So the shield is invisible where effect = 0 (the middle) and solid blue where effect = 1 (the rim and the contact line). |

Worked blend: shield colour (0.25, 0.25, 1), effect = 0.8, ground pixel behind it (0.2, 0.6, 0.2).

```
out = 0.8·(0.25, 0.25, 1) + 0.2·(0.2, 0.6, 0.2) = (0.20, 0.20, 0.80) + (0.04, 0.12, 0.04) = (0.24, 0.32, 0.84)
```

Result (p. 24): a see-through blue bubble, brightest at its outline and where it touches the ground and the cube.

### 6.9 Step 8: texture and animation (pp. 26–27)

> **How to read this.** Step 1: copy the UV into `animatedUV`. Step 2: add `_Time * _AnimSpeed` to its x part, so the texture slides sideways as time grows. This needs Wrap Mode Repeat. Step 3: sample the texture at the moved UV. Step 4: multiply `effect` by `texColor.r`. The red channel is 1 inside a hexagon cell and 0 in the gaps, so the glow shows only on cells.

p. 26: "We can overlap the effect with texture. We can also animate the shader further with respect to time."

```
_AnimSpeed("Animation speed", float) = 2          // Properties
float _AnimSpeed;

float2 animatedUV = i.uv;
animatedUV.x += _Time * _AnimSpeed;               // slide the UV sideways as time passes
fixed4 texColor = tex2D(_MainTex, animatedUV.xy);
…
return fixed4(_Color.xyz, effect * texColor.r);   // the texture's red channel masks the alpha
```

- **UV scrolling**: adding a growing number to u makes the fragment read further along the texture each frame, so the hexagon pattern slides around the dome. It only works because the texture's Wrap Mode is Repeat.
- `_Time` holds four numbers (t/20, t, 2t, 3t). Assigned to a single float, the first one (t/20) is used. With `_AnimSpeed = 2`, after 10 seconds the shift is (10/20)·2 = 1.0 in UV units.
- `effect * texColor.r`: the texture is white hexagon cells separated by dark gaps, so its red channel is 1 inside a cell and 0 in the gaps. Multiplying makes the glow appear **only on the hexagon cells**. The texture is used as a mask, not as a colour.

Result (p. 26): the finished force field. A see-through dome of blue hexagon dots that slide sideways, strongest at the rim and where the dome meets the ground and the cube.

### 6.10 Hit effect: talking to the shader from C# (pp. 28–32)

> **How to read this.** The C# script keeps a list of hits. Each hit has a world position in x, y, z and a progress in w, from 0 to 1. The script sends the list with `SetVectorArray` and the count with `SetInt`. In the shader, loop over the hits. Step 1: measure the distance from this fragment to the hit point. Step 2: if it is less than `_HitRadius * hitProgress`, the fragment is inside the growing circle. Step 3: mix the hit colour back to the shield colour with `lerp` as progress rises.

Goal (p. 29): click on the shield and a ripple spreads from the clicked point. "Add sphere collider to the force field object" (so a ray can hit it) and "Add a new script named force field".

**C# side (p. 30), the parts that matter:**

```
Vector4[] hits = new Vector4[255];      // one entry per active hit: (x, y, z, progress)
int hitCount = 0;

void Update()
{
    hitCount = 0;                                                    // rebuild the list every frame
    if (Input.GetMouseButtonDown(0))
    {
        RaycastHit hit;
        if (Physics.Raycast(cam.ScreenPointToRay(Input.mousePosition), out hit))   // ray from camera through the mouse
        {
            hitCount++;
            StartCoroutine(Hitting(hit.point));                      // start a 1-second ripple at the hit point
        }
    }
}

IEnumerator Hitting(Vector3 point)
{
    float timePassed = 0;
    while (timePassed < hitTime)                                     // hitTime = 1.0 s
    {
        hits[hitCount] = new Vector4(point.x, point.y, point.z, (float)timePassed / hitTime);
        hitCount++;
        yield return null;                                           // wait one frame
        timePassed += Time.deltaTime;
    }
}

private void LateUpdate()
{
    mat.SetInt("_hitCount", hitCount);                               // send the count to the shader
    if (hitCount > 0) mat.SetVectorArray("_hits", hits);             // send the array to the shader
}
```

Each running ripple re-adds itself to `hits` every frame with its world position in xyz and its **progress** (0 at the moment of the click, rising to 1 after one second) in w. `LateUpdate` uploads the list to the material. `mat` comes from `mRend.material`.

**Shader side (p. 31):**

```
_HitColor ("Hit Color", Vector) = (1, 0.1, 0.1, 1)          // Properties
_HitRadius ("Hit Radius", float) = 0.25

float4 _hits[255];                                           // filled by SetVectorArray
int _hitCount;                                               // filled by SetInt
float4 _HitColor;
float _HitRadius;
…
float4 outColor = fixed4(_Color.xyz, effect * texColor.r);  // the normal shield colour from step 8
for (int j = 0; j < _hitCount; j++) {
    float3 hitPos = _hits[j].xyz;                            // where the hit happened (world space)
    float hitProgress = _hits[j].w;                          // 0 → 1 over the ripple's life
    if (length(hitPos - i.worldPos) < _HitRadius * hitProgress) {             // am I inside the growing circle?
        float4 hitColor = fixed4(_HitColor.xyz, texColor.r * (1 - hitProgress));
        outColor = fixed4(lerp(hitColor.xyz, outColor.xyz, hitProgress), max(outColor.w, hitColor.w));
    }
}
return outColor;
```

- `length(hitPos - i.worldPos)` is the distance from this fragment to the hit point, both in world space. The test radius `_HitRadius * hitProgress` grows from 0 to 0.25, so the affected area is a **growing circle** on the shield.
- `hitColor`: red, with alpha = hexagon pattern × (1 − progress), so it **fades out** as the ripple ages.
- `lerp(hitColor.xyz, outColor.xyz, hitProgress)`: at progress 0 the colour is the hit colour, at progress 1 it is back to the shield colour.
- `max(outColor.w, hitColor.w)`: the hit can make the shield more visible but never less.

Worked example: progress 0.4. Radius = 0.25·0.4 = 0.1. A fragment 0.08 away is inside. Colour = lerp(red, blue, 0.4) = (1, 0.1, 0.1) + 0.4·((0.25, 0.25, 1) − (1, 0.1, 0.1)) = (0.7, 0.16, 0.46). Alpha = max(shield alpha, texColor.r·0.6).

Result (p. 32): each click leaves a round patch of red hexagons on the dome that grows and fades. The slide shows three patches at once.

The general lesson: **a script feeds per-frame data to a shader through material properties** (`SetInt`, `SetFloat`, `SetVector`, `SetVectorArray`), and the shader uses world-space distance to decide which fragments react.

---

## Part 7 — Lab: Shader Graph and the drag-deform shader (lab pp. 33–42)

> **In plain words.** This part shows a shader built by wiring boxes instead of typing code. The effect pulls the vertices of a sphere towards the mouse, like pulling dough. It is a vertex shader effect, the same idea as swaying grass. The exam can ask what `DragEffect` does and why a space transform is needed.
>
> **Words in this part.** *Shader Graph* = Unity's editor where you wire nodes to make shaders. *node* = a box that does one operation. *URP* = Universal Render Pipeline, one of Unity's render pipelines. *blackboard* = the panel where you add graph properties. *Lit* = a graph type where Unity does the lighting. *Base Color* = the surface colour in the fragment block. *Vertex block* = graph part that sets vertex positions. *Fragment block* = graph part that sets pixel colours. *StartDrag, EndDrag* = the grab point and the mouse point, in world space. *DragEffect* = blend amount: 1 deformed, 0 original. *EffectSize* = how wide the pull area is; it must be above 0. *Maximum* = node that picks the larger value. *Transform* = node that changes a position between spaces. *magnitude* = the length of a vector. *ScreenToWorldPoint* = turns a mouse position into a world position.

### 7.1 What Shader Graph is (pp. 3–4, 33–38)

"Shader Graph, a node-based shader editor for Unity" (p. 3). "Only URP has the node-based editor" (p. 4). Instead of typing code you place **nodes** (boxes that each do one operation, such as Subtract, Length, Lerp) and connect their outputs to inputs with wires. The graph ends in a master block with two parts:

- **Vertex**: Position, Normal, Tangent. What you wire into Position is the vertex shader's job.
- **Fragment**: Base Color, Normal, Metallic, Smoothness, Emission, Ambient Occlusion. This is the fragment shader's job. The lab uses a **Lit** Shader Graph, so Unity does the lighting for you.

Working with it (pp. 35–38): "ADD a Lit Shader Graph and a material, both named 'DragDeform'". Add properties on the blackboard (p. 37): `Color` (Color), `StartDrag` (Vector4), `EndDrag` (Vector4), `DragEffect` (Float), `EffectSize` (Float). "You can also drag Color to color, this will allow you to color the material" (wire Color into Base Color). "Remember to click Save Asset to save you shader. It will then compile itself." "You can create a new node simply by right click. You can search for the node to add."

### 7.2 The DragDeform script (p. 36)

```
void Update()
{
    if (Input.GetMouseButtonDown(0))                                   // the click
    {
        RaycastHit hit;
        if (Physics.Raycast(cam.ScreenPointToRay(Input.mousePosition), out hit))
        {
            mat.SetVector("_StartDrag", hit.point);                    // where the mesh was grabbed (world space)
            dragDist = (hit.point - cam.transform.position).magnitude; // how far from the camera that is
            DragEffect = 1;                                            // deformation fully on
        }
    }
    else if (Input.GetMouseButton(0))                                  // while the button is held
    {
        mat.SetVector("_EndDrag", cam.ScreenToWorldPoint(
            new Vector3(Input.mousePosition.x, Input.mousePosition.y, dragDist)));  // mouse position in the world
    }
    else                                                               // released
    {
        DragEffect *= 0.8f;                                            // fade the deformation out
    }
}
```

The `DragEffect` property's setter also calls `mat.SetFloat("_DragEffect", value)`. After release it is multiplied by 0.8 every frame, so it shrinks quickly (0.8^10 ≈ 0.107, 0.8^20 ≈ 0.012) and the mesh springs back.

### 7.3 The DragDeform graph (p. 39)

> **How to read this.** Read the three groups in order. Group 1: `d` is the distance from this vertex to the grab point, and `weight = Maximum((1 − d)/EffectSize, 0)` is high when close and 0 when far. Group 2: `moved` shifts the vertex by the drag vector (EndDrag − StartDrag). `Lerp(Position, moved, weight)` follows the mouse only for close vertices. Group 3: `Lerp(original, targetObject, DragEffect)` fades the whole effect in and out. Transform back to object space last. Example with EffectSize 2: d = 0 gives weight 0.5.

The screenshot shows three boxed groups of nodes. Read as formulas:

```
"Calculate Weight"
    d      = Length( Position(World) − StartDrag )          // how far is this vertex from the grab point
    weight = Maximum( (1 − d) / EffectSize , 0 )            // One Minus → Divide → Maximum: near = strong, far = 0

"Compute New Location"
    moved  = Position(World) + (EndDrag − StartDrag)        // the vertex shifted by the whole drag vector
    target = Lerp( Position(World), moved, weight )         // only vertices near the grab point follow the mouse
    targetObject = Transform( target, World → Object )      // back to object space

"Lerping"
    original = Transform( Position(World), World → Object ) // the unmoved vertex in object space
    final    = Lerp( original, targetObject, DragEffect )   // DragEffect 1 = deformed, 0 = original
    final  →  Vertex.Position
Color → Fragment.Base Color
```

In words: every vertex measures its distance to the grabbed point. Close vertices get a high weight and are pulled along the drag vector (EndDrag − StartDrag). Far vertices get weight 0 and stay. `DragEffect` blends the whole deformation in and out. The Vertex block expects an object-space position, which is why the result is transformed from world space back to object space.

Example with EffectSize = 2: a vertex at the grab point (d = 0) has weight (1 − 0)/2 = 0.5. A vertex 0.5 away has weight 0.25. A vertex 1 or more away has weight 0.

p. 40: "Remember to set EffectSize as > 0" (it is a divisor). "You should see the following result by dragging the mesh with mouse": the sphere is pulled out into a pointed blob that follows the mouse and snaps back on release.

This is a **vertex shader** effect: only positions change. It is the same idea as grass animation (Part 3.2), which is why p. 42 says "Yes! You now have the ability to do grass animation."

### 7.4 Code versus graph

| | Shader code (ForceField) | Shader Graph (DragDeform) |
|---|---|---|
| How | Type ShaderLab + vertex and fragment functions | Wire nodes |
| Vertex stage | `vert` function | Vertex block (Position) |
| Fragment stage | `frag` function | Fragment block (Base Color …) |
| Inputs | `Properties` block | Blackboard properties |
| Set from C# | `mat.SetFloat("_Name", …)` | Same |
| Pipeline | "you can use the shader code for Unity built-in" | "Only URP has the node-based editor" |

---

## How this gets examined

Three questions come from the 2025-26 paper. Six more practice questions follow in the same styles ("read this shader code" and "how would you make this effect").

### Q1 (2025-26, 1 mark): explain `background_z` and `deltaDepth`

> Explain, via the other variables and API calls, what `background_z` and `deltaDepth` are in this fragment shader.
>
> ```
> fixed4 frag (v2f i) : SV_Target
> {
>     float3 ndc = (i.clipPos.xyz / i.clipPos.w);
>     float my_z = i.clipPos.w;
>     float background_z = LinearEyeDepth(SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, ndc.xy));
>     float deltaDepth = (background_z - my_z);
>     return fixed4(deltaDepth, deltaDepth, deltaDepth, 1);
> }
> ```

This is the lab's p. 18 shader with `screenPos` renamed to `clipPos` / `ndc`.

**Model answer (what to write for the mark).**

`background_z` is the **eye-space depth of the opaque scene already drawn behind this fragment**, i.e. how far from the camera the background surface at this pixel is, in world units. It is found by sampling the camera's depth texture `_CameraDepthTexture` (using `SAMPLE_DEPTH_TEXTURE`) at the fragment's own screen position `ndc.xy`, which is the clip position after the perspective divide by w. `LinearEyeDepth` then converts the raw, non-linear depth-buffer value into a linear distance from the camera.

`my_z = i.clipPos.w` is the eye-space depth of the **fragment being drawn**, because the w of a clip-space position holds the view-space depth.

`deltaDepth = background_z − my_z` is therefore the **distance, along the view direction, between this surface and whatever lies behind it at this pixel**. It is about 0 where the object touches or intersects other geometry and large where there is only empty space behind.

```
 camera ●───────────────────────────────────────────►
        │◄────────── my_z ──────────►│ this fragment (e.g. the shield)
        │◄──────────────── background_z ─────────────────►│ opaque scene behind (from the depth texture)
                                     │◄─── deltaDepth ───►│
```

**Every line, in case the question asks for more.**

| Line | What it does |
|---|---|
| `fixed4 frag (v2f i) : SV_Target` | The fragment shader. Runs once per pixel the object covers. `i` holds values interpolated from the vertex shader. `SV_Target` means the return value is the pixel's colour. |
| `float3 ndc = (i.clipPos.xyz / i.clipPos.w);` | **Perspective divide.** `i.clipPos` is the fragment's position in homogeneous clip coordinates, computed in the vertex shader. Dividing by w gives normalised coordinates. `ndc.xy` now says **where on the screen** this fragment is. In the lab the vertex shader fills this with `ComputeScreenPos(UnityObjectToClipPos(v.vertex))`, so xy comes out in 0..1 and can be used directly as a texture coordinate. |
| `float my_z = i.clipPos.w;` | The fragment's own **eye depth**. The projection matrix puts the view-space depth into w (last row [0 0 1 0]). |
| `SAMPLE_DEPTH_TEXTURE(_CameraDepthTexture, ndc.xy)` | Reads the depth texture (the z-buffer of the opaque scene) at this pixel. The value is raw: non-linear, between 0 and 1. |
| `LinearEyeDepth(…)` | Converts that raw value to **linear eye depth** in world units, so it can be compared with `my_z`. |
| `float deltaDepth = (background_z - my_z);` | Background depth minus own depth = the gap behind this fragment. |
| `return fixed4(deltaDepth, deltaDepth, deltaDepth, 1);` | Shows the gap as a grey level (r = g = b), fully opaque (alpha 1). |

**What the output image looks like.** The object is drawn in shades of grey. It is **black where it touches or cuts through other objects** (deltaDepth ≈ 0), fades through grey as the gap grows to 1 world unit, and is **white wherever the background is 1 unit or more behind** (colour values clamp at 1), including where only sky is behind it. For the lab's dome: a white dome with a dark band along its base where it meets the ground and a dark patch where the cube passes through it (lab p. 17).

**Effects built on `deltaDepth`.**

- **Intersection highlight / force field** (the lab): flip it with `1 − deltaDepth / _DepthEffect`, clamp and raise to a power, and the shield glows where it meets the scene.
- **Depth fog and water** (lecture slides 13–15): the bigger the gap between the water surface and the bottom, the stronger the tint, so deep water looks murky and shallow water clear.
- (extra, beyond the slides) **Soft particles**: fade a particle's alpha as deltaDepth goes to 0, so smoke does not make a hard line where it cuts into the ground. **Shoreline foam**: draw foam where the water's deltaDepth is small.

One condition makes it work: the object itself must **not** be in the depth texture (it is in the transparent queue and does not write depth). Otherwise background_z would equal my_z and deltaDepth would be 0 everywhere.

### Q2 (2025-26, 2 marks): what is screen-space reflection and how does it work?

**Model answer.**

Screen-space (screen-based) reflection is a **post-processing technique that computes reflections using only what has already been rendered on screen**: the scene colour, depth buffer and normals. Unlike a baked reflection probe it handles a dynamic scene, but the reflection can only contain things that are visible on the screen.

How it works:

1. Render the scene and keep its **colour**, **depth** and **normal** maps (and a mask of which pixels are reflective).
2. For each reflective pixel, use its screen position and depth to rebuild its **view-space position**, and read its normal N.
3. Take the ray from the camera to that point, V, and **reflect** it about the normal: R = V − 2(V·N)N.
4. **Ray march** along R in small steps. At each step project the point back to the screen and compare its depth with the depth buffer at that screen position.
5. When the ray point goes **behind** the stored depth, the ray has hit a surface. Take the **scene colour at that screen position** as the reflected colour and blend it onto the pixel.
6. If the ray leaves the screen or finds nothing, use a fallback (reflection probe or sky).

```
                                                ┌────────┐
                                                │        │  depth buffer says a surface
                                       hit ──► ✕│        │  is here: copy its colour
 camera ■                                   ·   │        │
           ·                             ·      │        │
              ·          N            ·         │ object │
   view ray V    ·        ▲        ·            │        │
                    ·     │     ·   reflection  │        │
                       ·  │  ·      ray R       │        │
──────────────────────────●─────────────────────┴────────┴──
             reflective pixel being shaded (on the floor)
```

**Limitations** (add them even for 2 marks, one line):

- Only on-screen content can be reflected. Objects off-screen, behind the camera or hidden behind something else are missing from the reflection.
- Reflections fade or vanish near the screen edges and when the camera turns.
- Ray marching costs many depth lookups per pixel. Too few steps give gaps or false hits, because the depth buffer only stores the front surface.

### Q3 (2025-26, 1 mark): the shader that projects a texture via a proxy cube

> A figure shows a texture being projected onto a surface through a box. What is this shader commonly called?

**Model answer.** A **decal shader** (a projected decal; Unity's component is the Decal Projector).

**Follow-up: how does it work?**

A proxy cube is placed over the surface. The cube itself is not shown. For each pixel the cube covers:

1. Sample the **depth texture** at the pixel to get the depth of the real surface behind the cube's fragment.
2. From screen position + depth, reconstruct the surface point's **world position**.
3. Transform it with the cube's **world-to-object** matrix into the cube's **local space**, where the cube spans −0.5 to 0.5 on each axis.
4. If the point is outside that range, discard the pixel. Otherwise use its local coordinates + 0.5 as the **UV** to sample the decal texture, e.g. local (0.1, −0.1) → UV (0.6, 0.4).
5. Blend the decal colour over the surface.

So "the point on the stamp pretends to be the point further away on the surface" (slide 28). Draw the Part 3.4 figure: camera, ray, "faker" point on the box, "real point" on the surface.

Uses: bullet holes, blood, tyre marks, graffiti. Advantage: no change to the wall's mesh or texture, works on any surface shape, can be added at run time.

### P1 (practice, read the code): flipping the depth difference

> ```
> deltaDepth = deltaDepth / _DepthEffect;
> float reverse_delta = 1 - deltaDepth;
> float effect = max(0, reverse_delta);
> effect = pow(effect, _EffectPow);
> return effect;
> ```
> (a) Explain each line. (b) With `_DepthEffect = 0.5` and `_EffectPow = 2.5`, find `effect` when the ground is 0.1 units behind the shield, and when it is 1.0 units behind. (c) What do the two parameters control?

**Answer.**

(a) Line 1 rescales the gap so that a gap of `_DepthEffect` world units becomes 1. Line 2 flips it: touching (0) becomes 1 and the band edge becomes 0. Line 3 clamps negative values (large gaps) to 0. Line 4 raises the result to a power, which pushes values between 0 and 1 down and so sharpens the fall-off. Line 5 outputs it as a grey level. Result: a black object with a white line wherever it meets other geometry.

(b)

```
gap 0.1:  0.1/0.5 = 0.2   1 − 0.2 = 0.8   max(0, 0.8) = 0.8   0.8^2.5 = 0.5724
gap 1.0:  1.0/0.5 = 2.0   1 − 2.0 = −1    max(0, −1)  = 0     0^2.5   = 0
```

(c) `_DepthEffect` is the **width** of the glow band in world units (bigger = wider band). `_EffectPow` is its **sharpness** (bigger = thinner, more concentrated line).

### P2 (practice, read the code): the border line

> ```
> o.worldPos = mul(unity_ObjectToWorld, v.vertex);
> o.viewDir  = normalize(UnityWorldSpaceViewDir(o.worldPos));
> …
> effect += pow(max(1-dot(i.normal, i.viewDir), 0), _EffectPow);
> ```
> What does this add to the force field, and where on the sphere is it brightest? What is the added value where the normal makes 60° with the view direction, for `_EffectPow = 2.5`?

**Answer.** The first line moves the vertex to world space. The second builds the unit vector from that point to the camera. In the fragment shader, `dot(i.normal, i.viewDir)` is the cosine of the angle between the surface normal and the direction to the camera: 1 where the surface faces the camera, 0 where it is side-on. `1 − dot` reverses that, so the value is 0 in the middle of the sphere and 1 at its silhouette. `max(…, 0)` removes negatives (back faces) and `pow` narrows the band. So this adds a **glowing border around the outline** of the force field (a rim / Fresnel effect). It is brightest at the **edge of the sphere as seen from the camera**. Both vectors must be in the same space (world).

At 60°: dot = cos 60° = 0.5, so the added value is (1 − 0.5)^2.5 = 0.5^2.5 = 0.1768.

### P3 (practice, read the code): the transparency set-up

> ```
> Tags {"Queue" = "Transparent" "IgnoreProjector" = "True" "RenderType" = "Transparent"}
> ZWrite Off
> Blend SrcAlpha OneMinusSrcAlpha
> …
> return fixed4(_Color.xyz, effect);
> ```
> (a) Explain the three settings. (b) The fragment returns (0.25, 0.25, 1, 0.6) and the frame buffer holds (0.3, 0.8, 1.0). What is the final colour? (c) Why is this still not a full solution for transparency?

**Answer.**

(a) `"Queue" = "Transparent"` puts the object in the transparent render queue, drawn after all opaque objects so there is something behind it to blend with. `ZWrite Off` stops it writing to the z-buffer, so it does not hide objects drawn later and does not appear in the depth texture. `Blend SrcAlpha OneMinusSrcAlpha` sets the blend function to c_out = α_s·c_s + (1 − α_s)·c_d, standard alpha blending. The return statement uses `effect` as the alpha, so the shield is visible only where the effect is strong.

(b)

```
c_out = 0.6·(0.25, 0.25, 1) + 0.4·(0.3, 0.8, 1.0) = (0.15, 0.15, 0.6) + (0.12, 0.32, 0.4) = (0.27, 0.47, 1.0)
```

(c) Transparent objects must still be drawn in back-to-front order, and sorting whole objects fails when they interlock or sit inside each other. Correct results in all cases need per-pixel layering such as **depth peeling**.

### P4 (practice, read the code): the hit ripple

> ```
> for (int j = 0; j < _hitCount; j++) {
>     float3 hitPos = _hits[j].xyz;
>     float hitProgress = _hits[j].w;
>     if (length(hitPos - i.worldPos) < _HitRadius * hitProgress) {
>         float4 hitColor = fixed4(_HitColor.xyz, texColor.r * (1 - hitProgress));
>         outColor = fixed4(lerp(hitColor.xyz, outColor.xyz, hitProgress), max(outColor.w, hitColor.w));
>     }
> }
> ```
> Explain what this loop draws and how the C# script drives it.

**Answer.** `_hits` is an array of active hits sent from C# with `mat.SetVectorArray("_hits", hits)`, and `_hitCount` (sent with `mat.SetInt`) says how many entries are valid. Each entry holds the **world-space hit point** in xyz and a **progress** value in w that the script raises from 0 to 1 over `hitTime` seconds. The hit point comes from `Physics.Raycast` through the mouse position.

For each hit, the fragment measures its world-space distance to the hit point. If that distance is less than `_HitRadius * hitProgress`, the fragment is inside a circle whose radius **grows with time**. Inside the circle, the colour is a lerp from the hit colour (progress 0) back to the normal shield colour (progress 1), and the alpha is the larger of the shield's alpha and the texture pattern × (1 − progress), which **fades to nothing**. The picture: a coloured patch that spreads from the clicked point and fades away within a second.

### P5 (practice, make the effect): a toon character

> How would you render a character in a cartoon (cel-shaded) style with a black outline? Give the key shader lines.

**Answer.** Two parts.

Outline: add a pass that draws the mesh again, slightly enlarged and black, with its faces flipped.

```
Cull Front                                   // flip: draw only faces pointing away from the camera
v.vertex.xyz += v.normal * _OutlineWidth;    // vertex shader: push each vertex out along its normal
o.vertex = UnityObjectToClipPos(v.vertex);
return fixed4(0, 0, 0, 1);                   // fragment shader: black
```

Because only the inside of the enlarged shell is drawn, it sits behind the real mesh and shows only around the silhouette.

Lighting: compute N·L as usual, then **discretize** it so there are flat bands instead of a gradient.

```
float NdotL = dot(normal, lightDirection);
float lightIntensity = NdotL > 0 ? 1 : 0;    // lit or unlit, nothing in between
return _Color * sample * lightIntensity;     // sample = texture colour
```

More bands, a soft edge, an ambient colour for the dark side and a hard-edged highlight improve the look.

### P6 (practice, make the effect): texturing a generated cave

> A cave mesh is generated with marching cubes and has no UVs. How would you texture it so that floors show grass and walls show rock? What are the blend weights at a point whose unit normal is (1/3, 2/3, 2/3)?

**Answer.** Use **triplanar projection**: "projection from three planes". Use the world position as the texture coordinate three times, once along each axis, and blend by the normal.

```
float3 albedoX = tex2D(_RockTex,  position.zy).rgb;     // projected along x  (walls)
float3 albedoY = tex2D(_GrassTex, position.xz).rgb;     // projected along y  (floors and ceilings)
float3 albedoZ = tex2D(_RockTex,  position.xy).rgb;     // projected along z  (walls)

float3 triW = abs(normal);
triW = triW / (triW.x + triW.y + triW.z);
albedo = albedoX * triW.x + albedoY * triW.y + albedoZ * triW.z;
```

One projection alone smears into stripes on faces parallel to the projection axis. A plain average of three "looks bad". Weighting by the absolute normal makes each face use the projection it faces, and dividing by the sum makes the weights add to 1.

Weights for (1/3, 2/3, 2/3): sum = 5/3, so triW = (1/5, 2/5, 2/5) = (0.2, 0.4, 0.4). That point is 20 % x-rock, 40 % grass, 40 % z-rock.

---

## Common mistakes

- **Swapping source and destination.** In `c_out = α_s·c_s + (1 − α_s)·c_d` the alpha belongs to the **new** object (source). The background's alpha is not used.
- **Forgetting that alpha blending drops the alpha.** Porter-Duff operators exist because the slide-4 formula gives no output alpha.
- **Copying the slide-7 typo.** In *A over B* the destination term is weighted by (1 − α_A), not (1 − α_B).
- **"The z-buffer sorts transparent objects."** It does not. It keeps one surface per pixel. Transparency needs ordered drawing or depth peeling.
- **Compositing depth-peeled layers front to back.** The slide blends **back to front** (farthest layer first).
- **Saying `background_z` is the shield's depth.** `my_z` is the shield's own depth. `background_z` is the scene **behind** it, read from the depth texture.
- **Comparing raw depth with eye depth.** The depth texture value is non-linear 0..1. Without `LinearEyeDepth` the subtraction is meaningless.
- **Dividing by w in the vertex shader.** `ComputeScreenPos` goes in the vertex shader. The `/ w` goes in the fragment shader.
- **Saying the vertex shader runs per pixel.** Vertex shader: per vertex. Fragment shader: per fragment (pixel).
- **Forgetting to declare a property in the code.** A `Properties` entry needs a variable of the same name, and C# must use the same string (`"_DragEffect"`).
- **Decal: saying the texture is drawn on the cube.** The cube is an invisible proxy. The texture lands on the surface behind it, found through the depth texture and the world-to-object transform.
- **Toon outline: forgetting to flip the faces.** Without it the black shell covers the whole object.
- **Triplanar: forgetting `abs` or the division by the sum.**
- **Mixing up the post-processing trio.** HDR = values above 1 are allowed. Tone mapping = squeeze to 0..1. Bloom = glow around bright areas.
- **Saying a reflection probe updates.** It is baked. Moving objects are not reflected.
- **Saying SSR reflects everything.** Only what is visible on the screen.
- **Confusing SSR with the mirror camera.** The mirror camera renders the scene again into a render texture. SSR re-uses the image already rendered.
- **Returning values above 1 with bloom on.** The lab's whiteout on p. 19.
- **Forgetting Wrap Mode = Repeat** for UV scrolling.
- **Giving generic answers in "name four techniques".** Write the technique and where it appears: "decal shader for the bullet holes on the wall", "screen-space reflection on the wet floor", "bloom around the neon sign", "toon shading with outline on the characters".

---

## Check yourself

1. (MCQ) Which statement is correct? (a) The fragment shader runs once per vertex. (b) The vertex shader runs once per vertex and outputs a clip-space position. (c) The rasterizer is written by the programmer in ShaderLab. (d) The vertex shader outputs the final pixel colour.
2. (MCQ) Which semantic marks the clip-space position output of the vertex shader? (a) `POSITION` (b) `TEXCOORD0` (c) `SV_POSITION` (d) `SV_Target`
3. (Calc) Blend an object of colour (0.2, 0.8, 0.4) and alpha 0.25 over a background (0.6, 0.4, 0.0) using alpha blending.
4. (Calc) α_A = 0.5 and α_B = 0.5. What is the output alpha for *A over B*? For *A atop B*?
5. (Short) Why can sorting objects by distance not solve transparency in general? Name the technique the lecture offers instead.
6. (MCQ) In depth peeling, the captured layers are composited (a) nearest first, (b) in any order, (c) back to front, (d) only the nearest is kept.
7. (Short) What does `LinearEyeDepth` do, and why is it needed before computing `deltaDepth`?
8. (Calc) `my_z = 3.2`, `background_z = 3.5`, `_DepthEffect = 0.5`, `_EffectPow = 2`. Compute `effect` using the lab's flip code.
9. (Short) Why does the lab use `i.screenPos.w` as the shield's eye depth?
10. (MCQ) Which line implements c_out = α_s·c_s + (1 − α_s)·c_d? (a) `ZWrite Off` (b) `Blend SrcAlpha OneMinusSrcAlpha` (c) `"Queue" = "Transparent"` (d) `LOD 100`
11. (Short) What does `animatedUV.x += _Time * _AnimSpeed;` do, and which texture setting does it rely on?
12. (Short) Give the three things the outline pass of a toon shader does.
13. (MCQ) `float lightIntensity = NdotL > 0 ? 1 : 0;` produces (a) a smooth gradient, (b) two flat bands with a hard edge, (c) an outline, (d) a specular highlight.
14. (Calc) A decal cube's local space runs from −0.5 to 0.5. For surface points with local positions P = (−0.2, 0.3, 0.1) and Q = (0.2, 0.7, 0), say whether each is inside and give the UV (from x and y) if it is.
15. (Calc) Triplanar weights for a normal of (0, 0.6, −0.8).
16. (Calc) Tone-map C_HDR = 3 with basic Reinhard, and with the extended operator using C_white = 3.
17. (MCQ) Which reflection method cannot show an object that moved after set-up? (a) Mirror camera (b) Screen-based reflection (c) Reflection probe (d) Duplicate world
18. (Short) Give two limitations of screen-based reflection.
19. (Short) In the fur shader, which line makes each shell bigger, and what changes from pass to pass?
20. (Short) In the DragDeform Shader Graph, what does `DragEffect` do, and why is there a World → Object Transform node before the Vertex Position input?

### Answers

1. **(b).** Vertex shader per vertex, output in clip space (`SV_POSITION`). The fragment shader runs per fragment and returns the colour. The rasterizer is fixed GPU hardware.
2. **(c)** `SV_POSITION`. `POSITION` is the mesh input, `SV_Target` marks the fragment shader's colour output.
3. c_out = 0.25·(0.2, 0.8, 0.4) + 0.75·(0.6, 0.4, 0.0) = (0.05, 0.2, 0.1) + (0.45, 0.3, 0) = **(0.5, 0.5, 0.1)**.
4. Over: α_o = α_A + α_B(1 − α_A) = 0.5 + 0.5·0.5 = **0.75**. Atop: α_o = α_B = **0.5**.
5. Sorting gives one order per object, but objects can interlock, intersect or contain each other, so the correct order differs from pixel to pixel (slide 9's cyclic bars and the see-through car). The lecture's solution is **depth peeling**: capture the transparent layers one by one per pixel and composite them back to front.
6. **(c)** back to front (slide 10 and the last loop of slide 11).
7. It converts the raw, non-linear 0..1 value stored in the depth texture into linear eye depth: the distance in front of the camera in world units. `my_z` is already in those units, so the two can only be subtracted after the conversion.
8. deltaDepth = 3.5 − 3.2 = 0.3. 0.3/0.5 = 0.6. 1 − 0.6 = 0.4. max(0, 0.4) = 0.4. 0.4² = **0.16**.
9. The projection matrix copies the view-space depth into the w component of the clip position (last row [0 0 1 0]), and `ComputeScreenPos` leaves w unchanged. So w is the fragment's linear distance in front of the camera, the same quantity `LinearEyeDepth` returns for the background.
10. **(b)**. SrcAlpha is the weight of the source, OneMinusSrcAlpha the weight of the destination.
11. It shifts the u coordinate by an amount that grows with time, so the texture appears to slide across the surface (UV scrolling). It relies on the texture's **Wrap Mode = Repeat**, so coordinates beyond 1 wrap around.
12. Push the vertices outwards along their normals, render the colour as black, and flip the faces (draw the inside faces only) so the black shell shows only around the silhouette.
13. **(b)**. The light is discretized into fully lit or unlit.
14. P: all coordinates within ±0.5, so **inside**; UV = (−0.2 + 0.5, 0.3 + 0.5) = **(0.3, 0.8)**. Q: y = 0.7 > 0.5, so **outside**; the pixel is discarded.
15. abs = (0, 0.6, 0.8), sum = 1.4. Weights = (0, 0.6/1.4, 0.8/1.4) = **(0, 0.4286, 0.5714)**.
16. Basic: 3/(1 + 3) = **0.75**. Extended: 3·(1 + 3/3²)/(1 + 3) = 3·(1.3333)/4 = **1.0** (pure white, because C_HDR = C_white).
17. **(c)** Reflection probe: "Because the reflection is baked, if the environment has changed, it will not be reflected."
18. Any two: it can only reflect what is visible on screen (nothing off-screen, behind the camera or occluded); reflections fade at screen edges; ray marching is costly and can miss or give false hits; it needs depth and normal buffers.
19. `float3 P = v.vertex.xyz + v.normal * _FurLength * FURSTEP;` pushes the vertex out along its normal. Each pass defines a larger `FURSTEP` (0.00, 0.05, 0.10, …), so each shell is further out. "The shader is called several times."
20. `DragEffect` is the T of the final Lerp: 1 shows the deformed position, 0 the original. The script sets it to 1 on click and multiplies it by 0.8 each frame after release, so the mesh springs back. The deformation is computed in world space (the drag points are world positions), but the Vertex block's Position input expects **object space**, so the result is transformed back.


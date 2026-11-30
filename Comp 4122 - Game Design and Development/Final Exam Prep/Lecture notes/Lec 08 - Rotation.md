# Lec 08 — Rotation

> **Built from:** all 82 slides of "Lecture 8 - Rotation.pdf" (text and pictures), plus the one-page "Lecture 10 - Exercise_Quaternion Tutorial.pdf".
> **Exam weight:** very high. The 2025-26 paper gave 16 marks to this lecture: gimbal lock (explain and draw, then the civilian airplane question, 8 marks) and SLERP between two axis-angle rotations followed by rotating a point (8 marks). The 2024-25 paper asked for a quaternion multiplication. The tutorial sheet is the SLERP question again with other numbers.

---

## The lecture in one minute

- **Euler angles** are three angles (pitch, yaw, roll). Each is a rotation about one axis, done with the matrices Rx, Ry, Rz, one after another.
- Euler angles are easy to read, but they suffer from **gimbal lock**: when the **middle** rotation is 90°, the first and the last axis line up and one degree of freedom is lost.
- Two ways out. Use **quaternions** (no gimbal lock). Or keep Euler angles and **choose the rotation order** so that the middle axis never reaches 90°. For a civilian airplane: z (roll) inner, x (pitch) middle, y (yaw) outer.
- Rotating about an arbitrary line with matrices needs **seven** matrices: move, tilt, tilt, the wanted rotation, untilt, untilt, move back.
- In 2D, multiplying by the complex number cos θ + i sin θ rotates a point by θ. A **quaternion** `q = w + xi + yj + zk` carries the same idea to 3D with three imaginary units i, j, k.
- A rotation of θ about a unit axis (x, y, z) is `q = cos(θ/2) + sin(θ/2)(xi + yj + zk)`. Note the **half angle**.
- A point is rotated by the **sandwich** `p′ = q p q*`, where `q*` is the conjugate. Two rotations combine right to left: `q_B q_A` means A first, then B.
- Unity stores rotations as quaternions and converts them to matrices for the GPU.
- LERP on Euler angles looks wrong and can go the long way round. **SLERP** moves between two quaternions at constant angular speed along the shortest path: `q_t = sin((1−t)θ)/sin θ · q_A + sin(tθ)/sin θ · q_B`, with `θ = arccos(q_A · q_B)`.
- **LookAt**: a rotation can also be built straight from the Right, Up and Forward vectors, or from the axis `F_A × F_B` and the angle given by `F_A · F_B`.

| Question the exam asks | Tool from this lecture |
|---|---|
| Explain and illustrate gimbal lock | Part 3: definition, "middle axis at 90°", ring drawing before and after |
| Avoid gimbal lock in a civilian airplane game that uses Euler angles | Part 4: order z (inner), x (middle), y (outer) |
| Multiply two quaternions | Part 7: the i, j, k rules and the multiplication grid |
| Build a quaternion from an axis and an angle | Part 8: `q = cos(θ/2) + sin(θ/2)(xi + yj + zk)` |
| Rotate a point with a quaternion | Part 8: `p′ = q p q*` |
| Where is the point at second s of a SLERP animation? | Part 12: the SLERP recipe, then `p′ = q_t p q_t*` |
| Compare Euler angles and quaternions | Part 11 |
| Rotate about an arbitrary line | Part 5 (seven matrices) or Part 10 (quaternion, three steps) |
| Make an object or a camera look at a target | Part 13 |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Euler angles | three angles that describe orientation with respect to a fixed coordinate system (slide 4) | Three numbers, one turn per axis, applied one after another. |
| Pitch, yaw, roll | pitch gives the elevation, roll the bank angle, yaw the bearing (slide 4) | Pitch = nose up or down. Yaw = nose left or right. Roll = wings tilt. |
| Gimbal | (shown as rings on slides 6, 7, 8, 11) | A ring that can spin about one axis. Three rings nested inside each other model three Euler angles. |
| Gimbal lock | two of the axes become aligned and one degree of rotational freedom is lost (slide 6) | Two of the three rings end up turning about the same line, so one kind of turn is no longer possible. |
| Degree of freedom | (slide 6) | One independent way to move. A free 3D rotation has three. |
| Singularity | the system cannot represent all possible orientations (slide 6) | A special pose where the maths breaks down: many angle triples give the same pose and one direction of turning is missing. |
| Complex number | a + bi, with i = √−1 (slide 27) | A pair (real part, imaginary part). Multiplying by one can rotate a 2D point. |
| Conjugate | negate the imaginary part (slides 35, 45) | Flip the sign of everything that carries i, j or k. Written `z*` or `q*`. |
| Norm | the length or magnitude (slides 32, 45) | Square root of the sum of squared components. |
| Quaternion | 1 real part and 3 imaginary parts (slide 26) | Four numbers `w + xi + yj + zk`. A unit one stores a 3D rotation. |
| Proper rotation quaternion / unit quaternion | norm is 1 (slide 45) | Length 1. Only these are pure rotations. |
| Identity quaternion | 1 + 0i + 0j + 0k (slide 51) | "No rotation". |
| Sandwich | the point between q and its conjugate (slide 44) | The product `q p q*` that rotates p. |
| LERP | linear interpolation (slides 64 to 68) | Straight-line blend (1−t)·a + t·b. |
| SLERP | spherical linear interpolation (slide 69) | Blend along the arc of a sphere, at constant angular speed, by the shortest way. |
| Geodesic | the shortest path on the sphere (slide 69) | The arc of a great circle between two points on a sphere. |
| Unit hypersphere | (slide 69) | The set of all unit quaternions: a sphere in 4D. |
| LookAt matrix | rotation given by Right, Up, Forward vectors; traditionally a view matrix (slides 76, 78) | A rotation written directly from the three directions the object should face. |
| View matrix | inverse of the camera matrix (slide 78) | The matrix that moves the world into the camera's space. |

---

## Part 1 — The rotation matrices again (slide 3)

**Problem solved:** turn a point about one coordinate axis by an angle θ.

The slide recalls the three matrices from Lecture 1 and Lecture 3, in homogeneous (4×4) form. The rotation sits in the top-left 3×3 block. The fourth row and column are only there so that the matrix can be multiplied with translation matrices.

```
       | 1    0       0     0 |         |  cos θ   0   sin θ   0 |         | cos θ  −sin θ   0   0 |
Rx  =  | 0  cos θ  −sin θ   0 |   Ry =  |    0     1     0     0 |   Rz =  | sin θ   cos θ   0   0 |
       | 0  sin θ   cos θ   0 |         | −sin θ   0   cos θ   0 |         |   0       0     1   0 |
       | 0    0       0     1 |         |    0     0     0     1 |         |   0       0     0   1 |
```

How to remember them: the axis you rotate about keeps a 1 on the diagonal and zeros elsewhere in its row and column. The other two axes get the 2D block `[cos −sin; sin cos]`. Only Ry has the minus sign in the lower-left corner.

**Slide example.** A triangle is rotated about the y axis by −60° in the left-handed system. For the vertex v0 = (1.1, 7.2, 1.3):

```
x′ =  cos(−60°)·1.1 + sin(−60°)·1.3 = 0.5·1.1 − 0.8660·1.3 = 0.5500 − 1.1258 = −0.576
y′ =  7.2                                        (the y axis is the axis of rotation)
z′ = −sin(−60°)·1.1 + cos(−60°)·1.3 = 0.8660·1.1 + 0.5·1.3 = 0.9526 + 0.6500 =  1.603
```

The slide gives (−0.576, 7.2, 1.603), and likewise v1 = (6.05, 0, 0) → (3.025, 0, 5.239) and v2 = (−0.3, 0, −6.3) → (5.306, 0, −3.410).

**Sign of the angle (course convention).** In the left-handed system (Unity: x right, y up, z forward) these matrices turn **clockwise** for a positive θ. In a right-handed system the same matrices turn anticlockwise. So "rotate anticlockwise by 10°" in the left-handed system means θ = −10° in the matrix. The quaternion of Part 8 follows the same sign: a quaternion built with angle θ about the z axis gives exactly Rz(θ) (shown in Part 9).

**Order.** Column vectors are used. The matrix nearest the vector acts first: `B·A·v` applies A, then B.

---

## Part 2 — Euler angles (slide 4)

**Problem solved:** describe any orientation of an object with a few numbers a human can read.

- We describe a rotation with **three angles**, one per axis. Formally they are called **Euler angles**. They describe orientation with respect to a fixed coordinate system.
- Instead of naming the axes x, y, z, we can name the three turns **pitch**, **yaw** and **roll**. These names follow the object (an aircraft), so they are **not locked to the letters x, y, z**.
- Pitch gives the **elevation** (nose up or down). Roll gives the **bank angle** (wings tilted). Yaw gives the **bearing** (compass heading).

The slide's table (one convention, with symbols u, v, w):

| Axis of rotation | Euler angle name | Symbol |
|---|---|---|
| x | Roll | u |
| y | Pitch | v |
| z | Yaw | w |

The picture next to the table shows a paper plane with these axes:

```
                 x   (roll: spin about the nose line)
                /
               /
      --------+---------->  y   (pitch: nose up / nose down)
              |
              |
              v
              z   (yaw: nose left / nose right)
```

The slide says "uvw is just one convention" and asks whether this picture is left-handed or right-handed. My reading of the picture: x points out of the nose, y out of the right wing and z down. That is the usual aircraft frame, and it is **right-handed**. It is not the Unity frame.

**Careful: the letters change later in the lecture.** On slide 11 the lecturer switches to the Unity-style frame (y up, z forward). There, **yaw is about y, pitch is about x and roll is about z**. The names pitch, yaw and roll always mean the same motion of the aircraft. Only the letters depend on the coordinate system. In an answer, always say both, for example "pitch (x axis)".

**Memory hook (the slide's three cartoons):** a **cat roll** (the cat rolls over), a **pitcher** (tipping a jug forward to pour), a **door** (a door swings about a vertical hinge = yaw).

Body version: nod "yes" = pitch, shake "no" = yaw, tilt the head to the shoulder = roll.

---

## Part 3 — Gimbal lock (slides 5 to 9) ★

**Problem described:** Euler angles are intuitive, but in some poses they stop working properly. Slide 5 shows two game clips (a character whose body twists strangely, and a flight game) as examples of the trouble.

### 3.1 What it is (slide 6)

The slide makes four points. In plain words:

1. Gimbal lock happens in 3D rotation systems that use **Euler angles** to describe orientation.
2. Euler angles are rotations about **three orthogonal axes** (pitch, yaw, roll). They are **applied one after another**. Because of that, a rotation that is applied later **affects** the ones applied before it. Think of three rings nested inside each other: turning an outer ring carries the inner rings, and their axes, with it.
3. When **two of these axes become aligned**, **one degree of rotational freedom is lost**. That condition is gimbal lock.
4. In terms of the angles: gimbal lock occurs when the **second (middle) rotation is 90°**. Then the first and the third rotation turn about the same line. The slide calls this a **singularity**: the system cannot represent all possible orientations any more.

The picture on slide 6 is a space shuttle inside three coloured rings (purple outside, green in the middle, blue inside). Each ring is one Euler angle. Each ring is hinged inside the next larger one.

### 3.2 The picture (slide 7) ★

Slide 7 shows an airliner inside three rings in three stages. In the first image the three rings are at right angles to each other. In the second the plane has started to turn. In the third the green ring and the light-blue ring lie in the **same plane**, and blue arrows point at the place where their hinges meet. The caption says that two axes of rotation have aligned.

Here is a version you can copy by hand. The order is the one used on slide 11: outer ring = yaw (y), middle ring = pitch (x), inner ring = roll (z).

```
 BEFORE THE LOCK  (pitch = 0°, level flight)

                  .-"""-.
                 /       \              tall ring  = MIDDLE ring, pitch (turns about x)
        _.------|---------|------._
      .'        |  .---.  |        '.   flat ring  = OUTER ring, yaw (turns about y)
     (          | (  >  ) |          )
      '._       |  '---'  |       _.'   small ring = INNER ring, roll (turns about z,
         '------|---------|------'                   the nose direction).  > = aircraft
                 \       /
                  '-...-'

 The three rings are at right angles: three different axes, three degrees of freedom.


 AFTER THE LOCK  (pitch = 90°, nose straight up)

                  .-"""-.
                 /       \              tall ring  = MIDDLE ring, turned by 90° about
        _.------|---------|------._                  its own axis (it looks the same)
      .'     _.-|---------|-._     '.
     (      (   |    ^    |   )      )  the INNER ring was carried round by the middle
      '._    '-.|---------|.-'    _.'   ring. It now lies FLAT, inside the OUTER ring,
         '------|---------|------'      in the same plane.  ^ = aircraft, nose up
                 \       /
                  '-...-'

 Outer ring and inner ring are in one plane, so they turn about the same line (the y axis).
 Turning the yaw ring or turning the roll ring now does the same thing.
 Only two different axes are left: one degree of freedom is lost.
```

The same thing drawn with axes instead of rings (a ring is the plane of rotation; its axis is the line through the centre, perpendicular to the ring):

```
 BEFORE (pitch = 0°)                        AFTER (pitch = 90°)

     yaw axis (y)                               yaw axis (y)   roll axis
        ^                                          ^            ^
        |      roll axis (z) = nose                |            |    the roll axis has
        |     /                                    |            |    swung up and is now
        |    /                                     |            |    parallel to the
        |   /                                      |            |    yaw axis
        |  /                                       |            |
        | /                                        |            |
        +-------------> pitch axis (x)             +------------+----> pitch axis (x)

  three different directions                  only two different directions
```

What the player sees at the lock: the aircraft can still spin about the vertical line and still pitch, but there is no angle left that turns it about the third direction (the old forward direction). To reach such a pose the angles have to jump, and an animation that blends the angles swings through strange poses.

### 3.3 Why it happens mathematically (extra, beyond the slides) ★

The slide states the rule. Here is the proof with the matrices of Part 1, for the Unity order `R = Ry(yaw)·Rx(pitch)·Rz(roll)`. Write a for yaw and c for roll, and set pitch = 90°, so cos 90° = 0 and sin 90° = 1:

```
                 | 1  0   0 |                         |  cos c   −sin c    0 |
Rx(90°)        = | 0  0  −1 |      Rx(90°)·Rz(c)    = |    0        0     −1 |
                 | 0  1   0 |                         |  sin c    cos c    0 |

                          |  cos a·cos c + sin a·sin c    −cos a·sin c + sin a·cos c     0 |
Ry(a)·Rx(90°)·Rz(c)     = |            0                              0                 −1 |
                          | −sin a·cos c + cos a·sin c     sin a·sin c + cos a·cos c     0 |

                          |  cos(a − c)    sin(a − c)    0 |
                        = |      0             0        −1 |
                          | −sin(a − c)    cos(a − c)    0 |
```

The result contains only the **difference a − c**. Yaw and roll have merged into one number. Three angles went in, but only two independent quantities (pitch, and a − c) come out.

Numeric check (verified): yaw 30°, pitch 90°, roll 10° and yaw 40°, pitch 90°, roll 20° both have a − c = 20° and give the same matrix:

```
|  0.9397   0.3420   0 |
|  0        0       −1 |
| −0.3420   0.9397   0 |
```

So at the lock many different angle triples give one orientation, and changing yaw or changing roll moves the object in the same way.

### 3.4 Which order is affected (slide 8) ★

Slide 8 shows six small gimbal sets, one for each rotation order: xyz, xzy, yxz, yzx, zxy, zyx. In every set two rings are drawn in yellow and lie in one plane, and one ring keeps its colour. The slide asks what the pattern is, and answers:

> When the **middle** axis is rotated by 90 degrees, the **first and last** axes align.

So **every** order has gimbal lock. The order only decides **which angle** triggers it: always the middle one.

| Order (first, middle, last) | Locks when | Axes that align |
|---|---|---|
| x y z or z y x | y = ±90° | x and z |
| x z y or y z x | z = ±90° | x and y |
| y x z or z x y | x = ±90° | y and z |

**Memory hook:** "the middle one at ninety locks the two outside ones".

### 3.5 Do Unity and Unreal have gimbal lock? (slide 9)

Yes, because both let you type Euler angles (the slide shows the Unity Inspector with a cube). Try it: set the X rotation of a cube to 90, then change Y and Z. Both spin the cube about the same line. The slide adds that the underlying rotation system of these engines is based on quaternions. The Euler angles in the Inspector are only a readable front end.

---

## Part 4 — Avoiding gimbal lock (slides 10 and 11) ★

**Problem solved:** you must keep Euler angles (for example because designers type them), but the lock must never show up in play.

Slide 10 gives the two options:

- **The solution** to gimbal lock is the **quaternion** (Parts 7 to 12).
- Otherwise you can **avoid** it.

It then asks the exam question directly: how can we prevent gimbal lock in a **civilian** airplane simulation game, given that we use Euler angles?

### 4.1 The slide's answer (slide 11)

1. A civilian airplane will not point its nose straight down (nosedive) or straight up (soar). So its **pitch never gets near 90°**.
2. Gimbal lock needs the **middle** rotation to be 90° (slide 8).
3. So choose the rotation order that puts pitch in the middle: **z (inner), x (middle), y (outer)**, where y is the highest-order parent. In flight words: roll inside, pitch in the middle, yaw outside.
4. The angle that would cause the lock is now one the aircraft never reaches. Yaw can turn through the full 360° and roll can bank freely, without any lock.

This is also Unity's own Euler order: Z first, then X, then Y, which is the matrix `R = Ry·Rx·Rz`. The inner ring is the rotation applied first to the vertex. The outer ring is the rotation applied last, and it carries the other two.

The slide's note: the circles in these pictures show the **plane of rotation**, which is perpendicular to the axis of rotation. The flat ring therefore stands for the vertical axis.

### 4.2 The two pictures on slide 11

**Bottom pair, labelled "Yaw, pitch, roll configuration" (the good one).** Green flat ring outside (yaw, y), red upright ring in the middle (pitch, x), blue ring inside (roll, z). After the arrow the plane's **nose points straight up** and the blue ring lies flat inside the green ring. That is the lock, and it needs a pitch of 90°. A civilian airplane never does this, so this configuration is safe.

**Top pair, labelled "Pitch, roll, yaw configuration" (the bad one).** Red upright ring outside, green flat ring in the middle, blue ring inside. After the arrow the plane is **still flying level** but it has turned to a new heading, and the blue ring now lies inside the red ring in the same plane. Reading the ring sizes in the picture, the middle ring here is the yaw ring, so an ordinary 90° turn of heading (north to east) is enough to lock it. A plane does that all the time, so this configuration is unsafe.

### 4.3 Drawing for the answer book

```
 GOOD ORDER for a civilian airplane:  z (inner), x (middle), y (outer)

   world
     └── y : YAW    outer ring    0° to 360°, free            (heading)
           └── x : PITCH  middle ring   small angles only, never ±90°
                 └── z : ROLL   inner ring    free            (banking)
                       └── aircraft

   Side view of the middle (pitch) angle:

            +90°  nose straight up    =  LOCK   (never reached by an airliner)
              ^
              |        . '   climb limit of a civil aircraft (a few tens of degrees)
              |    . '
     level ---+=========>  nose
              |    ' .
              |        ' .   descent limit
              v
            −90°  nose straight down  =  LOCK   (never reached by an airliner)

   The lock angle lies outside the range the aircraft uses, so the lock never occurs.


 BAD ORDER:  yaw in the middle

   Top view:      N
                  ^                 heading north = yaw 0°
                  |
                  +-----> E         heading east  = yaw 90°  =  LOCK
                                    (an ordinary turn, so the lock happens in normal play)
```

**Extra safety (beyond the slides):** many games also **clamp** the pitch in code, for example to the range −89° to +89°, so that the middle angle can never reach 90° even by accident. First-person cameras do the same. And the full cure is to store the rotation as a quaternion.

**Extra remark (beyond the slides):** a civil aircraft also never banks to 90°, so an order with roll in the middle would be safe too. The slide's answer is pitch in the middle, so give that one in the exam. The axis that must not be in the middle is yaw.

The same reasoning works for any object: find the turn that the object never makes by 90°, and make that axis the middle one.

---

## Part 5 — Rotation around an arbitrary axis with Euler-angle matrices (slides 12 to 22)

**Problem solved:** Rx, Ry and Rz only turn about the coordinate axes. We want to rotate by θ about **any line l** in space: `p′ = R_l · p` (slide 13).

**Idea (slide 14):** move and tilt the world until the line l lies on a coordinate axis, do the easy rotation there, then undo the tilting and the moving. Seven steps:

| Step | What it does | Matrix in the slide's example | Slide |
|---|---|---|---|
| 1 | Translate so that a point p = (px, py, pz) on the line goes to the origin | T1(−px, −py, −pz) | 15 |
| 2 | Rotate about one axis to bring l into a coordinate plane (here: −α about z puts l in the xz plane) | Rz(−α) | 16 |
| 3 | Rotate about another axis to bring l onto a coordinate axis (here: β about y puts l on the x axis) | Ry(β) | 17 |
| 4 | Do the wanted rotation by θ about that axis (here x) | Rx(θ) | 18 |
| 5 | Undo step 3 | Ry(−β) | 19 |
| 6 | Undo step 2 | Rz(α) | 20 |
| 7 | Undo step 1 | T2(px, py, pz) | 21 |

The matrices, as printed on the slides:

```
      | 1 0 0 −px |             |  cos α   sin α   0  0 |            |  cos β   0   sin β   0 |
T1 =  | 0 1 0 −py |   Rz(−α) =  | −sin α   cos α   0  0 |   Ry(β) =  |    0     1     0     0 |
      | 0 0 1 −pz |             |    0       0     1  0 |            | −sin β   0   cos β   0 |
      | 0 0 0  1  |             |    0       0     0  1 |            |    0     0     0     1 |

          | 1    0       0     0 |             |  cos β   0  −sin β   0 |            | cos α  −sin α   0  0 |
Rx(θ) =   | 0  cos θ  −sin θ   0 |   Ry(−β) =  |    0     1     0     0 |   Rz(α) =  | sin α   cos α   0  0 |
          | 0  sin θ   cos θ   0 |             |  sin β   0   cos β   0 |            |   0       0     1  0 |
          | 0    0       0     1 |             |    0     0     0     1 |            |   0       0     0  1 |

      | 1 0 0 px |
T2 =  | 0 1 0 py |
      | 0 0 1 pz |
      | 0 0 0 1  |
```

A negative angle simply flips the signs of the two sin entries, because cos(−α) = cos α and sin(−α) = −sin α. That is how Rz(−α) and Ry(−β) are obtained.

**Final transformation (slide 22):**

```
R_arb = T2(px,py,pz) · Rz(α) · Ry(−β) · Rx(θ) · Ry(β) · Rz(−α) · T1(−px,−py,−pz)
```

Read it from **right to left**: T1 acts first, T2 last. Build this one matrix once, then apply it to every vertex of the object.

**Memory hook:** "move, tilt, tilt, TURN, untilt, untilt, move back". The product is a mirror image around the middle matrix: each matrix on the right has its inverse at the same distance on the left.

**Small example (verified).** Rotate the point (2, 0, 0) by 90° about the line through (1, 0, 0) that is parallel to the z axis. The line is already parallel to a coordinate axis, so the two tilt steps are not needed: `R = T(1,0,0)·Rz(90°)·T(−1,0,0)`.

```
(2, 0, 0)  --T(−1,0,0)-->  (1, 0, 0)  --Rz(90°)-->  (0, 1, 0)  --T(1,0,0)-->  (1, 1, 0)
```

This is a lot of work for one rotation. Part 10 does the same job with one quaternion.

---

## Part 6 — 2D rotation and complex numbers (slides 23, 24, 27 to 38)

**Why this part exists:** a quaternion is a "bigger complex number". If you can rotate a 2D point with a complex number, the quaternion formulas will look familiar.

### 6.1 The 2D rotation matrix (slide 24)

```
R = | cos θ   −sin θ |          | x2 |   | cos θ   −sin θ | | x1 |
    | sin θ    cos θ |          | y2 | = | sin θ    cos θ | | y1 |
```

The slide's picture: a point (x1, y1) at distance h from the origin O and at angle φ from the x axis is turned by θ to (x2, y2), which is still at distance h.

```
   y
   ^        * (x2, y2)
   |       /
   |    h /   θ        * (x1, y1)
   |     /  .  '  h
   |    / . '    φ
   +---O-------------------> x
```

Slide remarks:

- There is **only one matrix** for 2D rotation (in 3D there are three).
- It rotates around an **imaginary axis**: the axis sticks out of the page, which is not part of the 2D world.
- You can say there is only a "right-handed" coordinate system in 2D, so a positive θ is anticlockwise.

Worked example (verified): rotate (2, 1) by 30°.

```
x2 = 2·cos 30° − 1·sin 30° = 2·0.8660 − 0.5    = 1.2321
y2 = 2·sin 30° + 1·cos 30° = 1.0000 + 0.8660   = 1.8660
```

### 6.2 Complex numbers (slides 27 to 32)

A complex number is `a + bi`, with a **real part** a and an **imaginary part** b, where `i = √−1`, so `i² = −1`.

| Operation | Rule | Example (verified) |
|---|---|---|
| Addition (slide 28) | (a + bi) + (c + di) = (a + c) + (b + d)i | (3 + 2i) + (1 + 4i) = 4 + 6i |
| Subtraction (slide 37) | (a + bi) − (c + di) = (a − c) + (b − d)i | (3 + 2i) − (1 + 4i) = 2 − 2i |
| Multiplication (slide 29) | (a + bi)(c + di) = (ac − bd) + (ad + bc)i | (3 + 2i)(1 + 4i) = −5 + 14i |
| Norm (slide 32) | length of a + bi = √(a² + b²) | length of 3 + 4i = 5 |
| Conjugate (slide 35) | `z = a + bi` has conjugate `z* = a − bi` | conjugate of 3 + 4i is 3 − 4i |

The multiplication rule comes from expanding the brackets and using i² = −1 (slide 29):

```
(a + bi)(c + di) = ac + ad·i + bc·i + bd·i²
                 = ac + (ad + bc)i + bd(−1)
                 = (ac − bd) + (ad + bc)i

(3 + 2i)(1 + 4i) = 3 + 12i + 2i + 8i² = 3 + 14i − 8 = −5 + 14i
```

Quaternion multiplication is done in exactly the same way, only with more terms.

**Complex plane (slides 30, 31):** draw a + bi as the point (a, b). The horizontal axis is the real axis, the vertical axis is the imaginary axis. The arrow from the origin to (a, b) has the norm as its length.

### 6.3 Rotating with a complex number (slides 33, 34) ★

Write the point (x, y) as `p = x + yi`. Write the rotation as the unit complex number `q = cos θ + (sin θ)i`. The slide calls q the **rotation vector**. Then multiply:

```
p′ = p·q = (x + yi)(cos θ + (sin θ)i)
         = (x cos θ − y sin θ) + (x sin θ + y cos θ)i
```

The real part and the imaginary part are exactly the two rows of the 2D rotation matrix (slide 34 puts the two side by side). So **multiplying by a unit complex number is a 2D rotation**.

Check with the earlier example: (2 + i)(0.8660 + 0.5i) = (1.7321 − 0.5) + (1.0 + 0.8660)i = 1.2321 + 1.8660i. Same as the matrix.

### 6.4 Conjugate, norm and division (slides 35 to 38)

- The conjugate negates the imaginary part: `z = a + bi`, `z* = a − bi` (also written z with a bar).
- A number times its conjugate gives the squared norm: `z·z* = (a + bi)(a − bi) = a² + b²`. Example: (3 + 4i)(3 − 4i) = 9 + 16 = 25.
- **Division** (slide 38): multiply the top and the bottom by the conjugate of the bottom, so that the bottom becomes a real number.

```
5 + i      (5 + i)(2 + 3i)      10 + 15i + 2i + 3i²      10 + 17i − 3      7 + 17i       7     17
-------- = ----------------- = --------------------- = -------------- = --------- =  ---- + ---- i
2 − 3i     (2 − 3i)(2 + 3i)           4 + 9                  13             13         13     13
```

Slide 37 collects addition, subtraction, multiplication and the conjugate in one table. All of them reappear for quaternions.

---

## Part 7 — Quaternions: definition and algebra (slides 25, 26, 39, 40, 45) ★

**Problem solved:** a way to store and combine 3D rotations that has no gimbal lock and can be interpolated smoothly.

### 7.1 The idea and the notation (slides 25, 26, 40)

- The idea of a quaternion is to **use 4D to help rotate something in 3D**.
- First described by the Irish mathematician **William Rowan Hamilton in 1843**. The photo on slide 25 is the plaque on the bridge in Dublin where he carved the formula i² = j² = k² = ijk = −1.
- A quaternion has **1 real part and 3 imaginary parts**. Notations used on the slides:

```
q = w + xi + yj + zk            (most used in this lecture)
q = q0 + q1·i + q2·j + q3·k     (used in the matrix formulas, slides 52 to 56)
q = [w, x, y, z]
q = [w, r]        where r = [x, y, z] is a vector
```

So w = q0 is the real (scalar) part, and (x, y, z) = (q1, q2, q3) is the vector part "in imaginary ijk space" (slide 39).

### 7.2 The multiplication rules (slide 39) ★

```
i² = j² = k² = ijk = −1
ij = k      jk = i      ki = j
ji = −k     kj = −i     ik = −j
```

The slide's table. Take the **row** for the left factor and the **column** for the right factor:

```
   ×  |   1     i     j     k
 -----+------------------------
   1  |   1     i     j     k
   i  |   i    −1     k    −j
   j  |   j    −k    −1     i
   k  |   k     j    −i    −1
```

**Memory hook:** write the cycle i → j → k → i.

```
        i
      ↗   ↘          going WITH the arrows:     ij = k,  jk = i,  ki = j
     k  ←  j         going AGAINST the arrows:  ji = −k, kj = −i, ik = −j
                     the same letter twice:     i² = j² = k² = −1
```

**Quaternion multiplication is not commutative.** In general `q_A q_B ≠ q_B q_A`. Never swap the order of two factors. Plain numbers can still be moved freely: 3i·2j = 6ij = 6k.

### 7.3 Adding and scaling

Add component by component, and multiply every component by a plain number, exactly as for complex numbers. The slides use this without comment in the SLERP example (slide 73).

```
(1 + 2i − j) + (3 − i + 4k) = 4 + i − j + 4k
0.5·(2 + 4i − 6k)           = 1 + 2i − 3k
```

### 7.4 Multiplying two quaternions term by term ★

Method: multiply every term of the left bracket with every term of the right bracket, keep the left one on the left, replace each pair of letters with the rule above, then collect the real, i, j and k parts.

Example 1 (verified):

```
(1 + 2i)(3 + 4j) = 1·3 + 1·4j + 2i·3 + 2i·4j
                 = 3 + 4j + 6i + 8(ij)
                 = 3 + 6i + 4j + 8k                      ij = k
```

Example 2 (verified), nine terms:

```
(2 + 3i − k)(1 − 2j + k)

  2·1       =  2
  2·(−2j)   = −4j
  2·k       =  2k
  3i·1      =  3i
  3i·(−2j)  = −6(ij) = −6k
  3i·k      =  3(ik) = −3j
  −k·1      = −k
  −k·(−2j)  =  2(kj) = −2i
  −k·k      = −(k²)  =  1

  real: 2 + 1 = 3      i: 3 − 2 = 1      j: −4 − 3 = −7      k: 2 − 6 − 1 = −5

  = 3 + i − 7j − 5k
```

A grid keeps the terms tidy. The left factor goes down the side, the right factor along the top:

```
              |     1          −2j              k
  ------------+----------------------------------------
      2       |     2          −4j              2k
      3i      |     3i         −6k   (ij=k)    −3j   (ik=−j)
     −k       |    −k          −2i   (kj=−i)    1    (kk=−1)
```

**Ready-made formula (extra, beyond the slides; it is what the expansion always gives, and it is a fast check).** For `a = a0 + a1·i + a2·j + a3·k` and `b = b0 + b1·i + b2·j + b3·k`:

```
ab =   (a0·b0 − a1·b1 − a2·b2 − a3·b3)
     + (a0·b1 + a1·b0 + a2·b3 − a3·b2) i
     + (a0·b2 − a1·b3 + a2·b0 + a3·b1) j
     + (a0·b3 + a1·b2 − a2·b1 + a3·b0) k
```

In the exam, write the term-by-term expansion, because the paper gives you the i, j, k rules and the marks are for using them.

### 7.5 Conjugate, norm, normalising (slide 45)

For `q = w + xi + yj + zk`:

```
conjugate:    q* = w − xi − yj − zk                 (flip the sign of the three imaginary parts only)
norm:         |q| = √(w² + x² + y² + z²)
rotation:     a proper rotation quaternion has |q| = 1
normalise:    q_unit = (1/|q|)·(w + xi + yj + zk)
```

Worked example (verified): q = 1 + 2i + 2j + 4k.

```
q*  = 1 − 2i − 2j − 4k
|q| = √(1 + 4 + 4 + 16) = √25 = 5
normalised: 0.2 + 0.4i + 0.4j + 0.8k          check: 0.04 + 0.16 + 0.16 + 0.64 = 1
```

**Inverse (extra, beyond the slides).** As with complex numbers, `q·q* = |q|²`, so the inverse is `q⁻¹ = q*/|q|²`. For a **unit** quaternion the inverse is just the conjugate: `q⁻¹ = q*`. This is why some books write the rotation as `q p q⁻¹` and the slides write `q p q*`. For rotation quaternions they are the same thing.

---

## Part 8 — Rotating with a quaternion (slides 41 to 51) ★

### 8.1 From an axis and an angle to a quaternion (slides 41, 42) ★

**Problem solved:** "rotate by θ about the axis r" is easy to say. This formula turns that sentence into a quaternion.

For a **unit** axis r = [x, y, z] and an angle θ:

```
q = cos(θ/2) + x·sin(θ/2)·i + y·sin(θ/2)·j + z·sin(θ/2)·k

  = cos(θ/2) + sin(θ/2)·(x i + y j + z k)            <- the form given in the exam paper

  = [cos(θ/2), x·sin(θ/2), y·sin(θ/2), z·sin(θ/2)]  =  [cos(θ/2), sin(θ/2)·r]
```

Slide 42 stresses that **half of θ** goes into the quaternion. Its picture shows the axis r as an arrow and the angle θ as a sector of a disc around that arrow.

Why half (extra, beyond the slides): in the sandwich `q p q*` the quaternion acts twice, once from each side, and each time it contributes θ/2.

Worked examples (verified):

```
90° about z = (0, 0, 1):          q = cos 45° + sin 45°·k            = 0.7071 + 0.7071k
60° about (0, 0.6, 0.8):          q = cos 30° + sin 30°·(0.6j + 0.8k) = 0.8660 + 0.3j + 0.4k
120° about (1, 1, 1):  first normalise the axis: length √3, so r = (0.5774, 0.5774, 0.5774)
                                  q = cos 60° + sin 60°·0.5774·(i + j + k) = 0.5 + 0.5i + 0.5j + 0.5k
```

**Unit axis gives a unit quaternion (slide 49).**

```
|q|² = w² + x² + y² + z² = cos²(θ/2) + (rx² + ry² + rz²)·sin²(θ/2)
     = cos²(θ/2) + sin²(θ/2) = 1            because rx² + ry² + rz² = 1
```

So in practice: put in the normalised axis and the angle, and the quaternion is already normalised. If the question gives an axis that is not unit length, divide it by its length first.

### 8.2 Rotating a point: the sandwich (slides 43, 44) ★

1. Write the point as a quaternion with **no real part** (p_w = 0):

```
p = (px, py, pz)    →    p = px·i + py·j + pz·k
```

2. Multiply it between q and the conjugate of q:

```
p′ = q p q*
```

3. The result again has real part 0. Its i, j, k parts are the rotated point.

Slide 44 shows a sandwich: q and `q*` are the two slices of bread, p is the filling. The slide's own explanation of why: there is no why, it just is. Remember the picture.

Work from left to right in two steps: first `A = q·p`, then `p′ = A·q*`. The order of the factors must not change.

### 8.3 The slide's worked example (slides 47, 48) ★

Rotate p = [1, 0, 0] about the z axis by 90°. The expected result is p′ = [0, 1, 0]. The slide's picture uses the left-handed grid (x to the right, y up, z into the screen), and the point moves from the x axis up to the y axis.

```
q  = cos(90°/2) + x·sin(90°/2) i + y·sin(90°/2) j + z·sin(90°/2) k        with (x, y, z) = (0, 0, 1)
   = 0.7071 + 0 i + 0 j + 0.7071 k
   = 0.7071 + 0.7071 k

p′ = q p q*
   = (0.7071 + 0.7071 k)(1 i + 0 j + 0 k)(0.7071 − 0.7071 k)
   = (0.7071 + 0.7071 k)(1 i)(0.7071 − 0.7071 k)
   = (0.7071 i + 0.7071 ki)(0.7071 − 0.7071 k)
   = (0.7071 i + 0.7071 j)(0.7071 − 0.7071 k)                  ki = j
   = 0.5 i + 0.5 j − 0.5 ik − 0.5 jk
   = 0.5 i + 0.5 j − 0.5(−j) − 0.5 i                           ik = −j,  jk = i
   = 1 j

which converts back to [0, 1, 0]
```

Three things to copy from this layout: the conjugate has the minus sign on the k part only, the left product is finished before the right one starts, and the real part of the answer is zero.

The matrix Rz(90°) of Part 1 also sends (1, 0, 0) to (cos 90°, sin 90°, 0) = (0, 1, 0). The quaternion and the matrix use the same sign for the angle.

### 8.4 Combining rotations (slides 46, 50) ★

Several quaternions follow the **right-to-left rule**, like matrices:

```
q_W = q_B q_A          q_A is the first rotation, q_B the second,
                       q_W is the aggregated (world) rotation

(q_B q_A)* = q_A* q_B*                 the conjugate of a product reverses the order

p′ = q_B q_A p q_A* q_B*               q_A touches p first, on both sides
```

Worked example (verified). First 90° about z, then 90° about x:

```
q_A = 0.7071 + 0.7071k         q_B = 0.7071 + 0.7071i

q_W = q_B q_A = (0.7071 + 0.7071i)(0.7071 + 0.7071k)
              = 0.5 + 0.5k + 0.5i + 0.5(ik)
              = 0.5 + 0.5i − 0.5j + 0.5k                      ik = −j

p = (1, 0, 0):   after q_A it is (0, 1, 0);  after q_B it is (0, 0, 1).
                 q_W p q_W* gives (0, 0, 1) in one go.

Wrong order:  q_A q_B = 0.5 + 0.5i + 0.5j + 0.5k   sends (1, 0, 0) to (0, 1, 0).   Different result.
```

Unity's Euler order "Z, then X, then Y" is therefore `q = q_Y q_X q_Z` (extra, beyond the slides).

### 8.5 The identity quaternion (slide 51)

A quaternion can represent an **orientation**. "No rotation" is the **identity quaternion**:

```
q_I = 1 + 0i + 0j + 0k = 1
```

It comes from θ = 0 in the axis-angle formula: cos 0 = 1 and sin 0 = 0, whatever the axis. And `1·p·1 = p`.

---

## Part 9 — From quaternion to matrix (slides 52 to 56)

**Problem solved:** the GPU works with matrices, so a stored quaternion has to become a matrix.

### 9.1 The general form of the sandwich (slide 52)

The slide writes the rotation as `q_B = q_R q_A q_R*`. Here `q_R = q0 + q1·i + q2·j + q3·k` is the rotation, `q_A = xi + yj + zk` is the point (no real part) and q_B is the rotated point. Expanding all the products with the i, j, k rules gives:

```
q_R q_A q_R* = (q0 + q1·i + q2·j + q3·k)(xi + yj + zk)(q0 − q1·i − q2·j − q3·k)

  = ( x(q0² + q1² − q2² − q3²) + 2y(q1q2 − q0q3)        + 2z(q0q2 + q1q3)        ) i
  + ( 2x(q0q3 + q1q2)        + y(q0² − q1² + q2² − q3²) + 2z(q2q3 − q0q1)        ) j
  + ( 2x(q1q3 − q0q2)        + 2y(q0q1 + q2q3)        + z(q0² − q1² − q2² + q3²) ) k
```

Each bracket is "something times x, plus something times y, plus something times z". That is a matrix times the vector (x, y, z).

### 9.2 The matrix (slides 53, 54)

```
      | q0² + q1² − q2² − q3²     2(q1q2 − q0q3)            2(q0q2 + q1q3)        |
M =   | 2(q0q3 + q1q2)            q0² − q1² + q2² − q3²     2(q2q3 − q0q1)        |
      | 2(q1q3 − q0q2)            2(q0q1 + q2q3)            q0² − q1² − q2² + q3² |
```

A rotation quaternion has norm 1, so q0² + q1² + q2² + q3² = 1. That gives, for example, −q2² − q3² = q0² + q1² − 1, and the diagonal simplifies (slide 54):

```
          | q0² + q1² − 0.5     q1q2 − q0q3         q0q2 + q1q3       |
M = 2 ·   | q0q3 + q1q2         q0² + q2² − 0.5     q2q3 − q0q1       |            v′ = M v
          | q1q3 − q0q2         q0q1 + q2q3         q0² + q3² − 0.5   |
```

Worked example (verified): q = 0.7071 + 0.7071k, so q0 = q3 = 0.7071 and q1 = q2 = 0. Then q0² = q3² = 0.5 and q0q3 = 0.5.

```
          | 0.5 + 0 − 0.5      0 − 0.5           0 + 0           |     | 0  −1   0 |
M = 2 ·   | 0.5 + 0            0.5 + 0 − 0.5     0 − 0           |  =  | 1   0   0 |   = Rz(90°)
          | 0 − 0              0 + 0             0.5 + 0.5 − 0.5 |     | 0   0   1 |

M·(1, 0, 0) = (0, 1, 0)        the same answer as the sandwich on slide 48
```

**Use in the exam:** this matrix is a second way to rotate the point once you have q_t, and a quick check of a sandwich done by hand. It only works for a unit quaternion.

### 9.3 Quaternions in Unity (slide 55)

- Unity does **not** use Euler angles to model rotation. It uses **quaternions to model and store rotations**: `Transform.rotation` has the type `Quaternion`.
- Why convert quaternions to matrices at all? **For GPU processing.** The vertex shader multiplies positions by matrices (Lecture 3).

### 9.4 Matrix back to quaternion (slide 56, marked "For your reference only": low priority)

The trace (sum of the diagonal) of the matrix on slide 54 is `Trace(M) = M11 + M22 + M33 = 4q0² − 1`. So:

```
|q0| = √( (Trace(M) + 1) / 4 )
|q1| = √( M11/2 + (1 − Trace(M))/4 )
|q2| = √( M22/2 + (1 − Trace(M))/4 )
|q3| = √( M33/2 + (1 − Trace(M))/4 )
```

Check with the matrix above: Trace = 0 + 0 + 1 = 1, so |q0| = √(2/4) = 0.7071, and |q3| = √(1/2 + 0) = 0.7071.

---

## Part 10 — Rotation around an arbitrary axis with a quaternion (slides 57 to 61)

**Problem solved:** the same job as Part 5 (rotate about a line that does not pass through the origin), now with a quaternion.

The line is given in **vector form**: `r(t) = r_o + r_d·t`, with origin r_o (a point on the line) and direction r_d. Goal: rotate θ about this line. The slide says it is very similar to the earlier method. The pictures show a yellow triangle and a blue line over a grid.

| Step | What to do | Formula | Slide |
|---|---|---|---|
| 1 | Put the line's origin at the origin of the space | `p − r_o` | 59 |
| 2 | Rotate with the quaternion built from r_d and θ | `q (p − r_o) q*` | 60 |
| 3 | Put the line's origin back | `q (p − r_o) q* + r_o` | 61 |

```
p′ = q (p − r_o) q* + r_o
```

The quaternion handles any axis direction directly, so the two tilt steps and their two inverses from Part 5 disappear. Seven matrices become: subtract, sandwich, add.

Worked example (verified), the same one as in Part 5: rotate p = (2, 0, 0) by 90° about the line with r_o = (1, 0, 0) and r_d = (0, 0, 1).

```
p − r_o          = (1, 0, 0)
q                = 0.7071 + 0.7071k
q (p − r_o) q*   = (0, 1, 0)                  (the sandwich of slide 48)
+ r_o            = (1, 1, 0)                  same result as with the matrices
```

---

## Part 11 — Euler angles vs quaternion (slide 62) ★

The slide's list:

| | Euler angles | Quaternion |
|---|---|---|
| Good | Human-readable | No gimbal lock |
| Good | Can handle rotation over 180 degrees | Each quaternion uniquely represents a rotation |
| Good | | Smooth rotation (with SLERP) |
| Good | | Shortest rotational path (with SLERP) |
| Bad | Multiple Euler angles can represent the same thing | Cannot handle rotation over 180 degrees |
| Bad (from slides 5 to 8, 65, 68) | Gimbal lock. LERP looks off and may take the long way round | |

What the points mean:

- **Human-readable:** (0°, 90°, 0°) can be pictured at once. 0.7071 + 0.7071j cannot.
- **Rotation over 180 degrees:** an Euler angle can be 540°, meaning one and a half turns, and an animation can play all of it. A quaternion only stores the final orientation, and SLERP always goes the short way (at most 180°). To spin an object several times with quaternions you must chain several smaller rotations.
- **Multiple Euler angles, same thing:** (0°, 0°, 0°) and (0°, 360°, 0°) are the same pose. So are all the triples at a gimbal lock. This makes comparing and blending Euler angles unreliable.

**Memory hook:** Euler is for **E**yes (people read and type it). Quaternion is for **Q**uality of motion (no lock, smooth, shortest).

Wider comparison (extra, beyond the slides; the slide compares only the two above):

| Representation | Numbers stored | Strong point | Weak point |
|---|---|---|---|
| Euler angles | 3 | readable, easy to type | gimbal lock, order matters, poor interpolation |
| Rotation matrix | 9 (3×3) | what the GPU uses; combines with translation and scale | wasteful, hard to interpolate, drifts away from a pure rotation after many products |
| Axis and angle | 4 (3 + 1) | easy to picture one rotation; the input for building a quaternion | two of them cannot be combined directly |
| Quaternion | 4 | no gimbal lock, cheap to combine, SLERP | not readable, must stay unit length |

Extra detail on "uniquely": strictly, q and −q describe the same rotation, because the two minus signs cancel in `(−q) p (−q)*`. This is why the shortest-path check in Part 12.6 exists.

---

## Part 12 — Interpolating rotations: LERP and SLERP (slides 63 to 73) ★

**Problem solved:** an animation has a start orientation and an end orientation. We need all the orientations in between, at an even speed and by the shortest way.

### 12.1 LERP on Euler angles and why it fails (slides 64 to 68)

LERP is the straight blend from the animation lecture: `value(t) = (1 − t)·a + t·b`, with t running from 0 to 1.

- **One angle (slide 64):** LERP of a single Euler angle looks fine. The robot in the picture turns evenly.
- **Several angles (slide 65):** when two or three angles change together, the motion "feels off". The robot leans and tumbles through odd poses on the way.
- **Reason (slide 67):** LERP treats the angles as **independent scalar values**. But the three rotations are not independent, because they are applied one after another (Part 3). Blending each number separately does not give the straight rotation between the two poses.
- **Long way round (slide 68):** Euler angles go from [0, 280, 0] to [0, 20, 0]. LERP runs the number from 280 down to 20, so the robot turns **260°** the long way (at t = 0.5 it is at 150°). The short way is only **100°**, forward through 360° = 0°. A quaternion finds this shortest path.

```
 Top view of the robot, yaw angle measured like a compass:

                      0° = 360°
                         |    / 20°  (end)
                         |   /
                         |  /
   (start) 280° '-.      | /
      270° -----------[robot]----------- 90°
                         |
                         |
                       180°

 Short way (SLERP):           280° → 360° = 0° → 20°      turns 100°
 Long way (LERP on the number): 280° → 150° → 20°         turns 260°, passing 180°
```

### 12.2 What SLERP is (slide 69)

The alternative is **spherical linear interpolation**, SLERP. The slide's definition, in plain words: an interpolation with **constant angular velocity** along the **shortest path** (the geodesic) on the **unit hypersphere** between two quaternions.

The picture shows two spheres with a vector v1 (pointing up) and a vector v2 (pointing right).

```
   v1 *
      |\ ' .                 Left sphere (LERP): equal steps 0.25, 0.5, 0.75 along the straight
      | \    ' .  arc        chord from v1 to v2. Seen from the centre O, the steps near the
      |  \      '.           two ends cover smaller angles than the steps in the middle. The
      |   \chord  \          rotation speeds up in the middle, and the points are inside the
      |    \       \         sphere, so they are no longer unit length.
      |     \       |
    O *------\------* v2     Right sphere (SLERP): equal angles θ1, θ2, θ3, θ4 along the arc.
                             Equal steps on the arc: constant angular speed, always unit length.
```

### 12.3 The formula (slides 70, 71) ★

Step 1. Prepare a **source** quaternion q_A and a **target** quaternion q_B (both unit).

Step 2. Find the **angle between the two quaternions** with the dot product:

```
cos θ = q_A · q_B = wA·wB + xA·xB + yA·yB + zA·zB

θ = arccos(wA·wB + xA·xB + yA·yB + zA·zB)
```

The slide warns: do not confuse the **dot product** with quaternion **multiplication**. The dot product multiplies matching components and adds them. The answer is one plain number.

Step 3. Blend:

```
                               sin((1 − t)θ)           sin(tθ)
SLERP(t; q_A, q_B) = q_t  =  ---------------- q_A  +  --------- q_B         θ = arccos(q_A · q_B)
                                  sin θ                 sin θ
```

t "refers to time". It runs from 0 (start) to 1 (end), so in a question with seconds: **t = elapsed time / total duration**.

Step 4. SLERP gives a **sample quaternion** q_t. To actually rotate, apply it to a point as before:

```
p′ = q_t p q_t*
```

**What θ means.** θ is the angle between q_A and q_B seen as two arrows of length 1 in 4D. It is **not** one of the rotation angles in the question (such as 15° or 30°). It only measures how far apart the two orientations are on the hypersphere. A small θ means the two orientations are close.

**Checks on the formula.** At t = 0 the weights are sin θ/sin θ = 1 and 0, so q_t = q_A. At t = 1 they are 0 and 1, so q_t = q_B. In between, the two weights add up to slightly **more than 1** (the arc bulges outside the chord). That is correct. Do not rescale them.

**It resembles LERP (slide 71):** it is still "a weight times q_A plus a weight times q_B". Only the weights changed, from (1 − t) and t to the two sine fractions.

### 12.4 The slide's worked example (slides 72, 73) ★

```
q_A = [wA, xA, yA, zA] = 0.7071 + 0i + 0.7071j + 0k
q_B = [wB, xB, yB, zB] = 0.5 + 0.5i + 0.5j + 0.5k            both already normalised: |q_A| = |q_B| = 1

cos θ = q_A · q_B = 0.7071·0.5 + 0 + 0.7071·0.5 + 0 = 0.7071
θ     = arccos(0.7071) = 45°

At t = 0.5:

q_t = sin((1 − 0.5)·45°)/sin 45° · q_A + sin(0.5·45°)/sin 45° · q_B
    = (0.3827/0.7071) q_A + (0.3827/0.7071) q_B
    = 0.5412 q_A + 0.5412 q_B
    = 0.5412(0.7071 + 0i + 0.7071j + 0k) + 0.5412(0.5 + 0.5i + 0.5j + 0.5k)
    = (0.5412·0.7071 + 0.5412·0.5) + (0.5412·0.5)i + (0.5412·0.7071 + 0.5412·0.5)j + (0.5412·0.5)k
    = 0.6533 + 0.2706i + 0.6533j + 0.2706k
```

Unit check (verified): 0.6533² + 0.2706² + 0.6533² + 0.2706² = 0.4268 + 0.0732 + 0.4268 + 0.0732 = 1.0000.

(For orientation: q_A is 90° about the y axis and q_B is 120° about the axis (1, 1, 1). The slide does not say this, but the formula of Part 8.1 gives exactly these numbers.)

### 12.5 The SLERP recipe for exam questions ★

```
1. Build q_A and q_B from axis and angle:   q = cos(θ/2) + sin(θ/2)(x i + y j + z k)     (half angles!)
2. Dot product:                              d = wA·wB + xA·xB + yA·yB + zA·zB
3. Angle between the quaternions:            θ = arccos(d)
4. Time fraction:                            t = elapsed seconds / total seconds
5. Weights:                                  a = sin((1 − t)θ)/sin θ,   b = sin(tθ)/sin θ
6. Sample:                                   q_t = a·q_A + b·q_B     (component by component)
7. Check:                                    w² + x² + y² + z² ≈ 1
8. Rotate:                                   A = q_t·p,   p′ = A·q_t*     (p has real part 0)
9. Answer:                                   read off the i, j, k parts; the real part must be ≈ 0
```

Keep the calculator in degree mode for the whole question (or radian mode for the whole question). The two sines and the arccos must use the same unit.

### 12.6 LERP, NLERP and the shortest-path check (extra, beyond the slides)

- **LERP of two quaternions:** `(1 − t)·q_A + t·q_B`. Cheap, but the result is not unit length. With the two quaternions of slide 72 at t = 0.5 it gives 0.6036 + 0.25i + 0.6036j + 0.25k, whose norm is 0.9239. It is not a pure rotation.
- **NLERP:** LERP, then normalise. Unit length again, and it follows the same arc, but the speed along the arc is not constant. At t = 0.25 NLERP gives (0.6946, 0.1325, 0.6946, 0.1325) while SLERP gives (0.6935, 0.1380, 0.6935, 0.1380). At the midpoint the two agree.
- **Shortest-path check:** q and −q are the same rotation. If the dot product `q_A · q_B` is **negative**, θ is larger than 90° and SLERP would travel the long way round the hypersphere. Fix: replace q_B by −q_B (flip all four signs), then continue. In both exam-style questions below the dot product is positive (about 0.97), so nothing has to be flipped. Write "d > 0, no sign change needed" to show you checked.
- If θ is almost 0, sin θ is almost 0 and the fractions blow up. The two orientations are then nearly equal, and plain LERP is used instead.

---

## Part 13 — Look-at rotation (slides 74 to 80)

**Problem solved:** so far every rotation needed an axis and an angle. Very often we only know **what the object or the camera should look at** (slide 75: "What I have" is a camera facing away from the player, "What I want" is the camera turned to face the player). Unity offers `Transform.LookAt` for this.

### 13.1 A rotation written as three axes (slide 76)

We can specify the three axes of the rotated object directly. Put the object's **Right**, **Up** and **Forward** unit vectors in the three **columns**:

```
      | Rx  Ux  Fx |                      | 1  0  0 |
R =   | Ry  Uy  Fy |          identity:   | 0  1  0 |     right = (1,0,0), up = (0,1,0), forward = (0,0,1)
      | Rz  Uz  Fz |                      | 0  0  1 |
```

Why columns: a matrix times (1, 0, 0) gives its first column. So the first column is where the object's own x axis (its right) ends up, the second where its up ends up, the third where its forward ends up.

Slide example:

```
       | 0  −1   0 |               | 0  −1   0 | | 1 |     | 0 |
R′ =   | 1   0   0 |        p′  =  | 1   0   0 | | 0 |  =  | 1 |
       | 0   0   1 |               | 0   0   1 | | 0 |     | 0 |
```

The first column is (0, 1, 0): the **right vector now points upward**. (This R′ is Rz(90°), the same rotation as the quaternion example of slide 48.) In the slide's small pictures the right axis is red, the up axis green and the forward axis blue.

### 13.2 In Unity (slide 77)

`Quaternion.SetLookRotation(Vector3 view, Vector3 up = Vector3.up)` creates a rotation from a **forward** direction and an **up** direction. You give two directions and Unity builds the rotation.

How the three vectors are found from a target (extra, beyond the slides, left-handed as in Unity):

```
F = normalise(target − position)
R = normalise(worldUp × F)
U = F × R
```

Check with F = (0, 0, 1) and worldUp = (0, 1, 0): R = (1, 0, 0) and U = (0, 1, 0), the identity.

### 13.3 The traditional LookAt matrix is a view matrix (slide 78)

Traditionally "LookAt matrix" means a **view matrix**, the **inverse of the camera matrix**. It has R, U, F in the **rows**:

```
             | Rx  Ry  Rz |                      | Rx  Ux  Fx |
R_LookAt =   | Ux  Uy  Uz |      R_LookAtᵀ   =   | Ry  Uy  Fy |
             | Fx  Fy  Fz |                      | Rz  Uz  Fz |
```

The **transpose of a rotation matrix is its inverse**. So the matrix with R, U, F in rows (world to camera) is the inverse of the matrix with R, U, F in columns (the camera's own rotation, slide 76).

**Memory hook:** columns = "place the object". Rows = "view from the object".

### 13.4 Finding the axis of rotation (slides 79, 80)

Alternatively, find an axis and an angle and build a quaternion. Given the current forward F_A and the wanted forward F_B, both unit vectors:

```
axis:    r = F_A × F_B                 (cross product: perpendicular to both)
angle:   F_A · F_B = cos θ             (dot product), so θ = arccos(F_A · F_B)
then:    q = cos(θ/2) + sin(θ/2)(rx i + ry j + rz k)
```

```
        r
        ^        F_A
        |       /
        |      /
        |     /  θ
        |    / .  '   F_B
        |   /.'
        +--'------------
```

The slide ends with a question: who is rotating toward whom? With `r = F_A × F_B`, the rotation turns **F_A toward F_B**. Swapping the two vectors flips the axis and gives the opposite rotation.

Worked example (verified): F_A = (0, 0, 1), F_B = (1, 0, 0).

```
r     = F_A × F_B = (0·0 − 1·0,  1·1 − 0·0,  0·0 − 0·1) = (0, 1, 0)
cos θ = 0·1 + 0·0 + 1·0 = 0,   θ = 90°
q     = cos 45° + sin 45°·j = 0.7071 + 0.7071j
q F_A q* = (1, 0, 0) = F_B
```

Extra: the length of F_A × F_B is sin θ, not 1. Normalise r before putting it in the quaternion (here it already had length 1).

Slide 81 lists two references for own reading (a tutorial on Euler angles and quaternions by Moti Ben-Ari, and Real-Time Rendering, fourth edition). Slide 82 is the closing slide.

---

## How this gets examined

Every number below was checked with Python. The hand working writes 4 decimals on each line and uses those written numbers on the next line, as you would in the answer book. Because of that rounding, the last one or two decimals of a final answer can differ slightly from a full-precision calculation. Both are given.

### Q1 (4 marks). Explain and illustrate gimbal lock.

**Model answer.**

Gimbal lock is a problem of rotation systems that use Euler angles. Euler angles describe an orientation with three rotations about three perpendicular axes (pitch, yaw, roll). They are applied one after another, like three rings (gimbals) nested inside each other, so an outer rotation carries the axes of the inner ones with it.

When the **middle** rotation reaches 90°, the axis of the first rotation and the axis of the last rotation become **aligned**. These two rotations now turn the object about the same line. One of the three **degrees of rotational freedom is lost**: only two independent rotations remain.

This is a singularity. The system cannot represent all orientations any more: the object cannot be turned about the missing direction, and many different angle triples give the same pose. In a game the object refuses to turn the way the player expects, or an animation swings through strange poses.

```
 BEFORE (middle angle = 0°)                    AFTER (middle angle = 90°)

                  .-"""-.                                      .-"""-.
                 /       \                                    /       \
        _.------|---------|------._                  _.------|---------|------._
      .'        |  .---.  |        '.              .'     _.-|---------|-._     '.
     (          | (  >  ) |          )            (      (   |    ^    |   )      )
      '._       |  '---'  |       _.'              '._    '-.|---------|.-'    _.'
         '------|---------|------'                    '------|---------|------'
                 \       /                                    \       /
                  '-...-'                                      '-...-'

  flat ring  = outer ring (yaw, y)              the inner ring has been carried round by
  tall ring  = middle ring (pitch, x)           the middle ring and now lies in the SAME
  small ring = inner ring (roll, z)             PLANE as the outer ring:
  three different axes                          yaw axis = roll axis, one freedom lost
```

Where the marks most likely are: (1) Euler angles applied in sequence, (2) middle rotation of 90° makes two axes align, (3) one degree of freedom is lost, (4) a drawing with three rings where two end up in one plane.

### Q2 (4 marks). With Euler angles, how can we prevent or avoid gimbal lock in a civilian airplane simulation game? Explain with an illustration.

**Model answer.**

Gimbal lock happens only when the **middle** rotation of the Euler order reaches 90°. Then the first and the last axis align.

A **civilian** airplane never points its nose straight up or straight down. Its pitch stays far away from ±90°. Its yaw, however, must be free to turn through all 360°.

So we choose the rotation order that puts **pitch in the middle**: **z (roll) as the inner rotation, x (pitch) as the middle rotation, y (yaw) as the outer rotation**, with y as the highest-order parent. The only pose that would lock this order is "nose straight up or down", and a civilian airplane never reaches it. The lock is avoided without giving up Euler angles.

A bad choice would put yaw in the middle: an ordinary 90° turn of heading would then lock the system. (In addition, the game can clamp the pitch angle, for example to ±89°, or store the rotation as a quaternion, which has no gimbal lock.)

```
   world
     └── y : YAW    (outer)   0° to 360°, free
           └── x : PITCH  (middle)  small angles only, never ±90°
                 └── z : ROLL   (inner)   free
                       └── airplane

            +90°  nose straight up    =  LOCK  (never reached)
              ^
              |        . '   steepest climb of a civil aircraft
              |    . '
     level ---+=========>  nose
              |    ' .
              |        ' .   steepest descent
              v
            −90°  nose straight down  =  LOCK  (never reached)

   Rings:  flat ring = yaw (outer),  tall ring = pitch (middle),  small ring = roll (inner).
   Lock would need the small ring to fall flat into the outer ring (nose vertical): it never does.
```

### Q3 (4 marks). Multiply the quaternions (2 + i − 3k) and (1 + 5j).

**Model answer.** Use i² = j² = k² = −1, ij = k, jk = i, ki = j, ji = −k, kj = −i, ik = −j. Keep the left factor on the left.

```
(2 + i − 3k)(1 + 5j)

= 2·1 + 2·5j + i·1 + i·5j − 3k·1 − 3k·5j

= 2 + 10j + i + 5(ij) − 3k − 15(kj)

= 2 + 10j + i + 5(k) − 3k − 15(−i)              ij = k,  kj = −i

= 2 + 10j + i + 5k − 3k + 15i

= 2 + 16i + 10j + 2k
```

**Answer: 2 + 16i + 10j + 2k.**

Check with the grid:

```
            |     1          5j
  ----------+---------------------------
     2      |     2          10j
     i      |     i          5k    (ij = k)
    −3k     |    −3k         15i   (−15·kj = −15·(−i))

  real: 2      i: 1 + 15 = 16      j: 10      k: −3 + 5 = 2
```

If the question had asked for the other order: (1 + 5j)(2 + i − 3k) = 2 + i − 3k + 10j + 5(ji) − 15(jk) = 2 + i − 3k + 10j − 5k − 15i = 2 − 14i + 10j − 8k. A different result, so read the order in the question carefully.

### Q4 (8 marks). SLERP animation, 2025-26 style.

A point p = (1, 1.5, 2) is animated by rotation for 6 seconds. It starts with a 15° rotation about the axis rA = (0.1961, 0, 0.9806) and ends with a 30° rotation about rB = (0.4082, 0.8165, 0.4082). Both axes are normalised. With SLERP, where is the point at second 2?

Given in the paper: `q = cos(θ/2) + sin(θ/2)(xi + yj + zk)`, the SLERP formula with θ = arccos(q_A · q_B), and the i, j, k rules.

**Model answer.**

```
Step 1. Build the two quaternions (half angles).

  Start:  15°/2 = 7.5°      cos 7.5° = 0.9914      sin 7.5° = 0.1305
          q_A = 0.9914 + 0.1305(0.1961i + 0j + 0.9806k)
              = 0.9914 + 0.0256i + 0j + 0.1280k

  End:    30°/2 = 15°       cos 15° = 0.9659       sin 15° = 0.2588
          q_B = 0.9659 + 0.2588(0.4082i + 0.8165j + 0.4082k)
              = 0.9659 + 0.1056i + 0.2113j + 0.1056k

Step 2. Dot product (multiply matching parts and add).

  q_A · q_B = 0.9914·0.9659 + 0.0256·0.1056 + 0·0.2113 + 0.1280·0.1056
            = 0.9576 + 0.0027 + 0 + 0.0135
            = 0.9738                              (positive, so no sign change is needed)

Step 3. Angle between the two quaternions.

  θ = arccos(0.9738) = 13.1444°

Step 4. Time fraction.

  t = 2 s / 6 s = 1/3
  (1 − t)θ = (2/3)·13.1444° = 8.7629°          tθ = (1/3)·13.1444° = 4.3815°

Step 5. Weights.

  sin 8.7629° = 0.1523      sin 4.3815° = 0.0764      sin 13.1444° = 0.2274
  a = 0.1523 / 0.2274 = 0.6697
  b = 0.0764 / 0.2274 = 0.3360

Step 6. Sample quaternion  q_t = a·q_A + b·q_B.

  0.6697·q_A = 0.6639 + 0.0171i + 0j      + 0.0857k
  0.3360·q_B = 0.3245 + 0.0355i + 0.0710j + 0.0355k
  -----------------------------------------------------
  q_t        = 0.9884 + 0.0526i + 0.0710j + 0.1212k

Step 7. Unit check.

  0.9884² + 0.0526² + 0.0710² + 0.1212² = 0.9769 + 0.0028 + 0.0050 + 0.0147 = 0.9994 ≈ 1    OK

Step 8. Rotate the point:  p′ = q_t p q_t*,  with  p = 1i + 1.5j + 2k.

  8a.  A = q_t·p

                 |   × 1i                  × 1.5j                 × 2k
    -------------+------------------------------------------------------------------
     0.9884      |   0.9884i               1.4826j                1.9768k
     0.0526i     |  −0.0526    (ii = −1)   0.0789k   (ij = k)    −0.1052j   (ik = −j)
     0.0710j     |  −0.0710k   (ji = −k)  −0.1065    (jj = −1)    0.1420i   (jk = i)
     0.1212k     |   0.1212j   (ki = j)   −0.1818i   (kj = −i)   −0.2424    (kk = −1)

     real:  −0.0526 − 0.1065 − 0.2424 = −0.4015
     i:      0.9884 + 0.1420 − 0.1818 =  0.9486
     j:      1.4826 − 0.1052 + 0.1212 =  1.4986
     k:      1.9768 + 0.0789 − 0.0710 =  1.9847

     A = −0.4015 + 0.9486i + 1.4986j + 1.9847k

  8b.  p′ = A·q_t*,   q_t* = 0.9884 − 0.0526i − 0.0710j − 0.1212k

                 |   × 0.9884     × (−0.0526i)            × (−0.0710j)            × (−0.1212k)
    -------------+-------------------------------------------------------------------------------
    −0.4015      |  −0.3968       0.0211i                 0.0285j                 0.0487k
     0.9486i     |   0.9376i      0.0499    (ii = −1)    −0.0674k   (ij = k)      0.1150j   (ik = −j)
     1.4986j     |   1.4812j      0.0788k   (ji = −k)     0.1064    (jj = −1)    −0.1816i   (jk = i)
     1.9847k     |   1.9617k     −0.1044j   (ki = j)      0.1409i   (kj = −i)     0.2405    (kk = −1)

     real:  −0.3968 + 0.0499 + 0.1064 + 0.2405 = 0.0000      (must be 0: OK)
     i:      0.0211 + 0.9376 − 0.1816 + 0.1409 = 0.9180
     j:      0.0285 + 0.1150 + 1.4812 − 0.1044 = 1.5203
     k:      0.0487 − 0.0674 + 0.0788 + 1.9617 = 2.0218

Step 9. Answer.

  p′ = 0.9180i + 1.5203j + 2.0218k

  At second 2 the point is at about (0.918, 1.520, 2.022).
```

Checks you can add if time allows:

- Length is kept: |p| = √(1 + 2.25 + 4) = 2.6926 and |p′| = 2.6910. Equal up to rounding.
- The answer lies between the start position `q_A p q_A*` = (0.5996, 1.6012, 2.0801) and the end position `q_B p q_B*` = (1.5103, 1.3629, 1.7639), nearer to the start, as it should at one third of the time.
- **Full-precision result** (no rounding in between): q_t = 0.9887 + 0.0526i + 0.0710j + 0.1212k and **p′ = (0.9184, 1.5210, 2.0231)**. The matrix of slide 54 built from this q_t gives the same point:

```
      |  0.9605   −0.2323    0.1531 |   | 1   |     | 0.9184 |
M p = |  0.2472    0.9651   −0.0869 | · | 1.5 |  =  | 1.5210 |
      | −0.1276    0.1213    0.9844 |   | 2   |     | 2.0231 |
```

- **Convention.** The lecture uses `p′ = q p q*` (slide 43), which is the same as `q p q⁻¹` for a unit quaternion. That is the answer above. If the product is written the other way round, `q* p q`, the rotation runs in the opposite direction and the point would be (1.0761, 1.4579, 1.9916). Use the lecture's form unless the paper says otherwise.

### Q5. The tutorial question (Lecture 10 exercise sheet).

A point p = [1, 2, 3] is animated by rotation for 5 seconds. It starts with a 10° rotation about rA = [0.1961, 0, 0.9806] and ends with a 30° rotation about rB = [0.4082, 0.8165, 0.4082]. With SLERP, where is the point at second 3?

**Model answer.**

```
Step 1. Build the two quaternions (half angles).

  Start:  10°/2 = 5°        cos 5° = 0.9962       sin 5° = 0.0872
          q_A = 0.9962 + 0.0872(0.1961i + 0j + 0.9806k)
              = 0.9962 + 0.0171i + 0j + 0.0855k

  End:    30°/2 = 15°       cos 15° = 0.9659      sin 15° = 0.2588
          q_B = 0.9659 + 0.2588(0.4082i + 0.8165j + 0.4082k)
              = 0.9659 + 0.1056i + 0.2113j + 0.1056k

Step 2. Dot product.

  q_A · q_B = 0.9962·0.9659 + 0.0171·0.1056 + 0·0.2113 + 0.0855·0.1056
            = 0.9622 + 0.0018 + 0 + 0.0090
            = 0.9730                              (positive, so no sign change is needed)

Step 3. θ = arccos(0.9730) = 13.3445°

Step 4. t = 3 s / 5 s = 0.6
        (1 − t)θ = 0.4·13.3445° = 5.3378°          tθ = 0.6·13.3445° = 8.0067°

Step 5. Weights.

  sin 5.3378° = 0.0930      sin 8.0067° = 0.1393      sin 13.3445° = 0.2308
  a = 0.0930 / 0.2308 = 0.4029
  b = 0.1393 / 0.2308 = 0.6036

Step 6. q_t = a·q_A + b·q_B

  0.4029·q_A = 0.4014 + 0.0069i + 0j      + 0.0344k
  0.6036·q_B = 0.5830 + 0.0637i + 0.1275j + 0.0637k
  -----------------------------------------------------
  q_t        = 0.9844 + 0.0706i + 0.1275j + 0.0981k

Step 7. Unit check.

  0.9844² + 0.0706² + 0.1275² + 0.0981² = 0.9690 + 0.0050 + 0.0163 + 0.0096 = 0.9999 ≈ 1    OK

Step 8. Rotate the point:  p′ = q_t p q_t*,  with  p = 1i + 2j + 3k.

  8a.  A = q_t·p

                 |   × 1i                  × 2j                   × 3k
    -------------+------------------------------------------------------------------
     0.9844      |   0.9844i               1.9688j                2.9532k
     0.0706i     |  −0.0706    (ii = −1)   0.1412k   (ij = k)    −0.2118j   (ik = −j)
     0.1275j     |  −0.1275k   (ji = −k)  −0.2550    (jj = −1)    0.3825i   (jk = i)
     0.0981k     |   0.0981j   (ki = j)   −0.1962i   (kj = −i)   −0.2943    (kk = −1)

     real:  −0.0706 − 0.2550 − 0.2943 = −0.6199
     i:      0.9844 + 0.3825 − 0.1962 =  1.1707
     j:      1.9688 − 0.2118 + 0.0981 =  1.8551
     k:      2.9532 + 0.1412 − 0.1275 =  2.9669

     A = −0.6199 + 1.1707i + 1.8551j + 2.9669k

  8b.  p′ = A·q_t*,   q_t* = 0.9844 − 0.0706i − 0.1275j − 0.0981k

                 |   × 0.9844     × (−0.0706i)            × (−0.1275j)            × (−0.0981k)
    -------------+-------------------------------------------------------------------------------
    −0.6199      |  −0.6102       0.0438i                 0.0790j                 0.0608k
     1.1707i     |   1.1524i      0.0827    (ii = −1)    −0.1493k   (ij = k)      0.1148j   (ik = −j)
     1.8551j     |   1.8262j      0.1310k   (ji = −k)     0.2365    (jj = −1)    −0.1820i   (jk = i)
     2.9669k     |   2.9206k     −0.2095j   (ki = j)      0.3783i   (kj = −i)     0.2911    (kk = −1)

     real:  −0.6102 + 0.0827 + 0.2365 + 0.2911 = 0.0001      (≈ 0: OK)
     i:      0.0438 + 1.1524 − 0.1820 + 0.3783 = 1.3925
     j:      0.0790 + 0.1148 + 1.8262 − 0.2095 = 1.8105
     k:      0.0608 − 0.1493 + 0.1310 + 2.9206 = 2.9631

Step 9. Answer.

  p′ = 1.3925i + 1.8105j + 2.9631k

  At second 3 the point is at about (1.39, 1.81, 2.96).
```

Checks:

- Length: |p| = √14 = 3.7417, |p′| = 3.7412. Equal up to rounding.
- It lies between the start position (0.6536, 2.0377, 3.0693) and the end position (1.8612, 1.6811, 2.7766).
- **Full-precision result:** q_t = 0.9844 + 0.0706i + 0.1275j + 0.0982k and **p′ = (1.3924, 1.8107, 2.9635)**.
- Opposite convention `q* p q`: (0.6593, 2.2585, 2.9093). The lecture's form `q p q*` is the default.

### Five more practice calculations (answers verified)

**P1. Multiply (3 − 2j + k)(2 + i + 4k).**

```
3·2 = 6        3·i = 3i               3·4k = 12k
−2j·2 = −4j    −2j·i = −2(ji) = 2k    −2j·4k = −8(jk) = −8i
k·2 = 2k       k·i = j                k·4k = 4(kk) = −4

real: 6 − 4 = 2      i: 3 − 8 = −5      j: −4 + 1 = −3      k: 12 + 2 + 2 = 16

Answer: 2 − 5i − 3j + 16k
```

**P2. Multiply (i + 2j)(3j − k).**

```
i·3j = 3(ij) = 3k        i·(−k) = −(ik) = j
2j·3j = 6(jj) = −6       2j·(−k) = −2(jk) = −2i

Answer: −6 − 2i + j + 3k
```

**P3. Write the quaternion for a rotation of 50° about the axis (2, −1, 2).**

```
The axis is not unit length:  |(2, −1, 2)| = √(4 + 1 + 4) = 3,   r = (0.6667, −0.3333, 0.6667)
Half angle 25°:  cos 25° = 0.9063,  sin 25° = 0.4226

q = 0.9063 + 0.4226(0.6667i − 0.3333j + 0.6667k)
  = 0.9063 + 0.2817i − 0.1409j + 0.2817k

Check: 0.8214 + 0.0794 + 0.0199 + 0.0794 = 1.0001 ≈ 1
```

**P4. Rotate p = (1, 2, 3) with q = 0.5 + 0.5i + 0.5j + 0.5k.** (This is 120° about (1, 1, 1).)

```
A = q·p = (0.5 + 0.5i + 0.5j + 0.5k)(i + 2j + 3k)

               |  × i          × 2j          × 3k
    -----------+----------------------------------------
     0.5       |  0.5i         1j            1.5k
     0.5i      | −0.5          1k           −1.5j
     0.5j      | −0.5k        −1             1.5i
     0.5k      |  0.5j        −1i           −1.5

    real: −0.5 − 1 − 1.5 = −3     i: 0.5 + 1.5 − 1 = 1     j: 1 − 1.5 + 0.5 = 0     k: 1.5 + 1 − 0.5 = 2
    A = −3 + i + 0j + 2k

p′ = A·q* = (−3 + i + 2k)(0.5 − 0.5i − 0.5j − 0.5k)

               |  × 0.5      × (−0.5i)      × (−0.5j)      × (−0.5k)
    -----------+-------------------------------------------------------
    −3         | −1.5        1.5i           1.5j           1.5k
     i         |  0.5i       0.5           −0.5k           0.5j
     2k        |  1k        −1j             1i             1

    real: −1.5 + 0.5 + 1 = 0     i: 1.5 + 0.5 + 1 = 3     j: 1.5 + 0.5 − 1 = 1     k: 1.5 − 0.5 + 1 = 2

Answer: p′ = (3, 1, 2)
```

The three coordinates have moved round one place. A 120° turn about the diagonal (1, 1, 1) sends the x axis to the y axis, y to z and z to x.

**P5. SLERP.** An object turns for 3 seconds from "no rotation" to "90° about the z axis". Where is the point p = (1, 0, 0) at second 1?

```
q_A = 1 + 0i + 0j + 0k                          (identity)
q_B = cos 45° + sin 45°·k = 0.7071 + 0.7071k

q_A · q_B = 1·0.7071 = 0.7071        θ = arccos(0.7071) = 45°
t = 1/3        (1 − t)θ = 30°        tθ = 15°

a = sin 30° / sin 45° = 0.5000 / 0.7071 = 0.7071
b = sin 15° / sin 45° = 0.2588 / 0.7071 = 0.3660

q_t = 0.7071·(1) + 0.3660·(0.7071 + 0.7071k)
    = (0.7071 + 0.2588) + 0.2588k
    = 0.9659 + 0.2588k                           check: 0.9330 + 0.0670 = 1.0000

A  = q_t·p = (0.9659 + 0.2588k)(i) = 0.9659i + 0.2588(ki) = 0.9659i + 0.2588j
p′ = A·q_t* = (0.9659i + 0.2588j)(0.9659 − 0.2588k)
   = 0.9330i − 0.2500(ik) + 0.2500j − 0.0670(jk)
   = 0.9330i + 0.2500j + 0.2500j − 0.0670i
   = 0.8660i + 0.5000j

Answer: p′ = (0.8660, 0.5, 0)
```

Sense check: q_t = cos 15° + sin 15°·k is a 30° rotation about z, which is one third of 90°. The point (1, 0, 0) turned by 30° is (cos 30°, sin 30°, 0).

---

## Common mistakes

- **Full angle instead of half angle.** The quaternion uses cos(θ/2) and sin(θ/2). For a 30° rotation the numbers are cos 15° and sin 15°.
- **Axis not normalised.** The formula needs a unit axis. If the question does not say "normalised", divide the axis by its length first.
- **Swapping the order of a product.** ij = k but ji = −k. Keep the left factor on the left in every single term.
- **Wrong conjugate.** Only the i, j, k parts change sign. The real part stays.
- **Giving the point a real part.** p = px·i + py·j + pz·k, with real part 0. The final answer must also have real part 0. If it does not, there is an arithmetic slip.
- **Dot product confused with multiplication.** In SLERP, `q_A · q_B` is one number: wA·wB + xA·xB + yA·yB + zA·zB.
- **Using the rotation angles as θ.** The SLERP θ comes from arccos of the dot product. It is not 15° or 30°.
- **Using seconds as t.** t = elapsed time / total time, between 0 and 1.
- **"Fixing" the weights.** The two SLERP weights do not add up to 1. Leave them.
- **Mixing degrees and radians** between the arccos and the sines.
- **Stopping at q_t.** The question asks where the **point** is. Finish with `p′ = q_t p q_t*`.
- **Gimbal lock blamed on the wrong axis.** It is the **middle** rotation at 90° that aligns the first and the last axis.
- **Saying the gimbals "get stuck".** Nothing jams. Two axes line up, so one degree of freedom is lost.
- **Civilian airplane: only saying "use quaternions".** The question says Euler angles are used. The expected answer is the rotation order with pitch in the middle (z inner, x middle, y outer), with a drawing.
- **Reading q_B q_A left to right.** q_A is applied first.
- **LookAt rows and columns.** R, U, F in columns is the object's rotation. R, U, F in rows is the view matrix, its inverse (transpose).
- **Mixing up the letters.** Slide 4 uses roll = x, pitch = y, yaw = z. Slide 11 and Unity use pitch = x, yaw = y, roll = z. Always write the name and the letter together.

---

## Check yourself

1. (MCQ) Gimbal lock occurs when
   (a) the first rotation is 90° (b) the middle rotation is 90° (c) the last rotation is 180° (d) two of the angles are equal.
2. (MCQ) For a civilian airplane with y up and z forward, which Euler configuration avoids gimbal lock?
   (a) pitch outer, yaw middle, roll inner (b) yaw outer, pitch middle, roll inner (c) roll outer, yaw middle, pitch inner (d) the order does not matter.
3. (MCQ) ji equals
   (a) k (b) −k (c) i (d) −1.
4. (MCQ) The quaternion for a 180° rotation about the y axis is
   (a) 1 (b) j (c) −1 + j (d) 0.7071 + 0.7071j.
5. (MCQ) Unity converts quaternions to matrices because
   (a) matrices have no gimbal lock (b) the GPU processes matrices (c) matrices need less memory (d) quaternions cannot be combined.
6. (MCQ) In SLERP, θ is
   (a) the rotation angle of q_A (b) the rotation angle of q_B (c) the angle between q_A and q_B found with the dot product (d) the difference of the two rotation angles.
7. (True or false) For any two quaternions, `q_A q_B = q_B q_A`.
8. Write the conjugate and the norm of q = 2 − i + 2k.
9. Multiply the complex numbers (2 + 3i)(1 − i).
10. Multiply the quaternions (i + j)(j + k).
11. Build the quaternion for 90° about the x axis and use the sandwich to rotate p = (0, 1, 0).
12. Use the matrix of slide 54 to rotate (1, 2, 3) by 90° about the y axis.
13. `q_W = q_B q_A`. Which rotation is applied first? What is the conjugate of q_W?
14. With the quaternions of slide 72 (q_A = 0.7071 + 0.7071j, q_B = 0.5 + 0.5i + 0.5j + 0.5k, θ = 45°), find q_t at t = 0.25.
15. An animation lasts 4 seconds. What is t at second 3? What are the two SLERP weights at t = 0 and at t = 1?
16. Write the seven-matrix product for a rotation about an arbitrary line and say which matrix acts first.
17. Euler angles go from [0, 350, 0] to [0, 10, 0]. Where is a LERP at t = 0.5, and what is wrong with it?
18. A camera's rotation matrix has its Right, Up and Forward vectors in the columns. How do you get the rotation part of the view (LookAt) matrix from it?
19. F_A = (1, 0, 0) and F_B = (0, 1, 0). Find the rotation axis, the angle and the quaternion that turns F_A to F_B.
20. From slide 62: give two advantages of quaternions, one advantage of Euler angles, and one limitation of quaternions.

### Answers

1. **(b).** The middle rotation at 90° makes the first and the last axis align (slides 6 and 8).
2. **(b).** Pitch is the angle a civil aircraft never takes to 90°, so pitch goes in the middle: z inner, x middle, y outer (slide 11). In (a) and (c) yaw is in the middle, and a normal 90° turn would lock.
3. **(b).** Going against the cycle i → j → k gives a minus: ji = −k.
4. **(b).** cos(180°/2) = 0 and sin(180°/2) = 1, so q = 0 + 1·j = j.
5. **(b).** "We need to convert for GPU processing" (slide 55).
6. **(c).** θ = arccos(q_A · q_B) (slide 70).
7. **False.** Quaternion multiplication is not commutative (slide 39).
8. Conjugate: `q* = 2 + i − 2k`. Norm: √(4 + 1 + 4) = 3.
9. 2 − 2i + 3i − 3i² = 2 + i + 3 = **5 + i**.
10. ij + ik + jj + jk = k − j − 1 + i = **−1 + i − j + k**.
11. q = cos 45° + sin 45°·i = 0.7071 + 0.7071i. A = q·p = (0.7071 + 0.7071i)(j) = 0.7071j + 0.7071k. Then p′ = (0.7071j + 0.7071k)(0.7071 − 0.7071i) = 0.5j − 0.5(ji) + 0.5k − 0.5(ki) = 0.5j + 0.5k + 0.5k − 0.5j = k. So **p′ = (0, 0, 1)**.
12. q = 0.7071 + 0.7071j, so q0 = q2 = 0.7071, q1 = q3 = 0, q0² = q2² = q0q2 = 0.5.

    ```
              | 0.5 + 0 − 0.5     0 − 0               0.5 + 0         |     |  0   0   1 |
    M = 2 ·   | 0 + 0             0.5 + 0.5 − 0.5     0 − 0           |  =  |  0   1   0 |
              | 0 − 0.5           0 + 0               0.5 + 0 − 0.5   |     | −1   0   0 |

    M·(1, 2, 3) = (3, 2, −1)
    ```
    This M is Ry(90°) of slide 3.
13. q_A is applied first (right to left). `q_W* = q_A* q_B*` (slide 46).
14. a = sin(0.75·45°)/sin 45° = sin 33.75°/0.7071 = 0.5556/0.7071 = 0.7857. b = sin 11.25°/0.7071 = 0.1951/0.7071 = 0.2759. q_t = 0.7857·(0.7071 + 0.7071j) + 0.2759·(0.5 + 0.5i + 0.5j + 0.5k) = (0.5556 + 0.1380) + 0.1380i + (0.5556 + 0.1380)j + 0.1380k ≈ **0.6935 + 0.1380i + 0.6935j + 0.1380k** (full precision; adding the rounded parts gives 0.6936).
15. t = 3/4 = 0.75. At t = 0 the weights are 1 and 0, so q_t = q_A. At t = 1 they are 0 and 1, so q_t = q_B.
16. `R_arb = T2(px,py,pz)·Rz(α)·Ry(−β)·Rx(θ)·Ry(β)·Rz(−α)·T1(−px,−py,−pz)`. T1 (on the right) acts first (slide 22).
17. LERP gives (350 + 10)/2 = 180°. The object turns 340° the long way round and faces backwards at half time. The shortest path is only 20°, through 360° = 0°. LERP treats the angle as a plain number (slides 67, 68).
18. Take the transpose. The transpose of a rotation matrix is its inverse, and the view matrix is the inverse of the camera matrix. The result has R, U, F in the rows (slide 78).
19. r = F_A × F_B = (0·0 − 0·1, 0·0 − 1·0, 1·1 − 0·0) = (0, 0, 1). cos θ = F_A · F_B = 0, so θ = 90°. q = cos 45° + sin 45°·k = 0.7071 + 0.7071k. This is the quaternion of slide 48, which indeed sends (1, 0, 0) to (0, 1, 0).
20. Quaternion advantages: no gimbal lock; smooth rotation with SLERP; shortest rotational path with SLERP; each quaternion uniquely represents a rotation (any two). Euler advantage: human-readable (or: can handle rotation over 180°). Quaternion limitation: cannot handle rotation over 180°.


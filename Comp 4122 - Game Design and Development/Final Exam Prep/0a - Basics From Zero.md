# COMP4122 — Basics From Zero

> Read this file first if any of these is new to you or forgotten: vectors, sin and cos, matrices, pseudo-code, or words like *mesh* and *shader*.
> It takes about 60 to 90 minutes. Every lecture note uses these ideas and does not explain them again in this much detail.
> Personal study notes. Not official course material.

**How to read it.** Each section has the idea in plain words, the official word, a tiny example, and a "Try it" with the answer. Keep a calculator next to you and do each "Try it" yourself before you look at the answer.

| Section | What you learn | Used most in |
|---|---|---|
| 1 | Game words: engine, scene, object, frame, pixel | Everything |
| 2 | Coordinates: saying where a point is | Lec 01, 03 |
| 3 | Vectors: arrows with a size and a direction | Lec 01, 02, 10, 11 |
| 4 | Angles, sin, cos, tan and your calculator | Lec 01, 03, 08 |
| 5 | Dot product: how much two arrows agree | Lec 01, 03, 09, 11 |
| 6 | Cross product: the arrow that sticks out | Lec 01, 06, 08 |
| 7 | Matrices: a grid of numbers that changes a point | Lec 01, 03 |
| 8 | Moving, turning, resizing | Lec 01, 03, 08 |
| 9 | Lerp: mixing two values | Lec 02, 07, 08 |
| 10 | Reading maths symbols and Greek letters | Everything |
| 11 | Reading pseudo-code | Lec 06, 09, labs |
| 12 | 3D model words: mesh, vertex, triangle, normal, texture, shader | Lec 03, 06, 07 |

If a word is still new after this file, look it up in `0b - Glossary.md`.

---

## 1. Game words: engine, scene, object, frame, pixel

A video game is a program that draws a picture many times each second. When you press a button, the next pictures change. That is all a game is, from the computer's side.

**The picture**

- **Pixel** means one tiny square of colour on the screen. The screen is a grid of pixels.
- **Resolution** means how many pixels the screen has. "1920 × 1080" means 1920 pixels across and 1080 pixels down.
- **Frame** means one complete picture. A game shows many frames each second, like the pages of a flip book.
- **FPS** is short for *frames per second*. At 60 FPS the game draws 60 pictures each second. So it has 1 ÷ 60 = 0.0167 seconds to make each one.
- **Rendering** means making the picture from the numbers that describe the game world.
- **Real-time** means fast enough to make every frame while you play. The opposite is **offline** rendering, where one picture may take minutes or hours, as in animated films.

**The tools**

- **Game engine** means a large ready-made program for building games. It already knows how to draw, play sound and check when things touch. This course uses three engines: **Unity**, **Unreal** and **Godot**.
- **CPU** means the computer's general "brain" chip. It runs the game's rules.
- **GPU** means the chip made for drawing. It does a huge number of small calculations at the same time.

**The world inside the engine**

- **Scene** means one game world or room, with everything in it. Unreal calls it a *level*.
- **Object** means one thing in the scene: a player, a tree, a light, a camera. Unity calls it a **GameObject**. Unreal calls it an *Actor*.
- **Component** means a part you attach to an object to give it an ability. A *Transform* says where the object is. A *Collider* gives it a solid shape. A *script* gives it behaviour.
- **Script** means a small program that you write to tell an object what to do. In Unity, scripts are written in the language C# (say "C sharp").
- **NPC** is short for *non-player character*: a character the computer controls.
- **AI** in a game means the code that decides what the NPCs do.

**The loop**

Every frame, the engine does the same three steps:

```
read the input  -->  update the world  -->  draw the picture  -->  (repeat)
(buttons, mouse)     (move, collide,        (rendering)
                      run scripts)
```

- This is called the **game loop**.
- In Unity, the function `Update()` runs once every frame. The function `FixedUpdate()` runs at fixed time steps and is used for physics.
- **Delta time**, written Δt, means the time that passed since the last frame. If a car moves 10 metres per second and Δt = 0.02 seconds, it moves 10 × 0.02 = 0.2 metres in this frame.

**Try it.** A game runs at 50 FPS. How long does one frame last? A character walks at 4 metres per second. How far does it move in one frame?

Answer: 1 ÷ 50 = 0.02 seconds. Distance = 4 × 0.02 = 0.08 metres.

---

## 2. Coordinates: saying where a point is

To tell someone where a seat is in a cinema, you say "row 5, seat 12". Two numbers find the place. Coordinates are the same idea.

- **Coordinate** means a number that says how far along one direction a point is.
- **Axis** means one of those directions. The plural is *axes*.
- **Origin** means the starting place where every coordinate is 0.
- **2D** means two axes, x and y. A point is written (x, y).
- **3D** means three axes, x, y and z. A point is written (x, y, z).

In this course (and in Unity):

```
        y (up)
        |
        |     z (forward, away from you, into the screen)
        |   /
        | /
        +----------- x (right)
     origin (0, 0, 0)
```

The point (2, 3, 5) is 2 to the right, 3 up and 5 forward.

**Left-handed and right-handed.** There are two ways to place the z axis. If x is right and y is up, z can point *away from you* or *towards you*.

- **Left-handed** means z points away from you. Unity uses this. This course uses this.
- **Right-handed** means z points towards you. Most maths books use this.

Check with your left hand: point the thumb right (x) and the first finger up (y). The middle finger then points away from you (z).

**The same point can have different numbers.** A seat can be "third row from the front" or "eighth row from the back". The seat did not move. Only the place you measure from changed. In the same way, a corner of a model has one set of coordinates measured from the model's own centre, another set measured from the centre of the world, and another measured from the camera. The official word for each way of measuring is a **space** (model space, world space, view space). Lec 03 is about changing from one space to the next.

**Try it.** Point A is at (1, 0, 4). You walk 3 to the right and 2 up. Where are you?

Answer: (1 + 3, 0 + 2, 4) = (4, 2, 4).

---

## 3. Vectors: arrows with a size and a direction

A **vector** is a list of numbers that means "go this far in this direction". Draw it as an arrow.

The vector (3, 4) means "3 to the right and 4 up".

- A **point** is a place. A **vector** is a movement.
- They are written the same way. The point (3, 4) is where you arrive if you start at the origin and move by the vector (3, 4).
- A **scalar** is one plain number, such as 5 or 0.25. It has a size but no direction.

### Adding

Add each part with its partner. The meaning is "do one move, then the other".

```
(1, 2, 3) + (4, 0, −1) = (1 + 4, 2 + 0, 3 − 1) = (5, 2, 2)
```

### Subtracting: the arrow from A to B

To get the arrow that goes from point A to point B, calculate **B − A** ("end minus start").

```
A = (1, 2, 3)     B = (4, 6, 3)
B − A = (4 − 1, 6 − 2, 3 − 3) = (3, 4, 0)
```

This is used everywhere: the direction from the enemy to the player, from a surface to a light, from the camera to an object.

### Multiplying by a number (scaling)

Multiply each part. The arrow keeps its direction and changes its length. A negative number turns it around.

```
2 × (3, 4, 0) = (6, 8, 0)          twice as long
−1 × (3, 4, 0) = (−3, −4, 0)       same length, opposite direction
```

### Length

The **length** of a vector is how long the arrow is. Other names are *magnitude* and *norm*. It is written |v| or ‖v‖.

```
|v| = √(x² + y² + z²)
```

In words: square each part, add them, take the square root. This is the Pythagoras rule from school.

```
v = (3, 4, 0)
|v| = √(3² + 4² + 0²) = √(9 + 16 + 0) = √25 = 5
```

The **distance** between two points A and B is the length of B − A.

### Unit vector (normalising)

A **unit vector** is a vector with length 1. It keeps only the direction. To make one, divide the vector by its own length. This is called **normalising**. A unit vector is often written with a small hat: v̂.

```
v = (3, 4, 0), |v| = 5
v̂ = (3 ÷ 5, 4 ÷ 5, 0 ÷ 5) = (0.6, 0.8, 0)

Check: √(0.6² + 0.8² + 0²) = √(0.36 + 0.64) = √1 = 1
```

Why this matters: many formulas in this course (angle, lighting, reflection, rays) only work if the direction vectors have length 1. When a question gives a direction, normalise it first.

**Try it.** A = (1, 1, 1) and B = (3, 4, 7). Find the vector from A to B, its length, and the unit vector.

Answer: B − A = (2, 3, 6). Length = √(4 + 9 + 36) = √49 = 7. Unit vector = (2 ÷ 7, 3 ÷ 7, 6 ÷ 7) = (0.2857, 0.4286, 0.8571).

---

## 4. Angles, sin, cos, tan and your calculator

### Degrees and radians

An **angle** says how much something is turned.

- A full turn is 360 degrees, written 360°.
- A half turn is 180°. A quarter turn is 90°. A 90° corner is called a **right angle**.
- **Radians** are another unit for angles. 180° equals π radians, and π (say "pie") is about 3.1416.

```
radians = degrees × π ÷ 180          90° = 1.5708 radians       60° = 1.0472 radians
```

The exam gives angles in degrees. **Set your calculator to degree mode (DEG).** Test it: type cos 60. It must show 0.5. If it shows −0.9524, the calculator is in radian mode.

(Code is different. Unity's `Mathf.Sin` and `Mathf.Cos` expect radians.)

### sin, cos and tan

Take a triangle with one right angle. Pick one of the other corners and call its angle θ (the Greek letter *theta*).

```
                 /|
   hypotenuse  /  |
             /    |  opposite
           /      |  (the side across from θ)
         / θ      |
        +---------+
          adjacent
     (the side next to θ)
```

- The **hypotenuse** is the longest side, across from the right angle.

```
sin θ = opposite ÷ hypotenuse
cos θ = adjacent ÷ hypotenuse
tan θ = opposite ÷ adjacent
```

What they mean for a game: walk 1 step in a direction that is θ above the x axis. You move **cos θ** along x and **sin θ** along y. For θ = 60°: you move 0.5 along x and 0.866 along y.

### Values to know

| θ | sin θ | cos θ | tan θ |
|---|---|---|---|
| 0° | 0 | 1 | 0 |
| 30° | 0.5 | 0.8660 | 0.5774 |
| 45° | 0.7071 | 0.7071 | 1 |
| 60° | 0.8660 | 0.5 | 1.7321 |
| 90° | 1 | 0 | (none) |
| 120° | 0.8660 | −0.5 | −1.7321 |
| 180° | 0 | −1 | 0 |

### Negative angles

A negative angle is a turn the other way. Two rules save many marks:

```
cos(−θ) = cos θ          cos(−60°) = 0.5
sin(−θ) = −sin θ         sin(−60°) = −0.8660
```

### Going backwards: arccos

**arccos** gives the angle back from its cos. On a calculator it is the key cos⁻¹.

```
cos 60° = 0.5      so      arccos(0.5) = 60°
```

It is used to find the angle between two vectors (section 5).

### Where tan is used in this course

In the rendering question, the half-width of what the camera sees is r = n × tan(FOV ÷ 2). Here n is the distance to the near plane and FOV is the camera's opening angle.

```
n = 0.5, FOV = 60°:    r = 0.5 × tan(30°) = 0.5 × 0.5774 = 0.2887
```

**Try it.** (a) What is cos(−45°)? (b) What is sin(−30°)? (c) n = 1 and FOV = 90°. What is r?

Answer: (a) 0.7071. (b) −0.5. (c) r = 1 × tan(45°) = 1.

---

## 5. Dot product: how much two arrows agree

The **dot product** takes two vectors and gives back **one number**. Multiply each part with its partner, then add.

```
a · b = ax·bx + ay·by + az·bz

(1, 2, 3) · (4, −5, 6) = 1·4 + 2·(−5) + 3·6 = 4 − 10 + 18 = 12
```

### What the number tells you

There is a second way to write the same thing:

```
a · b = |a| × |b| × cos θ          θ is the angle between the two arrows
```

So the sign of the dot product tells you how the arrows point:

| Dot product | Meaning | Picture |
|---|---|---|
| Positive | They point roughly the same way (angle under 90°) | → ↗ |
| Zero | They are **perpendicular**: at a right angle to each other | → ↑ |
| Negative | They point roughly opposite ways (angle over 90°) | → ↖ |

**Perpendicular** means "at 90° to each other". Another word for it is *orthogonal*.

### Finding the angle

Turn the formula around:

```
cos θ = (a · b) ÷ (|a| × |b|)

a = (1, 0, 0)    b = (1, 1, 0)
a · b = 1·1 + 0·1 + 0·0 = 1
|a| = 1          |b| = √(1 + 1 + 0) = 1.4142
cos θ = 1 ÷ (1 × 1.4142) = 0.7071
θ = arccos(0.7071) = 45°
```

If both vectors are unit vectors, the lengths are 1, so the dot product **is** cos θ.

### Projection: the shadow of one arrow on another

How far does b reach along the direction of a? Calculate (a · b) ÷ |a|.

```
b = (3, 4, 0)   a = (1, 0, 0)
(a · b) ÷ |a| = 3 ÷ 1 = 3          b reaches 3 units along the x direction
```

### Where the course uses it

- "Is the player in front of the enemy?" Dot the enemy's forward direction with the direction to the player. Positive means in front. (Lec 01, Lec 09)
- Brightness of a surface: dot the surface normal with the direction to the light. (Lec 03)
- Reflection of a ray, and ray-sphere intersection. (Lec 11)
- Testing whether two vectors are perpendicular: the dot product is 0.

**Try it.** a = (2, 0, 1) and b = (1, 3, −2). Find a · b. What does the result tell you?

Answer: 2·1 + 0·3 + 1·(−2) = 2 + 0 − 2 = 0. The two vectors are perpendicular.

---

## 6. Cross product: the arrow that sticks out

The **cross product** takes two vectors and gives back a **new vector**. The new vector is perpendicular to both. If the two vectors lie flat on a table, their cross product points straight up out of the table, or straight down into it.

```
            [ ay·bz − az·by ]
a × b   =   [ az·bx − ax·bz ]
            [ ax·by − ay·bx ]
```

How to remember it: the rows go **yz, zx, xy**. The first row uses only y and z. The second uses z and x. The third uses x and y.

```
a = (1, 0, 0)    b = (0, 1, 0)

x part: ay·bz − az·by = 0·0 − 0·1 = 0
y part: az·bx − ax·bz = 0·0 − 1·0 = 0
z part: ax·by − ay·bx = 1·1 − 0·0 = 1

a × b = (0, 0, 1)
```

The x direction crossed with the y direction gives the z direction.

**Order matters.** Swapping the two vectors flips the answer: b × a = (0, 0, −1).

**Check your answer.** The result must be perpendicular to both inputs, so both dot products must be 0. Here (0, 0, 1) · (1, 0, 0) = 0 and (0, 0, 1) · (0, 1, 0) = 0. Do this check in the exam. It catches sign mistakes.

### Area

The length of a × b equals the area of the four-sided shape (parallelogram) made by the two arrows. Half of it is the area of the triangle.

```
a = (2, 0, 0)    b = (0, 3, 0)
a × b = (0·0 − 0·3, 0·0 − 2·0, 2·3 − 0·0) = (0, 0, 6)
|a × b| = 6          triangle area = 6 ÷ 2 = 3
```

### Where the course uses it

- The **normal** of a triangle. A normal is an arrow that points straight out of a surface. Take two edges of the triangle, cross them, then normalise. (Lec 01 Part 12, Lec 06)
- The area of a triangle. (Lec 01)
- Finding the axis to rotate around when turning one direction into another. (Lec 08)

Which of the two possible sides the normal points to depends on the order of the two edges. Lec 01 Part 12 gives the rule for Unity.

**Try it.** a = (1, 2, 0) and b = (0, 1, 3). Find a × b and check it.

Answer: x = 2·3 − 0·1 = 6. y = 0·0 − 1·3 = −3. z = 1·1 − 2·0 = 1. So a × b = (6, −3, 1). Check: (6, −3, 1) · (1, 2, 0) = 6 − 6 + 0 = 0, and (6, −3, 1) · (0, 1, 3) = 0 − 3 + 3 = 0.

---

## 7. Matrices: a grid of numbers that changes a point

A **matrix** is a grid of numbers in rows and columns. A "2 × 2 matrix" has 2 rows and 2 columns. Games mostly use 4 × 4 matrices.

Think of a matrix as a machine. A point goes in. A changed point comes out.

### Matrix times vector

Each **row** of the matrix makes **one number** of the answer. Multiply the row's numbers with the vector's numbers, pair by pair, and add. (It is a dot product of the row with the vector.)

```
[ 2 0 ]   [ 4 ]   [ 2·4 + 0·5 ]   [  8 ]
[ 1 3 ] · [ 5 ] = [ 1·4 + 3·5 ] = [ 19 ]
```

### Matrix times matrix

Each number of the answer is one **row of the left** matrix dotted with one **column of the right** matrix. The number in row 1, column 2 of the answer uses row 1 of the left matrix and column 2 of the right matrix.

```
A = [ 1 2 ]     B = [ 0 1 ]
    [ 3 4 ]         [ 1 0 ]

A·B = [ 1·0 + 2·1   1·1 + 2·0 ]   [ 2 1 ]
      [ 3·0 + 4·1   3·1 + 4·0 ] = [ 4 3 ]

B·A = [ 0·1 + 1·3   0·2 + 1·4 ]   [ 3 4 ]
      [ 1·1 + 0·3   1·2 + 0·4 ] = [ 1 2 ]
```

A·B and B·A are different. **In matrix multiplication the order matters.** Never swap two matrices.

### Three special words

- **Identity matrix**, written I. It has 1s on the diagonal and 0s everywhere else. It changes nothing, like multiplying a number by 1.
- **Inverse**, written M⁻¹. It is the "undo" matrix. If M moves a point 3 to the right, M⁻¹ moves it 3 to the left. M⁻¹ · M = I.
- **Transpose**, written Mᵀ. It is the same matrix with rows and columns swapped: row 1 becomes column 1.

```
I = [ 1 0 ]        M = [ 1 2 ]      Mᵀ = [ 1 3 ]
    [ 0 1 ]            [ 3 4 ]           [ 2 4 ]
```

### Why games use matrices

- One matrix can hold "move it, turn it and resize it" together.
- Several steps can be multiplied into one matrix first. Then that one matrix is used on thousands of points.

### Reading the order

When you see v′ = T · R · S · v, read it **from right to left**. S touches the point first, then R, then T. The operation done first is written on the right, next to the point. This rule is in every rendering question.

(The mark ′ is read "prime". v′ means "the new v, after the change".)

**Try it.** Calculate the matrix [3 1; 0 2] times the vector (2, 5). The first row is 3 1 and the second row is 0 2.

Answer: (3·2 + 1·5, 0·2 + 2·5) = (11, 10).

---

## 8. Moving, turning, resizing

There are three basic ways to change an object. The official word for any of them is a **transformation**.

| Plain word | Official word | What it does to a point |
|---|---|---|
| Moving | **Translation** | Adds an offset to each coordinate |
| Resizing | **Scaling** | Multiplies each coordinate by a factor |
| Turning | **Rotation** | Turns the point around an axis by an angle |

### Translation (moving)

```
point (1, 2, 3), move by (5, 0, −1)   →   (1 + 5, 2 + 0, 3 − 1) = (6, 2, 2)
```

### Scaling (resizing)

```
point (1, 2, 3), scale by (2, 2, 2)   →   (2·1, 2·2, 2·3) = (2, 4, 6)
```

Scaling is measured from the origin. A point far from the origin also moves away when it is scaled up.

### Rotation (turning)

Turning around the z axis changes x and y and leaves z alone:

```
x′ = x cos θ − y sin θ
y′ = x sin θ + y cos θ
z′ = z

point (1, 0, 0), θ = 90°  (cos 90° = 0, sin 90° = 1)
x′ = 1·0 − 0·1 = 0
y′ = 1·1 + 0·0 = 1
new point = (0, 1, 0)
```

The point went from the x axis to the y axis: a quarter turn. There is one such pair of formulas for each axis (x, y and z). Lec 01 Part 9 and Lec 03 Part 2 give all three as matrices.

**The sign of the angle.** In this course's left-handed system, the lecture's matrices turn **clockwise** for a positive angle. So if a question says "clockwise by 20°", use θ = +20°. If it says "counter-clockwise by 20°", use θ = −20°. Lec 01 Part 9 explains this rule in full.

### The trick of the fourth number

Scaling and rotation are multiplications, so a 3 × 3 matrix can do them. Moving is an addition, so a 3 × 3 matrix cannot do it. The fix: write every point with a fourth number that is always 1, and use 4 × 4 matrices. The official name is **homogeneous coordinates**.

```
Move (1, 2, 3) by (5, 0, −1) with a 4 × 4 matrix:

[ 1 0 0  5 ]   [ 1 ]   [ 1·1 + 5·1    ]   [ 6 ]
[ 0 1 0  0 ] · [ 2 ] = [ 1·2 + 0·1    ] = [ 2 ]
[ 0 0 1 −1 ]   [ 3 ]   [ 1·3 + (−1)·1 ]   [ 2 ]
[ 0 0 0  1 ]   [ 1 ]   [ 1            ]   [ 1 ]
```

The 1 at the bottom of the point "picks up" the last column of the matrix, where the offset is stored. Now moving, turning and resizing are all 4 × 4 matrices, and they can be multiplied together.

### Order changes the result

```
Start with the point (1, 0, 0).

Move by (2, 0, 0), then scale by 3:     (1 + 2) × 3 = 9      →  (9, 0, 0)
Scale by 3, then move by (2, 0, 0):     (1 × 3) + 2 = 5      →  (5, 0, 0)
```

Different results. The exam always tells you the order. Unity's own order is **scale first, then rotate, then translate**. As a matrix that is T · R · S (remember: first operation on the right). It is called the **TRS matrix**.

### Local and world

An object can be the **child** of another object, like a hand on an arm. The child's position is measured from its **parent**. That is its **local** position. Its position measured from the origin of the whole scene is its **world** position. Lec 03 Part 3 shows how to get one from the other.

**Try it.** Take the point (2, 1, 0). (a) Scale it by (3, 3, 3), then move it by (1, 0, 0). (b) Move it by (1, 0, 0), then scale it by (3, 3, 3).

Answer: (a) (6, 3, 0), then (7, 3, 0). (b) (3, 1, 0), then (9, 3, 0).

---

## 9. Lerp: mixing two values

**Lerp** is short for *linear interpolation*. **Interpolation** means filling in values between two known values. Lerp does it in a straight line.

```
lerp(a, b, t) = a + t × (b − a)          the same as   (1 − t) × a + t × b
```

- a is the start value. b is the end value.
- t is a number from 0 to 1 that says how far you are from a to b.
- t = 0 gives a. t = 1 gives b. t = 0.5 gives the middle.

```
lerp(10, 20, 0.25) = 10 + 0.25 × (20 − 10) = 10 + 2.5 = 12.5
```

It works on vectors and colours too. Do each part on its own.

```
lerp( (0, 0), (4, 8), 0.75 ) = (0 + 0.75·4, 0 + 0.75·8) = (3, 6)

Mix red (1, 0, 0) and blue (0, 0, 1) with t = 0.3:
(1 − 0.3)·(1, 0, 0) + 0.3·(0, 0, 1) = (0.7, 0, 0.3)
```

**Why it matters.** Half of this course is lerp in a different costume:

| Topic | What is being mixed | Lecture |
|---|---|---|
| Key-frame animation | The pose at one moment and the pose at the next | 2 |
| Bezier curves | Points, by lerping several times | 2 |
| Blend shapes | A neutral face and a smiling face | 2 |
| Transparency (alpha blending) | The colour in front and the colour behind | 7 |
| SLERP | Two rotations, along a curve instead of a straight line | 8 |
| Value noise | Random values at grid corners | 6 |

A mix with several inputs is called a **weighted sum**. Each input has a **weight**, and the weights add up to 1. Lerp is a weighted sum with two weights, (1 − t) and t.

**Try it.** A door is closed at angle 0° and fully open at 90°. The opening animation is 40% done. What angle is the door at?

Answer: lerp(0, 90, 0.4) = 0 + 0.4 × 90 = 36°.

---

## 10. Reading maths symbols and Greek letters

You do not need to know Greek. Each letter is only a name for a number.

| Symbol | Say | What it usually means here | Example |
|---|---|---|---|
| θ | theta | An angle | cos θ |
| α | alpha | Transparency (0 = clear, 1 = solid), or an angle | α = 0.3 |
| β, φ | beta, phi | Other angles | |
| π | pi | About 3.1416; 180° in radians | |
| Δ | delta | "The change in" | Δt = time step |
| Σ | sigma | "Add all of these up" | Σ wᵢ = sum of all weights |
| √ | square root | The number that, times itself, gives this | √25 = 5 |
| x² | x squared | x times x | 3² = 9 |
| \|v\| or ‖v‖ | length of v | How long the vector is | \|(3, 4, 0)\| = 5 |
| \|x\| | absolute value of x | The number without its minus sign | \|−3\| = 3 |
| v̂ | v hat | The unit vector of v (length 1) | |
| a · b | a dot b | Dot product, gives a number | Section 5 |
| a × b | a cross b | Cross product, gives a vector | Section 6 |
| M⁻¹ | M inverse | The matrix that undoes M | Section 7 |
| Mᵀ | M transpose | Rows and columns swapped | Section 7 |
| x′ | x prime | The new x, after a change | Section 8 |
| v₀, v₁, P1 | v zero, v one | Only a name: "vertex number 0", "point 1" | |
| ≈ | is about | Rounded | π ≈ 3.14 |
| ≠ | is not equal to | | A·B ≠ B·A |
| ≤, ≥ | at most, at least | | −1 ≤ x ≤ 1 means x is between −1 and 1 |
| f(x) | f of x | A function: a rule that turns x into a result | |
| q* | q star | The conjugate of a quaternion (Lec 08) | |
| i, j, k | | The three "imaginary" units of a quaternion (Lec 08) | |

Words used in code and formulas:

| Word | Meaning | Example |
|---|---|---|
| min(a, b), max(a, b) | The smaller one, the larger one | max(0, −2) = 0 |
| clamp(x, lo, hi) | Keep x between lo and hi | clamp(1.4, 0, 1) = 1 |
| abs(x) | Drop the minus sign | abs(−3) = 3 |
| floor(x) | Round down to a whole number | floor(2.7) = 2 |
| x % n | The remainder after dividing x by n | 7 % 4 = 3 |
| pow(x, n) | x multiplied by itself n times | pow(2, 3) = 8 |

Plain-word meanings of words that the lectures use often:

| Word | Meaning |
|---|---|
| Parallel | Pointing the same way, never meeting |
| Perpendicular, orthogonal | At a right angle (90°) to each other |
| Plane | A flat sheet with no thickness that goes on forever |
| Linear | In a straight line; changing at a steady rate |
| Parameter | A value you can set to change how something behaves |
| Constant | A value that does not change |
| Interpolate | Fill in the values between known values |
| Normalise | Make a vector have length 1 |
| Heuristic | A quick, good-enough guess used to make a search faster (Lec 09) |
| Procedural | Made by an algorithm, not by hand (Lec 06) |
| Algorithm | A list of exact steps that solves a problem |

---

## 11. Reading pseudo-code

**Pseudo-code** is a way to write the steps of a program in simple, half-English lines. It does not have to follow the exact rules of any programming language. Several exam questions say "present your solution with a pseudo-code", so you must be able to read it and write it.

### The pieces

**Variable.** A named box that holds a value. The sign `=` means "put the value on the right into the box on the left".

```
speed = 5              // the box "speed" now holds 5
speed = speed + 2      // take what is in the box, add 2, put it back: now 7
```

Text after `//` is a **comment**. It is a note for the reader. The computer ignores it.

**Types.** The kind of value a box holds.

| Type | Holds | Example |
|---|---|---|
| int | A whole number | 3 |
| float | A number with decimals | 0.25 |
| bool | true or false | true |
| Vector3 | Three numbers (x, y, z) | (1, 0, 4) |

**if.** Do something only when a test is true.

```
if health <= 0:
    die()
else:
    keepPlaying()
```

Tests use `==` (is equal to), `!=` (is not equal to), `<`, `<=`, `>`, `>=`. Join tests with `and` (written `&&` in C#) and `or` (written `||`).

**for loop.** Repeat some lines, counting as you go.

```
sum = 0
for i from 1 to 4:
    sum = sum + i
```

Trace it with a small table. This is the best way to check your own pseudo-code in the exam.

| i | sum after this round |
|---|---|
| 1 | 0 + 1 = 1 |
| 2 | 1 + 2 = 3 |
| 3 | 3 + 3 = 6 |
| 4 | 6 + 4 = 10 |

**Array (list).** A row of boxes with one name. Each box has a number called its **index**. Counting starts at 0.

```
heights = [4, 7, 5]
heights[0] is 4       heights[2] is 5
```

A **2D array** is a grid: `grid[x][y]`. A 3D array is a block: `block[x][y][z]`.

**Loop inside a loop.** This visits every cell of a grid. You will see it in every terrain question.

```
for x from 0 to width − 1:
    for y from 0 to height − 1:
        grid[x][y] = 0
```

**Function.** A named set of steps. It takes inputs, called **parameters**, and can give back a result with `return`.

```
function area(width, height):
    return width × height

a = area(3, 4)         // a is now 12
```

### A course-style example

This fills a block world with rock up to a height that changes from place to place. Read the comments.

```
for x from 0 to sizeX − 1:                  // every column, left to right
    for z from 0 to sizeZ − 1:              // every column, front to back
        h = heightAt(x, z)                  // how tall the ground is here, for example 5
        for y from 0 to sizeY − 1:          // go up the column, from the bottom
            if y <= h:
                block[x][y][z] = ROCK       // at or below the ground height: solid
            else:
                block[x][y][z] = AIR        // above it: empty
```

Lec 06 has the real version from the lab, with rock, dirt and grass layers.

### How to write pseudo-code in the exam

1. Write the inputs (parameters) at the top.
2. Indent the lines inside a loop or an `if`.
3. Add a short comment that says *why* for the important lines.
4. State what your helper functions do, for example "noise(x, z) returns a value from 0 to 1".
5. After the code, explain it in two or three sentences.

**Try it.** What is `count` at the end?

```
count = 0
for i from 0 to 5:
    if i % 2 == 0:
        count = count + 1
```

Answer: i takes the values 0, 1, 2, 3, 4, 5. The test `i % 2 == 0` is true when i is even: 0, 2, 4. So count = 3.

---

## 12. 3D model words: mesh, vertex, triangle, normal, texture, shader

A 3D model in a game is a hollow shell made of flat triangles, with a picture wrapped around it.

```
      v2
      /\
     /  \            one triangle = 3 vertices
    /    \           a mesh = many triangles that share vertices
   /______\
  v0      v1
```

**The shape**

- **Vertex** means a corner point, stored as (x, y, z). The plural is *vertices*.
- **Triangle** means a flat face with three vertices. It is the basic building block.
- **Mesh** means the whole shape of a model, built from triangles.
- **Triangle list** (or *index list*) means the list that says which three vertices make each triangle, for example (0, 1, 2).
- **Winding order** means the order in which a triangle's three corners are listed: clockwise or counter-clockwise. It tells the engine which side is the front. Unity lists them clockwise.
- **Normal** means an arrow of length 1 that points straight out of a surface. Lighting uses it: a surface that faces the light is bright.
- **Voxel** means a small cube in a 3D grid. It is the 3D version of a pixel. A Minecraft block is a voxel.

**The look**

- **Texture** means an image that is wrapped onto the model.
- **UV coordinates** mean two numbers (u, v), each from 0 to 1, stored on a vertex. They say which point of the image belongs on that vertex. (0, 0) is one corner of the image and (1, 1) is the opposite corner.
- **Shader** means a small program that runs on the GPU. It works out where each vertex lands on the screen and what colour each pixel gets.
- **Material** means the look of a surface: one shader plus one set of settings for it (a colour, a texture, how shiny).
- **Light** means an object that sends light into the scene. **Camera** means the object the scene is viewed from.

**The rest of an object**

- **Transform** means the position, rotation and scale of an object.
- **Collider** means a simple invisible shape (box, sphere, capsule) used to check when objects touch.
- **Rigidbody** means the component that makes an object obey physics (gravity, pushes).
- **Skeleton** means a set of connected **bones** inside a character mesh. Moving a bone moves the nearby vertices. (Lec 02)

**The chain from numbers to picture**

```
mesh (vertices)  →  move into place  →  see it from the camera  →  flatten to 2D  →  fill pixels with colour
                    (world space)       (view space)               (projection)       (rasterization + shading)
```

This chain is the **rendering pipeline**. Lec 03 teaches every step, and its calculation is the biggest question in the exam.

**Try it.** A square is made of two triangles. How many vertices does it need if the triangles share corners? Which word describes the image that gives the square its picture? Which word describes the arrow that says which way the square faces?

Answer: 4 vertices (two of them are used by both triangles). The image is a texture. The arrow is the normal.

---

## Self-test

Do these without looking back. If one goes wrong, re-read the section in brackets.

1. A = (2, 0, 1), B = (5, 4, 1). Find the distance from A to B. (3)
2. Normalise (0, 6, 8). (3)
3. Find cos(−30°) and sin(−30°). (4)
4. a = (1, 2, 2) and b = (2, 0, 0). Find the angle between them. (5)
5. a = (0, 0, 2) and b = (3, 0, 0). Find a × b. (6)
6. Calculate the matrix [1 2; 0 1] times the vector (3, 4). (7)
7. In v′ = T · R · S · v, which operation happens first? (7, 8)
8. Why does a point get a fourth number 1? (8)
9. lerp(4, 10, 0.5) = ? (9)
10. What is the difference between a shader and a material? (12)

**Answers**

1. B − A = (3, 4, 0). Distance = √(9 + 16 + 0) = 5.
2. Length = √(0 + 36 + 64) = 10. Unit vector = (0, 0.6, 0.8).
3. cos(−30°) = 0.8660. sin(−30°) = −0.5.
4. a · b = 2. |a| = √(1 + 4 + 4) = 3. |b| = 2. cos θ = 2 ÷ (3 × 2) = 0.3333. θ = arccos(0.3333) = 70.53°.
5. x = 0·0 − 2·0 = 0. y = 2·3 − 0·0 = 6. z = 0·0 − 0·3 = 0. So a × b = (0, 6, 0).
6. (1·3 + 2·4, 0·3 + 1·4) = (11, 4).
7. S, the scaling. The operation next to the point is done first.
8. So that moving (translation) can be done by a matrix multiplication, like rotation and scaling. Then all three can be combined into one 4 × 4 matrix.
9. 4 + 0.5 × (10 − 4) = 7.
10. A shader is the program that computes position and colour. A material is one shader plus one set of values for its settings. Many materials can use the same shader.

---

## Where to go next

Go back to `0 - Start Here.md` and follow the study path. In every lecture note, read the section **"Easy lesson — read this first"** before the detailed parts.

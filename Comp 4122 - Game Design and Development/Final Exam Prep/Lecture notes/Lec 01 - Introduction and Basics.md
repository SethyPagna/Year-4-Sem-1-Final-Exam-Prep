# Lec 01 — Introduction and Basics

> **Built from:** all 109 slides of "Lecture 1 - Overview.pdf" (text and pictures), plus the 3-page "Lecture 6 - Exercise_Math Tutorial.pdf" (questions and figures).
> **Exam weight:** high for the maths half, low for the design half. Earlier papers set four 4-mark vector questions straight from slides 83–87 (component along a vector, perpendicular test, cos θ, triangle area). The 4×4 matrices on slides 78–88 are the tools for the 17–20 mark rendering calculation that appears every year. The design half feeds the MCQ section and the "name four techniques in this screenshot" question.

---

## The lecture in one minute

- A game is "an orchestra of visual, audio and storytelling". The slide diagram links four elements: Aesthetics (most visible), Mechanics, Story, Technology (least visible).
- One racing-game screenshot is taken apart into its technical parts: 3D model and textures, animation and rigging, terrain, billboard, skybox, UI, particle effect, lighting and shadow, colliders.
- "Game design is the act of deciding what a game should be." People do not have perfect imagination, so decisions are made by looking at a prototype. Game dev is a spiral (iterative) process, not a waterfall.
- Design for the human: needs (Maslow), deduction, the subconscious, association, empathy, imagination, judgement. Give the player continuous feedback (Swiffer vs dustpan).
- Verbs are the actions a player can take. Define a minimum set, then deepen it. This avoids feature creep.
- Diablo health globes: four iterations to stop potion spamming while keeping the player aggressive.
- Maths: a mesh is made of triangles, a triangle of three vertices, a vertex is a vector. Move = add a vector. Resize = multiply by a number. Rotate = multiply by a rotation matrix.
- All three become 4×4 homogeneous matrices. Order matters (T·R ≠ R·T). Unity uses L = T·R·S and rotates in the order Z, X, Y.
- Dot product gives angle, similarity and projection. Cross product gives a perpendicular vector, a triangle normal and a triangle area.
- Unity is left-handed (X right, Y up, Z forward). The lecture's rotation matrices rotate clockwise for a positive angle in a left-handed system.

| Question the exam asks | Tool from this lecture |
|---|---|
| Component of p along q | p·q / \|q\| (Part 11) |
| Find m so that two vectors are perpendicular | Set p·q = 0 and solve (Part 11) |
| cos θ between two vectors | a·b / (\|a\|\|b\|) (Part 11) |
| Area of a triangle from three points | ½ \|AB × AC\| (Part 12) |
| Has the enemy seen the player? | v̂·d̂ ≥ cos(FOV/2) (Part 11) |
| Normal of a triangle | (v1 − v0) × (v2 − v0), then normalise (Part 12) |
| Transform a vertex: scale, rotate, move | 4×4 matrices S, R, T multiplied right to left (Parts 9, 10, 13) |
| Why does the order of transformations matter? | Matrix multiplication is not commutative (Part 10) |
| Name four techniques in a screenshot | The game dev elements list (Part 2) |
| Why is game dev iterative? Give an example | Spiral model and the Diablo story (Parts 3, 7) |

---

## Words you need

| Term | Slide wording | In plain words |
|---|---|---|
| Game design | "the act of deciding what a game should be" | Making the many decisions about look, rules and feel |
| Prototype | "We make design decision based on the prototype" | A quick trial version built to test an idea |
| Throwaway prototype | "useful for gameplay" | Built fast, used to answer one question, then discarded |
| Evolutionary prototype | "useful for technical" | Kept and grown step by step into the real product |
| Waterfall | Start → Design → Implement → Post-production → End | Each stage is done once, in a fixed order |
| Spiral process | "you require iterative process to figure the game design" | Design, build, test, evaluate, then go round again |
| Verb | "verbs, which constitute operative action" | One thing the player can do (move, jump, shoot) |
| Feature creep | "introducing redundant mechanics" | Adding more and more features that the game does not need |
| Feedback | "They both provide feedback to the user" | What the game shows or plays back so the player knows what their action did |
| Mesh | "The geometry of the 3D model is called a mesh" | The shape of a 3D model, made of triangles |
| Vertex | "A triangle is formed by three vertices (or points, if you like)" | A corner point of a triangle |
| Vector | "Vector is used to represent the location of a vertex" | A list of numbers (x, y, z). It can mean a position or a direction with a length |
| Scalar | (not defined on the slides) | A single plain number, such as 0.5 |
| Translation | "move (translate) a triangle" | Moving something without turning or resizing it |
| Scaling | "change the size of a triangle (or mesh)" | Making something bigger or smaller |
| Rotation matrix | "To rotate, we need to use a rotation matrix" | A grid of sin and cos values that turns a vector about an axis |
| Transformation matrix | "can include translation, scaling, rotation or more" | One 4×4 matrix that does the whole change |
| Homogeneous form | "a homogenous form that is a 4-by-4 matrix" | Adding a fourth number (1) to each vector so translation can also be a matrix |
| Commutative | "it is often the case that AB ≠ BA" | An operation where order does not matter. Matrix multiplication is not one |
| Length | \|v\| = √(vx² + vy² + vz²) | How long the arrow is |
| Unit vector | "v̂ = v/\|v\| is the direction of the vector" | A vector of length 1. Only its direction carries information |
| Dot product | "can be used to find the 'similarity' between two vectors" | Multiply matching parts and add. The result is one number |
| Cross product | "produces c which is orthogonal to a and b" | A new vector at right angles to both inputs |
| Orthogonal | (used on slide 86) | At 90° to each other. Same as perpendicular |
| Normal | "Normal is the direction of a point on surface" | The unit vector pointing straight out of a surface |
| TRS matrix | "aggregated from translation, rotation and scale matrix" | Unity's Transform as one matrix, L = T·R·S |
| Left-handed system | "X-right, Y-up and Z-forward" (Unity) | Axes that match the thumb, index and middle finger of the left hand |
| Skybox | (slide 16 title) | The far background image wrapped around the whole scene |
| Billboard | "Different visual representation (billboard)" | A flat picture placed in the 3D world, normally turned to face the camera |
| Rigging | "Animation and rigging" | Putting a skeleton of bones inside a mesh so it can be animated |
| Collider | (slide 20 title) | An invisible simple shape used to detect collisions |
| Particle effect | (slide 18 title) | Many small sprites that together look like smoke, snow, fire |

---

## Part 1 — Course opening (slides 1–8)

Low priority. One or two facts could appear as an MCQ option.

- **Lecturer (slides 2–5):** Dr Zackary P. T. Sin. Research areas on the slide: "Computer graphics, Human-computer interaction, Virtual Reality" and "Neural rendering, graphics authoring tools, novel interfaces, novel immersive experiences". The pictures are samples of that research.
- **Slide 6:** "I3D is SIGGRAPH's specialized conference for games" (I3D = Symposium on Interactive 3D Graphics and Games).
- **Slide 7, books to read:** *The Art of Game Design: A Book of Lenses* (the design half of the course leans on it) and *Real-Time Rendering, 4th Edition* (the graphics half).
- **Slide 8, "Crying for a game?"** The slide shows the ending screen of the first Zelda game and a post from a 24-year-old who cried at the end of Breath of the Wild. It asks: "Why can a game evoke such emotion?" The next section answers: because a game combines several things at once.

---

## Part 2 — What is a game, and what is on the screen (slides 9–22)

### 2.1 The four elements (slides 9–10, 47, 57) ★

Slide 9 defines a game as **"An orchestra of visual, audio and storytelling"**. Like an orchestra, the parts must play together.

Slide 10 shows four circles. Every circle is joined to the other three. The top is labelled "More visible" and the bottom "Less visible".

```
              More visible
            +--------------+
            |  Aesthetics  |
            +--------------+
             /      |      \
 +-----------+      |      +---------+
 | Mechanics |------+------|  Story  |
 +-----------+      |      +---------+
             \      |      /
            +--------------+
            |  Technology  |
            +--------------+
              Less visible
```

The same picture returns three times, each time with one note added:

| Element | Note on the slide | Slide |
|---|---|---|
| Technology | "graphics, physics, simulation, AI" | 10 |
| Aesthetics | "emotional responses and overall psychological experiences evoked in a player" | 47 |
| Mechanics | "The rules of the game, the functional moves available to the player" | 57 |
| Story | (no note is given) | — |

What the picture says: the player sees the aesthetics first and the technology last, but all four depend on each other. Change one and the others must follow.

(extra, beyond the slides) This diagram comes from *The Art of Game Design*, where it is called the elemental tetrad. The slides do not use that name. The notes on Aesthetics and Mechanics are close to the definitions used later in the MDA framework (Game Design Process lecture, Lec 04).

Memory hook: **"A M S T" = "A Mario Story Tech"**, top to bottom is most visible to least visible.

### 2.2 Where are the game dev elements? (slides 11–21) ★

Slide 11 shows one racing game screenshot (a blue car seen from behind, snowy road, mountains, "1st 2nd 3rd" labels, a minimap). Slides 12–20 point at one technique each. The slides are pictures only, so the "what it is" column below is the explanation the pictures stand for.

| Slide | Element | What the picture shows | What it is |
|---|---|---|---|
| 12 | 3D model and textures | A red car fully coloured, the same car as a green wireframe, and a grey untextured car | The model (mesh) is the shape. The texture is an image wrapped on the shape to give colour and detail |
| 13 | Animation and rigging | A cartoon character with a skeleton inside, creatures with blue bone chains, a head going from a cube to a detailed face | Rigging puts bones inside a mesh. Moving the bones moves the mesh. That is how characters are animated |
| 14 | Terrain and scene | A grey blurry image next to a wireframe ground with hills | A heightmap: bright pixels become high ground, dark pixels low ground. The ground mesh is generated from the image |
| 15 | Different visual representation (billboard) | A flat square with a leaf picture, and grass built from a few crossed flat planes | A billboard is a flat textured quad standing in for a complex object (trees, grass, far objects). It is cheap to draw |
| 16 | Skybox | Six sky images unfolded into a cross shape, and a wireframe dome | The background. A cube (or dome) with sky images is drawn around the whole scene, so the far mountains and clouds are a picture and not real geometry |
| 17 | UI | A MOBA game screen with minimap, skill buttons and health bars (the slide title is cut off: "UI and") | User interface: 2D elements drawn on top of the 3D picture |
| 18 | Particle effect | The Unity Scene and Game views of a white puff made of many small squares | Many small sprites that are created, moved and faded by rules. Used for snow, smoke, exhaust flames |
| 19 | Lighting and shadow | A diagram with Camera, Image, View Ray, Light Source, Shadow Ray, Scene Object (source: Wikipedia), and one box scene drawn three ways, from flat colour to fully lit | Light decides how bright each surface is. A shadow ray from a surface point towards the light tells whether the point is in shadow |
| 20 | Colliders | Unity collider shapes in green outlines, a 2D game character with a red rectangle around it, spaceships wrapped in green cages | Invisible simple shapes used by the physics system to detect hits. The slide labels BoxCollider, SphereCollider, CapsuleCollider, MeshCollider, WheelCollider (3D) and CircleCollider2D, BoxCollider2D, PolygonCollider2D (2D) |
| 21 | "What else?" | The same screenshot again | An open question. See below |

"What else?" (slide 21) has no answer on the slide. Reasonable answers (extra, beyond the slides): the falling snow is a particle system, the minimap and position labels are UI, the other cars need game AI and physics, there is audio, and there is a camera that follows the car.

Memory hook for the nine elements, in slide order: **"My Rig Took Big Steps Up Past Lit Castles"** = Model and textures, Rigging and animation, Terrain, Billboard, Skybox, UI, Particles, Lighting and shadow, Colliders.

Why this matters for the exam: a past paper showed a screenshot and asked for four specific techniques and where they are used. Generic answers ("C# coding") were rejected. This list is the vocabulary for that answer. A model answer is in "How this gets examined".

### 2.3 A game is supported by many sub-systems (slide 22)

The slide shows a very large layered diagram of a game engine. Low priority, but know the idea: a game sits on many layers.

From bottom to top the layer titles are: Hardware → Drivers → OS → 3rd party SDKs → Platform independence layer → Core systems → Resources (game assets) → then the engine systems (Low-level renderer, Collision and physics, Human interface devices, Profiling and debugging, Scene graph / culling optimizations, Visual effects, Skeletal animation, Audio, Online multiplayer, Front end, Gameplay foundations) → Game-specific subsystems at the top (weapons, power-ups, vehicles, player mechanics, game cameras, AI).

A zoomed box shows the **Low-Level Renderer**: Materials and Shaders, Static and Dynamic Lighting, Cameras, Text and Fonts, Primitive Submission, Viewports and Virtual Screens, Texture and Surface Management, Debug Drawing, Graphics Device Interface.

---

## Part 3 — What is game design (slides 23–29)

### 3.1 The definition and why it needs prototypes (slide 24) ★

The slide is a chain of boxes. Read it as a short argument:

```
What is game design?
        |
"Game design is the act of deciding what a game should be"
        |
Just think of a game idea then go?
        |
You need to make many game design decisions   (e.g. tweaking the look / mechanic)
        |
Make decisions, write them down, and implement?
        |
"People do NOT have perfect imagination.
 We make design decision based on the prototype"   (i.e. spiral development model / rapid prototyping)
```

In plain words: an idea is not a design. A design is hundreds of small decisions. You cannot make them all correctly in your head, because you cannot imagine exactly how the game will feel. So you build something small, play it, and decide from what you see.

### 3.2 What skills does a game designer need? (slide 25)

"According to The Art of Game Design. All of these can help you do game design." The slide lists 19 skills in alphabetical order:

Animation, Anthropology, Architecture, Brainstorming, Business, Cinematography, Communication, Creative Writing, Economics, Engineering, History, Management, Mathematics, Music, Psychology, Public Speaking, Sound Design, Technical Writing, Visual Arts.

The point is not to memorise the list. The point is that game design is a generalist job (this returns on slide 97: "Game development is generalist in nature"). Two entries worth quoting: Mathematics, "A skilled designer must not be afraid to delve into math from time to time", and Psychology, "Your goal is to make a human being happy."

### 3.3 Prototyping (slide 26) ★

"There are many types of prototypes." The slide gives two ways to split them.

| Split | Type | Slide wording | Meaning |
|---|---|---|---|
| By what happens to it | Throwaway | "Throwaway is useful for gameplay" | Build it quickly, learn whether the gameplay is fun, then discard it |
| | Evolutionary | "evolutionary is useful for technical" | Keep it and build on it. Good for technical systems that take long to build |
| By material | Digital | "Digital gets close to final product, but takes longer development time" | Made in an engine |
| | Physical | "Physical helps you focus on the game mechanic and is fast to create" | Made from paper, cards, tokens. The photo shows a paper board with a hex grid and cards |

Memory hook: **"Throw the Game, Evolve the Tech"** (throwaway ↔ gameplay, evolutionary ↔ technical).

### 3.4 Waterfall vs spiral (slides 27–29) ★

**Slide 27: "Game dev is not waterfall process. Why? We don't have template."** A waterfall works when you already know what the product should be, like a building with a blueprint. A new game has no template to copy, so the plan cannot be fixed at the start.

**Slides 28–29: "Game dev is a spiral process. Where you require iterative process to figure the game design."**

```
WATERFALL (slide 27)                 ITERATIVE (slides 28-29)

 START                                START
   |                                    |
 Design                                 v
   |                               +- Design <------+
 Implement                         |                |
   |                               v                |
 Post-production               Implement        Evaluate ---> END
   |                               |                ^
  END                              v                |
                                Playtest -----------+
 one pass, no going back         go round until the design works
```

The right side of slides 28–29 shows the classic **spiral model**: a line spiralling outwards through four quadrants.

```
        1. Determine objectives   |   2. Identify and resolve risks
           ("Design")             |      ("Design Problem")
        --------------------------+---------------------------
        4. Plan the next          |   3. Development and Test
           iteration              |
```

- Each full turn produces a bigger prototype (Prototype 1, Prototype 2, Operational prototype).
- The distance from the centre is the cumulative cost: every turn costs more, so find the problems in the early cheap turns.
- Slide 29 adds two labels: "Design" on quadrant 1 and "Design Problem" on quadrant 2. Every turn you make a design and then discover and fix its design problems.

| | Waterfall | Spiral / iterative |
|---|---|---|
| Passes | One | Many |
| Needs | A known template | A prototype each turn |
| When problems are found | Late | Early, by playtesting |
| Fits game dev? | No: "We don't have template" | Yes |

---

## Part 4 — The human perspective (slides 30–40)

Section title: "Human Perspective. What we need to consider when designing a game." A game is played by a person, so the designer must know how people think.

### 4.1 Maslow's hierarchy of needs (slide 31) ★

Slide wording: "Game, of course, is trying to fulfill the need of humans. And the needs can be formed into a hierarchy." Boxed line: **"Game design is about needs"**.

```
                  /\
                 /  \
                /    \
               / Self-\                 SELF-FULFILLMENT NEEDS
              / Actual-\                  pursue inner talent, creativity, fulfillment
             / ization  \
            /------------\
           / Self-Esteem  \             PSYCHOLOGICAL NEEDS
          /----------------\              achievement, mastery, recognition, respect
         /  Belonging-Love  \           PSYCHOLOGICAL NEEDS
        /--------------------\            friends, family, spouse, lover
       /        Safety        \         BASIC NEEDS
      /------------------------\          security, stability, freedom from fear
     /      Physiological       \       BASIC NEEDS
    +----------------------------+        food, water, shelter, warmth
```

Five levels in three groups: the bottom two are **basic needs**, the middle two are **psychological needs**, the top one is **self-fulfillment needs**. The idea of a hierarchy is that lower needs come first.

"During game design, ask yourself:"
- "What needs my game is fulfilling?"
- "How can my game fulfill the needs better?"

Genre examples on the slide (each with a question mark, so they are suggestions):

| Genre | Need | Why (extra, beyond the slides) |
|---|---|---|
| MMORPG | Belonging-Love | Guilds, friends, playing together |
| Strategy game | Self-Esteem | Winning by skill gives mastery and achievement |
| Sandbox game | Self-Actualization | Free building is creative expression |

Memory hook, bottom to top: **"Please Stop Being So Selfish"** = Physiological, Safety, Belonging-love, Self-esteem, Self-actualization.

### 4.2 Deduction (slide 32)

The slide shows: circle, triangle, circle, triangle, circle, **?** and asks "Can you guess what comes next?" Everyone answers triangle. "Human can draw conclusion through deductive logic."

Use in design (extra, beyond the slides): players find patterns without being told. A game can teach a rule just by showing a pattern, and can surprise by breaking it.

### 4.3 Subconscious (slide 33)

An experiment to try with a friend:
1. Say the word "boast" many times.
2. Spell it out loud: "B-O-A-S-T".
3. Ask: "What do you put in a toaster?"

"The friend may answer 'toast' rather than 'bread'." The repeated sound primes the wrong answer.

Slide conclusion: "Subconsciousness play a big role in our mind. We need to be aware of the conscious and subconscious mind of the player to design game."

### 4.4 Association (slides 34–36)

- Slide 34: first shot is a child's face, second shot is a burger. "What do you think is happening?" Most people think: the child is hungry.
- Slide 35: the same face, but the second shot is a toy robot. "How about now?" Now the child seems to want the toy.
- The face did not change. The meaning came from putting two pictures next to each other.

Slide 36: "In movies, we can use a sequence of imagery to convey a message/feeling without saying it explicitly. Same as games, and we can use coloring, audio and environment to delivery feeling as well." The two pictures are a dark staircase from a horror game and a bright colourful Mario level: colour and environment set the feeling before anything happens.

### 4.5 Human characteristics: the summary list (slide 37) ★

"Let us review some of the characteristics of a human":

| Characteristic | Slide note | Covered on |
|---|---|---|
| Modeling | "We conceive reality as a model because else reality is too complicated" | slide 37 only |
| Focus | "Information processing model to discuss later" | a later lecture |
| Empathy | | slide 38 |
| Imagination | | slide 39 |
| Motivation | "Maslow's Hierarchy of Needs" | slide 31 |
| Judgement | | slide 40 |

Memory hook: **"My Friend Eats Ice-cream, Mango, Jelly"** = Modeling, Focus, Empathy, Imagination, Motivation, Judgement.

**Modeling** in plain words: nobody holds the full real world in their head. We keep a simplified model. A game is also a simplified model (a health bar stands for a whole body), and players accept it easily.

### 4.6 Empathy (slide 38)

- "Human has the ability to project ourselves to others."
- A photo of a sad-looking dog: "How do you feel about the dog on the right?" You feel something although nothing happened to you.
- A theatre exercise: Group A actors choose an emotion (happy/sad/anger) and show it with body posture and facial expression. Group B walks among them. "Actors group B when making eye contact, will make a corresponding facial expression without consciousness."
- "We can feel emotion when there is none."
- Design use: "If the players can imagine themselves in the shoe of a character, they will be able to make decisions best for that character."

### 4.7 Imagination (slide 39)

The slide shows only a sentence: **"The mailman punch me on my face yesterday"**.

- "By reading the above, we can imagine a picture of what happened without actually seeing visual information or details."
- "Imagination, here, is not about artistic imagination."
- "Imagination is useful for (1) communication (2) problem solving."
- Design question: "What information do we need to provide to the player to guide their thoughts?" The game does not need to show everything. The player fills the gaps.

### 4.8 Judgement (slide 40)

- "We don't want to be judge? No, we only hate being judge unfairly."
- "Games can actually use judgement to be 'fun'." Scores, ranks and grades are judgements.

"Think about":
1. "What judgment is given by the game?"
2. "How is the judgement communicated to the player?"
3. "Will the player feel the judgement to be unfair?"
4. "Do they care about the judgment?"
5. "Does the judgement make them want to improve?"

---

## Part 5 — The loop of interaction (slides 41–47)

### 5.1 Dustpan vs Swiffer (slides 41–42) ★

"When doing home cleaning. Which do you prefer?" The slide compares a broom with dustpan and a Swiffer Sweeper (a flat mop with a disposable cloth). "The Swiffer solved several problems."

| Dustpan (and broom): the problems | Swiffer Sweeper: the fixes |
|---|---|
| "Almost impossible to sweep in on the dust" | "More effectively capture the dust" |
| "The broom does not catch all the dust" | "No dustpan is needed" |
| "Your hands get dirty" | "Your hand should be cleaner" |
| "Transferring the dust from broom to dustpan is annoying. Same for dumping the dust to trash." | "No need for transferring dust, just dump the cloth" |

### 5.2 The two crossing buttons (slide 43)

Two pedestrian crossing buttons are shown.
- Left: a plain button with a sign ("push button, wait for walk signal"). Nothing happens when you press it. "We may see a lot of strange behavior. e.g. keep pressing the button, long press."
- Right: a button box with a "WAIT" light that turns on. "We may just simply press one with the right."

The left button gives no feedback, so the user does not know whether the press worked and keeps trying.

### 5.3 What they have in common (slide 44) ★

"What do both have in common?" (the Swiffer and the right-hand button)
- **"They both provide feedback to the user."**
- **"Especially, swiffer sweeper provide continuous feedback to the user."** You see the cloth getting dirty and the floor getting clean while you work.

The loop, drawn (extra, beyond the slides):

```
   +---------> Player acts ----------+
   |                                 v
 Player decides               Game changes state
 what to do next                     |
   ^                                 v
   +------- Feedback (see, hear, feel) <---+
```

If the feedback arrow is missing or late, the loop breaks and the player behaves strangely, like the people pressing the left button again and again.

### 5.4 The eight questions (slide 45) ★

"Thus, when designing a game, we need to consider the following":

1. "What do players **need to know** at this moment?"
2. "What do players **want to know** at this moment?"
3. "What do we **want players to feel** at this moment?"
4. "What is the feedback that gives this feeling?"
5. "What do players want to feel at this moment?"
6. "Is there opportunity for the players to create a situation to have that feeling?"
7. "Are the players given continuous feedback for their actions?"
8. "What is the goal of the player? What feedback will guide them to this goal?"

Memory hook: **2 Know, 4 Feel, 1 Continuous, 1 Goal.** Two questions about knowing (need, want), four about feeling (we want, the feedback for it, they want, their chance to create it), one about continuous feedback, one about the goal.

### 5.5 Slides 46–47

- Slide 46: "Let us listen to this gentleman" with a link to a YouTube video (a still of a man speaking, beside a Steam Winter Sale joke image). The slide has no text to learn.
- Slide 47: the four-element diagram again, now with the note on **Aesthetics**: "emotional responses and overall psychological experiences evoked in a player". Feedback is how a game produces those responses.

---

## Part 6 — Verbs (slides 48–57)

Section title: "Verbs. Finding the key actions."

### 6.1 What a verb is (slide 49) ★

- "In game design, an important concept is that you need to specify what you can do in the game."
- "We do this with verbs, which constitute operative action."
- "It is important to consider the number of verbs."

Checkers has only three verbs:
1. **Move** a checker forward
2. **Jump** an opponent's checker
3. **Move** a checker backwards (King only)

### 6.2 Resultant actions (slide 50)

"With verbs, or actions, we can imagine the resultant actions." From those three verbs, many strategies appear:

- Protect a checker from being captured by moving another checker behind it
- Force an opponent into making an unwanted jump
- Sacrifice a checker to trick his opponent
- Build a "bridge" to protect his back row
- Move a checker into the "king row" to make it a king
- ...and many others

So: few verbs (what the rules allow), many resultant actions (what the player can achieve with them). Depth comes from the second number, not the first.

### 6.3 Three ways to get depth from few verbs (slides 51–53)

| Slide | Idea | Slide wording | Example shown |
|---|---|---|---|
| 51 | Mixing with verbs | "A verb can have multiple actions (jump vs jump higher). Verbs can mixed together for new actions" | Mario's move list: jump, double and triple jump, long jump, wall jump are all built from "jump" plus "move" or "crouch" |
| 52 | Verbs acting on different object | "Just jump, attack enemy, press button, get items" | Mario, a Goomba and a P-switch: the single verb "jump" moves you, kills the enemy and presses the switch |
| 53 | One verb, several purposes (Splatoon) | "Shoot: To attack and mark territory. Swim: To 'run' and heal" | Splatoon cover art |

Splatoon is the example to remember. Two verbs, each doing double duty:

```
 Shoot ink --> attack opponents
           --> mark territory (the way to win)

 Swim      --> move fast ("run")
 in ink    --> heal
```

### 6.4 Two open questions (slides 54–55)

- Slide 54, Resident Evil: "Shoot to …?" The slide gives no answer. Possible answers (extra, beyond the slides): shoot to kill, shoot a leg to make the enemy stumble and open a melee attack, shoot objects in the environment. The point is the same as Splatoon: one verb with several uses.
- Slide 55, a Minecraft screenshot: "What the verbs here?" Possible answers (extra): break (mine) a block, place a block, move and jump, attack, craft. The two core verbs are break and place.

### 6.5 Why verbs? (slide 56) ★

**From a game design perspective:**
- "It helps us quickly define the core rules of the game"
- "By defining the verbs, it avoid feature creep (introducing redundant mechanics)"
- "We can then focus on testing how fun this 'verb' is by prototyping"

**From the players' perspective:**
- "Games should also be easy to understand (but hard to master)"
- "Verbs allow the player to easily understand what actions they can take"

**The advice:** "The best way is to define a minimum set of verbs and expand the depth of these verbs by figuring out how they mix together and with other object."

**The quote:** "Perfection is achieved, not when there is nothing more to add, but when there is nothing left to take away" (Antoine de Saint-Exupéry).

**Feature creep** in plain words: during development people keep saying "let us also add fishing, and crafting, and a card game". Each addition costs time and makes the game harder to understand. A short verb list gives a test for every new idea: does it deepen an existing verb, or is it a redundant new mechanic?

Slide 57 shows the four-element diagram with the note on **Mechanics**: "The rules of the game, the functional moves available to the player". Verbs are those functional moves.

---

## Part 7 — Quick iterations: the Diablo health globe story (slides 58–64) ★

Section title: "Quickview of Game Design Process. Quick Iterations." The example is from a GDC talk by Blizzard ("Through the Grinder: Refining Diablo").

**The design problem (slide 59):** "In the old Diablo game, players often keep drinking potions. Blizzard want to stop this behavior because else the enemy need to hit very hard." If the player can heal instantly at any time, the only way to threaten them is with huge hits. "So, they tried many solution."

| # | Idea (title on the GDC slide) | How it worked | Result | Why it failed or worked |
|---|---|---|---|---|
| 1 | Potion dilution (slide 60) | Each potion reduces the effect of further potions for 8 seconds: 100%, then 75%, 50%, 25% | "Doesn't work, the player just use more potions" | The behaviour (spamming) was not removed, only made more expensive |
| 2 | Non-combat regeneration (slide 61) | In combat: no healing. Out of combat: slow healing. Combat means a monster is trying to attack you | "Doesn't work because sensed by the enemy is not obvious to the player (poor feedback)" | The player cannot tell whether they are "in combat", so the rule feels random |
| 3 | Defensive regeneration (slide 62) | A simpler rule: if 3 seconds pass without taking damage, slowly heal back to full | "Doesn't work as the players become passive and defensive" | "At odds with the design, we want the player to be aggressive". Players run away and wait |
| 4 | Health globes (slide 63) | Monsters drop health globes at random. Picking one up heals you | "This removes potion spamming while the player will continue to be aggressive" | To heal you must kill monsters and walk into the fight to pick the globe up |

Three lessons:
1. A fix must be judged against the intended player behaviour (aggressive play), not only against the bug (potion spam). Iteration 3 fixed the bug and broke the game.
2. A rule the player cannot perceive is a bad rule (iteration 2). This is the feedback idea from Part 5.
3. Nobody could have reasoned out answer 4 at a desk. Each failed prototype showed a new design problem. Slide 64: "So, as you can see. Game dev is a spiral process", with the four iterations placed around the spiral model.

Memory hook: **"Dilute, Detect, Defend, Drop"** (dilute the potion, detect combat, defend for 3 seconds, monsters drop globes).

---

## Part 8 — Mesh, vertices and vectors (slides 65–75)

Section title: "Mesh and Vertices. The basic building blocks for graphics." From here the lecture is maths. Notation used below: a vector is written (x, y, z). In exam questions the same vector may be written xi + yj + zk, where i = (1, 0, 0), j = (0, 1, 0), k = (0, 0, 1). So 2i − 3j + k = (2, −3, 1).

### 8.1 Rendering pipeline preview (slide 66)

"How does a computer produce images? It uses a rendering pipeline that project 3D object on the 2D screen." The slide is marked "Preview". The figure reads left to right:

```
3D mesh --[Vertex processing]--> triangles in screen space --[Rasterization]--> fragments
        --[Raster operations, with texture filtering]--> fragments with colors
        --[Fragment processing]--> image output
```

Only the idea is needed here: vertices are transformed first (with the matrices of this lecture), then triangles are turned into pixels. The full pipeline is in the Rendering note.

### 8.2 Mesh and vertices (slides 67–68)

- "We use 3D model to represent a 'physical' object. The geometry of the 3D model is called a mesh. You can see it is formed by triangles." (Picture: Mario as a white triangle wireframe next to the coloured Mario.)
- "A triangle is formed by three vertices (or points, if you like). Vector is used to represent the location of a vertex. A 3D vector (x, y, z) is used for 3D environment." (Picture: a dolphin mesh, then one triangle with its three corner vectors.)

So the chain is: **model → mesh → triangles → vertices → vectors**. Everything a game does to a shape, it does to these vectors.

### 8.3 Vector addition, subtraction and scaling (slides 69–70) ★

What problem this solves: "Say that we want to move a point to a new location." Adding a vector to a point moves the point by that arrow.

The rules work part by part:

```
a + b = (ax + bx, ay + by, az + bz)
a − b = (ax − bx, ay − by, az − bz)
k·a   = (k·ax,   k·ay,   k·az)        k is a plain number (a scalar)
−a    = (−ax, −ay, −az)                same length, opposite direction
```

Slide 70 example with a = (4, 1) and b = (5, 5):

| Result | Working | Meaning |
|---|---|---|
| e = b + a | (5 + 4, 5 + 1) = **(9, 6)** | Start at b, move by a |
| f = b − a | (5 − 4, 5 − 1) = **(1, 4)** | Start at b, move by a backwards |
| d = 2a | (2·4, 2·1) = **(8, 2)** | Same direction as a, twice as long |
| c = −a | **(−4, −1)** | a flipped to point the other way |

Pictures to be able to draw:

```
 Adding (tip to tail):                 Subtracting:
 put the tail of a on the tip of b     b − a is the arrow from the tip of a to the tip of b

            a
        +------> e = b + a             tip of a  +---------->  tip of b
       /                                          \   b − a   /
    b /                                          a \         / b
     /                                              \       /
    O                                                \     /
                                                       O
```

The most used fact in game code: **the vector from point A to point B is B − A** ("target minus start"). Its length is the distance between the points.

### 8.4 Vector properties (slide 71)

The slide lists five rules. P, Q, R are vectors and a, b are numbers.

1. P + Q = Q + P (order of adding does not matter)
2. (P + Q) + R = P + (Q + R) (grouping does not matter)
3. (ab)P = a(bP)
4. a(P + Q) = aP + aQ
5. (a + b)P = aP + bP

Vector addition is commutative. Keep that in mind for Part 10, where matrix multiplication is not.

### 8.5 Translation and scaling of a triangle (slides 72–75) ★

(Slides 74–75 repeat slides 72–73.)

**Translation (move).** "If we want to move (translate) a triangle, we simply need to change the values of its vertices." Add the same vector to every vertex. The slide subtracts (2, 0, 2), which is the same as adding (−2, 0, −2):

```
v' = v − (2, 0, 2)

v0 = (8,    10.2, 15.1)  ->  (6,    10.2, 13.1)
v1 = (12.5,  0.1, 17.8)  ->  (10.5,  0.1, 15.8)
v2 = (4,    −0.2,  9.3)  ->  (2,    −0.2,  7.3)
```

**Scaling (resize).** "If we want to change the size of a triangle (or mesh), we scale the vectors." Multiply every vertex by the same number. The slide halves the triangle:

```
v' = 0.5 · v

v0 = (1.1,  7.2,  1.3)   ->  (0.55,  3.6,  0.65)
v1 = (6.05, 0,    0)     ->  (3.025, 0,    0)
v2 = (−0.3, 0,   −6.3)   ->  (−0.15, 0,   −3.15)
```

(extra, beyond the slides) Scaling is measured from the origin. A shape that is not centred on the origin also moves towards the origin when it is scaled down. A scale can also be different per axis, (sx, sy, sz): then x is multiplied by sx, y by sy, z by sz.

---

## Part 9 — Matrices and rotation (slides 76–80)

### 9.1 Matrix and matrix multiplication (slides 76–77) ★

"A matrix is formed by elements." The element a₂₃ sits in row 2, column 3 (row first, then column).

```
    [ a11  a12  a13 ]
M = [ a21  a22  a23 ]
    [ a31  a32  a33 ]
```

What problem multiplication solves: a matrix is a recipe for changing a vector. Multiplying two matrices joins two recipes into one.

**The rule:** the entry in row i, column j of A·B is (row i of A) dotted with (column j of B).

Slide example:

```
[3 1 4]   [6 4 1]   [20 14 8]
[1 2 1] · [2 2 1] = [10  8 4]
[0 0 1]   [0 0 1]   [ 0  0 1]
```

Every entry, step by step (slide 77 highlights the first one):

```
row 1: 3·6 + 1·2 + 4·0 = 20     3·4 + 1·2 + 4·0 = 14     3·1 + 1·1 + 4·1 = 8
row 2: 1·6 + 2·2 + 1·0 = 10     1·4 + 2·2 + 1·0 = 8      1·1 + 2·1 + 1·1 = 4
row 3: 0·6 + 0·2 + 1·0 = 0      0·4 + 0·2 + 1·0 = 0      0·1 + 0·1 + 1·1 = 1
```

**Matrix times vector** is the same rule with one column:

```
[20 14 8]   [2]   [20·2 + 14·1 + 8·3]   [78]
[10  8 4] · [1] = [10·2 +  8·1 + 4·3] = [40]
[ 0  0 1]   [3]   [ 0·2 +  0·1 + 1·3]   [ 3]
```

Size check: A·B only exists when A has as many columns as B has rows. A 3×3 times a 3×1 vector gives a 3×1 vector.

### 9.2 The three rotation matrices (slide 78) ★

What problem this solves: turning a vertex around an axis cannot be done by adding or by multiplying by one number. It needs a matrix of sines and cosines.

Slide wording: "To rotate, we need to use a rotation matrix. From left to right, they are for rotating **clockwise** by x, y and z axis by θ degrees in **left-handed coordinate system**."

```
     [1    0       0   ]        [ cos θ   0   sin θ]        [cos θ  −sin θ   0]
Rx = [0  cos θ  −sin θ ]   Ry = [   0     1     0  ]   Rz = [sin θ   cos θ   0]
     [0  sin θ   cos θ ]        [−sin θ   0   cos θ]        [  0       0     1]
```

How to remember them:
- The axis you rotate about keeps its value, so its row and column are 0 0 1 style (a single 1).
- The other four places hold cos, −sin, sin, cos.
- In Rx and Rz the minus sign is on the upper-right sin. In **Ry it is on the lower-left** sin. Ry is the odd one.

**Which way is positive?**

| Exam words (left-handed system, like Unity) | θ to put into the matrix |
|---|---|
| "rotate clockwise by 20°" | θ = +20° |
| "rotate anti-clockwise (counter-clockwise) by 10°" | θ = −10° |

For a negative angle use cos(−θ) = cos θ and sin(−θ) = −sin θ.

(extra, beyond the slides) "Clockwise" is judged while looking from the positive end of the axis back towards the origin. A quick physical check is the left-hand grip: point the left thumb along the positive axis, and the fingers curl in the direction of positive θ.

Useful values:

| θ | 0° | 30° | 45° | 60° | 90° |
|---|---|---|---|---|---|
| cos θ | 1 | 0.8660 | 0.7071 | 0.5 | 0 |
| sin θ | 0 | 0.5 | 0.7071 | 0.8660 | 1 |

**Slide example:** "The following rotate by y axis with −60 degrees in left-handed coordinate system."

cos(−60°) = 0.5, sin(−60°) = −0.8660, so

```
           [ 0.5     0   −0.8660]
Ry(−60°) = [ 0       1     0    ]
           [ 0.8660  0     0.5  ]

v0 = (1.1, 7.2, 1.3):
  x' = 0.5·1.1 + 0·7.2 + (−0.8660)·1.3 = 0.55 − 1.1258 = −0.576
  y' = 7.2
  z' = 0.8660·1.1 + 0·7.2 + 0.5·1.3    = 0.9526 + 0.65  = 1.603
  -> (−0.576, 7.2, 1.603)

v1 = (6.05, 0, 0)    -> (3.025, 0, 5.239)
v2 = (−0.3, 0, −6.3) -> (5.306, 0, −3.410)
```

All three match the slide. The y values do not change, because the rotation is about the y axis.

**A second quick example.** Rotate (2, 1, 0) clockwise by 90° about the z axis (θ = +90°, cos = 0, sin = 1):

```
[0 −1 0]   [2]   [0·2 − 1·1]   [−1]
[1  0 0] · [1] = [1·2 + 0·1] = [ 2]
[0  0 1]   [0]   [    0    ]   [ 0]
```

### 9.3 The right-handed remark (slide 79) ★

Slide wording: "However, typically, a **right-handed coordinate system** is used for illustrating rotation matrices. The same matrices in the previous slide are used but for rotating **anti-clockwise** by x, y and z axis by θ degrees in right-handed coordinate system."

The slide then repeats the Ry(−60°) example in a right-handed drawing and asks "What are the differences?"

Answer: the matrix is the same and the numbers are the same: (1.1, 7.2, 1.3) still becomes (−0.576, 7.2, 1.603). Only the drawing differs. In a right-handed drawing the z axis points the opposite way, so the same numbers look like a turn in the opposite direction.

| System | Positive θ in Rx, Ry, Rz turns | So θ = −60° looks like |
|---|---|---|
| Left-handed (Unity, this course) | clockwise | 60° anti-clockwise |
| Right-handed (most textbooks) | anti-clockwise | 60° clockwise |

Why this matters: textbooks and websites call these same matrices "anti-clockwise" rotations. In this course's left-handed system the same matrices are clockwise. Do not change the matrix. Change only the sign of θ according to the wording of the question.

### 9.4 Combining rotations and Unity's order (slide 80) ★

- "Of course, we can combine these rotation together."
- "Different applications may use different conventions!"
- "Unity uses the following order to rotate: **Z axis, X axis and Y axis**."

```
R = Ry · Rx · Rz
```

Why Z is written last although it happens first: vectors are columns and sit on the right. R·v = Ry·(Rx·(Rz·v)). The matrix nearest to the vector acts first. **Read a matrix product from right to left.**

The slide multiplies the three matrices out. Writing cx = cos θx, sx = sin θx and so on:

```
               [ cy·cz + sy·sx·sz     −cy·sz + sy·sx·cz     sy·cx ]
Ry · Rx · Rz = [ cx·sz                 cx·cz                −sx   ]
               [ −sy·cz + cy·sx·sz     sy·sz + cy·sx·cz     cy·cx ]
```

This does not need to be memorised. With numbers, apply the three matrices one at a time.

**Example showing that the order matters.** Take v = (1, 0, 0), θz = 90°, θx = 0°, θy = 90°.

```
Unity order (Z, then X, then Y):
  Rz(90°)·(1, 0, 0) = (0, 1, 0)       x axis turned onto the y axis
  Rx(0°)            = no change
  Ry(90°)·(0, 1, 0) = (0, 1, 0)       a vector on the y axis is not moved by Ry
  result: (0, 1, 0)

Other order (Y, then X, then Z):
  Ry(90°)·(1, 0, 0) = (0, 0, −1)
  Rx(0°)            = no change
  Rz(90°)·(0, 0, −1) = (0, 0, −1)     a vector on the z axis is not moved by Rz
  result: (0, 0, −1)
```

Same three angles, different order, different answer.

---

## Part 10 — Homogeneous 4×4 matrices and why order matters (slides 81–82)

### 10.1 Homogeneous representation (slide 81) ★

What problem this solves: scaling and rotation are matrix multiplications, but translation is an addition. A 3×3 matrix can never move the origin, because any matrix times (0, 0, 0) is (0, 0, 0). Graphics code wants one kind of operation for everything, so that many steps can be joined into one matrix.

Slide wording: "In computer graphics, we want to use matrix no matter we are doing translation, scaling or rotation. This matrix that can include translation, scaling, rotation or more is called **transformation matrix**, and it is in a homogenous form that is a **4-by-4 matrix**."

The trick: give every vector a fourth number, 1. Then the fourth column of the matrix is multiplied by that 1 and added, which is a translation.

```
    [1 0 0 tx]         [1    0       0     0]        [sx 0  0  0]
T = [0 1 0 ty]    Rx = [0  cos θ  −sin θ   0]    S = [0  sy 0  0]
    [0 0 1 tz]         [0  sin θ   cos θ   0]        [0  0  sz 0]
    [0 0 0 1 ]         [0    0       0     1]        [0  0  0  1]
```

The slide shows only Rx. The other two follow the same pattern: put the 3×3 matrix in the top-left corner and 0 0 0 1 around it.

```
     [ cos θ   0   sin θ   0]         [cos θ  −sin θ   0   0]
Ry = [   0     1     0     0]    Rz = [sin θ   cos θ   0   0]
     [−sin θ   0   cos θ   0]         [  0       0     1   0]
     [   0     0     0     1]         [  0       0     0   1]
```

"To use these matrices, we also use the homogenous form of vectors." The slide redoes the translation by (−2, 0, −2) from slide 72 (it says "page 34", an old page number):

```
[1 0 0 −2]   [ 8  ]   [8 + (−2)·1   ]   [ 6  ]
[0 1 0  0] · [10.2] = [10.2 + 0·1   ] = [10.2]
[0 0 1 −2]   [15.1]   [15.1 + (−2)·1]   [13.1]
[0 0 0  1]   [ 1  ]   [1            ]   [ 1  ]
```

What each matrix does to (x, y, z, 1):
- T gives (x + tx, y + ty, z + tz, 1)
- S gives (sx·x, sy·y, sz·z, 1)
- R gives the rotated vector with the 1 unchanged

(extra, beyond the slides) A position has fourth number 1. A pure direction (such as a normal) has fourth number 0, so translation does not affect it.

### 10.2 Matrix multiplication is not commutative (slide 82) ★

Slide wording: "Matric multiplication is not commutative. Meaning that it is often the case that AB ≠ BA." Then the question: **"Can we visualize why most cases T·Rx ≠ Rx·T?"**

**The answer in words.** A rotation matrix always turns things around an axis through the **origin**.
- T·Rx means rotate first, then move. The point turns about the origin and is then carried away by the translation, unchanged.
- Rx·T means move first, then rotate. The point is now far from the origin, so the rotation swings it around the origin on a big arc. The translation itself has been rotated.

**The answer in numbers.** Take θ = 90°, a move of (0, 2, 0), and the point v = (0, 1, 0).

```
           [1 0  0 0]               [1 0 0 0]
Rx(90°) =  [0 0 −1 0]   T(0,2,0) =  [0 1 0 2]
           [0 1  0 0]               [0 0 1 0]
           [0 0  0 1]               [0 0 0 1]

         [1 0  0 0]                 [1 0  0 0]
T·Rx =   [0 0 −1 2]       Rx·T =    [0 0 −1 0]
         [0 1  0 0]                 [0 1  0 2]
         [0 0  0 1]                 [0 0  0 1]
```

The two products differ in the last column: (0, 2, 0) against (0, 0, 2). In general T·R keeps the translation t as it is, while R·T has R·t in the last column.

```
T·Rx·v  (rotate, then move):   Rx·(0, 1, 0) = (0, 0, 1)    then + (0, 2, 0) = (0, 2, 1)
Rx·T·v  (move, then rotate):   (0, 1, 0) + (0, 2, 0) = (0, 3, 0)    then Rx gives (0, 0, 3)
```

**The picture** (looking along the x axis, y to the right, z up):

```
 T·Rx : rotate, then move              Rx·T : move, then rotate

 z                                     z
 3 |                                   3 *  end (y 0, z 3)
 2 |                                   2 |  .
 1 *=========> * end (y 2, z 1)        1 |     .    step 2: swing 90°
   .  step 2: move +2 in y               |       .    about the origin
 0 +--*-----------> y                  0 +--*=====>*--------> y
      start (y 1, z 0)                      start  step 1: move +2 in y (to y 3)
   step 1: turn 90° about the origin
           (y 1 goes up to z 1)
```

The two orders give the same result only in special cases, for example when the angle is 0 or when the move is along the rotation axis (a move along x is not changed by Rx). That is why the slide says "most cases".

---

## Part 11 — Length, unit vector and dot product (slides 83–85)

### 11.1 Length and unit vector (slide 83) ★

What problem this solves: a vector mixes two things, how far and which way. Length takes out the "how far". The unit vector takes out the "which way".

```
Length:       |v| = √(vx² + vy² + vz²)
Unit vector:  v̂ = v / |v|            "is the direction of the vector"
```

Slide example, v = (5, 4, 7.5):

```
|v| = √(5² + 4² + 7.5²) = √(25 + 16 + 56.25) = √97.25 = 9.862
v̂  = (5/9.862, 4/9.862, 7.5/9.862) = (0.507, 0.406, 0.761)
```

A unit vector always has length 1. Turning a vector into its unit vector is called normalising. The distance between two points A and B is |B − A|.

### 11.2 Dot product: two formulas for one number (slide 84) ★

What problem this solves: "Dot product can be used to find the 'similarity' between two vectors." It tells how much two vectors point the same way, and from that the angle between them.

```
Formula 1 (from the parts):   a·b = ax·bx + ay·by + az·bz
Formula 2 (from geometry):    a·b = |a| |b| cos θ          θ = angle between a and b
```

The result is a single number, not a vector. Put the two formulas together and the angle drops out:

```
cos θ = a·b / (|a| |b|)
```

Slide example, a = (5, 5, 1) and b = (4, 1, −1):

```
a·b  = 5·4 + 5·1 + 1·(−1) = 20 + 5 − 1 = 24
|a|  = √(25 + 25 + 1) = √51 = 7.141
|b|  = √(16 + 1 + 1)  = √18 = 4.243
cos θ = 24 / (7.141 × 4.243) = 24 / 30.299 = 0.792
θ    = 37.6°
```

Slide check: the slide prints 24 / (4√51) = 0.840. That uses 4 for |b|, but |b| = √18 = 4.243. The correct value is 0.792. Trust the formula, not that printed number.

"So, if we use the unit vector for dot product": for two unit vectors the lengths are 1, so **â·b̂ = cos θ** directly.

### 11.3 The three cases the slide asks about (slide 85) ★

"What are the dot product for the following cases?" Three small drawings of unit vectors â and b̂:

```
 Case 1: opposite            Case 2: at a right angle       Case 3: same direction

        ^ â                     ^ â                              ^ â    ^ b̂
       /                       /                                /      /
      /                       +                                /      /
     /                         \
    v b̂                         v b̂

 θ = 180°                    θ = 90°                         θ = 0°
 â·b̂ = cos 180° = −1         â·b̂ = cos 90° = 0               â·b̂ = cos 0° = 1
```

For vectors of any length, the sign alone is useful:

| Dot product | Angle | Meaning |
|---|---|---|
| positive | less than 90° | pointing roughly the same way |
| zero | exactly 90° | perpendicular |
| negative | more than 90° | pointing roughly opposite ways |

### 11.4 Perpendicular test ★

Two non-zero vectors are perpendicular exactly when **a·b = 0** (because cos 90° = 0).

Example: are (2, 1, −3) and (3, 0, 2) perpendicular? 2·3 + 1·0 + (−3)·2 = 6 + 0 − 6 = 0. Yes.

When a vector contains an unknown m, write the dot product, set it to 0 and solve for m. Worked answers are in "How this gets examined".

### 11.5 Component (projection) of one vector along another ★

What problem this solves: "how much of a goes in the direction of b?" For example, how fast a car moves along the road when its velocity points slightly sideways.

```
              a
             /|
            / |
           /  |
          / θ |
         O----+-----------> b
         |<-->|
          this length is the component of a along b
```

From the right-angled triangle the length is |a| cos θ. Using formula 2, |a| cos θ = a·b / |b|.

```
Scalar component of a along b:   comp = a·b / |b| = a·b̂          (a number, can be negative)
Vector projection of a onto b:   proj = (a·b / |b|²) · b          (a vector along b)
```

The vector projection is the scalar component multiplied by the unit vector b̂. Divide by |b| once for the number, by |b|² for the vector.

Example with the slide's vectors, a = (5, 5, 1), b = (4, 1, −1):

```
a·b = 24,   |b|² = 18,   |b| = 4.243
comp = 24 / 4.243 = 5.657
proj = (24/18)·(4, 1, −1) = 1.3333·(4, 1, −1) = (5.333, 1.333, −1.333)
```

Note the order of the words. "The component of a along b" divides by the length of **b**, the vector after the word "along".

### 11.6 "How to check if the enemy has discovered the player?" (slide 85) ★

The slide draws a player standing at position **a**, an enemy standing at position **b**, and the enemy's facing direction **v̂** with dotted lines for the edges of its cone of vision. It gives no answer. The answer uses everything in this Part.

```
                       . '
                  . '          * player (position a)
             . '        θ  .  '
 enemy  E ------------------------>  v̂  (the way the enemy faces)
 (position b)  ' .
                    ' .               each dotted edge is FOV/2 away from v̂
                         ' .
```

Steps:
1. Vector from enemy to player: d = a − b (target minus start).
2. Normalise it: d̂ = d / |d|.
3. Dot it with the facing direction: v̂·d̂ = cos θ, where θ is the angle between "where the enemy looks" and "where the player is".
4. The player is inside the cone when θ ≤ FOV/2, which is the same as **v̂·d̂ ≥ cos(FOV/2)**. (cos gets smaller as the angle gets bigger, so the inequality flips. No arccos is needed.)
5. (extra, beyond the slides) Also require |d| ≤ view distance, and cast a ray from the enemy to the player to make sure no wall is in between.

Worked example. Enemy at b = (2, 0, 3) facing v̂ = (0, 0, 1). Field of view 90°, so the half angle is 45° and cos 45° = 0.7071.

```
Player 1 at a = (5, 0, 7):
  d  = (5 − 2, 0 − 0, 7 − 3) = (3, 0, 4)       |d| = √(9 + 16) = 5
  d̂  = (0.6, 0, 0.8)
  v̂·d̂ = 0·0.6 + 0·0 + 1·0.8 = 0.8             0.8 ≥ 0.7071  ->  SEEN   (θ = 36.9°)

Player 2 at a = (8, 0, 5):
  d  = (6, 0, 2)       |d| = √40 = 6.325
  d̂  = (0.949, 0, 0.316)
  v̂·d̂ = 0.316                                  0.316 < 0.7071  ->  NOT SEEN   (θ = 71.6°)
```

Pseudo-code:

```
function EnemySeesPlayer(enemyPos, enemyForward, playerPos, fovDegrees, viewDistance):
    d = playerPos − enemyPos
    if length(d) > viewDistance: return false
    cosAngle = dot(enemyForward, d / length(d))       // enemyForward must be a unit vector
    return cosAngle >= cos(fovDegrees / 2)
```

A player directly behind the enemy gives v̂·d̂ = −1, the smallest possible value, so it is never seen.

---

## Part 12 — Cross product and the normal of a triangle (slides 86–87)

### 12.1 Cross product (slide 86) ★

What problem this solves: given two directions, find the direction that is at right angles to both. Slide wording: "The cross product is the following, it produces c which is orthogonal to a and b."

```
                  [ ay·bz − az·by ]
c = a × b    c =  [ az·bx − ax·bz ]
                  [ ax·by − ay·bx ]
```

The result is a vector (the dot product gave a number).

How to remember the formula: the rows go **yz, zx, xy**. The x row uses only y and z, the y row uses z and x, the z row uses x and y. Each row is (first·second) − (second·first).

Worked example, a = (1, 2, 0), b = (0, 1, 3):

```
x: ay·bz − az·by = 2·3 − 0·1 = 6
y: az·bx − ax·bz = 0·0 − 1·3 = −3
z: ax·by − ay·bx = 1·1 − 2·0 = 1
a × b = (6, −3, 1)

Check that it is perpendicular to both:
(6, −3, 1)·(1, 2, 0) = 6 − 6 + 0 = 0
(6, −3, 1)·(0, 1, 3) = 0 − 3 + 3 = 0
```

Always do this check in an exam. It takes ten seconds and catches sign errors.

**Length.** "Note that a × b = |a||b| sin(θ) ĉ", where ĉ is the unit vector perpendicular to both. So

```
|a × b| = |a| |b| sin θ
```

Compare: the dot product uses cos θ and is largest when the vectors are parallel. The cross product uses sin θ, is largest when they are perpendicular, and is the zero vector when they are parallel.

**Order matters.** The slide figure labels the two opposite arrows "a×b" and "b×a = −a×b". Swapping the inputs flips the result: **b × a = −(a × b)**.

**Direction and the left-hand rule.** "Note that here we are using **left-hand rule** for the figure, like Unity and Unreal." The formula is the same in every coordinate system. The hand only tells you which way the result points when you draw it. In a left-handed system use the left hand: curl the fingers from a towards b, and the thumb points along a × b. Check with the axes: (1, 0, 0) × (0, 1, 0) = (0, 0, 1), so x × y = z. In Unity that is right × up = forward.

### 12.2 Normal of a triangle (slide 87) ★

- "Normal is the direction of a point on surface."
- "Hence, a triangle's normal is a triangle's direction."
- The picture of a faceted ball with short cyan lines sticking out of every face shows one normal per triangle.

The slide then asks: **"How to calculate the normal of this triangle n̂?"** with v0 = (1.1, 7.2, 1.3), v1 = (6.05, 0, 0), v2 = (−0.3, 0, −6.3). The answer is not on the slide. Method:

1. Make two edge vectors from the same corner: e1 = v1 − v0, e2 = v2 − v0.
2. Cross them: n = e1 × e2. This is perpendicular to both edges, so perpendicular to the triangle.
3. Normalise: n̂ = n / |n|.

```
e1 = v1 − v0 = (6.05 − 1.1, 0 − 7.2, 0 − 1.3)    = (4.95, −7.2, −1.3)
e2 = v2 − v0 = (−0.3 − 1.1, 0 − 7.2, −6.3 − 1.3) = (−1.4, −7.2, −7.6)

n = e1 × e2
x: (−7.2)(−7.6) − (−1.3)(−7.2) = 54.72 − 9.36   = 45.36
y: (−1.3)(−1.4) − (4.95)(−7.6) = 1.82 + 37.62   = 39.44
z: (4.95)(−7.2) − (−7.2)(−1.4) = −35.64 − 10.08 = −45.72
n = (45.36, 39.44, −45.72)

|n| = √(45.36² + 39.44² + 45.72²) = √5703.36 = 75.52
n̂  = (45.36, 39.44, −45.72) / 75.52 = (0.601, 0.522, −0.605)
```

Crossing in the other order (e2 × e1) gives the opposite vector, which is the normal of the back side. (extra, beyond the slides) In Unity, when the vertices v0, v1, v2 are listed clockwise as seen from the front, (v1 − v0) × (v2 − v0) points out of the front face. Normals are what lighting uses, so a wrong normal gives wrong lighting.

### 12.3 Area of a triangle from the cross product ★

(The slides give |a × b| = |a||b| sin θ. The area use below follows from it and has been examined.)

```
           C . . . . . . . .
          / \             .
     AC  /   \           .      parallelogram area = base × height
        /  h  \         .                          = |AB| × |AC| sin θ
       /   |   \       .                           = |AB × AC|
      / θ  |    \     .
     A-----+-----B . .          triangle ABC is half of the parallelogram
```

```
Area of triangle ABC = ½ |AB × AC|        with AB = B − A and AC = C − A
```

For the slide 87 triangle the area is ½ × 75.52 = 37.76.

**2D shortcut.** For points in the plane, treat them as 3D points with z = 0. Then the cross product has only a z part:

```
AB × AC = (0, 0, ABx·ACy − ABy·ACx)
Area = ½ |ABx·ACy − ABy·ACx|
```

Small check: A = (0, 0), B = (2, 0), C = (1, 3). AB = (2, 0), AC = (1, 3). Area = ½ |2·3 − 0·1| = 3. (Base 2, height 3, ½·2·3 = 3. Correct.)

---

## Part 13 — The TRS matrix and handedness (slides 88–89)

### 13.1 TRS matrix (slide 88) ★

"Recall the Transform component in Unity? What is the order of transformation? It is using a TRS matrix, it is aggregated from translation, rotation and scale matrix."

```
L = T · R · S
```

Read right to left: a vertex is **scaled first, then rotated, then translated**. This order is the sensible one. The mesh is resized and turned while it still sits at its own origin, and only then carried to its place in the world. (If it were moved first, the rotation would swing it around the world origin, as in Part 10.)

R is the combined rotation of Part 9, R = Ry·Rx·Rz. Multiplying out gives this pattern:

```
            [ sx·r11   sy·r12   sz·r13   tx ]
L = T·R·S = [ sx·r21   sy·r22   sz·r23   ty ]        r11 ... r33 are the entries of R
            [ sx·r31   sy·r32   sz·r33   tz ]
            [   0        0        0      1  ]
```

Column 1 of R is multiplied by sx, column 2 by sy, column 3 by sz, and the translation fills the fourth column.

Slide check: the long expanded matrix printed on slide 88 has slips. Its rotation block has the opposite sign on every sin θz term compared with slide 80, and the scale factors are printed as "s_x" on one entry only and as "x_y", "x_z" on two others. Use R from slide 80 with the pattern above. In a calculation question, multiply the numeric matrices one at a time.

**Worked example.** Transform: scale (2, 2, 2), rotation 90° clockwise about y, position (1, 0, 3). Vertex (1, 0, 0).

```
           [ 0 0 1 0]
Ry(90°) =  [ 0 1 0 0]
           [−1 0 0 0]
           [ 0 0 0 1]

Step by step:
  S: (1, 0, 0)  -> (2, 0, 0)
  R: (2, 0, 0)  -> (0·2 + 1·0, 0, −1·2 + 0·0) = (0, 0, −2)
  T: (0, 0, −2) -> (0 + 1, 0 + 0, −2 + 3) = (1, 0, 1)

As one matrix:
              [ 0 0 2 1]
L = T·R·S  =  [ 0 2 0 0]        L·(1, 0, 0, 1) = (0·1 + 1, 0, −2·1 + 3, 1) = (1, 0, 1, 1)
              [−2 0 0 3]
              [ 0 0 0 1]
```

Both ways give (1, 0, 1). With the wrong order S·R·T the same vertex lands on (6, 0, −4).

**When a question states its own order, follow the question.** TRS is what Unity's Transform does. An exam question may say "rotate, then scale, then move" (the tutorial's Q5 does). Then the matrix is M = T·S·R: the first operation is written nearest the vector.

### 13.2 Left-handed vs right-handed systems (slide 89) ★

"In Unity, we are accustomed to the idea that a coordinate system is X-right, Y-up and Z-forward. This is just one convention, there are others."

```
 Left-handed (Unity)                Right-handed

      Y                                  Y
      |    Z  (away from you,            |
      |   /    into the screen)          |
      |  /                               |
      | /                                |
      +---------- X                      +---------- X
                                        /
                                       /
                                      Z  (towards you, out of the screen)
```

Hand check (the slide shows two hands): thumb = X, index finger = Y, middle finger = Z. With X to the right and Y up, the left hand's middle finger points away from you and the right hand's points towards you.

The slide's chart sorts tools by handedness and by which axis is up:

| | Y-up | Z-up |
|---|---|---|
| **Right-handed** | Godot, Maya, Houdini, Substance Painter, Marmoset Toolbag, Modo | CryEngine, Source, Blender, 3ds Max, AutoCAD, SketchUp |
| **Left-handed** | Unity, LightWave, Cinema 4D, ZBrush | Unreal Engine |

Facts worth holding: **Unity = left-handed, Y-up. Unreal = left-handed, Z-up. Blender = right-handed, Z-up. Godot and Maya = right-handed, Y-up.**

What changes with handedness, and what does not:

| Changes | Does not change |
|---|---|
| Which way +z points in a drawing | The dot product formula |
| Whether positive θ looks clockwise or anti-clockwise (Part 9.3) | The cross product formula |
| Which hand shows the direction of a × b (Part 12.1) | The rotation, translation and scale matrices |

---

## Part 14 — Software, AI tools, team sizes, marking scheme, teaching plan (slides 90–109)

Low priority. MCQ-level facts only.

### 14.1 Software (slides 90–92)

Slide 90 shows the editors of **Blender, Unity and Unreal** with their axis gizmos (each uses a different axis convention, see Part 13.2). Section title on slide 91: "Software. Unity and Unreal, maybe Blender."

Slide 92, "Software / Service", by job:

| Job | Tools on the slide |
|---|---|
| 3D Modeling | Blender, 3DS Max |
| Animation | Blender, Maya |
| 2D Art Assets | Photoshop |
| UI | Illustrator, Project Noun |
| Game Development | Unreal, Godot, Unity |
| Audio | FL Studio, Epidemic Sound |
| Monetization / Player Support | (heading only, no tool listed) |

### 14.2 AI tools (slides 93–94)

Slide 93 repeats the layout with AI tools: **Meshy** for 3D modeling and animation, **MCP** under game development, **ElevenLabs** (with Epidemic Sound) under audio. Photoshop and Illustrator stay under 2D art and UI.

Slide 94, the three lines to remember:
- "AI tools can speed up game development"
- "Use but DO NOT rely"
- "Very easy to do something. **Very difficult to do something well**"

### 14.3 Unity and the labs (slides 95–96)

- "You can download Unity now (Note, we will be using international version of Unity)". Tutorials: learn.unity.com.
- "We will develop a simple RPG and Minecraft prototype (among others)!"

### 14.4 Why generalist? Team sizes (slides 97–102)

Section title: "Why generalist? Game development is generalist in nature."

| Game | Team size on the slide | Point |
|---|---|---|
| Expedition 33 | "Developers: 32 + Dog" | The Steam chart beside it shows an all-time peak of 145,063 players |
| Assassin's Creed Shadows | "Developers: ~1000 (reported)" | All-time peak of 64,825 players on the chart beside it |
| Endless Space 1 | about 10 people | "We can develop a game with a small team as well" |
| Prison Architect | 2 people | |
| Dust: An Elysian Tail | 1 person | |
| Concord | "Budget: USD 400 million. Revenue: 0 (the unit does not matter)" | Slide title: "Bigger team is not better" |

The argument: a small team of generalists can beat a huge team, and a huge budget does not guarantee anything. In a small team every person must cover several of the skills from slide 25.

### 14.5 Marking scheme (slide 104)

| Part | Weight | Details |
|---|---|---|
| Project | 45% | Present a game idea (a few weeks in, each group presents to the lecturer), develop the game, present the game (the lecturer plays it), make a video trailer |
| Mid-term programming exam | 10% | In Unity/Godot. "You will be making a mini-game. You can try the exam multiple times" |
| Exam | 45% | |
| Bonus | TBC | "Possibly, some bonus mark for extra work" |

Slides 105–106 show past projects: Tales of XALIA, The Truly Untitled Shepherd Game, Bouncing Turtle, Rubik's Cube Nightmare.

### 14.6 Teaching plan (slide 107)

"TBC, but the following is the plan."

| Week | Content | Deadline |
|---|---|---|
| 1 | Intro + Basic | |
| 2 | Animation | |
| 3 | Rendering | |
| 4 | Game Design Process | |
| 5 | Public Holiday | |
| 6 | Game Design Theory | Idea Presentation |
| 7 | Procedure Content Generation | |
| 8 | Shader | |
| 9 | Game AI | Programming Mid-term |
| 10 | Rotation | |
| 11 | Game Physics | |
| 12 | Ray Tracing | |
| 13 | Project Presentation | |
| 14 | Project Presentation | Project Submission |

Slides 108–109 are the closing slides ("Thank you").

---

## Part 15 — The maths tutorial, solved (Lecture 6 exercise sheet)

Five questions. Q1 to Q4 use only this lecture. Each solution is written the way it should appear in an answer book.

### Q1. Angle between thigh and calf ★

**Question.** A humanoid character lies on the floor. Its thigh and calf are both 50 cm. The leg moves in the XY plane as in the figure. Calculate the angle between thigh and calf.

**The figure.** One end of the leg is at the origin. The other end (drawn with a shoe) is at (50, 20). The two segments meet at the knee, which is above the line joining the two ends. (The sheet labels the segment at the origin "Calf" and the segment at the shoe "Thigh". Both are 50 cm, so the labels do not change the answer.)

```
 y
 ^
 |          K  (knee)
 |         / \
 |   50   /   \   50
 |       /  θ  \
 |      /       \
 |     /         * F = (50, 20)
 |    /
 O---+---------------------> x
 (0, 0)
```

**Idea.** The two ends and the knee form a triangle with sides 50, 50 and |OF|. The angle wanted is the one at K. Let a = O − K and b = F − K be the two leg vectors drawn from the knee. Then F − O = b − a, and

```
|b − a|² = (b − a)·(b − a) = |a|² + |b|² − 2 a·b
```

so the dot product a·b can be found from three lengths, without knowing where the knee is.

**Steps.**

```
|OF|² = 50² + 20² = 2500 + 400 = 2900          (|OF| = 53.85 cm)

2900 = 50² + 50² − 2 a·b
a·b  = (2500 + 2500 − 2900) / 2 = 1050

cos θ = a·b / (|a||b|) = 1050 / (50 × 50) = 0.42
θ = arccos(0.42) = 65.17°
```

**Answer: the angle between the thigh and the calf is about 65.2°.**

Check by finding the knee: the knee is 50 from both ends, which puts it at K = (9.353, 49.117). Then a = (−9.353, −49.117), b = (40.647, −29.117), a·b = −380.2 + 1430.2 = 1050. Same result.

(extra) This is the calculation behind two-bone inverse kinematics: given where the foot must be, find the knee angle.

### Q2. Find −a, c and d from the figure

**Question.** a = (2.5, 2), b = (3, 1). Find and calculate −a, c and d. "Note the direction of the vector with the arrowhead."

**The figure.** a and b both start at the origin. A second copy of b starts at the tip of a, so it ends at a + b. Three blue vectors:
- −a starts at the origin and points down-left.
- d starts at the tip of a and has its arrowhead at the tip of b.
- c is the diagonal between the origin and the tip of a + b, **with its arrowhead at the origin**.

```
        y
        ^
        |                              * tip of a + b = (5.5, 3)
        |                         .  '
        |             * tip of a = (2.5, 2)
        |           /   \    .  '          c lies on the dotted diagonal
        |         /   .  \ d               and its arrowhead is at O
        |    a  /  .  '   v
        |     / .  '      * tip of b = (3, 1)
        |   /.'
 -------O--------------------------------> x
      / |
    /   |
  v   −a ends at (−2.5, −2)
```

**Steps.**

```
−a = (−2.5, −2)

d = (tip of b) − (tip of a) = b − a = (3 − 2.5, 1 − 2) = (0.5, −1)

c goes from the tip of a + b back to the origin:
a + b = (5.5, 3)
c = (0, 0) − (5.5, 3) = −(a + b) = (−5.5, −3)
```

**Answer: −a = (−2.5, −2), c = (−5.5, −3), d = (0.5, −1).**

The trap is c. The diagonal of the parallelogram is a + b, but the arrowhead is at the origin end, so c is the negative of that. Always use "head minus tail".

### Q3. Find c, the projection of a onto b ★

**Question.** a = (3.5, 4), b = (7, 2). Find and calculate c.

**The figure.** a and b start from the same point. A line drops from the tip of a onto b and meets it at a right angle. c is the blue vector from the common start to the foot of that line. So c is the vector projection of a onto b (Part 11.5).

```
                 * tip of a
                /|
            a  / |   this line meets b at a right angle
              /  |
             /   |
            O----+------------------------> b
            |--->|
              c
```

**Steps.**

```
a·b  = 3.5·7 + 4·2 = 24.5 + 8 = 32.5
|b|² = 7² + 2² = 53

c = (a·b / |b|²)·b = (32.5 / 53)·(7, 2) = 0.6132·(7, 2) = (4.292, 1.226)

Length of c = a·b / |b| = 32.5 / √53 = 32.5 / 7.280 = 4.464
```

**Answer: c = (4.292, 1.226), with length 4.464.**

Check: a − c = (−0.792, 2.774) should be perpendicular to b. (−0.792)(7) + (2.774)(2) = −5.55 + 5.55 = 0. Correct.

### Q4. Will the ray bounce off the triangle shield? ★

**Question.** A ray bounces off the shield only if the angle between the ray and the shield's **surface** is less than 15°. Otherwise it damages the shield. The ray direction is r̂ = (1/√3, 1/√3, 1/√3). The shield is the triangle a = (1, 1, 1), b = (2, 4, 1.5), c = (4, 1.5, 1.25). Does the ray bounce off? The shield works on both sides.

**Logic.** The dot product gives the angle between the ray and the **normal** of the triangle, not the surface. The surface angle is 90° minus that. "Works on both sides" means the sign of the normal does not matter, so take the absolute value of the dot product.

```
              n̂
              ^
              |  φ  /  ray
              |    /
              |   /   α = 90° − φ
   -----------+--/------------  shield surface
```

**Steps.**

```
1. Two edges of the triangle
   ab = b − a = (2 − 1, 4 − 1, 1.5 − 1)      = (1, 3, 0.5)
   ac = c − a = (4 − 1, 1.5 − 1, 1.25 − 1)   = (3, 0.5, 0.25)

2. Normal n = ab × ac
   x: 3·0.25 − 0.5·0.5 = 0.75 − 0.25 = 0.5
   y: 0.5·3 − 1·0.25   = 1.5 − 0.25  = 1.25
   z: 1·0.5 − 3·3      = 0.5 − 9     = −8.5
   n = (0.5, 1.25, −8.5)
   |n| = √(0.25 + 1.5625 + 72.25) = √74.0625 = 8.606

3. Cosine of the angle between the ray and the normal
   r̂·n = (0.5 + 1.25 − 8.5) / √3 = −6.75 / 1.7321 = −3.897
   cos φ = |r̂·n| / |n| = 3.897 / 8.606 = 0.4528        (r̂ already has length 1)
   φ = arccos(0.4528) = 63.07°

4. Angle between the ray and the surface
   α = 90° − 63.07° = 26.93°
```

**Answer: 26.93° is not less than 15°, so the ray does not bounce off. It damages the shield.**

Shortcut without arccos: α < 15° is the same as |r̂·n̂| < sin 15° = 0.2588. Here |r̂·n̂| = 0.4528, which is larger, so no bounce.

### Q5. Full transformation to pixel coordinates

Q5 transforms v = (1, 2, 7) by rotation, scale and move, then through a rotated and moved camera to world space, view space, clip space, NDC and pixel coordinates on a 1600 × 900 screen. It is the standard rendering pipeline calculation and is solved in full in the Rendering note (Lec 03). What this lecture contributes to it: the 4×4 matrices T, R, S, the sign of θ for "clockwise" and "anti-clockwise", and the right-to-left order of multiplication (here M = T·S·R because the question says rotate, then scale, then move).

---

## How this gets examined

### A. The four vector short questions (4 marks each, earlier papers) ★

Layout that earns the marks: write the vectors as numbers, write the formula, substitute, give a final line.

**(i) Find the component of p = 2i + 3j along q = i + j.**

```
p = (2, 3),  q = (1, 1)

p·q = 2·1 + 3·1 = 5
|q| = √(1² + 1²) = √2

Component of p along q = p·q / |q| = 5 / √2 = 3.536
```

Final line: the component of p along q is 5/√2 ≈ 3.54. As a vector along q it is (p·q / |q|²)·q = (5/2)(i + j) = 2.5i + 2.5j.

**(ii) p = i + 2m j + m k and q = 4i − 2j + m k are perpendicular. Find m.**

```
Perpendicular means p·q = 0.

p·q = (1)(4) + (2m)(−2) + (m)(m) = 4 − 4m + m²

m² − 4m + 4 = 0
(m − 2)² = 0
m = 2
```

Check: p = (1, 4, 2), q = (4, −2, 2), p·q = 4 − 8 + 4 = 0. Final line: m = 2.

**(iii) a = 2i − 3j + k and b = 3i + j − 2k. Find cos θ, where θ is the angle between them.**

```
a·b = (2)(3) + (−3)(1) + (1)(−2) = 6 − 3 − 2 = 1
|a| = √(2² + (−3)² + 1²) = √14
|b| = √(3² + 1² + (−2)²) = √14

cos θ = a·b / (|a||b|) = 1 / (√14 · √14) = 1/14 = 0.0714
```

Final line: cos θ = 1/14 ≈ 0.071 (θ ≈ 85.9°, almost a right angle).

**(iv) Find the area of the triangle with vertices (−2, 2), (1, 5), (6, −1).**

```
A = (−2, 2),  B = (1, 5),  C = (6, −1)

AB = B − A = (1 − (−2), 5 − 2)  = (3, 3)
AC = C − A = (6 − (−2), −1 − 2) = (8, −3)

Treat them as 3D vectors with z = 0. The cross product has only a z part:
AB × AC = (0, 0, ABx·ACy − ABy·ACx) = (0, 0, 3·(−3) − 3·8) = (0, 0, −33)

Area = ½ |AB × AC| = ½ × 33 = 16.5
```

Final line: the area is 16.5 square units. (Check from corner B: BA = (−3, −3), BC = (5, −6), (−3)(−6) − (−3)(5) = 33. Same.)

### B. Four more of the same kind, for practice

**(v) Find the component of p = 4i − j along q = 3i + 4j.**

```
p·q = 4·3 + (−1)·4 = 12 − 4 = 8
|q| = √(9 + 16) = 5
Component = 8 / 5 = 1.6          vector form: (8/25)(3, 4) = (0.96, 1.28)
```

**(vi) p = m i + 3j − 2k and q = m i − m j + 5k are perpendicular. Find m.**

```
p·q = m·m + 3·(−m) + (−2)·5 = m² − 3m − 10 = 0
(m − 5)(m + 2) = 0
m = 5  or  m = −2
```

Check: m = 5 gives 25 − 15 − 10 = 0. m = −2 gives 4 + 6 − 10 = 0. Both values are answers.

**(vii) a = i + 2j + 2k and b = 4i − 3k. Find cos θ.**

```
a = (1, 2, 2),  b = (4, 0, −3)       (no j term means 0)
a·b = 4 + 0 − 6 = −2
|a| = √(1 + 4 + 4) = 3,   |b| = √(16 + 0 + 9) = 5
cos θ = −2 / 15 = −0.1333           (θ ≈ 97.7°; a negative cosine means an obtuse angle)
```

**(viii) Find the area of the triangle with vertices (1, 1), (4, 2), (2, 6).**

```
AB = (3, 1),  AC = (1, 5)
ABx·ACy − ABy·ACx = 3·5 − 1·1 = 14
Area = ½ × 14 = 7
```

### C. "Look at this screenshot. Name four specific techniques the game probably uses, and where." (past paper)

Rule for every item: **name the technique, point at the place in the picture, say what it does there.** Generic answers such as "C# coding" or "3D graphics" get nothing. Model answer for the racing screenshot of slide 11:

1. **Skybox.** The mountains, sky and clouds far behind the road are a skybox: sky images on a cube drawn around the whole scene. They are a picture, not geometry, so they cost almost nothing to draw.
2. **Particle system.** The falling snowflakes and the blue flames behind the car are particle effects: many small sprites created, moved and faded over time.
3. **Billboards.** The distant roadside trees and grass are probably flat textured quads that face the camera. They replace full 3D models where the player cannot see the difference.
4. **Textured meshes with colliders.** Each car is a 3D model with textures. For collisions it has an invisible simpler collider (box or mesh for the body, wheel colliders for the wheels) so hits with other cars and the barriers can be detected.
5. (Spare) **UI.** The minimap at the top-left and the "1st / 2nd / 3rd" labels above the cars are user interface elements drawn on top of the 3D picture.
6. (Spare) **Terrain from a heightmap** for the hills beside the road, and **real-time lighting and shadow** for the dark patch under each car.

In the real exam, swap in techniques from later lectures when the picture shows them (for example procedural terrain, water shaders, skeletal animation).

### D. "Which collider suits an action RPG character and why?" (2023-24 paper)

Answer: a **capsule collider**. It is one of the 3D colliders named on slide 20. It roughly matches an upright body, it is cheap to test, and its round bottom slides over small steps and slopes without catching. A mesh collider would be far more expensive and a box would catch on edges. (The slide only shows the collider types. The reasoning is in the Game Physics note, Lec 10.)

### E. The rendering pipeline calculation (every year, 17–20 marks)

The question itself is solved in the Rendering note (Lec 03). The parts of it that come from this lecture:

| Step in the question | What to use from this lecture |
|---|---|
| "scale, rotate, then move a vertex" | 4×4 matrices S, R, T (Part 10.1), multiplied right to left in the stated order |
| "rotate clockwise by 20°" in the left-handed system | θ = +20° in the lecture's matrix (Part 9.2) |
| "rotate counter-clockwise by 10°" | θ = −10° |
| Camera "rotated, then moved" | C = T·R, and the view matrix is its inverse (see Lec 03) |
| Why not do the steps in another order? | T·R ≠ R·T (Part 10.2) |

### F. Likely short design questions from this lecture (not seen yet)

**"Why is game development an iterative (spiral) process and not a waterfall? Give an example."**
Model answer: A waterfall needs a known template, and a new game has none ("We don't have template"). Game design is the act of deciding what a game should be, and people do not have perfect imagination, so design decisions are made from a prototype: design, implement, playtest, evaluate, repeat. Example: Diablo's potion spamming. Blizzard tried potion dilution (players just drank more), non-combat regeneration (players could not tell when they were in combat: poor feedback), and regeneration after 3 seconds without damage (players became passive, against the aggressive play the designers wanted). Only the fourth iteration, monsters dropping health globes, removed the spamming and kept players aggressive. Each failed prototype exposed a design problem that could not have been predicted on paper.

**"What is a verb in game design and why define verbs?"**
Model answer: A verb is an operative action the player can perform, for example move and jump in checkers. Defining verbs quickly fixes the core rules, avoids feature creep (redundant mechanics), and lets the team prototype and test whether each verb is fun. For players, a small set of verbs makes the game easy to understand but hard to master. The best design has a minimum set of verbs with depth from mixing them and using them on different objects, as in Splatoon where shooting both attacks and marks territory and swimming both moves and heals.

**"How would you check in code whether an enemy can see the player?"**
Model answer: the five steps, the drawing and the pseudo-code of Part 11.6.

The same way of judging a mechanic used in the Diablo story (does it produce the player behaviour and feeling we want?) is what the MDA questions ask for. See the Game Design Process note (Lec 04).

---

## Common mistakes

**Vectors**
1. Dividing by the wrong length. "Component of p along q" divides by |q|, the vector after "along".
2. Giving only the vector projection when a number is asked, or only the number when a vector is asked. Write both when the wording is unclear.
3. Forgetting the ½ in the triangle area.
4. Crossing the corner positions instead of two edge vectors. Subtract first (AB = B − A, AC = C − A), then cross.
5. Sign errors in the middle row of the cross product. It is az·bx − ax·bz, not the other way. Check the result by dotting it with both inputs: both must be 0.
6. Subtracting the wrong way. The vector from A to B is B − A (head minus tail). Tutorial Q2's vector c is the trap.
7. Forgetting the square root in a length, or forgetting to divide by both lengths for cos θ.
8. In "find m", stopping at the equation without solving, or giving one root when the quadratic has two.
9. Mixing up the angle to the surface and the angle to the normal. They add up to 90°.
10. In the field-of-view check, comparing with FOV instead of FOV/2, or using ≤ instead of ≥ on the cosines.
11. Leaving the calculator in radians.
12. Copying the slide's 0.840 for the example on slide 84. The correct value is 0.792.

**Matrices**
13. Writing the matrices in reading order. "Scale, then rotate, then move" is T·R·S, with the first operation nearest the vector.
14. Using +θ for an anti-clockwise turn. In the course's left-handed system the lecture's matrices turn clockwise for +θ.
15. Double correcting: flipping the sign of θ and also swapping the signs of the sines in the matrix. Do only the first.
16. Putting the minus sign of Ry in the upper-right. It is in the lower-left.
17. Forgetting the fourth number 1 on a position before multiplying by a 4×4 matrix.
18. Thinking a rotation matrix turns an object about its own centre. It turns about the origin. That is the reason T·R ≠ R·T.
19. Saying Unity rotates in X, Y, Z order. It is Z, then X, then Y, written R = Ry·Rx·Rz.

**Design**
20. Swapping the two prototype types. Throwaway ↔ gameplay, evolutionary ↔ technical.
21. Saying Diablo iteration 3 failed because players still spammed potions. It failed because players became passive and defensive.
22. Confusing verbs with resultant actions. Checkers has three verbs and many resultant actions.
23. Naming generic items in a screenshot question. Name a technique, a place, and a purpose.
24. Calling the four-element diagram "MDA". MDA (Mechanics, Dynamics, Aesthetics) is a different framework, taught in Lec 04.

---

## Check yourself

**Questions**

1. (MCQ) In the four-element diagram, which element is the least visible to the player?
   A. Aesthetics  B. Mechanics  C. Story  D. Technology
2. (MCQ) According to slide 26, a throwaway prototype is most useful for:
   A. technical systems  B. gameplay  C. the final art  D. marketing
3. (Short) What reason does slide 27 give for "game dev is not waterfall process"?
4. (Short) In the Diablo story, why did iteration 2 fail and why did iteration 3 fail?
5. (MCQ) In Splatoon, the verb "swim" is used to:
   A. attack and mark territory  B. "run" and heal  C. jump higher  D. get items
6. (Short) Give two reasons from the designer's side and one from the player's side for defining verbs.
7. (MCQ) On the Maslow slide, a sandbox game is matched with:
   A. Safety  B. Belonging-Love  C. Self-Esteem  D. Self-Actualization
8. (Short) What do the Swiffer and the crossing button with the WAIT light have in common? What extra does the Swiffer give?
9. (MCQ) Unity applies the three axis rotations in the order:
   A. X, Y, Z  B. Y, X, Z  C. Z, X, Y  D. Z, Y, X
10. (MCQ) Which tool uses a left-handed, Y-up coordinate system?
    A. Blender  B. Unreal Engine  C. Unity  D. Maya
11. (Calc) a = (3, −1, 2), b = (1, 4, −2). Find a + b, a − b, 3a, |a| and â.
12. (Calc) Find the angle between (1, 2, 2) and (2, −1, 2).
13. (Calc) Find m so that (m, 2, −1) and (3, m, 5) are perpendicular.
14. (Calc) Find (1, 2, 3) × (4, 5, 6) and check the result.
15. (Calc) Find the area of the triangle A = (1, 0, 2), B = (3, 1, 2), C = (1, 4, 0).
16. (Calc) In a left-handed system, rotate (1, 0, 0) about the z axis by (a) 30° clockwise, (b) 30° anti-clockwise.
17. (Calc) v = (2, 0, 0). R is a 90° clockwise rotation about z (left-handed). T moves by (1, 0, 0). Find T·R·v and R·T·v.
18. (Calc) An enemy at the origin faces (1, 0, 0) and has a 60° field of view. The player is at (4, 0, 3). Is the player seen?
19. (Calc) Find the component of a = (6, 2) along b = (3, 4), as a number and as a vector.
20. (Short) Why does computer graphics use 4×4 matrices and (x, y, z, 1) vectors instead of 3×3 matrices?

**Answers**

1. **D.** Technology is at the "less visible" end, Aesthetics at the "more visible" end.
2. **B.** "Throwaway is useful for gameplay; evolutionary is useful for technical."
3. "We don't have template." A new game has no known blueprint, so the design cannot be fixed before building. It has to be found by iterating.
4. Iteration 2 (no healing while in combat): being sensed by an enemy "is not obvious to the player", which is poor feedback. Iteration 3 (heal after 3 seconds without damage): players became passive and defensive, at odds with the aggressive play the designers wanted.
5. **B.** Shoot is "to attack and mark territory".
6. Designer: it quickly defines the core rules; it avoids feature creep (redundant mechanics); it lets the team test how fun each verb is by prototyping (any two). Player: verbs make it easy to understand what actions can be taken (easy to understand, hard to master).
7. **D.** MMORPG → Belonging-Love, Strategy → Self-Esteem, Sandbox → Self-Actualization.
8. Both give feedback to the user. The Swiffer gives continuous feedback: the user sees the result all the time while working.
9. **C.** Z, then X, then Y, so R = Ry·Rx·Rz (the first rotation is nearest the vector).
10. **C.** Blender is right-handed Z-up, Unreal is left-handed Z-up, Maya is right-handed Y-up.
11. a + b = (4, 3, 0). a − b = (2, −5, 4). 3a = (9, −3, 6). |a| = √(9 + 1 + 4) = √14 = 3.742. â = (3, −1, 2)/3.742 = (0.802, −0.267, 0.535).
12. Dot = 1·2 + 2·(−1) + 2·2 = 4. Lengths: √9 = 3 and √9 = 3. cos θ = 4/9 = 0.444, θ = 63.6°.
13. 3m + 2m − 5 = 0, so 5m = 5 and m = 1. Check: (1, 2, −1)·(3, 1, 5) = 3 + 2 − 5 = 0.
14. x: 2·6 − 3·5 = −3. y: 3·4 − 1·6 = 6. z: 1·5 − 2·4 = −3. Result (−3, 6, −3). Check: (−3, 6, −3)·(1, 2, 3) = −3 + 12 − 9 = 0 and (−3, 6, −3)·(4, 5, 6) = −12 + 30 − 18 = 0.
15. AB = (2, 1, 0), AC = (0, 4, −2). AB × AC: x = 1·(−2) − 0·4 = −2, y = 0·0 − 2·(−2) = 4, z = 2·4 − 1·0 = 8, so (−2, 4, 8). Length = √(4 + 16 + 64) = √84 = 9.165. Area = ½ × 9.165 = 4.583.
16. Rz·(1, 0, 0) = (cos θ, sin θ, 0). (a) Clockwise means θ = +30°: (0.866, 0.5, 0). (b) Anti-clockwise means θ = −30°: (0.866, −0.5, 0).
17. Rz(90°) sends (x, y, z) to (−y, x, z). T·R·v: rotate first, (2, 0, 0) → (0, 2, 0), then move → **(1, 2, 0)**. R·T·v: move first, (3, 0, 0), then rotate → **(0, 3, 0)**. Different, because matrix multiplication is not commutative.
18. d = (4, 0, 3), |d| = 5, d̂ = (0.8, 0, 0.6). v̂·d̂ = 0.8. Half of the field of view is 30°, cos 30° = 0.866. Since 0.8 < 0.866, the player is **not seen** (the angle is 36.9°, more than 30°).
19. a·b = 18 + 8 = 26, |b| = 5. Number: 26/5 = 5.2. Vector: (26/25)(3, 4) = (3.12, 4.16).
20. A 3×3 matrix can scale and rotate but cannot translate, because it always sends the origin to the origin. With a fourth number 1 on each vector, the fourth column of a 4×4 matrix is added to the result, so translation also becomes a matrix. Then translation, rotation and scale can all be multiplied together into one transformation matrix, such as L = T·R·S.

